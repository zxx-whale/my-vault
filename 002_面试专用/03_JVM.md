# JVM

> 共 5 篇 · 整理于 2026-12-28

## 目录

- [[#001. 请描述 JVM 运行时数据区（内存模型），各区域的作用是什么？]]
- [[#002. JVM 如何判断一个对象是否可以被回收？]]
- [[#003. JVM 有哪些垃圾回收算法？各自的优缺点？分代收集是怎么回事？]]
- [[#004. 常见的垃圾收集器有哪些？CMS 和 G1 的区别？各自适用什么场景？]]
- [[#005. 什么是双亲委派模型？为什么需要它？如何打破？]]

---

## 001. 请描述 JVM 运行时数据区（内存模型），各区域的作用是什么？

> **模块**：JVM | **难度**：⭐⭐ | **日期**：2026-09-04

### 📋 题目

请描述 JVM 的运行时数据区（也叫 JVM 内存模型），每个区域分别存放什么内容、由谁负责分配和回收、线程私有还是共享？

---

### ✍️ 参考答案

**一句话本质**：JVM 运行时数据区是 JVM 在执行 Java 程序时，把内存划分成的若干功能区域，各司其职，是理解 GC、内存溢出和并发安全的基础。

#### 整体结构

JDK 8+ 的运行时数据区分为 **5 大区域**（前 3 个为线程私有，后 2 个为线程共享）：

```
┌─────────────────────────────────────────────────┐
│                  线程私有                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ 程序计数器 │  │ 虚拟机栈  │  │ 本地方法栈 │       │
│  └──────────┘  └──────────┘  └──────────┘       │
├─────────────────────────────────────────────────┤
│                  线程共享                         │
│  ┌──────────┐  ┌──────────┐                     │
│  │  堆(Heap) │  │ 方法区    │                     │
│  │           │  │(元空间)   │                     │
│  └──────────┘  └──────────┘                     │
└─────────────────────────────────────────────────┘
```

#### 各区域详解

##### 1. 程序计数器（Program Counter Register）—— 线程私有

| 项目 | 说明 |
|------|------|
| 存什么 | 当前线程所执行的字节码指令的行号（地址） |
| 为什么需要 | 线程切换后能恢复到正确的执行位置 |
| 特点 | 唯一不会发生 OOM 的区域 |
| 生命周期 | 随线程生，随线程灭 |

> **类比**：你正在读一本书，中间被打断，程序计数器就是你夹在书里的那张书签，标记你读到了哪一页。

##### 2. 虚拟机栈（VM Stack）—— 线程私有

| 项目 | 说明 |
|------|------|
| 存什么 | 每个方法的调用 → 创建一个**栈帧**（Stack Frame） |
| 栈帧内容 | 局部变量表、操作数栈、动态链接、方法返回地址 |
| 异常 | 线程请求的栈深度 > 允许最大值 → **StackOverflowError** |
| 异常 | 栈可以动态扩展但无法申请到足够内存 → **OutOfMemoryError** |

> **类比**：方法调用就像往盘子里摞盘子，每调一个方法就摞一个，return 就取走一个。栈溢出 = 盘子摞太高倒了。

**局部变量表**要点：
- 存放方法参数 + 方法体内定义的局部变量
- 基本类型直接存值，引用类型存对象的引用地址（不是对象本身）
- 编译期就能确定大小

##### 3. 本地方法栈（Native Method Stack）—— 线程私有

| 项目 | 说明 |
|------|------|
| 作用 | 与虚拟机栈类似，但服务于 **Native 方法**（如 C/C++ 实现的方法） |
| 典型实现 | HotSpot VM 中与虚拟机栈合二为一 |

##### 4. 堆（Heap）—— 线程共享 ⭐

| 项目 | 说明 |
|------|------|
| 存什么 | **几乎所有对象实例**和数组 |
| 分配者 | 垃圾收集器（GC）的主要工作区域 |
| 分代 | JDK 8+：新生代（Eden + S0/S1）+ 老年代 |
| 异常 | 无法再扩展且无法分配对象 → **OutOfMemoryError: Java heap space** |

**新生代与老年代**：
```
堆内存
├── 新生代 (Young Generation) — 1/3
│   ├── Eden (8/10)   — 新对象优先分配在这里
│   ├── Survivor0 (1/10) — From
│   └── Survivor1 (1/10) — To
└── 老年代 (Old Generation) — 2/3
```

> **类比**：新生代像临时工位，新来的人先坐这里；老员工（长期存活的对象）搬去老工位。

##### 5. 方法区 / 元空间（Method Area / Metaspace）—— 线程共享 ⭐

| 项目 | 说明 |
|------|------|
| 存什么 | 类的元数据、常量池、静态变量、JIT 编译后的代码 |
| JDK 7 之前 | 永久代（PermGen），在 JVM 堆内，容易 OOM |
| JDK 8+ | **元空间（Metaspace）**，使用本地内存（Native Memory），不再受 JVM 堆限制 |
| 异常 | 加载了太多类 → **OutOfMemoryError: Metaspace** |

**常量池**的位置变化（重要考点）：
- JDK 7：字符串常量池从方法区移到了**堆**中
- JDK 8：永久代被元空间替代

#### 关键点

- 程序计数器、虚拟机栈、本地方法栈 → **线程私有**，生命周期与线程一致
- 堆和方法区 → **线程共享**，是 GC 的重点区域
- 堆是对象分配的主要场所，栈是方法执行的场所
- JDK 8+ 元空间使用本地内存，永久代已移除

#### 深入理解

**为什么程序计数器不会 OOM？**
因为它是固定大小的（字节码行号地址），不需要动态扩展，内存大小在编译期就确定了。

**虚拟机栈中的栈帧是什么？**
每次方法调用都会创建一个栈帧，包含：
```
栈帧
├── 局部变量表 — 存方法参数和局部变量
├── 操作数栈   — 方法执行的工作区（临时计算结果）
├── 动态链接   — 指向运行时常量池中该方法的引用
└── 返回地址   — 方法正常/异常退出后回到哪里继续
```

#### 代码示例（验证各区域）

```java
public class MemoryDemo {
    // 静态变量 → 方法区（元空间中）
    private static int staticVar = 10;

    // 常量 → 方法区的运行时常量池
    private static final String CONSTANT = "hello";

    public static void main(String[] args) {
        // 局部变量 reference → 存在虚拟机栈的局部变量表中
        // new Object() → 存在堆中
        Object obj = new Object();

        // 数组对象 → 存在堆中
        int[] arr = new int[10000];

        // 触发 StackOverflowError 示例
        // recursion();  // 无限递归 → 栈溢出
    }

    // 无限递归，演示 StackOverflowError
    static int depth = 0;
    public static void recursion() {
        depth++;
        recursion();
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 对象的引用存在堆中 | 引用（地址）存在**栈**中，对象本体存在**堆**中 | 栈存地址，堆存实体 |
| 方法区就是永久代 | JDK 8+ 方法区由**元空间**实现，永久代已被移除 | 永久代是实现，元空间也是实现 |
| 所有区域都可能发生 OOM | 程序计数器是唯一**不会** OOM 的区域 | 唯一的"净土" |
| 数组存在栈上 | 数组是对象，存在**堆**上 | 数组也是 new 出来的 |
| 虚拟机栈存放对象 | 虚拟机栈存放栈帧（局部变量、操作数等），不存对象 | 栈放方法数据，堆放对象 |

---

### 🔗 关联知识

- **垃圾回收（GC）**：GC 主要回收堆中的对象，理解分代模型是学习 GC 的前提
- **线程安全**：线程私有区域天然线程安全，共享区域（堆）需要同步机制
- **OOM 排查**：不同区域的 OOM 对应不同排查思路（如 `-Xmx` 调堆大小，`-XX:MaxMetaspaceSize` 调元空间）
- **JVM 调优**：调整各区域大小是调优的基础操作（如 `-Xms`、`-Xmx`、`-Xss`）


---

## 002. JVM 如何判断一个对象是否可以被回收？

> **模块**：JVM | **难度**：⭐⭐ | **日期**：2026-09-05

### 📋 题目
JVM 中有哪些方法判断一个对象"已经死亡"、可以被垃圾回收？请详细说明可达性分析的原理，以及 GC Roots 有哪些？如果一个对象被判定为不可达，就一定会被回收吗？

---

### ✍️ 参考答案

**一句话本质**：JVM 通过"可达性分析"从一组活跃的根引用出发，像洪水一样向外搜索，搜不到的对象就是"垃圾"——但这还不是终点，对象还有一次"自救"机会。

#### 1. 引用计数法（Reference Counting）

| 项目 | 说明 |
|------|------|
| 原理 | 每个对象维护一个引用计数器，有人引用就 +1，引用失效就 -1，计数为 0 就回收 |
| 优点 | 实现简单，判断效率高 |
| 致命缺陷 | **无法解决循环引用**问题 |

```java
// 经典循环引用示例 —— 引用计数法无法回收
public class CircularReference {
    public Object instance;
    public static void main(String[] args) {
        CircularReference a = new CircularReference();
        CircularReference b = new CircularReference();
        a.instance = b;  // a 引用 b
        b.instance = a;  // b 引用 a
        a = null;         // 断开 a 的外部引用
        b = null;         // 断开 b 的外部引用
        // 此时 a、b 互相引用但外部已无法访问
        // 引用计数法：a、b 计数都是 1，无法回收 ❌
        // 可达性分析：a、b 都不可达，可以回收 ✅
        System.gc();
    }
}
```

> **Java 没有使用引用计数法**，而是采用可达性分析。Python 同时使用了两种方式（主要用引用计数 + 循环检测补充）。

#### 2. 可达性分析算法（Reachability Analysis）⭐⭐⭐ 核心考点

这是 JVM（HotSpot）实际使用的算法。

**原理**：从一组称为 **GC Roots** 的根对象出发，沿引用链向下搜索。如果某个对象到任意 GC Roots 之间**没有任何引用路径**相连，该对象就是不可达的，可以被回收。

```
GC Roots
  │
  ├──→ ObjA ──→ ObjB ──→ ObjC    ← 可达，存活
  │
  ├──→ ObjD ──→ ObjE              ← 可达，存活
  │
  └── （ObjF 没有任何 GC Root 能到达）  ← 不可达，可回收
```

#### 3. 哪些可以作为 GC Roots？

| GC Root 类型 | 说明 | 示例 |
|-------------|------|------|
| 虚拟机栈（栈帧中的局部变量表）中引用的对象 | 当前正在执行的方法中的局部变量 | `Object obj = new Object();` |
| 方法区中**类静态属性**引用的对象 | `static` 字段引用的对象 | `private static Object instance = new Object();` |
| 方法区中**常量**引用的对象 | `static final` 字段引用的对象 | `private static final String S = "hello";` |
| 本地方法栈中 JNI（Native 方法）引用的对象 | Native 方法持有的引用 | JNI 中传入的 jobject |
| JVM 内部的引用 | 基本数据类型对应的 Class 对象、常驻异常对象（NullPointerException 等）、系统类加载器 | — |
| 被同步锁（`synchronized`）持有的对象 | 正在被锁住的实例 | `synchronized(obj) { ... }` 中的 obj |

> **类比**：GC Roots 就像城市供水的水源地，从水源出发沿水管（引用链）能到达的住户都是"有人住的"，到达不了的水管就是废弃的，可以拆除。

#### 4. 对象被判定不可达 ≠ 立即回收！

这是很多人忽略的细节。一个对象在可达性分析中被判为不可达后，还要经历**两次标记**过程：

```
对象不可达
    │
    ▼
第一次标记 ──→ 检查是否覆写了 finalize()？
    │                    │
    │ 没有覆写           │ 覆写了
    ▼                    ▼
直接回收           放入 F-Queue（低优先级队列）
                       │
                       ▼
              Finalizer 线程执行 finalize()
                       │
              ┌────────┴────────┐
              │                  │
        在 finalize() 中      重新与引用链
        重新建立关联          建立关联
        （自救成功）          （自救失败）
              │                  │
              ▼                  ▼
           移出回收集合       第二次标记 → 真正回收
```

**关键点**：
- `finalize()` 只会被调用**一次**（第二次标记时不再调用）
- 对象可以在 `finalize()` 中把自己赋值给某个类变量或成员变量来"自救"
- **强烈不建议**在 `finalize()` 中写业务逻辑，它执行时间不确定且影响性能
- **JDK 9+ 已标记 `finalize()` 为 `@Deprecated`**，不推荐使用

```java
public class FinalizeDemo {
    public static FinalizeDemo instance = null;

    @Override
    protected void finalize() throws Throwable {
        super.finalize();
        System.out.println("finalize() 被调用了！");
        // 自救：重新建立引用
        instance = this;
    }

    public static void main(String[] args) throws InterruptedException {
        instance = new FinalizeDemo();

        // 第一次自救（成功）
        instance = null;
        System.gc();
        Thread.sleep(500); // finalize 优先级低，等一等
        System.out.println("第一次：" + (instance != null ? "存活" : "已死"));
        // 输出：第一次：存活

        // 第二次自救（失败，finalize 只调一次）
        instance = null;
        System.gc();
        Thread.sleep(500);
        System.out.println("第二次：" + (instance != null ? "存活" : "已死"));
        // 输出：第二次：已死
    }
}
```

#### 关键点
- Java 采用**可达性分析**而非引用计数法来判断对象存活
- GC Roots 是可达性分析的起点，主要包括栈中局部变量、静态属性、常量、JNI 引用等
- 被判定不可达的对象还会经历两次标记，有机会通过 `finalize()` 自救（但只一次）
- `finalize()` 已被废弃，实际开发中不要依赖它

#### 深入理解

**引用计数法 vs 可达性分析，本质区别是什么？**
- 引用计数法是"局部判断"——只看这个对象被几个人引用，不管全局关系
- 可达性分析是"全局判断"——从全局根出发，看这个对象是否在整个引用网络中可达
- 类比：引用计数法像数有多少人给某人打电话；可达性分析像看这个人的社交网络能否连通到"活跃社区"

**四种引用类型（Java 引用强度从强到弱）：**

| 引用类型 | 回收时机 | 用途 |
|---------|---------|------|
| 强引用（Strong） | 永远不回收（除非置 null） | `Object obj = new Object()` |
| 软引用（Soft） | 内存不足时回收 | 缓存（如图片缓存） |
| 弱引用（Weak） | 下次 GC 时一定回收 | `WeakHashMap`、ThreadLocal |
| 虚引用（Phantom） | 随时可能回收，无法通过它获取对象 | 跟踪对象被回收的状态 |

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 引用计数法是 JVM 的实现 | JVM 使用**可达性分析**，引用计数法仅用于理解概念 | Python 用引用计数，Java 不用 |
| 对象不可达就立即回收 | 还有两次标记 + `finalize()` 自救机会 | 不可达 ≠ 立即死亡 |
| `finalize()` 一定会被调用 | 只有在第一次标记时对象覆写了 `finalize()` 且该方法**尚未被调用过**才会执行 | 一次性的"复活赛" |
| 所有对象都需要 GC Roots 才能存活 | 一个对象只要能从**任意一个** GC Root 沿引用链到达即可 | 一棵大树上的一片叶子 |
| static 变量存在栈中 | static 变量存在**方法区**，其引用的对象在堆中 | static 在方法区，不在栈 |

---

### 🔗 关联知识
- **上一题（JVM001 - 运行时数据区）**：GC Roots 中的"虚拟机栈中引用的对象"就来自运行时数据区的虚拟机栈
- **垃圾回收算法**：可达性分析之后，用什么算法回收？→ 标记-清除、复制、标记-整理、分代收集（下一题可展开）
- **四种引用类型**：`WeakReference`、`SoftReference`、`PhantomReference` 在实际项目中的应用（如缓存设计）
- **Finalizer 问题**：`finalize()` 可能导致对象回收延迟甚至 OOM（F-Queue 积压），这是面试追问的常见方向
- **GC Roots 枚举**：JVM 在 GC 时如何高效找到所有 GC Roots？→ 需要 **STW (Stop The World)** + **安全点 (Safepoint)** 机制


---

## 003. JVM 有哪些垃圾回收算法？各自的优缺点？分代收集是怎么回事？

> **模块**：JVM | **难度**：⭐⭐ | **日期**：2026-09-06

### 📋 题目
JVM 中有哪几种经典的垃圾回收算法？请分别说明它们的原理、优缺点，以及它们分别用在什么场景。最后解释一下什么是"分代收集"，为什么 JVM 要把堆分成新生代和老年代？

---

### ✍️ 参考答案

**一句话本质**：GC 算法是"怎么清理垃圾"的策略，不同算法在时间、空间、碎片之间做权衡；分代收集则是"对不同年龄的对象用不同策略"的组合方案。

#### 1. 标记-清除算法（Mark-Sweep）

```
标记阶段：从 GC Roots 出发，标记所有存活对象
清除阶段：遍历堆，回收未被标记的对象

标记前：  [A] [B] [C] [D] [E] [F] [G]
          ✅  ❌  ✅  ❌  ✅  ❌  ✅
标记后：  [A] [ ] [C] [ ] [E] [ ] [G]   ← 清除完毕，产生碎片
```

| 项目 | 说明 |
|------|------|
| 原理 | 先标记所有存活对象，再统一清除未标记的对象 |
| 优点 | 实现简单，不需要额外内存空间 |
| 缺点 | ① **效率不高**（两次遍历）② **产生大量内存碎片**，可能导致后续大对象分配失败提前触发 GC |

> **类比**：像打扫教室——先在每张有人坐的桌子上贴标签，然后把没贴标签的桌子全部搬走。问题是搬走后桌面高低不平（碎片），大件家具放不下。

#### 2. 复制算法（Copying）

```
初始状态：新生代 [Eden] [S0(from)] [S1(to)]
          Eden 有大量短命对象，只有少数存活

复制后：存活对象复制到 S1 → 清空整个 Eden + S0
        S0 与 S1 角色互换

           Eden    S0(from)    S1(to)
存活对象 → 复制到 S1 → 清空 Eden+S0 → 下次 S0 变 to
```

| 项目 | 说明 |
|------|------|
| 原理 | 将内存分为两块，每次只用一块；GC 时把存活对象复制到另一块，然后清空当前块 |
| 优点 | ① **无碎片**（对象内存连续排列）② **效率高**（只需复制存活对象） |
| 缺点 | ① **内存利用率只有 50%**（总有一块空闲）② 存活对象多时复制开销大 |

> **类比**：搬家时把需要的东西搬到新房子，旧房子直接清空。简单高效，但如果东西太多，搬起来很累。

**优化：Eden:S0:S1 = 8:1:1**

新生代中 98% 的对象"朝生夕灭"，所以不需要 1:1 分配。实际只浪费 10% 的空间（Survivor 区），大幅提高内存利用率。

#### 3. 标记-整理算法（Mark-Compact）

```
标记阶段：与标记-清除相同，标记所有存活对象
整理阶段：将所有存活对象向内存一端移动，然后清理边界外的内存

标记前：  [A] [B] [C] [D] [E] [F] [G]
标记后：  [A] [ ] [C] [ ] [E] [ ] [G]
整理后：  [A] [C] [E] [G] [ ] [ ] [ ]   ← 连续排列，无碎片
```

| 项目 | 说明 |
|------|------|
| 原理 | 标记存活对象后，将它们向内存一端移动，然后清理边界以外的内存 |
| 优点 | ① **无碎片** ② **内存利用率 100%** |
| 缺点 | ① **移动对象开销大**（需要更新所有引用）② 移动过程中需要 **STW (Stop The World)** |

> **类比**：图书馆整理书架——先把要保留的书搬到书架前端整齐排列，然后把后面的空位统一处理。费时但结果最整洁。

#### 4. 分代收集算法（Generational Collection）⭐⭐⭐ 核心考点

**这不是一种新算法，而是"组合策略"——根据对象存活周期的不同，对不同区域使用不同算法。**

```
                    堆内存
    ┌───────────────────────────────────┐
    │           新生代 (Young)           │
    │  ┌──────┐  ┌─────┐  ┌─────┐     │
    │  │ Eden │  │ S0  │  │ S1  │     │  ← 复制算法
    │  │(8/10)│  │(1/10)│ │(1/10)│    │
    │  └──────┘  └─────┘  └─────┘     │
    ├───────────────────────────────────┤
    │           老年代 (Old)             │  ← 标记-整理 / 标记-清除
    │                                   │
    └───────────────────────────────────┘
```

**为什么要分代？核心依据：弱分代假说（Weak Generational Hypothesis）**

> 绝大多数对象都是"朝生夕灭"的（如方法中的局部变量），而存活下来的对象往往"越活越久"。

| 区域 | 特点 | 使用算法 | 原因 |
|------|------|---------|------|
| 新生代 | 对象存活率低（< 2%） | **复制算法** | 存活对象少，复制开销小，且无碎片 |
| 老年代 | 对象存活率高 | **标记-整理** 或 **标记-清除** | 存活对象多，复制代价太大 |

**Minor GC / Major GC / Full GC 的区别：**

| GC 类型 | 触发区域 | 触发条件 | 特点 |
|---------|---------|---------|------|
| Minor GC (Young GC) | 新生代 | Eden 区满 | 频率高，速度快（复制算法） |
| Major GC (Old GC) | 老年代 | 老年代空间不足 | 频率低，速度较慢 |
| Full GC | 整个堆 + 方法区 | 多种触发条件 | 最慢，应尽量避免 |

**对象从新生代"晋升"到老年代的过程：**

```
新对象 → Eden 区
         │
    Minor GC 触发
         │
    存活对象 → 复制到 Survivor 区
         │
    每经历一次 Minor GC，年龄 +1
         │
    年龄 ≥ 15（默认阈值） → 晋升到老年代
         │
    或者 Survivor 放不下 → 直接进入老年代
```

```java
// 可通过参数调整晋升阈值
// -XX:MaxTenuringThreshold=15  （默认15，最大15，因为年龄用4 bit存储）
```

#### 代码示例（理解分代收集）

```java
public class GenerationalDemo {
    public static void main(String[] args) {
        // 1. 短命对象 → 新生代 Eden → Minor GC 时被回收
        for (int i = 0; i < 100000; i++) {
            byte[] temp = new byte[1024]; // 每次循环创建，循环结束可回收
        }

        // 2. 长期存活对象 → 经过多次 Minor GC 后晋升老年代
        List<byte[]> longLived = new ArrayList<>();
        for (int i = 0; i < 1000; i++) {
            longLived.add(new byte[1024 * 10]); // 持续被引用，不会被回收
        }

        // 3. 大对象直接进入老年代（跳过新生代）
        // -XX:PretenureSizeThreshold=3145728  （3MB 以上直接进老年代）
        // byte[] huge = new byte[4 * 1024 * 1024]; // 4MB → 直接进老年代
    }
}
```

#### 关键点
- 标记-清除：简单但有碎片，适合老年代的 CMS 收集器
- 复制算法：无碎片、效率高，但浪费空间，适合新生代
- 标记-整理：无碎片、不浪费空间，但移动开销大，适合老年代
- 分代收集：新生代用复制算法，老年代用标记-整理/清除，是 JVM 的默认策略
- 对象晋升路径：Eden → Survivor → 年龄足够 → 老年代

#### 深入理解

**为什么新生代用复制算法而不是标记-清除？**

关键在于存活率。新生代中约 98% 的对象在第一次 GC 时就死了，只需要复制那 2% 的存活对象，速度极快。如果用标记-清除，虽然也只需要标记存活对象，但清除阶段需要遍历整个区域，反而更慢。

**为什么老年代不用复制算法？**

老年代对象存活率高（可能 50%+），如果用复制算法，需要复制大量对象，开销巨大，而且浪费一半空间。标记-整理虽然移动对象有开销，但整体更合理。

**碎片问题的严重性：**

碎片本身不直接报错，但当一个大对象（如大数组）需要连续内存空间时，即使总空闲内存足够，但没有一块连续空间够大，就会提前触发 Full GC 甚至 OOM。这就是为什么老年代需要标记-整理。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 分代收集是一种新算法 | 分代收集是**组合策略**，内部仍使用复制、标记-整理等算法 | 分代 = 分区域 + 不同算法 |
| 所有对象都在新生代产生 | 大对象可以直接进入老年代（`-XX:PretenureSizeThreshold`） | 大对象"跳级" |
| Minor GC 会回收整个堆 | Minor GC **只回收新生代**，老年代不动 | GC 也分区域 |
| 老年代用标记-清除就够了 | 标记-清除有碎片问题，CMS 收集器最终也需要 Full GC 做整理 | 碎片是定时炸弹 |
| Survivor 区有两个是为了双倍空间 | 两个 Survivor 是为了**交替使用**，解决复制算法的空间浪费问题 | S0 和 S1 永远只有一个在用 |

---

### 🔗 关联知识
- **上一题（JVM002 - 可达性分析）**：可达性分析解决"谁是垃圾"，GC 算法解决"怎么清理垃圾"，两者是 GC 的两大核心问题
- **垃圾收集器**：CMS、G1、ZGC 等收集器是这些算法的具体实现，后面会详细展开
- **STW (Stop The World)**：标记-整理和复制算法在移动对象时需要暂停所有用户线程，这是 JVM 调优的核心挑战之一
- **内存分配策略**：TLAB (Thread Local Allocation Buffer)、大对象直接进入老年代、空间分配担保等是分代收集的配套机制


---

## 004. 常见的垃圾收集器有哪些？CMS 和 G1 的区别？各自适用什么场景？

> **模块**：JVM | **难度**：⭐⭐⭐ | **日期**：2026-09-07

### 📋 题目

JDK 中有多种垃圾收集器（Serial、Parallel、CMS、G1、ZGC 等），请回答：

1. 列举 JDK 中主要的垃圾收集器，并说明它们分别工作在哪个内存区域（新生代 / 老年代）。
2. CMS（Concurrent Mark Sweep）的回收过程分为哪几个阶段？它解决了什么问题？又有什么缺陷？
3. G1（Garbage-First）收集器的核心设计理念是什么？它与 CMS 相比有哪些优势？
4. 实际项目中，如何根据场景选择合适的垃圾收集器？

---

### ✍️ 参考答案

**一句话讲透：CMS 追求最短停顿时间但牺牲吞吐量，G1 在两者之间取得平衡并支持可预测的停顿时间，是 JDK 9 之后的默认收集器。**

#### 一、JDK 主要垃圾收集器全景图

| 收集器 | 作用区域 | 算法 | 线程 | 特点 |
|--------|---------|------|------|------|
| **Serial** | 新生代 | 复制 | 单线程 | 简单高效，Client 模式默认 |
| **Serial Old** | 老年代 | 标记-整理 | 单线程 | CMS 的后备方案 |
| **Parallel Scavenge** | 新生代 | 复制 | 多线程 | 追求吞吐量（Throughput） |
| **Parallel Old** | 老年代 | 标记-整理 | 多线程 | JDK 8 默认组合（Parallel Scavenge + Parallel Old） |
| **CMS** | 老年代 | 标记-清除 | 并发 | 追求低停顿（Low Latency） |
| **G1** | 整堆 | 复制 + 标记-整理 | 并发 | 可预测停顿，JDK 9+ 默认 |
| **ZGC** | 整堆 | 染色指针 + 读屏障 | 并发 | 停顿 < 1ms（JDK 15+ 生产就绪） |

#### 二、CMS 收集器详解

CMS 全称 **Concurrent Mark Sweep**，目标是最短回收停顿时间。

##### 回收过程（6 个阶段）

```
初始标记 (STW)  →  并发标记  →  重新标记 (STW)  →  并发清除
   ↓                              ↓
用户线程暂停                  再次短暂暂停，修正并发标记期间的变动
```

| 阶段 | 说明 | 是否 STW |
|------|------|---------|
| ① 初始标记（Initial Mark） | 标记 GC Roots 直接关联的对象，速度极快 | ✅ 是 |
| ② 并发标记（Concurrent Mark） | 从 GC Roots 出发遍历整个对象图，耗时最长但**与用户线程并发** | ❌ 否 |
| ③ 重新标记（Remark） | 修正并发标记期间因用户线程运行而产生变动的对象，使用 **增量更新**（Incremental Update） | ✅ 是 |
| ④ 并发清除（Concurrent Sweep） | 清除不可达对象，**与用户线程并发** | ❌ 否 |

##### CMS 的缺陷

| 缺陷 | 原因 | 后果 |
|------|------|------|
| **CPU 敏感** | 并发阶段占用 CPU 资源 | 可能导致程序吞吐量下降 |
| **浮动垃圾** | 并发清除阶段新产生的垃圾本轮无法回收 | 需预留足够内存，否则触发 Concurrent Mode Failure |
| **内存碎片** | 使用标记-清除算法，不压缩整理 | 可能触发 Full GC（Serial Old 兜底，停顿极长） |
| **Concurrent Mode Failure** | 老年代满了但 GC 还没完成 | 退化为 Serial Old，Stop-The-World 时间暴增 |

#### 三、G1 收集器详解

G1 全称 **Garbage-First**，核心思想：**优先回收垃圾最多的 Region**。

##### 核心设计

1. **Region 化内存布局**：将堆划分为大小相等的 Region（默认 2048 个，每个 1~32MB），每个 Region 动态扮演 Eden、Survivor、Old、Humongous 角色
2. **可预测停顿**：通过 `-XX:MaxGCPauseMillis`（默认 200ms）设置目标停顿时间，G1 自动选择回收价值最高的 Region
3. **Mixed GC**：不限于老年代，可以同时回收新生代和部分老年代 Region

##### G1 回收过程

```
Young GC（每次 Minor GC 扫描所有 Eden/Survivor Region）
    ↓
并发标记 → 初始标记(STW) → 并发标记 → 最终标记(STW) → 筛选回收(STW)
    ↓
Mixed GC（选择回收价值高的 Old Region + 全部 Eden/Survivor）
```

#### 四、CMS vs G1 对比

| 维度 | CMS | G1 |
|------|-----|-----|
| **算法** | 标记-清除（老年代） | 复制 + 标记-整理（整堆 Region 化） |
| **内存碎片** | ❌ 有碎片，可能触发 Full GC | ✅ 无碎片，Region 间复制整理 |
| **停顿可控性** | ❌ 不可预测 | ✅ 可设置目标停顿时间 |
| **内存模型** | 整块连续内存 | Region 化，堆无需连续 |
| **大对象处理** | 直接分配在老年代 | 专用 Humongous Region |
| **适用堆大小** | 中小堆效果好 | 大堆（≥ 6GB）优势明显 |
| **默认 JDK 版本** | JDK 14 移除 | JDK 9+ 默认 |

#### 五、如何选择收集器？

```
┌─ 停顿时间要求？
│   ├─ 不敏感 → Parallel（追求最大吞吐量）
│   ├─ 中等（100~500ms）→ G1（平衡吞吐与停顿）
│   └─ 极低（<10ms）→ ZGC / Shenandoah
│
├─ 堆大小？
│   ├─ < 4GB → Serial / Parallel
│   ├─ 4~8GB → CMS / G1
│   └─ > 8GB → G1 / ZGC
│
└─ JDK 版本？
    ├─ JDK 8 → CMS 或 G1
    ├─ JDK 9~15 → G1
    └─ JDK 15+ → G1（默认）或 ZGC
```

#### 代码示例：JVM 启动参数配置

```bash
# 使用 G1 收集器，目标停顿 200ms
java -XX:+UseG1GC -XX:MaxGCPauseMillis=200 -Xms4g -Xmx4g -jar app.jar

# 使用 ZGC（JDK 15+）
java -XX:+UseZGC -Xms8g -Xmx8g -jar app.jar

# 使用 CMS（JDK 8，JDK 14 已移除）
java -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -Xms4g -Xmx4g -jar app.jar
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| CMS 不会 STW | CMS 有初始标记和重新标记两个 STW 阶段 | 并发不等于完全不停顿，只是**大部分时间**不用停 |
| G1 没有 STW | G1 的最终标记和筛选回收阶段也是 STW | G1 只是**可控**停顿，不是**消除**停顿 |
| G1 只适合大堆 | G1 小堆也能用，但 Region 化的开销在小堆上不划算 | G1 的优势在大堆上才能充分体现 |
| CMS 产生碎片后一定 Full GC | CMS 有 `UseCMSCompactAtFullCollection` 参数可以在 Full GC 时压缩 | 默认不压缩，需手动开启且代价很高 |
| ZGC 完全没有停顿 | ZGC 停顿时间 < 1ms，但仍存在极短暂的 STW | 极短 ≠ 零，只是短到感知不到 |

---

### 🔗 关联知识

- **上一题**：GC 算法（标记-清除、标记-整理、复制）是收集器的理论基础
- **下一题**：类加载机制（双亲委派）和 JVM 调优（GC 日志分析、参数调优）
- **关联 OS**：GC 的 STW 本质是进程内所有线程暂停，与操作系统的线程调度密切相关
- **实际场景**：线上服务 CPU 飙高 → 可能是 GC 频繁触发 → 用 `jstat -gcutil` 观察 → 考虑切换收集器或调整堆大小


---

## 005. 什么是双亲委派模型？为什么需要它？如何打破？

> **模块**：JVM | **难度**：⭐⭐⭐ | **日期**：2026-09-08

### 📋 题目
请解释 JVM 的类加载机制：
1. 什么是双亲委派模型（Parent Delegation Model）？它的加载流程是怎样的？
2. 为什么要设计双亲委派？不使用会有什么问题？
3. 有哪些场景需要打破双亲委派？分别怎么实现？
4. 自定义 ClassLoader 需要注意什么？

---

### ✍️ 参考答案

**一句话本质**：双亲委派是一种类加载的"向上委托"机制——子加载器先让父加载器加载，父加载器加载不了才自己加载，保证 Java 核心类库的安全和唯一性。

#### 一、类加载器层级结构

```
┌──────────────────────────────────────────┐
│  Bootstrap ClassLoader（启动类加载器）       │ ← C++ 实现，加载 rt.jar 等核心类
│  如：java.lang.String, java.util.List     │
├──────────────────────────────────────────┤
│  Extension ClassLoader（扩展类加载器）       │ ← Java 实现，加载 ext 目录下的类
│  JDK 9+ 改名为 Platform ClassLoader        │
├──────────────────────────────────────────┤
│  Application ClassLoader（应用类加载器）     │ ← 加载 classpath 下的类
│  也叫 System ClassLoader                   │
├──────────────────────────────────────────┤
│  Custom ClassLoader（自定义类加载器）        │ ← 用户自己实现
└──────────────────────────────────────────┘
```

#### 二、双亲委派模型的工作流程

```java
// 简化后的 ClassLoader.loadClass() 逻辑
protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
    // 1. 先检查该类是否已经加载过
    Class<?> c = findLoadedClass(name);
    if (c == null) {
        try {
            // 2. 有父加载器，委托父加载器加载
            if (parent != null) {
                c = parent.loadClass(name, false);
            } else {
                // 3. 父加载器为 null，说明到了 Bootstrap，尝试用启动类加载器
                c = findBootstrapClassOrNull(name);
            }
        } catch (ClassNotFoundException e) {
            // 父加载器无法加载
        }
        if (c == null) {
            // 4. 父加载器加载不了，自己尝试加载
            c = findClass(name);
        }
    }
    return c;
}
```

**加载流程图**：

```
应用请求加载 com.example.MyClass
         │
         ▼
ApplicationClassLoader: 我能加载吗？先问爸爸
         │
         ▼
ExtensionClassLoader: 我能加载吗？先问爸爸
         │
         ▼
BootstrapClassLoader: 我看看 rt.jar 里有没有...没有！
         │
         ▼
ExtensionClassLoader: 爸爸没有，我来找...ext 目录里也没有
         │
         ▼
ApplicationClassLoader: 爸爸都没有，我来加载 classpath 下的 com.example.MyClass
```

#### 三、为什么要用双亲委派？

| 原因 | 说明 | 举例 |
|------|------|------|
| **保证核心类安全** | 恶意代码无法伪造 `java.lang.String` | 如果有人写了一个 `java.lang.String`，Bootstrap 加载器会优先加载 rt.jar 里的，自定义的不会被加载 |
| **避免类重复加载** | 同一个类只会被加载一次 | 不同 classloader 加载的同一个类，JVM 视为**不同的类**（类的唯一性 = 全限定名 + 加载器） |
| **保证一致性** | 全局看到的是同一个 `String` | 不会出现两个不同的 `String.class` |

> **类比**：就像公司报销流程——你（自定义）先找主管（Application），主管找经理（Extension），经理找总监（Bootstrap）。只有总监说"我管不了"，才一级级退回来自己处理。

#### 四、哪些场景需要打破双亲委派？

##### 场景1：SPI（Service Provider Interface）机制

```java
// JDBC 驱动加载是经典例子
// 问题：Driver 接口在 rt.jar（Bootstrap 加载），但实现类在 classpath（Application 加载）
// Bootstrap 加载的代码"看不到" Application 类加载器的类

// 解决：Thread Context ClassLoader（线程上下文类加载器）
// JDBC 通过 Thread.currentThread().getContextClassLoader() 获取 ApplicationClassLoader
// 打破了"父加载器无法访问子加载器的类"的限制
```

##### 场景2：Tomcat 的类加载隔离

```
┌─────────────────────────────────────┐
│  Bootstrap / Extension / Application │  ← 公共类（如 Servlet API）
├─────────────────────────────────────┤
│  CommonClassLoader                   │  ← Tomcat 公共类
├─────────────────────────────────────┤
│  WebappClassLoader 1                 │  ← Web 应用 1 的类（相互隔离）
│  WebappClassLoader 2                 │  ← Web 应用 2 的类
└─────────────────────────────────────┘

WebappClassLoader 自己先加载（打破双亲委派），找不到才委托父加载器
目的：不同 Web 应用可以使用同名不同版本的类库
```

##### 场景3：OSGi 模块化热部署

- 每个 Bundle 有独立的 ClassLoader
- Bundle 之间可以形成网状（而非树状）的类加载关系
- 支持运行时动态卸载/替换模块

##### 场景4：热部署（Hot Swap）

- 如 Spring DevTools 使用 `RestartClassLoader` 实现热重启
- 自定义 ClassLoader 重新加载修改后的类

#### 五、实现自定义 ClassLoader

```java
public class MyClassLoader extends ClassLoader {

    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        // 1. 将类名转换为文件路径
        String filePath = name.replace(".", "/") + ".class";
        try {
            // 2. 读取 .class 文件的字节码
            byte[] bytes = loadClassBytes(filePath);
            // 3. 用 defineClass 将字节数组转换为 Class 对象
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException("无法加载类: " + name, e);
        }
    }

    private byte[] loadClassBytes(String filePath) throws IOException {
        // 从自定义路径读取字节码（如加密的 .class 文件）
        try (InputStream is = getClass().getResourceAsStream("/" + filePath)) {
            if (is == null) return null;
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            byte[] buffer = new byte[1024];
            int len;
            while ((len = is.read(buffer)) != -1) {
                baos.write(buffer, 0, len);
            }
            return baos.toByteArray();
        }
    }

    public static void main(String[] args) throws Exception {
        MyClassLoader loader = new MyClassLoader();
        Class<?> clazz = loader.loadClass("com.example.MyClass");
        // 注意：用自定义加载器加载的类和应用类加载器加载的不是同一个类
        System.out.println(clazz.getClassLoader());      // MyClassLoader
        System.out.println(MyClass.class.getClassLoader()); // ApplicationClassLoader
        // 以下结果为 false，因为类加载器不同
        System.out.println(clazz == MyClass.class);      // false
    }
}
```

#### 关键点
- 双亲委派 = 先委托父加载器，加载不了才自己加载
- 核心目的：保证 Java 核心类安全 + 避免重复加载
- SPI、Tomcat、OSGi 是打破双亲委派的三大典型场景
- 类的唯一性由"全限定名 + ClassLoader"共同决定

#### 深入理解

**类加载过程全景（七步）**：

```
加载(Loading) → 验证(Verification) → 准备(Preparation) → 解析(Resolution)
    → 初始化(Initialization) → 使用(Using) → 卸载(Unloading)
```

| 阶段 | 做什么 | 关键点 |
|------|--------|--------|
| 加载 | 读取 .class 文件到方法区，生成 Class 对象 | 可以从 jar、网络、动态生成等 |
| 验证 | 校验字节码格式、语义 | 文件格式、元数据、字节码、符号引用验证 |
| 准备 | 为**类变量**分配内存并设置默认值 | `static int a = 10` 此时 a=0（不是10） |
| 解析 | 将符号引用替换为直接引用 | 如将方法名替换为内存地址 |
| 初始化 | 执行 `<clinit>`（类构造器），赋初始值 | `static int a = 10` 此时 a=10；static 代码块执行 |

**什么时候会触发类的初始化？**
- `new` 实例化、访问/修改静态字段
- 调用静态方法
- 反射调用 `Class.forName()`
- 初始化子类时，父类会先初始化
- 主类（包含 `main()` 的类）会首先初始化

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 双亲委派是强制的规范 | 只是 `loadClass()` 的默认实现，**可以重写** | 是约定不是语法约束 |
| 两个类相同只要类名一样 | 类的唯一性 = 全限定名 + 加载它的 ClassLoader | 不同加载器加载的同名类是不同类 |
| `static` 变量在加载阶段就赋值 | `static` 变量在**准备阶段**赋默认值，**初始化阶段**才赋实际值 | 加载 ≠ 准备 ≠ 初始化 |
| Bootstrap ClassLoader 是 Java 类 | 它是 C++ 实现的，`Class.getClassLoader()` 返回 `null` | 返回 null 说明是 Bootstrap 加载的 |
| 类加载完就执行了 static 代码块 | 类加载是加载到方法区，**初始化阶段**才执行 static 代码块 | 加载是读取，初始化是执行 |

---

### 🔗 关联知识
- **上一题（JVM004 - 垃圾收集器）**：GC 回收的是堆中的对象，而类加载发生在方法区（元空间），理解类加载有助于排查 `Metaspace OOM`
- **Tomcat 类加载**：Tomcat 的 `WebappClassLoader` 优先加载 Web 应用的类，打破双亲委派实现隔离，是面试高频追问点
- **SPI 机制**：JDBC、JNDI 等都使用 SPI，而 SPI 的核心就是通过 `Thread.currentThread().getContextClassLoader()` 打破双亲委派
- **热部署原理**：通过创建新的 ClassLoader 实例加载新版本的类，旧的 ClassLoader 被 GC 回收即可实现热替换
- **JVM 调优**：`-XX:MaxMetaspaceSize` 控制元空间大小，类加载过多可能导致 Metaspace OOM


---
