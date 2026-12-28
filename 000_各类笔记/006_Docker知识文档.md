---
title: Docker 知识文档
tags: [Docker, 容器, 运维, 面试]
created: 2026-12-28
---

# Docker 知识文档

> 学习目标：能说清镜像/容器/仓库的关系、能画出分层与 COW 原理、能默写 Dockerfile 全家桶与 CMD/ENTRYPOINT 的区别、能把一个 SpringBoot 项目从打包到 compose 起起来。

---

## 一、Docker 是什么

Docker 是一个**容器化平台**：把应用和它依赖的运行环境（JRE、系统库、配置）打包成一个**镜像**，在任何装了 Docker 的机器上以**容器**形式跑起来，行为一致。

**它解决的核心痛点：环境不一致**

| 旧世界 | 新世界（Docker） |
| --- | --- |
| 开发机 JDK17、服务器 JDK8，上线就报错 | 镜像里写死 JDK17，到哪都一样 |
| "在我机器上是好的" | 镜像即交付物，本地跑通=线上跑通 |
| 装 MySQL 要改配置、清残留 | `docker run mysql` 一条命令，删了无痕 |
| 一台机器只能装一个版本的同一软件 | 容器隔离，10 个版本并存 |

**一句话定位**：Docker 交付的是**运行环境**，不是代码；代码 + 环境 = 镜像。

### 1.1 容器 vs 虚拟机（原理图对比，必考）

```
虚拟机（VM）                         容器（Container）
┌──────────────────────┐            ┌──────────────────────┐
│ App A │ App B │ App C│            │ App A │ App B │ App C│
├───────┴───────┴──────┤            ├───────┴───────┴──────┤
│ Guest OS │ Guest OS  │            │ 依赖库 │ 依赖库 │ 依赖库│
│ (完整内核，GB 级)     │            └───────┬──────────────┘
├──────────────────────┤                    │ 共用
│     Hypervisor       │            ┌───────┴──────────────┐
├──────────────────────┤            │   Docker Engine      │
│      Host OS         │            ├──────────────────────┤
├──────────────────────┤            │      Host OS 内核     │
│      硬件             │            │     （唯一内核）      │
└──────────────────────┘            └──────────────────────┘
   各自独立内核                          共享宿主机内核
   启动 分钟级 / GB 级                   启动 秒级 / MB 级
```

| 对比项 | 虚拟机 | 容器 |
| --- | --- | --- |
| 隔离级别 | 硬件级（Hypervisor 虚拟出整套硬件） | 进程级（namespace 隔离 + cgroup 限额） |
| 内核 | 每个 VM 一套完整内核 | **共享宿主机内核** |
| 启动时间 | 分钟级 | 秒级（本质是启动一个进程） |
| 体积 | GB 级 | MB 级（alpine 基础镜像约 5MB） |
| 密度 | 单机十几台 | 单机几百个 |
| 隔离强度 | 强（内核漏洞不外溢） | 较弱（内核漏洞可逃逸，需配合 seccomp/capabilities） |
| 典型场景 | 跑不同内核的系统、强隔离多租户 | 微服务、CI/CD、快速交付 |

**面试要点**：容器不是"轻量虚拟机"，它是**被隔离和限制的普通进程**。Docker 用 Linux 的两样东西实现：`namespace` 负责"看不见别人"（PID/NET/MNT/UTS/IPC/USER），`cgroups` 负责"用不超量"（CPU/内存/IO）。Windows 上跑 Linux 容器，是靠 WSL2 或 Hyper-V 起一个 Linux 内核。

### 1.2 OCI 标准

OCI（Open Container Initiative）定义了容器生态的开放规范，主要是两份：

| 规范 | 定义了什么 | 落地物 |
| --- | --- | --- |
| OCI Image Spec | 镜像的格式（manifest、config、layer 的 tar+gzip） | `docker save` 出来的 tar 就是这种结构 |
| OCI Runtime Spec | 容器怎么被创建和运行 | runc、crun |

**意义**：镜像格式标准化后，Docker 构建的镜像能被 containerd、Podman、K8s（CRI）直接跑，不再被某一家绑定。这也是"容器 ≠ Docker"的原因——Docker 只是最流行的那套工具链。

---

## 二、三大核心概念与分层存储

### 2.1 镜像 / 容器 / 仓库 关系图

```
    Dockerfile ──build──▶  镜像(Image)  ──push──▶  仓库(Registry)
                            只读模板                    │
                              │                        │ pull
                              │ run                    ▼
                              ▼                    镜像(Image)
                        容器(Container) ◀─────────────┘
                        可读写的运行实例
```

| 概念 | 类比 | 说明 |
| --- | --- | --- |
| 镜像 Image | 类 / 安装光盘 | 只读模板，含文件系统 + 启动命令 + 元数据 |
| 容器 Container | 对象 / 装好的系统 | 镜像的一次运行实例，最上层可写 |
| 仓库 Registry | Maven 中央仓库 / GitHub | 存放镜像的地方，Docker Hub 是默认公共仓库 |

一个镜像可以跑出 N 个容器，容器之间互不影响；容器删了镜像还在，镜像删了容器也起不来。

### 2.2 分层存储 + UnionFS + COW

镜像由**一层层的只读层**叠起来，每层是一次构建动作产生的文件变更集（`RUN`、`COPY`、`ADD` 各生成一层）。

```
        容器层 (Container Layer)   ← 可读写，容器独有，删容器即销毁
        ────────────────────────
        Layer 4: COPY app.jar      ← 只读
        Layer 3: RUN mvn package   ← 只读
        Layer 2: COPY pom.xml      ← 只读
        Layer 1: FROM eclipse-temurin:17-jre  ← 只读（基础镜像）
```

- **UnionFS（联合文件系统）**：overlay2 把多层目录"叠"成一个看起来完整的文件系统，上层同名文件遮住下层。
- **COW（Copy-on-Write 写时复制）**：容器要改某个只读层里的文件，**不会改原文件**，而是把它复制到可写层再改。所以：

| 事实 | 原因 |
| --- | --- |
| 容器删了，镜像不受影响 | 改动都落在可写层，可写层随容器销毁 |
| 改容器里的文件不生效到镜像 | 同上，想改必须重新 build |
| 容器里删大文件，镜像不瘦 | 删除只是在可写层记一条 whiteout，底层数据还在 |
| 同一个镜像跑 100 个容器，磁盘不翻 100 倍 | 只读层共享，每个容器只多一个很薄的可写层 |

**为什么层能复用（这是 Docker 省磁盘和秒级启动的根本）**：

1. 每层有**内容哈希（diffID/chainID）**，内容一样哈希就一样，全局只存一份。
2. 10 个微服务都 `FROM openjdk:17`，那 400MB 基础层只存一次、只拉一次。
3. 构建时命中缓存：`RUN` 的命令字符串 + 输入层哈希没变，就直接复用上次的结果，不重新执行。

**推论（Dockerfile 优化的全部理论基础）**：**变化频率低的放前面，变化频率高的放后面**。把 `COPY . .` 放在 `RUN mvn package` 前面，改一行代码就会让依赖下载那一层缓存全部失效。

---

## 三、安装与镜像加速

### 3.1 Windows

| 方式 | 适用 | 说明 |
| --- | --- | --- |
| Docker Desktop + WSL2 后端 | Win10 2004+ / Win11，绝大多数人 | 需要开启虚拟化（BIOS 里 VT-x/AMD-V）和 WSL2 |
| Docker Desktop + Hyper-V 后端 | 老版本 / 企业环境 | 与部分虚拟机软件冲突 |
| 直接装进 WSL2 里的 Linux 发行版 | 不想装 Desktop | 少一层资源开销，但没图形界面管理 |

安装前检查：`wsl --status`、任务管理器→性能→虚拟化是否"已启用"。装完验证：

```bash
docker version          # 客户端 + 服务端(Server)都要有输出
docker run hello-world  # 能跑通说明 daemon 正常
docker info             # 看 Storage Driver(overlay2)、镜像加速地址
```

### 3.2 Linux（推荐生产用这种方式）

```bash
# 用官方脚本（最快，适合学习环境）
curl -fsSL https://get.docker.com | sh

# 启动并开机自启
sudo systemctl enable --now docker

# 免 sudo（把自己加进 docker 组，需要重新登录）
sudo usermod -aG docker $USER
```

> 注意：把用户加进 `docker` 组等价于给 root 权限（容器能挂载宿主机根目录），生产环境要清楚这个风险。

### 3.3 国内镜像加速

镜像拉不动 / 超时的根因是从 Docker Hub 跨境下载。解法是在 daemon 配置里加 `registry-mirrors`。

**Linux：`/etc/docker/daemon.json`**

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://hub-mirror.c.163.com"
  ],
  "data-root": "/data/docker",
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "3" }
}
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart docker
docker info | grep -A3 "Registry Mirrors"    # 确认生效
```

**Windows：Docker Desktop → Settings → Docker Engine**，把同样的 JSON 粘进去，Apply & Restart。

**要点**

| 要点 | 说明 |
| --- | --- |
| `registry-mirrors` 只对 Docker Hub 生效 | 拉 `registry.cn-hangzhou.aliyuncs.com/...` 这类完整域名地址不走加速器 |
| 镜像站会失效 | 公共免费镜像站状态经常变化，挂了就换一个；最稳的是阿里云控制台"容器镜像服务→镜像加速器"给你的**专属地址**（需登录阿里云账号获取） |
| `data-root` | 改 Docker 数据目录，C 盘爆了就用这招（迁移前先停 docker） |
| `log-opts max-size` | 不限制日志的话，单个容器 json 日志能涨到几十 GB，是磁盘暴涨的头号元凶 |
| 改完必须重启 daemon | `systemctl restart docker` / Desktop 里 Apply & Restart |

---

## 四、镜像命令

```bash
# 拉取 / 查看
docker pull nginx:1.25                 # 不写 tag 默认 :latest（生产禁用 latest）
docker images                          # == docker image ls
docker images -a                       # 含中间层镜像
docker image inspect nginx:1.25        # 详细 JSON：Env/Cmd/Ports/Layers 全在这
docker image inspect --format '{{.Config.Cmd}}' nginx:1.25
docker history nginx:1.25              # 每层怎么来的（排查"镜像为什么这么大"）
docker history --no-trunc nginx:1.25   # 显示完整命令

# 删除
docker rmi nginx:1.25                  # == docker image rm
docker rmi -f nginx:1.25               # 有容器在用也强删（会留下 dangling 容器）
docker image prune                     # 清 <none> 悬空镜像
docker image prune -a                  # 清所有没被容器使用的镜像（危险，慎用）

# 打标签 / 推送
docker tag nginx:1.25 myrepo/nginx:v1  # 本质是给同一个镜像 ID 加个别名，不复制数据
docker push myrepo/nginx:v1

# 构建
docker build -t myapp:1.0 .            # -t 名字:标签，. 是构建上下文
docker build -t myapp:1.0 -f Dockerfile.prod .   # 指定非默认 Dockerfile
docker build --no-cache -t myapp:1.0 .           # 不用缓存，排查"缓存导致的怪问题"
docker build --build-arg VERSION=1.0 -t myapp:1.0 .
```

### 4.1 导入导出：`save/load` vs `export/import`（容易混）

| 命令 | 操作对象 | 产物 | 保留历史/元数据 |
| --- | --- | --- | --- |
| `docker save` | **镜像** | tar（含所有层） | ✅ 保留 CMD/ENV/分层 |
| `docker load` | 镜像 tar | 还原镜像 | ✅ |
| `docker export` | **容器**（当前文件系统快照） | tar（拍平成一层的根文件系统） | ❌ **丢失** 历史、CMD、ENV |
| `docker import` | 根文件系统 tar | 生成一个**单层镜像** | ❌ 需重新用 `-c` 指定 CMD 等 |

```bash
docker save -o app.tar myapp:1.0            # 或 docker save myapp:1.0 | gzip > app.tar.gz
docker load -i app.tar

docker export mycontainer -o rootfs.tar
docker import -c 'CMD ["java","-jar","/app.jar"]' rootfs.tar myapp:snapshot
```

**选择**：离线传镜像用 `save/load`；只要一个干净的最小根文件系统（做基础镜像）用 `export/import`。

---

## 五、容器命令

### 5.1 `docker run` 全套参数

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `-d` | 后台运行（detach），返回容器 ID | `-d` |
| `-it` | 交互 + 分配伪终端（调试必备） | `-it alpine sh` |
| `--name` | 指定容器名（不指定随机生成） | `--name blog-app` |
| `-p` | 端口映射 `宿主:容器` | `-p 8080:80` |
| `-v` | 挂载 `宿主:容器[:ro]` | `-v /data/mysql:/var/lib/mysql` |
| `-e` | 环境变量 | `-e TZ=Asia/Shanghai` |
| `--env-file` | 从文件批量读环境变量 | `--env-file .env` |
| `--restart` | 重启策略 | `--restart unless-stopped` |
| `--network` | 指定网络 | `--network mynet` |
| `--rm` | 容器退出后自动删除 | 一次性任务 |
| `-w` | 工作目录 | `-w /app` |
| `--entrypoint` | 覆盖镜像的 ENTRYPOINT | `--entrypoint sh` |
| `--add-host` | 往 /etc/hosts 加一条 | `--add-host db:192.168.1.5` |
| `-m` / `--cpus` | 内存 / CPU 限额 | `-m 512m --cpus 1.5` |
| `--privileged` | 给容器几乎全部 root 能力 | 慎用，等于取消隔离 |
| `--log-opt` | 日志驱动参数 | `--log-opt max-size=10m` |

**`--restart` 四种策略**

| 值 | 行为 |
| --- | --- |
| `no` | 默认，不重启 |
| `on-failure[:N]` | **非 0 退出码**才重启，可限次数 |
| `always` | 总是重启（包括 `docker restart` 后、宿主重启后） |
| `unless-stopped` | 总是重启，但你手动 `stop` 过的不再拉起 ← **生产最常用** |

**完整示例**

```bash
docker run -d \
  --name blog-app \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e TZ=Asia/Shanghai \
  -v /data/logs:/app/logs \
  --restart unless-stopped \
  --network blog-net \
  myapp:1.0
```

### 5.2 生命周期与查看

```bash
docker ps                  # 运行中
docker ps -a               # 含已退出（排错第一步）
docker ps -q               # 只输出 ID，配合批量操作
docker ps -a --filter "status=exited"

docker start blog-app
docker stop blog-app       # 先 SIGTERM，默认 10s 后 SIGKILL
docker stop -t 30 blog-app # 给 30s 优雅退出
docker restart blog-app
docker kill blog-app       # 直接 SIGKILL，不优雅
docker rm blog-app         # 只能删已停止的
docker rm -f blog-app      # 强制删运行中的
docker rm -f $(docker ps -aq)   # 删全部容器（清场用，确认过再敲）
```

```bash
docker logs blog-app            # 全部 stdout/stderr
docker logs -f --tail 100 blog-app   # 实时跟随最近 100 行（最常用）
docker logs --since 30m blog-app
docker logs -t blog-app         # 带时间戳
```

```bash
docker exec -it blog-app sh         # 进容器（alpine 里没有 bash）
docker exec -it blog-app bash
docker exec blog-app env            # 不进容器执行一条命令
docker cp blog-app:/app/log.txt ./  # 容器 → 宿主
docker cp ./config.yml blog-app:/app/config.yml   # 宿主 → 容器
docker stats                        # 实时 CPU/内存/网络/IO
docker stats --no-stream            # 打一次就退出（脚本里用）
docker inspect blog-app             # 全量 JSON
docker inspect -f '{{.State.Status}}' blog-app
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' blog-app
docker inspect -f '{{json .Mounts}}' blog-app      # 看挂载到底生效没
docker top blog-app                 # 容器内进程
docker port blog-app                # 端口映射结果
docker diff blog-app                # 可写层被改了哪些文件（A新增/C改/D删）
```

### 5.3 `exec` vs `attach`（面试小题）

| | `docker exec` | `docker attach` |
| --- | --- | --- |
| 原理 | 在容器里**新起一个进程** | 接到容器的**主进程(PID 1)**的标准输入输出 |
| 退出（Ctrl+C / exit） | 只退出这个新进程，**容器继续跑** | 可能把主进程一起带走，**容器停掉** |
| 用途 | 进容器调试、执行命令 | 看主进程的输出、给交互式主进程喂输入（很少用） |

**结论：9 成场景用 `exec`。** 看日志用 `logs -f`，不要用 attach。

---

## 六、数据管理：volume / bind mount / tmpfs

容器可写层随容器销毁，**要持久化必须挂出来**。

| 对比项 | volume（数据卷） | bind mount（绑定挂载） | tmpfs（内存挂载） |
| --- | --- | --- | --- |
| 命令写法 | `-v myvol:/data` | `-v /host/path:/data` | `--tmpfs /tmp` |
| 存储位置 | Docker 管理目录下（`/var/lib/docker/volumes`） | 你指定的宿主机任意路径 | 宿主机内存 |
| 由谁管理 | Docker | 你自己 | 内核 |
| 首次为空 | 会把镜像里该目录的内容**复制进去** | **覆盖**容器内该目录（隐藏原内容） | 空 |
| 可移植性 | 高（不依赖宿主路径） | 低（依赖宿主绝对路径） | — |
| 性能 | 好 | 好（Linux 上等同直接读写） | 最快，但占内存 |
| 备份 | `docker run --rm -v myvol:/d -v $PWD:/b alpine tar czf /b/v.tgz -C /d .` | 直接 cp | 无（不持久） |
| 典型场景 | 数据库数据、需要备份和迁移的持久数据 | 开发时挂源码热更新、挂配置文件、挂日志 | 临时缓存、敏感临时数据（不落盘） |

```bash
# —— volume ——
docker volume create mysql-data
docker run -d -v mysql-data:/var/lib/mysql mysql:8.0
docker volume ls
docker volume inspect mysql-data
docker volume rm mysql-data          # 用着的删不掉
docker volume prune                  # 清未使用的（数据会没，确认再敲）

# —— bind mount（推荐 --mount 写法，路径不存在会直接报错而不是悄悄建目录）——
docker run -d \
  --mount type=bind,source=/data/nginx/conf,target=/etc/nginx/conf.d,readonly \
  nginx:1.25

# —— tmpfs ——
docker run -d --tmpfs /tmp:size=64m nginx:1.25
```

**踩坑预判**：bind mount 的宿主路径写错（比如 `-v /data/ngix:/etc/nginx`），Docker 会**默默创建一个空目录**，容器起来但配置全丢 → 一定要用 `docker inspect -f '{{json .Mounts}}'` 确认 `Source` 是不是你想要的路径。

---

## 七、网络

### 7.1 五种网络模式

| 驱动 | 隔离性 | 说明 | 场景 |
| --- | --- | --- | --- |
| `bridge`（默认） | 有 | 每个容器分到 `172.17.0.x`，通过 NAT 出网，需 `-p` 才能被外部访问 | 单机绝大多数情况 |
| `host` | 无 | 容器直接用宿主机网络栈，`-p` 失效（端口就是宿主的端口） | 追求极致性能、避免 NAT 开销 |
| `none` | 完全 | 只有 lo，没有任何网卡 | 纯计算、离线批处理 |
| `container:<name>` | 共享 | 和另一个容器共用网络命名空间（同 IP、同端口） | k8s 里 pod 内多容器 / sidecar 的雏形 |
| 自定义 bridge | 有 | 自己建的 bridge 网络，**自带 DNS** | 多容器互相访问（强烈推荐） |
| `overlay` | 有 | 跨主机通信 | Swarm / 多机集群 |

```bash
docker network ls
docker network inspect bridge
docker network create --driver bridge blog-net       # 自定义网络
docker network create --subnet 172.20.0.0/16 mynet   # 指定网段
docker network connect blog-net blog-app             # 运行中的容器接入
docker network disconnect blog-net blog-app
docker network rm blog-net
docker network prune
```

### 7.2 容器间通信：靠容器名 DNS（重点）

**默认 `bridge` 网络不支持名字解析**，只能用 `--link`（已废弃）或 IP。**自定义网络自带内嵌 DNS**，同一个网络里的容器可以直接用**容器名 / 服务名**当主机名访问。

```
自定义网络 blog-net
┌─────────────┐   mysql:3306   ┌──────────────┐
│  blog-app   │ ─────────────▶ │  blog-mysql  │
│  172.20.0.3 │                │  172.20.0.2  │
└─────────────┘                └──────────────┘
   代码里写 jdbc:mysql://blog-mysql:3306/blog
   容器名即域名，IP 变了也不影响
```

```bash
docker network create blog-net
docker run -d --name blog-mysql --network blog-net mysql:8.0
docker run -d --name blog-app   --network blog-net myapp:1.0
docker exec -it blog-app ping blog-mysql      # 能通
docker exec -it blog-app cat /etc/hosts       # 能看到内嵌 DNS 注册的条目
```

### 7.3 `-p 8080:80` 到底是什么

```
浏览器 http://localhost:8080
        │
        ▼
宿主机 0.0.0.0:8080  ── iptables DNAT ──▶  容器 172.20.0.3:80
                    （docker-proxy / NAT）
```

- 左边是**宿主机端口**，右边是**容器端口**，顺序不能反。
- `-p 80:80` 只监听所有网卡；`-p 127.0.0.1:8080:80` 只监听本地回环（更安全）。
- `-p 8080` 只写一个数字，等于让 Docker **随机选**一个宿主机端口映射到容器 8080 —— 这样你没法和文档对上，不推荐。
- `EXPOSE 8080` 只是**声明**（给人看 + `-P` 时用），**不对外开放**；真正开放必须 `-p`。

---

## 八、Dockerfile

### 8.1 指令全家桶

| 指令 | 作用 | 要点 |
| --- | --- | --- |
| `FROM` | 指定基础镜像，第一条 | 可用 `AS builder` 起别名做多阶段 |
| `RUN` | 构建时执行命令，生成新层 | 多条用 `&&` 串起来，末尾 `rm -rf` 清缓存 |
| `COPY` | 从构建上下文复制文件 | 只做复制，不自动解压 |
| `ADD` | 复制 + 自动解压本地 tar + 支持 URL | 能用 COPY 就用 COPY |
| `WORKDIR` | 设置后续指令的工作目录 | 目录不存在会自动创建，优于 `RUN cd` |
| `ENV` | 环境变量，**构建期 + 运行期**都生效 | 会被写进镜像 |
| `ARG` | 构建参数，**只在构建期**有效 | `--build-arg` 传入，不进运行时环境 |
| `EXPOSE` | 声明端口 | 文档性质，不真开放 |
| `CMD` | 容器启动的**默认命令** | 只能有一条，多条取最后一条 |
| `ENTRYPOINT` | 容器启动的**入口程序** | 只能一条；`docker run` 的参数会**追加**在它后面 |
| `VOLUME` | 声明匿名卷 | 声明后该目录的改动不落在镜像层 |
| `USER` | 指定后续指令和运行时用户 | 安全必需，别用 root |
| `HEALTHCHECK` | 健康检查 | `--interval/--timeout/--retries/--start-period` |
| `LABEL` | 元数据（作者、版本、仓库地址） | 替代已废弃的 `MAINTAINER` |
| `STOPSIGNAL` | 停止信号 | 默认 SIGTERM |
| `SHELL` | 改默认 shell | Windows 镜像里有用 |
| `ONBUILD` | 被别人 FROM 时才触发 | 少用，坑多 |

### 8.2 CMD vs ENTRYPOINT（必考）

| 对比 | CMD | ENTRYPOINT |
| --- | --- | --- |
| 定位 | 提供**默认参数** | 定义**这个容器是干什么的**（固定可执行文件） |
| `docker run img foo` 会怎样 | CMD 被 **完全覆盖** 成 `foo` | ENTRYPOINT 保留，`foo` 作为**参数追加** |
| 能否被覆盖 | 能，直接覆盖 | 需显式 `--entrypoint` 才能换 |
| 数量 | 多条只有最后一条生效 | 同 |
| 写法推荐 | 列表式 `["java","-jar","app.jar"]`（exec form，直接 execve，是 PID 1） | 同 |

```dockerfile
# 常见组合：ENTRYPOINT 定程序，CMD 定默认可变参数
ENTRYPOINT ["java", "-jar", "/app.jar"]
CMD ["--spring.profiles.active=prod"]
```

```bash
docker run myapp:1.0                              # → java -jar /app.jar --spring.profiles.active=prod
docker run myapp:1.0 --spring.profiles.active=dev # → 覆盖 CMD，dev 生效
```

**为什么用 exec form（JSON 数组）而不是 shell form**：shell form 会被包成 `/bin/sh -c "..."`，你的 java 进程就**不是 PID 1**，收不到 `docker stop` 发的 SIGTERM，只能等 10 秒被 SIGKILL 强杀 → 优雅停机、连接池关闭全部失效。

### 8.3 ADD vs COPY

| | COPY | ADD |
| --- | --- | --- |
| 复制本地文件 | ✅ | ✅ |
| 自动解压本地 tar | ❌ | ✅ |
| 从 URL 下载 | ❌ | ✅（但不会解压，且不校验，不如 `RUN curl`） |
| 语义 | 单一、可预测 | 行为随文件类型变化，容易踩坑 |

**规则：默认 COPY，只有确实需要"复制并解压 tar"时才 ADD。**

### 8.4 多阶段构建

把"编译环境"和"运行环境"分开，最终镜像只带运行需要的东西。

```dockerfile
# ---------- 阶段 1：构建 ----------
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn -B dependency:go-offline        # 依赖单独一层，代码改了这层还能复用
COPY src ./src
RUN mvn -B clean package -DskipTests

# ---------- 阶段 2：运行 ----------
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S app -G app
COPY --from=builder /build/target/*.jar app.jar
RUN chown -R app:app /app
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app.jar"]
```

效果：构建阶段那 700MB 的 Maven + JDK 全部丢弃，最终镜像只有 200MB 左右。

### 8.5 层缓存优化（决定 CI 快慢）

**缓存失效规则**：某一层失效，**它之后的所有层全部重建**。

```dockerfile
# ❌ 反例：改一行代码 → 依赖全部重下
COPY . .
RUN mvn package

# ✅ 正例：先拷依赖描述文件，再拷源码
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package
```

其他优化点：

| 做法 | 原因 |
| --- | --- |
| 合并 `RUN`，`apt install` 后同一层里 `rm -rf /var/lib/apt/lists/*` | 分开写的话，删掉的文件还留在上一层，镜像照样大 |
| 少装东西（`--no-install-recommends`） | 少一层体积 |
| `.dockerignore` 排除 `target/`、`.git/`、`node_modules/` | 减小构建上下文传输，也避免把密钥打进镜像 |
| `--no-cache` 只在排错时用 | 平时用了就白等 |

### 8.6 `.dockerignore`

```gitignore
target/
.git/
.idea/
*.iml
node_modules/
*.log
.env
Dockerfile*
docker-compose*.yml
README.md
```

**两个作用**：① 构建上下文变小，`docker build` 传得快；② 防止 `.env`、`*.pem` 这类文件被 `COPY . .` 一起打进镜像。

### 8.7 HEALTHCHECK

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
```

状态机：`starting` →（start-period 内失败了也不计入）→ `healthy` / `unhealthy`。`docker ps` 的 STATUS 列会显示 `(healthy)`。**注意**：`unhealthy` 的容器**不会**被 Docker 自动重启，它只是个状态标记；要靠编排层（Compose 的 `depends_on: condition: service_healthy`、K8s 的探针）来用。

---

## 九、Docker Compose

### 9.1 是什么

用一个 YAML 描述"一组容器 + 网络 + 卷"，一条命令全部起停。单机编排的标准答案（多机才轮到 K8s）。

> Compose V2 里顶层 `version:` 字段**已废弃**，写了会有警告，直接省略。

### 9.2 文件结构

```yaml
services:            # 必填，每个 key 是一个服务（一个容器）
  web:
    build: .                     # 或 image: nginx:1.25，二选一
    ports: ["8080:80"]           # 宿主:容器
    environment:
      - TZ=Asia/Shanghai
    env_file: .env
    volumes:
      - ./conf:/etc/nginx/conf.d:ro
      - static-data:/usr/share/nginx/html
    depends_on: [api]
    restart: unless-stopped
    networks: [frontend]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      retries: 3
volumes:             # 声明命名卷（不声明也能用，但不会加项目前缀管理）
  static-data:
networks:
  frontend:
```

### 9.3 常用字段

| 字段 | 说明 |
| --- | --- |
| `image` / `build` | 用现成镜像 / 现场构建（`build: .` 或 `build: {context: ., dockerfile: Dockerfile.prod}`） |
| `ports` | 端口映射，注意加引号（`"8080:80"`，不加引号 YAML 可能解析成六十进制） |
| `expose` | 只对内网暴露，不映射到宿主 |
| `environment` / `env_file` | 环境变量，列表或 map 两种写法 |
| `volumes` | 命名卷 `vol:/path` 或绑定 `./dir:/path` |
| `depends_on` | 启动顺序；带 `condition: service_healthy` 才是**等健康**再起 |
| `restart` | 同 `docker run --restart` |
| `networks` | 加入的网络；同一网络内服务名即主机名 |
| `command` / `entrypoint` | 覆盖镜像的 CMD / ENTRYPOINT |
| `healthcheck` | 同 Dockerfile |
| `container_name` | 固定容器名（**会破坏 `--scale` 横向扩容**，一般不加） |
| `profiles` | 按 profile 分组启停（如把调试工具放 `tools` profile） |

**关于 `depends_on`**：默认只保证**启动顺序**，不保证里面的服务**已就绪**。MySQL 容器起来了但还没初始化完，应用照样连不上。所以要么配 `healthcheck` + `condition: service_healthy`，要么在应用侧加重试。

### 9.4 常用命令

```bash
docker compose up -d               # 后台起全部（会顺带 build）
docker compose up -d --build       # 强制重建镜像
docker compose ps                  # 看本项目的容器
docker compose logs -f app         # 跟某个服务日志
docker compose restart app
docker compose stop / start
docker compose down                # 停并删容器 + 网络（卷保留）
docker compose down -v             # 连卷一起删（数据没了）
docker compose exec app sh         # 进容器
docker compose run --rm app sh     # 起个一次性容器（不占端口）
docker compose config              # 校验 yaml + 展开后的最终配置（排错神器）
docker compose pull / push
docker compose top
```

### 9.5 实战：SpringBoot + MySQL + Redis

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: blog-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: blog
      TZ: Asia/Shanghai
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./sql/init.sql:/docker-entrypoint-initdb.d/init.sql:ro   # 首次启动自动执行
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-uroot", "-proot123"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s
    networks: [blog-net]

  redis:
    image: redis:7-alpine
    container_name: blog-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: ["redis-server", "--appendonly", "yes", "--requirepass", "redis123"]
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "redis123", "ping"]
      interval: 10s
      retries: 5
    networks: [blog-net]

  app:
    build: .
    image: blog-app:1.0
    container_name: blog-app
    ports:
      - "8080:8080"
    environment:
      TZ: Asia/Shanghai
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/blog?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root123
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PASSWORD: redis123
    depends_on:
      mysql:
        condition: service_healthy      # 等 MySQL 真的能 ping 通
      redis:
        condition: service_healthy
    restart: unless-stopped
    networks: [blog-net]

volumes:
  mysql-data:
  redis-data:

networks:
  blog-net:
    driver: bridge
```

**关键点**：`app` 的数据源地址写的是 `mysql:3306`（服务名），不是 `localhost:3306` —— 容器里的 localhost 是容器自己。

---

## 十、镜像仓库

| 类型 | 地址形式 | 说明 |
| --- | --- | --- |
| Docker Hub | `docker.io/library/nginx` / `用户名/镜像名` | 默认公共仓库，国内直连慢，注意**匿名拉取有速率限制** |
| 阿里云 ACR（个人版免费） | `registry.cn-hangzhou.aliyuncs.com/命名空间/镜像名:tag` | 国内速度快，需先创建命名空间和仓库 |
| 私有 registry（自建） | `192.168.1.10:5000/myapp:1.0` | 内网隔离环境首选 |

### 10.1 登录与推送流程

```bash
# 1. 登录（凭证存在 ~/.docker/config.json，注意这是明文 base64）
docker login                                    # Docker Hub，交互输账号密码
docker login registry.cn-hangzhou.aliyuncs.com  # 阿里云，用户名是阿里云账号全名
docker login 192.168.1.10:5000 -u admin

# 2. 打标签：标签必须严格符合 <registry>/<namespace>/<name>:<tag>
docker tag blog-app:1.0 registry.cn-hangzhou.aliyuncs.com/dongge/blog-app:1.0

# 3. 推送
docker push registry.cn-hangzhou.aliyuncs.com/dongge/blog-app:1.0

# 4. 别处拉取
docker pull registry.cn-hangzhou.aliyuncs.com/dongge/blog-app:1.0

docker logout
```

**推送失败常见原因**：没登录 / 标签里少了 registry 前缀（默认往 Docker Hub 推） / 命名空间没建 / 无推权限 / 私有仓库走 HTTP 未加 `insecure-registries`。

### 10.2 自建私有 registry

```bash
docker run -d -p 5000:5000 --name registry \
  -v registry-data:/var/lib/registry \
  --restart unless-stopped \
  registry:2
```

用 HTTP（非 HTTPS）访问时，客户端机器要在 `daemon.json` 里加：

```json
{ "insecure-registries": ["192.168.1.10:5000"] }
```

> 生产别裸用 `registry:2`，它没有认证、没有 GC、没有 UI；要么前面套 Nginx + basic auth，要么用 Harbor。

---

## 十一、镜像瘦身与安全

### 11.1 瘦身

| 手段 | 效果 |
| --- | --- |
| 换 alpine / slim / distroless 基础镜像 | 基础层从 400MB 降到 5~80MB |
| 多阶段构建 | 丢掉整个编译工具链 |
| JRE 而非 JDK | 少 200MB 左右 |
| 合并 RUN + 同层清理缓存 | 避免"删了但还在上一层" |
| `.dockerignore` 排除无需文件 | 减少 COPY 层 |
| 只装运行时依赖（`--no-install-recommends`） | 少几十 MB |

> alpine 用 musl libc，个别依赖 glibc 的 native 库（某些 JNI、老版本 glibc 依赖）会跑不起来，遇到 `not found` 或段错误就退回 debian-slim。

### 11.2 安全

| 项 | 做法 |
| --- | --- |
| 不用 root 运行 | `USER app`（非 root 无法绑定 1024 以下端口，用 8080 这类高位端口） |
| 不放密钥 | 密钥用环境变量/外部配置中心注入；`COPY . .` 前先有 `.dockerignore` |
| 固定版本 | 别用 `latest`，用 `nginx:1.25.4`、`eclipse-temurin:17-jre-alpine` 这种确定 tag |
| 漏洞扫描 | `docker scout cves 镜像名`、`trivy image 镜像名`（第三方工具，需自行安装） |
| 最小权限 | 别乱加 `--privileged`、别挂 `/var/run/docker.sock` 进业务容器（等于给宿主 root） |
| 只读根文件系统 | `--read-only --tmpfs /tmp`，被入侵也难落地写文件 |
| 资源限额 | `-m 512m --cpus 1`，防止一个容器吃垮宿主机 |
| 基础镜像及时更新 | 基础镜像里的 CVE 会一直跟着你 |

---

## 十二、排错

### 12.1 场景速查表

| 现象 | 排查步骤 | 常见根因 |
| --- | --- | --- |
| 容器**启动即退出**（`docker ps -a` 里 Exited (1)） | ① `docker logs 容器` ② `docker inspect -f '{{.State.ExitCode}}'` ③ `docker run -it --entrypoint sh 镜像` 手动跑 | 前台进程结束（CMD 是 `service nginx start` 这种后台命令 → 进程一退容器就退）；配置错；连不上数据库；内存不够被 OOMKill（ExitCode 137） |
| **端口被占用** `bind: address already in use` | Windows：`netstat -ano \| findstr :8080` 再 `taskkill /PID xxx /F`；Linux：`ss -lntp \| grep 8080` 或 `lsof -i:8080` | 宿主机已有进程/别的容器占了；改左边那个宿主端口即可 |
| **磁盘暴涨** | `docker system df -v` 定位是镜像/容器/卷/构建缓存哪一块 | 见 12.2 |
| **时区不对**（日志差 8 小时） | `docker exec 容器 date` | 见 12.3 |
| **容器无法联网**（`ping` 不通、拉不到依赖） | `docker exec 容器 ping 8.8.8.8`；`docker exec 容器 cat /etc/resolv.conf`；宿主 `sysctl net.ipv4.ip_forward` | DNS 配错、宿主 iptables/firewalld 拦了转发、`net.ipv4.ip_forward=0`、公司网络限制 |
| **容器间 ping 不通** | `docker network inspect 网络名` 看两个容器是否在同一网络 | 用了默认 bridge（无 DNS）或不在同一网络 |
| **改了代码没生效** | `docker compose up -d --build`；确认没在用旧 tag | 镜像没重建 / 拉的是缓存 tag |
| **容器名冲突** `name is already in use` | `docker rm -f 旧容器` 或改名 | 上一个同名容器还留着 |

### 12.2 磁盘暴涨的处理

```bash
docker system df              # 总览：Images / Containers / Local Volumes / Build Cache
docker system df -v           # 细到每个镜像/卷/容器占多少

docker container prune        # 删所有已停止的容器
docker image prune             # 删悬空镜像 <none>
docker image prune -a          # 删所有没被容器使用的镜像（会误删，慎用）
docker volume prune            # 删未使用的卷（数据会没！）
docker builder prune           # 清构建缓存（CI 机器上经常是这块最大）
docker system prune -a         # 一把梭：停的容器 + 未用镜像 + 未用网络 + 构建缓存
docker system prune -a --volumes   # 再加未使用的卷（数据丢失风险最高）
```

长期防复发：daemon.json 里限制日志大小（`log-opts max-size/max-file`），或换 `local` 日志驱动。**最常见的元凶不是镜像，是没限制大小的容器 json 日志。**

### 12.3 时区问题的三种解法

```dockerfile
# 方案 1：镜像里写死（推荐，一次搞定）
ENV TZ=Asia/Shanghai
# alpine 还需要装时区数据：
RUN apk add --no-cache tzdata
```

```bash
# 方案 2：运行时注入
docker run -e TZ=Asia/Shanghai myapp:1.0

# 方案 3：挂宿主时区文件
docker run -v /etc/localtime:/etc/localtime:ro -v /etc/timezone:/etc/timezone:ro myapp:1.0
```

Java 应用还要注意 `serverTimezone`（JDBC URL 里）和容器时区是两回事，两个都得对。

---

## 十三、边界对比

### 13.1 Docker vs 虚拟机

见 1.1。核心：**隔离级别不同、是否共享内核**。Docker 快而轻但隔离弱；VM 重但强隔离。

### 13.2 Docker vs Podman

| 对比 | Docker | Podman |
| --- | --- | --- |
| 架构 | 客户端 + **常驻守护进程 dockerd**（root 运行） | **无守护进程**，直接 fork/exec（daemonless） |
| root 权限 | 默认需要 root 或 docker 组 | 原生支持 **rootless** |
| 命令 | `docker ...` | `podman ...`（几乎 100% 兼容，可 `alias docker=podman`） |
| 编排 | docker compose | podman-compose / 直接吃 compose 文件 |
| Pod 概念 | 无 | 有（`podman pod`，对齐 K8s） |
| 现状 | 生态最广、桌面体验最好 | RHEL 系默认，安全合规场景优先 |

**一句话**：Podman 是"Docker 的无守护进程 + 无 root 版本"，镜像格式通用。日常学习仍用 Docker，因为资料和工具链最多。

### 13.3 Docker vs K8s

| 对比 | Docker | Kubernetes |
| --- | --- | --- |
| 范围 | **单机**容器生命周期 | **集群**编排（多机调度、扩缩容、自愈、滚动发布、服务发现） |
| 编排文件 | docker-compose.yml | 一堆 YAML（Deployment/Service/Ingress...） |
| 扩容 | 手动 / `--scale`（单机） | HPA 自动按 CPU/QPS 扩 |
| 故障恢复 | `--restart` 拉起本机容器 | 节点挂了把 Pod 调度到别的节点 |
| 学习成本 | 一天 | 一个月起 |

**关系**：K8s 早期直接依赖 Docker，现在通过 CRI 用 containerd，**不再需要装 Docker**。但**本地开发用 Docker + Compose，线上用 K8s** 是最常见的组合，两者不冲突。

**选择口诀**：单机 / 开发 / 小项目 → Compose；多机 / 高可用 / 弹性 → K8s；强隔离多租户 → 虚拟机。

---

## 十四、SpringBoot 项目容器化完整流程

### 14.1 全流程

```
写代码 → mvn package → 写 Dockerfile → docker build → 本地 run 验证
   → 打 tag → docker login → docker push → 服务器 pull → compose up -d
   → 看日志/健康检查 → 配 Nginx 反代 + HTTPS
```

### 14.2 第一步：确认 jar 能独立跑

```bash
mvn clean package -DskipTests
java -jar target/blog-1.0.jar     # 本地先跑通，排除"是不是 Docker 的问题"
```

`pom.xml` 里要有 `spring-boot-maven-plugin`，打出来才是可执行 fat jar。

### 14.3 第二步：Dockerfile

```dockerfile
# ---- 构建阶段 ----
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B clean package -DskipTests

# ---- 运行阶段 ----
FROM eclipse-temurin:17-jre-alpine
ENV TZ=Asia/Shanghai \
    JAVA_OPTS="-XX:MaxRAMPercentage=75 -Duser.timezone=Asia/Shanghai"
RUN apk add --no-cache tzdata curl \
 && addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
RUN mkdir -p /app/logs && chown -R app:app /app
USER app
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD curl -fsS http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app.jar"]
```

> `exec` 不能省：`sh -c "java ..."` 不加 `exec` 的话 PID 1 是 sh，java 收不到 SIGTERM，`docker stop` 只能等超时强杀。

### 14.4 第三步：构建并验证

```bash
docker build -t blog-app:1.0 .
docker images | grep blog-app
docker run -d --name blog-test -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev blog-app:1.0
docker logs -f blog-test
curl http://localhost:8080/actuator/health
docker stats --no-stream blog-test
```

### 14.5 第四步：连数据库（用自定义网络）

```bash
docker network create blog-net
docker run -d --name blog-mysql --network blog-net \
  -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=blog \
  -v mysql-data:/var/lib/mysql mysql:8.0

docker run -d --name blog-app --network blog-net -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://blog-mysql:3306/blog?serverTimezone=Asia/Shanghai" \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=root123 \
  blog-app:1.0
```

### 14.6 第五步：换成 Compose（长期方案）

用 9.5 的 `docker-compose.yml`，然后：

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

### 14.7 第六步：上线

```bash
docker tag blog-app:1.0 registry.cn-hangzhou.aliyuncs.com/dongge/blog-app:1.0
docker push registry.cn-hangzhou.aliyuncs.com/dongge/blog-app:1.0

# 服务器上
docker login registry.cn-hangzhou.aliyuncs.com
docker pull registry.cn-hangzhou.aliyuncs.com/dongge/blog-app:1.0
docker compose up -d
docker compose logs -f app
```

### 14.8 上线检查清单

| 检查项 | 怎么查 |
| --- | --- |
| 镜像不是 root 跑 | `docker inspect -f '{{.Config.User}}' 镜像` |
| 没把密钥打进镜像 | `docker history --no-trunc 镜像` 逐层看，有 ENV 密码就换外注 |
| 时区对 | `docker exec 容器 date` |
| 日志限制住了 | `docker inspect -f '{{.HostConfig.LogConfig}}' 容器` |
| 重启策略设了 | `docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' 容器` |
| 资源限额设了 | `docker inspect -f '{{.HostConfig.Memory}}' 容器` |
| 数据卷挂了 | `docker inspect -f '{{json .Mounts}}' 容器` |
| 健康检查通过 | `docker ps` 里 STATUS 显示 `(healthy)` |

---

## 十五、面试必答清单

1. **容器和虚拟机的区别**（共享内核 vs 独立内核；namespace + cgroup；启动秒级 vs 分钟级）
2. **镜像、容器、仓库三者的关系**（模板 → 实例 → 存放地）
3. **镜像分层是怎么回事 / COW 写时复制**（只读层 + 可写层；改文件复制到可写层；层靠哈希复用）
4. **为什么容器里删文件镜像不变小**（删除只是可写层的 whiteout 标记）
5. **CMD 和 ENTRYPOINT 的区别**（run 后面参数覆盖 CMD、追加到 ENTRYPOINT；exec form vs shell form 与 PID 1 的关系）
6. **ADD 和 COPY 的区别**（ADD 会解压 tar、支持 URL；默认用 COPY）
7. **多阶段构建解决了什么**（构建工具链不进最终镜像，体积从 GB 到百 MB）
8. **层缓存怎么优化**（变动少的放前面；先 COPY pom.xml 再 COPY 源码）
9. **volume 和 bind mount 的区别**（谁管理、位置在哪、首次空卷是否继承镜像内容）
10. **bridge / host / none / 自定义网络的区别**，容器间靠什么通信（**同名网络 + 容器名 DNS**）
11. **`-p 8080:80` 谁在前谁在后**（宿主:容器）；`EXPOSE` 是不是真的开放端口（不是）
12. **容器启动即退出怎么排查**（logs / exit code / 前台进程是否结束 / `--entrypoint sh`）
13. **Docker 和 K8s 的关系**（Docker 是单机容器运行时，K8s 是集群编排；K8s 现在经 CRI 用 containerd，不再直连 Docker）
14. **怎么让镜像变小**（alpine、多阶段、JRE、合并 RUN 清缓存、.dockerignore）
15. **为什么容器里不能用 localhost 连另一个容器**（每个容器独立网络命名空间，localhost 是自己）

---

## 十六、常见坑

| 坑 | 正确做法 |
| --- | --- |
| CMD 写 `service nginx start` 或 `nohup xx &` | 容器里**主进程必须前台运行**，否则进程一退容器就退出 |
| CMD/ENTRYPOINT 用 shell form | 用 JSON 数组形式，保证应用是 PID 1，能收到 SIGTERM 优雅停机 |
| `-p 80:8080` 写反了 | 记住格式是 `宿主:容器` |
| bind mount 路径写错，容器起来但没配置 | Docker 会默默建空目录；用 `docker inspect -f '{{json .Mounts}}'` 核对 Source |
| 挂载覆盖了容器里的原文件 | bind mount 是覆盖不是合并；空目录挂 `/etc/nginx/conf.d` 会清空配置 |
| 生产用 `latest` tag | 固定版本号，回滚才有依据 |
| 把 `.env`、`.pem` 一起 `COPY . .` 进镜像 | 先写 `.dockerignore`；已打进镜像的要换密钥并重建 |
| 用 `docker attach` 调试，Ctrl+C 把服务弄停了 | 用 `exec` 或 `logs -f` |
| 日志把磁盘写满 | daemon.json 配 `max-size` / `max-file`，定期 `system prune` |
| `docker volume prune` 前没备份 | 卷里是数据库数据，删了就没了 |
| 容器里 `localhost:3306` 连数据库连不上 | 用服务名/容器名（同一自定义网络）或宿主机 IP |
| MySQL 容器一起来应用就报连接失败 | `depends_on` 只等启动不等就绪，配 healthcheck + `condition: service_healthy` 或应用侧重试 |
| 改完代码 `docker compose up -d` 没变化 | 加 `--build`，或先 `docker compose build` |
| alpine 镜像里没有 bash | 用 `sh`，或 `apk add bash` |
| 在容器里改配置，重启就丢 | 配置用挂载或环境变量，别改容器内部 |
| `docker build` 慢得像卡住 | 构建上下文太大（带了 target/、node_modules/），补 `.dockerignore` |
| 把 `/var/run/docker.sock` 挂给业务容器 | 等于给它宿主机 root 权限，除非确实是 CI/管理类容器 |

---

## 十七、命令速查表

```bash
# 镜像
docker pull <镜像>:<tag>
docker images [-a]
docker rmi [-f] <镜像>
docker tag <源> <仓库/名:tag>
docker push <仓库/名:tag>
docker save -o x.tar <镜像>        # 存镜像（含分层）
docker load -i x.tar
docker history [--no-trunc] <镜像>
docker image inspect <镜像>
docker image prune [-a]

# 容器
docker run -d --name N -p 8080:80 -v vol:/path -e K=V --restart unless-stopped --network net --rm <镜像>
docker run -it --rm --entrypoint sh <镜像>       # 进不去的镜像这样调
docker ps [-a] [-q] [--filter status=exited]
docker start|stop [-t 30]|restart|kill <容器>
docker rm [-f] <容器>
docker exec -it <容器> sh
docker logs -f --tail 100 <容器>
docker cp <容器>:/path ./local
docker stats [--no-stream]
docker inspect -f '{{...}}' <容器>
docker top|port|diff <容器>

# 数据卷
docker volume create|ls|inspect|rm|prune
docker run -v myvol:/data ...                  # 命名卷
docker run -v /host:/ctr:ro ...                # 绑定挂载
docker run --mount type=bind,source=/h,target=/c,readonly ...
docker run --tmpfs /tmp:size=64m ...

# 网络
docker network create --driver bridge <net>
docker network ls|inspect|rm|prune
docker network connect|disconnect <net> <容器>

# 构建
docker build -t <名:tag> [-f Dockerfile.xxx] [--no-cache] [--build-arg K=V] .

# Compose
docker compose up -d [--build]
docker compose ps|logs -f <服务>|restart <服务>
docker compose exec <服务> sh
docker compose down [-v]
docker compose config

# 仓库
docker login [registry]
docker logout

# 清理
docker system df [-v]
docker container prune | docker image prune -a | docker volume prune | docker builder prune
docker system prune -a [--volumes]
```
