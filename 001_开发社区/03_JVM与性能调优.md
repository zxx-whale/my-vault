# JVM与性能调优

> JVM 内存模型、GC、线上诊断（Arthas/JFR/堆转储）
> 共 20 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 1：JVM 内存区域速览——堆、栈、方法区到底存什么]]
- [[#窍门 2：-Xms 和 -Xmx 为什么必须设一样大]]
- [[#窍门 3：jmap -heap 一分钟看懂内存分布]]
- [[#窍门 4：jmap -histo 快速定位内存大户]]
- [[#窍门 5：HeapDump + MAT 分析 OOM 根因]]
- [[#窍门 6：OOM 五种类型速查表]]
- [[#窍门 7：GC 日志分析——从日志看出 GC 健康度]]
- [[#窍门 8：G1 垃圾回收器——大堆内存的默认选择]]
- [[#窍门 9：jstack 线程快照——排查死锁和 CPU 飙高]]
- [[#窍门 10：Spring Boot 生产环境 JVM 参数模板]]
- [[#窍门 585：接口 600ms，日志只有一行总耗时——trace 用一列行号告诉你是哪一行慢]]
- [[#窍门 586：敲完 `watch` 回车后一片空白、或者直接报错——五种「命令没反应」的根因]]
- [[#窍门 587：不知道要看什么表达式，但想留证据——`tt` 时空隧道，以及它那条会 OOM 的暗线]]
- [[#窍门 588：没有堆转储、日志也没打，怎么把内存里那个对象抠出来——`vmtool`]]
- [[#窍门 589：CPU 只有 30%，接口 P99 2s——`profiler` 默认 CPU 模式看不到「等」的时间]]
- [[#窍门 590：`profiler start` 之后忘了停，第二天发现 arthas 自己成了内存大户]]
- [[#窍门 591：老年代天天涨，可 heap dump 出来「干净得很」——`-dump:live` 先把证据 GC 了]]
- [[#窍门 592：Pod 被 OOMKilled，配置了 `HeapDumpOnOutOfMemoryError` 却一个文件都没有]]
- [[#窍门 593：半夜出事，早上想看 5 分钟前的现场——JFR 早就在录，只是没人会读]]
- [[#窍门 594：`arthas-boot.jar` 一启动就 `AttachNotSupportedException`，以及热更新的三条硬边界]]

---

## 窍门 1：JVM 内存区域速览——堆、栈、方法区到底存什么

**📍 场景还原**
你刚接手一个 Spring Boot 项目，线上频繁报 `OutOfMemoryError: Java heap space`。你隐约知道堆内存不够了，但堆是什么？栈又是什么？方法区和元空间什么关系？面试被问到也答不清楚。

**🔍 问题定位**
很多开发者对 JVM 内存区域只有模糊印象，出了 OOM 不知道该调哪个参数。核心问题是：不清楚每个区域存什么、溢出时的报错信息是什么。

**💡 解决方案**

```
┌─────────────────────────────────────────────────────┐
│                    JVM 内存区域总览                    │
├──────────────┬──────────────────────────────────────┤
│  线程私有     │  线程共享                              │
├──────────────┼──────────────────────────────────────┤
│  程序计数器   │  堆（Heap）← 对象实例、数组            │
│  虚拟机栈     │    ├─ 新生代（Eden + S0 + S1）         │
│  本地方法栈   │    └─ 老年代（Tenured）                 │
│              │  方法区/元空间（Metaspace）← 类信息、常量 │
└──────────────┴──────────────────────────────────────┘
```

| 区域 | 存什么 | 溢出报错 | 调优参数 |
|------|--------|----------|----------|
| 堆 | 对象实例、数组 | `Java heap space` | `-Xms` `-Xmx` |
| 虚拟机栈 | 方法调用栈帧、局部变量 | `StackOverflowError` | `-Xss` |
| 元空间 | 类元数据、常量池 | `Metaspace space` | `-XX:MaxMetaspaceSize` |
| 程序计数器 | 当前执行指令地址 | ❌ 不会溢出 | — |

**🧠 记忆锚点**
"对象在堆，方法在栈，类信息在元空间，计数器最安全。"

**⚠️ 踩坑提醒**
Java 8 之后永久代（PermGen）已被元空间（Metaspace）取代，元空间使用本地内存而非 JVM 堆内存，不设置上限会一直增长直到吃光系统内存。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：基于社区通用实践 + 掘金/JavaGuide JVM专题

---


---

## 窍门 2：-Xms 和 -Xmx 为什么必须设一样大

**📍 场景还原**
你的 Spring Boot 服务部署到服务器上，用的默认 JVM 参数。运行一段时间后发现服务偶尔卡顿，GC 日志显示频繁触发 Full GC。运维说内存波动很大，一会儿用 512M，一会儿扩到 1G。

**🔍 问题定位**
JVM 默认 `-Xms`（初始堆大小）远小于 `-Xmx`（最大堆大小）。运行时堆会动态扩容和缩容，每次扩容/缩容都需要 Full GC 重新分配内存，造成不必要的停顿。

**💡 解决方案**

```
✗ 错误写法（默认/不设置）
java -jar app.jar
# JVM 自动分配：-Xms ≈ 物理内存/64，-Xmx ≈ 物理内存/4
# 堆大小频繁变化 → 频繁 Full GC

✓ 正确写法（生产环境必设）
java -Xms512m -Xmx512m -jar app.jar
# 初始 = 最大，堆大小固定，零扩容开销
```

**效果对比：**

```
┌──────────────┬──────────────────┬──────────────────┐
│              │   Xms ≠ Xmx      │   Xms = Xmx      │
├──────────────┼──────────────────┼──────────────────┤
│ 堆大小       │   动态波动        │   固定不变        │
│ Full GC      │   扩容时触发额外  │   仅按需触发      │
│ 内存碎片     │   扩缩容加剧      │   相对稳定        │
│ 适用场景     │   开发环境        │   生产环境 ✅      │
└──────────────┴──────────────────┴──────────────────┘
```

**🧠 记忆锚点**
"生产环境 Xms=Xmx，不让 JVM 做无意义的扩缩容。"

**⚠️ 踩坑提醒**
容器化部署（Docker/K8s）中，JVM 8u131 之前不会感知容器内存限制，可能把宿主机内存当作可用内存。Java 10+ 或加 `-XX:+UseContainerSupport` 可解决。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：掘金"JVM调优全攻略" + CSDN社区博客

---


---

## 窍门 3：jmap -heap 一分钟看懂内存分布

**📍 场景还原**
线上服务响应变慢，你怀疑是内存问题，但不知道当前堆用了多少、新生代老年代比例是否合理。老板问你"现在内存什么情况"，你答不上来。

**🔍 问题定位**
需要一个快速查看 JVM 内存使用情况的命令。`jmap -heap <pid>` 可以一步到位查看堆配置和使用率。

**💡 解决方案**

```bash
# 第一步：找到 Java 进程 PID
jps -l
# 输出示例：15162 com.example.Application

# 第二步：查看堆内存分布
jmap -heap 15162
```

输出关键字段解读：

```
┌───────────────────────────────────────────────────┐
│              jmap -heap 关键指标                    │
├───────────────────┬───────────────────────────────┤
│ MaxHeapSize       │ 最大堆大小（-Xmx 配置值）      │
│ NewSize / MaxNew  │ 新生代大小（默认堆的 1/3）      │
│ OldSize           │ 老年代大小（默认堆的 2/3）      │
│ MetaspaceSize     │ 元空间大小                     │
│ Eden + Survivor   │ 新生代内部比例（8:1:1）         │
│ tenured           │ 老年代使用率                    │
└───────────────────┴───────────────────────────────┘
```

**快速判断逻辑：**

```
老年代使用率 > 90% 且 Full GC 后不降？
  └→ 可能内存泄漏，需要 dump 分析

新生代使用率持续 > 80%？
  └→ Minor GC 太频繁，考虑增大新生代

Metaspace 持续增长？
  └→ 动态类加载异常（反射/代理过多）
```

**🧠 记忆锚点**
"线上排查第一步：jps 找 PID，jmap -heap 看全貌。"

**⚠️ 踩坑提醒**
`jmap -heap` 在高并发生产环境慎用，会触发短暂 STW（Stop The World）。建议在低峰期或从运维监控面板获取等效信息。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：掘金"面试官问OOM，别再说不会了" https://juejin.cn/post/7076236503029907463

---


---

## 窍门 4：jmap -histo 快速定位内存大户

**📍 场景还原**
服务 OOM 了，你看了下堆内存确实满了。但堆里到底是什么对象占了这么多内存？是业务对象还是某个第三方库在偷偷吃内存？

**🔍 问题定位**
`jmap -histo:live <pid>` 可以统计堆中所有对象的实例数和占用内存大小，按内存占用降序排列，一眼看出谁是内存大户。

**💡 解决方案**

```bash
# 查看存活对象 Top 20（会触发一次 Full GC）
jmap -histo:live 15162 | head -20

# 输出示例：
#  num     #instances         #bytes  class name
#    1:        890234       71218720  [B     ← byte数组
#    2:        234567       37530720  [C     ← char数组
#    3:         12345       19756800  com.example.OrderDTO
```

**解读技巧：**

```
┌────────────┬───────────────────────────────────────┐
│ class name │ 含义                                  │
├────────────┼───────────────────────────────────────┤
│ [B         │ byte[]（文件IO/网络缓冲区常见）         │
│ [C         │ char[]（String 底层存储）              │
│ [I         │ int[]                                 │
│ [Ljava.*   │ 对象数组                               │
│ com.xxx.*  │ 业务对象（重点排查方向）                │
└────────────┴───────────────────────────────────────┘
```

**如果发现某个业务类实例数异常多（如上面的 OrderDTO）→ 说明该对象被大量创建且未释放 → 需要进一步 dump 分析引用链。**

**🧠 记忆锚点**
"histo 看大户，[B/[C 是数组，com.xxx 是业务类，实例数异常就是泄漏线索。"

**⚠️ 踩坑提醒**
`jmap -histo:live` 会触发 Full GC，生产环境操作前确认在低峰期。不加 `:live` 则不触发 GC，但包含已死未回收的对象。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：掘金"面试官问OOM" + 二哥的Java进阶之路 https://tobebetterjavaer.com/jvm/oom.html

---


---

## 窍门 5：HeapDump + MAT 分析 OOM 根因

**📍 场景还原**
你用 `jmap -histo` 发现某个业务类实例数百万级，但不知道是谁在创建它、为什么不被 GC 回收。需要更深层的分析工具。

**🔍 问题定位**
histo 只能看到对象数量，看不到引用关系。需要导出 HeapDump（堆转储快照），用 MAT（Eclipse Memory Analyzer）或 VisualVM 分析 GC Root 引用链。

**💡 解决方案**

```bash
# 方式一：手动导出 dump
jmap -dump:format=b,file=heap.hprof 15162

# 方式二：OOM 时自动导出（推荐生产环境预配置）
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/data/dumps/ \
     -jar app.jar
```

**MAT 分析流程：**

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  导出 hprof  │───→│  MAT 打开    │───→│  Leak Report │
│  文件        │    │  分析        │    │  自动检测泄漏│
└──────────────┘    └──────────────┘    └──────────────┘
                           │
                    ┌──────┴──────┐
                    │  Dominator  │
                    │  Tree       │──→ 找到持有引用的 GC Root
                    └─────────────┘
```

**MAT 核心功能：**

| 功能 | 作用 | 使用场景 |
|------|------|----------|
| Leak Suspects | 自动检测可能的泄漏点 | 快速定位，首选 |
| Dominator Tree | 按内存占用排序对象树 | 找最大内存消费者 |
| OQL | 对象查询语言（类SQL） | 精准筛选特定对象 |
| Thread Overview | 查看线程栈和锁 | 定位死锁/线程泄漏 |

**🧠 记忆锚点**
"histo 看数量，MAT 看引用链。自动 dump 是生产保命配置。"

**⚠️ 踩坑提醒**
生产 dump 文件可能几十 GB，MAT 默认内存不够打不开。修改 `MemoryAnalyzer.ini` 中的 `-Xmx` 参数（如 `-Xmx8g`）。或者用 `jmap -dump:live` 只导出存活对象，文件会小很多。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：阿里云开发者社区 + 掘金社区实践

---


---

## 窍门 6：OOM 五种类型速查表

**📍 场景还原**
线上报了 `OutOfMemoryError`，但不同子类型的 OOM 原因完全不同。你看到 `GC overhead limit exceeded` 一脸懵，不知道和 `Java heap space` 有什么区别。

**🔍 问题定位**
OOM 不只一种，不同子类型对应不同的内存区域和根因。快速识别类型才能精准调优。

**💡 解决方案**

```
┌──────────────────────────────────────────────────────────────┐
│                   OOM 五种类型速查                             │
├──────────────────────────┬───────────────────────────────────┤
│ 报错信息                  │ 原因 & 解决方案                    │
├──────────────────────────┼───────────────────────────────────┤
│ Java heap space           │ 堆满了 → dump分析 / 增大 -Xmx     │
├──────────────────────────┼───────────────────────────────────┤
│ Metaspace                 │ 类加载过多 → 限制动态代理 / 加大   │
│                          │ -XX:MaxMetaspaceSize               │
├──────────────────────────┼───────────────────────────────────┤
│ GC overhead limit exceeded│ GC耗时>98%但回收<2%堆 → 同heap space│
├──────────────────────────┼───────────────────────────────────┤
│ Direct buffer memory      │ 堆外内存用尽 → NIO/Netty未释放    │
│                          │ -XX:MaxDirectMemorySize            │
├──────────────────────────┼───────────────────────────────────┤
│ StackOverflowError        │ 栈深度溢出 → 死循环/递归 → -Xss   │
└──────────────────────────┴───────────────────────────────────┘
```

**快速判断决策树：**

```
报 OOM
├─ "Java heap space" → dump 分析堆
├─ "Metaspace" → 检查反射/动态代理/CGLib
├─ "GC overhead" → 堆太小或泄漏，同上
├─ "Direct buffer" → 检查 NIO Channel 关闭
└─ "StackOverflow" → 检查递归/方法嵌套深度
```

**🧠 记忆锚点**
"heap 堆满、meta 类多、GC overhead 假回收、direct 堆外、stack 递归。五种 OOM 五种药方。"

**⚠️ 踩坑提醒**
`GC overhead limit exceeded` 可以通过 `-XX:-UseGCOverheadLimit` 关闭检测，但这只是治标不治本——关了检测后会继续报 `Java heap space`。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：掘金 + JavaGuide JVM专题

---


---

## 窍门 7：GC 日志分析——从日志看出 GC 健康度

**📍 场景还原**
你设置了 JVM 参数但不知道 GC 是否健康。Full GC 频率多少？每次停顿多久？新生代 Minor GC 频率正常吗？需要开启 GC 日志来量化分析。

**🔍 问题定位**
GC 日志是 JVM 调优的数据基础。不看日志就调参数 = 盲调。

**💡 解决方案**

```bash
# Java 11+ GC 日志参数（统一日志框架）
java -Xlog:gc*:file=gc.log:time,uptime,level,tags \
     -Xms512m -Xmx512m -jar app.jar

# Java 8 GC 日志参数
java -XX:+PrintGCDetails -XX:+PrintGCDateStamps \
     -Xloggc:gc.log \
     -Xms512m -Xmx512m -jar app.jar
```

**GC 日志关键指标：**

```
[gc] GC(5) Pause Young (Normal) 768M->128M(1024M) 15.234ms
      ↑          ↑                ↑          ↑       ↑
    GC类型    GC原因           前→后(总)   停顿时间

┌──────────────────────────────────────────────────┐
│              GC 健康度判断标准                     │
├──────────────────┬───────────────────────────────┤
│ Minor GC 频率     │ 10-30秒/次 → 正常             │
│ Minor GC 停顿     │ < 50ms → 正常                 │
│ Full GC 频率      │ < 1次/天 → 正常               │
│ Full GC 停顿      │ < 1秒 → 可接受                │
│ Full GC 后老年代  │ 回收 > 30% → 正常             │
└──────────────────┴───────────────────────────────┘
```

**🧠 记忆锚点**
"GC 日志是体检报告，Minor < 50ms、Full < 1s、Full 后能回收就是健康。"

**⚠️ 踩坑提醒**
Java 9 之后废弃了 `-XX:+PrintGCDetails`，必须用 `-Xlog:gc*` 统一日志格式。用错参数不会报错但也不会输出日志，白白排查半天。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：掘金"G1垃圾回收器：原理剖析与调优实战" + 博客园"FullGC调优100倍"

---


---

## 窍门 8：G1 垃圾回收器——大堆内存的默认选择

**📍 场景还原**
你的服务堆内存配置了 4G，用的是默认 GC。停顿时间偶尔飙到好几秒，用户反馈接口超时。同事建议换 G1，但你不知道 G1 和默认的有什么区别。

**🔍 问题定位**
Java 9+ 默认 G1（Garbage-First），但很多人还在用 Java 8 的默认 Parallel GC。G1 的优势是可预测的停顿时间，适合大堆（4G+）场景。

**💡 解决方案**

```bash
# 启用 G1 + 设置目标停顿时间
java -XX:+UseG1GC \
     -XX:MaxGCPauseMillis=200 \
     -XX:G1HeapRegionSize=8m \
     -Xms4g -Xmx4g \
     -jar app.jar
```

**G1 vs Parallel GC 对比：**

```
┌──────────────────┬──────────────────┬──────────────────┐
│                  │   Parallel GC    │   G1 GC          │
├──────────────────┼──────────────────┼──────────────────┤
│ 内存布局         │ 连续的新生/老年代 │ 分区（Region）    │
│ 停顿控制         │ 不可预测         │ 可设目标值        │
│ 适合堆大小       │ < 4G             │ 4G ~ 16G         │
│ 停顿特点         │ 长而少           │ 短而频繁          │
│ Java 9 默认      │ ❌               │ ✅               │
└──────────────────┴──────────────────┴──────────────────┘
```

**G1 核心参数：**

| 参数 | 含义 | 建议值 |
|------|------|--------|
| `-XX:MaxGCPauseMillis` | 目标最大停顿时间 | 200ms（默认） |
| `-XX:G1HeapRegionSize` | Region 大小 | 堆/2048，1-32M |
| `-XX:InitiatingHeapOccupancyPercent` | 触发并发标记的堆占用比 | 45%（默认） |

**🧠 记忆锚点**
"大堆（4G+）用 G1，小堆用 Parallel。设好 MaxGCPauseMillis 就是调优的开始。"

**⚠️ 踩坑提醒**
G1 不适合堆 < 4G 的场景，开销反而比 Parallel 大。如果堆很小（< 2G），Parallel GC 反而更快。另外 Java 15+ 推荐试试 ZGC（停顿 < 1ms）。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：掘金"G1垃圾回收器：原理剖析与调优实战" https://juejin.cn/post/7472261339990556681

---


---

## 窍门 9：jstack 线程快照——排查死锁和 CPU 飙高

**📍 场景还原**
线上服务器 CPU 突然飙到 100%，但流量没有变化。重启后过一会儿又飙高。你怀疑是死锁或者某个线程在做死循环。

**🔍 问题定位**
`jstack <pid>` 可以导出所有线程的调用栈，快速发现死锁和 CPU 热点线程。

**💡 解决方案**

```bash
# 第一步：找到 CPU 最高的线程
top -Hp <pid>
# 记下 CPU 最高的线程 TID（如 15180）

# 第二步：转为十六进制（jstack 用十六进制）
printf "%x\n" 15180
# 输出：3b4c

# 第三步：jstack 导出线程栈，搜索对应线程
jstack 15162 | grep -A 30 "nid=0x3b4c"
```

**jstack 输出中的关键标记：**

```
┌──────────────────────────────────────────────────────┐
│              jstack 线程状态速查                       │
├────────────────────┬─────────────────────────────────┤
│ BLOCKED            │ 等待获取锁（可能是死锁）          │
│ WAITING (parking)  │ 等待条件（如 LockSupport.park）  │
│ TIMED_WAITING      │ 超时等待（如 Thread.sleep）       │
│ RUNNABLE           │ 运行中（CPU 高的嫌疑犯）          │
├────────────────────┼─────────────────────────────────┤
│ Found Java-level deadlock  ← 自动检测到死锁！        │
└────────────────────┴─────────────────────────────────┘
```

**死锁示例输出：**

```
Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x00007f8b (object 0x0a3b2c40, a java.lang.Object),
  which is held by "Thread-0"
"Thread-0":
  waiting to lock monitor 0x00007f8c (object 0x0a3b2c50, a java.lang.Object),
  which is held by "Thread-1"
```

**🧠 记忆锚点**
"CPU 高 → top 找线程 → printf 转十六进制 → jstack 定位栈帧。三步揪出问题线程。"

**⚠️ 踩坑提醒**
`jstack` 会触发 STW，在生产环境不要频繁执行。另外如果 JVM 已经 hang 住不响应，加 `-F` 强制导出（Force），但信息可能不完整。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：CSDN社区 + GitHub JVM排查工具大全

---


---

## 窍门 10：Spring Boot 生产环境 JVM 参数模板

**📍 场景还原**
你的 Spring Boot 项目要部署到生产环境，需要一套经过验证的 JVM 启动参数。但网上参数五花八门，不知道哪些是必须的、哪些是可选的。

**🔍 问题定位**
生产环境 JVM 参数需要覆盖：内存配置、GC 选择、OOM 处理、GC 日志、元空间限制。下面是一个经过社区验证的参数模板。

**💡 解决方案**

```bash
# Spring Boot 生产环境 JVM 参数模板（Java 11+）
java \
  # 1. 内存配置（必须）
  -Xms512m -Xmx512m \                          # 堆大小，生产必须一致
  -XX:MaxMetaspaceSize=256m \                   # 元空间上限，防无限增长
  -XX:MaxDirectMemorySize=128m \                # 堆外内存上限

  # 2. GC 配置（推荐 G1）
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=200 \

  # 3. OOM 自动 dump（必须）
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/data/dumps/ \

  # 4. GC 日志（推荐）
  -Xlog:gc*:file=/data/logs/gc.log:time,uptime,level,tags \

  # 5. 其他推荐
  -XX:+DisableExplicitGC \                      # 禁止代码中 System.gc()
  -Djava.security.egd=file:/dev/./urandom \     # 加速随机数生成

  -jar app.jar
```

**参数分优先级：**

```
┌──────────┬──────────────────────────────────────┐
│ 必须设置  │ -Xms、-Xmx、HeapDumpOnOOM            │
│ 强烈推荐  │ GC选择、GC日志、MaxMetaspaceSize     │
│ 按需设置  │ MaxDirectMemory、DisableExplicitGC   │
│ 不要乱设  │ NewRatio、SurvivorRatio（除非你真懂） │
└──────────┴──────────────────────────────────────┘
```

**🧠 记忆锚点**
"生产三件套：Xms=Xmx、HeapDumpOnOOM、GC日志。缺一不可。"

**⚠️ 踩坑提醒**
容器环境（Docker/K8s）中 `-Xmx` 不要超过容器内存限制的 75%，留 25% 给堆外内存（线程栈、NIO、Metaspace 等）。否则容器会被 OOM Killer 杀掉而不是 JVM 自己报 OOM。

**难度标签**：⭐⭐⭐ 提升
**信息来源**：阿里云开发者社区 + Spring Boot官方文档 + 掘金社区实践

---

💡 **学习建议**

本期是 JVM 调优的入门三板斧：**认识内存区域 → 会用排查命令 → 配好生产参数**。建议下一步：

1. **动手实验**：写一个故意 OOM 的程序，配置 `-XX:+HeapDumpOnOutOfMemoryError`，用 MAT 分析 dump 文件
2. **GC 日志实战**：给自己的 Spring Boot 项目开启 GC 日志，跑一周后用 [GCEasy](https://gceasy.io) 在线分析
3. **进阶方向**：下期将深入 ZGC/Shenandoah 新一代 GC、JIT 编译优化、堆外内存排查等高级主题

> 📊 Java 进阶板块累计：1/10 期完成，下期继续 [Java] JVM内存模型与性能调优。

---

**社区来源：**
- 掘金「面试官问OOM，别再说不会了」https://juejin.cn/post/7076236503029907463
- 二哥的Java进阶之路「一次内存溢出的排查优化实战」https://tobebetterjavaer.com/jvm/oom.html
- 掘金「G1垃圾回收器：原理剖析与调优实战」https://juejin.cn/post/7472261339990556681
- 掘金「一文掌握Java垃圾回收器的选择与调优实战」https://juejin.cn/post/7509527122093293595
- 阿里云开发者社区「使用MAT分析JVM堆转储排查OOM」
- 博客园「FullGC调优100倍」https://www.cnblogs.com/crazymakercircle/p/17520949.html

---

## 窍门 585：接口 600ms，日志只有一行总耗时——trace 用一列行号告诉你是哪一行慢

**📍 场景还原**
掘金「Arthas 线上诊断实战」系列（juejin.cn/post/7665212710948175881，2026-07）里有一个计算器接口：用户在页面上点 `2+2`，返回值是 4；但 `2*2` 也是 4，`2-2+4` 还是 4。作者用 `watch` 盯 `doCalculate` 的入参和返回值，只拿到「4」——**watch 擅长验结果，不擅长验路径**。换成一个线上等价场景：一个接口串行打了三个下游（示例里是 `cost1/cost2/cost3` 三个 `Thread.sleep(100/200/300)`），总耗时 600ms+，日志里只有一句 `cost=600ms`，不知道是哪个下游。

**🔍 问题定位**
`watch` 只看方法的**入口/出口**，看不到方法内部调了什么、耗时落在谁身上。`trace` 打印的是**方法内部的 call tree**，且每个节点后面带 `#行号`——行号标的是「在被 trace 的那个方法源码第几行发起了这次调用」，这是判断分支有没有走到的唯一硬证据。

另一个被大量教程忽略的点：官方文档专门有一节「trace 结果时间不准确问题」，给了一段真实输出：

```
`---[0.705196ms] demo.MathGame:run()
    +---[0.152743ms] demo.MathGame:primeFactors() #24
    `---[0.145825ms] demo.MathGame:print() #25
```

`0.705196 > (0.152743 + 0.145825)`，差了 0.4ms。不是命令坏了，是时间花在了三处你看不见的地方（官方文档列的三条）：① 没被 trace 到的函数，**`java.*` 默认被跳过**；② 非函数调用的字节码指令（`i++`、`getfield`）；③ JVM 停顿（GC、进同步块）。

**💡 解决方案**

```bash
# 1) 先粗筛：只抓耗时 > 100ms 的调用，别把正常请求也打出来
trace com.example.order.OrderService submit '#cost > 100' -n 5

# 2) 输出（真实结构）
# `---ts=2026-12-19 10:12:02;thread_name=http-nio-8080-exec-3;id=88;is_daemon=true;priority=5
#     `---[612.55ms] OrderService:submit()
#         +---[101.2ms] StockClient:deduct() #72
#         +---[202.3ms] CouponClient:lock() #78
#         `---[305.1ms] WmsClient:createOutbound() #84
```

```
入口 submit()                        612.55ms
 ├── StockClient:deduct()   #72       101.20ms \
 ├── CouponClient:lock()    #78       202.30ms  ├─ 三个都看见了，占大半
 └── WmsClient:createOutbound() #84   305.10ms /
      └── (和 612 的差额 4ms)  = 未 trace 的 JDK 方法 + 指令 + GC 停顿
```

| 想知道的 | 用什么 | 为什么 |
|---|---|---|
| 走的是 if 还是 else | `trace` 输出的 `#行号` | 行号对不上就是没走到，修 bug 时能当场拆穿「假修复」 |
| 哪一层最耗时 | trace 输出里的百分比（如 `[49.5% 305.1ms]`） | 占比 > 50% 的节点就是主嫌 |
| 整体有没有慢在 JDK 里 | `trace ... --skipJDKMethod false` | 默认 `true`，会把 `StringBuilder`/`String.format` 全藏起来 |
| 高频方法怎么看清 | `'#cost > 100'` + `-n 5` | `#cost` 是 OGNL 变量，watch/stack/trace 都支持 |

**`trace` 一次只跟一层**，不会自动把整棵调用树下钻（官方明确说明，这是为了线上代价）。想往下一层看，用 3.3.0+ 的**动态 trace**：第一次 trace 时终端会打印 `listenerId`，另开一个 Arthas 会话执行 `trace ... --listenerId <同一个id>`，原终端里的树就会「长」出下一层。作者推荐的顺序：**入口 trace → 找最慢子调用 → 动态加深一层 → 再用 watch 看该节点的入参**。

**🧠 记忆锚点**
下次「结果对但不知道走了哪条分支 / 接口慢但日志只有总耗时」→ 一条 `trace 类 方法 '#cost > N' -n 5`，**看行号、看百分比、看子调用之和与入口的差额**。

**⚠️ 踩坑提醒**
- `trace` 忘了加 `-n` 默认抓 100 次，高 QPS 接口刷屏；线上一定带 `-n` 和 `#cost`。
- 官方限制：`trace java.lang.Thread getName` 不支持（issue #1610），不是你不会用。
- 子调用耗时之和明显小于入口耗时，先想「是不是 JDK 方法被 skip 了 / 是不是在等 GC」，别急着怀疑业务代码。
- `trace` 和 `watch`/`tt`/`monitor` 都会对类做字节码增强，用完记得 `reset`/`stop`（见 594）。
- 字节码没有行号信息（编译时 `-g` 关掉了）时 `#行号` 会缺失，别以为是 bug。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 586：敲完 `watch` 回车后一片空白、或者直接报错——五种「命令没反应」的根因

**📍 场景还原**
一个同学把教程里的命令复制到线上：`watch com.example.OrderService submit '{params, returnObj, throwExp}' -x 3`，回车后只看到 `Press Q or Ctrl+C to abort.` 和 `Affect(class count:1 , method count:1) cost in 41 ms`，然后**一条输出都没有**。他以为方法没被调用，去改代码加了日志——结果方法调用了几万次。

**🔍 问题定位**
官方 FAQ + options 文档给出了五类不同原因，症状很像但解法完全不同：

```
命令没输出 / 报错
 ├─ 1. 确实没执行  vs  2. 执行了但条件式为 false
 │      → 官方给的区分手段：加 -v，会打印 Condition express 的具体值和执行结果
 ├─ 3. 类被多个 ClassLoader 加载，你增强的不是目标那一个
 │      → sc -d 看 classLoaderHash，再用 -c 指定
 ├─ 4. 类的匹配数太多，命令不敢动
 │      → -m 默认只匹配 50 个类（"防止匹配到的 Class 数量太多导致 JVM 挂起"）
 ├─ 5. 你要的类根本不在增强范围：java.* 与被 Bootstrap ClassLoader 加载的类被过滤
 │      → options unsafe true（官方警告：可能导致把 JVM 搞挂）
 └─ 6. 条件表达式自己写错/误写成了赋值，被 strict 模式拦下（报错信息里有 "strict mode is true"）
```

**💡 解决方案**

```bash
# ① 先别猜，加 -v 看条件到底算成了什么
watch com.example.OrderService submit '{params,returnObj}' -v
# 输出里带 Condition express: ... evaluate result: false  → 是条件问题，不是没执行

# ② 同名类被多次加载（Spring Boot 热部署 / 多模块 fat jar 最常见）
sc -d com.example.OrderService | grep -i -A2 classLoaderHash
# classLoaderHash   19469ea2
trace -c 19469ea2 com.example.OrderService submit -n 3

# ③ 精确类名，别用宽泛通配；需要正则才加 -E（默认是通配符）
trace -E 'com\.example\.order\..*Service' submit -n 3

# ④ 确实要看 JDK 内部类
options unsafe true
watch java.lang.invoke.Invokers callSiteForm   # 官方示例
```

`strict` 模式的报错长这样，一眼能认：

```
watch failed, condition is: target.illegalArgumentCount=1, express is: target,
By default, strict mode is true, not allowed to set object properties.
Want to set object properties, execute `options strict false`
```

写条件时把 `==` 敲成 `=`，在 OGNL 里就是「赋值」。Arthas 3.6.0 起默认 `strict=true` 直接拒绝，**这个报错是保护你**——线上把一个字段改掉比查不出问题严重得多。

**对照表**：

| 症状 | 大概率原因 | 处置 |
|---|---|---|
| 只有 `Press Q or Ctrl+C` 没有其他输出 | 条件式 false | 加 `-v`；去掉条件先跑通 |
| 报 `Affect(class-cnt:0)` | 类名/方法名没匹配上 | `sc`/`sm` 查真实全限定名；`-E` 正则 |
| 只影响了部分调用 | 多 ClassLoader | `sc -d` + `-c hash` |
| 想改 JDK 类，提示不支持 | 默认过滤 `java.*` | `options unsafe true`，并准备好重启方案 |
| `watch failed, condition is ... strict mode` | `=` 误当赋值 | 改 `==`，不要随手 `options strict false` |

**🧠 记忆锚点**
下次「Arthas 没输出」→ 先 `-v` 分清「没执行」还是「条件 false」，再查 `sc -d` 的 classloaderHash，最后才想 `unsafe`。

**⚠️ 踩坑提醒**
- `Affect(class count:1)` 不代表就是你想要的那个类，同名类多个版本时会随机命中。
- `-x 3` 只控制打印的展开层数，展开太大线上直接打出几百 KB 文本，`object-size-limit` 默认 10MB 兜底。
- 一次性要用 `options save-result true` 落盘到 `~/logs/arthas-cache/result.log`，否则终端一关就没了。
- `unsafe true` 只在你明确要看 `java.*` 时开，这是「可能把 JVM 搞挂」的开关（官方原话）。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 587：不知道要看什么表达式，但想留证据——`tt` 时空隧道，以及它那条会 OOM 的暗线

**📍 场景还原**
用户反馈「昨晚 8 点左右下的一单，金额少了 0.01」。`watch` 需要**事先猜对表达式**才能抓到想看的东西，可你根本不知道问题出在哪个字段。官方文档对 `tt` 的定位说得很实在：「watch 虽然很方便和灵活，但需要提前想清楚观察表达式的拼写，这对排查问题而言要求太高……如果能记录下当时方法调用的所有入参和返回值、抛出的异常会对整个问题的思考与判断非常有帮助」。

**🔍 问题定位**
`tt`（TimeTunnel）先把每次调用的现场**录下来**，之后你再用 `-s` 检索、`-w` 对任意一条做观察。但官方文档的「注意事项」只有两行，却是线上事故高发区：

> - `tt` 命令的实现是：把函数的入参/返回值等，保存到一个 `Map<Integer, TimeFragment>` 里，默认的大小是 100。
> - `tt` 相关功能在使用完之后，需要手动释放内存，否则长时间可能导致 OOM。**退出 arthas 不会自动清除 tt 的缓存 map。**

也就是说：`tt` 录下来的对象引用会**挂在这个 Map 里阻止 GC**。你以为 `quit` 就干净了，其实进程里还压着上百次调用的完整对象图。`-n` 参数文档也写了：调用量大的方法「瞬间就能将你的 JVM 内存撑爆」，达到 `-n` 次才主动中断记录。

**💡 解决方案**

```bash
# 1) 录：-n 一定要给，条件里带业务键，避免录一堆无关调用
tt -t com.example.order.OrderService create -n 20 'params[0].userId == 10086'

# 2) 看有哪些（INDEX 就是后面所有操作的钥匙）
tt -l

# 3) 筛：按方法名 / 耗时
tt -s 'method.name=="create" && cost > 50'

# 4) 事后对某一条重放观察表达式（完全不用提前想好）
tt -i 1003 -w 'params[0]' -x 2
tt -i 1003 -w 'returnObj.orderAmount'
tt -i 1003 -w '@com.example.CalcUtil@round(params[0].amount)'   # 还能调静态方法复用线上逻辑

# 5) ★ 用完必须清，quit 不会帮你清
tt -d -i 1003        # 删单条
tt --delete-all      # 全清
```

```
tt 的生命周期（注意最后一步）

  tt -t  ──►  Map<Integer, TimeFragment>[100]
                 │  存的是【对象引用】，不是快照
                 ▼
  tt -i 1003 -w '...'   事后任意角度观察
                 │
                 ▼
  quit / Ctrl+C  ──► Map 还在 JVM 里（引用不释放）
                 │
                 ▼
  ★ 忘了 tt --delete-all  ──► 老年代缓慢上涨 ──► 次日 Full GC / OOM
```

两个语义限制（官方文档「需要强调的点」）：
1. **ThreadLocal 信息会丢失**——tt 的观察线程和发起调用的线程不是同一个，框架塞进 ThreadLocal 的 traceId 之类拿不到。
2. **存的是引用**——方法内部改了入参、返回对象被后续处理过，你看到的就是**改之后**的值，不是当时的值。要「当时的值」得用 `watch`（它是在调用时算表达式）。

**🧠 记忆锚点**
下次「不知道要抓什么，但得留证据」→ `tt -t 类 方法 -n 20 '业务键条件'`，**排查完立刻 `tt --delete-all`**。

**⚠️ 踩坑提醒**
- `tt -l` 里 `OBJECT` 列是 `hashCode()`，官方特意澄清「曾经有人误认为是内存地址，很遗憾他不是」。
- `-t` 不带 `-n` 遇到高 QPS 接口会撑爆内存；`-m` 默认 50 个类也是同样的保护。
- `tt` 记录上限 100 条，超出是**覆盖**，你事后看到的可能不是最早那条。
- `quit` 只退出客户端，`stop` 才关服务端并重置增强类；但**两者都不清 tt 缓存**。
- 重放观察表达式不要用 `.setXxx()` 改对象状态（`strict` 会拦，关了 `strict` 就真改了生产对象）。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 588：没有堆转储、日志也没打，怎么把内存里那个对象抠出来——`vmtool`

**📍 场景还原**
线上一个「发券接口偶发多扣一张」的问题，日志只打了 `couponId`，没打「当前用户在内存里缓存的那份配额对象」。重启就没了，业务不允许重启。`jmap` 抓 dump 又慢又大（见 591），而且 4GB 的 dump 在测试机上用 MAT 打开就是一杯咖啡的时间。你真正想知道的只有一件事：**那个对象现在长什么样**。

**🔍 问题定位**
`vmtool` 基于 JVMTI（JVM Tool Interface），可以直接在**运行中的堆里按类型取实例**，还能对它求值。相比 heap dump 的优势是：不落盘、只取你要的类、可以继续写表达式。官方限制也很明确：`--limit` 默认值 10（「限制返回值数量，避免获取超大数据时对 JVM 造成压力」），说明这是个「轻量取证」工具而不是全量分析工具。

**💡 解决方案**

```bash
# 1) 先定位是哪个 ClassLoader 装的（Spring Boot 的 fat jar 里都是 LaunchedURLClassLoader）
sc -d org.springframework.context.ApplicationContext | grep classLoaderHash
# classLoaderHash   19469ea2

# 2) 拿到 Spring 容器本身，再让它在容器里帮你找 bean —— 不用改一行代码
vmtool --action getInstances -c 19469ea2 \
       --className org.springframework.context.ApplicationContext \
       --express 'instances[0].getBean("couponQuotaService")' -x 2

# 3) 直接数一数堆里有几个「配额对象」，顺手筛选（#this 是当前遍历到的对象）
vmtool --action getInstances --className com.example.CouponQuota --limit -1 \
       --express 'instances.{? #this.userId == 10086}.{userId, quota, updateTime}'

# 4) 按类型做一次轻量内存盘点：谁占得最多 / 谁在引用它
vmtool --action heapAnalyze --classNum 5 --objectNum 3
vmtool --action referenceAnalyze --className com.example.CouponQuota --objectNum 3 --backtraceNum -1
```

```
无日志取证的选型

              ┌─ 知道对象类型 ──► vmtool getInstances  ──► 秒级、不落盘、可求值
  内存里那玩意 ┤                    └─ 加 referenceAnalyze 看谁持有它（GC Root 回溯）
              └─ 不知道是谁 ──► 先 vmtool heapAnalyze / jmap -histo 找大户
                                  └─ 还不确定 ──► 才上 heap dump + MAT（591）
```

| 需求 | 命令 | 注意事项 |
|---|---|---|
| 看某个类的实例 | `vmtool --action getInstances --className X` | `--limit` 默认 10，用 `-1` 才是全部 |
| 拿到 Spring 容器/MyBatis 的 SqlSessionFactory | 同上 + `--express` | 必须带 `-c <classloaderHash>`，否则可能取到父加载器的 |
| 谁在引用这些实例 | `referenceAnalyze --backtraceNum -1` | `-1` 一直回溯到 GC Root，开销随之变大 |
| 类维度内存排行 | `heapAnalyze --classNum 5` | 相当于不用 dump 的 histogram |
| 「是不是 GC 没跑」 | `vmtool --action forceGc` | 会真的引起 STW，低峰期用 |

**🧠 记忆锚点**
下次「想知道线上某个对象现在是什么值，但没日志也不能重启」→ `vmtool --action getInstances`，**记得 `-c classloaderHash` 和 `--limit`**。

**⚠️ 踩坑提醒**
- `--limit` 默认 10，不传 `-1` 时你会以为「堆里只有 10 个」，这是假象。
- `getInstances` 会遍历整个堆找实例，**大堆上明显有停顿**，别在高峰、别配 `--limit -1` 反复跑。
- 表达式里的 `#this`、`{? 条件}` 都是 OGNL 语法，写错会静默返回空。
- Spring Boot 的 bean 常是 CGLIB 代理，取到的 `field` 可能是 `null`——官方 FAQ 专门列了这条（issue #1802），要么取 target，要么直接调方法。
- `vmtool` 需要 3.5.1+。老版本只能靠 `tt` 拦截到对象后再取值（FAQ 也是这么建议的）。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 589：CPU 只有 30%，接口 P99 2s——`profiler` 默认 CPU 模式看不到「等」的时间

**📍 场景还原**
博客园一篇文章（cnblogs.com/eternityz/p/13614848.html）演示了 Arthas 内置 async-profiler 的火焰图。作者造了两个热点方法：`hotmethod3()` 里做 `UUID.randomUUID().toString().replace("-","")`，`allocate()` 里反复 `new int[6*1000]`。`profiler start` 后生成火焰图，一眼看到 `hotmethod3` 里 `replace`（走正则）吃 CPU 最多；`profiler start --event alloc` 后看到 `allocate()` 里的 `Integer[]` 占内存分配 71%。

但把它挪到线上，最常见的第一个坑恰恰是**反过来的**：服务 CPU 30%，线程数正常，接口 P99 2s。`profiler start` 跑 60 秒，火焰图顶部一片——`java.lang.Object.wait` / `Unsafe.park` / `epollWait` / `socketRead` / `ReentrantLock.lock`。看起来「没有热点」。

**🔍 问题定位**
火焰图的横条长度 = **被采到的样本数占比**，而 `cpu` 事件只在**线程真正占用 CPU 时**采样。等锁、等 IO、等 `sleep`、等信号量的线程根本不进样本，所以 cpu 火焰图在「等待型」慢问题上是瞎的。官方 profiler 文档对此给了专门的事件：

| event | 采样口径 | 什么时候用 | 代价 |
|---|---|---|---|
| `cpu`（默认） | on-CPU 时间 | CPU 打满、计算型热点 | 最低（默认 10ms 采样） |
| `wall` | 墙钟，包含阻塞/等待 | CPU 不高但延迟高（等锁、等下游、等排队） | 更高，官方建议加大间隔 |
| `alloc` | Java 堆分配 | GC 频繁、内存涨得比 CPU 快 | 中等 |
| `lock` | 锁竞争 | 怀疑锁争用 | 需配 `--lock` 阈值 |

还有一个环境问题：async-profiler 的 `cpu` 模式依赖 `perf_event_open`。容器默认的 seccomp 会禁掉它（async-profiler issue #253：「needs perf_event_open syscall enabled in the container. You'll need to adjust Docker security profile or use -e itimer mode」），报错长这样：

```
perf_event_open failed: Permission denied
Try with --all-user option, or 'echo 1 > /proc/sys/kernel/perf_event_paranoid'
```

官方 profiler 文档为此专门写了一节 `ctimer`：**ctimer 基于 `timer_create`，不需要 perf_events，默认在容器里可用、精确、且不消耗文件描述符**；而 `-e itimer` 虽然容器可用，但官方原话是「可能存在采样不准确的问题」。

**💡 解决方案**

```bash
# A. 先判断是「算得慢」还是「等得久」：看 CPU 和 wall 的对比
#    线上 CPU 不高、延迟高 → 直接选 wall，别浪费一轮
profiler start -e wall -d 60 -f /tmp/wall.html

# B. 容器里 cpu 模式报 perf_event_open 失败 → 换 ctimer（Linux 专用，更准）
profiler start -e ctimer -d 60 -f /tmp/ctimer.html
profiler start -e itimer -d 60 -f /tmp/itimer.html     # 兜底，精度有损

# C. CPU 和墙钟一起看，必须输出 jfr（能带上线程 STATE_RUNNABLE/STATE_SLEEPING）
profiler start -e cpu -i 10 --wall 100 -d 60 -f /tmp/mixed.jfr

# D. 只想看某个包、不想被框架栈淹没
profiler stop --include 'com/example/*' --exclude '*Unsafe.park*' -f /tmp/biz.html
```

```
同一段慢代码，两种事件的火焰图（示意）

 cpu 模式                            wall 模式
 ┌──────────────────────────────┐    ┌──────────────────────────────────────┐
 │        biz.orderService      │    │           biz.orderService           │
 │  ┌───────────────────────┐   │    │  ┌──────────────────────┬──────────┐ │
 │  │ repo.save ｜ 25%       │   │    │  │ httpClient.post 62%  │ lock 30% │ │
 │  └───────────────────────┘   │    │  └──────────────────────┴──────────┘ │
 │  (其余 75% 的墙钟时间在线程  │    │  阻塞点被直接采到 —— 慢在等下游和等锁 │
 │   睡着，cpu 模式根本没采样)  │    └──────────────────────────────────────┘
 └──────────────────────────────┘
 结论：CPU 模式只占 25% 的墙钟，会误以为「没什么热点」
```

**🧠 记忆锚点**
下次「CPU 空闲但接口慢」→ 火焰图别用默认 `cpu`，直接 `-e wall`；**容器里 cpu 起不来就 `-e ctimer`**。

**⚠️ 踩坑提醒**
- `--wall` 联合分析的开销更大，官方建议把墙钟间隔调大（如 `--wall 100`），且**必须配 jfr 输出**。
- `--include/--exclude` 只能用在 `stop` 或带 `-d/--duration` 的 `start` 里，写在普通 `start` 后面不生效（官方原话）。
- 火焰图「横条长 ≠ 一定该优化」，wall 模式里 `park`/`epollWait` 大多指向线程池空转，要结合线程栈看是谁在等谁。
- macOS 的 cpu 模式本身就基于墙钟，没有 `--wall` 的额外收益；Linux 才有。
- 线上不要把采样间隔调得太密（默认 10ms），且必须给 `-d`（见 590）。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 590：`profiler start` 之后忘了停，第二天发现 arthas 自己成了内存大户

**📍 场景还原**
排查一次 GC 频繁问题，敲了 `profiler start -e alloc`，然后被叫去开会。第二天服务内存涨了 300MB、GC 次数上升，`jmap -histo` 里多了一堆 `com.taobao.arthas...` 和采样缓冲。翻官方 profiler 文档才发现：有一节专门叫「查看 profiler 自身的内存占用」(`profiler meminfo`)，配了 `--duration`、`--timeout`、`--chunksize`、`--chunktime` 一堆「限制时长/容量」的参数——**说明它默认就是一直采、一直涨。

**🔍 问题定位**
`profiler` 是**持续采样**：样本存在内存里，`-o jfr` 时每 100MB 一个 chunk、每 1 小时一个时间块（`--chunksize` / `--chunktime` 的默认值）。`profiler start` 一旦开启就一直累积，除非你 `stop` 或显式给时长。官方文档里两个参数就是为线上安全设计的：

- `-d / --duration 300`：**到点自动结束**
- `--timeout 300s`：也是自动停止，格式与 `--loop` 一致
- `profiler status`：看「在采哪种 event、已经采了多久」
- `profiler meminfo`：看它自己吃了多少（返回 Prometheus 格式，如 `mem_calltracestorage_kb`）

**💡 解决方案**

```bash
# 1) 线上唯一正确姿势：带时长，到点自己停
profiler start -e alloc --alloc 2m -d 60 -f /tmp/alloc-%t.html

# 2) 确认它是不是还在跑（以及跑了多久）
profiler status
profiler getSamples
profiler meminfo

# 3) 只关心「还活着的对象」时加 --live（排查泄漏专用，官方原话）
profiler start -e alloc --live -d 60 -f /tmp/live.html

# 4) 锁竞争（阈值 10ms 以上的才记，别把微秒级锁都采进来）
profiler start -e lock --lock 10ms -d 30 -f /tmp/lock.html

# 5) 结果太大不好看 → 让 arthas 直接生成给 LLM/grep 用的 Markdown 报告
profiler stop --format md=20 --file /tmp/profile.md
```

| 场景 | event | 关键参数 | 输出 |
|---|---|---|---|
| GC 频繁、怀疑分配热点 | `alloc` | `--alloc 2m`（阈值）、`--live` | 火焰图（`Integer[]` 占 71% 那种） |
| 怀疑锁竞争 | `lock` | `--lock 10ms` | 火焰图 |
| 只想要一段可回溯记录 | 任意 | `-o jfr` + `--chunksize 64m` | `.jfr`（JMC 打开） |
| 结果要进文档/喂模型 | 任意 | `stop --format md=20` | Markdown |

**🧠 记忆锚点**
下次开 `profiler` → **先写 `-d 60` 再敲回车**，收工 `profiler status` 确认已停，`profiler stop` 出图。

**⚠️ 踩坑提醒**
- `alloc` 火焰图看的是「分配量」，不是「存活量」；两者结论可能完全相反，查泄漏要配 `--live` 或 591 的 heap dump。
- `--live` 会在分析结束时触发一次 GC 判定，属于「有代价」的操作。
- `-d` 与 `-f` 同时写时文件名用 `%t`/`%p` 占位，避免多次采样互相覆盖。
- `profiler start` 期间做 `redefine`/`retransform` 会互相干扰，先停采样再改字节码。
- 采样间隔 `-i` 单位是纳秒（默认 10'000'000 = 10ms），写成 `-i 10` 就是 10ns，直接把 CPU 打满——很多人栽在这。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 591：老年代天天涨，可 heap dump 出来「干净得很」——`-dump:live` 先把证据 GC 了

**📍 场景还原**
Stack Overflow 问题 #23393480，提问者（2014）的原话大意：生产上 Old Gen 每天都在涨，想抓 heap dump 分析泄漏；但 VisualVM 在 dump 前会先做一次 Full GC，把老年代清干净了，「in that case, the heap dump would be useless」；换成 `jmap -dump:live,format=b,file=heap.bin` 也一样会触发 Full GC。他问：有没有办法**不触发 Full GC** 就 dump？

**🔍 问题定位**
High vote 的回答（截图里写得最清楚的一条）：`live` 只是在**指定时**才触发 Full GC；不写 `live` 就不会。而 JDK 官方 jcmd 文档对 `GC.heap_dump` 的描述是：

> Impact: High — depends on the Java heap size and content. **Request a full GC unless the `-all` option is specified.**
> `-all`: (Optional) Dump all objects, **including unreachable objects** (BOOLEAN, false)

也就是说：`jcmd PID GC.heap_dump file` 和 `jmap -dump:live` 的默认行为都会**先来一次 Full GC**，那些「已经不可达但还没被回收」的对象会被清掉——而内存泄漏排查里恰恰要看的就是这批「本该被回收却没被回收」和「涨上去的垃圾」。验证手段也在那个回答里：加 `-XX:+PrintGCDetails`，GC 日志会出现明确的一行：

```
[Full GC (Heap Dump Initiated GC) ... ]
```

看到 `(Heap Dump Initiated GC)` 就知道这次 Full GC 是你自己敲的那条命令造成的。

**💡 解决方案**

```bash
# ✗ 会先 Full GC：泄漏的「未回收对象」被清掉，dump 看起来很正常
jmap -dump:live,format=b,file=/dump/a.hprof 1234
jcmd 1234 GC.heap_dump /dump/a.hprof

# ✓ 不触发 Full GC：连 unreachable 对象一起 dump（-all）
jcmd 1234 GC.heap_dump -all /dump/a.hprof
jmap -dump:format=b,file=/dump/a.hprof 1234        # 去掉 live
```

```
     敲命令前的老年代                          两种 dump 的结果差异
  ┌───────────────────────────┐
  │ 存活对象      ████████ 60% │      带 live / 不带 -all：
  │ 待回收垃圾    ▒▒▒▒▒▒▒▒ 35% │         Full GC 先跑一遍 ──► dump 里只剩 60%
  │ 泄漏对象      ▓▓ 5%        │         你看到「很干净」
  └───────────────────────────┘
                                         带 -all：
                                          跳过 Full GC ──► dump 里 100% 都在
                                          代价：文件更大、分析时要自己区分垃圾
```

| 命令 | 会不会先 Full GC | dump 里有什么 | 适用 |
|---|---|---|---|
| `jmap -dump:live,...` | ✅ 会（日志有 `Heap Dump Initiated GC`） | 仅存活对象 | 只想知道「谁活着」、分析结果干净 |
| `jmap -dump:...`（无 live） | ❌ 不会 | 全部对象 | 抓泄漏现场（SO #23393480 的结论） |
| `jcmd GC.heap_dump <file>` | ✅ 会 | 存活对象 | 同上，不推荐用于泄漏现场 |
| `jcmd GC.heap_dump -all <file>` | ❌ 不会 | 全部（含 unreachable） | 泄漏现场首选 |
| `-XX:+HeapDumpBeforeFullGC` | 每次 Full GC 前都 dump | 全量 | 想自动抓「GC 前一刻」，注意磁盘爆炸 |

**🧠 记忆锚点**
下次抓 heap dump 查泄漏 → `jcmd PID GC.heap_dump -all /path/x.hprof`，**看到 GC 日志里 `Heap Dump Initiated GC` 就知道自己把现场 GC 掉了**。

**⚠️ 踩坑提醒**
- 磁盘要留够：dump 文件约等于堆占用（`-all` 可能更大），目标盘没空间会中途失败，且**失败可能只留个半截文件**。
- dump 期间整个过程是 STW 的（官方标 Impact: High），大堆几秒到十几秒，别在高峰敲。
- 写完记得删：以前贴出来的一份 dump 动辄 8~16GB，多次故障后磁盘满导致的「新故障」比原故障更常见。
- `-XX:+HeapDumpBeforeFullGC` 会在**每次** Full GC 前写文件，JDK 不会自动改名，很容易把盘写满；只建议在「GC 频繁、要抓 GC 前现场」的短窗口临时开，抓完立刻关。
- 不同版本的 JDK 工具不能跨版本用（Oracle 文档明确：用某个 JDK 的 jcmd 去诊断另一个版本的 JVM「aren't supported」）；容器里 `jcmd -l` 看不见 docker 内的 JVM，要用 `ps` 找 pid。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 592：Pod 被 OOMKilled，配置了 `HeapDumpOnOutOfMemoryError` 却一个文件都没有

**📍 场景还原**
K8s 里一个 Spring Boot Pod 重启了三次，`kubectl describe pod` 显示 `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`。检查 JVM 参数，明明写了 `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/app/logs/`。可 `/app/logs` 里没有 `java_pid*.hprof`。同事说「配置没生效吧」，于是上 `-XX:+ExitOnOutOfMemoryError`、又加 `-XX:+PrintGCDetails`，还是没文件。

**🔍 问题定位**
两件事叠在一起：

**第一，OOMKilled 不是 JVM 抛的 OOM。** `Exit Code 137 = 128 + 9`，是**内核 cgroup 直接把进程 SIGKILL 了**。JVM 的 `java.lang.OutOfMemoryError` 走的是 Java 层抛出路径，才会触发 `-XX:+HeapDumpOnOutOfMemoryError` 的 dump 钩子；SIGKILL 是进程级处决，**JVM 来不及跑任何回调**（这和之前 Docker 那期「容器里 JVM 按宿主机内存扩堆」是同一个根子：堆上限没按 cgroup limit 设，堆还没到 `-Xmx` 就被 cgroup 砍了）。

**第二，`HeapDumpPath` 写在镜像可写层。** 默认是「current working directory」，给绝对路径也一样——只要不在挂载卷上，Pod 一重建文件就随可写层消失；更糟的是往可写层写几百 MB 会顶爆 nodefs，触发整节点 DiskPressure。

**💡 解决方案**

```yaml
# 关键 JVM 参数 + 挂卷
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=70
      -XX:+HeapDumpOnOutOfMemoryError
      -XX:HeapDumpPath=/dump/java_pid%p.hprof
      -XX:+ExitOnOutOfMemoryError
      -Xlog:gc*:file=/dump/gc-%p.log:time,uptime:filecount=5,filesize=10M
volumeMounts:
  - name: dump
    mountPath: /dump
volumes:
  - name: dump
    persistentVolumeClaim: { claimName: jvm-dump-pvc }
```

```
 两种 OOM 的区别（决定你有没有现场）

 ① JVM OOM（堆内）
    new 大对象 → 回收失败 → 抛 java.lang.OutOfMemoryError
      ├─→ 触发 HeapDumpOnOutOfMemoryError ──► 有 .hprof
      ├─→ 有 Java 堆栈（log 里能找到）
      └─→ ExitOnOutOfMemoryError 会打印并退出（但 dump 已先写）

 ② cgroup OOMKilled（容器外）
    进程 RSS 触到 memory limit → 内核直接 SIGKILL
      ├─→ ✗ 没有 .hprof（钩子根本没执行）
      ├─→ ✗ 没有 Java 堆栈，只有 dmesg / kubelet 事件
      └─→ exit 137，Last State=OOMKilled
```

| 现象 | 根因 | 处置 |
|---|---|---|
| 有 `.hprof` + Java 堆栈 | 真·JVM OOM | 用 MAT / `vmtool heapAnalyze` 分析，按 591 的读法 |
| 无 dump 无栈，exit 137 | cgroup OOMKilled | 查 `MaxRAMPercentage`/`-Xmx` 是否超过 limit 的 75%；查是否堆外（DirectBuffer、metaspace、线程栈）超了 |
| 有 dump 但文件不见了 | 写在容器可写层，Pod 重建即丢 | 挂 PVC；`%p` 区分多副本；定期清理 |
| dump 写了但 OOM 又重启 | dump 期间被 liveness 杀掉 | 加大 `terminationGracePeriodSeconds`，dump 目录所在卷 IO 要快 |

**🧠 记忆锚点**
下次「OOM 了却没有 dump」→ 先看 exit code：**137 = cgroup 杀的，JVM 没机会写 dump**；dump 路径必须挂卷。

**⚠️ 踩坑提醒**
- `%p` 占位符用上，同一目录多副本/多次 OOM 才不会互相覆盖。
- `MaxRAMPercentage=70` 与「容器里 JVM 按宿主机内存算堆」是同一个坑的解药；但堆外内存（DirectByteBuffer、Metaspace、`num_ctx` 大的本地模型加载）不算在堆里，limit 要留余量。
- `-XX:+ExitOnOutOfMemoryError` 是「快点死，别半死不活」，不是「能抓更多现场」——配了它排障数据不会变多。
- 容器里 `jcmd -l` 列不出 docker 内的 JVM 进程（Oracle 文档原话），`kubectl exec` 进去用 `ps` 找 pid。
- 别忘了 `dmesg`/`kubectl describe pod` 才有内核级 OOM 记录，JVM 日志里永远看不到。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 593：半夜出事，早上想看 5 分钟前的现场——JFR 早就在录，只是没人会读

**📍 场景还原**
凌晨 2 点接口雪崩，值班重启了服务。第二天复盘：想知道当时线程卡在哪、锁等了多久、有没有 GC、有没有 SocketRead 超时——全没了。日志里只有零散几行，`jstack` 是重启后的。同事说「下次记得先抓现场」，可下次你不在现场。

**🔍 问题定位**
JFR（Java Flight Recorder）从 JDK 11 起开源随 JDK 发布，官方 jcmd 文档给的 Impact 是 **Low**，`default.jfc` 的描述是「collected with low overhead, so it has minimal impact on performance and can be used with recordings that run continuously」——**它本来就是设计成常开的**。常开之后你就有「过去 N 分钟」的离线录像，不用抓现场。

但「常开」会被几个参数坑成「录了等于没录」：

| 参数 | 文档默认 | 坑 |
|---|---|---|
| `maxsize` | `0`（无上限） | 不设 = 一直涨到磁盘满 |
| `maxage` | `0s`（永久） | 想只留最近 1 小时必须显式写 |
| `disk` | `true` | 写 `false` 时只留内存，进程被 kill 就没了 |
| `dumponexit` | `false` | 不写 `true` 退出时不落盘 |
| `settings` | `default.jfc` | `profile.jfc` 数据更多但开销更大，**只适合短窗口** |

`maxsize`/`maxage` 是**环形**覆盖：录了 3 小时、只留 128MB，你拿到的是最后那一段——这既是它能常开的原因，也是「回去看 2 点那会儿」时发现数据已经被覆盖的原因。

**💡 解决方案**

```bash
# ① 启动参数：常开 + 环形上限 + 退出时落盘（放在 JAVA_TOOL_OPTIONS 里）
-XX:StartFlightRecording:name=app,settings=default.jfc,disk=true,maxsize=256m,maxage=1h,dumponexit=true,filename=/dump/app-%p.jfr

# ② 故障当口：先 dump 再做任何重启动作（JFR 默认低开销，真可以立刻敲）
jcmd 1234 JFR.check                                  # 有几个 recording、在采什么
jcmd 1234 JFR.dump name=app filename=/dump/now-$(date +%s).jfr

# ③ 临时加一段高频采样：profile 档 + 120 秒，只在这个窗口开
jcmd 1234 JFR.start name=hot settings=profile duration=2m filename=/dump/hot.jfr

# ④ 怀疑泄漏：dump 时带上 GC Root 路径（文档提示「会短暂停顿，只在怀疑泄漏时开」）
jcmd 1234 JFR.dump name=app filename=/dump/leak.jfr path-to-gc-root=true

# ⑤ 不装 JMC 也能看
jfr summary /dump/now-1712345678.jfr
jfr print --events jdk.ThreadPark,jdk.SocketRead /dump/now-1712345678.jfr | head -50
```

```
 JFR 常开的时间轴（maxsize=256m / maxage=1h 的环形）

 01:00 ──────── 02:00 ──────── 03:00 ────────►
   [chunk1][chunk2][chunk3][chunk4] □□□□□□□□□
                        ▲               ▲
                    02:00 出事     现在 03:00
                 chunk 还在（1h 内）  继续写会挤掉最早的
                 → 事故当口立刻 JFR.dump，别等复盘
```

**🧠 记忆锚点**
下次想「回溯上周三下午那段」→ JFR 常开（`maxsize` + `maxage` + `dumponexit`），**出事第一反应是 `jcmd PID JFR.dump`，而不是重启**。

**⚠️ 踩坑提醒**
- `-XX:StartFlightRecording` 的 `settings` 默认 `default.jfc`；`profile.jfc` 开销大，官方也建议「use this configuration for short periods of time」。
- `JFR.start` 的 `duration=0s` 表示**永久录**，不加 duration 也会一直录，别以为自己设了时长。
- `maxsize` 不能小于 `JFR.configure` 的 `maxchunksize`，否则启动报错。
- `jcmd JFR.stop filename=` 不给路径时数据会被丢弃（文档原话「the data from the recording is discarded」）。
- 进程被 SIGKILL（OOMKilled，见 592）时 `dumponexit` **同样不会执行**——常开录制的价值就在于「不用等退出」。
- 单位后缀是 `m`/`M`/`g`/`G`，时间用 `s/m/h`，写错会被当非法参数直接报错。

**难度标签**：⭐⭐⭐⭐ 高级

---


---

## 窍门 594：`arthas-boot.jar` 一启动就 `AttachNotSupportedException`，以及热更新的三条硬边界

**📍 场景还原**
三种报错，很多人遇到第一种就放弃了：

```
com.sun.tools.attach.AttachNotSupportedException: Unable to open socket file:
  target process not responding or HotSpot VM not loaded
```

```
error: class redefinition failed: attempted to change the schema (add/remove fields)
```

```
java.lang.ClassFormatError: null
```

**🔍 问题定位**

**① attach 失败。** 官方 FAQ 给的顺序很清楚：先查**当前用户和目标 java 进程是否一致**（「JVM 只能 attach 同样用户下的 java 进程」）；再用 `jstack -l $pid` 测活——「如果进程没有反应，则说明进程可能假死，无法响应 JVM attach 信号。所以同样基于 attach 机制的 Arthas 无法工作，尝试使用 jmap heapdump 后分析」。本质是 attach 要在目标进程的临时目录里建 `hsperfdata`/`.java_pid<pid>` 套接字并对进程发信号，**跨 pid 命名空间或跨用户就注定失败**（容器、k8s、不同 ssh 用户是最常见场景）。

还有两条 FAQ 里的「灵异现象」：
- `Arthas server already bind.` → 之前 attach 过，去 `/proc/$pid/fd` 里 `ls -alh | grep arthas` 看进程是不是还挂着 arthas 的 jar；
- 下载 3.5.x 连上后打印版本是 3.4.x → **旧版本的 arthas 服务还在那个进程里**，先 `stop` 再重新 attach。

**② redefine 的边界。** 官方 redefine 文档的限制：

- 「redefine 的 class **不能修改、添加、删除类的 field 和 method**，包括方法参数、方法名称及返回值」；
- 「正在跑的函数，没有退出不能生效」——官方示例里 `while(true)` 里的 `System.out.println` 改了也不生效（永远在循环里），只有每轮能完整结束的 `run()` 才生效；
- 「`reset` 命令对 `redefine` 的类**无效**」，`redefine` 后的原类**不能恢复**（除非再 redefine 原始字节码）；
- ★「`redefine` 和 `jad`/`watch`/`trace`/`monitor`/`tt` 会冲突……执行完 `redefine` 之后再执行上面提到的命令，则会把 `redefine` 的字节码**重置**」——因为 JDK 的 redefine 和 retransform 是两套机制，**「只有最后修改的会生效」**。

**③ ClassFormatError。** FAQ 说得很直接：通常是**其他字节码工具改过**，与 arthas 的增强不兼容；它点名的例子是 SkyWalking 8.1.0 以下版本无法被 trace/watch（issue #1141），8.1.0+ 才兼容。

**💡 解决方案**

```bash
# 1) attach 前先三查
whoami; ps -o user=,pid=,cmd= -p 1234         # 用户一致吗
jstack -l 1234 | head -5                      # 进程还响应 JVM 信号吗（不响应=假死）
ls -al /proc/1234/fd | grep -i arthas         # 是不是已经有 arthas server 挂着

# 2) 容器/k8s：必须在同一个 pid 命名空间、同一个用户下操作
kubectl exec -it pod/app-0 -- sh -c 'java -jar /opt/arthas/arthas-boot.jar 1'
#   或 docker exec -it <cid> java -jar /opt/arthas/arthas-boot.jar 1
#   不要让 arthas 从宿主机去 attach 容器内的 pid（/tmp/.java_pid* 不在这台机）

# 3) 只改方法体 → 用 retransform；官方推荐 retransform 优先于 redefine
jad --source-only com.example.OrderService > /tmp/OrderService.java
mc /tmp/OrderService.java -d /tmp/classes
#   改完的 .class 只在「方法体」内变化，没动签名，才可能成功
retransform /tmp/classes/com/example/OrderService.class

# 4) 搞完一律收拾干净
reset                 # 还原 Arthas 增强过的类（对 redefine 无效！）
stop                  # 关闭 Arthas 服务端，所有客户端退出
```

```
热更新能力边界（越往下越危险）

 ┌────────────────┬──────────────────────────┬───────────────┬────────────────┐
 │ 能力            │ 约束                      │ 谁生效         │ 复位            │
 ├────────────────┼──────────────────────────┼───────────────┼────────────────┤
 │ watch/trace/tt  │ 只增强，不改逻辑           │ 增强器自身     │ reset / stop    │
 │ retransform     │ 可改方法体，不可加删成员    │ 最后一次       │ retransform 回去 │
 │ redefine        │ 同上 + 不可恢复            │ 最后一次       │ 再 redefine 原始 │
 │ 加/删 field、改签名 │ ✗ 二进制层面做不到        │ ——            │ 只能改代码重启   │
 └────────────────┴──────────────────────────┴───────────────┴────────────────┘
      ▲ 混用 trace 与 redefine：后执行的覆盖先执行的（JDK 两套机制）
```

| 报错 | 根因 | 正解 |
|---|---|---|
| `AttachNotSupportedException ... Unable to open socket file` | 用户不一致 / 进程假死 / 跨命名空间 | 同用户、同 pid 空间；先 `jstack -l` 测活；假死只能 dump 分析 |
| `Arthas server already bind.` | 进程里已有 arthas 服务 | 查 `/proc/$pid/fd`，或直接 `telnet 127.0.0.1 3658` 连上去用 |
| 版本号对不上 | 旧版 arthas 还在 | 旧会话 `stop` 后重连；启动时 `--use-version` 指定 |
| `attempted to change the schema` | 加了字段/方法/改了签名 | 只能改方法体；要加成员只能重启 |
| `ClassFormatError: null` | 被其他 agent 改过字节码 | 查 skywalking/OTel agent 版本兼容矩阵（skywalking ≥ 8.1.0） |
| 改了代码「没生效」 | 方法正在跑（长循环） | 等它跑完，或换 rest 接口触发 |

**🧠 记忆锚点**
下次 attach 不上 → **先 `whoami` 比用户，再 `jstack -l PID` 测活，最后看 `/proc/PID/fd` 有没有 arthas**；热更新的天花板是「只改方法体」，加字段只能重启。

**⚠️ 踩坑提醒**
- 线上热修复是**应急手段**，`redefine` 不落源码、不版本化、重启即消失——改完一定要把补丁回写到仓库并排发布，不然下次发布「修复自己消失了」。
- `redefine` 不可恢复、`reset` 对它无效，操作前先想好回滚字节码从哪来。
- 多 agent 共存（skywalking/OTel/pinpoint）时，任何字节码增强都可能互相破坏，先查兼容矩阵。
- 用完就 `stop`：arthas 自身常驻也有内存与句柄开销；`quit` 只是断开客户端，增强和 tt 缓存都还在。
- `vmtool`/`profiler` 的类也在同一进程里，生产排查尽量安排低峰、限时长、限数量。

**难度标签**：⭐⭐⭐⭐ 高级

---

### 💡 学习建议

本期十条其实是同一套「**不重启的三层取证法**」，建议按层记，而不是按命令记：

```
        症状：接口慢 / 结果不对 / 内存涨 / 半夜崩了
                        │
   ① 要不要看业务路径？  ├─► trace（慢在哪一行）、watch（入参出参）、tt（事后回放）
                        │        └─ 没输出 → -v / sc -d -c / -m / unsafe（586）
   ② 要不要看资源去哪了？├─► profiler 火焰图：cpu(算) / wall(等) / alloc(分配) / lock(锁)
                        │        └─ 容器起不来 → ctimer；忘了停 → 自己变内存大户（590）
   ③ 要不要看堆里有什么？├─► vmtool getInstances（轻量）→ jcmd GC.heap_dump -all（重型）
                        │        └─ -live 会先把泄漏现场 GC 掉（591）；cgroup OOM 根本没 dump（592）
   ④ 事后要回溯？        └─► JFR 常开 + maxsize/maxage + 出事第一反应 JFR.dump（593）
                        │
   ⑤ 工具都上不了？      └─► 先查 attach 三件事 + 热更新三条边界（594）
```

下一步具体建议（动手做，不要只读）：

1. **本地起一个 Spring Boot 服务，把 585 的 `trace` 跑一遍**，重点看「子调用之和 < 入口耗时」这件事——你会第一次看清「日志里的 20ms」和「用户感受到的 600ms」是两回事。接着把 `--skipJDKMethod false` 加上，看树怎么变茂盛。
2. **刻意制造一次 OOM**：`-Xmx256m` + 无限往 list 塞对象，配 `-XX:+HeapDumpOnOutOfMemoryError`，对比 `jcmd GC.heap_dump` 与 `-all` 两次 dump 的**文件大小与 MAT 里的对象数**。这比看十篇「如何分析 dump」有说服力。
3. **把 `-XX:StartFlightRecording:...` 加到你已上线的小项目上**（比如 `java_learning`），设 `maxsize=64m,maxage=30m`，然后 `jcmd PID JFR.check` 看一眼——JFR 是面试里「你怎么排查线上问题」的标准加分项，能说出 `default.jfc` 与 `profile.jfc` 的区别比背命令值钱。
4. **连回前面三期的脉络**：本期 592 的「cgroup OOM ≠ JVM OOM」接的是 Docker 那一期「容器里 JVM 按宿主机 64G 扩堆」；591 的 `jcmd` 接的是第 19 个板块的 `jmap -histo`（那是**看**，这是**取**）；594 的「多个 agent 抢着改字节码」接的是 GraalVM 反射注册和各处「配置不生效」的题型——同一类思维的第三次出现：**问「是谁在读这个配置/写这个字节码」**。
5. 想继续深入的方向：`async-profiler` 的 `--ttsp`（Time-to-Safepoint，看 STW 前摇有多长）、`-F vtable`（megamorphic 虚调用的真实接收者），以及把 JFR 接进 `01_开发社区` 前面板块讲过的 OTel 链路。

---

**来源**：Arthas 官方文档（trace / tt / options / vmtool / redefine / faq / profiler 页，arthas.aliyun.com/doc/；内含 issue #44 attach 影响、#1610 trace Thread 不支持、#1141/1142 skywalking 兼容、#1802 cglib field null、#2128 strict 模式）、掘金（juejin.cn/post/7665212710948175881《Arthas trace 命令怎么用？一行定位最慢那行代码》，2026-07）、博客园（cnblogs.com/eternityz/p/13614848.html《自带火焰图的 Java 性能分析工具 Async-profiler》，CPU/alloc 火焰图实例：replace 占 CPU 最高、Integer[] 占内存 71%）、Stack Overflow #23393480《Can heap dump be created for analyzing memory leak without garbage collection?》（live/-all 与 `Full GC (Heap Dump Initiated GC)` 实证）、GitHub async-profiler issue #253（容器内 perf_event_open 被禁 → itimer）、Oracle JDK 官方文档（jcmd.html：`GC.heap_dump -all`、`JFR.start` 各参数默认值、`jdf` 工具不跨版本；java.html：`-XX:+HeapDumpOnOutOfMemoryError`、`-XX:HeapDumpPath`、`-XX:OnOutOfMemoryError`）。


---
