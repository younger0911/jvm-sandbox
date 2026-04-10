# JVM-Sandbox 核心技术点深度剖析

> 本文从源码层面系统梳理 JVM-Sandbox 的核心设计与关键技术，适用于面试准备和底层原理理解。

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
- [十四、面试高频问题与回答要点](#十四面试高频问题与回答要点)

---

## 一、整体架构概览

### 1.1 模块划分

```
sandbox-agent       → Agent 入口 (premain/agentmain)，反射引导 Core 启动
sandbox-spy         → Spy 间谍类，注入 BootstrapClassLoader，是字节码插桩点的调用目标
sandbox-common-api  → 最小公共 API（Module 接口、@Information 注解）
sandbox-api         → 完整模块编程模型（Event、EventListener、Filter、Resource 等）
sandbox-core        → 运行时核心（ASM 织入、ClassLoader、Jetty HTTP、模块管理器）
sandbox-provider-api→ Provider SPI 扩展点（模块加载链）
sandbox-mgr-module  → 内置管理模块（flush/reset/active/frozen/shutdown）
sandbox-debug-module→ 示例调试模块（watch/trace/lifecycle）
```

### 1.2 核心数据流

```
应用方法被调用
  ↓ (增强后的字节码)
Spy.spyMethodOnBefore(args, namespace, listenerId, ...)   [BootstrapCL]
  ↓ (SpyHandler 分发)
EventListenerHandler.handleOnBefore(...)                   [SandboxCL]
  ↓ (构建 BeforeEvent)
EventListener.onEvent(BeforeEvent)                         [ModuleCL]
  ↓ (模块业务处理)
返回 Spy.Ret → 增强字节码根据 state 决定继续/立即返回/立即抛异常
```

### 1.3 ClassLoader 层次

```
BootstrapClassLoader
  └── Spy (java.com.alibaba.jvm.sandbox.spy.Spy)

AppClassLoader (应用)
  └── 被增强的类 → 通过字节码调用 Spy 静态方法

SandboxClassLoader (每个 namespace 一个)
  └── sandbox-core.jar (JvmSandbox, EventListenerHandler, ...)

ModuleJarClassLoader (每个模块 JAR 一个)
  └── 用户模块实现 (extends RoutingURLClassLoader)
```

---

## 二、Java Agent 双模启动机制

### 2.1 入口类：`AgentLauncher`

JVM-Sandbox 支持两种加载方式：

| 模式 | 入口方法 | 场景 |
|------|---------|------|
| **Agent** | `premain(String, Instrumentation)` | JVM 启动时通过 `-javaagent` 参数加载 |
| **Attach** | `agentmain(String, Instrumentation)` | 运行时通过 `VirtualMachine.attach()` 动态加载 |

Maven Assembly 配置了 MANIFEST 属性：

```xml
<Premain-Class>com.alibaba.jvm.sandbox.agent.AgentLauncher</Premain-Class>
<Agent-Class>com.alibaba.jvm.sandbox.agent.AgentLauncher</Agent-Class>
<Can-Redefine-Classes>true</Can-Redefine-Classes>
<Can-Retransform-Classes>true</Can-Retransform-Classes>
<Can-Set-Native-Method-Prefix>true</Can-Set-Native-Method-Prefix>
```

### 2.2 启动引导流程（`install` 方法）

```
1. inst.appendToBootstrapClassLoaderSearch(sandbox-spy.jar)
   → 将 Spy 注入 Bootstrap，确保任意 ClassLoader 加载的类都能调用 Spy

2. new SandboxClassLoader(namespace, sandbox-core.jar)
   → 创建隔离的 ClassLoader 加载 sandbox-core

3. 反射加载 CoreConfigure.toConfigure(featureString, propertiesPath)
   → 构建配置对象

4. 反射加载 ProxyCoreServer.getInstance()
   → 获取 Core 单例

5. ProxyCoreServer.bind(configure, inst)
   → 启动 Jetty HTTP 服务器
   → 初始化 JvmSandbox → SpyUtils.init(namespace)
   → 加载所有模块
```

**关键设计**：Agent 模块不直接依赖 Core 模块的类，全部通过**反射**调用。这保证了即使 Core 版本升级，Agent 层不需要重新编译——Agent 是**版本无关**的。

### 2.3 Attach 模式的 Token 机制

`agentmain` 执行后将 `namespace;token;host;port` 写入 `~/.sandbox.token`，外部工具（如 `sandbox.sh`）通过读取该文件发现沙箱 HTTP 服务端口。

---

## 三、ClassLoader 隔离体系——打破双亲委派

这是 JVM-Sandbox **最核心的设计之一**，面试必问。

### 3.1 `SandboxClassLoader`——Child-First 加载

```java
// sandbox-agent/SandboxClassLoader.java
protected synchronized Class<?> loadClass(String name, boolean resolve) 
        throws ClassNotFoundException {
    final Class<?> loadedClass = findLoadedClass(name);
    if (loadedClass != null) return loadedClass;

    try {
        Class<?> aClass = findClass(name);    // 先从自己的 JAR 找
        if (resolve) resolveClass(aClass);
        return aClass;
    } catch (Exception e) {
        return super.loadClass(name, resolve); // 找不到再委派给父 ClassLoader
    }
}
```

**核心思想**：**先 findClass，再 super.loadClass**——经典的"打破双亲委派"模式（Child-First）。

**目的**：sandbox-core.jar 中的类只从该 JAR 加载，不会与应用中可能存在的同名类冲突。

### 3.2 `RoutingURLClassLoader`——基于正则路由的加载

`ModuleJarClassLoader` 和 `ProviderClassLoader` 都继承它。在 `loadClass` 中增加了**路由表**：

```java
// sandbox-core/RoutingURLClassLoader.java
protected Class<?> loadClass(String javaClassName, boolean resolve) {
    // 第一步：查询路由表
    for (Routing routing : routingArray) {
        if (routing.isHit(javaClassName)) {
            return routing.classLoader.loadClass(javaClassName);
        }
    }
    // 第二步：查缓存
    Class<?> loadedClass = findLoadedClass(javaClassName);
    // 第三步：自己加载
    Class<?> aClass = findClass(javaClassName);
    // 第四步：委派给父加载器
    return super.loadClass(javaClassName, resolve);
}
```

**路由规则**：`com.alibaba.jvm.sandbox.api.*`、`javax.servlet.*`、`javax.annotation.*` 等共享 API 包名会路由到 **SandboxClassLoader**，保证模块和核心使用**同一份 API 类**。

### 3.3 为什么要隔离？——面试回答

| 隔离目标 | 实现手段 | 解决的问题 |
|---------|---------|-----------|
| Sandbox Core vs 应用 | `SandboxClassLoader` (Child-First) | 避免 sandbox 的依赖（ASM, Jetty, Guava 等）与应用冲突 |
| 模块 vs 模块 | 每个 JAR 独立的 `ModuleJarClassLoader` | 不同模块可以使用不同版本的第三方库 |
| API 共享 | `RoutingURLClassLoader` 路由规则 | 保证 Module 接口、Event 类在模块和核心中是同一个 Class 对象 |
| Spy vs 所有人 | 放入 BootstrapClassLoader | 任何类加载器加载的类都能调用 Spy |

### 3.4 防止 ClassCircularityError

`SandboxClassFileTransformer` 在 `transform` 方法中跳过 sandbox 自身的类：

```java
if (SandboxClassUtils.isComeFromSandboxFamily(internalClassName, loader)) {
    return null;
}
```

判断逻辑：类名以 `com/alibaba/jvm/sandbox/` 开头，或者 ClassLoader 的类名以 `com.alibaba.jvm.sandbox` 开头。

---

## 四、Spy 间谍机制——Bootstrap 与 Core 的桥梁

### 4.1 为什么需要 Spy？

```
问题：被增强的应用类由 AppClassLoader 加载，sandbox-core 在 SandboxClassLoader 中。
     应用类无法直接引用 sandbox-core 中的类（ClassLoader 不可见）。

解决：在 BootstrapClassLoader 中放一个"间谍"（Spy），所有 ClassLoader 都能看到它。
     被增强的字节码调用 Spy 的静态方法，Spy 再转发给 SandboxClassLoader 中的 EventListenerHandler。
```

### 4.2 Spy 包名的特殊设计

```java
package java.com.alibaba.jvm.sandbox.spy;
```

以 `java.` 开头是刻意为之——在阿里内部的 CloudEngine 环境中，只能向上查找 `java.` 开头的包路径。这个"hack"确保了在各种受限环境下 Spy 的可见性。

### 4.3 Spy 的核心方法

```java
// 方法进入前
public static Ret spyMethodOnBefore(Object[] argumentArray, String namespace,
    int listenerId, int targetClassLoaderObjectID,
    String javaClassName, String javaMethodName, String javaMethodDesc,
    Object target)

// 方法正常返回
public static Ret spyMethodOnReturn(Object object, String namespace, int listenerId)

// 方法异常抛出
public static Ret spyMethodOnThrows(Throwable throwable, String namespace, int listenerId)

// 行号执行 / 子调用进入/返回/异常
public static void spyMethodOnLine(int lineNumber, String namespace, int listenerId)
public static void spyMethodOnCallBefore(int lineNumber, String owner, String name, ...)
public static void spyMethodOnCallReturn(String namespace, int listenerId)
public static void spyMethodOnCallThrows(String throwException, String namespace, int listenerId)
```

### 4.4 Spy.Ret——字节码级流程控制的返回值

```java
public static class Ret {
    public static final int RET_STATE_NONE   = 0;  // 继续执行原方法
    public static final int RET_STATE_RETURN = 1;  // 立即返回
    public static final int RET_STATE_THROWS = 2;  // 立即抛异常

    public final int state;
    public final Object respond;  // 返回值或异常对象
}
```

增强后的字节码会检查 `Ret.state`，根据状态决定是继续执行还是直接 return/throw。

### 4.5 SpyHandler 接口

```java
public interface SpyHandler {
    Spy.Ret handleOnBefore(int listenerId, int targetClassLoaderObjectID, ...);
    Spy.Ret handleOnReturn(int listenerId, Object object);
    Spy.Ret handleOnThrows(int listenerId, Throwable throwable);
    void handleOnCallBefore(int listenerId, int lineNumber, ...);
    void handleOnCallReturn(int listenerId);
    void handleOnCallThrows(int listenerId, String throwException);
    void handleOnLine(int listenerId, int lineNumber);
}
```

实现类是 `EventListenerHandler`（在 sandbox-core 中），通过 `Spy.init(namespace, spyHandler)` 注册。

---

## 五、ASM 字节码增强——事件织入全流程

### 5.1 增强链路

```
ModuleEventWatcher.watch(filter, listener, eventTypes)
  → SandboxClassFileTransformer (implements ClassFileTransformer)
    → inst.addTransformer(transformer, true) + inst.retransformClasses(...)
      → transform(loader, className, classBeingRedefined, pd, classfileBuffer)
        → EventEnhancer.toByteCodeArray(classfileBuffer, signCodes, namespace, listenerId, ...)
          → ClassReader → EventWeaver(ClassVisitor) → ClassWriter
            → EventWeaver.visitMethod() 判断方法签名是否匹配
              → 匹配: rewriteNormalMethod() 或 rewriteNativeMethod()
              → 不匹配: 直接透传
```

### 5.2 `EventWeaver`——ClassVisitor 层

`EventWeaver` 继承 `ClassVisitor`，核心逻辑在 `visitMethod`：

```java
public MethodVisitor visitMethod(int access, String name, String desc, ...) {
    String signCode = getBehaviorSignCode(name, desc);
    if (!isMatchedBehavior(signCode)) {
        return super.visitMethod(access, name, desc, ...); // 不匹配，原样返回
    }
    if (isNative(access)) {
        return rewriteNativeMethod(access, name, desc, ...);
    } else {
        return rewriteNormalMethod(access, name, desc, ...);
    }
}
```

`signCode` 格式：`com.example.Foo#bar(java.lang.String,int)`

### 5.3 `ReWriteAdapter`——MethodVisitor 层（普通方法）

继承链：`ReWriteAdapter` → `CodeLockAdapter` → `AdviceAdapter` → `MethodVisitor`

**onMethodEnter**（方法进入时）织入 BEFORE 事件：

```
1. loadArgArray()                            // 构建参数数组
2. push(namespace), push(listenerId)         // 传入命名空间和监听器ID
3. push(targetClassLoaderObjectID)           // 目标类加载器的对象ID
4. push(className), push(methodName), ...    // 类名、方法名、描述符
5. loadThisOrPushNullIfIsStatic()            // this 或 null
6. invokeStatic(Spy.spyMethodOnBefore)       // 调用 Spy
7. storeArgArray()                           // 回写可能被修改的参数
8. processControl(desc, false)               // 检查 Ret.state，决定流程
```

**onMethodExit**（正常返回时）织入 RETURN 事件：

```
1. loadReturn(opcode)           // 复制返回值并装箱
2. push(namespace, listenerId)
3. invokeStatic(Spy.spyMethodOnReturn)
4. processControl(desc, true)   // 检查流程控制
```

**visitMaxs**（异常出口）织入 THROWS 事件：

```
1. try-catch(beginLabel, endLabel, Throwable)
2. storeLocal(exception)
3. invokeStatic(Spy.spyMethodOnThrows)
4. processControl(desc, false)
5. loadLocal(exception) + throwException()
```

### 5.4 `processControl`——字节码级流程控制

这是**最精妙的部分**之一。`Spy` 返回的 `Ret` 对象在**字节码层面**被解析：

```java
// ReWriteAdapter.processControl(desc, isPopRawRespond)
dup();                                              // [Ret, Ret]
GETFIELD Ret.state                                  // [state, Ret]
dup();                                              // [state, state, Ret]
push(RET_STATE_RETURN); ifICmp(EQ, returnLabel);    // state == 1? → 立即返回
push(RET_STATE_THROWS); ifICmp(EQ, throwsLabel);    // state == 2? → 立即抛异常
goto finishLabel;                                   // state == 0 → 继续执行

returnLabel:
  GETFIELD Ret.respond → unbox → xRETURN            // 取出返回值，拆箱，执行对应的 return 指令

throwsLabel:
  GETFIELD Ret.respond → checkCast(Throwable) → ATHROW  // 取出异常对象，抛出
  
finishLabel:
  pop; // 弹出 Ret，继续原方法执行
```

### 5.5 CodeLock 机制——防止自增强

`AsmCodeLock` 使用特定的字节码序列（`ICONST_2, POP` = lock / `ICONST_3, POP` = unlock）作为**指纹**。Sandbox 插入的所有代码都包裹在 lock/unlock 之间。当 `visitMethodInsn` 等方法发现当前处于 lock 状态时，跳过 CALL_* 事件的织入，避免对自己插入的代码进行二次增强。

### 5.6 构造函数的特殊处理

JVM 要求构造函数中 `super()` / `this()` 必须在任何 `this` 操作之前。`ReWriteAdapter` 用 `isMethodEnter` 标志确保：

- `onMethodEnter` 在 `super()` / `this()` **之后**才触发（这是 `AdviceAdapter` 的默认行为）
- `visitLineNumber` 和 `visitMethodInsn` 只在 `isMethodEnter = true` 后才织入 LINE / CALL 事件

### 5.7 ExceptionTable 重排序

`ReWriteAdapter` 收集所有 `visitTryCatchBlock` 调用，延迟到 `visitEnd` 统一输出。这保证了 CALL 事件的 try-catch 在 Exception Table 中排在前面，优先级正确。

---

## 六、事件驱动模型——九种事件与分发机制

### 6.1 九种事件类型

```java
public enum Type {
    BEFORE,              // 方法调用前
    RETURN,              // 方法正常返回
    THROWS,              // 方法异常返回
    LINE,                // 行号执行
    CALL_BEFORE,         // 方法内部调用其他方法之前
    CALL_RETURN,         // 方法内部调用其他方法正常返回
    CALL_THROWS,         // 方法内部调用其他方法异常返回
    IMMEDIATELY_RETURN,  // 立即返回（补偿事件）
    IMMEDIATELY_THROWS   // 立即抛异常（补偿事件）
}
```

### 6.2 事件类继承体系

```
Event (abstract)
  ├── InvokeEvent (abstract, 含 processId + invokeId)
  │     ├── BeforeEvent (classLoader, className, methodName, target, args)
  │     ├── ReturnEvent (returnObject)
  │     ├── ThrowsEvent (throwable)
  │     ├── ImmediatelyReturnEvent
  │     └── ImmediatelyThrowsEvent
  ├── LineEvent (lineNumber)
  ├── CallBeforeEvent (lineNumber, owner, name, desc)
  ├── CallReturnEvent
  └── CallThrowsEvent (throwException)
```

### 6.3 事件分发流程

```
Spy.spyMethodOnBefore()
  → SelfCallBarrier 检查（防递归）
  → namespaceSpyHandlerMap.get(namespace) → SpyHandler
  → EventListenerHandler.handleOnBefore()
    → SandboxProtector 检查（防守护区内事件）
    → mappingOfEventProcessor.get(listenerId) → EventProcessor
    → 检查 isIgnoreProcess()
    → invokeIdSequencer.getAndIncrement() → pushInvokeId
    → SingleEventFactory.makeBeforeEvent()
    → handleEvent()
      → 检查 event.type ∈ processor.eventTypes
      → listener.onEvent(event)
      → 捕获 ProcessControlException → 构造 Spy.Ret
```

### 6.4 processId 和 invokeId 的关系

- **processId**：一次完整的方法调用链的标识（栈底 invokeId）
- **invokeId**：每次 `handleOnBefore` 时自增生成
- 通过 `ThreadLocal<Process>` 中的 `GaStack<Integer>` 维护 invokeId 栈
- `pushInvokeId` / `popInvokeId` 保证了嵌套方法调用的正确配对

```
外层方法 BEFORE → pushInvokeId(1001)  processId=1001
  内层方法 BEFORE → pushInvokeId(1002)
  内层方法 RETURN → popInvokeId() → 1002
外层方法 RETURN → popInvokeId() → 1001
```

### 6.5 补偿事件机制

当 `EventListener` 抛出 `ProcessControlException` 要求立即返回/抛异常时，如果监听器订阅了 `IMMEDIATELY_RETURN` 或 `IMMEDIATELY_THROWS` 事件，`EventListenerHandler` 会**补偿**一个对应事件：

```java
private void compensateProcessControlEvent(ProcessControlException pce, ...) {
    if (pce.getState() == RETURN_IMMEDIATELY && contains(processor.eventTypes, IMMEDIATELY_RETURN)) {
        compensateEvent = eventFactory.makeImmediatelyReturnEvent(...);
    }
    processor.listener.onEvent(compensateEvent);
}
```

这允许模块在改变流程后仍能收到"最终结果"事件。

---

## 七、流程控制——改变目标方法执行流向

### 7.1 `ProcessControlException`

这是 JVM-Sandbox 实现"无侵入数据改写"的关键 API：

```java
// 在 EventListener.onEvent() 中：

// 立即返回指定值，不执行原方法后续逻辑
ProcessControlException.throwReturnImmediately(modifiedReturnValue);

// 立即抛出指定异常
ProcessControlException.throwThrowsImmediately(new RuntimeException("blocked"));
```

### 7.2 从 API 到字节码的完整路径

```
1. listener.onEvent(beforeEvent) throws ProcessControlException
2. EventListenerHandler.handleEvent() 捕获 ProcessControlException
3. 根据 state 构造 Spy.Ret(RET_STATE_RETURN, respond) 或 Spy.Ret(RET_STATE_THROWS, respond)
4. Spy.spyMethodOnBefore() 返回 Ret 给增强后的字节码
5. 字节码中的 processControl 逻辑读取 Ret.state：
   - state == 1: 取 Ret.respond，拆箱为方法返回类型，执行 xRETURN
   - state == 2: 取 Ret.respond，cast 为 Throwable，执行 ATHROW
   - state == 0: 弹出 Ret，继续执行原方法体
```

### 7.3 ignoreProcessEvent 标记

`ProcessControlException.throwReturnImmediately(value, true)` 第二个参数为 `true` 时，标记 `markIgnoreProcess()`，后续该线程上同一调用链的所有事件都被忽略。适用于"快速熔断"场景。

### 7.4 ImmediatelyException 标记

当在非 THROWS 事件中触发了立即抛异常，`markExceptionFromImmediately()` 标记该异常来自 Sandbox。下一次 `handleOnThrows` 遇到这个标记时直接返回 `RET_THROWS`（重新抛出），不再调用 `listener.onEvent()`，避免异常被二次处理。

### 7.5 BEFORE 中立即返回的堆栈对齐

在 BEFORE 事件中触发立即返回时，原方法不会执行到正常 RETURN，所以不会有对应的 `popInvokeId`。此时 `handleEvent` 主动执行 `process.popInvokeId()` 对齐堆栈。

---

## 八、模块化 SPI 与生命周期管理

### 8.1 模块发现机制

```
ModuleLibLoader.load(moduleLibDir)
  → 扫描目录下的 *.jar 文件（按文件名排序）
  → 对每个 JAR:
    ModuleJarLoader.load(sandboxClassLoader, moduleJarFile)
      → new ModuleJarClassLoader(moduleJarFile)
      → ServiceLoader.load(Module.class, moduleClassLoader)
      → 遍历 Module 实现类：
        → 检查 @Information 注解
        → 检查 mode 匹配（AGENT / ATTACH）
        → 检查 id 非空
        → 回调 moduleLoadCallback.onLoad(...)
```

模块通过 JDK SPI 机制被发现（`META-INF/services/com.alibaba.jvm.sandbox.api.Module`），通常使用 `@MetaInfServices(Module.class)` 注解自动生成。

### 8.2 `@Information` 注解

```java
@Information(
    id = "my-module",                      // 模块唯一标识
    mode = {Mode.AGENT, Mode.ATTACH},      // 支持的启动模式
    isActiveOnLoad = true,                 // 加载时是否自动激活
    version = "1.0.0",
    author = "xxx"
)
public class MyModule implements Module {
    @Resource
    private ModuleEventWatcher watcher;    // 注入事件观察者
    
    @Resource
    private ModuleController controller;   // 注入模块控制器
}
```

### 8.3 `@Resource` 注入

`DefaultCoreModuleManager.load()` 中通过反射扫描 `@Resource` 字段，注入框架提供的资源：

| 类型 | 说明 |
|------|------|
| `ModuleEventWatcher` | 注册事件监听（watch/delete） |
| `ModuleController` | 控制模块状态（active/frozen/unload） |
| `ModuleManager` | 查询其他模块 |
| `LoadedClassDataSource` | 查询已加载的类 |
| `ConfigInfo` | 沙箱配置信息 |
| `EventMonitor` | 事件统计监控 |

### 8.4 生命周期状态机

```
         load()                  active()
JAR发现 ───────→ [LOADED] ────────────→ [ACTIVATED]
                   │                        │
                   │   markActiveOnLoad      │ frozen()
                   │   ─────────────────→    ↓
                   │                    [ACTIVATED]
                   │                        │
                   │        frozen()        │
                   │    ←───────────────    │
                   ↓                        ↓
               [FROZEN] ←──────────── [FROZEN]
                   │
                   │ unload()
                   ↓
               [UNLOADED]
```

**接口回调**（`ModuleLifecycle`）：

```java
void onLoad()       // 模块加载后
void onUnload()     // 模块卸载前
void onActive()     // 模块激活后
void onFrozen()     // 模块冻结后
```

**`LoadCompleted.loadCompleted()`**：在模块加载完成并注册到 map 后调用（此时可以安全地引用其他模块）。

### 8.5 active / frozen 与事件分发的关系

- **active**：对模块的每个 `SandboxClassFileTransformer` 调用 `EventListenerHandler.active(listenerId, listener, eventTypes)`，在 `mappingOfEventProcessor` 中注册
- **frozen**：调用 `EventListenerHandler.frozen(listenerId)`，从 `mappingOfEventProcessor` 中移除

所以**字节码增强和事件分发是解耦的**：
- 字节码可以在模块 frozen 时就已经织入（transformer 已注册）
- 但事件只有在 active 后才会被真正分发给监听器

### 8.6 Provider SPI 扩展

`ModuleLoadingChain` 和 `ModuleJarLoadingChain` 允许外部扩展模块加载流程（例如加解密、白名单校验）：

```java
public interface ModuleLoadingChain {
    void loading(String uniqueId, Class moduleClass, Module module, ...) throws Throwable;
}
```

通过 JDK SPI 在 `sandbox-mgr-provider` 中注册默认实现（`EmptyModuleLoadingChain` 空实现）。

---

## 九、性能优化——Unsafe 事件对象池化

### 9.1 `SingleEventFactory`

每个 `EventProcessor.Process`（ThreadLocal 粒度）持有一个 `SingleEventFactory`，其中每种事件类型只保留**一个实例**：

```java
class SingleEventFactory {
    private BeforeEvent beforeEvent = null;
    private ReturnEvent returnEvent = null;
    private ThrowsEvent throwsEvent = null;
    // ...
}
```

### 9.2 Unsafe 直接写字段

事件对象的 `final` 字段通过 `sun.misc.Unsafe` 直接修改，避免每次创建新对象：

```java
private static final Unsafe unsafe = UnsafeUtils.getUnsafe();
private static final long processIdFieldOffset = 
    unsafe.objectFieldOffset(InvokeEvent.class.getDeclaredField("processId"));

public BeforeEvent makeBeforeEvent(int processId, int invokeId, ...) {
    if (null == beforeEvent) {
        beforeEvent = new BeforeEvent(...);  // 惰性创建
    }
    unsafe.putInt(beforeEvent, processIdFieldOffset, processId);
    unsafe.putObject(beforeEvent, javaClassNameFieldOffset, javaClassName);
    // ... 直接覆写所有字段
    return beforeEvent;
}
```

### 9.3 事件归还——清除引用防泄漏

使用完毕后调用 `returnEvent(event)` 将引用类型字段置 null：

```java
public void returnEvent(Event event) {
    switch (event.type) {
        case BEFORE:
            unsafe.putObject(event, targetFieldOffset, null);
            unsafe.putObject(event, argumentArrayFieldOffset, null);
            break;
        case THROWS:
            throwableField.set(event, null);  // 注意这里用了反射而非 Unsafe (#130 修复)
            break;
        // ...
    }
}
```

### 9.4 为什么这样设计？

- **减少 GC 压力**：高频事件（如 BEFORE/RETURN）每次方法调用都会触发，如果每次 `new Event()` 会产生大量短生命周期对象
- **ThreadLocal + 单例**：每个线程独享，无需同步
- **Unsafe 绕过 final**：事件对象的字段是 `public final` 的（API 不可变），但核心用 Unsafe 强制修改

---

## 十、并发安全设计

### 10.1 `SelfCallBarrier`——防递归屏障

**问题**：Sandbox 自身的代码（如 EventListenerHandler 中的逻辑）可能调用被增强过的方法，导致无限递归。

**解决**：在 `Spy.spyMethodOnBefore/Return/Throws` 入口处检查当前线程是否已进入 Sandbox 处理：

```java
public static Ret spyMethodOnBefore(...) {
    final Thread thread = Thread.currentThread();
    if (selfCallBarrier.isEnter(thread)) {
        return Ret.RET_NONE;   // 已经在处理中，直接放行
    }
    final Node node = selfCallBarrier.enter(thread);
    try {
        return spyHandler.handleOnBefore(...);
    } finally {
        selfCallBarrier.exit(thread, node);
    }
}
```

**实现细节**：

```java
class SelfCallBarrier {
    static final int THREAD_LOCAL_ARRAY_LENGTH = 512;
    final Node[] nodeArray = new Node[512];  // 512 个桶

    // 每个桶是一个带 ReentrantLock 的链表头
    // 通过 thread.hashCode() % 512 定位桶
    // 插入/删除/查询 都在锁保护下进行
}
```

没有使用 `ThreadLocal`，而是用**分段锁 + 链表**实现，原因是 `ThreadLocal` 在被增强的线程中可能已经被修改或不可用（Bootstrap 层面的限制）。

### 10.2 `SandboxProtector`——守护区保护

```java
// 包装为代理，在调用 CoreModuleManager 等核心接口前进入守护区
SandboxProtector.instance.protectProxy(CoreModuleManager.class, manager);

// EventListenerHandler 中检查
if (SandboxProtector.instance.isInProtecting()) {
    return Ret.RET_NONE;  // 在守护区内，忽略事件
}
```

使用 `ThreadLocal<AtomicInteger>` 实现引用计数，支持嵌套保护。

### 10.3 并发机制汇总

| 机制 | 使用场景 | 实现 |
|------|---------|------|
| `ConcurrentHashMap` | Spy handler 映射、EventProcessor 映射、namespace→ClassLoader 映射 | JDK 并发容器 |
| `AtomicInteger` | 全局序列号生成（`Spy.nextSequence`）、invokeId 生成 | CAS 无锁 |
| `synchronized` | `SandboxClassLoader.loadClass`、`AgentLauncher` 方法 | JVM 内置锁 |
| `ThreadLocal` | `EventProcessor.Process`（invokeId 栈 + 事件工厂） | 线程隔离 |
| `ReentrantLock` | `SelfCallBarrier` 每个桶一把锁 | 分段锁 |
| `ReentrantReadWriteLock` | `ObjectIDs` 对象→ID 映射 | 读写分离 |
| `ThreadUnsafeGaStack` | invokeId 堆栈 | 故意不加锁（ThreadLocal 保证单线程访问） |

---

## 十一、Namespace 多租户隔离

### 11.1 设计目标

同一个 JVM 中可以运行**多个独立的沙箱实例**，每个实例有独立的：
- ClassLoader（`SandboxClassLoader`）
- HTTP 端口（Jetty 实例）
- 模块集合
- 事件处理器

### 11.2 实现方式

| 层级 | 隔离方式 |
|------|---------|
| Agent | `Map<namespace, SandboxClassLoader>`——每个 namespace 独立的类加载器 |
| Spy | `ConcurrentHashMap<namespace, SpyHandler>`——按 namespace 分发 |
| 字节码 | `namespace` 编码到增强字节码中，调用 `Spy` 时传入 |
| HTTP | Jetty context path: `/sandbox/{namespace}/...` |
| Native | `nativePrefix` 包含 namespace，避免多 namespace 的 native 代理方法冲突 |

### 11.3 全局序列号

`Spy.nextSequence()` 使用全局 `AtomicInteger`，保证不同 namespace 的 `listenerId`/`objectId` 不会冲突——因为同一份字节码可能同时被多个 namespace 增强。

---

## 十二、Native 方法增强策略

### 12.1 原理

JVM 的 native 方法没有 Java 字节码体，无法直接织入事件。JVM-Sandbox 的方案：

```
原始: public native int foo(String s);

增强后:
  // 原方法变为普通 Java 方法
  public int foo(String s) {
      Spy.spyMethodOnBefore(args, ...);           // BEFORE
      int result = $prefix$foo(s);                 // 调用代理 native
      Spy.spyMethodOnReturn(result, ...);          // RETURN
      return result;
      // try-catch: Spy.spyMethodOnThrows(...)     // THROWS
  }
  
  // 新增的代理 native 方法
  private native int $prefix$foo(String s);
```

### 12.2 `nativePrefix` 机制

通过 `Instrumentation.setNativeMethodPrefix(transformer, prefix)` 告诉 JVM：当查找 native 方法 `$prefix$foo` 的本地实现时，优先使用 `foo` 的原始本地绑定。

```java
// DefaultModuleEventWatcher.java
if (isNativeSupported) {
    inst.setNativeMethodPrefix(transformer, transformer.getNativePrefix());
}
```

### 12.3 前提条件

- JVM 必须支持 `Can-Set-Native-Method-Prefix: true`
- `CoreConfigure.isNativeSupported()` 检查 `Instrumentation.isNativeMethodPrefixSupported()`

---

## 十三、HTTP 管控体系

### 13.1 Jetty 服务器

`JettyCoreServer` 内嵌 Jetty 8.1.2 作为 HTTP 服务器：

```
/sandbox/{namespace}/module/http/{moduleId}/{command}    → ModuleHttpServlet
/sandbox/{namespace}/module/websocket/{moduleId}         → WebSocketAcceptorServlet (已废弃)
```

### 13.2 `@Command` 注解路由

模块方法通过 `@Command` 暴露 HTTP 端点：

```java
@Information(id = "sandbox-module-mgr")
public class ModuleMgrModule implements Module {
    
    @Command("list")
    public void list(HttpServletRequest req, HttpServletResponse resp) { ... }
    
    @Command("flush")
    public void flush(HttpServletRequest req, HttpServletResponse resp) { ... }
}
```

`ModuleHttpServlet` 解析 URL、匹配模块 ID 和 Command 注解、通过反射调用模块方法，并设置 TCCL 为模块的 `ModuleJarClassLoader`。

### 13.3 内置管理模块

| 模块 ID | 命令 | 功能 |
|---------|------|------|
| `sandbox-module-mgr` | `list` | 列出所有模块 |
| `sandbox-module-mgr` | `flush` | 强制刷新单个模块 |
| `sandbox-module-mgr` | `reset` | 重置所有模块（卸载+重载） |
| `sandbox-module-mgr` | `active` | 激活指定模块 |
| `sandbox-module-mgr` | `frozen` | 冻结指定模块 |
| `sandbox-control` | `shutdown` | 关闭沙箱 |
| `sandbox-info` | `version` | 版本信息 |

---

## 十四、面试高频问题与回答要点

### Q1: JVM-Sandbox 如何实现无侵入的数据采集？

**要点**：
1. 基于 **Java Agent + Instrumentation API** 在运行时修改目标类字节码
2. 通过 **ASM** 在方法入口/出口/异常处织入对 **Spy** 的静态调用
3. Spy 位于 **BootstrapClassLoader**，所有类可见
4. 事件通过 **SpyHandler → EventListenerHandler → EventListener** 链路分发到用户模块
5. 用户模块通过 **SPI** 发现和加载，运行在独立的 **ModuleJarClassLoader** 中
6. 整个过程不修改应用源代码，不需要重新编译/部署

### Q2: 为什么要打破双亲委派？怎么打破的？

**要点**：
1. **SandboxClassLoader**：`loadClass` 中先 `findClass`（自己的 JAR），再 `super.loadClass`（父加载器）——Child-First 模式
2. **目的**：Sandbox 依赖 ASM 9.4、Jetty 8、Guava 18 等，如果用默认双亲委派，会加载应用的版本导致冲突
3. **RoutingURLClassLoader**：对于需要共享的 API 包（`com.alibaba.jvm.sandbox.api.*`），通过正则匹配路由到 SandboxClassLoader，保证 Module 接口是同一个 Class 对象
4. **模块间隔离**：每个模块 JAR 一个 `ModuleJarClassLoader`，互不干扰

### Q3: Spy 为什么放在 BootstrapClassLoader？包名为什么以 `java.` 开头？

**要点**：
1. 被增强的应用类可能由任意 ClassLoader 加载，需要一个**所有 ClassLoader 都能看到**的调用目标
2. BootstrapClassLoader 是类加载器层级的根节点，对所有子加载器可见
3. `java.` 前缀是为了兼容阿里内部 CloudEngine 环境（只允许向上查找 `java.` 开头的包）
4. 通过 `Instrumentation.appendToBootstrapClassLoaderSearch()` 将 spy JAR 注入

### Q4: 如何实现方法调用的拦截和替换（流程控制）？

**要点**：
1. 监听器在 `onEvent(BeforeEvent)` 中抛出 `ProcessControlException.throwReturnImmediately(value)` 
2. `EventListenerHandler` 捕获异常，构造 `Spy.Ret(RET_STATE_RETURN, value)`
3. 增强后的字节码检查 `Ret.state`：
   - `state == 1`：取 `Ret.respond`，拆箱为方法返回类型，直接 return
   - `state == 2`：取 `Ret.respond`，cast 为 Throwable，直接 throw
   - `state == 0`：继续执行原方法
4. 这个流程控制完全在**字节码级别**实现，不依赖代理或反射

### Q5: 事件对象为什么用 Unsafe？为什么不直接 new？

**要点**：
1. BEFORE/RETURN/THROWS 事件在**每次被增强方法调用时**都会触发，高频场景下创建大量短生命周期对象导致 GC 压力
2. `SingleEventFactory` 通过 ThreadLocal 为每个线程保留**一个实例**，用 `Unsafe.putObject/putInt` 直接修改 `final` 字段
3. 事件对象的 API 字段是 `public final`（对外不可变），但内部用 Unsafe 绕过 final 约束
4. 使用完毕后 `returnEvent()` 将引用字段置 null，防止内存泄漏

### Q6: SelfCallBarrier 是什么？为什么不用 ThreadLocal？

**要点**：
1. **作用**：防止 Sandbox 处理事件时，内部代码触发了被增强的方法，导致无限递归
2. **实现**：512 个桶（通过 `thread.hashCode() % 512` 定位），每个桶一个 `ReentrantLock` + 链表
3. **不用 ThreadLocal 的原因**：Spy 在 BootstrapClassLoader 中，而且需要在 agent 层面（非常早期）工作。另外分段锁方案在高并发场景下性能更可控，不受 ThreadLocal 的 hash 冲突和扩容影响

### Q7: 如何支持多个 Sandbox 实例共存？

**要点**：
1. 每个 namespace 有独立的 `SandboxClassLoader` → 独立的 Core 实例
2. `Spy` 全局唯一但通过 `ConcurrentHashMap<namespace, SpyHandler>` 路由
3. 字节码织入时将 `namespace` 编码到 `Spy` 调用参数中
4. HTTP 服务通过 `/sandbox/{namespace}/...` 路径区分
5. 全局 `Spy.nextSequence()` 保证 listenerId 跨 namespace 不冲突

### Q8: 模块的 watch 和 active 是什么关系？

**要点**：
1. `watch` = 注册 ClassFileTransformer + retransform 匹配的类 = **字节码已经被修改**
2. `active` = 在 EventListenerHandler 中注册 listenerId → EventProcessor = **事件开始分发**
3. 如果模块已 active，`watch` 后立即注册监听
4. 如果模块未 active（frozen），字节码已改但事件被静默丢弃
5. 这个设计实现了**增强和监听的解耦**——可以预先增强字节码，按需开关事件分发

### Q9: JVM-Sandbox 的模块是如何热加载/热卸载的？

**要点**：
1. **热加载**：`reset()` = `unloadAll()` + 重新扫描 JAR 目录 + `ServiceLoader` 发现模块
2. **热卸载**：`frozen(module)` 停止事件分发 → `onUnload()` 回调 → 从模块 map 移除 → 关闭 `ModuleJarClassLoader`
3. **ClassLoader 回收**：`ModuleJarClassLoader.closeIfPossible()` 关闭 JAR 连接，清理 `ProtectionDomain`，让 GC 回收
4. **字节码还原**：`delete(watchId)` → `inst.removeTransformer()` + `inst.retransformClasses()` 还原原始字节码

### Q10: 对比 JVM-Sandbox、Arthas、ByteBuddy 的区别？

| 维度 | JVM-Sandbox | Arthas | ByteBuddy |
|------|-------------|--------|-----------|
| 定位 | 无侵入 AOP 沙箱 | 诊断工具 | 字节码生成库 |
| 粒度 | 模块化插件体系 | 命令行工具 | 编程 API |
| 隔离性 | 完整 ClassLoader 隔离 | 单 ClassLoader | 无隔离 |
| 流程控制 | 支持（改返回值/抛异常） | 有限（watch 只观察） | 完全自定义 |
| 事件模型 | 9 种事件类型 | 无事件模型 | 自定义 Advice |
| 多租户 | namespace 隔离 | 不支持 | 不适用 |
| 适用场景 | 长期运行的数据采集 Agent | 临时问题排查 | 框架内嵌使用 |

---

## 附录：关键源码文件索引

| 技术点 | 关键文件 |
|--------|---------|
| Agent 入口 | `sandbox-agent/.../AgentLauncher.java` |
| SandboxClassLoader | `sandbox-agent/.../SandboxClassLoader.java` |
| Spy 间谍类 | `sandbox-spy/.../Spy.java`, `SpyHandler.java` |
| ASM 事件织入 | `sandbox-core/.../enhance/weaver/asm/EventWeaver.java` |
| 字节码重写 | `sandbox-core/.../enhance/weaver/asm/ReWriteAdapter.java` |
| 流程控制字节码 | `ReWriteAdapter.processControl()` |
| CodeLock 防自增强 | `sandbox-core/.../enhance/weaver/asm/AsmCodeLock.java` |
| 事件处理器 | `sandbox-core/.../enhance/weaver/EventListenerHandler.java` |
| 事件对象池化 | `sandbox-core/.../enhance/weaver/SingleEventFactory.java` |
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
