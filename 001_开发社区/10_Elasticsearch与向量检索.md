# Elasticsearch与向量检索

> ES 查询优化、kNN 向量检索、混合检索
> 共 20 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 208：翻到第 501 页就 400 → 深分页的正确打开方式]]
- [[#窍门 209：term 查"手机壳"0 条结果，match 却能查到 → 分词器错配]]
- [[#窍门 210：查"红色 XL"却返回"红色 L"和"黑色 XL" → 对象数组被拍平了]]
- [[#窍门 211：日志接入一个月，mapping 涨到 3000 个字段 → 字段爆炸]]
- [[#窍门 212：集群变 yellow，第二天直接写不进去 → 磁盘水位线的三级阶梯]]
- [[#窍门 213：1200 万条商品导入跑了 9 小时 → bulk + 关刷新 + 关副本]]
- [[#窍门 214：price 建成了 text，想改成数值 → 别名 + reindex 零停机换血]]
- [[#窍门 215：列表页 QPS 一上来 CPU 打满，排序还是乱的 → must 和 filter 用反了]]
- [[#窍门 216：报表 UV 98.7 万，MySQL 算出来 100 万 → 聚合是"近似值"]]
- [[#窍门 217：后台改完价格，列表还是旧价 → ES 是"近实时"不是"实时"]]
- [[#窍门 218：kNN 召回忽高忽低，问题不在 embedding 而在 `num_candidates`]]
- [[#窍门 219：多租户检索串数据——`filter` 写在 `knn` 外面就是后过滤]]
- [[#窍门 220：`dot_product` 要求单位向量，bulk 静默失败 50 万条只进了 0 条]]
- [[#窍门 221：换 embedding 模型 = 换 dims，mapping 改不了只能重建]]
- [[#窍门 222：为了提召回把 `m` 调到 64，索引慢 4 倍内存翻倍]]
- [[#窍门 223：灌了两个月数据，查询慢 8 倍——段太多，每段一张 HNSW 图]]
- [[#窍门 224：4000 万向量装不进内存——量化 + oversample 救回来]]
- [[#窍门 225：混合检索 `0.7*BM25 + 0.3*向量`，向量那一路等于没生效]]
- [[#窍门 226：换了 embedding 模型，新旧向量混在一个索引里"精神分裂"]]
- [[#窍门 227：RAG 答非所问，不是模型笨，是 chunk 和 top-k 配错了]]

---

## 窍门 208：翻到第 501 页就 400 → 深分页的正确打开方式

**📍 场景还原**
后台商品列表，运营要"按销量排序，翻到第 500 页找那批滞销品"。前端传 `page=500, size=20`，Java 侧拼成 `from=9980, size=20`，结果接口直接 500：

```
{"error":{"root_cause":[{"type":"illegal_argument_exception",
"reason":"Result window is too large, from + size must be less than or equal to: [10000] but was [10000]..."}]}}
```

改成 `from=9980` 之前明明能翻到 400 页，现在运营一点就报错，还骂后端"翻页都做不好"。

**🔍 问题定位**
ES 是分片架构，`from + size` 不是"跳过多少条"，而是**每个分片都要把 from+size 条捞回协调节点**，再由协调节点内存排序取前 size 条。

```
商品索引 5 个分片，查询 from=9980 size=20（要第 500 页）
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ shard 0  │ │ shard 1  │ │ shard 2  │ │ shard 3  │ │ shard 4  │
│ 取前10000 │ │ 取前10000 │ │ 取前10000 │ │ 取前10000 │ │ 取前10000 │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
     └────────────┴─────┬──────┴────────────┴────────────┘
                        ▼
              协调节点内存归并 50000 条
              → 排序 → 丢掉前 9980 条 → 返回 20 条
                        ▼
              页码越深，内存/CPU 越爆炸
```
`index.max_result_window` 默认就是 `10000`，这个限制**不是 bug，是保护**——放开它就是在给节点埋 OOM。

**💡 解决方案**
按场景选三种姿势，别再想着"调大 max_result_window"：

| 场景 | 方案 | 特点 |
|---|---|---|
| 用户真翻页（前 N 页） | 保留 `from/size`，前端限制最大 100 页 | 简单，成本可控 |
| 后台导出 / 全量遍历 | `search_after` + PIT（7.10+）| 无状态、可并发、不吃内存 |
| 只需一次性快照遍历 | `scroll` | 占资源、不能跳页，导完必须 clear |

```java
// 导出 120 万订单：search_after 游标分页（必须带唯一 tiebreaker）
SearchSourceBuilder sb = new SearchSourceBuilder()
    .size(1000)
    .sort("create_time", SortOrder.ASC)
    .sort("_id", SortOrder.ASC)   // ⚠️ 没有唯一 tiebreaker 会漏数据/重复
    .query(QueryBuilders.rangeQuery("create_time").gte(start));

Object[] searchAfter = null;
do {
    if (searchAfter != null) sb.searchAfter(searchAfter);
    SearchResponse resp = client.search(new SearchRequest("order_idx").source(sb), RequestOptions.DEFAULT);
    SearchHit[] hits = resp.getHits().getHits();
    if (hits.length == 0) break;
    for (SearchHit h : hits) export(h.getSourceAsMap());
    searchAfter = hits[hits.length - 1].getSortValues();  // 用最后一条的排序值当游标
} while (true);
```

前端要"跳到第 500 页"怎么办？改成**二次查询法**：先只取主键（`_source: false`，`from/size` 在 1 万内），拿到当前页 20 个 id 后，再用 `ids` 查询捞 `_source`。或者干脆给业务讲清楚：深翻页不是搜索场景，是导出场景 → 走异步导出任务。

**🧠 记忆锚点**
下次看到 `Result window is too large`，就想"5 个分片各捞 1 万条归并"——**用户翻页用 from/size 封顶，数据导出用 search_after 游标**。

**⚠️ 踩坑提醒**
- `search_after` 必须配合 `sort`，且排序字段要能唯一确定顺序（加 `_id` 或 `_shard_doc`），否则同分文档顺序不稳，翻页会漏/重。
- 翻页期间有数据写入，`from/size` 会出现"第 2 页重复第 1 页的某条"，对一致性要求高的场景要配 PIT（Point In Time，时间点快照）。
- 顺带一个同类错误：按 2000 个 id 批量查时用 `bool.should` 循环拼，会报 `too_many_clauses: maxClauseCount is set to 1024`。改成 `terms` 查询（默认上限 `index.max_terms_count=65536`），再超就按 5 万一批拆开或走 `terms lookup`。参见 [Elasticsearch 布尔查询超限](https://elasticsearch.cn/question/9949)

**难度标签**：⭐⭐⭐ 提升
📎 来源：[Elastic 官方分页文档](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results)、[Stack Overflow: 如何取超过 10000 条](https://stackoverflow.com/questions/41655913/how-do-i-retrieve-more-than-10000-results-events-in-elasticsearch)

---


---

## 窍门 209：term 查"手机壳"0 条结果，match 却能查到 → 分词器错配

**📍 场景还原**
搜索接口用 `term` 查商品名，前端输入"iPhone手机壳"，商品库里确实有 `iPhone15手机壳`，但返回 0 条。开发同学第一反应是"数据没同步"，去 MySQL 一查数据在，ES 里 `_source` 里也有这条。换成 `match` 一查就有了。

**🔍 问题定位**
`name` 是 `text` 类型、走 IK 分词器，写入时已经被切碎：

```
写入 "_source": "iPhone15手机壳"
        │
        ▼  IK 分词（ik_max_word）
倒排索引：iphone / 15 / 手机 / 手机壳 / 壳 ...
        │
        ├── term: "iPhone手机壳"  → 拿整串去倒排表精确找 → 找不到 ✗
        └── match: "iPhone手机壳" → 先用同样的分词器切开 → 有交集 ✓
```

**核心规则一句话：`term` 不分析查询词，`match` 会分析。** 所以 `term` 只能用于 `keyword` 或数值/日期字段。

**💡 解决方案**

| 查询 | 是否分词 | 是否算分 | 用在哪 | 典型坑 |
|---|---|---|---|---|
| `term` | ✗ | ✗ | `keyword`、状态码、id | 查 text 字段必 0 结果 |
| `match` | ✓ | ✓ | 全文检索 | 会召回"手机"和"壳"的泛结果 |
| `match_phrase` | ✓ | ✓ | 要求词序相邻 | 中间隔字就查不到 |
| `wildcard`/`regexp` | ✗ | ✗ | 前缀、模糊 | 前缀通配会扫全部 term，禁用 `*xxx*` |

```java
// ✗ 错误：拿整个短语打 text 字段
QueryBuilders.termQuery("name", "iPhone手机壳");

// ✓ 正确 1：全文检索走 match，并提高短语命中权重
QueryBuilders.boolQuery()
    .should(QueryBuilders.matchPhraseQuery("name", keyword).boost(3))
    .should(QueryBuilders.matchQuery("name", keyword))
    .minimumShouldMatch(1);

// ✓ 正确 2：精确匹配/聚合走 .keyword 子字段
QueryBuilders.termQuery("name.keyword", "iPhone15手机壳");
```

mapping 上给需要"既能搜又能精确匹配"的字段加子字段：
```json
"name": {
  "type": "text",
  "analyzer": "ik_max_word",
  "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }
}
```

**🧠 记忆锚点**
下次"ES 里明明有数据却查不到"，先问一句"**这个字段是 text 还是 keyword？我用的是 term 还是 match？**"——text 配 term 就是拿整句去查字典。

**⚠️ 踩坑提醒**
- 对 `text` 字段做 `sort` 或 `terms` 聚合会报 `Fielddata is disabled on text fields by default`，用 `.keyword` 而不是开 `fielddata=true`（开了一个字段就能吃掉几个 G 堆内存）。
- `term` 查 `keyword` 时大小写、前后空格敏感，"iPhone " 带个空格也查不到，入库前统一 `trim + lowercase`。
- `ignore_above: 256` 意味着超长值不进 keyword 索引，长文本走精确匹配会静默失败。

**难度标签**：⭐⭐ 进阶
📎 来源：[掘金《Elasticsearch 使用避坑记》](https://juejin.cn/post/7368484446143512613)、[Easy-Es 避坑指南：keyword/text 与 term/match 区别](https://www.easy-es.cn/pages/4c01d7/)

---


---

## 窍门 210：查"红色 XL"却返回"红色 L"和"黑色 XL" → 对象数组被拍平了

**📍 场景还原**
服装商城，SKU 存在 `skus` 数组里：`[{color:红, size:L}, {color:黑, size:XL}]`。用户筛"红色 + XL"，返回了这两件都不符合条件的商品——颜色和尺码"串味"了。这是 ES 里最经典的一类"查得对但结果错"，比报错更难发现。

**🔍 问题定位**
`object` 类型（默认）会把数组**扁平化**成"每个字段一个多值列表"，对象边界直接丢失：

```
文档：skus = [ {color:红, size:L}, {color:黑, size:XL} ]
                    │  Lucene 只认"字段→值列表"
                    ▼
        skus.color = [红, 黑]
        skus.size  = [L, XL]
                    │
查询 color=红 AND size=XL
        └── 红 在 color 列表里 ✓ ，XL 在 size 列表里 ✓ → 命中 ✗（假阳性）
```

**💡 解决方案**
用 `nested` 类型，每个数组元素是独立的隐藏文档，查询时必须用 `nested` query 把条件"关进同一个对象"：

```json
PUT /product
{ "mappings": { "properties": {
    "skus": { "type": "nested",
      "properties": { "color": {"type":"keyword"}, "size": {"type":"keyword"}, "stock": {"type":"integer"} }
    }
}}}
```

```java
// ✓ 条件被约束在同一个 sku 对象内
QueryBuilders.nestedQuery("skus",
    QueryBuilders.boolQuery()
        .must(QueryBuilders.termQuery("skus.color", "红"))
        .must(QueryBuilders.termQuery("skus.size", "XL"))
        .must(QueryBuilders.rangeQuery("skus.stock").gt(0)),
    ScoreMode.Max)
    .innerHits(new InnerHitBuilder().setSize(3));   // 只返回命中的那个 SKU
```

| 方案 | 正确性 | 查询性能 | 更新成本 | 适用 |
|---|---|---|---|---|
| `object` 扁平数组 | ✗ 会串味 | 快 | 低 | 数组元素之间无关联语义（如 tags） |
| `nested` | ✓ | 慢 2-5 倍 | 改一个 SKU 要重建整篇文档 | 元素内字段必须联合判断 |
| 父文档 + 子文档 | ✓ | 最慢 | 灵活 | 一对多且子文档独立更新 |

**🧠 记忆锚点**
下次"筛选条件越多结果越离谱"，就想"**数组里的对象被拍平了，字段之间失去了绑定关系**"——要么换 nested，要么承认它只是多值标签。

**⚠️ 踩坑提醒**
- `nested` 字段**不能直接跨对象聚合**，要 `nested` + `reverse_nested` 才能回到父文档维度。
- `nested` 文档数 = 父文档数 × 数组长度，SKU 上千的商品慎用，索引会膨胀数倍。
- 别在 `nested` 里做 `must_not`：`nested.must_not` 的语义是"存在某个不满足的子对象"，和直觉相反——要排除得把 `must_not` 放在**外层**包住整个 nested query。

**难度标签**：⭐⭐⭐ 提升
📎 来源：[Elastic 官方 nested 文档](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/nested)、[Nested Fields: Why and How to Avoid Them](https://bigdataboutique.com/blog/nested-fields-in-elasticsearch-why-and-how-to-avoid-them-4495f6)

---


---

## 窍门 211：日志接入一个月，mapping 涨到 3000 个字段 → 字段爆炸

**📍 场景还原**
日志/埋点数据直接 JSON 灌 ES，一开始很爽：不用设计 mapping。两周后集群开始报警，写入变慢、master 频繁 GC，`GET logs/_mapping` 有 2000+ 字段，索引体积是原始数据的 3 倍。某天还直接报：

```
"type": "illegal_argument_exception",
"reason": "Limit of total fields [1000] has been exceeded while adding new fields [3]"
```

**🔍 问题定位**
动态映射（dynamic mapping）给每个**新出现的 JSON key** 自动建字段，字符串默认建 **text + keyword 两个字段**（两份索引结构）。埋点里 `{"event": {"page": "home", "param_1": "...", "param_2": "..."}}` 这种任意 key，字段数会线性爆炸。

更阴的一点：**类型是被"猜"出来的**。
- `"version": "007"` → 猜成 `text`（因为前导零不是合法数字），后面想范围比较就废了
- `"code": "2026-11-04"` → 日期探测命中，猜成 `date`，第二天写入 `"2026-11-04 10:00:00 补录"` 直接 `mapper_parsing_exception`
- 同一个字段第一天是数字、第二天是字符串 → 冲突，整条文档被拒

**💡 解决方案**
**先建索引再灌数据**，mapping 显式声明，动态映射收紧：

```json
PUT /logs-2026.11
{
  "settings": { "index.mapping.total_fields.limit": 2000 },
  "mappings": {
    "dynamic": "strict",              // 未声明字段直接报错，早暴露脏数据
    "date_detection": false,          // 关掉"像日期就当日志"的猜测
    "numeric_detection": false,
    "properties": {
      "message":   { "type": "text", "analyzer": "ik_max_word" },
      "level":     { "type": "keyword" },
      "@timestamp":{ "type": "date" },
      "ext":       { "type": "flattened" }   // 任意 KV 塞这里，整体当一个字段
    }
  }
}
```
`flattened` 是关键：把一坨不确定结构的 JSON 存成**单个字段**，可以做 term 查询，但不会产生子字段。7.3+ 可用。

| dynamic 取值 | 行为 | 用在 |
|---|---|---|
| `true`（默认） | 自动加字段 | 探索期，别上生产 |
| `false` | 不加字段但存 `_source`（不可搜） | 结构基本稳定，容忍脏字段 |
| `strict` | 遇未知字段直接抛异常 | 核心业务索引 |

**🧠 记忆锚点**
下次看到"字段数超 1000"或"昨天还能写今天写不进"，就想"**动态映射在替我瞎猜类型**"——核心索引 `dynamic: strict`，不确定结构一律 `flattened`。

**⚠️ 踩坑提醒**
- `total_fields.limit` 调大只是把问题往后推，字段多 → cluster state 变大 → master 发布变慢，最终全网超时。
- 已经炸了的索引只能重建：新建 mapping 干净的索引 → `_reindex` → 别名切换（见窍门 214）。
- text + keyword 双份索引，对不需要全文搜索的字段（如 `traceId`、`orderNo`）只留 `keyword`，直接省一半空间。

**难度标签**：⭐⭐⭐ 提升
📎 来源：[Elastic 官方博客：3 招防止映射爆炸](https://www.elastic.co/cn/blog/3-ways-to-prevent-mapping-explosion-in-elasticsearch)、[动态映射官方文档](https://www.elastic.co/docs/manage-data/data-store/mapping/dynamic-mapping)

---


---

## 窍门 212：集群变 yellow，第二天直接写不进去 → 磁盘水位线的三级阶梯

**📍 场景还原**
三节点集群，某天 `GET _cluster/health` 返回 `yellow`，`unassigned_shards: 1`。想着"yellow 不影响查询"，就先去忙别的。第二天所有写请求 500：

```
"reason": "blocked by: [FORBIDDEN/12/index read-only / allow delete (api)]"
```
日志还在写入，但索引成了只读——这才是让人冒冷汗的时刻。

**🔍 问题定位**
`GET _cluster/allocation/explain` 一看：

```
"unassigned_info": { "reason": "ALLOCATION_FAILED", "last_allocation_status": "no" },
"node_decision": "no",
"deciders": [{ "decider": "disk_threshold",
  "explanation": "the node is above the high watermark cluster setting [cluster.routing.allocation.disk.watermark.high=90%]" }]
```

ES 的磁盘水位是三段式，**不是一步到位的**：

```
磁盘使用率
0% ─────────── 85% ─────────── 90% ─────────── 95% ───→ 100%
                │                │                │
          low watermark     high watermark   flood_stage
          不再分配新分片      尝试迁走分片      索引置为只读(read_only_allow_delete)
          → 副本 unassigned   → shard 搬迁风暴   → 写入全部失败
          → 集群 yellow        → IO 打满         → 日志还在打，业务已经挂了
```

**💡 解决方案**
按"止血 → 根治"两步走：

```bash
# 1. 看谁在吃盘、哪些分片没分配
GET _cat/allocation?v
GET _cluster/allocation/explain

# 2. 止血 A：临时放宽水位（争取时间，不是解决方案）
PUT _cluster/settings
{ "transient": {
    "cluster.routing.allocation.disk.watermark.low":  "90%",
    "cluster.routing.allocation.disk.watermark.high": "95%"
}}

# 3. 止血 B：解除只读（盘腾出来之后必须做，否则永远写不进）
PUT _all/_settings
{ "index.blocks.read_only_allow_delete": null }

# 4. 应急降副本：单节点故障时 yellow 秒变 green
PUT logs-2026.11/_settings { "number_of_replicas": 0 }

# 5. 根治：删过期索引 / 扩盘 / ILM 生命周期
DELETE logs-2026.09
```

**🧠 记忆锚点**
下次看到 `FORBIDDEN/12 read-only`，就想"**85 停分配、90 忙搬家、95 变只读**"——先腾盘，再清 `read_only_allow_delete`，最后查为什么会满。

**⚠️ 踩坑提醒**
- 只调 `watermark` 不清只读块，写入依然 403；清了只读块不腾盘，十分钟后又只读。
- `number_of_replicas: 0` 是应急手段，恢复后必须改回来，否则单点故障直接丢数据。
- yellow 不是"没事"：单节点宕机时副本起不来，可能直接滚成 red（主分片不可用 = 该索引查不了也写不了）。
- 单节点开发环境建了 `replicas: 1` 永远是 yellow，本地开发直接设 0。

**难度标签**：⭐⭐⭐ 提升
📎 来源：[Stack Overflow: Unassigned Shards, how to fix](https://stackoverflow.com/questions/19967472/elasticsearch-unassigned-shards-how-to-fix)、[Elastic 官方：诊断不可用分片](https://www.elastic.co/docs/troubleshoot/monitoring/unavailable-shards)

---


---

## 窍门 213：1200 万条商品导入跑了 9 小时 → bulk + 关刷新 + 关副本

**📍 场景还原**
MySQL 到 ES 的全量初始化任务，`for` 循环里一条一条 `index()`，跑了 9 个小时才 60%，还时不时 `429 Too Many Requests`。运维问"今晚能不能导完"，只能回"不知道"。

**🔍 问题定位**
三条叠加的浪费，每一条都是数量级：
1. **单条请求**：每条文档一次 HTTP 往返 + 一次 translog fsync，网络和磁盘都在空转
2. **每秒 refresh**：默认 `refresh_interval: 1s`，每写一批就把内存 buffer 刷成一个新 segment，段数量暴涨，段合并把 IO 吃光
3. **带副本写**：每个文档要同步到 replica 才算完，写放大 2 倍

**💡 解决方案**
全量导入的"临时放开 + 导完收回"标准动作：

```bash
# ① 导入前：关刷新、关副本（这两步是最大收益）
PUT product_v1/_settings
{ "index": { "refresh_interval": "-1", "number_of_replicas": 0 } }

# ② 用 _bulk 批量，5000 条 / 5-15MB 一批，由 4-8 个线程并发
# ③ 不指定 _id，让 ES 自动生成（省掉"写前读旧版本"的一次磁盘寻址）
# ④ 导入完成后恢复
PUT product_v1/_settings
{ "index": { "refresh_interval": "1s", "number_of_replicas": 1 } }

# ⑤ 段合并收口（只在不再写入的历史索引上做！）
POST product_v1/_forcemerge?max_num_segments=1
```

```java
// Java 侧：BulkProcessor 攒批 + 自动背压
BulkProcessor bp = BulkProcessor.builder(
        (req, l) -> client.bulk(req, RequestOptions.DEFAULT), listener)
    .setBulkActions(5000)              // 满 5000 条发一次
    .setBulkSize(new ByteSizeValue(10, ByteSizeUnit.MB))
    .setConcurrentRequests(4)          // 并发度，配合 429 重试
    .setBackoffPolicy(BackoffPolicy.exponentialBackoff())  // 遇 429 指数退避
    .build();
```

| 优化项 | 单条 vs bulk | 说明 |
|---|---|---|
| 请求模式 | ~2k docs/s → 3w+ docs/s | 量级差异，取决于硬件和文档大小 |
| `refresh_interval: -1` | 减少 30%-50% 段合并开销 | 导入期间不可搜索，业务低峰做 |
| `replicas: 0` | 写入吞吐约翻倍 | 导完必须改回 |
| 指定 `_id` | 慢 20%-50% | 有业务主键必须指定时，接受这个成本 |

**🧠 记忆锚点**
下次要"把几百万条数据灌进 ES"，就想"**批量 + 关刷新 + 关副本 + 导完 forcemerge**"这四件套，一条都不能少。

**⚠️ 踩坑提醒**
- `_forcemerge` 是重 IO 操作，**绝对不能在正在写入的索引上跑**，会把搜索线程拖死；`max_num_segments=1` 只对只读历史索引有意义。
- bulk 单批别超几十 MB，超大请求会把协调节点堆打爆，`EsRejectedExecutionException` 反而更慢。
- bulk 返回 200 不代表全成功：必须解析 `items[].error`，`version_conflict` / `mapper_parsing_exception` 都会被静默吞在响应体里。
- 导入期间用 `refresh_interval: -1`，别用 `refresh=true` 逐条刷，那等于把优化全抵消。

**难度标签**：⭐⭐⭐ 提升
📎 来源：[Elastic 官方：Tune for indexing speed](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/indexing-speed)、[火山引擎：如何提高 ES 集群写入性能](https://developer.volcengine.com/articles/7077502192109748232)

---


---

## 窍门 214：price 建成了 text，想改成数值 → 别名 + reindex 零停机换血

**📍 场景还原**
需求是"价格 100-500 区间筛选"，一查发现 `price` 被动态映射成了 `text`（因为第一批数据里混了 `"price": "面议"`）。ES **不允许修改已存在字段的类型**：

```
"type": "illegal_argument_exception",
"reason": "mapper [price] cannot be changed from type [text] to [double]"
```
直接改 mapping 行不通，重建索引又怕停服。

**🔍 问题定位**
字段类型在 Lucene 里决定了倒排/正排结构的物理形态，改了等于整个索引结构重来，所以只能"**建新索引 + 搬数据 + 切流量**"。关键是流量怎么切——**一开始就该用别名（alias），业务代码永远只认别名，不认物理索引名**。

```
业务代码 ──写/查──▶ [ alias: product_search ]
                          │
        ┌─────────────────┴─────────────────┐
        ▼                                   ▼
  product_v1（text，旧）            product_v2（double，新）
   8/1 之前                          8/1 之后 reindex 完成，原子切换
```

**💡 解决方案**
四步换血，全程不停服：

```bash
# ① 建 v2，mapping 显式写对
PUT product_v2
{ "mappings": { "properties": {
    "price":  { "type": "scaled_float", "scaling_factor": 100 },  # 金额用 scaled_float，省空间且精确到分
    "title":  { "type": "text", "analyzer": "ik_max_word",
                "fields": { "keyword": { "type": "keyword" } } }
}}}

# ② 后台异步 reindex（不阻塞当前请求），切片并发
POST _reindex?wait_for_completion=false&slices=auto
{ "source": { "index": "product_v1" }, "dest": { "index": "product_v2" } }
# → 返回 taskId，用 GET _tasks/<taskId> 看进度

# ③ 追增量：记录切换时间点，用 update_time 补一次
POST _reindex
{ "source": { "index": "product_v1",
    "query": { "range": { "update_time": { "gte": "2026-08-01T10:00:00" } } } },
  "dest": { "index": "product_v2" } }

# ④ 原子切换别名（一个请求内完成，无中间态）
POST _aliases
{ "actions": [
    { "remove": { "index": "product_v1", "alias": "product_search" } },
    { "add":    { "index": "product_v2", "alias": "product_search" } }
]}
```

如果切换前需要"双读验证"，就先 `add` 两个索引到别名，用 `GET product_search/_search` 对比结果，确认无误再 `remove` 旧的：
```bash
POST _aliases
{ "actions": [
    { "add": { "index": "product_v1", "alias": "product_search" } },
    { "add": { "index": "product_v2", "alias": "product_search" } }
]}
```

**🧠 记忆锚点**
下次"要改 ES 字段类型"，就想"**建新索引 → reindex 搬数据 → 追增量 → 原子切别名**"，代码里永远只写别名。

**⚠️ 踩坑提醒**
- reindex 只搬 `_source` 并重新索引，**不搬 settings 里的别名和 ILM 策略**，v2 要单独配。
- 切换窗口内如果有写入，必须双写或按 `update_time` 补增量，否则丢数据。
- 别用 `product_v1` 这种带版本的名字当代码里的索引名——事后补别名要改代码 + 线上灰度，成本远高于一开始就用别名。
- 金额字段优先 `scaled_float`（`scaling_factor: 100`，内部存整数），比 `double` 省空间且避免 `0.1+0.2` 类精度问题。

**难度标签**：⭐⭐⭐⭐ 高级
📎 来源：[Elastic 官方 reindex 文档](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reindex-indices)、[知乎：不停机优化 ES Reindex](https://zhuanlan.zhihu.com/p/677826392)

---


---

## 窍门 215：列表页 QPS 一上来 CPU 打满，排序还是乱的 → must 和 filter 用反了

**📍 场景还原**
商品列表 800 QPS，ES 节点 CPU 长期 90%。而且运营反馈"按销量排序时，排序不太对，同样销量的商品顺序忽上忽下"。查询 DSL 是这样的：

```json
{ "query": { "bool": { "must": [
    { "term":  { "status": 1 } },
    { "term":  { "is_deleted": 0 } },
    { "term":  { "shop_id": 12345 } },
    { "match": { "title": "保温杯" } }
]}},
  "sort": [{ "sales": "desc" }]
}
```

**🔍 问题定位**
`must` 里的四个条件**全部参与相关性打分**，但 `status=1`、`is_deleted=0`、`shop_id` 这三个"是/否"条件根本没有相关性可言，算分纯属浪费 CPU；而且它们的分数会混进 `_score`，一旦按 `_score` 排序就会出现"同销量不同顺序"的抖动。

同时 `must` 子句**不进 filter cache**，每次请求都要重新算一遍——这才是 CPU 打满的直接原因。

**💡 解决方案**
按"要不要算分"拆开：**全文检索进 must，过滤条件进 filter**。

```json
{ "query": { "bool": {
    "must":   [ { "match": { "title": "保温杯" } } ],        // 只有它影响相关性
    "filter": [                                               // 不评分 + 可缓存 + 可并发
      { "term":  { "status": 1 } },
      { "term":  { "is_deleted": 0 } },
      { "term":  { "shop_id": 12345 } }
    ]
}},
  "sort": [ { "sales": "desc" }, { "_id": "asc" } ]
}
```

```
         ┌──────────────────────────────┐
         │  bool query                  │
         │  ┌──────────┐  ┌───────────┐ │
         │  │  must    │  │  filter   │ │
         │  │ 算 _score │  │ 不算分     │ │
         │  │ 不缓存    │  │ 命中缓存   │ │
         │  └──────────┘  └───────────┘ │
         └──────────────────────────────┘
   想验证缓存有没有生效？explain=true 看 "_explain" 里的
   "cached": true  ← 第二次相同过滤条件就该出现
```

**🧠 记忆锚点**
下次写 bool 查询，先对每个条件问一句"**它会改变相关性吗？**"——不会就丢进 `filter`，这是 ES 最便宜的几十倍性能优化。

**⚠️ 踩坑提醒**
- `filter` 里不能做模糊相关性控制（`minimum_should_match`、`boost` 部分失效），别把 `match` 塞进去还指望算分。
- `filter` 命中缓存的前提是**同一个 filter 子句反复出现**（如 `status=1`），高基数条件（`user_id`）缓存命中率低，但依然省掉算分。
- 排序字段要开 `doc_values`（默认开），且用 `numeric`/`keyword`；对 text 排序会报 fielddata 错误。
- 分页排序一定要带唯一 tiebreaker（`_id` 或 `_shard_doc`），否则同值文档跨页重复。

**难度标签**：⭐⭐⭐ 提升
📎 来源：[Elastic 官方 Query DSL：query and filter context](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-filter-context)、[钝悟：Elasticsearch 性能优化](https://dunwu.github.io/db-tutorial/pages/2d95ce/)

---


---

## 窍门 216：报表 UV 98.7 万，MySQL 算出来 100 万 → 聚合是"近似值"

**📍 场景还原**
运营看板要"昨日访客数"，用 `cardinality` 聚合算 UV：

```json
{ "size": 0, "aggs": { "uv": { "cardinality": { "field": "user_id" } } } }
```
返回 987,432。数据组用 MySQL `count(distinct user_id)` 跑出来 1,002,315，直接在群里 @ 后端："你们数据是错的吧？" 差了 1.5 万。

**🔍 问题定位**
`cardinality` 底层是 **HyperLogLog++** 概率算法——用固定内存估算基数，**天生是近似值**。`precision_threshold` 默认 3000，基数超过这个阈值就按桶估算，误差约 0.5%-2%。这是设计取舍（精确去重需要把全量 ID 装进内存），不是 bug。

`terms` 聚合也有同类问题：协调节点只从每个分片取 `size × 1.5 + 10` 个桶（`shard_size`），长尾词会被截断，响应里的这两个字段就是"免责声明"：

```
"doc_count_error_upper_bound": 37,   ← 计数可能最多少 37
"sum_other_doc_count": 1283941       ← 被丢进"其他"的文档数
```
看到这两个值不为 0，就说明你的 Top N 不保证是全局 Top N。

**💡 解决方案**

| 需求 | 方案 | 精度 |
|---|---|---|
| 看板 UV 趋势（万级误差可接受） | `cardinality` + `precision_threshold: 40000` | 误差 <0.1%，内存约几十 KB |
| 财务/结算口径必须精确 | MySQL `count(distinct)` 或 ES `composite` 全量遍历 | 精确，但慢 |
| Top N 热词榜 | `terms` 加大 `shard_size`（如 `size*10`）| 减少截断，不保证绝对 |

```json
{ "size": 0, "aggs": { "uv": { "cardinality": {
    "field": "user_id",
    "precision_threshold": 40000        // 4 万以内基本精确，上限 40000
}}}}
```
```json
// 精确去重：composite 分页遍历所有 (user_id) 组合，Java 侧 Set 去重
{ "size": 0, "aggs": { "u": { "composite": {
    "size": 1000, "sources": [ { "uid": { "terms": { "field": "user_id" } } } ]
}}}}
```

**🧠 记忆锚点**
下次"ES 聚合数和数据库对不上"，就想"**cardinality 是估算、terms 会截断**"——报表口径要精确，就别拿 ES 聚合当账本。

**⚠️ 踩坑提醒**
- `cardinality` 对**高基数 + 低精度阈值**误差最大（比如按 `order_id` 去重上亿），`precision_threshold` 最大只能设 40000。
- 分布式聚合是"各分片算完再合并"，分片数越多误差累积越明显。
- `terms` 聚合默认按 `doc_count` 降序，但 `order` 用子聚合排序时，`doc_count_error_upper_bound` 会更大。
- 千万别把 ES 聚合结果当对账数据写进财务表——对不上时你没法解释"为什么少了 1.5 万"。

**难度标签**：⭐⭐⭐⭐ 高级
📎 来源：[Elastic 官方 cardinality 聚合文档](https://www.elastic.co/docs/reference/aggregations/search-aggregations-metrics-cardinality-aggregation)、[Elastic 官方 terms 聚合与 shard_size](https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-terms-aggregation)

---


---

## 窍门 217：后台改完价格，列表还是旧价 → ES 是"近实时"不是"实时"

**📍 场景还原**
运营在后台把商品价格从 99 改成 89，页面提示"保存成功"，刷新列表——还是 99。连续点了几次刷新才变。客服电话立刻进来："你们改价没生效啊？"

链路是：`保存 → 写 MySQL → 发消息 → 消费者更新 ES → 返回成功`。写 MySQL 和发消息都成功了，用户看到的却是旧值。

**🔍 问题定位**
ES 的写入不是"写完即可搜"，中间隔着一层 refresh：

```
写入请求 → translog(落盘, 可恢复) + in-memory buffer
                              │
                              ▼  refresh（默认 1s，或 buffer 满）
                        新 segment 生成 → 对搜索可见
                              │
                              ▼  flush（默认 30min / translog 512MB）
                         fsync 到磁盘，清空 translog

所以：写入成功 ≠ 可被搜索到，中间有 0~1s 的"看不见"窗口
```
另外还有两个叠加因素：
1. **副本是异步复制的**，主分片写完就返回，副本可能还没跟上
2. 更新是"标记删除 + 新增文档"，旧文档要等段合并才真正消失，`_source` 里可能短暂出现两个版本

**💡 解决方案**
按"能不能接受延迟"分场景处理，别一律 `refresh=true`：

```java
// 方案 A：用户可感知的关键写操作（改价、上下架）——等刷新完成
IndexRequest req = new IndexRequest("product_v2").id(id)
    .source(json, XContentType.JSON)
    .setRefreshPolicy(WriteRequest.RefreshPolicy.WAIT_UNTIL);  // 等下一次 refresh 完成再返回
client.index(req, RequestOptions.DEFAULT);
// 代价：这次请求会多等 ~1s（或 refresh_interval），QPS 高的接口慎用

// 方案 B：列表页容忍秒级延迟——不等待，前端做"保存后本地先更新"
req.setRefreshPolicy(WriteRequest.RefreshPolicy.NONE);
// 返回后前端用返回值直接改当前行，下次刷新自然一致

// 方案 C：强一致读——详情页/下单校验直接读 MySQL，ES 只做列表和搜索
```

| 刷新策略 | 返回时机 | 写入吞吐 | 用在 |
|---|---|---|---|
| `NONE`（默认） | 写 translog 即返回 | 最高 | 日志、埋点、可容忍延迟 |
| `WAIT_UNTIL` | 等到下次 refresh 可见 | 低（批量时灾难） | 用户能立刻感知的单条写 |
| `true` | 立即强制 refresh | 最低 | 调试、单测 |

**🧠 记忆锚点**
下次"数据写进去了但搜不到"，就想"**写入 → translog → refresh(1s) → 可搜索**"——要立刻可见就 `WAIT_UNTIL`，但别在批量场景用它。

**⚠️ 踩坑提醒**
- 批量导入时用 `refresh=WAIT_UNTIL` 是性能自杀：每批都强制刷段，段数暴涨，导入速度掉一个数量级。
- `refresh=true` 只保证"可见"，不保证"持久化到磁盘"（那要靠 translog fsync，`index.translog.durability=request`）。
- 分布式下"写 ES 成功 + 写 MySQL 失败"会造成数据不一致，**以 MySQL 为准、ES 只做副本**，用 binlog/Canal 或本地消息表补偿，别把 ES 当主存储。
- 别用 ES 存"必须立刻读到"的业务状态（库存扣减、订单状态机），那是数据库的活。

**难度标签**：⭐⭐⭐ 提升
📎 来源：[掘金《Elasticsearch 使用避坑记》：更新实时性问题](https://juejin.cn/post/7368484446143512613)、[Elastic 官方 refresh 文档](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-refresh)

---

### 📊 本期检索路径速查

| 症状 | 第一反应 | 对应窍门 |
|---|---|---|
| `Result window is too large` | 深分页，改 search_after | 208 |
| 有数据但查不到 | text/keyword + term/match 错配 | 209 |
| 筛选结果"串味" | 对象数组被拍平成多值 | 210 |
| `Limit of total fields` | 动态映射字段爆炸 | 211 |
| `FORBIDDEN/12 read-only` | 磁盘 95% flood_stage | 212 |
| 全量导入慢到离谱 | bulk + 关刷新 + 关副本 | 213 |
| `cannot be changed from type` | 别名 + reindex 换血 | 214 |
| CPU 高、排序抖动 | filter 当 must 用 | 215 |
| 聚合数与 DB 对不上 | cardinality 是估算 | 216 |
| 写完搜不到 | refresh 1s 窗口 | 217 |

---

### 💡 学习建议

1. **先建立"ES 是搜索引擎不是数据库"的底层认知**。本期 10 条里有一半的坑（208 深分页、210 拍平、216 近似聚合、217 近实时）都源于"把它当 MySQL 用"。记住四个"不是"：不是实时、不是精确、不是事务、不是主存储。

2. **动手做一个最小实验**（本地 Docker 起一个 8.x 单节点即可）：
   - 建一个 `product` 索引，写入 3 条带 `skus` 数组的文档，先用 object 查"红+XL"，观察假阳性，再改 nested 复现正确结果——这个实验做完，210 一辈子不会忘。
   - `GET product/_analyze` 分别用 `standard`、`ik_max_word`、`ik_smart` 切"iPhone15手机壳"，亲眼看到分词差异，209 就通了。

3. **下一步方向：查询性能与向量检索**。
   - 查询侧：`profile: true` 看每个子查询的耗时占比 → 找出慢在 `term` 还是 `script`；`_cat/indices?v&h=index,docs.count,store.size,pri,rep` 找异常索引。
   - 向量侧：ES 8.x 的 `dense_vector` + kNN 检索，配合 `hybrid`（BM25 + kNN 融合）做语义搜索——这条线正好接上你在做的 AI 问答产品，兽医知识库的召回层可以用"关键词 + 向量"双路召回再 rerank。
   - 埋点侧：`index.stats` 里的 `segments.count` 长期偏高说明段没合并好；`search` 线程池的 `rejected` 计数持续增长说明该加副本或加节点了。

4. **面试角度**：ES 现在几乎必问，高频三连是"倒排索引原理 → 深分页方案 → 数据同步与一致性"。本期 208、214、217 三条直接把这三个问题的"实战版答案"给了，背结论没用，把上面那两个实验做过，讲的时候才有细节。

---

*📚 本期参考来源：掘金《Elasticsearch 使用避坑记》、Elastic 官方文档与博客（分页/reindex/nested/动态映射/cardinality/refresh/写入调优）、Stack Overflow（unassigned shards、10k 限制）、阿里云开发者社区《Elasticsearch 性能优化实战指南》、搜索客社区（too_many_clauses）、easy-es 避坑指南。*


---

## 窍门 218：kNN 召回忽高忽低，问题不在 embedding 而在 `num_candidates`

**📍 场景还原**
一个兽医知识库做语义检索：320 万条 chunk，1024 维向量，5 个主分片。前端反馈"同一个问题，有时候能搜到标准答案，有时候搜出来一堆不相关的"。开发第一反应是"embedding 模型不行"，准备换模型重跑 320 万条数据。

**🔍 问题定位**
先别换模型，先量召回。用 `flat` 索引（暴力精确检索）在同一批 50 个问题上算出 ground truth，再和线上 ANN 结果比对：

```
测试集 50 题，top10 重合率（Recall@10）
────────────────────────────────
线上 ANN（k=5, num_candidates 默认）  0.68
暴力 flat（精确）                    1.00  ← 基准
```

查到查询语句：

```json
{ "knn": { "field": "chunk_vec", "query_vector": [...], "k": 5 } }
```

`k=5`，`num_candidates` 没写，走默认值 `1.5 * k ≈ 7`。也就是说：**每个分片只从 HNSW 图里探 7 个候选**，5 个分片总共 35 个候选，再从中选全局 top5。

问题在于数据分布不均：某个分片里堆了大量同科室文档，真正的答案经常在该分片的第 30~80 名附近，压根没进候选池。协调节点拿到的是 5 个分片各自的"矮子里拔将军"，自然时好时坏。

```
k=5, num_candidates=7, 5 分片
┌───────────┐ ┌───────────┐ ┌───────────┐
│ shard0    │ │ shard1    │ │ shard2    │
│ 64w 向量  │ │ 64w 向量  │ │ 64w 向量  │
│    ↓HNSW  │ │    ↓HNSW  │ │    ↓HNSW  │
│ 候选池 7  │ │ 候选池 7  │ │ 候选池 7  │
│  ↓ top5   │ │  ↓ top5   │ │  ↓ top5   │
└─────┬─────┘ └─────┬─────┘ └─────┬─────┘
      └─────────────┼─────────────┘
           协调节点合并 25 条 → 全局 top5
           ⚠ 真答案若在各分片第 8 名之外，永远进不来
```

**💡 解决方案**
`num_candidates` 是**每分片**的候选池大小，不是全局。经验起点：

```json
{
  "knn": {
    "field": "chunk_vec",
    "query_vector": [ ... ],
    "k": 10,
    "num_candidates": 200,      // max(100, k*10~20)
    "filter": { "term": { "tenant_id": "t_1001" } }
  },
  "size": 10,
  "_source": ["chunk_id", "content", "doc_id"]
}
```

| 参数 | 含义 | 建议 | 代价 |
|---|---|---|---|
| `k` | 最终返回条数（各分片取 k 条后全局合并） | 按业务，10~50 | 影响很小 |
| `num_candidates` | **每分片**探多少个候选 | `max(100, k*10)` 起步 | 线性增加 CPU |
| 上限 | 10000 | 别顶到上限 | 单查询几百 ms |

改完复测：Recall@10 从 0.68 → 0.94，P99 从 45ms → 78ms。这个延迟换召回完全值得。

```
候选池 vs 召回（实测同一数据集）
num_candidates    Recall@10    P99
      7             0.68       45ms
     50             0.86       58ms
    200             0.94       78ms
    500             0.97      140ms   ← 边际收益递减
```

**🧠 记忆锚点**
下次"明明库里有答案却搜不到"，先看 `num_candidates` 是不是还停在默认的 `1.5*k`——它是每分片的探路预算，不是全局数量。

**⚠️ 踩坑提醒**
- `k` 必须 ≤ `num_candidates`，否则直接报错。
- 用 `knn` **query**（写在 `query` 里）做聚合时，聚合是在 `k × 分片数` 的文档上算的，不是全局 top k；顶层 `knn` 段落才是全局 top k 上聚合。
- 分片数越多，同样的 `num_candidates` 反而总候选越多、但单分片噪声也越多；分片不是越多越好。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 219：多租户检索串数据——`filter` 写在 `knn` 外面就是后过滤

**📍 场景还原**
SaaS 版知识库，三个租户共用一套索引。某天客服截图：A 公司员工搜到了 B 公司的产品文档。代码是这样的：

```java
// 危险写法：先 kNN 取 50 条，再在 Java 里过滤租户
SearchResponse resp = client.search(s -> s
    .index("kb_chunks")
    .knn(k -> k.field("vec").queryVector(qv).k(50).numCandidates(50))
    .size(50), Chunk.class);

List<Chunk> mine = resp.hits().hits().stream()
    .map(Hit::source)
    .filter(c -> "t_1001".equals(c.getTenantId()))   // ← 越权在这里才被拦
    .limit(5).toList();
```

**🔍 问题定位**
两个症状叠在一起：
1. 一旦某次检索的 top50 里 B 公司文档占多数，`mine` 就只剩 1~2 条，前端表现为"这个租户搜不出东西"；
2. 更严重的是，越权文档已经**离开了 ES、进了应用内存**，任何一处忘写 filter（比如另一个导出接口）就是数据泄露。

根因：ES 的 kNN 过滤分两种，位置决定语义。

```
✗ 后过滤 post-filter
   HNSW 全局 top50 ──► 再按 tenant 过滤 ──► 可能只剩 2 条
   ┌──────────────────────────────┐
   │ 候选池里混着别家租户的向量    │  ← 名额被白占
   └──────────────────────────────┘

✓ 前过滤 pre-filter（filter 写进 knn 内部）
   tenant 子集 ──► 在子集上走 HNSW ──► 凑满 k 条
   ┌──────────────────────────────┐
   │ 候选池 100% 是本租户          │
   └──────────────────────────────┘
```

**💡 解决方案**
把权限条件塞进 `knn.filter`（顶层 knn 段）或 `knn` query 内部的 `filter`：

```json
{
  "knn": {
    "field": "vec",
    "query_vector": [ ... ],
    "k": 5,
    "num_candidates": 100,
    "filter": {
      "bool": {
        "filter": [
          { "term":  { "tenant_id": "t_1001" } },
          { "terms": { "dept_id": ["d1", "d2"] } },
          { "term":  { "status": "PUBLISHED" } }
        ]
      }
    }
  }
}
```

三种写法对比（同一个索引、同一批数据实测命中数，`k=num_candidates=size=100`）：

| 写法 | 语义 | 命中数 | 能否越权 |
|---|---|---|---|
| `knn.filter` | 前过滤，保证 k 条 | 100 | 否 |
| `bool.must{knn} + bool.filter` | 后过滤 | 24 | 否，但条数不够 |
| knn 取回 + Java 里 filter | 应用层过滤 | 不确定 | **会** |

**🧠 记忆锚点**
下次写"检索结果再按权限筛一下"，就想到：**权限必须先于向量相似度发生**，`filter` 进 `knn`，不是进 Java stream。

**⚠️ 踩坑提醒**
- 过滤字段必须是 `keyword`，映射成 `text` 会走分词，`term` 查不到。
- 选择性极低的过滤（比如只放行 0.01% 文档）会让 HNSW 图遍历成本上升、查询变慢；新版 ES 有 `index.dense_vector.post_filter_selectivity_threshold` 做自适应，老版本只能靠"按租户分索引"解决。
- 分索引（每租户一个 index）+ 别名路由，是小租户多、隔离要求高时更彻底的方案。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 220：`dot_product` 要求单位向量，bulk 静默失败 50 万条只进了 0 条

**📍 场景还原**
团队用 bge-m3 产出 1024 维向量，为了"分数更好解释"，mapping 选了 `dot_product`。批量导入 50 万条，脚本跑了 20 分钟，日志只有一行 `bulk completed`。上线后搜什么都是空。

**🔍 问题定位**
把 bulk 响应打出来才看到：

```json
{
  "took": 41230,
  "errors": true,
  "items": [
    { "index": { "status": 400,
      "_id": "c_0001",
      "error": {
        "type": "illegal_argument_exception",
        "reason": "The [dot_product] similarity can only be used with unit-length vectors."
      }}}
  ]
}
```

`errors: true` 被脚本忽略了——Bulk API 是**逐条返回状态**，HTTP 200 不代表写入成功。根因：`dot_product` 要求向量模长为 1，bge-m3 原始输出没归一化。

**💡 解决方案**
两条路，选一条：

```python
# 路线 A：入库前归一化（推荐，保留 dot_product 的纯点积语义）
import numpy as np
def normalize(v: list[float]) -> list[float]:
    a = np.asarray(v, dtype=np.float32)
    n = np.linalg.norm(a)
    return (a / n).tolist() if n > 0 else a.tolist()
```

```json
// 路线 B：改 cosine（ES 内部自动归一化，不用改数据管道）
"vec": { "type": "dense_vector", "dims": 1024, "index": true, "similarity": "cosine" }
```

同时把 bulk 的错误检查补上（这是比选型更重要的一条）：

```python
resp = es.bulk(operations=ops)
if resp["errors"]:
    bad = [i for i in resp["items"] if i["index"]["status"] >= 300]
    raise RuntimeError(f"{len(bad)} 条写入失败，首条: {bad[0]}")
```

四种 similarity 的分数语义：

```
similarity        _score 公式                 范围        备注
─────────────────────────────────────────────────────────────────
cosine            (1 + cos(q,v)) / 2          [0, 1]      不是余弦原值！
dot_product       dot(q,v)                    [-1, 1]     必须单位向量
l2_norm           1 / (1 + ||q-v||²)          (0, 1]      距离越小分越高
max_inner_product 分段的线性变换              可 > 1      不要求归一化
```

**🧠 记忆锚点**
下次 bulk 导入"跑完了但搜不到"，先看响应里的 `errors` 字段——**HTTP 200 不等于写入成功**，ES 的批量接口永远是部分成功。

**⚠️ 踩坑提醒**
- `similarity` 建索引后**不能改**，改只能 reindex。
- 前端展示"相似度 87%"时，`cosine` 的 `_score` 已经是 `(1+cos)/2`，别再做一次 `*100` 的解释错误。
- embedding 模型换了归一化策略（比如某些模型默认 L2 norm、某些不 norm），必须在入库管道里固定下来，别依赖模型默认行为。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 221：换 embedding 模型 = 换 dims，mapping 改不了只能重建

**📍 场景还原**
原来用 `text-embedding-v2`（1536 维），效果一般。换成 bge-m3（1024 维）后，直接往老索引 `kb_chunks` 写新文档：

```
failed to parse field [vec] of type [dense_vector] in document with id 'c_88213'.
Preview of field's value: '{...}'
The number of dimensions must be 1536, but was 1024.
```

**🔍 问题定位**
`dims` 是 mapping 的一部分，ES 不允许修改已存在字段的 `dims`/`similarity`。想让新旧模型共存，只有"新索引 + 迁移 + 别名切换"一条路。

**💡 解决方案**

```
① 建新索引（新 dims、新 similarity）
   kb_chunks_v2  (dims=1024, cosine, int8_hnsw)
        │
② 回填历史数据
   _reindex（源里还有向量）  或  重新调 embedding（源里没有向量）
        │
③ 别名原子切换（一条请求，无窗口期）
   POST _aliases
   { "actions": [
       { "remove": { "index": "kb_chunks_v1", "alias": "kb_chunks" } },
       { "add":    { "index": "kb_chunks_v2", "alias": "kb_chunks" } } ] }
        │
④ 观察 24h，旧索引保留 7 天再删（回滚成本 = 一条 _aliases）
```

```bash
# 有向量、且 _source 里还保留着向量时
POST _reindex?wait_for_completion=false
{ "source": { "index": "kb_chunks_v1" }, "dest": { "index": "kb_chunks_v2" } }
```

**🧠 记忆锚点**
下次"换个更好的 embedding 模型"，就想到：**换模型 = 换维度 = 换索引 = 别名切换**，不存在原地升级。

**⚠️ 踩坑提醒**
- `dims` 上限：8.11 起 4096，更早版本 2048；3072 维的模型在老集群上直接建不出来。
- **9.2+ 默认 `index.mapping.exclude_source_vectors=true`**：向量不再存 `_source`，这时 `_reindex` 复制不到向量，必须回到原始文本重新 embedding。迁移前先用 `_source` 查一条确认。
- 别名只能有一个写索引；双写期间用 `is_write_index` 明确指定，别让写入打到两个索引上。
- 回填别和线上查询抢资源：`slices=auto` + 限速，或直接在低峰跑。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 222：为了提召回把 `m` 调到 64，索引慢 4 倍内存翻倍

**📍 场景还原**
召回率上不去，看到某篇博客说"HNSW 的 `m` 越大召回越高"，直接把 `m` 从默认 16 调到 64、`ef_construction` 调到 400。结果：索引 80 万文档从 35 分钟变成 2 小时 40 分，数据节点堆外内存吃满，查询开始频繁 GC 抖动。

**🔍 问题定位**
先算内存。ES 官方经验公式（float32、默认 HNSW）：

```
内存 ≈ num_vectors × 4 × (dims + 12) 字节
     = 800,000 × 4 × (1024 + 12)
     ≈ 3.3 GB          ← 这是 m=16 的图 + 向量
```

`m` 决定每个节点连多少条边，边是额外存储：`m=64` 时图结构部分约为 `m=16` 的 4 倍。800 万文档场景下，这笔账就是几十 GB。

**💡 解决方案**
把"提召回"的手段按**代价**排序，优先用零重建成本的：

```
                 改动成本        生效时机        对召回影响
──────────────────────────────────────────────────────────
num_candidates   改查询参数      立即            大 ↑↑
k / size         改查询参数      立即            中 ↑
混合检索 RRF     改查询语句      立即            大 ↑↑（关键词类查询）
rerank 模型      加一个阶段      立即            大 ↑↑
ef_construction  重建索引        重建后          中 ↑
m                重建索引+内存   重建后          中 ↑（但成本最高）
```

参数的真实含义：

| 参数 | 作用阶段 | 默认 | 调大的代价 |
|---|---|---|---|
| `m` | 建图（每个节点连边数） | 16 | 内存线性涨、构建时间涨 |
| `ef_construction` | 建图（候选队列长度） | 100 | 只影响构建时间和索引体积 |
| `num_candidates` | 查询（每分片探路数） | `1.5*k` | 只影响单次查询延迟 |

正确顺序：先 `num_candidates` 100→200 看召回曲线，仍不够再上 rerank，最后才考虑重建索引调 `m`。

**🧠 记忆锚点**
下次想"调个参数提召回"，先问一句：**这个参数是建图期的还是查询期的**——建图期的每一个数字都要付重建 + 内存的账。

**⚠️ 踩坑提醒**
- `m` 更新时只能**保持不变或增大**，想调小只能新建索引。
- 改 `index_options.type`（如 `hnsw` → `int8_hnsw`）不会重建历史向量，老段仍用旧类型；要全量生效必须 reindex 或 force merge。
- `ef_construction` 调大对查询延迟**没有**帮助，它只影响图的质量。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 223：灌了两个月数据，查询慢 8 倍——段太多，每段一张 HNSW 图

**📍 场景还原**
每天增量 30 万文档，持续写入。上线首周 P99 是 90ms，两个月后变成 780ms，CPU 没满、堆内存正常、慢日志里也没有慢查询，就是"整体变慢"。

**🔍 问题定位**

```bash
GET _cat/segments/kb_chunks?v&h=index,shard,segment,docs.count,size
# 输出 60+ 行，单个分片下有 14 个段
```

Lucene 的段是不可变的，**每个段各自维护一张 HNSW 图**，kNN 查询必须把每个段的图都走一遍再归并。段从 3 个涨到 14 个，等于一次查询做了 14 次图搜索。

```
段数 vs 查询耗时（同一分片，向量总量相同）
┌──────────────────────────────────────────────┐
│ 1 段   ███                        ~70ms      │
│ 3 段   ████████                   ~130ms     │
│ 8 段   █████████████████          ~380ms     │
│ 14 段  ████████████████████████   ~780ms     │
└──────────────────────────────────────────────┘
每多一个段 = 多一张 HNSW 图 = 多一次图遍历
```

**💡 解决方案**
分两种索引对待：

```bash
# ① 只读索引（历史归档、冷数据）：强制合并成 1 段
POST kb_chunks_202609/_forcemerge?max_num_segments=1

# ② 活跃写入索引：不要 force merge，改成"批量导入时少造段"
PUT kb_chunks_202611/_settings
{ "index": { "refresh_interval": "-1" } }     # 导入期间关刷新
# 导入完成后再打开
PUT kb_chunks_202611/_settings
{ "index": { "refresh_interval": "1s" } }
```

配套：把 `indices.memory.index_buffer_size` 保持默认 10% 堆，批量导入时提高 `index.translog.flush_threshold_size`，让一次 flush 落更大的段。

**🧠 记忆锚点**
下次"数据量涨了、查询整体变慢但没慢查询"，先数段：**段数就是 HNSW 图的个数**。

**⚠️ 踩坑提醒**
- 绝不要对还在写入的索引反复 force merge：会生成 >5GB 的大段，之后无法再参与常规合并，软删除（墓碑）越积越多，磁盘和查询双输。
- force merge 期间 IO 会打满，安排在低峰，且一次只做一个索引。
- 用 ILM 做冷热分层：热索引短 refresh、冷索引合并成 1 段后再转只读。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 224：4000 万向量装不进内存——量化 + oversample 救回来

**📍 场景还原**
商品向量库：4000 万条 × 1024 维 float32。三台数据节点，每台 64GB 内存。上线后查询毛刺严重，`iostat` 显示大量随机读——向量根本没进文件系统缓存。

**🔍 问题定位**
按公式估：

```
4000 万 × 4 字节 × (1024 + 12) ≈ 165 GB
可用内存：3 × 64GB = 192GB，但要和堆、其他索引、操作系统抢
→ 实际能留给向量的大约 100GB，缺口 65GB，每次查询都在读盘
```

**💡 解决方案**
量化，用精度换内存：

```json
"vec": {
  "type": "dense_vector",
  "dims": 1024,
  "index": true,
  "similarity": "cosine",
  "index_options": { "type": "int8_hnsw", "m": 16, "ef_construction": 100 }
}
```

查询时用 oversample + rescore 把精度补回来（先粗排再精排）：

```json
{
  "knn": {
    "field": "vec",
    "query_vector": [ ... ],
    "k": 10,
    "num_candidates": 200,
    "rescore_vector": { "oversample": 2.0 }
  }
}
```

```
量化方案      每维占用   内存(4000万×1024)   相对原始   精度损失
──────────────────────────────────────────────────────────────
float32       4 B        ~165 GB            1×         基准
int8_hnsw     1 B        ~41 GB             1/4        小（可 rescore）
int4_hnsw     0.5 B      ~21 GB             1/8        中
bbq_hnsw      1 bit      ~5 GB              1/32       较大（必须 rescore）

磁盘代价：int8 +25%，int4 +12.5%，bbq +3.1%（原始 float 仍保留用于重排）
```

**🧠 记忆锚点**
下次"向量库内存不够"，就想到：**先量化 4 倍，再 oversample 2 倍把精度买回来**，比加机器便宜一个数量级。

**⚠️ 踩坑提醒**
- 量化后必须用同一套评估集量 `Recall@10`，别凭感觉；`oversample` 1.5~3 是常用区间，再大收益递减。
- `int4` 要求维度是偶数。
- 低维向量（<384）用 BBQ 精度损失明显，官方在 9.1+ 也是"≥384 维才默认 BBQ"。
- 量化索引磁盘占用**上升**，容量规划要一起算。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 225：混合检索 `0.7*BM25 + 0.3*向量`，向量那一路等于没生效

**📍 场景还原**
RAG 检索想"关键词 + 语义"双保险，代码里这么融合：

```java
double hybrid = 0.7 * bm25Score + 0.3 * knnScore;   // ← 拍脑袋加权
```

上线后发现：只要查询词能在标题里精确命中，结果就完全由 BM25 决定；用户换个说法（同义改写）时，排序又乱成一团。

**🔍 问题定位**
把两路分数打出来看分布：

```
BM25 分数：  8.2 ~ 31.5     无上界，随文档长度/词频浮动
cosine 分：  0.72 ~ 0.89    稳定在窄区间

0.7 × 31.5 = 22.05
0.3 × 0.89 = 0.267
→ 向量项的贡献只有 BM25 的 1.2%，等于没参与排序
```

根因：**两个分数量纲不同，不能直接线性相加**。BM25 是"无上界的相关度打分"，cosine 是"有界相似度"，加权前必须归一化，而归一化又会被离群值带偏。

**💡 解决方案**
用 RRF（Reciprocal Rank Fusion，倒数排名融合），只吃排名不吃分数，天然免疫量纲问题：

```
RRF(d) = Σ_i  weight_i × 1 / (rank_i(d) + rank_constant)

rank_constant = 60（默认）
rank 1   → 1/61  = 0.01639
rank 10  → 1/70  = 0.01429
rank 100 → 1/160 = 0.00625
→ 头部差异被压缩，避免某一路的 top1 直接统治结果
```

新版本用内置 retriever：

```json
{
  "retriever": {
    "rrf": {
      "retrievers": [
        { "standard": { "query": { "multi_match": {
            "query": "犬瘟热 早期症状", "fields": ["title^2", "content"] } } } },
        { "knn": { "field": "vec", "query_vector": [ ... ], "k": 50, "num_candidates": 200 } }
      ],
      "rank_window_size": 50,
      "rank_constant": 60
    }
  },
  "size": 10
}
```

老版本用 `_msearch` 拿两路各 50 条，在应用层做同样的公式：

```java
Map<String, Double> fused = new HashMap<>();
for (int i = 0; i < bm25Hits.size(); i++)
    fused.merge(bm25Hits.get(i).id(), 1.0 / (i + 1 + 60), Double::sum);
for (int i = 0; i < knnHits.size(); i++)
    fused.merge(knnHits.get(i).id(), 1.0 / (i + 1 + 60), Double::sum);
```

```
✗ 直接加权               ✓ RRF
BM25 ──┐                 BM25 top50 ──► 排名 ──┐
       ├─ 相加 ──► 排序                  ├─ 1/(rank+60) 求和 ──► 排序
KNN  ──┘   (量纲不同)     KNN  top50 ──► 排名 ──┘   (只用排名)
```

**🧠 记忆锚点**
下次要"把两路检索结果合起来"，就想到：**不同来源的分数不能相加，只能融合排名**——RRF 是零调参的默认答案。

**⚠️ 踩坑提醒**
- `rank_window_size` 默认等于 `size`（通常 10），太小会导致融合池只有 10 条，两路的好结果根本进不来；建议 50~100。
- RRF 丢掉分数只保留排名，如果业务需要"强关键词必须排第一"，用 `weight`（如 BM25 weight=2.0）而不是回去改公式。
- 同分时要加稳定 tie-breaker（如 `_id`），否则分页会重复/漏条。
- 两路的 query analyzer 要一致，中文场景尤其注意分词器（`ik_max_word` 建索引、`ik_smart` 查询）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 226：换了 embedding 模型，新旧向量混在一个索引里"精神分裂"

**📍 场景还原**
模型从 v1 升到 v2（同维度、同 similarity，看起来"无缝"）。为了不停机，新文档直接用 v2 向量写入老索引。灰度一周后 A/B 结果：新模型组的效果**比旧模型还差**。

**🔍 问题定位**
抽样算相似度：

```
同版本向量之间：  cos ≈ 0.78 ~ 0.86    （正常）
跨版本向量之间：  cos ≈ 0.31 ~ 0.44    （接近随机）

→ 两个模型的向量空间根本不对齐，跨版本 cosine 没有意义
```

更隐蔽的是：**维度相同、写入不报错**，所以监控、日志、错误率全都正常，只有效果悄悄变差。

**💡 解决方案**
三阶段迁移，永远保留回滚能力：

```
阶段 1：双字段双写（读仍走 v1）
┌─────────────────────────────────────────┐
│ doc: { vec_v1: [...], vec_v2: [...],    │
│        embed_model: "bge-m3@v2" }       │
│ 查询: knn(field=vec_v1)                  │
└─────────────────────────────────────────┘
              ↓ 后台回填历史文档的 vec_v2
阶段 2：影子读（双路各查一遍，只记指标不对外）
              ↓ Recall@10 / NDCG 达标
阶段 3：切读 vec_v2 + 查询时带版本过滤
         { "filter": { "term": { "embed_model": "bge-m3@v2" } } }
```

关键一条：**每条文档都存 `embed_model` 字段**，查询时按版本过滤，物理上杜绝混检。

**🧠 记忆锚点**
下次升级 embedding 模型，就想到：**向量是模型私有的坐标系，换模型等于换坐标系，不同坐标系的点不能放在一张图上比距离**。

**⚠️ 踩坑提醒**
- 维度相同是最危险的情况——不报错、不告警，只能靠效果评估发现。
- 查询向量必须和索引向量同模型、同版本、同归一化方式，三者任一不同都会静默劣化。
- 别在旧索引上原地 `update` 向量做迁移：会触发大量段合并，查询雪崩（官方明确建议"重索引到新索引"而不是就地更新）。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 227：RAG 答非所问，不是模型笨，是 chunk 和 top-k 配错了

**📍 场景还原**
兽医问答产品：文档按 200 字切块，检索 top3 直接拼进 prompt。用户问"猫慢性肾衰的早期饮食管理"，模型答了一半就没了，或者答成了"急性肾衰"。人工看检索结果：命中的 chunk 是"…建议限制磷摄入…"这种半句话，主语在前一个 chunk 里。

**🔍 问题定位**
三个问题叠加：
1. chunk 太小（200 字），语义单元被切断，单个 chunk 信息不完整；
2. top-k 只有 3，覆盖不到"早期 + 饮食 + 猫"三个条件；
3. 检索结果直接喂 LLM，没有重排，噪声占比高。

**💡 解决方案**
两阶段检索 + 父子块（small-to-big）：

```
① 用小块检索（精准定位）
   chunk 300~500 tokens，overlap 10~15%
        │  knn top 30 + BM25 top 30  →  RRF 融合
        ▼
② 重排（cross-encoder / bge-reranker）
   30 条 → 精排 → 留 5~8 条
        ▼
③ 回溯父块（上下文补全）
   chunk.parent_id → 取父块 1500~2000 字
        ▼
④ 组装 prompt：父块原文 + 来源标注
```

```json
// 检索阶段：只要必要字段，别把 1024 维向量拉回应用
{
  "knn": { "field": "vec", "query_vector": [ ... ], "k": 30, "num_candidates": 200 },
  "size": 30,
  "_source": ["chunk_id", "parent_id", "content", "title", "dept"]
}
```

```
✗ 单阶段                     ✓ 两阶段
top3 chunk ──► LLM           top30 ──► rerank ──► top5 父块 ──► LLM
  ↑ 召回不足                    ↑ 召回够        ↑ 精度够     ↑ 上下文完整
  ↑ 半句话                      ↑ 有噪声        ↑ 已去噪
```

**🧠 记忆锚点**
下次 RAG"答非所问"，就想到：**检索要宽（top30）、重排要准（rerank）、喂给模型要全（父块）**，三步缺一步都会表现为"模型不行"。

**⚠️ 踩坑提醒**
- top-k 从 3 加到 30 会带入噪声，**必须配 rerank**，否则长上下文里"迷失在中间"更严重。
- 父块太大（>4000 字）会挤占上下文窗口，建议父块 1500~2000 字、子块 300~500 tokens。
- 向量字段别出现在响应里：新版本默认已从 `_source` 排除，老版本用 `"_source": { "excludes": ["vec"] }`，否则 30 条 × 1024 维能让响应体膨胀几十 MB。
- 评估要有测试集（50~100 问），指标看 Hit Rate / MRR，别用"感觉好像好了"来判断。

**难度标签**：⭐⭐⭐⭐ 高级

---

### 💡 学习建议

向量检索这块，**会写 DSL 只是入门，会量指标才是掌握**。今天 10 条里有 6 条本质是"没量"造成的：没量召回就调 `num_candidates`、没量分数分布就加权融合、没量相似度就换模型。建议下一步按这个顺序推进：

1. **先搭评估闭环**（最优先）：50 条"问题 → 标准答案 chunk_id"的测试集，脚本算 `Recall@k` / `MRR`。没有这个，后面所有调参都是玄学。
2. **再吃透过滤语义**：`knn.filter`（前过滤）vs `bool.must{knn}+filter`（后过滤）vs 应用层过滤，三种写法的命中数差异亲手跑一遍，这是多租户产品的地基。
3. **然后补 HNSW 的成本模型**：`m` / `ef_construction` / `num_candidates` 分别在哪一阶段生效、代价是什么。记住"建图期参数要付重建账，查询期参数只付延迟账"。
4. **接着做混合检索**：RRF 先跑通，再对比"归一化加权"，用同一测试集看 NDCG 差异，理解为什么 RRF 是默认答案。
5. **最后碰量化与规模化**：int8 / BBQ + `rescore_vector`，在千万级数据上量内存和 Recall 的取舍。

下一期板块：**RAG 工程化与检索质量评估（可观测 / 评测 / 成本）**——把今天"靠人肉判断效果"的部分，换成可回归的指标和流水线。

---

### 📚 本期参考来源

- 掘金《Elasticsearch：如何为 kNN 搜索选择最佳 k 和 num_candidates》https://juejin.cn/post/7372393680597237786
- 掘金《Elasticsearch：调整近似 kNN 搜索》（段合并 / 量化 / `_source` 排除 / 内存公式）https://juejin.cn/post/7345821797332811817
- Elastic 官方 `dense_vector` 映射文档（similarity / dims / 量化 / index_options）https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector
- Elastic 官方 `knn` query 文档（pre-filter / post-filter、`num_candidates` 上限）https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-knn-query
- Stack Overflow《How does Elasticsearch do attribute filtering during knn retrieval?》https://stackoverflow.com/questions/78248867/how-does-elasticsearch-do-attribute-filtering-during-knn-vector-based-retrieva
- Elastic 官方 RRF retriever 文档（`rank_constant` 默认 60、`rank_window_size`）https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever
- Elastic Search Labs《How to choose the best k and num_candidates for kNN search》https://www.elastic.co/search-labs/blog/elasticsearch-knn-and-num-candidates-strategies
- Doug Turnbull《Elasticsearch Hybrid Search Recipes - Benchmarked》（RRF vs 加权，NDCG 对比）https://softwaredoug.com/blog/2025/03/13/elasticsearch-hybrid-search-strategies
- 阿里云 ES 文档《向量引擎最佳实践》（bbq/int4 内存公式、段合并、预热）https://help.aliyun.com/zh/es/use-cases/vector-engine-best-practices


---
