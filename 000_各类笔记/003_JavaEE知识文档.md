---
title: JavaEE（Jakarta EE）企业级架构知识文档
tags: [JavaEE, JakartaEE, 企业级架构, EJB, JPA, 面试]
created: 2026-12-28
---

# JavaEE（Jakarta EE）企业级架构知识文档

> 学习目标：说清 Java EE 是一堆**规范**而不是一个产品；能对任何一个 `javax.*` / `jakarta.*` 包说出它属于哪条规范、解决什么问题、现在还用不用；能画架构演进时间轴并解释每一代解决了上一代的什么痛点。
>
> 定位：本文讲**规范体系与企业级架构演进**。Servlet 入门看 002，Maven 基础看 002，SpringBoot 注解看 004，MyBatis 用法看 005。这里只回答"为什么有这些东西、它们怎么变成今天这样"。

---

## 一、Java EE / Jakarta EE 到底是什么

### 1.1 一句话定义

**Java EE（Java Platform, Enterprise Edition）是一套服务端企业开发的规范集合**（Specification），它规定"接口长什么样、容器要提供什么能力"，**不提供实现**。写代码的人面向规范编程，具体跑起来靠某个**实现了这些规范的服务器/框架**。

这就是企业级 Java 最反直觉的一点：

```
你写的代码  ──依赖──▶  规范（javax.servlet.* / jakarta.persistence.*）
                            ▲
                            │ 实现
                        Tomcat / Hibernate / WildFly / Spring ...
```

**规范 vs 产品**

| | 规范（Spec / API） | 产品（实现） |
| --- | --- | --- |
| 是什么 | 文档 + 一组接口（jar 里只有 interface 和少量工具类） | 真正干活的代码 |
| 例子 | Servlet、JPA、JTA、JMS、Bean Validation | Tomcat、Hibernate、Narayana、ActiveMQ、Hibernate Validator |
| 谁发布 | JCP（后为 Eclipse 基金会） | 厂商 / 开源社区 |
| 换了实现 | 业务代码不用改 | 换一个 jar 或服务器 |

所以"Java EE 应用"不是一种技术，而是**"按规范写的、跑在容器里的应用"**。也正因为有规范这层抽象，Spring 才能把 EJB 换掉、把 Tomcat 嵌进 jar —— 大家面向的是同一批接口。

### 1.2 JCP 与 JSR：规范是怎么造出来的

- **JCP（Java Community Process）**：造 Java 规范的组织流程，任何人可以提交提案。
- **JSR（Java Specification Request）**：一份具体提案的编号。每个规范都有 JSR 号，比如 Servlet 3.1 是 JSR 340、JPA 2.2 是 JSR 338、Bean Validation 2.0 是 JSR 380。
- 流程：提案 → 专家组（Expert Group）起草 → 公开评审 → 参考实现（RI）+ 技术兼容包（TCK）→ 发布。TCK 是"兼容性测试"，实现方跑通了才能说"我支持这条规范"。

```
JSR 提案 ──▶ 专家组起草 ──▶ 公开评审 ──▶ 参考实现(RI) + TCK 测试套件 ──▶ 规范发布
                                                                          │
                                                    Tomcat / WildFly 跑通 TCK 才敢宣称兼容
```

### 1.3 版本与名字变迁（这段是面试高频）

| 版本 | 年份 | 关键变化 |
| --- | --- | --- |
| J2EE 1.2 | 1999 | 第一次成体系：Servlet + JSP + EJB + JMS + JTA |
| J2EE 1.4 | 2003 | 加入 Web Services，`部署描述符` 时代，最"重"的一代 |
| Java EE 5 | 2006 | **引入注解**，EJB 3.0 大幅简化（不用再写 Home 接口），JPA 1.0 诞生 |
| Java EE 6 | 2009 | **CDI 登场**、JAX-RS 1.0、Bean Validation 1.0、可裁剪（Profile 概念） |
| Java EE 7 | 2013 | WebSocket、JSON-P、Batch(JSR 352)、Concurrency Utilities(JSR 236) |
| Java EE 8 | 2017 | JSON-B、HTTP/2、Security 1.0，**Oracle 宣布交给 Eclipse 基金会** |
| Jakarta EE 8 | 2019 | 内容 = Java EE 8，**包名还是 `javax.*`**，只是换了东家 |
| **Jakarta EE 9** | 2020 | **包名 `javax.*` → `jakarta.*`**（只改命名空间，不加新功能） |
| Jakarta EE 9.1 | 2021 | 支持 JDK 11 |
| Jakarta EE 10 | 2022 | CDI 4.0、Jakarta REST 3.1、删除大量废弃 API，JDK 11/17 |
| Jakarta EE 11 | 2025 | JDK 17 基线，EJB 被标记为废弃（deprecated） |

三条主线记住就行：**J2EE → Java EE 是"改名去 2"；Oracle → Eclipse 是"换东家"；javax → jakarta 是"换包名"**。

### 1.4 `javax.*` → `jakarta.*` 为什么闹这么大

Oracle 把 Java EE 捐给 Eclipse 基金会时，**"Java" 这个商标没给**。规范可以继续演进，但不能再用 `javax` 命名空间（商标归 Oracle）。于是 Jakarta EE 9 做了一件纯机械但震动全行业的事：把所有 `javax.servlet.*`、`javax.persistence.*` 等整体搬到 `jakarta.*`。

后果：

| 影响面 | 具体表现 |
| --- | --- |
| 源码 | `import javax.servlet.http.HttpServletRequest` → `import jakarta.servlet.http.HttpServletRequest` |
| 依赖 | 所有第三方库必须出"jakarta 版"，否则编译过不了 |
| 服务器 | Tomcat 9（javax）vs **Tomcat 10+（jakarta）**，两者不兼容，部署上去直接 `ClassNotFoundException` |
| 框架 | **Spring Boot 3.x / Spring Framework 6 基线就是 Jakarta EE 9+**，所以 Boot 3 必须 JDK 17 + Tomcat 10 |
| 生态 | MyBatis、Druid、Swagger(springdoc)、各类 starter 都经历了一轮升级 |

记住一条判定链：

```
JDK 8 + javax  → Spring Boot 2.x + Tomcat 9
JDK 17 + jakarta → Spring Boot 3.x + Tomcat 10
```

### 1.5 JavaSE 与 JavaEE 的关系

| | Java SE | Java EE / Jakarta EE |
| --- | --- | --- |
| 定位 | **标准库**：语言 + 核心类库（集合、IO、并发、JDBC、JNDI 的一部分、JavaMail 早期也在 SE） | **服务端扩展规范**：在 SE 之上加企业能力 |
| 内容 | `java.lang` / `java.util` / `java.io` / `java.util.concurrent` | Servlet、JPA、EJB、JMS、JTA、CDI、Bean Validation… |
| 能不能单独跑 | 能，`java -jar` 就行 | 不能，需要容器提供实现 |
| 谁管 | OpenJDK（JCP） | Eclipse 基金会（原 Oracle） |

**必须分清的一个混淆点**：JDBC 属于 **Java SE**（`java.sql.*` 在 JDK 里），但**连接池、分布式事务**这些企业能力在 EE 侧（JTA / DataSource）。面试说"JDBC 是 JavaEE 的"会被扣分。

另外 EE 内部还分档（Profile），不是所有服务器都要全实现：

| Profile | 包含 | 代表实现 |
| --- | --- | --- |
| Full Platform | 全部规范 | WildFly、WebLogic、WebSphere、GlassFish |
| Web Profile | Servlet/JSP/JPA/CDI/Bean Validation/JAX-RS 等 Web 相关 | Tomcat（只算部分）、Jetty、Undertow |
| Core Profile | 面向微服务的小型子集（Jakarta EE 10 引入） | 新兴，生态尚小 |

---

## 二、【重点】规范族逐个讲清

### 2.1 规范族总表（背这张表就够应付大部分面试）

| 规范 | 解决什么问题 | 代表 API / 包 | 现状 |
| --- | --- | --- | --- |
| **Servlet** | HTTP 请求-响应处理模型 | `jakarta.servlet.http.HttpServlet`、`HttpServletRequest` | **主流**，一切 Web 框架的地基 |
| **JSP** | 服务端模板渲染 HTML | `jakarta.servlet.jsp.*`、`${}` EL | **边缘**，被 Thymeleaf/前后端分离取代 |
| **JSF (Faces)** | 组件化服务端 UI（类似 ASP.NET WebForms） | `jakarta.faces.*`、`@ManagedBean`(旧) | **边缘**，国内几乎不用 |
| **JPA** | 对象关系映射（ORM）标准 | `jakarta.persistence.EntityManager`、`@Entity` | **主流**，Spring Data JPA 底层就是它 |
| **JDBC** | 统一的数据库访问接口（属于 SE） | `java.sql.Connection`、`PreparedStatement` | **主流**，所有 ORM 最终都走它 |
| **JTA** | 跨多个资源（多库/多 MQ）的分布式事务 | `jakarta.transaction.UserTransaction`、`@Transactional`(JTA 语义) | **边缘**，单体里还在，微服务基本弃用 |
| **JMS** | 面向消息中间件的统一 API | `jakarta.jms.ConnectionFactory`、`MessageListener` | **边缘**，被 AMQP/Kafka 原生客户端取代 |
| **JNDI** | 名字 → 对象的查找服务（"服务注册表"） | `InitialContext.lookup("java:comp/env/jdbc/ds")` | **边缘**，仅剩数据源查找残余 |
| **EJB** | 容器托管的业务组件（事务/安全/池化全自动） | `@Stateless`、`@Stateful`、`@Singleton`、`@MessageDriven` | **已被取代**，EE 11 标记废弃 |
| **CDI** | 依赖注入 + 上下文生命周期（EE 版 IoC） | `@Inject`、`@Named`、`@ApplicationScoped` | **主流**（在 EE 服务器内），相当于 EE 的 Spring |
| **Bean Validation** | 声明式参数校验 | `@NotNull`、`@Valid`、`Validator` | **主流**，Spring 里用得极广（Hibernate Validator 实现） |
| **JAX-RS** | RESTful Web 服务标准 | `@Path`、`@GET`、`@Produces` | **主流**（Jersey/RESTEasy），Spring MVC 是对标竞品 |
| **JAX-WS** | SOAP Web 服务标准 | `@WebService`、`@WebMethod` | **边缘**，遗留系统对接还在用 |
| **JSON-P / JSON-B** | JSON 解析(Processing) / JSON 绑定(Binding) | `JsonObject`、`Jsonb` | **边缘**，被 Jackson 全面压制 |
| **JavaMail (Jakarta Mail)** | 发邮件 | `jakarta.mail.Session`、`MimeMessage` | **小众但稳定**，验证码/通知还在用 |
| **JACC / JAAS** | 容器级授权 / 认证框架 | `Policy`、`Subject`、`LoginModule` | **边缘**，被 Spring Security / OAuth2 取代 |
| **Batch (JSR 352)** | 批处理作业（读-处理-写） | `JobOperator`、`ItemReader`/`ItemWriter` | **边缘**，被 Spring Batch 取代（同源思想） |
| **Concurrency Utilities (JSR 236)** | 容器管理线程池（禁止裸 new Thread） | `ManagedExecutorService` | **边缘**，Spring 的 `TaskExecutor` 替代 |
| **JCache (JSR 107)** | 统一缓存 API | `CacheManager`、`@CacheResult` | **边缘**，Spring Cache + Redis 更常用 |
| **WebSocket** | 全双工通信 | `@ServerEndpoint` | 小众，用 STOMP/Netty 更多 |
| **Security (Jakarta Security)** | 简化认证授权注解 | `@RolesAllowed`、`@PermitAll` | 边缘 |

**一句话总结现状**：活下来并被 Spring 吸收的是 **Servlet / JPA / Bean Validation / JAX-RS 思想 / CDI 思想**；被淘汰的是 **EJB / JSP / JSF / JAX-WS / JNDI 重度使用**；半死不活的是 **JTA / JMS / JACC**。

### 2.2 Web 层三兄弟：Servlet / JSP / JSF

**Servlet —— 唯一的地基**

```java
@WebServlet("/hello")            // 也可在 web.xml 配置
public class HelloServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        resp.setContentType("text/plain;charset=UTF-8");
        resp.getWriter().write("hello " + req.getParameter("name"));
    }
}
```

关键点：**一个 Servlet 实例会被多个线程并发调用**（单实例多线程），所以成员变量不能存请求数据 —— 这就是"Servlet 线程安全"面试题的根。Spring MVC 的 `DispatcherServlet` 本质就是一个 Servlet，一个 Servlet 接管所有请求再分发。

**JSP —— 服务端模板，已被淘汰**

```jsp
<%-- 本质：第一次访问被编译成 Servlet（.java → .class），之后当 Servlet 用 --%>
<h1>${user.name}</h1>
```

淘汰原因：逻辑与视图混在一起、调试难、前后端分离后不需要服务端渲染。今天只有老项目维护，新项目用 Thymeleaf（SSR）或 Vue/React（前后端分离）。

**JSF —— 组件化 UI，国内基本没见过**

状态保持在服务端 Session 里（组件树），页面交互要回传整个组件树，重、慢、与前端工程化格格不入。国外遗留的政府/银行系统还能见到。

### 2.3 数据层：JDBC / JPA / JTA 三者的分工

```
业务代码
   │
   ├─ JPA（@Entity / EntityManager）  ← ORM，面向对象
   │        └── 由 Hibernate 实现，底层发 SQL
   │
   ├─ JDBC（Connection / PreparedStatement） ← 面向 SQL，所有 ORM 最终形态
   │
   └─ 事务边界：本地事务(Connection.commit) 或 JTA（跨资源）
```

- **JDBC** 是 SE 的接口，`DriverManager.getConnection()` 或 `DataSource.getConnection()` 拿到连接。ORM 只是帮你生成 SQL 并执行 JDBC。
- **JPA** 是 EE 的 ORM 规范，**Hibernate 是它的最主流实现**（也是 JPA 规范的主要贡献者）。
- **JTA** 管"多个资源一起提交"，见第六章。

### 2.4 组件层：EJB 与 CDI（EE 的"两代 IoC"）

| | EJB | CDI |
| --- | --- | --- |
| 出现 | J2EE 1.0（1999） | Java EE 6（2009） |
| 定位 | 业务组件 + 容器服务（事务/安全/池化/远程） | 依赖注入 + 上下文生命周期 |
| 注入方式 | `@EJB`（只能注 EJB） | `@Inject`（任何 bean 都能注） |
| 生命周期 | 容器管池化、钝化/激活 | `@ApplicationScoped`/`@RequestScoped`/`@SessionScoped` |
| 现状 | 被 Spring 取代 | EE 服务器内部仍主流（对应 Spring 的 `@Component`+scope） |

**CDI 就是 Java EE 官方版的 Spring IoC**：`@Inject` ≈ `@Autowired`，`@Named` ≈ `@Component("name")`，`@ApplicationScoped` ≈ `@Singleton`（Spring 单例）。

```java
@ApplicationScoped
public class OrderService {
    @Inject OrderRepository repo;      // 相当于 @Autowired
    @Transactional                     // CDI 里的声明式事务（来自 JTA）
    public void create(Order o) { repo.save(o); }
}
```

### 2.5 校验：Bean Validation（活得最好的规范之一）

规范只定义**注解 + 接口**，实现是 Hibernate Validator。

```java
public class UserDTO {
    @NotBlank(message = "用户名不能为空")
    private String username;

    @Email @NotNull
    private String email;

    @Min(1) @Max(120)
    private Integer age;

    @Valid                      // 嵌套对象级联校验
    private AddressDTO address;
}
```

Spring Boot 里 `spring-boot-starter-validation` 一引入就能在 Controller 上用 `@Valid` / `@Validated` 触发，`MethodArgumentNotValidException` 交给全局异常处理器统一返回 —— 这就是"统一返回"的标准写法。**规范与实现分离**在这是最好例子：注解来自 `jakarta.validation.constraints`，执行由 Hibernate Validator 完成。

### 2.6 服务层对外：JAX-RS vs JAX-WS

| | JAX-RS | JAX-WS |
| --- | --- | --- |
| 风格 | REST（HTTP + JSON） | SOAP（XML 信封 + WSDL） |
| 注解 | `@Path` `@GET` `@Produces` | `@WebService` `@WebMethod` |
| 实现 | Jersey、RESTEasy、Apache CXF | CXF、Metro |
| Spring 对标 | **Spring MVC / WebFlux** | Spring Web Services |
| 现状 | 思想主流，但国内岗位基本用 Spring MVC 写 | 只在对接老系统/国企接口时遇到 |

```java
@Path("/users")
public class UserResource {
    @GET @Path("/{id}")
    @Produces(MediaType.APPLICATION_JSON)
    public User get(@PathParam("id") Long id) { return service.find(id); }
}
```

JAX-RS 和 Spring MVC 是**竞品关系**：注解几乎一一对应（`@Path`↔`@RequestMapping`、`@PathParam`↔`@PathVariable`、`@Produces`↔`produces`）。

### 2.7 剩下的"边缘规范"清单

| 规范 | 干什么 | 为什么现在少见 |
| --- | --- | --- |
| **JMS** | 队列/主题的统一 API（`Queue`/`Topic`） | 各家 MQ 有原生客户端且功能更强；Spring 的 `JmsTemplate`/`@JmsListener` 还能用，但国内多用 RabbitMQ/Kafka/RocketMQ 原生 |
| **JNDI** | 名字查对象，`java:comp/env/jdbc/ds` | 传统服务器在 `web.xml` 里配数据源全靠它；Spring Boot 直接 `spring.datasource.url` |
| **JavaMail** | 发邮件，`Session` + `MimeMessage` | 用得少但没替代品，Spring 的 `JavaMailSender` 就是对它的封装 |
| **JACC** | 容器级授权（谁能访问哪个 URL/EJB 方法），`web.xml` 的 `<security-constraint>` 靠它 | 配置写在 XML 里、不灵活，被 Spring Security 的过滤器链取代 |
| **JAAS** | 认证框架：`LoginModule` + `Subject` + `Policy` | 只在大数据生态（Kafka/Hadoop 的 SASL）里还活着 |
| **Batch** | 作业 = Job → Step → Reader/Processor/Writer | 思想被 Spring Batch 完整继承，EE 版几乎没人用 |
| **Concurrency Utilities** | `ManagedExecutorService`，容器管线程池 | 规范初衷是"别在 EJB 里裸 new Thread"；Spring 用 `@Async`+`ThreadPoolTaskExecutor` |
| **JCache** | `@CacheResult`、`CacheManager` | Spring Cache 抽象更好用，底层接 Redis/Caffeine |
| **JSON-P / JSON-B** | `Json.createObjectBuilder()` / `JsonbBuilder` | Jackson 事实垄断，国内没人碰 |

---

## 三、容器与运行环境：Web 容器 vs 应用服务器

### 3.1 两者的区别不是"大小"，是"实现了多少规范"

| | Web 容器（Servlet 容器） | 完整应用服务器（Full Platform） |
| --- | --- | --- |
| 代表 | **Tomcat**、Jetty、Undertow | **WildFly(JBoss)**、WebLogic、WebSphere、GlassFish、Payara |
| 实现规范 | Servlet、JSP、EL、WebSocket、JASPIC 等 Web 子集 | 全部：额外有 EJB、JMS、JTA、JCA、JACC、JavaMail… |
| 能不能放 EJB | **不能** | 能 |
| 部署单元 | WAR（或 jar） | EAR / WAR / EJB-JAR |
| 启动 | 秒级 | 几十秒到几分钟 |
| 内存 | 几百 MB | 1~4 GB 起 |
| 谁在用 | 几乎所有互联网公司 | 银行、保险、政务、老 ERP |

**为什么现在只用 Tomcat**：
1. EJB 的能力（事务、池化、远程调用）Spring 用 AOP + 代理全做了，不需要容器；
2. JMS 直接连 MQ 客户端，不需要容器内嵌消息中间件；
3. JTA 的 XA 在微服务里几乎不用（第六章）；
4. 应用服务器是**商业授权 + 重量级运维**（WebLogic 按 CPU 收费），云上不利于弹性扩缩。

### 3.2 内嵌容器彻底改了部署方式

**传统（外部容器）**：

```
写 WAR ──▶ 放进 tomcat/webapps ──▶ 启动 Tomcat ──▶ 访问 http://ip:8080/app
         (运维管容器，开发管包，环境不一致是常态)
```

**Spring Boot（内嵌容器）**：

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) { SpringApplication.run(App.class, args); }
}
```

```
打 fat jar（内嵌 Tomcat） ──▶ java -jar app.jar ──▶ 端口自己定
```

区别与收益：

| 维度 | 外置容器 | 内嵌容器 |
| --- | --- | --- |
| 部署物 | WAR | 可执行 jar |
| 启动入口 | 容器 | `main()` |
| 环境一致性 | 差（容器版本靠运维） | 好（依赖全在 jar 里） |
| 与 Docker/K8s | 需基础镜像装容器 | **天然一 jar 一容器** |
| 多实例 | 一个 Tomcat 放多个 WAR | 一进程一应用 |

内嵌容器（`spring-boot-starter-web` 默认 Tomcat，可换 Jetty/Undertow）是 Boot 能被云原生接纳的关键：**它把"运行环境"变成了"依赖"**。

---

## 四、【重点】EJB：一代霸主与它的死亡

### 4.1 EJB 是什么

Enterprise JavaBeans：**容器托管的业务组件**。你只写业务方法，容器负责给它套上一堆企业能力：

| 容器替你做的事 | 说明 |
| --- | --- |
| 事务 | `@TransactionAttribute(REQUIRED)`，方法进出自动 begin/commit |
| 安全 | `@RolesAllowed("admin")` 声明式鉴权 |
| 池化 | 实例放对象池，请求来了借用 |
| 生命周期 | `@PostConstruct` / `@PreDestroy` |
| 远程调用 | `@Remote` 接口，跨 JVM 就像本地调用（RMI/IIOP） |
| 定时 | `@Schedule` Timer Service |
| 并发保护 | 默认单线程模型，不用考虑线程安全 |

### 4.2 三种 Session Bean + MDB

| 类型 | 注解 | 有无状态 | 实例数 | 典型用途 |
| --- | --- | --- | --- | --- |
| **无状态** | `@Stateless` | 无会话状态 | 池化，多个 | 业务服务（最常见，对应 Spring 单例 Service） |
| **有状态** | `@Stateful` | 保存会话状态 | 每客户端一个，可钝化 | 购物车、多步向导（几乎没人用了） |
| **单例** | `@Singleton` | 全局唯一 | 1 个 | 缓存、计数器、启动初始化 |
| **消息驱动 MDB** | `@MessageDriven` | 无 | 池化 | 监听 JMS 队列，异步消费 |

```java
@Stateless                                  // 无状态会话 Bean
public class OrderServiceBean implements OrderService {

    @PersistenceContext                     // 容器注入 EntityManager
    private EntityManager em;

    @TransactionAttribute(TransactionAttributeType.REQUIRED)   // 默认值
    public void create(Order o) { em.persist(o); }             // 事务由容器开
}

@MessageDriven(activationConfig = {         // 消息驱动 Bean
        @ActivationConfigProperty(propertyName = "destinationType", propertyValue = "jakarta.jms.Queue"),
        @ActivationConfigProperty(propertyName = "destination", propertyValue = "java:/jms/queue/order")
})
public class OrderListener implements MessageListener {
    public void onMessage(Message msg) { /* 收到消息就干活，失败自动回滚重试 */ }
}
```

**EJB 调用链（容器拦截一切）**

```
客户端  ──▶  EJB 容器生成的代理（Stub）
                  │
                  ├─ 1. 安全检查（@RolesAllowed）
                  ├─ 2. 事务开启（TransactionManager.begin）
                  ├─ 3. 从池里借一个 Bean 实例
                  ├─ 4. 注入依赖（@EJB / @PersistenceContext）
                  ├─ 5. 执行业务方法 ← 你的代码只在这一步
                  ├─ 6. 事务提交/回滚
                  ├─ 7. 归还实例到池
                  └─ 8. 异常按 RemoteException / EJBException 包装返回
```

这个"代理套一切"的结构，正是后来 Spring AOP 的思路来源 —— **Spring 不是发明了新东西，是把 EJB 的容器能力从"必须跑在应用服务器里"改成"普通 Java 对象 + 动态代理"**。

### 4.3 EJB 为什么被 Spring 取代

| 原因 | 具体表现 |
| --- | --- |
| **必须依赖容器** | 单元测试要起一个应用服务器，或者写大量 Mock；不能 `new` 出来 |
| **接口强制** | EJB 2.x 必须写 `Home`/`Remote`/`Local` 接口 + `ejb-jar.xml`，一个业务类要配 4 个文件 |
| **重量级部署** | 改一行代码要重新打包 EAR、重启服务器（几分钟） |
| **远程调用默认透明** | 本地方法调用和远程调用写法一样，容易写出"循环远程调用"把性能打死 |
| **有状态 Bean 难维护** | 钝化/激活、超时、内存泄漏（会话多了撑爆） |
| **规范滞后** | 委员会式演进，一个 JSR 走几年；Spring 一年几个版本 |
| **侵入性强** | 业务类必须实现 EJB 接口，脱离容器就跑不起来 |

Spring 的解法（2003 年 Rod Johnson《Expert One-on-One J2EE Design and Development》提出）：

```
EJB：业务类 ──必须实现接口──▶ 部署进容器 ──▶ 容器给能力
Spring：普通 POJO ──动态代理/AOP──▶ 加事务(@Transactional)、加安全、加缓存
```

**EJB vs Spring Bean 对比表（面试直接背）**

| 维度 | EJB | Spring Bean |
| --- | --- | --- |
| 运行要求 | 必须应用服务器 | 普通 JVM，`main()` 就能跑 |
| 定义方式 | 实现接口 + 注解/XML | 任意 POJO + `@Component`/`@Bean` |
| 事务 | 容器 CMT（`@TransactionAttribute`） | AOP 代理（`@Transactional`） |
| 安全 | 容器 `@RolesAllowed` | Spring Security（过滤器链 + 方法级注解） |
| 依赖注入 | `@EJB`（只能注 EJB） | `@Autowired`（什么都能注） |
| 作用域 | Stateless/Stateful/Singleton | singleton/prototype/request/session |
| 远程调用 | 内建 RMI/IIOP | 需自己上 Dubbo/Feign/gRPC |
| 单元测试 | 难（要容器） | 易（`new` 出来或用 `@SpringBootTest`） |
| 启动速度 | 分钟级 | 秒级 |
| 现状 | EE 11 已标记废弃 | 事实标准 |

**但要说公道话**：EJB 的**思想**全部活下来了 —— 声明式事务、声明式安全、池化、MDB 对应 `@RabbitListener`/`@KafkaListener`。EJB 死于实现方式（重、绑容器），不是死于理念。

---

## 五、【重点】JPA 与 ORM

### 5.1 JPA 三件套：注解 + EntityManager + JPQL

```java
@Entity                              // 映射到一张表
@Table(name = "t_user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)   // 自增主键
    private Long id;

    @Column(name = "user_name", length = 32, nullable = false)
    private String userName;

    @OneToMany(mappedBy = "user", fetch = FetchType.LAZY, cascade = CascadeType.REMOVE)
    private List<Order> orders = new ArrayList<>();
}
```

| 能力 | API | 说明 |
| --- | --- | --- |
| 持久化上下文 | `EntityManager` | 一级缓存 + 脏检查 + 实体生命周期管理 |
| 增删改 | `persist` / `remove` / `merge` | 注意：`persist` 后**不一定立即发 SQL**，可能拖到 flush |
| 查 | `find(Class, id)` / `createQuery` | `find` 先查一级缓存 |
| 查询语言 | **JPQL** | 面向**实体**不是表：`SELECT u FROM User u WHERE u.userName = :n` |
| 原生 SQL | `createNativeQuery` | 复杂报表/多表统计用 |

```java
@PersistenceContext                 // EE 容器注入
private EntityManager em;

public User find(Long id) {
    return em.find(User.class, id);          // 等价于 SELECT ... WHERE id = ?
}

public List<User> byName(String n) {
    return em.createQuery("SELECT u FROM User u WHERE u.userName = :n", User.class)
             .setParameter("n", n).getResultList();   // JPQL，操作的是类名/字段名
}
```

**一级缓存在哪**：`EntityManager` 就是一级缓存（Persistence Context）。同一事务里 `find` 两次同一个 id，**只发一次 SQL**，第二次直接拿内存对象。`em.clear()` 清空。二级缓存（跨事务、跨 Session）默认关闭，Spring 里要用 `@Cacheable` 或 Ehcache 显式开。

**脏检查（dirty checking）**：事务提交时 Hibernate 把持久态对象与快照比对，字段变了自动发 `UPDATE`，所以 `user.setName("x")` 之后**不用调用 save**。这也是 Spring Data JPA 里 `findById` + setter 就能改库的原因，同时是一个常见坑（见 13 章）。

### 5.2 懒加载：JPA 最大的坑源

```java
@OneToMany(fetch = FetchType.LAZY)   // 默认就是 LAZY
private List<Order> orders;

user.getOrders().size();   // 此时才发 SQL（代理触发）
```

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `LazyInitializationException` | 事务已提交、Session 已关，代理失效 | 在事务内取完数据；或用 DTO 投影；或 `@Transactional` 包住整段 |
| N+1 查询 | 循环里逐个触发懒加载 | `@EntityGraph` / `JOIN FETCH` / `@BatchSize` |
| 序列化报错 | Jackson 序列化未初始化的代理 | 禁止实体直接返回给前端（用 DTO/VO） |

**最重要的一条纪律：实体（Entity）绝不作为接口返回类型**。原因：懒加载、循环引用（双向关联 JSON 死循环）、把数据库字段结构暴露给前端。这也是 DTO 存在的第一理由。

### 5.3 JPA（规范）vs Hibernate（实现）vs MyBatis（半自动）

| 维度 | JPA | Hibernate | MyBatis |
| --- | --- | --- | --- |
| 定位 | **规范**（只定义接口/注解） | JPA 的**实现**（也可以脱离 JPA 单独用） | **半自动 ORM**，不是 JPA 实现 |
| 关系映射 | 全自动，注解声明 | 全自动，最完整 | 手写映射（`resultMap`） |
| SQL 控制 | 弱（JPQL，生成的 SQL 不可控） | 弱到中（可开 `show_sql` 调） | **完全掌控**，SQL 就是你自己写的 |
| 学习曲线 | 中（概念多：持久化上下文/脏检查） | 高（性能调优深） | 低（会 SQL 就会） |
| 复杂查询 | 痛苦（多表统计要 Criteria 或原生 SQL） | 同左 | 舒服（直接写 SQL） |
| 数据库迁移 | 强（方言抽象，换库基本无感） | 强 | 弱（SQL 有方言差异） |
| 缓存 | 一级必开/二级可选 | 一级/二级/查询缓存 | 一级（SqlSession） |
| 单元测试 | 需嵌入式库或 mock | 同左 | 简单（SQL 可读） |
| 国内岗位 | Spring Data JPA | 与 JPA 同一套 | **国内主流** |

**选型结论（务实版）**：

```
互联网业务、SQL 复杂、要 DBA 审核执行计划  → MyBatis-Plus（国内 90% 的场景）
领域模型复杂、以对象操作为主、报表少     → JPA / Spring Data JPA
老外开源项目 / 快速原型                  → JPA
超高性能写入、批量                    → MyBatis + 手写批量 SQL
```

一句话记住：**JPA 是"你操作对象，框架想 SQL"；MyBatis 是"你写 SQL，框架帮你映射"**。So 叫"全自动 vs 半自动"。

---

## 六、事务：本地 → 分布式 → 最终一致

### 6.1 三个层次

| 层次 | 靠什么 | 适用 | 代价 |
| --- | --- | --- | --- |
| **本地事务** | 单库 `Connection.commit/rollback`（ACID） | 一个库、一个数据源 | 无 |
| **分布式事务（强一致）** | JTA + XA 两阶段提交（2PC） | 跨库、跨 MQ，且必须强一致 | 性能差、锁持有时间长、协调者单点 |
| **最终一致** | 消息 / TCC / Saga / 本地消息表 | 微服务（99% 的场景） | 业务要能容忍短暂不一致 |

### 6.2 JTA + XA 两阶段提交

```java
@Resource
private UserTransaction tx;      // 由应用服务器提供（JTA）

public void transfer() throws Exception {
    tx.begin();                                  // 全局事务开始
    accountDao.debit(1L, 100);                   // 资源 A（库1）参与
    accountDao.credit(2L, 100);                  // 资源 B（库2）参与
    tx.commit();                                 // 触发 2PC
}
```

**两阶段提交流程**

```
                ┌───────────────────────────────┐
                │  事务协调者 TransactionManager │
                └───────┬───────────────┬───────┘
        Phase 1 (准备)  │               │
              ┌─────────▼────┐   ┌──────▼────────┐
              │ 资源 A (库1) │   │ 资源 B (库2)  │
              │ prepare 成功 │   │ prepare 成功  │
              │ (写好 undo)  │   │ (写好 undo)   │
              └─────────┬────┘   └──────┬────────┘
                        │ 都 OK         │
        Phase 2 (提交)  │               │
              ┌─────────▼────┐   ┌──────▼────────┐
              │   commit     │   │   commit      │
              └──────────────┘   └───────────────┘

任一方 prepare 失败 → 全体 rollback
Phase 2 中协调者宕机 → 资源挂住等协调者恢复（阻塞！）
```

| 缺点 | 说明 |
| --- | --- |
| 阻塞 | 2PC 期间资源锁不释放，吞吐掉一半以上 |
| 协调者单点 | TM 挂了资源一直挂起 |
| 不支持长事务 | 持锁时间长，业务上不可接受 |
| MQ 支持差 | 很多 MQ 的 XA 实现不完整 |

**所以 JTA 在微服务里几乎不用**：微服务拆的是数据库，一次下单要跨订单库、库存库、支付库，2PC 会把三个服务串成一个强耦合的慢链条，直接违背微服务的可用性目标。

### 6.3 今天的分布式事务方案

| 方案 | 一致性 | 原理 | 代表 | 适用 |
| --- | --- | --- | --- | --- |
| **2PC/XA** | 强 | 协调者两阶段 | Atomikos、Narayana、Seata XA 模式 | 同机房少资源、老系统 |
| **TCC** | 最终（业务级） | Try 预留 → Confirm 确认 → Cancel 补偿 | Seata TCC、Hmily | 资金、库存等要可控的场景 |
| **Saga** | 最终 | 一串本地事务 + 反向补偿 | Seata Saga、Temporal | 长流程、跨多服务 |
| **AT（Seata）** | 最终 | 自动生成 undo_log 反向补偿，业务无侵入 | **Seata AT** | 国内最常见，改造成本最低 |
| **本地消息表 / 事务消息** | 最终 | 业务表 + 消息表同库同事务，定时投递 | RocketMQ 事务消息 | 异步解耦，最终一致 |

```
Seata AT 流程：
TM 开启全局事务 ─▶ 各 RM 执行本地 SQL 并写 undo_log ─▶ 全部成功则提交（异步删 undo_log）
                                                └─ 任一失败 ─▶ TM 通知各 RM 用 undo_log 反向回滚
```

**一句话结论**：能不用分布式事务就不用 —— 优先"业务上避免跨库写"，其次"消息最终一致"，最后才上 Seata。

---

## 七、消息：JMS vs AMQP，以及四大 MQ 怎么选

### 7.1 JMS 是规范，AMQP 是协议，别混

| | JMS | AMQP |
| --- | --- | --- |
| 是什么 | **Java API 规范**（JSR 343，JMS 2.0） | **线协议标准**（跨语言，1.0 版是 ISO 标准） |
| 抽象模型 | Queue（点对点）/ Topic（发布订阅） | Exchange（direct/fanout/topic/headers）+ Queue + Binding |
| 语言 | 只有 Java | 任何语言 |
| 实现 | ActiveMQ(Classic)、IBM MQ、HornetQ | RabbitMQ、Qpid |

```java
// JMS 2.0 发消息
@Resource(lookup = "java:/jms/queue/order")
private Queue orderQueue;
@Inject private JMSContext ctx;

public void send(String body) { ctx.createProducer().send(orderQueue, body); }
```

```java
// Spring 对 JMS 的封装（老项目常见）
@JmsListener(destination = "order.queue")
public void onMessage(String msg) { ... }
```

**Kafka 不是 JMS 也不是 AMQP**，它是自有的二进制协议 + 日志模型（partition/offset），JMS 那套"Queue/Topic"概念对不上。

### 7.2 四大 MQ 对比（选型表）

| 维度 | RabbitMQ | Kafka | RocketMQ | ActiveMQ(Classic) |
| --- | --- | --- | --- | --- |
| 语言/出身 | Erlang / Rabbit | Scala+Java / LinkedIn | Java / 阿里 | Java / Apache |
| 协议 | **AMQP**、MQTT、STOMP | 自有协议 | 自有协议（兼容部分） | **JMS**、AMQP、STOMP |
| 模型 | 交换机路由，最灵活 | 分区日志，顺序写 | 主题+队列，事务消息 | 传统队列 |
| 吞吐 | 万级 | **十万级~百万级** | 十万级 | 万级 |
| 延迟 | 微秒~毫秒 | 毫秒（批量更大） | 毫秒 | 毫秒 |
| 消息可靠 | 确认 + 持久化 | 副本 + ACK | 同步刷盘 + 主从 | 持久化 |
| 顺序消息 | 单队列可 | 分区内有序 | **支持严格顺序** | 弱 |
| 延迟消息 | 插件 | 不支持（靠外部） | **原生支持**（18 级） | 支持 |
| 事务消息 | 不支持（用 confirm） | 支持（0.11+ 事务） | **原生半消息** | 支持（JMS 事务） |
| 运维 | 简单，管理界面好 | 重（ZK/KRaft、分区规划） | 中等 | 简单 |
| 典型场景 | 业务解耦、路由复杂、中小规模 | 日志/埋点/流计算/大数据管道 | 电商交易、订单、金融 | 遗留系统集成 |

**选型口诀**：
- 业务解耦、路由灵活、量不大 → **RabbitMQ**
- 日志、埋点、流式、要回放历史 → **Kafka**
- 交易/订单、要顺序 + 延迟 + 事务消息 → **RocketMQ**
- 维护老系统、必须 JMS 接口 → ActiveMQ

---

## 八、架构演进主线（这一章是全文的骨架）

### 8.1 时间轴

```
1999 ─┬─ J2EE 1.2：EJB 重容器时代
      │    Servlet + JSP + EJB + 部署描述符(web.xml/ejb-jar.xml)
      │    痛点：一个业务类配 4 个文件，改一行重启服务器 3 分钟，测试必须起应用服务器
      │
2003 ─┼─ 反叛：《Expert One-on-One J2EE Design and Development》→ Spring Framework 1.0
      │    POJO + IoC + AOP，把"容器能力"变成"普通 Java 对象 + 代理"
      │
2004 ─┼─ SSH：Struts 1/2 + Spring + Hibernate
      │    Struts 管 MVC，Spring 管 bean 与事务，Hibernate 管 ORM
      │    痛点：XML 配置爆炸（struts-config.xml + applicationContext.xml + hbm.xml）
      │
2009 ─┼─ Java EE 6：CDI + JAX-RS + Bean Validation；Spring 3 支持注解配置
      │
2013 ─┼─ SSM：Spring MVC + Spring + MyBatis
      │    Struts 因漏洞频发(2013-2017 连续 S2-xxx)退场，Spring MVC 上位
      │    MyBatis 因"SQL 可控"在国内胜出；配置仍在 XML（web.xml + spring-*.xml + mybatis.xml）
      │
2014 ─┼─ Spring Boot 1.0：约定优于配置
      │    内嵌 Tomcat + starter 依赖 + 自动配置 + 一个 application.yml
      │    消灭：web.xml、依赖版本地狱、外部容器部署
      │
2015 ─┼─ Spring Cloud：微服务
      │    Eureka/Nacos 注册发现、Ribbon/LoadBalancer 负载、Feign 声明式调用、
      │    Gateway 网关、Config 配置中心、Hystrix/Sentinel 熔断
      │
2017 ─┼─ 容器化：Docker + K8s → 云原生
      │    一 jar 一镜像、滚动发布、HPA 弹性、Service 就是负载均衡
      │    Spring Cloud 部分组件被 K8s 原生能力替代（注册/配置/网关）
      │
2020 ─┼─ Jakarta EE 9：javax → jakarta
      │
2022 ─┼─ Spring Boot 3 / Spring 6：基线 JDK 17 + Jakarta EE 9+，GraalVM 原生镜像
      │
2024 ─┴─ Serverless / FaaS：函数即服务，按调用计费，冷启动是主要矛盾
```

### 8.2 代际对比表：每一代解决了上一代的什么

| 代际 | 技术栈 | 解决了上一代什么痛点 | 自己引入的新痛点 |
| --- | --- | --- | --- |
| **EJB 重容器** | J2EE + EJB + 应用服务器 | 让企业开发标准化（事务/安全/池化不用自己写） | 重、绑容器、难测试、部署慢 |
| **SSH** | Struts + Spring + Hibernate | POJO 化，摆脱 EJB 容器；ORM 摆脱手写 JDBC | XML 配置爆炸，Struts 漏洞多 |
| **SSM** | Spring MVC + Spring + MyBatis | MVC 更干净，SQL 可控易调优 | 配置仍然多（web.xml/starter 前夜），依赖版本冲突 |
| **Spring Boot** | 自动配置 + starter + 内嵌容器 | 消灭 XML、消灭版本地狱、`java -jar` 即跑 | 单体膨胀成"大泥球"，一个 jar 几十个模块 |
| **Spring Cloud** | 注册发现 + 网关 + 配置中心 + 熔断 | 单体无法独立扩缩/独立发布/技术栈绑定 | 分布式复杂度爆炸：链路追踪、分布式事务、数据一致性 |
| **云原生/K8s** | 容器 + 编排 + 服务网格 | 环境不一致、发布不弹性、运维靠人 | 学习曲线陡、可观测性要求高、平台团队成本 |
| **Serverless** | FaaS + 事件驱动 | 不用管服务器，按量付费，缩到 0 | 冷启动、状态难存、调试难、厂商锁定 |

**一条主线看穿**：每一代都是**把复杂度从"开发者手工处理"转移到"平台/框架自动处理"**，代价是**抽象层加厚、排查问题变难**。所以架构演进不是"新的比旧的强"，而是"在当时的规模与团队下，哪层的复杂度更便宜"。

```
抽象层次 ↑
   Serverless    ▏函数
   K8s/云原生    ▏容器编排
   Spring Cloud  ▏服务治理
   Spring Boot   ▏应用装配
   SSM/SSH       ▏分层框架
   EJB           ▏容器托管
                 └──────────────────▶ 时间
   越往上：开发者写得越少，平台要求越高
```

---

## 九、分层与规范落地

### 9.1 三层 + 职责边界（说清"什么该写在哪"）

| 层 | 只做 | 绝不做 |
| --- | --- | --- |
| **Controller** | 接参、参数校验、调 Service、组装返回、异常上抛 | 写业务判断、直接调 Mapper、开事务 |
| **Service** | 业务编排、事务边界、跨表/跨服务协调 | 处理 `HttpServletRequest`、拼 JSON |
| **Mapper/DAO** | 单表/多表 SQL 与映射 | 写业务 if-else、调别的 Service |

```
HTTP 请求
   │
   ▼
Controller  ── DTO(入参) ──▶ Service ── BO/PO ──▶ Mapper ──▶ DB
   │                            │
   └──── VO(出参) ◀─────────────┘
```

**判断分层是否写歪的三个信号**：Controller 里出现 `if (status == 2)`；Service 里出现 `request.getHeader`；Mapper 接口里出现两个以上业务分支。

### 9.2 DTO / VO / PO / BO 到底怎么分

| 缩写 | 全称 | 面向谁 | 特征 |
| --- | --- | --- | --- |
| **PO** | Persistent Object | 数据库 | 与表一一对应，字段 = 列，含 `@Table`/`@Id` |
| **DTO** | Data Transfer Object | 接口入参/跨服务传输 | 只带需要传的字段，带校验注解 |
| **VO** | View Object | 前端 | 已格式化好（日期转字符串、枚举转中文、脱敏手机号） |
| **BO** | Business Object | Service 内部 | 聚合多个 PO + 业务计算中间结果 |

```java
// PO：数据库映射，不直接暴露
@Entity @Table(name = "t_user")
public class UserPO { private Long id; private String phone; private Integer status; }

// DTO：入参，带校验
public class UserCreateDTO { @NotBlank private String name; @Pattern(regexp = "^1\\d{10}$") private String phone; }

// VO：出参，脱敏 + 格式化
public class UserVO { private Long id; private String name; private String phoneMasked; private String statusText; }
```

**为什么非要分**（面试重点）：
1. **安全**：PO 直接返回会把 `password`、`id_card`、内部字段全吐出去；
2. **解耦**：数据库改字段不影响前端契约；
3. **校验**：只有 DTO 上挂 `@NotBlank`，PO 上挂校验等于把数据库约束和接口约束混一起；
4. **懒加载/序列化**：PO 返回会触发延迟加载和循环引用（JPA 双向关联直接栈溢出）。

**小团队的懒办法**（诚实版）：DTO 和 VO 合成一个 `XxxReq`/`XxxResp`，PO 单独留。别为了四个概念写四套类，那是过度设计。

### 9.3 包结构与统一返回

```
com.example.order
├── controller        OrderController
├── service           OrderService, impl/OrderServiceImpl
├── mapper            OrderMapper（MyBatis 接口）
├── entity            OrderPO（或 domain/）
├── dto               OrderCreateDTO, OrderQueryDTO
├── vo                OrderVO, OrderDetailVO
├── convert           OrderConvert（PO ↔ VO 转换）
├── config            MybatisConfig, WebConfig
├── common            Result, PageResult, BizException, ErrorCode
└── job               OrderTimeoutJob
```

**统一返回 + 统一异常**

```java
@Data
public class Result<T> {
    private int code;        // 0 成功，非 0 业务错误码
    private String msg;
    private T data;

    public static <T> Result<T> ok(T data) { ... }
    public static <T> Result<T> fail(int code, String msg) { ... }
}

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BizException.class)                       // 业务异常 → 200 + 错误码
    public Result<Void> handleBiz(BizException e) { return Result.fail(e.getCode(), e.getMessage()); }

    @ExceptionHandler(MethodArgumentNotValidException.class)    // 校验异常 → 400
    public Result<Void> handleValid(MethodArgumentNotValidException e) { ... }

    @ExceptionHandler(Exception.class)                          // 兜底，绝不把堆栈返给前端
    public Result<Void> handleOther(Exception e) { log.error("unexpected", e); return Result.fail(500, "系统繁忙"); }
}
```

**异常分层原则**：`Mapper` 抛技术异常（SQL 异常）→ `Service` 捕获转成 `BizException`（业务异常，带错误码）→ `Controller` 不 catch，交给 `@RestControllerAdvice`。**业务异常不打堆栈（`log.warn`），系统异常必须打堆栈（`log.error`）** —— 否则日志被可预期的业务失败淹没。

### 9.4 接口版本管理

| 方式 | 示例 | 优点 | 缺点 |
| --- | --- | --- | --- |
| URL 路径 | `/api/v1/orders` | 最直观，网关好路由 | URL 变长 |
| Header | `Api-Version: 1` | URL 干净 | 调试/抓包不直观 |
| 参数 | `?version=1` | 简单 | 污染业务参数 |
| 内容协商 | `Accept: application/vnd.x.v2+json` | 最 RESTful | 前端不友好 |

**实践**：**URL 路径版本号 + 只保留两个大版本**。老版本标记 `@Deprecated`，加响应头 `Deprecation`，设下线日期，用网关统计老版本流量到 0 再删。

---

## 十、企业级横切关注点

| 关注点 | 规范/标准 | 主流落地 | 要点 |
| --- | --- | --- | --- |
| **日志** | SLF4J（门面） | Logback（Boot 默认）/ Log4j2 | 用门面不用实现；异步 + 滚动；MDC 放 traceId |
| **参数校验** | **Bean Validation**（JSR 380） | Hibernate Validator | 分组校验 `@Validated(Add.class)`；`@Valid` 级联；自定义注解 |
| **认证** | — | Spring Security / Shiro / Sa-Token | 认证 = 你是谁；授权 = 你能干啥 |
| **授权** | — | RBAC（用户-角色-权限） | `@PreAuthorize("hasRole('ADMIN')")` |
| **缓存** | **JCache**（JSR 107） | Spring Cache + Redis/Caffeine | 缓存穿透/击穿/雪崩；缓存与 DB 双写一致性 |
| **定时任务** | EJB Timer（旧） | `@Scheduled` / XXL-JOB / Quartz / ElasticJob | 单机 `@Scheduled` 在多实例下会重复执行 |
| **文件上传** | Servlet `Part` / `MultipartFile` | OSS/MinIO | 大小限制、类型白名单、不要用原始文件名存盘 |
| **国际化** | `ResourceBundle` / `MessageSource` | `messages_zh_CN.properties` | `LocaleResolver` 决定语言 |
| **链路追踪** | — | Micrometer Tracing / SkyWalking | traceId 贯穿日志 |

### 10.1 认证 vs 授权（一句话区分）

```
认证 Authentication：你是谁 → 登录、校验密码/JWT 签名 → 得到身份（principal）
授权 Authorization ：你能干什么 → 查角色/权限 → 决定放行或 403
```

**RBAC 五张表**：`user` / `role` / `permission`（或 `menu`）/ `user_role` / `role_permission`。Spring Security 里就是 `UserDetails` + `GrantedAuthority`。

```java
@PreAuthorize("hasAuthority('order:delete')")   // 方法级授权，权限码来自 RBAC
@DeleteMapping("/{id}")
public Result<Void> delete(@PathVariable Long id) { service.delete(id); return Result.ok(null); }
```

### 10.2 日志规范（最小可用集）

```xml
<!-- logback-spring.xml 关键点：异步 + 按天滚动 + 保留 30 天 -->
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
  <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
    <fileNamePattern>logs/app.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
    <maxFileSize>100MB</maxFileSize>
    <maxHistory>30</maxHistory>
  </rollingPolicy>
</appender>
```

```java
// 用占位符，不要字符串拼接（级别不满足时零开销）
log.info("order created, id={}, userId={}", order.getId(), order.getUserId());
// 异常必须把 throwable 作为最后一个参数，否则丢堆栈
log.error("pay callback failed, orderId={}", orderId, e);
```

**日志级别纪律**：`ERROR` = 需要人介入（告警）；`WARN` = 可恢复异常（业务校验失败）；`INFO` = 关键流程节点（请求进出、状态流转）；`DEBUG` = 排查用，生产关闭。

### 10.3 缓存三大问题的标准答法

| 问题 | 现象 | 解法 |
| --- | --- | --- |
| 穿透 | 查不存在的数据，每次都打到 DB | 空值缓存（短 TTL）+ 布隆过滤器 |
| 击穿 | 热点 key 过期瞬间大量并发打到 DB | 互斥锁重建 / 逻辑过期不删 key |
| 雪崩 | 大量 key 同时过期或 Redis 挂了 | TTL 加随机值 + 多级缓存 + 熔断降级 |

---

## 十一、构建与依赖规范

### 11.1 Maven 与 Gradle 怎么选

| 维度 | Maven | Gradle |
| --- | --- | --- |
| 配置 | XML `pom.xml`，啰嗦但确定 | Groovy/Kotlin DSL，简洁可编程 |
| 构建速度 | 慢（无增量） | 快（增量 + 构建缓存 + daemon） |
| 生命周期 | 固定（clean/compile/test/package/install/deploy） | 任务图，自由 |
| 学习曲线 | 低（照着抄） | 中（要懂 DSL） |
| 生态 | 企业 Java 绝对主流 | Android 标配，新项目渐多 |
| 结论 | **后端常规项目继续用 Maven** | 多模块大型项目/安卓用 Gradle |

### 11.2 依赖冲突：企业级排查的固定动作

```bash
mvn dependency:tree                          # 看完整依赖树
mvn dependency:tree -Dincludes=org.slf4j     # 只看某个 artifact 从哪来
mvn dependency:tree -Dverbose -Dincludes=:slf4j-api
mvn dependency:analyze                       # 找出"声明了没用"和"用了没声明"
mvn -U clean package                         # 强制更新快照
```

**冲突的典型症状与判断**：

| 症状 | 常见原因 |
| --- | --- |
| `NoSuchMethodError` / `NoClassDefFoundError` | 同一个库两个版本，Maven 选了旧的 |
| `ClassNotFoundException: javax.servlet.*` | 用了 Tomcat 10 但依赖还是 javax 版 |
| `SLF4J: Class path contains multiple SLF4J bindings` | 同时有 logback 和 log4j2 |
| 启动报 `Unable to start ServletWebServerApplicationContext` | spring-web 与 spring-core 版本不一致 |

**Maven 的仲裁规则**（面试常问）：
1. **最短路径优先**：直连的依赖永远赢过传递依赖；
2. **先声明优先**：路径长度相同时，`pom.xml` 里写在前的赢。
   所以"用谁"要显式写 `<dependency>`，别指望传递依赖的运气。

```xml
<!-- 排除一个不想要的传递依赖 -->
<dependency>
  <groupId>com.example</groupId>
  <artifactId>some-starter</artifactId>
  <version>1.0.0</version>
  <exclusions>
    <exclusion><groupId>org.slf4j</groupId><artifactId>slf4j-log4j12</artifactId></exclusion>
  </exclusions>
</dependency>
```

### 11.3 多模块划分与 BOM

```
shop-parent (pom 打包，只做 dependencyManagement)
├── shop-common      工具类、Result、异常、常量（不依赖业务）
├── shop-api         对外 DTO/Feign 接口（被其他服务依赖）
├── shop-dao         实体 + Mapper
├── shop-service     业务逻辑
├── shop-web         启动类 + Controller（唯一可执行模块）
└── shop-job         定时任务/消费者
```

```xml
<!-- 父 pom：只统管版本，不引入依赖 -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.2.5</version>
      <type>pom</type><scope>import</scope>   <!-- import 才有 BOM 效果 -->
    </dependency>
  </dependencies>
</dependencyManagement>
```

**BOM 的意义**：一处声明版本，全项目生效，杜绝"十个模块八种 Jackson 版本"。Spring Boot 的 `spring-boot-dependencies` 本身就是 BOM，所以引 starter 从不写版本号。

**划分纪律**：依赖方向单向（web → service → dao → common），**绝不出现 dao 依赖 service**。用 `mvn dependency:analyze` + ArchUnit 可以在 CI 里卡住违规依赖。

---

## 十二、编码规范与工程实践

### 12.1 命名（见名知意，别用缩写）

| 类型 | 规范 | 反例 |
| --- | --- | --- |
| 类 | 大驼峰，名词 | `DoThing`、`Manager2` |
| 方法 | 小驼峰，动词开头 | `data()`、`handle()` |
| 常量 | 全大写下划线 | `maxNum` |
| 布尔 | `is/has/can` 开头 | `flag`、`status2` |
| 包 | 全小写，单数 | `Utils.Package`、`com.a.B` |
| 表/列 | 小写下划线 | `tUser`、`userName`（除非团队约定驼峰） |

**方法命名的动词表**：`get/find/query`（查）、`create/add/save`（增）、`update/modify`（改）、`delete/remove`（删）、`exists/check`（判断）、`convert/to`（转换）。同一个语义别混用三种词。

### 12.2 提交规范（Conventional Commits，与 000 文档不重复的部分）

```
<type>(<scope>): <subject>

feat(order): 支持订单超时自动关闭
fix(pay): 修复回调重复处理导致重复入账
refactor(user): 抽取手机号脱敏工具
docs(readme): 补充本地启动说明
test(order): 补充退款幂等单测
chore(deps): 升级 spring-boot 3.2.5
```

| type | 含义 | 是否进 CHANGELOG |
| --- | --- | --- |
| feat | 新功能 | 是（minor） |
| fix | 修 bug | 是（patch） |
| perf | 性能优化 | 是 |
| refactor | 重构（不改行为） | 否 |
| docs / style / test / chore / ci | 文档/格式/测试/杂务/CI | 否 |
| `BREAKING CHANGE:` 脚注 | 不兼容变更 | 是（major） |

### 12.3 代码分层反例（面试让你"指出问题"时用）

```java
// ❌ 反面教材：Controller 里什么都干
@PostMapping("/order")
public Result<?> create(@RequestBody Map<String, Object> body) {
    // 1. 用 Map 接参 → 没有校验、没有类型、字段拼错运行时才炸
    String phone = (String) body.get("phone");
    if (phone == null || phone.length() != 11) return Result.fail(400, "手机号错");  // 手写校验
    // 2. 直接操作 Mapper → 绕过 Service/事务
    UserPO u = userMapper.selectByPhone(phone);
    // 3. 业务逻辑堆在 Controller
    if (u.getStatus() == 0) return Result.fail(403, "用户已禁用");
    // 4. try-catch 把异常吞掉，只留一句中文
    try { orderMapper.insert(...); } catch (Exception e) { return Result.fail(500, "下单失败"); }
    return Result.ok(null);
}
```

```java
// ✅ 正解：入口薄、逻辑居中、数据在底层
@PostMapping("/orders")
public Result<OrderVO> create(@RequestBody @Valid OrderCreateDTO dto) {
    return Result.ok(orderService.create(dto));      // 校验交给注解，异常交给 Advice
}
```

四个问题点对应四条原则：**入参用 DTO 不用 Map、Controller 不碰 Mapper、事务在 Service、异常不吞**。

### 12.4 单元测试与覆盖率

| 层次 | 工具 | 该测什么 |
| --- | --- | --- |
| 单元测试 | JUnit 5 + Mockito | Service 的分支逻辑、边界、异常路径 |
| 切片测试 | `@WebMvcTest` / `@DataJpaTest` | Controller 的参数校验与序列化、Repository 的 SQL |
| 集成测试 | `@SpringBootTest` + Testcontainers | 跨层链路、事务、MQ |
| 覆盖率 | **JaCoCo** | 行覆盖 ≥ 60%，**核心 Service 分支覆盖 ≥ 80%** |

```java
@Test
void 库存不足时应抛业务异常() {
    given(stockMapper.selectForUpdate(1L)).willReturn(new Stock(1L, 0));
    assertThatThrownBy(() -> orderService.create(dto))
        .isInstanceOf(BizException.class)
        .hasMessageContaining("库存不足");
}
```

**覆盖率的正确用法**：它是**发现盲区的工具，不是考核指标**。100% 覆盖的烂测试（只断言不抛异常）没有任何价值；测试要测**行为**（返回值、状态变化、抛出的异常），不是测"代码被执行过"。

---

## 十三、常见坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| **javax / jakarta 混用** | `ClassNotFoundException: javax.servlet.http.HttpServletRequest`，或 `NoSuchMethodError` | Boot 3 全线用 `jakarta.*`；把老依赖升级到 jakarta 版（Tomcat 10、Druid 1.2.20+、springdoc）；`mvn dependency:tree -Dincludes=javax.*` 找出残留 |
| **依赖冲突** | `NoSuchMethodError`、启动即挂 | `mvn dependency:tree -Dverbose` 定位；`<exclusions>` 排除；用 BOM 统管版本 |
| **事务不生效** | `@Transactional` 加了但没回滚 | 详见 004：方法非 public、同类内自调用（绕过代理）、异常被 catch、异常类型不在 `rollbackFor` 内、类没被 Spring 管理 |
| **循环依赖** | Boot 2.6+ 启动报 `BeanCurrentlyInCreationException` | 别用 `@Lazy` 糊；抽第三个 bean 或改事件解耦；Boot 2.6 起默认禁止循环依赖是对的 |
| **懒加载异常** | `LazyInitializationException` | 事务内取数据；用 `@EntityGraph`/`JOIN FETCH`；对外返回 DTO |
| **N+1 查询** | 一个列表接口发了几百条 SQL | `@BatchSize`、`JOIN FETCH`、MyBatis 用 `<collection>` 一次查完 |
| **序列化问题** | 双向关联 JSON 死循环、`LocalDateTime` 报错 | 用 DTO；`@JsonIgnore` 断环；`JavaTimeModule`（Boot 已自带） |
| **时区** | 库里 8 小时偏差、跨时区显示错 | 统一 UTC 存储 + `serverTimezone=Asia/Shanghai`；`LocalDateTime` vs `Instant` 想清楚；MySQL `datetime` 不带时区 |
| **大事务** | 接口慢、锁等待、连接池打满 | 事务里不要放 RPC/HTTP/发 MQ/大文件；先查再写；`@Transactional` 粒度收到最小方法 |
| **Map 接参** | 字段名拼错、无校验、无文档 | 用 DTO + `@Valid` |
| **日志打字符串拼接** | 生产日志拖慢性能 | 用 `{}` 占位符 |
| **`@Scheduled` 多实例重复执行** | 定时任务跑 N 次 | 用分布式调度（XXL-JOB）或加分布式锁 |
| **自增 id 暴露业务量** | 竞对能算出日订单量 | 对外用雪花 ID/UUID，内部自增 |
| **静态变量存请求数据** | 并发串数据 | 请求数据只在方法栈内；`ThreadLocal` 用完必须 `remove()`（线程池复用会脏） |

### 13.1 时区问题的判断顺序

```
1. 数据库列类型：DATETIME(不带时区) / TIMESTAMP(带时区转换) → 团队必须统一，推荐 DATETIME + 存 UTC 或统一存东八区
2. 连接串：jdbc:mysql://...?serverTimezone=Asia/Shanghai
3. JVM：-Duser.timezone=Asia/Shanghai（容器里默认 UTC 是重灾区）
4. 序列化：Jackson 的 date-format / time-zone 配置
5. 前端：按用户时区渲染
```

四层任何一层不一致，就会出现"存进去对、查出来差 8 小时"。

---

## 十四、面试必答清单

**1. Java EE 是什么？和 Java SE 什么关系？**
Java EE 是**一套服务端企业开发规范**（不是产品），在 Java SE 标准库之上扩展企业能力（Servlet/JPA/EJB/JMS/JTA 等），规定接口不提供实现，必须由容器或框架实现才能运行。SE 是语言 + 核心类库，能独立跑；EE 必须跑在实现了规范的容器里。核心 API 包从 `javax.*` 变为 `jakarta.*`（Jakarta EE 9 起）。

**2. JCP 和 JSR 是什么？**
JCP 是 Java 规范的制定流程与组织，JSR 是具体提案编号（Servlet 3.1 = JSR 340，JPA 2.2 = JSR 338）。规范落地需要参考实现（RI）与兼容性测试套件（TCK）。

**3. Java EE 到 Jakarta EE 发生了什么？为什么 Spring Boot 3 要 JDK 17？**
Oracle 2017 年把 Java EE 捐给 Eclipse 基金会，但"Java"商标未转让，所以 Jakarta EE 9 把命名空间从 `javax.*` 全部改为 `jakarta.*`。Spring Framework 6 / Boot 3 的基线就是 Jakarta EE 9+（因此最低 JDK 17），Tomcat 也必须 10+。这就是"Boot 2 升 Boot 3 要改 import"的根因。

**4. Tomcat 和 WebLogic / WildFly 有什么区别？为什么现在只用 Tomcat？**
Tomcat 是 Servlet 容器，只实现 Web 子集（Servlet/JSP/WebSocket），不能放 EJB；WebLogic/WildFly 是完整应用服务器，实现全部规范（含 EJB/JMS/JTA/JCA），但重、启动慢、商业授权贵。Spring 用 AOP 替代了 EJB 的容器能力，MQ 用原生客户端替代容器内 JMS，所以只需要一个 Servlet 容器。

**5. EJB 有哪几种？**
`@Stateless`（无状态，池化，最常用）、`@Stateful`（有状态，每客户端一实例，可钝化）、`@Singleton`（全局唯一）、`@MessageDriven`（MDB，监听 JMS 异步消费）。

**6. EJB 为什么被 Spring 取代？**
①必须跑在应用服务器里，单元测试几乎不可能；②强制接口 + 多个 XML 文件，配置繁重；③部署慢（改一行重启几分钟）；④远程调用透明导致误用；⑤有状态 Bean 难维护；⑥规范演进慢、侵入性强。Spring 用"普通 POJO + 动态代理/AOP"实现了同样的声明式事务、安全、池化，且能脱离容器运行。但要承认：EJB 的**理念**（声明式事务/安全）被完整继承。

**7. EJB 和 Spring Bean 的核心区别一句话？**
EJB 的能力**由容器提供**（必须部署进应用服务器），Spring Bean 的能力**由代理提供**（普通 JVM 即可运行）。

**8. JPA 和 Hibernate 什么关系？JPA 和 MyBatis 怎么选？**
JPA 是**规范**，Hibernate 是它最主流的**实现**（Spring Data JPA 底层也是 Hibernate）。JPA 是**全自动 ORM**：操作对象，框架生成 SQL；MyBatis 是**半自动**：你写 SQL，框架做映射。选型：SQL 复杂/需要 DBA 调优/国内业务系统 → MyBatis(-Plus)；领域模型复杂、报表少、追求移植性 → JPA。

**9. JPA 的一级缓存和脏检查是什么？**
`EntityManager`（持久化上下文）就是一级缓存：同一事务内 `find` 同一 id 只发一次 SQL。脏检查：提交时把持久态对象与加载时快照比对，字段有变化自动发 UPDATE，所以 setter 后不需要显式 save。副作用是"改了没想改的字段也被更新"。

**10. 懒加载为什么会抛 LazyInitializationException？**
LAZY 关联返回的是代理对象，真正访问集合时才发 SQL；如果此时事务已提交、Session 已关闭，代理无法初始化就抛异常。解法：事务内取完数据、用 `JOIN FETCH`/`@EntityGraph` 一次查出来、或转成 DTO。

**11. 什么是 N+1 查询？怎么解决？**
查 1 条主表后，为每条记录各查一次关联表，共 N+1 条 SQL。解决：`JOIN FETCH` / `@EntityGraph` / `@BatchSize` / MyBatis 用嵌套 `<collection>` 一次查完 / 干脆不用 ORM 关联直接写联表 SQL。

**12. JTA 是什么？为什么微服务里不用了？**
JTA 是跨多个资源（多库、库+MQ）的分布式事务规范，底层是 XA 两阶段提交。缺点：2PC 期间锁不释放、协调者单点、吞吐骤降、对 MQ 支持不完整。微服务拆库后跨服务写很常见，2PC 会把服务串成强耦合慢链，违背可用性目标，所以改用最终一致（Seata AT/TCC/Saga、本地消息表、RocketMQ 事务消息）。

**13. 分布式事务有哪些方案？**
强一致：2PC/XA；最终一致：TCC（Try-Confirm-Cancel，业务补偿）、Saga（长流程反向补偿）、Seata AT（undo_log 自动回滚）、本地消息表/事务消息（业务与消息同库同事务 + 定时投递）。原则：能业务规避就不上分布式事务。

**14. 消息队列怎么选？JMS 和 AMQP 区别？**
JMS 是 Java 的 API 规范（Queue/Topic），AMQP 是跨语言线协议（Exchange/Queue/Binding）。选型：业务解耦/路由灵活 → RabbitMQ；日志埋点/流式/要回放 → Kafka；交易订单/要顺序+延迟+事务消息 → RocketMQ；必须 JMS 接口的老系统 → ActiveMQ。

**15. 分层架构里 Controller/Service/Mapper 各管什么？为什么不能混？**
Controller 只管协议层（接参、校验、返回），Service 管业务编排与事务边界，Mapper 只管数据访问。混在一起会导致：校验散落、事务粒度失控、SQL 无法复用、单测无法进行（要起 Web 容器）。

**16. DTO/VO/PO/BO 为什么要分？**
PO 对应表结构，直接返回会泄露敏感字段并触发懒加载/循环引用；DTO 承载入参与校验；VO 承载已脱敏、已格式化的展示数据；BO 是 Service 内部的业务聚合。本质是**让数据库结构、接口契约、展示需求三者解耦**。

**17. Spring 到底取代了 Java EE 的哪些部分？**
取代：EJB（→ `@Component`+`@Transactional`+AOP）、JSF（→ Spring MVC/Thymeleaf）、JMS 客户端（→ `JmsTemplate`/`@RabbitListener`）、JTA（→ `DataSourceTransactionManager` 本地事务）、JACC/JAAS（→ Spring Security）、Batch（→ Spring Batch）、Concurrency（→ `TaskExecutor`/`@Async`）、JCache（→ Spring Cache）。**没取代而是复用**：Servlet API（Spring MVC 就跑在 Servlet 上）、Bean Validation（直接用 Hibernate Validator）、JPA（用 Hibernate，Spring Data JPA 只是封装）。

**18. Spring 和 Java EE 现在是什么关系？**
不是对抗关系而是**收敛**：Spring 6 / Boot 3 基线是 Jakarta EE 9+（用 `jakarta.*`），Servlet、JPA、Bean Validation、JAX-RS 语义都直接沿用；Java EE 也从 Spring 借了注解风格（CDI 的 `@Inject`、Java EE 6 的轻量化）。今天可以说：**Spring 是 Jakarta EE 规范最主流的实现与扩展平台**。

**19. 什么是 Profile？**
Java EE 把规范分档（Full Platform / Web Profile / Core Profile），服务器只实现某一档即可宣称兼容，避免"为了用 Servlet 拖一整套 EJB"。Spring Boot 的 `application-dev.yml` 那种 profile 是同名不同物，别混。

**20. 内嵌容器改变了什么？**
部署物从 WAR 变成可执行 jar，启动入口从容器变成 `main()`，环境靠依赖而非运维保证，天然适配"一 jar 一镜像一容器"，是 Spring Boot 能被云原生接纳的前提。

---

## 十五、规范速查表

### 15.1 包名对照（javax → jakarta 迁移必查）

| 功能 | 旧包名（EE 8 及以前） | 新包名（Jakarta EE 9+） |
| --- | --- | --- |
| Servlet | `javax.servlet.*` | `jakarta.servlet.*` |
| JSP | `javax.servlet.jsp.*` | `jakarta.servlet.jsp.*` |
| JPA | `javax.persistence.*` | `jakarta.persistence.*` |
| Bean Validation | `javax.validation.*` | `jakarta.validation.*` |
| JTA | `javax.transaction.*` | `jakarta.transaction.*` |
| JMS | `javax.jms.*` | `jakarta.jms.*` |
| EJB | `javax.ejb.*` | `jakarta.ejb.*` |
| CDI | `javax.enterprise.*`、`javax.inject.*` | `jakarta.enterprise.*`、`jakarta.inject.*` |
| JAX-RS | `javax.ws.rs.*` | `jakarta.ws.rs.*` |
| JAX-WS | `javax.jws.*`、`javax.xml.ws.*` | `jakarta.jws.*`、`jakarta.xml.ws.*` |
| JSON-P / JSON-B | `javax.json.*`、`javax.json.bind.*` | `jakarta.json.*`、`jakarta.json.bind.*` |
| Mail | `javax.mail.*` | `jakarta.mail.*` |
| JNDI（未改名） | `javax.naming.*` | 仍为 `javax.naming.*`（属于 SE，不在 EE 范围内） |
| JDBC（未改名） | `java.sql.*` | 仍为 `java.sql.*`（属于 SE） |

> 注意最后两行：**JNDI 和 JDBC 属于 Java SE，没有被改名**。面试时把 `javax.naming` 说成要迁到 `jakarta.naming` 就错了。

### 15.2 注解速查（按规范分组）

| 规范 | 常用注解 |
| --- | --- |
| Servlet | `@WebServlet` `@WebFilter` `@WebListener` `@MultipartConfig` |
| JPA | `@Entity` `@Table` `@Id` `@GeneratedValue` `@Column` `@OneToMany` `@ManyToOne` `@JoinColumn` `@Transient` `@Version` |
| Bean Validation | `@NotNull` `@NotBlank` `@NotEmpty` `@Size` `@Min` `@Max` `@Email` `@Pattern` `@Valid` `@Validated` |
| EJB | `@Stateless` `@Stateful` `@Singleton` `@MessageDriven` `@TransactionAttribute` `@RolesAllowed` `@Schedule` |
| CDI | `@Inject` `@Named` `@ApplicationScoped` `@RequestScoped` `@SessionScoped` `@Produces` |
| JAX-RS | `@Path` `@GET` `@POST` `@PUT` `@DELETE` `@Produces` `@Consumes` `@PathParam` `@QueryParam` `@RequestBody`(Spring) |
| JTA | `@Transactional`（`jakarta.transaction` 版）`@TransactionAttribute` |
| 定时 | `@Schedule`（EJB）`@Scheduled`（Spring） |
| 缓存 | `@CacheResult` `@CacheRemove`（JCache）/ `@Cacheable` `@CacheEvict`（Spring） |

### 15.3 一条命令判定项目属于哪个时代

```bash
# 看是不是 jakarta 时代
grep -rl "javax.servlet" src/ 2>/dev/null && echo "javax 时代 (Boot 2.x / Tomcat 9)"
grep -rl "jakarta.servlet" src/ 2>/dev/null && echo "jakarta 时代 (Boot 3.x / Tomcat 10+)"

# 看有没有 EJB（有就是老企业项目）
grep -rl "@Stateless\|@MessageDriven" src/ 2>/dev/null

# 看有没有 web.xml（有就是 Spring Boot 之前）
find . -name "web.xml" -not -path "*/target/*"
```

---

## 十六、一张图总结全文

```
                         ┌─────────────── 规范层（谁规定） ───────────────┐
                         │  Servlet  JPA  Bean Validation  JAX-RS  JTA    │
                         │  JMS  CDI  EJB(废)  JSF(废)  JSON-P/B(废)      │
                         └───────────────┬───────────────────────────────┘
                                         │ 实现
        ┌────────────────────────────────┼────────────────────────────────┐
        │                                │                                │
   Tomcat/Jetty                    Hibernate                     ActiveMQ/RabbitMQ
   (Servlet 实现)                  (JPA 实现)                     (JMS/AMQP 实现)
        │                                │                                │
        └────────────────────────────────┼────────────────────────────────┘
                                         │ 被 Spring 组装
                         ┌───────────────▼───────────────┐
                         │  Spring Boot（约定优于配置）   │
                         │  内嵌容器 + starter + 自动配置 │
                         └───────────────┬───────────────┘
                                         │ 拆分
                         ┌───────────────▼───────────────┐
                         │  Spring Cloud（服务治理）      │
                         └───────────────┬───────────────┘
                                         │ 容器化
                         ┌───────────────▼───────────────┐
                         │  K8s / 云原生 / Serverless     │
                         └───────────────────────────────┘

记忆锚点：
  规范不实现，容器来实现；EJB 太重被 Spring 干掉；
  包名 javax→jakarta 是商标问题；JTA 干不过最终一致；
  分层的目的是"改一处不炸全身"，DTO 的目的是"别把库表结构递给前端"。
```

---

*本文与 002（JavaWeb）、004（SpringBoot）、005（MyBatis）互为主备：规范部分看本文，用法与配置看对应文档。*
