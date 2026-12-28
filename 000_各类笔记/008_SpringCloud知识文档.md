---
title: Spring Cloud 知识文档
tags: [SpringCloud, 微服务, Nacos, Gateway, Sentinel, 面试]
created: 2026-12-28
---

# Spring Cloud 知识文档

> 学习目标：能说清微服务为什么拆、拆完引出哪些问题；能徒手搭出 Nacos + OpenFeign + Gateway + Sentinel 的最小可用链路；能答对注册中心选型、熔断与限流区别、分布式事务方案这类面试题。
>
> 一切配置项以官方文档为准，本文档标注的版本号只用于对齐"哪套能一起跑"，升级前务必查官方兼容表。

---

## 一、微服务是什么

### 1.1 一句话定义

把一个单体应用按**业务边界**拆成一组**独立部署、独立运行、通过轻量协议（HTTP/RPC）通信**的小服务，每个服务只管一件事、有自己的数据库、能单独发版。

```
单体应用                          微服务
┌──────────────────┐        ┌────────┐ ┌────────┐ ┌────────┐
│ 用户  订单  库存   │        │ 用户   │ │ 订单   │ │ 库存   │
│ ─────────────────│  ──▶   │ 服务   │ │ 服务   │ │ 服务   │
│      一个进程      │        └───┬────┘ └───┬────┘ └───┬────┘
│      一个数据库    │            │          │          │
└──────────────────┘            └──────────┴──────────┘
                                      HTTP / RPC 调用
```

### 1.2 单体 vs 微服务（面试必背对比表）

| 维度 | 单体架构 | 微服务架构 |
| --- | --- | --- |
| 部署 | 一个 war/jar 全量部署 | 每个服务独立部署，改哪发哪 |
| 扩容 | 只能整体扩容（浪费资源） | 按热点服务单独扩容 |
| 技术栈 | 全项目统一，改动成本高 | 每个服务可选不同技术栈 |
| 故障隔离 | 一个模块 OOM 整站挂 | 单服务故障可降级，不连坐 |
| 团队协作 | 多人改一个仓库，冲突多 | 按服务分团队，边界清晰 |
| 数据库 | 单库单表，事务简单 | 一服务一库，**跨库事务变难题** |
| 调用方式 | 进程内方法调用（纳秒级） | 网络调用（毫秒级，会超时/丢包） |
| 调试排错 | 一个堆栈看完 | 一次请求跨 N 个服务，**必须有链路追踪** |
| 运维成本 | 低 | **高**：N 个服务、N 套配置、N 个日志 |
| 上线门槛 | 低 | 需要 CI/CD、容器化、监控体系 |
| 数据一致性 | 本地事务 ACID | 最终一致性（Saga/TCC/消息） |

**结论**：微服务是用**运维复杂度和分布式复杂度**换**开发效率与弹性伸缩**。团队 < 10 人、业务还没跑通，不要上微服务。

### 1.3 拆分维度

| 维度 | 说明 | 示例 |
| --- | --- | --- |
| 业务能力（最常用） | 按 DDD 的限界上下文的业务能力拆 | 用户、商品、订单、支付、库存 |
| 领域模型 | 按聚合根拆，一个聚合一个服务 | 订单聚合 / 购物车聚合 |
| 变更频率 | 变得快的独立出来，避免被拖累 | 营销活动服务 |
| 读写分离 | 查询多、写入少的拆开，独立扩容 | 商品查询服务 / 商品写服务 |
| 团队边界 | 康威定律：组织结构决定系统结构 | 一个小组负责 1~2 个服务 |
| 数据边界 | 强事务关联的放一起，避免跨库 | 订单 + 订单明细必须同库 |

**拆分三原则**：高内聚低耦合、**不要为了拆而拆**、先按业务拆再按性能拆。

### 1.4 微服务带来的问题 → 正好对应 Spring Cloud 组件

这是全文的骨架，后面每一章都是这张表的一行。

| 问题 | 具体表现 | 解决方案 | Spring Cloud 组件 |
| --- | --- | --- | --- |
| **服务发现** | 服务实例 IP 会变（容器/扩缩容），调用方怎么找到它 | 注册中心 + 客户端负载均衡 | Nacos Discovery / Eureka / Consul |
| **统一配置** | 100 个服务 100 份配置，改个数据库地址要全量重启 | 配置中心 + 热更新 | Nacos Config / Apollo / Config Server |
| **统一入口** | 前端要记 N 个服务地址、跨域、鉴权散落各处 | API 网关 | Spring Cloud Gateway |
| **服务调用** | 手写 RestTemplate + 拼 URL 太丑 | 声明式 HTTP 客户端 | OpenFeign |
| **负载均衡** | 一个服务 3 个实例，请求怎么分 | 客户端负载均衡 | Spring Cloud LoadBalancer / Ribbon |
| **容错降级** | 下游挂了，上游线程被拖死（雪崩） | 熔断、限流、降级 | Sentinel / Hystrix / Resilience4j |
| **分布式事务** | 下单扣库存跨两个库，怎么保证一致 | 两阶段提交 / 补偿 | Seata |
| **链路追踪** | 一个请求跨 8 个服务，出问题不知道在哪 | TraceID 透传 | Micrometer Tracing / Sleuth / SkyWalking |
| **日志聚合** | 日志散在 N 台机器 | ELK / Loki | （非 Spring Cloud，独立体系） |
| **分布式 ID / 锁** | 多实例下自增 ID 冲突、并发改同一行 | 雪花算法 / Redis 锁 | （自建，见第十二章） |

```
                    ┌──────────┐
   浏览器 ────────▶ │ Gateway  │  ①统一入口：路由/鉴权/限流/跨域
                    └────┬─────┘
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐
    │  user    │   │  order   │   │ product  │   ④OpenFeign 调用
    │ service  │──▶│ service  │──▶│ service  │   ⑤LoadBalancer 选实例
    └────┬─────┘   └────┬─────┘   └────┬─────┘   ⑥Sentinel 熔断限流
         │              │              │
         └──────────────┴──────────────┘
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
   ┌─────────┐    ┌──────────┐    ┌───────────┐
   │  Nacos  │    │  Nacos   │    │  Seata    │
   │ 注册中心 │    │ 配置中心  │    │ 事务协调器 │
   └─────────┘    └──────────┘    └───────────┘
        ②服务注册/发现   ③配置下发/热更新
```

---

## 二、Spring Cloud 是什么

### 2.1 它不是框架，是规范 + 一套工具集

| 说法 | 含义 |
| --- | --- |
| 不是框架 | 它自己不实现 RPC、不实现注册中心，只定义**接口/抽象**（如 `DiscoveryClient`、`LoadBalancerClient`） |
| 是规范 | 定义"服务发现该长什么样""配置中心该有哪些能力"，谁实现都行 |
| 是工具集 | 提供一堆 `spring-cloud-starter-*`，帮你把各种中间件**自动装配**进 Spring Boot |
| 是版本集合 | 每个 Spring Cloud 版本是一组**经过互相验证**的组件版本组合（BOM 管理） |

关键点：**Spring Cloud 的版本由 `spring-cloud-dependencies` BOM 统一管，你不要自己写子组件版本号**。写错就等死（见第十三章坑表）。

### 2.2 版本命名：2020 年之后改用"年月版"

```
英国地名版（旧）        年月版（2020 年起）
Greenwich  ──┐
Hoxton     ──┼──▶      2020.0.x  (Ilford，名字仍保留在 release train 里)
2021.0.x   ──┘          2022.0.x  (Kilburn)
                        2023.0.x  (Leyton)
                        2024.0.x  (Moorgate)
```

- 命名规则：`YYYY.MINOR.PATCH`，如 `2023.0.1`。
- **MINOR 位代表不兼容变更**（`.0` 到 `.1` 可能改包名，如 `javax` → `jakarta`）。
- PATCH 位才是安全升级。
- 2021.0.x 是**最后一个支持 `javax.*` 的版本线**，2022.0.x 起全面转向 `jakarta.*`（Spring Boot 3）。

### 2.3 Spring Cloud 与 Spring Boot 版本对应表（以官方为准）

| Spring Cloud | Spring Boot | 备注 |
| --- | --- | --- |
| 2024.0.x (Moorgate) | 3.4.x | 网关属性前缀有拆分（见第六章注） |
| 2023.0.x (Leyton) | 3.2.x ~ 3.3.x | 当前主流生产版本 |
| 2022.0.x (Kilburn) | 3.0.x ~ 3.1.x | 首个 jakarta 版本 |
| 2021.0.x (Jubilee) | 2.6.x ~ 2.7.x | 最后一个 javax 版本 |
| 2020.0.x (Ilford) | 2.4.x ~ 2.5.x | 配置引导方式大改（bootstrap 默认关闭） |
| Hoxton.SR12 | 2.2.x ~ 2.3.x | Netflix 套件最后的繁荣期 |
| Greenwich.SR6 | 2.1.x | 老项目常见 |

### 2.4 Spring Cloud Alibaba 对应表

| Spring Cloud Alibaba | Spring Cloud | Spring Boot | Nacos |
| --- | --- | --- | --- |
| 2023.0.1.0 | 2023.0.x | 3.2.x | 2.3.x |
| 2022.0.0.0 | 2022.0.x | 3.0.x | 2.2.x |
| 2021.0.5.0 | 2021.0.5 | 2.6.13 | 2.0.4 |
| 2.2.9.RELEASE | Hoxton.SR12 | 2.3.12.RELEASE | 1.4.x / 2.x |

> 官方地址：`https://github.com/alibaba/spring-cloud-alibaba/wiki/版本说明`。**这张表升级前一定要去官网对一遍**，社区改过很多次。

---

## 三、技术选型演进

### 3.1 三代演进

```
第一代（2016-2019）Netflix 全家桶
  Eureka(注册) + Ribbon(负载) + Hystrix(熔断) + Zuul1(网关) + Config(配置)
  ↓ Hystrix 2018 年停止开发，Ribbon 进入维护模式，Zuul1 阻塞模型性能差
  ↓
第二代（2019-2021）官方自研 + 社区替代
  Spring Cloud Gateway + OpenFeign + Resilience4j + Spring Cloud LoadBalancer + Config Server
  ↓ 注册中心/配置中心还是弱（Eureka 闭源维护、Config Server 不好用）
  ↓
第三代（2020-至今）Alibaba 套件国内主流
  Nacos(注册+配置二合一) + Sentinel(流控熔断) + Gateway + OpenFeign + LoadBalancer + Seata(事务)
```

### 3.2 三套方案对比表

| 能力 | Netflix（已停更） | 官方/社区（Spring 原生） | Alibaba（国内主流） |
| --- | --- | --- | --- |
| 注册中心 | Eureka（2.0 闭源，1.x 维护模式） | Consul / Zookeeper | **Nacos** |
| 配置中心 | Archaius / Config Server | Spring Cloud Config（要配 Git + Bus 才能热更新） | **Nacos Config**（原生支持热更新） |
| 负载均衡 | Ribbon（维护模式，已从 2021 移除） | Spring Cloud LoadBalancer | 同左（+Nacos 权重） |
| 熔断限流 | Hystrix（停止开发） | Resilience4j（函数式，配置略碎） | **Sentinel**（控制台可视化、规则丰富） |
| 网关 | Zuul 1（阻塞，已淘汰） | **Spring Cloud Gateway** | 同左 |
| 声明式调用 | Feign（已归 OpenFeign） | **OpenFeign** | 同左 |
| 分布式事务 | — | — | **Seata** |
| 现状 | ❌ 不要在新项目用 | ✅ 通用、国外主流 | ✅ 国内绝大多数公司 |

**选型结论（面试可直接答）**

- 国内新项目：`Nacos + Gateway + OpenFeign + LoadBalancer + Sentinel (+Seata)`。
- 海外/云厂商托管场景：`Consul/Eureka + Gateway + Resilience4j`。
- **不要再新引入 Hystrix / Ribbon / Zuul1**，Spring Cloud 2021 起已从 BOM 里移除或不再维护。

---

## 四、注册中心 Nacos【重点】

### 4.1 它解决什么问题

服务实例的 IP:PORT 是**动态**的（重启换端口、容器漂移、扩缩容）。调用方不可能写死。注册中心就是"**服务的电话簿**"：

1. 提供方启动 → 报到（注册）。
2. 提供方活着 → 定期报到（心跳）。
3. 消费方要调用 → 查电话簿（服务发现），本地缓存。
4. 提供方挂了 → 电话簿划掉（健康检查剔除）。

### 4.2 注册 / 心跳 / 健康检查 / 发现 全流程（时序图）

```
user-service            Nacos Server                  order-service
     │                        │                             │
     │ 1. register 临时实例    │                             │
     │  (ip/port/weight/cluster│                             │
     │   /namespace/group)     │                             │
     │───────────────────────>│                             │
     │ 2. 返回 OK              │                             │
     │<───────────────────────│                             │
     │                        │                             │
     │ 3. 心跳 PUT /nacos/v1/ns│                             │
     │    /instance/beat (5s)  │  15s 未收到 → 标记 unhealthy  │
     │───────────────────────>│  30s 未收到 → 删除实例        │
     │                        │                             │
     │                        │ 4. subscribe(serviceName)   │
     │                        │<────────────────────────────│
     │                        │ 5. 返回实例列表 + 推送变更    │
     │                        │────────────────────────────>│
     │                        │    (UDP/gRPC 推送，秒级感知)  │
     │                        │ 6. 客户端本地缓存 + 定时拉取  │
     │                        │    （推送丢了也有兜底）        │
     │                        │                             │
     │ 7. 调 order-service（从本地缓存列表里按负载均衡选一个实例）│
     │─────────────────────────────────────────────────────>│
     │                        │                             │
     │ 8. 优雅下线 deregister  │                             │
     │───────────────────────>│                             │
```

**要点**

| 环节 | 关键细节 |
| --- | --- |
| 注册 | 默认是**临时实例**（ephemeral=true），靠心跳保活；`ephemeral=false` 是持久化实例，靠服务端主动探测 |
| 心跳 | 客户端每 5s 上报；服务端 15s 没收到标不健康，30s 没收到直接剔除（`Nacos` 控制台可看到 healthy 字段） |
| 服务发现 | **消费端拉取 + 服务端推送**双保险；实例列表落在客户端本地缓存，Nacos 挂了短时间还能调（这是它能容忍注册中心短时不可用的原因） |
| 集群 | Nacos 集群节点之间用 Raft（CP，1.x 用自研，2.x 用 JRaft）同步元数据；实例数据用 Distro（AP）协议 |
| 端口 | 2.x 除了 8848，还要开 **9848**（gRPC，=8848+1000）和 **9849**，否则客户端连不上但启动不报错——最常见的坑 |

### 4.3 Nacos vs Eureka vs Consul

| 对比项 | Nacos | Eureka | Consul |
| --- | --- | --- | --- |
| 公司/语言 | 阿里 / Java | Netflix / Java | HashiCorp / Go |
| CAP | **AP/CP 可切换** | AP | CP（默认，Raft） |
| 一致性协议 | Distro(AP) / Raft(CP) | 无（各节点互相同步，最终一致） | Raft |
| 健康检查 | 心跳 + 服务端主动探测 | 客户端心跳 | 多种（HTTP/TCP/gRPC/脚本） |
| 配置中心 | ✅ 自带 | ❌ 无（要配 Config Server） | ✅ 有 KV |
| 控制台 | ✅ 开箱有 | ❌ 无 | ✅ 有 |
| 权重/灰度 | ✅ 支持权重 + 元数据 | ❌ 不支持权重 | ✅ 支持 |
| 服务发现性能 | 高（本地缓存+推送） | 中（全量拉取） | 中 |
| 现状 | 活跃，国内主流 | 维护模式（2.0 已闭源） | 活跃，云原生场景常用 |

**一句话**：Nacos = Eureka + Config + 控制台 + AP/CP 切换，所以国内不用纠结。

### 4.4 AP / CP 切换

| 模式 | 数据一致性 | 可用性 | 适用 |
| --- | --- | --- | --- |
| AP（Distro，默认） | 最终一致，短暂不一致 | 高，节点挂一半还能读 | 服务发现（宁可拿到旧实例列表，也不能注册中心整体不可用） |
| CP（Raft，`curl -X PUT '$NACOS/nacos/v1/ns/operator/switches?entry=serverMode&value=CP'`） | 强一致 | 过半节点存活才可用 | 配置/元数据这类不能错的场景 |

**CAP 与注册中心选型（面试题）**：注册中心本质是"**可用性优先**"的系统——集群脑裂时，宁可返回旧列表（调用可能失败重试），也不能拒绝所有注册/查询（整站不可用）。所以服务发现选 AP；配置数据要考虑强一致时切 CP。

### 4.5 命名空间 / 分组 / 服务名（三层隔离）

```
namespace（环境隔离：dev / test / prod，ID 用 UUID）
  └── group（业务/项目隔离：DEFAULT_GROUP、ORDER_GROUP）
        └── service（微服务名：user-service）
              └── cluster（机房/同城多活：DEFAULT、BEIJING）
                    └── instance（ip:port + weight + metadata）
```

**用途**：dev 和 prod 用两个 namespace，**代码完全不用改**，只改配置里的 namespace，天然环境隔离。这是 Nacos 比 Eureka 好用的一大原因（Eureka 只能靠不同注册中心实例硬隔离）。

### 4.6 代码接入

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: user-service          # 服务名，注册到 Nacos 的 serviceId
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        namespace: 7f3c9a2e-1b4d-4c8e-9a11-2d5e6f7a8b9c   # 环境隔离，填 ID 不是名字
        group: DEFAULT_GROUP
        username: nacos
        password: nacos
        ephemeral: true         # 临时实例（默认）

server:
  port: 8081
```

```java
@SpringBootApplication
@EnableDiscoveryClient   // 新版可省略，有 starter 就自动开
public class UserApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserApplication.class, args);
    }
}
```

---

## 五、配置中心【重点】

### 5.1 为什么需要

| 痛点 | 配置中心怎么解 |
| --- | --- |
| 改个开关要重新打包发版 | 配置外置，改完立即生效（热更新） |
| 多环境配置靠 `application-dev.yml` 手工切 | namespace + `spring.profiles.active` 自动隔离 |
| 敏感配置（数据库密码）写在代码里 | 配置中心加密/权限控制/审计 |
| 出问题不知道谁改了配置 | 有历史版本 + 一键回滚 |
| 公共配置（Redis 地址）每个服务重复写 | 共享配置 `shared-configs` |

### 5.2 配置热更新原理（两种实现）

**方式 A：长轮询（Nacos Config 的做法）**

```
Config Client                     Nacos Server
     │                                 │
     │ 1. 启动：GET /configs?dataId=..&md5=空
     │────────────────────────────────>│  返回内容 + md5
     │<────────────────────────────────│
     │ 2. 本地存快照（~/.nacos/config）  │
     │                                 │
     │ 3. 长轮询：GET /listener?...     │
     │    (客户端超时 30s)              │  服务端 hold 住 29.5s
     │────────────────────────────────>│
     │                                 │  ← 期间配置被修改，立即返回
     │ 4. 返回变更的 dataId             │
     │<────────────────────────────────│
     │ 5. 带新 md5 重新拉取配置          │
     │────────────────────────────────>│
     │ 6. 本地比对 md5，不同则触发刷新    │
     │    → 发布 RefreshEvent           │
     │    → @RefreshScope bean 重建     │
     │                                 │
     │ 7. 超时无变更 → 立刻再发一次长轮询（循环）
```

**为什么用长轮询不用纯推送**：纯推送要维护 TCP 长连接（Nacos 1.x 的 UDP 推送不可靠）；纯轮询延迟高、压力大。长轮询 = **请求挂起 29.5s + 变更立即返回**，兼顾实时性（秒级）和服务端压力（连接数固定）。

**方式 B：消息总线（Spring Cloud Config + Bus）**

Config Server 从 Git 拉配置 → 你调 `/actuator/busrefresh` → 通过 RabbitMQ/Kafka 广播 `RefreshRemoteApplicationEvent` → 各实例收到后重新拉配置并刷新 `@RefreshScope` bean。链路长、要额外部署 MQ，**这就是 Nacos Config 更受欢迎的原因**。

### 5.3 `@RefreshScope` 怎么生效 & 坑

```java
@Component
@RefreshScope                       // 必须加，否则改了配置也不刷新
@ConfigurationProperties(prefix = "app.pay")
@Data
public class PayProperties {
    private String notifyUrl;
    private Integer timeout;
}
```

原理：`@RefreshScope` 的 bean 被包成**代理**（`ScopedProxyMode.TARGET_CLASS`），刷新时 Spring 把该 scope 下的 bean **销毁并清缓存**，下次 getBean 时用新 Environment 重新创建 → 字段是新值。

| 坑 | 说明 |
| --- | --- |
| 普通 `@Component` 上的 `@Value` 不刷新 | 没有 `@RefreshScope` 就没有重建，值永远是最初的 |
| `static` / `final` 字段不刷新 | 静态字段跟 bean 无关，重建也不会变 |
| 构造器注入到别的单例里，值不刷新 | 外部单例持有旧对象引用，重建的是 scope 内的代理对象 |
| `@ConfigurationProperties` 老版本要 `@RefreshScope` | 新版（Boot 2.4+）`@ConfigurationProperties` 自身支持 rebind，一般不用加，但 `@Value` 场景必须加 |
| 线程池/连接池类配置刷新了但没重建 | 需要监听 `EnvironmentChangeEvent` 手动重建资源（如改连接池大小） |

### 5.4 配置优先级（从高到低，Nacos 官方规则）

```
1. 服务名-profile.yaml        user-service-prod.yaml
2. 服务名.yaml                user-service.yaml
3. extension-configs（扩展配置，index 越小优先级越高）
4. shared-configs（共享配置，index 越小优先级越高）
5. 本地 application.yaml / bootstrap.yaml
```

> 记忆：**越"专属"的优先级越高**。`服务名+profile` 最专属，所以最高；本地文件最低（会被配置中心覆盖）。

Spring Boot 本身的配置优先级（另一条线，别混）：命令行参数 > 系统环境变量 > `application-{profile}.yml` > `application.yml`。

### 5.5 Nacos Config 完整配置

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
</dependency>
<!-- Boot 2.4+ 起 bootstrap.yml 默认不加载，要显式引入才用 bootstrap 方式 -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

```yaml
# bootstrap.yml —— 配置中心的地址必须在 bootstrap 阶段就拿到
spring:
  application:
    name: user-service
  profiles:
    active: dev
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        namespace: 7f3c9a2e-1b4d-4c8e-9a11-2d5e6f7a8b9c
        group: DEFAULT_GROUP
        file-extension: yaml        # 对应 Nacos 上 dataId 的后缀
        refresh-enabled: true       # 开热更新（默认 true）
        shared-configs:             # 多服务共享：Redis、MQ 等公共配置
          - data-id: common-redis.yaml
            group: DEFAULT_GROUP
            refresh: true
        extension-configs:          # 比 shared 优先级高，放服务差异化配置
          - data-id: user-datasource.yaml
            group: DEFAULT_GROUP
            refresh: true
```

**dataId 命名规则**：`${spring.application.name}-${spring.profiles.active}.${file-extension}`
→ `user-service-dev.yaml`

**注意**：如果 `spring.profiles.active` 为空，dataId 就是 `user-service.yaml`（不会出现 `user-service-.yaml`）。这是很多人"配置拉不到"的原因。

---

## 六、网关 Spring Cloud Gateway【重点】

### 6.1 网关到底干什么

| 职责 | 说明 |
| --- | --- |
| 统一入口 | 前端只认一个域名，后面怎么拆内部随便改 |
| 路由转发 | `/api/user/**` → user-service，`/api/order/**` → order-service |
| 鉴权 | JWT 校验、黑白名单，业务服务不用每个都写一遍 |
| 限流 | 入口处挡住突发流量，保护后端 |
| 跨域 | 浏览器 CORS 统一在网关处理 |
| 日志/监控 | 全站请求日志、耗时统计的天然埋点 |
| 协议转换 | 对外 HTTP，对内 gRPC / WebSocket |
| 灰度 | 按 header/权重把流量打到新版本 |

### 6.2 Gateway vs Zuul

| 对比项 | Zuul 1 | Spring Cloud Gateway |
| --- | --- | --- |
| 编程模型 | Servlet 阻塞，一请求一线程 | **WebFlux 响应式**，事件循环，少量线程撑高并发 |
| 底层 | Servlet + 同步 HTTP Client | Netty + Reactor |
| 性能 | 一般，高并发线程耗尽 | 高，适合 IO 密集转发 |
| 长连接/WebSocket | 支持差 | 原生支持 |
| 维护状态 | Zuul 1 停更；Zuul 2 未整合进 Spring Cloud | 官方主推，活跃 |
| 断言/过滤器 | 只能写 `ZuulFilter` | 内置几十个 Predicate + Filter，可声明式配置 |

> **关键前提**：Gateway 基于 WebFlux，**不能和 `spring-boot-starter-web`（SpringMVC）共存**，同一服务里同时引入会启动报错或行为异常。这是第七章坑表第一条。

### 6.3 三要素：Route / Predicate / Filter

```
请求 ──▶ Route（路由：id + uri + order）
             │
             ├─ Predicate 断言（路由匹配条件，全部满足才命中）
             │     Path / Method / Header / Query / Cookie / Host / Time / Weight
             │
             └─ Filter 过滤器（命中后按顺序处理：改请求、改响应、限流、鉴权）
                   GatewayFilter（绑定某条路由）/ GlobalFilter（全局生效）
```

| 要素 | 作用 | 必需 |
| --- | --- | --- |
| **Route** | 最小转发单元：id（唯一）+ uri（目标）+ predicates + filters | ✅ |
| **Predicate** | 断言，决定这个请求是否走这条路由 | ✅ 至少一个 |
| **Filter** | 在转发前后加工请求/响应 | ❌ 可选 |

**执行顺序**：`RoutePredicateHandlerMapping` 先匹配断言 → 命中后进入 `FilteringWebHandler`，过滤器按 `order` 排序，**pre 阶段正序、post 阶段倒序**。

### 6.4 断言实战

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service          # lb:// 表示走注册中心 + 负载均衡
          predicates:
            - Path=/api/user/**
            - Method=GET,POST
            - Header=X-Token, .+          # 必须带 X-Token
            - Query=debug,true            # 必须带 ?debug=true
            - After=2026-01-01T00:00:00+08:00[Asia/Shanghai]   # 定时上线
          filters:
            - StripPrefix=2               # 去掉 /api/user 两段前缀
            - AddRequestHeader=X-From, gateway
```

| 断言 | 含义 | 示例 |
| --- | --- | --- |
| `Path` | 路径匹配（**最常用**） | `Path=/api/order/**` |
| `Method` | HTTP 方法 | `Method=POST` |
| `Header` | 请求头正则 | `Header=Authorization, Bearer .+` |
| `Query` | 查询参数 | `Query=version,v2` |
| `Cookie` | Cookie 匹配 | `Cookie=sessionId, abc` |
| `Host` | 域名匹配 | `Host=**.example.com` |
| `Before/After/Between` | 时间窗口 | `Between=...` |
| `Weight` | 权重灰度 | `Weight=gray, 80` |

### 6.5 过滤器实战（鉴权 / 限流 / 日志 / 跨域）

**① 鉴权：自定义 GlobalFilter + JWT**

```java
@Component
public class AuthGlobalFilter implements GlobalFilter, Ordered {

    private static final List<String> WHITE_LIST =
            List.of("/api/user/login", "/api/user/register");

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getURI().getPath();
        if (WHITE_LIST.stream().anyMatch(path::startsWith)) {
            return chain.filter(exchange);          // 白名单直接放行
        }
        String token = exchange.getRequest().getHeaders().getFirst("Authorization");
        if (token == null || !token.startsWith("Bearer ")) {
            return reject(exchange, HttpStatus.UNAUTHORIZED, "缺少令牌");
        }
        try {
            Claims claims = JwtUtil.parse(token.substring(7));
            // 把用户信息塞进下游能读的 header
            ServerHttpRequest req = exchange.getRequest().mutate()
                    .header("X-User-Id", claims.getSubject())
                    .build();
            return chain.filter(exchange.mutate().request(req).build());
        } catch (Exception e) {
            return reject(exchange, HttpStatus.UNAUTHORIZED, "令牌无效");
        }
    }

    private Mono<Void> reject(ServerWebExchange ex, HttpStatus status, String msg) {
        ex.getResponse().setStatusCode(status);
        ex.getResponse().getHeaders().setContentType(MediaType.APPLICATION_JSON);
        byte[] body = ("{\"code\":" + status.value() + ",\"msg\":\"" + msg + "\"}")
                .getBytes(StandardCharsets.UTF_8);
        return ex.getResponse().writeWith(
                Mono.just(ex.getResponse().bufferFactory().wrap(body)));
    }

    @Override
    public int getOrder() {
        return -100;        // 越小越先执行，鉴权要早
    }
}
```

**② 限流：内置 RequestRateLimiter（Redis 令牌桶）**

```yaml
filters:
  - name: RequestRateLimiter
    args:
      redis-rate-limiter.replenishRate: 10      # 每秒放行 10 个
      redis-rate-limiter.burstCapacity: 20      # 峰值桶容量 20
      redis-rate-limiter.requestedTokensPerSecond: 1
      key-resolver: "#{@ipKeyResolver}"         # 按 IP 限流
```

```java
@Configuration
public class RateLimitConfig {
    @Bean
    public KeyResolver ipKeyResolver() {
        return exchange -> Mono.just(
                exchange.getRequest().getRemoteAddress().getAddress().getHostAddress());
    }
    // 按用户：从 header 取 X-User-Id；按接口：取 path
}
```

> 需要 `spring-boot-starter-data-redis-reactive`，否则限流器启动失败。

**③ 日志：记录耗时**

```java
@Component
public class AccessLogFilter implements GlobalFilter, Ordered {
    @Override
    public Mono<Void> filter(ServerWebExchange ex, GatewayFilterChain chain) {
        long start = System.currentTimeMillis();
        String path = ex.getRequest().getURI().getPath();
        return chain.filter(ex).then(Mono.fromRunnable(() -> {
            long cost = System.currentTimeMillis() - start;
            log.info("path={} status={} cost={}ms", path,
                    ex.getResponse().getStatusCode(), cost);
        }));
    }
    @Override
    public int getOrder() { return Ordered.LOWEST_PRECEDENCE; }   // 最后执行，能拿到状态码
}
```

**④ 跨域（CORS）**

```yaml
spring:
  cloud:
    gateway:
      globalcors:
        add-to-simple-url-handler-mapping: true   # 让 OPTIONS 预检也走这里
        cors-configurations:
          '[/**]':
            allowed-origin-patterns: "*"          # 新版用 patterns，allowedOrigins 与 allowCredentials 不能同时为 *
            allowed-methods: "*"
            allowed-headers: "*"
            allow-credentials: true
            max-age: 3600
```

> 坑：`allow-credentials: true` 时 `allowed-origins` 不能写 `*`，必须写具体域名或改用 `allowed-origin-patterns`。

### 6.6 全局过滤器 vs 路由过滤器 vs 自定义

| 类型 | 作用范围 | 实现位置 | 典型用途 |
| --- | --- | --- | --- |
| `GatewayFilter`（内置） | 单条路由 | yaml `filters` | StripPrefix、AddRequestHeader、RequestRateLimiter |
| `GlobalFilter` | **所有路由** | 写 Java 类实现接口 | 鉴权、全站日志、TraceID 注入 |
| `GatewayFilterFactory`（自定义） | 单条路由（可在 yaml 配置参数） | 继承 `AbstractGatewayFilterFactory` | 需要可配置的业务过滤器 |

**自定义 GatewayFilterFactory 示例**

```java
@Component
public class CheckSignGatewayFilterFactory
        extends AbstractGatewayFilterFactory<CheckSignGatewayFilterFactory.Config> {

    public CheckSignGatewayFilterFactory() { super(Config.class); }

    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            String sign = exchange.getRequest().getHeaders().getFirst("X-Sign");
            if (sign == null || !sign.equals(config.getSecret())) {
                exchange.getResponse().setStatusCode(HttpStatus.FORBIDDEN);
                return exchange.getResponse().setComplete();
            }
            return chain.filter(exchange);
        };
    }

    @Data
    public static class Config {
        private String secret;      // yaml 里的参数
    }
}
```

```yaml
filters:
  - name: CheckSign          # 类名去掉 GatewayFilterFactory 后缀
    args:
      secret: "abc123"
```

**过滤器执行顺序速记**：`order` 小的先执行 pre，post 反过来。`NettyWriteResponseFilter` 是 `-1`，`RouteToRequestUrlFilter` 是 `10000`，自定义鉴权放负数，日志放 `LOWEST_PRECEDENCE`。

---

## 七、服务调用 OpenFeign

### 7.1 声明式调用：看起来像本地方法

```java
@FeignClient(name = "product-service", fallbackFactory = ProductFallbackFactory.class)
public interface ProductClient {

    @GetMapping("/product/{id}")
    Result<Product> getById(@PathVariable("id") Long id);

    @PostMapping("/product/batch")
    Result<List<Product>> batch(@RequestBody List<Long> ids);
}
```

调用方直接 `productClient.getById(1L)`，**不用拼 URL、不用管负载均衡**。

### 7.2 原理：动态代理（面试必答）

```
① 启动扫描 @EnableFeignClients → 找到所有 @FeignClient 接口
② 为每个接口生成 FeignClientFactoryBean
③ getObject() 时用 JDK 动态代理生成 Proxy 对象，注入到 Spring 容器
④ 调用接口方法 → 进入 InvocationHandler（ReflectiveFeign.FeignInvocationHandler）
⑤ Contract 解析接口上的 SpringMVC 注解 → 生成 MethodMetadata
⑥ RequestTemplate.Factory 把方法参数填进模板，生成 Request
⑦ 交给 Client（默认 LoadBalancerFeignClient）→ 取出 serviceId
⑧ LoadBalancer 选出一个实例，把 lb://product-service 替换成 ip:port
⑨ 真实 HTTP 调用（默认 HttpURLConnection，可换 OkHttp / HttpClient）
⑩ 响应反序列化成返回值类型
```

**一句话**：`@FeignClient` 接口在启动时被 JDK 动态代理接管，方法调用被翻译成 HTTP 请求。

### 7.3 与 RestTemplate 对比

| 对比项 | RestTemplate | OpenFeign |
| --- | --- | --- |
| 调用方式 | 手写 URL、拼参数 | 接口 + 注解，像调本地方法 |
| 代码量 | 每个接口都要写一遍 | 一个接口声明搞定 |
| 可维护性 | URL 散落各处，改名要全局搜 | 集中在 Client 接口 |
| 负载均衡 | 需 `@LoadBalanced` 注解 | 内置，无需额外配置 |
| 重试/超时 | 自己配 | 配置项直接支持 |
| 学习成本 | 低 | 略高（要理解代理） |
| 适用 | 简单/一次性调用 | **服务间调用标准做法** |

### 7.4 超时与重试

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:                     # 全局默认
            connectTimeout: 2000       # 连接超时 ms
            readTimeout: 5000          # 读超时 ms
            loggerLevel: basic
          product-service:             # 指定服务的单独配置（优先级更高）
            connectTimeout: 1000
            readTimeout: 3000
      httpclient:
        hikari:
          enabled: true                # 用 HttpClient 替代默认实现，性能更好
```

**重试**：Spring Cloud 2021+ 默认**关闭** Feign 重试（`Retryer.NEVER_RETRY`），要开得自己声明 Bean：

```java
@Bean
public Retryer feignRetryer() {
    // 初始间隔 100ms，最大间隔 1s，最多重试 3 次
    return new Retryer.Default(100, 1000, 3);
}
```

> **注意幂等**：重试只对**幂等接口**（GET、查询）开，POST 下单重试会造成重复下单。

### 7.5 日志级别

```yaml
# ① Feign 自己的日志级别
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            loggerLevel: full     # NONE / BASIC / HEADERS / FULL
# ② 还必须把该 Client 接口所在包的日志级别设为 DEBUG，否则不打印
logging:
  level:
    com.example.api.client: debug
```

| 级别 | 打印内容 |
| --- | --- |
| `NONE` | 不打印（默认，生产用这个） |
| `BASIC` | 方法、URL、状态码、耗时 |
| `HEADERS` | BASIC + 请求/响应头 |
| `FULL` | 全部，含 body（**会打日志量爆炸，只在排查时开**） |

### 7.6 拦截器传 Token（微服务间透传身份）

```java
@Component
public class FeignAuthInterceptor implements RequestInterceptor {
    @Override
    public void apply(RequestTemplate template) {
        // 从当前请求上下文取 Token（需要 RequestContextHolder + 异步线程传递处理）
        ServletRequestAttributes attrs =
                (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        if (attrs != null) {
            String token = attrs.getRequest().getHeader("Authorization");
            if (token != null) {
                template.header("Authorization", token);
            }
        }
        // 也可以在这里塞 TraceID，做全链路日志串联
    }
}
```
> 全局生效（所有 Feign 调用都会走）；只想对某个 Client 生效，就写在 `@FeignClient(configuration = XxxConfig.class)` 里，**且该配置类不要加 `@Configuration`**（否则变成全局）。

### 7.7 Feign 与 LoadBalancer 集成

```
@FeignClient(name = "product-service")
        │
        ▼
LoadBalancerFeignClient（spring-cloud-openfeign 提供）
        │
        ▼
ReactiveLoadBalancer<ServiceInstance>  ← spring-cloud-loadbalancer
        │  按策略挑一个 ServiceInstance
        ▼
http://192.168.1.10:8083/product/1   ← 真实请求
```

- 前提：`product-service` 必须在注册中心（或 `spring.cloud.discovery.client.simple.instances` 配静态列表）。
- 想给某个 Feign 换负载均衡策略：`@FeignClient(name="x", configuration = RandomConfig.class)`。

---

## 八、负载均衡

### 8.1 客户端 vs 服务端

```
客户端负载均衡（Spring Cloud 默认）
  消费方拿到实例列表 → 自己选一个 → 直接调
  ✅ 少一跳、无单点
  ❌ 每个消费方都要维护列表

服务端负载均衡（Nginx / LVS / F5）
  消费方发给代理 → 代理选一个转发
  ✅ 消费方无感
  ❌ 多一跳，代理是瓶颈/单点
```

### 8.2 Spring Cloud LoadBalancer vs Ribbon

| 对比项 | Ribbon（已移除） | Spring Cloud LoadBalancer |
| --- | --- | --- |
| 出身 | Netflix | Spring 官方自研 |
| 状态 | 维护模式，Spring Cloud 2021 起从 BOM 移除 | 现行标准 |
| 依赖 | `spring-cloud-starter-netflix-ribbon` | `spring-cloud-starter-loadbalancer`（starter 自带） |
| 编程模型 | 阻塞 | 支持 `ReactiveLoadBalancer`（响应式）与阻塞封装 |
| 缓存 | 自带 ServerList 缓存 | 内置 `CachingServiceInstanceListSupplier`（默认开） |
| 配置方式 | `<client>.ribbon.*` | `spring.cloud.loadbalancer.*` |
| 健康检查 | 有 | 默认无主动探测，靠注册中心状态 |
| 自定义策略 | 实现 `IRule` | 实现 `ReactorServiceInstanceLoadBalancer` 或 `ServiceInstanceListSupplier` |

### 8.3 内置策略

| 策略 | 类 | 说明 |
| --- | --- | --- |
| 轮询（默认） | `RoundRobinLoadBalancer` | 依次取，均匀 |
| 随机 | `RandomLoadBalancer` | 随机取，实例性能不均时更灵活 |

```java
// 随机策略：@LoadBalancerClient 只对指定服务生效
@Configuration
@LoadBalancerClient(name = "product-service", configuration = RandomConfig.class)
public class RandomConfig {
    @Bean
    ReactorLoadBalancer<ServiceInstance> randomLoadBalancer(
            Environment env, LoadBalancerClientFactory factory) {
        String name = env.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
                factory.getLazyProvider(name, ServiceInstanceListSupplier.class), name);
    }
}
```
> 这个配置类**不要加 `@Configuration` 放在 `@ComponentScan` 扫描路径下**，否则全局生效。

### 8.4 自定义策略（按 IP 灰度 / 按权重）

```java
// 例：优先选 metadata.version=2 的实例（灰度发布）
public class VersionLoadBalancer implements ReactorServiceInstanceLoadBalancer {
    private final ObjectProvider<ServiceInstanceListSupplier> supplierProvider;
    private final String serviceId;

    @Override
    public Mono<Response<ServiceInstance>> choose(Request request) {
        ServiceInstanceListSupplier supplier = supplierProvider.getIfAvailable();
        return supplier.get().next().map(list -> {
            List<ServiceInstance> target = list.stream()
                    .filter(i -> "2".equals(i.getMetadata().get("version")))
                    .toList();
            if (target.isEmpty()) target = list;
            int idx = ThreadLocalRandom.current().nextInt(target.size());
            return new DefaultResponse(target.get(idx));
        });
    }
}
```

> Nacos 还支持**权重**（实例详情里改 weight），`spring.cloud.loadbalancer.nacos.enabled=true` 后按权重分流，比手写策略简单。

---

## 九、Sentinel 熔断降级限流【重点】

### 9.1 先分清三个概念（面试常考）

| 概念 | 目的 | 触发条件 | 手段 |
| --- | --- | --- | --- |
| **限流** | 保护自己不被压垮 | QPS/并发数超阈值 | 拒绝/排队/预热 |
| **熔断** | 保护自己不被下游拖死 | 下游错误率/慢调用超阈值 | 一段时间内直接不走下游（快速失败） |
| **降级** | 出错时给用户兜底 | 异常、超时、熔断打开 | 返回默认值/缓存/友好提示 |

**一句话**：限流是"我最多接待这么多人"，熔断是"下游病了我不等了"，降级是"服务不好但还能用"。

### 9.2 流量控制（三种模式）

| 模式 | 含义 | 场景 |
| --- | --- | --- |
| **直接**（DIRECT） | 针对当前资源本身限流 | 下单接口限 100 QPS |
| **关联**（RELATED） | 当关联资源达到阈值时，限流**自己** | 写接口（下单）太忙时，限读接口（查询），保写 |
| **链路**（CHAIN） | 只统计从某入口进来的流量 | 同一资源被 A、B 两个入口调用，只限 A 入口的 |

```java
FlowRule rule = new FlowRule();
rule.setResource("createOrder");
rule.setGrade(RuleConstant.FLOW_GRADE_QPS);       // 限流阈值类型：QPS 或线程数
rule.setCount(100);                                // 每秒 100 次
rule.setControlBehavior(RuleConstant.CONTROL_BEHAVIOR_DEFAULT);  // 直接拒绝
rule.setStrategy(RuleConstant.STRATEGY_DIRECT);    // 直接 / 关联 / 链路
```

| 流控效果（controlBehavior） | 说明 |
| --- | --- |
| 快速失败（默认） | 超阈值直接抛 `FlowException` |
| Warm Up | 冷启动预热，阈值从 `count/3` 逐渐升到 `count`（应对突发流量打冷系统） |
| 排队等待 | 匀速通过（漏桶），适合消息处理类 |

### 9.3 熔断策略（三种）

| 策略 | grade 常量 | 判断条件 | 适用 |
| --- | --- | --- | --- |
| **慢调用比例** | `DEGRADE_GRADE_RT` | RT > 阈值 且 比例 > 设定值（最小请求数达标） | 下游变慢 |
| **异常比例** | `DEGRADE_GRADE_EXCEPTION_RATIO` | 异常比例超阈值 | 下游随机报错 |
| **异常数** | `DEGRADE_GRADE_EXCEPTION_COUNT` | 统计窗口内异常数超阈值 | 偶发但严重的错误 |

```java
DegradeRule rule = new DegradeRule("getProduct");
rule.setGrade(RuleConstant.DEGRADE_GRADE_EXCEPTION_RATIO);
rule.setCount(0.5);              // 异常比例 50%
rule.setTimeWindow(10);          // 熔断 10 秒后进入半开
rule.setMinRequestAmount(10);    // 至少 10 个请求才统计（防误判）
rule.setStatIntervalMs(1000);    // 统计窗口 1s
rule.setSlowRatioThreshold(0.5); // 慢调用比例（仅 RT 模式用）
```

**状态机**：

```
 CLOSED ──达到阈值──▶ OPEN ──timeWindow 到──▶ HALF_OPEN
   ▲                                          │
   └──────── 探测请求成功 ─────────────────────┘
              （失败则回到 OPEN）
```

### 9.4 热点参数限流

只对**包含热点参数**的请求限流。典型：某商品 ID 被疯狂刷，其他商品正常。

```java
ParamFlowRule rule = new ParamFlowRule("getProduct")
        .setParamIdx(0)          // 第 0 个参数（商品 ID）
        .setCount(10);           // 每个参数值单独限 10 QPS
// 例外：给 VIP 商品单独放宽
ParamFlowItem item = new ParamFlowItem()
        .setObject(String.valueOf(1001))
        .setClassType(String.class.getName())
        .setCount(100);
rule.setParamFlowItemList(List.of(item));
```
> 热点参数规则**只能通过代码或控制台配置，不能用 yaml**（因为参数是运行时值）。

### 9.5 系统自适应限流

从**整体维度**保护机器，不看单个资源：

| 指标 | 配置项 | 含义 |
| --- | --- | --- |
| 负载 | `highestSystemLoad` | 系统 load1 超阈值就限 |
| CPU | `highestCpuUsage` | CPU 使用率 0~1 |
| 平均 RT | `avgRt` | 所有入口平均响应时间 |
| 并发线程数 | `maxThread` | 总并发线程 |
| 入口 QPS | `qps` | 总入口 QPS |

```java
SystemRule rule = new SystemRule();
rule.setHighestCpuUsage(0.8);   // CPU > 80% 开始限流
rule.setMaxThread(500);
```

### 9.6 与 Hystrix 对比

| 对比项 | Hystrix | Sentinel |
| --- | --- | --- |
| 状态 | 停止开发（2018） | 活跃，阿里生产验证 |
| 隔离方式 | **线程池隔离**（每依赖一个线程池，开销大）/ 信号量 | **信号量**（并发线程数），轻量 |
| 熔断依据 | 异常比例、失败数 | 慢调用比例、异常比例、异常数（更细） |
| 限流 | 弱（只能靠线程池大小） | **强**：直接/关联/链路 + 热点参数 + 系统自适应 |
| 规则动态调整 | 需配 Archaius/Turbine，麻烦 | 控制台实时改，秒级生效 |
| 监控 | Hystrix Dashboard（已停更） | 自带控制台，实时 QPS/RT/拒绝数 |
| 规则持久化 | — | 默认内存，需外接 Nacos 持久化 |
| 侵入性 | 需 `@HystrixCommand` 包住方法 | `@SentinelResource` 或 starter 自动埋点 |

### 9.7 `@SentinelResource` 使用

```java
@Service
public class OrderService {

    // value=资源名；blockHandler=被限流/熔断时走的方法；fallback=业务异常时走的方法
    @SentinelResource(value = "createOrder",
                      blockHandler = "createOrderBlock",
                      fallback = "createOrderFallback",
                      exceptionsToIgnore = IllegalArgumentException.class)
    public Result<Long> createOrder(Long userId, Long productId) {
        // 业务逻辑
        return Result.ok(1L);
    }

    // blockHandler：参数列表 = 原方法参数 + BlockException，返回值一致，必须 public
    public Result<Long> createOrderBlock(Long userId, Long productId, BlockException ex) {
        return Result.fail("请求过于频繁，请稍后再试");
    }

    // fallback：参数列表 = 原方法参数（可多加 Throwable），不能有 BlockException
    public Result<Long> createOrderFallback(Long userId, Long productId, Throwable t) {
        return Result.fail("下单失败，请重试");
    }
}
```

| 对比 | blockHandler | fallback |
| --- | --- | --- |
| 触发条件 | 限流、熔断、热点、系统保护（`BlockException`） | 业务代码抛异常 |
| 多出的参数 | `BlockException` | `Throwable`（可选） |
| 方法位置 | 同类中，或 `blockHandlerClass` 指定类（方法必须 static） | 同类中，或 `fallbackClass` |
| 优先级 | 先判断 blockHandler | 后判断 fallback |

**注意**：`@SentinelResource` 只对**它标注的方法**生效；controller 层想自动埋点，靠 starter 的 `SentinelWebInterceptor`（对所有 URL 生效），两者不要重复配同一资源名。

### 9.8 规则持久化到 Nacos（解决"重启就没了"）

Sentinel 默认规则**只存内存**，应用重启清空、控制台改的规则也不会同步到别的实例。生产必须持久化。

```
控制台改规则 ──▶ Nacos 配置（dataId: 资源名-flow-rules, group: SENTINEL_GROUP）
                        │
                        ▼
            应用启动 / 监听变更 ──▶ 写到内存规则管理器
```

```xml
<dependency>
    <groupId>com.alibaba.csp</groupId>
    <artifactId>sentinel-datasource-nacos</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: 127.0.0.1:8080     # Sentinel 控制台地址
        port: 8719                     # 客户端与控制台通信端口，被占会自动 +1
      eager: true                      # 启动即注册到控制台（否则首次请求才注册）
      datasource:
        flow:
          nacos:
            server-addr: 127.0.0.1:8848
            namespace: 7f3c9a2e-1b4d-4c8e-9a11-2d5e6f7a8b9c
            data-id: ${spring.application.name}-flow-rules
            group-id: SENTINEL_GROUP
            data-type: json
            rule-type: flow             # flow/degrade/param-flow/system/authority
        degrade:
          nacos:
            server-addr: 127.0.0.1:8848
            data-id: ${spring.application.name}-degrade-rules
            group-id: SENTINEL_GROUP
            data-type: json
            rule-type: degrade
```

Nacos 上的规则内容（JSON 数组）：

```json
[
  {
    "resource": "createOrder",
    "limitApp": "default",
    "grade": 1,
    "count": 100,
    "strategy": 0,
    "controlBehavior": 0,
    "clusterMode": false
  }
]
```

> ⚠️ **重要限制**：默认情况下 Sentinel 控制台修改的规则**不会回写 Nacos**（单向：Nacos → 应用）。要做到控制台改完存回 Nacos，需要改控制台源码（把 `NacosConfigService` 换成可写的 `WritableDataSource`）或统一在 Nacos 上改。生产里通常约定"**规则只在 Nacos 上改，控制台只用来看和临时调试**"。

---

## 十、分布式事务

### 10.1 什么时候必须用

| 场景 | 是否必须 | 说明 |
| --- | --- | --- |
| 同一服务、同一库 | ❌ | 本地事务 `@Transactional` 就够 |
| 同库不同服务（共库） | ❌（不推荐共库） | 但这是微服务的反模式 |
| 跨服务跨库，且要求**强一致**（钱、库存） | ✅ | Seata AT / TCC |
| 跨服务，能接受**最终一致** | ✅ 但可用消息 | 本地消息表 / RocketMQ 事务消息（更轻） |
| 只是发个通知、记日志 | ❌ | 异步 + 重试即可 |

**判断标准**：一次业务操作是否**同时改了多个库的数据，且不能出现中间态**。

### 10.2 Seata AT 模式原理

AT = Automatic Transaction，**对业务代码零侵入**（只需加 `@GlobalTransactional`）。

**核心角色**

| 角色 | 作用 |
| --- | --- |
| TC (Transaction Coordinator) | 事务协调器，独立部署的 Seata Server，记全局事务状态 |
| TM (Transaction Manager) | 事务管理器，在发起方，负责 `begin/commit/rollback` 全局事务 |
| RM (Resource Manager) | 资源管理器，在每个参与方，管理分支事务和 undo_log |

**两阶段**

```
【阶段一：业务执行 + 记录快照】

  TM(订单服务)                        TC                    RM(库存服务)
      │                               │                         │
      │ 1. begin 全局事务 → XID        │                         │
      │──────────────────────────────>│                         │
      │<──────────────────────────────│  XID=xxx                │
      │                               │                         │
      │ 2. 执行业务 SQL（本地事务）                                │
      │    insert order ...           │                         │
      │    同时：记录 undo_log（前镜像+后镜像）                     │
      │    同时：向 TC 注册分支，申请**全局锁**（lock_table）        │
      │                               │<────────────────────────│
      │ 3. 本地事务提交（此时数据已改，但全局锁未释放）               │
      │                               │                         │
      │ 4. 调库存服务（XID 透传）       │                         │
      │─────────────────────────────────────────────────────────>│
      │                               │  同样：SQL + undo_log + 全局锁
      │                               │<────────────────────────│

【阶段二：全局提交 / 回滚】

  全局提交：TC 通知各 RM 异步删除 undo_log（数据早已提交，极快）
  全局回滚：TC 通知各 RM **用 undo_log 前镜像生成反向 SQL**，回滚本地数据
            （回滚前要校验后镜像与当前数据一致，防脏写）→ 释放全局锁
```

**三个关键机制（面试重点）**

| 机制 | 作用 |
| --- | --- |
| **undo_log** | 每张业务表配一张 `undo_log` 表，存 before/after image，回滚时反向补偿 |
| **全局锁** | TC 维护 `lock_table`，按"表名+主键"加锁，**防止两个全局事务交叉改同一行**导致脏写 |
| **本地锁 + 全局锁** | 本地事务提交后释放本地锁，但全局锁持有到二阶段结束——这是 AT 能做到"一阶段提交、二阶段补偿"的前提 |

**AT 的前提与限制**

- 必须有主键（全局锁靠主键定位）。
- 必须用支持的数据源（代理 `DataSource`），`@GlobalTransactional` 只对 JDBC 生效。
- 隔离级别是**读未提交**近似（因为一阶段已提交），需要读已提交的场景要配 `@GlobalLock` 或改用 TCC。
- 不适用：非事务型存储（Redis、Mongo）。

### 10.3 TCC / Saga

**TCC（Try-Confirm-Cancel）**：业务层面手写三个方法。

```
Try    ：预留资源（冻结库存 1 件，不动真实库存）
Confirm：确认使用（真实扣减，必须幂等）
Cancel ：释放预留（解冻，必须幂等 + 允许空回滚）
```

| 对比 | AT | TCC | Saga |
| --- | --- | --- | --- |
| 侵入性 | 无（加注解即可） | **高**（写 3 个方法） | 中（写正向 + 补偿） |
| 一致性 | 最终一致（有全局锁） | 最终一致（无锁，靠预留） | 最终一致（无锁） |
| 性能 | 中 | **高** | 高 |
| 隔离性 | 靠全局锁，较好 | 靠资源预留，**最好** | 无隔离，可能脏读 |
| 适用 | 通用 CRUD、跨库 | 资金、库存（不能超卖） | 长流程、跨公司（如旅行订票） |
| 幂等要求 | RMS 自动处理 | **必须自己实现** | **必须自己实现** |

**选型口诀**：能 AT 就 AT（省事），要强隔离/高并发用 TCC（代价是写三个方法），长流程用 Saga。

---

## 十一、链路追踪

### 11.1 演进

```
Spring Cloud Sleuth（Boot 2.x）── 2022.0 起停止 ──▶ Micrometer Tracing（Boot 3.x）
                                                      │
                                                      ├── bridge-brave（Zipkin 生态）
                                                      └── bridge-otel（OpenTelemetry，推荐）
```

| 版本 | 方案 | 依赖 |
| --- | --- | --- |
| Boot 2.x | Sleuth 3.x | `spring-cloud-starter-sleuth` + `spring-cloud-sleuth-zipkin` |
| Boot 3.x | Micrometer Tracing | `micrometer-tracing-bridge-brave` + `zipkin-reporter-brave` |
| 国内常见 | SkyWalking | `skywalking-agent.jar`（Java Agent，零侵入） |

### 11.2 TraceID / SpanID

```
一次请求 = 一个 Trace（全局唯一 traceId）
每个服务内的处理 = 一个 Span（spanId），有父子关系

traceId: 4bf92f3577b34da6a3ce929d0e0e4736
  ├─ spanId: 00f067aa0ba902b7  gateway      (root span)
  │    ├─ spanId: a1b2c3d4e5f60001  order-service
  │    │    └─ spanId: b2c3d4e5f6000002  product-service（Feign 调用）
  │    └─ spanId: a1b2c3d4e5f60003  user-service
```

| 概念 | 含义 |
| --- | --- |
| TraceID | **整条链路**的唯一 ID，所有服务共享，日志串联靠它 |
| SpanID | 单个操作的 ID，一次 RPC/一次 DB 查询一个 |
| ParentSpanID | 上游的 SpanID，用来还原调用树 |
| 采样率 | 不是每个请求都上报（生产常 0.1~0.01），否则存储爆炸 |

### 11.3 日志串联（最实用的部分）

```yaml
logging:
  pattern:
    # %X{traceId} 从 MDC 取值，Micrometer Tracing 自动放进去
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

输出：

```
2026-12-28 10:00:01 INFO [order-service,4bf92f3577b34da6,00f067aa0ba902b7] 下单成功
2026-12-28 10:00:01 INFO [product-service,4bf92f3577b34da6,b2c3d4e5f6000002] 扣库存
```

然后 ELK/Loki 里 `grep 4bf92f3577b34da6` 就能把一次请求的全部日志拉出来。**这是排查线上问题的第一手段**。

### 11.4 SkyWalking 简介

| 项 | 说明 |
| --- | --- |
| 接入方式 | `java -javaagent:skywalking-agent.jar -jar app.jar`，**零代码侵入** |
| 能力 | 链路追踪 + 服务拓扑图 + 慢 SQL + JVM 监控 + 告警 |
| 存储 | ES / MySQL / H2 |
| 对比 Zipkin | SkyWalking 功能全、UI 好、开箱即用；Zipkin 轻量、生态标准 |
| 对比 Micrometer | Micrometer 是"标准门面 + 埋点"，需要接后端（Zipkin/Tempo）；SkyWalking 是"整套方案" |

---

## 十二、分布式 ID 与分布式锁（仅引入位置）

这两个不属于 Spring Cloud 组件，但在微服务里必然遇到，知道放哪就行。

| 问题 | 引入位置 | 常见方案 |
| --- | --- | --- |
| 分布式 ID | 各服务的**写库前**生成主键；订单号、流水号 | 雪花算法（`雪花ID` / 美团 Leaf / 百度 UidGenerator）、Redis `INCR`、数据库号段模式 |
| 分布式锁 | 跨服务的**临界区**：扣库存、抢券、幂等控制 | Redis（`SET NX PX` + Lua 释放）、**Redisson**（看门狗续期、可重入）、Zookeeper（临时顺序节点）、数据库唯一索引 |

> 一句话：**能不用分布式锁就别用**（改成无锁设计：唯一索引、状态机 CAS、消息串行化）；必须用时优先 Redisson，别手写 `SETNX` + `DEL`（会误删别人的锁）。

---

## 十三、完整微服务项目骨架

### 13.1 工程结构

```
cloud-demo/
├── pom.xml                      父工程：版本管理 + 依赖管理
├── cloud-common/                公共模块：Result、异常、常量、工具
│   └── pom.xml
├── cloud-gateway/               网关：8080
│   └── pom.xml
├── user-service/                用户服务：8081
│   └── pom.xml
└── order-service/               订单服务：8082（通过 Feign 调 user-service）
    └── pom.xml
```

```
浏览器 ──▶ :8080 Gateway ──/api/user/**──▶ user-service:8081 ──┐
                        └──/api/order/**─▶ order-service:8082 ──┤
                                                                 │ Nacos:8848
                        Sentinel Dashboard :8080（独立部署）      │ 注册 + 配置
```

### 13.2 父工程 pom.xml

```xml
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>cloud-demo</artifactId>
  <version>1.0.0</version>
  <packaging>pom</packaging>

  <modules>
    <module>cloud-common</module>
    <module>cloud-gateway</module>
    <module>user-service</module>
    <module>order-service</module>
  </modules>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.4</version>
    <relativePath/>
  </parent>

  <properties>
    <java.version>17</java.version>
    <spring-cloud.version>2023.0.1</spring-cloud.version>
    <spring-cloud-alibaba.version>2023.0.1.0</spring-cloud-alibaba.version>
  </properties>

  <dependencyManagement>
    <dependencies>
      <!-- 顺序：Boot parent → Cloud BOM → Alibaba BOM，后者覆盖前者 -->
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>${spring-cloud.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <dependency>
        <groupId>com.alibaba.cloud</groupId>
        <artifactId>spring-cloud-alibaba-dependencies</artifactId>
        <version>${spring-cloud-alibaba.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>

  <dependencies>
    <dependency>
      <groupId>org.projectlombok</groupId>
      <artifactId>lombok</artifactId>
      <optional>true</optional>
    </dependency>
  </dependencies>
</project>
```

### 13.3 cloud-common 模块

```xml
<!-- 只放依赖，不打成可执行 jar -->
<project>
  <parent>
    <groupId>com.example</groupId>
    <artifactId>cloud-demo</artifactId>
    <version>1.0.0</version>
  </parent>
  <artifactId>cloud-common</artifactId>
  <dependencies>
    <dependency>
      <groupId>com.alibaba.cloud</groupId>
      <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
    <dependency>
      <groupId>com.alibaba.cloud</groupId>
      <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-openfeign</artifactId>
    </dependency>
    <dependency>
      <groupId>com.alibaba.cloud</groupId>
      <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
    </dependency>
  </dependencies>
</project>
```

```java
// com.example.common.Result
@Data
public class Result<T> {
    private int code;
    private String msg;
    private T data;

    public static <T> Result<T> ok(T data) {
        Result<T> r = new Result<>();
        r.code = 200; r.msg = "ok"; r.data = data;
        return r;
    }
    public static <T> Result<T> fail(String msg) {
        Result<T> r = new Result<>();
        r.code = 500; r.msg = msg;
        return r;
    }
}
```

### 13.4 user-service

```yaml
server:
  port: 8081
spring:
  application:
    name: user-service
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
    sentinel:
      transport:
        dashboard: 127.0.0.1:8080
      eager: true
```

```java
@SpringBootApplication
public class UserApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserApplication.class, args);
    }
}

@RestController
@RequestMapping("/user")
public class UserController {

    @GetMapping("/{id}")
    @SentinelResource(value = "getUser", blockHandler = "fallback")
    public Result<User> getById(@PathVariable Long id) {
        return Result.ok(new User(id, "张三"));
    }

    public Result<User> fallback(Long id, BlockException ex) {
        return Result.fail("人多稍等");
    }
}
```

### 13.5 order-service（OpenFeign 调 user-service）

```java
@SpringBootApplication
@EnableFeignClients(basePackages = "com.example.order.client")
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

```java
@FeignClient(name = "user-service", path = "/user")
public interface UserClient {
    @GetMapping("/{id}")
    Result<User> getById(@PathVariable("id") Long id);
}
```

```java
@RestController
@RequestMapping("/order")
public class OrderController {

    private final UserClient userClient;

    public OrderController(UserClient userClient) { this.userClient = userClient; }

    @GetMapping("/{id}")
    @SentinelResource(value = "getOrder", blockHandler = "block")
    public Result<Map<String, Object>> detail(@PathVariable Long id) {
        Result<User> user = userClient.getById(1L);   // 像本地方法一样调用
        return Result.ok(Map.of("orderId", id, "user", user.getData()));
    }

    public Result<Map<String, Object>> block(Long id, BlockException ex) {
        return Result.fail("下单太火爆，请稍后");
    }
}
```

```yaml
# order-service 的 Feign 超时 + 日志
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            connectTimeout: 2000
            readTimeout: 3000
logging:
  level:
    com.example.order.client: debug
```

### 13.6 cloud-gateway

```xml
<project>
  <parent>
    <groupId>com.example</groupId>
    <artifactId>cloud-demo</artifactId>
    <version>1.0.0</version>
  </parent>
  <artifactId>cloud-gateway</artifactId>
  <dependencies>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-starter-gateway</artifactId>
    </dependency>
    <dependency>
      <groupId>com.alibaba.cloud</groupId>
      <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
    </dependency>
    <!-- ⚠️ 绝不能引入 spring-boot-starter-web -->
  </dependencies>
</project>
```

```yaml
server:
  port: 8080
spring:
  application:
    name: cloud-gateway
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
    gateway:
      discovery:
        locator:
          enabled: false          # 生产关掉自动路由，手工写更可控
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/user/**
          filters:
            - StripPrefix=2
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/order/**
          filters:
            - StripPrefix=2
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 20
                redis-rate-limiter.burstCapacity: 40
                key-resolver: "#{@ipKeyResolver}"
```

### 13.7 一条完整调用链（贯穿全文）

```
① 浏览器 GET http://localhost:8080/api/order/100
        │
        ▼
② Gateway
     - 断言 Path=/api/order/** 命中 order-service 路由
     - AuthGlobalFilter（order=-100）校验 JWT，注入 X-User-Id
     - RequestRateLimiter 令牌桶检查（Redis）
     - StripPrefix=2 → /order/100
     - 从 Nacos 本地缓存取 order-service 实例列表，轮询选一个
        │
        ▼
③ order-service:8082  /order/100
     - Sentinel WebInterceptor 埋点，检查 "getOrder" 资源规则
     - 调用 userClient.getById(1)
          ├─ JDK 代理 → 生成 GET http://user-service/user/1
          ├─ LoadBalancer 选出 user-service:8081
          └─ FeignAuthInterceptor 透传 Authorization
        │
        ▼
④ user-service:8081  /user/1
     - 查库返回 Result<User>
        │
        ▼
⑤ 原路返回，traceId 全程一致，日志可 grep 串联
```

---

## 十四、常见坑

| 坑 | 现象 | 根因 | 正确做法 |
| --- | --- | --- | --- |
| **版本不兼容**（最坑） | 启动报 `NoSuchMethodError`、`ClassNotFoundException`、`jakarta` 找不到 | Cloud/Boot/Alibaba 三者版本错配，或手写了子组件版本号 | 用 BOM 管版本，**子依赖不写 version**；升级前查官方对应表 |
| Nacos 注册不上 | 服务启动正常，控制台看不到实例 | ① 少开 9848/9849 端口 ② namespace 填了名字不是 ID ③ `spring.application.name` 没配 ④ 用了 `127.0.0.1` 但服务在容器里 | 云服务器安全组放行 8848+9848+9849；namespace 填 UUID；先 `curl` 探一下 |
| Gateway 与 SpringMVC 冲突 | 启动报 `Spring MVC found on classpath, which is incompatible with Spring Cloud Gateway` | 引入了 `spring-boot-starter-web`（常由 common 模块传递进来） | gateway 模块排除 web 依赖；common 里不要把 web starter 做成 `compile` 传递 |
| Feign 超时设置不生效 | 配了 `readTimeout` 还是 60s 超时 | 配置前缀写错（2022+ 是 `spring.cloud.openfeign.client.config`，老版是 `feign.client.config`）；或被 Hystrix/Sentinel 的超时覆盖 | 对版本查前缀；Sentinel 熔断的 `timeWindow` 不是超时，别混 |
| `@RefreshScope` 不生效 | 改了 Nacos 配置，值没变 | 类上没加注解；值在 `static`/`final` 字段；外部单例持有旧引用；没引 `spring-cloud-starter-bootstrap` 导致 bootstrap 阶段没拉配置 | 加 `@RefreshScope`；用 `@ConfigurationProperties`；确认 dataId 命名正确 |
| Sentinel 规则重启丢失 | 重启后所有规则清零 | 默认存内存 | 配 `spring.cloud.sentinel.datasource` 持久化到 Nacos；并注意控制台改的规则不会回写 Nacos |
| Sentinel 控制台看不到应用 | 控制台空列表 | 懒加载，没请求就不注册 | 配 `spring.cloud.sentinel.eager: true`，或先访问一次接口 |
| Sentinel 端口冲突 | 日志刷 `client Port 8719 already in use` | 同一台机多实例 | 会自动 +1，属正常；要固定就配 `spring.cloud.sentinel.transport.port` |
| 配置拉不到 | 启动用本地默认值 | dataId 规则不符（`服务名-profile.后缀`）；`file-extension` 与实际文件类型不符；group 不一致 | 照规则核对 dataId；Nacos 上直接看文件名 |
| 跨域报错 | `blocked by CORS policy`，OPTIONS 返回 403 | 网关鉴权过滤器把预检 OPTIONS 拦了 | 鉴权过滤器放行 `OPTIONS`；`globalcors.add-to-simple-url-handler-mapping: true` |
| `allow-credentials` 与 `*` 冲突 | 跨域带 cookie 失败 | 规范不允许 `credentials=true` + `origin=*` | 用 `allowed-origin-patterns` 或写具体域名 |
| Feign 首次调用慢 | 第一次几秒，之后正常 | 懒加载 + 建立连接 | 配 `spring.cloud.openfeign.lazy-attributes-resolution` 或预热 |
| Seata 全局事务不回滚 | 异常了但数据没回滚 | 异常被 catch 了；`@GlobalTransactional` 加在非入口方法；undo_log 表没建 | 异常要往外抛；确认每个库都建了 `undo_log` 表 |
| 定时任务/异步线程丢 traceId | 子线程日志里没有 traceId | MDC 是 ThreadLocal，不跨线程 | 用 `TaskDecorator` 传递 MDC，或用支持上下文传播的线程池 |

---

## 十五、面试必答清单（17 题）

**1. 微服务拆分的依据是什么？**
按业务能力（DDD 限界上下文）拆，一个服务一个数据库；再看变更频率、团队边界、性能热点。原则：高内聚低耦合、**不为拆而拆**、强事务关联的放一起。拆过头 = 分布式单体，比单体还难维护。

**2. 单体 vs 微服务怎么选？**
业务没跑通、团队小（<10 人）、没有 CI/CD 和监控体系 → 单体（模块化单体）。业务复杂、需要独立扩容、多团队并行 → 微服务。微服务是用运维复杂度换弹性，不是免费的。

**3. 微服务带来了哪些问题？**
服务发现、统一配置、统一入口、服务间调用、负载均衡、容错降级、分布式事务、链路追踪、日志聚合、分布式 ID/锁——正好就是 Spring Cloud 各组件的存在理由。

**4. Spring Cloud 是框架吗？**
不是。它是**规范 + 工具集**：定义 `DiscoveryClient`、`LoadBalancerClient` 这类抽象接口，具体由 Nacos/Eureka、LoadBalancer 实现；再用一堆 starter 做自动装配。版本用 BOM 统一管理，2020 年后改年月版（2023.0.x）。

**5. 为什么现在用 Nacos 不用 Eureka？**
Eureka 2.0 闭源、1.x 维护模式，且只有注册没有配置、没有控制台、不支持权重、AP 不可切 CP。Nacos 一个组件干三件事（注册 + 配置 + 控制台），支持 AP/CP 切换、命名空间隔离、权重灰度，国内生态成熟。熔断也从 Hystrix（停更）换成 Sentinel。

**6. 注册中心的 CAP 怎么选？为什么服务发现选 AP？**
注册中心是基础设施，**可用性优先**。集群脑裂时如果切 CP，少量节点存活就拒绝所有读写，全站服务无法注册/发现 = 灾难。选 AP 最多返回旧实例列表，调用失败还能重试/降级。Nacos 的实例数据走 Distro（AP），元数据走 Raft（CP），可按需切换。

**7. Nacos 服务发现的完整流程？**
提供方启动 register（临时实例）→ 每 5s 心跳 → 服务端 15s 无心跳标 unhealthy、30s 剔除 → 消费方 subscribe，服务端推送 + 客户端本地缓存兜底 → 下线 deregister（优雅下线要先摘流量再停进程）。

**8. 配置热更新的原理？**
Nacos 用**长轮询**：客户端发一个 hold 29.5s 的请求，服务端有变更立即返回变更的 dataId，客户端比对 md5 后重新拉取，发布 `RefreshEvent`，`@RefreshScope` 的 bean 被销毁重建。相比纯轮询（延迟高）和纯推送（要维护长连接），长轮询兼顾实时性和服务端压力。

**9. `@RefreshScope` 的原理和坑？**
它把 bean 包成代理，刷新时清空该 scope 的缓存，下次 getBean 用新 Environment 重建 → 得到新值。坑：`static/final` 字段不刷新；被别的单例构造器注入会持有旧对象；没有 `@RefreshScope` 的 `@Value` 永远不刷新。

**10. Gateway 和 Zuul 的区别？**
Zuul1 是 Servlet 阻塞模型，一请求一线程，高并发下线程耗尽；Gateway 基于 WebFlux + Netty 响应式，少量线程撑高并发，原生支持 WebSocket/长连接，内置几十个断言和过滤器。注意 Gateway **不能与 spring-boot-starter-web 共存**。

**11. Gateway 的三要素是什么？**
Route（id + uri + predicates + filters）、Predicate（路由匹配条件，可以多个，全部满足才命中）、Filter（`GatewayFilter` 绑单条路由、`GlobalFilter` 全局生效，按 order 排序，pre 正序 post 倒序）。

**12. OpenFeign 的原理？**
启动扫描 `@FeignClient` → 为每个接口生成 JDK 动态代理 → 方法调用进 `FeignInvocationHandler` → `Contract` 解析 SpringMVC 注解生成 `MethodMetadata` → 拼 `RequestTemplate` → `LoadBalancerFeignClient` 把 `serviceId` 换成真实 ip:port → HTTP 发出 → 反序列化返回。

**13. 熔断和限流的区别？**
限流是**入口**控制"我最多处理多少"，主动拒绝多余流量，保护自己；熔断是**出口**保护，下游错误率/慢调用超阈值就临时不再调用（快速失败），给下游恢复时间，半开探测恢复。降级是熔断/异常时的兜底返回。三者常一起用：入口限流 → 出口熔断 → 出错降级。

**14. Sentinel 的流控模式有哪几种？**
直接（限自己）、关联（关联资源忙时限自己）、链路（只限某入口进来的流量）。流控效果有快速失败、Warm Up（预热）、排队等待（漏桶）。

**15. Sentinel 熔断有哪三种策略？**
慢调用比例（RT 超阈值且比例达标）、异常比例、异常数。都比 Hystrix 细，且支持 `minRequestAmount` 防少量请求误判、`timeWindow` 控制熔断时长。

**16. 分布式事务方案怎么选？**
单库 → 本地事务。跨库强一致要求高、想少改代码 → **Seata AT**（undo_log + 全局锁，一阶段提交二阶段补偿）。资金/库存不能超卖、要高隔离 → **TCC**（Try 预留、Confirm/Cancel 幂等，代价是写三个方法）。长流程跨公司 → **Saga**。能接受最终一致且想更轻 → **本地消息表 / RocketMQ 事务消息**。都没必要 → 别拆库。

**17. 怎么保证接口幂等？**
① 唯一索引（数据库兜底，最可靠）② 令牌机制（先取 token，提交时删 token，删成功才处理）③ Redis `SET NX` 做请求去重（key = 业务标识 + 请求 ID，带过期）④ 状态机（只有待支付能改成已支付，`update ... where status=0` 判断影响行数）⑤ 乐观锁版本号。注意：Feign 重试、MQ 重复消费、用户连点，都会造成重复请求，**幂等都是必做项不是可选项**。

---

## 十六、组件速查表

| 需求 | 组件 | 关键 starter | 核心配置前缀 |
| --- | --- | --- | --- |
| 服务注册发现 | Nacos Discovery | `spring-cloud-starter-alibaba-nacos-discovery` | `spring.cloud.nacos.discovery.*` |
| 配置中心 | Nacos Config | `spring-cloud-starter-alibaba-nacos-config` | `spring.cloud.nacos.config.*` |
| 网关 | Spring Cloud Gateway | `spring-cloud-starter-gateway` | `spring.cloud.gateway.*` |
| 声明式调用 | OpenFeign | `spring-cloud-starter-openfeign` | `spring.cloud.openfeign.*` |
| 负载均衡 | Spring Cloud LoadBalancer | `spring-cloud-starter-loadbalancer` | `spring.cloud.loadbalancer.*` |
| 熔断限流 | Sentinel | `spring-cloud-starter-alibaba-sentinel` | `spring.cloud.sentinel.*` |
| 规则持久化 | Sentinel Datasource Nacos | `sentinel-datasource-nacos` | `spring.cloud.sentinel.datasource.*` |
| 分布式事务 | Seata | `seata-spring-boot-starter` | `seata.*` |
| 链路追踪 | Micrometer Tracing | `micrometer-tracing-bridge-brave` | `management.tracing.*` |
| 接口文档 | SpringDoc OpenAPI | `springdoc-openapi-starter-webmvc-ui` | `springdoc.*` |
| 健康检查 | Actuator | `spring-boot-starter-actuator` | `management.endpoints.*` |

**端口速查**

| 组件 | 端口 |
| --- | --- |
| Nacos | 8848（HTTP）/ 9848（gRPC，=8848+1000）/ 9849 |
| Sentinel Dashboard | 8080（默认，可改） |
| Sentinel 客户端 | 8719（被占自动 +1） |
| Seata Server | 8091 |
| Zipkin | 9411 |
| SkyWalking UI | 8080（注意和 Sentinel 撞） |

**依赖引入顺序（Maven 里也很重要）**

```
spring-boot-starter-parent
    └─ spring-cloud-dependencies (BOM import)
          └─ spring-cloud-alibaba-dependencies (BOM import，覆盖前者的组件版本)
                └─ 具体 starter（不写 version）
```

---

## 十七、学习路径

```
第 1 周：单体拆微服务的思维 + Nacos 注册/配置（能跑通两服务互调）
第 2 周：OpenFeign + LoadBalancer（会传 token、会配超时重试）
第 3 周：Gateway（会写断言、会写鉴权过滤器、会配限流）
第 4 周：Sentinel（会配流控/熔断/热点、会持久化到 Nacos）
第 5 周：Seata（跑通 AT 模式回滚）+ 链路追踪（traceId 串日志）
第 6 周：把上面拼成一个能部署的项目 + 压测验证限流熔断真的生效
```

**验证标准**：不是"能启动"，而是——
- 杀掉一个 user-service 实例，订单服务还能正常调用（负载均衡 + 健康检查生效）；
- 在 Nacos 改配置，不重启服务就生效；
- 用 `ab`/`jmeter` 打出 200 QPS，Sentinel 真的拦在 100；
- 下游服务 sleep 3s，Sentinel 熔断真的打开并走了降级返回。

---
