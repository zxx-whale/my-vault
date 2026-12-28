# Redis

> 共 5 篇 · 整理于 2026-12-28

## 目录

- [[#001. Redis 为什么这么快？]]
- [[#002. Redis 的五种基本数据类型，底层分别是什么结构？各自适合什么业务场景？]]
- [[#003. Redis 的持久化：RDB 和 AOF 到底怎么选？混合持久化解决了什么问题？]]
- [[#004. 缓存穿透、缓存击穿、缓存雪崩，到底怎么区分？分别怎么解决？]]
- [[#005. 缓存和数据库怎么保证一致性？先删缓存还是先更新 DB？延迟双删真的靠谱吗？]]

---

## 001. Redis 为什么这么快？

> **模块**：Redis | **难度**：⭐⭐ | **日期**：2026-10-21

### 📋 题目

Redis 号称"单节点 QPS 可达 10 万+"，比 MySQL 快一到两个数量级。请回答：

1. Redis 为什么这么快？（从内存、IO 模型、线程模型等角度分析）
2. Redis 6.0 之后的多线程是怎样的？多线程用在哪里，没用在哪里？
3. 既然 Redis 是单线程的，为什么不用担心并发问题？

---

### ✍️ 参考答案

**一句话本质：Redis 快的核心是"数据在内存 + 少做无用功"——纯内存操作消除磁盘 IO，单线程消除锁和上下文切换，事件驱动模型让一次系统调用处理多个连接。**

#### 关键点

- **纯内存操作**：数据存放在内存中，读写不涉及磁盘 IO，这是最根本的原因（内存随机访问约 100ns，磁盘随机 IO 约 10ms，差 5 个数量级）
- **单线程避免锁竞争和上下文切换**：没有多线程的锁等待、线程切换开销，也没有死锁问题
- **I/O 多路复用**：一个线程同时监听多个 socket 连接，事件到达才处理，避免了为每个连接创建线程的开销
- **高效数据结构**：SDS（简单动态字符串）、dict（哈希表）、ziplist/listpack（压缩列表）等针对场景优化
- **协议简单**：RESP（REdis Serialization Protocol）协议解析代价极低，纯文本、按字节解析
- **Redis 6.0 多线程**：只用于**网络 IO 读写**（read/write socket），**命令执行仍然是单线程**
- **单线程为何无并发问题**：命令串行执行，天然没有竞态条件；慢命令会阻塞后续命令（所以避免 O(N) 大循环）

#### 深入理解

可以这样类比：**Redis 像一个只有一位收银员但商品全摆在手边的便利店**——

- 内存 = 商品就在手边（不像 MySQL 要去仓库"搬货"）
- 单线程 = 只有一位收银员，但因为不用排队交接、不用抢收银台，反而效率高
- I/O 多路复用 = 收银员一次能看到门口排的 10 个顾客，谁走近了处理谁，而不是每来一个人就喊一个同事
- 6.0 多线程 = 雇了几个帮手专门"拆包裹、递东西"（网络读写），但**结账（执行命令）还是收银员一个人**，保证顺序

#### 代码示例

```bash
# 验证单线程模型：执行耗时命令，观察其他客户端被阻塞
# 终端1：执行一个 O(N) 大循环（阻塞 Redis）
redis-cli --bigkeys   # 或执行慢查询观察

# 终端2：此时执行简单命令，发现被卡住
redis-cli> GET foo    # 等待终端1的命令执行完才返回

# 说明命令是串行执行的，单线程无并发保护
```

```bash
# 查看 Redis 版本与线程模型信息
redis-cli INFO server | grep redis_version   # >= 6.0 才有多线程 IO
redis-cli INFO stats | grep instantaneous_ops_per_sec   # 查看 QPS
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| Redis 完全没有多线程 | 6.0 起网络 IO 是多线程，命令执行仍单线程 | "多线程帮搬货，单线程做结算" |
| 快是因为用了 C 语言 | C 语言是因素之一，但内存 + 单线程 + 事件驱动才是主因 | 语言快 2 倍，架构快 1000 倍 |
| 单线程 = 用不满 CPU | Redis 是 IO 密集型，瓶颈在网络而非 CPU | CPU 大核很少打满，多核也帮不上忙 |
| Redis 单线程所以不会阻塞 | 慢命令（KEYS、大 HGETALL）会阻塞所有命令 | 单线程是双刃剑 |

---

### 🔗 关联知识

- **I/O 多路复用** → 计算机网络模块：select/poll/epoll 的区别
- **Redis 6.0 多线程** → 多线程与并发模块：线程池、并发模型
- **慢命令阻塞** → Redis 模块后续：大 Key、热 Key、缓存雪崩/穿透/击穿
- **内存淘汰策略** → Redis 模块后续：内存满了怎么办（LFU/LRU 等）


---

## 002. Redis 的五种基本数据类型，底层分别是什么结构？各自适合什么业务场景？

> **模块**：Redis | **难度**：⭐⭐ | **日期**：2026-10-31

### 📋 题目

面试官常这样问：

1. Redis 有哪五种基本数据类型？除了这五种，还有哪些"特殊类型"？
2. 每种类型的**底层数据结构**是什么？（重点：String 的 SDS、ZSet 为什么同时用跳表和字典）
3. 同一个类型在不同数据量下编码会变，**转换阈值**大概是多少？
4. 给出具体业务：**排行榜、点赞去重、购物车、分布式锁、延时队列**，分别该用哪种类型？为什么？

---

### ✍️ 参考答案

**一句话本质：Redis 的类型不是"数据结构课上的数据结构"，而是"按访问模式定制的容器"——每种类型都是为了某一类操作做到 O(1) 或 O(log N)，选型就是选访问模式。**

#### 一、五种基本类型 + 底层结构

| 类型 | 底层结构 | 编码（encoding） | 一句话定位 |
|------|---------|-----------------|-----------|
| **String** | SDS（Simple Dynamic String，简单动态字符串） | `int` / `embstr` / `raw` | 二进制安全的万能字节容器 |
| **List** | quicklist（双向链表 + 每个节点是 listpack） | `listpack` / `quicklist` | 有序、可两端进出 |
| **Hash** | 哈希表 dict / listpack | `listpack`（7.0 前是 ziplist）/ `hashtable` | 存对象的字段集合 |
| **Set** | 整数集合 intset / 哈希表 / listpack | `intset` / `listpack`（7.2+）/ `hashtable` | 无序、去重、集合运算 |
| **ZSet** | **跳表 skiplist + 字典 dict** 双结构 | `listpack` / `skiplist` | 带分数的有序集合 |

> 版本提醒：Redis 7.0 用 **listpack** 全面替换了 **ziplist**（压缩列表），面试说"7.0 之后是 listpack"是加分项。

#### 二、关键结构逐个说透

**1）String → SDS**
C 语言字符串不能存 `\0`、取长度要 O(N)、拼接会溢出。SDS 用 `len` + `alloc` + `buf[]` 解决：
- `len` 字段：取长度 O(1)
- 二进制安全：不靠 `\0` 判断结尾，能存图片、序列化对象
- 空间预分配 + 惰性释放：减少内存重分配

编码切换：数字且 ≤ 20 位 → `int`；≤ 44 字节 → `embstr`（一次分配，只读）；> 44 字节 → `raw`（二次分配，可修改）。

**2）List → quicklist**
早期是 ziplist + 双向链表，3.2 起统一为 quicklist：**链表负责"多"，listpack 负责"省内存"**。每个 quicklist node 是一个紧凑的 listpack，兼顾两端 O(1) 插入和内存连续性。
`list-max-listpack-size` 控制单节点大小（正数=元素个数，负数=按 4KB/8KB… 分级）。

**3）Hash → listpack / hashtable**
字段少且值短时用 listpack（连续内存、省指针），超过阈值转 hashtable（渐进式 rehash，见下方"关联知识"）。
默认阈值：`hash-max-listpack-entries 128`、`hash-max-listpack-value 64`。

**4）Set → intset / listpack / hashtable**
全是整数用 intset（有序数组 + 二分查找，极省内存），`set-max-intset-entries 512` 超了转 hashtable。

**5）ZSet → 为什么是"跳表 + 字典"两个结构？**

这是最经典的追问，答案是**分工**：

- **dict**：`member → score` 映射，支撑 `ZSCORE` 的 **O(1)**
- **skiplist**：按 score 有序，支撑 `ZRANGE` / `ZRANK` 范围查询的 **O(log N)**

只用一个不行：只用跳表查 score 要 O(log N)；只用字典没法范围查询。两个结构共享同一份 member/score 对象（指针共享，不双倍存数据），代价可接受。

为什么不用红黑树？跳表实现简单、范围查询时**缓存局部性更好**（链表顺序遍历 vs 树的中序递归跳转），且并发/插入时只需改局部指针，不用旋转整棵树。

#### 三、特殊类型（说出 2~3 个就很稳）

| 类型 | 底层 | 场景 |
|------|------|------|
| **Bitmap** | String 的位操作 | 签到打卡、活跃用户统计（1 亿用户 ≈ 12MB） |
| **HyperLogLog** | 16384 个 6bit 桶，固定 12KB | UV 去重计数，标准误差 0.81%，**只能估数不能取回元素** |
| **GEO** | ZSet（score 是 geohash 编码） | 附近的人 / 门店距离 |
| **Stream** | radix tree + listpack（5.0+） | 消息队列，支持消费组 + ACK |

#### 四、场景选型（面试最爱问的部分）

| 场景 | 选型 | 关键命令 | 为什么 |
|------|------|---------|--------|
| 对象缓存（用户信息） | **Hash** | `HSET user:1 name tom` / `HMGET` | 可只改单个字段，不用整对象反序列化 |
| 计数器 / 库存 | **String** | `INCR` / `DECR` / `INCRBY` | 单命令原子，天然线程安全 |
| 分布式锁 | **String** | `SET lock uuid NX PX 30000` + Lua 校验删除 | SETNX + 过期时间必须一条命令原子完成 |
| 排行榜 | **ZSet** | `ZINCRBY` / `ZREVRANGE rank 0 9 WITHSCORES` | 按分数自动排序，O(log N) |
| 点赞去重 / 共同好友 | **Set** | `SADD` / `SINTER` / `SCARD` | 去重 + 集合运算在服务端完成 |
| 购物车 | **Hash** | `HINCRBY cart:1 商品id 1` | 商品 id 作 field，数量作 value |
| 最新 N 条动态 | **List** | `LPUSH` + `LTRIM 0 99` | 天然有序，裁剪后固定长度 |
| 简单消息队列 | **List / Stream** | `LPUSH`+`BRPOP`（List）/ `XADD`+`XREADGROUP`（Stream） | List 无 ACK 会丢消息，要求可靠就用 Stream |
| 延时队列 | **ZSet** | `ZADD delay score=执行时间戳` + 轮询 `ZRANGEBYSCORE 0 now` | score 当时间轴 |
| 签到 / 在线状态 | **Bitmap** | `SETBIT sign:202610 30 1` / `BITCOUNT` | 一人一位，极致省内存 |

#### 代码示例

```bash
# 1. 排行榜：三个玩家加分，取 Top2（分数相同按 member 字典序）
ZADD rank 100 tom 250 jerry 180 spike
ZREVRANGE rank 0 1 WITHSCORES
# 1) "jerry"  2) "250"  3) "spike"  4) "180"

# 2. 分布式锁：加锁（NX 不存在才设，PX 30s 过期）
SET lock:order:1001 "uuid-abc" NX PX 30000
# 解锁必须用 Lua 保证"判断是自己的锁 + 删除"原子
EVAL "if redis.call('get',KEYS[1])==ARGV[1] then return redis.call('del',KEYS[1]) else return 0 end" 1 lock:order:1001 uuid-abc

# 3. 购物车：同一个商品累加数量
HINCRBY cart:1001 sku_8899 2
HGETALL cart:1001

# 4. 延时队列：投放 5 秒后执行的任务（score = 到期时间戳）
ZADD delay:queue 1730361650 task_1
# 消费端轮询到期任务
ZRANGEBYSCORE delay:queue 0 1730361650 LIMIT 0 10
```

#### 深入理解

把五种类型想成**五种不同的"收纳工具"**：

- **String** = 一个可伸缩的收纳袋，什么都能塞（数字、JSON、图片），但只能整体取放
- **Hash** = 带格子的药盒，能单独拿某一格（改某个字段不影响其他字段）
- **List** = 两端开口的排队通道，先进先出或后进先出
- **Set** = 一个不重复的抽奖箱，能快速判断"在不在里面"
- **ZSet** = 带评分牌的排行榜，永远按分数自动排队

选型口诀：**要改字段用 Hash，要计数用 String，要去重用 Set，要排序用 ZSet，要顺序用 List。**

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "String 底层就是 C 字符串" | 是 SDS，带 len/alloc，二进制安全 | C 字符串遇 `\0` 就截断，SDS 不会 |
| "Hash 一直用哈希表" | 元素少时用 listpack，超阈值才转 hashtable | 小对象用紧凑编码，省的是指针内存 |
| "ZSet 只有跳表" | **跳表 + 字典**双结构 | 跳表管范围，字典管单点 O(1) |
| "跳表一定比红黑树慢" | 复杂度同为 O(log N)，跳表范围查询缓存更友好、实现更简单 | 差距在常数和工程复杂度，不在渐进复杂度 |
| "HyperLogLog 能取出元素" | 只能 `PFCOUNT` 估数，不能取回 | 它是"基数估算器"，不是集合 |
| "List 可以当可靠消息队列" | `BRPOP` 取走即删，宕机就丢 | 要 ACK 用 Stream 消费组 |
| "缓存对象一律 `SET user:1 '{json}'`" | 频繁改单字段用 Hash，整体读写才用 String+JSON | 改一个字段不该反序列化整个对象 |
| "线上排查用 `KEYS *`" | 用 `SCAN` 游标分批遍历 | `KEYS` 是 O(N) 阻塞单线程 |

---

### 🔗 关联知识

- **SDS 与 embstr/raw 的 44 字节**：与 JVM 的对象头/内存对齐思路类似，都是"小对象一次分配"的优化
- **dict 的渐进式 rehash**：扩容时分批搬迁，避免单线程长时间阻塞 → 下一题可深挖
- **listpack vs ziplist**：ziplist 的 `prevlen` 连锁更新问题（cascade update）是 listpack 出现的直接原因
- **ZSet 跳表 vs Java `ConcurrentSkipListMap`**：Java 并发包中跳表就是 Redis 跳表的"亲兄弟"
- **Bitmap → 布隆过滤器**：布隆过滤器底层也是位数组 + 多哈希，和 Bitmap 是同一族思路
- **选型 → 缓存三大问题**：类型选对了，还要处理缓存穿透/击穿/雪崩（后续题目）


---

## 003. Redis 的持久化：RDB 和 AOF 到底怎么选？混合持久化解决了什么问题？

> **模块**：Redis | **难度**：⭐⭐⭐ | **日期**：2026-11-01

### 📋 题目

线上一个 Redis 实例突然宕机重启，运维发现丢了最近几分钟的写入数据。排查时你发现配置是 `save 900 1` + `appendonly no`。

请回答：

1. Redis 有哪两种持久化方式？**RDB 和 AOF 各自的原理**是什么？
2. `bgsave` 会 `fork` 子进程，**为什么 fork 不会把内存复制一份**？fork 期间主线程为什么会卡？
3. AOF 的 `appendfsync` 三个取值（`always` / `everysec` / `no`）分别意味着什么？**最坏会丢多少数据**？
4. AOF 文件越来越大怎么办？**重写（rewrite）**是怎么做的？重写期间新来的写命令去哪了？
5. **混合持久化（RDB + AOF）**解决了什么痛点？重启恢复时到底读哪个文件？
6. 生产环境你会怎么配？主从架构下 RDB 还有用吗？

---

### ✍️ 参考答案

**一句话本质：RDB 是"定期拍照片"，AOF 是"记流水账"——照片小、恢复快但会丢最近的画面；流水账全、丢得少但文件大、恢复慢；混合持久化就是"先放一张照片，后面接着记账"。**

#### 一、RDB（Redis Database，数据库快照）

把某一时刻的**全量数据**序列化成二进制文件 `dump.rdb`。

| 触发方式 | 说明 |
|---------|------|
| `save 900 1` 等配置 | 满足"900 秒内至少 1 次写"就触发，实际执行的是 `bgsave` |
| 手动 `BGSAVE` | fork 子进程后台生成，主线程继续服务 |
| `SHUTDOWN` | 正常关机会执行一次 `save`（可用 `save ""` 关闭） |
| 主从全量同步 | master 生成 RDB 发给 slave |

**核心机制：fork + COW（Copy-On-Write，写时复制）**

- `fork()` 出来的子进程和父进程**共享同一批物理内存页**，只是页表各自一份，所以 fork 本身不复制数据，速度只和"页表大小"有关，与数据量弱相关。
- 子进程遍历内存写 RDB 时，若父进程正好修改某个 key，内核才把**那一页**复制一份给子进程 → 这就是 COW。
- 所以：**RDB 期间写入越频繁，被复制的页越多，内存占用可能短时上涨（最坏接近翻倍）**。
- fork 期间主线程会**短暂阻塞**（复制页表 + 注册子进程），内存越大阻塞越久，这也是"单实例内存别开太大"的原因。

**优点**：文件紧凑（二进制压缩）、**恢复极快**、适合冷备与灾备传输。
**缺点**：两次快照之间的数据**全部丢失**；fork 有阻塞与内存放大风险。

#### 二、AOF（Append Only File，追加日志）

把**每条写命令**以 RESP 协议文本追加到文件末尾，重启时**重放**这些命令重建数据。

写路径（关键链路）：

```
客户端命令 → 执行命令 → 写入 aof_buf（内存缓冲区） → write() 到内核页缓存 → fsync() 刷盘
```

`appendfsync` 决定最后一步 `fsync` 的时机：

| 取值 | 行为 | 最坏丢失 | 性能 |
|------|------|---------|------|
| `always` | 每条命令执行完立刻 `fsync` | **几乎不丢**（最多丢 1 条） | 最差，QPS 掉一个数量级 |
| `everysec` | 后台线程每秒 `fsync` 一次（默认） | **最多 1 秒**数据 | 好，生产首选 |
| `no` | 只 `write`，由操作系统决定何时刷盘 | 通常 30 秒左右，极端更多 | 最好，但不可控 |

> 注意区分 `write` 和 `fsync`：`write` 只是把数据交给内核页缓存，机器断电仍会丢；`fsync` 才是真正落盘。

**优点**：丢数据少（`everysec` 秒级）、命令可读、可人工修复（`redis-check-aof --fix`）。
**缺点**：文件大、恢复慢（要逐条重放）、重写有额外开销。

#### 三、AOF 重写（rewrite）

AOF 记的是"过程"，同一个 key 被改 100 次就有 100 条命令。重写就是**用当前内存数据反推出最小命令集**：`set count 1` … `set count 100` → 直接写 `set count 100`。

- 触发：`auto-aof-rewrite-percentage 100`（文件比上次重写后增长 100%）且 `auto-aof-rewrite-min-size 64mb`；或手动 `BGREWRITEAOF`。
- 执行者：**fork 子进程**完成，主线程不阻塞（fork 瞬间除外）。
- **重写期间的新写命令去哪了？** 双写：
  1. 照常写入**旧 AOF 缓冲区**（保证旧文件完整，万一重写失败还能用）；
  2. 同时写入**AOF 重写缓冲区**（`aof_rewrite_buf`）。
- 子进程写完新文件后，父进程把重写缓冲区的内容**追加到新文件尾部**，再原子 `rename` 替换旧文件。
- 7.0 起 AOF 变成 **Multi Part AOF**：`base.rdb`（基础快照）+ `incr.aof`（增量）+ `manifest`（清单），重写不再需要双写大缓冲，切换更轻。

#### 四、混合持久化（4.0+，`aof-use-rdb-preamble yes`）

**痛点**：RDB 恢复快但丢得多；AOF 丢得少但恢复慢（几十 GB 重放要几分钟甚至更久）。

**做法**：AOF 重写时，新文件**前半段写成 RDB 二进制格式**（当前全量快照），**后半段继续追加 AOF 命令**（重写开始后的增量）。

**效果**：重启 = 加载 RDB 快照（快）+ 重放少量增量命令（少丢），兼顾两头。

**恢复优先级**：`appendonly yes` 时**只读 AOF 文件**（混合文件里已含 RDB 段），不会再去读 `dump.rdb`；`appendonly no` 时才读 RDB。

#### 五、生产配置建议

```conf
# ---- RDB：保留，用于备份 / 主从全量同步 ----
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb

# ---- AOF：开启，秒级持久化 ----
appendonly yes
appendfsync everysec
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# ---- 混合持久化 ----
aof-use-rdb-preamble yes
```

```bash
# 常用运维命令
redis-cli BGSAVE                # 手动打快照
redis-cli BGREWRITEAOF          # 手动重写 AOF
redis-cli INFO persistence      # 看 rdb_last_bgsave_status / aof_last_write_status
redis-cli CONFIG GET appendfsync
```

**运维要点**

- 单实例内存建议控制在 **10GB 以内**（fork 阻塞与 COW 放大都可控）；务必设 `maxmemory` + `maxmemory-policy`。
- 机器上设置 `vm.overcommit_memory=1`，否则 fork 可能因内存不足失败（`Can't save in background: fork: Cannot allocate memory`）。
- **关闭 THP（Transparent Huge Page，透明大页）**，否则 COW 复制单位从 4KB 变 2MB，延迟抖动明显。
- **主从架构下 RDB 依然重要**：首次全量同步（`PSYNC` 失败走全量）就是 master 生成 RDB 传输给 slave；从库 `repl-diskless-sync yes` 可不落盘直接走网络。
- 冷备别只留在本机：定时把 `dump.rdb` 传到对象存储，避免磁盘损坏时"备份和主库一起没"。

#### 深入理解

- **照片 vs 流水账**：RDB 是"某一刻的完整状态"，AOF 是"到达这个状态的过程"。状态一定比过程小，但过程能精确到最后一步。
- **为什么 `everysec` 是默认**：它在"最多丢 1 秒"和"性能损失可忽略"之间取了平衡点；金融级要求才上 `always`，通常配合本地 SSD。
- **AOF 重写不是读旧文件**：它是**读内存**重新生成命令，所以重写后的文件往往比原文件小得多，甚至可能小于 RDB。
- **持久化 ≠ 高可用**：持久化解决"重启不丢数据"，主从 + 哨兵/集群才解决"机器挂了服务不断"。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| fork 会把内存完整复制一份，所以内存翻倍 | fork 后父子共享物理页，只有**被修改的页**才复制 | COW 是"改了才抄" |
| RDB 会丢数据，所以生产不能用 | RDB 适合备份与全量同步，AOF 负责低丢失，**两者配合** | 一个管灾备，一个管粒度 |
| 开了 AOF 就绝对不丢数据 | `everysec` 最坏丢 1 秒；`no` 可能丢几十秒；磁盘故障照样丢 | 只有 `always` 才接近不丢 |
| AOF 文件一定比 RDB 大 | 重写后 AOF 可能比 RDB 还小；未重写的 AOF 才臃肿 | 大小取决于"有没有重写" |
| AOF 重写期间新命令会丢 | 新命令双写旧缓冲 + 重写缓冲，重写完再补到新文件 | 双写保证不丢 |
| 开了 AOF，重启也会读 RDB | `appendonly yes` 时**只认 AOF**，RDB 不参与恢复 | AOF 优先，RDB 靠边 |

---

### 🔗 关联知识

- **主从复制**：全量同步（RDB 传输）→ 增量同步（`repl_backlog` 环形缓冲区 + `offset`），与持久化共用 fork/COW 机制。
- **哨兵（Sentinel）与 Cluster**：持久化保证单机数据安全，哨兵/集群保证故障自动切换。
- **操作系统**：`fork`、写时复制、页表、`fsync` 与页缓存、THP —— 这门课的"进程与内存管理"直接解释了 RDB 的性能特征。
- **缓存三大问题**：缓存穿透 / 击穿 / 雪崩，属于"缓存使用层"，与持久化是两条不同的问题线。
- **WMS 项目实践**：如果 Redis 只做缓存（数据可从 MySQL 重建），甚至可以关掉持久化；一旦用来存**分布式锁 token、库存预扣、会话**，就必须开 AOF，否则重启后业务状态错乱。


---

## 004. 缓存穿透、缓存击穿、缓存雪崩，到底怎么区分？分别怎么解决？

> **模块**：Redis | **难度**：⭐⭐⭐ | **日期**：2026-11-02

### 📋 题目

这是 REDIS 缓存里最高频的一道题，面试官几乎必问，而且一定会追问"布隆过滤器原理"。

请回答：

1. **缓存穿透 / 击穿 / 雪崩** 三者的**触发条件**分别是什么？用一句话说清三者的区别。
2. 缓存穿透的解决方案有哪几种？**布隆过滤器（Bloom Filter）**的底层原理是什么？为什么它"说不存在就一定不存在，说存在却可能误判"？它能不能删除元素？
3. 缓存击穿的解决方案中，**互斥锁重建** 和 **逻辑过期** 有什么区别？各自适合什么业务？
4. 缓存雪崩除了"给过期时间加随机值"，还有哪些工程手段？
5. 如果面试官追问："你怎么知道哪个是热点 Key？" 你怎么答？
6. 结合你做过的 WMS 系统：**商品详情页查询**、**库存扣减前的库存校验**，这两个场景分别最怕哪一种问题？为什么？

---

### ✍️ 参考答案

**一句话本质：三者都是"请求绕过缓存打到 DB"，区别只在"绕过的原因"——穿透是数据根本不存在（查了个假 ID），击穿是一个热点 Key 刚好过期（一颗炸弹炸到 DB），雪崩是一大批 Key 同时失效或 Redis 整体挂了（全线崩到 DB）。**

```
正常：  请求 → Redis(命中) → 返回
穿透：  请求 → Redis(未命中) → DB(也没有) → 返回 null        ← 每次都要白跑一趟 DB
击穿：  请求 → Redis(热点Key刚过期) → 10000 个请求同时冲进 DB  ← 单点被并发打穿
雪崩：  请求 → Redis(大批Key同时过期 / Redis宕机) → 所有请求冲向 DB  ← 系统性崩溃
```

#### 一、三者对比（先记住这张表）

| 维度 | 缓存穿透（Penetration） | 缓存击穿（Breakdown） | 缓存雪崩（Avalanche） |
|------|------------------------|----------------------|----------------------|
| **谁出问题** | 数据本身**不存在** | **一个**热点 Key | **一大批** Key 或 **整个 Redis** |
| **触发原因** | 恶意攻击 / 非法 ID / 业务 bug | 热点 Key 恰好过期 | 大批 Key 同时过期 / Redis 宕机 / 网络抖动 |
| **DB 压力** | 每次请求都打 DB，量级=攻击量 | 瞬时并发全部打到同一行数据 | 全站请求压到 DB，可能直接压死 |
| **关键词** | 不存在 | 单个热点 + 同一时刻 | 大面积 + 同时 |
| **本质** | 缓存"挡不住"不存在的查询 | 缓存"续不上"热点数据 | 缓存"集体消失" |

> 记忆口诀：**穿透 = 查无此物；击穿 = 一点破面；雪崩 = 全面塌方。**

#### 二、缓存穿透：4 种解法

**1）缓存空值（最常用、最简单）**

查 DB 也没有 → 往 Redis 写一个空值（如 `""` 或特殊标记 `__NULL__`），TTL 设短一点（30~60 秒）。

```java
public Product getProduct(Long id) {
    String key = "product:" + id;
    String cache = redis.get(key);
    if (cache != null) {
        // 命中空值标记，直接返回 null，不再打 DB
        return "__NULL__".equals(cache) ? null : JSON.parseObject(cache, Product.class);
    }
    Product product = productMapper.selectById(id);
    if (product == null) {
        // 关键：空值也要缓存，但 TTL 要短，避免数据后来被创建了却长时间读不到
        redis.setex(key, 60, "__NULL__");
        return null;
    }
    redis.setex(key, 1800 + ThreadLocalRandom.current().nextInt(300), JSON.toJSONString(product));
    return product;
}
```

- 优点：实现零成本，能挡住**重复的**非法 ID 查询。
- 缺点：**挡不住每次 ID 都不一样的攻击**（如 `id=随机数`），还会占用内存（所以 TTL 要短）。

**2）布隆过滤器（Bloom Filter，布隆过滤器）—— 面试必追问**

**原理**：一个长度为 m 的**位数组（bit array）** + k 个**独立的哈希函数**。

- **写入**：元素 x 经过 k 个哈希函数得到 k 个位置，把这 k 位全置 1。
- **查询**：同样算 k 个位置，**只要有一位是 0 → 一定不存在**；**全是 1 → 可能存在**。

为什么不会漏判、却会误判？

| 结论 | 原因 |
|------|------|
| 说不存在 → **一定不存在**（无假阴性） | 如果它存在过，那 k 位必然都被置 1 了，不可能出现 0 |
| 说存在 → **可能误判**（有假阳性） | 这 k 位可能是**别的元素**置 1 的，位被"借"走了 |

- **不支持删除**：删除时把某位置 0，会连带"抹掉"其他共享该位的元素（假阴性出现，这比误判严重得多）。要删除用**计数布隆过滤器**（每位换成计数器）或**布谷鸟过滤器（Cuckoo Filter）**。
- **误判率**：由位数组长度 m、元素个数 n、哈希个数 k 决定，约 `(1 - e^(-kn/m))^k`；工程上 m/n ≈ 10、k ≈ 7 时误判率约 1%。
- **Redis 落地**：用 `Bitmap` 自己实现（`SETBIT` / `GETBIT`），或用 RedisBloom 模块的 `BF.ADD` / `BF.EXISTS`。

```java
// 用 Redis Bitmap 手写一个极简布隆过滤器（面试讲思路足够）
public class RedisBloomFilter {
    private final Jedis jedis;
    private final String key;
    private final int[] seeds = {7, 11, 13, 31, 37, 61, 71}; // 7 个"哈希种子"
    private final int bitmapSize = 1 << 24; // 约 200 万位 ≈ 2MB

    public RedisBloomFilter(Jedis jedis, String key) {
        this.jedis = jedis;
        this.key = key;
    }

    /** 用 hash 扰动模拟多个独立哈希函数，落到不同 offset */
    private long[] offsets(String value) {
        long[] result = new long[seeds.length];
        for (int i = 0; i < seeds.length; i++) {
            int hash = seeds[i];
            for (char c : value.toCharArray()) {
                hash = hash * 31 + c;          // BKDR 风格滚动哈希
            }
            result[i] = Math.abs(hash) % bitmapSize;
        }
        return result;
    }

    public void add(String value) {
        for (long offset : offsets(value)) {
            jedis.setbit(key, offset, true);
        }
    }

    /** false = 一定不存在；true = 可能存在（需再查缓存/DB 确认） */
    public boolean mightContain(String value) {
        for (long offset : offsets(value)) {
            if (!jedis.getbit(key, offset)) {
                return false; // 只要有一位是 0，就一定没写过
            }
        }
        return true;
    }
}
```

> 使用位置：**布隆过滤器放在 Redis 之前**（本地或独立服务），先把非法 ID 挡掉，比"查 Redis 才知道没有"更省一次网络往返。

**3）接口层参数校验 + 限流**

ID ≤ 0、超出 ID 区间、格式非法直接拒绝；对同一 IP/用户做限流。**这是最省成本的一层**，面试说出来很加分。

**4）异步兜底 / 降级**

极端攻击下，直接返回"服务繁忙"或默认值，保护 DB。

#### 三、缓存击穿：互斥锁 vs 逻辑过期

**方案 A：互斥锁重建（强一致，牺牲可用性）**

缓存失效时，只让**一个**线程去查 DB 重建，其他线程自旋/短暂等待。

```java
public Product getWithMutex(Long id) {
    String key = "product:" + id;
    String lockKey = "lock:product:" + id;
    String cache = redis.get(key);
    if (cache != null) return JSON.parseObject(cache, Product.class);

    String token = UUID.randomUUID().toString();
    // SET NX PX：加锁必须"不存在才设 + 设过期"一条命令原子完成
    boolean locked = "OK".equals(redis.set(lockKey, token, "NX", "PX", 3000));
    if (!locked) {
        // 没抢到锁：短暂休眠后重试（或直接返回旧值/降级）
        try { Thread.sleep(50); } catch (InterruptedException ignored) { }
        return getWithMutex(id);   // 递归重试，注意加最大重试次数防止栈过深
    }
    try {
        // double check：可能别人刚重建完
        cache = redis.get(key);
        if (cache != null) return JSON.parseObject(cache, Product.class);
        Product product = productMapper.selectById(id);
        redis.setex(key, 1800, JSON.toJSONString(product));
        return product;
    } finally {
        // 释放锁必须校验是自己的锁，用 Lua 保证"判断 + 删除"原子
        redis.eval("if redis.call('get',KEYS[1])==ARGV[1] then return redis.call('del',KEYS[1]) else return 0 end",
                   Collections.singletonList(lockKey), Collections.singletonList(token));
    }
}
```

- 优点：数据**强一致**，不会读到旧值。
- 缺点：其他线程要**等待**，吞吐下降；锁还有超时/误删/死锁等一堆坑。

**方案 B：逻辑过期（高可用，牺牲一致性）**

Key **永不设置 TTL**（物理上不过期），value 里带一个 `expireTime` 字段；发现逻辑过期后，**当前线程返回旧值**，同时**异步开一个线程重建**。

```java
public Product getWithLogicalExpire(Long id) {
    String key = "product:" + id;
    String json = redis.get(key);
    if (json == null) {                 // 冷启动，走互斥锁兜底
        return getWithMutex(id);
    }
    CacheData<Product> data = JSON.parseObject(json, new TypeReference<CacheData<Product>>() {});
    if (data.getExpireTime() > System.currentTimeMillis()) {
        return data.getData();          // 未逻辑过期，直接返回
    }
    // 已逻辑过期：尝试拿锁异步重建，拿不到就直接返回旧数据（不阻塞用户）
    String lockKey = "lock:product:" + id;
    if (redis.set(lockKey, "1", "NX", "PX", 3000)) {
        CACHE_REBUILD_POOL.execute(() -> {
            try {
                Product fresh = productMapper.selectById(id);
                CacheData<Product> newData = new CacheData<>(fresh,
                        System.currentTimeMillis() + 1800_000L);
                redis.set(key, JSON.toJSONString(newData));   // 不设 TTL
            } finally {
                redis.del(lockKey);
            }
        });
    }
    return data.getData();              // 关键：返回旧值，绝不阻塞
}
```

| 对比项 | 互斥锁 | 逻辑过期 |
|--------|--------|---------|
| 一致性 | **强**（读到的一定是最新） | **弱**（重建期间读到旧值） |
| 可用性/吞吐 | 低（线程阻塞等待） | **高**（永不阻塞用户线程） |
| 实现复杂度 | 低 | 中（要包装 value、维护异步线程池） |
| 适合场景 | 商品库存、金额、权限等**不能读旧**的数据 | 商品详情、文章内容、榜单等**可容忍短暂旧值** |

**其他手段**：热点 Key **预热 + 永不过期**（如秒杀商品）、后台定时刷新、本地缓存兜底（Caffeine + Redis 二级缓存）。

#### 四、缓存雪崩：5 层防线

1. **过期时间加随机抖动**（最基础）
   ```java
   // 固定 1800 秒 → 1800 + [0, 300) 秒，把过期时间"打散"
   int ttl = 1800 + ThreadLocalRandom.current().nextInt(300);
   redis.setex(key, ttl, value);
   ```
2. **Redis 高可用**：主从 + 哨兵（Sentinel）或 **Cluster 集群**，避免单点宕机导致全站无缓存。
3. **多级缓存**：本地缓存（Caffeine / Guava）+ Redis，Redis 挂了本地还能挡一阵；本地缓存要设容量上限和短 TTL。
4. **熔断 + 降级 + 限流**：Sentinel / Resilience4j 对 DB 侧做并发限制（信号量/线程池隔离），超过阈值直接返回兜底数据，**宁可降级不可压垮 DB**。
5. **缓存预热**：上线/重启前用脚本把热点数据灌入 Redis，避免"冷启动瞬间全部打到 DB"。

> 还有一条隐蔽的雪崩：**Big Key 删除**（`DEL` 一个百万元素的 Hash）也会阻塞单线程 Redis → 用 `UNLINK` 异步删除 / `HSCAN` 分批删。

#### 五、怎么发现热点 Key？

| 手段 | 说明 |
|------|------|
| `redis-cli --hotkeys` | 基于 **LFU** 淘汰策略统计访问频率，需 `maxmemory-policy allkeys-lfu/volatile-lfu` |
| `MONITOR` | 实时打印所有命令，**生产禁用**（严重拖慢性能，仅短时排障） |
| `redis-cli --bigkeys` / `MEMORY USAGE` | 找大 Key（大 Key ≠ 热 Key，但都危险） |
| 客户端埋点 / 代理层统计 | 在网关或 Redis 代理（如 Codis、Twemproxy）统计 key 访问 QPS，最准也最常用 |
| 业务侧预判 | 秒杀商品、首页 Banner、爆款 SKU 提前人工标记，做**预热 + 永不过期 + 本地缓存** |

#### 六、落到 WMS 场景

| 场景 | 最怕什么 | 原因与对策 |
|------|---------|-----------|
| **商品/物料详情查询** | **缓存击穿** | 首页或扫码高频访问同一个 SKU，一旦过期，瞬时并发重建。用**逻辑过期 + 本地缓存**，允许短暂旧值 |
| **库存校验（下单前查库存）** | **缓存穿透 + 一致性问题** | 用户可构造不存在的 SKU ID 刷接口 → 布隆过滤器 + 参数校验；更重要的是库存**不能用"过期重建"**，一旦读到旧库存会导致超卖，必须走**互斥锁/直接查 DB + 乐观锁/Redis 预扣** |
| **仓库列表、字典数据** | **缓存雪崩** | 大量基础数据同一批加载、TTL 相同 → 加随机抖动 + 定时全量刷新 |

> 一句话回答第 6 问：**详情页怕击穿（要可用性，逻辑过期）；库存怕不一致（要准确性，宁可查库或加锁），且库存类数据不该做纯缓存读，应该用"Redis 预扣 + DB 最终一致"。**

#### 深入理解

把 Redis 想成**图书馆前台的一排常用书架**，DB 是**地下书库**：

- **穿透** = 有人反复来借一本**根本不存在**的书，前台每次都得跑去地下确认 → 解法是**在前台放一张"本馆没有"清单**（空值缓存）或**门口先查总目录**（布隆过滤器）。
- **击穿** = 最抢手的那本书被还回书库了（过期），几十个人同时要 → 解法是**只让一个人下去拿**（互斥锁），或者**先给复印件顶着**（逻辑过期返回旧值）。
- **雪崩** = 一整排书架的书**约定同一天到期**，或者**前台停电了** → 解法是**到期日错开**（随机 TTL）、**多设几个前台**（集群）、**手边留几本**（本地缓存）、**人太多就限流**（熔断降级）。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 穿透和击穿是一回事 | 穿透是"数据不存在"，击穿是"数据存在但缓存刚失效" | 穿透查无此物，击穿一key被围殴 |
| 布隆过滤器能 100% 判断存在 | 只能保证"不存在一定不存在"，"存在"可能误判 | 它是个"排除器"，不是"确认器" |
| 布隆过滤器可以随便删元素 | 位是共享的，删除会污染其他元素（产生假阴性） | 要删用计数布隆 / 布谷鸟过滤器 |
| 缓存空值可以设很长 TTL | 数据后来真被创建了，长 TTL 会让它长时间查不到 | 空值 TTL 要短（30~60 秒） |
| 击穿一律用互斥锁 | 库存/金额要锁，详情页/文章用逻辑过期更划算 | 要一致性用锁，要吞吐用逻辑过期 |
| 雪崩只是"过期时间加随机" | 随机值只解决"同时过期"，Redis 宕机要靠集群 + 多级缓存 + 熔断 | 随机治"过期同步"，治不了"机器挂" |
| `MONITOR` 可以线上找热点 Key | 会严重拖慢 Redis，生产禁用，用 `--hotkeys` 或代理层统计 | MONITOR 是排障手术刀，不是日常工具 |
| 缓存击穿只影响性能不影响正确性 | 重建期间若读旧库存 → **超卖**，是数据正确性问题 | 库存场景必须强一致 |

---

### 🔗 关联知识

- **布隆过滤器 → Redis Bitmap / HyperLogLog**：都是"用位与概率换内存"的思路；分布式限流、爬虫 URL 去重都用它。
- **分布式锁**：击穿的互斥锁重建，本质就是 Redis 分布式锁（`SET NX PX` + Lua 释放）→ 后续必考题：锁超时、误删、Redisson 看门狗、RedLock。
- **多级缓存**：Caffeine 的 W-TinyLFU 淘汰算法，与 Redis 的 LRU/LFU 淘汰策略可对照理解。
- **缓存与数据库一致性**：穿透/击穿/雪崩解决"读"的问题；**先删缓存还是先更新 DB、延迟双删、Canal 订阅 binlog** 解决"写"的问题 → 下一题。
- **限流/熔断**：Sentinel 的信号量隔离、滑动窗口限流，与微服务模块的熔断降级是同一套体系。
- **MySQL 模块联动**：雪崩最终考验 DB——索引是否命中、连接池是否够大，DB 扛不住的根因常在慢 SQL。
- **WMS 项目实践**：库存预扣用 `Lua + Redis` 保证原子性，缓存只做"展示层加速"，**永远不要把 Redis 当唯一数据源**。


---

## 005. 缓存和数据库怎么保证一致性？先删缓存还是先更新 DB？延迟双删真的靠谱吗？

> **模块**：Redis | **难度**：⭐⭐⭐ | **日期**：2026-11-02

### 📋 题目

上一题解决了"读"的问题（穿透/击穿/雪崩），这一题解决"写"的问题——**缓存和 DB 双写时的数据一致性**，这是面试官区分"会背八股"和"真做过项目"的分水岭。

请回答：

1. 缓存更新有几种套路？为什么**主流是"删除缓存"而不是"更新缓存"**？
2. 常见的四种双写顺序，**哪一种相对最安全**？它仍然会出问题吗？请描述**出问题的那个时间线**（谁先读、谁后写）。
3. **延迟双删（Delayed Double Delete）** 的原理是什么？延迟多久合适？它为什么**不能保证强一致**？
4. 删除缓存失败了怎么办？（缓存击穿的互斥锁那套能用在这儿吗？）
5. **Canal 订阅 binlog** 异步删缓存的方案怎么做的？它比延迟双删强在哪、弱在哪？
6. 如果业务就是要求**强一致**（比如价格、权限），你怎么办？
7. 结合你的 WMS：**商品价格修改**、**库存扣减**，分别该怎么处理？

---

### ✍️ 参考答案

**一句话本质：缓存一致性没有"银弹"，本质是一场"在两个存储之间无法用一次事务同时写完"的取舍——工业界默认目标是"最终一致 + 不一致窗口尽量短"，只有极少数场景才值得付出强一致的性能代价。**

#### 一、四种双写顺序（先给结论）

| 顺序 | 一致性 | 问题 |
|------|--------|------|
| ① 先删缓存，再更新 DB | ❌ **差** | 删除后、DB 更新前，读请求读到**旧值并回填缓存**，脏数据会一直留到过期 |
| ② 先更新 DB，再删缓存（**Cache Aside**，推荐） | ✅ **相对最优** | 只在"缓存恰好失效 + 读请求比写请求慢回填"的极小窗口出错 |
| ③ 先更新 DB，再更新缓存 | ❌ 差 | 并发更新时**后写的先执行完**，缓存留下旧值；且大量无效写 |
| ④ 先删缓存，再更新 DB，再删一次（**延迟双删**） | ⚠️ 改善 | 降低①的脏数据窗口，但延迟时间难估、第二次删除可能失败 |

> **结论：优先用 ②（Cache Aside），并对删除失败做重试补偿；对一致性要求高的数据再叠加延迟双删或 binlog 订阅。**
> 注意：这里说的"先更新 DB 再删缓存"是指**删除**，不是"更新"，因为删除是**幂等 + 懒加载**的。

#### 二、为什么是"删除缓存"而不是"更新缓存"

| 理由 | 说明 |
|------|------|
| **懒加载，避免无效计算** | 更新缓存的值可能**根本没人读**（写多读少、冷数据），白白消耗 CPU 和内存 |
| **避免并发写乱序** | 两个线程分别写 100 和 200，若 A 先更新 DB、B 后更新 DB，但 B 先写缓存，缓存就永久停在 200 之前的错值。删除则天然幂等 |
| **避免复杂计算浪费** | 缓存值常是聚合结果（多表 JOIN、排行榜计算），为一次写就算一遍代价过高 |
| **删除更简单、更不容易错** | 删除只是一条 `DEL`，不需要构造完整对象 |

#### 三、② 依然会出问题的时间线（**面试必须能画出来**）

缓存模式是 **Cache Aside（旁路缓存）**：读的时候先读缓存，未命中读 DB 并回填。

```
时间   线程A（读请求：查商品价格）        线程B（写请求：改价格 100 → 200）
t1                                      更新 DB：price = 200 ✅
t2                                      删除缓存 key ✅
t3    读缓存 → 未命中
t4    读 DB → 读到 200（正确）
      ...但更糟的情况是下面👇
```

真正的脏数据时间线是这一种（**缓存先失效 + 读请求慢**）：

```
时间   线程A（读）                          线程B（写）
t1    读缓存 → 未命中（缓存刚好过期）
t2    读 DB → 读到旧值 100
t3                                        更新 DB：price = 200 ✅
t4                                        删除缓存 key ✅（此时缓存本来是空的，删了个寂寞）
t5    把旧值 100 写回缓存 ❌                 ← 脏数据诞生，且会活到 TTL 过期
```

- **为什么概率低**：要求"缓存恰好失效"+"写请求插在读 DB 与写缓存之间"，通常需要 DB 读比写慢（如复杂查询、主从延迟）。
- **为什么危害大**：脏数据不是几毫秒，而是**整个 TTL 周期**（可能几十分钟），业务上就是"改了价格用户看到旧价"。

#### 四、延迟双删（Delayed Double Delete）

**原理**：写请求 = ① 删除缓存 → ② 更新 DB → ③ **延迟 N 毫秒后再删一次缓存**。第二次删除负责"清掉窗口期内被别人回填的脏值"。

```java
public void updatePrice(Long skuId, BigDecimal newPrice) {
    String key = "sku:price:" + skuId;
    // 第一次删：让读请求立刻穿透到 DB（尽量拿新值）
    redis.del(key);
    // 更新 DB（带事务/乐观锁版本号）
    skuMapper.updatePrice(skuId, newPrice);
    // 第二次删：延迟执行，清掉窗口期内被回填的旧值
    DELAY_SCHEDULER.schedule(() -> {
        try {
            redis.del(key);
        } catch (Exception e) {
            // 删失败 → 落库/MQ 重试，不能只打日志
            retryQueue.add(key);
        }
    }, 800, TimeUnit.MILLISECONDS);
}
```

**延迟多久？**
经验公式：`延迟 > 一次"读请求"的最长耗时 + 主从复制延迟`，常见取 **500ms ~ 1s**，读写分离 + 跨机房时要到秒级。

**为什么不能保证强一致（面试重点，答出 2 条就够）**
1. **延迟时间靠猜**：业务耗时不确定（慢 SQL、GC、网络抖动），延迟给小了盖不住，给大了用户体验差。
2. **第二次删除也可能失败**：网络抖动、Redis 主从切换，脏值照样留下。
3. **多实例/多级缓存更难**：本地缓存（Caffeine）不受这个 `DEL` 影响，各实例本地缓存各自脏。
4. **本质仍是异步**：`schedule` 用的是内存线程池，**服务重启就丢任务**。

> 所以延迟双删是"降低概率"，不是"消除问题"。**能保证强一致的场景本来就不该靠它。**

#### 五、删除失败怎么办：可靠补偿

| 方案 | 做法 | 评价 |
|------|------|------|
| **重试队列 + 有限次重试** | 删除失败写入 MQ / Redis List / 本地 `retry` 表，后台重试 | 简单，生产常用 |
| **binlog 订阅（Canal）** | 见下节 | 最可靠，业务代码零侵入 |
| **定时对账** | 每天/每小时扫"最近变更的数据"，比对缓存与 DB | 兜底，成本高但能发现长尾问题 |

**能不能用互斥锁（击穿那套）？** 不能直接套。互斥锁解决的是"并发重建"，而一致性问题的根源是**写与读的时序**；给读加锁会让所有读串行化，吞吐断崖式下降。真正的加锁方案是"**读写都加分布式锁**"（见第六节），代价极高。

#### 六、Canal 订阅 binlog（生产级方案）

**核心思想**：把"删缓存"从业务代码里剥离，改成**监听数据库变更事件**。

```
业务代码：只写 DB，完全不碰缓存
   ↓
MySQL binlog（row 模式）
   ↓  （Canal 伪装成 MySQL 从库，发 dump 协议拉 binlog）
Canal Server → 解析出 (库.表, 主键, 变更前后值)
   ↓
MQ（Kafka/RocketMQ，保证有序 + 可重放）
   ↓
缓存清理消费者 → DEL / 更新对应 key
```

```java
// 消费者伪代码：只关心"这张表哪行变了"，与业务代码彻底解耦
@RocketMQMessageListener(topic = "binlog-sku", consumerGroup = "cache-evict")
public class SkuCacheEvictListener implements RocketMQListener<BinlogEvent> {
    @Override
    public void onMessage(BinlogEvent event) {
        if (!"sku".equals(event.getTable())) return;
        String key = "sku:" + event.getPk();
        // 按同一主键顺序消费（顺序消息），避免"删了又被旧事件重建"
        redis.del(key);
        localCache.invalidate(key);          // 顺手清本地缓存
    }
}
```

| 对比项 | 延迟双删 | Canal + MQ |
|--------|---------|-----------|
| 一致性强度 | 弱（概率低但仍会脏） | 较强（窗口 = binlog 到消费的延迟，通常 ms 级） |
| 业务侵入 | 每个写方法都要加代码 | **零侵入**，只写 DB |
| 可靠性 | 服务重启丢任务 | binlog 有 offset，**可重放、可回溯** |
| 成本 | 极低 | 高（要部署 Canal、MQ、监控） |
| 缺点 | 时间靠猜 | 架构复杂；**主从延迟 / MQ 积压** 时延迟上升；DDL、大事务会放大延迟 |

> 加分回答：Canal 消费要**幂等 + 顺序**；遇到 MQ 积压时要监控"binlog 位点延迟"，否则缓存会在几分钟内持续是脏的。

#### 七、真要强一致怎么办？

| 手段 | 说明 | 代价 |
|------|------|------|
| **读写都加分布式锁** | 同一 key 的读写串行化，`RLock` 按 key 粒度加锁 | 吞吐大降，只适合低频高价值数据 |
| **只写 DB，不写缓存（读时直查）** | 价格、权限、账户余额这类数据干脆不进缓存，或用"短 TTL（1~5s）+ 本地不缓存" | DB 压力大，但最简单可靠 |
| **版本号/CAS 校验** | value 里带 `version`，回填时 `SET` 前比对版本，低了就丢弃 | 实现复杂，只能减少不能根除 |
| **单一数据源 + 事件驱动** | 以 DB 为唯一真相，缓存只做"展示加速"，接受秒级不一致 | 需要业务接受"短暂旧值" |
| **分布式事务（2PC / Seata）** | 理论上可强一致，但**跨 Redis 和 MySQL 的 XA 基本没人用** | 性能灾难 |

> 一句实话：**"缓存 + DB 强一致"在工程上是个伪命题**，能做到的是"最终一致 + 不一致窗口 < 业务可容忍阈值"。面试时说这句话，比硬背方案更有分量。

#### 八、落到 WMS 场景

| 场景 | 方案 | 理由 |
|------|------|------|
| **商品价格 / 物料基础信息修改** | Cache Aside（先更 DB 再删缓存）+ Canal 兜底 + 短 TTL | 变更低频、读高频；短暂旧价可接受（下单时以 DB 为准二次校验） |
| **库存扣减** | ❌ **不走"缓存一致性"这套** | 库存是**写多 + 强约束**：用 `Redis 预扣（Lua 原子 DECRBY + 库存判断）` → 异步落 DB（`update ... where stock >= n` 乐观扣减）→ 失败回滚 Redis。缓存只是"预扣账本"，DB 是最终真相 |
| **仓库/库位/字典** | 应用启动预热 + 变更发事件清缓存 | 变更极少，可以"重启即刷新"，甚至可以只走本地缓存 |

**库存为什么不能用"删缓存 + 查 DB 回填"**：回填的是"某一刻的库存"，而库存会连续变化，缓存里永远可能是过期快照 → 直接用 Redis 做**原子预扣**（`Lua` 脚本里判断 + 扣减），把"缓存"变成"账本"，问题性质就变了。

#### 代码示例：生产可用的 Cache Aside 模板

```java
public class ProductCacheService {

    private final RedisTemplate<String, String> redis;
    private final ProductMapper mapper;

    /** 读：Cache Aside + 空值缓存（防穿透）+ 随机 TTL（防雪崩） */
    public Product get(Long id) {
        String key = "product:" + id;
        String cached = redis.opsForValue().get(key);
        if (cached != null) {
            return "__NULL__".equals(cached) ? null : JSON.parseObject(cached, Product.class);
        }
        Product p = mapper.selectById(id);
        if (p == null) {
            redis.opsForValue().set(key, "__NULL__", Duration.ofSeconds(60));
            return null;
        }
        redis.opsForValue().set(key, JSON.toJSONString(p),
                Duration.ofSeconds(1800 + ThreadLocalRandom.current().nextInt(300)));
        return p;
    }

    /** 写：先更新 DB（带版本号防并发覆盖），再删缓存，失败进重试队列 */
    public void update(Product p) {
        String key = "product:" + p.getId();
        int rows = mapper.updateWithVersion(p);   // UPDATE ... WHERE id=? AND version=?
        if (rows == 0) {
            throw new OptimisticLockException("数据已被修改，请刷新重试");
        }
        try {
            redis.delete(key);
        } catch (Exception e) {
            retryQueue.add(key);                  // 落库/MQ，后台重试 + 告警
        }
    }
}
```

```sql
-- 版本号乐观锁，避免并发写互相覆盖（与缓存一起构成"双保险"）
UPDATE product
   SET price = #{price}, version = version + 1
 WHERE id = #{id} AND version = #{version};
```

#### 深入理解

把缓存和 DB 想成 **"速记本"和"正式档案"**：

- **读**：先翻速记本，没有就去档案室抄一份到速记本（回填）。
- **写**：改档案，**并把速记本那一页撕掉**（不是重抄一遍——重抄可能抄到旧的）。
- **不一致的根源**：有人正在抄的时候你改了档案，他抄完一页放回速记本 → 速记本上是旧内容。**延迟双删**就是"过一会儿再去撕一次那一页"；**Canal** 是"档案室装了监控，档案一改就自动通知去撕"。
- **强一致的极限**：想让"抄写"和"修改"绝对互斥，只能**让抄写的人先锁住档案柜**（分布式锁），代价就是排队。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 先更新 DB 再删缓存就绝对一致 | 仍有"缓存失效 + 读回填旧值"的极小窗口 | 概率低 ≠ 不存在 |
| 应该"更新缓存"而不是删除 | 更新有并发乱序 + 无效计算问题，删除才幂等 | 删除是懒加载，更新是硬算 |
| 延迟双删能保证强一致 | 延迟靠猜、二次删可能失败、本地缓存管不了 | 它只是降概率 |
| 延迟双删的延迟随便设 500ms 就行 | 要 > 读请求耗时 + 主从复制延迟，读写分离要高得多 | 延迟要覆盖"最慢的读" |
| 删除缓存失败打个日志就行 | 必须**重试 + 告警 + 对账**，否则脏数据留到 TTL 到期 | 日志不解决一致性 |
| Canal 是"同步双写"，会拖慢写入 | 它是**异步订阅 binlog**，业务写入不受影响 | 异步解耦，不阻塞业务 |
| 用击穿的互斥锁就能解决写一致性问题 | 锁解决并发重建，不解决读写时序；硬解要用"读写都加锁" | 锁的是重建，不是顺序 |
| 库存也照搬"删缓存 + 回填" | 库存要**原子预扣 + DB 最终一致**，缓存当账本用 | 库存不是查询缓存，是计数器 |
| 跨 Redis/MySQL 能用分布式事务做到强一致 | 实践上几乎没人用 XA 跨存储，性能不可接受 | 强一致是伪命题，最终一致才是答案 |

---

### 🔗 关联知识

- **缓存三大问题（第 004 题）**：那题解决"读穿"，这题解决"写脏"，两者合起来才是完整的缓存架构。
- **MySQL binlog**：`row` / `statement` / `mixed` 三种格式，Canal 依赖 `row` 格式；binlog 也是主从复制的数据源 → 与数据库模块的"复制原理"直接相连。
- **MySQL 事务隔离级别**：RR 下的 MVCC 让"读"能看到快照，这正是"读请求读到旧值"的数据库侧原因。
- **分布式锁 / Redisson**：真要"读写加锁"时的落地工具，注意看门狗续期与 RedLock 的争议。
- **消息队列**：Canal → MQ → 消费者的链路涉及**顺序消息、幂等消费、消息积压**，下一模块（消息队列）会系统考。
- **WMS 项目实践**：JeecgBoot 里 `@Cacheable` / `RedisCacheManager` 默认就是 Cache Aside 语义；库存扣减建议用 `Redis + Lua`，DB 侧用 `stock >= n` 条件更新兜底，配合对账任务修正。
- **对账思维**：任何"最终一致"方案都必须有**对账/补偿**，否则不一致会悄悄累积——这也是支付、库存系统的通用范式。


---
