---
title: Nginx 知识文档
tags: [Nginx, 反向代理, 负载均衡, 面试]
created: 2026-12-28
---

# Nginx 知识文档

> 学习目标：能说清 master/worker 模型和为什么快、能分清正/反向代理、能手写反代+负载均衡+HTTPS 配置、能答对 location 优先级与 proxy_pass 斜杠两类必考题。

---

## 一、Nginx 是什么

Nginx（读作 "engine-x"）是一个**高性能的 HTTP 和反向代理服务器**，同时也能做：
**反向代理、负载均衡、HTTP 缓存、静态资源服务器、邮件代理（IMAP/POP3/SMTP）**。

**核心特点**

| 特点 | 说明 |
| --- | --- |
| 高并发 | 官方压测单机可扛几万甚至十万级并发连接 |
| 低内存 | 1 万并发连接下，单个 worker 常驻内存约几 MB 量级 |
| 事件驱动 | 基于 epoll（Linux）/ kqueue（BSD）/ IOCP（Windows）多路复用 |
| 异步非阻塞 | 一个 worker 不靠"一连接一线程"死等，而是事件来了才处理 |
| 多进程模型 | master 管进程，worker 干活 |
| 热部署 | 不重启即可 reload 配置、升级二进制 |

**Nginx 的典型定位**

```
客户端 ──▶ Nginx ──┬──▶ 静态资源（HTML/CSS/JS/图片，直接返回）
                   ├──▶ 反向代理 ──▶ Tomcat / SpringBoot 应用
                   ├──▶ 负载均衡 ──▶ 多台后端
                   └──▶ 缓存 / 限流 / 跳转 / 跨域处理
```

### 1.1 为什么快：四大支柱

**① epoll 多路复用（I/O 多路复用）**

传统阻塞 I/O 里，一个连接要么占一个线程死等，要么轮询浪费 CPU。epoll 让**一个线程同时"盯"着成千上万个连接**，哪个连接有数据到达，内核直接告诉它。

```
select/poll：我挨个问 10000 个连接"你有数据没？" → O(n) 轮询，浪费
epoll      ：内核把"有数据的连接"放进就绪列表，我只处理这个列表 → O(1) 拿事件
```

**② 事件驱动 + 异步非阻塞**

worker 进程里跑一个**事件循环**。遇到 I/O（读磁盘、转发后端）时**不阻塞等待**，而是登记一个回调继续处理别的连接，I/O 完成了内核再通知它。

```
传统阻塞：connect → 等后端 → 卡住 → 这个线程废了
Nginx   ：connect → 登记事件 → 去处理别人 → 后端回来了 → 触发回调继续
```

**③ master / worker 多进程模型**

```
                    ┌──────────────────┐
                    │   master 进程     │  只管：读配置、启停 worker、接管端口
                    │  (root 权限)      │  不处理任何请求
                    └────────┬─────────┘
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ worker 1 │  │ worker 2 │  │ worker N │  真正处理请求，各自跑事件循环
        └──────────┘  └──────────┘  └──────────┘
             每个 worker 单线程异步，互不干扰；一个 worker 崩了不影响其他
```

- **master**：以 root 启动，绑定 80/443 端口后，再降权 fork 出 worker（worker 通常用 `nginx` 或 `www-data` 普通用户身份跑，降低被攻破的风险）。
- **worker 数量**：一般 `worker_processes auto;`，即设成 CPU 核数。Nginx 每个 worker 是单线程（但能靠多路复用并发处理海量连接），所以要贴近核数。
- **好处**：稳定（进程隔离）、能热重载、能利用多核。

**④ 内存 + CPU 占用低**

- 事件驱动省掉了大量线程栈和线程切换开销。
- 一个连接只占很少内存，所以能扛高并发。

### 1.2 与 Apache prefork 对比（面试高频）

Apache 的 `prefork` 模型是**一个进程处理一个连接**（或 `worker` 模型一线程一连接）。

| 维度 | Nginx | Apache prefork |
| --- | --- | --- |
| 并发模型 | 事件驱动、异步非阻塞 | 一个连接占一个进程/线程（同步阻塞） |
| 资源占用 | 极低，几 MB 扛万级连接 | 每个连接一个进程，内存线性暴涨 |
| 高并发表现 | 强（C10K/C100K 问题的经典解法） | 差，连接多了内存和切换开销爆炸 |
| 静态资源 | 极快 | 较快但不如 Nginx |
| 动态处理 | 本身不执行 PHP，靠 fastcgi_pass 交给 PHP-FPM | 靠 mod_php 内嵌执行，或转发 |
| 模块加载 | 大多编译进二进制，运行期加载模块需重启 | 模块可动态加载，配置灵活 |
| .htaccess | 不支持（配置集中在主配置） | 支持目录级 .htaccess，方便但要反复读盘 |
| 适用 | 高并发、静态、反代、负载均衡 | 传统 LAMP、需要 .htaccess 灵活性的场景 |

**一句话**：Apache 靠"多进程/多线程扛并发"，Nginx 靠"事件驱动+异步"扛并发，后者在高并发下资源效率高一个量级。

---

## 二、正向代理 vs 反向代理

### 2.1 正向代理（代理客户端）

客户端**主动配置**代理服务器，代理帮客户端去访问外网。**服务器不知道真正的客户端是谁**。

```
   客户端 ══▶ 正向代理 ══▶ 互联网服务器
     ▲           ▲               ▲
   知道代理    代替你访问       只看到代理，看不到你
   （你主动配）               （隐藏的是"客户端"）
```

典型场景：**科学上网（翻墙代理）、公司内网统一出口、爬虫隐藏真实 IP**。

### 2.2 反向代理（代理服务器）

客户端**根本不知道**自己访问的是代理。它以为在访问目标服务器，其实请求先到了 Nginx，Nginx 再转发给真正的后端。**暴露给客户端的是代理，隐藏的是真实后端**。

```
   客户端 ══▶ 反向代理 ══▶ 后端应用（Tomcat/SpringBoot）
     ▲           ▲               ▲
   以为在访问   实际是代理转发    真实后端被隐藏
   目标服务器
   （不用配置）             （隐藏的是"服务器"）
```

典型场景：**Web 服务的入口（Nginx 挡在 Tomcat 前）、负载均衡、SSL 终止（HTTPS 在 Nginx 解密）、动静分离、统一鉴权/限流**。

### 2.3 区别对比表（面试必答）

| 维度 | 正向代理 | 反向代理 |
| --- | --- | --- |
| 代理对象 | 代理**客户端** | 代理**服务器** |
| 谁知道代理存在 | 客户端知道（要主动配） | 客户端不知道 |
| 隐藏的是 | 真实客户端 | 真实服务器 |
| 部署位置 | 客户端一侧 | 服务端一侧 |
| 典型用法 | 翻墙、爬虫、统一出口 | 负载均衡、动静分离、SSL、网关 |
| 配置对象 | 一般配在客户端/浏览器里 | 配在服务器（nginx.conf） |

**记忆锚点**：**正向代理替客户端出门，反向代理替服务器站岗。**

---

## 三、安装与目录结构

### 3.1 Linux（以 CentOS / Ubuntu 为例）

```bash
# CentOS / RHEL（yum）
yum install -y nginx
systemctl start nginx       # 启动
systemctl enable nginx      # 开机自启
systemctl status nginx      # 看状态

# Ubuntu / Debian（apt）
apt install -y nginx
systemctl start nginx

# 源码编译（可自定义模块和路径）
./configure --prefix=/usr/local/nginx --with-http_ssl_module --with-http_gzip_static_module
make && make install
```

**验证**：浏览器访问 `http://服务器IP`，看到 "Welcome to nginx!" 即成功。

### 3.2 目录结构（编译安装，prefix=/usr/local/nginx）

```
/usr/local/nginx/
├── conf/                      配置目录
│   ├── nginx.conf             主配置文件（核心）
│   ├── mime.types             文件扩展名 → Content-Type 映射表
│   ├── fastcgi.conf           FastCGI 默认参数
│   └── koi-utf / win-utf      字符集映射
├── html/                      默认站点目录
│   ├── index.html
│   └── 50x.html               错误页
├── logs/                      日志目录
│   ├── access.log             访问日志
│   ├── error.log              错误日志
│   └── nginx.pid              主进程 PID 文件
├── sbin/
│   └── nginx                  可执行文件（nginx -t / -s reload 就靠它）
└── (temp/)                    临时目录（client_body_temp 等，视配置）
```

**关键路径**：

| 路径 | 作用 |
| --- | --- |
| `conf/nginx.conf` | 主配置，所有 server/location 都在这或由它 include |
| `logs/access.log` | 每来一个请求记一条，排错/统计靠它 |
| `logs/error.log` | 启动失败、502/504、权限报错都在这 |
| `sbin/nginx` | 命令行操作入口 |
| `logs/nginx.pid` | 记录 master 进程号，`-s reload` 内部靠它找进程发信号 |

> yum/apt 安装的路径通常是：配置在 `/etc/nginx/`，日志在 `/var/log/nginx/`，可执行文件在 `/usr/sbin/nginx`，默认站点在 `/usr/share/nginx/html/`。

### 3.3 Windows

```bash
# 官网下载 nginx-1.xx.x.zip，解压到如 C:\nginx
cd C:\nginx
start nginx                 # 启动（会开一个窗口）
nginx -s reload             # 重载
nginx -s stop               # 停止
tasklist | findstr nginx    # 看进程
```

Windows 版本性能不如 Linux（IOCP 模型支持有限），**仅适合本地开发测试，别用于生产**。

### 3.4 Docker

```bash
# 拉镜像
docker pull nginx:stable

# 跑一个（挂载自定义配置 + 静态目录 + 日志）
docker run -d --name nginx \
  -p 80:80 -p 443:443 \
  -v /host/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /host/html:/usr/share/nginx/html:ro \
  -v /host/logs:/var/log/nginx \
  nginx:stable

# 进容器
docker exec -it nginx bash
nginx -t                    # 容器里同样能测配置
nginx -s reload
```

Docker 镜像里路径：配置 `/etc/nginx/nginx.conf`，日志 `/var/log/nginx/`，静态目录 `/usr/share/nginx/html/`。

---

## 四、配置的五层上下文

Nginx 配置是**块（block）嵌套**结构，共五个层级，指令只能写在它**允许的上下文**里。

```
main（全局，最外层）
└── events 块
└── http 块
    └── server 块（一个虚拟主机）
        └── location 块（一个 URL 匹配规则）
```

| 层级 | 作用 | 常见指令 |
| --- | --- | --- |
| **main** | 全局设置 | `user`、`worker_processes`、`error_log`、`pid` |
| **events** | 连接处理 | `worker_connections`、`use epoll`、`multi_accept` |
| **http** | HTTP 服务整体 | `include mime.types`、`sendfile`、`keepalive_timeout`、`gzip`、`upstream`、`log_format` |
| **server** | 一个虚拟主机（域名/端口） | `listen`、`server_name`、`root`、`index`、`ssl` |
| **location** | 匹配某类 URL 的规则 | `root/alias`、`proxy_pass`、`try_files`、`rewrite` |

> **规则**：写错层级会直接报错（比如 `proxy_pass` 只能写在 location/server 里），`nginx -t` 会告诉你在第几行。

### 4.1 带注释的完整示例（nginx.conf）

```nginx
# ========== main 全局块 ==========
user  nginx nginx;              # 运行 worker 的用户和用户组（降权，安全）
worker_processes  auto;         # worker 进程数，auto = CPU 核数
error_log  logs/error.log  warn;   # 全局错误日志路径和级别(debug/info/notice/warn/error/crit)
pid        logs/nginx.pid;      # master 进程号存放文件

# ========== events 块 ==========
events {
    use epoll;                  # Linux 下用 epoll 多路复用（默认自动选，写出更明确）
    worker_connections  10240;  # 单个 worker 最大并发连接数
    multi_accept on;            # 一次事件循环尽量接受多个新连接
}

# ========== http 块 ==========
http {
    include       mime.types;                 # 引入扩展名→Content-Type 映射
    default_type  application/octet-stream;   # 未识别类型的默认值，触发下载而不是显示

    # 自定义访问日志格式（排错/统计常用）
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';
    access_log  logs/access.log  main;

    sendfile        on;         # 零拷贝，静态文件直接从内核发到网卡，不走用户态
    tcp_nopush      on;         # 配合 sendfile，攒满一个包再发（配合 gzip 有用）
    tcp_nodelay     on;         # keepalive 连接上禁用 Nagle，降低延迟
    keepalive_timeout  65;      # 长连接空闲超时(秒)
    client_max_body_size 20m;   # 允许的请求体最大大小，传大文件/上传必调（默认 1m）
    gzip  on;                   # 开启压缩
    gzip_min_length 1k;         # 小于 1k 不压缩（免得越压越大）
    gzip_types text/plain text/css application/json application/javascript;

    # 缓存资源配置
    open_file_cache max=1000 inactive=20s;  # 缓存文件句柄/属性，减少 stat 系统调用
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;

    # 负载均衡后端池
    upstream backend {
        server 127.0.0.1:8080 weight=2;
        server 127.0.0.1:8081;
    }

    # ===== server 块：一个虚拟主机 =====
    server {
        listen       80;               # 监听端口
        server_name  www.example.com;  # 匹配的域名（可多个，空格分隔）
        root   /var/www/html;          # 站点根目录
        index  index.html index.htm;   # 默认首页

        # ---- location：静态资源 ----
        location / {
            try_files $uri $uri/ /index.html;   # 找不到文件就回退（配合 SPA history 路由）
        }

        # ---- location：反代到后端 ----
        location /api/ {
            proxy_pass http://backend/;         # 注意结尾斜杠，见第六节
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

### 4.2 include 拆分（生产分文件管理）

主配置里用 `include` 把分散的配置拼起来，谁改谁的，避免一个大文件冲突：

```nginx
http {
    include /etc/nginx/conf.d/*.conf;          # 把 conf.d 下的站点配置全引进来
    include /etc/nginx/sites-enabled/*;        # 或者用 sites-enabled 软链（Debian 风格）
}
```

`/etc/nginx/conf.d/api.example.com.conf` 里就只写一个 `server { ... }`。

---

## 五、核心指令

### 5.1 listen

```nginx
listen 80;                        # 监听所有网卡的 80 端口
listen 127.0.0.1:8080;            # 只监听本机某 IP 的端口
listen 443 ssl;                   # 监听 443 并启用 SSL
listen [::]:80;                   # IPv6
listen 80 default_server;         # 该端口的默认虚拟主机（没匹配到 server_name 就走它）
```

### 5.2 server_name

```nginx
server_name www.example.com;              # 精确匹配
server_name *.example.com;                # 通配符前缀：匹配 a.example.com
server_name www.example.*;                # 通配符后缀
server_name ~^(?<sub>.+)\.example\.com$;  # 正则匹配（带命名的捕获）
server_name example.com www.example.com;  # 多个域名
```

**匹配优先级**：精确 > 通配符开头（`*.x`）> 通配符结尾（`x.*`）> 正则 > `default_server`。

### 5.3 root vs alias（重要区别）

- `root`：把 location 匹配到的路径**拼接到 root 后面**。
- `alias`：用 alias 的路径**替换**掉 location 匹配的那部分路径。

```nginx
# root 示例
location /static/ {
    root /var/www;            # 请求 /static/a.png → 实际找 /var/www/static/a.png
}

# alias 示例
location /static/ {
    alias /var/www/files/;    # 请求 /static/a.png → 实际找 /var/www/files/a.png
}
```

```
请求 /static/a.png
root  /var/www   → /var/www + /static/a.png = /var/www/static/a.png
alias /var/www/files/ → /var/www/files/ + a.png = /var/www/files/a.png
```

**记忆**：`root` 是把 location 当**前缀保留**，`alias` 是把 location 当**前缀砍掉替换**。
**坑**：用 alias 时，`location` 和 `alias` 的**结尾斜杠最好一致**（要 `/static/` 配 `/files/`），否则路径会错。

### 5.4 index

```nginx
index index.html index.htm index.php;   # 按顺序找第一个存在的作为首页
```

### 5.5 location 匹配规则（必考）

| 修饰符 | 名称 | 说明 |
| --- | --- | --- |
| `=` | 精确匹配 | 必须完全相等，匹配到就停止 |
| `^~` | 前缀优先 | 普通前缀匹配，但匹配到后**不再看正则** |
| `~` | 正则匹配 | 区分大小写 |
| `~*` | 正则匹配 | 不区分大小写 |
| 无修饰符 | 普通前缀 | 按最长前缀匹配 |
| `/` | 兜底前缀 | 所有 location 里前缀最短，当兜底 |

```nginx
location = /login {          # 只匹配 /login，最优先
    ...
}
location ^~ /static/ {       # 前缀匹配 /static/，命中后不进入正则
    ...
}
location ~ \.php$ {          # 正则：以 .php 结尾，区分大小写
    ...
}
location ~* \.(jpg|png)$ {   # 正则：图片，不区分大小写
    ...
}
location /documents/ {       # 普通前缀：/documents/ 开头
    ...
}
location / {                 # 兜底
    ...
}
```

**匹配优先级顺序（务必背下）**：

```
1. `=`  精确匹配        → 命中立即返回，最高优先级
2. `^~` 前缀匹配        → 命中后不再看正则
3. `~` / `~*` 正则匹配  → 按配置文件里出现的先后顺序，第一个命中即用
4. 最长普通前缀匹配     → 记下来，但先不放行
5. `/`  兜底前缀

严格顺序：先走"最长前缀匹配"找出候选 → 若候选是 `=` 直接用；
         若候选是 `^~` 直接用；否则按顺序试正则，正则命中就用正则；
         都没命中则用那个最长普通前缀。
```

**一句话总结**：`=` > `^~` > 正则（按出现顺序）> 最长前缀 > `/`。

```nginx
# 经典示例：为什么 /static 走了正则而不是前缀？
location /static/ {                 # 普通前缀
    root /var/www;
}
location ~ \.(gif|jpg|png)$ {       # 正则
    root /var/www/img;
}
# 请求 /static/a.jpg：普通前缀 /static/ 命中，但因为有正则，
# 匹配逻辑是"先找最长前缀 /static/，再按顺序试正则，正则 \.(jpg)$ 命中 → 用正则"
# 结果走的是正则那个 location。
# 如果希望 /static/ 一定优先，把它改成 location ^~ /static/ 即可。
```

---

## 六、反向代理

### 6.1 proxy_pass

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8080;
}
```

### 6.2 proxy_pass 结尾有无斜杠（必考）

**规则：`proxy_pass` 后的 URI 部分决定了"是否替换 location 匹配到的路径前缀"。**

| location | proxy_pass | 请求 `http://site/api/user` 转发到后端变成 |
| --- | --- | --- |
| `/api/` | `http://backend` （**不带路径**） | `http://backend/api/user` （原样拼接） |
| `/api/` | `http://backend/` （**带 `/`**） | `http://backend/user` （去掉 `/api/`，替换为 `/`） |
| `/api` | `http://backend/` | `http://backend//user` （⚠️ 会多一条斜杠） |

**核心原理**：
- `proxy_pass` 里**不带 URI（路径）**：把**客户端请求的完整 URI 原样**拼到后端地址后面。
- `proxy_pass` 里**带了 URI**（哪怕只是 `/`）：用这个 URI **替换** location 里匹配到的那段前缀。

```
请求 URI： /api/user
location： /api/
─────────────────────────────────
proxy_pass http://backend        → 后端收到 /api/user        （不替换）
proxy_pass http://backend/       → 后端收到 /user            （把 /api/ 替换成 /）
proxy_pass http://backend/v1/    → 后端收到 /v1/user         （把 /api/ 替换成 /v1/）
```

**一句话记**：**带路径就替换，不带路径就原样透传。** 配 `/api/` 前缀想剥掉前缀，就写 `proxy_pass http://backend/;`。

### 6.3 proxy_set_header（转发时透传信息）

```nginx
location /api/ {
    proxy_pass http://backend/;

    proxy_set_header Host              $host;               # 把客户端请求的域名传给后端
    proxy_set_header X-Real-IP         $remote_addr;        # 客户端真实 IP（最后一个）
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;  # 代理链，逗号分隔，追加客户端 IP
    proxy_set_header X-Forwarded-Proto $scheme;             # 原始协议 http/https（后端要生成回调地址时必需）
}
```

- **`Host $host`**：默认 Nginx 会把 Host 改成 `proxy_pass` 的地址，后端拿到的域名就错了。显式传 `$host` 让后端感知原始域名。
- **`X-Real-IP`**：只放直接对端的 IP。
- **`X-Forwarded-For`**：一长串经过的代理 IP 列表，`$proxy_add_x_forwarded_for` = 客户端现有的 XFF + `$remote_addr`。后端靠它拿**真实客户端 IP**（用于日志、风控、限流）。

### 6.4 代理超时

```nginx
proxy_connect_timeout 10s;   # 和后端建立连接的超时
proxy_send_timeout    60s;   # 向后端发送请求的超时
proxy_read_timeout    60s;   # 等待后端响应的超时（后端处理慢就调大它）
proxy_buffer_size     4k;    # 存响应头的缓冲区
proxy_buffers         4 32k; # 响应体的缓冲区
```

### 6.5 WebSocket 升级配置

HTTP 升级成 WebSocket，必须显式传递 `Upgrade`/`Connection` 头，并调大读超时（长连接不能 60s 就被掐）：

```nginx
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;                          # WebSocket 需要 HTTP/1.1
    proxy_set_header Upgrade    $http_upgrade;       # 透传 Upgrade 头
    proxy_set_header Connection "upgrade";           # 告诉后端这是升级连接
    proxy_set_header Host       $host;
    proxy_read_timeout 3600s;                         # 长连接，读超时调大
}
```

---

## 七、负载均衡 upstream

`upstream` 定义一个后端服务器池，`proxy_pass http://池名` 就会按策略转发。

### 7.1 五种策略

**① 轮询（默认）**：请求依次分给每台，雨露均沾。

```nginx
upstream backend {
    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
}
```

**② weight（权重）**：按权重比例分配，机器好的权重高。

```nginx
upstream backend {
    server 192.168.1.10:8080 weight=3;   # 分 3/4 的流量
    server 192.168.1.11:8080 weight=1;   # 分 1/4 的流量
}
```

**③ ip_hash**：按客户端 IP 的哈希值固定打到某一台，**解决会话保持（session 一致）**问题。

```nginx
upstream backend {
    ip_hash;                              # 同一 IP 永远落到同一台后端
    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
}
```

**④ least_conn（最少连接）**：把新请求分给当前**连接数最少**的后端，适合请求处理时间长短不一的场景。

```nginx
upstream backend {
    least_conn;
    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
}
```

**⑤ url_hash（按 URL 哈希）**：同一 URL 打到同一台，**提高后端缓存命中率**（常用于缓存服务器）。

```nginx
upstream backend {
    hash $request_uri;                    # 按请求 URL 做哈希
    server 192.168.1.10:8080;
    server 192.168.1.11:8080;
}
```

> 商业版 Nginx Plus 才有 **least_time**、**random** 等增强策略；开源版就是上面几种。

### 7.2 服务器状态参数

```nginx
upstream backend {
    server 192.168.1.10:8080 weight=2 max_fails=2 fail_timeout=30s;  # 主服务器
    server 192.168.1.11:8080 max_fails=2 fail_timeout=30s;
    server 192.168.1.12:8080 backup;    # 备份机：主服务器全挂才启用
    server 192.168.1.13:8080 down;      # 标记下线，不参与（临时摘除或预置）
}
```

| 参数 | 含义 |
| --- | --- |
| `weight` | 权重，默认 1 |
| `max_fails` | 在 `fail_timeout` 内失败几次就标记为不可用，默认 1 |
| `fail_timeout` | ①失败判定的时间窗口 ②标记不可用后暂停多久再重试，默认 10s |
| `backup` | 备用机，其他都挂了才顶上 |
| `down` | 永久下线（手动摘除机器用） |

---

## 八、静态资源优化

### 8.1 gzip 压缩

```nginx
gzip on;                    # 开启
gzip_min_length 1k;         # 小于 1k 不压（压缩收益小）
gzip_comp_level 5;          # 压缩级别 1-9，越大越省带宽越费 CPU，5 左右均衡
gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
gzip_vary on;               # 加 Vary: Accept-Encoding 头，给 CDN/代理用
gzip_disable "MSIE6";       # 老 IE 不压（有 bug）
gzip_static on;             # 直接发预压缩好的 .gz 文件（需模块支持）
```

### 8.2 expires 缓存

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 7d;                           # 浏览器缓存 7 天，加 Expires 和 Cache-Control 头
    add_header Cache-Control "public";    # 明确可被缓存
}
```

`expires` 会设置 `Expires` 和 `Cache-Control: max-age=...`。常用值：`30d`、`7d`、`1h`。**带哈希的静态资源可以设很长（如 1y），同名入口 HTML 设很短（如 no-cache）。**

### 8.3 try_files（找不到就回退）

```nginx
location / {
    try_files $uri $uri/ /index.html;     # 依次尝试：文件 → 目录 → 兜底给 index.html
}
```

**依次尝试**：先找 `$uri` 这个文件，找不到找 `$uri/` 目录，都没有就**内部重定向**到最后一个参数（这里是 `/index.html`）。

### 8.4 SPA history 路由

Vue/React 用 HTML5 history 模式（地址栏 `www.site.com/user/123`），刷新时 Nginx 找不到真实文件会 404。靠 `try_files` 兜底回 index.html，让前端路由接管：

```nginx
location / {
    root /usr/share/nginx/html;
    index index.html;
    try_files $uri $uri/ /index.html;    # 刷新子路由不再 404
}
```

### 8.5 sendfile / tcp_nopush / tcp_nodelay

```nginx
sendfile on;        # 零拷贝：文件从磁盘经内核直接发到网卡，不经过用户态，静态资源加速关键
tcp_nopush on;      # 配合 sendfile：等数据攒满一个 MSS 再发（减少小包）
tcp_nodelay on;     # 长连接上禁用 Nagle 算法，即时发送（降延迟）
```

### 8.6 open_file_cache

缓存文件的句柄和属性（大小、修改时间），让每个请求少做一次 `stat()` 系统调用，海量小文件场景提速明显。

```nginx
open_file_cache          max=10000 inactive=30s;   # 缓存最多 10000 个条目，30s 无访问就失效
open_file_cache_valid    60s;                       # 每 60s 校验一次缓存是否还有效
open_file_cache_min_uses 2;                         # 至少被访问 2 次才缓存
open_file_cache_errors   on;                        # 缓存"找不到文件"这种错误结果
```

---

## 九、跨域 CORS

浏览器同源策略（协议+域名+端口任一不同即跨域）会拦截跨域请求。用 Nginx 加响应头解决。

```nginx
location /api/ {
    # 允许的源；生产建议写具体域名，别用 * （* 与 credentials 不能共用）
    add_header Access-Control-Allow-Origin  https://www.example.com always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;
    add_header Access-Control-Allow-Credentials "true" always;   # 允许带 cookie
    add_header Access-Control-Max-Age 86400 always;             # 预检结果缓存 24h

    # 处理 OPTIONS 预检请求：直接返回 204，不转发后端
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin  https://www.example.com;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "Content-Type, Authorization";
        add_header Access-Control-Max-Age 86400;
        return 204;
    }

    proxy_pass http://backend/;
}
```

**关键点**：
- 复杂请求（自定义头、非简单方法）浏览器会**先发一个 OPTIONS 预检请求**，Nginx 要能单独回应它（上面 `if ($request_method = OPTIONS)` 那段）。
- `add_header` 的 `always` 参数：无论响应状态码是多少都加头（默认只在 2xx/3xx 加，出错时就用不上了，容易踩坑）。
- `Access-Control-Allow-Origin: *` 和 `Allow-Credentials: true` **不能同时用**。

---

## 十、HTTPS

### 10.1 证书配置

```nginx
server {
    listen 443 ssl;
    server_name www.example.com;

    ssl_certificate     /etc/nginx/ssl/www.example.com.pem;   # 证书（含链）
    ssl_certificate_key /etc/nginx/ssl/www.example.com.key;   # 私钥

    ssl_protocols       TLSv1.2 TLSv1.3;                      # 只留安全版本
    ssl_ciphers         HIGH:!aNULL:!MD5;                     # 强加密套件
    ssl_prefer_server_ciphers on;                             # 优先用服务器指定的套件
}
```

### 10.2 HTTP 自动跳 HTTPS

```nginx
server {
    listen 80;
    server_name www.example.com;
    return 301 https://$server_name$request_uri;   # 所有 http 请求 301 到 https
}
```

### 10.3 SSL 优化

```nginx
ssl_session_cache   shared:SSL:10m;    # 会话缓存，减少重复握手（10m 约存 4 万个会话）
ssl_session_timeout 10m;               # 会话有效期
ssl_session_tickets on;                # 会话票据
ssl_buffer_size     1400;              # 减少 TLS 记录开销
```

### 10.4 HSTS（强制浏览器只用 HTTPS）

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

- `max-age`：浏览器在未来这段时间（秒）内，对该域名**自动把 http 升级为 https**。
- `includeSubDomains`：子域名也适用。
- **坑**：一旦下发，浏览器在 max-age 内**强制跳 https**，如果证书出问题就访问不了。上线前确认证书没问题，初期可先给短 max-age 观察。

---

## 十一、rewrite 重写

### 11.1 语法与正则

```nginx
rewrite <正则> <替换目标> [flag];
```

```nginx
rewrite ^/old/(.*)$ /new/$1 permanent;    # /old/x → /new/x，永久重定向
rewrite ^/user/(\d+)$ /profile?id=$1 last; # 捕获数字作为参数
```

正则里 `(.*)` 捕获的内容用 `$1`、`$2` 引用。

### 11.2 四种 flag（必考）

| flag | 行为 | 是否改地址栏 | 场景 |
| --- | --- | --- | --- |
| `last` | 重写后**重新**用新 URI 匹配 location | 否（内部） | 内部路由跳转，常用 |
| `break` | 重写后**在本 location 内**继续处理，不再匹配其他 location | 否（内部） | 本地目录/文件重写 |
| `redirect` | 返回 **302** 临时重定向 | 是 | 临时跳转 |
| `permanent` | 返回 **301** 永久重定向 | 是 | 永久跳转（SEO 友好） |

```
last      → 内部跳，地址栏不变，重新匹配 location
break     → 内部跳，地址栏不变，不重新匹配
redirect  → 302，浏览器地址栏变成新地址
permanent → 301，浏览器地址栏变成新地址，且会缓存
```

### 11.3 return（更简洁的跳转）

```nginx
return 301 https://www.example.com$request_uri;   # 永久重定向
return 302 /login;                                 # 临时重定向
return 404;                                        # 直接返回状态码
return 200 "ok";                                   # 直接返回内容
```

**`rewrite` vs `return`**：能确定目标用 `return`（更快、更清晰）；需要正则捕获重写就用 `rewrite`。

### 11.4 if 判断

```nginx
if ($http_user_agent ~* (bot|crawler)) {   # 匹配 UA 含 bot
    return 403;
}
if ($request_method = POST) {              # 是 POST
    return 405;
}
if ($host = old.example.com) {             # 域名是某个
    rewrite ^/(.*)$ https://new.example.com/$1 permanent;
}
```

> **注意**：Nginx 的 `if` 是"邪恶的"（官方原话 "if is evil"），在 location 里嵌套 `if` 容易出意外行为，能用 `map`、`try_files`、`return` 就别用 `if`。

---

## 十二、限流与安全

### 12.1 limit_req_zone（请求速率限制，漏桶算法）

```nginx
# 定义限流区：按客户端 IP 限，10m 内存约存 16 万个 IP，速率 10 请求/秒
# 定义在 http 块
limit_req_zone $binary_remote_addr zone=req_limit:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=req_limit burst=20 nodelay;   # 突发队列 20，nodelay 不排队直接处理突发
        proxy_pass http://backend/;
    }
}
```

- **漏桶**：请求像水，匀速从桶底漏出（`rate`）。桶的容量是 `burst`，桶满了新请求被拒（503）。
- `burst=20`：允许瞬间多来 20 个，超出就拒。
- `nodelay`：突发部分**立即处理**（否则会按速率慢慢排队，延迟很大）。
- `$binary_remote_addr` 比 `$remote_addr` 省内存（固定 4 字节）。

### 12.2 limit_conn（并发连接数限制）

```nginx
# http 块
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

server {
    location /download/ {
        limit_conn conn_limit 5;    # 单 IP 最多 5 个并发连接
    }
}
```

### 12.3 隐藏版本号（防止暴露版本漏洞）

```nginx
http {
    server_tokens off;    # 响应头 Server: nginx（不带版本号）；错误页也不显示版本
}
```

### 12.4 防盗链 valid_referers

```nginx
location ~* \.(jpg|png|gif|mp4)$ {
    valid_referers none blocked server_names *.example.com example.com;
    if ($invalid_referer) {
        return 403;                          # 引用来源非法，拒绝
        # 或 return 302 https://example.com/logo.png;   # 换成占位图
    }
}
```

- `none`：允许没有 Referer 的请求（直接访问）。
- `blocked`：Referer 存在但被防火墙/代理抹掉。
- `server_names`：允许本机 server_name 的请求。

### 12.5 allow / deny（IP 黑白名单）

```nginx
location /admin/ {
    allow 192.168.1.0/24;    # 允许内网段
    allow 10.0.0.1;          # 允许单个 IP
    deny  all;               # 其余全拒（按顺序匹配，先允许后拒绝）
}
```

> **顺序很重要**：从上往下匹配，**先命中先生效**。所以 `deny all` 要放最后。

---

## 十三、日志

### 13.1 access_log 自定义格式

```nginx
http {
    # 自定义格式，变量都在内置变量表里（$remote_addr、$status 等）
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for" '
                      'rt=$request_time urt=$upstream_response_time';

    access_log  logs/access.log  main;              # 全局启用
    access_log  logs/api.log     main buffer=32k;   # 带缓冲，减少磁盘 I/O

    server {
        access_log off;                             # 某 server 关掉日志
    }
}
```

**常用变量**：

| 变量 | 含义 |
| --- | --- |
| `$remote_addr` | 客户端 IP |
| `$time_local` | 本地时间 |
| `$request` | 请求行（方法 + URL + 协议） |
| `$status` | 响应状态码 |
| `$body_bytes_sent` | 发送的响应体字节数 |
| `$http_referer` | 来源页 |
| `$http_user_agent` | 浏览器/客户端标识 |
| `$http_x_forwarded_for` | 经过代理链的真实客户端 IP |
| `$request_time` | 整个请求耗时 |
| `$upstream_response_time` | 后端响应耗时（定位 504 关键） |

### 13.2 error_log 级别

```nginx
error_log logs/error.log warn;    # 级别从低到高：debug info notice warn error crit alert emerg
```

级别越高，记录的东西越少（只记越严重的）。

### 13.3 logrotate 切割

Nginx 不会自己切割日志，靠系统 `logrotate`：

```
# /etc/logrotate.d/nginx
/var/log/nginx/*.log {
    daily               # 每天切一次
    rotate 30           # 保留 30 个历史文件
    missingok           # 文件不存在不报错
    compress            # 压缩旧日志
    delaycompress       # 最新一个先不压
    notifempty          # 空文件不切
    create 0640 nginx adm   # 新文件权限和属主
    sharedscripts
    postrotate
        # 切完后通知 nginx 重新打开日志文件，别杀进程
        [ -f /var/run/nginx.pid ] && kill -USR1 $(cat /var/run/nginx.pid)
    endscript
}
```

> `kill -USR1` 是 Nginx 的"重新打开日志文件"信号，**切日志必须靠它**，不能直接删/移动后就不管。

---

## 十四、命令行与平滑重载

### 14.1 常用命令

```bash
nginx -t                    # 测试配置文件语法（改完配置必跑）
nginx -t -c /path/nginx.conf # 测指定配置文件
nginx -T                    # 测试并打印最终生效的完整配置（含 include 展开）
nginx -v                    # 看版本号
nginx -V                    # 看版本 + 编译参数（装了哪些模块）
nginx -s reload             # 平滑重载配置，不中断服务
nginx -s stop               # 立即停止（快速退出）
nginx -s quit               # 优雅停止（处理完当前请求再退）
nginx -s reopen             # 重新打开日志文件（配合日志切割）
```

### 14.2 平滑重载原理（worker 优雅退出）

`nginx -s reload` 不是重启进程，而是：

```
1. master 收到 reload 信号（HUP）
2. master 读取新配置，检查语法
3. master 用新配置启动一批【新 worker】
4. master 给【老 worker】发信号：处理完手头请求就退出（从容关闭）
5. 老 worker 处理完当前请求后自行退出，新请求全由新 worker 接管
```

**结果**：整个过程中**旧连接不断、新连接不断**，用户无感知。这就是 Nginx 热部署、能在线改配置的基础。

**`stop` vs `quit`**：

| 命令 | 行为 |
| --- | --- |
| `nginx -s stop` | 立即停止，不等当前请求（快但会掐断连接） |
| `nginx -s quit` | 优雅停止，处理完当前请求再退（推荐） |

### 14.3 二进制升级（不停机）

```bash
# 1. 替换 nginx 可执行文件
mv /usr/local/nginx/sbin/nginx /usr/local/nginx/sbin/nginx.old
cp nginx /usr/local/nginx/sbin/nginx

# 2. 给 master 发 USR2 信号，启动新 master
kill -USR2 $(cat /usr/local/nginx/logs/nginx.pid)

# 3. 给旧 master 发 WINCH，让老 worker 优雅退出
kill -WINCH $(cat /usr/local/nginx/logs/nginx.pid.oldbin)

# 4. 观察没问题后，给旧 master 发 QUIT 彻底退出
kill -QUIT $(cat /usr/local/nginx/logs/nginx.pid.oldbin)
```

---

## 十五、实战配置

### 15.1 前后端分离部署（静态 + /api 反代）

```nginx
server {
    listen 80;
    server_name www.example.com;

    # 前端：Vue/React 打包后的静态文件
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;    # SPA 路由兜底
    }

    # 后端：SpringBoot 服务
    location /api/ {
        proxy_pass http://127.0.0.1:8080/;   # 注意结尾斜杠，剥掉 /api/ 前缀
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 10s;
        proxy_read_timeout    60s;
    }
}
```

### 15.2 多域名多站点

```nginx
# 站点 A
server {
    listen 80;
    server_name a.example.com;
    root /var/www/a;
    index index.html;
}

# 站点 B
server {
    listen 80;
    server_name b.example.com;
    root /var/www/b;
    index index.html;
}

# 兜底：直接在 IP 或无匹配域名访问时
server {
    listen 80 default_server;
    server_name _;
    return 444;                    # 444 = 直接断开连接，不响应
}
```

### 15.3 配合 SpringBoot

```nginx
upstream springboot {
    server 127.0.0.1:8080 weight=1;
    server 127.0.0.1:8081 weight=1;
    keepalive 32;                  # 与后端保持 32 个长连接，省去反复握手
}

server {
    listen 80;
    server_name api.example.com;

    location /api/ {
        proxy_pass http://springboot/;
        proxy_http_version 1.1;
        proxy_set_header Connection "";          # keepalive 场景要清空 Connection
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

> SpringBoot 从 `X-Forwarded-For` 拿真实 IP，需在 application 里开启 `server.forward-headers-strategy=framework`（或框架对应配置），否则日志里看到的是 Nginx 的 IP。

### 15.4 Docker 里跑 Nginx（docker-compose）

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:stable
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./conf.d:/etc/nginx/conf.d:ro
      - ./html:/usr/share/nginx/html:ro
      - ./logs:/var/log/nginx
      - ./ssl:/etc/nginx/ssl:ro
    restart: unless-stopped
    depends_on:
      - app

  app:
    image: my-springboot:latest
    expose:
      - "8080"                    # 只对内网暴露，不映射到宿主机
```

> 容器内 `proxy_pass http://app:8080/` 用的是 **docker-compose 的服务名**（`app`）做 DNS 解析，不用写 IP。

---

## 十六、常见坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| `proxy_pass` 斜杠配错 | 后端 404、路径多一段或少一段 | 想剥前缀写 `proxy_pass http://backend/;`，想保留写 `http://backend;` |
| `location` 优先级搞错 | 请求走了不该走的 location | 记牢 `=` > `^~` > 正则 > 最长前缀 > `/`；用 `^~` 阻断正则 |
| 改完配置忘 reload | 改了没用，还是旧行为 | 改完先 `nginx -t` 检查，再 `nginx -s reload` |
| 403 Forbidden | 静态文件访问不了 | 检查目录/文件权限和 `nginx` 运行用户（`user` 指令）能不能读；SELinux 也可能拦 |
| 413 Request Entity Too Large | 上传大文件失败 | `client_max_body_size 20m;`（http/server/location 任一层） |
| 502 Bad Gateway | 网关错误 | 后端没起来/端口错/后端崩了。看 error.log 和 `$upstream_addr` |
| 504 Gateway Timeout | 网关超时 | 后端处理太慢。调大 `proxy_read_timeout`，并排查后端性能 |
| add_header 某些响应没生效 | 错误页少 CORS 头 | 加 `always` 参数：`add_header ... always;` |
| HTTPS 配完还报证书错 | 链不全 / 私钥不匹配 | 证书文件要含中间证书链，确认 `.key` 和 `.crt` 是一对 |
| 容器内 502 但外面能连 | 容器网络 DNS 不通 | `proxy_pass` 用服务名，且 Nginx 和后端在同一网络 |
| 日志文件越来越大 | 磁盘被撑爆 | 配 logrotate，切完用 `kill -USR1` 让 Nginx 重开日志 |
| ip_hash 后加了 backup | 会话还是丢 | `ip_hash` 和 `backup` 有兼容性限制，会话保持建议后端做（Redis 存 session） |

---

## 十七、面试必答清单

1. **Nginx 为什么快？**（epoll 多路复用 + 事件驱动异步非阻塞 + master/worker 多进程 + 低内存）
2. **Nginx 和 Apache prefork 的区别？**（事件驱动 vs 一连接一进程/线程）
3. **正向代理和反向代理的区别？**（代理客户端 vs 代理服务器，谁被隐藏）
4. **location 匹配优先级？**（`=` > `^~` > `~`/`~*` > 最长前缀 > `/`）
5. **`root` 和 `alias` 的区别？**（拼接 vs 替换）
6. **`proxy_pass` 结尾带不带斜杠的区别？**（带则替换 location 前缀，不带则原样透传）
7. **upstream 有哪些负载均衡策略？**（轮询、weight、ip_hash、least_conn、url_hash）
8. **`max_fails` 和 `fail_timeout` 是什么意思？**（失败阈值 + 时间窗口/暂停时间）
9. **`rewrite` 四种 flag 的区别？**（last/break/redirect/permanent）
10. **`nginx -s reload` 的原理？**（master 起新 worker，老 worker 处理完请求优雅退出）
11. **Nginx 限流怎么做？**（`limit_req_zone` 漏桶 + `limit_conn` 并发连接）
12. **怎么让后端拿到真实客户端 IP？**（`proxy_set_header X-Real-IP / X-Forwarded-For`）
13. **502 和 504 怎么排查？**（502 后端挂了/端口错；504 后端超时，看 `$upstream_response_time`）
14. **HTTPS 怎么配、怎么强制跳转？**（`ssl_certificate` + `return 301 https://...`）
15. **CORS 跨域怎么解决、OPTIONS 预检怎么处理？**（`add_header` + `if ($request_method = OPTIONS) return 204`）

---

## 十八、指令速查表

```nginx
# ===== 全局 =====
user  nginx nginx;               # 运行用户
worker_processes auto;           # worker 数
error_log logs/error.log warn;   # 错误日志

# ===== events =====
events {
    worker_connections 10240;    # 单 worker 最大连接数
    use epoll;                   # 多路复用
}

# ===== http =====
http {
    include mime.types;
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    client_max_body_size 20m;
    gzip on;

    log_format main '$remote_addr - $status "$request"';
    access_log logs/access.log main;

    limit_req_zone  $binary_remote_addr zone=req:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=conn:10m;

    upstream backend {
        server 127.0.0.1:8080 weight=2 max_fails=2 fail_timeout=30s;
        server 127.0.0.1:8081 backup;
        # ip_hash; least_conn; hash $request_uri;
    }

    server {
        listen 80;
        server_name www.example.com;
        root /var/www/html;
        index index.html;
        server_tokens off;

        location = /login   { }            # 精确
        location ^~ /static/{ }            # 前缀优先
        location ~ \.php$   { }            # 正则（区分大小写）
        location ~* \.jpg$  { }            # 正则（不区分大小写）
        location /          { try_files $uri $uri/ /index.html; }

        location /api/ {
            proxy_pass http://backend/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_read_timeout 60s;
        }

        location /ws/ {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }

        location /admin/ {
            allow 192.168.1.0/24;
            deny all;
        }

        return 301 https://$server_name$request_uri;
    }

    server {
        listen 443 ssl;
        server_name www.example.com;
        ssl_certificate     /etc/nginx/ssl/a.pem;
        ssl_certificate_key /etc/nginx/ssl/a.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    }
}

# ===== 命令行 =====
# nginx -t            测试配置
# nginx -T            打印完整生效配置
# nginx -s reload     平滑重载
# nginx -s quit       优雅停止
# nginx -s stop       立即停止
# nginx -s reopen     重开日志
# nginx -V            版本 + 编译参数
```
