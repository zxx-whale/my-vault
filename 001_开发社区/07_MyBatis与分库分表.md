# MyBatis与分库分表

> MyBatis、SQL 优化、分库分表、海量数据治理
> 共 20 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 188：一个 @Transactional 把分页查询"焊死"在第一页]]
- [[#窍门 189：开了二级缓存，库存数在两张表之间"打架"]]
- [[#窍门 190：saveBatch 插 300 条要 19 秒——少了一个 JDBC 参数]]
- [[#窍门 191：状态选了"0-待审核"，查询却返回全部数据]]
- [[#窍门 192：加了索引还是全表扫——`varchar` 字段收了数字]]
- [[#窍门 193：翻到第 10 万页，接口直接超时]]
- [[#窍门 194：分页插件"优化 count"反而把接口拖到 5.47 秒]]
- [[#窍门 195：列表页 20 条数据，背后跑了 21 条 SQL]]
- [[#窍门 196：一条 UPDATE 把订单表锁死三分钟]]
- [[#窍门 197：EXPLAIN 里那行 `Using filesort` 到底要不要治]]
- [[#窍门 198：分片键选错，一条 SQL 变成 16 条——广播路由是性能雪崩的头号元凶]]
- [[#窍门 199：基因法——把 user_id 的"基因"编进订单号，非分片键查询也能精准路由]]
- [[#窍门 200：10 个副本共用 workerId=1，订单主键批量重复；顺带聊聊时钟回拨]]
- [[#窍门 201：一条 JOIN 变 256 条 SQL——绑定表没配，笛卡尔路由把库打穿了]]
- [[#窍门 202：`LIMIT 100000, 10` 让每个分片吐出 10 万行——跨分片分页的内存陷阱]]
- [[#窍门 203：`@Transactional` 管不住跨库——LOCAL/XA/BASE 到底怎么选]]
- [[#窍门 204：迁移切读后部分用户订单"消失"——负数取模把数据送进了不存在的分片]]
- [[#窍门 205：16 表扩 32 表，为什么"改成 %32"等于全量重刷]]
- [[#窍门 206：2 库 × 8 表配出 640 个连接，MySQL 直接 "Too many connections"]]
- [[#窍门 207：按 seller_id 分片，头部大卖家把一张表撑到 2000 万——数据倾斜的识别与拆解]]

---

## 窍门 188：一个 @Transactional 把分页查询"焊死"在第一页

**📍 场景还原**
WMS 库存流水导出功能，需要分页循环拉全量数据。开发同学为了"保证一致性"在方法上加了 `@Transactional`，PageHelper 分页，循环 `pageNum` 从 1 到 N 调同一个 `selectPage`。上线后导出结果里每一页数据完全一样，全是第一页那 10 条，而且 MyBatis 日志里 SQL 只打印了一次。

**🔍 问题定位**
掘金作者「代码的色彩」遇到过一模一样的现象（[原帖](https://juejin.cn/post/6844904196563533831)）。根因是 MyBatis **一级缓存（SqlSession 级，默认开启且关不掉）**：

```
        一次 HTTP 请求 + @Transactional
        ┌────────────────────────────────────────────┐
        │  SqlSession（同一个，缓存 Map<CacheKey,List>）│
        │                                            │
 page1 →│  查 selectPage(参数A) ── 缓存 miss ─→ DB   │
        │      结果放进 Map[key(参数A)]  ✅           │
 page2 →│  查 selectPage(参数A) ── 缓存 HIT ─→ 直接 │
        │      返回 page1 的数据   ❌ 分页参数白设了  │
        └────────────────────────────────────────────┘
                    ▲
        CacheKey = statementId + 参数值 + rowBounds + SQL
        PageHelper 的 limit 是在拦截器里拼进 SQL 的，
        而缓存查找发生在拦截器之前 → 两次 key 完全相同
```

关键点：`limit` 不是方法参数，是 PageHelper 拦截器在 SQL 执行前塞进去的，**CacheKey 里根本没有页码**，所以第 2~N 页全部命中第 1 页的缓存。

**💡 解决方案**

| 方案 | 写法 | 适用 | 代价 |
|---|---|---|---|
| ✓ 去掉无谓事务 | 纯查询方法不加 `@Transactional` | 绝大多数列表/导出 | 无 |
| ✓ 语句级刷缓存 | `<select id="selectPage" flushCache="true">` | 必须留在事务里（如导出要读一致快照） | 每查一次清一次缓存 |
| ✓ 近似关闭一级缓存 | `mybatis.configuration.local-cache-scope: statement` | 全局压制一级缓存 | 同事务内重复查询不再提速 |
| ✗ 把页码当参数硬塞 | 在 SQL 里手写 `limit #{offset},#{size}` | 绕开拦截器才能进 CacheKey | 失去 PageHelper 便利 |

真实项目里推荐组合拳：**查询方法不开事务 + 导出改"一次查完再内存分批"**。

**🧠 记忆锚点**
下次遇到"同事务内循环分页结果全一样、SQL 只打一次"，直接想**一级缓存 CacheKey 不含 limit**。

**⚠️ 踩坑提醒**
别以为"事务只影响写"。`@Transactional` 会把整个方法包成一个 SqlSession，一级缓存全程有效；`insert/update/delete` 才会自动清缓存，纯查询不会。

**难度标签**：⭐⭐⭐ 提升
**来源**：[掘金 - Mybatis缓存的一次踩坑记录](https://juejin.cn/post/6844904196563533831)、[掘金 - mybatis一级缓存的坑](https://juejin.cn/post/7352091152584245259)

---


---

## 窍门 189：开了二级缓存，库存数在两张表之间"打架"

**📍 场景还原**
库存查询走 `StockMapper`，商品名称走 `GoodsMapper`，两个 namespace 都配了 `<cache/>`。采购入库后更新 `goods` 表库存字段，前台立刻查库存列表——**数量还是旧的**，刷新几次才变，过一会儿又"跳回去"。重启服务后正常，跑一天又开始。

**🔍 问题定位**
二级缓存是 **namespace 级**，生命周期跟 SqlSession 无关（跨请求、跨线程共享），且**只在 commit 后写入**。脏数据的两种典型来源（掘金「MyBatis为了解决二级缓存脏读问题」[原帖](https://juejin.cn/post/6847902224975314958)、[分布式下的坑](https://juejin.cn/post/6844904048970170376)）：

```
┌─ 跨 namespace 脏读 ──────────────────────────┐
│ StockMapper 缓存了  goods_id=88 的库存视图     │
│ GoodsMapper.update() 只清 GoodsMapper 的缓存  │
│ → StockMapper 那份没人清 → 一直返回旧数据      │
└──────────────────────────────────────────────┘
┌─ 并发写入窗口 ───────────────────────────────┐
│ T1 事务提交 → 清缓存 → T2 查到旧快照并写缓存   │
│ T1 之后又更新（或 T1 其实是回滚前的可见行）    │
│ → 缓存里躺着一份"合法但过期"的数据             │
└──────────────────────────────────────────────┘
```

**💡 解决方案**
生产环境的结论就一句：**业务缓存交给 Redis，MyBatis 二级缓存不要开**。

```yaml
mybatis-plus:
  configuration:
    cache-enabled: false          # ✓ 全局关掉二级缓存
    local-cache-scope: statement  # ✓ 顺手把一级缓存也压成语句级，避免窍门188
```

非要用的两种补救：
- 多表关联查询的 mapper 互相 `<cache-ref namespace="..."/>`，共享同一缓存区（清一个等于清全部，缓存命中率暴跌）
- `<cache eviction="LRU" flushInterval="60000" size="512" readOnly="false"/>`，并按 `flushInterval` 接受最长 1 分钟的过期窗口

**🧠 记忆锚点**
下次想给 MyBatis 加 `<cache/>` 提性能，先问一句：**这张表有几个 mapper 在写？** 超过 1 个就别开，上 Redis 显式删 key。

**⚠️ 踩坑提醒**
二级缓存的 key 是 `statementId + 参数`，**分页/排序/权限过滤条件如果在拦截器或 SQL 片段里拼**，同样会串数据；另外实体必须 `implements Serializable`，否则直接抛 `NotSerializableException`。

**难度标签**：⭐⭐⭐ 提升
**来源**：[掘金 - MyBatis一级缓存在分布式下的坑](https://juejin.cn/post/6844904048970170376)、[阿里云 - 一级和二级缓存都不建议使用](https://developer.aliyun.com/article/1325935)

---


---

## 窍门 190：saveBatch 插 300 条要 19 秒——少了一个 JDBC 参数

**📍 场景还原**
批量导入入库明细，300 多条走了 19 秒，SXSSF 导出都等超时。用 p6spy 抓日志发现：**SQL 是一条一条 INSERT 的**，只是最后一次性 commit。MyBatis-Plus 版本 3.3.0。

**🔍 问题定位**
这是 mybatis-plus 官方 issue [#2786](https://github.com/baomidou/mybatis-plus/issues/2786)：`saveBatch` 底层是 `ExecutorType.BATCH` + `foreach` addBatch，**但 MySQL 驱动默认会无视 addBatch，逐条发给服务端**。必须有 `rewriteBatchedStatements=true` 才会在客户端把 N 条 INSERT 重写成一条多 VALUES 语句（需 mysql-connector 5.1.13+）。

```
✗ 没开 rewriteBatchedStatements
   App ──addBatch──▶ 驱动 ──INSERT #1──▶ MySQL   (N 次网络往返 + N 次解析)
                            ──INSERT #2──▶ MySQL
                            ──INSERT #N──▶ MySQL

✓ rewriteBatchedStatements=true + ExecutorType.BATCH
   App ──addBatch──▶ 驱动重写 ──INSERT (v1),(v2)...(vN)──▶ MySQL  (1 次)
```

**💡 解决方案**

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/xincheng_wms?useUnicode=true&characterEncoding=utf8\
         &rewriteBatchedStatements=true&allowMultiQueries=true
```

```java
// 方式 A：foreach 多值插入（适合 < 1000 行，注意 max_allowed_packet）
<insert id="insertBatch">
  INSERT INTO wms_inbound_item (order_no, sku_code, qty) VALUES
  <foreach collection="list" item="it" separator=",">
    (#{it.orderNo}, #{it.skuCode}, #{it.qty})
  </foreach>
</insert>
```

```java
// 方式 B：BATCH 执行器 + 分批提交（大字段/大数据量更稳）
@Transactional(rollbackFor = Exception.class)
public void importItems(List<InboundItem> items) {
    try (SqlSession session = sqlSessionFactory.openSession(ExecutorType.BATCH)) {
        InboundItemMapper mapper = session.getMapper(InboundItemMapper.class);
        for (int i = 0; i < items.size(); i++) {
            mapper.insert(items.get(i));
            if (i % 500 == 499) { session.flushStatements(); }  // 500 条一刷
        }
        session.flushStatements();
        session.commit();
    }
}
```

| 路线 | 单条 SQL 大小 | 适合 | 坑 |
|---|---|---|---|
| foreach 多 VALUES | 大，受 `max_allowed_packet`(默认 4M/64M) 限制 | ≤1000 行、字段少 | 超包直接 `PacketTooBigException` |
| BATCH + rewrite | 驱动自动分批 | 万级以上 | 拿不到自增 ID（要 `useGeneratedKeys` 单独查） |
| 逐条 insert | 小 | 调试 | 1w 条 = 1w 次往返 |

**🧠 记忆锚点**
下次批量写"代码看着没毛病但慢到离谱"，先看日志是不是**单条 SQL 在刷屏**，再查 JDBC URL 有没有 `rewriteBatchedStatements=true`。

**⚠️ 踩坑提醒**
`saveBatch` 即使开了参数，**每条 1000 一批的 commit 也是真事务提交**；导入过程中途异常会留下半批数据，要用"先落临时表 + 校验通过再合并"或整批回滚。另外大字段（TEXT/BLOB）多时，单包体积要按 `字段平均长度 × 批大小` 估算。

**难度标签**：⭐⭐⭐ 提升
**来源**：[GitHub mybatis-plus #2786](https://github.com/baomidou/mybatis-plus/issues/2786)、[CSDN - MyBatis批量插入：别滥用foreach](https://blog.csdn.net/weixin_29155599/article/details/167826100)

---


---

## 窍门 191：状态选了"0-待审核"，查询却返回全部数据

**📍 场景还原**
出库单列表页有 4 个筛选条件：单号、客户、状态、时间。状态枚举 `0待审核 1已审核 2已出库`。测试提了个 bug：**选"待审核(0)"查不出数据，选"已审核(1)"正常**；而所有条件都不填时，列表慢到 3 秒。

**🔍 问题定位**
动态 SQL 写成了：

```xml
<if test="status != null and status != ''">   <!-- ✗ status 是 Integer -->
  AND status = #{status}
</if>
```

OGNL 在做 `Integer 0 != ''` 比较时会把空串按数值 0 处理，`0 != 0` 为 false → **整个条件被丢弃**。第二个问题：`WHERE 1=1` 后面所有 `<if>` 都不成立，SQL 退化成 `SELECT * FROM wms_outbound` 全表扫描（[掘金：where 1=1 到底影响性能吗](https://juejin.cn/post/7374238289107648551)）。

**💡 解决方案**

```xml
<select id="pageList" resultType="OutboundVO">
  SELECT id, order_no, customer_id, status, created_at
  FROM wms_outbound
  <where>                                  <!-- ✓ 自动去掉第一个 AND/OR -->
    <if test="orderNo != null and orderNo != ''">
      AND order_no LIKE CONCAT(#{orderNo}, '%')
    </if>
    <!-- ✓ 数字类型只判 null，绝不要拼 != '' -->
    <if test="status != null">
      AND status = #{status}
    </if>
    <if test="customerId != null">
      AND customer_id = #{customerId}
    </if>
    <if test="beginTime != null">
      AND created_at &gt;= #{beginTime}
    </if>
    <if test="endTime != null">
      AND created_at &lt; #{endTime}
    </if>
  </where>
  ORDER BY id DESC
</select>
```

```
┌─ 类型 & 判断方式对照表 ──────────────────────────────┐
│ 参数类型     推荐写法                   绝对别写        │
│ String      x != null and x != ''      —              │
│ Integer/Long  x != null                x != ''  ✗     │
│ Boolean     x != null                  x == true  ✗   │
│ List/Array  x != null and x.size() > 0  x != ''  ✗    │
│ Date        x != null                  x != ''  ✗     │
└──────────────────────────────────────────────────────┘
```

**🧠 记忆锚点**
下次"某个枚举值查不出来、其他值都正常"，第一反应查 `<if test>` 里**有没有拿数字和空串比**。

**⚠️ 踩坑提醒**
`WHERE 1=1` 本身**不影响 MySQL 执行计划**（优化器解析阶段就消掉恒真条件），它的真实危害是"条件全空 → 无过滤"，等于把权限过滤、租户隔离一并绕过。另外 `<where>` 只去掉**开头**的 AND/OR，`AND` 写在条件中间仍会报语法错。

**难度标签**：⭐⭐ 进阶
**来源**：[MyBatis 官方文档 - 动态SQL](https://mybatis.org/mybatis-3/zh_CN/dynamic-sql.html)、[掘金 - where 1=1 会不会影响性能](https://juejin.cn/post/7374238289107648551)

---


---

## 窍门 192：加了索引还是全表扫——`varchar` 字段收了数字

**📍 场景还原**
`wms_order.order_no` 是 `varchar(32)`，建了唯一索引。前端列表按单号查询，接口传参是 `Long`（因为历史接口签名是 `Long orderNo`），SQL 变成 `WHERE order_no = 20261102001`。执行计划 `type=ALL`，10 万行全表扫，接口 1.8 秒。**索引明明在，就是不走。**

**🔍 问题定位**
MySQL 比较时的隐式类型转换规则是**"把字符串转成数字"**，等价于 `WHERE CAST(order_no AS DOUBLE) = 20261102001`——列上套了函数，索引直接失效（[CSDN：索引失效的7个坑](https://blog.csdn.net/yzb20082009/article/details/166936559)、[隐式转换原理](https://bbs.csdn.net/weixin_32705179/article/details/100471457)）。

```
┌─ 谁被转换，结果完全不同 ─────────────────────────────┐
│ SQL                             转换方向      索引     │
│ varchar_col = 123     →  CAST(col AS DOUBLE)  ✗ 失效  │
│ int_col     = '123'   →  CAST('123' AS SIGNED) ✓ 有效  │
└──────────────────────────────────────────────────────┘
经验：只有"字符串列被喂了数字"才死，反过来没事。
```

**💡 解决方案**
1. **改传参类型**（首选）：`Long orderNo` → `String orderNo`，DTO 上就卡死类型。
2. 前端传的是数字字符串时，**别在 SQL 里 `CAST` 对齐**，而是保证入参就是 `String`。
3. 上线前用 `EXPLAIN` 卡一道，`key` 为 null 就不许发。

```java
// ✗ 历史接口签名把单号当数字
public PageResult<OrderVO> page(Long orderNo, ...)

// ✓ 单号就是字符串，从 DTO 开始就固定
public class OrderQuery {
    private String orderNo;      // 前端 JSON 传字符串
    private Integer status;
}
```

```sql
EXPLAIN SELECT * FROM wms_order WHERE order_no = '20261102001'\G
-- type=ref  key=uk_order_no  rows=1   ✓
-- type=ALL   key=NULL         rows=102431  ✗ 立刻回滚这次改动
```

**🧠 记忆锚点**
下次"索引建了却不生效"，先 `EXPLAIN` 看 `key`，再核对**列类型和入参类型是不是同一个**——字符串列收数字，等于给列套了 CAST。

**⚠️ 踩坑提醒**
同一个坑的变体还有三个：① 表间 JOIN 的字符集不一致（`utf8` vs `utf8mb4`）会逐行转换，索引失效；② `WHERE DATE(created_at) = '2026-11-02'` 列上套函数；③ `WHERE order_no + 0 = 123` 列参与运算。三个都可以用"把函数挪到右边"解决。

**难度标签**：⭐⭐⭐ 提升
**来源**：[CSDN - MySQL索引失效的7个坑](https://blog.csdn.net/yzb20082009/article/details/166936559)、[CSDN - 隐式类型转换导致索引失效](https://bbs.csdn.net/weixin_32705179/article/details/100471457)

---


---

## 窍门 193：翻到第 10 万页，接口直接超时

**📍 场景还原**
运营在积压订单列表点"最后一页"，`LIMIT 1000000, 10`，接口 5 秒超时。前端还做了"跳页"功能，用户输入页码 50000，直接把数据库打挂。

**🔍 问题定位**
`LIMIT offset, n` **不是跳到第 offset 行**，而是从头扫 `offset + n` 行再丢掉前 offset 行。如果走二级索引又不满足覆盖索引，前 100 万行每条都要**回表**（随机 I/O），扫完全部丢弃（[JavaGuide 深度分页](https://javaguide.cn/high-performance/deep-pagination-optimization.html)）。

```
✗ LIMIT 1000000, 10
  B+树 ──扫100万行──▶ 回表100万次 ──▶ 丢弃999990行 ──▶ 返回10行
         └────────── 99.99% 的工作是白干的 ──────────┘

✓ 延迟关联
  子查询只在主键索引上扫 100 万行（覆盖索引，无回表）拿到 10 个 id
  主查询 WHERE id IN (10个id) 只回表 10 次
```

**💡 解决方案**

```sql
-- 方案 A：游标分页（推荐给"下一页"式列表，无跳页需求）
SELECT id, order_no, status FROM wms_outbound
WHERE id > #{lastId}          -- 上一页最后一条的 id
ORDER BY id
LIMIT 10;

-- 方案 B：延迟关联（必须支持跳页时用）
SELECT t1.id, t1.order_no, t1.status
FROM wms_outbound t1
INNER JOIN (
  SELECT id FROM wms_outbound
  WHERE status = 1
  ORDER BY id
  LIMIT 1000000, 10          -- 子查询走 (status,id) 覆盖索引，不回表
) t2 ON t1.id = t2.id;

-- 方案 C：覆盖索引（只查固定几个字段时）
ALTER TABLE wms_outbound ADD INDEX idx_status_id (status, id);
```

| 方案 | 支持跳页 | 性能 | 限制 |
|---|---|---|---|
| 游标 `id > lastId` | ✗ | 最好，稳定 O(n) | 只能上一页/下一页；并发插入会漏/重 |
| 延迟关联 | ✓ | 好 | SQL 复杂；排序字段必须有索引 |
| 子查询 `id >= (SELECT ...)` | ✓ | 中 | 可能生成临时表 |
| 覆盖索引 | ✓ | 好 | 字段多时索引维护成本高 |

**🧠 记忆锚点**
下次"深翻页突然变慢"，先看 SQL 里 `LIMIT` 的**第一个数字是不是超过 5 位数**，超过就走游标或延迟关联。

**⚠️ 踩坑提醒**
游标分页在**并发写入**下会漏数据/重复数据（新数据插到第一页会把旧数据往后挤）；业务上要接受这一点，或者加"数据快照时间"过滤。另外 `ORDER BY` 字段必须有唯一性兜底（`ORDER BY create_time, id`），否则同一时间戳的记录顺序不稳定，翻页会跳条。

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：[JavaGuide - 深度分页优化](https://javaguide.cn/high-performance/deep-pagination-optimization.html)、[京东云 - 千万级数据深分页优化实践](https://developer.jdcloud.com/article/3201)

---


---

## 窍门 194：分页插件"优化 count"反而把接口拖到 5.47 秒

**📍 场景还原**
商品列表接口响应 5.47 秒（F12 实测）。把 SQL 抠出来在 Navicat 里跑，0.54 秒；count 语句单独跑也很快。但后端日志里 **SQL 打印完之后会卡顿一会儿，count 才出来**。用的是 MyBatis-Plus 的 `PaginationInnerInterceptor`。

**🔍 问题定位**
阿里云社区的排查过程（[原帖](https://developer.aliyun.com/article/1263661)）：卡顿不在数据库，在**生成 count SQL 的 Java 代码里**。MP 分页插件 `optimizeCountSql` 默认 `true`，会解析原 SQL 并"优化"成 count 语句；这段 SQL 里带了很多字段转换函数和复杂子查询，**JSqlParser 解析耗时**直接变成接口耗时。

```
接口 5.47s 拆解
┌────────────────────────────────────────────┐
│ 解析SQL生成count   ███████████████████ 4.9s │  ← 元凶在 JVM 里
│ 执行主查询          █ 0.5s                  │
│ 执行count           ▏0.05s                  │
└────────────────────────────────────────────┘
```

**💡 解决方案**

```java
// ✓ 方案1：关掉 count SQL 优化（解析成本 > 收益的复杂 SQL）
Page<GoodsVO> page = new Page<>(pageNum, pageSize);
page.setOptimizeCountSql(false);

// ✓ 方案2：自定义 count 语句，彻底绕开解析
@Select("SELECT COUNT(1) FROM wms_goods WHERE deleted = 0")
Long countGoods();
page.setCountId("countGoods");

// ✓ 方案3：不需要总数时（移动端下拉加载）直接不查 count
page.setSearchCount(false);
```

**🧠 记忆锚点**
下次"SQL 本身很快但接口很慢、日志里 SQL 和 count 之间有莫名停顿"，去看分页插件的 **`optimizeCountSql`**。

**⚠️ 踩坑提醒**
`setOptimizeCountSql(false)` 是把"优化"关掉而不是"不查 count"——它仍会执行原始 count。真正的性能大头往往还是 `COUNT(*)` 扫全表：列表页超过 10 万行时，建议改成"最多显示 1 万条 + 引导用户加筛选条件"，而不是纠结 count 优化。

**难度标签**：⭐⭐⭐ 提升
**来源**：[阿里云 - Mybatis-Plus分页插件查询慢解决方案](https://developer.aliyun.com/article/1263661)

---


---

## 窍门 195：列表页 20 条数据，背后跑了 21 条 SQL

**📍 场景还原**
出库单列表，每条要带客户名称和明细行。用 `<resultMap>` 的 `<association select="...">` / `<collection select="...">` 做嵌套查询，页面 20 条数据，MyBatis 日志里刷了 **1 条主查询 + 20 条客户查询 + 20 条明细查询 = 41 条 SQL**，接口 800ms，QPS 一上来连接池直接打满。

**🔍 问题定位**
这就是 **N+1 查询**：主查询返回 N 条，每条再触发 1 次（或多次）子查询（[博客园：Mybatis中的N+1问题与延迟加载](https://www.cnblogs.com/expiator/p/9360039.html)）。`fetchType="lazy"` 只是把查询**推迟**到第一次调用 getter，**不减少次数**，反而在循环里 get 时产生"懒加载风暴"。

```
✗ 嵌套 select（N+1）
  1 次: SELECT * FROM wms_outbound LIMIT 20
 20 次: SELECT * FROM crm_customer WHERE id = ?     ← 逐条
 20 次: SELECT * FROM wms_outbound_item WHERE order_id = ?
 合计 41 次网络往返

✓ 嵌套 resultMap（JOIN 一次拿全）
  1 次: SELECT o.*, c.name, i.sku_code, i.qty
        FROM wms_outbound o
        LEFT JOIN crm_customer c ON c.id = o.customer_id
        LEFT JOIN wms_outbound_item i ON i.order_id = o.id
        WHERE o.id IN (20 个 id)
  合计 1 次（注意一对多会行膨胀，需 <id> 标签去重）
```

**💡 解决方案**

```xml
<!-- ✓ join 映射：<id> 决定"哪些行属于同一个订单"，MyBatis 自动折叠 -->
<resultMap id="OrderDetailMap" type="OutboundVO">
  <id property="id" column="id"/>
  <result property="orderNo" column="order_no"/>
  <association property="customer" javaType="Customer">
    <id property="id" column="customer_id"/>
    <result property="name" column="customer_name"/>
  </association>
  <collection property="items" ofType="OutboundItem">
    <id property="id" column="item_id"/>
    <result property="skuCode" column="sku_code"/>
    <result property="qty" column="qty"/>
  </collection>
</resultMap>
```

分页 + 一对多同时存在时，**不要把 collection 和 limit 写在同一条 SQL 里**（limit 20 会截断明细行）。正确姿势：先分页查主表 20 个 id，再用 `WHERE order_id IN (...)` 一次性查明细，在 Java 里 `groupingBy` 拼装。

**🧠 记忆锚点**
下次看到"1 条主查询后面跟着一片相同结构的小查询"，就是 N+1；**能 JOIN 就 JOIN，不能 JOIN 就 IN 批量**。

**⚠️ 踩坑提醒**
① `<id>` 标签漏写会导致 collection 折叠失败，20 条变 200 条重复；② 一对多 JOIN 后 `count(*)` 会把明细行算进去，分页总数虚高，count 必须单独写主表；③ `lazyLoadingEnabled=true` 且 `aggressiveLazyLoading=false` 才是真懒加载，默认配置在部分版本下会一次性触发所有关联属性。

**难度标签**：⭐⭐⭐ 提升
**来源**：[博客园 - Mybatis中的N+1问题与延迟加载](https://www.cnblogs.com/expiator/p/9360039.html)、[SegmentFault - 深入理解MyBatis延迟加载机制](https://segmentfault.com/a/1190000046508144)

---


---

## 窍门 196：一条 UPDATE 把订单表锁死三分钟

**📍 场景还原**
每晚定时任务：把超 7 天未支付的订单改为"已取消"。代码是把 `UPDATE ... WHERE status='PENDING' AND created_at < NOW()-7DAY` 包在一个 `@Transactional` 里，后面还跟着几张关联表的处理。平时数据少一秒跑完，某天积压了 4.6 万笔，**事务持续近 3 分钟**。现象：订单服务大面积 `Lock wait timeout exceeded; try restarting transaction`（默认等锁 50 秒），主从延迟从 0.3 秒飙到 10 分钟以上，报表从库查询全超时。

**🔍 问题定位**
CSDN 作者的真实事故复盘（[原帖](https://bbs.csdn.net/weixin_32705179/article/details/100494556)）。根因是**事务边界过大**，四个连锁反应同时发生：

```
一个 4.6 万行的大事务
┌──────────────────────────────────────────────────────┐
│ 1. 锁：4.6 万行全部持 X 锁，直到 commit 才释放         │
│    → 用户取消订单 / 支付回调 全部排队 → 50s 超时       │
│ 2. redo：持续刷盘，磁盘 IO 打满                       │
│ 3. binlog：单事务串行写入，阻塞其他事务提交            │
│ 4. undo：回滚段膨胀，purge 追不上 → history list 增长  │
│    → 从库回放慢 → 主从延迟 10 分钟                     │
└──────────────────────────────────────────────────────┘
```

**💡 解决方案**
核心思路：**按主键游标分批 + 每批独立短事务 + 固定排序防死锁**。

```java
public void cancelTimeoutOrders() {
    long lastId = 0L;
    int batch = 500;
    while (true) {
        // 只捞主键，走 idx_status_id 覆盖索引
        List<Long> ids = orderMapper.selectTimeoutIds(lastId, batch);
        if (ids.isEmpty()) break;

        // ✓ 每批一个独立短事务：TransactionTemplate 或独立 Bean 的方法
        transactionTemplate.executeWithoutResult(status -> {
            orderMapper.cancelByIds(ids);          // 按 id 排序后的 IN 批量
            orderItemMapper.closeByOrderIds(ids);
        });

        lastId = ids.get(ids.size() - 1);          // 游标推进
        sleepQuietly(50);                          // 给从库和业务让路
    }
}
```

```sql
-- 捞 id：覆盖索引 + 主键游标，避免大范围扫描和长锁
SELECT id FROM wms_order
WHERE status = 'PENDING' AND created_at < NOW() - INTERVAL 7 DAY AND id > #{lastId}
ORDER BY id LIMIT #{batch};
```

```
批次大小选择
  太小(50)   → 事务开销占比高，总时长变长
  500~1000   → 单事务 < 1s，锁持有时间可控  ✓
  太大(5000+) → 又回到长事务老路
```

**🧠 记忆锚点**
下次写"批量改历史数据"的定时任务，先问一句：**这一批会不会超过 1000 行？** 会就按 id 游标切开，一批一个事务。

**⚠️ 踩坑提醒**
① 在同一个类里 `this.batchMethod()` 调用带 `@Transactional` 的方法是**自调用，事务不生效**——分批等于没分；② 批与批之间要 `ORDER BY id` 保持加锁顺序一致，否则交叉更新会死锁（`Deadlock found when trying to get lock`）；③ 大批量 DELETE 同理，删完记得关注表空间和 `undo`。

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：[CSDN - MySQL批量更新引发长事务与锁等待](https://bbs.csdn.net/weixin_32705179/article/details/100494556)、[阿里云 - 大事务提交优化](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/binlog-cache-free-flush)

---


---

## 窍门 197：EXPLAIN 里那行 `Using filesort` 到底要不要治

**📍 场景还原**
订单报表按"创建时间倒序 + 状态筛选"分页，`type=ref`、`key=idx_status`，看着挺好，但 `Extra` 写着 `Using filesort`，10 万行时排序耗时 1.2 秒。团队里有人说"filesort 不一定慢，别管"，也有人说"必须消灭"。到底听谁的？

**🔍 问题定位**
先分清 `Extra` 三兄弟（[MySQL 官方文档 ORDER BY 优化](https://dev.mysql.com/doc/refman/9.6/en/order-by-optimization.html)）：

| Extra | 含义 | 要不要治 |
|---|---|---|
| `Using index` | 覆盖索引，只读索引不回表 | 最优，不用 |
| `Using where` | 索引取行后再过滤 | 看 rows 是否可接受 |
| `Using index condition` | 索引下推（ICP），在引擎层过滤 | 正常，别管 |
| `Using filesort` | 需要额外排序（**内存或磁盘，不一定真落盘**） | 结果集大就要治 |
| `Using temporary` | 用了临时表（GROUP BY / DISTINCT / UNION） | 通常要治 |

本案例根因：`idx_status(status)` 只能定位到 status=1 的行，**这些行的 `created_at` 无序**，所以必须再排序。

```
✗ 单列索引 idx_status(status)
   status=1 → 取出 8 万行 → filesort 8 万行 → 取前 10 条
              └─ 白排 79990 条 ─┘

✓ 联合索引 idx_status_created (status, created_at)
   status=1 且 created_at 有序 → 直接沿索引倒序读 10 条，排序成本为 0
```

**💡 解决方案**

```sql
-- 联合索引：等值列在前，排序列在后（顺序反了就没法免排序）
ALTER TABLE wms_order ADD INDEX idx_status_created (status, created_at);

EXPLAIN SELECT id, order_no, created_at FROM wms_order
WHERE status = 1 ORDER BY created_at DESC LIMIT 10\G
-- key=idx_status_created  Extra=Using index  ✓ 无 filesort

-- 多列排序时，索引顺序必须与 ORDER BY 完全一致
-- ORDER BY status ASC, created_at DESC → 需要 (status, created_at) 且方向一致
```

判断标准就一条：**`rows` × 排序成本 vs 回表成本**。`rows < 1000` 的 filesort 用内存快排，几十微秒，不值得为它加索引；`rows > 1 万` 且接口在 P99 上，就必须治。

**🧠 记忆锚点**
下次看到 `Using filesort`，先看 `rows`：**几千以内放过，上万就建"等值列+排序列"的联合索引**。

**⚠️ 踩坑提醒**
① 联合索引里**范围查询会截断后续列**：`WHERE status > 0 ORDER BY created_at` 用不上 `(status, created_at)` 的排序能力；② `ORDER BY` 混用 ASC/DESC 在 MySQL 8.0 前无法用索引（8.0 支持降序索引，需显式 `DESC` 建索引）；③ `SELECT *` 会让覆盖索引失效，尽量只查需要的列。

**难度标签**：⭐⭐⭐⭐ 高级
**来源**：[MySQL 官方文档 - ORDER BY Optimization](https://dev.mysql.com/doc/refman/9.6/en/order-by-optimization.html)、[Stack Overflow - using temporary, using filesort how to fix](https://stackoverflow.com/questions/13633406/using-index-using-temporary-using-filesort-how-to-fix-this)

---

### 📊 本期小结：MyBatis 性能问题的排查顺序

```
接口慢
  │
  ├─ 日志里 SQL 条数异常多？ ──▶ N+1（窍门195）／循环里查库
  │
  ├─ 单条 SQL 就慢？ ──▶ EXPLAIN
  │        ├─ key=NULL ──▶ 索引失效（窍门192：隐式转换/函数/最左前缀）
  │        ├─ rows 巨大 + Using filesort ──▶ 联合索引（窍门197）
  │        └─ LIMIT 偏移量大 ──▶ 深分页（窍门193）
  │
  ├─ SQL 快但接口慢？ ──▶ 不在数据库
  │        ├─ SQL 和 count 之间卡顿 ──▶ optimizeCountSql（窍门194）
  │        └─ 数据"不对" ──▶ 一级/二级缓存（窍门188/189）
  │
  └─ 写操作慢/锁等待？ ──▶ 事务边界（窍门196）／批量方式（窍门190）
```

### 💡 学习建议

1. **先补 `EXPLAIN` 这一课**，它是所有 SQL 优化的入口。四个字段必须能读懂：`type`（ALL < index < range < ref < eq_ref < const）、`key`、`rows`、`Extra`。把 WMS 项目里 5 条最慢的接口 SQL 挨个 `EXPLAIN` 一遍，比看十篇文章管用。
2. **建一个"SQL 自查清单"钉在项目 README**：列上有函数吗？类型匹配吗？`LIMIT` 偏移大吗？N+1 了吗？事务里有没有循环？—— 每次 Code Review 过一遍。
3. **动手实验**（本地 MySQL 就能做）：给 `wms_order` 造 50 万行数据，分别用 `LIMIT 400000,10`、游标分页、延迟关联跑一遍，记录耗时差异。亲手测出来的数字比任何结论都记得牢。
4. **下一步板块预告**：`分库分表与海量数据治理`——单表上千万之后，索引和 SQL 优化就到天花板了，接下来要谈水平拆分、路由、跨库分页和冷热分离。

---
📚 归档位置：`001_开发社区/2026-11/社区浏览20261102.md`


---

## 窍门 198：分片键选错，一条 SQL 变成 16 条——广播路由是性能雪崩的头号元凶

**📍 场景还原**
一个电商订单系统，单表 8000 万行、物理文件接近 60GB，团队按"订单最常用的主键"把 `t_order` 按 `order_id % 16` 拆成 16 张表。上线后 C 端"我的订单"页面（按 `user_id` 查询）P99 从 80ms 涨到 600ms，大促时直接把数据库连接池打满，慢查询日志刷屏。SQL 本身没写错、索引也齐全，问题出在**路由**上。

**🔍 问题定位**
开发阶段打开 `spring.shardingsphere.props.sql-show: true`，日志里一条逻辑 SQL 被展开成 16 条物理 SQL：

```
Logic SQL : SELECT * FROM t_order WHERE user_id = ? ORDER BY create_time DESC
Actual SQL: ds0 -> SELECT * FROM t_order_0 WHERE user_id = ? ORDER BY create_time DESC
Actual SQL: ds0 -> SELECT * FROM t_order_1 WHERE user_id = ? ...
...（共 16 条，每个分片一条）
```

ShardingSphere 的 `StandardRoutingEngine` 拿不到分片键 `order_id` 的条件，只能退化成**全路由（广播）**：16 个分片各查一遍，再由 `ResultMerge` 归并排序。单次请求的 IO 放大 16 倍，连接占用时间也放大 16 倍，QPS 一上来必然打满连接池。

```
✗ 按 order_id 分片，按 user_id 查
   user_id=123 ──► ┌────┬────┬────┬────┐
                    │ t0 │ t1 │ t2 │ ...│ t15      16 次查询 + 内存归并
                    └────┴────┴────┴────┘

✓ 按 user_id 分片，按 user_id 查
   user_id=123 ──►  hash(123)%16 = 7  ──►  t7       1 次查询
```

**💡 解决方案**
分片键三原则：**分布均匀、查询高频、永不变更**。订单表的正确姿势是"主分片键选 `user_id`，让订单号带上分片基因"（见下一条）。

配置层面（ShardingSphere 5.x，注意 4.x 的 `spring.shardingsphere.sharding` 结构在 5.x 已改为 `rules.sharding`）：

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        tables:
          t_order:
            actual-data-nodes: ds$->{0..1}.t_order_$->{0..7}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: db-inline
            table-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: table-inline
        sharding-algorithms:
          db-inline:
            type: INLINE
            props:
              algorithm-expression: ds$->{user_id % 2}
          table-inline:
            type: INLINE
            props:
              algorithm-expression: t_order_$->{user_id % 8}
```

工程侧再补一道"防呆"：在 MyBatis 拦截器或代码评审规范里强制"订单域查询必须带 `user_id`"，运营侧的多维统计走 ES / 离线宽表，不占 OLTP 库。

| 判断维度 | 该拆 | 不该拆 |
|---|---|---|
| 单表行数 | > 2000 万且持续增长 | 千万以内优先分区表/读写分离 |
| 单库 QPS | > 5000 且加索引+缓存无效 | 加缓存能扛住 |
| 分片键 | 80% 查询能命中 | 大量范围扫描/多维条件 |

**🧠 记忆锚点**
下次要给表分片，先问一句"**这张表 80% 的查询带的是哪个字段**"——那个字段才是分片键，主键不是。

**⚠️ 踩坑提醒**
- 没有分片键的 `ORDER BY` / `GROUP BY` 会触发排序归并、分组归并，内存开销远大于广播本身，是 OOM 的常见起点。
- 分片键一旦上线就不要改，改一次等于一次全量数据迁移。
- 5.x 网上大量 4.x 教程直接照搬会踩配置结构的坑，查文档优先官方 5.x。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 199：基因法——把 user_id 的"基因"编进订单号，非分片键查询也能精准路由

**📍 场景还原**
订单表已按 `user_id % 16` 分好，C 端查询很顺畅。但支付回调、客服工单、物流系统手里只有 `orderId`，一查就是 16 路广播；某系统实测订单号查询 P99 800ms。团队先想到"多线程并发查 16 个分片再合并"，本质还是放大 16 倍 IO，只是把延迟藏起来了。

**🔍 问题定位**
根因是 `orderId` 与 `user_id` 之间没有可推导的映射。而取模分片的数学本质是：

```
x mod 2^n  ==  x & (2^n - 1)      // 取模 2 的幂 = 只保留二进制低 n 位
29 mod 8 = 5；29 = 11101B，低 3 位 = 101B = 5  ✓
```

也就是说，**决定落在哪张表的只有 user_id 的低 4 位**（16 张表 → 4 bit）。那就在生成订单号时，把这 4 位"基因"写进订单号低位。

**💡 解决方案**

```
雪花 ID 64 bit 布局（基因替换法）
┌─1─┬──────41──────┬───10───┬────12────┐
│ 0 │  时间戳(ms)   │ worker │ 序列号   │
└───┴──────────────┴────────┴──────────┘
                              └─ 低 4 位替换为 user_id & 0xF ─┘
        查询时：orderId & 0xF  →  直接得到分片号，1 次查询
```

```java
public final class OrderIdGenerator {
    private static final int SHARDING_BITS = 4;                       // 16 张表
    private static final long SHARDING_MASK = (1L << SHARDING_BITS) - 1;

    /** 拼接法：高位放雪花，低位拼基因，绝不丢唯一性 */
    public static long generate(long snowflakeId, long userId) {
        long gene = userId & SHARDING_MASK;
        return (snowflakeId << SHARDING_BITS) | gene;
    }

    /** 自定义分片算法里：用 orderId 也能算出分片 */
    public static int shardOf(long orderId) {
        return (int) (orderId & SHARDING_MASK);
    }
}
```

| 方案 | 做法 | 风险 |
|---|---|---|
| 基因替换法 | 直接覆盖雪花 ID 低 4 位 | 同一用户同一毫秒下两单，高位相同+低位被改成同值 → **ID 重复**（脚本刷单会撞上） |
| 基因拼接法 | `snowflake << 4 \| gene` | ID 变长几位，但唯一性无损（淘宝订单号尾 6 位对同一用户相同，即 2^6=64 分区） |

**🧠 记忆锚点**
下次"按 A 字段分片、却要按 B 字段查"，就想"**把 A 的低位基因焊进 B 里**"，别写 16 路并发查询。

**⚠️ 踩坑提醒**
- 分片数一变（16 → 32），基因位数从 4 变 5，历史订单号解析全错，必须全量重刷 ID——所以基因法只适合**分片数已规划稳定**的场景。
- 基因法解决不了"第三种查询维度"（比如按 `product_id` 查），那还是冗余表/ES。
- 取模必须用 `Math.floorMod` 或 `& mask`，别用裸 `%`（负数问题见窍门 204）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 200：10 个副本共用 workerId=1，订单主键批量重复；顺带聊聊时钟回拨

**📍 场景还原**
订单服务上 K8s 扩到 10 个 Pod，配置文件里 `worker-id: 1` 是从单机 demo 抄来的，没人改。压测当天监控冒出大量：

```
java.sql.SQLIntegrityConstraintViolationException:
Duplicate entry '1849233745123457536' for key 't_order.PRIMARY'
```

更诡异的是偶发、不是必现，本地怎么都复现不了。

**🔍 问题定位**
雪花算法 = `41bit 时间戳 + 10bit workerId + 12bit 序列号`。10 bit 里 5 bit 数据中心 + 5 bit 机器号，最多 1024 个节点。10 个 Pod 全用 `workerId=1`，同一毫秒内不同 Pod 生成的 `(时间戳, workerId, sequence)` 完全可能撞上 → ID 相同 → 主键冲突。

```
✗ 10 个实例共享 workerId=1
   Pod1 ─┐
   Pod2 ─┤  时间戳相同 + workerId 相同 + seq 都从 0 开始
   ...  ─┼──►  生成完全相同的 ID  ──► Duplicate entry
   Pod10─┘

✓ workerId 自动分配（Redis INCR / ZK 临时顺序节点 / IP+PID 哈希取模 32）
   Pod1 → 1   Pod2 → 2 ... 每个实例唯一，1024 上限内安全
```

**💡 解决方案**

```yaml
# ShardingSphere 5.x：让框架按机器 IP + 进程 PID 自动推导 workerId
key-generators:
  snowflake:
    type: SNOWFLAKE
    props:
      worker-id: ${WORKER_ID:}   # 留空 = 自动生成；有状态服务也可用环境变量注入
```

自研 ID 服务更稳的做法是**号段模式**（DB 里 `UPDATE sequence SET value = value + step WHERE name='order'` 拿一段，本地内存发号），不依赖时钟，重启也不怕回拨：

| 方案 | 有序性 | 性能 | 致命问题 |
|---|---|---|---|
| UUID | 无序 | 高 | 36 字符、随机写导致 B+ 树页分裂，索引膨胀 |
| 雪花 | 趋势递增 | 很高（本地生成） | 依赖时钟，回拨即灾难；workerId 必须唯一 |
| 号段 | 趋势递增 | 高（批量取号） | 需一张号段表，重启浪费一段号 |

时钟回拨的处理策略（`Clock moved backwards` 异常）：

```
检测到 now < lastTimestamp
   ├─ 回拨 ≤ 5ms  → 自旋等待追平（业务无感）
   ├─ 回拨 ≤ 阈值 → 借用未来时间戳（牺牲一点顺序性）
   └─ 回拨过大    → 抛异常 + 告警，拒绝发号（宁可不服务，不可发重号）
```

**🧠 记忆锚点**
下次服务一扩副本就出主键冲突，先查"**雪花 workerId 是不是写死的**"，而不是怀疑数据库。

**⚠️ 踩坑提醒**
- K8s 里 Pod IP 会变，别拿 IP 末段当 workerId 直接写死；用启动时向 Redis 申请并续租。
- NTP 校时是时钟回拨的主要来源，生产机建议 `chrony` 平滑校时而非 `ntpdate` 跳变。
- 分库分表后自增主键彻底失效（每个分片各自从 1 开始），别指望 `AUTO_INCREMENT`。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 201：一条 JOIN 变 256 条 SQL——绑定表没配，笛卡尔路由把库打穿了

**📍 场景还原**
订单主从表 `t_order` + `t_order_item` 都按 `user_id` 分了 16 张表（同库同算法）。查订单详情用了一条再普通不过的 JOIN：

```sql
SELECT o.order_no, i.product_name, i.num
FROM t_order o JOIN t_order_item i ON o.order_id = i.order_id
WHERE o.user_id = 123;
```

结果接口耗时从 30ms 变成 900ms，`sql-show` 日志刷出 **256 条** SQL，网络 IO 直接翻两个数量级。

**🔍 问题定位**
`ON` 条件用的是 `order_id`，不是分片键 `user_id`。ShardingSphere 无法判定两张表的分片对应关系，只能走 `CartesianRoutingEngine`：`t_order` 16 个分片 × `t_order_item` 16 个分片 = 256 个组合，全部下发再内存归并。

```
✗ 未配置绑定表（笛卡尔路由）
   t_order_0..15  ×  t_order_item_0..15  =  16 × 16 = 256 条 SQL

✓ 配置 binding-tables（分片规则一致 → 一对一本地 JOIN）
   t_order_7  ──JOIN──  t_order_item_7   =  1 条 SQL
```

官方文档写得很直白：绑定表之间的关联查询**不会出现笛卡尔积关联**，路由 SQL 从 4 条降到 2 条。

**💡 解决方案**

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        binding-tables:
          - t_order,t_order_item        # 一组绑定表，分片键必须相同
        broadcast-tables:               # 字典表/配置表：每个库都存一份全量
          - t_dict
          - t_region
```

同时把 JOIN 条件改成走分片键（`ON o.user_id = i.user_id AND o.order_id = i.order_id`），这样路由才能收敛到单分片。

| 表类型 | 适用 | 效果 |
|---|---|---|
| 绑定表 binding table | 主表+子表，分片规则完全一致 | 本地 JOIN，无笛卡尔积 |
| 广播表 broadcast table | 字典表、地区表、配置表（小、极少改） | 写时同步所有库，读时本地 JOIN |
| 都不配 | 分片规则不一致 / 关联键不是分片键 | 笛卡尔路由 16×16，禁止 |

**🧠 记忆锚点**
下次分片后 JOIN 变慢，先看"**这两张表是不是绑定表**"——同分片键同算法，就一行配置省掉 255 条 SQL。

**⚠️ 踩坑提醒**
- 绑定表要求分片键、分片算法、分片节点数**完全一致**，不一致会启动报配置错误或仍然笛卡尔。
- 广播表写放大：每写一次同步所有库，别把业务表配成广播表。
- 跨库 JOIN 不要硬扛，字段冗余（订单里冗余商品名/用户昵称）+ 应用层批量组装才是常态解法。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 202：`LIMIT 100000, 10` 让每个分片吐出 10 万行——跨分片分页的内存陷阱

**📍 场景还原**
运营后台的订单列表支持深翻页，接口里是这行"看起来无害"的 SQL：

```sql
SELECT * FROM t_order ORDER BY create_time DESC LIMIT 100000, 10;
```

翻到第 1 万页时接口 8 秒超时，随后应用 Full GC 频繁，某次直接 `OutOfMemoryError: Java heap space`。开发第一反应是"MySQL 慢"，去数据库看慢日志，发现单条物理 SQL 只要 40ms。

**🔍 问题定位**
ShardingSphere 改写后的物理 SQL 是每个分片 `LIMIT 0, 100010`（偏移量 + 页大小），16 个分片 = 内存里要装 160 万行再排序归并，取第 100000~100010 条。慢的不是数据库，是**归并阶段的应用堆内存**。

```
✗ 逻辑分页  LIMIT 100000,10
   ┌────────┐ ┌────────┐        ┌────────┐
   │t_order0│ │t_order1│  ...   │t_order15│   每片返回 100010 行
   └───┬────┘ └───┬────┘        └───┬────┘
       └──────────┴─── 160 万行进堆 ─┴────► 排序 → 取 10 行 → OOM

✓ 游标分页  WHERE create_time < ? ORDER BY create_time DESC, order_id DESC LIMIT 10
   每个分片只回 10 行 ──► 归并 160 行 ──► 取 10 行，内存恒定
```

**💡 解决方案**

```java
// 游标（seek）分页：把 offset 换成"上一页最后一条的排序值"
@Mapper
public interface OrderMapper {
    @Select("""
        SELECT order_id, order_no, create_time FROM t_order
        WHERE user_id = #{userId}
          AND (create_time, order_id) < (#{lastTime}, #{lastId})
        ORDER BY create_time DESC, order_id DESC
        LIMIT #{size}
        """)
    List<OrderVO> pageByCursor(@Param("userId") Long userId,
                               @Param("lastTime") LocalDateTime lastTime,
                               @Param("lastId") Long lastId,
                               @Param("size") int size);
}
```

| 方案 | 适用 | 代价 |
|---|---|---|
| 限制最大页数（最多翻 100 页） | C 端列表，绝大多数用户不深翻 | 产品侧要接受 |
| 游标分页（seek method） | 无限流、时间线、导出 | 不支持随机跳页 |
| 二次查询法 | 必须支持跳页 | 实现复杂：先查各片第 N 条的排序值，定位全局偏移再回查 |
| 异构索引（ES / 宽表） | 多维度筛选、复杂排序 | 多一套同步链路 |

**🧠 记忆锚点**
下次分片后分页变慢，先看"**LIMIT 的 offset 是不是被放大到每个分片上了**"——要深翻就改游标，不要加机器。

**⚠️ 踩坑提醒**
- `ORDER BY` 字段必须**全局唯一**（`create_time` 相同会翻页丢数据/重复），记得补 `order_id` 做二级排序。
- `SELECT *` 会让归并内存再翻几倍，只查需要的列。
- 分片数越多，同一个 offset 的放大倍数越大，16 片就是 16 倍。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 203：`@Transactional` 管不住跨库——LOCAL/XA/BASE 到底怎么选

**📍 场景还原**
订单库和库存库垂直拆开之后，下单逻辑还是老样子：

```java
@Transactional
public void createOrder(OrderDTO dto) {
    orderMapper.insert(order);        // ds0: order_db
    stockMapper.deduct(dto.getSkuId(), dto.getNum());  // ds1: stock_db
    if (dto.getNum() > 10) throw new BizException("超卖保护");  // 抛异常
}
```

测试环境"抛异常后订单回滚了"，看着没问题。上线后出现**库存扣了、订单没生成**，对账每天差几百单。

**🔍 问题定位**
ShardingSphere 默认事务类型是 `LOCAL`：每个物理库各开各的事务，`@Transactional` 只在**同一个物理连接**内保证原子性。跨库时第一条 SQL 在 ds0 提交、第二条在 ds1 提交，Java 异常只能回滚"当前数据源"的那一半，另一库已提交的数据纹丝不动。

```
✗ LOCAL（默认）：两个库两个独立事务
   begin(ds0) insert ──commit(ds0)✔
   begin(ds1) update ──commit(ds1)✔
   throw ──► 只能回滚"当前"事务，另一库已成事实

✓ 拆成"本地事务 + 消息"：
   ┌─ ds0 本地事务 ─────────────────────┐
   │ insert order + insert outbox_msg   │  同一库，真原子
   └──────────────┬─────────────────────┘
                  │ 事务提交后投递（或 CDC 抓 binlog）
                  ▼
            MQ ──► 库存服务扣减（幂等：唯一键 + 版本号）
                  失败 → 重试 / 死信 / 每日对账兜底
```

**💡 解决方案**
选型顺序：**能拆成本地事务 > 最终一致 > 强一致**。

| 模式 | 一致性 | 性能 | 适用 |
|---|---|---|---|
| LOCAL | 仅单库 | 最好 | 同库不同表（同库分表天然安全） |
| XA（2PC） | 强一致 | 差：一阶段锁到全局提交，长事务占连接 | 极少量的资金核心链路，且必须短 |
| BASE / Seata AT | 最终一致 | 好 | 90% 业务（AT 有全局锁，注意热点行） |
| 本地消息表 + MQ | 最终一致 | 最好 | 订单-库存-积分这类跨服务编排 |

工程落地要点：消费端必须**幂等**（业务唯一键 + `INSERT IGNORE` / 乐观锁版本号），再加每日对账任务兜底。切换事务模式只需一行（但仍建议先做业务拆分）：

```yaml
spring:
  shardingsphere:
    props:
      proxy-transaction-type: LOCAL   # LOCAL / XA / BASE
```

**🧠 记忆锚点**
下次写"跨库 + @Transactional"，先问"**这两个表在同一个物理库吗**"——不在，就不是事务问题而是分布式一致性问题。

**⚠️ 踩坑提醒**
- XA 不是银弹：一阶段 `XA END/PREPARE` 后行锁不放，直到全局提交，长事务直接把库拖死。
- `@Transactional` 自调用、private 方法、异常被 catch 吞掉，都会让本地事务也失效（AOP 代理问题）。
- 同库分表（`ds0` 下 16 张表）仍是本地事务，这也是"先分表后分库"的价值所在。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 204：迁移切读后部分用户订单"消失"——负数取模把数据送进了不存在的分片

**📍 场景还原**
8000 万行的订单表要迁到 `2 库 × 8 表`。团队按标准四阶段做双写迁移：双写 → 全量同步历史数据 → 校验 → 切读。切读当天客服反馈"个别老用户查不到历史订单"，而这些订单在新库里**明明查得到**（用 `order_id` 精确查）。

**🔍 问题定位**
顺着 `user_id` 查：`SELECT * FROM t_order WHERE user_id = -1` 返回空。查迁移脚本日志，发现这些用户的 `user_id` 是**负数**（早期退款占位账号、测试导入数据）。

Java 的 `%` 对负数是**向零取整**，结果是负数：

```
-5 % 3 = -2      ← Java / C / Go 都是这个语义
Math.floorMod(-5, 3) = 1   ← 数学意义上的模

分片计算：-1 % 16 = -1
   → 路由到 t_order_-1（不存在）
   → 数据被写进"兜底表"，或直接路由失败，成了孤儿数据
```

更隐蔽的是：迁移脚本里用的是 Python/Shell 算的分片号（负数取模结果不同），**新旧两套算法对同一 user_id 算出了不同分片**，校验脚本又只比了总行数（总数一致），所以没发现。

**💡 解决方案**

```java
// 分片算法统一用 floorMod / 位运算，并在入口做非空+非负校验
public class UserIdShardingAlgorithm implements StandardShardingAlgorithm<Long> {
    private static final int TABLE_COUNT = 8;   // 必须是 2 的幂

    @Override
    public String doSharding(Collection<String> targets, PreciseShardingValue<Long> sv) {
        Long userId = sv.getValue();
        if (userId == null) throw new IllegalArgumentException("分片键不能为空: " + sv.getColumnName());
        long v = Math.abs(userId);                      // 或统一偏移成正数
        int idx = (int) (v & (TABLE_COUNT - 1));        // 等价于 floorMod，且更快
        String target = sv.getLogicTableName() + "_" + idx;
        return targets.stream().filter(target::equals).findFirst()
                .orElseThrow(() -> new IllegalStateException("分片不存在: " + target));
    }
}
```

迁移的四阶段（每阶段都可回滚）：

```
① 双写        写旧库 + 写新库（读仍走旧库）
                 └ 失败写本地消息表，定时任务补偿
② 全量同步    历史数据按新规则重算分片 → 灌入新库（低峰期限流跑）
③ 校验        count 对比 + 分片分布对比 + 抽样字段 MD5 对比
                 ✗ 只比总数会漏掉"分片错位"（总数对、位置错）
④ 灰度切读    按 user_id 白名单 1% → 10% → 50% → 100%，出问题秒切回旧库
```

| 校验项 | 能发现什么 |
|---|---|
| 总行数对比 | 丢数据 |
| **按分片行数对比** | 分片错位、负数/边界值 bug |
| 关键字段 checksum（`MD5(GROUP_CONCAT(...))` 分批） | 字段被截断、精度丢失、时区偏移 |
| 抽样双向比对（旧库有→新库无 / 反之） | 双写漏写、并发覆盖 |

**🧠 记忆锚点**
下次迁移切读后"部分数据查不到"，先查"**分片键有没有负值/空值，两套算法算出的分片号一致吗**"。

**⚠️ 踩坑提醒**
- 任何语言混写分片逻辑都是事故温床：Java `%`、Python `%`、SQL `MOD()` 对负数行为不同，统一封装成一个算法类/一个 UDF。
- 空分片键会走全路由甚至 NPE，入口必须拦。
- 双写期间"先写旧库后写新库"要加本地消息表补偿，否则 MQ 丢一条就是永久不一致。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 205：16 表扩 32 表，为什么"改成 %32"等于全量重刷

**📍 场景还原**
两年前按 `user_id % 16` 分了 16 张表，每张 800 万行，逼近瓶颈。运维提议"周末停服 8 小时，把 `%16` 改成 `%32` 重新灌一遍"。结果评估发现：8000 万行数据按新规则几乎**全部要换位置**，迁移 + 校验至少 20 小时，业务方不接受。

**🔍 问题定位**
取模分片的扩容是"全量洗牌"：

```
user_id=100： 100 % 16 = 4   →  100 % 32 = 4    （留）
user_id=101： 101 % 16 = 5   →  101 % 32 = 5    （留）
user_id=116： 116 % 16 = 4   →  116 % 32 = 20   （走）
user_id=117： 117 % 16 = 5   →  117 % 32 = 21   （走）
```

16→32 时，只有"新表号 = 旧表号"的那一半数据可以原地不动，另一半必须搬到 `i+16`。理论上要搬 50%，但**如果新旧表混在同一批库、且迁移脚本没做幂等**，实际会退化成全量重刷。

**💡 解决方案**
双倍扩容（每次 ×2），只搬一半，且可以按表分批灰度：

```
扩容前： t_order_0 ... t_order_15               （16 张，user_id % 16）
扩容后： 每个旧表 i 拆成 i 和 i+16

   t_order_4  ──┬── user_id % 32 == 4   → 留在 t_order_4
                └── user_id % 32 == 20  → 搬到 t_order_20

   新表 t_order_16..31 此时只接"新写入"（按新规则路由），
   历史数据后台限流迁移，迁完校验、再切读。
```

其它两条路线：

| 扩容方案 | 迁移量 | 代价 |
|---|---|---|
| 取模 + 双倍扩容 | 50%，可分表灰度 | 分片数必须 2^n，长期看仍会再搬 |
| 一致性哈希（哈希环 + 虚拟节点） | 1/N，最少 | 实现复杂，节点少时易倾斜，需虚拟节点 |
| 范围/时间分片（按月） | 0（新数据进新表） | 热点全压最新分片，历史查询要跨表 |
| 一开始就分到位（64 表） | 0 | 前期单表很空，连接数/运维成本上升 |

工程上再加两道保险：**双写灰度开关**（新老集群同时写，读流量按白名单切）+ **回滚开关**（配置中心一键切回），别用"改代码重新发版"当回滚手段。

**🧠 记忆锚点**
下次要扩容分片，先问"**是不是 2 的幂、能不能双倍扩**"——能，就只搬一半；不能，就得洗牌。

**⚠️ 踩坑提醒**
- 分片数不是越多越好：单库建议 ≤ 8 个分片，总分片 ≤ 64，否则连接数、归并成本、DDL 遍历成本一起爆炸。
- 用了基因法/号段且位数与分片数绑定的，扩容要重算历史 ID，代价极高——扩容规划要在上基因法之前做完。
- DDL（加字段/加索引）要遍历所有物理表，必须走自动化工具，手改必漏。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 206：2 库 × 8 表配出 640 个连接，MySQL 直接 "Too many connections"

**📍 场景还原**
单库时代 HikariCP 配 `maximum-pool-size: 20` 跑了两年很稳。改成 2 库 16 表后照抄老配置，上线半小时监控告警：

```
com.mysql.cj.jdbc.exceptions.CommunicationsException:
Data source rejected establishment of connection,
message from server: "Too many connections"
```

数据库 `max_connections = 500`，应用只有 4 个 Pod，怎么算都不该超。

**🔍 问题定位**
把"每张逻辑表一个池"和"每个物理库一个池"搞混了：

```
✗ 按逻辑表算：16 张表 × 20 连接 = 320 / Pod × 4 Pod = 1280  （早就爆了）
✓ 按物理库算：2 个 dataSource × 20 连接 = 40 / Pod × 4 Pod = 160  （安全）
```

ShardingSphere 的连接池是配在 **`dataSource`（物理库）级别**的，16 张表共用同一个库的连接池；真正让连接数膨胀的是"每个 Pod × 每个物理库 × 池大小"，以及跨分片查询时一个请求要同时占用多个连接。

**💡 解决方案**

```yaml
spring:
  shardingsphere:
    datasource:
      names: ds0,ds1
      ds0:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://10.0.0.11:3306/order_db0?useSSL=false&serverTimezone=Asia/Shanghai
        username: root
        password: ${DB_PWD}
        maximum-pool-size: 20          # 每个物理库 20，不是每张表 20
        minimum-idle: 5
        connection-timeout: 3000
        idle-timeout: 600000
        max-lifetime: 1800000
    props:
      max-connections-size-per-query: 4   # 单次跨分片查询最多占用几个连接
      sql-show: false                     # 生产关掉，日志量惊人
```

容量反推公式：

```
应用总连接 ≈ Pod 数 × 物理库数 × maximum-pool-size
必须满足：应用总连接 + 其他系统连接 ≤ max_connections × 0.8（留 20% 余量）

4 Pod × 2 库 × 20 = 160 ≤ 500 × 0.8 = 400   ✔
```

| 指标 | 建议值 | 说明 |
|---|---|---|
| 单库 `maximum-pool-size` | 10~20 | 超过 CPU 核数×2 收益递减，反而增加上下文切换 |
| `connection-timeout` | 3000ms | 拿不到连接快速失败，别让请求无限排队 |
| `max-connections-size-per-query` | 2~8 | 太大则单请求吃光池子；太小则跨片查询串行变慢 |
| 池监控 | 活跃/等待/超时 | 等待数持续 > 0 才是真不够，先查慢 SQL 再说扩容 |

**🧠 记忆锚点**
下次分片后报 `Too many connections`，先算"**Pod 数 × 物理库数 × 池大小**"，别急着调 `max_connections`。

**⚠️ 踩坑提醒**
- 无分片键的广播查询会**同时占用所有分片的连接**，一个慢查询能把整池拖干——这是连接耗尽的隐形杀手。
- `sql-show: true` 留在生产会打印全量 SQL（含参数），既拖性能又泄敏。
- 用 ShardingSphere-Proxy 时，连接数在 Proxy 侧，应用连的是 Proxy，算法完全不同。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 207：按 seller_id 分片，头部大卖家把一张表撑到 2000 万——数据倾斜的识别与拆解

**📍 场景还原**
一个 B2B 采购平台按 `seller_id % 16` 分订单表。上线半年后监控发现：`t_order_3` 单表 2100 万行、磁盘 92%，而 `t_order_9` 只有 180 万行；`t_order_3` 所在库 CPU 常年 80%，慢查询全集中在这一个分片。业务侧反馈"大卖家后台列表越来越慢"。

**🔍 问题定位**
分片键选的是**卖家维度**，而 B2B 的销量分布是典型的长尾：头部 1% 卖家贡献 30%+ 订单。`seller_id` 基数低、分布极度不均，取模只能保证"哈希均匀"，保证不了"业务量均匀"。

```
各分片行数（万）
 t0  ███████████████ 1500
 t1  ██████ 620
 t2  ███ 310
 t3  █████████████████████ 2100   ← 头部大卖家聚集
 ...
 t9  ██ 180
     哈希均匀 ≠ 数据均匀
```

**💡 解决方案**
第一步先把分片键换成**高基数、与查询强相关、天然均匀**的键——这个场景应该是 `buyer_id`（采购方），因为 90% 的查询是"我的采购单"，而且买家数量多、分布长尾不明显。

如果业务确实必须按卖家查，用**加盐（salt）拆热点**：

```java
// seller_id 后缀加 0~3 的盐，把一个大卖家拆成 4 份
public static String shardKey(long sellerId) {
    int salt = ThreadLocalRandom.current().nextInt(4);   // 写：随机撒
    return sellerId + "_" + salt;
}

// 读：不带 seller 条件时 4 路并发查再合并；带 seller 时 4 路都要查（fan-out 可控）
```

```
✗ 单键分片
   seller_id=888（头部）──► t_order_7（2100 万行，单点热点）

✓ 加盐分片（盐位 0..3）
   seller_id=888 ──► t_order_7_0 / _1 / _2 / _3   （每个 ~525 万行）
                     读时 4 路并发 + 归并，写时随机撒

✓ 更优：热点独立路由
   白名单 top 50 大卖家 ──► 独立库/独立表（甚至独立实例），其余走常规分片
```

配套治理手段：
- **监控各分片行数/磁盘/QPS**，倾斜比 > 2:1 就告警（这是最早能发现问题的信号）。
- 大卖家走**独立路由 + 独立缓存**，别让一个客户影响全站。
- 冷热分离：12 个月前的订单归档到冷库，热库只留近期数据，从根上压住单表体积。

**🧠 记忆锚点**
下次选分片键，除了"查询高频"，还要加一条"**业务量天然均匀**"——卖家、商家、租户这类键天生倾斜。

**⚠️ 踩坑提醒**
- 加盐后范围查询、全量聚合必须 fan-out 到所有盐位，`COUNT(*)`/报表会变慢，报表应该走离线数仓。
- 加盐会让"同一个卖家的数据分散"，跨盐位的事务又回到分布式事务问题，权衡后再用。
- 分片键不可变：上线后想从 `seller_id` 换成 `buyer_id`，等于一次全量迁移 + 双写灰度，代价极高，**选型阶段就要想清楚**。

**难度标签**：⭐⭐⭐⭐ 高级

---

### 💡 学习建议

本期是"分库分表与海量数据治理"的开篇 10 条，主线其实只有一句话：**分片把一个问题换成了十个问题**。建议按下面的顺序收口：

1. **先建立决策框架，别急着写配置**
   把"什么时候该拆"做成一张自己的判断表（数据量 / QPS / 分片键质量 / 团队运维能力）。低于 2000 万行优先分区表 + 读写分离 + 缓存，这是成本最低的路。

2. **手写一遍分片算法，比看十篇文章有用**
   用本地 MySQL 起 2 库 4 表，跑通：`INLINE` 取模 → 自定义 `StandardShardingAlgorithm` → 广播表 → 绑定表，每一步都用 `sql-show` 观察逻辑 SQL 到物理 SQL 的改写。你会亲眼看到"广播路由"和"笛卡尔路由"长什么样。

3. **把四个"必答题"写成自己的话**
   - 分片键怎么选？（均匀 + 高频 + 不可变）
   - 全局 ID 怎么发？（雪花 workerId 唯一 + 回拨策略 / 号段）
   - 跨片查询怎么办？（绑定表 → 冗余字段 → 应用层组装 → ES）
   - 扩容怎么扩？（2^n + 双倍扩容 + 双写灰度 + 回滚开关）

4. **补两块前置知识**
   分布式事务（Seata AT/TCC、本地消息表）和一致性哈希（哈希环 + 虚拟节点）。这两块是分库分表面试的延伸追问区。

5. **下一步预告**
   下期进入新板块「Elasticsearch 与搜索优化」或「分布式 ID 与分布式事务深入」（按轮换顺延），会从"分片后的检索"接上今天的内容。

> 📌 今天的 10 条里，**198（分片键）、201（绑定表）、204（负数取模）、206（连接数）** 是最容易在真实项目里踩到的四个，建议优先吃透。


---
