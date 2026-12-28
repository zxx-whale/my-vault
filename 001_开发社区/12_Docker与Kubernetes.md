# Docker与Kubernetes

> 容器化、Pod 诊断、K8s 网络与存储、Helm
> 共 61 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 145：多阶段构建让Spring Boot镜像从638MB瘦身到152MB]]
- [[#窍门 146：容器里JVM按宿主机64G内存扩堆——OOMKilled的元凶]]
- [[#窍门 147：Docker Compose健康检查+depends_on条件——告别"连接拒绝"]]
- [[#窍门 148：层缓存加速——改一行代码不再重装所有依赖]]
- [[#窍门 149：时区三处不一致——容器里的时间差了8小时]]
- [[#窍门 150：不用root运行容器——一个USER指令的安全防线]]
- [[#窍门 151：HEALTHCHECK——让Docker知道你的服务真的能用了]]
- [[#窍门 152：.dockerignore缺失——几百MB的构建上下文拖慢一切]]
- [[#窍门 153：ENTRYPOINT vs CMD——容器入口命令的正确组合]]
- [[#窍门 154：滚动更新瞬间502——缺少readiness探针和preStop的代价]]
- [[#窍门 448：CPU limit 是延迟刺客——CFS 节流让 P99 飙高但 CPU 利用率却很低]]
- [[#窍门 449：宿主机内存紧张时，kubelet 按 QoS 等级驱逐——核心服务反而先死]]
- [[#窍门 450：Liveness 探针是唯一"带尸体数"的探针——别用它检查外部依赖]]
- [[#窍门 451：CrashLoopBackOff 三板斧——exit code 会告诉你谁杀的]]
- [[#窍门 452：Pod Pending 的「0/N nodes available」报错是一张藏宝图——逐条解码]]
- [[#窍门 453：ConfigMap 三种挂载方式，更新生效行为完全不同——subPath 是"永不更新"]]
- [[#窍门 454：CronJob 停机超过 100 个周期后静默"放弃治疗"——startingDeadlineSeconds 的隐藏语义]]
- [[#窍门 455：PDB 保护过头会卡死整个节点排水——maxUnavailable: 0 是运维噩梦]]
- [[#窍门 456：集群升级的"陷阱清单"——deprecated API 扫描 + 版本偏斜要提前一个季度做]]
- [[#窍门 457：requests/limits 配置心法——「Requests 决定能不能上台，Limits 决定台上用不用得开」]]
- [[#窍门 458：Service 不通先看 Endpoints，不是重启 Pod —— kube-proxy 转发链路定位法]]
- [[#窍门 459：Ingress 404/502/503 三状态码分流排查 —— 每个码对应链路的不同断点]]
- [[#窍门 460：pathType 与 rewrite 捕获组 —— "改完yaml整站404"的隐形杀手]]
- [[#窍门 461：ndots:5 —— 一次外部域名查询被放大成 8 次 DNS 请求]]
- [[#窍门 462：DNS 间歇性 5 秒超时 —— conntrack UDP 竞争，锅不在 CoreDNS]]
- [[#窍门 463：Headless Service —— StatefulSet 直连 Pod 与绕过负载均衡的正确姿势]]
- [[#窍门 464：ExternalName 与手动 Endpoints —— 集群外 RDS/Redis 无缝接入]]
- [[#窍门 465：NetworkPolicy 配了不生效 —— 先查 CNI 再查选择器]]
- [[#窍门 466：iptables → IPVS —— 大规模集群的性能拐点与 conntrack 表满]]
- [[#窍门 467：externalTrafficPolicy: Local —— 客户端真实 IP 不再变成节点 IP]]
- [[#窍门 468：PVC 一直 Pending——先看有没有"配得上"的 StorageClass]]
- [[#窍门 469：Multi-Attach error——RWO 卷"一个萝卜一个坑"，两个 Pod 抢就报错]]
- [[#窍门 470：Pod 漂移要等 6 分钟——Attach/Detach 的"冷静期"不是卡死]]
- [[#窍门 471：StatefulSet 缩容不删 PVC——磁盘悄悄烧钱三年]]
- [[#窍门 472：subPath 挂载 ConfigMap——热更新从此失效]]
- [[#窍门 473：emptyDir 数据去哪了——重启不丢、漂移就丢]]
- [[#窍门 474：emptyDir 不设 sizeLimit——一个 Pod 能把整台节点的盘写爆]]
- [[#窍门 475：动态供盘默认 Delete 回收——手一抖删 PVC，数据当场蒸发]]
- [[#窍门 476：PVC 只能长大不能缩——扩容前的三道门]]
- [[#窍门 477：WaitForFirstConsumer——别让 PVC 在 Pod 还没出生时就绑错可用区]]
- [[#窍门 478：`another operation (install/upgrade/rollback) is in progress` — 上一次失败升级留下的"僵尸锁"]]
- [[#窍门 479：`randAlphaNum` 每次升级都换密码 — 用 `lookup` 让随机 Secret 只生成一次]]
- [[#窍门 480：Helm 4 的 `--wait` 语义变了 — 不加 `--wait` 时 `STATUS: deployed` 但 Pod 是 0/1]]
- [[#窍门 481：`--reuse-values` 和 `--reset-values` 的默认行为陷阱 — 一个 `--set` 就把历史值全洗掉]]
- [[#窍门 482：整型 values 被模板裸输出 — `cannot convert int64 to string` 与 `port: "80"` 类型陷阱]]
- [[#窍门 483：生产升级不加 `--atomic` = 失败了留一半 — 自动回滚是最后一道保险]]
- [[#窍门 484：CRD 不参与回滚也不该参与 — 把 CRD 从 release 生命周期里摘出来]]
- [[#窍门 485：`helm template` 里 `lookup` 永远返回空 — 本地渲染和集群渲染结果是两套]]
- [[#窍门 486：`nindent` 自带换行、`indent` 不带 — 缩进函数用错直接 YAML parse error]]
- [[#窍门 487：升级前先 diff — `helm diff` 插件让"这次升级会改什么"一目了然]]
- [[#窍门 488：`helm get values` + `helm history` — 排查线上配置漂移的两把钥匙]]
- [[#窍门 488：Chart.lock 不提交进 Git——CI 构建的依赖版本和本地不一样]]
- [[#窍门 489：found in Chart.yaml, but missing in charts/ directory——clone 仓库后直接 install 必报错]]
- [[#窍门 490：子 chart 的 values 写了却不生效——key 必须精确匹配依赖的 name/alias]]
- [[#窍门 491：condition 写了 false 子 chart 还是装上了——布尔值与 tags/conditions 的生效规则]]
- [[#窍门 492：同一个 redis 想装两份——alias 一图多实例，values 按别名分家]]
- [[#窍门 493：父 chart 禁不掉子 chart 的 hook——hook 声明即全局生效]]
- [[#窍门 494：pre-install Hook 里跑数据库迁移必挂——数据库还没就绪就执行了]]
- [[#窍门 495：升级报错 Job is already exists——hook-delete-policy 没配 + hook-weight 是字符串]]
- [[#窍门 496：helm uninstall 之后 hook 的 Job 还躺在集群里——hook 资源不受 release 管理]]
- [[#窍门 497：Chart 分发从 ChartMuseum 迁到 OCI Registry——helm push / oci:// 与私有 HTTP 仓库的 plain-http]]

---

## 窍门 145：多阶段构建让Spring Boot镜像从638MB瘦身到152MB

**📍 场景还原**
你在做一个Spring Boot电商项目，第一次写Dockerfile直接 `FROM openjdk:17` + `ADD app.jar`，构建出来的镜像638MB。每次CI推送到镜像仓库都要等好几分钟，同事吐槽"构建太慢了"。

**🔍 问题定位**
用 `docker history` 查看镜像层，发现基础镜像本身就占了500MB+（包含完整的JDK编译器、调试工具），而运行时只需要JRE。另外 `COPY . .` 把整个项目（含 `target/`、`.git`、`node_modules`）全送进了构建上下文，层缓存形同虚设。

**💡 解决方案**
采用多阶段构建：编译阶段用Maven+JDK，运行阶段只用JRE。

```dockerfile
# ── 阶段 1：编译 ──
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
# 先复制 pom.xml 利用层缓存（依赖不常变）
COPY pom.xml .
RUN mvn dependency:go-offline -B
# 再复制源码（代码常变）
COPY src ./src
RUN mvn package -DskipTests -B

# ── 阶段 2：运行 ──
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```
┌─────────────────────────────────────────────────┐
│           多阶段构建 vs 单阶段构建               │
├────────────────┬───────────────┬────────────────┤
│                │  单阶段构建    │  多阶段构建     │
├────────────────┼───────────────┼────────────────┤
│ 基础镜像       │ openjdk:17    │ temurin:17-jre │
│ 镜像大小       │ 638 MB        │ 152 MB         │
│ 含编译工具     │ ✓ 是（浪费）  │ ✗ 否（精简）   │
│ 构建上下文     │ 全量（慢）    │ 分层缓存（快） │
│ CI推送耗时     │ ~4分钟        │ ~50秒          │
└────────────────┴───────────────┴────────────────┘
```

**🧠 记忆锚点**
下次写Dockerfile就想到：「编译归编译，运行归运行——运行镜像里不要有编译器」

**⚠️ 踩坑提醒**
- 别忘了加 `.dockerignore` 排除 `target/`、`.git`、`node_modules`，否则构建上下文几百MB
- `COPY pom.xml` 必须在 `COPY src` 之前，否则改一行代码就要重装所有依赖

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 146：容器里JVM按宿主机64G内存扩堆——OOMKilled的元凶

**📍 场景还原**
你把Spring Boot应用部署到Docker容器，K8s里配了 `memory limit: 1G`。结果服务启动后很快就OOMKilled，GC日志里堆大小明显异常——明明限制了1G，堆却按几十G在分配。

**🔍 问题定位**
JVM默认基于**物理主机内存**计算堆大小，而非容器cgroup限制。老版本JDK（<10）不感知容器内存限制，看到宿主机64G内存就按比例分配堆，远超容器配额。

**💡 解决方案**
使用 `-XX:MaxRAMPercentage` 动态适配容器内存：

```dockerfile
ENTRYPOINT ["sh", "-c", \
  "java -XX:MaxRAMPercentage=70.0 \
        -XX:+UseG1GC -XX:MaxGCPauseMillis=200 \
        -Duser.timezone=Asia/Shanghai \
        -Dfile.encoding=UTF-8 \
        -jar /app/app.jar"]
```

```
┌──────────────────────────────────────────────────┐
│              JVM 内存分配对比                      │
├─────────────────┬──────────────┬─────────────────┤
│                 │  ✗ 错误写法   │  ✓ 正确写法     │
├─────────────────┼──────────────┼─────────────────┤
│ 参数            │ -Xmx4g       │ MaxRAMPercentage│
│                 │              │ =70.0           │
│ 容器limit 1G时  │ 堆按4G分配   │ 堆按700M分配    │
│                 │ → OOMKilled  │ → 正常运行      │
│ 容器limit 8G时  │ 堆仍4G（浪费）│ 堆按5.6G分配    │
│ 自适应          │ ✗ 写死了     │ ✓ 按比例缩放    │
└─────────────────┴──────────────┴─────────────────┘
```

**🧠 记忆锚点**
下次在容器里跑JVM就想到：「MaxRAMPercentage=70——堆取容器70%，剩30%给元空间+线程栈+堆外」

**⚠️ 踩坑提醒**
- JDK 10+ 默认开启 `UseContainerSupport`，但某些老基础镜像可能显式关闭过，要确认
- K8s清单里 `resources.limits.memory` 必须填写，否则容器无限制，JVM仍按宿主机内存算
- 留30%给非堆内存，别设90%以上

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 147：Docker Compose健康检查+depends_on条件——告别"连接拒绝"

**📍 场景还原**
你用Docker Compose编排Spring Boot + MySQL + Redis。`docker compose up` 后应用日志疯狂报 `Connection refused`，因为MySQL还没初始化完，应用就已经尝试连接了。

**🔍 问题定位**
Compose的 `depends_on` 默认只保证容器"已启动"，不保证服务"已就绪"。MySQL容器进程启动了，但初始化数据库、创建用户还需要几秒到几十秒。

**💡 解决方案**
给中间件加 `healthcheck`，应用端用 `condition: service_healthy` 等待：

```yaml
services:
  mall-mysql:
    image: mysql:8.0.36
    environment:
      MYSQL_ROOT_PASSWORD: mall@2026
    volumes:
      - ./data/mysql:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 30s

  mall-redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 3

  mall-gateway:
    build: ./mall-gateway
    environment:
      SPRING_PROFILES_ACTIVE: docker
    depends_on:
      mall-mysql:
        condition: service_healthy
      mall-redis:
        condition: service_healthy
    ports:
      - "8080:8080"
```

```
┌───────────────────────────────────────────────────────┐
│              服务启动顺序保障流程                       │
│                                                       │
│  docker compose up                                    │
│       │                                               │
│       ▼                                               │
│  ┌─────────┐   healthcheck    ┌───────────┐           │
│  │ MySQL   │ ───ping通过───→  │  Redis    │           │
│  │ 启动中  │                  │  启动中    │           │
│  └────┬────┘                  └─────┬─────┘           │
│       │ healthy                     │ healthy         │
│       ▼                             ▼                 │
│  ┌──────────────────────────────────────────┐        │
│  │  mall-gateway（condition: service_healthy）│        │
│  │  此时MySQL和Redis都已就绪，连接不再拒绝    │        │
│  └──────────────────────────────────────────┘        │
└───────────────────────────────────────────────────────┘
```

**🧠 记忆锚点**
下次Compose编排多服务就想到：「depends_on只管进程启动，service_healthy才管服务就绪」

**⚠️ 踩坑提醒**
- JRE基础镜像里没有 `curl`，所以Spring Boot容器的healthcheck别用curl，用wget或httpGet
- `start_period` 给够时间，MySQL初始化可能要30秒以上
- healthcheck的test命令要能在容器内实际执行（先手动 `docker exec` 试一下）

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 148：层缓存加速——改一行代码不再重装所有依赖

**📍 场景还原**
你每次改一行Java代码重新 `docker build`，发现Maven又在下载所有依赖，构建耗时2分钟。明明依赖没变，为什么每次都要重装？

**🔍 问题定位**
Docker的层缓存是**逐层匹配**的。如果你先 `COPY . .`（包含所有源码），再 `RUN mvn install`，那么任何文件变化都会导致 `COPY` 层缓存失效，后续所有层全部重新执行。

**💡 解决方案**
把"不常变的"放前面，"常变的"放后面：

```dockerfile
# ✅ 正确顺序：依赖描述文件 → 安装依赖 → 源码 → 编译
COPY pom.xml .                          # ← 不常变，走缓存
RUN mvn dependency:go-offline -B        # ← pom.xml没变就走缓存
COPY src ./src                          # ← 代码常变，但这层之后才重新编译
RUN mvn package -DskipTests -B

# ✅ 前端同理
COPY package.json package-lock.json ./  # ← 不常变
RUN npm ci                              # ← 走缓存
COPY . .                                # ← 代码常变
RUN npm run build
```

```
┌──────────────────────────────────────────────────────┐
│              层缓存命中流程                            │
│                                                      │
│  第1次构建                    第2次构建（改了Java代码）│
│                                                      │
│  COPY pom.xml    → 执行       COPY pom.xml    → 缓存✓│
│  RUN mvn dep     → 执行(20s)  RUN mvn dep     → 缓存✓│
│  COPY src        → 执行       COPY src        → 执行 │
│  RUN mvn package → 执行       RUN mvn package → 执行 │
│                                                      │
│  总耗时：~2min              总耗时：~30s（省了依赖下载）│
└──────────────────────────────────────────────────────┘
```

**🧠 记忆锚点**
下次优化Dockerfile构建速度就想到：「依赖文件先COPY，源码后COPY——不常变的靠前走缓存」

**⚠️ 踩坑提醒**
- `mvn dependency:go-offline` 不一定能下载所有插件，如果报错可以加 `-B` 批处理模式
- `.dockerignore` 必须排除 `target/`，否则源码COPY层永远因为target变化而失效
- npm用 `npm ci` 而非 `npm install`，严格按lock文件安装，更快更确定

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 149：时区三处不一致——容器里的时间差了8小时

**📍 场景还原**
你把应用部署到Docker后，发现数据库里订单创建时间比实际早了8小时。排查了半天以为是代码bug，结果是时区问题：容器UTC +08:00，数据库CST，应用日志又是另一个时区。

**🔍 问题定位**
Docker容器默认UTC时区，MySQL镜像默认UTC，而JVM默认读取容器系统时区。三处时区不一致，导致时间戳互相差8小时。

**💡 解决方案**
三处统一改为 `Asia/Shanghai`：

```dockerfile
# Dockerfile
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

ENTRYPOINT ["sh", "-c", \
  "java -Duser.timezone=Asia/Shanghai \
        -jar /app/app.jar"]
```

```yaml
# docker-compose.yml
services:
  mall-mysql:
    image: mysql:8.0.36
    environment:
      TZ: Asia/Shanghai
    command: --default-time-zone=Asia/Shanghai

  mall-app:
    build: .
    environment:
      TZ: Asia/Shanghai
      # JDBC连接串也要带时区
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/db?serverTimezone=Asia/Shanghai
```

```
┌──────────────────────────────────────────────────┐
│              时区一致性检查清单                     │
├──────────────┬──────────────┬────────────────────┤
│ 位置         │ ✗ 默认值      │ ✓ 应设为           │
├──────────────┼──────────────┼────────────────────┤
│ Docker容器   │ UTC          │ Asia/Shanghai      │
│ JVM参数      │ 跟随系统     │ -Duser.timezone    │
│ MySQL        │ UTC          │ --default-time-zone│
│ JDBC连接串   │ 无           │ serverTimezone=    │
│ 应用日志     │ 跟随JVM      │ 确保格式化用正确时区│
└──────────────┴──────────────┴────────────────────┘
```

**🧠 记忆锚点**
下次容器化部署就想到：「时区三处一起改——容器+JVM+数据库，只改一处等于没改」

**⚠️ 踩坑提醒**
- 只改Dockerfile的TZ不够，JVM可能不读系统时区，必须加 `-Duser.timezone`
- MySQL的 `--default-time-zone` 要在 `command` 或启动参数中指定
- 有些Alpine基础镜像没有时区数据，需要先 `apk add tzdata`

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 150：不用root运行容器——一个USER指令的安全防线

**📍 场景还原**
你的Dockerfile没有指定USER，默认以root身份运行容器。安全审计时被指出：如果应用存在漏洞被入侵，攻击者直接获得root权限，可以操作容器内所有文件甚至逃逸到宿主机。

**🔍 问题定位**
Docker容器默认以root运行。虽然容器有namespace隔离，但root权限+某些内核漏洞=容器逃逸风险。生产环境必须最小权限原则。

**💡 解决方案**
创建专用用户并切换：

```dockerfile
FROM eclipse-temurin:17-jre

# 创建非root用户
RUN addgroup -S app && adduser -S app -G app

WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar

# 切换到非root用户（必须在COPY之后，否则无法读取文件）
USER app

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```
┌──────────────────────────────────────────────────┐
│              不同基础镜像创建用户命令               │
├──────────────────┬───────────────────────────────┤
│ 基础镜像          │ 创建用户命令                   │
├──────────────────┼───────────────────────────────┤
│ Alpine           │ adduser -S app -G app          │
│ Ubuntu/Debian    │ useradd -r -s /bin/false app   │
│ CentOS/RHEL      │ useradd -r -s /sbin/nologin app│
│ 通用（推荐）      │ addgroup -S app &&             │
│                  │ adduser -S app -G app          │
└──────────────────┴───────────────────────────────┘
```

**🧠 记忆锚点**
下次写Dockerfile就想到：「USER app——一行代码，最小权限原则」

**⚠️ 踩坑提醒**
- `USER` 必须在 `COPY` 之后，否则非root用户无权写入工作目录
- 如果应用需要写日志文件，要提前 `chown` 相关目录
- `USER nonexistent` 构建不报错，运行时才挂——一定要先创建再切换

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 151：HEALTHCHECK——让Docker知道你的服务真的能用了

**📍 场景还原**
你用 `docker run -d` 启动了Spring Boot应用，`docker ps` 显示容器状态是Up。但访问接口返回503，服务还在初始化数据源、加载缓存。Docker只检查进程是否活着，不检查服务是否可用。

**🔍 问题定位**
Docker默认只看容器主进程是否存在（PID 1是否存活）。Spring Boot启动需要10-30秒，在此期间进程已经存在但服务还不能响应请求。

**💡 解决方案**
在Dockerfile中添加 `HEALTHCHECK`：

```dockerfile
# 使用wget（Alpine自带）而非curl（JRE镜像没有）
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health || exit 1

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```
┌──────────────────────────────────────────────────────┐
│              容器健康状态生命周期                       │
│                                                      │
│  启动 ──→ starting（前30秒不检查）                     │
│              │                                        │
│              ▼                                        │
│         healthy / unhealthy                           │
│              │                                        │
│         ┌────┴────┐                                   │
│         ▼         ▼                                   │
│    3次失败    恢复成功                                  │
│    → unhealthy  → healthy                             │
│                                                      │
│  查看状态：                                           │
│  docker inspect 容器名 --format '{{.State.Health}}'   │
└──────────────────────────────────────────────────────┘
```

**🧠 记忆锚点**
下次部署服务就想到：「HEALTHCHECK + start_period——给应用足够的启动时间，再开始检查」

**⚠️ 踩坑提醒**
- JRE基础镜像没有curl，用 `wget --spider` 替代
- `start_period` 要根据应用启动时间设置，Spring Boot微服务通常20-40秒
- K8s的探针比Docker HEALTHCHECK更强大（支持httpGet/tcpSocket/grpc），生产用K8s探针

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 152：.dockerignore缺失——几百MB的构建上下文拖慢一切

**📍 场景还原**
你 `docker build` 时发现第一步就在"Sending build context to Docker daemon"卡了好久，日志显示上下文有几百MB。明明源码才几MB，哪来的这么大？

**🔍 问题定位**
Docker构建时会把当前目录下所有文件（构建上下文）发送给Docker daemon。如果没有 `.dockerignore`，`target/`（编译产物几十到几百MB）、`.git/`（版本历史）、`node_modules/`（前端依赖）全会被打包发送。

**💡 解决方案**
在项目根目录创建 `.dockerignore`：

```gitignore
# .dockerignore
target/
.git/
.gitignore
*.md
*.yaml
*.yml
!docker-compose.yml
node_modules/
logs/
*.local.yaml
*.local.properties
.idea/
.vscode/
```

```
┌──────────────────────────────────────────────────┐
│              构建上下文大小对比                     │
├─────────────────┬──────────────┬────────────────┤
│                 │  无ignore    │  有ignore      │
├─────────────────┼──────────────┼────────────────┤
│ target/         │ ~200MB       │ ✗ 排除         │
│ .git/           │ ~50MB        │ ✗ 排除         │
│ node_modules/   │ ~300MB       │ ✗ 排除         │
│ 实际源码        │ ~5MB         │ ~5MB           │
│ 上下文总大小    │ ~555MB       │ ~5MB           │
│ 传输耗时        │ ~30s         │ <1s            │
└─────────────────┴──────────────┴────────────────┘
```

**🧠 记忆锚点**
下次创建Docker项目就想到：「先写.dockerignore再写Dockerfile——和.gitignore一样重要」

**⚠️ 踩坑提醒**
- `.dockerignore` 放在项目根目录（和Dockerfile同级）
- 用 `!` 前缀可以"不排除"某个文件（取反规则）
- CI环境中构建上下文传输慢，.dockerignore效果更明显
- 可以用 `trivy` 扫描镜像，检查是否有敏感文件意外打入

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 153：ENTRYPOINT vs CMD——容器入口命令的正确组合

**📍 场景还原**
你写Dockerfile时纠结用 `CMD` 还是 `ENTRYPOINT`，有时候用 `docker run image arg` 传参数不生效，有时候覆盖了不该覆盖的命令。

**🔍 问题定位**
`CMD` 是"默认命令"，可以被 `docker run` 后面的参数覆盖；`ENTRYPOINT` 是"固定入口"，`docker run` 的参数会追加到ENTRYPOINT后面。两者组合使用才是最佳实践。

**💡 解决方案**
`ENTRYPOINT` 定义主程序，`CMD` 定义默认参数：

```dockerfile
# 推荐写法：ENTRYPOINT + CMD 组合
ENTRYPOINT ["java"]
CMD ["-jar", "/app/app.jar"]

# 或者一行写法（更常见）
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```
┌──────────────────────────────────────────────────────────┐
│              ENTRYPOINT vs CMD 行为对比                    │
├──────────────────────────┬───────────────────────────────┤
│ docker run image         │ ENTRYPOINT    CMD             │
├──────────────────────────┼───────────────────────────────┤
│ 无参数                   │ java -jar app.jar             │
│                          │ (ENTRYPOINT + CMD)            │
├──────────────────────────┼───────────────────────────────┤
│ docker run image --debug │ java -jar app.jar --debug     │
│                          │ (CMD被覆盖，参数追加)          │
├──────────────────────────┼───────────────────────────────┤
│ docker run image bash    │ java -jar app.jar bash        │
│                          │ (⚠️ CMD被覆盖但不是你想要的)   │
├──────────────────────────┼───────────────────────────────┤
│ --entrypoint bash        │ bash                          │
│                          │ (ENTRYPOINT被覆盖)            │
└──────────────────────────┴───────────────────────────────┘

最佳实践：
  ENTRYPOINT = 主程序（不变）
  CMD = 默认参数（可变）
```

**🧠 记忆锚点**
下次写Dockerfile就想到：「ENTRYPOINT是干什么，CMD是默认怎么干——主程序用ENTRYPOINT，参数用CMD」

**⚠️ 踩坑提醒**
- 用JSON数组格式 `["java", "-jar"]` 而非shell格式 `java -jar`，否则SIGTERM信号无法正确传递
- Shell格式的CMD会被 `/bin/sh -c` 包裹，导致Java进程不是PID 1，收不到优雅停机信号
- 多个CMD只有最后一个生效，多个ENTRYPOINT也只有最后一个生效

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 154：滚动更新瞬间502——缺少readiness探针和preStop的代价

**📍 场景还原**
你把Spring Boot应用部署到K8s，配置了liveness探针。每次发版滚动更新时，部分请求返回502。查看网关日志，发现流量被切到了还在初始化的新Pod上。

**🔍 问题定位**
只有liveness探针（检查进程是否存活），没有readiness探针（检查服务是否就绪）。K8s认为"容器进程起来了"就通过Service切流量，但Spring Boot还在初始化数据源。另外老Pod被删除时，在途请求没有排空窗口。

**💡 解决方案**
配置双探针 + preStop优雅终止：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mall-product
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1           # 最多多1个Pod
      maxUnavailable: 0     # 升级期间可用副本不减少
  template:
    spec:
      containers:
        - name: mall-product
          image: registry.local/mall/product:1.8.0
          resources:
            requests: { memory: "768Mi", cpu: "250m" }
            limits:   { memory: "1Gi",  cpu: "1" }
          # 就绪探针：没通过前不接流量
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 40
            periodSeconds: 5
          # 存活探针：进程卡死自动重启
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
          # 优雅终止：给在途请求排空窗口
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 10"]
      terminationGracePeriodSeconds: 30
```

```
┌──────────────────────────────────────────────────────┐
│              滚动更新安全流程                          │
│                                                      │
│  旧Pod组 [v1] [v1] [v1]                              │
│       │                                              │
│       ▼  开始更新                                     │
│  [v1] [v1] [v1] + [v2]（新建，readiness未通过）       │
│       │                    │                         │
│       │              readiness通过                    │
│       │                    ▼                         │
│  [v1] [v1]    +    [v2] [v2]（流量切到v2）            │
│       │                                              │
│  preStop sleep 10s → 在途请求排空 → 删除旧Pod         │
│       │                                              │
│       ▼                                              │
│  [v2] [v2] [v2]  ← 更新完成，零502                   │
└──────────────────────────────────────────────────────┘
```

**🧠 记忆锚点**
下次配置K8s滚动更新就想到：「三件套——maxUnavailable=0 + readiness探针 + preStop sleep」

**⚠️ 踩坑提醒**
- Spring Boot 3.2+ 自动暴露 `/actuator/health/readiness` 和 `/actuator/health/liveness`，但需要 `management.endpoint.health.probes.enabled=true`
- `initialDelaySeconds` 要根据应用启动时间设置，给够余量
- `preStop` 的sleep时间要小于 `terminationGracePeriodSeconds`
- 压测验证：更新期间错误数应为0

**难度标签**：⭐⭐ 进阶

---

💡 **学习建议**
Docker容器化是Java开发者从"能写代码"到"能交付产品"的关键跨越。建议下一步学习：
1. **Docker Compose实战**：把你的WMS项目（MySQL + Redis + Spring Boot + Vue）用Compose一键编排
2. **镜像安全扫描**：学习 `trivy` 扫描镜像漏洞，养成CI中自动扫描的习惯
3. **日志收集**：了解Docker日志驱动（json-file/fluentd/loki），为生产环境日志集中管理打基础
4. **K8s入门**：从Minikube开始，理解Pod/Service/Deployment核心概念

---

**信息来源**：
- 掘金：《从零写出生产级Dockerfile：核心指令+层缓存+多阶段构建》(juejin.cn/post/7672999931841822762)
- CSDN：《电商系统Docker容器化部署实践：从Dockerfile镜像瘦身到K8s滚动上线》(blog.csdn.net/2503_94800646/article/details/168028126)
- 掘金：《springboot项目jar如何部署到docker》(juejin.cn/post/7616578572699009043)
- CSDN社区：《Windows下Docker+SpringBoot全栈容器化实战指南》
- Docker官方文档：HEALTHCHECK最佳实践

---

## 窍门 448：CPU limit 是延迟刺客——CFS 节流让 P99 飙高但 CPU 利用率却很低

**📍 场景还原**
某团队把 Spring Boot 服务部署进 K8s，limit 设了 `cpu: 500m`。压测时发现：节点 CPU 利用率才 30%，用户却反馈接口偶尔卡 200~400ms，P99 从 50ms 飙到 400ms+，监控上看不到任何报错。开发者百思不解：CPU 明明没打满，为什么慢？

**🔍 问题定位**
社区文章（danianpraka.sh《Kubernetes and CPU Limits》+ Medium 多篇案例）揭示了根因：K8s 的 CPU limit 不是"软约束"，而是映射到 Linux 内核 **CFS（Completely Fair Scheduler）带宽控制**。内核以 **100ms 为一个周期（cpu_period）** 给容器配额：`500m` = 每个周期只给你 **50ms CPU 时间**。一旦容器在周期内用完 50ms，剩余时间进程被**强制挂起（throttled）**，哪怕节点 CPU 全闲着也不给用。
Java 应用 GC、并行流、TLS 握手常瞬间多线程突发，50ms 配额毫秒级烧光 → 剩下几十毫秒整个进程"冻结" → 请求延迟毛刺。

```
┌───────── 一个 100ms CFS 周期 ─────────┐
│ [CPU消耗 50ms█]│[被节流挂起 50ms▒▒▒]│
│  ^limit烧光    ^进程冻住,请求排队      │
└───────────────────────────────────────┘
  节点CPU利用率: 30% ← 看起来很闲,实际在"坐牢"
```

**💡 解决方案**
```yaml
resources:
  requests:
    cpu: 500m        # 调度依据,保证下限
    memory: 1Gi
  limits:
    # cpu: 500m      ← 删掉或放宽 CPU limit(社区主流实践)
    memory: 1Gi      # memory limit 必须保留(防 OOM)
```
验证手段：`kubectl exec` 进容器看 `cat /sys/fs/cgroup/cpu/stat`（cgroup v1）里的 `nr_throttled` / `throttled_time`，或 Prometheus 的 `container_cpu_cfs_throttled_periods_total`。throttled 次数持续增长 = 正在被节流。

| 配置 | CPU突发 | 延迟表现 | 风险 |
|---|---|---|---|
| ✗ limit=500m | 被硬切 | P99 毛刺 400ms | 请求堆积 |
| ✓ 只设 requests | 自由突发 | 平稳 | 恶意邻居挤占(配独立节点池解决) |

**🧠 记忆锚点**
下次遇到「CPU 利用率不高但延迟抖动」就想到 CFS 节流——查 throttled 指标，而不是盯着 CPU 使用率。

**⚠️ 踩坑提醒**
内存 limit 千万别跟着一起删——内存超限是 OOMKill，必须保留。CPU limit 只在多租户硬隔离场景才有必要。

**难度标签**：⭐⭐⭐ 提升
**来源**：https://danianpraka.sh/posts/kubernetes-and-cpu-limits/ ；https://medium.com/@emilyharbord2/kubernetes-cpu-throttling-how-to-find-and-fix-slow-pods-3bd1ddbab686

---


---

## 窍门 449：宿主机内存紧张时，kubelet 按 QoS 等级驱逐——核心服务反而先死

**📍 场景还原**
CSDN 一篇踩坑记录：某电商平台大促期间，一台宿主机内存水位告急，kubelet 启动驱逐。结果最先被杀的是**核心订单微服务**，周边查询类服务安然无恙，订单链路雪崩。运维第一反应："凭什么最重要的先挂？"

**🔍 问题定位**
排查发现：订单服务是老应用，Pod spec 里**既没写 requests 也没写 limits**——在 K8s 里这是 **BestEffort** 等级。kubelet 驱逐顺序严格按 QoS 等级来：

```
驱逐优先级(高→低):
┌──────────────────────────────────────────────┐
│ 1. BestEffort (没写requests/limits)   ← 先死 │
│ 2. Burstable (requests≠limits,超用量优先)    │
│ 3. Guaranteed (requests==limits)      ← 最后 │
└──────────────────────────────────────────────┘
```
核心服务没配资源 = 自愿排队当第一个祭品。同节点上没超用量的 Burstable / Guaranteed Pod 反而安全。

**💡 解决方案**
核心服务一律配置完整资源并尽量对齐：
```yaml
resources:
  requests:
    cpu: "1"
    memory: 2Gi
  limits:
    cpu: "1"        # cpu==memory 都与requests相等 → Guaranteed
    memory: 2Gi
```
配套措施：给核心服务加 **PriorityClass**（`priorityClassName: high-priority`），kubelet 驱逐时优先级高者后死；非核心任务显式标低优先级。

| 服务类型 | QoS目标 | 附加保护 |
|---|---|---|
| ✗ 核心服务不配资源 | BestEffort(先死) | 无 |
| ✓ requests=limits+高优先级 | Guaranteed | PriorityClass 兜底 |

**🧠 记忆锚点**
下次部署核心服务就想到：没配 resources = BestEffort = 驱逐名单第一名。

**⚠️ 踩坑提醒**
Burstable 等级中，实际用量**超过 requests** 的 Pod 排在未超用量 Pod 前面被驱逐——所以 requests 设得太虚（远低于真实用量）同样危险。

**难度标签**：⭐⭐⭐ 提升
**来源**：https://blog.csdn.net/dicky_zhang3/article/details/165490573

---


---

## 窍门 450：Liveness 探针是唯一"带尸体数"的探针——别用它检查外部依赖

**📍 场景还原**
dev.to 上一个经典翻车案例：开发者给服务配了 liveness probe，探活端点里会顺手 `ping` 一下数据库。某天 DB 抖动 30 秒，探针连续失败，kubelet 把**健康的容器**杀了重启。重启后连接池冷启动 + 所有请求重来，DB 雪上加霜，形成重启风暴，RESTARTS 刷到两位数。

**🔍 问题定位**
根因：**liveness 的失败语义是"进程死了，杀掉重来"**。DB 连不上 ≠ 进程死了——进程活得好好的，只是下游抖了一下。用 liveness 检查外部依赖，等于把下游故障放大成本服务自杀。K8s 社区共识：**liveness 是唯一有"杀容器"后果的探针**，只应该检测进程自身的死锁/僵死。

```
DB抖动30s → liveness(检查DB)失败×3
    ↓ kubelet 杀容器 ✗
重启→连接池冷启动→请求涌回→DB更慢→更多Pod被杀(雪崩)

正确姿势: DB抖动 → readiness失败 → 摘流量
    ↓ 容器活着,流量暂切走
DB恢复 → readiness通过 → 流量回来 ✓
```

**💡 解决方案**
```yaml
livenessProbe:            # 只查进程自身,如 /healthz(纯内存检查)
  httpGet: {path: /healthz, port: 8080}
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:           # 依赖检查放这里,失败只摘流量
  httpGet: {path: /ready, port: 8080}   # /ready里可以查DB
  periodSeconds: 5
startupProbe:             # 慢启动服务必备,启动期挂起其他探针
  httpGet: {path: /healthz, port: 8080}
  failureThreshold: 30    # 30×10s=最长等5分钟启动
  periodSeconds: 10
```

| 探针 | 失败后果 | 该检查什么 |
|---|---|---|
| liveness | ✗ 杀容器重启 | 进程死锁/僵死（不查依赖） |
| readiness | 摘流量，容器保留 | 依赖健康/是否可接流量 |
| startup | 启动期屏蔽其他探针 | 慢启动应用 |

**🧠 记忆锚点**
下次配探针就想到：liveness 管"我死没死"，readiness 管"我能不能接客"——依赖检查一律进 readiness。

**⚠️ 踩坑提醒**
慢启动的 Java 应用（Spring Boot 大 context）没有 startupProbe 时，liveness 的 initialDelaySeconds 手调经常偏小，Pod 启动即被误杀进 CrashLoopBackOff。

**难度标签**：⭐⭐⭐ 提升
**来源**：https://dev.to/mubashirtaj/kubernetes-probes-liveness-readiness-and-the-restarts-they-cause-48hm ；https://stackoverflow.com/questions/65338947/

---


---

## 窍门 451：CrashLoopBackOff 三板斧——exit code 会告诉你谁杀的

**📍 场景还原**
阿里云开发者社区的一篇排查实录：某 K8s 组件 Pod 反复重启，`kubectl get pods` 一片 `CrashLoopBackOff`。新人只会 `kubectl delete pod` 复活术，删完十分钟后又崩，治标不治本。

**🔍 问题定位**
CrashLoopBackOff 是"结果"不是"原因"，三板斧定位真凶：

```bash
# 1. 看"上一次"容器日志——当前容器可能是刚重启的,日志早滚没了
kubectl logs <pod> --previous

# 2. 看 Last State——退出码是最直接的"验尸报告"
kubectl describe pod <pod>   # 关注 Last State: + Exit Code

# 3. 宿主机内核日志——OOMKill 在这里留底
dmesg -T | grep -i oom
```

**退出码速查表：**

| Exit Code | 含义 | 指向 |
|---|---|---|
| 137 | 128+9 (SIGKILL) | OOMKill（内存超 limit）或被强杀 |
| 143 | 128+15 (SIGTERM) | 正常终止信号（检查谁发的） |
| 1 | 应用通用错误 | 看日志：配置错/依赖连不上 |
| 0 | 正常退出 | 主进程跑完就退了（前台命令写错） |

**💡 解决方案**
按验尸结果对症：
- 137 + dmesg 有 OOM 记录 → 加内存 limit / 排查内存泄漏
- 1 + 日志报 Connection refused → 依赖未就绪，补 startupProbe 或依赖顺序
- 0 + no log → 容器命令是 `bash script.sh` 结束即退，改前台运行 `exec java -jar ...`

**🧠 记忆锚点**
下次看到 CrashLoopBackOff 就想到：先 `--previous` 拿尸检报告（Exit Code），再决定治哪科，别当"删Pod医生"。

**⚠️ 踩坑提醒**
Pod 重启超过一定次数后退避时间指数增长（10s→20s→…→5min）， delete pod 会让退避清零，掩盖"频繁崩溃"的严重程度。

**难度标签**：⭐⭐ 进阶
**来源**：https://developer.aliyun.com/article/1594629 ；https://www.cnblogs.com/david-cloud/p/18291479

---


---

## 窍门 452：Pod Pending 的「0/N nodes available」报错是一张藏宝图——逐条解码

**📍 场景还原**
掘金上一篇文章记录：团队在 K8s 部署新组件，Pod 一直 `Pending`，`describe` 输出 `0/9 nodes are available: 1 node(s) didn't match Pod's node affinity, 3 node(s) had untolerated taint..., 5 Insufficient cpu`。开发者看到一长串直接放弃，去群里问"是不是集群坏了"。

**🔍 问题定位**
这行报错其实**逐节点列出了失败原因**，9 个节点每个都给出了被拒理由，是天然的调度诊断图：

```
0/9 nodes are available:
├─ 1 node(s) didn't match Pod's node affinity  ← 亲和性写错
├─ 3 node(s) had untolerated taint {node...}   ← 有污点,没容忍
└─ 5 Insufficient cpu                          ← CPU不够(碎片化)
```
三条对应三类经典事故：
1. **亲和性冲突**（掘金案例）：nodeAffinity 硬约束 `requiredDuringScheduling` 写了不存在的 label 值（比如复制别的集群的 YAML，节点标签根本没打）；
2. **污点没容忍**：master 节点默认 `node-role.kubernetes.io/control-plane:NoSchedule`，没加 tolerations 就永远上不去；
3. **资源碎片**：每台节点剩 300m，Pod 要 800m——总和够但单台都不够，调度器不做拆分。

**💡 解决方案**
```bash
# 逐条对照解码,先看占比最大的一类
kubectl describe pod <pod> | grep -A 20 Events

# 亲和性检查:节点上到底有没有那个label?
kubectl get nodes --show-labels

# 污点检查
kubectl describe node <node> | grep Taints
```

| 报错片段 | 根因 | 修法 |
|---|---|---|
| didn't match node affinity | label 不存在/写错 | 补 label 或改 affinity |
| untolerated taint | 污点没容忍 | 加 tolerations（或确认不该上此节点） |
| Insufficient cpu/memory | 资源碎片或 requests 过大 | 调低 requests / 扩容 / 重排 |
| node(s) exceed max volume count | 挂盘数到上限 | 换存储类/清理卷 |

**🧠 记忆锚点**
下次看到 `0/N nodes available` 就想到：这不是报错，是逐节点的诊断清单，一条一条解码。

**⚠️ 踩坑提醒**
`Insufficient cpu` 算的是 **requests** 不是实际用量——把 requests 设成拍脑袋的大值，是"明明有资源却调度不上"的头号原因。

**难度标签**：⭐⭐ 进阶
**来源**：https://juejin.cn/post/7591301294298578971 ；https://serverfault.com/questions/989750/

---


---

## 窍门 453：ConfigMap 三种挂载方式，更新生效行为完全不同——subPath 是"永不更新"

**📍 场景还原**
Stack Overflow 高频问题：开发者用 ConfigMap 挂载 Nginx/应用配置，改了 CM 之后等了半天，**Pod 里的配置文件纹丝不动**。有人用环境变量方式挂，改 CM 后重启应用还是旧值，开始怀疑 K8s 出 bug。

**🔍 问题定位**
这不是 bug，是三种消费方式的机制差异（官方文档 + k8s#92296 有明确说明）：

```
ConfigMap 更新后:
┌────────────────────┬─────────────────────────────┐
│ env 环境变量        │ 永不更新(注入即定格)          │
│ volumeMount+subPath│ 永不更新(bind挂载单文件)      │
│ volumeMount 目录   │ ~1分钟内更新(kubelet同步周期) │
│ immutable CM       │ 永不更新(必须重建CM+滚动)     │
└────────────────────┴─────────────────────────────┘
```
subPath 的原理：它是把**单个文件 bind-mount** 进容器，kubelet 的更新流程是"原子替换目录里的符号链接"，对 bind 的单文件无能为力。环境变量则是容器启动时由 kubelet 注入一次，之后 CM 怎么改都无关。

**💡 解决方案**
需要热更新的配置：
```yaml
volumeMounts:
  - name: config
    mountPath: /etc/app        # 挂目录,不挂单文件
    # subPath: app.yml         ← 要热更新就删掉这行
volumes:
  - name: config
    configMap: {name: app-config}
```
不需要热更新的（如数据库连接串）：直接用 env 或 subPath，反而避免"文件变了进程不知道"的中间态。用不可变 CM（`immutable: true`）还能减轻 kubelet watch 压力，更新=换名字+滚动发布。

| 需求 | 选型 |
|---|---|
| ✗ 热更新 + subPath | 永不生效（经典翻车） |
| ✓ 热更新 + 目录挂载 | 延迟1分钟生效（应用需支持reload或SIGHUP） |
| ✓ 一次性配置 | env / subPath / immutable 均可 |

**🧠 记忆锚点**
下次"改了 ConfigMap 不生效"就想到三连问：env？subPath？immutable？——这三个词出现任何一个，热更新就是幻想。

**⚠️ 踩坑提醒**
目录挂载更新后，Nginx 这类程序不会自动重读文件，要么 `kubectl exec ... nginx -s reload`，要么配 reloader 工具自动滚动。

**难度标签**：⭐⭐ 进阶
**来源**：https://stackoverflow.com/questions/48561338/ ；https://github.com/kubernetes/kubernetes/issues/92296 ；https://kubernetes.io/docs/tutorials/configuration/updating-configuration-via-a-configmap/

---


---

## 窍门 454：CronJob 停机超过 100 个周期后静默"放弃治疗"——startingDeadlineSeconds 的隐藏语义

**📍 场景还原**
Kubernetes 官方文档记载的经典事故：某平台夜间 08:29 到 10:21 宕机（每分钟跑一次的 CronJob），恢复后只补跑了最后一次任务，中间约 110 个周期的任务**悄悄消失**，无告警无日志。数据团队第二天发现报表缺了一段，追查半天。

**🔍 问题定位**
官方文档 Limitations 一节写明：`startingDeadlineSeconds` 未设置时，若错过的调度次数**超过 100 次**，controller 直接放弃，打一条 Warning Event：
```
too many missed start times. Set or decrease .spec.startingDeadlineSeconds or check clock skew
```
另一个隐藏语义：`concurrencyPolicy: Forbid` 时，上一次任务还在跑导致本次被跳过——**也算 missed**，参与 100 次计数。长任务 + 高频调度 + Forbid 的组合会缓慢累积 missed 计数。

**💡 解决方案**
```yaml
spec:
  schedule: "*/5 * * * *"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 3600   # 只补1小时内的错过的调度,超时跳过
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3       # 保留失败记录便于排查
```
决策口径：任务允许补跑 → 设合理的 deadline（如 1-2 个周期窗口）；任务绝不允许补跑（如扣款对账）→ Forbid + deadline 设小 + 上游幂等。同时监控 controller 的 `TooManyMissedTimes` 事件。

| 场景 | 配置组合 |
|---|---|
| ✗ 不设 deadline + Forbid + 高频 | missed 静默累积→100次后罢工 |
| ✓ 设 deadline + 历史记录保留 | 行为可预期，可告警 |
| ✓ 不允许并发的长任务 | Forbid + 小 deadline + 幂等兜底 |

**🧠 记忆锚点**
下次 CronJob"没跑"就想到：先查 missed 计数与 `startingDeadlineSeconds`，再查时钟偏移（clock skew）——controller 不会无限补课。

**⚠️ 踩坑提醒**
`startingDeadlineSeconds` 设小于 10 秒可能永远不会被调度；节点 NTP 不同步也会被误判为大量 missed。

**难度标签**：⭐⭐⭐ 提升
**来源**：https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/ ；https://stackoverflow.com/questions/51065538/

---


---

## 窍门 455：PDB 保护过头会卡死整个节点排水——maxUnavailable: 0 是运维噩梦

**📍 场景还原**
K8s 社区论坛的典型案例：运维要做节点维护执行 `kubectl drain`，命令卡住不动，反复输出 `eviction retry`。集群里有几个 Deployment 只配了 1 个副本，且 PDB 写了 `minAvailable: 1`——**驱逐任何 Pod 都会让可用数低于 1，PDB 永远拒绝**，节点永远排水不完，维护窗口干瞪眼。

**🔍 问题定位**
PDB（PodDisruptionBudget）是"自愿驱逐"的闸门，drain 走的就是自愿驱逐 API。当 `minAvailable` 等于当前副本数（或 `maxUnavailable: 0`）时，闸门逻辑上不可能放行：

```
drain 节点A → 请求驱逐Pod → PDB检查: minAvailable=1, 当前=1
  → 0 available disruptions → 拒绝 → 重试 → 永远卡住
```
GitHub 上甚至有相关 issue（#138229）：Pod 已不在被排水的节点上，eviction 循环仍不退出，团队以为 K8s 出了大故障。

**💡 解决方案**
```yaml
# 单副本服务:要么别配PDB,要么接受维护期短暂不可用
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: web-pdb}
spec:
  maxUnavailable: 1     # 允许同时少1个(配合≥2副本才有意义)
  selector: {matchLabels: {app: web}}
```
规范顺序：**先把副本数扩到 ≥2，再上 PDB**。应急绕过（仅限确认影响范围后）：`kubectl drain <node> --force --delete-emptydir-data` 绕过 PDB 检查——这是对"PDB 保护"的暴力穿透，用完要复盘为什么会被卡。

| PDB写法 | 副本数 | drain结果 |
|---|---|---|
| ✗ minAvailable=1 + 1副本 | 1 | 永久卡死 |
| ✓ maxUnavailable=1 + ≥2副本 | 2+ | 正常滚动排水 |
| ✓ minAvailable=50% + 多副本 | 4+ | 保底50%可用 |

**🧠 记忆锚点**
下次 drain 卡住就想到：查 PDB 的 minAvailable 是否 ≥ 当前副本数——单副本服务配严格 PDB 等于给节点上了死锁。

**⚠️ 踩坑提醒**
`--force` 会无视 PDB 直接删 Pod，生产上先 `kubectl get pdb` 盘点所有 PDB 与副本数的匹配关系，再决定是否强排。

**难度标签**：⭐⭐⭐ 提升
**来源**：https://discuss.kubernetes.io/t/gracefully-drain-nodes-with-single-pod-deployments/15990 ；https://kubernetes.recipes/recipes/troubleshooting/pdb-allowed-disruptions-zero/

---


---

## 窍门 456：集群升级的"陷阱清单"——deprecated API 扫描 + 版本偏斜要提前一个季度做

**📍 场景还原**
dev.to 一篇长文《The Kubernetes Upgrade Trap》：某团队多年不升集群，等到不得不升级时发现：Helm chart 生成的是已废弃 API（如 `policy/v1beta1` 的 PodSecurityPolicy）、admission webhook 拒绝新版本资源、CNI 与目标版本不兼容——升级从"一天的事"变成三个月的考古工程。

**🔍 问题定位**
升级难不是难在 control plane 本身，而是**生态债**：老 API 版本被移除（`kubectl apply` 直接报 `no matches for kind`）、插件落后、CRD schema 不兼容。文中总结的 8 个常见错误里最致命的三条：
1. 只测 control plane 不测工作负载（升级成功 ≠ 应用能跑）；
2. 所有集群同时升级（爆炸半径拉满）；
3. 以为能随意降级（多数托管 K8s **不支持 control plane 降级**）。
另外注意版本偏斜规则：K8s 各组件间最多差 3 个小版本，跨大版本必须逐级升。

**💡 解决方案**
社区推荐的渐进路线：
```
① API废弃扫描(提前1季度): kubent / pluto / kube-no-trouble
   CI 里定期跑,新增废弃API就报警,避免堆积
② 兼容矩阵核对: CNI/CSI/Ingress/webhook/operator × 目标版本
③ 分环境灰度: dev → staging → prod,一次只升一档小版本
④ PDB 先行: 确认关键负载有 PDB,drain 节点不致服务瘫痪
⑤ 升级验收 = 应用层冒烟测试通过,而不是 kubectl version 对上
```

**🧠 记忆锚点**
下次提"集群该升级了"就想到：先跑 kubent 扫废弃 API——升级是一年四季的例行公事，不是年底消防演习。

**⚠️ 踩坑提醒**
托管集群（EKS/GKE/ACK）升级后节点会滚动替换，无 PDB 的单副本服务会被硬切；升级窗口前先检查 `kubectl get pdb` 全覆盖。

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：https://dev.to/varunvarde/the-kubernetes-upgrade-trap-a-practical-roadmap-to-escape-deprecated-apis-broken-add-ons-and-3kfa

---


---

## 窍门 457：requests/limits 配置心法——「Requests 决定能不能上台，Limits 决定台上用不用得开」

**📍 场景还原**
CSDN 一篇实战笔记开篇的金句：*"Requests 决定'你能不能上来'，Limits 决定'上来之后你能不能用得开'"*。很多团队照抄网上的 YAML（requests=limits 或干脆都不设），结果要么调度不上、要么高峰期被限流、要么被驱逐——三种病同一个根：没理解两个参数各自伺候谁。

**🔍 问题定位**
- **requests → 调度器看**：决定 Pod 放到哪台节点，是"资源保障下限"，不限制实际用量；
- **limits → kubelet/cgroup 看**：决定运行时天花板，CPU 超了被 CFS 节流（见窍门 448），内存超了被 OOMKill。
三组案例对应三种配法：

```
requests = limits  → Guaranteed:调度有保障,不能突发,适合核心服务
requests < limits  → Burstable :平时超卖省钱,高峰可突发,一般服务
都不设            → BestEffort:最先被驱逐(见窍门449),只配跑批任务
```

**💡 解决方案**
社区验证过的定量方法：用 **VPA recommender 或 Prometheus 的 `container_memory_working_set_bytes` P95** 取数，requests ≈ P95 用量的 80~100%，limits.memory ≈ requests × 1.3 留缓冲，CPU limit 按 448 号窍门的结论视情况不设。

| 服务类型 | requests | CPU limit | memory limit |
|---|---|---|---|
| ✗ 照抄模板不测量 | 偏大→资源碎片调度不上 | 偏小→延迟毛刺 | 偏小→OOMKill |
| ✓ 核心(Guaranteed) | P95用量 | =requests | =requests |
| ✓ 一般(Burstable) | P80用量 | 不设或放宽 | requests×1.3 |

**🧠 记忆锚点**
下次填 resources 就默念：requests 是给调度器的承诺，limits 是给内核的手铐——承诺别吹牛（防碎片），手铐内存必须戴（防OOM）、CPU 视情况松绑（防节流）。

**⚠️ 踩坑提醒**
memory 的 limit 对比基准是 `working set`（含 page cache 回收前用量），不是 RSS，压测取数时指标别拿错；CPU requests 只影响调度权重，设太高会造成全集群资源碎片。

**难度标签**：⭐⭐⭐ 提升
**来源**：https://blog.csdn.net/weixin_32612263/article/details/170879746 ；https://blog.csdn.net/weixin_31742871/article/details/168459247

---

### 💡 学习建议

本期开启了 **Kubernetes 容器编排实战** 新板块（此前 Docker 板块已覆盖镜像/单机容器层）。下一步方向：
1. **动手验证**：448/453/454 三条都可以用 minikube 或 kind 在本机复现（CPU 节流查 throttled 计数、ConfigMap 三种挂载、CronJob 补跑行为），比背结论有效十倍；
2. **串联旧知识**：把 Docker 板块的「MaxRAMPercentage」「HEALTHCHECK」「滚动更新 502」与本期的 QoS 驱逐、探针设计、PDB 串成一条"容器上生产"主线；
3. **下一期**：轮换到新板块——候选方向「Kubernetes 网络（Service/Ingress/DNS）」或「Kubernetes 存储与有状态应用（PV/PVC/StatefulSet）」，将结合 WMS 项目微服务化场景展开。

---
*归档路径：001_开发社区/2026-12/ ｜ 生成：Hermes 每日开发社区小窍门 cron*


---

## 窍门 458：Service 不通先看 Endpoints，不是重启 Pod —— kube-proxy 转发链路定位法

**📍 场景还原**
某电商项目迁入 K8s 后，订单服务（Spring Boot）调库存服务 `inventory-svc:8080`，偶发 `Connection refused`。运维上来就 `rollout restart`，重启后"好了"，过半小时又复发。团队一度怀疑是代码里连接池没配好。

**🔍 问题定位**
正确的排查起点是链路本身：Pod 调 Service 时流量路径是 `客户端Pod → kube-proxy规则(iptables/IPVS) → 目标Pod`。先确认 Service 背后到底挂了谁：

```bash
kubectl get endpoints inventory-svc
# NAME            ENDPOINTS          PORT
# inventory-svc   10.244.1.5:8080    8080   ← 有IP说明 selector 匹配到 Pod
#                                    ← 空的话，Connection refused 的根因就在这
```

Endpoints 为空只有两种可能：**selector 与 Pod label 对不上**，或 **readinessProbe 没过**（未就绪 Pod 不进 Endpoints）。这期《容器编排实战》里讲过探针，本期强调的是：Endpoints 是 Service 的"货真价实的后端清单"，一切"Service 不通"先查它，再查 kube-proxy 规则（`iptables-save | grep inventory` 或 `ipvsadm -Ln`）是否生成。

**💡 解决方案**

```
┌──────────────┐   selector    ┌────────────────┐   kube-proxy    ┌──────────┐
│ Service 对象 │ ────────────▶ │ Endpoints 列表 │ ──────────────▶ │ 目标 Pod │
│ (虚拟的IP)   │  匹配label    │ (真实Pod IP)   │  写转发规则      │ (监听8080)│
└──────────────┘               └────────────────┘                 └──────────┘
       │                            │
       ▼ 空Endpoints                ▼ Endpoints有IP但仍不通
  selector打错/探针没过         kube-proxy规则未生成 → 检查mode与规则
```

| 现象 | 先查什么 | 命令 |
|------|---------|------|
| Connection refused | Endpoints 是否为空 | `kubectl get endpoints <svc>` |
| 连接超时 | kube-proxy 规则是否存在 | `iptables-save \| grep <svc名>` |
| 部分节点通部分不通 | kube-proxy 是否在所有节点运行 | `kubectl get ds -n kube-system kube-proxy` |

**🧠 记忆锚点**
下次遇到"Service 调不通"就想到三连：`get endpoints`（有货吗）→ `describe pod`（探针过吗）→ `iptables-save`（规则生成吗），顺序不能反。

**⚠️ 踩坑提醒**
`kubectl get svc` 显示的 ClusterIP 是虚拟 IP，ping 它永远不通（没有实体），这是正常现象，别拿 ping 判断 Service 存活。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 459：Ingress 404/502/503 三状态码分流排查 —— 每个码对应链路的不同断点

**📍 场景还原**
一个多模块项目上线当晚：同一个域名，首页能打开，`/api` 接口却报 502；另一个同学改完 Ingress yaml 一刷新，整站 404。值班群里炸锅，有人喊"回滚"，有人喊"改 nginx.conf"。

**🔍 问题定位**
来自 CSDN《K8s Ingress 五步排查》的核心方法论：外部流量进集群路径固定为 **DNS → LB/NodePort → Ingress Controller → Service → Endpoints → Pod**，而三个状态码各自指向不同断点：

- **404**：流量已到 Controller，但没匹配到任何规则（Host/Path/IngressClass 不对），`upstream_addr` 为空；
- **503**：路由匹配上了，但 Service 没有可用 Endpoints；
- **502**：路由通了、Endpoints 也有 IP，但连不上后端——十有八九是 `targetPort` 写错（Service 写 8080，容器实际监听 8000）。

```bash
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=200 \
  | grep -E ' 404 | 502 | 503 '
# 日志里三个字段最值钱：upstream_addr / upstream_status / request_time
```

**💡 解决方案**

```
DNS/LB ──▶ Controller ──▶ Ingress规则 ──▶ Service/Endpoints ──▶ Pod
  │            │              │                │                 │
 到没到      接管没          对不对            有没有            通不通
 解析/旧IP   class不匹配    host/path错       Endpoints空       targetPort错
                                              → 503             → 502
```

| 状态码 | 含义 | 第一动作 |
|--------|------|---------|
| 404 | 路由没找到 | 查 Host/pathType/ingressClassName |
| 502 | 后端没连上 | 查 targetPort 与容器实际监听端口 |
| 503 | 后端列表为空 | `kubectl get endpoints` + readinessProbe |

```bash
kubectl get ingress -A          # 第一眼先看 ADDRESS 列：空=没被Controller接管
kubectl exec <pod> -- ss -lntp  # 容器里到底监听了哪个端口
```

**🧠 记忆锚点**
"404 是路由没找到，502 是后端没连上，503 是后端列表为空"——三个码对应三段链路，顺序搞反白查半小时。

**⚠️ 踩坑提醒**
排查永远从 `kubectl get ingress -A` 的 ADDRESS 列开始，别急着改 yaml；多套 Controller 共存的集群必须显式写 `spec.ingressClassName`，否则间歇性 404（两套配置随机接管）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 460：pathType 与 rewrite 捕获组 —— "改完yaml整站404"的隐形杀手

**📍 场景还原**
延续上面那次值班：有人为了把 `/old-api` 转发到新服务，给 Ingress 加了 `rewrite-target: /` 和 `path: /old-api`，结果刷新页面整站 404，后端日志显示请求路径被重写成了 `/`。

**🔍 问题定位**
三个独立陷阱叠加：
1. `pathType: Exact` 时 `/api` 和 `/api/` 是**两个不同路径**——前端请求带不带尾斜杠决定命中与否；
2. 多条规则同时命中时按**最长前缀优先**，不是按 yaml 书写顺序；
3. `rewrite-target` 不带捕获组时，nginx 会把整个匹配路径替换为 `/`——这就是"路径变成 / 后端 404"的根因。

**💡 解决方案**
rewrite 必须用正则捕获组配合：

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2   # 引用path里的第2个捕获组
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /old-api(/|$)(.*)     # 捕获组1: 斜杠或结尾；捕获组2: 剩余路径
        pathType: ImplementationSpecific
```

这样 `/old-api/user/list` → 后端收到 `/user/list`，而不是 `/`。

```
✗ path: /old-api  +  rewrite-target: /     → /old-api/user 变成 /         → 404
✓ path: /old(/|$)(.*)  +  rewrite-target: /$2 → /old-api/user 变成 /user  → 200
```

**🧠 记忆锚点**
下次写 rewrite 就想到：`rewrite-target: /$2` 必须和 `path(/|$)(.*)` 捕获组成对出现，单写一个必出事。

**⚠️ 踩坑提醒**
通配符 Host `*.example.com` 只匹配一级子域，`a.b.example.com` 不在内；TLS 的 secret 必须与 Ingress 同命名空间，跨 ns 引用会**静默失效**（不报错但 HTTPS 起不来）。

**难度标签**：⭐⭐⭐ 进阶

---


---

## 窍门 461：ndots:5 —— 一次外部域名查询被放大成 8 次 DNS 请求

**📍 场景还原**
某服务需要调用外部第三方 API（如 `api.payment-gateway.com`），监控显示接口 P99 高达 15 秒，但第三方自己压测只要 200ms。抓包发现 Pod 发出了大量对 `api.payment-gateway.com.default.svc.cluster.local` 这类奇怪域名的查询。

**🔍 问题定位**
每个 Pod 的 `/etc/resolv.conf` 默认带 `options ndots:5`：

```
nameserver 10.96.0.10
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

`ndots:5` 的含义是：**点数少于 5 的域名，先依次拼上 search 域查询，全部失败才查原名**。`api.payment-gateway.com` 只有 2 个点，于是先查 3 个 search 域拼出的假域名，再加 A/AAAA 双栈并发——一次真实查询被放大成最多 8 次请求（4 域名 × A+AAAA）。

**💡 解决方案**
对大量调用外部域名的 Pod，单独下调 ndots：

```yaml
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"    # 2个点以上的域名直接查原名，不再走search域
```

集群内部短名（`inventory-svc`，0 个点）仍然走 search 域正常解析，互不影响。

```
✗ 默认ndots:5  → 外部域名(2点) 先试3个search域×2协议 = 最多8次查询 → P99暴涨
✓ ndots:2      → 外部域名(2点) 直接查原名1次，内部短名仍走search域
```

**🧠 记忆锚点**
下次看到"集群里访问外部 API 特别慢"就想到 `cat /etc/resolv.conf` 里的 `ndots:5`，用 dnsConfig 降点数。

**⚠️ 踩坑提醒**
不要全局改 CoreDNS 或 kubelet 默认值——调太低会让集群内部短名解析失败；只对明确以外部域名为主要调用对象的 Pod 单独配。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 462：DNS 间歇性 5 秒超时 —— conntrack UDP 竞争，锅不在 CoreDNS

**📍 场景还原**
集群每隔一段时间出现 Pod DNS 查询挂 5 秒然后成功，`getent hosts xxx` 复现、过会儿又消失。值班记录里 CoreDNS 被重启了三次，问题依旧。这是 GitHub kubernetes#56903 的经典案例。

**🔍 问题定位**
根因在 Linux 内核 netfilter conntrack 模块：DNS 是 UDP，Pod 发出的查询经 SNAT/DNAT 后，**并发的 A + AAAA 两个查询五元组相同**，conntrack 处理时发生竞争，部分报文被丢弃——客户端等不到响应就按 5 秒超时重试。这是内核层缺陷，重启 CoreDNS 当然无效。验证方法：抓包看到请求发出但无响应，且 `conntrack -S` 里 `drop`/`insert_failed` 计数增长。

**💡 解决方案**
两层修复，按集群规模选：

```yaml
# 方案1（治标）：应用侧复用 DNS 连接（如 Java 的 dnsCachePolicy、glibc 单一查询）
# 方案2（治本）：部署 NodeLocal DNSCache，在每个节点上跑本地缓存，走 169.254.20.10
apiVersion: v1
kind: ConfigMap        # node-local-dns，kube-dns-upstream 转发到 kube-dns
metadata:
  name: node-local-dns
  namespace: kube-system
```

NodeLocal DNSCache 的价值：DNS 查询**不再经过 iptables DNAT 和 conntrack**（直接走本地 socket），从源头绕开竞争，同时缓存命中还能降低 CoreDNS 压力。

```
✗ Pod ──UDP──▶ iptables DNAT ──▶ CoreDNS     ← conntrack竞争，报文随机丢
✓ Pod ──UDP──▶ 169.254.20.10(节点本地缓存) ──▶ CoreDNS  ← 绕开conntrack
```

**🧠 记忆锚点**
下次遇到"DNS 偶尔挂 5 秒、重启 CoreDNS 没用"就想到 conntrack UDP 竞争，上 NodeLocal DNSCache 或让客户端复用 DNS 连接。

**⚠️ 踩坑提醒**
判断口诀（阿里云 ACK 排查文档）：**解析延迟恰好在 5 秒左右 → conntrack 竞争丢包；超过 5 秒 → 根本连不上域名服务器**（查 NetworkPolicy/防火墙是否挡了 53 端口）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 463：Headless Service —— StatefulSet 直连 Pod 与绕过负载均衡的正确姿势

**📍 场景还原**
部署 MongoDB 副本集（3 节点 StatefulSet）时，成员之间需要**互相知道对方的真实地址**来同步数据——普通 Service 只暴露一个虚拟 ClusterIP，副本集成员注册的全是同一个 IP，选举直接混乱。客户端做读扩散时也被 ClusterIP 的随机转发搞乱了 session 一致性。

**🔍 问题定位**
普通 Service 的 ClusterIP + kube-proxy 负载均衡对有状态应用是负资产：Pod 重建 IP 会变，而 IP 漂移的成员地址无法稳定注册。K8s 的答案是 `clusterIP: None` 的 Headless Service——不做负载均衡，DNS 直接返回**每个 Pod 的真实 IP**。

**💡 解决方案**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo-hs
spec:
  clusterIP: None      # 关键：无头
  selector:
    app: mongo
  ports:
  - port: 27017
---
# StatefulSet 里每个 Pod 获得稳定 DNS：
# mongo-0.mongo-hs.default.svc.cluster.local → Pod-0 的真实IP
# mongo-1.mongo-hs.default.svc.cluster.local → Pod-1 的真实IP
```

```
普通Service:   客户端 ─▶ ClusterIP(虚拟) ─kube-proxy─▶ 随机一个Pod   （LB，Pod无独立域名）
Headless:      客户端 ─DNS─▶ 逐个Pod真实IP                          （直连，稳定标识）
```

**🧠 记忆锚点**
下次部署数据库集群/需要 Pod 级稳定地址就想到 `clusterIP: None`——有状态用 Headless，无状态用普通 Service。

**⚠️ 踩坑提醒**
Headless Service 不经 kube-proxy，NetworkPolicy 和 Service 层面的会话保持（sessionAffinity）对它统统无效；客户端需要自己做负载均衡（如 MongoDB 驱动本来就是）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 464：ExternalName 与手动 Endpoints —— 集群外 RDS/Redis 无缝接入

**📍 场景还原**
项目迁移 K8s，但公司 RDS MySQL 和 Redis 还在集群外（云厂商实例）。最初每套环境的 Pod 都写死外网地址，换环境要改配置发版；测试环境连的是开发库，出过一次"删表删错库"的事故。

**🔍 问题定位**
K8s 提供两种把外部服务纳入集群服务发现的方式，目的都是**让应用只认一个稳定的集群内名字**，环境差异全部收敛到 Service 定义层：
1. **ExternalName**：纯 DNS CNAME 转发，适合外部有域名且端口固定的服务，无负载均衡；
2. **Service + 手动 Endpoints**（selector 留空）：自己填外部 IP，支持负载均衡和端口映射。

**💡 解决方案**

```yaml
# 方式1：ExternalName —— 应用连 mysql-svc:3306 即可
kind: Service
metadata:
  name: mysql-svc
spec:
  type: ExternalName
  externalName: rm-xxx.mysql.rds.aliyuncs.com

# 方式2：无selector Service + 手动Endpoints —— 两个外部IP还能负载均衡
kind: Service
metadata:
  name: redis-svc
spec:
  ports:
  - port: 6379
---
kind: Endpoints
metadata:
  name: redis-svc          # 名字必须与Service相同
subsets:
- addresses:
  - ip: 172.16.1.10
  - ip: 172.16.1.11
  ports:
  - port: 6379
```

```
选型：外部有域名、端口固定 ──▶ ExternalName（配置最简）
     需要负载均衡/端口映射 ──▶ Service+Endpoints
     只是给Pod访问外网开个口 ──▶ 别用Service，直接网络策略放行
```

**🧠 记忆锚点**
下次"集群内应用要连集群外数据库"就想到 ExternalName：应用永远写 `mysql-svc`，环境差异全在 yaml 里。

**⚠️ 踩坑提醒**
Endpoints 的名字必须与 Service 完全一致且同命名空间，否则 Service 找不到伴生 Endpoints；ExternalName 只做 DNS 层转发，**TLS 校验会失败**（证书域名是外部的）——客户端需关闭对应校验或改走 Service+Endpoints+TCP 转发。

**难度标签**：⭐⭐⭐ 进阶

---


---

## 窍门 465：NetworkPolicy 配了不生效 —— 先查 CNI 再查选择器

**📍 场景还原**
安全团队要求给支付 Pod 加网络隔离，有人写了 NetworkPolicy 后宣称"已生效"，实际攻击 Pod 照样连进 8080。检查发现集群 CNI 是 Flannel——**Flannel 原生不实现 NetworkPolicy**，策略资源创建成功但内核里根本没有对应规则。

**🔍 问题定位**
NetworkPolicy 只是一份"声明"，真正翻译成 iptables/eBPF 规则的是 CNI 插件：

```bash
# 第一问：我的CNI支持吗？
#   Flannel 原生：✗ 完全不生效
#   Calico / Cilium：✓ 完整支持
#   Flannel+Canal（Calico策略引擎）：✓
```

第二问：选择器语义。NetworkPolicy 是**白名单**模型——一个 Pod 被任何策略的 `podSelector` 选中后，未在 ingress/egress 中明确放行的流量**全部拒绝**；反之没被任何策略选中的 Pod 完全不隔离。

**💡 解决方案**

```yaml
kind: NetworkPolicy
metadata:
  name: allow-payment
spec:
  podSelector:
    matchLabels:
      app: payment          # 选中谁，谁就进入白名单模式
  policyTypes: ["Ingress", "Egress"]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: order        # 同namespace下允许order访问
    - namespaceSelector:
        matchLabels:
          env: prod         # 允许prod命名空间的所有Pod
    ports:
    - port: 8080
  egress:
  - to:
    - ipBlock:
        cidr: 10.96.0.10/32   # 允许访问CoreDNS
    ports:
    - port: 53
      protocol: UDP
```

```
排查顺序：① CNI支持策略吗 ──✗──▶ 换Calico/Cilium/Canal
              │✓
              ② 目标Pod被podSelector选中了吗 ──✗──▶ 策略根本不约束它
              │✓
              ③ DNS被egress误杀了吗 ──▶ 白名单必须放行53端口到CoreDNS
```

**🧠 记忆锚点**
下次"NetworkPolicy 不生效"就想到三连：CNI 支持吗 → podSelector 选中目标了吗 → egress 放行 DNS 了吗。

**⚠️ 踩坑提醒**
`podSelector` 与 `namespaceSelector` 写在**同一个 from 条目里是 AND**（选中的命名空间里带该 label 的 Pod），分成两个条目才是 OR——这是策略越写越松/越收越紧的经典语义坑。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 466：iptables → IPVS —— 大规模集群的性能拐点与 conntrack 表满

**📍 场景还原**
某集群扩到 200 个节点、Service 数量破 5000 后，新建连接偶发失败，节点上 `dmesg` 报 `nf_conntrack: table full, dropping packet`；同时每次 Service 变更，kube-proxy 全量刷 iptables 规则，CPU 飙高。

**🔍 问题定位**
iptables 模式的转发规则是**线性链表**：一条连接进来要从头到尾匹配规则链，规则数 O(Service×Pod)，5000 个 Service 时单节点规则上万条，匹配延迟和规则刷新都不可控。IPVS 模式底层是**内核哈希表**，查找 O(1)，且支持 rr/lc/sh 等多种调度算法。来自社区共识：小集群差异可忽略，**大规模生产必须 IPVS**。

**💡 解决方案**

```bash
# 检查当前模式
kube-proxy --version && curl -s localhost:10249/proxyMode   # 或看 kube-proxy 日志
# 切换 IPVS：ConfigMap kube-proxy  mode: "ipvs"，节点需加载内核模块
modprobe ip_vs ip_vs_rr ip_vs_wrr ip_vs_sh nf_conntrack

# conntrack 表满治理：调大上限 + 服务降级兜底
sysctl -w net.netfilter.nf_conntrack_max=1048576
sysctl -w net.netfilter.nf_conntrack_tcp_timeout_established=86400
```

| 维度 | iptables | IPVS |
|------|----------|------|
| 数据结构 | 线性规则链 | 内核哈希表 |
| Service 规模 | 数百个就吃力 | 万级无压力 |
| 负载均衡算法 | 随机 | rr/lc/sh/dh 等 |
| 匹配延迟 | O(n) 随规则增长 | O(1) |

**🧠 记忆锚点**
下次集群超过百节点/千 Service 就想到切 IPVS + 调 conntrack_max；看到 `table full, dropping packet` 就知道连接丢失不是应用问题。

**⚠️ 踩坑提醒**
IPVS 模式下 kube-proxy 仍依赖 iptables 做部分辅助（如 masquerade），别把 iptables 规则一刀切清空；conntrack 表是**全局共享**的，NAT 网关型业务（大量出站连接）同样会撑爆它。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 467：externalTrafficPolicy: Local —— 客户端真实 IP 不再变成节点 IP

**📍 场景还原**
风控系统上线后发现所有请求的客户端 IP 全是节点内网 IP（10.244.x.x / NodeIP），黑名单功能完全失效。抓包对比：流量过 Service 的 ClusterIP 转发后，源地址被 SNAT 改写。

**🔍 问题定位**
默认 `externalTrafficPolicy: Cluster` 下，从任意节点进来的外部流量会被转发到**任意节点上的 Pod**（可能跨节点），必须做 SNAT 才能让回包走原路——代价就是源 IP 丢失。改成 `Local` 后，节点只把流量转给**本节点上的 Pod**，路径不跨节点，无需 SNAT，源 IP 保留。

**💡 解决方案**

```yaml
kind: Service
metadata:
  name: api-gateway
spec:
  type: NodePort
  externalTrafficPolicy: Local    # 保留客户端真实IP
  selector:
    app: api-gateway
  ports:
  - port: 80
    nodePort: 30080
```

```
✗ Cluster(默认): 外部请求 ─▶ 节点A ─SNAT─▶ 节点B的Pod   → 源IP=节点A，风控失效
✓ Local:         外部请求 ─▶ 节点A ─直转─▶ 节点A的Pod   → 源IP保留
                 （前提：该节点上必须有此Service的Pod，否则丢包）
```

**🧠 记忆锚点**
下次"拿不到用户真实 IP"就想到 `externalTrafficPolicy: Local`；前提是所有节点都要能调度到该服务（用 DaemonSet 或反亲和打散），否则部分节点入口会静默丢包。

**⚠️ 踩坑提醒**
Local 模式牺牲了负载均衡均匀性（只有本节点有 Pod 才接流量）；Ingress 场景还要在应用里配合解析 `X-Forwarded-For`（nginx ingress 默认注入），两头缺一拿到的还是错 IP。

**难度标签**：⭐⭐⭐⭐ 高级

---

### 💡 学习建议

K8s 网络排查的核心是**链路思维**：任何"不通"都沿着固定路径逐段验证，而不是重启碰运气。建议下一步：

1. **动手验证链路**：在测试集群用 busybox Pod `nslookup` + `wget` 逐段测 Service → Endpoints → Pod，把 404/502/503 的复现实验亲手做一遍；
2. **深入一层协议**：本板块讲了"现象层"，下一层是 **CNI 实现原理**（Calico 的 BGP 路由 vs Cilium 的 eBPF），理解 Pod 跨节点通信的包到底怎么走；
3. **DNS 是高频重灾区**：把 ndots、conntrack 竞争、CoreDNS 缓存三个知识点串成一张图，面试与值班都用得上；
4. **安全收尾**：NetworkPolicy 学完后，可以进阶 **Cilium NetworkPolicy**（L7 层策略，能限制 HTTP path），是 K8s 网络安全的加分项。

---

### 来源
- CSDN：《域名访问404、接口502？K8s Ingress 五步排查》 https://blog.csdn.net/lianlin21212411/article/details/168452319
- imroc.cc：《Kubernetes 排障指南 — DNS 5秒延时》 https://imroc.cc/kubernetes-troubleshooting/cases/network/dns-lookup-5s-delay
- GitHub：kubernetes/kubernetes#56903（DNS intermittent delays of 5s）https://github.com/kubernetes/kubernetes/issues/56903
- kubernetes.io：Headless Services / NodeLocal DNSCache 官方文档 https://kubernetes.io/zh-cn/docs/concepts/services-networking/service/
- 掘金：《Kubernetes NetworkPolicy 实践与策略误区》 https://juejin.cn/post/7533510113069269002
- kubenatives.com：《Kubernetes DNS Troubleshooting: CoreDNS, ndots, and the 5-Second Timeout》 https://www.kubenatives.com/p/kubernetes-dns-troubleshooting-coredns
- 博客园/CSDN：kube-proxy iptables 与 IPVS 对比多篇（cnblogs.com/Leonardo-li/p/18643669 等）


---

## 窍门 468：PVC 一直 Pending——先看有没有"配得上"的 StorageClass

**📍 场景还原**
团队把一套 MySQL 迁到 K8s，用 StatefulSet + PVC 部署。Pod 卡在 Pending，`kubectl describe pod` 里没有任何调度报错，Node 资源充足、探针也没问题。新手会反复重启 Pod、加内存，全都没用。

**🔍 问题定位**
PVC Pending 和 Pod Pending 是两个层面的问题。Pod 因 PVC 没绑定而调度不下去时，报错往往藏在 PVC 而不是 Pod 事件里：

```bash
kubectl get pvc
# NAME        STATUS    VOLUME   CAPACITY   STORAGECLASS
# mysql-pvc   Pending                                      ← 空的！没绑上PV
kubectl describe pvc mysql-pvc
```
腾讯云一篇《PVC Pending 深坑复盘》总结的三大根因：
1. 集群里**根本没有任何 StorageClass**，而 PVC 没写 `storageClassName`（K8s 不会自己变出 PV）；
2. PVC 写的 SC 名字和集群里现存 SC **对不上**（拼写错误、环境间配置漂移）；
3. 有 SC 但对应的 **provisioner（CSI 驱动/NFS 插件）没起来或没部署**，没人响应这个申请。

**💡 解决方案**
按链路从下往上修：

```bash
# ① 集群里有SC吗？
kubectl get sc
# ② PVC指向的SC名对吗？
kubectl get pvc -o jsonpath='{.items[*].spec.storageClassName}'
# ③ provisioner活着吗？
kubectl get pods -n kube-system | grep -E 'csi|provisioner'
```

```yaml
# 正确姿势：显式指定SC，不赌默认值
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  storageClassName: "nfs-client"   # ✗ 不写 = 依赖default SC存在
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 20Gi
```

┌─────────────────────────────────────────┐
│ PVC Pending 排查三连                     │
├─────────────────────────────────────────┤
│ ① get sc        → SC存在吗？            │
│ ② describe pvc  → 事件里说什么？         │
│    "no persistent volumes available"     │
│    → 没人供给（SC缺失/provisioner挂了）  │
│ ③ get pods      → provisioner跑着吗？    │
└─────────────────────────────────────────┘

**🧠 记忆锚点**
下次看到 PVC Pending，先 `describe pvc` 看事件，再问三个问题：SC 存在吗？名字对吗？provisioner 活着吗？

**⚠️ 踩坑提醒**
- 多个 SC 时没标 `storageclass.kubernetes.io/is-default-class: "true"`，PVC 又没写名字，直接悬空。
- 测试环境和生产 SC 名不一致是常见事故源，SC 名要进部署清单统一管理。

**难度标签**：⭐⭐ 进阶
**来源**：腾讯云开发者社区《Kubernetes PVC Pending 深坑复盘》https://developer.cloud.tencent.com/article/2570589 ；掘金《Kubernetes 故障排查合集》https://juejin.cn/post/7687459980892340270

---


---

## 窍门 469：Multi-Attach error——RWO 卷"一个萝卜一个坑"，两个 Pod 抢就报错

**📍 场景还原**
某服务用 RWO（ReadWriteOnce）PVC 挂载数据。一次节点故障后 Pod 漂移重建，新 Pod 卡在 `ContainerCreating` 半小时不动。`kubectl describe pod` 出现经典报错：

```
Multi-Attach error for volume "pvc-xxxx"
Volume is already exclusively attached to one node and can't be attached to another
```

**🔍 问题定位**
RWO 卷的语义是**同一时刻只能被 attach 到一个节点**。Stack Overflow 70945223 的高票问答指出三种典型成因：
1. 旧节点 NotReady，但卷的 attach 记录还没清掉，K8s 不知道卷"其实已经没人用了"；
2. **多个 Pod 在不同节点挂同一个 RWO PVC**（比如 Deployment 副本数>1 共用一块盘——这是把 RWO 当 RWX 用了）；
3. 强删 Pod（`--force --grace-period=0`）没走正常 unmount/detach 流程，attach 记录残留（HPE 知识库明确指出这一点）。

**💡 解决方案**
分三种情况对症：

```bash
# ① 看卷到底attach在哪个节点、VA对象状态
kubectl get volumeattachments | grep pvc-xxxx

# ② 情况A：旧Pod是僵尸（节点已恢复）→ 正常删掉它，等detach完成后新Pod自然起来
kubectl delete pod old-pod -n xxx

# ③ 情况B：多副本共享数据 → 架构错了，换方案
```

| 场景 | 错误做法 ✗ | 正确做法 ✓ |
|---|---|---|
| 多副本读共享数据 | Deployment×N 挂同一 RWO PVC | 换 RWX 存储（NFS/CephFS）或每个副本独立 PVC |
| 多副本写共享数据 | 同上 | 别在Pod层共享——用数据库/MQ收口 |
| 单实例有状态应用 | Deployment+共享PVC | StatefulSet，每副本独立PVC |

**🧠 记忆锚点**
下次见到 `Multi-Attach error`，第一反应：**是不是把 RWO 当共享盘用了**——先数有几个 Pod 要挂它，再看 attach 在哪个节点没摘下来。

**⚠️ 踩坑提醒**
- `--force --grace-period=0` 强删带卷的 Pod 容易留下 detach 残留，是 K8s 官方明确"强烈不推荐"的操作。
- 修复手段（删僵尸Pod/清VA记录）都有数据风险，操作前先确认旧节点真的不再写这块盘。

**难度标签**：⭐⭐⭐ 提升
**来源**：Stack Overflow 70945223 https://stackoverflow.com/questions/70945223/ ；HPE《Pod fails with PVC Multi-Attach error》https://support.hpe.com/hpesc/public/docDisplay?docId=sf000102470en_us

---


---

## 窍门 470：Pod 漂移要等 6 分钟——Attach/Detach 的"冷静期"不是卡死

**📍 场景还原**
节点宕机后运维急着重启服务，把 Pod 挪到新节点，结果 Pod 在 `ContainerCreating` 卡了 5-6 分钟，事件里反复刷 `FailedAttachVolume`。值班同学以为是故障，开始重启 kubelet、重建 Pod，越搞越乱。

**🔍 问题定位**
这是 K8s Attach/Detach 控制器的**设计行为**，不是 bug。GitHub kubernetes#120571 和 digitalocean/csi-digitalocean#111 都记录了同样的时间线：
- 卷还登记在旧节点上（旧节点 NotReady，无法确认安全 detach）；
- 控制器要等旧的 attach 状态确认失效/被强制解除（约 6 分钟）后才允许 attach 到新节点；
- 期间新 Pod 一直 `FailedAttachVolume`，是"等待"，不是"失败"。

**💡 解决方案**
正确姿势是**给它时间 + 缩短冷静期**：

```
节点故障后Pod带卷漂移时间线：
┌──────────┐   ┌───────────────┐   ┌─────────────┐
│ 旧节点挂  │ → │ 等待force-detach│ → │ 新节点attach │
│ (NotReady)│   │ ~6min 冷静期    │   │ + mount     │
└──────────┘   └───────────────┘   └─────────────┘
     ✗ 此时强删重建Pod只会重新计时，更慢
```

```bash
# 确认它在"等"而不是"坏"：看事件的时间戳是否在推进
kubectl describe pod xxx | grep -A3 FailedAttachVolume

# 应急绕过（确认旧节点确实死了才用）：
kubectl delete volumeattachment <va-name>   # 强制清attach记录
```

**🧠 记忆锚点**
下次节点故障后 Pod 卡 `FailedAttachVolume`，先看表：**等 6 分钟**是正常流程；如果业务等不起，去清 `volumeattachment`，而不是反复删 Pod。

**⚠️ 踩坑提醒**
- 反复删除重建 Pod 会让 attach 重排队，比等更慢。
- 强删 VolumeAttachment 前必须 100% 确认旧节点不再写盘，否则可能双节点写同一卷导致数据损坏。

**难度标签**：⭐⭐⭐ 提升
**来源**：GitHub kubernetes#120571 https://github.com/kubernetes/kubernetes/issues/120571 ；csi-digitalocean#111 https://github.com/digitalocean/csi-digitalocean/issues/111

---


---

## 窍门 471：StatefulSet 缩容不删 PVC——磁盘悄悄烧钱三年

**📍 场景还原**
一个 StatefulSet 从 20 副本缩到 3 副本，一年后云账单审计发现几十块闲置云盘还在计费——缩容时 Pod 删了，但每块盘对应的 PVC **还躺在集群里**，Reclaim 策略是 Delete 也没用，因为 PVC 不删，PV 就不会释放。

**🔍 问题定位**
这是 K8s 的历史设计：StatefulSet 生成的 PVC（走 `volumeClaimTemplates`）**从不会自动删除**——缩容不删、删除 StatefulSet 本体也不删。官方 KEP-1847 专门为这个问题而立。设计意图是保数据：缩容可能只是临时扩容后的回落，删了盘数据就没了。

**💡 解决方案**
Kubernetes 1.27+（stable）用 `persistentVolumeClaimRetentionPolicy` 显式声明策略：

```yaml
apiVersion: apps/v1
kind: StatefulSet
spec:
  persistentVolumeClaimRetentionPolicy:  # 需 spec.persistentVolumeClaimRetentionPolicy
    whenDeleted: Delete    # 删除StatefulSet时：连PVC一起删
    whenScaled: Retain     # 缩容时：PVC保留（防误删数据）
```

| 组合 | 语义 | 适用场景 |
|---|---|---|
| whenDeleted=Retain + whenScaled=Retain | 全保留（默认，历史行为） | 数据千金难买 |
| whenDeleted=Delete + whenScaled=Retain | 删集合清盘、缩容留盘 | 大多数业务的折中选择 ✓ |
| 全 Delete | 全自动清理 | 纯缓存类、可重建数据 |

**🧠 记忆锚点**
下次缩容 StatefulSet，先问：**PVC 留不留？** 默认全留——要么配 retention policy，要么手动清理 `kubectl delete pvc -l app=myapp`（注意只删缩掉的序号）。

**⚠️ 踩坑提醒**
- 手动删 PVC 只删缩容后多余的序号（如从 20 缩到 3，删 `*-5` 到 `*-19`），别把在用的一起删了。
- PVC 删除后 PV 是否删除取决于 SC 的 `reclaimPolicy`（见窍门 475）。

**难度标签**：⭐⭐ 进阶
**来源**：Kubernetes KEP-1847 https://www.kubernetes.dev/resources/keps/1847/ ；Stack Overflow 65687515 https://stackoverflow.com/questions/65687515/

---


---

## 窍门 472：subPath 挂载 ConfigMap——热更新从此失效

**📍 场景还原**
Java 应用把 `application.yml` 从 ConfigMap 挂进容器：

```yaml
volumeMounts:
- name: config
  mountPath: /app/config/application.yml   # 挂单个文件
  subPath: application.yml                  # ← 罪魁祸首
```

改了 ConfigMap 等了半天，Pod 里的文件纹丝不动，而隔壁没用 subPath 的服务配置早就自动更新了。

**🔍 问题定位**
CSDN 多篇踩坑记录（如 wuyong15221125927 的《configmap subpath 慎用不会更新到挂载点》）证实：kubelet 对 ConfigMap 的热更新是**把整个目录的软链接重新指向新版本**（`..data` 目录切换）。subPath 挂载的是**单个文件 bind mount**，绕过了软链接机制——文件被固定在旧版本上，永不更新。同理 `subPathExpr`、以及环境变量方式引用的 ConfigMap 也都不热更新。

**💡 解决方案**

| 挂载方式 | 热更新 | 说明 |
|---|---|---|
| 挂整个目录（ConfigMap→dir） | ✓ 约1分钟 | 软链接切换，文件路径有效 |
| subPath 挂单文件 | ✗ 永不更新 | bind mount 固定 |
| env 环境变量 | ✗ 永不更新 | 注入时求值一次 |

```yaml
# ✗ 错误：subPath 单文件挂载
volumeMounts:
- name: config
  mountPath: /app/config/application.yml
  subPath: application.yml

# ✓ 正确：挂目录，让应用读目录下的文件
volumeMounts:
- name: config
  mountPath: /app/config/
volumes:
- name: config
  configMap:
    name: app-config
```

如果应用只能读固定单文件路径，用软链接补偿：在镜像里预建 `application.yml -> /app/config/application.yml`，ConfigMap 挂到 `/app/config/` 目录。

**🧠 记忆锚点**
下次 ConfigMap"改了不生效"，先看挂载方式：**subPath 和 env 一律不热更新**，改挂目录或滚动重启（kubectl rollout restart）。

**⚠️ 踩坑提醒**
- 即使挂目录，更新也有 ~1 分钟同步延迟，别改完立刻验证就下结论。
- 热更新只改文件，**应用会不会重读**是另一回事（Java 应用大多启动时读一次，需要配合 restart）。

**难度标签**：⭐⭐ 进阶
**来源**：CSDN https://blog.csdn.net/wuyong15221125927/article/details/121680234 ；博客园《Configmap&Secret使用小技巧》https://www.cnblogs.com/lvzhenjiang/p/15045248.html

---


---

## 窍门 473：emptyDir 数据去哪了——重启不丢、漂移就丢

**📍 场景还原**
应用把上传的临时文件写在 `/data`（emptyDir 挂载）。容器 OOM 重启后文件还在，团队以为这盘是持久的。直到某天节点维护 Pod 被调度到另一台机器，用户上传的文件全部消失，客服炸锅。

**🔍 问题定位**
emptyDir 的生命周期绑定在"**Pod 在这个节点上的一生**"：
- 容器崩溃重启（Pod 对象还在）：emptyDir 保留 ✓
- Pod 被删除/重调度到新节点：emptyDir 随之销毁 ✗
- K8s 官方文档原文：*"exists as long as that Pod is running on that node"*

重启能存活造成了"持久"的错觉，这是 emptyDir 最经典的误解。

**💡 解决方案**

```
数据要不要活过"换节点"？决策树：
┌─ 数据丢了无所谓（缓存/临时文件/中间产物）？
│    → emptyDir ✓
└─ 数据必须活下来（上传文件/数据库/会话）？
     → PV/PVC ✓
     → 或者根本不该落盘：对象存储(S3/OSS) ✓✓（Pod漂移零感知）
```

| 事件 | emptyDir | PV/PVC |
|---|---|---|
| 容器崩溃重启 | 保留 | 保留 |
| Pod删除重建（同节点） | 丢失 | 保留 |
| Pod漂移到新节点 | 丢失 | 保留（重新attach） |
| 节点磁盘损坏 | 丢失 | 看存储后端副本数 |

**🧠 记忆锚点**
下次设计"文件存哪"，先问一句：**这份数据能不能接受换台机器就没了？** 能→emptyDir；不能→PVC 或对象存储，没有中间选项。

**⚠️ 踩坑提醒**
- 登录态写本地文件（如本地 session）在 Pod 漂移时也会全丢，应放 Redis。
- `emptyDir.medium: "Memory"`（tmpfs）消耗的是**节点内存**，且计入容器内存 limit——写多了会被 OOMKill，比磁盘版更危险。

**难度标签**：⭐ 入门
**来源**：Kubernetes 官方 Volume Types https://kubernetes.io/docs/reference/storage/volume-types/ ；阿里云《Kubernetes Volume Basics》https://www.alibabacloud.com/blog/kubernetes-volume-basics-emptydir-and-persistentvolume_594834

---


---

## 窍门 474：emptyDir 不设 sizeLimit——一个 Pod 能把整台节点的盘写爆

**📍 场景还原**
某 Java 应用往 emptyDir 里写导出文件和日志缓冲。某天一条失控的代码开始无限写文件，emptyDir 没有 sizeLimit，直接写穿宿主机磁盘。kubelet 触发 `DiskPressure`，**整台节点上所有 Pod** 被 kubelet 按驱逐顺序开始驱逐——一个应用的 bug 放倒了同节点全部服务。

**🔍 问题定位**
K8s 官方 Node-pressure Eviction 文档说明：`nodefs.available`（kubelet 所在根盘）跌破阈值即触发 `DiskPressure` 污点，节点停止调度并开始驱逐 Pod（BestEffort 最先死）。emptyDir 默认写在 nodefs 上且**没有大小上限**，是节点磁盘的头号失控源。Medium 官方一篇最佳实践文指出：设了 `sizeLimit` 的 emptyDir 超限时，kubelet 会**驱逐该 Pod**，把爆炸半径限制在单个 Pod 内。

**💡 解决方案**

```yaml
volumes:
- name: cache
  emptyDir:
    sizeLimit: 500Mi     # ✓ 必设：超限驱逐此Pod，不烧整节点
```

```
┌────────────────────────────────────────────┐
│ emptyDir 写爆后的爆炸半径                    │
├────────────────────────────────────────────┤
│ ✗ 无sizeLimit：写穿nodefs                   │
│    → DiskPressure → 全节点驱逐              │
│ ✓ 有sizeLimit：只驱逐该Pod                  │
│    → 业务自愈，节点无恙                     │
└────────────────────────────────────────────┘
```

**🧠 记忆锚点**
下次写 emptyDir，跟自己说：**sizeLimit 是防火墙**——它决定失控的是"一个 Pod"还是"一台节点"。

**⚠️ 踩坑提醒**
- sizeLimit 不是硬限制：写超限后驱逐有延迟，不能当配额精确依赖。
- 监控要加 `nodefs.available` / `kubelet_volume_stats` 告警，别等 DiskPressure 才发现。
- emptyDir 与容器 writable layer 共用 nodefs，镜像清理策略（imagefs）也要一起规划。

**难度标签**：⭐⭐ 进阶
**来源**：Kubernetes Node-pressure Eviction https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/ ；Medium《Avoiding EmptyDir in Kubernetes》https://iampankajaswal.medium.com/avoiding-emptydir-in-kubernetes-best-practices-with-examples-including-sizelimit-f7f2f98b7e64

---


---

## 窍门 475：动态供盘默认 Delete 回收——手一抖删 PVC，数据当场蒸发

**📍 场景还原**
运维清理测试环境，`kubectl delete pvc` 删了一批"没在用"的 PVC。其中一块其实被生产旁路任务引用着——由于 StorageClass 的 `reclaimPolicy` 是默认的 **Delete**，PVC 一删，底层云盘被同步删除，数据不可恢复。

**🔍 问题定位**
Kubernetes 官方回收策略语义（博客园/阿里云多篇整理）：
- 动态供盘（StorageClass 自动建 PV）默认 `reclaimPolicy: Delete`——PVC 删除 → PV 删除 → **云盘删除**，一条链全自动，没有任何"确认"环节；
- `Retain` 策略下 PVC 删除后 PV 进入 `Released` 状态，数据还在盘上等人工处理。

**💡 解决方案**
重要数据两类防线：

```yaml
# ① SC级防线：重要存储类直接用Retain
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ssd-retain
reclaimPolicy: Retain          # ✓ 删PVC只Released，盘还在
```

```bash
# ② 已建PV的补救：现场改策略（只对未删除的PV有效）
kubectl patch pv pvc-xxxx -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

| 状态 | 含义 | 数据 |
|---|---|---|
| Available | 未绑定的空盘 | — |
| Bound | 已绑定PVC | 在用 |
| Released | PVC已删+Retain | **还在，可人工回收** ✓ |
| Failed | 回收失败 | 视情况 |

**🧠 记忆锚点**
下次建 StorageClass，先想回收策略：**生产重要数据一律 Retain**；Delete 只留给缓存类、确认可丢的数据。

**⚠️ 踩坑提醒**
- `Retain` 不是"自动安全"：Released 的 PV 需人工清数据→改 claimRef 才能复用，流程要写进运维手册。
- 删除前先 `kubectl get pv` 确认对应 PV 的 RECLAIM POLICY 列，Delete 策略的 PV 删 PVC 就是删盘。

**难度标签**：⭐⭐ 进阶
**来源**：博客园《更改 PersistentVolume 的回收策略》https://www.cnblogs.com/varden/p/15098032.html ；阿里云《kubernetes 中 pv 的回收策略》https://developer.aliyun.com/article/1310922

---


---

## 窍门 476：PVC 只能长大不能缩——扩容前的三道门

**📍 场景还原**
数据库盘 20Gi 写满，开发要求扩到 100Gi。运维直接改 PVC 的 `resources.requests.storage` 为 50Gi，结果 PVC 事件报错没反应；另一环境改了想再改回去（100Gi→20Gi），被直接拒绝。

**🔍 问题定位**
CSDN《Kubernetes 存储扩容避坑指南》总结的三道门：
1. **缩容：K8s 原生不支持**，`Forbidden: field is immutable` 之后即使重建 PVC，文件系统也不能缩——别想了，规划时就留余量；
2. **扩容前提①**：StorageClass 必须开 `allowVolumeExpansion: true`，没开的 SC 一律扩不动；
3. **扩容前提②**：CSI 驱动要支持该卷类型的在线扩容，个别类型（部分 NFS provisioner）不响应扩容请求，PVC 永远卡在 `Resizing`。

**💡 解决方案**

```yaml
# ① SC开门
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ssd
allowVolumeExpansion: true    # ✓ 没这行一切免谈
provisioner: ebs.csi.aws.com
```

```bash
# ② 改PVC申请量（只能改大）
kubectl patch pvc mysql-pvc -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'

# ③ 验证：文件系统层扩容
kubectl get pvc mysql-pvc
# 若卡在FileSystemResizePending：文件系统等待扩容，
# 部分卷类型需重启Pod完成最后一步
kubectl delete pod mysql-0   # 重建时完成fs扩容
```

┌──────────────────────────────────────┐
│ PVC 容量变更规则                      │
├──────────────────────────────────────┤
│ 扩容 ✓ SC.allowVolumeExpansion=true  │
│        + CSI支持                     │
│ 缩容 ✗ 不可变字段，原生不支持        │
└──────────────────────────────────────┘

**🧠 记忆锚点**
下次盘不够，记住顺序：**先查 SC 开没开 allowVolumeExpansion → patch 只能改大 → 卡 Resizing/FileSystemResizePending 时重启 Pod 收尾**。

**⚠️ 踩坑提醒**
- 有状态应用扩容窗口选低峰：部分卷类型扩容需要 Pod 重启，趁机走一次规范发布。
- 规划容量按增长的 P95 再乘安全系数，因为"缩回来"这条路永远不存在。

**难度标签**：⭐⭐⭐ 提升
**来源**：CSDN《Kubernetes 存储扩容避坑指南》https://blog.csdn.net/kguogao/article/details/161788284 ；CSDN《K8S存储避坑指南》https://blog.csdn.net/weixin_33585822/article/details/168813448

---


---

## 窍门 477：WaitForFirstConsumer——别让 PVC 在 Pod 还没出生时就绑错可用区

**📍 场景还原**
多可用区集群里部署带盘的应用，Pod 一直 Pending，事件显示 `node affinity/Availability Zone mismatch`：PVC 的云盘被创建在了 A 可用区，而 Pod 只能被调度到 B 可用区——**盘和人不在一个区，永远合不了体**。

**🔍 问题定位**
原因在 StorageClass 的 `volumeBindingMode`。默认值 **`Immediate`**：PVC 一创建就立刻供盘绑定，此时 K8s 还不知道将来哪个 Pod 用它、会被调度到哪个区——只能"盲选"一个区建盘。如果调度约束（节点亲和、topology、资源余量）后来把 Pod 指去别的区，卷和 Pod 就永久异地。K8s 官方为此提供 **`WaitForFirstConsumer`**：PVC 创建后先不供盘，**等第一个消费者（Pod）调度决策出来**，再按 Pod 的可用区建盘。

**💡 解决方案**

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ssd
volumeBindingMode: WaitForFirstConsumer   # ✓ 等Pod调度结果再建盘
provisioner: ebs.csi.aws.com
```

| 模式 | 供盘时机 | 跨AZ风险 |
|---|---|---|
| Immediate（默认） | PVC创建即供盘 | 有——可能绑错区 ✗ |
| WaitForFirstConsumer | Pod调度后按拓扑供盘 | 无——盘随Pod走 ✓ |

```
Immediate：PVC ──建盘(随机区)──→ Pod调度到别的区 → 永久Pending ✗
WaitFirst：Pod先调度 ──确定AZ──→ 按AZ建盘 ──→ 完美合体 ✓
```

**🧠 记忆锚点**
下次多可用区集群里带盘应用 Pending 且报 affinity/zone mismatch，先看 SC 的 **volumeBindingMode**——改成 WaitForFirstConsumer，让盘等 Pod 而不是 Pod 等盘。

**⚠️ 踩坑提醒**
- WaitForFirstConsumer 模式下 PVC 创建后会停在 Pending 一段时间（等消费者），这是正常的，不是故障。
- 该模式不感知"被调度器拒绝"的情况：如果 Pod 因其他原因（资源不足）迟迟调度不了，盘也一直不建，排查时两条线都要看。

**难度标签**：⭐⭐⭐ 提升
**来源**：Kubernetes 官方 StorageClass 文档（volumeBindingMode 语义）；综合社区多AZ调度故障复盘（基于官方文档与通用实践整理）

---

💡 **学习建议**
本板块 10 条已把「盘从申请到销毁」的全生命周期踩坑过完：申请（PVC Pending/SC/bindingMode）→ 挂载（Multi-Attach/subPath）→ 运行（emptyDir 失控）→ 扩容（只大不小）→ 回收（reclaimPolicy/StatefulSet PVC）。下一步建议动手实验串一遍：`minikube`（或 kind）里手动创建 NFS StorageClass → PVC → StatefulSet，故意做错三件事（删默认SC、subPath挂ConfigMap、缩副本），观察故障现象对号入座。结合前面 K8s 实战与网络板块，你已具备完整的 K8s 排障三板斧：**Pod（状态机+探针）→ 网络（Service/DNS）→ 存储（PV/PVC）**，面试中"线上 Pod 起不来怎么排查"可以从这三层作答。

---

*生成：Hermes 定时任务 · 板块轮换第55个板块（section_index=54）· 去重已核对 covered_topics*


---

## 窍门 478：`another operation (install/upgrade/rollback) is in progress` — 上一次失败升级留下的"僵尸锁"

**📍 场景还原**
一位开发者在 CI 流水线里执行 `helm upgrade --install --force --atomic --wait` 部署应用（Stack Overflow 问题 #65006907），某次升级因为 Pod 起不来超时失败了。此后每次重新触发部署，Helm 都直接报错：

```
Error: UPGRADE FAILED: another operation (install/upgrade/rollback) is in progress
```

他反复重试升级，错误一模一样，明明 CI 里根本没有并发的部署任务。

**🔍 问题定位**
Helm 的 release 状态存储在集群里的 Secret 中（`sh.helm.release.v1.<release>.v<N>`）。上一次升级失败时，最新 revision 的状态被写成了 `pending-upgrade`（或 `pending-install`/`pending-rollback`），进程中断后没有机会恢复。Helm 看到"上一个操作还在进行中"，出于并发保护直接拒绝新操作——这不是锁没释放，是**状态标记没人清理**。排查命令：

```bash
helm history myapp -n prod
# 会看到最新 revision STATUS 是 pending-upgrade，而非 deployed/superseded
```

**💡 解决方案**
正确姿势是**先回滚到上一个成功版本**，让 Helm 把状态归位，再重新升级：

```bash
# 1. 查看历史，确认 pending 的 revision
helm history myapp -n prod

# 2. 回滚到上一个成功 revision（如 revision 15）
helm rollback myapp 15 -n prod

# 3. 现在可以正常升级了
helm upgrade --install myapp ./chart -n prod
```

```
┌─────────────────────────────────────────────────────┐
│ 升级失败（Pod 起不来）                                │
│   ↓                                                 │
│ revision N 状态 = pending-upgrade  ←"僵尸锁"         │
│   ↓                                                 │
│ 后续所有 upgrade 一律报 another operation in progress │
└─────────────────────────────────────────────────────┘
        正确解法                          错误解法
┌──────────────────────┐    ┌──────────────────────────┐
│ helm rollback <N>    │    │ 手动去删 release Secret   │
│ 状态机正常归位 ✓      │    │ 破坏 Helm 元数据 ✗        │
└──────────────────────┘    └──────────────────────────┘
```

**🧠 记忆锚点**
下次遇到"another operation in progress"就想到：`helm history` 找 pending → `helm rollback` 归位 → 再升级。

**⚠️ 踩坑提醒**
- 不要一上来就手动删 Secret——那是最后的兜底，会绕过 Helm 的状态机；
- 网上老文章推荐的 `helm upgrade --force` 并不能清掉 pending 状态，先 rollback 才有效；
- 用 `--atomic`（见窍门 483）可以从源头减少失败升级残留 pending 状态的概率。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 479：`randAlphaNum` 每次升级都换密码 — 用 `lookup` 让随机 Secret 只生成一次

**📍 场景还原**
有人在 chart 里这样生成数据库密码（Stack Overflow 问题 #67617808）：

```yaml
data:
  password: {{ randAlphaNum 32 | b64enc | quote }}
```

第一次安装一切正常。之后某天 Pod 重启/做了一次 `helm upgrade`，应用突然连不上数据库了——因为 Helm 重新渲染模板时 `randAlphaNum` 生成了一串**全新密码**写进 Secret，而数据库里初始化的还是旧密码，Pod 一重启就用新 Secret 里的密码去连旧密码的库，认证失败。

**🔍 问题定位**
Go 模板是纯函数式渲染：同一次 `helm upgrade` 过程中模板会被求值多次，每次调用 `randAlphaNum` 结果都不同（官方文档也指出 subchart 场景下同一 password 在父/子 chart 中会不一致）。**随机生成器放进模板 = 每次渲染都变**，Helm 对此没有任何缓存。

**💡 解决方案**
用 `lookup` 函数先查集群里是否已存在该 Secret，存在就复用旧值，不存在才生成新值（这也是 bitnami 等成熟 chart 的标准写法）：

```yaml
{{- $existing := lookup "v1" "Secret" .Release.Namespace "my-secret" }}
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
  annotations:
    "helm.sh/resource-policy": "keep"   # 卸载 release 也不删这个 Secret
type: Opaque
data:
  {{- if $existing }}
  password: {{ index $existing.data "password" }}   {{/* 复用旧密码 */}}
  {{- else }}
  password: {{ randAlphaNum 24 | b64enc }}          {{/* 仅首次生成 */}}
  {{- end }}
```

```
helm upgrade 渲染 Secret 模板
        │
        ▼
lookup 查集群里有没有 my-secret？
   │是                    │否
   ▼                     ▼
复用 .data.password   randAlphaNum 生成新值
（密码稳定 ✓）         （仅首次安装发生 ✓）
```

**🧠 记忆锚点**
下次遇到"随机密码/证书每次 upgrade 都变"就想到 `lookup + if` 的"先查后生成"模式。

**⚠️ 踩坑提醒**
- `helm template` 和 `--dry-run=client` 下 `lookup` 拿不到集群数据，会走"不存在"分支渲染出随机值——验证请用 `--dry-run=server`（见窍门 485）；
- 想主动轮换密码：`kubectl delete secret my-secret` 后再 upgrade，即可重新生成；
- 加 `helm.sh/resource-policy: keep` 注解防止误卸载把密码一起带走。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 480：Helm 4 的 `--wait` 语义变了 — 不加 `--wait` 时 `STATUS: deployed` 但 Pod 是 0/1

**📍 场景还原**
Helm 3 → Helm 4 迁移后，一位开发者的 CI 日志显示 `STATUS: deployed`，Pipeline 绿灯通过，结果线上服务却 502——用 `kubectl get pods` 一看，Deployment 还是 `0/1`，Pod 根本没就绪。更隐蔽的是：他只是升级了 Helm 客户端，chart 和参数一行没改。

**🔍 问题定位**
Helm 4 把 `--wait` 从布尔开关升级成了**策略选择**（Helm 4.3.1 官方文档）：

| 你写的命令 | Helm 4 实际策略 | 行为 |
|---|---|---|
| 不加 `--wait` | `hookOnly` | **只等 hook（如 pre-install Job）完成，不等常规资源就绪** |
| `--wait`（不带值） | `watcher` | 用 kstatus 事件驱动地等所有资源 Ready |
| `--wait=legacy` | `legacy` | Helm 3 式的周期轮询 |

而 Helm 3 里不加 `--wait` 也是提交完就返回——只是大家习惯了在 CI 里显式写 `--wait`，升级到 Helm 4 后**含义没变的命令行为没变，含义变了的（比如依赖默认行为、或被 CI 框架剔除的 flag）就会踩坑**。另外 `--rollback-on-failure` 会强制把等待切到 `watcher` 策略，等待时长可能随之改变。

**💡 解决方案**
CI/生产部署命令显式写出策略，别依赖默认值：

```bash
helm upgrade --install myapp ./chart \
  --wait=watcher \          # 显式声明，等真就绪
  --wait-for-jobs \         # Job 要等到 Completed 而不只是创建
  --timeout 5m
```

```
┌────────────┬──────────────────────────────────────┐
│ 策略       │ 等什么                               │
├────────────┼──────────────────────────────────────┤
│ hookOnly   │ 只有 hook Pod/Job                    │
│ watcher    │ 全部资源（kstatus 事件驱动）          │
│ legacy     │ Helm 3 式轮询（老脚本兼容）           │
└────────────┴──────────────────────────────────────┘
```

**🧠 记忆锚点**
下次升级 Helm 4 后看到"部署成功但服务不通"就想到：默认 `hookOnly`，补 `--wait=watcher`。

**⚠️ 踩坑提醒**
- Helm 4.0~4.3.0 的 `hookOnly` 策略连 `crds/` 目录的 CRD 都不等，导致装 operator 时偶发 `no matches for kind` 报错，4.3.1 才修复；
- `--wait=true/false` 的布尔写法已 deprecated，会打警告。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 481：`--reuse-values` 和 `--reset-values` 的默认行为陷阱 — 一个 `--set` 就把历史值全洗掉

**📍 场景还原**
shipmight 团队在博客（helm-playground.com 收录）里讲过一个反直觉案例：开发者第一次安装时 `--set replicas=5`，几天后想再 `--set image.tag=v2` 更新镜像。他以为两个值会合并，结果部署出来 `replicas` 变回了 chart 默认值 1，扩容被悄悄打回原形。

**🔍 问题定位**
Helm 升级时对 values 的合并规则是**隐式二选一**，不写 flag 时取决于你有没有传新值：

| 升级命令形态 | 隐式策略 | 结果 |
|---|---|---|
| 不带任何 `--set`/`-f` | reuse values | 沿用上次的 values |
| 带了 `--set`/`-f` | **reset values** | 上次的 values **全部丢弃**，以 chart 默认值 + 本次参数为准 |

也就是说默认规则是"要么全用旧的，要么全用新的"，不存在直觉中的合并。显式 `--reuse-values` 会把上次 values 作为基底再叠新参数——但它只复用**上次 release 实际存的值**，chart 新版本里新增的默认值拿不到（GitHub helm/chart-testing #525：升级新增 subchart 时因 reuse-values 新默认值被忽略而失败）。

**💡 解决方案**
生产升级的标准姿势是"导出 + 显式传入"，让 values 来源可审计：

```bash
# 1. 把当前生效的 values 导出成文件
helm get values myapp -n prod > current-values.yaml

# 2. 基于文件升级（天然合并，且进 Git 可追溯）
helm upgrade myapp ./chart -n prod \
  -f current-values.yaml \
  --set image.tag=v2
```

```
┌───────────────────────┬──────────────────────────────┐
│ 写法                  │ 历史值保不保留                │
├───────────────────────┼──────────────────────────────┤
│ upgrade --set a=b     │ ✗ 全部丢失（隐式 reset）      │
│ upgrade（无参数）      │ ✓ 全保留                     │
│ --reuse-values --set  │ ✓ 保留旧值+叠新值             │
│ -f 导出的values.yaml  │ ✓ 保留+新默认值也生效（推荐） │
└───────────────────────┴──────────────────────────────┘
```

**🧠 记忆锚点**
下次做 `helm upgrade` 就想到：values 管理"导出→文件→传入"，绝不裸奔 `--set`。

**⚠️ 踩坑提醒**
- `--reset-then-reuse-values`（Helm 3.14+）是折中方案：先重置到 chart 默认值再叠上次 release 的用户值，适合 chart 结构大改后的升级；
- 团队协作务必把 values 文件放 Git，靠"人记得上次 set 过什么"迟早出事故。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 482：整型 values 被模板裸输出 — `cannot convert int64 to string` 与 `port: "80"` 类型陷阱

**📍 场景还原**
Stack Overflow 高票问答（#68013476）：开发者在 values.yaml 写了 `spring_datasource_hikari_maximum_pool_size: "10"`（带引号，实为字符串），在 Deployment 模板里直接塞进环境变量：

```yaml
- name: SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE
  value: {{ .Values.spring_datasource_hikari_maximum_pool_size }}
```

部署报错：

```
cannot convert int64 to string
```

反过来另一个项目更冤：values 里 `replicas: 3`（整型），模板作者好心加了个 `| quote`，K8s 校验时又因期望整数被拒——同一类错，两个方向。

**🔍 问题定位**
根因是 **K8s API 对每个字段的类型有硬性要求**：`env[].value` 必须是字符串，`replicas`、`containerPort` 必须是整数。而 Helm 模板输出的是文本，YAML 解析后类型取决于"引号"这个唯一线索——不包引号的 `3` 解析成 int，`"3"` 解析成 string。values 里加了引号的 `"10"` 是字符串，裸输出到 `value:` 字段时没再包引号，最终 YAML 里成了不带引号的 `10` 被解析成 int64，K8s 拒收。

**💡 解决方案**
按目标字段的类型选择策略，官方文档（YAML Techniques）给出的原则：**字符串字段必须 quote，整数字段必须裸放**：

```yaml
# ✗ 错误：字符串字段不包引号（类型可能漂移 + YAML 注入风险）
value: {{ .Values.poolSize }}

# ✓ 正确：字符串字段 quote
value: {{ .Values.poolSize | quote }}

# ✗ 错误：整数字段被引号污染
replicas: {{ .Values.replicas | quote }}

# ✓ 正确：整数字段裸输出
replicas: {{ .Values.replicas }}
```

```
values: 10         values: "10"
   │                  │
裸输出 → int        裸输出 → int  ← 意外！引号只在 values 层生效
   │                  │
| quote → "10"     | quote → "10"
   │                  │
K8s 期望 string ✓   K8s 期望 int ✗ 报 cannot convert
```

**🧠 记忆锚点**
下次遇到 helm 渲染的类型报错就想到：**目标字段定类型——string 用 `| quote`，int 裸放，引号别在 values 层"帮忙"**。

**⚠️ 踩坑提醒**
- `--set` 命令行传参会把纯数字解析成 float64（helm/helm #1707），`--set tag=20161216` 可能渲染成科学计数法，数字型 tag/版本号用 `--set-string`；
- 环境变量恒为字符串，所以 env 类模板一律 `| quote` 最安全。

**难度标签**：⭐⭐ 入门偏进阶

---


---

## 窍门 483：生产升级不加 `--atomic` = 失败了留一半 — 自动回滚是最后一道保险

**📍 场景还原**
GitHub helm/helm issue #12796 记录了一个真实故障链：开发者执行 `helm upgrade --atomic --timeout 90s`，新版本 Pod 一直 `0 out of 1 expected pods are ready`，90 秒后 Helm 触发自动回滚，回滚过程又因为 API Server 限流撞上 `context deadline exceeded`，最终报：

```
UPGRADE FAILED: release myReleaseName failed, and has been rolled back due to atomic being set:
client rate limiter Wait returned an error: context deadline exceeded
```

与此同时 Qovery 的排障文档指出最常见的另一形态：`helm upgrade --wait` 超时报 `context deadline exceeded`，timeout 只是**症状**，根因是新版本 Pod 没起来。

**🔍 问题定位**
没有 `--atomic` 时，升级失败 = 集群里留下"半新半旧"的混合状态：Deployment 已被 patch 成新版本但 Pod 起不来，Service/ConfigMap 可能还是旧的，release 状态卡在 failed。`--atomic` 的作用是：失败时**自动回滚到上一个成功 revision**，把集群拉回已知的好状态。

**💡 解决方案**

```bash
helm upgrade --install myapp ./chart -n prod \
  --atomic \            # 失败自动回滚
  --wait=watcher \      # 必须搭配，否则"成功"来得太早
  --timeout 5m          # 给慢启动应用（如 JVM）足够时间
```

```
不带 --atomic：                  带 --atomic：
upgrade 失败                     upgrade 失败
   ↓                               ↓
集群半新半旧，状态 failed          自动回滚到上一版 ✓
   ↓                               ↓
人工救援（半夜被告警叫醒）          集群始终处于已知好状态
```

**🧠 记忆锚点**
下次写部署命令就想到：`--atomic --wait --timeout` 三件套是生产升级的安全带。

**⚠️ 踩坑提醒**
- `--timeout` 要按应用**真实冷启动时间**（含镜像拉取）设定，JVM 大应用别用默认 5 分钟硬扛；
- `--atomic` 失败会触发回滚，回滚本身也可能超时（见 issue #12796），大集群注意 API Server 限流；
- 超时后别只顾重试升级，先用 `kubectl describe pod` / `logs --previous` 找 Pod 起不来的真因（探针、资源不足、镜像拉取失败）。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 484：CRD 不参与回滚也不该参与 — 把 CRD 从 release 生命周期里摘出来

**📍 场景还原**
火山引擎技术社区记录过一起真实事故：某平台回滚一个 Helm release 时，误把 CRD 也当成了普通资源回滚，导致某个 Postgres operator 的 CRD 定义被改/删除，**整个 Postgres 集群的数据对象定义丢失**，业务差点丢库。

**🔍 问题定位**
Helm 官方 FAQ 明确两个设计边界：
1. `crds/` 目录里的 CRD **只装不卸**——`helm uninstall` 不删 CRD（怕误删全局自定义资源）；
2. `helm rollback` **不会回滚 CRD**——CRD 版本变更影响全集群所有 CR 实例，跟着某个 release 一起回滚是危险操作。

这两条不是 bug，是保护机制。事故的根源是把 CRD 放进了 `templates/` 目录（而非 `crds/`），让它变成了受 release 版本管理的"普通"资源。

**💡 解决方案**
生产实践的两条安全路径：

```bash
# 方式一：CRD 放 crds/ 目录（Helm 只装不卸、不回滚）
mychart/
├── crds/          # ← CRD 放这里，release 管不到
│   └── crd-postgres.yaml
└── templates/

# 方式二（更推荐）：彻底移出 Helm，单独维护
kubectl apply --server-side -f crds/   # 独立管理，评估后再变更
```

```
┌─────────────┬────────────────────────────────────┐
│ 位置        │ helm upgrade/rollback/uninstall     │
├─────────────┼────────────────────────────────────┤
│ crds/       │ 只装不卸、不参与回滚 ✓              │
│ templates/  │ 当普通资源管理，回滚即变更 CRD ✗    │
│ 集群外独立管 │ 完全可控（生产推荐）✓               │
└─────────────┴────────────────────────────────────┘
```

**🧠 记忆锚点**
下次做含 operator 的 chart 就想到：CRD 是全集群全局资产，放 `crds/` 或独立 `kubectl apply`，绝不进 `templates/`。

**⚠️ 踩坑提醒**
- CRD 升级本身就是高危操作（影响所有存量 CR 实例），要独立评审、独立灰度，别搭 release 的顺风车；
- `crds/` 目录里的 CRD 不会走模板渲染（不能用 values 变量），需要参数化的 CRD 才考虑进 `templates/`，但必须自担回滚风险。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 485：`helm template` 里 `lookup` 永远返回空 — 本地渲染和集群渲染结果是两套

**📍 场景还原**
Helm 官方调试文档和社区案例里反复出现同一现象：开发者在模板里写了 `lookup "v1" "Secret" ...` 来复用已有密码（见窍门 479），本地用 `helm template` 验证渲染结果，看到的永远是"生成随机密码"分支；上线后行为却和本地不一致——有时复用旧值有时又生成新的，CI 检查形同虚设。

**🔍 问题定位**
`lookup` 需要真实查询 API Server。`helm template` 和 `--dry-run=client` **根本不连集群**，lookup 直接返回空值，于是所有 `if not $existing` 分支都被走成"不存在"。同理，`helm-unittest` 等单测工具也拿不到集群状态。这导致"本地渲染通过的 chart"在真实集群里的渲染结果可能不同。

**💡 解决方案**
分场景选对验证命令：

```bash
# 1. 纯模板语法检查（不连集群，lookup 恒空）
helm template myapp ./chart -f values.yaml

# 2. 连集群验证（lookup 真实生效 + 检查资源冲突）
helm install myapp ./chart --dry-run=server --debug
helm upgrade myapp ./chart --dry-run=server --debug

# 3. CI 中模拟集群已存在的场景：先真实装一次，再跑 server dry-run
```

```
┌────────────────────┬──────────────┬──────────────┐
│ 命令               │ 连集群？      │ lookup 结果  │
├────────────────────┼──────────────┼──────────────┤
│ helm template      │ ✗            │ 恒为空       │
│ --dry-run=client   │ ✗            │ 恒为空       │
│ --dry-run=server   │ ✓            │ 真实查询 ✓   │
└────────────────────┴──────────────┴──────────────┘
```

**🧠 记忆锚点**
下次用 lookup 类模板就想到：本地 `helm template` 只验语法，含 lookup 的行为必须 `--dry-run=server` 连集群验。

**⚠️ 踩坑提醒**
- `helm lint` 也测不到 lookup 分支，别指望它兜底；
- CI 里做 chart 回归测试时，要么 mock lookup（helm-unittest 有对应能力），要么在真实测试集群跑 `--dry-run=server`。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 486：`nindent` 自带换行、`indent` 不带 — 缩进函数用错直接 YAML parse error

**📍 场景还原**
掘金上《Helm template 快速入门》（juejin.cn/post/6844904199818313735）和大量 CSDN 踩坑笔记都提到同一类报错：开发者在模板里用 `include + indent` 嵌入多行内容（如 `resources:` 或 `env:` 块），渲染出来的 YAML 却报：

```
error converting YAML to JSON: yaml: line 9: did not find expected key
```

对着渲染结果看半天，发现 `include` 的内容直接贴在了键名同一行后面，缩进全乱了。

**🔍 问题定位**
`indent N` 只是在**每一行前面加 N 个空格**，不在内容前补换行；而 `nindent N` = **先补一个换行，再加缩进**。在 `key: {{ include ... }}` 这种内联写法里，`indent` 输出的第一行会和 `key:` 拼在同一行，YAML 结构直接崩掉。这是 Helm 新手最高频的模板报错之一。

**💡 解决方案**

```yaml
# ✗ 错误：indent 不补换行，第一行贴在 data: 后面
data:
  config: {{ include "myapp.config" . | indent 2 }}

# ✓ 正确：nindent = 换行 + 缩进，一步到位
data:
  config: {{ include "myapp.config" . | nindent 2 }}
```

```
indent 2 渲染：                    nindent 2 渲染：
data:   foo: bar                   data:
  (内容贴在键后面 ✗)                  foo: bar
                                      (内容独立成行，缩进正确 ✓)
```

顺带一提空白控制：`{{-` 删除标签**左侧**的空白（含换行），`-}}` 删除右侧——官方文档的 Flow Control 章节专门演示过，用错方向同样会制造 YAML parse error。

**🧠 记忆锚点**
下次渲染多行块就想到：`nindent` = newline + indent，内联嵌入多行内容永远用 `nindent`。

**⚠️ 踩坑提醒**
- `{{-` 和 `-}}` 的横杠必须紧贴大括号（`{{- ... -}}`），写成 `{{ -` 无效；
- 排查这类报错的万能招：`helm template --debug` 看渲染原文，定位到具体行再看缩进。

**难度标签**：⭐⭐ 入门偏进阶

---


---

## 窍门 487：升级前先 diff — `helm diff` 插件让"这次升级会改什么"一目了然

**📍 场景还原**
GitHub helm/helm issue #3156 是一个经典诉求："有没有办法在真正执行 upgrade 前，先看到这次升级会改动哪些资源？" 提问者的场景是：生产环境手动升级，希望 review 一下变更清单再按回车，而不是升级失败后靠 `helm rollback` 补救。dracoblue.net 的博客也提到，很多人把 `helm template` 的输出和 `kubectl get -o yaml` 手动 diff，费劲且容易错。

**🔍 问题定位**
`helm upgrade --dry-run` 只打印新 manifest，不会和集群里现存版本做结构化对比；裸眼对比几百行 YAML 既慢又容易漏掉"字段被删掉"这种危险变更（删除不会在新增清单里高亮）。缺一层 diff 的典型后果：升级悄悄删掉了某个手动加过的 annotation、或把某个 values 字段重置，出问题才发现。

**💡 解决方案**
社区标准方案是安装 `helm-diff` 插件，CI/CD 里把它当人工/自动评审关卡：

```bash
# 安装插件
helm plugin install https://github.com/databus23/helm-diff

# 升级前预览变更（不落库，只在终端展示 diff）
helm diff upgrade myapp ./chart -f prod-values.yaml

# 也可以配合 --set 展示
helm diff upgrade myapp ./chart --set image.tag=v2

# CI 中：有 diff 才升级 / 无 diff 跳过
helm diff upgrade myapp ./chart --quiet && helm upgrade myapp ./chart
```

```
helm diff upgrade 输出示意：
  Deployment/myapp
    ± image.tag: v1.2.0 → v2.0.0
    - annotation: manually-added-annotation   ← 手动加的东西被删了！
  ConfigMap/myapp-config
    ± replicas 相关字段…
```

**🧠 记忆锚点**
下次手动升级生产就想到：先 `helm diff upgrade` 看清单，再执行真升级。

**⚠️ 踩坑提醒**
- `helm diff` 走的是本地渲染 vs 集群现存的对比，如果模板里用了 `lookup`，注意 diff 插件环境下 lookup 的行为与真实升级一致（连集群时）；
- 把 diff 输出挂到 PR/MR 评论里，是 GitOps 流行之前的"穷人版部署评审"，现在仍是排查 values 回归的利器。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 488：`helm get values` + `helm history` — 排查线上配置漂移的两把钥匙

**📍 场景还原**
一位运维接手了前任留下的集群，release 状态显示 deployed，但服务行为和 chart 仓库里的 values.yaml 对不上：副本数、资源限额全都对不上号。前任是谁、什么时候、用什么参数升的级，无人知晓。

**🔍 问题定位**
Helm 把每次 install/upgrade/rollback 的**完整 values 和 manifest** 都存在 release Secret 里（默认保留 10 个 revision，`--history-max` 可调），所以历史配置是可审计的——只要你知道去哪查。很多人不知道 `helm get values` 能按 revision 取值，误以为"历史配置丢了"。

**💡 解决方案**

```bash
# 1. 看操作历史（谁在哪天干了什么）
helm history myapp -n prod
# REVISION  UPDATED               STATUS      CHART          DESCRIPTION
# 12        2026-11-30 09:12:33   superseded  myapp-0.4.2    Upgrade complete
# 13        2026-12-02 15:40:10   deployed    myapp-0.5.0    Upgrade complete

# 2. 取当前生效的用户 values
helm get values myapp -n prod

# 3. 取历史某次 revision 的 values（对比漂移）
helm get values myapp -n prod --revision 12

# 4. 取全部计算后的 values（含 chart 默认值合并结果）
helm get values myapp -n prod --all

# 5. 取当时的完整 manifest（资源级取证）
helm get manifest myapp -n prod --revision 12
```

```
漂移排查流程：
helm history（锁定变更时间点/revision）
   ↓
helm get values --revision N vs 当前（定位哪个字段被改）
   ↓
helm get manifest --revision N（看当时的完整资源定义）
```

**🧠 记忆锚点**
下次排查"线上配置和仓库对不上"就想到：`helm history` 找 revision，`helm get values --revision` 对漂移。

**⚠️ 踩坑提醒**
- `--history-max` 默认 10，频繁升级的 release 老 revision 会被挤掉，重要环境调大（如 20~50）；
- release Secret 里含完整渲染结果（可能含敏感信息），集群 RBAC 要限制读 Secret 的权限。

**难度标签**：⭐⭐⭐ 提升

---

### 💡 学习建议

本期进入了 **Helm与K8s应用打包** 板块（K8s 系列的收尾板块）。建议下一步：

1. **上手路径**：把自己的一个 K8s YAML 手工部署改造成一个最小 chart（templates/ + values.yaml + Chart.yaml），用 `helm template` → `helm install --dry-run=server` → 真实安装的顺序走一遍，体会"渲染→校验→落库"三阶段。
2. **刻意练习**：故意复现本期 3 个高发故障——① 升级失败后看 `helm history` 的 pending 状态并 rollback；② 用 `lookup` 写一个"密码只生成一次"的 Secret；③ 用 `helm diff upgrade` 预览一次镜像升级的变更。
3. **概念串联**：Helm 的 release/revision 机制与之前学过的金丝雀发布（`--atomic` 自动回滚 = 秒级刹车）、蓝绿部署的回滚前提是相通的——部署工具的"可回滚性"设计思想一致。
4. **下一期**：本板块将覆盖 chart 依赖管理（Chart.yaml dependencies/subchart）、`helm lint`/ct（chart-testing）质量门禁、OCI registry 分发 chart 等内容。

---
*来源索引：Helm 官方文档 helm.sh（upgrade/wait/debugging/YAML techniques）；Stack Overflow #65006907、#67617808、#68013476；GitHub helm/helm #12796、#3156、helm/chart-testing #525；shipmight/helm-playground（reset/reuse-values 图解）；hidekazu-konishi.com 与 stephane-robert.info（Helm 4 wait 策略）；掘金 juejin.cn/post/6844904199818313735（nindent）；火山引擎社区（CRD 回滚事故）；kristhecodingunicorn.com、qovery.com 排障文档。*


---

## 窍门 488：Chart.lock 不提交进 Git——CI 构建的依赖版本和本地不一样

**📍 场景还原**
开发者在公司做微服务平台，主 chart 依赖 Bitnami 的 postgresql 和 redis，`Chart.yaml` 里写的是范围版本 `"12.x.x"`。本地跑 `helm dependency update` 后 install 一切正常，推到 CI 之后构建出的包却连不上数据库——同一个 chart，本地和 CI 装出来的子 chart 版本竟然不一样。

**🔍 问题定位**
对比两边的 `charts/` 目录：本地是 postgresql 12.5.6，CI 打包出来是 12.8.2。根因：`helm dependency update` 会**重新去仓库解析** semver 范围内的最新版本——你本地跑的时候解析到 12.5.6，CI 晚了三周跑就解析到 12.8.2。`update` 是"查询最新并顺手锁版本"，不是"按锁构建"。真正按 `Chart.lock` 精确重建的命令是 `helm dependency build`，而很多人根本没把 `Chart.lock` 提交进仓库（.gitignore 里甚至把它当生成物排除了）。

**💡 解决方案**
```
┌─────────────────────────────────────────────────────────────┐
│ helm dependency update（开发期）                              │
│   Chart.yaml 范围版本 → 重新解析最新 → 更新 charts/ + 重写 lock │
│   ⚠️ 每次执行结果可能不同（依赖仓库变化）                        │
├─────────────────────────────────────────────────────────────┤
│ helm dependency build（CI / 协作）                            │
│   严格按 Chart.lock 的固定版本+digest 重建 charts/             │
│   ✓ 任何机器、任何时间构建结果完全一致                          │
└─────────────────────────────────────────────────────────────┘
```

```bash
# .gitignore 正确姿势：charts/ 可忽略（可重建），Chart.lock 必须提交
charts/
!Chart.lock        # 不要排除 lock 文件

# CI 流水线里用 build 不用 update
helm dependency build ./mychart
helm package ./mychart
```

| 命令 | 本质 | 类比 |
|---|---|---|
| `dependency update` | 重新解析 + 顺手生成 lock | `pip install` 不带锁文件 |
| `dependency build` | 按 lock 精确还原 | `pip install -r requirements.lock` |

**🧠 记忆锚点**
下次遇到"本地好好的 CI 打出来版本变了"就想到——**Chart.lock 没提交，或者 CI 用了 update 而不是 build**。

**⚠️ 踩坑提醒**
- `Chart.lock` 带有每个依赖的 sha256 digest，提交它还能防依赖仓库被投毒后版本内容悄悄变化
- 团队约定：升级依赖 = 改 `Chart.yaml` 范围 + 手动跑一次 `update` 让 lock 前进，PR 里能看到 lock 的 diff

**难度标签**：⭐⭐⭐ 提升
**来源**：https://kubernetes.recipes/recipes/helm/helm-chart-dependencies-guide/ （Best Practices：CI 用 build 不用 update）；https://helm.sh/docs/helm/helm_dependency_update/

---


---

## 窍门 489：found in Chart.yaml, but missing in charts/ directory——clone 仓库后直接 install 必报错

**📍 场景还原**
新同事 clone 了团队的 chart 仓库，直接 `helm install myapp ./mychart`，结果报错：
```
Error: no repository definition for ... / found in Chart.yaml,
but missing in charts/ directory: postgresql, redis
```
他一脸懵：`Chart.yaml` 里依赖写得明明白白，为什么说 missing？

**🔍 问题定位**
`Chart.yaml` 的 `dependencies:` 只是**声明**（一张购物清单），子 chart 的真实包（`.tgz` 或解压目录）必须物理存在于 `charts/` 目录里。团队约定 `charts/` 目录不进 Git（避免仓库里塞几十 MB 的第三方包），所以 clone 下来天然是空的——必须先执行依赖下载。Stack Overflow 上另一个经典变体：自己写的 subchart 随手放在 chart 根目录下的普通文件夹里，Helm 找不到——subchart 必须放在**名为 `charts/` 的固定目录**下，放别的目录名字 Helm 一概不认。

**💡 解决方案**
```
mychart/
├── Chart.yaml          ← 声明依赖（购物清单）
├── Chart.lock          ← 锁定版本
├── charts/             ← 子 chart 实体必须在这里！（clone 后为空是正常的）
│   ├── postgresql-12.5.6.tgz
│   └── redis-17.11.3.tgz
├── templates/
└── values.yaml
```

```bash
# ✗ 错误：clone 后直接 install
helm install myapp ./mychart            # 报 missing in charts/

# ✓ 正确：先补依赖
helm dependency update ./mychart        # 或 CI 中用 build
helm install myapp ./mychart

# 自己写的 subchart 目录名
mychart/
├── charts/
│   └── mysubchart/      # ✓ 必须叫 charts/
└── subchart/            # ✗ 放这里 Helm 当它不存在
```

**🧠 记忆锚点**
下次看到 `missing in charts/ directory` 就想到——**声明 ≠ 下载，先跑 helm dependency update/build**；自研 subchart 只认 `charts/` 目录。

**⚠️ 踩坑提醒**
- `helm package` 打包前同样需要依赖就位，CI 里顺序：`dep build → lint → package`
- 在 chart 根目录下随手建的 `subcharts/`、`deps/` 文件夹 Helm 都不会扫描，别自创目录名

**难度标签**：⭐⭐⭐ 提升
**来源**：https://stackoverflow.com/questions/71080170/helm-dependency-is-false-but-subchart-is-deployed-anyway ；https://kubernetes.recipes/recipes/helm/helm-chart-dependencies-guide/

---


---

## 窍门 490：子 chart 的 values 写了却不生效——key 必须精确匹配依赖的 name/alias

**📍 场景还原**
开发者用 Bitnami 的 postgresql 子 chart 搭应用，想改密码和存储大小，在**父 chart 的 values.yaml** 里这样写：
```yaml
postgres:
  auth:
    postgresPassword: "secret"
    primary:
      persistence:
        size: 20Gi
```
装完一看：密码还是默认的，存储还是 8Gi。改了半天像是对空气输出。

**🔍 问题定位**
`helm get values` 发现用户 values 确实提交进去了。问题出在顶层 key：子 chart 的 values 隔离在**以依赖名（或 alias）命名的命名空间**下，父 chart 里必须写 `postgresql:` 而不是 `postgres:`。Helm 合并 values 的规则是按 key 名精确匹配——`postgres` 这个 key Helm 会当成父 chart 自己的配置，子 chart 根本看不见。这是子 chart 使用的头号高频错误，没有之一。

**💡 解决方案**
```yaml
# ✗ 错误：key 名随手写
postgres:
  auth:
    postgresPassword: "secret"

# ✓ 正确：key 必须等于 Chart.yaml 里的 name（或 alias）
postgresql:
  auth:
    postgresPassword: "secret"
  primary:
    persistence:
      size: 20Gi
```

排查三板斧：
```bash
helm template myapp ./mychart --debug | grep -A5 postgresPassword
# --debug 会打印 values 合并过程，一眼看出子 chart 收到了什么

helm show values repo/postgresql > subchart-defaults.yaml
# 先看子 chart 自己的 values 结构，照着它的层级写
```

```
父 values.yaml                     子 chart 内部视角
┌──────────────────┐              ┌──────────────────────┐
│ postgresql:      │  ──按name──▶ │ .Values.auth.xxx     │
│   auth: ...      │   匹配注入    │ （顶层 postgresql:   │
└──────────────────┘              │  被剥掉）             │
                                  └──────────────────────┘
```

**🧠 记忆锚点**
下次遇到"子 chart 配置死活不生效"就想到——**顶层 key 逐字符比对依赖的 name/alias，再用 helm template --debug 验证**。

**⚠️ 踩坑提醒**
- 给依赖起了 `alias: redis-cache` 之后，values 也必须写 `redis-cache:` 而不是 `redis:`——alias 一旦设置，原名失效
- `helm show values` 拿子 chart 默认值对照，是写父 values 最不容易出错的方式

**难度标签**：⭐⭐⭐ 提升
**来源**：https://kubernetes.recipes/recipes/helm/helm-chart-dependencies-guide/ （Common Issues：Subchart values not applying）；https://helm.sh/docs/chart_template_guide/subcharts_and_globals/

---


---

## 窍门 491：condition 写了 false 子 chart 还是装上了——布尔值与 tags/conditions 的生效规则

**📍 场景还原**
开发者的 chart 依赖 mysql（测试环境不用），在 `Chart.yaml` 里配了 `condition: mysql.enabled`，然后在 values.yaml 写：
```yaml
mysql:
  enabled: "false"
```
升级后发现 mysql 的 Pod 照样被创建出来。明明写了 false，为什么还部署？

**🔍 问题定位**
两个坑叠在一起：
1. **`"false"` 是字符串不是布尔**。YAML 里带引号的 `"false"` 对 Helm 的条件判断是 truthy（非空字符串），只有不带引号的 `false` 才是布尔假。Helm 不会报错，只是默默当 true 处理。
2. **condition 默认为 true**。官方最佳实践明确：optional 依赖必须显式加 condition/tags，没写条件的依赖永远安装。

**💡 解决方案**
```yaml
# Chart.yaml
dependencies:
  - name: mysql
    version: "9.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: mysql.enabled        # 可选依赖必须显式声明条件

  - name: backend-api
    repository: "file://../backend-api"
    version: "1.0.0"
    tags: [backend]                 # 一组依赖用 tags 批量开关

  - name: worker
    repository: "file://../worker"
    version: "1.0.0"
    tags: [backend]
```

```yaml
# values.yaml —— 不带引号的布尔！
mysql:
  enabled: false          # ✓ 布尔
  # enabled: "false"      # ✗ 字符串，被当 true
```

```bash
# 命令行整组开关
helm install myapp . --set tags.backend=false
helm upgrade myapp . --set mysql.enabled=true
```

| 写法 | Helm 判定 |
|---|---|
| `enabled: false` | ✗ 不安装 |
| `enabled: "false"` | ✓ 安装（字符串当 true） |
| `enabled: False`（YAML 1.1残留写法） | 视实现而定，别用 |
| 没配 condition 的依赖 | ✓ 永远安装 |

**🧠 记忆锚点**
下次遇到"写了 false 还装上了"就想到——**去掉引号看它是不是真布尔，再确认 Chart.yaml 里配了 condition 而不只是写了依赖**。

**⚠️ 踩坑提醒**
- `--set mysql.enabled=false` 传的是真布尔，安全；但从 `--values` 文件来的值要注意 YAML 解析行为
- condition 和 tags 同时存在时 condition 优先级更高；tags 默认全 true

**难度标签**：⭐⭐⭐ 提升
**来源**：https://helm.sh/ja/docs/chart_best_practices/dependencies/ ；https://stackoverflow.com/questions/50753548/kubernetes-helm-chart-requirements-yaml-file-dependencies-false-condition ；https://kubernetes.recipes/recipes/helm/helm-chart-dependencies-guide/

---


---

## 窍门 492：同一个 redis 想装两份——alias 一图多实例，values 按别名分家

**📍 场景还原**
业务要给"缓存"和"会话存储"分别用一个 Redis，且要求不同的持久化大小（缓存可以丢、会话不能丢）。团队最初的做法是把同一 chart 复制两份改名——之后每升级一次 Bitnami redis 都要同步改两个副本，痛苦不堪。

**🔍 问题定位**
Helm 原生支持同一依赖装多实例：`alias` 字段。复制 chart 是反模式——两份代码漂移、版本不一致、values 也得维护两套结构。用 alias 后，一个依赖声明生成两个独立实例，values 按别名命名空间隔离，升级只改一处版本号。

**💡 解决方案**
```yaml
# Chart.yaml
dependencies:
  - name: redis
    version: "17.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    alias: redis-cache        # 实例 1
  - name: redis
    version: "17.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    alias: redis-session      # 实例 2
```

```yaml
# values.yaml —— 各实例独立配置，互不影响
redis-cache:
  master:
    persistence: { size: 2Gi }     # 缓存可丢，小盘
    resources: { requests: { memory: 256Mi } }

redis-session:
  master:
    persistence: { size: 8Gi }     # 会话不能丢，大盘+持久化策略从严
```

```
一个依赖声明（redis 17.x）
      │ alias
  ┌───┴───┐
  ▼       ▼
redis-cache  redis-session     ← 两个独立 release 资源树
  2Gi         8Gi
```

**🧠 记忆锚点**
下次要"一图多实例"就想到——**alias + 按别名写 values，绝不复制 chart 目录**。

**⚠️ 踩坑提醒**
- 起了 alias 后 values 顶层 key 必须用别名（见窍门 490）
- 两个实例的资源名都带 release 名 + 别名前缀，不会冲突；但 Secret/ConfigMap 同名模板要留意

**难度标签**：⭐⭐⭐ 提升
**来源**：https://helm.sh/docs/topics/charts/#alias-field-in-dependencies ；https://kubernetes.recipes/recipes/helm/helm-chart-dependencies-guide/

---


---

## 窍门 493：父 chart 禁不掉子 chart 的 hook——hook 声明即全局生效

**📍 场景还原**
团队主 chart 依赖一个公司内部子 chart，子 chart 里声明了 pre-upgrade hook（升级前做数据备份 Job）。某天一个场景不需要这个备份（数据层已外置），开发者试图在父 chart 的 values 里"关掉"子 chart 的 hook——翻了半天文档发现根本没有这个开关，升级时备份 Job 照跑不误，还在无权限的环境里报错。

**🔍 问题定位**
Helm 官方文档白纸黑字：**当子 chart 声明了 hook，它们同样会被评估执行，顶层 chart 没有任何机制禁用子 chart 的 hook**。hook 是模板里的注解，渲染后由 Helm 直接执行，不走 values 条件判断——除非子 chart 作者自己在模板里写了 `{{ if }}` 开关。这属于 Helm 的能力边界，不是配置问题。

**💡 解决方案**
```
hook 执行决策链：
子 chart 模板含 helm.sh/hook 注解
        │
        ▼
渲染 → 注解存在 → 一律执行（父 chart 无法拦截）
        │
        ▼  想控制？只有两条路
   ┌────┴────────────────┐
   ▼                     ▼
路径1：子 chart 侧改造    路径2：父 chart 侧绕开
模板里加 if 开关          不用这个子 chart / 换
(values 可控，推荐)       独立 Job 走 CI 管理
```

```yaml
# 子 chart 模板加开关（治理手段，需要在子 chart 仓库改）
metadata:
  name: backup-job
  annotations:
    "helm.sh/hook": pre-upgrade
    {{- if .Values.backup.enabled }}   # 让 hook 变成可控的
...
{{- end }}
```

**🧠 记忆锚点**
下次想"关掉子 chart 的 hook"就想到——**Helm 不提供这个开关，要么子 chart 自己加 values 开关，要么别用这个子 chart**。

**⚠️ 踩坑提醒**
- 评审引入第三方 chart 时，把"它有没有 hook"列为检查项——hook 会在你的每次 install/upgrade 里自动跑 Job/ConfigMap，属于隐性行为
- hook 资源还不受 release 管理（见窍门 496），第三方 hook 失败会直接卡死你的升级

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：https://helm.sh/docs/topics/charts_hooks/ （"When subcharts declare hooks, those are also evaluated. There is no way for a top-level chart to disable the hooks declared by subcharts."）

---


---

## 窍门 494：pre-install Hook 里跑数据库迁移必挂——数据库还没就绪就执行了

**📍 场景还原**
开发者把数据库也打包进自己的 Helm Chart（内置 PostgreSQL），想在 `helm install` 时自动执行数据库迁移和初始数据插入，于是写了个 pre-install hook Job 跑 `migrate up`。结果 install 一直失败——迁移脚本连不上数据库：**pre-install 执行时，数据库的 Pod 还没被创建**。

**🔍 问题定位**
Helm 生命周期顺序决定了这不是玄学：pre-install hook 在"渲染之后、任何资源创建之前"执行——此刻数据库 Deployment 还不存在。Stack Exchange 上 hari 的提问（火山引擎文章整理）就是这个场景，社区给出的结论：内置数据库场景下，迁移要么改用 post 阶段+就绪等待，要么挪进应用 initContainer。

**💡 解决方案**
```
helm install 生命周期（内置 DB 场景）：
pre-install hook   ← ✗ DB Pod 还不存在，必挂
       ↓
创建所有资源（DB Deployment 在这里才被创建）
       ↓
post-install hook  ← ✓ DB 已创建，但要自己等就绪
```

方案一：post-install + 就绪等待 + 幂等（迁移）：
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate
  annotations:
    "helm.sh/hook": post-install,post-upgrade
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
    "helm.sh/hook-weight": "5"
spec:
  template:
    spec:
      containers:
      - name: migrate
        command:
        - sh
        - -c
        - |
          until pg_isready -h {{ .Values.db.host }} -p {{ .Values.db.port }} -U {{ .Values.db.user }}; do
            echo "Waiting for database..."; sleep 5
          done
          ./migrate up
      restartPolicy: OnFailure
```

方案二（多副本更稳）：应用 initContainer + 数据库 advisory lock，防多实例并发迁移：
```yaml
initContainers:
- name: migrate
  command:
  - sh
  - -c
  - |
    until pg_isready ...; do sleep 5; done
    psql ... -c "SELECT pg_advisory_lock(12345)"
    ./migrate up
    psql ... -c "SELECT pg_advisory_unlock(12345)"
```

初始数据（管理员账号）同理：post-install + 幂等检查（`SELECT 1 FROM users WHERE username='admin'` 存在即跳过）。

**🧠 记忆锚点**
下次在 Chart 里编排"迁移/初始化"就想到——**pre-install 时 DB 不存在；改 post 阶段+pg_isready 等待，或 initContainer+advisory lock**。

**⚠️ 踩坑提醒**
- post-install 需要就绪等待逻辑兜底：资源"被创建"≠"能提供服务"
- 迁移脚本必须幂等——`helm upgrade` 每次都会重跑 post-upgrade hook
- 若不想依赖 Hook，initContainer + 数据库锁是多副本下唯一防并发迁移的路

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：https://www.volcengine.com/article/1075497 （内容源自 Stack Exchange，提问作者 hari）；https://helm.sh/docs/topics/charts_hooks/#hooks-and-the-release-lifecycle

---


---

## 窍门 495：升级报错 Job is already exists——hook-delete-policy 没配 + hook-weight 是字符串

**📍 场景还原**
开发者的 pre-upgrade 备份 Job 第一次升级跑得好好的，第二次 `helm upgrade` 直接报错：
```
Error: jobs.batch "db-backup" already exists
```
另外他还发现：两个 hook Job（先建 ConfigMap 再跑备份）执行顺序每次都不一样，时而成功时而找不到 ConfigMap。

**🔍 问题定位**
两个独立原因：
1. **hook 资源不受 release 管理**（见窍门 496），第一次升级创建的 Job 不会被 Helm 删除；第二次升级渲染出同名 Job 再创建时撞车。解法是加 `hook-delete-policy: before-hook-creation`——新 hook 启动前先删掉上一次的同名资源（这也是默认行为，但很多人显式配了 `hook-succeeded` 反而把它覆盖没了——策略值是叠加组合，注意写全）。
2. **hook-weight 注解值必须是字符串** `"5"` 不是 `5`，且 Helm 按**权重升序**执行（负数最前），同权重按资源类型、名称排序。没配权重的 hook 顺序不保证，从 Helm 3.2 起同权重才按普通资源顺序装。最佳实践：**显式给每个 hook 配权重，不重要的设 0**。

**💡 解决方案**
```yaml
metadata:
  name: db-backup
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-weight": "1"                                  # 字符串！升序执行
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

```
hook 执行顺序（同一次生命周期内）：
weight -2 → weight 0 → weight 1 → weight 5   （升序，字符串值）
   │           │          │          │
 ConfigMap   默认 hook   备份Job    迁移Job
```

| delete-policy | 行为 |
|---|---|
| `before-hook-creation` | 新 hook 启动前删同名旧资源（默认）→ 解决 already exists |
| `hook-succeeded` | 成功后删除（日志都没了，排查完再看不到了） |
| `hook-failed` | 失败才删 |
| 组合写 `before-hook-creation,hook-succeeded` | 两条都生效，生产推荐 |

**🧠 记忆锚点**
下次遇到 `Job already exists` 或 hook 顺序随机就想到——**before-hook-creation 策略 + hook-weight 字符串显式配权重（不重要的配 0）**。

**⚠️ 踩坑提醒**
- 只配 `hook-succeeded` 时注意它不排斥默认值——但为了明确，生产模板统一写全两个策略
- hook Job 加 `restartPolicy: OnFailure` + Job 层 `backoffLimit`，避免瞬时失败拖死整个升级

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：https://helm.sh/docs/topics/charts_hooks/#hook-deletion-policies ；https://www.cnblogs.com/snidget/p/23267732 ；https://blog.csdn.net/weixin_26775679/article/details/167892952

---


---

## 窍门 496：helm uninstall 之后 hook 的 Job 还躺在集群里——hook 资源不受 release 管理

**📍 场景还原**
团队下线一个测试环境的 release，`helm uninstall` 顺利执行完。一周后运维巡检发现集群里躺着十几个孤儿 Job（备份/迁移/测试）和几个 ConfigMap，`helm list` 里对应的 release 早就没了。有人手动 `kubectl delete` 清理，但每次删 release 都要人来一遍，总有漏网的占着命名空间。

**🔍 问题定位**
官方文档明确：**hook 创建的资源不被 release 跟踪和管理**。Helm 确认 hook 到达 Ready 状态后就撒手不管——`helm uninstall` 不会删它们（uninstall 连 hook 都不会执行清理，pre-delete/post-delete 才是卸载期 hook）。想清理只有三条路：hook 自身的 delete-policy、K8s Job 的 TTL 机制、或给必须永久保留的资源打 `helm.sh/resource-policy: keep`。

**💡 解决方案**
```yaml
# 路线1：hook 删除策略（成功后自动删，配合 before-hook-creation）
annotations:
  "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded

# 路线2：K8s 原生 TTL —— Job 完成后 10 分钟自动回收（K8s 1.23+ stable）
spec:
  ttlSecondsAfterFinished: 600

# 路线3：必须永久保留的资源显式声明
annotations:
  "helm.sh/resource-policy": keep    # uninstall 也不会删它
```

```
资源归属关系：
普通模板资源 ──▶ release 跟踪 ──▶ uninstall 自动删除
hook 资源   ──▶ 无人跟踪 ──▶ uninstall 不管！
                自救：delete-policy / TTL / resource-policy:keep
```

**🧠 记忆锚点**
下次发现 uninstall 后集群还有孤儿 Job 就想到——**hook 资源不被 release 管理，模板里统一配 before-hook-creation,hook-succeeded 或 TTL**。

**⚠️ 踩坑提醒**
- `resource-policy: keep` 的资源 uninstall 后变成孤儿，重新 install 同名资源可能冲突——keep 是给"绝不能丢"的资源（如外挂 PV）用的，别滥用
- 定期巡检 `kubectl get jobs -A` 清孤儿，或者 CI 规范里强制 hook Job 带 TTL

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：https://helm.sh/docs/topics/charts_hooks/#hook-resources-are-not-managed-with-corresponding-releases

---


---

## 窍门 497：Chart 分发从 ChartMuseum 迁到 OCI Registry——helm push / oci:// 与私有 HTTP 仓库的 plain-http

**📍 场景还原**
团队要把私有 chart 从老的 ChartMuseum 迁到公司统一镜像仓库（Harbor），用 OCI 方式分发。第一个坑：内网 Harbor 是 HTTP（没配 TLS），`helm push` 报：
```
Error: failed to do request: ... server gave HTTP response to HTTPS client
```
查了 GitHub issue（#11982）发现早期 Helm 的 OCI 客户端对 `--plain-http` 支持不全；第二个坑：同事不知道 chart 也能当 OCI artifact 存，还在问"我们 chart 仓库地址是什么"——其实就复用镜像仓库。

**🔍 问题定位**
Helm 3.8+ 起 OCI 支持正式 GA，chart 可以像镜像一样 push/pull。与镜像一致的心理模型：`oci://registry/repo` 就是地址，版本就是 chart version。老 ChartMuseum 方式需要维护独立 chart 仓库和 index.yaml，OCI 方式直接复用镜像仓库的认证与权限体系。内网 HTTP 场景需要 `--plain-http`（新版 Helm 已支持）；自签 TLS 用 `--ca-file` 指定 CA 而不是全局跳过校验。

**💡 解决方案**
```bash
# ── 发布侧 ──────────────────────────────────────
helm registry login registry.example.com \
  -u user -p "$REG_PASS"

helm package ./mychart                 # 产出 mychart-1.2.0.tgz
helm push mychart-1.2.0.tgz oci://registry.example.com/charts
# 内网 HTTP 仓库加：--plain-http

# ── 消费侧 ──────────────────────────────────────
# 方式1：直接安装
helm install myapp oci://registry.example.com/charts/mychart \
  --version 1.2.0 --plain-http

# 方式2：作为依赖引用（Chart.yaml）
# dependencies:
#   - name: mychart
#     version: 1.2.0
#     repository: oci://registry.example.com/charts
helm dependency update   # OCI 依赖 pull 前 registry login 必须先做
```

```
分发方式对比：
┌──────────────┬─────────────────┬──────────────────┐
│              │ ChartMuseum     │ OCI Registry      │
├──────────────┼─────────────────┼──────────────────┤
│ 需要独立服务  │ ✓ 要单独部署     │ ✗ 复用镜像仓库     │
│ 认证权限      │ 单独一套         │ 与镜像同套体系     │
│ 版本定位      │ index.yaml      │ tag=chart version │
│ 签名/SBOM    │ 弱              │ cosign 等生态共用  │
└──────────────┴─────────────────┴──────────────────┘
```

**🧠 记忆锚点**
下次做 chart 分发选型就想到——**Helm 3.8+ 直接推 OCI 复用镜像仓库；内网 HTTP 记得 --plain-http，自签 TLS 用 --ca-file**。

**⚠️ 踩坑提醒**
- OCI 仓库不支持 `helm search`，版本发现靠 `helm show chart oci://...` 或 CI 里的版本清单
- 旧 `helm push` 插件（chartmuseum 用）与原生 `helm push` 命令同名不同物，装了插件可能遮蔽原生命令
- CI 中 OCI 登录凭证放 secrets，别把 `--password` 明文写进脚本（用 stdin 或环境变量）

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：https://github.com/helm/helm/issues/11982 ；https://docs.redhat.com/zh-cn/documentation/red_hat_quay/3/html/about_quay_io/using-helm-charts ；https://helm.sh/docs/topics/charts/

---

### 💡 学习建议

本板块（Helm）已累计 20 条，覆盖了日常 90% 的打包场景。下一步三个方向：

1. **模板质量关卡**：把 `helm lint` + 官方 `ct`（chart-testing）工具接进 CI——`ct lint` 校验 Chart schema/values 结构，`ct install` 在真实集群里装一遍验证；配合 `values.schema.json` 把 values 拼写错误挡在合并前（参考 CSDN chart-testing 实战：一个默认值改动导致十几个环境部署失败的事故，lint+CI 后归零）。
2. **global 与 import-values**：多 subchart 场景下跨子 chart 传值只认 `global:` 前缀；`import-values` 能把子 chart 的深层配置提升到父层，减少模板里的长路径引用——这是 Helm values 体系的最后一块拼图。
3. **动手迁移**：如果公司还在用 ChartMuseum 或裸 kubectl apply，按窍门 497 做一次 OCI 迁移练习；再拿自己的 WMS 类应用写一个带 post-install 迁移 hook（窍门 494/495 的组合拳）的完整 chart，一天就能打通全链路。

下期板块切换 → Prometheus与Grafana监控告警实战。


---
