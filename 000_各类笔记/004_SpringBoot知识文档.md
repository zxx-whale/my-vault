---
title: SpringBoot 知识文档
tags: [SpringBoot, Spring, 自动配置, 面试]
created: 2026-12-28
---

# SpringBoot 知识文档

> 学习目标：能画出自动配置的完整调用链、能说清启动流程里内嵌 Tomcat 何时起来、能背出 @Transactional 的 5 种失效场景、能独立写出一个 starter。

---

## 一、SpringBoot 是什么

SpringBoot 是**基于 Spring 的快速开发脚手架**，一句话概括：**约定优于配置（Convention over Configuration）**。

它不替代 Spring，而是把 Spring 那一堆"必须手写、每次都一样"的配置，按行业惯例预设好，让你**零 XML、少配置、直接跑**。

### 1.1 它到底解决了 Spring 的什么问题

| Spring 的痛点 | 具体表现 | SpringBoot 的解法 |
| --- | --- | --- |
| **XML 地狱** | 一个 web 项目要写 `web.xml`、`applicationContext.xml`、`spring-mvc.xml`、`mybatis.xml`，还得分清哪个归谁管 | 全注解 + Java Config，`application.yml` 一个文件搞定 |
| **依赖版本冲突** | 引 spring-webmvc 要手动配 spring-core、spring-beans，版本对不上就是 `NoSuchMethodError` | **starter 起步依赖**，一整组依赖版本由父 POM 统一管好 |
| **部署繁琐** | 代码写完还要装 Tomcat、打 war、丢进 `webapps`、改 `server.xml` | **内嵌 Tomcat**，`java -jar` 直接跑 |
| **三方集成样板代码** | 接 Redis 要写 `RedisTemplate` Bean、连接工厂、序列化器 | **自动配置**，加依赖 + 写两行连接信息即可 |
| **环境切换靠手改文件** | 上线前把数据库地址从测试改成生产，改错就出事 | **profile 多环境** + 外部化配置 |
| **上线后是黑盒** | 不知道健康状态、不知道 Bean 有几个、不知道配置从哪来的 | **Actuator** 端点 |

### 1.2 与 Spring、SpringMVC 的关系

```
Spring Framework  ——  地基：IoC（Bean 管理）、DI（依赖注入）、AOP、事务
        │
        ├── Spring MVC  ——  一层：Web 层，DispatcherServlet、@Controller、视图解析
        │
        └── SpringBoot  ——  一层：自动装配 + 内嵌容器 + starter，把上面两个「开箱即用化」
```

| 维度 | Spring | Spring MVC | SpringBoot |
| --- | --- | --- | --- |
| 定位 | 基础容器/IoC/AOP | Web MVC 框架 | 整合脚手架 |
| 配置方式 | XML / 注解 | XML（`web.xml` 注册 DispatcherServlet） | 全自动配置 |
| 是否需要外部容器 | 不需要（但 web 要） | **必须**部署到 Tomcat | **内嵌**，可 `java -jar` |
| 依赖管理 | 自己选版本 | 自己选版本 | 父 POM 统一版本 |

**关键认知**：SpringBoot **不是** Spring 的升级版，也不是新框架。打开 `spring-boot-starter-web` 的依赖树，里面装的就是 `spring-webmvc`、`spring-core`、`jackson`、`tomcat-embed-core`——**它只是把这些东西按默认值拼好了**。所以 Spring 的 IoC、AOP、事务、Bean 生命周期，在 SpringBoot 里一模一样，面试问的还是 Spring 那套。

---

## 二、核心特性

| 特性 | 一句话说明 | 关键落点 |
| --- | --- | --- |
| **starter 起步依赖** | 一个依赖 = 一组功能齐全的依赖 | `spring-boot-starter-web` → mvc + json + tomcat |
| **自动配置** | 满足条件就自动给你注册 Bean | `@EnableAutoConfiguration` + 条件注解 |
| **内嵌容器** | Tomcat/Jetty/Undertow 打进 jar 里 | `ServletWebServerFactory` |
| **Actuator** | 开箱即用的监控端点 | `/actuator/health`、`/actuator/metrics` |
| **外部化配置** | 配置可来自 yml、环境变量、命令行、配置中心 | `Environment` + `@ConfigurationProperties` |

### 2.1 starter 起步依赖

**命名规则**：官方 `spring-boot-starter-xxx`，第三方 `xxx-spring-boot-starter`。

| starter | 带来什么 |
| --- | --- |
| `spring-boot-starter-web` | spring-webmvc、tomcat-embed、jackson、validation |
| `spring-boot-starter-data-redis` | spring-data-redis、lettuce、连接池 |
| `spring-boot-starter-test` | junit5、mockito、assertj、spring-test |
| `spring-boot-starter-actuator` | micrometer、健康检查端点 |
| `mybatis-spring-boot-starter` | mybatis、mybatis-spring、自动配置（第三方命名） |

**starter 内部结构**（很简单，别想复杂）：

```
xxx-spring-boot-starter/
├── pom.xml                      ← 只做两件事：引 autoconfigure 模块 + 引三方库
xxx-spring-boot-autoconfigure/
├── pom.xml
└── src/main/resources/META-INF/spring/
    └── org.springframework.boot.autoconfigure.AutoConfiguration.imports   ← 登记自动配置类
    src/main/java/.../XxxAutoConfiguration.java
    src/main/java/.../XxxProperties.java
```

### 2.2 内嵌容器

```yaml
server:
  port: 8080
  servlet:
    context-path: /api
  tomcat:
    threads:
      max: 200        # 最大工作线程
```

换容器只需排除 tomcat 再引 jetty/undertow，代码一行不改——因为上层都面向 `ServletWebServerFactory` 接口编程。

### 2.3 外部化配置

同一个配置项可以有 17 种来源，优先级见第七章。这是 SpringBoot 能"一套代码多环境部署"的根本。

---

## 三、【面试核心】自动配置原理

这一章是 SpringBoot 面试的**最大分值区**，必须能徒手画出调用链。

### 3.1 第一步：拆解 `@SpringBootApplication`

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

它是个**组合注解**，本质等于三个注解叠加：

```java
@SpringBootConfiguration   // 本质是 @Configuration，标记这是配置类（一个应用只应有一个）
@EnableAutoConfiguration   // 开启自动配置 ← 核心中的核心
@ComponentScan             // 扫描当前包及子包的 @Component/@Service/@Controller...
public @interface SpringBootApplication { ... }
```

**注意坑**：`@ComponentScan` 默认只扫**启动类所在包及其子包**。启动类放错层级（比如放在 `com.demo.web` 下），`com.demo.service` 就扫不到，报 `NoSuchBeanDefinitionException`。这就是"启动类必须放最外层包"的原因。

### 3.2 第二步：`@EnableAutoConfiguration` 里有什么

```java
@AutoConfigurationPackage   // 把启动类所在包注册为"自动配置包"（供 JPA/MyBatis 扫描实体用）
@Import(AutoConfigurationImportSelector.class)   // 关键：导入选择器
public @interface EnableAutoConfiguration { ... }
```

`@Import` 的作用：把括号里的类注册成 Bean。但它塞进来的是个 **`ImportSelector` 实现类**——Spring 看到 `ImportSelector` 不会把它当普通 Bean，而是**调用它的 `selectImports()` 方法，拿到它返回的一堆字符串数组（全限定类名），再把这些类注册进容器**。

```
@SpringBootApplication
   └─ @EnableAutoConfiguration
        └─ @Import(AutoConfigurationImportSelector.class)
             └─ selectImports() 返回 String[]  → 全部注册为 @Configuration 配置类
```

### 3.3 第三步：自动配置类从哪来（2.x vs 3.x 的分水岭）

`AutoConfigurationImportSelector` 实现了 `ImportSelector`，核心方法：

```java
// 简化版，方法名真实
protected AutoConfigurationEntry getAutoConfigurationEntry(AnnotationMetadata metadata) {
    // 1) 读取配置文件中登记的所有候选自动配置类全限定名
    List<String> configurations = getCandidateConfigurations(annotationMetadata, attributes);
    // 2) 去重
    configurations = removeDuplicates(configurations);
    // 3) 处理 exclude / excludeName 排除项
    Set<String> exclusions = getExclusions(annotationMetadata, attributes);
    configurations.removeAll(exclusions);
    // 4) 用 AutoConfigurationImportFilter 做「快速过滤」（OnClassCondition/OnWebApplicationCondition）
    configurations = getConfigurationClassFilter().filter(configurations);
    // 5) 发布 AutoConfigurationImportEvent，把结果交给监听器（如 ConditionEvaluationReport 记录）
    fireAutoConfigurationImportEvents(configurations, exclusions);
    return new AutoConfigurationEntry(configurations, exclusions);
}
```

**读取来源的差异（必答）**：

| 版本 | 读取的文件 | 读取方式 |
| --- | --- | --- |
| **SpringBoot 2.x** | `META-INF/spring.factories` | `SpringFactoriesLoader.loadFactoryNames(EnableAutoConfiguration.class, classLoader)` |
| **SpringBoot 2.7+** | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（新格式，2.7 引入并推荐） | `ImportCandidates.load(...)` |
| **SpringBoot 3.x** | 只认 `.imports` 文件 | `ImportCandidates.load(AutoConfiguration.class, getBeanClassLoader())` |

新文件格式极简，一行一个类：

```
com.example.redis.RedisAutoConfiguration
com.example.redis.RedisPoolAutoConfiguration
```

**为什么 3.x 要换掉 `spring.factories`？** 因为 `spring.factories` 是**一个文件装所有扩展点**（自动配置、监听器、初始化器、EnvironmentPostProcessor 全混在一起），几百行、启动要全量加载解析、还容易被写错 key。拆成 `.imports` 后，只加载自动配置、按需解析，启动更快、也便于工具做条件报告。3.x 里 `spring.factories` 仍用于其他扩展点，**但自动配置必须用 `.imports`**，否则不生效——这是 2 升 3 的经典事故。

### 3.4 第四步：条件注解过滤 → 只留该生效的

读出来的候选类有 **150 个左右**（`spring-boot-autoconfigure` 里全都在）。不可能全注册，于是分**两道过滤**：

```
第一道（导入期，快速筛）
  AutoConfigurationImportFilter 实现类：
    OnClassCondition            → classpath 上有没有某个类（读字节码 metadata，不加载类）
    OnWebApplicationCondition   → 是不是 web 应用
  作用：整类级别的粗筛，比如没引 redis 依赖就直接扔掉 RedisAutoConfiguration

第二道（解析期，精细判断）
  ConditionEvaluator 解析每个配置类上的 @Conditional*
    @ConditionalOnMissingBean  → 容器里没有这个 Bean 才注册（你的自定义 Bean 优先）
    @ConditionalOnBean         → 必须已有某个 Bean
    @ConditionalOnProperty     → 配置开关打开了才注册
    @ConditionalOnResource     → 某个资源文件存在
    @ConditionalOnExpression   → SpEL 表达式为 true
```

### 3.5 完整调用链（一张图背下来）

```
SpringApplication.run(DemoApplication.class, args)
  │
  ├─ 创建 AnnotationConfigServletWebServerApplicationContext
  │
  └─ refresh()
       │
       ├─ invokeBeanFactoryPostProcessors()
       │    │
       │    ├─ ConfigurationClassPostProcessor.postProcessBeanDefinitionRegistry()
       │    │    │
       │    │    ├─ 解析启动类 DemoApplication
       │    │    │    └─ @SpringBootApplication
       │    │    │         ├─ @ComponentScan      → 扫自己的 @Component 等业务 Bean
       │    │    │         └─ @EnableAutoConfiguration
       │    │    │              └─ @Import(AutoConfigurationImportSelector)
       │    │    │
       │    │    ├─ AutoConfigurationImportSelector.selectImports()
       │    │    │    └─ getAutoConfigurationEntry()
       │    │    │         ├─ getCandidateConfigurations()
       │    │    │         │    ├─ 2.x: SpringFactoriesLoader.loadFactoryNames(...)
       │    │    │         │    │        → META-INF/spring.factories
       │    │    │         │    └─ 3.x: ImportCandidates.load(AutoConfiguration.class, ...)
       │    │    │         │             → META-INF/spring/...AutoConfiguration.imports
       │    │    │         ├─ removeDuplicates / removeAll(exclusions)
       │    │    │         └─ getConfigurationClassFilter().filter(...)     ← 第一道粗筛
       │    │    │
       │    │    └─ 解析每个候选配置类（DeferredImportSelector 延迟到最后处理！）
       │    │         └─ ConditionEvaluator.shouldSkip()   ← 第二道精筛，逐个 @Conditional 判断
       │    │              └─ 通过 → 解析其 @Bean 方法 → 注册 BeanDefinition
       │    │
       │    └─ 注册各种 BeanFactoryPostProcessor / BeanPostProcessor
       │
       └─ finishBeanFactoryInitialization()  → 真正 new 出单例 Bean
```

**两个必须点出来的细节**

1. `AutoConfigurationImportSelector` 继承的是 `DeferredImportSelector`（延迟导入选择器）。它的处理被推迟到**所有用户配置类解析完之后**，所以 `@ConditionalOnMissingBean` 才能看到你手写的 Bean，做到"你的配置优先，自动配置兜底（back off）"。
2. 所有自动配置类本身都带 `@AutoConfiguration`（2.7 起）或 `@Configuration`，并且通常带 `@ConditionalOnClass` + `@EnableConfigurationProperties`。

### 3.6 一个真实的自动配置类长什么样

```java
@AutoConfiguration                                  // 2.7+ 替代 @Configuration，且隐含 proxyBeanMethods = false
@ConditionalOnClass({RedisOperations.class})        // 类路径有 spring-data-redis 才生效
@EnableConfigurationProperties(RedisProperties.class)
@Import({LettuceConnectionConfiguration.class, JedisConnectionConfiguration.class})
public class RedisAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(name = "redisTemplate")   // 你自定义了 redisTemplate 就让位
    @ConditionalOnSingleCandidate(RedisConnectionFactory.class)
    public RedisTemplate<Object, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<Object, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        return template;
    }
}
```

读法：**"有 redis 依赖 + 你没自己写 redisTemplate" → 我给你一个。** 这就是自动配置的全部哲学——**默认给、用户优先、条件不满足就退出**。

---

## 四、条件注解全家桶

| 注解 | 生效条件 | 典型用途 |
| --- | --- | --- |
| `@ConditionalOnClass` | classpath 上**存在**指定类 | 引了依赖才配置 |
| `@ConditionalOnMissingClass` | classpath 上**不存在**指定类 | 兜底实现 |
| `@ConditionalOnBean` | 容器里**已有**指定 Bean | 依赖别的 Bean 才配置 |
| `@ConditionalOnMissingBean` | 容器里**没有**指定 Bean | **让用户配置覆盖默认配置**（最高频） |
| `@ConditionalOnSingleCandidate` | 容器里该类型 Bean **只有一个**（或有 @Primary） | 避免多实现时注入歧义 |
| `@ConditionalOnProperty` | 配置项等于/不等于某个值 | 功能开关，`matchIfMissing` 定默认 |
| `@ConditionalOnWebApplication` | 是 Web 应用（`type` 可为 `SERVLET`/`REACTIVE`） | 只在 web 环境注册 Filter |
| `@ConditionalOnNotWebApplication` | 不是 Web 应用 | 批处理场景 |
| `@ConditionalOnResource` | 指定资源文件存在 | 有 `logback-spring.xml` 才配置日志 |
| `@ConditionalOnExpression` | SpEL 为 true | 复杂组合条件 |
| `@ConditionalOnJava` | JDK 版本满足 | 兼容多版本 |
| `@Conditional` | 自定义 `Condition` 实现 `matches()` | 公司内部复杂判定 |

### 4.1 代码示例

```java
@Configuration
public class SmsConfig {

    // 有开关才装配；没配这个 key 时默认不装配
    @Bean
    @ConditionalOnProperty(prefix = "app.sms", name = "enabled", havingValue = "true")
    public SmsSender aliyunSmsSender() {
        return new AliyunSmsSender();
    }

    // 用户没自定义任何 SmsSender 时才给默认实现
    @Bean
    @ConditionalOnMissingBean(SmsSender.class)
    public SmsSender defaultSmsSender() {
        return new NoopSmsSender();
    }

    // 只有 servlet web 环境才注册
    @Bean
    @ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)
    public Filter traceFilter() {
        return new TraceFilter();
    }
}
```

### 4.2 为什么叫"按需加载"

因为条件判断的本质是**"不满足就整个配置类跳过，一个 Bean 都不注册"**，而不是"注册了不用"。收益：

| 收益 | 说明 |
| --- | --- |
| 启动快 | 没用到的 150 个自动配置类，绝大多数在第一道 classpath 筛就被扔掉，连类都不解析 |
| 不报错 | 项目里没有 DataSource，就不会因为"找不到数据源"启动失败 |
| 可覆盖 | `@ConditionalOnMissingBean` 让"约定"和"自定义"共存，用户永远有最终决定权 |
| 依赖解耦 | 引了哪个 starter 就只激活哪块能力，不用手工排除 |

**一句话**：SpringBoot 的自动配置不是"全都装配"，是"**在候选池里，按条件挑出此刻该装配的那几个**"。

---

## 五、自定义 starter 完整步骤

目标：做一个 `hello-spring-boot-starter`，引入后自动提供 `HelloService`，可配置前缀、可被用户覆盖。

### 5.1 工程结构（两个模块，别合成一个）

```
hello-spring-boot-starter/            ← 空壳，只负责引依赖
└── pom.xml
hello-spring-boot-autoconfigure/      ← 真正干活的地方
├── pom.xml
└── src/main/
    ├── java/com/hello/
    │   ├── HelloProperties.java
    │   ├── HelloService.java
    │   └── HelloAutoConfiguration.java
    └── resources/META-INF/spring/
        └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

### 5.2 写配置属性类

```java
@ConfigurationProperties(prefix = "hello")   // 松散绑定：hello.user-name / hello.userName 都行
public class HelloProperties {
    private String prefix = "Hello";   // 默认值
    private String userName = "world";

    // getter / setter 必须有（setter 绑定靠它）
    public String getPrefix() { return prefix; }
    public void setPrefix(String prefix) { this.prefix = prefix; }
    public String getUserName() { return userName; }
    public void setUserName(String userName) { this.userName = userName; }
}
```

### 5.3 写业务类与自动配置类

```java
public class HelloService {
    private final HelloProperties props;
    public HelloService(HelloProperties props) { this.props = props; }
    public String sayHello() { return props.getPrefix() + ", " + props.getUserName(); }
}
```

```java
@AutoConfiguration                                        // 或 2.x 用 @Configuration
@ConditionalOnClass(HelloService.class)                   // 类存在才生效（一般可省）
@EnableConfigurationProperties(HelloProperties.class)     // 让 @ConfigurationProperties 生效
public class HelloAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean                                 // 用户自己 new 了就不覆盖
    @ConditionalOnProperty(prefix = "hello", name = "enabled", matchIfMissing = true)
    public HelloService helloService(HelloProperties props) {
        return new HelloService(props);
    }
}
```

### 5.4 登记自动配置类（3.x 必做，漏了就不生效）

```
# 文件：src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.hello.HelloAutoConfiguration
```

SpringBoot 2.x 则写 `META-INF/spring.factories`：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
com.hello.HelloAutoConfiguration
```

### 5.5 打包与使用

```xml
<!-- autoconfigure 模块：不要用 spring-boot-maven-plugin 的 repackage -->
<!-- starter 模块：只引依赖 -->
<dependencies>
    <dependency>
        <groupId>com.hello</groupId>
        <artifactId>hello-spring-boot-autoconfigure</artifactId>
        <version>1.0.0</version>
    </dependency>
</dependencies>
```

```yaml
# 使用方：加依赖 + 这几行即可
hello:
  prefix: 你好
  user-name: 东哥
```

```java
@Autowired HelloService helloService;   // 直接可用，无需任何额外配置
```

### 5.6 检查清单

| 检查项 | 不做的后果 |
| --- | --- |
| `.imports` 文件路径一个字母错 | 静默不生效，排查半天 |
| autoconfigure 模块被 `repackage` 成 fat jar | 里面的类读不到，`ClassNotFoundException` |
| 忘了 `@EnableConfigurationProperties` | 注入 `HelloProperties` 报没有该 Bean |
| 忘写 `@ConditionalOnMissingBean` | 用户自定义的 Bean 冲突，`BeanDefinitionOverrideException` |
| 加了 `spring-boot-configuration-processor`（optional） | 无影响，但 IDE 里 yml 没提示、没文档 |

---

## 六、启动流程：`SpringApplication.run` 干了什么

### 6.1 主流程（顺序即考点）

```java
SpringApplication.run(DemoApplication.class, args)
  │
  ├─ 1. new SpringApplication(primarySources)
  │      ├─ 推断应用类型 deduceFromClasspath()
  │      │     classpath 有 DispatcherServlet → SERVLET
  │      │     只有 WebFlux 的 DispatcherHandler → REACTIVE
  │      │     都没有 → NONE（普通 Java 应用）
  │      └─ 读 META-INF/spring.factories，加载
  │            ApplicationContextInitializer（容器初始化器，共 N 个）
  │            ApplicationListener（事件监听器）
  │
  └─ 2. run(args)
       ├─ 创建 StopWatch（计时，日志里的 "Started DemoApplication in 2.3 seconds" 就是它）
       ├─ 加载 SpringApplicationRunListener（默认 EventPublishingRunListener）
       ├─ listeners.starting()                → 发布 ApplicationStartingEvent
       ├─ prepareEnvironment()
       │     ├─ 创建/获取 Environment（StandardServletEnvironment）
       │     ├─ 加载配置：命令行参数、系统属性、环境变量、application.yml...
       │     ├─ 发布 ApplicationEnvironmentPreparedEvent（此时 Environment 可用，Banner 配置也读了）
       │     └─ 绑定 spring.main.* 到 SpringApplication
       ├─ configureIgnoreBeanInfo()
       ├─ printBanner()                        → 打印那个 spring 大字（可 banner.txt/关闭）
       ├─ createApplicationContext()           → new AnnotationConfigServletWebServerApplicationContext
       ├─ prepareContext()
       │     ├─ context.setEnvironment(environment)
       │     ├─ applyInitializers()            → 执行所有 ApplicationContextInitializer
       │     ├─ 发布 ApplicationContextInitializedEvent
       │     ├─ load(context, sources)         → 把启动类注册为 BeanDefinition
       │     └─ 发布 ApplicationPreparedEvent
       ├─ refreshContext(context)              → 调 AbstractApplicationContext.refresh()【核心】
       │     └─ 里面依次：invokeBeanFactoryPostProcessors（解析配置类/自动配置）
       │                  registerBeanPostProcessors
       │                  onRefresh()  ← 【内嵌 Tomcat 在这里起来】
       │                  registerListeners
       │                  finishBeanFactoryInitialization（实例化单例）
       │                  finishRefresh（发布 ContextRefreshedEvent）
       ├─ afterRefresh()
       ├─ stopWatch.stop() + 打印启动耗时
       ├─ listeners.started()                  → 发布 ApplicationStartedEvent
       ├─ callRunners()                        → 执行 ApplicationRunner / CommandLineRunner（按 @Order 排序）
       ├─ listeners.ready()                    → 发布 ApplicationReadyEvent（应用真正就绪）
       └─ 异常时：handleRunFailure → 发布 ApplicationFailedEvent
```

### 6.2 内嵌 Tomcat 何时启动（高频追问）

**答案：在 `refresh()` 的 `onRefresh()` 阶段，也就是"Bean 还没全部实例化完"的时候就已经开始绑定端口了。**

```java
// ServletWebServerApplicationContext
@Override
protected void onRefresh() {
    super.onRefresh();
    try {
        createWebServer();          // ← 关键
    } catch (Throwable ex) {
        throw new ApplicationContextException("Unable to start web server", ex);
    }
}

private void createWebServer() {
    ServletWebServerFactory factory = getWebServerFactory();   // TomcatServletWebServerFactory
    this.webServer = factory.getWebServer(getSelfInitializer()); // 内部 new Tomcat() + tomcat.start()
}
```

`TomcatWebServer` 的构造/初始化里就 `tomcat.start()` 了，所以**端口在 `onRefresh` 之后立即可连**，但此时 `finishBeanFactoryInitialization` 还没跑，业务 Bean 还没造完。等到 `finishRefresh()` 时发布 `WebServerInitializedEvent`，才会有那句日志：

```
Tomcat started on port(s): 8080 (http) with context path ''
```

**DispatcherServlet 什么时候注册的？** 在 `createWebServer()` 里就把 `ServletContextInitializer`（含 `DispatcherServletRegistrationBean`）交给工厂，Tomcat 启动**之前**完成注册，所以不会有"端口开了但 404"的窗口。

**refresh 内部顺序图**：

```
refresh()
 ├─ prepareRefresh()
 ├─ obtainFreshBeanFactory()
 ├─ prepareBeanFactory()
 ├─ postProcessBeanFactory()
 ├─ invokeBeanFactoryPostProcessors()   ← 自动配置在这里被解析成 BeanDefinition
 ├─ registerBeanPostProcessors()        ← AOP 代理能力就位
 ├─ initMessageSource()
 ├─ initApplicationEventMulticaster()
 ├─ onRefresh()                         ← 【内嵌 Tomcat 启动、端口绑定】
 ├─ registerListeners()
 ├─ finishBeanFactoryInitialization()   ← 单例 Bean 全部 new 出来
 └─ finishRefresh()                     ← 发布 ContextRefreshedEvent
```

---

## 七、配置体系

### 7.1 配置文件优先级（从高到低，同 key 后者被前者覆盖）

| 优先级 | 来源 | 备注 |
| --- | --- | --- |
| 1 | **命令行参数** `--server.port=9090` | 最高，覆盖一切 |
| 2 | `SPRING_APPLICATION_JSON` 里的属性 | 环境变量里塞 JSON |
| 3 | ServletConfig / ServletContext 初始化参数 | war 部署时 |
| 4 | JNDI（`java:comp/env`） | 老容器 |
| 5 | **Java 系统属性** `-Dserver.port=9090` | `System.getProperties()` |
| 6 | **操作系统环境变量** `SERVER_PORT=9090` | 自动大写+下划线映射 |
| 7 | `RandomValuePropertySource`（`${random.int}`） | — |
| 8 | **jar 外**的 `application-{profile}.yml` | 外部覆盖内部，运维改配置不改包 |
| 9 | **jar 内**的 `application-{profile}.yml` | profile 专用高于通用 |
| 10 | jar 外的 `application.yml` | — |
| 11 | jar 内的 `application.yml` | — |
| 12 | `@PropertySource` 注解 | **只支持 properties，不支持 yml** |
| 13 | 默认值 `SpringApplication.setDefaultProperties()` | 最低 |

**记忆口诀**：**命令行 > 系统属性 > 环境变量 > 外部 profile 配置 > 内部 profile 配置 > 外部通用配置 > 内部通用配置 > 默认值**。

**两个容易搞错的点**

- `spring.config.location` 是**替换**默认位置；`spring.config.additional-location` 是**追加**。
- 外部配置文件名默认必须是 `application.yml/properties`，放别的名字（如 `config.yml`）不会被自动加载，除非用 `spring.config.name` 改名。

### 7.2 profile 多环境

```yaml
# application.yml
spring:
  profiles:
    active: dev          # 2.4+ 推荐写法（老写法 spring.profiles.active 也行）
---
spring:
  config:
    activate:
      on-profile: dev
server:
  port: 8080
---
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 80
```

更好的做法是拆文件：

```
application.yml          公共配置
application-dev.yml      开发
application-test.yml     测试
application-prod.yml     生产
```

**激活方式（优先级从高到低）**

```bash
java -jar app.jar --spring.profiles.active=prod          # 命令行
export SPRING_PROFILES_ACTIVE=prod                       # 环境变量
```

```java
// 代码级：只在某环境注册
@Profile("dev")
@Configuration
public class SwaggerConfig { }
```

**坑**：`application-{profile}.yml` 里只写差异项，公共项放 `application.yml`；同名 key 会被 profile 文件覆盖。

### 7.3 `@Value` vs `@ConfigurationProperties`

| 对比项 | `@Value("${app.name}")` | `@ConfigurationProperties(prefix="app")` |
| --- | --- | --- |
| 注入粒度 | 单个字段 | 整组前缀，批量绑定 |
| 松散绑定 | ❌ 必须一模一样 | ✅ `app.user-name` = `app.userName` = `APP_USER_NAME` |
| SpEL | ✅ 支持 `#{...}` | ❌ 不支持 |
| 复杂类型（List/Map/对象） | 麻烦（要写 `#{...}` 或逗号串） | ✅ 原生支持 |
| JSR-303 校验 | ❌ | ✅ 类上加 `@Validated` + `@NotNull` |
| 元数据提示 | ❌ | ✅ 有 `configuration-processor` 就有 IDE 补全 |
| 默认值 | `${app.name:默认}` | 字段初始化即可 |
| 适用 | 零散的一两个值 | 一组结构化配置（推荐） |

```java
@ConfigurationProperties(prefix = "app.mail")
@Validated
public class MailProperties {
    @NotBlank private String host;
    private int port = 25;
    private List<String> cc;
    private Map<String, String> headers;
}
```

**面试加分**：`@ConfigurationProperties` 生效需要 `@EnableConfigurationProperties(Xxx.class)` 或类上 `@Component`，或 `@ConfigurationPropertiesScan`。SpringBoot 3.x 里 `@ConstructorBinding` 已不需要——**只有一个构造器时自动走构造器绑定**。

---

## 八、常用注解分类整理

### 8.1 组件声明（Bean 注册）

| 注解 | 语义 | 说明 |
| --- | --- | --- |
| `@Component` | 通用组件 | 所有派生注解的父注解 |
| `@Service` | 业务层 | 语义化，功能同 `@Component` |
| `@Repository` | 持久层 | 额外把 `SQLException` 翻译成 `DataAccessException` |
| `@Controller` | 控制器 | 配合视图解析器返回页面 |
| `@RestController` | `@Controller` + `@ResponseBody` | 返回 JSON，前后端分离标配 |
| `@Configuration` | 配置类 | `proxyBeanMethods=false` 可提升启动速度（3.x 的 `@AutoConfiguration` 默认就是 false） |
| `@Bean` | 方法级注册 | 用在 `@Configuration` 类的方法上，返回值注册为 Bean |
| `@ComponentScan` | 包扫描 | 可指定 `basePackages`、`excludeFilters` |

### 8.2 依赖注入

| 注解 | 来源 | 匹配规则 |
| --- | --- | --- |
| `@Autowired` | Spring | **先按类型**，多个再按字段名 |
| `@Resource` | JSR-250 | **先按名称**，找不到再按类型 |
| `@Qualifier("beanName")` | Spring | 配合 `@Autowired` 指定名称 |
| `@Primary` | Spring | 同类型多 Bean 时默认选它 |
| `@Value` | Spring | 注入配置值/字面量 |

**构造器注入为什么被推荐**：字段可用 `final`、依赖不可变、单测可直接 new、循环依赖会在启动时暴露（而不是用反射硬塞）。Spring 4.3+ **单构造器时 `@Autowired` 可省略**。

### 8.3 其他常用

| 注解 | 作用 |
| --- | --- |
| `@Conditional` / `@ConditionalOnXxx` | 条件装配（见第四章） |
| `@Import` | 导入配置类/普通类/`ImportSelector`/`ImportBeanDefinitionRegistrar` |
| `@PropertySource` | 加载 properties（**不支持 yml**） |
| `@ConfigurationProperties` | 批量绑定配置 |
| `@EnableAutoConfiguration` | 开启自动配置 |
| `@SpringBootApplication` | 三合一启动注解 |
| `@MapperScan` | MyBatis 扫描 Mapper 接口 |
| `@Transactional` | 声明式事务 |
| `@Async` / `@EnableAsync` | 异步执行（需要线程池） |
| `@Scheduled` / `@EnableScheduling` | 定时任务 |
| `@Validated` / `@Valid` | 参数校验 / 分组校验 |

### 8.4 `@Component` vs `@Bean` 怎么选

| | `@Component` | `@Bean` |
| --- | --- | --- |
| 位置 | 类上 | 方法上 |
| 适用 | **自己写的类** | **第三方类**（无法加注解） |
| 控制力 | 弱（只能靠构造器/字段） | 强（可在方法里写任意逻辑） |
| Bean 名 | 类名首字母小写 | 方法名 |

---

## 九、Filter vs Interceptor vs AOP

### 9.1 执行顺序（洋葱图）

```
请求 ──▶ [Filter]  ──▶ [DispatcherServlet] ──▶ [Interceptor.preHandle] ──▶ [AOP 前置]
              │                  │                        │                     │
              │                  │                        │             ┌───────▼───────┐
              │                  │                        │             │  Controller   │
              │                  │                        │             └───────┬───────┘
              │                  │                        │                     │
              │                  │                        ◀─ postHandle ─ [AOP 后置/环绕]
              ◀── 返回 ──────────◀── 视图渲染 ────────────◀─ afterCompletion
```

**顺序**：`Filter → Interceptor → AOP → Controller → AOP → Interceptor → Filter`。
**异常**：Controller 抛异常时 `postHandle` **不执行**，`afterCompletion` **仍执行**，异常由 `HandlerExceptionResolver` 处理。

### 9.2 三者区别（必背表）

| 对比项 | Filter | Interceptor | AOP |
| --- | --- | --- | --- |
| **规范/归属** | Servlet 规范（`javax/jakarta.servlet`） | Spring MVC | Spring AOP |
| **作用范围** | 所有请求（含静态资源、非 Spring 路径） | 只拦 Spring MVC 的 Handler | 只拦被代理的 Bean 方法 |
| **能否拿到 Bean** | 默认拿不到（需 `DelegatingFilterProxy`） | ✅ 天然是 Spring Bean | ✅ |
| **能否拿到方法/参数** | 只能拿 `HttpServletRequest` | 拿 `HandlerMethod`，但**拿不到参数值** | ✅ 方法、参数、返回值、异常全都有 |
| **实现方式** | `implements Filter` + `doFilter` | `implements HandlerInterceptor` | `@Aspect` + `@Around` |
| **典型用途** | 编码、CORS、XSS 过滤、请求日志（最外层） | 登录校验、权限、限流、TraceId | 事务、日志、缓存、幂等、分布式锁 |
| **能否修改响应体** | 需包装 `HttpServletResponseWrapper` | 不能 | ✅ 可直接改返回值 |

```java
// Filter
@Component
public class TraceFilter implements Filter {
    @Override
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
            throws IOException, ServletException {
        MDC.put("traceId", UUID.randomUUID().toString());
        try { chain.doFilter(req, res); } finally { MDC.clear(); }
    }
}

// Interceptor
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        return req.getHeader("token") != null;   // false 则中断，不再进 Controller
    }
}

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new AuthInterceptor())
                .addPathPatterns("/**")
                .excludePathPatterns("/login", "/error");
    }
}

// AOP
@Aspect
@Component
public class CostAspect {
    @Around("@annotation(com.demo.LogCost)")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try { return pjp.proceed(); }
        finally { log.info("{} 耗时 {}ms", pjp.getSignature(), System.currentTimeMillis() - start); }
    }
}
```

---

## 十、全局异常处理与统一响应

### 10.1 `@RestControllerAdvice` + `@ExceptionHandler`

```java
@RestControllerAdvice                      // = @ControllerAdvice + @ResponseBody
@Slf4j
public class GlobalExceptionHandler {

    // 业务自定义异常
    @ExceptionHandler(BizException.class)
    public Result<Void> handleBiz(BizException e) {
        log.warn("业务异常: {}", e.getMessage());
        return Result.fail(e.getCode(), e.getMessage());
    }

    // 参数校验失败（@Valid 触发）
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleValid(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + ": " + f.getDefaultMessage())
                .collect(Collectors.joining("; "));
        return Result.fail(400, msg);
    }

    // 兜底，一定要有：不然 500 会把堆栈直接吐给前端
    @ExceptionHandler(Exception.class)
    public Result<Void> handleAll(Exception e) {
        log.error("系统异常", e);
        return Result.fail(500, "系统繁忙，请稍后再试");
    }
}
```

**常见异常对应表**

| 异常 | 触发场景 | HTTP 状态 |
| --- | --- | --- |
| `MethodArgumentNotValidException` | `@RequestBody` + `@Valid` 校验失败 | 400 |
| `BindException` | 表单/`@ModelAttribute` 校验失败 | 400 |
| `ConstraintViolationException` | 方法参数上直接 `@NotBlank`（需 `@Validated` 在类上） | 400 |
| `HttpMessageNotReadableException` | JSON 格式错/字段类型不符 | 400 |
| `MethodArgumentTypeMismatchException` | `?id=abc` 而 id 是 Long | 400 |
| `NoHandlerFoundException` | 路径不存在（需开 `throw-exception-if-no-handler-found`） | 404 |
| `MaxUploadSizeExceededException` | 上传超限 | 413 |
| `Exception` | 兜底 | 500 |

### 10.2 统一响应封装

```java
@Data
public class Result<T> {
    private int code;
    private String msg;
    private T data;

    public static <T> Result<T> ok(T data) {
        Result<T> r = new Result<>();
        r.code = 0; r.msg = "ok"; r.data = data;
        return r;
    }
    public static <T> Result<T> fail(int code, String msg) {
        Result<T> r = new Result<>();
        r.code = code; r.msg = msg;
        return r;
    }
}
```

**要不要用 `ResponseBodyAdvice` 自动包装？** 可以，但**必须排除** `String` 返回值和 `swagger` 资源，否则 `StringHttpMessageConverter` 会报 `ClassCastException`。简单项目直接在 Controller 里手动包 `Result.ok(...)` 更省事。

---

## 十一、事务 `@Transactional`（面试高频）

### 11.1 原理一句话

Spring 用 **AOP 代理**包住目标方法：方法执行前 `setAutoCommit(false)`，正常返回 `commit()`，抛异常 `rollback()`。**代理没被调用，事务就不存在**——这是所有失效场景的总根因。

### 11.2 失效场景（必须张口就来）

| # | 场景 | 为什么失效 | 解法 |
| --- | --- | --- | --- |
| 1 | **同类内部调用** `this.methodB()` | 走的是 `this`，不是代理对象，AOP 不介入 | 拆到另一个 Bean；`AopContext.currentProxy()`（需 `@EnableAspectJAutoProxy(exposeProxy=true)`）；注入自身 |
| 2 | **方法非 public** | JDK 动态代理只能代理接口 public 方法 | 改成 public（Boot 3 的 CGLIB 对 protected/包级放宽了，但 private 永远不行） |
| 3 | **异常被自己 catch 吞掉** | 代理感知不到异常，认为正常返回 → 提交 | 捕获后 `throw`，或手动 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` |
| 4 | **抛的是受检异常**（`IOException` 等） | 默认只回滚 `RuntimeException` 和 `Error` | `@Transactional(rollbackFor = Exception.class)` |
| 5 | **多线程/异步里操作** | 事务绑定在 `ThreadLocal`（`TransactionSynchronizationManager`），子线程拿不到同一连接 | 子线程自己开事务，或主线程先提交再异步 |
| 6 | **类没被 Spring 管理** | `new` 出来的对象没有代理 | 交给容器 |
| 7 | **数据库引擎不支持事务** | MySQL 的 MyISAM | 换 InnoDB |
| 8 | **方法被 `final` 修饰** | CGLIB 无法继承重写 | 去掉 final |
| 9 | **传播行为配错** | `REQUIRES_NEW` 会挂起外层，两个事务互不影响 | 按业务选 `REQUIRED`（默认） |
| 10 | **`try-catch` 后 return 了默认值** | 同第 3 条 | 同上 |

```java
@Service
public class OrderService {

    @Autowired private OrderMapper orderMapper;

    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order o) throws IOException {
        orderMapper.insert(o);
        if (o.getAmount() > 10000) {
            throw new IOException("超限");   // 有 rollbackFor 才会回滚
        }
    }

    // 错误示范：自调用，事务不生效
    public void batchCreate(List<Order> list) {
        list.forEach(this::createOrder);      // this.createOrder 不走代理！
    }
}
```

### 11.3 传播行为速查

| 传播行为 | 有外层事务时 | 无外层事务时 |
| --- | --- | --- |
| `REQUIRED`（默认） | 加入 | 新建 |
| `REQUIRES_NEW` | **挂起外层，自己新建** | 新建 |
| `NESTED` | 建保存点，可局部回滚 | 新建 |
| `SUPPORTS` | 加入 | 不用事务 |
| `NOT_SUPPORTED` | 挂起外层 | 不用事务 |
| `MANDATORY` | 加入 | **抛异常** |
| `NEVER` | **抛异常** | 不用事务 |

---

## 十二、参数校验：`@Valid` + JSR-303

### 12.1 基础用法

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

```java
@Data
public class UserDTO {
    @NotNull(message = "id 不能为空")
    private Long id;

    @NotBlank(message = "用户名不能为空")
    @Size(min = 2, max = 20, message = "用户名长度 2-20")
    private String username;

    @Email(message = "邮箱格式错误")
    private String email;

    @Min(value = 1, message = "年龄最小 1")
    @Max(value = 150, message = "年龄最大 150")
    private Integer age;

    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式错误")
    private String phone;

    @Valid                       // 嵌套对象必须加，否则不校验内层
    private AddressDTO address;
}

@PostMapping("/user")
public Result<Void> add(@RequestBody @Valid UserDTO dto) { ... }
```

**常用约束注解**

| 注解 | 适用类型 | 说明 |
| --- | --- | --- |
| `@NotNull` | 任意 | 不能为 null |
| `@NotEmpty` | String/集合/Map | 不为 null 且长度 > 0 |
| `@NotBlank` | **仅 String** | 不为 null 且 trim 后非空 |
| `@Size` | String/集合/数组 | 长度范围 |
| `@Min`/`@Max` | 数值 | 上下界 |
| `@DecimalMin`/`@DecimalMax` | 数值/BigDecimal | 支持精度 |
| `@Pattern` | String | 正则 |
| `@Email` | String | 邮箱 |
| `@Past`/`@Future` | 时间 | 过去/未来 |
| `@Valid`（嵌套） | 对象/集合 | 级联校验 |

### 12.2 分组校验

同一 DTO 在"新增"和"修改"时校验规则不同（新增要 id 为空，修改要 id 非空）：

```java
public interface Add {}
public interface Update {}

@Data
public class UserDTO {
    @NotNull(groups = Update.class, message = "修改时 id 必填")
    @Null(groups = Add.class, message = "新增时不能传 id")
    private Long id;

    @NotBlank(groups = {Add.class, Update.class})
    private String username;
}

@PostMapping("/user")
public Result<Void> add(@RequestBody @Validated(Add.class) UserDTO dto) { ... }

@PutMapping("/user")
public Result<Void> update(@RequestBody @Validated(Update.class) UserDTO dto) { ... }
```

**关键区别**：分组校验**必须用 `@Validated`**，不能用 `@Valid`（`@Valid` 不支持 groups）。

### 12.3 方法参数直接校验

```java
@Validated                          // 类上必须有，否则不生效
@RestController
public class UserController {
    @GetMapping("/user/{id}")
    public Result<UserVO> get(@PathVariable @Min(1) Long id) { ... }
}
// 失败抛 ConstraintViolationException（不是 MethodArgumentNotValidException）
```

---

## 十三、Actuator 监控

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus    # 默认只暴露 health
      base-path: /actuator
  endpoint:
    health:
      show-details: always        # 生产建议 when-authorized
      probes:
        enabled: true             # 开 k8s 的 liveness/readiness
```

| 端点 | 作用 | 常用场景 |
| --- | --- | --- |
| `/health` | 健康状态（含 db、redis、disk） | 负载均衡/健康探针 |
| `/info` | 自定义应用信息 | 版本号 |
| `/metrics` | Micrometer 指标（jvm、http、tomcat 线程） | 排查内存/线程问题 |
| `/prometheus` | Prometheus 抓取格式 | 接监控系统 |
| `/env` | 所有配置及其来源 | 查"配置为什么没生效" |
| `/beans` | 容器里全部 Bean | 排查注入问题 |
| `/mappings` | 所有 URL 与 Handler 映射 | 查接口是否注册成功 |
| `/loggers` | 运行时改日志级别 | 线上临时开 debug |
| `/threaddump` | 线程栈 | 排查卡死 |
| `/heapdump` | 堆快照 | OOM 分析 |
| `/shutdown` | 优雅关闭（**默认关闭**） | 需显式开启 |

### 13.1 自定义健康检查

```java
@Component
public class SmsHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        try {
            boolean ok = smsClient.ping();
            return ok ? Health.up().withDetail("sms", "ok").build()
                      : Health.down().withDetail("sms", "timeout").build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
// 访问 /actuator/health 会多出一项 "sms": {"status":"UP"}
```

**注意**：自定义 `HealthIndicator` 的名字取自类名的 `Xxx` 前缀（`SmsHealthIndicator` → `sms`）。

---

## 十四、打包与部署

### 14.1 可执行 jar 的原理（fat jar）

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
```

`mvn package` 时该插件执行 `repackage`，把普通 jar 改造成：

```
app.jar
├── META-INF/
│   └── MANIFEST.MF
│        Main-Class: org.springframework.boot.loader.launch.JarLauncher   ← 2.x: org.springframework.boot.loader.JarLauncher
│        Start-Class: com.demo.DemoApplication                            ← 你的 main 类
│        Spring-Boot-Classes: BOOT-INF/classes/
│        Spring-Boot-Lib: BOOT-INF/lib/
├── BOOT-INF/
│   ├── classes/           ← 你的 class
│   └── lib/               ← 所有依赖 jar（原封不动塞进来）
└── org/springframework/boot/loader/   ← 启动器自己的 class
```

**关键难点**：JDK 原生的 `URLClassLoader` **不支持读"jar 里的 jar"**。所以 SpringBoot 自己写了：

| 组件 | 作用 |
| --- | --- |
| `JarLauncher` | 入口，`Main-Class` 指向它，它再反射调用 `Start-Class` 的 main |
| `LaunchedClassLoader`（3.x）/ `LaunchedURLClassLoader`（2.x） | 自定义类加载器，能解析 `BOOT-INF/lib/*.jar` 这种嵌套路径 |
| `JarFile` + 自定义 `URLStreamHandler` | 让 `jar:file:/app.jar!/BOOT-INF/lib/x.jar!/com/...` 这种 URL 可读 |

**所以 `java -jar app.jar` 的实际过程**：JVM 跑 `JarLauncher.main` → 扫描 `BOOT-INF/lib` 建索引 → new `LaunchedClassLoader` → 反射调 `Start-Class.main(args)` → 你的 `SpringApplication.run` 开始跑。

**这个机制带来的坑**：`Class.getResource("").getFile()` 拿到的是 `jar:file:...!/BOOT-INF/classes!/...`，**不能当 File 用**（见第十五章）。

### 14.2 war 部署（要打外部 Tomcat 时）

```xml
<packaging>war</packaging>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
</dependency>
```

```java
@SpringBootApplication
public class DemoApplication extends SpringBootServletInitializer {
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
        return builder.sources(DemoApplication.class);
    }
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

外部容器里 `main` 不会被执行，靠 `SpringBootServletInitializer`（实现 `WebApplicationInitializer`）回调启动。

### 14.3 Docker 部署（分层构建，利用缓存）

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/app.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

**更快的多层镜像**（依赖层不变就不重传）：

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <layers><enabled>true</enabled></layers>
    </configuration>
</plugin>
```

```dockerfile
FROM eclipse-temurin:17-jre AS builder
WORKDIR /app
COPY target/app.jar app.jar
RUN java -Djarmode=tools -jar app.jar extract --layers --destination extracted
# 2.x/3.0-3.1 用: java -Djarmode=layertools -jar app.jar extract

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=builder /app/extracted/dependencies/ ./
COPY --from=builder /app/extracted/spring-boot-loader/ ./
COPY --from=builder /app/extracted/snapshot-dependencies/ ./
COPY --from=builder /app/extracted/application/ ./
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

### 14.4 优雅停机

```yaml
server:
  shutdown: graceful          # 收到 SIGTERM 后不再接新请求
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s   # 最多等 30 秒把在途请求处理完
```

**原理**：`SIGTERM` → `WebServerGracefulShutdownLifecycle` 停止接收新连接 → 等在途请求结束 → 关闭容器 → 执行 `@PreDestroy` / `DisposableBean`。

**k8s 配合**：`preStop` 加 `sleep 5`，让 Endpoints 摘除先传播完，再发 SIGTERM，避免"请求还在路由但服务已停"。

---

## 十五、常见坑

| 坑 | 现象 | 原因 | 正确做法 |
| --- | --- | --- | --- |
| **循环依赖** | `BeanCurrentlyInCreationException` | A 注入 B，B 又注入 A | 见 15.1 |
| **Bean 加载顺序不对** | 初始化时拿到 `null` / 用到未就绪的 Bean | 单例实例化顺序由依赖图决定，不能靠"代码先后" | `@DependsOn("xxx")`、构造器注入显式依赖、`ApplicationRunner` 里做事 |
| **配置文件不生效** | 值一直是默认值 | 文件名不是 `application`；放错目录（要 `classpath:/` 或 `config/`）；profile 没激活；yml 缩进用 Tab | 访问 `/actuator/env` 看实际来源 |
| **`@PropertySource` 读 yml 无效** | 属性读不到 | **该注解只支持 properties** | 用 `@ConfigurationProperties` + `application.yml`，或用 `YamlPropertySourceLoader` 自定义 |
| **静态资源 404** | `/static/a.png` 打不开 | 拦截器拦了 `/**`；安全框架拦了；路径没在 `static-locations` | 放 `resources/static`；拦截器排除；Boot 3 配置项是 `spring.web.resources.static-locations`（2.x 是 `spring.resources.*`） |
| **跨域失败** | 浏览器报 `CORS policy` | 只配了 `@CrossOrigin` 但被 Filter 提前拦截；`allowedOrigins("*")` 与 `allowCredentials(true)` 不能共存 | 用 `CorsFilter`（优先级高于拦截器）或 `WebMvcConfigurer#addCorsMappings`；凭证模式必须指定具体域名 |
| **jar 内读文件失败** | `FileNotFoundException` / `Not a file` | 打包后资源在 `BOOT-INF/classes!/` 里，不是磁盘文件 | 用 `getResourceAsStream()` 或 `new ClassPathResource("x.txt").getInputStream()` |
| **`@Value` 注入为 null** | 字段一直是 null | 类被 `new` 出来（不在容器里）；字段是 `static` | 交给容器；或改用构造器注入 |
| **改配置不重启无效** | 改了 yml 没反应 | 没引 `spring-boot-devtools`；或改的是 `@Value`（不支持热更新） | 用 `@ConfigurationProperties` + `@RefreshScope`（配合配置中心） |
| **端口被占用** | `Port 8080 was already in use` | 上次进程没退干净 | `netstat -ano` 找到 PID 后 `taskkill /PID xxx /F` |
| **启动类位置错** | 大量 `NoSuchBeanDefinitionException` | `@ComponentScan` 只扫启动类所在包及子包 | 启动类放最外层包 |

### 15.1 循环依赖与三级缓存（简述）

Spring 靠**三级缓存**解决**单例 Bean 的字段/Setter 注入**循环依赖：

```
一级缓存 singletonObjects      ——  成品 Bean（完全初始化好）
二级缓存 earlySingletonObjects ——  半成品（已实例化，未填充属性/未初始化）
三级缓存 singletonFactories    ——  ObjectFactory，按需产出早期引用（可能返回 AOP 代理）

A 实例化 → 把 A 的 ObjectFactory 放进三级缓存 → 填充属性发现需要 B
  → 创建 B → B 填充属性发现需要 A → 从三级缓存拿到 A 的早期引用（升到二级缓存）
  → B 创建完成 → A 完成填充 → A 初始化完成 → 进一级缓存
```

**解决不了的情况**：构造器注入的循环依赖（对象还没造出来，无法提前暴露）、`prototype` 作用域的循环依赖。**SpringBoot 2.6+ 默认禁止循环依赖**（`spring.main.allow-circular-references=false`），报错就是让你重构——这是好事。

### 15.2 Bean 加载顺序控制

| 手段 | 说明 |
| --- | --- |
| `@DependsOn("beanA")` | 强制先初始化 beanA |
| 构造器注入 | 最推荐，依赖关系显式、编译期可见 |
| `@Order(n)` / `Ordered` | 只影响**同类型集合的排序**和 `Filter`/`Interceptor`/`Runner` 顺序，**不影响 Bean 初始化顺序** |
| `ApplicationRunner` / `CommandLineRunner` | 容器就绪后执行，适合做启动预热 |
| `@PostConstruct` | 本 Bean 依赖注入完成后执行 |

**易错点**：`@Order` 管不了单例 Bean 的创建顺序，只影响注入集合的顺序——这是面试常挖的坑。

---

## 十六、SpringBoot 3.x 的新变化

| 变化 | 内容 | 影响 |
| --- | --- | --- |
| **Java 基线** | 最低 **Java 17**（3.x）；4.x 要求 17+ | 老项目升级必须先升 JDK |
| **`javax` → `jakarta`** | Servlet、JPA、Validation、Annotation 全部改名 | 所有 `javax.servlet.*` 改 `jakarta.servlet.*`；老的三方库不兼容 |
| **自动配置登记文件** | 只认 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，`spring.factories` 里的 `EnableAutoConfiguration` 失效 | 自研 starter 必须改文件，否则静默不生效 |
| **`@AutoConfiguration`** | 新注解，隐含 `proxyBeanMethods = false`，且必须在 `.imports` 里登记 | 推荐用它替代 `@Configuration` |
| **GraalVM Native Image** | AOT 编译成原生可执行文件，启动 ~50ms、内存大幅降低 | 需处理反射/资源提示（`RuntimeHints`），三方库支持仍有限 |
| **Micrometer 统一观测** | Actuator 的 metrics 底层换成 **Micrometer** + `Observation` API；`/actuator/prometheus` 需引 `micrometer-registry-prometheus` | 老的 `MetricRegistry` 那套彻底没了 |
| **路径匹配默认值** | `spring.mvc.pathmatch.matching-strategy` 默认 `PATH_PATTERN_PARSER` | `/**/x` 之类老式 ant 写法行为变化 |
| **尾部斜杠匹配关闭** | `/user/` 不再自动匹配 `/user` | 需显式 `setUseTrailingSlashMatch(true)` 恢复 |
| **`@ConstructorBinding`** | 单构造器时不再需要 | 直接写构造器即可 |
| **ProblemDetail (RFC 7807)** | `spring.mvc.problemdetails.enabled=true` | 标准错误响应格式 |
| **虚拟线程** | 3.2+ `spring.threads.virtual.enabled=true` | Tomcat 用虚拟线程处理请求 |
| **`RestClient`** | 3.2 新增同步 HTTP 客户端，替代 `RestTemplate` 的新选择 | 新项目优先 |
| **Observability** | 3.0 引入 `Observation`，一次埋点同时产出 metrics + tracing | 替代手写两套 |

### 16.1 2.x → 3.x 升级清单

```bash
# 官方提供 OpenRewrite 自动迁移
mvn -U org.openrewrite.maven:rewrite-maven-plugin:run \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-spring:RELEASE \
  -Drewrite.activeRecipes=org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_0
```

| 步骤 | 动作 |
| --- | --- |
| 1 | JDK 升到 17+ |
| 2 | 全局替换 `javax.` → `jakarta.`（**只替换 EE 相关的包，`javax.sql`/`javax.crypto` 不动**） |
| 3 | 自研 starter 的 `spring.factories` 换成 `.imports` |
| 4 | 引 `spring-boot-properties-migrator`，启动时会打印失效的配置项 |
| 5 | 检查 MyBatis-Plus、Shiro、Swagger2 等三方库是否有 3.x 兼容版本 |
| 6 | 检查 `WebSecurityConfigurerAdapter`（Security 5.7 起废弃，6.x 移除）→ 改成 `SecurityFilterChain` Bean |

---

## 十七、面试必答清单

1. **SpringBoot 是什么？解决了 Spring 的什么问题？**（约定优于配置；XML 地狱、版本冲突、部署繁琐）
2. **SpringBoot、Spring、SpringMVC 三者什么关系？**（不是替代，是把前两者开箱即用化）
3. **`@SpringBootApplication` 是哪三个注解的组合？**（`@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`）
4. **说一下自动配置的完整原理。**（`@EnableAutoConfiguration` → `@Import(AutoConfigurationImportSelector)` → 读 `.imports`/`spring.factories` → 条件过滤 → 注册 Bean）
5. **2.x 和 3.x 读自动配置的文件有什么区别？**（`spring.factories` vs `AutoConfiguration.imports`）
6. **为什么 `@ConditionalOnMissingBean` 能实现"用户配置优先"？**（`DeferredImportSelector` 延迟到用户配置解析完之后）
7. **常用条件注解有哪些？`@ConditionalOnClass` 和 `@ConditionalOnBean` 区别？**（classpath vs 容器）
8. **怎么自定义一个 starter？**（autoconfigure 模块 + Properties + AutoConfiguration + `.imports` 登记 + starter 空壳引依赖）
9. **`SpringApplication.run` 都做了什么？**（推断类型 → 加载 Initializer/Listener → 环境 → Banner → 容器 → refresh → Runner）
10. **内嵌 Tomcat 是在哪一步启动的？**（`refresh()` 的 `onRefresh()` → `createWebServer()`）
11. **配置优先级顺序？**（命令行 > 系统属性 > 环境变量 > 外部 profile > 内部 profile > 外部通用 > 内部通用 > 默认）
12. **`@Value` 和 `@ConfigurationProperties` 的区别？**（松散绑定、复杂类型、校验、SpEL）
13. **`@Autowired` 和 `@Resource` 的区别？**（按类型 vs 按名称）
14. **Filter、Interceptor、AOP 的区别与执行顺序？**（Servlet/MVC/Spring，外层到内层）
15. **`@Transactional` 有哪些失效场景？**（自调用、非 public、异常被吞、受检异常、多线程、类没被管理）
16. **`@Transactional` 默认回滚什么异常？**（`RuntimeException` + `Error`，受检异常要 `rollbackFor`）
17. **三级缓存解决什么问题？解决不了的又是什么？**（单例字段注入循环依赖；构造器注入和 prototype 解决不了）
18. **全局异常处理怎么做？为什么兜底 `Exception` 必须写？**（`@RestControllerAdvice` + `@ExceptionHandler`；否则堆栈泄露）
19. **`@Valid` 和 `@Validated` 的区别？**（前者 JSR-303、支持嵌套；后者 Spring、支持分组）
20. **可执行 jar 为什么能直接 `java -jar` 跑？**（`JarLauncher` + 自定义类加载器读 jar in jar）
21. **怎么优雅停机？**（`server.shutdown=graceful` + timeout）
22. **SpringBoot 3.x 有哪些重大变化？**（JDK17、jakarta、`.imports`、GraalVM、Micrometer）

---

## 十八、注解速查表

```java
// ===== 启动 =====
@SpringBootApplication      // 三合一启动注解
@EnableAutoConfiguration    // 开启自动配置
@SpringBootConfiguration    // 配置类（= @Configuration）
@ComponentScan              // 包扫描

// ===== 组件 =====
@Component  @Service  @Repository  @Controller  @RestController
@Configuration  @Bean  @Import  @Profile  @ConditionalOnXxx

// ===== 注入 =====
@Autowired  @Resource  @Qualifier  @Primary  @Value  @ConfigurationProperties

// ===== Web =====
@RequestMapping("/x")  @GetMapping  @PostMapping  @PutMapping  @DeleteMapping
@PathVariable  @RequestParam  @RequestBody  @RequestHeader  @CrossOrigin
@RestControllerAdvice  @ExceptionHandler  @ControllerAdvice
@ResponseBody  @ResponseStatus

// ===== 校验 =====
@Valid  @Validated  @NotNull  @NotBlank  @NotEmpty  @Size  @Min  @Max
@Pattern  @Email  @Past  @Future

// ===== 数据/事务 =====
@Transactional  @MapperScan  @Mapper  @Param

// ===== 生命周期 =====
@PostConstruct  @PreDestroy  @DependsOn  @Order  @Async  @Scheduled
```

```yaml
# ===== 常用配置速查 =====
server:
  port: 8080                          # 端口
  servlet:
    context-path: /api                # 上下文路径
  shutdown: graceful                  # 优雅停机
  tomcat:
    threads:
      max: 200                        # 最大线程

spring:
  profiles:
    active: dev                       # 激活环境
  application:
    name: demo-service                # 应用名（注册中心/链路追踪用）
  datasource:
    url: jdbc:mysql://localhost:3306/db?useSSL=false
    username: root
    password: 123456
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8
  servlet:
    multipart:
      max-file-size: 10MB             # 单文件上限
      max-request-size: 100MB         # 单请求上限
  lifecycle:
    timeout-per-shutdown-phase: 30s

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always

logging:
  level:
    root: info
    com.demo: debug
```

---

## 十九、项目结构参考

```
src/main/java/com/demo/
├── DemoApplication.java          ← 启动类，放最外层包
├── config/                       ← 配置类（WebMvcConfig、CorsConfig、RedisConfig）
├── controller/                   ← 入参校验、调 service、返回 Result
├── service/
│   ├── OrderService.java         ← 接口
│   └── impl/OrderServiceImpl.java
├── mapper/                       ← DAO，@MapperScan 扫这里
├── entity/  dto/  vo/            ← 数据库实体 / 入参 / 出参（三层别混）
├── common/
│   ├── Result.java               ← 统一响应
│   ├── BizException.java
│   └── GlobalExceptionHandler.java
└── aspect/                       ← 日志、幂等、限流切面

src/main/resources/
├── application.yml
├── application-dev.yml
├── application-prod.yml
├── mapper/                       ← MyBatis XML
└── static/                       ← 静态资源
```

**分层原则**：Controller **不写业务**，Service **不碰 HttpServletRequest**，Mapper **只做数据访问**。DTO/VO/Entity 分开，别一个类走天下——这是接项目时最先被挑的点。

---

## 二十、一句话总结

> SpringBoot = **Spring 的自动配置引擎 + 内嵌容器 + starter 依赖管理**。搞懂"`@EnableAutoConfiguration` 怎么把 150 个候选配置类筛成你要的那几个"，就搞懂了 SpringBoot 70% 的面试题。剩下 30% 全在 Spring 本身：IoC 容器、Bean 生命周期、AOP 代理、事务传播。
