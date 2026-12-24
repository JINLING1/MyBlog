---
title: Java 核心：JVM 与多线程
description: JVM 内存结构、垃圾回收、类加载与双亲委派、多线程、锁、线程池与虚拟线程。
date: 2026-11-17
order: 2
tags:
  - Java
  - JVM
  - 并发
comments: true
---

# Java 核心：JVM 与多线程

Java 面试里出现最多的是三块：**JVM 内存、类加载与双亲委派、多线程**。本文以 Java 21 LTS 为基准。

## 1. JVM 内存结构有哪些区域？

| 区域 | 线程私有 / 共享 | 存什么 |
| --- | --- | --- |
| 程序计数器 | 私有 | 当前线程执行到的字节码位置 |
| 虚拟机栈 | 私有 | 方法调用的栈帧：局部变量表、操作数栈 |
| 本地方法栈 | 私有 | native 方法的调用 |
| 堆 | 共享 | 对象实例，垃圾回收的主要区域 |
| 方法区（元空间） | 共享 | 类信息、运行时常量池 |

**堆和方法区是线程共享的，栈和程序计数器是线程私有的。** JDK 8 起方法区由元空间实现，使用本地内存；静态变量和字符串常量池放在堆中。

常见错误：

- `StackOverflowError`：递归太深，栈溢出。
- `OutOfMemoryError: Java heap space`：堆内存不足，常见于内存泄漏或一次加载过多数据。
- `OutOfMemoryError: Metaspace`：动态生成的类太多。

## 2. 如何判断对象可以被回收？

Java 用**可达性分析**：从 GC Roots（栈中的局部变量、静态变量等）出发，**走不到的对象就是垃圾**。

引用计数法无法处理循环引用（A 引用 B，B 引用 A），所以 Java 没有采用。

## 3. 什么是分代收集？

分代收集基于一个经验：**大多数对象“朝生夕死”**。

- **新生代**：存活对象少，用**复制算法**，复制成本低。
- **老年代**：存活时间长的对象，用**标记-清除**或**标记-整理**。

对象一般先分配在新生代，经历多次 GC 仍存活就晋升到老年代。

## 4. 常见的垃圾收集器有哪些？

| 收集器 | 特点 |
| --- | --- |
| Parallel | 吞吐量优先，适合后台批处理 |
| G1 | 默认收集器，把堆分成多个 Region，可设置期望停顿时间 |
| ZGC | 停顿时间在毫秒以下，适合大内存、低延迟服务；JDK 21 起支持分代 |

**没有特殊需求就用默认的 G1**，对延迟极其敏感时再考虑 ZGC。

## 5. 类加载的过程是怎样的？

```text
加载 → 验证 → 准备 → 解析 → 初始化
```

- **加载**：读取 class 文件，生成 `Class` 对象。
- **验证**：检查字节码是否合法、安全。
- **准备**：为静态变量分配内存，赋**默认值**（`int` 为 0）。
- **解析**：把符号引用替换为直接引用。
- **初始化**：执行静态变量赋值和静态代码块，赋**真正的值**。

## 6. 有哪些类加载器？

| 加载器 | 负责加载 |
| --- | --- |
| 启动类加载器（Bootstrap） | JDK 核心类库，如 `java.lang.*` |
| 平台类加载器（Platform） | JDK 的平台模块（JDK 8 及以前叫扩展类加载器） |
| 应用类加载器（Application） | 项目 classpath 下的类 |
| 自定义类加载器 | 自己实现的加载逻辑 |

## 7. 什么是双亲委派？为什么要这样设计？

**类加载器收到加载请求时，先交给父加载器加载，父加载器加载不了，自己才去加载。**

```java
// ClassLoader.loadClass 的核心逻辑（简化）
protected Class<?> loadClass(String name, boolean resolve) {
    Class<?> c = findLoadedClass(name);        // 1. 已加载过就直接返回
    if (c == null) {
        if (parent != null) {
            c = parent.loadClass(name, false); // 2. 先委托给父加载器
        } else {
            c = findBootstrapClassOrNull(name);
        }
        if (c == null) {
            c = findClass(name);               // 3. 父加载器都不行，自己加载
        }
    }
    return c;
}
```

这样设计有两个好处：

- **安全**：自己写一个 `java.lang.String`，也会被委派给启动类加载器，加载的仍是 JDK 的 `String`，核心类不会被篡改。
- **避免重复加载**：同一个类只会被一个加载器加载一次。

::: tip 提示
判断两个类是否相同，要看“类的全名 + 加载它的类加载器”。同一个 class 文件被两个加载器加载，得到的是两个不同的类。
:::

## 8. 哪些场景会打破双亲委派？怎么打破？

- **Tomcat**：一个 Tomcat 运行多个 Web 应用，它们可能依赖同一个库的不同版本，所以每个应用有自己的类加载器，优先加载自己目录下的类。
- **SPI 机制（如 JDBC）**：接口 `java.sql.Driver` 由启动类加载器加载，但具体驱动在 classpath 下，启动类加载器看不到。于是通过**线程上下文类加载器**，让父加载器反过来“请”子加载器加载。
- **热部署**：替换类加载器，重新加载修改后的类。

打破的方法是**自定义类加载器并重写 `loadClass`**。如果只想自定义加载逻辑、不打破委派，重写 `findClass` 即可。

## 9. 创建线程有哪些方式？

```java
// 1. 继承 Thread / 传入 Runnable（无返回值）
new Thread(() -> System.out.println("run")).start();

// 2. Callable + FutureTask（有返回值，可抛异常）
FutureTask<String> future = new FutureTask<>(() -> "result");
new Thread(future).start();
String result = future.get();

// 3. 线程池（实际项目中的标准做法）
executor.submit(() -> "result");

// 4. 虚拟线程（Java 21）
Thread.ofVirtual().start(() -> System.out.println("run"));
```

## 10. 线程有哪些状态？

```text
NEW → RUNNABLE → TERMINATED
         ↕
BLOCKED（等锁）/ WAITING（无限期等待）/ TIMED_WAITING（限时等待）
```

## 11. `sleep` 和 `wait` 有什么区别？

| 对比项 | `sleep` | `wait` |
| --- | --- | --- |
| 所属 | `Thread` 的静态方法 | `Object` 的方法 |
| 是否释放锁 | 不释放 | 释放 |
| 使用位置 | 任意位置 | 必须在 `synchronized` 中 |
| 唤醒 | 时间到自动唤醒 | `notify` / `notifyAll` 或超时 |

## 12. 并发编程要解决哪三个问题？

- **原子性**：操作不可被打断。`count++` 不是原子操作。
- **可见性**：一个线程修改了变量，其他线程能立即看到。每个线程有自己的工作内存，可能读到旧值。
- **有序性**：编译器和 CPU 会对指令重排序。

## 13. `volatile` 有什么作用？

- 保证**可见性**：写入后立即刷新到主内存，读取时从主内存读。
- 保证**有序性**：禁止指令重排序，单例的双重检查锁就靠这一点。
- **不保证原子性**：`volatile int count; count++` 仍然线程不安全。

适合状态标志位（`volatile boolean running`）和双重检查锁。

**`volatile` 和 `synchronized` 的区别**：`volatile` 只保证可见性和有序性，不会阻塞线程；`synchronized` 三者都保证，但会阻塞。

## 14. `synchronized` 是怎么工作的？

`synchronized` 保证原子性、可见性和有序性。它可以修饰方法或代码块，**锁的是对象**，静态方法锁的是 `Class` 对象。

JVM 对它做了锁升级优化：**无锁 → 轻量级锁（CAS 自旋）→ 重量级锁（线程阻塞）**，竞争不激烈时开销很小。早期版本还有偏向锁，现已默认关闭并移除。

::: warning 注意
在 Java 21 中，虚拟线程如果在 `synchronized` 块内阻塞，会“钉住”（pin）底层的平台线程，降低并发能力。这类代码可以改用 `ReentrantLock`；JDK 24 起这个问题已解决。
:::

## 15. `synchronized` 和 `ReentrantLock` 有什么区别？

| 对比项 | `synchronized` | `ReentrantLock` |
| --- | --- | --- |
| 实现 | JVM 关键字 | JDK 类（基于 AQS） |
| 释放锁 | 自动 | 必须在 `finally` 中手动 `unlock()` |
| 可中断 / 超时 | 不支持 | `lockInterruptibly()`、`tryLock(timeout)` |
| 公平锁 | 只有非公平 | 可以选择公平 |
| 条件变量 | 一个 | 可以有多个 `Condition` |

两者都是可重入锁。**没有特殊需求时优先用 `synchronized`**，简单不易出错。

## 16. CAS 是什么？有什么问题？

CAS（Compare And Swap）的语义是：**如果当前值等于预期值，就更新为新值**，由 CPU 指令保证原子性。`AtomicInteger.incrementAndGet()` 就是用循环 CAS 实现的无锁计数。

CAS 有两个问题：

- **ABA 问题**：值从 A 变成 B 又变回 A，CAS 察觉不到。用 `AtomicStampedReference` 加版本号解决。
- **自旋开销**：竞争激烈时不停重试，消耗 CPU。高并发计数可以改用 `LongAdder`，它把热点分散到多个槽位。

## 17. `ThreadLocal` 是什么？要注意什么？

`ThreadLocal` 让**每个线程拥有独立的变量副本**，常用于保存用户登录信息、请求链路 ID。

::: warning 注意
线程池中的线程会复用，用完一定要调用 `remove()`，否则数据会残留给下一个请求，还可能造成内存泄漏。
:::

## 18. 为什么要用线程池？有哪些参数？

线程池的作用：

- 复用线程，避免频繁创建、销毁的开销。
- 控制并发数量，防止线程过多耗尽资源。
- 统一管理任务的排队、拒绝和监控。

```java
new ThreadPoolExecutor(
    corePoolSize,    // 核心线程数：常驻的线程
    maximumPoolSize, // 最大线程数
    keepAliveTime,   // 非核心线程空闲多久后回收
    unit,            // 时间单位
    workQueue,       // 任务队列
    threadFactory,   // 线程工厂：起有意义的名字，方便排查
    handler          // 拒绝策略
);
```

## 19. 线程池的执行流程是怎样的？

```text
提交任务
  → 核心线程没满？创建核心线程执行
  → 队列没满？放入队列等待
  → 最大线程数没满？创建非核心线程执行
  → 都满了，执行拒绝策略
```

**先放队列，队列满了才创建非核心线程**，这一点常被追问。

## 20. 线程池有哪些拒绝策略？

| 策略 | 行为 |
| --- | --- |
| AbortPolicy（默认） | 抛出异常 |
| CallerRunsPolicy | 由提交任务的线程自己执行，起到减速作用 |
| DiscardPolicy | 直接丢弃 |
| DiscardOldestPolicy | 丢弃队列里最老的任务，再尝试提交 |

## 21. 为什么不推荐用 `Executors` 创建线程池？

- `newFixedThreadPool`、`newSingleThreadExecutor`：**队列无界**，任务堆积会导致 OOM。
- `newCachedThreadPool`：**最大线程数无上限**，可能创建大量线程导致 OOM。

应该用 `ThreadPoolExecutor` 显式指定参数。`newVirtualThreadPerTaskExecutor()` 是例外，见下一题。

## 22. 核心线程数怎么设置？

- **CPU 密集型**：CPU 核数 + 1。
- **I/O 密集型**（调数据库、调外部接口）：可以设得更大，经验公式为 `核数 × (1 + 等待时间 / 计算时间)`。
- 最终**以压测结果为准**，并监控活跃线程数、队列长度和拒绝次数。

## 23. 虚拟线程是什么？适合什么场景？

虚拟线程（Java 21 正式发布）是由 JVM 调度的轻量级线程。**阻塞时会让出底层的平台线程**，所以可以轻松创建上百万个。

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> callRemoteApi());
}
```

- **适合**：大量阻塞 I/O 的任务，如每个请求一个线程的 Web 服务、并发调用多个接口。
- **不适合**：CPU 密集型任务，此时并发度受核数限制，虚拟线程没有优势。

::: tip 提示
虚拟线程很廉价，**不要池化**，每个任务新建一个即可。需要限制并发（比如保护下游）时，用 `Semaphore`。
:::

## 24. 常用的并发容器有哪些？

- **`ConcurrentHashMap`**：线程安全的 HashMap。JDK 8 起用 CAS + `synchronized` 锁住单个桶的头节点，锁粒度很小。
- **`CopyOnWriteArrayList`**：写时复制，适合读多写少。
- **`BlockingQueue`**：阻塞队列，是线程池和生产者-消费者模型的基础。

`HashMap` 线程不安全的原因：多线程同时 `put` 可能覆盖数据，扩容时可能丢失数据（JDK 7 中还可能形成环形链表导致死循环）。

## 25. 怎么保证线程安全？

- **加锁**：`synchronized`、`ReentrantLock`。
- **无锁**：原子类、并发容器。
- **不共享**：`ThreadLocal`、局部变量。
- **不可变**：不可变对象天然线程安全，用 `record` 可以很方便地定义。

## 26. 死锁怎么排查？

用 `jstack <pid>` 导出线程栈，输出中会直接标出 `Found one Java-level deadlock` 及相互等待的线程和锁。死锁的成因和预防见 [操作系统](/it-basics/os)。
