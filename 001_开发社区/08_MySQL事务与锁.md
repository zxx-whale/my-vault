# MySQL事务与锁

> 事务隔离级别、死锁排查、间隙锁
> 共 10 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 438：一条 UPDATE 把整张表锁了 —— 行锁是加在索引上的，不是加在行上的]]
- [[#窍门 439：死锁 1213 和锁等待超时 1205 不是一回事 —— 处理方式完全不同]]
- [[#窍门 440：死锁重试必须重试整个事务，不是最后一条 SQL]]
- [[#窍门 441：交叉更新顺序死锁 —— 所有事务按同一顺序加锁（实测零死锁）]]
- [[#窍门 442：SELECT FOR UPDATE 查不存在的记录再 INSERT —— RR 下两个并发事务必死锁，用唯一索引兜底更稳]]
- [[#窍门 443：RR 并没有完全解决幻读 —— 两个"违和"场景]]
- [[#窍门 444：互联网大厂为什么把默认隔离级别 RR 改成 RC —— 以及改的前提条件]]
- [[#窍门 445：Lock wait timeout 排查 —— 先用 innodb_trx 找到那个"忘了提交"的长事务]]
- [[#窍门 446：UPDATE 一条不存在的记录也会锁间隙 —— "改空"也可能引发连环阻塞]]
- [[#窍门 447：读懂 LATEST DETECTED DEADLOCK —— 死锁日志只保留"最近一次"，且看不到完整语句]]

---

## 窍门 438：一条 UPDATE 把整张表锁了 —— 行锁是加在索引上的，不是加在行上的

**📍 场景还原**
一位后端工程师的批量结算接口：按业务单号批量更新订单状态（Spring Boot + 声明式事务，表 `BIZ_ORDER`，条件列 `ORDER_NO` 上没建索引）。低峰期一切正常，一到批量任务并发就出事——DB 的 CPU 并不高，但活跃连接数飙满、应用线程池被拖垮、前端大面积超时。第一反应是"连接池不够"，加了连接数，情况反而更糟。

**🔍 问题定位**
单条执行 UPDATE 很快，慢查询日志也没超慢 SQL。但 `SHOW PROCESSLIST` 里一大片会话 State 是 **`Waiting for lock`**——这些会话不是在算，是在**排队等锁**，所以加连接数只会让排队的人更多。再 `EXPLAIN` 那条 UPDATE：

```sql
UPDATE BIZ_ORDER SET STATUS=2 WHERE ORDER_NO='A001';
-- EXPLAIN: type=ALL → 全表扫描
```

**根因**：InnoDB 的行锁是**加在索引记录上**的。`UPDATE`/`DELETE` 的 WHERE 没走索引时，InnoDB 只能全表扫描，并对**扫描到的每一行**（RR 下还连间隙一起）加 Next-Key Lock——即使最终只更新 1 行，加锁的是全表所有行。两个批量任务交叉踩锁，死锁与大面积等锁同时爆发。

**💡 解决方案**
上线前对 UPDATE/DELETE 也做 EXPLAIN，期望 `type=ref/range`，出现 `type=ALL` 就是全表加锁：

```sql
-- ✗ 错误认知：只更新1行就只锁1行
UPDATE BIZ_ORDER SET STATUS=2 WHERE ORDER_NO='A001';  -- ORDER_NO无索引

-- ✓ 正确：给业务列建索引 + 上线前EXPLAIN验证
CREATE INDEX idx_order_no ON BIZ_ORDER(ORDER_NO);
EXPLAIN UPDATE BIZ_ORDER SET STATUS=2 WHERE ORDER_NO='A001';
-- 期望输出: type=ref, key=idx_order_no
```

```
┌─────────────────────────────────────────────────────────┐
│  UPDATE ... WHERE 无索引列                              │
└──────────────────────┬──────────────────────────────────┘
                       ▼
        ┌── 全表扫描逐行加 Next-Key Lock ──┐
        │  行1🔒 行2🔒 行3🔒 ... 行N🔒     │
        │  = 等效锁全表（即使只改1行）      │
        └──────────────────────────────────┘
                       ▼
     其他事务的任何行更新 → 全部排队 → 1205超时
```

| 写法 | 扫描方式 | 锁范围 | 并发影响 |
|------|---------|--------|---------|
| ✗ WHERE 无索引列 | ALL 全表扫 | 全表所有行+间隙 | 任何并发写全部阻塞 |
| ✓ WHERE 走索引等值 | ref | 命中的行 | 只阻塞同行冲突 |

**🧠 记忆锚点**
下次遇到"单条SQL不慢但并发全卡死"就想到：UPDATE 的 WHERE 没走索引 = 锁全表，先 `EXPLAIN UPDATE` 验证。

**⚠️ 踩坑提醒**
① 索引失效不只是慢，还会**放大锁范围**：varchar 列传数字、条件上套函数、`LIKE '%x'`、不满足最左前缀，都会让 UPDATE 悄悄退化成全表加锁。② CPU 不高 ≠ 数据库没问题，锁争用的典型画像恰恰是"CPU 低 + 连接数满 + Waiting for lock 一大片"。

**来源**：CSDN《一条UPDATE把整张表锁了：MySQL死锁与锁等待超时排查》 https://blog.csdn.net/xdsfsadfas/article/details/171308494

**难度标签**：⭐⭐⭐

---


---

## 窍门 439：死锁 1213 和锁等待超时 1205 不是一回事 —— 处理方式完全不同

**📍 场景还原**
同一个批量接口，日志里时而出现 `Deadlock found when trying to get lock; try restarting transaction`（错误码 1213），时而接口集体挂住约 50 秒后抛 `Lock wait timeout exceeded`（错误码 1205）。团队把两者混为一谈，统一"加个重试"，结果反复踩坑。

**🔍 问题定位**
两者机制完全不同：1213 是 InnoDB **检测到循环等待**（环形成的那一刻，实测约 1.3 秒）就主动回滚代价小的一方；1205 是**没成环、只是排队太久**——通常是某个长事务持锁不放，等待者排队等满 `innodb_lock_wait_timeout`（默认 50s）才超时。把 1205 也当死锁重试，等于让排队者反复插队，争用更激烈。

**💡 解决方案**

```
┌────────────────────┬──────────────────────┬──────────────────────┐
│                    │ 死锁 1213            │ 锁等待超时 1205      │
├────────────────────┼──────────────────────┼──────────────────────┤
│ 触发机制           │ 检测到循环等待(成环) │ 没成环，排队太久     │
│ 报错时机           │ 立即（环形成瞬间）   │ 等满50s才报          │
│ 谁失败             │ 被选中的"小事务"回滚 │ 等待者超时回滚       │
│ 正确处理           │ 重试整个事务+退避    │ 解决长事务/锁范围    │
│ 调大timeout有用吗  │ 无关（当场已处理）   │ 无用，治标不治本     │
└────────────────────┴──────────────────────┴──────────────────────┘
```

排查四件套（按顺序执行）：

```sql
-- ① 最近一次死锁详情：谁持有什么、在等什么、回滚了谁
SHOW ENGINE INNODB STATUS\G

-- ② 谁在等锁
SHOW PROCESSLIST;

-- ③ 长事务（持锁最久的那个往往是元凶）
SELECT trx_id, trx_started, trx_state, trx_mysql_thread_id, trx_query
FROM information_schema.innodb_trx ORDER BY trx_started;

-- ④ 锁与等待关系（MySQL 8.0；5.7 用 innodb_locks/innodb_lock_waits）
SELECT * FROM performance_schema.data_locks;
SELECT * FROM performance_schema.data_lock_waits;
```

**🧠 记忆锚点**
下次看到锁相关报错先分清：**秒报 1213 = 死锁环（重试整个事务）**，**挂 50 秒报 1205 = 长事务持锁（去 innodb_trx 找元凶）**。

**⚠️ 踩坑提醒**
`innodb_lock_wait_timeout` 调大不能减少死锁——死锁检测开着时死锁当场就被处理，与该超时无关；调大只会让"忘了提交的事务"把别人拖得更久。

**来源**：CSDN 同上文；Surinch《MySQL死锁1213实测》 https://surinch.com/resources/mysql-deadlock-1213-innodb-status-gap-lock

**难度标签**：⭐⭐⭐

---


---

## 窍门 440：死锁重试必须重试整个事务，不是最后一条 SQL

**📍 场景还原**
团队看到死锁报错提示 `try restarting transaction`，就直接在 catch 里重试抛错的那条 UPDATE。结果：死锁反而更频繁，且偶发出现"数据少了一部分修改"的诡异现象。

**🔍 问题定位**
1213 的 SQLSTATE 是 40001，含义是**整个事务已经被 InnoDB 回滚**。只重试最后一条语句时：① 前面已执行语句的修改早已回滚，重试单条等于在"半个事务"上操作，事务边界全乱；② 多个失败事务在同一瞬间一起重试，等于把争用放大一整轮。Surinch 实测：相反顺序转账场景，受害方 1.3 秒报 1213，另一方 2.3 秒正常提交——死锁是**环形成瞬间**就被处理了，重试单条毫无意义。

**💡 解决方案**

```java
// ✗ 错误：只重试抛错的那条语句
try { updateOrder(no); } catch (DeadlockLoserDataAccessException e) {
    updateOrder(no);  // 前面的修改已回滚，事务边界已乱
}

// ✓ 正确：重试整个事务方法 + 有限次数 + 退避
@Retryable(
    retryFor = DeadlockLoserDataAccessException.class,
    maxAttempts = 3,
    backoff = @Backoff(delay = 100, multiplier = 2, random = true)  // 全抖动防重试风暴
)
@Transactional
public void settleOrder(String orderNo) {
    // 从 BEGIN 重新开始：查询→远程校验(移出事务外更好)→更新→提交
    orderMapper.updateStatus(orderNo, SETTLED);
}
```

```
死锁发生 → InnoDB 已回滚整个事务
    │
    ├─ ✗ 重试单条SQL：在残缺状态上继续，数据不一致
    └─ ✓ 重试整个@Transactional方法：重新BEGIN，状态干净
              └─ 必须加退避 + 上限，否则N个事务同时重试=新一轮互踩
```

**🧠 记忆锚点**
下次 catch 到 1213 就想到：**事务已整体回滚，重试对象是"整个事务方法"+有限次数+退避**，绝不重试单条 SQL。

**⚠️ 踩坑提醒**
无限重试在高并发下是灾难放大器；重试风暴的解法是随机退避（jitter），让失败方错峰重入。

**来源**：CSDN 同上文（弯路二）；Surinch 实测一

**难度标签**：⭐⭐⭐

---


---

## 窍门 441：交叉更新顺序死锁 —— 所有事务按同一顺序加锁（实测零死锁）

**📍 场景还原**
两笔方向相反的转账同时发生：事务 A 按 `[id=1, id=2]` 顺序更新，事务 B（晚 0.3 秒开始）按 `[id=2, id=1]` 顺序更新。A 锁住 id=1 去等 id=2，B 锁住 id=2 去等 id=1——成环，B 被 InnoDB 当场回滚报 1213。批量接口里单号顺序来自请求体/Map/并行流，天然不保证一致，这类死锁极其常见。

**🔍 问题定位**
Surinch 在 MySQL 8.0.46 上两轮实测：会话 A（1→2）2.314 秒提交成功；会话 B（2→1）1.314~1.330 秒即报 `ERROR 1213 (40001)` 被选为受害者回滚。InnoDB 选受害者看事务"代价"（改动行数、锁数量），通常回滚改得少的那个——**不能指望固定是后来的那个**。

**💡 解决方案**
固定加锁顺序是避免死锁最有效的手段。Surinch 实测：两边都按 id 升序 FOR UPDATE 后，第二个事务等 1 秒后正常提交（2.01 秒），零死锁。

```java
// ✓ 所有事务按同一顺序加锁：先排序，再更新
List<String> sorted = new ArrayList<>(orderNos);
Collections.sort(sorted);  // 统一按主键/业务单号升序
for (String no : sorted) {
    orderMapper.updateStatus(no, SETTLED);
}
```

```
✗ 交叉顺序（死锁）              ✓ 统一升序（无死锁）
A: 锁1 ──等2──┐                A: 锁1 → 锁2 → 提交
B: 锁2 ──等1──┘ ← 成环！       B:      等1 → 锁2 → 提交
                               （B只是排队，永不成环）
```

**🧠 记忆锚点**
下次写批量更新就想到：**入口先 Collections.sort 统一顺序**，加锁顺序全局一致 = 死锁的循环等待条件被破坏。

**⚠️ 踩坑提醒**
① 排序键要用稳定、全局唯一的键（主键/唯一业务号），用时间戳等会变的字段排序等于没排。② 短事务同样关键：锁持有时间越短，环形成的窗口越小。

**来源**：Surinch 实测一；CSDN 同上文（真凶二）

**难度标签**：⭐⭐⭐

---


---

## 窍门 442：SELECT FOR UPDATE 查不存在的记录再 INSERT —— RR 下两个并发事务必死锁，用唯一索引兜底更稳

**📍 场景还原**
"防重复插入"的经典写法：先 `SELECT ... FOR UPDATE` 查记录是否存在，不存在就 INSERT。开发者以为加了排他锁就安全了，结果上线后并发场景下死锁频发——而且两个事务**根本没有碰同一行数据**。

**🔍 问题定位**
RR 隔离级别下，等值查询**值不存在**时加的是**间隙锁（Gap Lock）**，而间隙锁之间是**兼容**的——两个事务可以同时持有同一段间隙锁。之后各自 INSERT 时申请**插入意向锁（Insert Intention Lock）**，插入意向锁与对方持有的间隙锁冲突，互相卡住 → 死锁。Surinch 实测日志关键词：`locks gap before rec` 和 `insert intention waiting`。

```
t1: 事务A SELECT FOR UPDATE id=5(不存在) → 拿到间隙锁 (3,7)
t2: 事务B SELECT FOR UPDATE id=5(不存在) → 也拿到间隙锁（间隙锁互相兼容！）
t3: 事务A INSERT id=5 → 申请插入意向锁 → 被 B 的间隙锁挡住，等待
t4: 事务B INSERT id=5 → 申请插入意向锁 → 被 A 的间隙锁挡住，等待
    → 死锁环！InnoDB 回滚其中一个，报 1213
```

**💡 解决方案**
Surinch 实测：`order_no` 加**唯一索引 + 保持 RR**，第二个事务等对方提交后得到 `1062 Duplicate entry` 重复键错误——这是一个可捕获、可重试的确定性错误，而不是死锁。

```sql
-- ✓ 根治：唯一索引兜底，去掉先查后插的 FOR UPDATE
ALTER TABLE biz_order ADD UNIQUE INDEX uk_order_no(order_no);

-- 应用侧捕获 1062 冲突转为业务处理（如"订单已存在"）
INSERT INTO biz_order(order_no, amount) VALUES('A001', 100);
-- 冲突时抛 DuplicateKeyException → 捕获后走"已存在"分支
```

| 方案 | 并发行为 | 结果 |
|------|---------|------|
| ✗ 先查(FOR UPDATE)不存在再插入 | 间隙锁互兼容→插入意向锁互斥 | 死锁 1213 |
| ✓ 唯一索引直接 INSERT | 一个成功一个报 1062 | 确定性重复键错误，可捕获 |

**🧠 记忆锚点**
下次写"先查再插"防重就想到：**RR 下查不存在 = 间隙锁，并发必死锁；唯一索引 + 捕获 DuplicateKeyException 才是正解**。

**⚠️ 踩坑提醒**
① 间隙锁只在 RR（及以下某些场景）存在，RC 隔离级别没有间隙锁——但不能靠降级隔离级别来逃避唯一性检查。② "查到存在就不插"同样有竞态：FOR UPDATE 查到的是别人**未提交**的插入时也会阻塞，逻辑上仍需唯一索引兜底。

**来源**：Surinch 实测二 https://surinch.com/resources/mysql-deadlock-1213-innodb-status-gap-lock；掘金《一次并发插入死锁的惨痛教训》 https://juejin.cn/post/7020035209584181255

**难度标签**：⭐⭐⭐⭐

---


---

## 窍门 443：RR 并没有完全解决幻读 —— 两个"违和"场景

**📍 场景还原**
面试标准答案是"RR 解决了幻读"，但开发者在业务里踩到两个反例：① 事务 A 查 id=5 查不到，B 插入 id=5 并提交，A 直接 `UPDATE id=5` 居然更新成功，再查就能查到了；② 事务 A 先普通 select 得 3 条，之后 `select ... for update` 同条件居然得 4 条。

**🔍 问题定位**
RR 下防幻读是两套机制分工的，但各留了一个口子：

- **快照读**（普通 select）靠 MVCC：事务第一条查询时生成 ReadView，后续都看旧快照。但**当前读**（update/insert/delete/for update）永远读最新已提交数据——事务 A 更新了 B 插入的记录后，该记录的 trx_id 变成了 A 自己的事务 id，A 后续快照读就能看到它 → 幻读出现。
- **当前读**（select ... for update）靠 Next-Key Lock 挡住他人插入。但事务 A 如果**先快照读、后当前读**，两次读的数据来源不同（ReadView vs 最新数据），中间别人插入的记录就会"多出来"。

**💡 解决方案**

```
RR 防幻读的两套机制与漏洞：
┌──────────────┬────────────────┬──────────────────────────┐
│ 读类型       │ 防幻读机制     │ 残留漏洞                 │
├──────────────┼────────────────┼──────────────────────────┤
│ 快照读       │ MVCC ReadView  │ 先快照读→别人插入提交    │
│ (普通select) │                │ →自己UPDATE该行→能看见了 │
│ 当前读       │ Next-Key Lock  │ 事务内先快照读后当前读， │
│ (for update) │ 挡住他人插入   │ 中间插入的记录会"多出来" │
└──────────────┴────────────────┴──────────────────────────┘

✓ 防御写法：事务开启后立刻执行当前读
BEGIN;
SELECT * FROM t_test WHERE id > 100 FOR UPDATE;  -- 先当前读，加Next-Key Lock
-- 之后的普通select也不会看到幻影行（间隙已被锁住）
```

**🧠 记忆锚点**
下次遇到"同一事务里两次查询条数不一样"就想到：**RR 只是不完全防幻读，需要精确行数的事务开头就 `FOR UPDATE` 加 Next-Key Lock**。

**⚠️ 踩坑提醒**
`select ... for update` 必须在事务内才有意义——写在自动提交模式下，锁随语句结束立即释放，等于白加还自以为上了锁。

**来源**：小林coding《MySQL可重复读隔离级别，完全解决幻读了吗？》 https://xiaolincoding.com/mysql/transaction/phantom.html

**难度标签**：⭐⭐⭐

---


---

## 窍门 444：互联网大厂为什么把默认隔离级别 RR 改成 RC —— 以及改的前提条件

**📍 场景还原**
生产环境偶发死锁和锁等待，DBA 建议"把隔离级别从 RR 改成 RC"，开发者疑惑：MySQL 默认就是 RR，降级会不会丢数据一致性？

**🔍 问题定位**
RR 为了防幻读引入了间隙锁（Gap Lock）和临键锁（Next-Key Lock）。锁多了有两个代价：① **死锁概率显著升高**——间隙锁彼此兼容但与插入意向锁互斥，成环路径比 RC 多得多；② **并发度下降**——范围更新锁住的间隙让无关插入也排队。RC 没有间隙锁，只有行锁，冲突面小很多（京东云生产死锁案例的最终修复方案之一就是改 RC）。

**💡 解决方案**
改 RC 有一个**硬前提：binlog 必须用 row 格式**。

```
为什么 binlog 格式是生死线：
RC 下语句执行顺序不再保证串行一致
    ├─ binlog=STATEMENT：主库按实际提交顺序执行，
    │   从库按binlog语句顺序重放 → 顺序不同 → 主从数据不一致 ✗
    └─ binlog=ROW：记录每行改动前后的值（本身幂等）
        从库重放结果与主库一致 → 安全 ✓

-- 改RC前必查（5.7.7+默认row，老版本可能是statement）
SHOW VARIABLES LIKE 'binlog_format';          -- 必须为 ROW
SELECT @@transaction_isolation;               -- 当前级别
```

| 对比项 | RR（默认） | RC（大厂常见） |
|--------|-----------|---------------|
| 间隙锁/临键锁 | 有 | 无 |
| 死锁概率 | 高 | 低 |
| 幻读 | 大部分防住 | 存在（业务需容忍或用锁） |
| binlog 要求 | row/statement 均可 | **必须 row** |

**🧠 记忆锚点**
下次听到"改 RC"就想到：**RC 砍掉间隙锁换并发，前提是 binlog=row**——老库先查 `binlog_format` 再动手。

**⚠️ 踩坑提醒**
① RC 丢失了 RR 的语句级快照一致性，依赖"事务内多次查询结果一致"的业务逻辑（如报表对账）要重新评估。② 半一致读（semi-consistent read）是 RC 特有行为，UPDATE 无法命中时可能释放不匹配行的锁，这既是优化也是行为差异。

**来源**：知乎《MySQL默认数据库隔离级别为什么是RR？而互联网大厂为什么把它修改为RC？》 https://zhuanlan.zhihu.com/p/1933520825392281432；博客园《幻读在InnoDB中是如何解决的》 https://www.cnblogs.com/michael9/p/12358631.html；掘金京东云《一次生产环境数据库死锁问题排查与解决》 https://juejin.cn/post/7265995969689780283

**难度标签**：⭐⭐⭐⭐

---


---

## 窍门 445：Lock wait timeout 排查 —— 先用 innodb_trx 找到那个"忘了提交"的长事务

**📍 场景还原**
线上接口批量报 `Lock wait timeout exceeded`，但重启数据库才几分钟又复现。开发在代码里翻遍了并发逻辑没找到问题——其实元凶可能是一条**执行完业务逻辑却迟迟不提交**的事务（常见于事务里塞了 RPC 调用、循环里逐条处理、或某个手动 BEGIN 后忘记 commit 的运维会话）。

**🔍 问题定位**
1205 的本质是"有人持锁不放"。最快定位法是查 `information_schema.innodb_trx`——它列出**所有未提交的活跃事务**，按开始时间排序，`trx_started` 距今越久越可疑；结合 `trx_mysql_thread_id`（即 processlist 的 Id）可以 `KILL` 掉止血。

**💡 解决方案**

```sql
-- ① 找长事务：trx_started 早、还在 Running 的就是嫌疑人
SELECT trx_id, trx_started, trx_state,
       trx_mysql_thread_id AS processlist_id, trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;

-- ② 止血：杀掉持锁会话（先和业务确认！）
KILL <processlist_id>;

-- ③ MySQL 8 看阻塞链：谁在等谁的锁
SELECT * FROM performance_schema.data_lock_waits;
-- LOCKED_BY_THREAD → 被谁阻塞；REQUESTING_THREAD → 谁在等
```

```
排查决策树：
接口报1205
 ├─ innodb_trx 有 trx_started 很久的事务？
 │    ├─ 是 → 长事务持锁（事务里塞RPC/忘commit）→ KILL止血+缩事务治本
 │    └─ 否 → SHOW PROCESSLIST 看 Waiting for lock 的SQL
 │         └─ WHERE 没走索引？→ EXPLAIN UPDATE → 建索引
 └─ data_lock_waits 看阻塞链，顺藤摸瓜到根
```

**🧠 记忆锚点**
下次遇到 1205 第一条命令就是 `SELECT ... FROM information_schema.innodb_trx ORDER BY trx_started`——**先找持锁最久的事务，再谈优化**。

**⚠️ 踩坑提醒**
① 事务里塞远程调用/RPC 是长事务头号来源：锁从第一次 UPDATE 就开始持有，直到方法结束才释放，中间几百毫秒的 RPC 让排队者白等——把 RPC 移到事务外。② KILL 是止血不是治本，第二天还会复发。

**来源**：博客园潇湘隐者《MySQL如何找出未提交事务信息》 https://www.cnblogs.com/kerrycode/p/11013479.html；CSDN 同上文（真凶四）

**难度标签**：⭐⭐⭐

---


---

## 窍门 446：UPDATE 一条不存在的记录也会锁间隙 —— "改空"也可能引发连环阻塞

**📍 场景还原**
京东云技术团队的线上死锁案例：批量任务里执行 `UPDATE ... WHERE order_no='NOT_EXIST'`（值不存在，本应"无操作"），却把后续其他事务的 INSERT 全部挡住了。开发者百思不解：改了个寂寞，怎么会有锁？

**🔍 问题定位**
RR 下，**等值条件不命中时加的不是行锁，而是该值所在区间的间隙锁**（防止幻影行插入）。这意味着一条"什么都没改"的 UPDATE 会锁住一个区间，任何事务想往这个区间 INSERT 都要排队。京东云案例中叠加"第二个事务也要进同一间隙"，插入意向锁互斥成环，最终死锁。

```sql
-- RR下等值不命中 → 锁住 'NOT_EXIST' 所在的间隙，而不是"无操作"
UPDATE BIZ_ORDER SET STATUS=2 WHERE ORDER_NO='NOT_EXIST';
-- 此后任何事务 INSERT 落入该区间的记录 → 等待直到本事务提交
```

**💡 解决方案**

```
RR 等值查询的加锁规则速查：
┌────────────────────────────┬────────────────────────────┐
│ 条件命中情况               │ 加锁类型                   │
├────────────────────────────┼────────────────────────────┤
│ 唯一索引等值，命中         │ 仅记录锁（不锁间隙）       │
│ 唯一索引等值，不命中       │ 间隙锁（锁住所在区间）     │
│ 普通索引等值，命中         │ Next-Key Lock（值+间隙）   │
│ 范围条件                   │ Next-Key Lock 扫过的区间   │
└────────────────────────────┴────────────────────────────┘
✓ 实务建议：先 SELECT 确认存在再 UPDATE（用唯一索引等值命中），
  或改用 INSERT ... ON DUPLICATE KEY UPDATE 一步到位
```

**🧠 记忆锚点**
下次写"更新不存在的记录"就想到：**RR 下空更新 = 锁间隙 = 挡别人插入**，配合"先查存在"或 upsert 语义更安全。

**⚠️ 踩坑提醒**
间隙锁之间的兼容性极具迷惑性：两个事务可以同时持有一段间隙的锁（互相不挡），但**插入意向锁与间隙锁互斥**——这就是"没碰同一行却死锁"的根源。

**来源**：CSDN 同上文（真凶三）；京东云技术团队《MySQL innoDB 间隙锁产生的死锁问题》 https://juejin.cn/post/7286446908091990076

**难度标签**：⭐⭐⭐⭐

---


---

## 窍门 447：读懂 LATEST DETECTED DEADLOCK —— 死锁日志只保留"最近一次"，且看不到完整语句

**📍 场景还原**
死锁偶发出现，等开发者上服务器执行 `SHOW ENGINE INNODB STATUS` 时，看到的却是**上上周**的老死锁——最近发生的死锁信息早已被覆盖。且日志里事务只显示"被卡住时正在执行的那条语句"，前面已经执行过的 UPDATE 完全不出现，很容易误判死锁成因。

**🔍 问题定位**
两个隐藏行为：① 该段只保留**最近一次**死锁，不留历史；② 日志里 TRANSACTION 段只显示**当前被阻塞的那条 SQL**，之前执行过的语句要靠 `HOLDS THE LOCK(S)` 段反推——这是读日志最常见的遗漏点。

**💡 解决方案**

```sql
-- ① 打开全量死锁记录：每一次死锁都写入错误日志，便于事后回溯
SET GLOBAL innodb_print_all_deadlocks = ON;
-- 之后去 err.log 里搜 "LATEST DETECTED DEADLOCK"

-- ② 读日志的四个关键段
-- *** (1) TRANSACTION: ... UPDATE xxx WHERE id=2   ← 只是被卡住的那条
-- *** (1) HOLDS THE LOCK(S):                       ← 它已持有什么（反推前面的语句）
-- *** (1) WAITING FOR THIS LOCK TO BE GRANTED:     ← 它在等什么
-- *** WE ROLL BACK TRANSACTION (2)                 ← 谁是受害者
```

```
死锁日志解读流程：
  (1)HOLDS ──┐
             ├── 拼出完整加锁路径 → 找交叉点
  (2)HOLDS ──┘
       ↓
  WAITING FOR 段确认环的两条边
       ↓
  WE ROLL BACK → 确认受害者（通常是代价小的事务）
       ↓
  修复：统一加锁顺序 / 建索引缩锁范围 / 唯一索引兜底
```

**🧠 记忆锚点**
下次分析死锁就想到：**先开 `innodb_print_all_deadlocks` 再等复现**；日志只显示卡住的那条 SQL，完整加锁路径靠 HOLDS 段反推。

**⚠️ 踩坑提醒**
① 只看"最近一次"会漏掉高频死锁的真实模式，错误日志里的历史死锁才能看出规律。② 不要盲目关闭死锁检测（`innodb_deadlock_detect=OFF`）：Surinch 实测关闭后两边都等满超时报 1205、一个都没成功——只有确认是单行热点更新的极端场景才考虑关。

**来源**：Surinch《读日志：LATEST DETECTED DEADLOCK一节该看哪几行》 https://surinch.com/resources/mysql-deadlock-1213-innodb-status-gap-lock；MySQL 8.0 官方文档 Deadlocks in InnoDB https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlocks.html

**难度标签**：⭐⭐⭐⭐

---

### 💡 学习建议

本期把「MySQL 事务与锁实战」板块（10/10）完成，轮换到「自建推理服务与本地模型部署（vLLM/Ollama/量化）」。MySQL 锁这条线的下一步方向：

1. **动手实验优先**：这期所有案例都能在本地 MySQL（你的 8.0.31）上复现——开两个终端窗口跑 `BEGIN`/`UPDATE`/`INSERT`，亲眼看 `Waiting for lock` 和 1213 报错，比看十篇文章记得牢。
2. **把 MVCC 补上**：间隙锁/临键锁只是防幻读的手段，理解 ReadView、trx_id、undo log 版本链后，"为什么等值不命中锁间隙"会变得显然——推荐小林 coding 的 MVCC 篇。
3. **衔接 WMS 项目**：批量更新场景（窍门 441 统一排序、440 整事务重试）可以直接套用在你的库存扣减/单据状态流转代码上，review 一遍现有 `@Transactional` 方法里是否塞了 RPC 或循环慢操作。
4. **面试高频**：RR vs RC 选型、间隙锁死锁、1213 vs 1205 区别是 MySQL 锁三连问的标准考题，本期 439/442/444 就是标准答案框架。


---
