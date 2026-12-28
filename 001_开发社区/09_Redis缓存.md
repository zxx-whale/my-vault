# Redis缓存

> 缓存设计、持久化、集群、性能调优
> 共 20 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 168：缓存穿透 —— 空值缓存 + 布隆过滤器双挡板]]
- [[#窍门 169：缓存击穿 —— 热点 Key 过期那一秒，别让 5 万请求一起冲库]]
- [[#窍门 170：缓存雪崩 —— TTL 打散 5 分钟，救回一个凌晨的 P0]]
- [[#窍门 171：大 Key —— DEL 一个 200 万字段的 Hash，Redis 卡了 2 秒]]
- [[#窍门 172：热 Key —— 一个 key 打满一个节点，其他 5 个节点在睡觉]]
- [[#窍门 173：分布式锁 —— 业务跑了 40 秒，把别人的锁删了，超卖了 300 单]]
- [[#窍门 174：双写一致性 —— 先删缓存再改库，缓存脏了一整天没人发现]]
- [[#窍门 175：序列化 —— redis-cli 里全是乱码，取出来还报 LinkedHashMap 不能转 User]]
- [[#窍门 176：Spring Cache —— @Cacheable 写了却一次都没生效，因为是自己调自己]]
- [[#窍门 177：KEYS * —— 运维一条清理命令，把全站接口卡了 3 秒]]
- [[#窍门 178：凌晨 2 点 P99 从 8ms 飙到 300ms —— RDB fork 的毛刺]]
- [[#窍门 179：宕机重启后少了 2 秒订单 —— appendfsync 的三档取舍]]
- [[#窍门 180：AOF 文件 3 天涨到 40G，把磁盘写满 —— 重写触发是「双条件」]]
- [[#窍门 181：bgsave 期间容器被 OOMKilled —— copy-on-write 会吃掉一倍内存]]
- [[#窍门 182：网络抖了一下，从库开始全量同步 —— repl-backlog-size 默认只有 1MB]]
- [[#窍门 183：哨兵切主之后，旧主库的 300 条写入凭空消失 —— 脑裂]]
- [[#窍门 184：上线分片后一直报 CROSSSLOT —— MOVED / ASK / hash tag 三件事]]
- [[#窍门 185：集群「假死」30 秒自动切主 —— cluster-node-timeout 调反了]]
- [[#窍门 186：内存 5G 用满但 key 只有 3G —— 碎片率 1.8 怎么治]]
- [[#窍门 187：到底是 Redis 慢还是网络慢 —— 四层定位法]]

---

## 窍门 168：缓存穿透 —— 空值缓存 + 布隆过滤器双挡板

**📍 场景还原**
一个 Spring Boot 商品/用户中心项目，`GET /api/user/{id}` 接口 P99 从 50ms 涨到 5s，MySQL CPU 打满 100%，但 Redis 的 QPS 和命中率都没什么变化。查 access log 发现同一个 `user_id=99999999` 每秒被请求上千次 —— 爬虫在拿随机 ID 扫接口。

**🔍 问题定位**
顺着一次请求看链路：

```
GET /api/user/99999999
  → Redis GET user:99999999   → miss（这个 key 压根不存在）
  → SELECT * FROM user WHERE id=99999999 → null
  → 直接 return null（没有回填任何东西）
  → 下一次同样的请求，还是 miss，还是查库
```

关键点：**缓存和数据库里都没有这条数据，所以缓存永远不可能被"填上"**，命中率恒为 0，接口 QPS 等于 DB QPS。这就是缓存穿透 —— 它跟"数据存在但缓存没了"（击穿）是两回事。

**💡 解决方案**
两道挡板叠加：先布隆过滤器挡掉 100% 不存在的 ID，再用短 TTL 空值缓存兜住误判和突发。

```
请求 ──► ┌──────────────┐  不存在(100%确定) ──► 直接返回 null
         │ 布隆过滤器    │
         └──────┬───────┘
                │ 可能存在（有误判）
                ▼
         ┌──────────────┐  命中 ──► 返回（可能是空值占位符）
         │ Redis 缓存    │
         └──────┬───────┘
                │ miss
                ▼
         ┌──────────────┐  null ──► 写空值占位符 TTL=60s
         │   MySQL      │
         └──────────────┘
```

```java
private static final String EMPTY_FLAG = "__EMPTY__";   // 哨兵值，不能用 null

public User getUser(Long id) {
    String key = "user:" + id;

    // ① 布隆过滤器：说不存在就一定不存在，直接短路
    if (!bloom.mightContain("user_id_bf", String.valueOf(id))) {
        return null;
    }

    // ② 缓存：注意区分"key 不存在"和"缓存的是空值"
    String cached = redis.opsForValue().get(key);
    if (EMPTY_FLAG.equals(cached)) {
        return null;                 // 命中空值缓存，不打 DB
    }
    if (cached != null) {
        return JSON.parseObject(cached, User.class);
    }

    // ③ 回源
    User user = userMapper.selectById(id);
    if (user == null) {
        redis.opsForValue().set(key, EMPTY_FLAG, Duration.ofSeconds(60)); // 短 TTL
        return null;
    }
    redis.opsForValue().set(key, JSON.toJSONString(user), Duration.ofMinutes(30));
    return user;
}
```

| 方案 | 挡住什么 | 代价 |
|---|---|---|
| 只加空值缓存 | 重复查询同一个不存在的 ID（80% 场景够用） | 每个非法 ID 占一个 key，海量随机 ID 会撑爆内存 |
| 只加布隆过滤器 | 海量随机 ID 扫描 | 有误判率、不支持删除 |
| 两者叠加 ✓ | 随机攻击 + 重复穿透 | 需维护过滤器数据同步 |

**🧠 记忆锚点**
下次看到"接口 RT 飙升但缓存命中率没降、DB 里查出来是 null"，就想到**空值缓存 + 布隆过滤器**这道双挡板。

**⚠️ 踩坑提醒**
- 空值 TTL 千万别设得和正常数据一样长（有人设 24 小时），用户刚注册就被空值挡住，报"用户不存在"的诡异 bug。
- 布隆过滤器**不支持删除**：用户注销后 ID 仍在过滤器里，只是"可能误判为存在"，不会造成错误，但要注意定期重建。
- 用 `null` 直接写缓存，很多客户端会直接抛异常或静默失败，必须用哨兵对象/字符串。

**难度标签**：⭐⭐ 进阶
**来源**：[掘金 - Redis 缓存三大坑：穿透、击穿、雪崩怎么破？7 种实战方案](https://juejin.cn/post/7677786141592518671)、[小林coding - 什么是缓存雪崩、击穿、穿透](https://www.xiaolincoding.com/redis/cluster/cache_problem.html)

---


---

## 窍门 169：缓存击穿 —— 热点 Key 过期那一秒，别让 5 万请求一起冲库

**📍 场景还原**
某明星上了热搜，商品详情页 QPS 从 2000 飙到 5 万。刚好这条商品缓存的 TTL 到期（或被 LRU 淘汰），**一瞬间** 5 万个请求同时发现缓存 miss，全部去查 MySQL，DB 连接池 3 秒打满，接口全线超时，前端白屏。整个过程不到 10 秒，但报警电话已经响了。

**🔍 问题定位**
看监控时间轴，问题极其典型：

```
T=0.000s   热点 key 过期
T=0.001s   50000 个请求同时 miss ──► 50000 条 SELECT 打到 MySQL
T=3.000s   连接池耗尽，acquire timeout
```

本质是**没有"只放一个请求去回源"的闸门**。缓存击穿（Hotspot Invalid）针对的是**单个热点 key**，和"一批 key 同时过期"的雪崩要区分开。

**💡 解决方案**
两种主流思路，选择取决于业务能不能容忍短暂脏读：

```
方案 A：互斥锁（强一致，牺牲可用性）
  50000 请求 ──► 抢锁 ──► 1 个成功 ──► 查 DB 回填
                    └──► 49999 个 sleep 50ms 后重试读缓存

方案 B：逻辑过期（高可用，牺牲一致性）✓ 推荐给秒杀/热点
  50000 请求 ──► 全部立即返回旧数据（快）
                    └──► 1 个抢到锁的线程异步刷新
```

```java
// 方案 B：逻辑过期 —— key 不设 TTL，过期时间写在 value 里
@Data
public class CachedGoods {
    private Goods data;
    private long expireAt;          // 逻辑过期时间戳
}

public Goods getGoods(Long id) {
    String key = "goods:" + id;
    CachedGoods cached = JSON.parseObject(redis.opsForValue().get(key), CachedGoods.class);
    if (cached == null) {                       // 冷启动：直接回源（配合预热）
        return loadAndCache(id);
    }
    if (cached.getExpireAt() > System.currentTimeMillis()) {
        return cached.getData();                // 未过期
    }
    // 已逻辑过期：只让一个线程异步刷新，其余线程直接返回旧值
    if (Boolean.TRUE.equals(redis.opsForValue()
            .setIfAbsent("lock:goods:" + id, "1", Duration.ofSeconds(5)))) {
        asyncExecutor.execute(() -> {
            try { loadAndCache(id); }               // 刷新缓存
            finally { redis.delete("lock:goods:" + id); }
        });
    }
    return cached.getData();                    // 关键：不阻塞，返回旧数据
}
```

| 对比 | 互斥锁 | 逻辑过期 |
|---|---|---|
| 用户等待 | 可能阻塞几十~几百 ms | 0（直接返回旧值） |
| 数据新鲜度 | 强一致 | 短暂不一致（刷新间隔内） |
| 适用 | 价格、库存等敏感数据 | 商品详情、榜单、文章 |

**🧠 记忆锚点**
下次遇到"热点数据一过期 DB 就被打穿"，就想到**逻辑过期 + 异步刷新（宁可读旧，也不让 DB 死）**。

**⚠️ 踩坑提醒**
- 互斥锁里写 `Thread.sleep(50)` 然后**递归**调用自己，高并发下会疯狂创建线程 + 栈溢出，必须改成有上限的循环重试。
- 锁的过期时间必须**大于**"查 DB + 回填缓存"的耗时，否则锁提前释放，多个线程一起回填，脏数据互相覆盖。
- 逻辑过期方案必须配合**缓存预热**：key 不存在时没有旧值可返回，冷启动照样打穿。

**难度标签**：⭐⭐ 进阶
**来源**：[掘金 - Redis 缓存三大坑（缓存击穿章节）](https://juejin.cn/post/7677786141592518671)、[知乎 - Redis 缓存三大问题实战](https://zhuanlan.zhihu.com/p/1989621741593589177)

---


---

## 窍门 170：缓存雪崩 —— TTL 打散 5 分钟，救回一个凌晨的 P0

**📍 场景还原**
凌晨 0 点，运营跑了个批量任务，把 30 万条商品数据一次性预热进 Redis，统一 `setex(key, 7200, value)`。两小时后（凌晨 2 点整），这 30 万个 key **在同一秒集体过期**，首页和列表页全部 miss，MySQL QPS 从 800 飙到 6 万，直接被拖死。值班同学只看到"Redis 没挂，但 DB 挂了"。

**🔍 问题定位**
`TTL` 全部相同 → 过期时间点全部重合 → 失效流量在同一秒叠加。这和击穿的区别在于**规模**：击穿是一个 key，雪崩是一批 key（或整个 Redis 集群宕机）。

```
批量预热 30w key，TTL 都是 7200s
        │
        ▼
┌─────────────────────────────────────────┐
│ 02:00:00  ████████████████████████ 30w  │  ← 全部同时过期
└─────────────────────────────────────────┘
                DB 瞬间被打穿

打散后（TTL = 7200 + random(0, 300)）
┌─────────────────────────────────────────┐
│ 02:00 ~ 02:05  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │  ← 摊平到 5 分钟
└─────────────────────────────────────────┘
```

**💡 解决方案**
三层防御，成本从低到高：

```java
// ① 最小改动：TTL 加随机抖动
long ttl = baseSeconds + ThreadLocalRandom.current().nextLong(0, 300);
redis.opsForValue().set(key, value, Duration.ofSeconds(ttl));

// ② 多级缓存：Caffeine 本地缓存挡在前面（L1 200ms~2s，L2 Redis）
@Cacheable(cacheNames = "goods", cacheManager = "caffeineCacheManager")
public Goods getGoods(Long id) { ... }

// ③ 兜底：Sentinel 对 DB 访问限流 + 降级返回默认值/静态页
@SentinelResource(value = "goodsQuery", blockHandler = "fallback")
public Goods query(Long id) { ... }
public Goods fallback(Long id, BlockException e) {
    return Goods.defaultInstance();     // 宁可给兜底数据，也别让 DB 死
}
```

| 防御层 | 作用 | 关键配置 |
|---|---|---|
| TTL 随机抖动 | 摊平过期时间点 | 抖动范围取基础 TTL 的 5%~10% |
| 多级缓存 | Redis 挂了还有本地缓存 | Caffeine maximumSize + expireAfterWrite |
| 限流降级 | DB 最后一道闸门 | Sentinel QPS 阈值 = DB 承载上限 × 0.8 |
| Redis 高可用 | 避免整体宕机 | 主从 + 哨兵 / Cluster，别用单点 |

**🧠 记忆锚点**
下次写批量预热脚本，就想到**"凡是一次性写很多 key，TTL 必须加随机抖动"**。

**⚠️ 踩坑提醒**
- 抖动只在**写入时**生效：如果数据是"每天 0 点全量重建"，那抖动也没用，得改成增量更新或分批预热。
- Redis 整体宕机属于雪崩的第二种成因，靠 TTL 抖动救不了，必须有降级预案（本地缓存 / 只读开关 / 静态兜底页）。
- 别把抖动写成 `Math.random() * 300` 后直接强转 int 加到秒级 TTL 上却不留日志 —— 排查时会算不清真实过期时间。

**难度标签**：⭐⭐ 进阶
**来源**：[小林coding - 缓存雪崩](https://www.xiaolincoding.com/redis/cluster/cache_problem.html)、[博客园 - Redis 缓存实战：穿透/击穿/雪崩的 5 种解决方案](https://www.cnblogs.com/yangykaifa/p/19325919)

---


---

## 窍门 171：大 Key —— DEL 一个 200 万字段的 Hash，Redis 卡了 2 秒

**📍 场景还原**
运营后台加了个"数据归档"功能，代码里 `redis.delete("archive:orders")` 删一个存了 200 万 field 的 Hash。点下按钮的瞬间，全站接口集体超时 2 秒，监控上 Redis 的 `latency` 尖刺直冲 2000ms。事后复盘：这个 key 是一年多来只增不减攒出来的。

**🔍 问题定位**
`DEL` 是**同步**删除，Redis 单线程必须把 200 万个 field 全部释放完才能处理下一个命令。key 越大，阻塞越久。排查手段：

```bash
# 扫出各类型元素最多的 key（生产要加 -i 限速，低峰期跑）
redis-cli -h 127.0.0.1 -p 6379 -a "$PWD" --bigkeys -i 0.1

# --bigkeys 只统计"元素个数"，不反映真实内存，必须再补一刀
redis-cli MEMORY USAGE archive:orders SAMPLE 0
# 返回：1258291200  → 1.2GB，实锤
```

**💡 解决方案**
分"止血"和"治本"两步：

```bash
# 止血① ：异步删除，把释放内存的工作丢到后台线程（Redis 4.0+）
UNLINK archive:orders

# 止血②：Hash 分批渐进删除，控制单次阻塞在毫秒级
HSCAN archive:orders 0 COUNT 500        # 拿到一批 field
HDEL archive:orders f1 f2 ... f500      # 只删这一批，循环直到删完

# List 场景：直接裁剪
LTRIM big_list 0 999                    # 只保留前 1000 条
```

```java
// 治本：写入侧就拆 key —— 按业务维度 hash 分片，单 key 控制在 1w field 内
private String shardKey(Long orderId) {
    return "archive:orders:" + (orderId % 16);   // 16 个分片，单 key 体积降 16 倍
}
```

| 删除方式 | 阻塞时间（200w field） | 说明 |
|---|---|---|
| `DEL key` ✗ | ~2000ms | 同步释放，全站卡死 |
| `UNLINK key` ✓ | <1ms 返回 | 后台线程异步释放 |
| `HSCAN + HDEL` ✓ | 每批 ~5ms | 最平滑，可断点续删 |

**🧠 记忆锚点**
下次要删一个"攒了一年"的集合 key，就想到**先 UNLINK，绝不裸 DEL**。

**⚠️ 踩坑提醒**
- `--bigkeys` 会 SCAN 整个 keyspace，**在内存大的实例上本身就是一次压力测试**，必须低峰期 + `-i` 限速。
- 集群模式下大 key 还会导致**数据倾斜和迁移失败**（单 key 超过 512MB 基本迁不动），扩容时会卡住。
- 大 key 往往不是一次写出来的，是"只增不减"攒的：给 Hash/List 加定期清理任务，比事后删更省事。

**难度标签**：⭐⭐⭐ 提升
**来源**：[腾讯云 - 热 Key 与大 Key 排查与优化实践](https://www.tencentcloud.com/zh/document/product/239/54756)、[知乎 - 人为制造 redis 的热 key、大 key 引发的线上事故](https://zhuanlan.zhihu.com/p/672047283)

---


---

## 窍门 172：热 Key —— 一个 key 打满一个节点，其他 5 个节点在睡觉

**📍 场景还原**
直播间搞秒杀，`GET goods:stock:10086` 这一个 key 的 QPS 打到 10 万。Redis Cluster 一共 6 个节点，监控显示**只有 1 个节点 CPU 90%，其余 5 个不到 10%**。更糟的是这个节点上还有其他业务的 key，一起被拖慢，投诉电话直接打到架构组。

**🔍 问题定位**
Redis Cluster 按 **slot** 分片，一个 key 只能落在一个 slot、一个节点上。所以再多的从节点也分担不了**同一个 key** 的读压力 —— 这是"分片解决容量，不解决单 key 热点"。

```bash
# 找出热 key（前提：maxmemory-policy 必须是 allkeys-lfu / volatile-lfu）
redis-cli --hotkeys

# 应急：短时间看谁在被疯狂访问（monitor 开销大，只跑几秒）
redis-cli monitor | head -1000
```

**💡 解决方案**
三层组合拳：

```
        ┌──────────────────────────────────────────┐
        │ ① 本地缓存 Caffeine（TTL 200ms~1s）        │  ← 挡掉 95%+ 读
        │    单机内存读，纳秒级，不产生网络 IO        │
        └───────────────────┬──────────────────────┘
                            │ 本地 miss
                            ▼
        ┌──────────────────────────────────────────┐
        │ ② key 打散：goods:stock:10086:0 ~ :9      │  ← 分摊到 10 个 slot
        │    写时 10 份都写，读时随机取一份           │
        └───────────────────┬──────────────────────┘
                            │
                            ▼
        ┌──────────────────────────────────────────┐
        │ ③ 从节点读（READONLY + 读请求打散到 replica）│
        └──────────────────────────────────────────┘
```

```java
// 本地缓存 + Redis 二级缓存
private final Cache<String, Integer> local = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofMillis(500))   // 短 TTL 容忍短暂不一致
        .build();

public int getStock(Long goodsId) {
    String key = "goods:stock:" + goodsId;
    Integer v = local.getIfPresent(key);
    if (v != null) return v;

    v = (Integer) redis.opsForValue().get(key);
    if (v == null) { v = loadFromDb(goodsId); redis.opsForValue().set(key, v); }
    local.put(key, v);
    return v;
}
```

| 方案 | 读放大 | 一致性 | 适用 |
|---|---|---|---|
| 本地缓存 | 单机内存，0 网络 | 弱（TTL 内可能旧） | 库存展示、榜单、配置 |
| key 打散 | N 份读分摊 | 写要写 N 份，需保证原子 | 计数、库存 |
| 从节点读 | 分摊到 replica | 主从延迟 | 读多写少的详情页 |

**🧠 记忆锚点**
下次监控看到"集群单节点 CPU 飙高、其他节点空闲"，就想到**热 Key，上本地缓存 + key 打散**。

**⚠️ 踩坑提醒**
- 本地缓存一致性是硬伤：多实例部署时改价/改库存要**广播失效**（Redis Pub/Sub）或把 TTL 压到几百毫秒。
- key 打散后"总和"要聚合，扣减库存得用 Lua 保证多分片原子性，别在 Java 里循环 `decrement` 然后算总数。
- `--hotkeys` 依赖 LFU 计数，刚重启或刚切策略时统计不准，别拿它当唯一依据。

**难度标签**：⭐⭐⭐ 提升
**来源**：[阿里云 - 找出并优化大 Key 与热 Key](https://help.aliyun.com/zh/redis/user-guide/identify-and-handle-large-keys-and-hotkeys/)、[腾讯云 - 记一次 redis 热 key、大 key 引发的线上事故](https://cloud.tencent.com/developer/article/2377902)

---


---

## 窍门 173：分布式锁 —— 业务跑了 40 秒，把别人的锁删了，超卖了 300 单

**📍 场景还原**
库存扣减用 `SETNX lock:stock 1 EX 30` 加锁，业务里要调第三方物流接口，整体耗时 40 秒。大促当天出现超卖 300 单。日志里同一商品在同一秒被两个实例各扣了一次。

**🔍 问题定位**
把时间轴摊开就很清楚：

```
T=0s    A 加锁成功（TTL 30s），开始扣库存 + 调物流
T=30s   锁自动过期（A 还在跑）
T=31s   B 加锁成功，开始扣库存
T=40s   A 业务结束，执行 DEL lock:stock  ← 删掉的是 B 的锁！
T=41s   C 加锁成功，和 B 同时扣库存  ← 互斥彻底失效
```

两个独立缺陷：**① 没有身份校验就 DEL；② 锁过期时间 < 业务耗时**。

**💡 解决方案**
- value 存 `UUID + 线程ID` 作为持有者标识；
- **校验 + 删除必须放在一个 Lua 脚本里**（原子），不能先 GET 再 DEL；
- 用 Redisson 的 Watch Dog 自动续期（默认每 `lockWatchdogTimeout/3` = 10s 续一次，重置为 30s）。

```java
// 手写版：Lua 保证"判断持有者 + 删除"原子
private static final String UNLOCK_LUA =
    "if redis.call('get', KEYS[1]) == ARGV[1] then " +
    "  return redis.call('del', KEYS[1]) else return 0 end";

public boolean tryLock(String key, String owner, Duration ttl) {
    return Boolean.TRUE.equals(
        redis.opsForValue().setIfAbsent(key, owner, ttl));   // SET key val NX EX
}

public boolean unlock(String key, String owner) {
    Long r = redis.execute(new DefaultRedisScript<>(UNLOCK_LUA, Long.class),
                           Collections.singletonList(key), owner);
    return r != null && r == 1L;
}

// 推荐版：Redisson，加锁即带看门狗，业务没结束就一直续
RLock lock = redissonClient.getLock("lock:stock:" + skuId);
try {
    if (!lock.tryLock(3, TimeUnit.SECONDS)) {        // 注意：不传 leaseTime 才启用看门狗
        throw new BizException("系统繁忙，请重试");
    }
    doDeductStock(skuId, num);
} finally {
    if (lock.isHeldByCurrentThread()) lock.unlock();
}
```

| 写法 | 误删风险 | 锁提前失效 |
|---|---|---|
| `SETNX` + `DEL` ✗ | 高（无校验） | 高（TTL 固定） |
| `SET NX EX` + Lua 校验 ✓ | 无 | 仍有（TTL < 业务耗时） |
| Redisson + 看门狗 ✓✓ | 无 | 无（自动续期） |

**🧠 记忆锚点**
下次用 Redis 锁，就想到**"value 存唯一标识 + Lua 原子释放 + 看门狗续期"三件套**。

**⚠️ 踩坑提醒**
- `tryLock(waitTime, leaseTime, unit)` **一旦显式传了 leaseTime，看门狗就失效**，很多人栽在这一点上。
- 主从架构下主节点宕机、锁还没同步到从节点 → 新主上没有锁，照样并发。要求强一致就上 Redlock，或者**在 DB 层加唯一约束/乐观锁兜底**（分布式锁不该是唯一防线）。
- 锁粒度要按业务 key（`lock:stock:skuId`），别用一把全局锁把整个下单链路串行化。

**难度标签**：⭐⭐⭐ 提升
**来源**：[博客园 - Redis 分布式锁必避的 8 大问题及解决方案](https://www.cnblogs.com/sun-10387834/p/19493006)、[CSDN - Redis 分布式锁经典问题：误删、过期、续命及 Redisson 看门狗](https://blog.csdn.net/qq_21982453/article/details/153468955)

---


---

## 窍门 174：双写一致性 —— 先删缓存再改库，缓存脏了一整天没人发现

**📍 场景还原**
商品改价接口的写法是「先删缓存 → 再 update DB」。某次大促改价后，运营反馈：商品详情页显示的还是昨天的价格，但下单结算用的是新价。脏数据挂了整整一天，直到缓存自然过期才恢复。

**🔍 问题定位**
经典并发时序：

```
T=0ms   写线程：DEL goods:10086        （缓存空）
T=1ms   读线程：GET miss → 查 DB 得到旧价 100
T=5ms   写线程：UPDATE DB 新价 80        （DB 已是 80）
T=8ms   读线程：把旧价 100 写回缓存      ← 缓存里躺的是旧值，且 TTL 30 分钟
```

缓存里是旧值、DB 是新值，**而且后续没有任何删除动作**，只能等 TTL 到期。

**💡 解决方案**
`Cache Aside` 的正确顺序是**先更新 DB、再删缓存**（把"回填旧值"的窗口压到极小），再叠加"异步补偿"保证删除一定成功：

```
方案对比：

① 先删缓存 → 改库            窗口最大（读线程可回填旧值）        ✗
② 先改库 → 删缓存            窗口极小（仅主从延迟 + 缓存刚好过期） ✓ 首选
③ 延迟双删：删 → 改库 → sleep(500ms) → 再删                     ✓ 补刀
④ Canal 订阅 binlog → MQ → 删缓存                               ✓✓ 最终一致，零业务侵入
```

```java
// 方案② + ③：先改库，删缓存，再延迟补一刀
@Transactional
public void updatePrice(Long id, BigDecimal price) {
    goodsMapper.updatePrice(id, price);                 // ① 先落库
    String key = "goods:" + id;
    redis.delete(key);                                  // ② 立即删
    delayQueue.offer(new DelayTask(key, 800));          // ③ 800ms 后异步再删一次
}

// 方案④：Canal 伪装从库订阅 binlog，投递 MQ，消费者删缓存
// 关键顺序：删缓存成功 → 才 ack，否则消息丢失就永远不重试了
@RabbitListener(queues = "cache.delete")
public void onMessage(CacheDeleteMsg msg, Channel channel, @Header long tag) throws IOException {
    try {
        redis.delete(msg.key());
        channel.basicAck(tag, false);       // 删成功才 ack ✓
    } catch (Exception e) {
        channel.basicNack(tag, false, true); // 失败重回队列重试
    }
}
```

**🧠 记忆锚点**
下次写"更新数据 + 清缓存"，就想到**先改库再删缓存，再用延迟删除/Canal 兜底**。

**⚠️ 踩坑提醒**
- 延迟双删的 `sleep` 时间是**拍脑袋值**，主从延迟大时照样失效；能用 Canal 就别用它。
- 删缓存失败一定要**重试**（MQ / 本地重试表），"删一次没成功就算了"是最常见的隐患。
- 缓存一致性只能做到**最终一致**，别追求强一致 —— 真需要强一致，就别缓存，或者读写都走 DB。

**难度标签**：⭐⭐⭐ 提升
**来源**：[小林coding - 数据库和缓存如何保证一致性](https://www.xiaolincoding.com/redis/architecture/mysql_redis_consistency.html)、[阿里云 - Redis 与 MySQL 双写一致性：延迟双删？binlog 异步删除？](https://developer.aliyun.com/article/1270662)

---


---

## 窍门 175：序列化 —— redis-cli 里全是乱码，取出来还报 LinkedHashMap 不能转 User

**📍 场景还原**
新项目直接用注入的 `RedisTemplate` 存对象。运维打开 redis-cli 一看，value 是 `\xac\xed\x00\x05sr\x00...` 一片乱码；后来接了个 Python 数据服务要读同一份缓存，完全解析不了。换成 JSON 序列化后，代码里 `(User) redisTemplate.opsForValue().get(key)` 又抛 `ClassCastException: LinkedHashMap cannot be cast to User`。

**🔍 问题定位**
两件事叠一起：

1. **默认序列化器是 `JdkSerializationRedisSerializer`** —— 存的是 Java 序列化二进制，带类名和 `serialVersionUID`，跨语言完全读不了，value 还比 JSON 大 2~3 倍。
2. **换成 `GenericJackson2JsonRedisSerializer` 后泛型被擦除** —— 方法签名是 `Object get(Object key)`，Jackson 拿不到目标类型，只能反序列化成 `LinkedHashMap`。

```
JDK 序列化：  \xac\xed\x00\x05sr\x00\x0ccom.xx.User...   ← 只有 Java 认识
JSON 无类型： {"id":1,"name":"张三"}                       ← 人认识，但 get() 返回 Map
JSON 带类型： {"@class":"com.xx.User","id":1,...}          ← GenericJackson 默认行为
```

**💡 解决方案**
统一一套 `RedisTemplate`，**key 用 String、value 用 JSON**，复杂泛型用 `TypeReference` 二次转换：

```java
@Bean
public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
    RedisTemplate<String, Object> t = new RedisTemplate<>();
    t.setConnectionFactory(factory);
    t.setKeySerializer(new StringRedisSerializer());
    t.setHashKeySerializer(new StringRedisSerializer());

    ObjectMapper om = new ObjectMapper();
    om.registerModule(new JavaTimeModule());              // LocalDateTime 支持
    om.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    om.activateDefaultTyping(                              // 写入 @class 类型信息
        LaissezFaireSubTypeValidator.instance,
        ObjectMapper.DefaultTyping.NON_FINAL, JsonTypeInfo.As.PROPERTY);
    GenericJackson2JsonRedisSerializer ser = new GenericJackson2JsonRedisSerializer(om);
    t.setValueSerializer(ser);
    t.setHashValueSerializer(ser);
    t.afterPropertiesSet();
    return t;
}

// 读复杂泛型（List<User> / Map<String,List<Order>>）必须显式给类型
String json = (String) redisTemplate.opsForValue().get("user:list");
List<User> users = JSON.parseObject(json, new TypeReference<List<User>>() {});
```

| 序列化器 | 可读性 | 跨语言 | 泛型 | 体积 |
|---|---|---|---|---|
| JdkSerialization ✗ | 乱码 | 否 | 保留 | 最大 |
| Jackson2Json（指定类型） | 好 | 是 | 需固定类型 | 小 |
| GenericJackson2Json ✓ | 好（带 @class） | 是 | 保留类型信息 | 小 |

**🧠 记忆锚点**
下次 Redis 里出现乱码或 `LinkedHashMap cannot be cast`，就想到**换 JSON 序列化 + 复杂泛型用 TypeReference**。

**⚠️ 踩坑提醒**
- `@class` 里写的是**全限定类名**：改包名、改类名后老缓存全部反序列化失败，上线前要清 key 或做兼容。
- 开启 `activateDefaultTyping` 有**反序列化漏洞风险**，只能读自己写入的数据，绝不能反序列化外部来源的 JSON。
- 多服务共用一个 Redis 实例时，**序列化方式必须团队统一**，否则 A 服务写的 B 服务读出来全是 Map。

**难度标签**：⭐⭐ 进阶
**来源**：[掘金 - 解决 RedisTemplate 的 json 反序列化泛型丢失问题](https://juejin.cn/post/7506714541234389033)、[阿里云 - RedisTemplate 序列化方式大解读](https://developer.aliyun.com/article/907868)

---


---

## 窍门 176：Spring Cache —— @Cacheable 写了却一次都没生效，因为是自己调自己

**📍 场景还原**
给 `getConfigFromDb()` 加了 `@Cacheable("config")`，信心满满上线。压测发现配置表 QPS 还是原样，一条缓存都没生成。日志里每次请求都在打 `SELECT * FROM sys_config`。注解明明写了，就是不起作用。

**🔍 问题定位**
Spring Cache 是**基于 AOP 代理**实现的：只有**从外部经过代理对象**调用才会被拦截。

```
外部调用（生效）：
  Controller ──► [代理对象] ──► 查缓存 ──► 目标方法
                    └─ 有 @Cacheable，拦截成功 ✓

同类自调用（失效）：
  this.getConfig() ──► this.getConfigFromDb()
                          └─ 走的是原始对象，绕过代理 ✗
```

同类里的 `this.xxx()` 是**原始对象引用**，不是代理，所以 `@Cacheable` / `@Transactional` / `@Async` 全部失效。

**💡 解决方案**
把方法拆到另一个 Bean，或自注入代理：

```java
@Service
@RequiredArgsConstructor
public class ConfigService {
    private final ConfigRepository repo;
    @Lazy private final ConfigCacheService cacheService;   // 自注入代理（@Lazy 防循环依赖）

    public String getConfig(String key) {
        return cacheService.getFromDb(key);      // 走代理 → 缓存生效 ✓
    }
}

@Service
public class ConfigCacheService {
    @Cacheable(cacheNames = "config", key = "#key", unless = "#result == null", sync = true)
    public String getFromDb(String key) {
        return repo.findByKey(key);
    }
}
```

```yaml
spring:
  cache:
    type: redis
    redis:
      time-to-live: 30m
      cache-null-values: false      # 别把 null 缓存成字符串 "null"
```

| 场景 | 缓存生效？ |
|---|---|
| Controller 调 Service 的 `@Cacheable` 方法 | ✓ |
| 同类 `this.cachedMethod()` | ✗ 必须拆 Bean / 自注入 |
| `private` 方法加 `@Cacheable` | ✗ 代理不了 private |
| `final` 方法加 `@Cacheable` | ✗ CGLIB 无法覆写 |

**🧠 记忆锚点**
下次注解"写了但没生效"，先问一句：**这次调用是走代理，还是 this 自己调自己？**

**⚠️ 踩坑提醒**
- `@Cacheable` 和 `@Transactional` 在同一个类里互相调用，**两者会一起失效**，别指望"先查缓存再开事务"。
- 缓存 key 默认用 `SimpleKey`，多参数时容易撞 key，生产必须显式写 `key = "#id + ':' + #type"`。
- Redis 挂了默认会直接抛异常打断业务，要配 `CacheErrorHandler` 降级为"打日志 + 直接查库"。

**难度标签**：⭐⭐ 进阶
**来源**：[Spring 官方中文文档 - 在同一个 Bean 中调用另一个 @Cacheable 方法时缓存失效](https://springdoc.cn/spring-invoke-cacheable-other-method-same-bean/)、[掘金 - Cacheable 注解缓存失效问题](https://juejin.cn/post/6891558540277006350)

---


---

## 窍门 177：KEYS * —— 运维一条清理命令，把全站接口卡了 3 秒

**📍 场景还原**
测试环境要清一批测试数据，运维同学在 redis-cli 里敲了 `KEYS order:test:*`，800 万 key 的实例，命令执行了 3 秒。这 3 秒里所有业务请求排队，网关超时告警刷屏。如果这是生产库，就是实打实的 P1。

**🔍 问题定位**
Redis 处理命令是**单线程**的。`KEYS` 的时间复杂度是 O(N)，要遍历整个 keyspace 并把匹配结果一次性攒进返回数组 —— 遍历期间**其他命令一个都进不来**。数据量越大、内存越紧（swap），卡得越久。

```
KEYS pattern
┌────────────────────────────────────────────┐
│ 遍历 800w key ██████████████████ 3s 全程阻塞 │
└────────────────────────────────────────────┘
   期间所有 GET/SET 全部排队 ✗

SCAN cursor COUNT 1000（循环 ~8000 次）
┌──┐┌──┐┌──┐┌──┐┌──┐┌──┐ ... 每次只阻塞 ~0.1ms
└──┘└──┘└──┘└──┘└──┘└──┘     其他命令随时插队 ✓
```

**💡 解决方案**
用游标渐进遍历，把一次大阻塞拆成几千次微阻塞：

```bash
# 命令行：cursor 从 0 开始，返回 0 表示遍历结束
SCAN 0 MATCH "order:test:*" COUNT 1000
# 返回：1) "18432"   2) 1) "order:test:1" ...
# 拿 18432 继续 SCAN，直到返回的 cursor = 0
```

```java
// Java 封装：注意去重（SCAN 在 rehash 期间可能重复返回同一个 key）
public Set<String> scanKeys(String pattern, int batch) {
    Set<String> result = new HashSet<>();
    ScanOptions opts = ScanOptions.scanOptions().match(pattern).count(batch).build();
    try (Cursor<String> cursor = redisTemplate.scan(opts)) {
        while (cursor.hasNext()) {
            result.add(cursor.next());          // Set 天然去重
            if (result.size() > 100_000) break; // 保护：防止误扫全库
        }
    }
    return result;
}
```

| 命令 | 复杂度 | 阻塞 | 生产可用 |
|---|---|---|---|
| `KEYS *` | O(N) 一次性 | 秒级 | ✗ 严禁 |
| `SCAN` | O(1)/次 | 亚毫秒 | ✓ |
| `HSCAN/SSCAN/ZSCAN` | O(1)/次 | 亚毫秒 | ✓ 遍历大集合 |
| `FLUSHALL` | O(N) | 极长 | ✗ 用 SCAN+UNLINK 替代 |

**🧠 记忆锚点**
下次想在线上敲 `KEYS`，就想到**换成 `SCAN cursor MATCH ... COUNT 1000` 循环**。

**⚠️ 踩坑提醒**
- `SCAN` **不保证完整性**：遍历期间发生扩容/缩容/rehash，可能漏掉或重复返回 key，不能当"精确统计"用。
- `COUNT` 是**提示值不是精确值**，Redis 可能一次返回多于或少于 COUNT 个元素。
- 生产环境可以用 `rename-command KEYS ""` 直接把高危命令禁掉，从源头防止误操作。

**难度标签**：⭐⭐ 进阶
**来源**：[CSDN - Redis 的 KEYS 命令不能乱用，线上可用 SCAN 替代](https://blog.csdn.net/JineD/article/details/111282163)、[腾讯云 - Redis 命令使用准则](https://www.tencentcloud.com/zh/document/product/239/56004)

---

### 💡 学习建议

今天这 10 条把 Redis 从"会用"拉到了"敢上生产"的层面。建议按下面的顺序消化：

1. **先补三坑的判别能力**（窍门 168-170）。面试和事故复盘里最容易混的就是穿透/击穿/雪崩，记住一句话区分：**穿透是数据不存在，击穿是一个热点 key 没了，雪崩是一批 key 同时没了**。
2. **动手写一遍分布式锁**（窍门 173）。先手写 `SET NX EX + Lua 释放`，再换成 Redisson 对比，你会真正理解"为什么 value 要存 UUID""为什么看门狗不能传 leaseTime"。
3. **把 WMS 项目里的缓存链路过一遍**：商品/库存查询用的是哪种回源策略？TTL 有没有加抖动？`@Cacheable` 有没有被自己调自己绕过？这三问能查出 80% 的隐患。
4. **下一步板块**：`Redis 缓存进阶（持久化/集群/性能调优）` —— RDB/AOF 怎么选、Cluster 的 slot 与 hash tag、`INFO memory` 里的碎片率怎么读、`--latency` 怎么定位慢命令。

> 一句话总结今天：**缓存不是"加上就快"，而是"每一层失效路径都要设计好兜底"。**

---

#### 📚 本期来源清单

1. [掘金 - Redis 缓存三大坑：穿透、击穿、雪崩怎么破？7 种实战方案 + 6 张配图](https://juejin.cn/post/7677786141592518671)
2. [小林coding - 什么是缓存雪崩、击穿、穿透？](https://www.xiaolincoding.com/redis/cluster/cache_problem.html)
3. [小林coding - 数据库和缓存如何保证一致性？](https://www.xiaolincoding.com/redis/architecture/mysql_redis_consistency.html)
4. [博客园 - Redis 分布式锁必避的 8 大问题及解决方案](https://www.cnblogs.com/sun-10387834/p/19493006)
5. [CSDN - Redis 分布式锁经典问题详解：误删、过期、续命及 Redisson 看门狗](https://blog.csdn.net/qq_21982453/article/details/153468955)
6. [腾讯云 - 热 Key 与大 Key 排查与优化实践](https://www.tencentcloud.com/zh/document/product/239/54756)
7. [阿里云 - 找出并优化大 Key 与热 Key](https://help.aliyun.com/zh/redis/user-guide/identify-and-handle-large-keys-and-hotkeys/)
8. [掘金 - 解决 RedisTemplate 的 json 反序列化泛型丢失问题](https://juejin.cn/post/7506714541234389033)
9. [Spring 官方中文文档 - 同一个 Bean 内调用 @Cacheable 方法时缓存失效](https://springdoc.cn/spring-invoke-cacheable-other-method-same-bean/)
10. [CSDN - Redis 的 KEYS 命令不能乱用，线上可用 SCAN 替代](https://blog.csdn.net/JineD/article/details/111282163)


---

## 窍门 178：凌晨 2 点 P99 从 8ms 飙到 300ms —— RDB fork 的毛刺

**📍 场景还原**
WMS 库存服务（JeecgBoot 3.8.1 + Redis 7），库存预热 key 约 800 万个，单实例 used_memory 6.5GB。压测正常，但监控上有个诡异现象：每天凌晨 2:00 整，接口 P99 从 8ms 直接跳到 200~300ms，持续 1~2 分钟，之后自己恢复。业务没报错，但网关超时计数会涨一波。

**🔍 问题定位**
1. `SLOWLOG get 10` 里**什么都没有** —— 慢日志只统计「命令执行耗时」，fork 卡在命令派发之前，根本进不了慢日志。
2. 打开延迟监控才看到真相：
```bash
CONFIG SET latency-monitor-threshold 100
LATENCY LATEST
# 1) 1) "fork"          <- 事件名：fork
#    2) (integer) 1698796801
#    3) (integer) 287       <- 最近一次延迟 287ms
#    4) (integer) 287
INFO stats | grep latest_fork_usec
# latest_fork_usec:287431     <- 单位微秒 = 287ms
```
3. 对照 `CONFIG GET save` → `3600 1 300 100 60 10000`，2:00 正是「60 秒内 10000 次写」的触发点，`bgsave` 起子进程。
4. 再排查内核：`cat /sys/kernel/mm/transparent_hugepage/enabled` → `[always]`，**透明大页开着**。Redis 官方文档明确说过：THP 开启时，fork 后父子进程共享大页，写时复制要把整块 2MB 大页拆开拷贝，延迟惩罚成倍放大。

**💡 解决方案**

```text
fork 到底慢在哪（24GB 实例为例）
┌──────────────────────────────────────────────┐
│ 主线程调用 fork()                             │
│   ① 申请并复制页表：6M 页 × 8字节 = 48MB      │
│      → 内存越大，这一步越久（纯 CPU 拷贝）      │
│   ② 子进程开始写 RDB（不阻塞）                 │
├──────────────────────────────────────────────┤
│ 期间主线程收到写命令                          │
│   → 触发 COW：拷贝被改动的页（4KB/页）        │
│   → THP 开启时，一个改动要拆 2MB 大页 ✗       │
└──────────────────────────────────────────────┘
THP=always  fork 287ms   ✗
THP=never   fork  35ms   ✓  （实测同实例）
```

```bash
# 1) 关 THP（Redis 6.0+ 可直接交给 Redis 自己关）
#    redis.conf: disable-thp yes
echo never > /sys/kernel/mm/transparent_hugepage/enabled
# 持久化（写 /etc/rc.local 或 systemd unit）

# 2) 单实例控制内存：建议 ≤ 10GB，超过就拆实例（fork 成本与内存线性相关）

# 3) save 策略错峰 + 减少次数（AOF 已开启时 RDB 可只留兜底）
save 900 1
save 300 300
# 去掉 "60 10000" 这条最激进的规则

# 4) 从库做持久化、主库关掉 RDB（主库只负责写）
#    slave 上: save 900 1
#    master 上: save ""
```

**🧠 记忆锚点**
下次遇到「固定时间点、周期性、P99 尖刺但无报错」，就想到 `LATENCY LATEST` 看有没有 `fork` 事件，再去看 THP 和 `latest_fork_usec`。

**⚠️ 踩坑提醒**
- `SLOWLOG` 抓不到 fork、AOF fsync、过期 key 集中删除，这些属于「事件」不是「命令」，只能用 `LATENCY` 子系统和 `INFO` 的 `latest_fork_usec`。
- RDB 不是「配了就更安全」：主库内存 20GB 以上时，每次 fork 都是一次人为制造的抖动。持久化交给从库是常见做法。
- 先跑 `redis-cli --intrinsic-latency 60` 拿 OS 基线，若基线本身就 1ms+，说明问题在宿主机（虚拟机/超卖/网卡中断），别一头扎进 Redis 配置。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 179：宕机重启后少了 2 秒订单 —— appendfsync 的三档取舍

**📍 场景还原**
订单服务用 Redis 做「下单防重 Token」，`appendfsync everysec`（默认）。某次机房断电，Redis 重启后复盘发现：断电前最后约 1.5 秒写入的 37 个防重 Token 全部丢失，导致 37 笔请求被重复受理，人工对账两小时。

**🔍 问题定位**
`appendfsync` 三档语义完全不同：

| 配置 | 何时落盘 | 宕机丢多少 | 主线程代价 |
|---|---|---|---|
| `always` | 每条写命令都 fsync | 理论上 0 | 每命令一次 fsync，QPS 掉到几百 |
| `everysec` | 后台线程每秒 fsync | **最多 1~2 秒** | 正常，但慢盘会反噬 |
| `no` | 交给 OS（约 30s） | 最多 30 秒 | 最快，但不可控 |

关键坑在 `everysec` 的第二层：fsync 由**后台线程**做，如果上一次 fsync 还没完成（机械盘/云盘 IO 抖动），主线程执行 write 时会被**阻塞等待**——本来是「每秒丢 1 秒」，变成「卡 2 秒」。

**💡 解决方案**

```text
写命令路径
客户端 → write() 追加到 aof_buf → fsync() 落盘
                                   ↑
                     everysec: 后台线程每 1s 调一次
                     ┌─────────────────────────────┐
                     │ fsync 未完成时主线程 write  │
                     │ 阻塞等待 → 延迟飙到秒级     │ ✗
                     └─────────────────────────────┘
```

```conf
# 一般业务（允许丢 1~2 秒）
appendonly yes
appendfsync everysec
# 关键：fsync 卡住时不要阻塞主线程（用延迟换可用性）
no-appendfsync-on-rewrite yes     # 重写期间不 fsync，重写结束再补

# 强一致场景（防重 Token / 分布式锁 / 支付流水）不要靠 AOF 兜底：
# 用 DB 唯一索引 + 业务幂等键，Redis 只做加速
```

```java
// 防重 Token 的正确底线：Redis 只是第一道，DB 唯一约束兜底
@Transactional
public void createOrder(OrderDTO dto) {
    // Redis 挡 99%，丢了也不致命
    Boolean ok = redis.opsForValue().setIfAbsent("order:token:" + dto.getToken(), "1", 30, MINUTES);
    if (Boolean.FALSE.equals(ok)) throw new BizException("请勿重复提交");
    orderMapper.insert(dto);   // ← uk_order_no 唯一索引才是最后防线
}
```

**🧠 记忆锚点**
下次有人问「Redis 会丢数据吗」，回答顺序固定：`everysec` 默认丢 1~2 秒 → 慢盘时还会阻塞主线程 → 要强一致就别把 Redis 当账本。

**⚠️ 踩坑提醒**
- `appendfsync always` 上生产前务必压测，配机械盘时 QPS 可能从 8 万掉到 800。
- `no-appendfsync-on-rewrite yes` 是拿「丢更多数据」换「不卡顿」，金融场景反过来要设 `no`。
- Redis 4.0+ 的混合持久化 `aof-use-rdb-preamble yes` 建议开，重启恢复快一个数量级。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 180：AOF 文件 3 天涨到 40G，把磁盘写满 —— 重写触发是「双条件」

**📍 场景还原**
一个中小项目，AOF 目录三天写满磁盘，Redis 报 `MISCONF Errors writing to the AOF file: No space left on device`，所有写命令直接拒绝（读还能用）。运维第一反应是「AOF 重写没开吧？」——其实 `auto-aof-rewrite-percentage 100` 一直是开着的。

**🔍 问题定位**
重写触发是**两个条件同时满足**，很多人只记住了百分比：

```conf
auto-aof-rewrite-percentage 100      # 比上次重写后增长 100%（翻倍）
auto-aof-rewrite-min-size 64mb       # 且文件本身 ≥ 64MB
```
系统里 `used_memory` 只有 500MB，但业务是「高频 INCR + 频繁覆盖写同一个 key」，AOF 里堆的全是无效中间态。此时文件从 64MB 涨到 128MB 才触发一次重写——如果写入速度是每小时 30GB，一小时就到 128MB 的 200 倍，重写根本追不上。另外 `INFO persistence` 里 `aof_rewrite_scheduled:1` 说明重写被 `bgsave` 占着排队，一直没真正执行。

**💡 解决方案**

```text
AOF 增长 vs 重写
文件大小
 40G ┤                              ╱✗ 涨到磁盘满
     │                          ╱
128M ┤────────────────────╱──── 触发线
 64M ┤──────────────╱  min-size 门槛
     └──────┬──────┬──────┬────→ 时间
         重写1   重写2   重写没追上
```

```conf
# 1) 让重写更勤：降低百分比阈值（配合真实增长速率估算）
auto-aof-rewrite-percentage 50
auto-aof-rewrite-min-size 256mb

# 2) 重写期间追加的增量写到 aof_rewrite_buf，别让它无上限堆积
aof-rewrite-incremental-fsync yes
client-output-buffer-limit slave 256mb 64mb 60   # 老版本参数名

# 3) 磁盘水位监控（比 Redis 参数更重要）
#    AOF 目录所在盘 > 80% 就告警
```

```bash
# 备份/迁移时临时关掉自动重写，避免备份到一半文件被切
CONFIG SET auto-aof-rewrite-percentage 0
# 手动触发 + 观察进度
BGREWRITEAOF
INFO persistence | egrep 'aof_rewrite_in_progress|aof_rewrite_scheduled|aof_current_size|aof_base_size'
```

**🧠 记忆锚点**
下次遇到 AOF 暴涨就先算「基数 × 增长率」：`aof_base_size` 的 2 倍要多久能写到，追不上就把 percentage 调低、min-size 调大。

**⚠️ 踩坑提醒**
- `MISCONF` 状态下 Redis 是「拒写不拒读」，业务表现是「查询正常、写入全失败」，很容易被误判成网络问题。
- 磁盘满时别直接 `rm aof`，会丢全部数据；先 `CONFIG SET appendonly no` → 备份 → 清理 → `appendonly yes` 重建。
- 重写需要额外磁盘空间（新文件 + 旧文件并存），预留至少 2 倍 AOF 大小的空间。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 181：bgsave 期间容器被 OOMKilled —— copy-on-write 会吃掉一倍内存

**📍 场景还原**
Redis 跑在 K8s 里，`limits.memory: 8Gi`，`maxmemory 6gb`，看起来留了 2G 余量。但每次 `bgsave` 期间 Pod 就被 OOMKilled 重启，`kubectl describe pod` 显示 `Reason: OOMKilled, Exit Code: 137`。诡异的是 `used_memory` 监控一直稳定在 5.8G，从没超过 maxmemory。

**🔍 问题定位**
`maxmemory` 管的是**数据集**，管不了 fork 出来的子进程和 COW 复制的页。极端情况下（bgsave 期间写入量大、几乎每页都被改），物理内存用量可以接近 **2 倍**。容器只看 cgroup 的 RSS，而子进程共享的页在被改写后会分裂成两份，RSS 统计里就体现出来了。

**💡 解决方案**

```text
物理内存占用
┌───────────────────────────────────────────┐
│ 主进程 5.8G                                │
├───────────────────────────────────────────┤
│ bgsave 子进程：共享页（不额外占）           │
│   + COW 已复制页（写入越多，复制越多）      │
│   最坏 ≈ 又一份 5.8G                       │
└───────────────────────────────────────────┘
maxmemory=6G + limit=8G → 峰值 11.6G → OOMKilled ✗
maxmemory=4.5G + limit=8G → 峰值 9G  → 仍危险
maxmemory≈物理内存 55~60% + RDB 挪到从库 → ✓
```

```conf
# 主库：不做 RDB，只做 AOF（或干脆不做持久化）
save ""
appendonly yes

# 关键参数
maxmemory 4gb                  # ≈ 容器 limit 的 50~55%
maxmemory-policy allkeys-lru

# 从库不受 maxmemory 限制（否则全量同步时被自己淘汰）
replica-ignore-maxmemory yes
```

```yaml
# K8s 里更稳的写法：request/limit 别贴太紧
resources:
  requests: { memory: "6Gi", cpu: "2" }
  limits:   { memory: "10Gi", cpu: "4" }
```

**🧠 记忆锚点**
下次看到「Redis 内存没超 maxmemory 却被 OOMKilled」，先问一句「是不是在 bgsave」，然后按物理内存的 55% 反推 maxmemory。

**⚠️ 踩坑提醒**
- `maxmemory` 设成物理内存的 80% 是经典错误，剩下 20% 不够 COW + 碎片 + 客户端缓冲区。
- 客户端输出缓冲区（`client_output_buffer`）不计入 maxmemory，慢消费者 + 大结果集也能把内存打爆。
- 容器里一定显式设 `maxmemory`，Redis 读不到宿主机 cgroup 限制时会按宿主机内存算淘汰（新版本已改进，但别赌版本）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 182：网络抖了一下，从库开始全量同步 —— repl-backlog-size 默认只有 1MB

**📍 场景还原**
主从架构，某天网络设备割接，抖动约 40 秒。恢复后主库 CPU 打满、从库 `loading` 持续 6 分钟，业务侧读请求全部超时。更糟的是之后每天都会「自发」全量同步一次，越来越频繁。

**🔍 问题定位**
```bash
INFO replication   # 主库
# sync_full:37        ← 全量同步次数，从 0 涨到 37
# sync_partial_ok:2   ← 增量成功次数，少得可怜
# repl_backlog_size:1048576   ← 默认 1MB！
```
1MB 的环形缓冲区，按 2 万写/秒算，**不到 1 秒就被覆盖**。从库断连 40 秒，重连时想要的 offset 早已被覆盖，只能全量。而全量又加重主库负担 → 主库更慢 → 从库更容易超时断开 → 又一次全量，形成雪崩循环。

**💡 解决方案**

```text
repl_backlog_buffer（环形）
┌──────────────────────────────────────────┐
│ 已覆盖旧数据 │◄── slave 想读这里 ✗ → 全量 │
└──────────────────────────────────────────┘
size=1MB  断连 1s 就全量
size=64MB 断连 30~60s 仍能增量 ✓  (经验：按 write QPS × 最大容忍断连秒数 × 命令平均字节)

公式：repl-backlog-size ≈ 写入速率(B/s) × 断连容忍时间(s) × 2
例：5MB/s × 60s × 2 ≈ 512MB（太大就减小容忍时间）
```

```conf
# 主库
repl-backlog-size 256mb
repl-backlog-ttl 3600          # 无从库连接后多久释放（默认就够）

# 从库
replica-serve-stale-data yes   # 同步中仍可读旧数据（默认yes，别关）
repl-diskless-sync yes         # 无盘复制，省磁盘IO
repl-diskless-sync-delay 5     # 等 5 秒聚合同一批从库，避免多次 fork

# 全量同步限速，防止把主库带宽吃干
client-output-buffer-limit replica 512mb 128mb 60
```

```bash
# 排查套路：先看是不是在全量，再看为什么
INFO replication | egrep 'master_link_status|master_repl_offset|sync_full|sync_partial'
# offset 差 = master_repl_offset - slave_repl_offset
# 持续增长且从库永远追不上 → 写入速度 > 复制带宽，得扩容或拆分
```

**🧠 记忆锚点**
下次从库「总是 loading」或主库 CPU 莫名飙高，先看 `sync_full` 计数——涨得快就是 backlog 太小或复制带宽不够。

**⚠️ 踩坑提醒**
- `repl-backlog` 是**所有从库共享一份**，不是每个从库一份，所以不用乘从库数量（这点经常被搞反）。
- 从库数量多时，`repl-diskless-sync-delay` 能让它们共用一次 fork 的 RDB，别设成 0。
- 全量同步期间主库内存会多出一份「复制缓冲区」，大实例要预留。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 183：哨兵切主之后，旧主库的 300 条写入凭空消失 —— 脑裂

**📍 场景还原**
三节点哨兵 + 一主两从。某次机房网络分区，哨兵把从库提成新主库，业务恢复。但事后对账发现：切换瞬间有 300 多条写命令「写成功了但数据没了」——客户端明明收到 OK，最终数据里却没有。

**🔍 问题定位**
典型的**脑裂（split-brain）**：网络分区后旧主库还活着，客户端连的还是旧主库，写入照常返回 OK；但旧主库和从库已经断开，这些写命令没有同步出去。哨兵把从库提升为新主库后，旧主库降级重新全量同步，**那 300 条写就从世界上消失了**。

Redis 主从是**异步复制**，写主库即返回，天生没有共识算法保证。所以只能「减少丢失」，不能「消除丢失」。

**💡 解决方案**

```text
时间线（脑裂）
t0  网络分区：master ─╳─ slave1/slave2
t1  master 仍接受写入（300 条，本地成功）✗
t2  sentinel 达 quorum，提升 slave1 为新 master
t3  分区恢复，旧 master 降级 → 全量同步新 master
t4  300 条写入被新数据覆盖 → 永久丢失

防御：让旧 master 在孤立时「自己拒写」
┌────────────────────────────────────────┐
│ min-replicas-to-write 1                │
│ 可用从库 < 1 个 → 直接报错拒写 ✓        │
│ min-replicas-max-lag 10                │
│ 从库延迟 > 10s → 视为不可用             │
└────────────────────────────────────────┘
```

```conf
# 主库 redis.conf（Redis 5+ 参数名，老版本叫 min-slaves-*）
min-replicas-to-write 1
min-replicas-max-lag 10
```

```java
// 应用侧兜底：写失败要能感知，别吞异常
try {
    redis.opsForValue().set(key, value);
} catch (RedisSystemException e) {
    // NOT enough good replicas to write → 降级到 DB 直写
    log.error("Redis 拒写（可能脑裂保护触发），走 DB 降级", e);
    fallbackToDb(key, value);
}
```

**🧠 记忆锚点**
下次设计「Redis 里有不能丢的数据」的方案，就想到 `min-replicas-to-write` + 应用层降级，并明确写下「Redis 不保证强一致」这句话。

**⚠️ 踩坑提醒**
- 这两个参数**本身也会造成不可用**：从库全挂时主库直接拒写，必须配合降级逻辑，否则故障面扩大。
- 它只能「减少」丢失窗口，哨兵切换那几秒内仍可能丢——真要零丢失，就得换 Raft 系产品（etcd）或走 DB 事务。
- 哨兵节点数必须是奇数且 ≥3，`quorum` 与 `majority` 是两个不同的数，别只配一个。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 184：上线分片后一直报 CROSSSLOT —— MOVED / ASK / hash tag 三件事

**📍 场景还原**
订单量上来后从单机迁到 Redis Cluster（3 主 3 从）。迁移当天两波故障：
1. 批量下单接口报 `CROSSSLOT Keys in request don't hash to the same slot`；
2. 运维 `reshard` 迁槽位时，部分请求报 `ASK 1234 10.0.0.5:6379`，客户端 SDK 不认识，直接抛异常。

**🔍 问题定位**
Cluster 把 key 空间切成 **16384 个槽（slot）**，`CRC16(key) % 16384`。三类重定向语义完全不同：

| 响应 | 含义 | 客户端该怎么做 | 生命周期 |
|---|---|---|---|
| `MOVED slot ip:port` | 槽位**已经**归属别的节点 | 更新本地槽位映射表后重试 | 永久 |
| `ASK slot ip:port` | 槽位**正在迁移**，这个 key 已搬走 | 先发 `ASKING`，再发原命令 | 临时，迁移结束即失效 |
| `CROSSSLOT` | 一条命令里的多个 key 不在同一槽 | 不能重试，必须改 key 设计 | — |

`MGET order:1 order:2`、`SUNION`、`事务`、`Lua 脚本`都要求所有 key 同槽。

**💡 解决方案**

```text
hash tag：用 {} 把「决定槽位的部分」框起来
  order:{1001}:info      ┐
  order:{1001}:items     ├─ CRC16("1001") → 同一槽 ✓
  order:{1001}:amount    ┘
  order:1001:info        ✗ 各自算 CRC16，可能不同槽 → CROSSSLOT
```

```java
// 错误：多 key 跨槽
List<String> list = redis.opsForValue().multiGet(
        Arrays.asList("order:1", "order:2", "order:3"));  // ✗ CROSSSLOT

// 正确一：加 hash tag，把同批 key 固定到一个用户/租户维度
// key 规范：order:{userId}:orderId
List<String> keys = ids.stream()
        .map(id -> "order:{" + userId + "}:" + id)
        .collect(Collectors.toList());
List<String> list = redis.opsForValue().multiGet(keys);   // ✓ 同槽

// 正确二：按槽分组，逐组 MGET（客户端分片失败时的通用兜底）
Map<Integer, List<String>> bySlot = keys.stream()
        .collect(Collectors.groupingBy(k -> JedisClusterCRC16.getSlot(k)));
bySlot.values().forEach(group -> redis.opsForValue().multiGet(group));
```

```yaml
# Lettuce（Spring Boot 默认）原生支持 MOVED/ASK，但要开启拓扑刷新
spring:
  data:
    redis:
      cluster:
        nodes: 10.0.0.1:6379,10.0.0.2:6379,10.0.0.3:6379
        max-redirects: 5
      lettuce:
        cluster:
          refresh:
            adaptive: true      # 遇到 MOVED 自动刷新拓扑
            period: 30s
```

**🧠 记忆锚点**
下次 Cluster 报 CROSSSLOT，就想到「给 key 加 `{}` hash tag 把同批 key 绑到一个槽」；看到 ASK 就是「正在迁槽，别当永久错误处理」。

**⚠️ 踩坑提醒**
- hash tag 只取**第一个** `{}` 里的内容，`{a}{b}` 只认 `a`。
- 全用同一个 tag（如 `{order}`）会把所有 key 塞进一个槽，等于退化成单机——分片就白做了。
- `ASK` 必须在**同一条连接**上紧接着发 `ASKING`，连接池换连接会失效；客户端要升级到支持这套协议的版本。
- 迁槽期间 `KEYS`/`SCAN` 类遍历会漏 key，运维窗口别用它做数据校验。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 185：集群「假死」30 秒自动切主 —— cluster-node-timeout 调反了

**📍 场景还原**
Cluster 上线后，业务高峰偶尔出现「0.5~1 秒的批量超时」，随后集群自己恢复。日志里能看到 `CLUSTERDOWN The cluster is down`，但 `CLUSTER INFO` 过后又是 `cluster_state:ok`。运维一开始以为网络问题，抓包发现是 Redis 节点之间互相 PING 超时。

**🔍 问题定位**
```bash
CLUSTER INFO | egrep 'cluster_state|cluster_slots_pfail|cluster_slots_fail|known_nodes'
# cluster_state:ok
# cluster_slots_pfail:0
# cluster_slots_fail:0
```
问题出在两个参数上：
1. `cluster-node-timeout 15000`（15s）—— 高峰时主线程被大 key 阻塞超过 15s，其他节点判定它挂了，触发 failover；等它恢复又被加回来，来回切。
2. `cluster-require-full-coverage yes`（默认）—— **任何一个槽不可用，整个集群拒服**，一个小节点抖动全场瘫痪。

**💡 解决方案**

```text
cluster-node-timeout 的取舍
┌──────────────────────────────────────────────┐
│ 太小（如 3s）→ 一次 GC/大key 就被判死 → 频繁切主 ✗│
│ 太大（如 60s）→ 真挂了要 60s 才发现 → 长时间不可用 ✗│
│ 经验值：5s ~ 15s，且必须 > 正常 P999 命令耗时 × 3  │
└──────────────────────────────────────────────┘
```

```conf
# 1) 按实测延迟定，不要抄配置
cluster-node-timeout 8000

# 2) 允许部分槽不可用时集群继续服务（可用性优先）
cluster-require-full-coverage no

# 3) 迁槽/扩缩容时降低业务影响
cluster-migration-barrier 1        # 每个主库至少保留 1 个从库才允许迁移
cluster-allow-replica-migration yes

# 4) 单实例内存别太大：迁槽是按 key 搬的，大实例迁移极慢
```

```bash
# 日常巡检三连（放大招之前先看清健康度）
redis-cli --cluster check 10.0.0.1:6379
redis-cli --cluster info  10.0.0.1:6379
CLUSTER NODES | awk '{print $2,$3,$9}'   # 看有没有 fail?/handshake
```

**🧠 记忆锚点**
下次集群「自己好了」或「一会儿就恢复」，就先看 `cluster-node-timeout` 是不是比业务最长阻塞还短，再看 `cluster-require-full-coverage` 是不是默认的 yes。

**⚠️ 踩坑提醒**
- `cluster-node-timeout` 改小不是「更灵敏」，是「更容易误判」；高频切主造成的脑裂比超时本身更危险。
- `cluster-require-full-coverage no` 会让部分 key 直接报 `CLUSTERDOWN`，业务要有降级或重试到其他 key 的能力。
- 扩缩容要在低峰做，`reshard` 的 `--cluster-pipeline` 别开太大，会打满源节点带宽。
- 三主三从是**最少**配置，`cluster-node-timeout` × `quorum` 相关的时间叠加要一起算故障恢复时长。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 186：内存 5G 用满但 key 只有 3G —— 碎片率 1.8 怎么治

**📍 场景还原**
监控告警「Redis 内存使用率 92%」，但业务坚称数据量没涨。登上去看 `used_memory_human:4.8G`，`used_memory_dataset` 才 3.2G，差出来 1.6G 找不到主。开始怀疑是不是有隐藏 key 没删干净。

**🔍 问题定位**
```bash
INFO memory
# used_memory:5153960755
# used_memory_rss:9277129359
# mem_fragmentation_ratio:1.80    ← 关键指标
# mem_fragmentation_bytes:4123 MB
```
`mem_fragmentation_ratio = used_memory_rss / used_memory`：
- `> 1.5`：碎片偏高（分配器拿到的物理内存远多于实际数据）
- `1 ~ 1.5`：正常
- `< 1`：**危险信号**，说明部分内存被交换到 swap 了，性能会断崖下跌

碎片成因：频繁增删不同大小的 key（尤其大 value 反复覆盖），jemalloc 按 size class 分配，空闲块凑不出合适尺寸就白占着。

**💡 解决方案**

```text
碎片治理三步
┌─────────────────────────────────────────────────────┐
│ ① 确认是不是真碎片                                  │
│    ratio > 1.5 且 dataset 远小于 rss → 是           │
│ ② 首选：重启/主从切换（100% 回收，但要选窗口）      │
│ ③ 次选：在线整理 activedefrag（CPU 换内存）         │
└─────────────────────────────────────────────────────┘
```

```conf
# Redis 4.0+ 在线碎片整理
activedefrag yes
active-defrag-ignore-bytes 200mb     # 碎片量小于 200MB 不值得整理
active-defrag-threshold-lower 10     # 碎片率超 10% 才启动
active-defrag-threshold-upper 100    # 超 100% 全力整理
active-defrag-cycle-min 5            # 至少占用 5% CPU
active-defrag-cycle-max 25           # 最多占用 25% CPU（别让它抢主线程）
active-defrag-max-scan-fields 1000
```

```bash
# 确认整理是否在工作
MEMORY STATS | egrep 'allocator|fragmentation'
MEMORY DOCTOR                    # 一行诊断，最省事
# 治本：key 规范 —— 避免 value 大小剧烈波动，大 Hash 拆分，用 UNLINK 大 key
```

**🧠 记忆锚点**
下次「内存告警但数据量没变」，先跑 `MEMORY DOCTOR` 和 `mem_fragmentation_ratio`，>1.5 就是碎片，不是 key 泄漏。

**⚠️ 踩坑提醒**
- `ratio < 1` 说明在用 swap，这是**性能事故**不是省内存，赶紧查 `vm.swappiness` 和宿主机内存。
- `activedefrag` 会消耗 CPU，IO 密集或已经 CPU 打满的实例别开，选低峰重启更划算。
- 主从切换回收碎片的前提是「从库是干净的」（刚重启/刚全量同步），否则切过去碎片还在。
- 碎片率是**单实例**指标，`used_memory` 里还包含复制缓冲区、AOF 缓冲区、客户端缓冲区，别全算到数据集头上。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 187：到底是 Redis 慢还是网络慢 —— 四层定位法

**📍 场景还原**
「接口偶尔慢一下」，一堆人围着 Redis 猜。有人说大 key，有人说网络抖，有人说 CPU 不够。改配置改了一周，问题依旧，因为**根本没人先分清是哪一层慢**。

**🔍 问题定位**
按「离 Redis 内核从近到远」四层依次排除，先别改任何配置：

```bash
# ① OS / 硬件层：Redis 自己能跑多快（不连网络）
redis-cli --intrinsic-latency 60
# Max latency so far: 72 microseconds   → 基线健康（<1ms）
# 若这里就 5ms+ → 虚拟机超卖/CPU 降频/网卡中断绑定问题，改 Redis 没用

# ② Redis 内部事件层：有没有 fork / AOF fsync / 过期集中删除
CONFIG SET latency-monitor-threshold 100
LATENCY LATEST
LATENCY HISTORY fork

# ③ 命令层：有没有慢命令（O(N) 或大 key）
CONFIG SET slowlog-log-slower-than 5000     # 5ms
CONFIG SET slowlog-max-len 500
SLOWLOG get 10

# ④ 客户端/网络层：往返次数与连接方式
redis-cli --latency-history -i 1
INFO stats | egrep 'instantaneous_ops_per_sec|total_net_input_bytes|rejected_connections'
```

**💡 解决方案**

```text
四层定位决策
┌────────────────────────────────────────────────┐
│ ① --intrinsic-latency 差？                     │
│     └─ 是 → 主机/OS/虚拟化问题（换机型）        │
│ ② LATENCY LATEST 有 fork/aof-fsync？           │
│     └─ 是 → 持久化配置问题（见窍门178/179）     │
│ ③ SLOWLOG 有 O(N) 大 key 命令？                │
│     └─ 是 → 改数据结构 / 拆 key / 换命令        │
│ ④ 前三层都干净，才轮到网络与客户端              │
│     └─ pipeline / 长连接 / 连接池大小 / 就近部署 │
└────────────────────────────────────────────────┘
```

```conf
# 网络层优化（前三层健康时才做）
# Redis 6.0+ 多线程 IO：注意只多线程收发包，命令执行仍是单线程
io-threads 4                  # 建议 = CPU 核数的 3/4，最大 8
io-threads-do-reads yes
```
```java
// 客户端侧：批量场景用 pipeline，别 for 循环单发
redis.executePipelined((RedisCallback<Object>) conn -> {
    ids.forEach(id -> conn.stringCommands().get(("stock:" + id).getBytes()));
    return null;
});
// 连接池：maxTotal 别设 500+，超过 Redis 处理能力只是排队
```

**🧠 记忆锚点**
下次「Redis 慢」，开口第一句固定是：先跑 `--intrinsic-latency` 定基线，再看 `LATENCY LATEST`，最后才看 `SLOWLOG`。

**⚠️ 踩坑提醒**
- `io-threads` 设成 16 在小实例上反而更慢（线程上下文切换），4~8 足够。
- `SLOWLOG` 的耗时**不含网络传输和排队**，客户端看到的慢 ≠ Redis 慢。
- `--intrinsic-latency` 期间 Redis 是阻塞的，**生产环境别跑 60 秒**，用 5 秒或在从库跑。
- 排查顺序错了会一直「优化无效」，先把层分清了再动手。

**难度标签**：⭐⭐⭐⭐ 高级

---

### 💡 学习建议

**这个板块（Redis 持久化/集群/调优）的下一步：**

1. **先画图再背参数**。把「写命令 → AOF buffer → fsync → 磁盘」「fork → COW → RDB」两条路径各画一遍，参数自然就记住了。参数表背下来不会用，路径图会用了参数跑不掉。
2. **动手必做**：本机起一主两从 + 3 哨兵（Docker Compose 十分钟搞定），手动 `DEBUG SLEEP 20` 模拟主库阻塞，观察哨兵日志和切换过程——比看十篇文章都管用。
3. **必读源码/文档三篇**：Redis 官方 persistence、replication、latency 三章文档（英文原版，比二手博客准）。中文补充看《Redis 核心技术与实战》脑裂那一讲。
4. **面试高频连接**：Redis 为什么快（单线程 + IO 多路复用 + 内存）→ 单线程的代价是什么（阻塞）→ 怎么避免阻塞（fork/AOF/大 key）→ 高可用怎么保证（主从/哨兵/Cluster）→ 高可用又带来了什么新问题（脑裂/一致性）。这一条链路能串起整个板块。
5. **和 WMS 项目结合**：把库存预热从「单机 Redis」改成「主从 + 哨兵」部署一遍，重点观察 `min-replicas-to-write` 打开后，主库与从库同时故障时接口的表现和降级日志。

**下期预告**：板块轮换将进入新增进阶方向（Redis 之外的高可用/性能主题），继续保持「现象 → 定位 → 方案」的场景化记法。

---

**📚 本期参考来源**
- Redis 官方文档 · Diagnosing latency issues：https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/
- Redis 官方文档 · Latency monitoring：https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency-monitor/
- Redis 官方文档 · Persistence (RDB/AOF/rewrite)：https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- Redis 官方文档 · Replication（repl-backlog）：https://redis.io/docs/latest/operate/oss_and_stack/management/replication/
- Redis 官方文档 · Sentinel 分区一致性（min-replicas-to-write）：https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/
- Redis 官方文档 · Cluster specification（MOVED/ASK）：https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
- 掘金《Redis 性能排查指南》（slowlog/latency/bigkey 排查实践）：https://juejin.cn/post/7029584723751993351
- 掘金《Redis 优化之 THP 关闭透明大页》：https://blog.csdn.net/qq_34556414/article/details/107192291
- CSDN《Redis Cluster 集群运维实战：槽位迁移、MOVED/ASK 重定向与扩缩容》：https://blog.csdn.net/qq_29029209/article/details/167040358
- 小林 coding《主从复制是怎么实现的》（repl_backlog 环形缓冲）：https://www.xiaolincoding.com/redis/cluster/master_slave_replication.html
- 极客时间《Redis 核心技术与实战》33 讲 · 脑裂：一次奇怪的数据丢失
- 阿里云文档《Redis 内存碎片》（mem_fragmentation_ratio 判断标准）：https://help.aliyun.com/zh/das/user-guide/memory-fragmentation

> 注：部分案例细节基于社区通用故障模式与官方文档机理综合整理，参数取值请以自己实例的压测与监控数据为准。


---
