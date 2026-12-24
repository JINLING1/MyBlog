---
title: 设计模式
description: 设计模式面试知识点：五大设计原则与模式分类，单例模式的几种写法和 volatile 的作用，工厂模式与观察者模式的实现、应用场景，以及策略、代理等常见模式。
date: 2026-11-17
order: 5
tags:
  - 设计模式
  - Java
comments: true
---

# 设计模式

## 1. 常说的设计原则有哪些？

**设计模式是设计原则的具体应用。** 最常提到的是 SOLID 五条：

| 原则 | 含义 |
| --- | --- |
| 单一职责 | 一个类只负责一件事 |
| 开闭原则 | 对扩展开放，对修改关闭：加新功能时新增代码，而不是改旧代码 |
| 里氏替换 | 子类可以替换父类出现在任何地方，而程序行为不出错 |
| 接口隔离 | 接口要小而专，不强迫实现类实现用不到的方法 |
| 依赖倒置 | 依赖抽象（接口），不依赖具体实现 |

::: tip 提示
面试问设计模式，通常是“讲讲单例、工厂、观察者，并说说项目里在哪里用到”。**背代码不难，难的是说出真实的应用场景。** 下面的示例以 Java 为主，也会对照前端里的例子。
:::

## 2. 设计模式分为哪几类？

| 类型 | 解决的问题 | 常见模式 |
| --- | --- | --- |
| 创建型 | 怎么创建对象 | 单例、工厂、建造者 |
| 结构型 | 怎么组合类和对象 | 代理、装饰器、适配器 |
| 行为型 | 对象之间怎么协作 | 观察者、策略、模板方法、责任链 |

## 3. 单例模式有哪些写法？

单例模式**保证一个类只有一个实例，并提供全局访问点**。

### 饿汉式

类加载时就创建实例，线程安全，缺点是不用也会创建。

```java
public class Config {
    private static final Config INSTANCE = new Config();
    private Config() {}
    public static Config getInstance() { return INSTANCE; }
}
```

### 双重检查锁（DCL）

用到时才创建，面试最常让手写。

```java
public class Config {
    // volatile 不能省
    private static volatile Config instance;

    private Config() {}

    public static Config getInstance() {
        if (instance == null) {              // 已创建就不加锁
            synchronized (Config.class) {
                if (instance == null) {      // 防止重复创建
                    instance = new Config();
                }
            }
        }
        return instance;
    }
}
```

- **第一次检查**：实例已经创建时直接返回，避免每次都加锁。
- **第二次检查**：多个线程可能同时通过了第一次检查，拿到锁后要再判断一次。

### 静态内部类

利用类加载机制保证线程安全，又能延迟加载，**推荐写法**。

```java
public class Config {
    private Config() {}
    private static class Holder {
        private static final Config INSTANCE = new Config();
    }
    public static Config getInstance() { return Holder.INSTANCE; }
}
```

### 枚举

最简洁，还能**防止反射和反序列化破坏单例**。

```java
public enum Config {
    INSTANCE;
}
```

## 4. 双重检查锁为什么要加 volatile？

`instance = new Config()` 并不是原子操作，分为三步：

1. 分配内存；
2. 初始化对象；
3. 把引用指向这块内存。

JVM 可能把它**重排序为 1 → 3 → 2**。这时另一个线程在第一次检查时看到 `instance` 不为 `null`，直接返回，就会拿到一个**还没初始化完成的对象**。

**`volatile` 禁止了这种指令重排序**，同时保证了 `instance` 在线程间的可见性。

## 5. 单例模式有哪些应用场景？要注意什么？

### 应用场景

- **配置管理**：全局只需要一份配置。
- **连接池、线程池**：数据库连接池、HTTP 客户端，重复创建开销大。
- **大模型客户端**：SDK 客户端内部维护连接池，全局复用一个实例。
- **Spring 的 Bean 默认就是单例**，由容器保证，而不是类自己实现。
- **前端**：Pinia 的 store、全局的 axios 实例。ES Module 本身也是天然的单例，一个模块只会执行一次，导出的对象全局共享。

### 注意事项

- 单例相当于全局状态，**有可变状态时要考虑线程安全**。
- 不利于单元测试，难以替换成模拟对象。这也是现在更推荐交给 Spring 容器管理的原因。

## 6. 工厂模式有哪几种？

工厂模式**把创建对象的逻辑集中起来，调用方只关心要什么，不关心怎么创建**。

### 简单工厂

一个工厂类根据参数创建不同的产品：

```java
public interface LlmClient {
    String chat(String prompt);
}

public class QwenClient implements LlmClient { /* ... */ }
public class DeepSeekClient implements LlmClient { /* ... */ }

public class LlmClientFactory {
    public static LlmClient create(String provider) {
        return switch (provider) {
            case "qwen" -> new QwenClient();
            case "deepseek" -> new DeepSeekClient();
            default -> throw new IllegalArgumentException(
                "不支持的模型：" + provider);
        };
    }
}

// 调用方：换模型只改配置，不改业务代码
LlmClient client = LlmClientFactory.create(config.getProvider());
```

缺点是每新增一种产品都要修改工厂类，**违反开闭原则**。

### 工厂方法

**每种产品有自己的工厂类**，它们实现同一个工厂接口。新增产品只需新增一个工厂，不修改已有代码。

### 抽象工厂

**一个工厂创建一系列相关的产品**。比如每个模型厂商都提供“对话模型 + Embedding 模型 + 重排模型”，一个厂商对应一个工厂，保证一起使用的组件来自同一家。

| 对比项 | 简单工厂 | 工厂方法 | 抽象工厂 |
| --- | --- | --- | --- |
| 工厂数量 | 一个 | 每种产品一个 | 每个产品族一个 |
| 创建对象 | 一种产品的多个实现 | 一种产品 | 一组相关产品 |
| 新增产品 | 修改工厂类 | 新增工厂类 | 新增产品族容易，新增产品种类难 |

### 应用场景

- **多模型接入**：按配置创建不同厂商的大模型客户端。
- **Spring 的 BeanFactory**：根据配置创建和管理 Bean。
- **JDBC**：`DriverManager.getConnection()` 根据 URL 返回不同数据库的连接。
- **多渠道接入**：支付、短信等根据渠道编码创建对应的处理器。
- **前端**：`document.createElement('div')`、Vue 的 `createApp()`。

## 7. 观察者模式是什么？怎么实现？

观察者模式定义了**一对多的依赖关系：被观察者状态变化时，自动通知所有依赖它的观察者**。

```java
public interface OrderListener {
    void onOrderPaid(Order order);
}

public class OrderService {
    private final List<OrderListener> listeners = new ArrayList<>();

    public void addListener(OrderListener l) { listeners.add(l); }

    public void pay(Order order) {
        // ...处理支付
        for (OrderListener l : listeners) {
            l.onOrderPaid(order); // 通知所有观察者
        }
    }
}

// 支付成功后要做的事各自独立实现，互不影响
orderService.addListener(order -> smsService.send(order));
orderService.addListener(order -> pointService.add(order));
orderService.addListener(order -> invoiceService.create(order));
```

好处是新增“支付后要做的事”时，只需加一个观察者，**不用改支付的核心代码**。

应用场景：

- **Spring 事件机制**：`ApplicationEvent` 加 `@EventListener`。
- **前端**：DOM 的 `addEventListener`；Vue 的响应式系统，数据变化时自动通知依赖它的视图更新。
- **大模型流式输出**：每生成一段内容，就通知前端渲染、日志记录和计费统计。
- **配置中心**：配置变更时通知所有服务刷新。

## 8. 观察者模式和发布订阅模式有什么区别？

| 对比项 | 观察者 | 发布订阅 |
| --- | --- | --- |
| 关系 | 被观察者直接持有观察者列表 | 双方互不知道，通过事件中心或消息队列通信 |
| 耦合 | 较低 | 更低 |
| 同步 / 异步 | 通常同步调用 | 可以异步 |
| 例子 | `addEventListener` | mitt 等事件总线、Kafka、Redis Pub/Sub |

**跨服务的场景用消息队列做发布订阅**，还能获得异步解耦、削峰和可靠投递。

## 9. 还有哪些常见的设计模式？

| 模式 | 含义 | 应用 |
| --- | --- | --- |
| 策略 | 封装一组可互换的算法，运行时选择 | 不同计费规则、不同切块策略，替代大量 `if-else` |
| 代理 | 提供一个代理对象，控制对原对象的访问 | Spring AOP（日志、事务、权限）、Vue 3 响应式的 `Proxy` |
| 装饰器 | 不修改原类，动态增加功能 | Java IO 流、给模型调用加重试和缓存 |
| 适配器 | 把一个接口转换成另一个接口 | 把各家模型 API 统一成 OpenAI 格式 |
| 模板方法 | 父类定义流程骨架，子类实现具体步骤 | Spring 的 `JdbcTemplate`、RAG 流程（加载 → 切块 → 检索） |
| 责任链 | 请求沿着链依次处理 | 过滤器、拦截器、Koa / Express 中间件 |
| 建造者 | 分步骤构造复杂对象 | `StringBuilder`、构造复杂的请求参数 |

::: tip 提示
代理和装饰器的代码结构很像，区别在于意图：**代理侧重控制访问**，**装饰器侧重增强功能**。
:::

## 10. 怎么回答“单例模式在项目里有什么应用”？

> 我在项目里调用大模型时，把模型客户端做成了单例。客户端内部维护着 HTTP 连接池，如果每次请求都新建，会频繁建立连接，浪费资源。用 Spring 管理时，Bean 默认就是单例作用域。如果自己实现，我会用静态内部类或者双重检查锁；双重检查锁要给实例加 `volatile`，防止指令重排序导致拿到未初始化完成的对象。

::: warning 注意
把示例换成你项目里真实用到的场景，比“配置类、日志类”这种通用回答更有说服力。
:::
