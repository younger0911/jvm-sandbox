# JVM-Sandbox 核心技术点深度剖析

> 本文从源码层面系统梳理 JVM-Sandbox 的核心设计与关键技术，适用于面试准备和底层原理理解。
> 每个技术点都附有**生活化类比**、**源码级解析**和**面试口述模板**，帮助你既能说清原理，又能深入细节。

---

## 目录

- [一、整体架构概览](#一整体架构概览)
- [二、Java Agent 双模启动机制](#二java-agent-双模启动机制)
- [三、ClassLoader 隔离体系——打破双亲委派](#三classloader-隔离体系打破双亲委派)
- [四、Spy 间谍机制——Bootstrap 与 Core 的桥梁](#四spy-间谍机制bootstrap-与-core-的桥梁)
- [五、ASM 字节码增强——事件织入全流程](#五asm-字节码增强事件织入全流程)
- [六、事件驱动模型——九种事件与分发机制](#六事件驱动模型九种事件与分发机制)
- [七、流程控制——改变目标方法执行流向](#七流程控制改变目标方法执行流向)
- [八、模块化 SPI 与生命周期管理](#八模块化-spi-与生命周期管理)
- [九、性能优化——Unsafe 事件对象池化](#九性能优化unsafe-事件对象池化)
- [十、并发安全设计](#十并发安全设计)
- [十一、Namespace 多租户隔离](#十一namespace-多租户隔离)
- [十二、Native 方法增强策略](#十二native-方法增强策略)
- [十三、HTTP 管控体系](#十三http-管控体系)
- [十四、高层 API——EventWatchBuilder 与 AdviceListener](#十四高层-apieventwatchbuilder-与-advicelistener)
- [十五、异步线程与上下文传递](#十五异步线程与上下文传递)
- [十六、设计模式总结](#十六设计模式总结)
- [十七、面试高频问题与回答要点](#十七面试高频问题与回答要点)

---

## 一、整体架构概览

### 1.1 一句话总结

> JVM-Sandbox 是一个基于 Java Agent + ASM 字节码改写 + ClassLoader 隔离的**无侵入式 AOP 框架**，可以在不修改应用源码的情况下，动态拦截任意 Java 方法的调用，实现数据采集、故障注入、流量回放等能力。

### 1.2 生活化类比

> 把 JVM 想象成一座大楼（应用进程），JVM-Sandbox 就是一套"安防监控系统"：
> - **Agent** = 安装工人，负责把设备搬进大楼
> - **Spy** = 每层楼都能看到的公共摄像头底座（放在 Bootstrap）
> - **Core** = 安防控制中心，装在独立的机房里（SandboxClassLoader 隔离）
> - **Module** = 可插拔的监控摄像头（每个模块一个 ModuleJarClassLoader）
> - **Event** = 摄像头拍到的画面（BEFORE/RETURN/THROWS 事件）
> - **流程控制** = 不仅能看，还能远程锁门（拦截方法、修改返回值）

### 1.3 模块划分

```
sandbox-agent       → Agent 入口 (premain/agentmain)，反射引导 Core 启动
sandbox-spy         → Spy 间谍类，注入 BootstrapClassLoader，是字节码插桩的调用目标
sandbox-common-api  → 最小公共 API（Module 接口、@Information 注解）
sandbox-api         → 完整模块编程模型（Event、EventListener、Filter、Resource 等）
sandbox-core        → 运行时核心（ASM 织入、ClassLoader、Jetty HTTP、模块管理器）
sandbox-provider-api→ Provider SPI 扩展点（模块加载链）
sandbox-mgr-module  → 内置管理模块（flush/reset/active/frozen/shutdown）
sandbox-debug-module→ 示例调试模块（watch/trace/lifecycle）
```

### 1.4 核心数据流（记住这张图，面试画出来就赢了）

```
用户方法被调用  foo("hello")
  │
  ▼ ①增强后的字节码在方法入口处插入了一行调用
Spy.spyMethodOnBefore(args, namespace, listenerId, ...)   [BootstrapCL 可见]
  │
  ▼ ②Spy 通过 namespace 找到对应的 SpyHandler
EventListenerHandler.handleOnBefore(...)                   [SandboxCL 中]
  │
  ▼ ③用 SingleEventFactory 构建 BeforeEvent（复用对象，不 new）
EventListener.onEvent(BeforeEvent)                         [ModuleCL 中]
  │
  ▼ ④模块做业务处理（记录参数/修改返回值/抛异常）
返回 Spy.Ret(state, respond)
  │
  ▼ ⑤增强后的字节码检查 Ret.state
  ├── state==0: 继续执行原方法
  ├── state==1: 用 respond 作为返回值，直接 return（不执行原方法体）
  └── state==2: 把 respond cast 成 Throwable，直接 throw
```

> **面试口述**：整个链路就是「字节码调 Spy → Spy 转 Handler → Handler 调 Listener → Listener 返回控制指令 → 字节码根据指令改流程」，五步闭环。

### 1.5 ClassLoader 层次（四层体系，每层有明确职责）

```
┌─────────────────────────────────────────────────┐
│           BootstrapClassLoader                  │
│  ┌──────────────────────────────────────────┐   │
│  │ Spy.class (java.com.alibaba...spy)       │   │  ← 所有人都能看到
│  └──────────────────────────────────────────┘   │
├─────────────────────────────────────────────────┤
│           AppClassLoader (应用)                  │
│  ┌──────────────────────────────────────────┐   │
│  │ 你的业务代码 UserService.class            │   │  ← 被增强，会调用 Spy
│  └──────────────────────────────────────────┘   │
├─────────────────────────────────────────────────┤
│     SandboxClassLoader (每个 namespace 一个)     │
│  ┌──────────────────────────────────────────┐   │
│  │ sandbox-core.jar                          │   │
│  │ (EventListenerHandler, JettyCoreServer,   │   │  ← Child-First，不和应用冲突
│  │  ASM, Jetty, Guava 等)                    │   │
│  └──────────────────────────────────────────┘   │
├─────────────────────────────────────────────────┤
│     ModuleJarClassLoader (每个模块 JAR 一个)     │
│  ┌──────────────────────────────────────────┐   │
│  │ 你编写的 sandbox 模块 my-module.jar       │   │  ← 路由共享 API，自身类隔离
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

---

## 二、Java Agent 双模启动机制

### 2.1 两种加载方式

| 模式 | 入口方法 | 使用场景 | 类比 |
|------|---------|---------|------|
| **Agent** | `premain(String, Instrumentation)` | JVM 启动时 `-javaagent` 参数 | 大楼建造时就装好监控 |
| **Attach** | `agentmain(String, Instrumentation)` | 运行时 `VirtualMachine.attach()` | 大楼已经运营了，后来加装监控 |

关键 MANIFEST 配置（在 `sandbox-agent/pom.xml` 中通过 Maven Assembly 生成）：

```xml
<Premain-Class>com.alibaba.jvm.sandbox.agent.AgentLauncher</Premain-Class>
<Agent-Class>com.alibaba.jvm.sandbox.agent.AgentLauncher</Agent-Class>
<Can-Redefine-Classes>true</Can-Redefine-Classes>
<Can-Retransform-Classes>true</Can-Retransform-Classes>
<Can-Set-Native-Method-Prefix>true</Can-Set-Native-Method-Prefix>
```

> **面试要点**：`Can-Retransform-Classes=true` 是核心，它允许对**已经加载的类**重新进行字节码转换。没有这个能力，Attach 模式下就无法增强已存在的类。

### 2.2 启动引导流程（`install` 方法，5 步走）

```java
// AgentLauncher.install() 的核心逻辑：

// ① 把 Spy 注入 Bootstrap ClassLoader
inst.appendToBootstrapClassLoaderSearch(new JarFile(sandbox-spy.jar));

// ② 创建隔离的 ClassLoader 加载 Core
ClassLoader sandboxCL = new SandboxClassLoader(namespace, sandbox-core.jar);

// ③ 反射构建配置对象（不直接依赖 Core 的类）
Class<?> cfgClass = sandboxCL.loadClass("...CoreConfigure");
Object cfg = cfgClass.getMethod("toConfigure", String.class, String.class)
                     .invoke(null, featureString, propertiesPath);

// ④ 反射获取 ProxyCoreServer 单例
Class<?> serverClass = sandboxCL.loadClass("...ProxyCoreServer");
Object server = serverClass.getMethod("getInstance").invoke(null);

// ⑤ 绑定启动（Jetty + 模块加载）
if (!(boolean) serverClass.getMethod("isBind").invoke(server)) {
    serverClass.getMethod("bind", cfgClass, Instrumentation.class)
               .invoke(server, cfg, inst);
}
```

> **为什么全用反射？**  
> Agent JAR 和 Core JAR 在不同 ClassLoader 中。Agent 编译时看不到 Core 的类，只能通过反射调用。  
> 好处：**Agent 是版本无关的**。Core 可以随意升级，只要方法签名不变，Agent 完全不需要改。

### 2.3 Attach 模式的 Token 发现

```
agentmain 执行后：
  → 写入 ~/.sandbox.token 文件
  → 格式：namespace;token;host;port
  → 外部工具 sandbox.sh 读取该文件，发现 HTTP 端口
  → 通过 HTTP 接口控制沙箱（加载/卸载/激活/冻结模块）
```

> **面试口述**：「Sandbox 启动后会在用户目录写一个 token 文件，记录 HTTP 服务的地址和端口。外部管理脚本通过读这个文件就能知道往哪发 HTTP 请求来控制沙箱。」

---

## 三、ClassLoader 隔离体系——打破双亲委派

> 这是 JVM-Sandbox **最核心的设计之一**，面试必问。理解了这个，你就理解了为什么 Sandbox 能"无侵入"。

### 3.1 标准双亲委派 vs Sandbox 的 Child-First

**标准双亲委派**（JDK 默认）：
```
loadClass(name) {
    先问爸爸: parent.loadClass(name)   ← 先委托父加载器
    爸爸找不到: findClass(name)         ← 再自己找
}
```

**SandboxClassLoader 的 Child-First**：
```java
// SandboxClassLoader.java —— 先自己找，找不到再问父亲
protected synchronized Class<?> loadClass(String name, boolean resolve) {
    Class<?> loadedClass = findLoadedClass(name);     // 看缓存
    if (loadedClass != null) return loadedClass;

    try {
        Class<?> aClass = findClass(name);             // ★ 先从自己的 JAR 找
        if (resolve) resolveClass(aClass);
        return aClass;
    } catch (Exception e) {
        return super.loadClass(name, resolve);         // 找不到才委托父亲
    }
}
```

> **类比**：标准双亲委派像"有事先找领导"，Child-First 像"能自己解决就不麻烦领导"。  
> **目的**：sandbox-core 依赖了 ASM 9.4、Jetty 8、Guava 18 等。如果用标准双亲委派，可能加载到应用中不同版本的同名类，导致 `NoSuchMethodError` 等冲突。

### 3.2 `RoutingURLClassLoader`——智能路由加载

`ModuleJarClassLoader` 继承自 `RoutingURLClassLoader`，加载逻辑更复杂：

```java
// RoutingURLClassLoader.java
protected Class<?> loadClass(String className, boolean resolve) {
    // 第一步：查路由表（正则匹配）
    for (Routing routing : routingArray) {
        if (routing.isHit(className)) {
            return routing.classLoader.loadClass(className);  // ★ 路由到指定 ClassLoader
        }
    }
    // 第二步：查缓存
    Class<?> loaded = findLoadedClass(className);
    if (loaded != null) return loaded;
    // 第三步：自己加载（从模块 JAR）
    try { return findClass(className); }
    // 第四步：委托父加载器
    catch (Exception e) { return super.loadClass(className, resolve); }
}
```

**路由规则**定义在 `ModuleJarClassLoader` 构造函数中：

```java
new Routing(
    ModuleJarClassLoader.class.getClassLoader(),  // 路由目标 = SandboxClassLoader
    "^com\\.alibaba\\.jvm\\.sandbox\\.api\\..*$", // sandbox API 包
    "^javax\\.servlet\\..*$",                      // Servlet API
    "^javax\\.annotation\\.Resource.*$"            // @Resource 注解
)
```

> **类比**：路由表就像"快递分拣"——API 包裹送到 SandboxClassLoader 签收，模块自己的包裹自己签收。  
> **核心目的**：保证模块代码中的 `Module.class`、`EventListener.class` 等 API 类型和 Core 中用的是**同一个 Class 对象**（否则 `instanceof` 判断会失败）。

### 3.3 模块 JAR 复制到临时文件

```java
// ModuleJarClassLoader 构造时：
private static File copyToTempFile(File moduleJarFile) throws IOException {
    File tempFile = File.createTempFile("sandbox_module_jar_", ".jar");
    tempFile.deleteOnExit();
    FileUtils.copyFile(moduleJarFile, tempFile);
    return tempFile;
}
```

> **为什么要复制？** 避免原始 JAR 文件在加载使用过程中被外部修改或删除。临时文件在 JVM 退出或 ClassLoader 关闭时自动清理。

### 3.4 ProtectionDomain 清理——解决模块重载内存泄漏

```java
// ModuleJarClassLoader 构造时调用
private void cleanProtectionDomainWhichCameFromModuleJarClassLoader() {
    // 通过反射获取 URLClassLoader 内部的 AccessControlContext
    AccessControlContext acc = /* 反射获取 URLClassLoader.acc 字段 */;
    ProtectionDomain[] domains = /* 反射调用 acc.getContext() */;
    
    // 过滤掉来自上一个 ModuleJarClassLoader 的 ProtectionDomain
    Set<ProtectionDomain> clean = new LinkedHashSet<>();
    for (ProtectionDomain pd : domains) {
        if (pd.getClassLoader() == null || !isModuleJarClassLoader(pd.getClassLoader())) {
            clean.add(pd);
        }
    }
    
    // 用新的 ACC 覆盖旧的
    AccessControlContext newAcc = new AccessControlContext(clean.toArray(...));
    /* 反射设置 URLClassLoader.acc = newAcc */;
}
```

> **问题背景**：每次 `reset()` 都会创建新的 `ModuleJarClassLoader`，旧的 ClassLoader 通过 `ProtectionDomain` 被 JVM 间接引用，导致无法被 GC 回收。这段代码通过反射清理引用链，让旧 ClassLoader 可以被正确回收。

### 3.5 防止 ClassCircularityError

```java
// SandboxClassFileTransformer.transform()
if (SandboxClassUtils.isComeFromSandboxFamily(internalClassName, loader)) {
    return null;  // 跳过 sandbox 自身的类
}
```

判断规则：
- 类名以 `com/alibaba/jvm/sandbox/` 开头
- 或 ClassLoader 的类名以 `com.alibaba.jvm.sandbox` 开头

> **为什么会出现 ClassCircularityError？** `transform` 方法在类加载时被 JVM 回调。如果 transform 过程中触发了 sandbox 自身类的加载，又会再次进入 transform，形成循环→死锁→报错。

### 3.6 隔离体系汇总（面试一张表说清）

| 隔离目标 | 实现手段 | 解决的问题 |
|---------|---------|-----------|
| Core vs 应用 | `SandboxClassLoader` (Child-First) | ASM/Jetty/Guava 等不与应用冲突 |
| 模块 vs 模块 | 每个 JAR 独立的 `ModuleJarClassLoader` | 不同模块可用不同版本的第三方库 |
| API 共享 | `RoutingURLClassLoader` 正则路由 | Module/Event 等类型是同一个 Class 对象 |
| Spy vs 所有 | 放入 BootstrapClassLoader | 任何 ClassLoader 加载的类都能调用 Spy |
| Sandbox vs 增强 | `isComeFromSandboxFamily` 过滤 | 防止 ClassCircularityError |
| 模块热卸载 | ProtectionDomain 清理 + close() | 防止旧 ClassLoader 内存泄漏 |

---

## 四、Spy 间谍机制——Bootstrap 与 Core 的桥梁

### 4.1 先从一个具体问题出发

假设你的应用有这么一个类：

```java
// 你的业务代码，由 AppClassLoader 加载
public class UserService {
    public String getUser(int id) {
        return db.query(id);
    }
}
```

Sandbox 想在 `getUser` 方法执行前**打印一行日志**。怎么做？

**最直觉的想法**：用 ASM 在方法开头插一行代码：

```java
public String getUser(int id) {
    EventListenerHandler.notify("getUser被调用了", id);  // ← 插入这一行
    return db.query(id);
}
```

**但问题来了**：`EventListenerHandler` 这个类在 `SandboxClassLoader` 里面，`UserService` 在 `AppClassLoader` 里面。

### 4.2 ClassLoader 可见性问题——用生活例子理解

把 ClassLoader 想成**不同楼层**：

```
3楼 [BootstrapClassLoader]  住着: String.class, Object.class ...
    ↑ 所有人都能上3楼找东西

2楼 [AppClassLoader]        住着: UserService.class, 你的业务代码
    ↑ 只能往上走到3楼，不能去隔壁

隔壁楼 [SandboxClassLoader]  住着: EventListenerHandler.class, ASM, Jetty...
    ← 2楼的人根本不知道隔壁楼的存在！
```

**核心矛盾**：你想在 `UserService`（2楼）的代码里插一行调用 `EventListenerHandler`（隔壁楼），但 2 楼的人根本**看不到隔壁楼**的任何类。

编译器/JVM 会报错：`ClassNotFoundException: EventListenerHandler`

### 4.3 Spy 的解决方案——装在 3 楼的"传话筒"

既然 2 楼看不到隔壁楼，但**所有人都能看到 3 楼**（BootstrapClassLoader），那就在 3 楼放一个"传话筒"：

```
3楼 [BootstrapClassLoader]
    住着: String, Object, ... 还有 Spy ← 新来的传话筒！

2楼 [AppClassLoader]
    UserService 调用 Spy.通知("getUser被调用了")  ← 2楼能看到3楼，所以能调！

隔壁楼 [SandboxClassLoader]
    EventListenerHandler 提前告诉 Spy: "有事叫我"  ← 隔壁楼启动时注册的
```

**具体工作流程**：

```
步骤1: Sandbox 启动时
  隔壁楼的 EventListenerHandler 跑到3楼，告诉 Spy：
  "我叫 handler-A，归 default 命名空间管，以后有事通过你找我"
  → Spy 拿小本本记下来: { "default" → handler-A }

步骤2: ASM 修改 UserService 的字节码
  不是插入 "EventListenerHandler.notify()"  ← 这个2楼看不到
  而是插入 "Spy.spyMethodOnBefore()"         ← 这个2楼能看到（Spy在3楼）

步骤3: UserService.getUser() 被调用时
  增强后的代码执行 Spy.spyMethodOnBefore("default", ...)
  Spy 查小本本: "default" → handler-A
  Spy 把消息转交给 handler-A（EventListenerHandler）
  handler-A 再通知你写的模块
```

**一句话总结**：Spy 就是一个装在 3 楼（Bootstrap）的**传话筒**。2 楼（应用）对着传话筒喊，传话筒把消息转给隔壁楼（Sandbox Core）。

### 4.4 对应到真实代码

**步骤1：Spy 被塞进 BootstrapClassLoader**

```java
// AgentLauncher.install() 中的这一行：
inst.appendToBootstrapClassLoaderSearch(
    new JarFile(new File(getSandboxSpyJarPath(home)))
);
// 效果：sandbox-spy.jar 里的 Spy.class 现在住在3楼了
```

**步骤2：隔壁楼向 Spy 注册自己**

```java
// JvmSandbox 启动时执行：
Spy.init("default", EventListenerHandler.getSingleton());

// Spy 内部就是一个 Map：
private static final ConcurrentHashMap<String, SpyHandler> namespaceSpyHandlerMap = ...;
//  key = "default"
//  value = EventListenerHandler 实例
```

**步骤3：增强后的字节码调用 Spy**

原始方法：
```java
public String getUser(int id) {
    return db.query(id);
}
```

增强后（ASM 改写完毕后等效的 Java 代码）：
```java
public String getUser(int id) {
    // ★ ASM 插入的代码：调用3楼的 Spy
    Object[] args = new Object[]{ id };
    Spy.Ret ret = Spy.spyMethodOnBefore(
        args,          // 方法参数
        "default",     // 命名空间（找哪个传话筒）
        1001,          // 监听器ID（找哪个模块）
        42,            // ClassLoader的ID
        "com.example.UserService",  // 类名
        "getUser",                  // 方法名
        "(I)Ljava/lang/String;",    // 方法签名
        this                        // this对象
    );
    // ★ 检查传话筒带回来的指令
    if (ret.state == 1) return (String) ret.respond;  // 指令说"直接返回这个值"
    if (ret.state == 2) throw (Throwable) ret.respond; // 指令说"抛这个异常"
    // ret.state == 0：指令说"没事，继续"

    return db.query(id);  // 原始代码
}
```

**步骤4：Spy 内部的转发逻辑**

```java
// Spy.spyMethodOnBefore() 的实际代码（简化版）：
public static Ret spyMethodOnBefore(Object[] args, String namespace, 
                                     int listenerId, ...) {
    // 4a. 防递归检查：如果 Spy 正在处理这个线程的事件，跳过
    //     （防止 Sandbox 自己的代码触发无限循环）
    Thread thread = Thread.currentThread();
    if (selfCallBarrier.isEnter(thread)) {
        return Ret.RET_NONE;  // "没事，继续"
    }

    // 4b. 标记"我正在处理这个线程的事件"
    Node node = selfCallBarrier.enter(thread);
    try {
        // 4c. 查小本本：根据 namespace 找到对应的处理器
        SpyHandler handler = namespaceSpyHandlerMap.get(namespace);
        if (handler == null) return Ret.RET_NONE;

        // 4d. 转交给 EventListenerHandler
        return handler.handleOnBefore(listenerId, args, ...);
    } finally {
        // 4e. 标记"处理完了"
        selfCallBarrier.exit(thread, node);
    }
}
```

### 4.5 Spy.Ret——传话筒带回来的"指令"

Spy 调完 EventListenerHandler 后，会带回一个 `Ret` 对象给增强后的字节码。这个 Ret 里有一个 `state` 字段，告诉字节码接下来怎么做：

```java
public static class Ret {
    public final int state;
    public final Object respond;
}
```

| state 值 | 含义 | 字节码会怎么做 | 什么时候产生 |
|----------|------|--------------|-------------|
| `0` (NONE) | "没事，继续执行原方法" | 往下走，执行原方法体 | 模块只是记录了日志，没做特殊操作 |
| `1` (RETURN) | "别执行原方法了，直接返回这个值" | 拿 respond 当返回值，执行 return | 模块调了 `ProcessControlException.throwReturnImmediately("mock")` |
| `2` (THROWS) | "别执行原方法了，抛这个异常" | 把 respond 转成 Throwable，执行 throw | 模块调了 `ProcessControlException.throwThrowsImmediately(new XXException())` |

**举个例子**，假设你写了一个模块，想 mock `getUser` 的返回值：

```java
// 你的模块代码
public void onEvent(Event event) {
    if (event instanceof BeforeEvent) {
        // 不让原方法执行，直接返回 "mock-user"
        ProcessControlException.throwReturnImmediately("mock-user");
    }
}
```

那么整个链路是：

```
UserService.getUser(1)
  → 增强字节码调 Spy.spyMethodOnBefore(...)
    → Spy 转发给 EventListenerHandler
      → Handler 调你的模块 onEvent()
        → 你抛出 ProcessControlException(RETURN, "mock-user")
      → Handler 捕获异常，返回 Ret(state=1, respond="mock-user")
    → Spy 把这个 Ret 返回给字节码
  → 字节码检查 ret.state == 1 → 直接 return "mock-user"
  → db.query(1) 根本没被执行！
```

### 4.6 Spy 包名为什么以 `java.` 开头？

```java
package java.com.alibaba.jvm.sandbox.spy;  // ← 注意 java. 开头
```

这不是拼错了。在阿里内部的 CloudEngine 环境中，自定义 ClassLoader 有个限制：**只能向上查找 `java.` 开头的包**。如果 Spy 的包名是 `com.alibaba.jvm.sandbox.spy`，在那个环境下就找不到了。所以故意加了 `java.` 前缀，让它在任何环境下都能被找到。

### 4.7 防递归——SelfCallBarrier 为什么必须存在

考虑这个场景：

```
1. UserService.getUser() 被增强了
2. getUser() 被调用 → 触发 Spy.spyMethodOnBefore()
3. Spy 转发给 EventListenerHandler
4. Handler 内部调了 logger.info("收到事件")
5. 但 logger.info() 也被增强了！→ 又触发 Spy.spyMethodOnBefore()
6. Spy 又转发给 Handler
7. Handler 内部又调 logger.info()
8. → 无限循环 → StackOverflowError！
```

`SelfCallBarrier` 在**步骤5**处解决了这个问题：

```
5. logger.info() 被增强 → 调 Spy.spyMethodOnBefore()
   → Spy 先检查：当前线程在不在我的"正在处理"名单里？
   → 在！（步骤2已经标记了）
   → 直接返回 Ret(state=0)，不转发给 Handler
   → 链路中断，不会递归
```

**具体实现**不是用 ThreadLocal，而是用了一个 512 格的数组 + 链表：

```
想象一个 512 格的储物柜：
  - 线程来了，用 thread.hashCode() % 512 算出格子号（比如第 37 格）
  - 往第 37 格的链表里挂一个节点，表示"我正在处理"
  - 下次这个线程再进来，先查第 37 格的链表，发现自己已经在里面了 → 跳过
  - 处理完毕，从链表里删掉节点

  每个格子有一把小锁（ReentrantLock），只锁一个格子，512 个格子互不影响。
```

### 4.8 完整链路图（把上面的所有内容串起来）

```
你的应用代码
──────────────────────────────────────────
UserService.getUser(1) 被调用

  │ ① 增强后的字节码在方法开头插入了 Spy 调用
  ▼
Spy.spyMethodOnBefore(args, "default", 1001, ...)    [住在3楼 Bootstrap]
  │
  │ ② 防递归检查：这个线程是不是已经在处理了？
  │    - 是 → 直接返回 Ret(0)，不往下走
  │    - 否 → 继续
  │
  │ ③ 查 Map：namespace="default" → 找到 EventListenerHandler
  ▼
EventListenerHandler.handleOnBefore(1001, args, ...)  [住在隔壁楼 SandboxCL]
  │
  │ ④ 根据 listenerId=1001 找到你注册的 EventListener
  │ ⑤ 构建 BeforeEvent 对象（复用的，不是 new 的）
  ▼
你的模块.onEvent(beforeEvent)                          [住在模块楼 ModuleCL]
  │
  │ ⑥ 你的业务逻辑（记日志 / mock返回值 / 抛异常）
  │    - 如果你什么都不做 → Handler 返回 Ret(state=0)
  │    - 如果你调了 throwReturnImmediately("mock") → Handler 返回 Ret(state=1, "mock")
  │    - 如果你调了 throwThrowsImmediately(ex) → Handler 返回 Ret(state=2, ex)
  ▼
Spy 把 Ret 返回给增强后的字节码
  │
  │ ⑦ 字节码检查 ret.state：
  │    - state=0 → 继续执行原方法 db.query(1)
  │    - state=1 → 直接 return "mock"，跳过 db.query(1)
  │    - state=2 → 直接 throw ex，跳过 db.query(1)
  ▼
方法结束
```

> **面试口述**：「Spy 是 JVM-Sandbox 的核心桥梁。因为被增强的应用类和 Sandbox Core 在不同的 ClassLoader 中互相看不见，所以需要一个双方都能看到的中间人。Spy 被放入 BootstrapClassLoader——这是所有 ClassLoader 的祖先，对所有人可见。ASM 在目标方法中插入的不是对 Sandbox Core 的调用，而是对 Spy 的静态方法调用。Spy 内部维护了一个 namespace 到 SpyHandler 的 Map，把调用转发给 SandboxClassLoader 中的 EventListenerHandler。Handler 处理完后返回一个 Ret 对象，Spy 把 Ret 带回给字节码，字节码根据 Ret.state 决定是继续执行原方法、直接返回、还是抛异常。同时 Spy 还内置了 SelfCallBarrier 防递归机制，防止 Sandbox 自己触发的方法调用导致无限循环。」

---

## 五、ASM 字节码增强——事件织入全流程

### 5.1 增强链路全景图

```
用户代码: watcher.watch(filter, listener, BEFORE, RETURN, THROWS)
  │
  ▼
DefaultModuleEventWatcher.watch()
  │ ① 创建 SandboxClassFileTransformer（包含 matcher + listener + eventTypes）
  │ ② inst.addTransformer(transformer, true)  ← 注册到 JVM
  │ ③ inst.retransformClasses(matchedClasses)  ← 对已加载的类重新变形
  │
  ▼ JVM 回调 transformer.transform()
SandboxClassFileTransformer.transform(loader, className, classBytes)
  │ ① 过滤 sandbox 自身的类（防 ClassCircularityError）
  │ ② 过滤 BootstrapClassLoader 的类（如果 unsafe 未开启）
  │ ③ matcher.matching(classStructure) → 获取匹配的方法签名集合
  │ ④ EventEnhancer.toByteCodeArray(classBytes, signCodes, ...)
  │
  ▼
EventEnhancer（ASM 管道）
  │ ClassReader → EventWeaver(ClassVisitor) → ClassWriter
  │
  ▼
EventWeaver.visitMethod()
  │ 根据 signCode 判断方法是否需要增强
  ├── 不匹配: super.visitMethod() 原样返回
  ├── native 方法: rewriteNativeMethod()
  └── 普通方法: rewriteNormalMethod()
        │
        ▼
      ReWriteAdapter (extends CodeLockAdapter extends AdviceAdapter)
        ├── onMethodEnter()  → 织入 BEFORE 事件代码
        ├── onMethodExit()   → 织入 RETURN 事件代码
        ├── visitMaxs()      → 织入 THROWS 事件代码（合成 try-catch）
        ├── visitLineNumber() → 织入 LINE 事件代码
        └── visitMethodInsn() → 织入 CALL_* 事件代码
```

### 5.2 增强前 vs 增强后的方法体对比

**原始方法**：
```java
public String hello(String name) {
    System.out.println("hello " + name);
    return "Hi, " + name;
}
```

**增强后的等效逻辑**（实际是字节码，这里用 Java 表示）：
```java
public String hello(String name) {
    // ===== BEFORE 事件 =====
    Object[] args = new Object[]{name};           // 打包参数
    Spy.Ret ret = Spy.spyMethodOnBefore(
        args, "default", 1001, 42,                // namespace, listenerId, classLoaderObjectId
        "com.example.Service", "hello",            // 类名, 方法名
        "(Ljava/lang/String;)Ljava/lang/String;",  // 方法描述符
        this                                       // this 对象
    );
    name = (String) args[0];                       // ★ 回写参数（可能被修改）
    if (ret.state == 1) return (String) ret.respond;  // 立即返回
    if (ret.state == 2) throw (Throwable) ret.respond; // 立即抛异常

    try {
        // ===== 原方法体 =====
        System.out.println("hello " + name);
        String result = "Hi, " + name;

        // ===== RETURN 事件 =====
        ret = Spy.spyMethodOnReturn(result, "default", 1001);
        if (ret.state == 1) return (String) ret.respond;
        if (ret.state == 2) throw (Throwable) ret.respond;
        return result;

    } catch (Throwable t) {
        // ===== THROWS 事件 =====
        ret = Spy.spyMethodOnThrows(t, "default", 1001);
        if (ret.state == 1) return (String) ret.respond;
        if (ret.state == 2) throw (Throwable) ret.respond;
        throw t;  // 默认继续抛出
    }
}
```

> **面试口述**：「增强后的方法在入口、出口、异常三个位置分别插入了对 Spy 的调用。每次调用都会返回一个 Ret 对象，字节码检查 Ret.state 来决定是继续执行还是改变流程。参数数组还会回写，所以模块可以修改入参。」

### 5.3 `processControl` 方法——字节码级 if-else

`ReWriteAdapter.processControl()` 把上面的 `if (ret.state == ...)` 翻译成**真正的字节码指令**：

```
栈状态                           操作
────────                         ────
[Ret]                            dup
[Ret, Ret]                       GETFIELD Ret.state
[state, Ret]                     dup
[state, state, Ret]              push(1)
[state, state, 1, Ret]           IF_ICMPEQ → returnLabel     // state == 1?
[state, Ret]                     push(2)
[state, 2, Ret]                  IF_ICMPEQ → throwsLabel     // state == 2?
[Ret]                            GOTO → finishLabel           // state == 0

returnLabel:                     // 立即返回分支
  pop                            // 弹掉多余的 state
  [Ret]                          GETFIELD Ret.respond
  [respond]                      unbox (如果返回类型是 int/double 等)
  [value]                        xRETURN (IRETURN/ARETURN/DRETURN 等)

throwsLabel:                     // 立即抛异常分支
  [Ret]                          GETFIELD Ret.respond
  [respond]                      CHECKCAST Throwable
  [Throwable]                    ATHROW

finishLabel:                     // 继续执行分支
  [Ret]                          pop
  []                             (继续原方法体)
```

> **面试要点**：流程控制完全在**字节码级**实现，不需要反射或动态代理。这是性能最好的方案。

### 5.4 CodeLock 机制——防止自增强（巧妙设计）

**问题**：Sandbox 插入的代码中也有 `invokeStatic`（调用 Spy），如果 CALL_BEFORE 事件开启了，`visitMethodInsn` 会把这个 `invokeStatic` 也包装上事件代码，导致无限嵌套。

**解决**：用两段特殊的字节码作为"围栏"：

```java
// CodeLockAdapter.InnerAsmCodeLock 的定义
beginCodeArray = { ICONST_2, POP }   // 锁定指纹：push 2, pop（不影响栈）
endCodeArray   = { ICONST_3, POP }   // 解锁指纹：push 3, pop（不影响栈）
```

Sandbox 插入的每段代码都包裹在 lock/unlock 之间：

```
ICONST_2   ← 锁定
POP
... Sandbox 插入的代码（调 Spy 等）...
ICONST_3   ← 解锁
POP
```

`CodeLockAdapter` 在每次 `visitInsn` 时调用 `codeLock.code(opcode)`，用**有限状态机**匹配这个指纹序列。当检测到 lock 状态时，`visitMethodInsn` 中跳过 CALL 事件的织入。

> **类比**：就像在自己插入的代码上贴了一个"施工中"的标签，后续的增强逻辑看到标签就绕过。
> 
> **面试口述**：「CodeLock 用两段无副作用的字节码序列（push常量再pop）作为指纹标记。插入代码前后分别输出 lock/unlock 指纹。MethodVisitor 在处理每条指令时都会喂给有限状态机，一旦识别到 lock 指纹就进入锁定状态，锁定期间不再对方法调用织入 CALL 事件，避免对自己插入的 Spy 调用进行二次增强。」

### 5.5 构造函数的特殊处理

JVM 规范要求构造函数中 `super()`/`this()` 必须在任何 `this` 操作之前。如果在 `super()` 之前插入了 `loadThis()` 或 `loadArgArray()`，JVM 验证器会报错。

`ReWriteAdapter` 用 `isMethodEnter` 标志解决：

```java
private boolean isMethodEnter = false;

@Override
protected void onMethodEnter() {
    // AdviceAdapter 保证 onMethodEnter 在 super()/this() 之后调用
    // 此时插入 BEFORE 事件代码是安全的
    getCodeLock().lock(() -> {
        // ... 织入 Spy.spyMethodOnBefore 调用 ...
    });
    isMethodEnter = true;  // 标记方法体已进入
}

@Override
public void visitLineNumber(int lineNumber, Label label) {
    if (isMethodEnter && isLineEnable) {  // ★ 只在方法体内才织入 LINE 事件
        // ... 织入 Spy.spyMethodOnLine 调用 ...
    }
    super.visitLineNumber(lineNumber, label);
}
```

### 5.6 ExceptionTable 重排序

CALL_THROWS 事件需要在子方法调用周围包一层 try-catch。这些 try-catch 必须在 Exception Table 中排在前面（高优先级），否则外层的 catch 可能先捕获异常。

```java
// ReWriteAdapter 内部
private final ArrayList<AsmTryCatchBlock> asmTryCatchBlocks = new ArrayList<>();

@Override
public void visitTryCatchBlock(Label start, Label end, Label handler, String type) {
    asmTryCatchBlocks.add(new AsmTryCatchBlock(start, end, handler, type));
    // ★ 不立即调用 super，而是缓存起来
}

@Override
public void visitEnd() {
    // ★ 在方法结束时统一输出，保证 CALL 的 try-catch 排在前面
    for (AsmTryCatchBlock tcb : asmTryCatchBlocks) {
        super.visitTryCatchBlock(tcb.start, tcb.end, tcb.handler, tcb.type);
    }
    super.visitEnd();
}
```

### 5.7 `getCommonSuperClass` 重写

ASM 的 `ClassWriter` 在 `COMPUTE_FRAMES` 模式下需要计算两个类的公共父类。默认实现用 `Class.forName()`，会导致类加载。如果目标类还没加载（或者在不同 ClassLoader 中），就会报错。

```java
// EventEnhancer.createClassWriter()
return new ClassWriter(cr, COMPUTE_FRAMES | COMPUTE_MAXS) {
    @Override
    protected String getCommonSuperClass(String type1, String type2) {
        // ★ 使用目标类的 ClassLoader 来计算
        return AsmUtils.getCommonSuperClass(type1, type2, targetClassLoader);
    }
};
```

---

## 六、事件驱动模型——九种事件与分发机制

### 6.1 九种事件一张图

```
方法调用开始
  │
  ▼
BEFORE ─────────────────────────────────────────┐
  │                                              │
  ▼                                              │
  原方法体执行                                    │ 抛出 ProcessControlException
  │                                              │
  ├── LINE (每经过一行代码)                       │
  │                                              │
  ├── CALL_BEFORE → 子方法调用 → CALL_RETURN      │
  │                            └→ CALL_THROWS    │
  │                                              │
  ▼                                              ▼
RETURN (正常返回)                          IMMEDIATELY_RETURN（补偿事件）
  或                                       IMMEDIATELY_THROWS（补偿事件）
THROWS (异常返回)
```

### 6.2 事件类继承体系

```
Event (abstract)
  │
  ├── InvokeEvent (abstract)
  │     │ 共有字段: processId, invokeId
  │     │
  │     ├── BeforeEvent
  │     │     字段: javaClassLoader, javaClassName, javaMethodName,
  │     │           javaMethodDesc, target, argumentArray
  │     │     ★ 最重要的事件，包含了方法调用的完整上下文
  │     │
  │     ├── ReturnEvent
  │     │     字段: object (返回值)
  │     │
  │     ├── ThrowsEvent
  │     │     字段: throwable (异常对象)
  │     │
  │     ├── ImmediatelyReturnEvent (继承 ReturnEvent)
  │     │     流程控制触发立即返回后的补偿事件
  │     │
  │     └── ImmediatelyThrowsEvent (继承 ThrowsEvent)
  │           流程控制触发立即抛异常后的补偿事件
  │
  ├── LineEvent
  │     字段: lineNumber
  │
  ├── CallBeforeEvent
  │     字段: lineNumber, owner, name, desc (被调用的方法信息)
  │
  ├── CallReturnEvent
  │     (无额外字段)
  │
  └── CallThrowsEvent
        字段: throwException (异常类名字符串)
```

### 6.3 processId 和 invokeId——理解嵌套调用

| 概念 | 含义 | 生命周期 |
|------|------|---------|
| **processId** | 一次完整调用链的标识 | 等于栈底的 invokeId |
| **invokeId** | 每次 BEFORE 事件时自增生成 | 存在 ThreadLocal 栈中 |

```
线程 T1:

A() 调用 → BEFORE: pushInvokeId(1001), processId=1001
  │
  ├── B() 调用 → BEFORE: pushInvokeId(1002), processId=1001(不变)
  │   │
  │   └── B() 返回 → RETURN: popInvokeId()=1002
  │
  ├── C() 调用 → BEFORE: pushInvokeId(1003), processId=1001(不变)
  │   │
  │   └── C() 异常 → THROWS: popInvokeId()=1003
  │
  └── A() 返回 → RETURN: popInvokeId()=1001, 栈空 → 清理 ThreadLocal
```

> **面试口述**：「processId 标识一整棵调用树，invokeId 标识树中的每个节点。用 ThreadLocal 栈维护嵌套关系，push 对应 BEFORE，pop 对应 RETURN/THROWS。栈空时自动清理 ThreadLocal 避免泄漏。」

### 6.4 事件分发全流程（以 BEFORE 为例）

```java
// 1. 字节码调用 Spy
Spy.spyMethodOnBefore(args, namespace, listenerId, ...)
    │
    ▼
// 2. SelfCallBarrier 防递归检查
if (selfCallBarrier.isEnter(thread)) return Ret.RET_NONE;
Node node = selfCallBarrier.enter(thread);
    │
    ▼
// 3. 找到对应 namespace 的 SpyHandler
SpyHandler handler = namespaceSpyHandlerMap.get(namespace);
    │
    ▼
// 4. EventListenerHandler.handleOnBefore()
//    a) SandboxProtector 检查（守护区内不处理）
if (SandboxProtector.instance.isInProtecting()) return Ret.RET_NONE;
//    b) 找到 EventProcessor
EventProcessor processor = mappingOfEventProcessor.get(listenerId);
if (processor == null) return Ret.RET_NONE;  // 未激活
//    c) 获取 ThreadLocal 的 Process 对象
Process process = processor.processRef.get();
if (process.isIgnoreProcess()) return Ret.RET_NONE;  // 已被标记忽略
//    d) 生成 invokeId，压栈
int invokeId = invokeIdSequencer.getAndIncrement();
process.pushInvokeId(invokeId);
//    e) 用 SingleEventFactory 复用事件对象
BeforeEvent event = process.getEventFactory().makeBeforeEvent(...);
    │
    ▼
// 5. handleEvent()
//    a) 检查事件类型是否在订阅列表中
if (!contains(processor.eventTypes, event.type)) return Ret.RET_NONE;
//    b) 调用用户的 EventListener
try {
    listener.onEvent(event);
    return Ret.RET_NONE;  // 正常处理，继续执行
} catch (ProcessControlException pce) {
    // c) 处理流程控制异常
    return pce.getState() == RETURN_IMMEDIATELY 
        ? Ret.newInstanceForReturn(pce.getRespond())
        : Ret.newInstanceForThrows(pce.getRespond());
}
    │
    ▼
// 6. 归还事件对象（清空引用字段）
process.getEventFactory().returnEvent(event);
```

### 6.5 补偿事件机制

当模块在处理 BEFORE 事件时触发了 `ProcessControlException.throwReturnImmediately(value)`，原方法不会执行，自然也不会有 RETURN 事件。但如果模块还订阅了 IMMEDIATELY_RETURN 事件，框架会**补偿**一个 `ImmediatelyReturnEvent`：

```java
// EventListenerHandler.compensateProcessControlEvent()
if (pce.getState() == RETURN_IMMEDIATELY 
    && contains(processor.eventTypes, IMMEDIATELY_RETURN)) {
    Event compensateEvent = eventFactory.makeImmediatelyReturnEvent(processId, invokeId, pce.getRespond());
    processor.listener.onEvent(compensateEvent);  // 通知模块："你的立即返回已生效"
}
```

> **用途**：一些模块需要在"最终结果确定后"做收尾工作（比如记录耗时、写日志），无论是正常返回还是被拦截返回都需要。补偿事件就是为这种场景设计的。

---

## 七、流程控制——改变目标方法执行流向

### 7.1 `ProcessControlException`——用异常传递控制指令

```java
// 这个类有一个精妙的设计：
public final class ProcessControlException extends Exception {
    
    @Override
    public Throwable fillInStackTrace() {
        return null;  // ★ 不填充堆栈！性能优化
    }
}
```

> **为什么 `fillInStackTrace()` 返回 null？**  
> Java 创建异常对象时默认会填充调用栈（非常耗性能）。`ProcessControlException` 不是真正的异常，只是个"控制信号"，不需要堆栈信息。这个优化在高频调用场景下至关重要。

### 7.2 三种控制方式

```java
// 在 onEvent(BeforeEvent) 中：

// ① 立即返回指定值（原方法不执行）
ProcessControlException.throwReturnImmediately("mocked result");

// ② 立即抛出指定异常（原方法不执行）
ProcessControlException.throwThrowsImmediately(new RuntimeException("blocked"));

// ③ 立即返回 + 忽略后续所有事件
ProcessControlException.throwReturnImmediately("mocked", true);  // 第二参数=true
// → 当前调用链中后续的所有 BEFORE/RETURN/THROWS 事件都不再触发
// → 适用于"快速熔断"场景
```

### 7.3 从 API 到字节码的完整路径（五步闭环）

```
步骤1: 模块代码
  listener.onEvent(beforeEvent) → throw ProcessControlException(RETURN, "mock")

步骤2: EventListenerHandler.handleEvent()
  catch(ProcessControlException pce) → return Spy.Ret(state=1, respond="mock")

步骤3: Spy.spyMethodOnBefore() 返回 Ret

步骤4: 回到增强后的字节码
  Ret ret = Spy.spyMethodOnBefore(...);

步骤5: processControl 字节码检查 ret.state
  state == 1 → GETFIELD respond → unbox → ARETURN "mock"  ← 原方法体被跳过！
```

### 7.4 堆栈对齐——BEFORE 中立即返回的特殊处理

正常流程：BEFORE push → 方法体执行 → RETURN pop。  
如果在 BEFORE 中立即返回：BEFORE push → **直接返回，不会有 RETURN 事件** → 没有 pop！

```java
// handleEvent() 中的堆栈对齐逻辑
case RETURN_IMMEDIATELY: {
    if (event.type == Event.Type.BEFORE) {
        process.popInvokeId();  // ★ 主动 pop，保持堆栈平衡
    }
    return Spy.Ret.newInstanceForReturn(pce.getRespond());
}
```

### 7.5 ImmediatelyException 标记——防止异常被二次处理

在非 THROWS 事件中触发了"立即抛异常"：

```java
case THROWS_IMMEDIATELY: {
    if (event.type != Event.Type.THROWS) {
        process.markExceptionFromImmediately();  // 标记：这个异常是 Sandbox 制造的
    }
}
```

下一次 `handleOnEnd` 遇到 THROWS 事件时检查标记：

```java
boolean isExceptionFromImmediately = !isReturn && process.rollingIsExceptionFromImmediately();
if (isExceptionFromImmediately) {
    return newInstanceForThrows((Throwable) object);  // 直接重新抛出，不调 listener
}
```

> **为什么需要这个？** 因为"立即抛异常"后，异常会沿着调用栈传播，可能被增强方法的 try-catch 捕获，触发 THROWS 事件。如果不标记，同一个异常会被 listener 处理两次。

---

## 八、模块化 SPI 与生命周期管理

### 8.1 一个完整的模块长什么样？

```java
@MetaInfServices(Module.class)                     // 自动生成 META-INF/services 文件
@Information(
    id = "my-data-collector",                       // 全局唯一 ID
    mode = {Information.Mode.AGENT, Information.Mode.ATTACH},
    isActiveOnLoad = true,                          // 加载后自动激活
    version = "1.0.0",
    author = "zhangsan"
)
public class MyDataCollectorModule implements Module, ModuleLifecycle, LoadCompleted {

    @Resource
    private ModuleEventWatcher watcher;             // 注入事件观察者

    @Resource
    private ModuleController controller;            // 注入模块控制器

    @Resource
    private LoadedClassDataSource classDataSource;  // 注入已加载类数据源

    @Override
    public void onLoad() throws Throwable {
        // 模块加载时执行，注册增强规则
    }

    @Override
    public void loadCompleted() {
        // 所有模块加载完毕后执行，可以安全引用其他模块
    }

    @Override
    public void onActive() throws Throwable {
        // 模块激活时执行
    }

    @Override
    public void onFrozen() throws Throwable {
        // 模块冻结时执行
    }

    @Override
    public void onUnload() throws Throwable {
        // 模块卸载时执行，释放资源
    }

    @Command("collect")  // 暴露 HTTP 接口
    public void collect(HttpServletRequest req, HttpServletResponse resp) {
        // 通过 HTTP 触发采集逻辑
    }
}
```

### 8.2 模块发现与加载流程

```
DefaultCoreModuleManager.reset()
  │
  ▼ unloadAll()  → 卸载所有已加载模块
  │
  ▼ 扫描模块目录（system_module + user_module）
  │
  ▼ ModuleLibLoader.load(moduleLibDir)
    │
    ▼ 列出目录下所有 *.jar 文件，按文件名排序
    │
    ▼ 对每个 JAR：
      ModuleJarLoader.load(moduleJarFile)
        │
        ▼ new ModuleJarClassLoader(moduleJarFile)  ← 独立 ClassLoader
        │
        ▼ ServiceLoader.load(Module.class, moduleClassLoader)  ← JDK SPI
        │
        ▼ 遍历发现的 Module 实现类：
          │ ① 检查 @Information 注解是否存在
          │ ② 检查 id 是否非空
          │ ③ 检查 mode 是否匹配当前启动模式（AGENT/ATTACH）
          │ ④ 调用 providerManager.loading() 走 Provider SPI 扩展
          │ ⑤ 回调 DefaultCoreModuleManager.load()
          │
          ▼ load(uniqueId, module, jarFile, classLoader)
            │ ① new CoreModule(uniqueId, jarFile, classLoader, module)
            │ ② injectResourceOnLoadIfNecessary()  ← @Resource 注入
            │ ③ callAndFireModuleLifeCycle(MODULE_LOAD)  ← onLoad()
            │ ④ markLoaded(true)
            │ ⑤ markActiveOnLoadIfNecessary()  ← 根据注解决定是否自动 active
            │ ⑥ 注册到 loadedModuleBOMap
            │ ⑦ callAndFireModuleLifeCycle(MODULE_LOAD_COMPLETED)  ← loadCompleted()
```

### 8.3 `@Resource` 注入——IoC 容器的极简实现

```java
// DefaultCoreModuleManager.injectResourceOnLoadIfNecessary()
for (Field field : FieldUtils.getFieldsWithAnnotation(module.getClass(), Resource.class)) {
    Class<?> type = field.getType();

    if (ModuleEventWatcher.class.isAssignableFrom(type)) {
        // 包装在 SandboxProtector.protectProxy() 中（守护区保护）
        ModuleEventWatcher watcher = SandboxProtector.instance.protectProxy(
            ModuleEventWatcher.class,
            new DefaultModuleEventWatcher(inst, classDataSource, coreModule, ...)
        );
        writeField(field, module, watcher, true);  // 反射注入
    }
    else if (ModuleController.class.isAssignableFrom(type)) {
        writeField(field, module, new DefaultModuleController(coreModule, this), true);
    }
    else if (LoadedClassDataSource.class.isAssignableFrom(type)) {
        writeField(field, module, classDataSource, true);
    }
    // ... ConfigInfo, ModuleManager, EventMonitor
}
```

> **关键细节**：注入的 `ModuleEventWatcher` 被 `SandboxProtector.protectProxy()` 包了一层代理。这样当 watcher 执行操作时（比如 retransform 类），会自动进入**守护区**，该区域内产生的事件会被忽略，防止死循环。

### 8.4 生命周期状态机

```
                load()                        active()
JAR 发现  ────────────→  [LOADED/FROZEN]  ─────────────→  [ACTIVATED]
                              │                                │
                              │     isActiveOnLoad=true        │
                              │     ──────────────→            │
                              │                                │
                              │           frozen()            │
                              │     ←────────────────         │
                              ▼                                ▼
                         [FROZEN]  ←────────────────  [FROZEN]
                              │
                              │ unload()
                              ▼
                         [UNLOADED]
                         (ClassLoader 关闭, GC 回收)
```

### 8.5 active/frozen 与事件分发的解耦——精妙设计

| 操作 | 对字节码的影响 | 对事件分发的影响 |
|------|--------------|-----------------|
| `watch()` | 注册 ClassFileTransformer + retransform | 如果模块已 active → 立即注册 listener |
| `active()` | 无 | 对所有 transformer 注册 listener |
| `frozen()` | 无 | 对所有 transformer 移除 listener |
| `delete(watchId)` | 移除 transformer + retransform（还原字节码） | 移除 listener |
| `unload()` | frozen + delete 所有 watch + 关闭 ClassLoader | 移除所有 listener |

> **面试口述**：「字节码增强和事件分发是解耦的。watch 负责改字节码，active/frozen 控制事件开关。就像安装了监控摄像头但可以随时关闭/开启。frozen 时字节码不变（摄像头在），但事件不分发（没人看监控）。」

---

## 九、性能优化——Unsafe 事件对象池化

### 9.1 问题：高频事件的 GC 压力

每次被增强的方法调用都会产生至少 2 个事件（BEFORE + RETURN/THROWS）。如果被增强的方法 QPS 是 10 万，每秒就要创建 20 万个 Event 对象。这些对象生命周期极短（用完就丢），会给 Young GC 带来巨大压力。

### 9.2 解决方案：ThreadLocal + 对象复用 + Unsafe 写 final 字段

```java
class SingleEventFactory {
    // 每种事件类型只有一个实例（ThreadLocal 粒度，无竞争）
    private BeforeEvent beforeEvent = null;
    private ReturnEvent returnEvent = null;
    private ThrowsEvent throwsEvent = null;
    // ... 共 9 种

    public BeforeEvent makeBeforeEvent(int processId, int invokeId, 
            ClassLoader cl, String className, ...) {
        // 惰性创建：第一次调用才 new
        if (null == beforeEvent) {
            beforeEvent = new BeforeEvent(-1, -1, null, null, null, null, null, null);
        }
        // 后续调用直接用 Unsafe 覆盖字段值
        unsafe.putInt(beforeEvent, processIdOffset, processId);
        unsafe.putInt(beforeEvent, invokeIdOffset, invokeId);
        unsafe.putObject(beforeEvent, classLoaderOffset, cl);
        unsafe.putObject(beforeEvent, classNameOffset, className);
        // ... 其他字段
        return beforeEvent;  // 返回同一个对象
    }
}
```

### 9.3 为什么用 Unsafe 而不是 setter？

因为事件对象的 API 字段是 `public final` 的：

```java
public class BeforeEvent extends InvokeEvent {
    public final ClassLoader javaClassLoader;  // ← final！
    public final String javaClassName;          // ← final！
    public final Object[] argumentArray;        // ← final！
}
```

对外暴露 `final` 字段保证 API 的不可变性（模块不能改 Event 字段），但内部用 Unsafe 绕过 final 约束来复用对象。

> **面试口述**：「这是一个典型的"对外不可变、对内可复用"的设计。public final 保证了 API 层的安全性，Unsafe 保证了运行时的性能。用 ThreadLocal 保证了线程安全（每个线程独享一套事件对象，无需加锁）。」

### 9.4 事件归还——防内存泄漏

```java
public void returnEvent(Event event) {
    switch (event.type) {
        case BEFORE:
            unsafe.putObject(event, targetFieldOffset, null);       // ★ 清空 this 引用
            unsafe.putObject(event, argumentArrayFieldOffset, null); // ★ 清空参数数组
            break;
        case THROWS:
        case IMMEDIATELY_THROWS:
            throwableField.set(event, null);  // 清空异常引用（#130 修复，用反射代替 Unsafe）
            break;
        case RETURN:
        case IMMEDIATELY_RETURN:
            objectField.set(event, null);     // 清空返回值引用
            break;
    }
}
```

> **为什么 THROWS/RETURN 不用 Unsafe 了？**  
> 这是 issue #130 的修复。因为 `ImmediatelyThrowsEvent` 继承自 `ThrowsEvent`，`ImmediatelyReturnEvent` 继承自 `ReturnEvent`，子类的 `throwable`/`object` 字段 offset 与父类不同。用 Unsafe 的固定 offset 会写错位置。改用反射的 `Field.set()` 更安全。

---

## 十、并发安全设计

### 10.1 `SelfCallBarrier`——防递归屏障

**问题场景**：
```
用户方法 A() 被增强 → 调用 Spy → Spy 调 EventListenerHandler → Handler 内部逻辑
调用了 logger.info() → logger 也被增强了 → 又调 Spy → Spy 又调 Handler → ...
→ 无限递归 → StackOverflowError
```

**解决方案**：在 Spy 入口处检查"当前线程是否已经在处理中"：

```java
// Spy.spyMethodOnBefore()
public static Ret spyMethodOnBefore(...) {
    Thread thread = Thread.currentThread();
    if (selfCallBarrier.isEnter(thread)) {
        return Ret.RET_NONE;                     // ★ 已经在处理了，直接放行
    }
    Node node = selfCallBarrier.enter(thread);   // 标记"我进来了"
    try {
        return spyHandler.handleOnBefore(...);    // 处理事件
    } finally {
        selfCallBarrier.exit(thread, node);       // 标记"我出去了"
    }
}
```

**为什么不用 ThreadLocal？**

`SelfCallBarrier` 用了 512 桶 + 分段锁 + 链表的自定义实现：

```java
class SelfCallBarrier {
    static final int THREAD_LOCAL_ARRAY_LENGTH = 512;
    final Node[] nodeArray = new Node[512];  // 512 个桶，每个桶是链表头

    boolean isEnter(Thread thread) {
        Node top = nodeArray[abs(thread.hashCode()) % 512];
        top.lock.lock();  // 桶级别的锁
        try {
            Node node = top;
            while (node.next != null) {
                node = node.next;
                if (thread == node.thread) return true;  // 发现当前线程
            }
            return false;
        } finally {
            top.lock.unlock();
        }
    }
}
```

不用 ThreadLocal 的原因：
1. Spy 在 **BootstrapClassLoader** 中，需要尽量少依赖 JDK 高级特性
2. 512 桶分段锁的设计在**高并发**下性能更可控
3. 通过 `thread.hashCode()` 分桶，**锁粒度细**（平均每个锁只保护少量线程）
4. 不存在 ThreadLocal 在某些自定义 ClassLoader 下的兼容性问题

### 10.2 `SandboxProtector`——守护区保护

用 JDK 动态代理包装核心接口，自动进入/退出守护区：

```java
// SandboxProtector.protectProxy()
public <T> T protectProxy(Class<T> interfaceClass, T target) {
    return (T) Proxy.newProxyInstance(getClass().getClassLoader(),
        new Class<?>[]{interfaceClass},
        (proxy, method, args) -> {
            enterProtecting();        // 引用计数 +1
            try {
                return method.invoke(target, args);
            } finally {
                exitProtecting();     // 引用计数 -1
            }
        });
}

// 引用计数实现（支持嵌套）
private final ThreadLocal<AtomicInteger> isInProtectingThreadLocal 
    = ThreadLocal.withInitial(() -> new AtomicInteger(0));

public boolean isInProtecting() {
    return isInProtectingThreadLocal.get().get() > 0;
}
```

> **使用场景**：当 Sandbox 执行 `retransformClasses()` 时，transform 过程中可能触发被增强方法的 BEFORE 事件。进入守护区后，`EventListenerHandler` 检测到 `isInProtecting()` 就直接跳过事件处理。

### 10.3 并发机制汇总

| 机制 | 使用位置 | 实现方式 | 设计原因 |
|------|---------|---------|---------|
| `ConcurrentHashMap` | Spy handler 映射、EventProcessor 映射 | JDK 并发容器 | 读多写少，性能好 |
| `AtomicInteger` | 全局序列号、invokeId 生成 | CAS 无锁 | 高并发无竞争自增 |
| `synchronized` | SandboxClassLoader.loadClass、AgentLauncher | JVM 内置锁 | 类加载天然需要同步 |
| `ThreadLocal` | EventProcessor.Process | 线程隔离 | invokeId 栈 + 事件工厂，零竞争 |
| `ReentrantLock` | SelfCallBarrier 每桶一锁 | 分段锁 | 512 桶降低竞争 |
| `ReentrantReadWriteLock` | ObjectIDs | 读写分离 | 读多（getObject）写少（identity） |
| `ThreadUnsafeGaStack` | invokeId 堆栈 | 故意不加锁 | ThreadLocal 保证单线程访问 |
| `JDK Proxy` | SandboxProtector | 动态代理 + 引用计数 | 自动进入/退出守护区 |

---

## 十一、Namespace 多租户隔离

### 11.1 设计目标

同一个 JVM 中可以运行**多个独立的沙箱实例**（不同业务团队各用各的），互不干扰。

### 11.2 各层隔离方式

| 层级 | 隔离手段 | 类比 |
|------|---------|------|
| Agent 层 | `Map<namespace, SandboxClassLoader>` | 每个团队一个独立机房 |
| Spy 层 | `ConcurrentHashMap<namespace, SpyHandler>` | 每个团队一个调度中心 |
| 字节码层 | namespace 编码到每次 Spy 调用参数中 | 每个监控画面标注了归属团队 |
| HTTP 层 | Jetty context path: `/sandbox/{namespace}/...` | 每个团队一个管理后台 URL |
| Native 层 | nativePrefix 包含 namespace | 每个团队的代理方法名不冲突 |

### 11.3 全局序列号——跨 namespace 不冲突

```java
// Spy.java
private static final AtomicInteger sequenceRef = new AtomicInteger(1000);

public static int nextSequence() {
    return sequenceRef.getAndIncrement();  // 全局唯一，跨 namespace
}
```

> **为什么需要全局唯一？** 同一个类可能被多个 namespace 的 transformer 同时增强。字节码中的 `listenerId` 是硬编码的，如果两个 namespace 产生了相同的 ID，事件会被错误地分发到错误的 handler。

---

## 十二、Native 方法增强策略

### 12.1 Native 方法的难题

Native 方法（如 `System.arraycopy`）没有 Java 字节码体，ASM 无法直接织入事件代码。

### 12.2 Sandbox 的巧妙方案（三步转换）

```
原始：
  public native int foo(String s);

增强后：
  ┌──────────────────────────────────────────────────┐
  │ // 步骤1：原方法变为普通 Java 方法                   │
  │ public int foo(String s) {                        │
  │     Ret ret = Spy.spyMethodOnBefore(args, ...);   │
  │     // processControl(ret)                         │
  │     int result = $$SANDBOX$default$1$foo(s);      │ ← 调用代理 native
  │     ret = Spy.spyMethodOnReturn(result, ...);     │
  │     // processControl(ret)                         │
  │     return result;                                 │
  │     // try-catch → Spy.spyMethodOnThrows           │
  │ }                                                  │
  │                                                    │
  │ // 步骤2：新增代理 native 方法                       │
  │ private native int $$SANDBOX$default$1$foo(String s);│
  └──────────────────────────────────────────────────┘
  
  // 步骤3：告诉 JVM native 方法前缀
  inst.setNativeMethodPrefix(transformer, "$$SANDBOX$default$1$");
  // → JVM 查找 $$SANDBOX$default$1$foo 的 JNI 实现时
  //   会自动尝试去掉前缀，使用 foo 的原始本地绑定
```

> **面试口述**：「JVM-Sandbox 对 native 方法的增强方案是：先去掉 native 修饰符，把原方法变成普通 Java 方法并插入 AOP 代码；然后新增一个带前缀的 private native 代理方法；最后通过 Instrumentation 的 setNativeMethodPrefix API 告诉 JVM：查找代理方法的 JNI 实现时，自动去掉前缀匹配原始的本地绑定。」

### 12.3 nativePrefix 的格式

```java
// SandboxClassFileTransformer 构造时
this.nativePrefix = String.format("%s$%s$%s", SANDBOX_SPECIAL_PREFIX, namespace, watchId);
// 例如：$$SANDBOX$$default$42
```

包含 namespace 和 watchId，确保不同 namespace 和不同 watch 的代理方法名不冲突。

---

## 十三、HTTP 管控体系

### 13.1 Jetty 内嵌服务器

`JettyCoreServer` 在 `bind()` 时启动 Jetty 8.1.2，注册两个 Servlet：

```
URL 格式：http://{ip}:{port}/sandbox/{namespace}/module/http/{moduleId}/{command}

示例：
  http://localhost:12580/sandbox/default/module/http/sandbox-module-mgr/list
  http://localhost:12580/sandbox/default/module/http/my-module/collect
```

### 13.2 `ModuleHttpServlet`——请求路由

```java
// ModuleHttpServlet.service()
// ① 从 URL 解析 moduleId
String moduleId = parseUniqueId(pathInfo);  // 取第一段路径

// ② 加载模块
CoreModule module = coreModuleManager.get(moduleId);

// ③ 匹配 @Command 或 @Http 注解方法
Method method = matchingModuleMethod(path, httpMethod, moduleId, module.getClass());

// ④ 设置 TCCL 为模块的 ClassLoader（保证模块内 ServiceLoader 等能正确工作）
Thread.currentThread().setContextClassLoader(module.getLoader());

// ⑤ 反射调用模块方法
method.invoke(module, request, response);
```

### 13.3 `@Command` 注解——注册 HTTP 端点

```java
@Information(id = "sandbox-module-mgr")
public class ModuleMgrModule implements Module {
    @Command("list")    // → /sandbox-module-mgr/list
    public void list(HttpServletRequest req, HttpServletResponse resp) { ... }

    @Command("flush")   // → /sandbox-module-mgr/flush
    public void flush(HttpServletRequest req, HttpServletResponse resp) { ... }

    @Command("reset")   // → /sandbox-module-mgr/reset
    public void reset(HttpServletRequest req, HttpServletResponse resp) { ... }
}
```

### 13.4 内置管理模块一览

| 模块 ID | 命令 | 功能 | 使用场景 |
|---------|------|------|---------|
| `sandbox-module-mgr` | `list` | 列出所有模块及其状态 | 查看哪些模块在运行 |
| `sandbox-module-mgr` | `flush` | 强制刷新单个模块 | 更新模块 JAR 后热加载 |
| `sandbox-module-mgr` | `reset` | 重置所有模块（全部卸载+重载） | 完整重启沙箱功能 |
| `sandbox-module-mgr` | `active` | 激活指定模块 | 开启事件分发 |
| `sandbox-module-mgr` | `frozen` | 冻结指定模块 | 暂停事件分发（不改字节码） |
| `sandbox-control` | `shutdown` | 关闭沙箱 | 完全卸载沙箱 |
| `sandbox-info` | `version` | 版本信息 | 查看版本号 |

---

## 十四、高层 API——EventWatchBuilder 与 AdviceListener

### 14.1 为什么需要高层 API？

底层的 `Filter` + `EventListener` 很强大但使用门槛高：
- 需要手动实现 `Filter` 的匹配逻辑
- `EventListener.onEvent()` 收到的是原始 `Event` 对象，需要自己区分类型、取参数
- 流程控制需要手动抛 `ProcessControlException`

高层 API `EventWatchBuilder` + `AdviceListener` 大幅降低了使用成本。

### 14.2 `EventWatchBuilder`——链式 DSL 构建过滤规则

```java
// 使用示例
new EventWatchBuilder(watcher)
    .onClass("com.example.UserService")           // 匹配类名
        .includeSubClasses()                       // 包含子类
    .onBehavior("createUser")                      // 匹配方法名
        .withParameterTypes("java.lang.String")    // 匹配参数类型
    .onWatch(new AdviceListener() {                // 注册监听器
        @Override
        protected void before(Advice advice) {
            String name = (String) advice.getParameterArray()[0];
            // 采集入参
        }
        @Override
        protected void afterReturning(Advice advice) {
            Object result = advice.getReturnObj();
            // 采集返回值
        }
        @Override
        protected void afterThrowing(Advice advice) {
            Throwable t = advice.getThrowable();
            // 采集异常
        }
    });
```

### 14.3 `AdviceListener`——面向切面的回调

| 方法 | 对应底层事件 | 参数 |
|------|-------------|------|
| `before(Advice)` | BEFORE | 入参、this、ClassLoader 等 |
| `afterReturning(Advice)` | RETURN | 返回值 |
| `afterThrowing(Advice)` | THROWS | 异常对象 |
| `after(Advice)` | RETURN 或 THROWS | 最终通知 |
| `beforeCall(Advice, ...)` | CALL_BEFORE | 子调用信息 |
| `afterCallReturning(Advice, ...)` | CALL_RETURN | 子调用返回 |
| `afterCallThrowing(Advice, ...)` | CALL_THROWS | 子调用异常 |
| `beforeLine(Advice, int)` | LINE | 行号 |

`Advice` 对象封装了 `BeforeEvent` 的关键信息，并提供了便利方法：

```java
advice.getParameterArray()           // 获取入参数组
advice.changeParameter(0, newValue)  // 修改入参
advice.getReturnObj()                // 获取返回值
advice.getThrowable()                // 获取异常
advice.getBehavior()                 // 获取方法信息
advice.getTarget()                   // 获取 this
advice.attach(myObj)                 // 附加自定义数据（跨 before/after 传递）
```

> **面试口述**：「EventWatchBuilder 提供了链式 DSL 来替代原始 Filter，AdviceListener 把 9 种底层事件映射为 Spring AOP 风格的 before/afterReturning/afterThrowing 回调，大幅降低了模块开发门槛。」

---

## 十五、异步线程与上下文传递

### 15.1 先搞清一个问题：Sandbox 的上下文绑定在哪里？

Sandbox 的事件处理有**三层上下文**，全部绑定在 **ThreadLocal** 上：

```
┌───────────────────────────────────────────────────────────┐
│  第一层：EventProcessor.Process（Core 层）                 │
│  位置：EventProcessor.processRef = ThreadLocal<Process>    │
│  内容：invokeId 栈、SingleEventFactory、ignoreProcess 标记  │
│  作用：跟踪方法嵌套调用的 processId/invokeId 配对           │
├───────────────────────────────────────────────────────────┤
│  第二层：AdviceAdapterListener.OpStack（API 层）           │
│  位置：opStackRef = ThreadLocal<OpStack>                   │
│  内容：Advice 对象栈、top/parent 链路、attachment 附件      │
│  作用：把原始 Event 翻译成高层的 Advice，维护调用链          │
├───────────────────────────────────────────────────────────┤
│  第三层：SelfCallBarrier（Spy 层）                         │
│  位置：Spy 中的 512 桶链表                                  │
│  内容：当前线程是否正在处理事件                               │
│  作用：防递归                                              │
└───────────────────────────────────────────────────────────┘
```

**关键结论：所有上下文都绑定在当前线程上。** 这意味着——

### 15.2 异步线程会发生什么？（用具体例子说明）

假设你增强了 `OrderService.createOrder()`，想记录它的入参和返回值：

```java
public class OrderService {
    public Order createOrder(String userId) {
        // ... 业务逻辑 ...
        return order;
    }
}
```

**同步调用没问题**：

```
线程 T1:
  createOrder("user-1") 
    → BEFORE: T1 的 ThreadLocal 里 push invokeId=1001
    → 方法执行
    → RETURN: T1 的 ThreadLocal 里 pop invokeId=1001 ✅ 配对成功
```

**但如果业务代码里有异步**：

```java
public Order createOrder(String userId) {
    CompletableFuture.runAsync(() -> {
        // 异步线程 T2 里执行
        auditService.log(userId);   // 如果 auditService.log 也被增强了
    });
    return order;
}
```

```
线程 T1:
  createOrder() → BEFORE: push invokeId=1001 到 T1 的 ThreadLocal

线程 T2 (异步):
  auditService.log() → BEFORE: push invokeId=1002 到 T2 的 ThreadLocal
                                                       ↑
                    T2 有自己的 ThreadLocal，里面是空的！
                    所以 T2 的 processId = 1002（不是 1001）
                    T1 和 T2 的调用链是断开的！
```

**结论：Sandbox 原生不支持跨线程的上下文自动传递。** 异步线程里触发的事件有自己独立的 processId，和父线程的调用链没有关联。

### 15.3 为什么 Sandbox 不做跨线程传递？

这是**有意为之**的设计决策，不是 bug：

| 原因 | 说明 |
|------|------|
| **性能** | 跨线程传递需要拦截 `Thread.start()`、线程池的 `execute()`/`submit()` 等，增加大量增强点 |
| **安全** | ThreadLocal 的值如果被错误地传到了线程池的复用线程，会造成上下文"串台"（脏数据） |
| **通用性** | Java 的异步模型太多（Thread、Executor、ForkJoinPool、CompletableFuture、Reactor、Coroutine…），不可能全覆盖 |
| **职责** | Sandbox 定位是底层 AOP 框架，提供工具而不是业务策略 |

### 15.4 那实际项目中怎么解决？（三种方案）

#### 方案一：在 before 中手动传递（最常用）

在 BEFORE 事件中，把需要的上下文存到一个你自己管理的地方：

```java
// 你的 Sandbox 模块
private static final InheritableThreadLocal<Map<String, Object>> context 
    = new InheritableThreadLocal<Map<String, Object>>() {
        @Override
        protected Map<String, Object> initialValue() {
            return new HashMap<>();
        }
        @Override
        protected Map<String, Object> childValue(Map<String, Object> parent) {
            return new HashMap<>(parent);  // 子线程继承父线程的上下文
        }
    };

@Override
protected void before(Advice advice) {
    // 把需要传递的信息存进 InheritableThreadLocal
    context.get().put("traceId", generateTraceId());
    context.get().put("startTime", System.currentTimeMillis());
}

@Override
protected void afterReturning(Advice advice) {
    // 在同一线程中取出来
    String traceId = (String) context.get().get("traceId");
    long cost = System.currentTimeMillis() - (long) context.get().get("startTime");
}
```

> `InheritableThreadLocal` 会在创建**子线程**时自动将父线程的值复制过去。但注意：**对线程池无效**（线程池里的线程是复用的，不是新创建的）。

#### 方案二：拦截线程池提交点（适用于线程池场景）

增强 `ThreadPoolExecutor.execute()` 或 `ExecutorService.submit()`，在提交任务时"搭车"传递上下文：

```java
// 增强 ThreadPoolExecutor.execute(Runnable command)
@Override
protected void before(Advice advice) {
    Runnable originalTask = (Runnable) advice.getParameterArray()[0];
    
    // 捕获当前线程的上下文
    Map<String, Object> snapshot = captureCurrentContext();
    
    // 把原始任务包装一层，在执行时恢复上下文
    Runnable wrappedTask = () -> {
        restoreContext(snapshot);
        try {
            originalTask.run();
        } finally {
            clearContext();
        }
    };
    
    // 替换提交的任务
    advice.changeParameter(0, wrappedTask);
}
```

> 这就是阿里开源的 [Transmittable ThreadLocal (TTL)](https://github.com/alibaba/transmittable-thread-local) 的核心思路。在 Sandbox 模块中可以配合 TTL 使用。

#### 方案三：用 Advice 的 attachment 在同线程内传递

Sandbox 的 `Advice` 对象提供了 `attach()`/`attachment()` 方法，可以在 `before` 和 `afterReturning`/`afterThrowing` 之间传递数据：

```java
@Override
protected void before(Advice advice) {
    // 在 before 中存数据
    advice.attach(System.currentTimeMillis());
}

@Override
protected void afterReturning(Advice advice) {
    // 在 afterReturning 中取出来
    long startTime = advice.attachment();
    long cost = System.currentTimeMillis() - startTime;
    System.out.println("方法耗时: " + cost + "ms");
}
```

> `attachment` 是绑定在 Advice 对象上的（不是 ThreadLocal），同一次方法调用的 before 和 after 共享同一个 Advice 实例。但它**只在同一线程内有效**，因为 Advice 本身是 ThreadLocal 栈里管理的。

### 15.5 Advice 调用链——同线程内的"父子关系"

虽然 Sandbox 不能跨线程传递上下文，但**同一线程内的嵌套调用**，Advice 是有父子关系的：

```java
// AdviceAdapterListener.switchEvent() BEFORE 分支的源码逻辑：
if (opStack.isEmpty()) {
    top = parent = advice;    // 栈空 → 这是顶层调用
} else {
    parent = opStack.peek().advice;   // 栈不空 → 父亲是栈顶
    top = parent.getProcessTop();     // 顶层是最早的那个
}
advice.applyBefore(top, parent);
```

```
线程 T1 中：

A() 调用 → before(adviceA)
  │         adviceA.top = adviceA      adviceA.parent = adviceA  (顶层)
  │
  ├── B() 调用 → before(adviceB)
  │              adviceB.top = adviceA  adviceB.parent = adviceA  (B的爹是A)
  │
  └── C() 调用 → before(adviceC)
                 adviceC.top = adviceA  adviceC.parent = adviceA  (C的爹也是A)
```

你可以在模块中这样用：

```java
@Override
protected void before(Advice advice) {
    if (advice.isProcessTop()) {
        // 我是顶层入口方法（比如 Controller 层）
        advice.attach("这是入口的上下文数据");
    } else {
        // 我是内层方法（比如 Service 层）
        Advice topAdvice = advice.getProcessTop();
        String data = topAdvice.attachment();  // ★ 从顶层拿到上下文！
    }
}
```

> **面试口述**：「Sandbox 的 Advice 通过 top/parent 指针维护了同线程内的调用链。你可以从任何内层方法的 Advice 通过 getProcessTop() 拿到入口方法的 Advice，从而获取入口方法 attach 的数据。但这只限于同一个线程——跨线程时 ThreadLocal 是隔离的。」

### 15.6 总结对比

| 场景 | Sandbox 原生支持？ | 解决方案 |
|------|-------------------|---------|
| 同方法内 before→after 传数据 | ✅ 支持 | `advice.attach()` / `advice.attachment()` |
| 同线程嵌套调用 A→B→C 传数据 | ✅ 支持 | `advice.getProcessTop().attachment()` |
| 父线程→新建子线程 | ⚠️ 部分 | 用 `InheritableThreadLocal` 自己维护 |
| 父线程→线程池异步任务 | ❌ 不支持 | 增强线程池提交点 + 包装 Runnable，或用 TTL |
| CompletableFuture/Reactor 等 | ❌ 不支持 | 增强对应 API 的提交点，或用 TTL Agent |

> **面试口述**：「JVM-Sandbox 的所有事件上下文（invokeId 栈、Advice 对象、事件工厂）都绑定在 ThreadLocal 上，天然不支持跨线程传递。这是有意为之——异步模型太多，框架层面没法通用解决。实际项目中，同线程内用 Advice 的 attach/attachment 和 top/parent 调用链传递数据；跨线程场景需要自己增强线程池的 execute/submit 方法，在任务提交时捕获上下文、在任务执行时恢复。阿里的 TTL 框架就是做这件事的，可以和 Sandbox 模块配合使用。」

---

## 十六、设计模式总结

| 设计模式 | 使用位置 | 具体实现 |
|---------|---------|---------|
| **桥接模式** | Spy ↔ EventListenerHandler | Spy 在 Bootstrap 中定义接口（SpyHandler），Core 在 SandboxCL 中实现 |
| **策略模式** | ClassLoader 加载策略 | Child-First / Routing / 标准委派，不同 ClassLoader 用不同策略 |
| **观察者模式** | 事件分发 | EventListener 订阅事件，EventListenerHandler 分发 |
| **工厂模式** | 事件对象创建 | SingleEventFactory，惰性创建 + Unsafe 复用 |
| **代理模式** | SandboxProtector | JDK 动态代理包装核心接口，自动进入守护区 |
| **模板方法** | AdviceAdapter | ASM 的 AdviceAdapter 定义了 onMethodEnter/onMethodExit 模板 |
| **建造者模式** | EventWatchBuilder | 链式 API 构建复杂的过滤规则 |
| **SPI/插件模式** | 模块发现 | ServiceLoader 发现 Module 实现类 |
| **责任链模式** | ModuleLoadingChain | Provider SPI 允许链式扩展模块加载流程 |
| **单例模式** | EventListenerHandler、ObjectIDs | 全局单例，线程安全 |
| **对象池模式** | SingleEventFactory | ThreadLocal 粒度的对象复用池 |

---

## 十七、面试高频问题与回答要点

### Q1: JVM-Sandbox 如何实现无侵入的数据采集？

> 「JVM-Sandbox 基于 Java Agent 和 Instrumentation API，在运行时通过 ASM 修改目标类的字节码，在方法入口/出口/异常处织入对 Spy 的静态调用。Spy 放在 BootstrapClassLoader 中保证所有类可见，它通过 namespace 路由转发事件到 SandboxClassLoader 中的 EventListenerHandler，最终分发给用户模块的 EventListener。整个过程不需要修改应用源码、不需要重新编译部署。而且 Sandbox 本身通过独立的 ClassLoader 加载，不会与应用的依赖冲突。」

### Q2: 为什么要打破双亲委派？怎么打破的？

> 「Sandbox Core 依赖了 ASM 9、Jetty 8、Guava 18 等库，如果用标准双亲委派，可能加载到应用中不同版本的同名类，导致方法找不到等错误。SandboxClassLoader 通过 Child-First 模式打破双亲委派——loadClass 时先 findClass 从自己的 JAR 查找，找不到再 super.loadClass 委托父加载器。同时 RoutingURLClassLoader 为 API 包配置了路由规则，确保 Module 等共享类型在模块和核心中是同一个 Class 对象。」

### Q3: Spy 为什么放在 BootstrapClassLoader？

> 「被增强的应用类可能由任意 ClassLoader 加载，但它们无法看到 SandboxClassLoader 中的类。解决方案是在 BootstrapClassLoader 中放一个 Spy 类——Bootstrap 是所有 ClassLoader 的祖先，对所有子加载器可见。字节码织入的调用目标指向 Spy 的静态方法，Spy 内部通过 ConcurrentHashMap 根据 namespace 转发给对应的 EventListenerHandler。包名以 java. 开头是为了兼容阿里内部只能查找 java. 包的特殊环境。」

### Q4: 如何实现方法调用的拦截和返回值替换？

> 「模块在 EventListener.onEvent() 中抛出 ProcessControlException.throwReturnImmediately(mockValue)。EventListenerHandler 捕获这个异常，构造 Spy.Ret(state=1, respond=mockValue) 返回给增强后的字节码。字节码中的 processControl 逻辑通过 GETFIELD 读取 Ret.state，用 IF_ICMPEQ 比较：state=1 时从 Ret.respond 取出值并拆箱后执行对应的 xRETURN 指令，直接跳过原方法体。整个流程控制完全在字节码级实现，没有反射和代理开销。特别要注意的是 ProcessControlException 重写了 fillInStackTrace 返回 null，不填充调用栈，高频使用也没有性能问题。」

### Q5: 事件对象为什么用 Unsafe？

> 「高频事件每秒可能触发几十万次，每次 new Event 会产生大量短生命周期对象，给 Young GC 带来压力。SingleEventFactory 通过 ThreadLocal 为每个线程保留每种事件类型的唯一实例，用 Unsafe.putObject/putInt 直接修改 final 字段来复用对象。对外 API 字段是 public final 保证不可变性，对内用 Unsafe 绕过 final 约束。用完后 returnEvent 清空引用字段防止泄漏。这是"对外不可变、对内可复用"的设计。」

### Q6: SelfCallBarrier 是什么？为什么不用 ThreadLocal？

> 「SelfCallBarrier 防止 Sandbox 处理事件时触发被增强的方法导致无限递归。实现是 512 个桶（thread.hashCode % 512 定位），每个桶一个 ReentrantLock 保护一个链表。isEnter 检查当前线程是否已在链表中，enter 插入节点，exit 删除节点。不用 ThreadLocal 是因为：一、Spy 在 BootstrapClassLoader 中需要极少的 JDK 依赖；二、512 桶分段锁在高并发下锁竞争更可控；三、避免某些自定义 ClassLoader 下 ThreadLocal 的兼容性问题。」

### Q7: 如何支持多个 Sandbox 实例共存？

> 「通过 namespace 实现多租户隔离。Agent 层每个 namespace 一个独立的 SandboxClassLoader，加载独立的 Core 实例。Spy 虽然全局唯一但通过 ConcurrentHashMap<namespace, SpyHandler> 路由。字节码织入时把 namespace 编码到 Spy 调用参数中。HTTP 通过 /sandbox/{namespace}/ 路径区分。全局 Spy.nextSequence() 使用 AtomicInteger 保证 listenerId 跨 namespace 不冲突——因为同一份字节码可能被多个 namespace 增强。」

### Q8: watch 和 active 是什么关系？

> 「watch 负责字节码增强：注册 ClassFileTransformer 并 retransform 匹配的类。active 负责事件分发：在 EventListenerHandler 中注册 listenerId 到 EventProcessor 的映射。两者解耦——字节码可以在模块 frozen 时就已经织入，但事件只在 active 后才分发。这像装了摄像头（watch）但随时可以关闭/开启监控（active/frozen）。好处是切换模块状态时不需要重新做字节码转换，开关速度极快。」

### Q9: 模块如何热加载/热卸载？

> 「热加载通过 reset 实现：先 unloadAll 卸载所有模块，然后重新扫描 JAR 目录用 ServiceLoader 发现模块。热卸载的流程是：frozen 停止事件分发 → onUnload 回调 → 从 map 移除 → delete 所有 watch（removeTransformer + retransform 还原字节码）→ 关闭 ModuleJarClassLoader。ClassLoader 回收通过 close 关闭 JAR 连接、清理 ProtectionDomain 引用链、删除临时文件来确保可被 GC。」

### Q10: 对比 JVM-Sandbox、Arthas、ByteBuddy？

> | 维度 | JVM-Sandbox | Arthas | ByteBuddy |
> |------|-------------|--------|-----------|
> | **定位** | 长期运行的无侵入 AOP 沙箱 | 临时问题诊断工具 | 字节码生成库 |
> | **使用方式** | 编写 Module 插件 + SPI | 命令行交互 | 编程 API |
> | **ClassLoader 隔离** | 完整四层隔离体系 | Arthas 自己的 ClassLoader | 无隔离机制 |
> | **流程控制** | 完整支持（改返回值/抛异常/改参数） | watch 只观察，不能改流程 | 完全自定义 |
> | **事件模型** | 9 种事件类型 | 无事件模型 | 自定义 Advice |
> | **多租户** | namespace 隔离，多实例共存 | 不支持 | 不适用 |
> | **模块热加载** | 支持，watch/active/frozen/unload | 不支持 | 不适用 |
> | **性能优化** | Unsafe 事件池化、CodeLock 等 | 较少关注性能 | 生成代码性能好 |
> | **适用场景** | 数据采集 Agent、故障注入、流量回放 | 线上问题排查 | 框架内嵌字节码生成 |

### Q11: ObjectIDs 是干什么的？为什么用 WeakHashMap + WeakReference？

> 「ObjectIDs 为 ClassLoader 等对象分配全局唯一的 int ID，这个 ID 会被硬编码到增强后的字节码中。使用 WeakHashMap 做正向映射（Object→ID）和 WeakReference 做反向映射（ID→Object），这样当 ClassLoader 被 GC 回收时，对应的映射也会自动清理，不会造成内存泄漏。读写用 ReentrantReadWriteLock 保护一致性：读操作（getObject，高频）加读锁，写操作（identity，低频）加写锁。」

### Q12: Sandbox 做数据采集 Agent 相比手动埋点有什么优势？

> 「**一、无侵入**：不需要修改业务代码，不需要重新编译部署，可以在运行时动态加载/卸载。
> **二、统一框架**：采集逻辑封装在 Module 中，通过 SPI 发现，有完善的生命周期管理。
> **三、安全隔离**：Sandbox 和模块都在独立 ClassLoader 中，依赖冲突被隔离。
> **四、动态开关**：active/frozen 可以实时开关事件采集，无需重启应用。
> **五、流量可控**：可以按需增强特定类的特定方法，精确控制采集范围。
> **六、支持故障注入**：通过 ProcessControlException 可以模拟异常、延迟、Mock 返回值，便于测试。」

---

## 附录：关键源码文件索引

| 技术点 | 关键文件 |
|--------|---------|
| Agent 入口 | `sandbox-agent/.../AgentLauncher.java` |
| SandboxClassLoader | `sandbox-agent/.../SandboxClassLoader.java` |
| Spy 间谍类 | `sandbox-spy/.../Spy.java`、`SpyHandler.java` |
| ASM 事件织入 | `sandbox-core/.../enhance/weaver/asm/EventWeaver.java` |
| 字节码重写 | `sandbox-core/.../enhance/weaver/asm/ReWriteAdapter.java` |
| 流程控制字节码 | `ReWriteAdapter.processControl()` |
| CodeLock 防自增强 | `sandbox-core/.../enhance/weaver/asm/AsmCodeLock.java` |
| CodeLock 适配器 | `sandbox-core/.../enhance/weaver/asm/CodeLockAdapter.java` |
| 事件处理器 | `sandbox-core/.../enhance/weaver/EventListenerHandler.java` |
| 事件处理单元 | `sandbox-core/.../enhance/weaver/EventProcessor.java` |
| 事件对象池化 | `sandbox-core/.../enhance/weaver/SingleEventFactory.java` |
| 事件增强器 | `sandbox-core/.../enhance/EventEnhancer.java` |
| 模块管理器 | `sandbox-core/.../manager/impl/DefaultCoreModuleManager.java` |
| 事件观察者 | `sandbox-core/.../manager/impl/DefaultModuleEventWatcher.java` |
| 类文件转换器 | `sandbox-core/.../manager/impl/SandboxClassFileTransformer.java` |
| 路由 ClassLoader | `sandbox-core/.../classloader/RoutingURLClassLoader.java` |
| 模块 ClassLoader | `sandbox-core/.../classloader/ModuleJarClassLoader.java` |
| Jetty 服务器 | `sandbox-core/.../server/jetty/JettyCoreServer.java` |
| HTTP Servlet | `sandbox-core/.../server/jetty/servlet/ModuleHttpServlet.java` |
| 守护区保护 | `sandbox-core/.../util/SandboxProtector.java` |
| 对象 ID 映射 | `sandbox-core/.../util/ObjectIDs.java` |
| 管理模块 | `sandbox-mgr-module/.../ModuleMgrModule.java` |
| 流程控制异常 | `sandbox-api/.../ProcessControlException.java` |
| AdviceListener | `sandbox-api/.../listener/ext/AdviceListener.java` |
| EventWatchBuilder | `sandbox-api/.../listener/ext/EventWatchBuilder.java` |

---

## 附录：学习路线建议

如果你想从零阅读 JVM-Sandbox 源码，建议按以下顺序：

```
第一阶段：理解骨架
  ① AgentLauncher.install()           → 看懂启动流程
  ② SandboxClassLoader.loadClass()    → 看懂 ClassLoader 隔离
  ③ Spy.spyMethodOnBefore()           → 看懂桥接机制

第二阶段：理解核心
  ④ EventWeaver.visitMethod()         → 看懂字节码增强入口
  ⑤ ReWriteAdapter.onMethodEnter()    → 看懂 BEFORE 事件织入
  ⑥ ReWriteAdapter.processControl()   → 看懂流程控制字节码
  ⑦ EventListenerHandler.handleOnBefore() → 看懂事件分发

第三阶段：理解生态
  ⑧ DefaultCoreModuleManager.load()   → 看懂模块加载
  ⑨ DefaultModuleEventWatcher.watch() → 看懂 watch 注册
  ⑩ SingleEventFactory                → 看懂性能优化

第四阶段：理解高级
  ⑪ SelfCallBarrier                   → 看懂防递归
  ⑫ SandboxProtector                  → 看懂守护区
  ⑬ ModuleJarClassLoader              → 看懂模块隔离和热卸载
  ⑭ EventWatchBuilder + AdviceListener → 看懂高层 API
```
