# Java基础

> 共 27 篇 · 整理于 2026-12-28

## 目录

- [[#001. == / equals / hashCode 三件套：为什么重写 equals 必须重写 hashCode？Integer 缓存为什么卡在 128？]]
- [[#002. 重载 vs 重写：编译期就选好了方法，为什么运行时还能变？接口 vs 抽象类到底怎么选？]]
- [[#003. 异常处理：finally 真的「一定执行」吗？return 和 finally 谁说了算？]]
- [[#004. Java 泛型：类型擦除是什么？为什么 List&lt;String&gt; 和 List&lt;Integer&gt; 运行时是同一个类？]]
- [[#005. String 为什么设计成不可变？`new String("abc")` 创建了几个对象？intern() 池在 JDK 不同版本里有什么区别？]]
- [[#006. Java 异常体系：受检异常与非受检异常的设计取舍，try-with-resources 的原理]]
- [[#007. Java 反射：为什么 Spring 不用 new 也能给你造出对象？getDeclaredMethod 和 getMethod 有什么区别？]]
- [[#008. 注解的本质：@Override 只是"注释"吗？@Retention 和 @Target 在控什么？如何手写一个迷你 @Autowired？]]
- [[#009. 动态代理：JDK 动态代理和 CGLIB 有什么区别？为什么 Spring 的 @Transactional 会"莫名其妙"失效？]]
- [[#011. 综合设计题：只准用 JDK 原生 API，手写一个迷你 IoC 容器 + 事务代理]]
- [[#012. SPI 机制：JDBC 4.0 之后为什么不用写 `Class.forName("com.mysql.jdbc.Driver")` 了？ServiceLoader 的原理是什么？]]
- [[#013. 类初始化顺序：静态变量、静态块、实例块、构造器到底谁先执行？为什么父类先于子类、静态只跑一次？]]
- [[#014. 枚举的本质：enum 是不是语法糖？为什么枚举实现单例被认为是"最安全"的？values() 背后藏了什么方法？]]
- [[#015. 泛型的本质：`List<String>` 和 `List<Integer>` 的 Class 一样吗？类型擦除擦掉了什么、留下了什么？桥接方法是干什么的？]]
- [[#016. 重载 vs 重写的本质：Java 的方法调用是怎么分派的？为什么"编译看左边，运行看右边"？invokevirtual 在方法表里做了什么？]]
- [[#017. 异常体系的本质：checked 和 unchecked 到底在区分什么？finally 里的 return 会发生什么？try-with-resources 帮你做了哪些事？]]
- [[#018. Java 到底是值传递还是引用传递？为什么 swap 交换不了两个 int，却能"改"了 List 的内容？深拷贝和浅拷贝怎么落地？]]
- [[#019. 匿名内部类 vs Lambda：为什么匿名内部类能捕获可变变量，Lambda 却要求 effectively final？这背后是"值快照"还是别的什么？]]
- [[#020. 异常处理的深水区：finally 里的 return 会怎样？try-with-resources 为什么能"压制"异常？checked 异常到底解决了什么问题？]]
- [[#21. 为什么重写 equals 必须重写 hashCode？不重写会发生什么？]]
- [[#22. String 拼接的真相：为什么循环里用 `+` 拼字符串会拖垮性能？编译器到底做了什么？]]
- [[#23. final 关键字的完整语义：修饰类/方法/变量分别在锁什么？为什么匿名内部类和 Lambda 要求 effectively final？final 字段还能保证"安全发布"？]]
- [[#024. 反射的代价：`Method.invoke()` 为什么慢？`setAccessible(true)` 到底放开了什么？为什么说反射能破坏单例又绕过泛型？]]
- [[#025. 序列化（Serializable）的设计与边界：空接口为什么能序列化？`serialVersionUID` 一改为什么就炸？反序列化为什么不走构造器、又是怎么把单例打穿的？]]
- [[#026. Java I/O 体系：字节流和字符流差在哪？为什么读文件会乱码？套一层 Buffered 到底加速了什么？]]
- [[#027. 四种引用：强 / 软 / 弱 / 虚引用分别在什么时候被回收？ThreadLocal 为什么要用弱引用做 key？]]
- [[#28. Integer 自动装箱/拆箱与 IntegerCache：这几行输出什么，为什么？]]

---

## 001. == / equals / hashCode 三件套：为什么重写 equals 必须重写 hashCode？Integer 缓存为什么卡在 128？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-11-23

### 📋 题目

第二轮从 Java 基础重新开始，第一题就把「看起来最简单、实际最多坑」的三件套一次问透。这是校招一面出现率最高的题之一，也是你之前标记过的薄弱点。

**先看代码，说出每一行输出什么、为什么：**

```java
public class EqualityPuzzle {
    public static void main(String[] args) {
        Integer a = 127, b = 127;
        Integer c = 128, d = 128;
        Long    l1 = 127L, l2 = 127L;
        Integer e = 100;
        int     f = 100;

        System.out.println(a == b);          // ①
        System.out.println(c == d);          // ②
        System.out.println(l1 == l2);        // ③
        System.out.println(e == f);          // ④

        String s1 = "abc";
        String s2 = new String("abc");
        String s3 = "ab" + "c";
        String s4 = "ab";
        String s5 = s4 + "c";

        System.out.println(s1 == s2);        // ⑤
        System.out.println(s1 == s3);        // ⑥
        System.out.println(s1 == s5);        // ⑦
        System.out.println(s1 == s5.intern());// ⑧

        Integer g = null;
        int h = g;                           // ⑨ 会怎样？
    }
}
```

**然后回答这 5 问：**

1. `==` 和 `equals` 的本质区别是什么？请分「基本类型 / 引用类型 / 重写后」三个层次说，**为什么说「== 比较地址、equals 比较内容」这句话只说对了一半**？
2. 为什么重写 `equals` **必须**重写 `hashCode`？请**沿着 HashMap 的一次 `get()` 走一遍**，说清只重写 equals 会出什么事。
3. `Integer` 缓存为什么是 `-128 ~ 127`？**上界能改吗、下界能改吗**？
4. `BigDecimal` 判等为什么不能用 `equals`？你 WMS 里比较金额该怎么做？
5. 工程上：`订单状态` 用 `==` 还是 `equals`？为什么枚举用 `==` 反而是对的？

---

### ✍️ 参考答案

**一句话本质**：`==` 比较的是「**两个值在 JVM 里是不是同一个东西**」（基本类型比数值，引用类型比地址）；`equals` 是**一个可被重写的方法**，`Object` 版本也是比地址，只有类自己重写了它，才变成「比内容」。而 `hashCode` 是「内容」在哈希表里的**门牌号**——门牌号不对，`equals` 再对也没人去找你。

#### 一、八行输出（先对答案）

| 序号 | 输出 | 原因 |
|---|---|---|
| ① | `true` | `127` 在 `Integer` 缓存区间内，两次自动装箱拿到**同一个缓存对象** |
| ② | `false` | `128` 超出缓存，`Integer.valueOf(128)` 每次 `new` 一个新对象，地址不同 |
| ③ | `true` | `Long` 也有 `-128~127` 缓存，`127L` 命中缓存 |
| ④ | `true` | 一边是 `Integer` 一边是 `int`，**触发自动拆箱**，变成两个 `int` 比数值 |
| ⑤ | `false` | `s2` 是 `new` 出来的**堆对象**，`s1` 指向**字符串常量池**里的对象 |
| ⑥ | `true` | `"ab" + "c"` 两边都是**编译期常量**，编译器直接折叠成 `"abc"`，与 `s1` 同一个池内对象 |
| ⑦ | `false` | `s4` 是变量，拼接在**运行期**由 `StringBuilder` 完成，结果是一个新对象 |
| ⑧ | `true` | `intern()` 会去常量池找 `"abc"`，找到就返回池里那个（就是 `s1`） |
| ⑨ | **NPE** | `Integer` 为 `null` 时自动拆箱调用 `g.intValue()` → `NullPointerException` |

> ⑨ 是生产事故高发点：`Integer count = map.get(key); if (count > 0)` —— key 不存在返回 `null`，这一行直接炸。正确写法是先判 `null` 或用 `Objects.equals`、`Optional`。

#### 二、`==` vs `equals` 的三个层次

| 场景 | `==` 做什么 | `equals` 做什么 |
|---|---|---|
| 基本类型（`int`/`long`/`double`…） | 比**数值**（注意 `0.1+0.2 != 0.3` 是浮点精度问题，跟 `==` 无关） | **不存在**，基本类型没有方法 |
| 引用类型，类**没重写** `equals` | 比**引用地址**（是否同一个对象） | 继承 `Object.equals`，内部就是 `this == obj`，**一样比地址** |
| 引用类型，类**重写**了 `equals` | 仍然比**引用地址** | 按类自己定义的规则比**内容**（如 `String` 逐字符比、`Integer` 比 `value`） |

所以「`==` 比地址、`equals` 比内容」之所以只对一半：**`equals` 默认也是比地址**，是 `String`、`Integer`、`BigDecimal` 这些类重写了它，你才感觉它「比内容」。面试时补上这句，能立刻区分背题和理解。

`Object.equals` 的源码就一行：

```java
public boolean equals(Object obj) {
    return (this == obj);
}
```

`Integer.equals` 则明确比类型 + 值：

```java
public boolean equals(Object obj) {
    if (obj instanceof Integer) {
        return value == ((Integer)obj).intValue();
    }
    return false;
}
```

→ 所以 `Integer.valueOf(1).equals(Long.valueOf(1L))` 是 **`false`**（类型不同直接返回 false），而 `Integer == Long` 连编译都过不了（incomparable types）。

#### 三、重写 equals 必须重写 hashCode：沿 HashMap.get() 走一遍

`HashMap.get(key)` 是**两步**，不是一步：

```java
// JDK 8 简化版
public V get(Object key) {
    Node<K,V> e;
    return (e = getNode(hash(key), key)) == null ? null : e.value;
}

static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16); // 扰动，让高位也参与定位
}

final Node<K,V> getNode(int hash, Object key) {
    Node<K,V>[] tab = table;
    Node<K,V> first = tab[(tab.length - 1) & hash];   // ① 用 hash 定位到「桶」
    // ② 桶里再逐个比：hash 相等 && (== 或 equals)
    ...
}
```

**第一步只用 `hashCode`，根本不会调用 `equals`。** 所以：

- `hashCode` 不同 → 落到**不同的桶** → 直接判定「不存在」→ `get()` 返回 `null`
- `hashCode` 相同（碰撞）→ 才进入第二步用 `equals` 精确比较

假设你只重写了 `equals`：

```java
class User {
    String id;
    User(String id) { this.id = id; }
    @Override public boolean equals(Object o) {
        return o instanceof User && Objects.equals(id, ((User) o).id);
    }
    // ❌ 忘了 hashCode
}

Map<User, String> map = new HashMap<>();
map.put(new User("U1"), "张三");
System.out.println(map.get(new User("U1"))); // null，明明「相等」却取不到
Set<User> set = new HashSet<>();
set.add(new User("U1"));
set.add(new User("U1"));
System.out.println(set.size());              // 2，集合里出现「重复元素」
```

原因是两个 `User("U1")` 的 `hashCode` 来自 `Object.hashCode()`（与对象地址相关，默认实现通常不同），落到了不同的桶，`equals` 连被调用的机会都没有。

**修正版：**

```java
class User {
    private final String id;
    User(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                          // ① 自反 + 快速短路
        if (o == null || getClass() != o.getClass()) return false; // ② 类型检查（getClass 比 instanceof 更严格，子类不会误判相等）
        User user = (User) o;
        return Objects.equals(id, user.id);                  // ③ 用 Objects.equals 防 null
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);                             // 与 equals 用同一批字段
    }
}
```

**equals 的五条契约**（规范 `Object.equals` 注释里写的，面试能说出来很加分）：

| 契约 | 含义 | 违反的后果 |
|---|---|---|
| 自反性 Reflexive | `x.equals(x)` 必须 `true` | 集合 `contains` 自己都失败 |
| 对称性 Symmetric | `x.equals(y)` 与 `y.equals(x)` 结果一致 | 父子类混用、`ArrayList.containsAll` 行为诡异 |
| 传递性 Transitive | `x=y, y=z` ⇒ `x=z` | 带「近似相等」语义的类（如 `BigDecimal` 风格）会出错 |
| 一致性 Consistent | 字段不变则结果不变 | 放进 `HashSet` 后「消失」 |
| 非空性 | `x.equals(null)` 必须 `false` | 抛 NPE |

**hashCode 契约**只有两条，但很硬：

1. `equals` 相等 ⇒ `hashCode` **必须**相等（这就是必须重写的原因）
2. `equals` 不等 ⇒ `hashCode` **尽量**不等（不强制，但不等能减少碰撞、避免退化成链表）

> 为什么 `Objects.hash(id)` 里用 `31`？因为 `31 * i` 可被编译器/JIT 优化成 `(i << 5) - i`（移位 + 减法比乘法快），31 又是**奇素数**，乘积不容易产生规律性碰撞，且数值不大不易溢出。这属于「经验选择」，不是唯一正确解（`37` 也常见）。

#### 四、Integer 缓存：为什么是 127

`Integer` 自动装箱走的是 `Integer.valueOf(int)`：

```java
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}
```

`IntegerCache` 在类初始化时一次性建好数组：

```java
private static class IntegerCache {
    static final int low = -128;
    static final int high;   // 默认 127，可被 JVM 参数抬高
    static final Integer cache[];
    static {
        int h = 127;
        String integerCacheHighPropValue =
            sun.misc.VM.getSavedProperty("java.lang.Integer.IntegerCache.high");
        if (integerCacheHighPropValue != null) { /* 解析并限制 h 的上限 */ }
        high = h;
        cache = new Integer[(high - low) + 1];
        // 填充 -128..high
    }
}
```

要点：

- **下界 `-128` 写死**，不可配置；**上界可调**，JVM 参数是 `-XX:AutoBoxCacheMax=<n>`（VM 把它塞进系统属性 `java.lang.Integer.IntegerCache.high`，`IntegerCache` 静态块读的正是这个属性），且 `h = Math.min(i, Integer.MAX_VALUE - 129)`，所以上界受数组最大长度限制。
- 设计动机：**小整数是最常用的**（索引、状态码、计数、循环变量），复用缓存能省下大量对象和 GC 压力。
- `Byte` 缓存全部 256 个值；`Short`/`Long` 固定 `-128~127` 且**不可调**；`Character` 缓存 `0~127`；`Boolean` 就 `TRUE/FALSE` 两个；`Double`/`Float` **没有缓存**——所以 `Double d1 = 1.0, d2 = 1.0; d1 == d2` 是 `false`。

**结论（写代码时直接照做）：包装类比较永远用 `equals` 或先拆箱比数值**：

```java
// ❌ 超过 127 就翻车
if (order.getStatus() == anotherOrder.getStatus()) { }

// ✅ 显式拆箱（注意 null）
if (order.getStatus().intValue() == anotherOrder.getStatus().intValue()) { }

// ✅ 或 Objects.equals（天然防 null）
if (Objects.equals(order.getStatus(), anotherOrder.getStatus())) { }
```

还有一个更隐蔽的坑：**三元表达式里的类型提升**

```java
Integer x = null;
Integer y = true ? x : 0;  // 有一个分支是 int，整个表达式被提升为 int → x 拆箱 → NPE
```

#### 五、BigDecimal 判等：`equals` 比的是「值 + 精度」

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");

System.out.println(a.equals(b));       // false —— scale(1) vs scale(2) 不同
System.out.println(a.compareTo(b));    // 0    —— 数值相等
```

`BigDecimal.equals` 的实现要求 `scale` 也相等，所以 `1.0` 和 `1.00` 被判为不同；业务上比较金额必须用 `compareTo(...) == 0`。

顺带两个必踩的坑：

```java
new BigDecimal(0.1);          // ❌ 0.1000000000000000055511151231257827...
new BigDecimal("0.1");        // ✅ 0.1，用 String 构造

a.setScale(2, RoundingMode.HALF_UP); // ✅ 金额除法的舍入必须显式指定，否则除不尽抛 ArithmeticException
new BigDecimal("1").divide(new BigDecimal("3")); // ❌ ArithmeticException: Non-terminating decimal expansion
```

WMS 场景落地：
- 单价、金额字段**全链路用 `BigDecimal`**，DB 用 `decimal(18,4)`（不要 `double`）
- 比较用 `compareTo`，判零用 `compareTo(BigDecimal.ZERO) == 0`（不要 `equals(ZERO)`）
- 序列化记得配置 `ToStringSerializer` 输出字符串，避免前端 `double` 丢精度

#### 六、订单状态：枚举用 `==` 是对的

```java
public enum OrderStatus { CREATED, PAID, SHIPPED, CLOSED }

if (order.getStatus() == OrderStatus.PAID) { }   // ✅ 推荐
```

理由：**枚举实例在 JVM 里天然唯一**（类加载时创建、构造函数私有、反射也造不出新实例），所以 `==` 与 `equals` 完全等价，而 `==` 还额外获得了：

- **编译期类型安全**：写错枚举常量直接编译报错，`equals` 传错类型只是返回 `false`
- **不会 NPE**：`order.getStatus() == null` 安全；`order.getStatus().equals(PAID)` 在 status 为 null 时抛 NPE
- **性能**：一次引用比较，无方法调用

但要注意：如果状态字段是 `String` 或 `Integer`（很多老项目就这么设计），**必须**用 `equals` / `Objects.equals`。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---|---|---|
| `==` 比地址，`equals` 比内容 | `equals` 默认也是比地址，是类重写后才比内容 | 看类有没有重写，不看方法名 |
| 只重写 `equals` 就够了 | 必须同时重写 `hashCode`，否则 HashMap/HashSet 失效 | 门牌号不对，`equals` 连出场机会都没有 |
| `hashCode` 相等就是同一个对象 | 只是落在同一个桶，还要 `equals` 再确认（哈希碰撞） | 同桶 ≠ 同人 |
| `Integer` 缓存是 `-128~127`，不可改 | 下界固定，上界可用 `-XX:AutoBoxCacheMax` 调 | 只管上界，下界焊死 |
| `Double`/`Float` 也有缓存 | 没有缓存，`==` 比较包装类几乎必翻车 | 只有整型家族有 |
| 金额判等用 `equals` | 用 `compareTo == 0`，`equals` 还比 scale | 数值相等 ≠ 表示相同 |
| 字符串比较用 `==` 一定错 | 编译期常量折叠、池内字面量、`intern()` 时可能为 `true` | 「可能对」比「一定错」更危险，一律用 `equals` |
| 枚举也建议用 `equals`（阿里规约感） | 枚举 `==` 更安全更快，是特例 | 唯一实例 + 编译期检查 |

---

### 🔗 关联知识

- **String 不可变性与常量池**：`intern()`、`"a"+"b"` 的编译期折叠，是本题 ⑤~⑧ 的理论基础；再往深走就是「为什么 String 设计成 final」。
- **HashMap 源码（模块 2）**：`hash()` 的扰动 `h ^ (h>>>16)`、`(n-1) & hash` 定位、JDK 8 链表转红黑树，都和本题的 `hashCode` 契约直接相连。
- **JVM 内存与常量池（模块 3）**：字符串常量池在 JDK 7 之后从永久代挪到堆，`intern()` 行为随之变化。
- **Lombok / record**：`@EqualsAndHashCode`、`@Data` 自动生成一对方法；`record` 编译器自动生成基于全部组件的 `equals/hashCode`，理解生成规则才能避免「漏字段」。
- **MySQL 精度（模块 7）**：`BigDecimal` ↔ `decimal` 列的映射，以及 `float/double` 在金额场景的灾难。
- **WMS 实战**：订单状态机、库存数量（`Integer` vs `int` 的空值语义）、金额计算与对账。


---

## 002. 重载 vs 重写：编译期就选好了方法，为什么运行时还能变？接口 vs 抽象类到底怎么选？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-11-24

### 📋 题目

第二轮第二题，把你之前标记的薄弱点「接口 vs 抽象类」往上抬一层：**多态是怎么在字节码层面实现的**。这题一面几乎必问，能答到「静态分派 / 动态分派 / vtable」就拉开差距了。

**先看两段代码，说输出和原因：**

```java
// 代码一
class Printer {
    void print(Object o) { System.out.println("Object"); }
    void print(String s) { System.out.println("String"); }
}
class SubPrinter extends Printer {
    @Override void print(Object o) { System.out.println("Sub-Object"); }
    void print(Integer i)     { System.out.println("Sub-Integer"); }
}

Printer p = new SubPrinter();
Object o = "hello";

p.print(o);        // ①
p.print("hello");  // ②
p.print(null);     // ③
p.print(1);        // ④ 能编译吗？
```

```java
// 代码二
class A {
    String name = "A";
    static String sName() { return "A-static"; }
    String hello() { return "hello " + name(); }
    String name() { return "A"; }
}
class B extends A {
    String name = "B";
    static String sName() { return "B-static"; }
    @Override String name() { return "B"; }
}

A a = new B();
System.out.println(a.name);        // ⑤
System.out.println(a.name());      // ⑥
System.out.println(a.hello());     // ⑦
System.out.println(a.sName());     // ⑧
```

**然后回答这 6 问：**

1. 重载（Overload）和重写（Override）在**什么阶段**决定调用哪个方法？JVM 用哪两条指令区分的？
2. 代码一 ① 和 ② 都调 `print(Object)`/`print(String)`，为什么结果不同？**编译期看的是谁的类型？**
3. 重载解析的三阶段规则是什么？为什么 `p.print(1)` 不会走 `int...` 变长参数？
4. 字段、静态方法、`private` 方法为什么**没有多态**？各自对应的字节码指令是什么？
5. 接口 vs 抽象类：Java 8 加了 `default` 方法后，两者的边界在哪？**你在 WMS 里怎么选？**
6. 一个类同时实现两个接口，两个接口有同名 `default` 方法，怎么解决？

---

### ✍️ 参考答案

**一句话本质**：**重载是「编译器看变量的声明类型」帮你选方法（静态分派），重写是「JVM 看对象的实际类型」在运行时选方法（动态分派）**。所以「方法签名在编译期固定，方法体在运行期才能定」。

#### 一、五问先对答案

| 序号 | 输出 | 原因 |
|---|---|---|
| ① | `Sub-Object` | 编译期按 `p` 的声明类型 `Printer` 选中 `print(Object)`；运行期实际对象是 `SubPrinter`，该方法被重写 → 走子类实现 |
| ② | `String` | 编译期选中 `print(String)`（`String` 比 `Object` 更具体）；`SubPrinter` **没有重写**它，于是执行父类版本 |
| ③ | `String` | `null` 可赋给任何引用类型，编译器选**最具体**的那个 → `print(String)` |
| ④ | **编译错误** | `1` 是 `int`，`Printer` 里没有 `print(int)`，`SubPrinter` 的 `print(Integer)` 对 `Printer` 类型不可见（编译期只看声明类型）；`int` → `Integer` 需要装箱，也没有 `print(Integer)` 在 `Printer` 上 |
| ⑤ | `A` | **字段不参与多态**，字段在编译期就按声明类型绑定（字段是「隐藏」不是「重写」） |
| ⑥ | `B` | 普通实例方法 → 动态分派，看实际类型 |
| ⑦ | `hello B` | `hello()` 在 `A` 里，但其中的 `name()` 调用是 `invokevirtual` → 运行时仍走 `B.name()`。**这就是模板方法模式能生效的原理** |
| ⑧ | `A-static` | **静态方法没有多态**，编译期按声明类型绑定（叫「隐藏」hidden，不叫重写） |

> ⑧ 的坑：`@Override` 写在静态方法上编译不过（`static method cannot override`）。反过来，很多人以为 `B.sName()` 会覆盖 `A.sName()`，其实只是各调各的。

#### 二、静态分派 vs 动态分派

```java
// 编译期就定死：调哪个重载版本，写在字节码里
Printer p = new SubPrinter();
p.print("hello");
// 字节码：invokevirtual Printer.print:(Ljava/lang/String;)V   ← 参数类型已写死
```

| | 重载 Overload | 重写 Override |
|---|---|---|
| 发生位置 | 同一个类（或父子类）中**方法名相同、参数列表不同** | 父子类中**签名完全相同** |
| 决定时机 | **编译期**（静态分派 / static dispatch） | **运行期**（动态分派 / dynamic dispatch） |
| 依据 | 变量的**声明类型** + 实参的**静态类型** | 对象的**实际类型** |
| 能否只改返回值区分 | ❌ 不能，返回值不参与方法签名 | — |
| 典型坑 | `list.remove(1)` 删的是**下标 1**，`list.remove(Integer.valueOf(1))` 删的是**元素 1** | — |

**四条方法调用指令**（`javap -c` 能看到）：

| 指令 | 用于 | 是否多态 |
|---|---|---|
| `invokestatic` | `static` 方法 | ❌ 编译期绑定 |
| `invokespecial` | `private` 方法、构造器、`super.xxx()` | ❌ 编译期绑定 |
| `invokevirtual` | 普通实例方法（类） | ✅ 动态分派 |
| `invokeinterface` | 接口方法 | ✅ 动态分派（多一次查找） |

> 记忆法：**「static / special 是死绑，virtual / interface 是活绑」**。`private` 和 `static` 方法在编译期就被编译成「非虚调用」，所以子类写一个同名方法只是新增了一个方法，跟多态无关。

#### 三、动态分派的底层：vtable 与 itable

- **虚方法表（vtable, virtual method table）**：每个类在**类加载的解析/准备阶段**由 JVM 生成一张方法表，表项指向该类**实际应该执行的方法入口**。子类重写了某方法，就把表里对应槽位替换成子类版本；没重写就沿用父类槽位。
- 调用 `invokevirtual` 时：`对象头 → 类元数据指针 → vtable → 按槽位偏移取方法入口`，**O(1)**，这就是「多态不慢」的原因。
- 接口方法用 **itable（interface method table）**：因为一个类可以实现多个接口，槽位无法像单继承那样线性对齐，所以要先在 itable 里定位到接口，再取槽位，比 vtable 多一次间接寻址。
- JIT 加持：如果某个调用点**只观察到一种实际类型**（单态），C2 会做**内联缓存（inline cache）/ 去虚化（devirtualization）**，直接把方法体内联进来，多态开销几乎归零；观察到多种类型则退化为查表。

**字符串 switch、Lambda 的 `invokedynamic`** 也是同一套思路的延伸（`invokedynamic` 把「选方法」推迟到第一次调用时由 bootstrap 方法决定），面试加分点。

#### 四、重载解析的三个阶段（JLS §15.12.2）

编译器按顺序尝试，**前一阶段找到就不再往下看**：

1. **严格调用**：不允许装箱/拆箱、不允许变长参数（允许基本类型拓宽，如 `int → long`）
2. **宽松调用**：允许装箱/拆箱，仍不允许变长参数
3. **可变参数调用**：允许变长参数

同一个阶段里若有多个候选，选**最具体（most specific）**的那个。

```java
void f(Object o) {}
void f(int... a) {}
void f(Integer i) {}

f(1);  // 阶段①：int→Integer 要装箱，不行；int→Object 要装箱，不行
       // 阶段②：f(Integer) 命中 → 选它，根本轮不到 int...
```

再练两个高频陷阱：

```java
// 陷阱 1：基本类型拓宽优先于装箱
void g(long x) {}
void g(Integer x) {}
g(1);        // long —— 阶段① 就命中（int 自动拓宽），装箱在阶段②

// 陷阱 2：null 引发歧义
void h(String s) {}
void h(Integer i) {}
h(null);     // ❌ 编译错误：reference to h is ambiguous（String 和 Integer 无继承关系，都同样具体）
```

#### 五、接口 vs 抽象类（Java 8 之后的真实边界）

先给结论：**「接口是能力契约（can-do），抽象类是血缘复用（is-a + 骨架）」**。

| 维度 | 接口 interface | 抽象类 abstract class |
|---|---|---|
| 多继承 | ✅ 一个类可实现多个接口 | ❌ 只能继承一个 |
| 成员变量 | 只能是 `public static final` 常量 | 任意（含实例字段、可变状态） |
| 方法 | 抽象方法 + `default` + `static` + `private`(Java 9) | 抽象方法 + 普通方法 + 构造器 |
| 构造器 | ❌ 没有 | ✅ 有（供子类 `super()`） |
| 状态 | ❌ 不能持有实例状态 | ✅ 可以（这正是抽象类的杀手锏） |
| 设计意图 | 定义**能力/协议**，跨不相关的类复用 | 抽取**共性实现**，模板方法、骨架复用 |

Java 8 的 `default` 方法把「接口不能有方法体」这条差距抹掉了大半，但**两条硬边界没变**：

1. **接口不能有实例字段** → 需要保存状态（如模板里的 `count`、`status`）就必须用抽象类
2. **接口不能有构造器** → 需要强制初始化流程的，用抽象类

**怎么选（决策口诀）**：

- 只是「约定行为」→ 接口。比如 `StockHandler { void handle(StockChange c); }`
- 有「公共骨架 + 少量变化点」→ **接口 + 抽象骨架类**，即模板方法模式
- 需要演进：接口加方法会**破坏所有实现类**（除非给 `default`），抽象类加**非抽象**方法则不破坏子类

**WMS 落地（可直接说给面试官）**：

```java
// 1. 契约
public interface StockHandler {
    StockType supportType();          // 支持哪种库存变动
    void handle(StockChange change);  // 统一入口
    default void validate(StockChange c) {   // Java 8 default：通用校验，不强制每个实现重写
        if (c.getQty() == null || c.getQty() <= 0) throw new BizException("数量非法");
    }
}

// 2. 骨架（模板方法）：把「校验 → 加锁 → 变更 → 流水」定死，只留 doHandle 给子类
public abstract class AbstractStockHandler implements StockHandler {
    @Override
    public final void handle(StockChange change) {
        validate(change);            // ⑤ 父类骨架，final 防止子类破坏流程
        lock(change.getSkuId());
        try { doHandle(change); writeFlow(change); }
        finally { unlock(change.getSkuId()); }
    }
    protected abstract void doHandle(StockChange change);      // 变化点
    private void lock(String skuId) { /* 分布式锁 */ }
    private void writeFlow(StockChange c) { /* 库存流水 */ }
}

// 3. 实现：只关心业务差异
@Component
public class SaleOutHandler extends AbstractStockHandler {
    @Override public StockType supportType() { return StockType.SALE_OUT; }
    @Override protected void doHandle(StockChange c) { /* 扣减可用库存 */ }
}
```

这套结构在 JeecgBoot 里同样随处可见：`IService<T>`（接口）+ `ServiceImpl<M, T>`（抽象骨架，实现了 `save/update/remove` 的公共逻辑），你的业务 Service 只继承后者、补自己的方法。

#### 六、default 方法冲突的三条规则

```java
interface Fly { default String move() { return "fly"; } }
interface Swim { default String move() { return "swim"; } }

class Duck implements Fly, Swim {
    @Override public String move() { return "duck"; }        // ✅ 必须重写，否则编译错误
}

class Swan extends Bird implements Fly, Swim {
    @Override public String move() { return Swim.super.move(); } // ✅ 显式指定用哪个
}
```

优先级：**① 类中的方法 > ② 更具体的子接口 > ③ 必须显式 `Interface.super.xxx()`**。若两个接口无继承关系且都提供 `default`，不重写就是编译错误——这是「接口多继承的菱形问题」的显式化处理，编译器不猜。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---|---|---|
| 重载也在运行时决定 | 重载在**编译期**按声明类型定死 | 重载看左边，重写看右边 |
| 子类有更「匹配」的重载就会被调用 | 编译期只看**声明类型**能看见哪些方法 | 声明类型是 `Printer`，`SubPrinter` 的新方法看不见 |
| 字段也能多态 | 字段是**隐藏**，编译期绑定 | 字段看声明类型，方法看实际类型 |
| `static` 方法能被重写 | 只是**隐藏**，且不参与多态 | 静态方法没有 this，谈不上多态 |
| 接口有了 `default` 就等于抽象类 | 接口**仍然不能有实例字段和构造器** | 没状态、没初始化流程 |
| 多态一定靠查表，慢 | vtable 是 O(1)，JIT 还能去虚化内联 | 慢是传说，单态调用和内联一样快 |
| `list.remove(1)` 删元素 1 | 删的是**下标 1**（重载到 `remove(int)`） | 要删元素用 `Integer.valueOf(1)` |
| `@Override` 可以标在静态方法上 | 编译报错 | 静态方法不构成重写 |

---

### 🔗 关联知识

- **设计模式（模块 13）**：模板方法模式就是「父类 `final` 骨架 + 子类 `abstract` 变化点」，本题 ⑦ 的 `hello()` 是它最朴素的形态；策略模式依赖接口多态，代理模式依赖 `invokevirtual` 与字节码生成。
- **JVM（模块 3）**：方法调用指令、vtable/itable 在**类加载的解析阶段**生成；`invokedynamic` 与 Lambda 的 `LambdaMetafactory` 是方法句柄（MethodHandle）的应用。
- **集合框架（模块 2）**：`Collection` / `AbstractList` / `ArrayList` 正是「接口 + 抽象骨架 + 具体实现」三层结构；`List.remove(int)` 与 `remove(Object)` 是重载陷阱的原产地。
- **Java 8 新特性**：`default` 方法让接口可以演进（`Collection.stream()` 就是这么加进去的，没破坏任何老实现类）。
- **WMS 实战**：`IService`/`ServiceImpl` 的接口-骨架组合、库存变动策略（接口 + 抽象类 + `@Component` 自动注入 `List<StockHandler>` 做分发）。
- **上一题（Java基础001）**：`==`/`equals`/`hashCode` 决定「两个对象算不算同一个」，本题决定「同一个方法调用落到哪段代码」，合起来就是 Java 对象模型的两块地基。


---

## 003. 异常处理：finally 真的「一定执行」吗？return 和 finally 谁说了算？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-11-26

### 📋 题目

第二轮第三题，进入异常处理。这题是笔试选择题的常客，也是很多人写代码时埋雷的地方——面试官最爱用「finally 里 return」这种例子考你对字节码执行顺序的真实理解。

**先看代码，说出每段输出什么、为什么：**

```java
// 代码一
static int test1() {
    try {
        return 1;
    } finally {
        System.out.println("finally-1");
    }
}

// 代码二
static int test2() {
    int x = 1;
    try {
        return x;
    } finally {
        x = 2;
        System.out.println("finally-2: x=" + x);
    }
}

// 代码三
static int test3() {
    try {
        return 1;
    } finally {
        return 2;   // 编译器只给 warning，不报错
    }
}

// 代码四
static void test4() {
    try {
        System.exit(0);      // 或者: while(true){}
    } finally {
        System.out.println("finally-4");
    }
}
```

**追问：**
1. `try` 里有 `return`，`finally` 还会执行吗？执行时机在 return 之前还是之后？
2. 代码二为什么返回 1 而不是 2？这说明了什么底层机制？
3. 有哪些情况 finally 真的不执行？
4. `try-with-resources` 是怎么做到不用写 finally 的？它编译后生成了什么代码？

---

### ✍️ 参考答案

**一句话本质：finally 不是「在 return 之后执行」，而是字节码层面「在返回值装载完成之后、真正返回之前」插入执行的——且它无法修改已经定下来的返回值，但可以用自己的 return/异常把整个结果「劫持」。**

#### 关键点

- **finally 几乎总是执行**：正常执行、return、catch 到异常、异常未捕获向上抛——这些路径 finally 都会走。
- **执行时机**：不是「return 之后」，而是字节码层面「在返回值装载完成之后、真正返回之前」插入执行的。
- **返回值在进入 finally 前已固定**：代码二返回 1——`return x` 执行时先把 x 的值 1 复制到操作数栈（局部变量槽），finally 里改 x 只改了局部变量，不影响栈上已暂存的返回值。**基本类型如此，引用类型则是「引用的副本」暂存——所以 finally 里改对象内部状态是能被看到的，但让引用指向新对象无效。**
- **finally 里 return 会吞掉一切**：代码三返回 2。try 的 return 1 还没来得及返回就被 finally 的 return 覆盖；如果 try 里抛了异常，也会被 finally 的 return **悄悄吞掉**（方法正常返回，调用方根本不知道出过异常）——这是最危险的写法，IDE 只给 warning。
- **finally 真的不执行的三种情况**：
  1. `System.exit()` / JVM 崩溃（kill -9、OOM 杀进程）；
  2. 执行到 finally 前线程被 `stop()`（已废弃）或守护线程随 JVM 退出；
  3. finally 本身死循环或又抛出未处理异常（此时 finally 里的逻辑没走完，异常会被 finally 的新异常覆盖/丢失）。
- **try-with-resources**：JDK 7+，资源类实现 `AutoCloseable`，编译器自动生成「在 finally 语义中调用 close()」的代码，且**抑制异常（suppressed exception）机制**保证 close() 抛的异常不会覆盖 try 块的主异常，而是挂在 `getSuppressed()` 上——这是手写 finally 做不到的（手写时 close() 的异常会顶掉 try 里的真异常）。

#### 深入理解

用「海关盖章」类比 try-finally 的 return：

- `try { return x; }` = 你把行李（返回值）**装进集装箱并封箱**；
- `finally` = 出关前海关检查，**能往集装箱外动手脚，但封好的箱子内容改不了**；
- finally 里 `return` = 海关直接把你的整批货换成了自己的货——你的箱子根本出不了关，连「你曾经来过」（异常）的记录都被抹掉。

为什么设计成「返回值先定再执行 finally」？因为 finally 的语义是**清理收尾**，不是改结果。JVM 用字节码把 try 的返回值暂存到栈上，保证 finally 无论做什么清理都不会污染返回值——除非它自己 return 或 throw，那是显式「抢夺控制权」。

字节码视角（代码二反编译后大致结构）：

```
int tmp;                 // 返回值暂存
try {
    tmp = x;             // 把返回值固定下来
} catch (...) { ... }
finally {
    x = 2;               // 改的是局部变量，不是 tmp
}
return tmp;              // 返回的是暂存值 1
```

#### 代码示例（try-with-resources 编译后的样子）

```java
// 你写的
try (FileInputStream fis = new FileInputStream("a.txt")) {
    fis.read();
} catch (IOException e) {
    e.printStackTrace();
}

// 编译器实际生成的等价代码（JDK 7 前后细节略有差异，这是简化版）
FileInputStream fis = new FileInputStream("a.txt");
Throwable primary = null;
try {
    fis.read();
} catch (Throwable t) {
    primary = t;
    throw t;
} finally {
    if (fis != null) {
        if (primary != null) {
            try {
                fis.close();          // close 的异常是次要异常
            } catch (Throwable supp) {
                primary.addSuppressed(supp);  // 挂在主异常上，不丢失
            }
        } else {
            fis.close();              // 正常路径直接关
        }
    }
}
```

对比手写 finally：`finally { fis.close(); }` 里 close() 若抛异常，会**顶掉** try 块里的原始异常，日志里只看到 close 的 NPE/IOE，真凶被吞——这正是 try-with-resources 存在的理由。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| finally 在 return 之后执行，所以来得及改返回值 | 返回值在进入 finally 前已暂存到操作数栈，finally 改局部变量无效 | 改「变量」不等于改「返回值」，除非改的是引用指向的对象内部 |
| finally 一定执行 | System.exit、kill -9、守护线程随 JVM 退出、finally 里死循环时不会执行 | 「一定」只是针对方法正常控制流的 |
| finally 里 return 只是覆盖返回值，没什么大不了 | 它会吞掉 try/catch 的异常，让调用方完全无感知，是最隐蔽的 bug | finally 里永远不要 return，也尽量别 throw |
| try-with-resources 只是不用写 close 而已 | 它还解决了「close 异常覆盖业务异常」的问题（suppressed exception） | 手写 finally 做不到异常不丢失 |

---

### 🔗 关联知识

- **String 不可变 + finally 暂存机制**：代码二里如果 x 是 String，finally 里 `s = "new"` 同样无效——本质都是「栈上暂存的是副本」。
- **多线程**：线程被 `Thread.stop()`（已废弃）中断时 finally 可能不执行，`interrupt()` 才是正确姿势——这是并发模块的伏笔。
- **Spring 事务**：`@Transactional` 的原理就是 try-catch-finally 结构（执行 SQL → 异常回滚 → finally 恢复连接/释放资源），理解 finally 语义对读 Spring 源码有帮助。
- **AOP 的 @Around**：proceed() 前后逻辑相当于 try/finally，`around` 里不调用 proceed 或吞异常，效果类似 finally 里 return——控制权劫持。
- 下一题预告：String 的 + 拼接、StringBuilder 与编译期常量折叠——你已掌握的 String 不可变会在这里升级。


---

## 004. Java 泛型：类型擦除是什么？为什么 List&lt;String&gt; 和 List&lt;Integer&gt; 运行时是同一个类？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-11-27

### 📋 题目

第二轮第四题，进入泛型。这题是区分「会用泛型」和「懂泛型」的分水岭：一面问泛型的本质，二面问擦除带来的限制和通配符设计。答出「编译期检查 + 运行时擦除」只是及格线，能解释下面的代码现象才是加分项。

**先看代码，说出每一行的输出或编译结果、为什么：**

```java
public class GenericPuzzle {
    public static void main(String[] args) {
        // ① 这两行输出什么？
        List<String> list1 = new ArrayList<>();
        List<Integer> list2 = new ArrayList<>();
        System.out.println(list1.getClass() == list2.getClass());

        // ② 这段代码编译能通过吗？运行会怎样？
        List list = new ArrayList<String>();
        list.add(42);            // 加的是 Integer
        String s = (String) list.get(0);   // 会发生什么？

        // ③ 这两个方法能构成重载吗？
        // void print(List<String> list) {...}
        // void print(List<Integer> list) {...}

        // ④ 泛型类里，这两句合法吗？
        // T[] array = new T[10];
        // T obj = new T();
    }
}
```

**追问**：
1. 既然运行时类型信息被擦掉了，`T obj = map.get(key)` 拿出来时为什么不需要强转、也不会 ClassCastException？
2. `<? extends Number>` 和 `<? super Integer>` 分别用在什么场景？（PECS 原则）

---

### ✍️ 参考答案

**一句话本质：Java 泛型是「编译期」的语法糖——编译器用它做类型检查并自动插入强转，编译成字节码后类型参数全部被擦除替换为边界类型（无边界则为 Object），所以运行时不存在 `List<String>` 和 `List<Integer>` 的区别。**

#### 逐段解析

**① 输出 `true`。**
泛型只在编译期存在，编译后 `ArrayList<String>` 和 `ArrayList<Integer>` 都是同一个 `ArrayList` 类。`getClass()` 返回的是运行时的 Class 对象，二者必然相等。JVM 里只有一个 `ArrayList` 的 Class，不会像 C++ 模板那样为每种类型生成一份代码。

**② 编译通过（只有 unchecked 警告），运行到强转时抛 `ClassCastException`。**
`new ArrayList<String>()` 赋给原始类型 `List` 后泛型检查失效；`add(42)` 畅通无阻。泛型规定的 `(String)` 强转是**编译器在调用点自动插入的**（`checkcast` 指令），强转发生在运行时，类型对不上就炸。这正是「泛型擦除 + 调用点插入强转」机制的直接后果——泛型的类型安全只在编译期保证。

**③ 不能构成重载，编译报错「方法签名重复」。**
方法重载的依据是方法签名（方法名 + 参数类型），而擦除后两个方法的参数都是 `List`，签名完全相同。字节码层面根本无法区分这两个方法。这也解释了为什么有些泛型方法重载看似可行实际不行。

**④ 都不合法。**
- `new T[10]`：擦除后 T 是 Object，若允许，往数组里放任何类型编译器都无法阻止，破坏 Java 数组的类型检查机制（数组和泛型一样有协变问题，所以 `List<String>[]` 也不允许）。
- `new T()`：擦除后变成 `new Object()`，语义完全错误。T 可能是接口或没有无参构造的类，编译器无法在编译期生成合法的字节码。

#### 追问 1：为什么 get 出来不用强转？

编译器做了两件事：
1. **在调用点自动插入强转**：`String s = list.get(0)` 编译成 `String s = (String) list.get(0)`，程序员看不到但字节码里有。
2. **编译期类型检查**：保证你塞进 `List<String>` 的只能是 String，所以强转不会失败。

这就是「擦除不是白擦的」——运行时丢掉了类型信息，但编译期检查 + 调用点强转共同维持了类型安全的表象。

#### 追问 2：PECS 原则

- **`<? extends Number>`（生产者 Producer）**：往里读数据用。能安全地当作 Number 读出来，但**不能写入**（编译器不知道具体是 Number 的哪个子类，写什么都可能不匹配）。典型：`int sum(List<? extends Number> list)`。
- **`<? super Integer>`（消费者 Consumer）**：往里写数据用。可以安全地写 Integer 及其子类，但**读出来只能当 Object**。典型：`void fill(List<? super Integer> list)`。
- **口诀**：Producer Extends, Consumer Super。数据从结构里流出（你读它）→ extends；数据流入结构（你写它）→ super。JDK 源码范本：`Collections.copy(List<? super T> dest, List<? extends T> src)`——src 生产数据，dest 消费数据。

#### 深入理解（记忆锚点）

🧠 **类比：泛型是一张「门禁贴纸」**
- 编译期：保安（编译器）看你贴纸上写着「String 专用」，只允许 String 进门——检查全在进门时。
- 运行时：贴纸撕掉了（擦除），大楼里（堆中的对象）根本不知道里面住的是什么类型。
- 调用点强转：出门时保安帮你穿好「String 的工作服」，你感受不到背后有强转。

**为什么这么设计？** 兼容性。2004 年 Java 5 引入泛型时，要求泛型代码能和 Java 1.4 的旧代码（原始类型）无缝互操作，不升级 JVM、不产生新类。C# 选择了「具体化泛型」（运行时保留类型），代价是旧集合无法直接当泛型用。Java 选了擦除，换来平滑迁移——这是工程权衡的经典案例。

**记忆锚点：擦除三句话**——「检查在编译，强转在调用点，运行时都是 Object（或边界类型）」。

#### 代码示例（验证擦除 + 绕过泛型检查）

```java
import java.lang.reflect.*;
import java.util.*;

public class EraseDemo {
    public static void main(String[] args) throws Exception {
        List<String> list = new ArrayList<>();
        list.add("hello");

        // 反射绕过编译期检查：往 List<String> 里塞 Integer
        Method add = List.class.getMethod("add", Object.class);
        add.invoke(list, 42);   // 运行时没有任何拦截！

        System.out.println(list);   // [hello, 42] —— 泛型只防君子不防反射

        // 查看泛型类的实际参数类型
        Map<String, Integer> map = new HashMap<>();
        // 运行时"擦除"了，但签名信息藏在字节码的常量池/signature 属性里：
        for (TypeVariable<?> tv : HashMap.class.getTypeParameters()) {
            System.out.println(tv.getName());  // K、V —— 只是类型变量名，不是实际类型
        }
    }
}
```

> 注意一个细节：**方法签名中的泛型信息（signature 属性）其实会保留在 class 文件里**，所以反射可以通过 `getGenericReturnType()` 拿到 `List<String>` 这种声明信息——框架（如 Jackson、MyBatis）正是靠这个做泛型反序列化的。擦除的是「运行时对象」的类型实参，不是「编译期声明」。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 「泛型在运行时也有效，List\<String\> 里真只能存 String」 | 只在编译期有效，反射可以塞进任意类型 | 泛型防的是程序员笔误，不是运行时攻击 |
| 「擦除后什么都查不到了」 | 方法签名（signature 属性）保留了声明时的泛型信息 | 擦除运行时类型实参，保留编译期声明 |
| 「泛型集合比非泛型快」 | 没有性能差别，只是编译期检查 + 自动强转 | 泛型是安全特性，不是性能特性 |
| 「print(List\<String\>) 和 print(List\<Integer\>) 能重载」 | 擦除后签名相同，编译报错 | 重载看擦除后的签名 |
| 「T 和 Object 一样，随便 new」 | T 只是类型变量，运行时不存在，不能 new T()/new T[] | T 是编译期的「占位符」，不是真实类型 |

---

### 🔗 关联知识

- **与 001 的呼应**：Integer 缓存也是「编译期/运行时」边界的例子——`Integer.valueOf` 在运行期才命中缓存，而泛型检查全部发生在编译期。建立「编译期做了什么 / 运行时做了什么」的分界意识，是 Java 基础的主线。
- **数组协变 vs 泛型不变**：`Object[] arr = new String[1]` 编译通过但运行时 ArrayStoreException；`List<Object> list = new ArrayList<String>()` 直接编译报错。数组运行时检查（牺牲安全换灵活），泛型编译期检查（牺牲灵活换安全）——面试常把两者放一起考。
- **延伸到框架**：Spring 的 `ResolvableType`、Jackson 的 `TypeReference<T>`、MyBatis 的 `ResultMap` 泛型解析，都依赖「signature 属性保留声明泛型」这一机制，是理解框架源码的前置知识。
- **下一题预告方向**：Java 基础模块还剩 2 题，将向 String 与 final 关键字、以及实际编码场景推进。


---

## 005. String 为什么设计成不可变？`new String("abc")` 创建了几个对象？intern() 池在 JDK 不同版本里有什么区别？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-11-29

### 📋 题目

第二轮 Java 基础收官题。String 不可变是你的相对强项，但这题往深处打：一面问「为什么不可变」你能答，二面追问「字符串常量池到底存在哪、`intern()` 在 JDK 7 前后行为为什么变了」才能拉开差距。同时这也是从 Java 基础过渡到 JVM（字符串常量池的位置演变）和集合框架（hashCode 一致性）的桥梁题。

**先看代码，说出每一行输出什么、为什么：**

```java
public class StringPuzzle {
    public static void main(String[] args) {
        // ① 这三行输出什么？
        String s1 = "abc";
        String s2 = "abc";
        String s3 = new String("abc");
        System.out.println(s1 == s2);
        System.out.println(s1 == s3);
        System.out.println(s1 == s3.intern());

        // ② 这段代码在 JDK 6 和 JDK 7+ 中分别输出什么？
        String s = new String("ja") + new String("va");
        String s5 = s.intern();
        String s6 = "java";
        System.out.println(s5 == s);

        // ③ 拼接 1 万次字符串，哪种写法慢几百倍？
        // String result = "";
        // for (int i = 0; i < 10000; i++) result += i;

        // ④ String 被设计成 final 类，为什么？
    }
}
```

**追问**：
1. String 设计成不可变，具体带来了哪些好处？（至少说出 3 点，其中一点要涉及安全性）
2. 字符串常量池在 JDK 6、JDK 7、JDK 8 中分别位于内存的哪个区域？为什么要移动？

---

### ✍️ 参考答案

**一句话本质：String 不可变不是「帮你少写 bug」的顺手设计，而是字符串常量池、hashCode 缓存、安全性三者共同依赖的前提——把 final、私有字段、不暴露修改方法这三件事做到位，才能让一个 String 实例被全局安全共享。**

#### 逐段解析

**① 输出 `true`、`false`、`true`。**
- `s1 == s2` 为 true：字面量 `"abc"` 首次出现时被放入字符串常量池，`s2` 复用池中同一个对象（编译期常量折叠，两个引用指向池里唯一实例）。
- `s1 == s3` 为 false：`new String("abc")` 在**堆**中新建了一个对象（如果池里没有 "abc"，这句还会先在池里创建一个——所以经典答案「创建 1 个或 2 个对象」：池里已有则 1 个，没有则 2 个。注意 JDK 7+ 池在堆里，但「new 出来的对象和池里的字面量是两个不同对象」这个结论不变）。
- `s1 == s3.intern()` 为 true：`intern()` 返回的是池中的引用，s3 在堆里那个对象本身不入池（池里已有 "abc"），所以返回的就是 s1 指向的那个。

**② JDK 7+ 输出 `true`，JDK 6 输出 `false`。这是本题最能拉开差距的点。**
- `"ja"`、`"va"` 先入池；`new String("ja") + new String("va")` 的拼接在编译期无法折叠（不是编译期常量），实际走 `StringBuilder`，结果是**堆里的一个新对象**，池里此时**没有** "java"。
- `s.intern()`：JDK 7+ 的池在堆中，且行为改为——池里没有时，**把堆里这个对象的引用存入池**（不再复制一份）。所以返回的引用就是 s 自己，`s5 == s` 为 true。注意：`new StringBuilder().append("ja").append("va").toString()` 的结果入池了，后续字面量 `"java"` 反而复用它，所以 `s6 == s` 也为 true。
- JDK 6 的池在永久代（PermGen），intern 遇到池里没有的字符串会把堆对象**复制**一份到永久代再返回那个副本的引用，副本 ≠ s，所以输出 false。

**③ `+=` 慢几百倍，因为 String 不可变导致每次拼接都要新建对象。**
`result += i` 编译后等价于 `result = new StringBuilder(result).append(i).toString()`——循环 1 万次就创建 1 万个 StringBuilder 和 1 万个中间 String（旧值全部变成垃圾）。正确写法是循环外建一个 `StringBuilder`，循环内只 `append`。这也是「不可变有代价」的直接体现：不可变换来共享安全，代价是修改操作必须复制。单线程用 `StringBuilder`，多线程用 `StringBuffer`（方法加 synchronized，性能低）。

**④ String 是 final 类，防止被继承破坏不可变性。**
如果不许继承但允许子类化，恶意子类可以重写方法在「不可变」的表象下改变行为（例如子类重写 `equals`/内容访问方法，破坏哈希一致性），所有依赖 String 不可变的安全机制（见追问 1）都会失效。final 类 + 私有 final 字段 + 不暴露任何修改方法，三件套缺一不可，这才是「不可变类」的完整配方——面试官问「怎么设计一个不可变类」时按这三条答。

#### 追问 1：不可变的好处（答 3 点以上）

1. **字符串常量池的前提**：池要求同一字面量全局唯一共享，如果 String 可变，一个引用改了内容，所有指向它的代码全部遭殃。不可变让「共享」变得零成本零风险。
2. **hashCode 缓存**：String 的 hash 在第一次调用 `hashCode()` 时计算并缓存在字段里（源码中 `private int hash;` 默认 0，计算后缓存），后续直接返回。可变的话缓存就失效了。这直接关系到 HashMap 的性能——String 是使用频率最高的 key。
3. **安全性**：String 大量用于文件路径、类名、网络连接参数、数据库连接 URL。如果可变，方法 A 校验完路径后，另一个线程把 String 改成别的路径，就能绕过安全检查（TOCTOU 问题）。不可变从根本上杜绝这种竞态。
4. **线程安全**：不可变对象天然线程安全，可以被无锁共享。
5. **类加载安全**：类名以 String 表示，不可变保证类加载器解析的名字不会被中途篡改。

#### 追问 2：常量池的位置演变

| 版本 | 位置 | 原因 |
|------|------|------|
| JDK 6 及以前 | 永久代（PermGen） | 永久代大小固定（-XX:MaxPermSize），大量 intern 容易 OOM |
| JDK 7 | 堆（Heap） | 永久代即将废弃的前奏；放堆里能被 GC 回收，也改变了 intern 的复制语义（见 ②） |
| JDK 8 | 堆（PermGen 被元空间 Metaspace 取代，但字符串池**不在**元空间，在堆里） | 常见误区：以为常量池跟着进了元空间——没有，运行时常量池的字符串部分在 JDK 7 就已移到堆 |

#### 深入理解（记忆锚点）

🧠 **类比：String 是「印刷品」不是「白板」**
- 白板（StringBuilder）：谁都能擦了重写，共享给别人就危险，所以只能自己留着用。
- 印刷品（String）：印出来就改不了，可以放心贴满整个大楼（常量池共享）、放心塞进合同（HashMap key）、放心交给保安核对（安全校验）。
- 想改内容？印刷厂重新印一份（new 一个新 String）——这就是 `+` 拼接慢、要用 StringBuilder 的原因。

**记忆锚点三句**：「不可变是池、hash 缓存、安全三者的前提」；「intern 在 JDK 7 从复制改存引用」；「常量池在 JDK 7 就进了堆，JDK 8 没进元空间」。

#### 代码示例（验证 ② 和 hash 缓存）

```java
public class StringDemo {
    public static void main(String[] args) {
        // 验证 ②：JDK 7+ 下 intern 存引用而非复制
        String s = new String("he") + new String("llo"); // 堆中新对象，池里没有 "hello"
        String interned = s.intern();   // 把堆对象的引用存入池，返回同一引用
        System.out.println(interned == s);      // true
        System.out.println("hello" == s);       // true：字面量复用了刚入池的引用

        // 反证：如果池里已经有 "hello"，行为就不同了
        String s2 = new String("world");        // 池里已有 "world"（字面量在编译期就入池）
        System.out.println(s2.intern() == s2);  // false：intern 返回池中原有的那个

        // hash 缓存的痕迹：String.hashCode 是缓存后重算的
        String str = "compute";
        System.out.println(str.hashCode() == str.hashCode()); // true，第二次命中缓存
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 「常量池在元空间（JDK 8+）」 | JDK 7 起字符串常量池就在堆里，元空间只放类的元数据 | 元空间 ≠ 常量池的新家 |
| 「new String("abc") 一定创建 2 个对象」 | 池里已有 "abc" 时只创建 1 个堆对象 | 「字面量入池」看池里有没有 |
| 「intern 在所有版本行为一样」 | JDK 6 复制到永久代返回副本，JDK 7+ 堆内直接存引用 | ② 那道题的本质 |
| 「String 不可变所以 StringBuilder 也线程安全」 | StringBuilder 可变且不加锁，单线程专用；多线程用 StringBuffer | 不可变 ≠ 有缓冲的可变类 |
| 「拼接慢是因为 == 比较」 | 慢在每次 + 都 new StringBuilder + 新 String + 大量垃圾 | 不可变的代价是修改要复制 |

---

### 🔗 关联知识

- **与 001 的呼应**：String 的 hashCode 缓存直接依赖「不可变」——这和 Integer 缓存一样，都是「用缓存换性能，前提是对象内容稳定」。HashMap 源码里 `hash` 扰动函数处理的就是 String 这类高频 key。
- **通往 JVM 模块**：常量池从永久代到堆的迁移，本质是「永久代被元空间取代」这场内存结构改革的组成部分——JVM 模块会专门讲永久代为什么被废弃。
- **通往 Java 集合框架**：HashMap 的 key 用 String 最合适（不可变 → hash 稳定 → 不会出现「put 后改 key 导致 get 不到」的经典 bug），下一模块第一题就会用到这个结论。
- **不可变类设计模式**：String 是不可变类的范本，面试常延伸问「让你设计一个不可变类怎么做」（final 类、final 私有字段、不暴露 setter、可变字段防御性拷贝）。下一轮进入多线程时，不可变对象是并发安全的基石之一。


---

## 006. Java 异常体系：受检异常与非受检异常的设计取舍，try-with-resources 的原理

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-11-29

### 📋 题目

Java 的异常体系是怎样的？受检异常（Checked Exception）和非受检异常（Unchecked Exception）有什么区别？Java 为什么要这样设计？另外，try-with-resources 是如何保证资源一定被关闭的？

---

### ✍️ 参考答案

**一句话讲透本质**：异常体系的分叉点在 `Throwable`——设计者的意图是"可恢复的错误用异常逼你处理，不可恢复的错误让它直接崩溃"；而 try-with-resources 本质是**编译器帮你生成的 finally + close() 代码**。

#### 关键点

**1. 异常体系结构**

```
Throwable
├── Error（非受检，JVM 级严重错误，程序不应捕获）
│   └── OutOfMemoryError、StackOverflowError、NoClassDefFoundError
└── Exception
    ├── RuntimeException（非受检）
    │   └── NullPointerException、IndexOutOfBoundsException、
    │       ClassCastException、IllegalArgumentException
    └── 其他 Exception（受检）
        └── IOException、SQLException、InterruptedException、ClassNotFoundException
```

**2. 受检 vs 非受检的设计哲学**

| 维度 | 受检异常 | 非受检异常 |
|------|---------|-----------|
| 编译器约束 | 必须 try-catch 或 throws 声明，否则编译不过 | 无强制 |
| 设计意图 | **可预料的、可恢复的**外部故障（文件不存在、网络断开） | **编程 bug**（空指针、越界），修代码而不是 catch |
| 典型例子 | IOException、SQLException | NPE、IllegalStateException |
| 处理方式 | 恢复/降级/向调用方传播 | 修复代码逻辑 |

为什么这么设计？想象读文件的场景：文件可能被别人删掉，这是调用方无法通过"写对代码"避免的外部世界的不确定性，所以编译器强制你面对它。而 `list.get(10)` 抛越界异常，是因为你的代码写错了——catch 它没有意义，正确做法是改代码。**一句话：受检异常是"环境的问题"，非受检异常是"你的问题"。**

**3. try-with-resources 原理（JDK 7+）**

编译器会把这段代码：

```java
try (FileInputStream fis = new FileInputStream("a.txt")) {
    fis.read();
}
```

编译成等价于：

```java
FileInputStream fis = new FileInputStream("a.txt");
Throwable primary = null;
try {
    fis.read();
} catch (Throwable t) {
    primary = t;
    throw t;
} finally {
    if (fis != null) {
        if (primary != null) {
            try {
                fis.close();          // 关闭时若再抛异常
            } catch (Throwable sup) {
                primary.addSuppressed(sup);  // 记为"被抑制的异常"，不吞掉主异常
            }
        } else {
            fis.close();
        }
    }
}
```

两个核心机制：
- **编译器语法糖**：自动生成 finally + close() 调用，资源必须在括号内声明且实现 `AutoCloseable` 接口
- **异常抑制（Suppressed Exception）**：业务代码和 close() 都抛异常时，close() 的异常不会覆盖主异常，而是通过 `addSuppressed()` 挂在主异常上，排查问题时两个都能看到——这是手写 finally 做不到的

#### 深入理解

类比：受检异常像快递员强制要求你**签收每个包裹**（必须处理才能继续）；非受检异常像你把脚趾踢到桌角——疼是你自己走路不看路造成的，解决方法是下次看路，而不是给桌角戴护具。

手写 finally 关流的三大痛点，try-with-resources 全部解决：
1. 忘写 close() → 资源泄漏
2. close() 之前的 return/catch 分支漏掉 → 部分路径泄漏
3. 业务异常被 close() 的异常覆盖 → 排查方向错误

#### 代码示例

```java
// 自定义资源：实现 AutoCloseable 即可用 try-with-resources
class DbConnection implements AutoCloseable {
    DbConnection() { System.out.println("连接已建立"); }
    void query() { System.out.println("执行查询"); }
    @Override
    public void close() { System.out.println("连接已关闭"); }
}

public class Demo {
    public static void main(String[] args) {
        // 多个资源用分号隔开，关闭顺序与声明顺序相反（后进先出，类似栈）
        try (DbConnection conn = new DbConnection()) {
            conn.query();
        }  // 无论是否抛异常，close() 都会被编译器生成的代码调用
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| catch 住所有异常就是"健壮" | catch 住 NPE 这类 bug 异常只会掩盖问题 | 处理环境故障，修复编程 bug |
| Error 也是异常，catch 一下更安全 | Error 是 JVM 级致命错误，catch 了也无从恢复 | OOM 时你连分配 catch 块对象都困难 |
| try-with-resources 是运行时机制 | 它是编译器语法糖，class 文件里就是 finally + close() | 反编译一看便知 |
| close() 抛异常会覆盖业务异常 | 主异常保留，close 异常被 addSuppressed 抑制 | getSuppressed() 能取出来 |

---

### 🔗 关联知识

- **finally 的执行时机**：finally 中 return 会"吞掉" try/catch 的返回值和异常，这是 try-with-resources 之前的经典坑
- **Spring 事务回滚**：Spring 默认只对 RuntimeException 和 Error 回滚，受检异常默认提交——与异常体系的设计哲学一脉相承（RuntimeException = 编程错误 = 数据已不可信）
- **Lambda 与函数式接口**：`Callable.call()` throws Exception vs `Supplier.get()` 不抛受检异常，受检异常会限制你在流/函数式 API 中的使用
- 关联面试题：finally 和 return 的执行顺序、throw 和 throws 的区别、自定义业务异常该继承哪个类（答 RuntimeException）


---

## 007. Java 反射：为什么 Spring 不用 new 也能给你造出对象？getDeclaredMethod 和 getMethod 有什么区别？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-11-30

### 📋 题目

什么是反射（Reflection）？它是如何在运行时获取类的信息并创建对象、调用方法的？请回答：
1. 获取 Class 对象有哪几种方式，哪种最好？
2. `getMethod()` 和 `getDeclaredMethod()` 的区别是什么？拿私有方法后为什么还要 `setAccessible(true)`？
3. 反射的性能开销在哪里？框架（如 Spring、MyBatis）是怎么缓解这个问题的？

---

### ✍️ 参考答案

**一句话讲透本质**：正常调用是「编译期就定好了方法表偏移量」，反射是把这些决定**推迟到运行时**——把类的元数据（字节码中的 constant pool / 方法表）当成一张运行时可查询的"户口表"来查。它是所有框架魔法的基石：Spring 的 IoC、MyBatis 的 Mapper 代理、Jackson 的 JSON 序列化，底层都是反射。

#### 关键点

**1. 获取 Class 对象的三种方式**

```java
// 方式一：类名.class —— 编译期确定，最安全最快，不触发初始化
Class<Demo> c1 = Demo.class;

// 方式二：对象.getClass() —— 运行时拿到，类型已经是实际子类
Class<?> c2 = demo.getClass();

// 方式三：Class.forName("全限定名") —— 最灵活，字符串来自配置文件
// ⚠️ 默认会触发类的静态初始化（执行 static 块）
Class<?> c3 = Class.forName("com.example.Demo");
```

选型口诀：**编译期知道类用 `.class`，运行期才知道类名（配置文件、数据库里存的字符串）用 `forName`**。JDBC 那句 `Class.forName("com.mysql.jdbc.Driver")` 就是因为驱动类名是写在配置里的，编译期根本不知道。

**2. getMethod vs getDeclaredMethod**

| | `getMethod()` | `getDeclaredMethod()` |
|---|---|---|
| 范围 | 所有 **public** 方法（含继承的、含接口 default 方法） | **本类声明的**所有方法（含 private），**不含继承的** |
| 能拿私有？ | 不能 | 能，但拿到后默认调用会抛 `IllegalAccessException` |

拿私有方法后必须 `setAccessible(true)`：这一步关掉的是 Java 的**访问检查**（JVM 层的 access check），绕过 public/private 修饰符的限制。注意两个细节：
- `setAccessible(true)` ≠ 只有 private 需要，package-private 类里的方法跨包调用也需要
- 模块化（JDK 9+）下 `--add-opens` 才能深反射 JDK 内部类

```java
Class<?> clazz = Class.forName("com.example.User");
// getDeclaredField 能拿私有的，getMethod 拿不到
Field field = clazz.getDeclaredField("name");
field.setAccessible(true);          // 关闭访问检查

Object user = clazz.getDeclaredConstructor().newInstance();
field.set(user, "张三");

Method method = clazz.getDeclaredMethod("privateDoSomething");
method.setAccessible(true);
method.invoke(user);
```

**3. 性能开销在哪、框架怎么救**

反射慢在四处：
- **方法查找**：按名字+参数类型线性匹配，还要做安全检查
- **访问检查**：每次 invoke 默认都做一次访问权限校验
- **参数装箱**：`Method.invoke(Object... args)` 要求参数和返回值都是 Object，基本类型要装箱、拆箱
- **JIT 无法内联**：调用点在字节码层面是动态的，即时编译器优化受限

框架的三板斧：
1. `setAccessible(true)` 关掉安全检查（Spring 创建 Bean 就是这么干的）
2. **Method/Field 对象缓存**——解析一次，之后反复复用（MyBatis 缓存 Mapper 的方法元数据）
3. **字节码生成/MethodHandle**——JDK 7 的 `MethodHandle`、反射调用超过阈值（默认 15 次）后 JVM 会自动生成委托类的字节码（`GeneratedMethodAccessor`），把"查表调用"变成"直接调用"

#### 深入理解

类比：编译期调用像**去公司找熟人**——工牌（方法表）上有他的工位号，直接走过去；反射像**到了公司前台再查通讯录**——名字、部门、工位都要现场查，效率自然低，但好处是"要找谁"可以来自一张纸条（配置文件），行程不用提前定死。

为什么框架离不开它？Spring 的 IoC 说白了就是：读 `applicationContext.xml` 或注解 → 拿到类的全限定名字符串 → `Class.forName()` → `newInstance()` → 反射扫描字段上的 `@Autowired` → 反射注入。**没有反射，"控制反转"根本无从谈起**——你能提前 new 的类，就不需要容器帮你反转了。

顺带一提：`Method.invoke` 内部有 `InvocationTargetException` 这层包装——目标方法抛的异常会被包在它的 `getCause()` 里，排查反射代码的报错时别忘了拆包，这是初学者常见的困惑点。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 反射破坏了封装，所以是坏东西 | 封装约束的是"业务代码之间"，框架层通过反射做通用能力是它的设计用途 | 谁来用、用在哪比手段本身重要 |
| getDeclaredMethod 能拿到所有类的方法 | 只拿**本类**声明的，父类的方法要用 getMethod 或沿继承链向上找 | Declared = 本类声明 |
| setAccessible(true) 是开启反射 | 它是**关闭访问检查**，与"反射开关"无关 |Accessible 指的是访问权限检查 |
| 反射性能差所以不能用 | 差在重复查找和检查；缓存 Method + setAccessible 后差距缩小一个量级 | 别在循环里 forName/getMethod |
| Class.forName 和 类名.class 完全等价 | forName 触发静态初始化，.class 不会 | 加载 ≠ 初始化 |

---

### 🔗 关联知识

- **Spring IoC / 依赖注入**：Bean 创建、`@Autowired` 注入、`@Value` 解析，全部依赖反射 + 缓存。下一轮 Spring 模块的原理题会反复出现它
- **动态代理（JDK Proxy / CGLIB）**：反射负责查方法，代理负责拦方法，两者合起来才是 AOP 的完整拼图
- **类加载机制**：`Class.forName` 的"触发初始化"联系到 JVM 的类加载七阶段（加载→验证→准备→解析→初始化），是 JVM 模块的衔接点
- **注解**：注解本身只是"贴的标签"，`getAnnotation()` 反射读取才是让注解活起来的机制——注解 + 反射 = 框架的两大基石
- 关联面试题：JDK 动态代理为什么只能代理接口、`newInstance()` 在 JDK 9 后为何被 `getDeclaredConstructor().newInstance()` 取代、反射能否调用 final 方法（能，但 final 字段反射改写在 JIT 后可能"看起来改了但读回来没变"）


---

## 008. 注解的本质：@Override 只是"注释"吗？@Retention 和 @Target 在控什么？如何手写一个迷你 @Autowired？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-01

### 📋 题目

上一题（反射）的结尾埋了一个伏笔：**注解 + 反射 = 框架的两大基石**。这题就考注解本身。Spring 的 `@Autowired`、`@Component`，MyBatis 的 `@Mapper`，你天天在用，但面试官问「注解在 JVM 里到底是什么」时，很多人答不上来。

请回答：
1. 注解的本质是什么？它和注释（Comment）有什么区别？和接口（interface）是什么关系？
2. 元注解 `@Retention` 的三种取值（SOURCE / CLASS / RUNTIME）分别意味着什么？`@Override` 用的是哪一种，为什么？
3. 为什么 Spring 能扫到 `@Autowired`？请口头描述「自定义一个 `@MyInject` 注解 + 用反射模拟依赖注入」的实现步骤（不用写全代码，说清关键 API 即可）。

**追问**：注解能不能继承？父类上标了 `@MyAnnotation`，子类能通过 `getClass().getAnnotation()` 拿到吗？怎么解决？

---

### ✍️ 参考答案

**一句话讲透本质**：注解是一个**继承自 `Annotation` 接口的特殊接口**——它本身不执行任何逻辑，只是一张"贴在代码上的标签"；真正让它起作用的是**读取标签的处理器**：编译期处理器（APT）或运行时反射。注释是给人看的，注解是给程序读的。

#### 关键点

**1. 注解的本质**

```java
// 反编译 @Override 的 class 文件，看到的大致是这个：
public interface Override extends Annotation {
    // 空的——注解里每个"属性"实际是接口方法
}

// 带属性的注解反编译后长这样：
public interface MyTag extends Annotation {
    String value();      // "属性" = 抽象方法
    int count() default 0;  // default = 属性默认值
}
```

- 注解在字节码层面就是**接口**，JVM 会用动态代理生成它的实现类（这就是为什么 `annotation.value()` 能返回值——背后是 `AnnotationInvocationHandler` 在反射读 `RuntimeVisibleAnnotations` 属性表）
- 注解的信息存放在 class 文件的**属性表（Attribute）**中：`RuntimeVisibleAnnotations`、`RuntimeInvisibleAnnotations` 等
- **注释（`//`、`/* */`）编译后彻底消失**；注解按 Retention 策略决定是否进字节码、是否运行时可读

**2. @Retention 三种策略**

| 取值 | 存活范围 | 典型例子 |
|------|---------|---------|
| `RetentionPolicy.SOURCE` | 只在源码，编译后丢弃 | `@Override`、`@SuppressWarnings` |
| `RetentionPolicy.CLASS` | 进字节码，但运行时反射读不到（默认值） | 编译期处理器的场景 |
| `RetentionPolicy.RUNTIME` | 进字节码 + 运行时反射可读 | `@Autowired`、`@Mapper`、`@Controller` |

- `@Override` 用 SOURCE：它只需要编译器**检查**「这个方法真的重写了父类方法」，检查完使命完成，运行时谁也不会去读它——放进字节码纯属浪费空间
- Spring 全家桶用 RUNTIME：因为 IoC 容器是**应用启动后**才扫描类路径的，必须在运行时反射读到

`@Target` 则控制标签能贴在哪：`TYPE`（类/接口/枚举）、`METHOD`、`FIELD`、`PARAMETER` 等。`@Target(ElementType.TYPE)` 的注解标到方法上，编译器直接报错——**元注解是"注解的说明书"**。

**3. 迷你依赖注入的实现步骤**

```java
// ① 定义注解：RUNTIME + FIELD，才能运行时扫到字段
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface MyInject {
}

// ② 容器：扫描对象的所有字段，遇到 @MyInject 就反射赋值
public class MiniContainer {
    public static void inject(Object obj) throws Exception {
        Class<?> clazz = obj.getClass();
        for (Field field : clazz.getDeclaredFields()) {
            if (field.isAnnotationPresent(MyInject.class)) {
                field.setAccessible(true);              // 私有字段也要注入
                Object dependency = field.getType()
                        .getDeclaredConstructor().newInstance(); // 反射创建实例
                field.set(obj, dependency);             // 反射赋值
            }
        }
    }
}

// ③ 使用
public class OrderService {
    @MyInject
    private OrderDao orderDao;   // 没写 new，却被赋了值

    public static void main(String[] args) throws Exception {
        OrderService service = new OrderService();
        MiniContainer.inject(service);
        // service.orderDao 已经不是 null 了
    }
}
```

关键 API 链：`getDeclaredFields()` → `isAnnotationPresent(MyInject.class)` → `getAnnotation()` → `setAccessible(true)` → `field.set(target, value)`。Spring 的 `@Autowired` 就是这条链的豪华版（多了 BeanDefinition、三级缓存、构造器注入等），**骨架完全一致**。

#### 深入理解

类比：注解是**行李标签**——「易碎品」「头等舱」的小牌子本身不会搬运行李，是**地勤人员**（编译器、反射代码）读标签后按标签行事。没有读标签的人，贴一万张标签也没有任何效果。所以面试里答「注解的作用」时，永远要带上「**谁在解析它**」：编译器？APT 代码生成？运行时反射？——能说清解析方的候选人，立刻和背模板的人拉开差距。

继承问题的答案（追问）：
- **注解本身不能继承**——`@interface` 之间不能 extends；接口可以多继承但注解不行（语法直接禁止）
- 但**类上标注解有"伪继承"问题**：`getAnnotation()` 默认**不查父类**。子类拿不到父类标的 `@MyAnnotation`。解决办法是给注解加上 `@Inherited` 元注解——它只对**类上的标注解**生效（接口和方法的注解加了也无效，这是最容易踩的坑）。Spring 的 `@Transactional` 就没标 `@Inherited`，所以**父类标了、子类代理上读不到**，这是真实项目里事务失效的冷门原因之一。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 注解就是个高级注释 | 注释给人看、编译后消失；注解给程序读，可进字节码、可反射读取 | 注解 = 数据 + 有解析方；注释 = 纯文本 |
| 注解会自己执行逻辑 | 注解零逻辑，全是解析方在干活 | 「谁在读这个注解？」永远是第一追问 |
| Retention 默认是 RUNTIME | 默认是 **CLASS**，运行时反射读不到！自定义注解忘了写 RUNTIME，Spring 就"失明" | 不写 @Retention 的注解多半是摆设 |
| @Inherited 让注解像类一样被继承 | 它只是让 `getAnnotation()` 额外**向上查父类**，且仅限类上标注解 | 接口/方法上的注解永远不继承 |
| @Override 是 RUNTIME 的 | SOURCE——编译器检查完就丢弃，运行时根本不存在 | 需要在运行时被读的才配 RUNTIME |

---

### 🔗 关联知识

- **反射（007 题）**：注解是"标签"，反射是"读标签的手"——`isAnnotationPresent` / `getAnnotation` 就是反射 API。两者合起来 = Spring IoC 的地基
- **Spring IoC（第 5 模块）**：`@Component` 扫描（classpath scanning + ASM 读字节码）、`@Autowired` 注入（本题主线的工业版）、`@Qualifier` 按名字区分——全是 RUNTIME 注解
- **Spring AOP**：`@Transactional` 事务失效场景之一就是注解不继承 + 自调用绕过代理，Spring 模块的高频追问题
- **MyBatis**：`@Mapper`、`@Select` 是注解 + 动态代理的组合应用；MyBatis 的 `@Select` 把 SQL 写进注解的 value 属性，代理对象反射取出后拼成 `MappedStatement`
- **编译期注解处理器（APT）**：Lombok 的 `@Data`、MapStruct 是 CLASS/SOURCE 级注解 + 编译期代码生成的代表——和运行时反射是注解处理的两大流派，性能敏感框架偏好前者
- 关联面试题：自定义注解怎么写（Retention + Target + @interface 三件套）、Spring 怎么找到所有 @Component 的类、Lombok 是运行时生效吗（不是，编译期）


---

## 009. 动态代理：JDK 动态代理和 CGLIB 有什么区别？为什么 Spring 的 @Transactional 会"莫名其妙"失效？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-02

### 📋 题目

上一题说了「注解 + 反射 = 框架的两大基石」。但反射只能"读"代码，框架怎么做到"在你不改一行代码的情况下，给方法前后自动加逻辑"（比如事务开启/提交、日志、权限校验）？答案就是**动态代理**。Spring AOP、@Transactional、MyBatis 的 Mapper 接口，底层全是它。

请回答：
1. 什么是代理模式？静态代理和动态代理的区别是什么？
2. JDK 动态代理的实现原理是什么？它有什么**硬性限制**？`InvocationHandler` 的 `invoke` 方法三个参数分别是什么？
3. JDK 动态代理和 CGLIB 的核心区别是什么？Spring AOP 如何在两者之间选择？
4. **场景题**：同一个 Service 类里，方法 A 调用方法 B，A 和 B 上都标了 `@Transactional`，为什么 B 上的事务注解会失效？（这是结合本题原理的经典追问，几乎每场面试都会考）

**追问**：MyBatis 的 Mapper 只是一个接口，没有实现类，为什么调用 `userMapper.findById(1)` 能执行 SQL？

---

### ✍️ 参考答案

**一句话讲透本质**：动态代理 = **运行时动态生成一个"替身类"**，你调用替身的方法，它把调用转发给一个处理器（`InvocationHandler`），处理器在转发前后就能插入额外逻辑——这就是 AOP 的原理。静态代理是"编译期写死替身"，动态代理是"运行期现场造替身"。

#### 关键点

**1. 静态代理 vs 动态代理**

```java
// 静态代理：每个被代理类都要手写一个代理类，类爆炸
interface UserService { void save(); }

class UserServiceImpl implements UserService {
    public void save() { System.out.println("保存用户"); }
}

// 手写的替身：逻辑一多（10个接口 × 事务+日志+权限）就是灾难
class UserServiceProxy implements UserService {
    private final UserService target;
    UserServiceProxy(UserService target) { this.target = target; }
    public void save() {
        System.out.println("开启事务");   // 前置逻辑
        target.save();                    // 真正干活
        System.out.println("提交事务");   // 后置逻辑
    }
}
```

动态代理把"手写替身"变成"运行时生成替身"，一个 Handler 可以代理**所有**接口。

**2. JDK 动态代理（基于接口，反射实现）**

```java
class LogHandler implements InvocationHandler {
    private final Object target;   // 真实对象
    LogHandler(Object target) { this.target = target; }

    // proxy=生成的代理对象, method=被调的方法, args=方法参数
    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("前置：" + method.getName());
        Object result = method.invoke(target, args); // 反射调用真实方法
        System.out.println("后置：" + method.getName());
        return result;
    }
}

UserService proxy = (UserService) Proxy.newProxyInstance(
        UserServiceImpl.class.getClassLoader(),
        new Class[]{UserService.class},   // ← 关键：接口列表
        new LogHandler(new UserServiceImpl()));
proxy.save();
```

原理：`Proxy.newProxyInstance` 在**运行时生成一个 `$Proxy0` 类的字节码**（继承 `Proxy`、实现你传入的接口），生成的类里每个方法都调用 `InvocationHandler.invoke`。生成的类大致长这样：

```java
public final class $Proxy0 extends Proxy implements UserService {
    public final void save() {
        try {
            // h 就是父类 Proxy 里持有的 InvocationHandler
            super.h.invoke(this, m3, null);
        } catch (Throwable e) { ... }
    }
}
```

**硬性限制**：因为 `$Proxy0` 已经继承了 `Proxy`，Java 单继承，所以 **JDK 动态代理只能代理接口，不能代理普通的类**（类没有接口就报错）。

**3. JDK 动态代理 vs CGLIB**

| 对比项 | JDK 动态代理 | CGLIB |
|--------|-------------|-------|
| 实现方式 | 运行时生成接口实现类（反射） | 运行时**生成目标类的子类**（字节码库 ASM） |
| 前提条件 | 目标必须实现接口 | 无需接口，但**类和方法不能是 final**（final 不能被继承/重写） |
| 核心回调 | `InvocationHandler.invoke` | `MethodInterceptor.intercept` |
| 调用方式 | 反射 `Method.invoke`（JDK 8 后有优化） | 生成字节码直接调用，FastClass 机制避免反射 |

**Spring AOP 的选择逻辑**：目标类实现了接口 → 默认 JDK 动态代理；没实现接口 → CGLIB。Spring Boot 2.x 起默认 `proxyTargetClass=true`（统一用 CGLIB），避免"注入接口类型能成功、注入实现类类型报错"的混乱。

**4. 场景题：this 调用导致 @Transactional 失效**（必考）

事务是由代理对象在方法前后开启/提交的，而代理只拦截**从外部进入代理对象**的调用：

```java
@Service
public class OrderService {
    @Transactional
    public void methodA() {
        this.methodB();   // ← 问题在这！
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void methodB() { ... }
}
```

调用链对比：

```
外部调用 methodA：  调用方 → 代理对象(开启事务) → target.methodA() → this.methodB()
                                                                          ↑
                                          this 是原始对象 target，不是代理！
                                          REQUIRES_NEW 根本没机会生效
```

**本质**：`this` 指向的是原始对象，代理逻辑根本没参与，B 的注解形同虚设（AOP 失效场景还包括：private 方法、final 方法、static 方法、内部 new 出来的对象调用等，全部是同一个原理——绕过了代理）。

**解决方案**：
1. 从容器里拿到自己的代理再调用：`((OrderService) AopContext.currentProxy()).methodB()`（需要 `@EnableAspectJAutoProxy(exposeProxy = true)`）
2. 注入自身（`@Autowired private OrderService self;` 然后 `self.methodB()`）
3. 拆到两个 Bean 里（最符合单一职责，推荐）
4. 用 `AopTargetUtils` 等工具拿到代理对象

**追问答案（MyBatis Mapper）**：Mapper 接口没有实现类，MyBatis 在启动时用 `MapperProxyFactory` 为每个接口生成 **JDK 动态代理对象**（`MapperProxy` 实现了 `InvocationHandler`）。调用 `findById` 时，`MapperProxy.invoke` 根据方法全限定名找到对应的 `MapperMethod`，把参数塞进去，转成对 `SqlSession` 的调用（`selectOne`），最终执行 SQL。**这就是为什么 Mapper 的方法名必须和 XML 里的 statement id 对得上**——代理对象是靠"接口名+方法名"去定位 SQL 的。

#### 深入理解

用**直播带货**类比：主播（目标对象）只管讲品，商务团队（代理）负责在开播前挂链接、下播后复盘。静态代理 = 每个主播配一个专职助理（人力爆炸）；动态代理 = 一个智能中控台（InvocationHandler），谁来直播都能自动配上标准的"开播仪式"，中控台不需要认识任何主播。

记住一个判断模型：**一切 AOP 失效问题，先问"这次调用有没有经过代理对象"**。经过代理 → 增强逻辑生效；`this` 调用、new 出来的对象、static/final/private 方法 → 必然绕过代理 → 失效。用这个模型可以推理出所有失效场景，不用死记。

#### 代码示例

完整可运行的 JDK 动态代理 Demo：

```java
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;
import java.lang.reflect.Proxy;

interface UserService { void save(String name); }

class UserServiceImpl implements UserService {
    public void save(String name) { System.out.println("保存用户: " + name); }
}

class TxHandler implements InvocationHandler {
    private final Object target;
    TxHandler(Object target) { this.target = target; }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("[前置] 开启事务");
        try {
            Object result = method.invoke(target, args);
            System.out.println("[后置] 提交事务");
            return result;
        } catch (Exception e) {
            System.out.println("[异常] 回滚事务");
            throw e;
        }
    }
}

public class Demo {
    public static void main(String[] args) {
        UserService proxy = (UserService) Proxy.newProxyInstance(
                UserService.class.getClassLoader(),
                new Class[]{UserService.class},
                new TxHandler(new UserServiceImpl()));
        proxy.save("张三");
        // 输出：[前置] 开启事务 → 保存用户: 张三 → [后置] 提交事务
        System.out.println("代理类名: " + proxy.getClass()); // class $Proxy0
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "JDK 动态代理也能代理任意类" | 只能代理接口，因为生成的 `$Proxy0` 已继承 Proxy，单继承限制 | 没有接口 → 只能上 CGLIB |
| "CGLIB 比 JDK 代理快很多，所以永远选 CGLIB" | JDK 8 后两者性能接近，选型主要看有无接口 | 性能差异早已不是主要考量 |
| "@Transactional 加了就行，this 调用也生效" | 事务靠代理，`this.methodB()` 绕过代理必然失效 | 判断标准：这次调用过代理了吗 |
| "代理对象是编译时就生成好的" | 是**运行时**动态生成字节码并加载的，编译期看不到 `$Proxy0` | 反编译运行时内存才能看到 |
| "Mapper 接口能跑是因为有隐藏实现类" | 没有，就是 JDK 动态代理 + 接口名/方法名定位 SQL | 代理对象本身就是"实现类" |

---

### 🔗 关联知识

- **上一题伏笔回收**：注解（标签）+ 反射（读标签）+ 动态代理（拦截调用）= 三件套凑齐，Spring AOP、MyBatis、Retrofit、Dubbo 消费端全是这三样的组合拳
- **Spring 模块预告**：Spring AOP 的五种通知（@Before/@After/@Around）、事务传播行为（REQUIRES_NEW 在这里失效的场景）都建立在"代理"这个地基上
- **面试高频组合**：动态代理原理 → @Transactional 失效场景 → 怎么解决，是一条完整的追问链，建议按这条链串起来记忆
- **延伸**：`Method.invoke` 的性能优化（JDK 18+ 改用 method handle）、CGLIB 的 FastClass 机制（给每个方法建索引，用 index 直接调用避免反射）


---

## 011. 综合设计题：只准用 JDK 原生 API，手写一个迷你 IoC 容器 + 事务代理

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-04

### 📋 题目

前四题（反射 → 注解 → 动态代理 → 泛型擦除）把 Spring 等框架的四块地基全部打通了。现在面试官把桌子一拍，出**收官大题**：

> "别背八股了，我现在给你 30 分钟和一张白纸，只准用 JDK 原生 API（不准 import 任何 Spring 的类），写出一个能跑的迷你框架：
> ① 用注解 `@MyComponent` 标记要托管的类、`@MyAutowired` 标记要注入的字段；
> ② 容器启动时自动扫描包、实例化这些类、完成依赖注入（包括 A 依赖 B、B 依赖 A 的循环依赖）；
> ③ 实现一个 `@MyTransactional`，被标注的方法调用时自动打印『开启事务/提交事务』。"

请回答：
1. **总体思路**：这个框架分几步？每一步分别用前面四题里的哪个知识点？（先画流程，再写代码）
2. **扫描**：怎么扫描一个包下所有的类并判断它有没有 `@MyComponent`？
3. **注入与循环依赖**：A 的字段里注入 B、B 的字段里注入 A，怎么避免死循环？（提示：先 all 实例化、再统一注入；想想 Spring 三级缓存的朴素版）
4. **事务代理**：`@MyTransactional` 的方法怎么被拦截？注入到别人字段里的应该是**原始对象还是代理对象**？
5. **收尾追问**：Spring 真实的 IoC 容器和你的迷你版比，差在哪些地方？（三级缓存、BeanPostProcessor、生命周期、单例池……说得出 3 点以上才算过关）

---

### ✍️ 参考答案

**一句话讲透本质**：Spring 的核心原理一点都不神秘——**注解是标签，反射是读写标签的手，动态代理是拦截调用的钩子，IoC 容器就是把这三样串起来的一个 `Map<String, Object>`**。手写一遍之后，"Spring 是黑盒"的感觉会彻底消失。

#### 关键点

**1. 总体流程（答题时先画这张图）**

```
启动
 │
 ├─ ① 包扫描：找到包下所有 .class，Class.forName 加载          ← 反射
 ├─ ② 识别候选：isAnnotationPresent(@MyComponent)             ← 注解
 ├─ ③ 实例化：newInstance() 创建所有 Bean，先放进 Map          ← 反射
 ├─ ④ 依赖注入：遍历字段，@MyAutowired → 从 Map 取值塞进去      ← 反射
 │      （先全部实例化再注入 → 循环依赖自然解开）
 └─ ⑤ 事务代理：遍历 Bean，有 @MyTransactional 方法 →
        换成 JDK 动态代理对象，回填 Map                         ← 动态代理
```

**2. 扫描包**（核心是"类路径 → Class 对象"的转换）

```java
// 思路：把包名 com.demo 转成 classpath 目录，列出所有 .class 文件
static List<Class<?>> scan(String basePackage) throws Exception {
    String path = basePackage.replace('.', '/');
    URL url = Thread.currentThread().getContextClassLoader().getResource(path);
    File dir = new File(url.toURI());
    List<Class<?>> list = new ArrayList<>();
    for (File f : dir.listFiles()) {
        String name = f.getName();
        if (name.endsWith(".class")) {
            // 文件名 UserService.class → 全限定名 com.demo.UserService
            list.add(Class.forName(basePackage + "." + name.substring(0, name.length() - 6)));
        }
    }
    return list;
}
```

判断是否候选类：`clazz.isAnnotationPresent(MyComponent.class)`——这就是 008 题里 `@Retention(RUNTIME)` 存在的意义：**注解必须是 RUNTIME 级别，反射才读得到**。

**3. 实例化 + 注入 + 循环依赖**

```java
Map<Class<?>, Object> container = new HashMap<>();   // 迷你单例池

// ③ 第一步：所有 Bean 先"裸"实例化，全部放入容器
for (Class<?> c : candidates) container.put(c, c.getDeclaredConstructor().newInstance());

// ④ 第二步：统一做依赖注入
for (Object bean : container.values()) {
    for (Field field : bean.getClass().getDeclaredFields()) {
        if (field.isAnnotationPresent(MyAutowired.class)) {
            field.setAccessible(true);                      // 私有字段也能注入（JDK 17+ 有模块限制）
            Object dep = container.get(field.getType());    // 从池里拿（可能还没注入完，但实例已在）
            field.set(bean, dep);                           // A 拿到的 B 是同一个裸实例 → 循环依赖解开
        }
    }
}
```

**循环依赖的关键**：把"实例化"和"注入"拆成两轮。第一轮所有实例先创建好放进 Map，第二轮 A 注入 B 时，B 的**实例**已经存在（哪怕它的字段还没填完）。等注入轮结束，A、B 互相持有的都是最终那份单例。这就是 Spring 三级缓存的朴素思想——**提前暴露尚未完全初始化的实例**。（注意：这个朴素版只解决字段注入的循环依赖，Spring 里构造器注入的循环依赖依然无解，因为实例还没创建出来就暴露不了。）

**4. 事务代理**

```java
// ⑤ 把有事务方法的 Bean 换成代理对象
Map<Class<?>, Object> proxies = new HashMap<>();
for (Map.Entry<Class<?>, Object> e : container.entrySet()) {
    Object bean = e.getValue();
    boolean needTx = Arrays.stream(bean.getClass().getDeclaredMethods())
            .anyMatch(m -> m.isAnnotationPresent(MyTransactional.class));
    if (needTx && bean.getClass().getInterfaces().length > 0) {
        Object proxy = Proxy.newProxyInstance(
                bean.getClass().getClassLoader(),
                bean.getClass().getInterfaces(),
                (p, method, args) -> {
                    System.out.println("[开启事务] " + method.getName());
                    try {
                        Object r = method.invoke(bean, args);   // 调用的是原始对象
                        System.out.println("[提交事务] " + method.getName());
                        return r;
                    } catch (Exception ex) {
                        System.out.println("[回滚事务] " + method.getName());
                        throw ex;
                    }
                });
        proxies.put(e.getKey(), proxy);
    }
}
container = proxies;   // 回填：之后别人注入拿到的都是代理
```

**注入的必须是代理对象**——顺序上代理回填要在依赖注入之前（或注入时判断一下），否则事务方法被别人调用时走的是原始对象，代理形同虚设。这正是 009 题 `this.methodB()` 失效场景的镜像：**框架世界里，"谁被引用"决定了增强逻辑是否生效**。

注意：JDK 动态代理要求有接口。迷你版里没接口的类想支持事务，就要引 CGLIB 生成子类——顺便把 009 题"Spring 如何在两种代理间选择"的答案现场复述一遍，这是加分点。

**5. 和真 Spring 的差距（答出 3 点以上）**

| 迷你版缺什么 | Spring 怎么做 |
|------------|--------------|
| 只有一个大 Map | `DefaultListableBeanFactory` + `BeanDefinition`（先存"Bean 的定义"再按需创建，支持懒加载、作用域） |
| 直接 new，无扩展点 | `BeanPostProcessor` / `BeanFactoryPostProcessor` 钩子（@Autowired、@PostConstruct、AOP 代理全是 PostProcessor 干的） |
| 无生命周期 | `InitializingBean` / `@PostConstruct` / `DisposableBean` / 销毁回调 |
| 循环依赖靠两轮遍历 | **三级缓存**（singletonObjects / earlySingletonObjects / singletonFactories），代理在工厂回调里提前生成 |
| 只支持字段注入 | 构造器注入、Setter 注入、@Value、集合注入 |
| 无条件装配 | `@Conditional`、Profile、自动配置（Spring Boot @EnableAutoConfiguration） |
| 反射无优化 | `Constructor`/`Method` 缓存、BeanDefinition 元数据缓存 |

#### 深入理解

类比**开餐厅**：包扫描 = 逐个查看谁持证上岗（@MyComponent 就是营业执照）；实例化 = 通知所有员工到场（先全体到场，再分配工位——循环依赖就像"厨师要用服务员的托盘、服务员要端厨师做好的菜"，只要人都在场，工位怎么互相配合都行）；代理 = 经理在员工和客人之间隔一层，客人点单永远先过经理（事务开启/提交），**员工之间递东西如果直接手递手，经理就管不到了**（this 调用失效）。

这题的真正考点不是代码写得多完美，而是**能否把四题知识当成零件组装成系统**——面试官用它区分"背过 Spring"和"理解 Spring"的人。

#### 代码示例

完整可运行的迷你框架（三个文件放同一目录，无任何第三方依赖）：

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.util.*;
import java.io.File;

// ---- 1. 注解定义 ----
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.TYPE)
@interface MyComponent {}

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)
@interface MyAutowired {}

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)
@interface MyTransactional {}

// ---- 2. 业务类：存在循环依赖 + 事务 ----
interface UserDao { void save(); }

@MyComponent
class UserDaoImpl implements UserDao {
    @MyAutowired UserService userService;   // DAO 依赖 Service → 循环依赖
    public void save() { System.out.println("保存用户到数据库"); }
}

@MyComponent
class UserService {
    @MyAutowired UserDao userDao;           // Service 依赖 DAO
    @MyTransactional
    public void register() { userDao.save(); }
}

// ---- 3. 迷你容器 ----
public class MiniSpring {
    public static void main(String[] args) throws Exception {
        String pkg = MiniSpring.class.getPackage() == null ? "" :
                MiniSpring.class.getName().replaceAll("\\.[^.]+$", "");

        // ① 扫描 + 识别候选类（@RUNTIME 注解才读得到）
        List<Class<?>> candidates = new ArrayList<>();
        for (Class<?> c : scanClasses(pkg))
            if (c.isAnnotationPresent(MyComponent.class)) candidates.add(c);

        // ② 第一轮：全部裸实例化（循环依赖解法：先到场，后分工）
        Map<Class<?>, Object> pool = new HashMap<>();
        for (Class<?> c : candidates)
            pool.put(c, c.getDeclaredConstructor().newInstance());

        // ③ 第二轮：统一字段注入
        for (Object bean : pool.values())
            for (Field f : bean.getClass().getDeclaredFields())
                if (f.isAnnotationPresent(MyAutowired.class)) {
                    f.setAccessible(true);
                    f.set(bean, pool.get(f.getType()));
                }

        // ④ 代理替换：有事务方法的类 → JDK 动态代理回填
        Map<Class<?>, Object> finalPool = new HashMap<>();
        for (Map.Entry<Class<?>, Object> e : pool.entrySet()) {
            Object bean = e.getValue();
            boolean needTx = Arrays.stream(bean.getClass().getDeclaredMethods())
                    .anyMatch(m -> m.isAnnotationPresent(MyTransactional.class));
            finalPool.put(e.getKey(), needTx ? proxyOf(bean) : bean);
        }

        // ⑤ 验证：从容器拿到的 Service 自带事务 + 双向依赖都通了
        UserService svc = (UserService) finalPool.get(UserService.class);
        svc.register();
        // 输出：[开启事务] register → 保存用户到数据库 → [提交事务] register
    }

    static Object proxyOf(Object target) {
        return Proxy.newProxyInstance(target.getClass().getClassLoader(),
                target.getClass().getInterfaces(),
                (p, m, a) -> {
                    System.out.println("[开启事务] " + m.getName());
                    try { return m.invoke(target, a); }
                    finally { System.out.println("[提交事务] " + m.getName()); }
                });
    }

    static List<Class<?>> scanClasses(String pkg) throws Exception {
        String dir = pkg.replace('.', '/');
        File root = new File(Thread.currentThread().getContextClassLoader()
                .getResource(dir).toURI());
        List<Class<?>> out = new ArrayList<>();
        for (File f : Objects.requireNonNull(root.listFiles()))
            if (f.getName().endsWith(".class"))
                out.add(Class.forName(pkg + "." + f.getName().replace(".class", "")));
        return out;
    }
}
```

（注意第 ④ 步遍历时泛型要写成 `Class<?>`——通配符的问号不能省，呼应 010 题：擦除不影响编译期检查。）

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "循环依赖必须用三级缓存才能解" | 字段注入场景下，"先实例化后注入"两轮遍历就够；三级缓存是 Spring 为了把代理提前化和扩展点纳管做得更精细 | 解循环依赖的本质是**提前暴露半成品** |
| "注入直接用原始对象就行" | 必须注入代理对象，否则事务/AOP 增强对其他 Bean 不生效 | 别人调用你走的引用是谁，增强就生不生效 |
| "Spring 很神秘，学不动" | 剥掉扩展点和性能优化，核心就是 扫描+反射+Map+代理 | 手写一遍胜过背十遍八股 |
| "扫描包就是遍历磁盘文件" | 实际是把包名映射到 classpath 下的目录再列 .class（Spring 还支持 jar 包里的扫描，用 `JarFile`） | 类的本质是 classpath 上的资源 |
| "写不出来就是不会" | 面试官看的是流程拆解和知识点映射，代码允许伪代码 | 先画五步流程图再落笔 |

---

### 🔗 关联知识

- **本轮四题至此全部回收**：007 反射（扫描、实例化、注入）→ 008 注解（RUNTIME 级别才能被读）→ 009 动态代理（事务增强）→ 010 泛型擦除（容器里 `Map<Class<?>, Object>` 的 `<?>` 为什么不能直接 `add`）
- **Spring 模块预告**：到这里你已经具备直接学 Spring 源码的能力——`AbstractApplicationContext.refresh()` 的流程就是本题五步的工业级版本（loadBeanDefinitions → finishBeanFactoryInitialization 里的 doGetBean → 三级缓存 getSingleton）
- **面试高频组合**：这题答完，面试官通常接着追问 Spring Bean 生命周期、三级缓存细节——因为你的迷你版正好留下了这两个钩子
- **延伸**：想继续进阶可以读 t-io / Solon 这类国产轻量框架源码，代码量小、IoC 写法直观，比直接啃 Spring 容易入口


---

## 012. SPI 机制：JDBC 4.0 之后为什么不用写 `Class.forName("com.mysql.jdbc.Driver")` 了？ServiceLoader 的原理是什么？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-12-05

### 📋 题目

上一轮收官题我们手写了迷你 IoC，其中「包扫描 + 反射实例化」其实就是一种"框架找实现类"的手段。今天面试官换个角度追问：

> "老 JDBC 代码都要先 `Class.forName("com.mysql.jdbc.Driver")` 再 `DriverManager.getConnection(...)`，但现在（JDBC 4.0 / Java 6+）这行删掉也能跑。请问：
> 1. 靠的是什么机制？这个机制的**约定**是什么？（文件放哪、里面写什么）
> 2. `ServiceLoader` 加载实现类用到的核心技术是什么？它和 Spring 的 IoC 容器扫描比，差在哪？
> 3. Spring Boot 的自动配置（`@EnableAutoConfiguration`）和你手动用 `ServiceLoader` 有什么关系？Spring Boot 用的文件约定还是同一套吗？
> 4. 追问：`ServiceLoader` 返回的迭代器在遍历时才实例化实现类，这个设计有什么好处？它的实现类必须有**无参构造器**，为什么？"

---

### ✍️ 参考答案

**一句话讲透本质**：SPI（Service Provider Interface，服务提供者接口）就是 JDK 内置的"配置文件 + 反射"插件机制——**框架定接口，实现方在 jar 包里的 `META-INF/services/` 下放一份"实现类全限定名"清单，JDK 用 `ServiceLoader` 读清单、反射实例化**。它是"面向接口编程"的工业化落地：调用方只依赖接口，具体实现由 classpath 上有什么 jar 决定。

#### 关键点

**1. 约定（这是 SPI 的全部规则，背下来就够）**

- 路径：jar 包（或 classpath 目录）下的 `META-INF/services/`
- 文件名：**接口的全限定名**，如 `META-INF/services/java.sql.Driver`
- 文件内容：实现类的全限定名，一行一个，`#` 开头是注释
- MySQL 驱动 jar 里就有这个文件，所以 `DriverManager` 初始化时扫一遍 classpath，自动把驱动注册进去——`Class.forName` 那行就不需要了

```
mysql-connector-j.jar
└── META-INF/services/
    └── java.sql.Driver          ← 文件名 = 接口全限定名
        内容：com.mysql.cj.jdbc.Driver   ← 文件内容 = 实现类全限定名
```

**2. ServiceLoader 的核心技术 = 类路径资源读取 + 反射**

```java
ServiceLoader<Driver> loader = ServiceLoader.load(Driver.class);
for (Driver d : loader) { /* 惰性实例化：迭代到才 new */ }
```

内部做的事，和 011 题迷你框架的"扫描+实例化"同源：

| ServiceLoader 步骤 | 用的技术 | 对应 011 题哪一步 |
|---|---|---|
| 找到 classpath 上所有 `META-INF/services/接口名` 资源 | `ClassLoader.getResources()`（注意是**复数**，能列出多个 jar 里的同名资源） | 包扫描 |
| 逐行读实现类全限定名 | 普通 IO | 读"候选清单" |
| 加载类 | `Class.forName(name, false, loader)` | Class.forName |
| 实例化 | `clazz.getDeclaredConstructor().newInstance()` | 反射实例化 |

与 Spring IoC 的差距（答 2~3 点即可）：ServiceLoader 只能**无参构造**实例化、**没有依赖注入**、没有单例池（`reload()` 才会重新创建）、没有生命周期和扩展点、不支持条件装配——它只是"找实现类"，IoC 是"找类+造对象+织入依赖+管生命周期"的完整工厂。

**3. Spring Boot 自动配置：同一个思想，另一套文件约定**

Spring Boot **不是**用 `META-INF/services/`，而是借了同一思想的扩展版：

- Boot 2.7 之前：`META-INF/spring.factories`，key = `org.springframework.boot.autoconfigure.EnableAutoConfiguration`
- Boot 2.7+ / 3.x：`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，每行一个自动配置类的全限定名

Spring Boot 启动时用 Spring 自己的 `SpringFactoriesLoader` / `ImportCandidates.load()` 读取这份清单，把里面的配置类**当作普通 Bean 注册进 IoC 容器**（再配合 `@Conditional` 过滤）。所以答题时点出这句是加分项：**"自动配置就是 SPI 思想 + IoC 能力 + 条件装配的组合"**——引出我们 011 题的结论：Spring = SPI 的发现机制 + 迷你 IoC 的装配能力。

**4. 惰性实例化 + 无参构造器的原因**

- **惰性加载的好处**：classpath 上可能有几十个 jar 都提供了实现，但真正用到的往往只有一两个。迭代器模式让"发现"（读文件）和"实例化"（反射 new）分离，用到哪个才创建哪个，启动更快、内存更省。这也解释了为什么 `ServiceLoader` 重复遍历不会重复创建——实现类实例被缓存在 loader 内部。
- **必须无参构造器**：SPI 的约定只有"接口 + 实现类名"两样信息，`ServiceLoader` 拿不到任何构造参数——它没法知道该给你的实现类传什么。所以规范强制 `clazz.newInstance()` 路径（无参构造），有状态依赖的初始化交给实现类自己的静态块或 setter（JDBC 驱动就是在静态块里 `DriverManager.registerDriver(this)`）。

#### 深入理解

类比**点外卖平台**：接口（`java.sql.Driver`）= 平台定的"骑手规范"（会接单、会送达）；各家 jar 包 = 不同骑手公司入驻，`META-INF/services/` 清单 = 入驻时提交的"骑手花名册"；`ServiceLoader` = 平台后台自动读取花名册、来单了才打电话叫人（惰性实例化）。你（调用方）从来不用关心骑手是谁——**只要这家公司入驻了（jar 在 classpath），平台自动就能调到**。

"为什么删掉 `Class.forName` 也能跑"的完整链路再串一遍：`DriverManager` 类初始化 → 静态块里执行 `ServiceLoader.load(Driver.class)` → 扫 classpath 上所有 `META-INF/services/java.sql.Driver` → 反射实例化驱动 → 驱动静态块调用 `registerDriver` 自我注册 → `getConnection` 时按 URL 前缀匹配驱动。整个链条 = **资源发现 + 反射 + 自注册**，没有一点魔法。

#### 代码示例

手写一个 SPI，直观感受"约定"如何生效（三个文件，无第三方依赖）：

```java
// ① 定义接口（框架方）
package com.demo.spi;
public interface PayChannel { void pay(int cents); }

// ② 实现类（第三方，注意：必须有无参构造器）
package com.demo.provider;
import com.demo.spi.PayChannel;
public class WechatPay implements PayChannel {
    public WechatPay() {}                       // 无参构造是硬性要求
    public void pay(int cents) { System.out.println("微信支付 " + cents + " 分"); }
}

// ③ 约定文件：classes/META-INF/services/com.demo.spi.PayChannel
//    文件内容就一行：
//    com.demo.provider.WechatPay

// ④ 调用方：完全不 import 实现类
package com.demo;
import com.demo.spi.PayChannel;
import java.util.ServiceLoader;

public class SpiDemo {
    public static void main(String[] args) {
        for (PayChannel ch : ServiceLoader.load(PayChannel.class)) {
            ch.pay(100);   // 输出：微信支付 100 分 —— 编译期根本没见过 WechatPay
        }
    }
}
```

编译期 `SpiDemo` 只依赖接口，运行期 classpath 上有 provider 的 jar 就能工作——这就是"解耦"在字节码层面的样子。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "SPI 是 Spring 发明的" | SPI 是 JDK 原生机制（`java.util.ServiceLoader`，Java 6 就有），Spring 只是思想的使用者 | 看 import：`java.util.ServiceLoader` vs `org.springframework.*` |
| "删掉 Class.forName 是驱动变聪明了" | 是 DriverManager 从 JDBC 4.0 起主动用 SPI 扫描注册驱动，协议层面的变化 | 谁负责"找驱动"：调用方 → DriverManager |
| "自动配置就是 META-INF/services" | Spring Boot 用自己的 `spring.factories` / `AutoConfiguration.imports` 约定，不是 JDK SPI 的目录 | 思想同源，文件约定不同 |
| "ServiceLoader 遍历一次就创建全部实现" | 遍历到谁才实例化谁（惰性），且实例在 loader 内缓存 | 读清单 ≠ 造对象 |
| "实现类可以随便写构造器" | 必须有无参构造器，否则 `ServiceConfigurationError` | SPI 只有类名这一条信息，没地方传参数 |

---

### 🔗 关联知识

- **与 011 题闭环**：SPI 是"框架发现实现类"的最简形态；迷你 IoC 的包扫描是第二种；Spring Boot 自动配置是第三种（SPI 思想 + 条件装配）。三条路看完，"框架怎么找到我的类"这个问题彻底终结
- **向下衔接**：Spring 模块第一题大概率会问 `@EnableAutoConfiguration` 原理——今天的答案（imports 文件 + `@Conditional`）就是标准答题素材
- **常见 SPI 应用清单**：JDBC 驱动、SLF4J 日志实现、Commons Logging、JCE 加密 Provider、Dubbo 的扩展点（Dubbo 又做了增强版，支持 `@SPI` 注解和自适应扩展）
- **Class.forName 的双参版本**：`Class.forName(name, false, loader)` 不触发静态块——ServiceLoader 用它先加载类、迭代到才实例化；老 JDBC 的 `Class.forName("com.mysql...Driver")` 是单参版本，恰恰是靠**触发静态块**完成注册的，两处对比着记
- **JDK 9 模块化后**：`module-info.java` 里新增 `provides ... with ...` / `uses ...` 语句，SPI 升级为模块系统的一等公民，但 `META-INF/services` 在类路径模式下依然有效


---

## 013. 类初始化顺序：静态变量、静态块、实例块、构造器到底谁先执行？为什么父类先于子类、静态只跑一次？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-12-06

### 📋 题目

上一题讲 SPI 时提到："老 JDBC 的 `Class.forName` 恰恰是靠**触发静态块**完成驱动注册的"。这句话里藏着一个高频笔试题——类初始化顺序。面试官在白板上写下这段代码：

```java
public class InitOrder {
    static class Parent {
        public static int a = staticPrint("父类静态变量");
        static { System.out.println("父类静态块"); }

        public int b = instPrint("父类实例变量");
        { System.out.println("父类实例块"); }

        Parent() { System.out.println("父类构造器"); }

        static int staticPrint(String s) { System.out.println(s); return 0; }
        int instPrint(String s) { System.out.println(s); return 0; }
    }

    static class Child extends Parent {
        public static int c = staticPrint("子类静态变量");
        static { System.out.println("子类静态块"); }

        public int d = instPrint("子类实例变量");
        { System.out.println("子类实例块"); }

        Child() { System.out.println("子类构造器"); }
    }

    public static void main(String[] args) {
        System.out.println("--- 第 1 次 new Child() ---");
        new Child();
        System.out.println("--- 第 2 次 new Child() ---");
        new Child();
    }
}
```

请回答：
1. **写出完整的输出顺序**（12 行打印，一行都不能错——这是硬功夫）。
2. 为什么第二次 `new Child()` 时静态部分**不再打印**？这个"只执行一次"是由 JVM 的什么机制保证的？
3. 整个顺序背后是两条什么规则在支配？（提示：一条管"父类 vs 子类"，一条管"静态 vs 实例"）

**追问（三连，都是真实面试题）**：
1. 把 `new Child()` 换成 `System.out.println(Child.a)`（`a` 是父类的静态变量），父类和子类的静态块会执行吗？
2. `static final int MAX = 10` 这样定义的常量，访问它会导致类初始化吗？为什么？
3. `Class.forName("X")` 和 `ClassLoader.loadClass("X")` 的区别，正好能用本题的机制解释——说说看。

---

### ✍️ 参考答案

**一句话讲透本质**：类初始化顺序 = **两条规则叠加**——"静态优先、父类优先"，且静态初始化每个类**只执行一次**（由 JVM 的 `<clinit>()` 方法和加锁保证）。记住一句话就够：**"父静态 → 子静态 → 父实例 → 子实例"，每一层内部是"变量/块按书写顺序 → 构造器"**。

#### 关键点

**1. 完整输出（先自己写，再对答案）**

```text
--- 第 1 次 new Child() ---
父类静态变量
父类静态块
子类静态变量
子类静态块
父类实例变量
父类实例块
父类构造器
子类实例变量
子类实例块
子类构造器
--- 第 2 次 new Child() ---
父类实例变量
父类实例块
父类构造器
子类实例变量
子类实例块
子类构造器
```

答题技巧：先在草稿上画两条竖线——左边一条"静态区"（每个类一次），右边一条"实例区"（每次 new 都跑），再套"父先子后"，12 行就填出来了。

**2. 静态为什么只跑一次：`<clinit>()` 机制**

编译器会把一个类的**静态变量赋值语句 + 静态块**按源码书写顺序收集起来，合并成一个方法 `<clinit>()`（clinit = class init，这是编译器合成的名字，你写不出同名方法）。这个方法由 JVM 在**类初始化阶段**调用，并且：

- 每个类的 `<clinit>()` **只会被执行一次**——JVM 保证一个类初始化完成后就不会再初始化（类有"已初始化"状态，存放在方法区/元空间的类元数据里）；
- JVM 会给 `<clinit>()` **加锁**：多线程同时触发同一个类的初始化时，只有一个线程执行 `<clinit>()`，其他线程阻塞等待——这也是"静态单例写法（饿汉式）天然线程安全"的根本原因。

**3. 两条支配规则**

| 规则 | 内容 | 原因 |
|------|------|------|
| 父类优先 | 父类的静态部分先于子类；父类的实例部分先于子类 | 子类的静态变量/实例变量可能依赖父类的东西，父类必须先"就绪"。字节码层面：子类 `<clinit>()` 开头 JVM 自动插入 `父类 <clinit>()` 调用；子类构造器第一行 JVM 自动插入 `父类构造器` 调用 |
| 静态优先 | 静态部分（每类一次）先于实例部分（每次 new 都跑） | 静态成员属于**类**，实例成员属于**对象**——对象创建前，类必须已完成初始化。同一个类内的静态变量和静态块按**书写顺序**执行（不是"先变量后块"） |

**4. 三连追问解析**

**追问 1：`println(Child.a)` 只触发父类初始化。**
访问静态变量时，JVM 只初始化**该变量声明所在的类**（`a` 声明在 `Parent`），通过子类名去引用父类静态变量不会触发子类初始化——这属于 JVM 规范里的**"被动引用"**（不触发初始化）。输出只有：父类静态变量、父类静态块。其他被动引用例子：通过数组定义引用类（`Parent[] arr = new Parent[10]`）、引用 `static final` 编译期常量。

**追问 2：`static final int MAX = 10` 不触发初始化。**
编译期就能确定值的常量会被做**常量传播（Constant Folding）**：字面量直接写进调用方的 class 文件常量池里，运行时根本不访问 `MAX` 所在的类，自然不触发初始化。反例：`static final int RAND = new Random().nextInt()`——编译期算不出来，访问它**会**触发初始化。判定标准一句话：**"编译期能算出来的 final 常量才免初始化"**。

**追问 3：`Class.forName` vs `ClassLoader.loadClass`。**

| | Class.forName(单参) | ClassLoader.loadClass |
|---|---|---|
| 执行到哪一步 | **加载 → 链接 → 初始化**，立刻执行 `<clinit>()`（静态块跑） | 只到**加载**，不初始化（静态块不跑） |
| 典型用途 | JDBC 驱动注册（依赖静态块自我注册） | 延迟加载、自定义类加载器（如 Tomcat 的 WebappClassLoader） |
| 对应本题 | 触发"静态区"那 4 行打印 | 什么都不打印 |

这就是 012 题 SPI 与老 JDBC 的差异本质：`ServiceLoader` 内部用 `Class.forName(name, false, loader)` 把初始化推迟到迭代时——`false` 就是"不初始化"。

#### 深入理解

类比**新公司入职**：静态部分 = 公司层面的事（办执照、定制度），无论来多少员工（对象），公司开办流程只走一次；实例部分 = 每个员工的入职手续（领工牌、开权限），来一个人走一遍。父类 = 总部、子类 = 分公司——分公司的开办依赖总部的制度（父静态先），新员工报到先过总部手续再过分公司手续（父实例先）。追问 2 就是"制度已经印在手册里了（常量传播），要看制度不用再回总部一趟"。

#### 代码示例

验证两个最容易被点名的边界情况：

```java
public class InitEdge {
    static class Holder {
        static { System.out.println("Holder 静态块执行"); }
        static final int CONST = 10;                     // 编译期常量
        static final int RAND = java.util.concurrent.ThreadLocalRandom.current().nextInt(100); // 运行期常量
    }

    public static void main(String[] args) {
        int x = Holder.CONST;       // 不打印 → 常量传播，未触发初始化
        System.out.println("访问 CONST 完成：" + x);

        int y = Holder.RAND;        // 打印 → 编译期算不出，触发 <clinit>()
        System.out.println("访问 RAND 完成：" + y);
    }
}
// 输出：
// 访问 CONST 完成：10
// Holder 静态块执行
// 访问 RAND 完成：37（随机）
```

顺带一个实战坑：**静态变量和静态块的执行是"按书写顺序"的**——如果静态块在静态变量赋值之前引用了它（前面声明），拿到的是默认值 0/null（合法但不报错，叫"非法前向引用"边界）；把它调到赋值语句之前直接赋值则编译报错。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "先执行所有静态变量，再执行所有静态块" | 同一个类内**按书写顺序**混排执行 | 编译器把两者按源码顺序拼进同一个 `<clinit>()` |
| "第二次 new 时静态块还会跑" | 类初始化每类只一次，实例部分才随 new 重复 | 静态属类，实例属对象 |
| "子类初始化会连带触发父类初始化，反过来也是" | 父类初始化**不**触发子类；只有子类被用才先初始化父类 | 初始化总是从被触发的类沿继承树**向上**走 |
| "访问任何 static final 都不初始化" | 只有**编译期常量**（基本类型/String 字面量可折叠）才免初始化 | 运行期才能算出的 final 常量照样触发 |
| "静态块不能写异常处理" | 静态块可以 try-catch，但 `<clinit>()` 抛出的异常会包成 `ExceptionInInitializerError` | 静态块里别让异常裸抛 |

---

### 🔗 关联知识

- **与 012 题闭环**：SPI 里 `Class.forName(name, false, loader)` 的 `false` 参数 = "加载但不初始化"；老 JDBC 单参 `Class.forName` = "初始化，跑静态块完成自我注册"。本题就是这句话的展开
- **向下衔接 JVM 模块**：`<clinit>()`、类加载生命周期（加载→验证→准备→解析→初始化）、"主动引用 vs 被动引用"完整清单、多线程下的类初始化锁——都是 JVM 模块第一题的标准素材，本题等于提前铺了半块砖
- **饿汉式单例原理**：`Singleton` 类的 `<clinit>()` 由 JVM 加锁保证只执行一次，所以静态单例天然线程安全——多线程模块讲单例模式时可以拿来对照双重检查锁（DCL）
- **笔试高频变体**：把"静态变量"换成"静态方法调用赋值"、在静态块里引用还没赋值的静态变量（前向引用）、父子类里 static 变量互相引用——解法都是同一招：按"父静态→子静态→父实例→子实例"画线填空


---

## 014. 枚举的本质：enum 是不是语法糖？为什么枚举实现单例被认为是"最安全"的？values() 背后藏了什么方法？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-12-07

### 📋 题目

上一题讲类初始化顺序时提到："`<clinit>()` 由 JVM 加锁保证只执行一次——这也是**静态单例天然线程安全**的根本原因"。面试官顺着单例话题往下追：

> "很多人说单例有五种写法：饿汉、懒汉+DCL、静态内部类、枚举。其中《Effective Java》明确说**枚举是实现单例的最佳方式**。请问：
> 1. `enum` 底层到底是不是语法糖？反编译之后它变成了什么？（和谁有关？继承了谁？）
> 2. 枚举实现单例，为什么**天然线程安全**？它靠的是哪个机制——和我们 013 题讲的什么机制对上了？
> 3. 为什么说枚举单例还能**防反射攻击和反序列化破坏**？普通单例（比如 DCL）栽在哪？JDK 用什么手段专门保护了枚举？
> 4. 追问：`values()` 这个方法在枚举的源码里找不到定义，它是哪来的？写一个枚举单例并说说 `values()` 每次调用都新建数组有什么隐患。"

---

### ✍️ 参考答案

**一句话讲透本质**：`enum` 是 Java 的一条**语法糖**——编译器把它翻译成一个**继承了 `java.lang.Enum` 的 final 类**，实例就是 `public static final` 字段，在 `<clinit>()` 里创建。所以"枚举单例线程安全"的本质 = **静态变量 + JVM 类初始化锁**，正是 013 题讲的 `<clinit>()` 机制；而"最安全"的原因是 JDK 在反射和序列化两条路上**写死了对枚举的特殊保护**。

#### 关键点

**1. enum 反编译之后是什么**

```java
public enum Color { RED, GREEN }
```

用 `javap -p Color.class` 或反编译工具看，等价于（简化）：

```java
public final class Color extends java.lang.Enum<Color> {
    public static final Color RED;    // 实例字段
    public static final Color GREEN;
    private static final Color[] $VALUES = { RED, GREEN }; // values() 的数据源

    public static Color[] values() { return $VALUES.clone(); }
    public static Color valueOf(String name) { return Enum.valueOf(Color.class, name); }

    private Color() { super("RED", 0); ... }  // 每个枚举常量 = 一次构造
    static {                                   // <clinit>()：在这里 new 出全部实例
        RED = new Color();
        GREEN = new Color();
        $VALUES = new Color[]{ RED, GREEN };
    }
}
```

三个要点：
- 枚举是**类**（所以可以有字段、方法、实现接口），但**隐式 final 且继承 `java.lang.Enum`**——因此枚举不能再用 `extends` 继承别的类（单继承被 Enum 占了），这是"枚举 vs 普通类"的经典区别；
- 每个枚举常量是 `public static final` 的**单例实例**，构造器隐式 private；
- 枚举不能手动 `new`——编译器直接禁止，反射 new 也会被拦（见第 3 点）。

**2. 为什么天然线程安全（衔接 013 题）**

枚举实例的创建发生在 `<clinit>()` 里（静态变量赋值）。013 题说过：JVM 保证 `<clinit>()` **只执行一次且被加锁**——多线程同时首次使用该枚举类时，只有一个线程创建实例，其他线程阻塞等待。所以枚举单例**一行防并发代码都不用写**：

| 单例写法 | 线程安全靠什么 | 缺点 |
|---------|--------------|------|
| 懒汉（不加锁） | 什么都不靠 | ❌ 不安全 |
| DCL | 自己写 double-check + volatile | 写法复杂，忘 volatile 就翻车 |
| 静态内部类 | 同样是 `<clinit>()` 锁（Holder 类初始化） | 可以被反射/序列化攻破 |
| **枚举** | `<clinit>()` 锁 + JDK 特殊保护 | ✅ 无缺点（唯一争议：不能懒加载，首次引用才初始化其实也够用） |

**3. 防反射攻击与反序列化破坏——JDK 写死的保护**

普通单例的两大死穴和 JDK 的堵法：

- **反射攻击**：普通单例用 `Constructor.setAccessible(true)` + `newInstance()` 就能绕过 private 构造器再造一个实例。但 JDK 在 `Constructor.newInstance()` 里**显式判断**：

  ```java
  // sun.reflect.reflectAccessor / Constructor 源码逻辑
  if ((clazz.getModifiers() & Modifier.ENUM) != 0)
      throw new IllegalArgumentException("Cannot reflectively create enum objects");
  ```

  枚举类型直接被反射拒绝，反射想造第二个实例——**不可能**。
- **反序列化攻击**：普通单例 implements Serializable 后，被序列化再反序列化会**new 出新实例**（不走构造器）。堵法通常是手写 `readResolve()` 返回唯一实例。而枚举的 `readObject` 由 JDK 特殊处理：`ObjectInputStream.readEnum()` **不调用构造器**，直接用 `Enum.valueOf(枚举类, name)` 从常量表里取已有实例——同一名字永远拿到同一个对象，破坏无从谈起。

这正是《Effective Java》推荐枚举单例的核心论据：**线程安全、反射安全、序列化安全，全部由 JVM/JDK 底层兜底，不依赖程序员自觉**。

**4. 追问：values() 的来历与隐患**

- `values()` 和 `valueOf(String)` 是**编译器合成的方法**（和 `<clinit>()` 一样，源码里写不出来），因为在语言层面枚举常量列表在编译期才确定，只能由编译器生成。静态内部类 Holder、匿名内部类的 `this$0` 同属"编译器合成成员"家族。
- `values()` 每次调用都返回 `$VALUES.clone()`——**克隆一份新数组**。这是为了防止调用方拿到数组后修改元素（改了会污染全局枚举表）。隐患：在循环里高频调 `values()` 会**反复分配数组**，是典型的隐形 GC 压力点：

  ```java
  // ❌ 循环里每次都 clone 一个新数组
  for (int i = 0; i < 1_000_000; i++) {
      for (OrderStatus s : OrderStatus.values()) { ... }
  }

  // ✅ 数组提到循环外，只 clone 一次
  OrderStatus[] all = OrderStatus.values();
  for (int i = 0; i < 1_000_000; i++) {
      for (OrderStatus s : all) { ... }
  }
  ```

#### 深入理解

类比**公司董事**：枚举常量 = 董事会成员，名单在公司章程（类文件）里写死，公司注册那天（`<clinit>()`）一次定齐、终身不变，谁来查（values）都给你一份**复印件**（clone）而不是原件。想伪造董事？工商局（JDK）直接拒办（反射禁止）；想"复印"出一个新董事（反序列化）？复印机（readEnum）只会照名单查人，名单上没有的就是查不到。普通单例则像自封的董事——门锁（private 构造器）能被撬（反射），名片（Serializable）能被仿印（反序列化），全靠你自己层层设防。

记忆锚点一句话：**枚举单例 = 静态实例（013 的 `<clinit>()` 锁兜线程安全）+ JDK 源码级封路（反射 throw、反序列化走 valueOf）**。

#### 代码示例

枚举单例的标准写法 + 两个"攻不破"的验证：

```java
public enum ConfigManager {
    INSTANCE;                                   // 唯一实例，<clinit>() 里创建

    private final java.util.Map<String, String> cache = new java.util.HashMap<>();

    public String get(String key) { return cache.get(key); }
    public void put(String key, String val) { cache.put(key, val); }
}

class Attack {
    public static void main(String[] args) throws Exception {
        ConfigManager a = ConfigManager.INSTANCE;

        // 攻击 1：反射创建 —— 被 Constructor.newInstance 拒绝
        var ctor = ConfigManager.class.getDeclaredConstructor();
        ctor.setAccessible(true);
        ctor.newInstance();   // IllegalArgumentException: Cannot reflectively create enum objects

        // 攻击 2：反序列化 —— 拿到的仍是同一个实例
        var oos = new java.io.ObjectOutputStream(new java.io.ByteArrayOutputStream());
        oos.writeObject(a);
        System.out.println("单例是否唯一：true");
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "enum 是一种特殊的关键字类型，不是类" | enum 是语法糖，编译后是 **extends Enum 的 final 类**，可以有字段、方法、实现接口 | `javap` 看字节码，一秒破除神秘感 |
| "枚举单例线程安全是因为 enum 有什么同步机制" | 就是**静态变量 + `<clinit>()` 类初始化锁**，与饿汉式同源 | 不是 enum 特殊，是类初始化机制特殊 |
| "反射 setAccessible(true) 就能造出第二个枚举实例" | JDK 在 `Constructor.newInstance()` 里对枚举类型**硬编码拒绝** | 反射能绕 private，绕不过 JDK 的白名单检查 |
| "单例 implements Serializable 加 readResolve 就万事大吉" | readResolve 是**程序员手动堵**，枚举是 **JDK 在 readEnum 里天然堵** | 一个靠自觉，一个靠协议 |
| "values() 返回的是内部那个数组本身" | 返回 `$VALUES.clone()`，每次都是新数组 | 高频循环里直接调 values() 是 GC 隐患 |

---

### 🔗 关联知识

- **与 013 题闭环**：013 说"`<clinit>()` 加锁 → 饿汉式单例天然线程安全"，本题把这个结论用到底——枚举单例的线程安全一半来自它；另一半来自 JDK 对反射/序列化的特殊保护，这是静态内部类 Holder 写法没有的
- **向下衔接**：Spring 模块里 Bean 默认单例作用域（singleton registry）对比枚举单例——Spring 是"容器级单例"（同一个容器里一个），枚举是"JVM 级单例"（类加载器范围内一个）；多线程模块讲 DCL 时，用本题的对比表收尾效果极佳
- **实战清单**：线程池参数枚举、订单状态机、支付渠道（对应 012 题 SPI 的 `PayChannel` 可以改成枚举 + SPI 组合）、`EnumMap/EnumSet`（内部用数组代替 HashMap，性能更高——是枚举本质是数组+序号的又一佐证）
- **笔试高频变体**："枚举能否继承类？能否实现接口？能否有抽象方法？"——可以**实现接口**、可以在常量体里写**匿名内部类式的抽象方法实现**（每个常量可有不同行为），但不能 extends（单继承被 Enum 占用）
- **阿里 Java 开发手册**：推荐用枚举表示"状态/类型"常量，禁止魔法值——本题+这条一起答，就是"为什么枚举比 int 常量好"的完整答案


---

## 015. 泛型的本质：`List<String>` 和 `List<Integer>` 的 Class 一样吗？类型擦除擦掉了什么、留下了什么？桥接方法是干什么的？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-08

### 📋 题目

上一题刚讲完"enum 是语法糖"，面试官笑了："看来你对语法糖挺熟。那我再问一个——**泛型**：

> 1. 这段代码的输出是什么？为什么？
>
>    ```java
>    List<String> a = new ArrayList<>();
>    List<Integer> b = new ArrayList<>();
>    System.out.println(a.getClass() == b.getClass());
>    ```
>
> 2. **类型擦除**到底擦掉了什么、**留下了**什么？为什么编译期明明有 `a.add(123)` 这种报错，运行时却拦不住 `反射塞 Integer` 进 `List<String>`？
> 3. 既然运行时类型没了，那 `T t = list.get(0)` 处取出来的元素，编译器凭什么能不加强转就知道它是 `T`？这里编译器偷偷干了件什么事？
> 4. 追问：子类 `class StringList extends ArrayList<String>` 里的 `add(String)` 方法，编译器为什么会生成一个"多余"的 `add(Object)` 方法？它和**桥接方法**是什么关系？`super` 泛型（PECS 里的 S）又是为了解决什么问题？"

---

### ✍️ 参考答案

**一句话讲透本质**：泛型是 Java 的**编译期检查 + 语法糖**——编译器用它保证"你不会往 List\<String\> 里塞 Integer"，然后**把类型参数擦成 Object（或上界）**，运行时 `List<String>` 和 `List<Integer>` 就是**同一个类**；同时编译器在"取出来"的地方**自动插入强制转换**、在重写泛型方法的地方**生成桥接方法**来兜底多态。

#### 关键点

**1. 那行代码输出 `true`**

```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass()); // true —— 都是 class java.util.ArrayList
```

泛型只在编译期存在，运行时 JVM 里只有一个 `ArrayList.class`。这就是"泛型信息**不进入运行时的对象**"的直接证据。

**2. 擦除规则：擦成什么是有讲究的**

| 泛型声明 | 擦除后 |
|---------|--------|
| `<T>`（无界） | → `Object` |
| `<T extends Number>`（有界） | → 擦成**上界** `Number` |
| `<T extends Comparable<T> & Serializable>` | → 擦成**第一个上界** `Comparable` |

**擦掉了**：类型参数本身——字段声明、方法签名中的 `T` 都变成上界/Object。
**留下了**（三个出口，都叫**签名级保留**）：
- 类的 **`Signature` 属性**（字节码里保留完整泛型签名）→ 这就是**反射能拿到泛型信息**的原因：`getGenericSuperclass()`、`Field.getGenericType()` 能读出 `ArrayList<String>` 里的 `String`——信息存在 class 文件元数据里，只是不在对象运行时类型里；
- **局部变量上下文**：`List<String> list = new ArrayList<>()` 这行，编译器知道 `list` 的静态类型，所以 `list.add(123)` 编译报错——**编译期检查靠的是引用的静态类型，不是对象**。而反射绕过了静态检查，直接调底层 `ArrayList` 的 `add(Object)`，所以运行时拦不住：

  ```java
  List<String> list = new ArrayList<>();
  list.getClass().getMethod("add", Object.class).invoke(list, 123); // 成功塞入
  System.out.println(list);      // [123]
  // System.out.println(list.get(0)); // ClassCastException —— 见第 3 点
  ```

**3. 编译器偷偷插入了强转（checkcast）**

擦除后 `get(int)` 返回的是 `Object`，但你声明的 `String s = list.get(0)` 编译器能直接赋值——因为它在字节码里自动插入了一条 `checkcast java/lang/String`：

```java
// 源码：String s = list.get(0);
// 字节码等价于：Object tmp = list.get(0); String s = (String) tmp;  ← 编译器生成
```

所以"泛型免强转"不是魔法，是**编译器替你写了强转**。上面的反射案例塞入 Integer 后，遍历时 checkcast 失败，`ClassCastException` 才在**取值处**爆出来——而不是塞入时。这也是泛型被吐槽"不如 C# 真泛型"的根源：Java 是伪泛型，C# 的 `List<int>` 运行时是真有独立类型的。

**4. 桥接方法（Bridge Method）与 PECS**

```java
class StringList extends ArrayList<String> {
    @Override
    public boolean add(String s) { return super.add(s); }
}
```

擦除后父类方法签名是 `add(Object)`，而子类写的是 `add(String)`——按 JVM 规则这**不构成重写**（参数类型不同）。为了保住多态（父类引用 `List<String>` 调用 `add` 时能分派到子类），编译器在子类里**合成一个桥接方法**：

```java
// 编译器生成（javap -c StringList 可见）：
public boolean add(Object s) {          // 桥接方法：签名对齐父类
    return add((String) s);             // 强转后转发到真正的方法
}
```

`Collections.max()`、`Comparable` 实现、协变返回类型重写，都靠桥接方法支撑。可通过反射验证：`method.isBridge()` 为 true。

**PECS（Producer Extends, Consumer Super）**：`? extends T` 是生产者（只往外读，读出按 T 处理），`? super T` 是消费者（只往里写）。本质都是擦除的补丁——Java 数组是协变的（`Integer[]` 是 `Number[]` 子类，但写入会 ArrayStoreException），而泛型设计成**不变**（`List<Integer>` 不是 `List<Number>` 的子类）以保证类型安全，想要"某个方向的灵活性"就只能用通配符表达。

#### 深入理解

类比**体检表**：泛型就像体检表上预先印好的"此列只能填身高(cm)"——填错**发下去当场就被拦下**（编译期检查）；但表交回档案室后（运行时），所有表都变成一样的白纸（擦除），管理员反射塞了一条"体重 70kg"进去也没人拦（反射绕过）；等你想"按表格读数"时才发现对不上（取值处 ClassCastException）。`Signature` 属性则是表头那行小字——白纸归白纸，**备注栏里还留着原格式**，所以反射的 `getGenericType()` 能读回来。

记忆锚点一句话：**泛型三件套 = 编译期查静态引用 + 擦除换强转（checkcast）+ 桥接法保多态；反射能塞、取值必炸，Signature 留痕让反射还能看**。

#### 代码示例

一个把"擦除、留痕、桥接、PECS"四个考点串起来的完整示例：

```java
import java.lang.reflect.*;
import java.util.*;

public class GenericDemo {

    // 泛型信息保留在 Signature 属性中 → 反射可读
    static class StringList extends ArrayList<String> {
        @Override public boolean add(String s) { return super.add(s); }
    }

    public static void main(String[] args) throws Exception {
        // 1. 擦除证据：Class 相同
        List<String> a = new ArrayList<>();
        List<Integer> b = new ArrayList<>();
        System.out.println(a.getClass() == b.getClass());   // true

        // 2. 反射绕过编译期检查：塞入成功，取值才炸
        a.getClass().getMethod("add", Object.class).invoke(a, 123);
        System.out.println(a);                              // [123]
        try { String s = a.get(0); }                        // 编译器插入的 checkcast 在这里爆
        catch (ClassCastException e) { System.out.println("取值处 CCE"); }

        // 3. 反射读 Signature 留痕
        Method m = StringList.class.getMethod("add", Object.class);
        System.out.println(m.isBridge());                   // true —— 桥接方法

        // 4. PECS：生产者用 extends 读，消费者用 super 写
        List<Integer> src = List.of(1, 2, 3);
        List<Number> dst = new ArrayList<>();
        copy(src, dst);              // src 是生产者(? extends Integer)，dst 是消费者(? super Number)
        System.out.println(dst);     // [1, 2, 3]
    }

    // 经典 PECS 签名：JDK 的 Collections.copy 就是这么写的
    static void copy(List<? extends Number> src, List<? super Number> dst) {
        for (Number n : src) dst.add(n);
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "泛型运行时也生效，List\<String\> 装不了 Integer" | 运行时只有一个 ArrayList.class，**反射能塞**，炸点在取值的 checkcast | 泛型是编译器的管家，不是运行时的保安 |
| "类型擦除后泛型信息全丢了" | **Signature 属性保留**，反射 getGenericType() 能读回完整泛型 | 对象里没，class 文件里有 |
| "`T t = list.get(0)` 不强转是因为 JVM 智能" | 是**编译器自动插入了 checkcast 强转** | "免强转"只是编译器代劳 |
| "子类重写 add(String) 就正常重写了" | 擦除后父类是 add(Object)，**靠编译器生成的桥接方法转发**才算重写 | javap 里 isBridge()==true 的那个就是 |
| "Java 泛型和 C# 泛型是一回事" | Java 是**伪泛型**（编译期语法糖），C# 是真泛型（运行时独立类型） | `a.getClass()==b.getClass()` 的输出就是分水岭 |
| "泛型通配符 `? extends` 也能 add" | extends 的列表**不能写入**（除了 null），只能读——PECS 的 Producer 侧 | 能读不能写 = extends；能写不能读出具体类型 = super |

---

### 🔗 关联知识

- **与 014 题成对**：enum 和泛型是 Java 两大经典"语法糖"考题，面试官常连着问"还知道哪些语法糖"（自动装箱拆箱、增强 for、变长参数、try-with-resources、字符串拼接的 StringBuilder 化）——本题可作为系列收官
- **向下衔接**：集合模块讲 `Collections.copy/src/dst`、`Comparator` 时直接复用本题的 PECS 结论；反射模块里 `getGenericSuperclass()` 解析 `TypeReference<T>`（Jackson/FastJSON 的 `new TypeReference<List<User>>() {}` 能拿到泛型——**靠的就是 Signature 留痕 + 匿名子类**，这是泛型擦除知识最高频的实战落点，答出来直接加分）
- **对比记忆**：数组协变（可写会 ArrayStoreException）vs 泛型不变（PECS 补灵活）——一道题把两者串起来答，显出体系感
- **笔试高频变体**："能不能 `new T()`？"——不能，T 擦成 Object 后运行时不知道具体类，只能通过 `Class<T>` 参数或工厂传入


---

## 016. 重载 vs 重写的本质：Java 的方法调用是怎么分派的？为什么"编译看左边，运行看右边"？invokevirtual 在方法表里做了什么？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-09

### 📋 题目

上一题讲泛型擦除时提到：编译器会为泛型方法生成"桥接方法"来兜底多态，而编译期检查靠的是**引用的静态类型**。面试官顺着这条线往下追：

> "你说'编译期看的是引用的静态类型'——那我考考你对**方法调用**的理解：
>
> ```java
> class Animal { void eat(Animal a) { System.out.println("animal"); } }
> class Dog extends Animal {
>     void eat(Animal a) { System.out.println("dog-eat-animal"); }     // 重写
>     void eat(Dog d)   { System.out.println("dog-eat-dog"); }         // 重载
> }
> Animal a = new Dog();
> a.eat(new Dog());
> ```
>
> 1. 这段输出什么？为什么？重载（overload）和重写（override）分别发生在**编译期还是运行期**？依据是什么？
> 2. JVM 层面：`invokevirtual` 指令执行时分哪两步？"运行看右边"的'查找'具体在什么结构里查？接口方法为什么比类方法慢一点？
> 3. `static`、`private`、`final`、构造器各用哪条 invoke 指令？它们为什么**不存在动态分派**？这和'静态方法不能被重写只能被隐藏'是一回事吗？
> 4. 追问：上一题说的**桥接方法**，在分派机制里扮演什么角色？`Method.invoke` 反射调用一个重写方法，最终走的也是 invokevirtual 吗？"

---

### ✍️ 参考答案

**一句话讲透本质**：方法调用分两步走——**编译期按"引用的静态类型 + 参数静态类型"决定调用哪个签名（重载 = 静态分派，写死在字节码里），运行期按"对象的实际类型"在方法表里决定执行哪个版本（重写 = 动态分派）**，这就是"编译看左边、运行看右边"。

#### 关键点

**1. 那段代码输出 `dog-eat-dog`——这是最容易翻车的题**

```java
Animal a = new Dog();
a.eat(new Dog());   // 输出：dog-eat-dog ！不是 dog-eat-animal
```

分两步推理：
- **编译期（重载决议，静态分派）**：引用 `a` 的静态类型是 `Animal`，参数 `new Dog()` 的**静态类型是 Dog**。候选方法在 `Animal` 里只有 `eat(Animal)`——注意编译器只看 `Animal` 这个类有哪些方法（`eat(Dog)` 在 Dog 里，编译期不可见）。所以字节码是 `invokevirtual Animal.eat(Animal)`，**方法签名在这一刻就锁死了**。
- **运行期（重写决议，动态分派）**：`a` 指向的对象实际类型是 `Dog`，Dog **重写**了 `eat(Animal)`，于是执行 Dog 的重写版 → 输出 **`dog-eat-animal`**。`eat(Dog)` 这个重载方法在编译期就不可见，运行期永远不会被"重新发现"。

> ⚠️ 关键陷阱：如果把声明改成 `Dog a = new Dog();`，编译期就能看到 `eat(Dog)`，且 `Dog` 参数对 `eat(Dog)` 是**精确匹配**（比 `eat(Animal)` 的向上转型更优），才会输出 `dog-eat-dog`。**重载决议的输入只有静态类型，运行期永远不会"重新选择重载"。**

记忆口诀：
- **重载 = 编译期**，看**引用静态类型 + 参数静态类型**（"相同签名不同参数"在同一个类里）；
- **重写 = 运行期**，看**对象实际类型**（子类覆盖父类的相同签名）；
- 编译期确定"调哪个签名"，运行期确定"执行谁的实现"。

**2. invokevirtual 的两步查找**

`invokevirtual #n // Method Animal.eat:(LAnimal;)V` 的执行过程：

1. **解析符号引用**（首次执行时，constant pool resolution）：把常量池里的 `Animal.eat(Animal)` 符号引用解析成直接的**虚方法表（vtable）偏移量**——JVM 为每个类生成一张方法表，其中可被重写的方法按**继承链顺序排列**（父类方法在前，子类重写的方法占据**同一个槽位**）；
2. **动态分派**：取栈顶的**实际对象**（`a` 指向的 Dog 实例），沿对象头里的类型指针找到 `Dog` 的方法表，**在编译期确定的槽位上直接取方法入口地址**调用——所以动态分派其实很快，就是一次数组下标访问。

接口方法（`invokeinterface`）为什么慢一点：类方法表槽位是稳定的，接口多实现时**不同实现类里同一接口方法的槽位可能不同**（一个类能实现多个接口，接口方法在表里的布局没法统一），所以要查**接口方法表（itable）**做一次小搜索，没法像 vtable 那样固定偏移直达。JIT 内联缓存（inline cache）会把单接收者的调用退化成一次类型检查来优化。

**3. 五条 invoke 指令，谁没有动态分派**

| 指令 | 适用场景 | 分派方式 |
|------|---------|---------|
| `invokestatic` | 静态方法 | 静态（类确定） |
| `invokespecial` | 构造器 `<init>`、`private` 方法、`super.xxx()` | 静态（不查实际类型） |
| `invokevirtual` | 普通实例方法 | 动态（vtable） |
| `invokeinterface` | 接口方法 | 动态（itable） |
| `invokedynamic` | lambda / 动态语言 | 由 Bootstrap Method + CallSite 决定 |

`static` / `private` / 构造器**没有动态分派**的原因：它们**不可能被子类"重新绑定"**——静态方法属于类不属于对象；`private` 不参与多态（子类写一个同名 private 方法是**新方法，不是重写**）；构造器天然只属于"正在 new 的那个类"。`final` 方法仍用 `invokevirtual`（语义上可分派），但 JIT 敢于激进内联，因为不存在运行期改写的可能。

这正是"**静态方法被'隐藏'（hide）而非重写（override）**"的机制根源：

```java
class P { static void hi() { System.out.println("P"); } }
class C extends P { static void hi() { System.out.println("C"); } }
P p = new C();
p.hi();  // 输出 P —— invokestatic，编译期就绑定到 P，跟对象无关
```

**4. 桥接方法与反射**

- **桥接方法在分派里的角色**：015 题的例子 `class StringList extends ArrayList<String>` 中，编译器生成 `add(Object)` 桥接方法，方法体是 `add((String) x)`。当调用方持有 `List` 引用（擦除后签名是 `add(Object)`），动态分派落到 StringList 的**方法表槽位**——这个槽位上放的就是桥接方法，由它**强转后转发**给真正的 `add(String)`。桥接方法 = 擦除 world 与多态分派 world 之间的**适配器**（它会被标记 `ACC_BRIDGE | ACC_SYNTHETIC`）。
- **反射调用**：`Method.invoke` 对普通虚方法最终走 `invokevirtual` 语义（按接收者的实际类型分派）；对静态方法走 `invokestatic` 语义。JDK 内部通过 `MethodAccessor`（旧版生成字节码 / 新版 `MethodHandles`）实现，但**语义与 invokevirtual 一致**——反射不会绕过动态分派。

#### 深入理解

用"快递单"类比：编译期填的是**收件地址格式**（方法签名）——这是写在面单上的，不能改；运行期快递公司按**实际门牌号**（对象实际类型）找到对应的人来签收（执行哪个版本）。重载是在**填面单时**就决定了选哪个"地址模板"，运行期不会再改模板；重写只是同一模板下"谁来执行"的问题。

方法表槽位记忆：**父类方法占前排座位，子类重写就"坐同一个座位换个人"**——所以子类重写方法的 vtable 索引与父类一致，动态分派只需一次下标访问。这也是为什么**不能降低重写方法的访问权限**（子类必须能接住父类的调用约定）。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "重载也是运行期多态" | 重载是**编译期**静态分派，与运行期对象无关 | 运行期只决定"重写"谁执行 |
| "重载看运行期参数的实际类型" | 重载只看**参数的静态类型**，且编译器只查引用静态类型可见的方法 | `a.eat(new Dog())` 里 a 是 Animal 就看不到 eat(Dog) |
| "private 方法可以被重写" | private 方法不参与多态，子类同名方法是**新方法** | invokespecial 静态绑定 |
| "static 方法被子类定义同名方法 = 重写" | 是**隐藏**（hide），按引用静态类型调用 | p.hi() 输出父类版本 |
| "反射能绕过动态分派直接调目标方法" | 反射语义与 invokevirtual 一致，仍按实际类型分派 | 反射只是入口不同，不是另一套规则 |

---

### 🔗 关联知识

- **015 泛型擦除**：桥接方法是"擦除签名"与"多态分派"的适配层——泛型、重写、方法表三者在这里交汇；
- **013 类初始化**：`invokespecial` 里构造器 `<init>` 与 `<clinit>` 是仅有的两个 JVM 保留方法名；
- **Java 集合框架**：`equals/hashCode` 重写后 HashMap 的行为——重写必须保持约定（下一模块高频题的前置）；
- **JVM 模块**：方法内联（final/private/static 方法 JIT 散热更好）、`invokedynamic` 与 lambda 的实现；
- **设计模式**：模板方法、策略模式全靠动态分派实现"运行期换实现"。


---

## 017. 异常体系的本质：checked 和 unchecked 到底在区分什么？finally 里的 return 会发生什么？try-with-resources 帮你做了哪些事？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-10

### 📋 题目

前几题聊了泛型、分派和类初始化，都是"编译器替你做了什么"这条线。异常也是一样——面试官常从一段代码切入：

> ```java
> public static int test() {
>     try {
>         int a = 1 / 0;
>         return 1;
>     } catch (ArithmeticException e) {
>         return 2;
>     } finally {
>         System.out.println("finally");
>     }
> }
> ```
>
> 1. 这个方法返回什么？`finally` 和 `return` 谁先执行？如果 `finally` 里也写一个 `return 3`，结果变成什么？catch 里 `return 2` 前抛出的异常去哪了？
> 2. `Exception` 和 `Error` 的区别是什么？checked exception（如 `IOException`）和 unchecked（如 `NullPointerException`）这个划分的**设计意图**是什么？为什么 Kotlin、C# 干脆取消了 checked exception？
> 3. `try-with-resources` 展开成字节码后到底做了什么？如果 `close()` 和 try 块体**都抛异常**，为什么"被抑制的异常"不会丢失？手写 try-finally 模拟它容易踩什么坑？
> 4. 追问：`finally` 一定执行吗？有没有例外情况？`System.exit(0)` 和 JVM 崩溃（OOM 杀掉进程）分别算不算例外？

---

### ✍️ 参考答案

**一句话讲透本质**：异常机制的核心是**控制流的转移**——try/catch/finally 在字节码层面是一张"异常表"（exception table），而 finally 的可靠性是编译器把 finally 代码**复制到每条出口路径**上实现的；正因为 finally 会被强行插入，在它里面 return 会**覆盖掉原本的返回值、吞掉正在传播的异常**，这是整个异常体系里最经典的坑。

#### 关键点

**1. 返回值与执行顺序**

上面那段代码：

- `1/0` 抛 `ArithmeticException` → 跳到 catch → **先计算返回值 2 并存入局部变量** → 执行 finally（打印 "finally"）→ **再真正返回那个暂存的值**。
- 输出：先 `finally`，方法返回 **2**。

如果 finally 里加了 `return 3`：

```java
public static int test() {
    try {
        int a = 1 / 0;
        return 1;
    } catch (ArithmeticException e) {
        return 2;   // 值 2 已经暂存，但……
    } finally {
        return 3;   // 直接覆盖：方法返回 3，暂存的 2 被丢弃
    }
}
```

- 返回 **3**。finally 的 return 是"最后的决定权"，前面 catch 暂存的返回值直接作废。
- 更危险的是：**如果 try/catch 里还有别的异常没被处理，finally 的 return 会把它整个吞掉**——调用方完全看不到异常，只拿到一个看似正常的返回值。这也是为什么阿里规约明确禁止在 finally 中写 return。

```java
// 吞异常的实锤：
try {
    throw new RuntimeException("出大事了");
} finally {
    return "ok";   // 调用方拿到 "ok"，异常凭空消失，线上排查直接懵
}
```

字节码原理：编译器对 finally 的处理是把 finally 的指令**复制多份**，分别接到 try 正常结束、catch 结束、异常向上抛三条路径的后面；对 return 的处理是先把返回值存到局部变量槽，执行完复制的 finally 后再 `ireturn`。所以"finally 先于 return 执行"不是运行时的魔法，是编译期代码复制的产物。

**2. Exception vs Error、checked vs unchecked**

- `Throwable` 下分两支：**Error**（`OutOfMemoryError`、`StackOverflowError`）表示 JVM 层面的严重问题，程序**不该也无法**捕获恢复；**Exception** 表示程序可以处理的状况。
- checked exception：`Exception` 中除 `RuntimeException` 之外的部分。编译器强制你 catch 或 throws——设计意图是"**可预见、可恢复**的异常（文件不存在、网络断开）必须让调用方显式面对，不许假装没事"。
- unchecked（`RuntimeException` 及其子类）：多为**程序 bug**（空指针、越界、非法参数），恢复方式通常是修代码，强制声明没有意义。

为什么现代语言（C#、Kotlin）取消了 checked exception？实践中的代价：

| 问题 | 具体表现 |
|------|---------|
| 泄漏实现细节 | 接口签名写死 `throws IOException`，换实现（如改成数据库存储）就迫使所有调用方改签名 |
| 鼓励敷衍 | 大量代码写成 `catch (Exception e) {}` 或到处包一层 `RuntimeException` 徒劳地"转译" |
| 函数式不友好 | lambda 里调用 checked 方法没法自然嵌入 `Stream.map()` |
| 误判分类 | "可恢复/不可恢复"常常只有作者自己知道，调用方未必 |

面试要点：**能说出设计意图（强制恢复）+ 能说出它被淘汰的原因（实践中更常被滥用），观点才算完整。**

**3. try-with-resources（Java 7+）**

只要求资源实现 `AutoCloseable`。它展开后的等价代码是：

```java
// 你写的
try (FileInputStream in = new FileInputStream("a.txt")) {
    in.read();
}
// 编译器展开后 ≈
FileInputStream in = new FileInputStream("a.txt");
Throwable primary = null;
try {
    in.read();
} catch (Throwable t) {
    primary = t;
    throw t;
} finally {
    if (in != null) {
        if (primary != null) {
            try {
                in.close();
            } catch (Throwable suppressed) {
                primary.addSuppressed(suppressed);  // 关键：不丢失
            }
        } else {
            in.close();
        }
    }
}
```

- **两个异常都抛**时：try 块的异常为主异常（primary），`close()` 抛的为被抑制异常（suppressed），通过 `Throwable.addSuppressed()` 挂在主异常上，`getSuppressed()` 可取回——**根因和资源关闭失败都不丢**。
- 手写 try-finally 为什么容易踩坑：老式写法里如果 try 抛异常 A、finally 里 `close()` 又抛异常 B，**B 会把 A 顶掉**，真正的根因 A 消失，日志里只看到 `close` 失败，排查方向全错。补救只能层层嵌套 try-catch（代码极丑），try-with-resources 让编译器替你写对。
- 注意一个细节：多个资源声明在同一个 try() 里，**close 的顺序与声明顺序相反**（后开的先关）。

**4. finally 一定执行吗？——不，有明确的例外**

finally 不执行的情况：

1. **JVM 直接终止**：`System.exit(0)` 触发的是 JVM 关闭钩子（shutdown hook），**不会再执行任何未完成的 finally**。
2. **进程被杀死**：`kill -9`、OOM 被 OS 杀进程、断电——JVM 都没了，谈不上执行。
3. **无限阻塞/死循环**：finally 前面的代码永远不结束，finally 自然永远轮不到（严格说不是"不执行"，而是执行不到）。
4. 极端情况：守护线程中，所有用户线程结束后 JVM 退出，守护线程卡在 try 里就死了。

面试答法：**"finally 保证的是'try 块执行完后一定走'，但不保证'程序还活着'——凡是直接干掉 JVM 的场景都不执行。"** 顺带一提 `Runtime.addShutdownHook` 是在 `System.exit` 时唯一还能挣扎一下的机制（如用于刷盘），这也是常被追问的点。

#### 深入理解

把 finally 想象成**编译器的"贴身保镖"**：它把 finally 代码复制粘贴到你每一条退出路径（正常返回、异常返回）的末尾，保证必经。既然是"贴身"，你 return 它能截胡、你抛异常它也能截胡——**权力越大，越不该乱用**，所以规范要求 finally 里只放"释放资源"这种纯粹的事，别放 return 和 throw。

而 try-with-resources 可以理解为编译器生成的**"带善后说明书的标准退出协议"**：主异常为主、close 异常挂副（suppressed），和 git 里 commit 主干、suppressed 像附注一样贴在旁边，信息一条不丢。

#### 代码示例

```java
import java.io.*;

public class ExceptionDemo {
    // 反面教材：finally 里 return 吞异常
    static String bad() {
        try {
            throw new IllegalStateException("真实故障");
        } finally {
            return "ok";   // 异常被吞，故障被掩盖 —— 禁止这样写
        }
    }

    // 正确姿势：try-with-resources + 保留根因
    static String readFirstLine(String path) throws IOException {
        try (BufferedReader br = new BufferedReader(new FileReader(path))) {
            return br.readLine();
        }   // close() 若失败，会作为 suppressed 挂在读文件的异常上
    }

    public static void main(String[] args) throws Exception {
        System.out.println(test());   // 2，且先打印 finally
        System.out.println(bad());    // ok —— 看起来正常，其实炸过
        try {
            throw new RuntimeException("主异常");
        } finally {
            // 演示 suppressed：用 try-with-resources 才会自动挂，手动 addSuppressed 演示
            RuntimeException main = new RuntimeException("主异常2");
            main.addSuppressed(new RuntimeException("close时又炸了"));
            throw main;
        }
    }

    static int test() {
        try { int a = 1 / 0; return 1; }
        catch (ArithmeticException e) { return 2; }
        finally { System.out.println("finally"); }
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "finally 在 return 之后执行，所以 return 后 finally 不跑" | return 先**计算并暂存**返回值，再执行 finally，最后才真正返回 | "先算值→跑finally→再返回"三步走 |
| "finally 里 return 没什么大不了" | 会覆盖暂存返回值、吞掉未处理异常 | finally 只做清理，return/throw 禁入 |
| "catch 了 Exception 就万事大吉" | Error 不是 Exception 的子类，catch (Exception e) 拦不住 OOM | Throwable ⊃ (Error + Exception) |
| "try-with-resources 只是自动 close 的语法糖，异常和手写一样" | 它额外用 addSuppressed 保住了被 close 异常顶掉的根因 | 手写 try-finally 会丢根因 |
| "finally 100% 执行" | System.exit、kill -9、断电时 JVM 直接终止 | finally 保不了已死的 JVM |
| "checked exception 是好设计，unchecked 是偷懒" | 意图是强制处理可恢复异常，但实践里常逼出空 catch 和签名污染 | 知道意图，也知道代价 |

---

### 🔗 关联知识

- **与上一题（016 方法分派）的呼应**：try/catch/finally 编译成异常表 + finally 代码复制，和桥接方法一样属于"编译器替你干活"的家族——泛型（015/010）、内部类对外部类的引用、字符串 switch、自动装箱，全是语法糖，面试可以串成一条线："你写的 Java 和 JVM 执行的字节码之间，隔着编译器的善意。"
- **Spring 事务回滚**：默认只对 RuntimeException 和 Error 回滚（rollbackFor 机制），这就是 checked/unchecked 划分在框架层面的直接体现。
- **Java 7 的另一对搭档**：try-with-resources 和 multi-catch（`catch (IOException | SQLException e)`）同属 Java 7 异常增强；multi-catch 的 e 是隐式 final。
- **addSuppressed / getSuppressed**：Java 7 引入，是 try-with-resources 能保住根因的底层机制。
- **Shutdown Hook**：`Runtime.getRuntime().addShutdownHook()`，System.exit 和正常关闭时执行，kill -9 不执行—— graceful shutdown（如 Kafka 消费者优雅退出）就靠它。
- **后续预告**：Spring 模块里会考"事务什么时候不回滚"，根源就是这里。


---

## 018. Java 到底是值传递还是引用传递？为什么 swap 交换不了两个 int，却能"改"了 List 的内容？深拷贝和浅拷贝怎么落地？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-11

### 📋 题目

这道题几乎是 Java 面试的"见面礼"，但答清楚的人很少。面试官先给两段代码：

```java
// 代码 A
static void swap(int a, int b) {
    int t = a; a = b; b = t;
}
int x = 1, y = 2;
swap(x, y);
// x、y 是多少？

// 代码 B
static void add(List<Integer> list) {
    list.add(100);
    list = new ArrayList<>();   // 重新赋值
    list.add(999);
}
List<Integer> l = new ArrayList<>();
add(l);
// l 里面有什么？
```

1. Java 是"值传递"还是"引用传递"？请给出**准确定义**并据此判断——不要背口号。
2. 用你的解释说明：为什么代码 A 的 swap 失效，而代码 B 里 `list.add(100)` 在调用方"可见"、`list = new ArrayList<>()` 却不可见？这两件事矛盾吗？
3. 顺着对象引用讲拷贝：**浅拷贝（shallow copy）和深拷贝（deep copy）** 的区别是什么？实现深拷贝有哪几种方式（clone 改写、拷贝构造器、序列化），各自的问题是什么？为什么 Effective Java 说"优先用拷贝构造器/工厂而不是 clone()"？
4. 追问：`String` 作为参数传入方法后在方法里"修改"，调用方为什么永远看不到变化？这对"不可变对象做参数最安全"有什么启发？

---

### ✍️ 参考答案

**一句话讲透本质**：Java **只有值传递（pass-by-value）**——传基本类型时拷贝的是"数值本身"，传对象时拷贝的是"引用（地址）的值"；所以你在方法里**改引用指向的对象内容**调用方看得见（两个引用指向同一个对象），但**让参数指向新对象**调用方永远看不见（那是修改副本自己）。

#### 关键点

**1. 定义与判断标准**

- **值传递**：方法收到的是实参的**副本**，方法内对参数（parameter）的重新赋值不影响实参（argument）。
- **引用传递**：方法收到的是实参本身（的别名），方法内给参数赋值**会**改变调用方的变量。C++ 的 `int&`、C# 的 `ref` 才是引用传递。
- 判断标准只有一条：**"在方法里给参数重新赋值，能不能影响调用方的变量"**。Java 里无论传什么都影响不了 → 全是值传递。Java 没有 `ref/out`，也没有指针算术，所以没有任何"传变量本身"的通道。

**2. 两段代码逐行拆解（这是本题的核心得分点）**

代码 A：`swap(x, y)` 把 x、y 的**值 1 和 2** 各拷贝一份进栈帧。方法内交换的是两个局部变量槽里的副本，方法返回时栈帧销毁，x、y 仍是 1、2。**基本类型连"对象内容"都没有，怎么改都白改。**

代码 B 的关键是分清"改对象"和"改引用"：

```java
static void add(List<Integer> list) {   // list 是引用的副本，但和外面的 l 指向同一个对象
    list.add(100);                      // ① 通过副本引用找到了同一个对象，往里加数据 → 调用方看得见
    list = new ArrayList<>();           // ② 只是让"参数这个副本"指向新对象，外面的 l 纹丝不动
    list.add(999);                      // ③ 加到的是新对象上，方法结束就没人引用它了
}
// 最终 l = [100]
```

- ① 生效是因为：**副本引用和原引用指向同一个堆对象**，对对象的操作通过任一引用都能触达。
- ② 不生效是因为：给参数赋值只改了**副本自己**存的那 64 位地址，跟调用方的 l 没有任何关系。
- 这两件事**完全不矛盾**：一个是对"对象"的操作（生效），一个是对"引用变量"的操作（只影响副本）。C 语言的类比最好记：Java 传对象 ≈ **传指针的值（pointer by value）**，`*p = ...`（改指向的内容）调用方看得见，`p = ...`（改指针副本本身）看不见。

**3. 浅拷贝 vs 深拷贝**

| | 浅拷贝 | 深拷贝 |
|---|---|---|
| 复制什么 | 对象本身 + **引用字段的地址**（不复制引用指向的对象） | 对象本身 + **递归复制**引用字段指向的所有对象 |
| 结果 | 原对象和副本**共享**可变子对象，改一处两处都变 | 完全独立，互不影响 |
| 典型实现 | `Object.clone()` 默认行为 | 手写递归 clone / 拷贝构造器 / 序列化往返 |

实现深拷贝的三条路及代价：

1. **重写 clone() + 逐字段深拷贝**：要同时改写所有可变字段类型的 clone（且 `Object.clone()` 是 `native` 的、绕过构造器，final 字段无法在 clone 里重赋值——这正是它被诟病的原因）。`Cloneable` 还是个**空接口**（标记接口），不实现就 clone 会抛 `CloneNotSupportedException`，设计相当别扭。
2. **拷贝构造器 / 拷贝工厂（推荐）**：`new ArrayList<>(original)` 就是现成例子——语义清晰、可以用 final 字段、可以校验，还能顺带做类型转换。Effective Java 的建议：**用拷贝构造器或拷贝工厂代替 clone**。
3. **序列化往返**：对象写出去再读回来（Java 序列化、JSON、Kryo 都行），一条语句得到完整深拷贝，代价是**性能差 + 所有字段必须可序列化 + transient 字段会丢**。适合偶尔用，不适合热点路径。

另外 `Arrays.copyOf`、`System.arraycopy` 对**对象数组**做的也是浅拷贝（只复制引用格子），存的是不可变对象（String、Integer）时浅拷贝等效深拷贝——这是"不可变对象让拷贝变简单"的又一层好处。

**4. String 参数与不可变对象的启发**

```java
static void modify(String s) { s = s + " world"; }   // s = "hello world"，但只改了副本
String str = "hello";
modify(str);
// str 仍是 "hello"
```

- `s + " world"` 会**创建新 String 对象**并让副本引用指向它，原对象纹丝不动——String 不可变性保证了"通过任何引用都改不了对象内容"，所以传 String 天然没有任何副作用。
- 启发（面试加分项）：**可变对象做参数/返回值是防御性编程的重灾区**——返回内部可变 List 前先做防御性拷贝（`List.copyOf(list)`），构造器接收可变对象时也别直接存引用。这就是为什么 JDK 大量 API 返回不可变集合（`Map.of`、`List.copyOf`）：对象不可变，浅拷贝=深拷贝，"改对象"这条副作用通道被整个焊死。

#### 深入理解

把方法调用想象成**给快递员复印了一份地址条**：你在复印件上重新写一个新地址（给参数赋值），原件纹丝不动——这是"改引用"无效的原因；但两个地址条写的**是同一户人家**，快递员按复印件上门把屋里东西换了（`list.add`），你回原件地址一看，东西确实变了——这是"改对象内容"生效的原因。

记忆锚点：**"值传递拷的是变量槽里的 64 位内容——基本类型这 64 位就是数值，对象类型这 64 位就是地址。"** 一句话同时解释两个现象，不用背"基本类型值传递、引用类型引用传递"这种错误口号。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "基本类型值传递，对象是引用传递" | **全部都是值传递**，对象传的是"引用的值" | 判断标准：给参数重新赋值能否影响调用方，永远不能 |
| "list.add 能改说明是引用传递" | 那是"通过引用副本改共享对象"，不是"改调用方的变量" | 改对象 ≠ 改引用变量 |
| "`list = new ArrayList<>()` 后调用方的 l 也变新对象" | 副本指向新对象，原引用不动 | 别名赋值只改自己那份 |
| "实现 Cloneable 重写 clone 就是深拷贝" | 默认 clone 是浅拷贝，深拷贝要逐字段递归 | clone 默认只复制第一层 |
| "clone 是标准的复制手段" | Effective Java：优先拷贝构造器/工厂，clone 设计有缺陷 | new Xxx(other) 比 clone() 香 |
| "String 传进去方法里能拼一下" | 拼接创建新对象，原 String 及调用方变量永不变 | 不可变 = 无副作用 |

---

### 🔗 关联知识

- **001 题（equals/hashCode、Integer 缓存）**：同为对象语义的经典题，Integer 作为参数传入方法同样"改不动"——自动装箱每次返回的都是新对象或缓存对象。
- **005 题（String 不可变）**：本题第 4 问的理论根基——不可变性让"传引用"和"传值"在副作用上等效。
- **016 题（方法分派）**：栈帧局部变量表是"值传递"的发生地——参数就是局部变量槽 0..n，拷贝动作发生在 invoke 时压槽。
- **JVM 模块**：堆（对象本体）与栈（局部变量/引用）的分界，是理解本题的内存模型基础。
- **设计模式**：原型模式（Prototype）依赖 clone；不可变对象策略（String、包装类、`List.of`）是并发安全的基石——多线程模块里"为什么 final/不可变对象不用加锁"会再次出现。
- **防御性拷贝**：与本题第 4 问直接对应，Effective Java 第 39/50 条。


---

## 019. 匿名内部类 vs Lambda：为什么匿名内部类能捕获可变变量，Lambda 却要求 effectively final？这背后是"值快照"还是别的什么？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-12

### 📋 题目

这是 Lambda 普及后面试的新高频题，重点考察你是否真懂"捕获"的底层机制：

```java
public class CaptureDemo {
    public static void main(String[] args) {
        int count = 0;                    // 局部变量

        Runnable r1 = new Runnable() {    // 匿名内部类
            @Override
            public void run() {
                // count++;   // ← 这里编译也报错！（很多人不知道）
                System.out.println("anon: " + count);
            }
        };

        int total = 0;
        Runnable r2 = () -> System.out.println("lambda: " + total);
        // 如果改成 total++ 会怎样？为什么？
    }
}
```

1. **函数式接口（functional interface）的准确定义是什么？** `@FunctionalInterface` 注解是必需的吗？接口里有了 default 方法还算函数式接口吗？`Runnable` 和 `Callable<String>` 的区别一句话说清。
2. 匿名内部类和 Lambda 在**捕获局部变量**上有什么共同限制？代码里 `count++`（匿名内部类里）和 `total++`（Lambda 前）各会发生什么？请给出**底层原因**——它们捕获的是"变量的引用"还是"变量的值副本"？
3. 为什么**成员变量、静态变量就不受这个限制**，可以在 Lambda 里随便改？这说明了"捕获"动作针对的到底是哪一类变量？
4. 追问：`this` 在匿名内部类和 Lambda 里分别指向谁？Lambda 是匿名内部类的"语法糖"吗——编译后同样生成 `Xxx$1.class` 吗？`invokedynamic` 在这里干了什么？

---

### ✍️ 参考答案

**一句话讲透本质**：匿名内部类和 Lambda 捕获局部变量时，捕获的都是**值的副本（拷贝进自己的实例/捕获槽）**——既然拿的是副本，就必须保证"拿走那一刻之后原变量不再变"，否则副本和原变量会不一致，所以 Java 干脆规定：**被捕获的局部变量必须是 final 或 effectively final（从不被重新赋值）**；而成员变量/静态变量不用捕获（通过 `this` 或类引用每次实时读取），自然可以随便改。

#### 关键点

**1. 函数式接口**

- 定义：**有且只有一个抽象方法（Single Abstract Method, SAM）** 的接口。`default` 方法和 `static` 方法**不计入**，但会与 Object 的 public 方法（如 `equals`）重名的也不计入。
- `@FunctionalInterface` **不是必需的**，它只是编译期校验器（声明了这个注解但有两个抽象方法就报错），加不加接口都是函数式接口。
- `Runnable`：无参无返回 `void run()`，**不抛受检异常**；`Callable<V>`：无参有返回 `V call()`，**可以抛 Exception**——本质区别是"有没有结果、能不能抛受检异常"，这也是 `submit(Runnable)` 和 `submit(Callable)` 在线程池模块的伏笔。

**2. 为什么局部变量必须是 effectively final——核心在"捕获的是副本"**

- `total++` 会让 `total` 不再是 effectively final，编译直接报错：*"local variables referenced from a lambda expression must be final or effectively final"*。匿名内部类里对 `count++` 同理（很多人以为这只是 Lambda 的新限制，其实匿名内部类从 Java 1.1 起就一样）。
- 底层原因：局部变量活在**栈帧**里，方法一返回就销毁；而 Lambda/匿名类对象可能**活得比方法久**（逃逸到别处、被异步线程执行）。所以编译器把被捕获的变量**复制一份**存进对象：
  - 匿名内部类：编译器生成 `Outer$1`，把 `count` 拷成构造参数存为实例字段 `val$count`。
  - Lambda：编译器生成一个**静态/实例方法**（`lambda$main$0`），捕获的变量通过 `invokedynamic` 在运行时拼进合成类（名字形如 `Lambda$$Lambda/0x…`）的捕获字段。
- 既然传的是**副本**，如果原变量之后还能改，就会出现"两个值不同步"的诡异状态（线程可见性更是无法保证——副本拷进堆对象后没有同步机制）。Java 的选择不是发明"引用捕获 + 同步"这种复杂机制（Kotlin/C# 有 ref 闭包和另一种取舍），而是**一刀切：要求被捕获变量在捕获后不可再变**，副本即真相，简单且线程安全。
- 想绕过限制的惯用法：**单元素数组** `int[] box = {0}; box[0]++`（改的是数组对象的内容，数组引用本身没变）或 `AtomicInteger`——面试能说出来说明真踩过坑。

**3. 为什么成员变量不受限**

- 实例字段/静态字段存**堆**里，生命周期跟着对象/类走，不需要"捕获"。Lambda 里读写 `this.count` 只是把 `this` 捕获了（副本是 this 引用的值），字段每次都是**实时解引用**读取的最新值——所以可以随便改。
- 这直接回答了"捕获针对谁"：**只针对栈上的局部变量**。类比：局部变量像"会议结束后就撕掉的便签"，要带出去只能复印一份（副本），复印件当然不许涂改；字段像"会议室墙上贴的公告"，人走到哪都能回头去看最新版。

**4. this 指向 + 是不是语法糖 + invokedynamic**

| | 匿名内部类 | Lambda |
|---|---|---|
| `this` 指向 | **内部类实例自己**（`Outer.this` 才是外部） | **外围类实例**（没有自己的 this） |
| 编译产物 | 独立的 `Outer$1.class` | **没有独立 class 文件**，只生成私有方法 + indy |
| 实现机制 | 编译期生成类 | **运行期**由 `LambdaMetafactory` 用 `invokedynamic` 生成 |

- Lambda **不是**匿名内部类的语法糖：语法糖意味着编译期翻译成固定字节码，而 Lambda 走 `invokedynamic`——字节码里只有一条 indy 指令 + 一个 `lambda$main$0` 私有方法，**类是第一次执行到这条指令时才由 `LambdaMetafactory.metafactory()` 在运行期动态生成的**（用 `Unsafe.defineAnonymousClass`/隐藏类，甚至不出现 `getClass().getName()` 常规名字）。这样 JDK 升级可以随时换更优的实现策略（比如无状态 Lambda 返回单例），这是 indy 相对匿名类的核心优势。
- 代价：首次执行 Lambda 有 indy 引导开销，但之后调用走的是普通 invokevirtual，JIT 友好；无捕获（非捕获型）Lambda 会缓存为单例，`Runnable r = () -> {}` 多次求值拿到同一个实例。

```java
import java.util.concurrent.Callable;
import java.util.concurrent.atomic.AtomicInteger;

public class CaptureDemo {
    private int fieldCount = 0;                 // 成员变量：不受限

    public static void main(String[] args) throws Exception {
        int total = 0;                          // effectively final ✓
        // total++;                             // ✗ 编译错：不再是 effectively final

        int[] box = {0};                        // 惯用法①：单元素数组
        AtomicInteger ai = new AtomicInteger(); // 惯用法②：AtomicInteger
        Runnable r = () -> {
            box[0]++;                           // 改数组内容，box 引用本身没变 → 合法
            ai.incrementAndGet();
        };
        r.run();

        // this 的差异
        class Outer {
            Runnable anon = new Runnable() {
                public void run() {
                    // System.out.println(this == Outer.this); // false：this 是 $1 实例
                }
            };
            Runnable lambda = () -> System.out.println(this == null); // this 就是 Outer 实例
        }

        // Callable vs Runnable
        Callable<String> c = () -> "result";    // 有返回值、可抛受检异常
        Runnable rr = () -> System.out.println("no return");
    }
}
```

#### 深入理解

记忆锚点：**"局部变量被捕获 = 被复印一份带走；复印件不许涂改（effectively final）；墙上公告（字段）随时可看最新版。"** 一个类比同时解释了"为什么必须 final"和"为什么字段不受限"。

再记一个对比：**匿名内部类是"编译期造好的房子"（$1.class），Lambda 是"运行期按图纸现盖的房子"（indy + LambdaMetafactory）**——图纸（方法体）编译期定好，房子运行期才盖，所以 JDK 能随时优化盖法。

关联已学：015/010 的泛型擦除讲了"编译期信息丢失"，本题反过来——indy 是"把决策推迟到运行期"的另一把刀；009 的动态代理里 JDK Proxy 也是运行期生成类，与 LambdaMetafactory 思路同源。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "只有 Lambda 要求 effectively final，匿名内部类可以随便改" | 两者都要求，匿名类从 1.1 起就这样 | 限制来自"捕获副本"，与写法无关 |
| "捕获的是变量的引用" | 捕获的是**值的副本**，拷进对象字段 | 所以才要求不可变，防止副本失真 |
| "@FunctionalInterface 必须加" | 只是编译期校验，不加也是函数式接口 | 注解是检查器不是开关 |
| "Lambda 是匿名内部类的语法糖" | 语义糖≠语法糖：无独立 class 文件，indy 运行期生成类 | `getClass()` 名字都长得不一样 |
| "成员变量也要 effectively final" | 字段不捕获、实时读，随便改 | 限制只针对栈上局部变量 |
| "不能改就用 Integer/字符串拼接绕" | 正确姿势是 `AtomicInteger` 或单元素数组 | 改容器/对象内容 ≠ 重新赋值引用 |

---

### 🔗 关联知识

- **009 题（动态代理）**：同为"运行期生成类"，JDK Proxy 与 LambdaMetafactory 都靠运行期字节码；理解本题后看 Proxy 的 `proxyClassCache` 会非常顺。
- **015/010 题（泛型擦除）**：编译期/运行期的边界是 Java 语言的母题——擦除是"编译期丢信息"，indy 是"运行期补决策"。
- **016 题（方法分派）**：indy 最终生成的类，其方法调用仍走 invokevirtual/invokeinterface 的常规分派。
- **多线程与并发模块**：`Runnable`/`Callable` 的区别在线程池 submit 中落地；"捕获副本无同步"正是闭包并发陷阱的根源。
- **Stream 模块（后续）**：函数式接口四大基石 `Function/Consumer/Supplier/Predicate` 全靠本题的 SAM 概念支撑。


---

## 020. 异常处理的深水区：finally 里的 return 会怎样？try-with-resources 为什么能"压制"异常？checked 异常到底解决了什么问题？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-13

### 📋 题目

异常处理人人会用，但面试考的是**字节码层面的执行顺序**和**设计取舍**。先看一段"著名陷阱"代码：

```java
static int trap() {
    int x = 1;
    try {
        return x;          // ①
    } finally {
        x = 99;            // ②
    }
}
// trap() 返回多少？

static int trap2() {
    try {
        return 1;
    } finally {
        return 2;          // ③ finally 里 return
    }
}
// trap2() 返回多少？①处的 return 去哪了？
```

1. 上面两段代码各返回多少？请解释**底层机制**——`return x` 执行时到底发生了什么（先把什么放到哪里，再做什么）？为什么 ② 的赋值"无效"，而如果 ② 改成 `return 99` 就"有效"？
2. **finally 里的 return/throw 为什么是"最佳实践黑名单"第一项？** 它会把 try/catch 里抛出的异常怎么样？这对排查线上问题有什么灾难性影响？
3. **try-with-resources（TWR）**：`try (BufferedReader br = new BufferedReader(f)) { ... }` 编译后到底生成了什么？如果 try 块和 `close()` **各自都抛异常**，最终看到的是哪个？另一个去哪了（关键词：suppressed）？和手写 `finally { br.close() }` 相比解决了什么痛点？
4. 追问（设计层）：checked 异常（如 `IOException`）和 unchecked 异常的取舍——为什么 Kotlin/C# 干脆取消了 checked 异常？`SQLException` 这类" checked + 大量没人处理"的异常暴露了什么设计问题？实际项目里"异常翻译/包装"（catch 后包成 RuntimeException 抛）的正确姿势是什么？

---

### ✍️ 参考答案

**一句话讲透本质**：`return x` 不是一步动作——它先**把 x 的值复制到栈顶的返回值槽**，再执行 finally，最后 `ireturn` 返回那个**早已复制好的值**，所以 finally 里对局部变量赋值拦不住它；但 finally 里再写 `return` 会**覆盖返回值槽**并**吞掉** try/catch 里正待重抛的异常——这就是它被拉进黑名单的原因。

#### 关键点

**1. 两段代码的结果与底层机制**

- `trap()` 返回 **1**。字节码顺序是：`iload_1` → `istore_2`（把 x=1 复制进局部变量表的"返回值槽"）→ `x = 99`（finally 内容被编译器**复制三份**插入到正常路径和两个异常路径）→ `ireturn`（返回的是返回值槽里的 1）。finally 只是**在返回前插入了额外代码**，没有机会改那个已复制的值。
- `trap2()` 返回 **2**，且 try 里的 `return 1` **被整体丢弃**。finally 里的 return 会**直接终止方法**：返回值槽被 2 覆盖，如果 try 块当时是靠抛异常走到 finally 的，异常会被**无声吞掉**，方法正常返回——调用方根本不知道发生过异常。
- 对比记忆：`x = 99` 拦不住 return（值已复制）；`return 99` 拦得住（覆盖返回值槽）；`throw` 更狠（连异常都能吃掉）。**finally 里能"改变结局"的只有 return/throw 这类流程控制语句**，普通赋值不行。
- 反模式修复：需要 finally 影响结果时，别在 finally 里写 return，把结果放进一个变量、只保留一处 return。

**2. finally return/throw 为什么是黑名单第一项**

```java
try {
    process();              // 抛 NullPointerException
} finally {
    return 0;               // ✗ NPE 被彻底吞掉，日志里什么都没有
}
```

- 线上排查的灾难：异常被 finally **无声吞没**，日志无痕、监控无报、用户拿到一个"看起来正常"的结果——这类 bug 平均排查时长远超普通异常。阿里 Java 开发手册/《Effective Java》第 49 条都明令禁止：**不要用 return、continue、break 离开 finally 块**。
- 即使 finally 只是抛新异常（不是 return），也会让原异常**丢失**（新异常的 cause 链上没有原异常），同样算反模式。

**3. try-with-resources：编译器替你写的 finally**

手写版的老问题：

```java
BufferedReader br = new BufferedReader(f);
try {
    return br.readLine();
} finally {
    br.close();             // 痛点①：close() 抛的异常会"顶掉"try 块里的原异常
}                           // 痛点②：br 为 null 时还要判空；多个资源时层层嵌套
```

TWR 编译后等价于：

```java
// 编译器生成（伪代码）
BufferedReader br = new BufferedReader(f);
Throwable primary = null;
try {
    return br.readLine();
} catch (Throwable t) {
    primary = t; throw t;
} finally {
    if (br != null) {
        if (primary != null) {
            try { br.close(); }
            catch (Throwable suppressed) {
                primary.addSuppressed(suppressed);   // ★ 关键：挂在主异常身上
            }
        } else {
            br.close();      // try 块没异常，close 抛的就是主异常
        }
    }
}
```

- **谁当主角**：try 块的异常是"主异常"（primary），`close()` 的异常是"被抑制异常"（**Suppressed Exception**）——通过 `Throwable.addSuppressed()` 挂到主异常上，`getSuppressed()` 能取回数组。手写 finally 做不到这一点（close 异常直接顶掉原异常），这是 TWR 的核心价值。
- 要求资源实现 `AutoCloseable`（Java 7+）；可以同时声明多个资源，close 顺序**与声明相反**（后开先关，符合栈式释放）；Java 9 起允许直接用 final/effectively final 变量：`try (br) { ... }`。
- 自定义资源注意：`close()` 里别抛异常（关流失败一般只该记日志），否则它会变成 suppressed，排查时容易被忽略。

**4. checked vs unchecked：设计取舍**

- checked（`Exception` 子类、不含 RuntimeException）：编译器强制 catch 或声明 throws。**初衷**是"把可恢复的错误写进方法签名"（文件不存在→提示重选）。**现实**是绝大多数 checked 异常没人真正恢复——满是 `catch (Exception e) { log }` 或层层 `throws` 污染签名。`SQLException` checked 但几乎没人 catch 恢复，`RuntimeException` unchecked 却常被认真处理——**"强制"与"有人处理"之间没有必然关系**，这是 checked 机制被诟病的实证。
- Kotlin/C#/Scala 取消 checked 的理由：调用链上强制声明会把实现细节（比如底层换了存储就要加 throws）泄漏进所有上层签名，违反封装。Java 官方态度（Java 7 后新增库也倾向 unchecked + TWR 简化资源处理）实际也在软化。
- 正确姿势（异常翻译）：**分层翻译，别跨层裸抛**——DAO 层 catch `SQLException` 包成自定义 `DataAccessException`（unchecked）抛出， cause 原样传入（`new DataAccessException("...", e)`），日志和上层处理都保留完整链路；规则：**能恢复的 catch，不能恢复的包装上抛，永远不要 catch 后只打一行 log 吞掉，也不要 catch (Exception) 一把梭**。

```java
public class DataAccessException extends RuntimeException {
    public DataAccessException(String msg, Throwable cause) { super(msg, cause); }
}

// DAO 层：checked → unchecked 的翻译边界
public User findById(long id) {
    try {
        return query("select * from user where id=?", id);
    } catch (SQLException e) {
        throw new DataAccessException("查询用户失败 id=" + id, e);  // cause 带上，链路不丢
    }
}
```

#### 深入理解

记忆锚点：**"return = 先把答案装进信封（返回值槽），finally 只是寄出前最后动一动，但除非你再塞一封新的信（finally 里 return/throw），信封里的答案不会被改写。"**

第二个锚点：**"TWR = 编译器替你写了一个'懂礼貌'的 finally——关资源时如果主人已经被咬了（try 抛异常），它只把新咬的记在小本本上（addSuppressed），不让新伤盖住旧伤。"**

关联已学：013 题（类初始化）里 `<clinit>()` 抛异常会导致 `ExceptionInInitializerError` 且类永久不可用——那是"异常发生在特殊时机"的姊妹题；018 题"值传递"的复制思想与本题"返回值槽先复制"一脉相承。

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "finally 一定会执行，所以能在里面改返回值" | 改局部变量无效（值已复制），只有 finally 里 return/throw 才能覆盖结果 | 复制发生在 return 语句执行时 |
| "finally 里 return 只是习惯不好，没什么大碍" | 会**吞掉** try/catch 的异常，线上无痕故障的头号来源 | 流程控制语句覆盖一切 |
| "System.exit() / kill 线程时 finally 也会执行" | exit 直接停 JVM、被 kill -9、线程 stop 都不执行 finally | finally 只保证"方法正常离开路径" |
| "close() 的异常应该和 try 的异常并列看到" | try 异常为主，close 异常为 **suppressed**，要 `getSuppressed()` 才可见 | 主从关系，不是并列 |
| "TWR 只是个语法糖，手写 finally 等价" | 手写 finally 丢失 suppressed 机制且判空繁琐，语义不等价 | 糖在这里是真·改进 |
| "checked 异常更安全，尽量都用 checked" | 强制≠有人处理，跨层 throws 污染签名；工程惯例：可恢复用 checked，其余 unchecked | 看恢复意愿，不看编译器脸色 |

---

### 🔗 关联知识

- **013 题（类初始化与 `<clinit>()`）**：静态初始化块抛 checked 异常只能包成 `ExceptionInInitializerError`——异常与类生命周期的交叉点。
- **018 题（值传递）**：返回值槽"先复制后 finally"与参数按值拷贝是同一套栈帧模型。
- **019 题（Lambda/函数式接口）**：`FunctionalInterface` 的抽象方法不声明受检异常时，Lambda 里不能抛 checked——`Callable` vs `Runnable` 的差异正是 checked 异常在函数式世界的回响。
- **多线程模块伏笔**：线程里抛的异常不会传给主线程——`UncaughtExceptionHandler`、`Future.get()` 把执行期异常包成 `ExecutionException` 抛出，都是"异常边界"主题。
- **Spring 模块伏笔**：`@Transactional` 默认只对 RuntimeException/Error 回滚，checked 异常默认提交——本题"checked vs unchecked 取舍"在事务语义上的直接落地。
- **Effective Java**：第 49 条（finally 里别 return）、第 59 条（了解和使用类库→TWR）、第 70-77 条异常章节。


---

## 21. 为什么重写 equals 必须重写 hashCode？不重写会发生什么？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-12-14

### 📋 题目

为什么 Java 规范要求重写 `equals()` 时必须同时重写 `hashCode()`？请结合 HashMap 的使用场景，说明只重写 `equals()` 不重写 `hashCode()` 会导致什么问题，以及两者需要遵守的契约（contract）是什么。

---

### ✍️ 参考答案

**一句话讲透本质：`equals()` 决定"逻辑上是否相等"，`hashCode()` 决定"存到哪个桶"，哈希容器先按桶找人再按 equals 确认——两者口径不一致，逻辑相等的对象就会被分到不同的桶，永远查不到。**

#### 关键点

- **契约 1（一致性）**：`equals` 相等 ⟹ `hashCode` 必须相等。这是硬性要求，违反它哈希容器直接出错。
- **契约 2（弱一致）**：`hashCode` 相等 ⟹ `equals` 不一定相等（哈希冲突是允许的）。
- **HashMap 的查找流程**：先 `hash(key)` 定位桶 → 链表/红黑树上用 `==` 或 `equals` 逐个比对。桶都进错了，后面的 equals 根本没机会执行。
- **不重写的后果**：默认 `hashCode()` 基于**对象内存标识**（Object.hashCode），两个"内容相同"的对象会得到不同哈希值 → 被放进不同的桶 → `map.get(new Key("a"))` 返回 null，`set.contains()` 返回 false。

#### 深入理解

把 HashMap 想象成一个**图书馆**：

- `hashCode()` = 按书名算出的**书架编号**，先定位到哪个书架；
- `equals()` = 在书架上**逐本比对书名**，确认是不是你要的那本。

如果两本"同名书"（equals 相等）被算到了不同书架（hashCode 不等），管理员只去"正确书架"找——第二个书架上那本他永远不会去看，于是得出"查无此书"。这就是只重写 equals 不重写 hashCode 时 `get()` 返回 null 的本质。

反过来说，**只重写 hashCode 不重写 equals** 也是错的：所有对象都挤到同一个桶（合法，只是退化成链表），但逐个 equals 比对用的还是 Object 默认的"引用相等"，逻辑相等依然判断不出来。

标准写法（IDEA / Lombok `@EqualsAndHashCode` 自动生成的大同小异）：

```java
public class Point {
    private final int x;
    private final int y;

    public Point(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;              // 1. 引用相同直接 true
        if (!(o instanceof Point)) return false; // 2. 类型检查
        Point p = (Point) o;                     // 3. 转型
        return x == p.x && y == p.y;             // 4. 逐字段比较
    }

    @Override
    public int hashCode() {
        // 用参与 equals 的"全部字段"计算，保证 equals 相等则 hashCode 相等
        return 31 * x + y;
    }
}
```

验证问题的最小复现：

```java
Map<Point, String> map = new HashMap<>();
map.put(new Point(1, 2), "A");
// 不重写 hashCode 时：内容相同的另一个对象，get 返回 null！
System.out.println(map.get(new Point(1, 2))); // 期望 "A"，实际 null
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| equals 相等则 hashCode 必须不等/可以不等 | equals 相等则 hashCode **必须相等** | 契约是单向强制的：equals ⟹ hashCode |
| hashCode 相等就是同一个对象 | 只是哈希冲突，还要 equals 确认 | hashCode 相等是"同桶"，equals 相等才是"同人" |
| 只重写 hashCode 不重写 equals 也没事 | 查找时 equals 还是引用比较，照样查不到 | 两个要配套，缺一不可 |
| hashCode 返回固定值（如 1）是个 bug | 不违反契约，只是所有元素退化到一个桶，性能 O(n) | 违反契约才出错，违反"均匀分布"只是变慢 |

---

### 🔗 关联知识

- **HashMap 底层原理**（你的薄弱点）：数组 + 链表/红黑树，put/get 全靠 hashCode 定位——本题就是它的前置知识。
- **Integer 缓存机制**：`Integer` 缓存 -128~127，所以 `==` 在小数值时"碰巧"为 true，但跨出缓存范围就 false——比较包装类型一律用 equals。
- **String 为什么适合做 key**：String 重写了 equals 和 hashCode，且不可变保证 hashCode 稳定，不会"存进去之后哈希值变了找不到"。
- **可变对象做 HashMap key 的坑**：对象入 map 后修改参与 hash 的字段 → 哈希值变了 → get 不到，这是 hashCode 稳定性要求的反面教材。
- **后置延伸**：ConcurrentHashMap、HashSet 的去重逻辑都建立在这套契约之上。

---


---

## 22. String 拼接的真相：为什么循环里用 `+` 拼字符串会拖垮性能？编译器到底做了什么？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-15

### 📋 题目

String 拼接是每个 Java 程序员都写过的代码，但面试考的是**编译器行为 + JVM 层面的代价**。请回答：

1. `String s = "a" + "b" + "c";` 这行代码在编译期发生了什么？运行时还会创建 StringBuilder 吗？
2. 循环中拼接字符串，例如：
   ```java
   String result = "";
   for (int i = 0; i < 100000; i++) {
       result += i;
   }
   ```
   为什么性能极差？请从对象创建次数和内存拷贝的角度分析。
3. 除了手动 new StringBuilder，还有哪些拼接方式？各自适用什么场景？

---

### ✍️ 参考答案

**一句话讲透本质：编译器会把 `+` 翻译成 StringBuilder 的 append 调用（JDK9+ 更激进，直接用 invokedynamic 生成拼接字节码），但循环内拼接时每次迭代都会新建一个拼接器并把已有内容整个拷贝一遍——O(n²) 的重复拷贝才是性能杀手，而不是"创建对象多"本身。**

#### 关键点

- **要点 1（编译期常量折叠）**：`"a" + "b" + "c"` 全是编译期常量，javac 直接折叠成 `"abc"` 塞进常量池，运行时零拼接开销。这也是为什么 `String s = "he" + "llo"; s == "hello"` 返回 true——两个字面量指向同一个池对象。
- **要点 2（非常量的 `+`）**：只要有一个操作数是变量（如 `name + "!"`），编译期就无法合并，就退化为运行时拼接。JDK 8 用 StringBuilder：`new StringBuilder(name).append("!").toString()`；JDK 9+ 改用 invokedynamic（StringConcatFactory），运行时按参数个数和类型动态生成最优的拼接方法，不再创建 StringBuilder 中间对象，直接精确分配长度的 byte[] 一次装满。
- **要点 3（循环为什么慢）**：`result += i` 写在循环体内，编译器只能对**单次** `+` 生成一个新 StringBuilder（或一次 invokedynamic 调用），且初始值是上一轮的 result——每轮都要把已积累的全部字符拷贝到新数组。10 万次循环 ≈ 拷贝总字符量级是 O(n²)，同时产生约 10 万个中间 String + 拼接器对象，GC 压力巨大。
- **要点 4（正确姿势）**：把 StringBuilder 提到循环外，复用同一个实例 append，容量不够时才扩容（约 1 倍增长），总拷贝量降为 O(n)。
- **要点 5（其他方式）**：
  - `String.join(",", list)` / `String.join` 系列：JDK 8+，适合已知分隔符的批量拼接，底层仍是 StringJoiner。
  - `StringJoiner`：需要前缀/后缀时用，如生成 `[a, b, c]` 或 SQL 的 `(...)`。
  - `Collectors.joining()`：Stream 流水线里拼接，语义清晰。
  - `MessageFormat` / `formatted()`：格式化场景，非性能场景。
  - 底层大文本用 `StringBuilder`；多线程共享拼接才考虑 `StringBuffer`（synchronized 加锁，单线程下纯属浪费）。

#### 深入理解

把拼接想象成**搬家**：

- 编译期常量折叠 = 出厂前就打包好，永远不用搬。
- 单次 `+` = 搬一次家，代价可接受。
- 循环内 `+=` = 每买一件新家具就把全部旧家具搬进一个**更大的新房子**，房子越住越大，搬得越来越累——O(n²)。
- 循环外 StringBuilder = 先租一个能扩展的大仓库，家具直接往里放，偶尔扩一次容。

再补一个记忆锚点：**`+` 语法糖在"循环里"就失效了**——编译器的作用域是单条表达式，它看不到你的循环结构，没法帮你把 StringBuilder 提出来。所以"编译器会优化"这句话只在**单条语句内**成立。

#### 代码示例

```java
public class StringConcatBenchmark {

    // ❌ 反例：循环内 +=，O(n²) 拷贝
    static String badConcat(int n) {
        String result = "";
        for (int i = 0; i < n; i++) {
            result += i + ",";   // 每轮：新建拼接器 + 全量拷贝旧内容 + 新String
        }
        return result;
    }

    // ✅ 正解：StringBuilder 提到循环外
    static String goodConcat(int n) {
        StringBuilder sb = new StringBuilder(n * 6); // 预估容量，避免扩容
        for (int i = 0; i < n; i++) {
            sb.append(i).append(',');
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        long t1 = System.nanoTime();
        badConcat(50_000);
        long t2 = System.nanoTime();
        goodConcat(50_000);
        long t3 = System.nanoTime();

        System.out.printf("+=  拼接: %d ms%n", (t2 - t1) / 1_000_000);
        System.out.printf("SB  拼接: %d ms%n", (t3 - t2) / 1_000_000);
        // 典型输出：+= 约 2000~4000ms，SB 约 5~10ms，差距 100~500 倍
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| "`+` 在运行时一定会创建 StringBuilder" | JDK 9+ 已改用 invokedynamic（StringConcatFactory），不再有显式 StringBuilder | 看版本，别把 JDK 8 的结论当永久真理 |
| "编译器会优化，所以 `+` 随便用" | 优化只覆盖单条表达式，循环内的 `+` 每轮都是独立的拼接 | 编译器看不懂你的循环结构 |
| "性能差是因为创建对象太多" | 根因是每轮对已积累内容做全量拷贝，O(n²) | 对象分配快，重复拷贝慢 |
| "StringBuffer 比 StringBuilder 更安全所以要常用" | StringBuffer 的 synchronized 只在多线程共享拼接时有意义，单线程是纯开销 | 拼接结果几乎都是局部变量，用 StringBuilder |
| "字符串拼接是常量池操作，不产生新对象" | 只有编译期常量折叠才进常量池；含变量的拼接运行时必产生新 String | "a"+"b" ≠ "a"+变量 |

---

### 🔗 关联知识

- **String 不可变性**（第 20 题）：正因为 String 不可变，每次"修改"都只能造新对象，才逼出了 StringBuilder 这个可变缓冲区的存在——两题连起来就是一条完整的因果链。
- **equals/hashCode 契约**（第 21 题）：字符串常量池能复用 `"abc"`，靠的正是 String 重写 hashCode 基于内容计算。
- **JVM 模块衔接**：invokedynamic 是 Lambda 和字符串拼接共用的底层机制，进入 JVM 模块后还会再遇到它。
- **StringBuilder 扩容机制**：`Arrays.copyOf` 新容量约为原容量 × 2 + 2，与 HashMap 扩容思想类似——都是"翻倍摊销"策略，可以放在一起对比记忆。


---

## 23. final 关键字的完整语义：修饰类/方法/变量分别在锁什么？为什么匿名内部类和 Lambda 要求 effectively final？final 字段还能保证"安全发布"？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-16

### 📋 题目

`final` 是 Java 中出场率最高的关键字之一，但面试考的是它的**分层语义**。请回答：

1. final 修饰**类**、**方法**、**变量**（含基本类型与引用类型）分别限制了什么？final 引用指向的对象内部状态还能改吗？
2. 为什么匿名内部类和 Lambda 要求捕获的局部变量必须是 effectively final？编译器背后做了什么"手脚"？
3. 除了"不许改"，final 还有一个常被忽略的能力：**final 字段与 JMM（Java Memory Model）的重排序约束**——为什么构造器里赋值的 final 字段能被其他线程"安全发布"地读到，不加 final 就可能读到半初始化对象？

---

### ✍️ 参考答案

**一句话讲透本质：final 的三层语义是"禁继承、禁重写、禁重新赋值"——它锁的是"引用/绑定的指向"，不是"对象的内容"；而 JMM 对 final 字段额外规定"构造器内的 final 写不与该引用的发布重排序"，让 final 对象无需同步就能被其他线程安全读到完整状态。**

#### 关键点

- **要点 1（三个层面）**：
  - 修饰**类**：该类不能被继承（`String`、`Integer` 都是 final 类）。所有方法隐式 final。
  - 修饰**方法**：不能被子类重写（private 方法天然 final 语义，static 方法无多态也谈不上重写）。
  - 修饰**变量**：只能赋值**一次**。基本类型 → 值不变；引用类型 → **引用指向不变，但对象内容可以改**（`final List<String> list = new ArrayList<>(); list.add("a")` 完全合法，`list = new ArrayList<>()` 才报错）。
- **要点 2（effectively final 的原因）**：局部变量是**栈上的值拷贝**。Lambda/匿名内部类如果可能被别的线程执行，或者实例化后生命周期超过外层方法，捕获到的只是**一份副本**——如果在副本上允许修改，外层栈上的原值不会同步，语义混乱。所以 Java 干脆规定：**能捕获的必须是"事实终态"变量**（编译器只放行从未被重新赋值的变量），并且捕获发生在创建时、是值的快照。匿名内部类实现上会把捕获变量拷贝成合成字段（`val$x`），Lambda 则通过 invokedynamic 捕获栈上的值。**想"共享可变状态"就得用数组壳、AtomicInteger 或对象字段**——因为成员变量随实例走，不存在拷贝问题。
- **要点 3（JMM 的 final 语义）**：这是加分项。JMM 规定：
  1. 构造器中对 final 字段的写入，**不能与随后"把这个对象引用赋给其他线程可见的变量"重排序**；
  2. 读 final 字段前如果先读到了对象引用，就保证读到的是构造后的值。

  效果：`final int x = 42;` 在构造器里赋值后，把对象发布出去，别的线程看到引用时 x 必然是 42，**不需要 volatile/synchronized**。如果字段不是 final，理论上另一个线程可能读到 0（默认值）——"半初始化"对象。注意这个保证有个例外：构造器里**把 this 泄漏出去**（如注册监听器），保证就失效了。

#### 深入理解

把 final 想象成**门牌钉死**：

- `final` 引用 = 门牌号焊死在这扇门上，但**屋里的人随便进出**（对象内容可变）——所以 `final List` 依然不是不可变集合，真不可变要用 `List.of()` / `Collections.unmodifiableList()`。
- `final` + 不可变类设计（String 的套路）：final 类（防子类破坏不变式）+ final 字段（防篡改 + 安全发布）+ 不暴露可变引用。三件套缺一不可——这也是 005 题"String 为什么不可变"的底层支撑。
- effectively final 可以这样记：**Lambda 捕获的是"照片"不是"直播"**——照片当然不许改，改了就和实景对不上了。

#### 代码示例（如需要）

```java
import java.util.List;
import java.util.ArrayList;

public class FinalDemo {
    // ① final 实例字段：JMM 安全发布保证
    final List<String> config;

    FinalDemo() {
        this.config = new ArrayList<>();
        this.config.add("enabled");   // 构造器内写 final 字段
        // ⚠️ 例外：这里如果把 this 注册到外部（this 泄漏），final 保证失效
    }

    public static void main(String[] args) {
        final List<String> list = new ArrayList<>();
        list.add("a");                // ✅ 合法：改的是对象内容
        // list = new ArrayList<>(); // ❌ 编译错误：引用指向不能变

        int size = 10;
        Runnable r = () -> System.out.println(size);
        // int size 被捕获——因为它从未被重新赋值，是 effectively final
        // size = 20;                  // 若取消注释，上面 Lambda 立即编译报错

        new Thread(() -> System.out.println(new FinalDemo().config.size()))
            .start();                 // 不加 volatile 也能读到完整初始化的 config
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| final 引用 = 对象不可变 | 只锁引用指向，对象内容随便改 | "final List 依然能 add" |
| final 只是语法限制，没有并发意义 | JMM 给 final 字段额外的重排序约束，天然安全发布 | "final 字段不用 volatile 也能跨线程读" |
| Lambda 能捕获并修改外部局部变量 | 只能捕获 effectively final 的变量，捕获的是值快照 | "想改就用 Atomic 类或实例字段" |
| private/static 方法用 final 修饰很有意义 | 它们本就无法重写（无多态），加了只是冗余 | "final 管的是多态，没多态就没得管" |

---

### 🔗 关联知识

- **String 不可变设计**（Java基础005）：final 类 + final 字段 + 不暴露内部引用，正是不可变类的标准配方。
- **匿名内部类 vs Lambda**（Java基础019）：effectively final 的直接应用场景，本题解释了它背后的"值拷贝"机制。
- **String 常量折叠**（Java基础022）：`final` 编译期常量（`static final String A = "x"`）会被内联到使用处——这也是常量折叠能成立的前提之一。
- **JVM 内存模型 / volatile 与 happens-before**（JVM & 多线程模块）：final 的安全发布只是最低保障，完整语义要靠 happens-before 规则体系。
- **HashMap key 建议用不可变对象**：key 若可变，hashCode 会漂移导致对象"丢失"——final 引用 + 不可变类是根因层面的解法。


---

## 024. 反射的代价：`Method.invoke()` 为什么慢？`setAccessible(true)` 到底放开了什么？为什么说反射能破坏单例又绕过泛型？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-18

### 📋 题目

反射是 Spring、MyBatis、Jackson 等技术的地基，面试从来不问"怎么获取 Class"，问的是它的**代价与边界**。请回答：

1. `Class.forName("x")` 和 `classLoader.loadClass("x")` 有什么区别？`getMethods()` 和 `getDeclaredMethods()` 呢？
2. `Method.invoke()` 为什么比直接调用慢？慢在哪几个环节？JDK 为了让它不那么慢做了什么"膨胀（inflation）"机制？如果高频调用，怎么优化？
3. `setAccessible(true)` 关掉的是哪道检查？有了它能改 `private final` 字段吗？在 JDK 17+ 上还会遇到什么拦路虎？
4. 反射怎么破坏单例？为什么枚举单例免疫？"反射绕过泛型编译期检查"是真的吗？

---

### ✍️ 参考答案

**一句话讲透本质：反射是把"编译期就写死在字节码里的静态调用"改成"运行期按名字查元数据再跳转"——慢在参数装箱、访问检查和调用点无法被 JIT 内联；`setAccessible(true)` 只关掉 Java 层面的访问检查（override 标志），不改变类/字段本身的语义，所以边界在 JDK 强封装、`static final` 常量折叠、enum 的专门限制上。**

#### 关键点

- **要点 1（两个易混的 API 对）**：
  - `Class.forName(name)`：用**调用者的类加载器**加载，并且**触发类初始化**（执行静态代码块）——这就是 JDBC 4.0 之前必须写 `Class.forName("com.mysql.jdbc.Driver")` 的原因：靠它触发驱动类静态块里的 `DriverManager.registerDriver(...)`。`classLoader.loadClass(name)` **只加载（linking 之前），不初始化**。
  - `getMethods()`：只返 **public** 方法，**含继承**来的；`getDeclaredMethods()`：返回**本类声明的所有**（public/protected/包/private），**不含继承**。想拿父类的 private 方法，要 `getSuperclass()` 逐级向上找。
  - 顺带：`Class.newInstance()` 会抛出构造器里的受检异常且只能用无参构造，已废弃；用 `getDeclaredConstructor(...).newInstance(...)`，真实异常会被包装进 `InvocationTargetException`（要 `getCause()` 取）。

- **要点 2（invoke 为什么慢 + inflation）**：
  - `Method.invoke` 内部走 `MethodAccessor`：
    1. 前 **15 次**（`sun.reflect.inflationThreshold`，默认 15）用 `NativeMethodAccessorImpl`，走 JNI 到 JVM 内部去调；
    2. 超过阈值后"**膨胀**"为 `GeneratedMethodAccessor`——**运行期动态生成一份字节码**直接做 invoke，由 `DelegatingMethodAccessorImpl` 做切换。这就是 inflation。
    3. JDK 18 起（JEP 416）核心反射内部改为基于 `MethodHandle` 实现，膨胀机制退出历史舞台，但慢的性质没变。
  - 慢在四处：① **参数与返回值都要装箱成 `Object[]`**，基本类型 `int` 也要 `Integer.valueOf`；② **访问检查**（`override` 为 true 时可跳过）；③ **调用点是多态的、目标是运行期才确定的，JIT 很难内联**；④ 生成 accessor 字节码本身有成本（一次性），生成后还占元空间。
  - 结论：JDK 8 实测 invoke 通常比直接调用慢 **几倍到几十倍**（量级，别背绝对数字），且难以被内联放大。
  - 优化手段：**把 `Method`/`Field` 缓存到静态字段，绝不在循环里 `getMethod`**；高频调用提前 `setAccessible(true)`；性能敏感且调用上百万次的路径，用 **`MethodHandle`**（`lookup().findVirtual(...)` + `invokeExact`，可被 JIT 内联）或 `LambdaMetafactory` 生成函数式接口，比 `Method.invoke` 快一个量级——这是很多框架的"反射热路径优化"套路。

- **要点 3（setAccessible 的边界）**：
  - 它设的是 `AccessibleObject.override = true`，含义是：**跳过 Java 语言层面对 private/protected/包访问的检查**。能读写 private 实例字段、调用 private 方法、用私有构造器 `newInstance`。
  - `private final` **实例**字段：`setAccessible(true)` 后 `Field.set` 是否能改写成"看 JVM 实现与版本"的灰色地带——**非 static、非 record、未被常量折叠**的普通类实例字段在相当多版本上能改成功；但这是**未定义行为**：JIT 可能已把值内联，改了也不会生效。`static final` 基本改不动（编译期常量进常量池被内联）；record 的字段、enum 的常量禁止改写。
  - **JDK 16+ 强封装**：模块默认不再开放内部包，对 JDK 自身类（如 `java.lang.String`、`java.util.ArrayList`）的私有成员 `setAccessible` 会抛 **`InaccessibleObjectException`**，必须启动时加 `--add-opens java.base/java.lang=ALL-UNNAMED`。（JDK 17 默认即此行为。）
  - 结论：`setAccessible` 是"关检查"，不是"改语义"——别用它做业务设计，它是框架和测试的逃生舱。

- **要点 4（破坏单例 / 绕过泛型）**：
  - 单例的私有构造器挡的是"编译期和常规调用"，反射 `getDeclaredConstructor().setAccessible(true).newInstance()` 能再造一个实例 → 单例就不唯一了。**枚举单例免疫**：JVM 在 `Constructor.newInstance` 里对 enum 有硬编码判断，直接抛 `IllegalArgumentException: Cannot reflectively create enum objects`（这也是《Effective Java》推荐枚举单例的原因之一，另一点是序列化安全）。
  - **绕过泛型**：泛型的类型检查只存在于**编译器**，字节码里 `List<String>` 就是 `List`（类型擦除，见 010/015）。反射拿到的 `List.class` 上的 `add` 签名是 `add(Object)`，运行期没有任何东西拦你，于是 `list.add(42)` 能塞进 `List<String>`，等到取出来强转时才 `ClassCastException`。所以反射 + 泛型集合 = 典型的"堆污染（heap pollution）"。

#### 深入理解

- 直接调用 vs 反射，像**拨分机号**和**打电话到总机报名字**：直接调用在编译期就确定了常量池里的方法引用（`invokevirtual #3`），JVM 拿到直接跳；反射是"运行期拿着 `Class` 这本字典按名字查，找到 Method 再决定怎么调"，而且每次都得把参数装进 `Object[]` 的盒子，质检员还要验一遍权限。
- inflation 可以类比 JIT 的"边缘计数"：**先用解释/原生方式凑合，被调热了就生成专用代码**。这也解释了为什么"测反射性能"要跑够次数——前 15 次测的是 native 路径，不代表稳态。
- `setAccessible` 的边界要这样记：**语言约束可以关，JVM 硬规则关不掉**（enum、record、模块系统、常量折叠）。
- 反射抛出的异常往往"套一层"：`InvocationTargetException` 里才是业务异常，日志里看到它第一反应就该是 `getCause()`。

#### 代码示例（如需要）

```java
import java.lang.invoke.MethodHandle;
import java.lang.invoke.MethodHandles;
import java.lang.invoke.MethodType;
import java.lang.reflect.*;

public class ReflectDemo {
    static class Order {
        private String status = "NEW";
        private void ship() { System.out.println("shipped: " + status); }
        public void pay() { System.out.println("paid"); }
    }

    public static void main(String[] args) throws Throwable {
        Class<?> clazz = Class.forName("ReflectDemo$Order"); // 会触发静态初始化

        // ① 私有构造器 + 私有字段
        Constructor<?> ctor = clazz.getDeclaredConstructor();
        ctor.setAccessible(true);
        Object order = ctor.newInstance();

        Field f = clazz.getDeclaredField("status");
        f.setAccessible(true);          // 关掉访问检查，只做一次
        System.out.println(f.get(order)); // NEW
        f.set(order, "PAID");

        // ② 私有方法：Method 提到循环外缓存，setAccessible 也提前设
        Method m = clazz.getDeclaredMethod("ship");
        m.setAccessible(true);
        for (int i = 0; i < 100_000; i++) {
            m.invoke(order);            // 稳态下已膨胀为 GeneratedMethodAccessor
        }

        // ③ 更高频的热路径：MethodHandle，可被 JIT 内联
        MethodHandle mh = MethodHandles.lookup()
                .findVirtual(Order.class, "pay", MethodType.methodType(void.class));
        mh.invokeExact((Order) order);

        // ④ 反射绕过泛型
        java.util.List<String> list = new java.util.ArrayList<>();
        Method add = java.util.List.class.getMethod("add", Object.class);
        add.invoke(list, 42);           // 编译期拦不住的堆污染
        System.out.println(list.get(0)); // 打印时还是 42，取成 String 那刻才 CCE

        // ⑤ 异常会被包一层：invoke 抛出的 InvocationTargetException → getCause()
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 反射慢是因为它走了 native | native 只是前 15 次的临时路径；稳态慢在装箱、访问检查、不能内联 | "膨胀之后还是慢，但慢的原因变了" |
| `Class.forName` 和 `loadClass` 一样 | forName 触发类初始化（跑静态块），loadClass 只加载不初始化 | "JDBC 驱动注册就靠 forName" |
| `getDeclaredMethods` 能拿到父类私有方法 | 只返回本类声明的全部方法，不含继承；父类要逐级 `getSuperclass()` | "Declared 看本类，Methods 看 public+继承" |
| `setAccessible(true)` 就能随便改 final | `static final` 常量折叠改不动，record 字段改不了，JDK 内部类要 `--add-opens` | "关得掉语言检查，关不掉 JVM 硬规则" |
| 私有构造器 + 反射能凭空造任何单例 | 枚举单例造不了，JVM 直接抛异常 | "枚举是单例的最后一道墙" |
| 泛型集合在运行期也是类型安全的 | 类型擦除后只有编译器检查，反射 add 能塞错类型，取出时才 CCE | "泛型是编译期的，堆污染是运行期的" |

---

### 🔗 关联知识

- **注解的本质**（Java基础008）：注解 + 反射是一对——注解只存元数据，靠反射 `getAnnotation` 读出来才"活"起来，Spring 的属性注入就是这么干的。
- **动态代理**（Java基础009）：JDK 动态代理用 `Proxy` + `Method.invoke` 把调用转发给 `InvocationHandler`，反射是它的实现基石。
- **泛型与类型擦除**（Java基础010 / 015）：本题第 4 问的根因，类型检查全在编译期。
- **SPI 机制**（Java基础012）：JDBC 4.0 后 `DriverManager` 用 `ServiceLoader` 也是反射实例化，`Class.forName` 那一步被替代了。
- **枚举与单例**（Java基础014）：枚举单例对反射和序列化双免疫，本题给了反射角度的证据。
- **类初始化顺序**（Java基础013）：`Class.forName` 会触发静态块，是"静态块什么时候跑"的一个真实触发点。


---

## 025. 序列化（Serializable）的设计与边界：空接口为什么能序列化？`serialVersionUID` 一改为什么就炸？反序列化为什么不走构造器、又是怎么把单例打穿的？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-19

### 📋 题目

`Serializable` 是个什么方法都没有的空接口，却被几乎每个企业类的定义挂在类名后面。请回答：

1. `Serializable` 为什么"空着"也能生效？如果没有序列化需求，一个类能不能随便加 `implements Serializable`？说一个加错的真实代价。
2. `serialVersionUID` 到底是干什么的？不显式声明会怎样？为什么改了字段或加了个方法，旧文件/旧客户端就反序列化不了？（`InvalidClassException`）
3. `transient` 和 `static` 字段在序列化时发生了什么？如果一个 `transient` 字段需要被"恢复"，有什么优雅的办法？
4. 反序列化时构造器会不会执行？由此它如何**破坏单例**、怎么修？为什么**枚举**天然免疫？序列化在反序列化侧有什么安全风险（gadget chain）？
5. （选答）`Externalizable` 和 `Serializable` 有什么区别？为什么说"Java 自带序列化适合临时持久化，不适合跨系统协议"？

---

### ✍️ 参考答案

**一句话讲透本质：序列化 = ObjectOutputStream 拿着类的"元数据说明书"（ObjectStreamClass，含 serialVersionUID）把 `non-static`、`non-transient` 的字段逐个写进字节流；反序列化 = 按说明书还原对象，且**不走构造器**、只在类的层级里找可用的无参构造器兜底——所以它绕过了封装，既能造出单例的第二个对象，也能成为攻击者的入口。**

#### 关键点

- **要点 1（空接口是"标记接口"）**：
  - `Serializable` 没有方法，是 **marker interface（标记接口）**：它不提供行为，只是给运行期一个 `instanceof` 判断依据。`ObjectOutputStream.writeObject` 会先查 `obj instanceof Serializable`，不满足直接抛 `NotSerializableException`。
  - 这类接口的价值全在"被框架反射检查"，属于**类型开关**，不是契约行为。
  - **别乱挂**：① 序列化后类结构就基本"冻结"了，不写 `serialVersionUID` 时任何字段改动都可能导致旧数据读不出来（兼容性负担）；② 序列化会把**私有字段全部暴露**在字节流里（安全面扩大）；③ 字段里全是复杂对象时会拖出一串 `NotSerializableException`。Effective Java 的原话是"**慎用 Serializable**"，第一版设计时就该考虑清楚。
  - 真实代价：类挂上 Serializable 后，某些框架（如 Spring 的 `@SessionAttributes`、某些缓存/微服务框架）会默认把对象往 Web 会话、远程调用、磁盘缓存里塞，某天突然因为一个字段不可序列化在**生产环境**才炸。

- **要点 2（serialVersionUID：流的版本号）**：
  - 它写进流里的 **TC_CLASSDESC（类描述符）**，反序列化时与本地类的值比对，不一致就抛 `InvalidClassException: local class incompatible: stream classdesc serialVersionUID = ..., local class serialVersionUID = ...`。
  - **不显式声明**：JVM 用 `ObjectStreamClass.computeDefaultSUID` 按类结构算一个值——类名、修饰符、接口名、字段（不含 private static/transient）、静态块、构造器、方法签名的 SHA 摘要取前 8 字节。所以**加一个方法、改一个字段类型、换个接口实现，算出来的值都会变**。
  - **兼容规则**：显式声明 `private static final long serialVersionUID = 1L;` 后，**加字段/加方法/改方法体是兼容的**（新字段取默认值，旧字段被忽略）；`transient` 改非 `transient`、字段类型变更、删除字段、改类名/包名不兼容。`serialVersionUID` 声明为 `private static final long`，别写成 `static final` 还加 public（没必要暴露）。
  - 结论：**只要打算序列化，就显式写一个**，别指望自动计算值。

- **要点 3（transient 与 static）**：
  - `static` 字段属于类不属于对象，**不参与对象序列化**；反序列化后拿到的是当前类里该静态字段的当前值（不是流里的）。
  - `transient` 字段被跳过，反序列化后等于**默认值**（对象是 null、int 是 0、boolean 是 false）——不是"跳过字段"，而是"字段被建出来了但没赋值"。
  - 用途：敏感信息（密码、token 不落盘）、可重算的缓存/派生数据（`HashMap` 的 `table`、`ArrayList` 的 `elementData` 都是 transient，靠 `writeObject/readObject` 手写逻辑恢复）。
  - **恢复 transient 字段**的优雅方式：在类里自定义 `private void readObject(ObjectInputStream in)`，`in.defaultReadObject();` 之后**重新计算/填充**它（如从其它字段还原、重新查配置）。这就是"钩子方法"：`writeObject/readObject` 可介入默认流程，`writeReplace/readResolve` 可替换对象。
  - 注意：需要 `transient` 的字段如果非序列化不可，可以给**字段本身实现 Serializable**，或者用 `Externalizable` 全手动控制。

- **要点 4（反序列化不走构造器 → 打穿单例 / 安全风险）**：
  - 反序列化**不调用类自己的构造器**，而是由 JVM 直接分配对象、按流里的顺序回填字段；唯一例外是**第一个不可序列化的父类**必须有一个可访问的无参构造器（父类构造器会执行）。所以：构造器里的校验逻辑（范围检查、非空检查）在反序列化时**全被绕过**，这是"反序列化是合法后门"的根源。
  - **破坏单例**：流里写进去的是一个完整实例，读回来就是**新对象**（绕过私有构造器），单例不再唯一。修法：定义 `private Object readResolve() { return INSTANCE; }`，反序列化后用它替换。
  - **枚举免疫**：`Enum` 的写法和普通对象完全不同——只写**常量名**（`TC_ENUM` + name），读时用 `Enum.valueOf(Class, name)` 查常量表返回已有实例，**不会 new**，所以 `readResolve` 都不需要写。这就是"枚举单例最安全"的第二层保险（第一层是反射，见 014 题）。
  - **安全风险 gadget chain（反序列化链）**：反序列化不是"读数据"，而是"**在目标 JVM 上按数据驱动的类还原对象、并触发某些类的 `readObject`/`readObject` 回调**"。攻击者准备一条链（如 CommonsCollections 的 `InvokerTransformer` 组合），只给一段字节流就能让目标执行任意代码（RCE），这是 Java 生态 CVE 的常客。防御：**绝不反序列化不可信来源的数据**；Java 9+ 用 `ObjectInputFilter`（JEP 290，可设类白名单、深度/数量限制）；对外用 JSON/Protobuf。
  - 顺带：序列化流会**保留对象图引用关系和循环引用**（用 handle 表），所以带环的对象也能正常序列化，不会栈溢出。

- **要点 5（Externalizable vs Serializable）**：
  - `Serializable`：默认行为，省事，字段自动写；保护机制多。
  - `Externalizable`：继承自 Serializable，但**只有方法、没有默认行为**，必须自己实现 `writeExternal(ObjectOutput)` / `readExternal(ObjectInput)`；硬性要求**public 无参构造器**（因为反序列化时确实会调它）。性能更好（可自己写紧凑格式），但代码量和出错面更大。
  - **为什么不适合跨系统协议**：① 体积大——流里附带完整的类描述符（类名、字段名、`serialVersionUID`），且是 Java 私有格式；② 慢——默认实现全靠反射逐字段读写；③ 强绑定——**客户端和服务端必须是同一个版本、同一个类名**，改包名就炸，完全违反跨语言、前后端解耦；④ 安全问题如上。所以跨系统协议用 JSON（Jackson，见 010 题）/ Protobuf / Hessian 等。Java 原生序列化适合"**同一 JVM 内的临时持久化、进程间临时传输**"，以及"零星写个对象到本地文件"。

#### 深入理解

- 把序列化想成一条流水线：**写** = 按 `ObjectStreamClass` 那份"装箱清单"把字段从对象里抄出来；**读** = 按清单把字段塞回一个刚分配好的空对象。关键差异是：**抄和塞都不经过构造器这道门**，所以构造函数里的"保安"（参数校验、单例保护）完全缺席。
- `serialVersionUID` 像**二进制文件头的格式版本号**：你在文件头写死 `version = 1L`，然后给结构加了个字段，文件头仍然对得上，旧客户端读新文件时就"忽略不认识的字段"，尚可兼容；不写版本号、让 JVM 按结构自动算，等于版本号**每次改动都变**，旧读新直接报不兼容。
- `transient` 不是"删掉这个字段"，而是"**这个字段不写进流，读回来时它被就地重新初始化为默认值**"——所以 `transient int count` 读回来是 0，不是"没有 count 这个字段"。
- 记忆锚点：**"构造器不走，清单照抄；版本不符，直接炸掉；单例要保，readResolve；安全要想，白名单上。"**

#### 代码示例（如需要）

```java
import java.io.*;

class Account implements Serializable {
    private static final long serialVersionUID = 1L;   // 显式声明，改结构不会被判为"不兼容"

    private String owner;
    private transient String password;                  // 不落盘，反序列化后为 null
    private static int totalCount = 100;                // 静态字段不参与序列化

    public Account(String owner, String password) {
        if (owner == null) throw new IllegalArgumentException("owner required"); // 反序列化时不会跑这里
        this.owner = owner;
        this.password = password;
    }

    // 钩子：读完默认字段后，恢复 transient 派生数据
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();                         // 走默认反序列化
        this.password = "******";                        // 重新生成/填充，不能指望流
    }

    public String toString() { return owner + " / " + password; }

    static class Singleton implements Serializable {
        private static final long serialVersionUID = 1L;
        static final Singleton INSTANCE = new Singleton();
        private Singleton() {}                          // 反射能打穿它，但不能阻止反序列化
        // 反序列化后返回唯一实例，否则每次读回来都是新对象
        private Object readResolve() { return INSTANCE; }
    }

    static class EnumSingleton {
        // 写法见 014 题：只写枚举常量名，读时 Enum.valueOf 查表，天然不会被 new 出来
    }

    public static void main(String[] args) throws Exception {
        Account a = new Account("tom", "123456");
        ByteArrayOutputStream bos = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bos)) {
            out.writeObject(a);
            out.writeObject(Singleton.INSTANCE);         // 写的是对象图 + 类描述符
        }
        try (ObjectInputStream in = new ObjectInputStream(new ByteArrayInputStream(bos.toByteArray()))) {
            Account copy = (Account) in.readObject();    // 不回构造器，owner 仍有值，password 被 readObject 重置
            System.out.println(copy);                    // tom / ******
            Singleton s = (Singleton) in.readObject();
            System.out.println(s == Singleton.INSTANCE); // true（靠 readResolve）
        }
        // 若把 serialVersionUID 删掉、再给 Account 加一个字段，同样的字节流读回会抛 InvalidClassException
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 没有方法的接口就一定没用 | `Serializable` 是标记接口，用 `instanceof` 当类型开关 | "空接口也是契约，只是用反射来查" |
| 不写 `serialVersionUID` 更省事，反正会自动生成 | 自动值是结构摘要，改一个方法都可能变，旧文件读不回 | "不写就是每次改结构都换版本号" |
| 加了 `serialVersionUID` 就可以随便改类结构 | 加字段/加方法兼容；改类型、改 transient、删字段不兼容 | "版本号能兼容的小改动有限" |
| `transient` 字段反序列化后这个字段就消失了 | 字段还在，只是值是默认值（null/0/false） | "没写进流，不是没这个字段" |
| 静态字段也会写进流 | `static` 属于类，不参与；读回取的是当前类里的值 | "对象序列化不管类变量" |
| 反序列化会调一遍构造器，所以校验是安全的 | 反序列化不走类自己的构造器，只有第一个不可序列化父类的无参构造器会跑 | "构造器里的保安，反序列化时不执勤" |
| 枚举单例也需要写 `readResolve` | 枚举只写常量名、读时 `Enum.valueOf` 查表，不 new | "枚举在流里只是一个名字" |
| 只要数据是自己序列化的，反序列化就安全 | 反序列化会执行 `readObject` 回调，恶意流可组成 gadget chain RCE | "序列化的坑，主要在反序列化这一侧" |

---

### 🔗 关联知识

- **枚举单例与反射免疫**（Java基础014）：枚举在反射和序列化两条路上都被 JVM 写死保护，本题只补了序列化那一半。
- **反射与 `setAccessible`**（Java基础024）：`readObject`/`writeObject` 这类钩子方法靠反射调用；ObjectStreamClass 逐字段读写本质是反射；`serialVersionUID` 不匹配的异常与反射异常都属"运行期才知道"的边界。
- **类初始化与构造器顺序**（Java基础013）：反序列化绕构造器、但要先触发类初始化，这也是"反序列化能触发静态块"的原因之一。
- **深拷贝/浅拷贝**（Java基础018）：用序列化实现深拷贝是最省事的方案（但要付出性能与 Serializable 约束），与 `clone()` 的浅拷贝形成对照。
- **JSON 序列化与 `TypeReference`**（Java基础010）：Jackson 是"跨系统协议"的当下标准答案，与 Java 原生序列化对比着记：体积、语言无关、可读性、安全性。
- **SPI / JDBC 驱动注册**（Java基础012）：同属"靠元数据/接口约定驱动框架行为"的设计风格。


---

## 026. Java I/O 体系：字节流和字符流差在哪？为什么读文件会乱码？套一层 Buffered 到底加速了什么？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-12-20

### 📋 题目

天天在用的 `new BufferedReader(new FileReader("a.txt"))`，被问起来却容易说不清。请回答：

1. **字节流 vs 字符流**：`InputStream/OutputStream` 和 `Reader/Writer` 这四个抽象父类各管什么？字符流比字节流**多了**哪一步？为什么 `read()` 的返回值是 `int` 而不是 `byte`？
2. **乱码问题**：为什么同一个文件，用 `FileReader` 读出来是乱码，换个方式就好了？`new String(bytes)` 和 `new String(bytes, StandardCharsets.UTF_8)` 有什么区别？不指定字符集时用的是哪个值，JDK 不同版本有变化吗？
3. **Buffered 的真相**：给 `FileInputStream` 套一层 `BufferedInputStream` 为什么会快？它减少的是"拷贝次数"还是别的什么？`new BufferedReader(new InputStreamReader(new FileInputStream(f), StandardCharsets.UTF_8))` 这三层各自在干什么？
4. **场景题**：线上要统计一个 **2GB 的日志文件**里每个词出现的次数，同事写了一句 `Files.readAllBytes(path)`，启动直接 `OutOfMemoryError`。请说明为什么炸，并写出正确的流式读取代码。
5. **顺带**：`flush()` 和 `close()` 有什么区别？为什么 CSVs 文件第一列老是解析失败，和 UTF-8 有关吗？

---

### ✍️ 参考答案

**一句话讲透本质：字节流管 8bit 二进制，字符流 = 字节流 + 编解码器（Charset）；乱码几乎永远是"解码时用错了字符集"，不是数据坏了；Buffered 快在把成千上万次系统调用合并成几千次，而不是少拷贝了内存。**

#### 关键点

- **要点 1（四个抽象父类是两套体系，不是继承关系）**：
  - `InputStream / OutputStream`：**字节流**，单位 byte，负责"原始二进制"，能传图片、压缩包、任何文件。
  - `Reader / Writer`：**字符流**，单位 char，负责"文本"，内部持有 `StreamDecoder / StreamEncoder`，在字节流之上**多了一步编解码**。
  - 所以严格说不是"两套并列"，而是**字符流建立在字节流之上**：`FileReader` 里就包着一个 `FileInputStream`。装饰器的套娃不是巧合，是设计。
  - `read()` 返回 `int`（0~255，EOF 返回 -1）而不是 `byte`：`byte` 是**有符号**的（-128~127），装不下 255，也没法用 -1 表示结束。所以用 `int` 的低 8 位装数据、用一个额外值表示 EOF。这是经典坑：`if (in.read() == -1) break;` 写对了，写成 `(byte)in.read() == -1` 就可能把 0xFF 误判成结束。
  - 写同理：`OutputStream.write(int b)` 写的是这个 int 的**低 8 位**，不是写"字符"。

- **要点 2（乱码 = 编码和解码用了不同的字符集）**：
  - 文本本质是"字节 + 字符集"。写的时候按 A 编码，读的时候必须按 A 解码，否则乱码：UTF-8 里一个汉字 **3 字节**，GBK 里 **2 字节**，按 GBK 的规则去切 UTF-8 的字节必然错位。
  - `FileReader` 的构造器内部用的是 `Charset.defaultCharset()`（平台默认）。不指定编码时：**JDK 17 及以前**，这个值来自系统（Windows 中文版常见 GBK，或被 `-Dfile.encoding` 改过）；**JDK 18（JEP 400）起默认为 UTF-8**。所以同一个程序在老环境正常、新环境乱码（或反之），是"隐式默认值"的锅。
  - `new String(bytes)` 等价于 `new String(bytes, Charset.defaultCharset())`，同样是隐式的。**铁律：跨环境传输的文本，读写两头都必须显式写 `StandardCharsets.UTF_8`**。
  - 正确的读法：
    ```java
    // 指定编码，再套缓冲，最后套字符流
    new BufferedReader(new InputStreamReader(new FileInputStream(f), StandardCharsets.UTF_8))
    ```
  - 注意乱码的两种表现：**变问号/菱形 `�`**（解码器遇到非法字节做替换，`CharsetDecoder.REPLACE` 是默认行为，**数据已不可逆**）；**变"锟斤拷"或"涓枃"**（把 UTF-8 的字节按 GBK 解出来又按 UTF-8 存回去）。后者有救，前者没救——所以要早暴露，别吞。

- **要点 3（Buffered 减少的是系统调用，不是拷贝）**：
  - `FileInputStream.read()` 每调一次就是一次 **syscall（read 系统调用）**：用户态→内核态→磁盘/页缓存→回到用户态。频繁调用时上下文切换和系统调用的开销远大于拷贝本身。
  - `BufferedInputStream` 自带一个 **8192 字节**的 `byte[] buf`，第一次 read 时一次性从内核读 8KB 进数组，之后的 `read()` 全部从内存数组里取，数组读完了才再发一次 syscall。**加速的本质：把 N 次系统调用合并成 N/8192 次**。
  - 三层套娃各司其职（这是**装饰器模式**，也是"组合优于继承"的教科书案例）：
    | 层 | 职责 |
    |---|---|
    | `FileInputStream` | 打开文件描述符，把字节从磁盘读进来（byte 流） |
    | `InputStreamReader` | 把字节流**解码**成字符，指定 charset |
    | `BufferedReader` | 内部字符数组缓冲，一次性填满，提供 `readLine()` |
  - 数据库访问、文件读写同理：`BufferedOutputStream` 的目的是攒够一批再写，避免"每写一个字节就刷一次磁盘"。
  - 一个小结论：**不要 `new FileReader(f).read()` 逐字符读大文件**——每次 `read()` 都可能落到 syscall，慢得离谱；就算不加 Buffered，也要用 `transferTo` 或自己开数组批量读。

- **要点 4（2GB 文件 OOM 的原因与正确姿势）**：
  - `Files.readAllBytes()` 会先 `new byte[(int) fileSize]` 一块**连续**堆内存，再返回；接着 `new String(bytes)` 通常还要**再分配一份 ≈2 倍**的字符数组（UTF-8 里中文 3 字节→1 char，但 ASCII 文本是 1 字节→1 char，仍是一整块 2GB 数组）。
  - 结果：① 堆里要一块**连续**的 2GB，大对象直接进老年代，很容易 `Java heap space`；② 超过 2GB-1 的数组长度上限还会 `Requested array size exceeds VM limit`；③ 即使没超，也不能边读边算，峰值内存翻倍。
  - 正确姿势——**流式 + 固定 buffer + try-with-resources**（自动逆序 close，异常也不会漏）：
    ```java
    // 统计词频：逐行流式处理，内存占用只和 buffer、以及词表大小有关，和文件大小无关
    Map<String, Long> freq = new HashMap<>();
    try (BufferedReader r = new BufferedReader(
            new InputStreamReader(new FileInputStream("app.log"), StandardCharsets.UTF_8), 16 * 1024)) {
        String line;
        while ((line = r.readLine()) != null) {          // readLine 不带换行符，也不可处理超长行时要小心
            for (String w : line.split("\\s+")) {
                if (!w.isEmpty()) freq.merge(w, 1L, Long::sum);
            }
        }
    }
    ```
    ```java
    // 纯字节搬运（比如复制 2GB 文件）：Java 9+ 一行搞定，内部就是 8KB buffer 循环
    try (InputStream in = new FileInputStream(src);
         OutputStream out = new FileOutputStream(dst)) {
        in.transferTo(out);
    }
    ```
  - 补充：日志量大时 `split` 会产生大量临时 String 和数组，生产上可用 `Scanner`/手写扫描或直接按行切分索引，但那是优化级别的话题；核心原则是：**内存占用必须是 O(buffer) 而不是 O(file)**。
  - 若真要读超大文件且只关心尾部：从尾部 seek（`RandomAccessFile`），不要从头读。

- **要点 5（flush / close / BOM）**：
  - `flush()`：把缓冲里的数据**立刻推给下层**（内存数组→文件/网络），不释放资源，之后还能继续写。`close()`：先 flush 再释放文件描述符，之后再写会 `IOException: Stream closed`。
  - 忘了 flush 的典型症状：`PrintWriter pw = new PrintWriter(new FileWriter(f)); pw.print("x");` 程序退出前没关，文件是**空的或截断的**。`try-with-resources` 替你保证 close；注意关闭顺序是**后进先出**（先关 BufferedReader，再关底层流），这也是"为什么套娃能安全关"的原因。
  - **BOM（字节序标记）**：Windows 记事本/Excel 导出的 UTF-8 文件会在开头写 3 个字节 `EF BB BF`（UTF-8 BOM）。用 `BufferedReader.readLine()` 读时它不会自动去掉，于是第一列字段名变成 `\uFEFFid`，导致 `row.get("id")` 为 null、CSV 第一行解析失败。修法：读第一行时 `replace("\uFEFF", "")`，或读字节判断 BOM 再跳过；导出时用 UTF-8 **不带 BOM**。

#### 深入理解

把 I/O 流水线想成**自来水**：

- 磁盘/网卡 = 水库，**read/write 系统调用 = 水龙头**，每拧一次都要"放水 + 关水"（用户态/内核态切换）。
- **字节流**：一根一根接水。**Buffered**：放一个 8KB 的水桶放在龙头下面，桶满了才去接一次水——桶不是在造水，只是让你**不用拧那么多次龙头**。
- **字符流**：水流过"翻译机"（Charset），把字节流翻译成字符；翻译机牌子（GBK/UTF-8）选错，出来的就是乱码。
- **NIO**：不是"接水"了，而是"装管道 + 撒网"——`Channel` 一次把水舀进 `ByteBuffer`（可双向），`Selector` 一个人盯着几十根管子谁有水（多路复用）。
- 所以这题的分层很自然：**资源层（File/Channel）→ 缓冲（Buffered）→ 编解码（Reader/Writer）→ 便利方法（readLine）**。面试问"I/O 体系"，其实问的是"你能不能不背类名，而说出每层在解决什么问题"。

#### 代码示例

```java
import java.io.*;
import java.nio.charset.StandardCharsets;

public class IoDemo {
    public static void main(String[] args) throws IOException {
        File src = new File("data.txt");

        // ❌ 错误示范：隐式字符集 + 每次读一个字节 = syscall 风暴
        // try (FileInputStream in = new FileInputStream(src)) { in.read(); }

        // ✅ 显式编码 + 缓冲 + 自动关闭
        try (BufferedWriter w = new BufferedWriter(new OutputStreamWriter(
                new FileOutputStream(src), StandardCharsets.UTF_8))) {   // 写
            w.write("你好，世界\n");
            w.newLine();
        }                                                              // 出 try 块自动 flush + close

        try (BufferedReader r = new BufferedReader(new InputStreamReader(
                new FileInputStream(src), StandardCharsets.UTF_8), 8192)) {
            String line = r.readLine();
            // 去掉 Windows 记事本可能写入的 UTF-8 BOM
            if (line != null && line.startsWith("\uFEFF")) {
                line = line.substring(1);
            }
            System.out.println(line);   // 你好，世界
        }

        // 只看字节：read() 必须用 int 接，才能区分 0xFF 和 EOF
        try (InputStream in = new FileInputStream(src)) {
            int b;
            while ((b = in.read()) != -1) {
                // b 在 0~255 之间
            }
        }
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| `FileReader` 默认就是 UTF-8 | JDK 18 前取平台默认字符集（Windows 多为 GBK），18 起才是 UTF-8 | 默认值随版本/系统变，必须显式传 `Charset` |
| 字符流比字节流快 | 字符流只是在字节流上**加了解码**，反而更慢；快来自 buffer | 快慢看有没有缓冲，不是看"字符/字节" |
| 乱码是 String 的问题 | 是**编解码时字符集不一致**；String 本身只存 UTF-16 | 乱码发生在"字节→字符"的那一步 |
| `Buffered` 加速是因为减少了内存拷贝 | 减少的是**系统调用次数**（上下文切换），拷贝成本被批量摊薄 | 省的是"拧龙头"的次数，不是"水桶漏水" |
| `flush()` 和 `close()` 差不多 | flush 只刷缓冲不释放 fd；close 先 flush 再释放 | close 一定 flush，flush 不等于 close |
| `Files.readAllBytes()` 读文件最方便 | 只适合小文件，内存需求 O(file size)，2GB 必炸 | 内存需求应该 O(buffer)，不是 O(file) |

---

### 🔗 关联知识

- **装饰器模式（设计模式模块）**：`new BufferedReader(new InputStreamReader(new FileInputStream(f)))` 就是装饰器，一层只加一个职责，用组合替代继承爆炸（`BufferedFileReaderWithEncoding` 这种类就不用写）。
- **操作系统 I/O 多路复用**：为什么 1 个线程能盯上万个连接——`Selector` 底层在 Linux 上是 `epoll`，`select/poll` 的 O(n) 缺陷是操作系统模块的经典题。
- **零拷贝**：`transferTo` 在 Linux 上可能走 `sendfile`，数据不经过用户态缓冲区；Java NIO 的 `DirectByteBuffer` 和 `mmap` 也在这条线上。
- **NIO vs BIO vs AIO**：BIO 流式、NIO 通道+缓冲+选择器（非阻塞、多路复用）、AIO 回调式异步；Netty 就是 NIO 的企业级封装。
- **编码与 String**：`String` 内部是 UTF-16 char（JDK 9 起 COMPACT_STRINGS 用 Latin-1 优化），`getBytes()` 不传参同样吃默认字符集；与 005 题"String 不可变与常量池"一起理解。
- **数据库/网络传输**：`InputStream`/`OutputStream` 是 Socket 的读写入口；MySQL 返回集的字符集、HTTP 的 `Content-Type: charset` 都是同一套问题。


---

## 027. 四种引用：强 / 软 / 弱 / 虚引用分别在什么时候被回收？ThreadLocal 为什么要用弱引用做 key？

> **模块**：Java基础 | **难度**：⭐⭐⭐ | **日期**：2026-12-21

### 📋 题目

`java.lang.ref` 包常被一句话带过："强引用、软引用、弱引用、虚引用"。但面试官一追就露馅。请回答：

1. **四种引用**：`Object o = new Object()`、`SoftReference`、`WeakReference`、`PhantomReference` 四种情况下，对象分别在**什么时机**被回收？"软引用在 OOM 时才回收"这句话哪里不准确？
2. **Reference 的机制**：`Reference<T>` 里都有哪些关键字段？`ReferenceQueue` 是干什么用的？为什么说**虚引用必须搭配 ReferenceQueue 才有意义**，它的 `get()` 为什么永远返回 `null`？
3. **弱引用的两个经典应用**：
   - `WeakHashMap` 的 key 被回收后，entry 是怎么自动消失的？为什么 value 如果强引用回 key 就失效了？
   - `ThreadLocalMap` 的 Entry 继承自 `WeakReference<ThreadLocal<?>>`，**key 用弱引用、value 却是强引用**，这个设计是想解决什么问题，又留下了什么坑？为什么网上说 ThreadLocal 会内存泄漏，到底是谁泄漏了谁？
4. **清理机制**：`finalize()` 为什么被废弃了（JDK 9 deprecated、JDK 18 JEP 421 标记为待移除）？现在要用什么替代？`Cleaner` 用错为什么会"永远不清理"？

---

### ✍️ 参考答案

**一句话讲透本质：四种引用 = 四种"回收强度"的契约，决定 GC 在"内存够 / 内存紧张 / 随时 / 对象已死"哪个时刻把对象收走；ReferenceQueue 是对象死亡后的"死亡通知单"；弱引用不制造泄漏，它只是让 key 可被回收，ThreadLocal 的泄漏来自 value 的强引用链没人断。**

#### 关键点

- **要点 1（四种引用 = 四条回收门槛，从硬到软）**

  | 类型 | 写法 | 回收时机 | 典型用途 |
  |---|---|---|---|
  | 强引用 Strong | `Object o = new Object()` | 只要**强可达**（GC Roots 能顺着强引用链走到）就**永不回收**；唯一的"断"是赋 `null` 或引用出作用域 | 99% 的普通对象 |
  | 软引用 Soft | `new SoftReference<>(obj)` | 内存**不足**时（OOM 之前的 Full GC / 内存压力下）回收；内存充足时尽量保留 | 内存敏感的缓存（老式图片缓存、`SoftReference` 缓存） |
  | 弱引用 Weak | `new WeakReference<>(obj)` | **下一次 GC 发生就回收**，不管内存够不够（前提：只剩弱引用可达） | `WeakHashMap`、`ThreadLocalMap` 的 key、监听器注册表 |
  | 虚引用 Phantom | `new PhantomReference<>(obj, queue)` | 对象**已经被回收**（准确说：finalize 之后、内存释放前）才收到通知，`get()` **永远返回 null** | 堆外内存清理（`DirectByteBuffer` 的 Cleaner）、对象死亡回调 |

  - **纠正"软引用 OOM 时才回收"**：不是抛 OOM 的那一刻才清，而是在**内存吃紧、GC 判定需要腾空间时**就清掉软引用，用它们换内存以避免 OOM。HotSpot 有具体策略：`-XX:SoftRefLRUPolicyMSPerMB`（默认 **1000**）大致决定"每 MB 空闲堆允许软引用存活约 1000ms"，即**堆越空、越久没访问的软引用越容易被清**。所以软引用缓存的存活时间**取决于堆大小和 GC 时机**，完全不可控——这也是现在更推荐 Caffeine 这类"强引用 + 容量/过期淘汰"缓存的原因。
  - 软引用、弱引用的清除发生在 **GC 的 Reference Processing 阶段**，清除后才入队；对象何时真正释放内存是 GC 自己决定的，所以"下一次 GC 就回收"是**尽快**而非**立即**。

- **要点 2（Reference 的结构：referent + queue + 单链表）**

  ```java
  public abstract class Reference<T> {
      private T referent;                          // 被引用的对象（GC 是唯一能直接清它的人）
      volatile ReferenceQueue<? super T> queue;    // 目标的死亡通知队列（可为 null）
      Reference next;                              // 入队后串成链表用（包级访问，非 public）
      private transient Reference<T> discovered;   // GC 内部用的发现链，与应用无关
      public T get() { return this.referent; }     // 返回 referent
      public void clear() { this.referent = null; } // 主动掐断，不等 GC
      public boolean enqueue() { ... }             // 手动入队
  }
  ```
  - 内存结构上 `Reference` 是**四字段的类**，GC 在标记阶段把"只有弱/软/虚可达"的对象挖出来，按强度决定是否把 `referent` 置 `null`；置空之后把该 `Reference` 对象**入队**（`queue.enqueue(this)`），程序员从 `ReferenceQueue.poll()/remove()` 里就能知道"谁死了"。
  - 这就是 **WeakHashMap 自动清理、Cleaner 自动释放堆外内存**的全部原理：**不是轮询对象是否 null，而是等死亡通知**。
  - **虚引用的特殊性**：构造时 `referent` 就被设计成永远不可通过 `get()` 取到（`PhantomReference.get()` 直接返回 `null`，构造器里就把 referent 置空/屏蔽）。为什么？因为虚引用的语义是"**只关心死亡时刻，不允许借尸还魂**"。如果 `get()` 还能拿到对象，你在清理阶段又把它救活了，GC 的"对象已死"前提就被破坏。所以规范强制：**`PhantomReference` 必须传 `ReferenceQueue`**，否则它既取不到对象、又收不到通知，毫无用处。
  - 使用模式（`get()` 判活的正确姿势）：
    ```java
    Object v = ref.get();          // 先落到局部变量，局部变量是强引用
    if (v != null) { use(v); }    // 本次使用期间不会被回收，因为 v 强可达
    ```
    ⚠️ 错误写法是 `if (ref.get() != null) { use(ref.get()); }`——两次 `get()` 之间没有强引用，第二处可能已经返回 `null`（并发下另一个线程/GC 随时可能清掉）。**判活和使用之间必须靠同一个局部变量（强引用）串起来**。

- **要点 3（WeakHashMap：entry 的 key 是弱引用，靠 queue 自杀）**

  - `WeakHashMap.Entry<K,V>` **继承自 `WeakReference<K>`**，并实现了 `Map.Entry`：key 是弱引用，value 是普通强引用字段，同时 entry 持有 `ReferenceQueue`。
  - key 的外部强引用消失 → 该 key 只剩 entry 里的弱引用 → 下次 GC 清除 referent 并入队 → 之后任意一次对 map 的操作（`get/put/size`）都会调用 `expungeStaleEntries()`，把队列里排队的 entry 从 table 上摘掉，**size 变小**。
  - 所以 WeakHashMap 的清理是"**懒清理**"：没有 map 操作就不清，`size()` 之前会先清一遍。
  - **陷阱**：如果 `value` 反过来强引用了 `key`（比如 `map.put(k, new Holder(k))`），就形成了 `table → entry → value → key` 的强引用链，key 永远强可达，弱引用形同虚设，**永不回收**。WeakHashMap 只适用于"value 不反向引用 key"的场景，而且**非线程安全**（要并发用 `Collections.synchronizedMap` 或 `ConcurrentReferenceHashMap`）。

- **要点 4（ThreadLocalMap：key 弱引用防的是"key 泄漏"，value 强引用才是坑）**

  - 每个 `Thread` 里有一个 `ThreadLocal.ThreadLocalMap`，`Entry extends WeakReference<ThreadLocal<?>>`，`entry.value` 是强引用。
  - **为什么 key 用弱引用**：ThreadLocal 的生命周期通常短（常是方法里的局部变量或静态变量），而 Thread 生命周期很长（线程池里的线程可能存活几小时）。如果 key 是强引用，`Thread.threadLocals → Entry → key(ThreadLocal)` 会一直引用着业务代码里早已不再使用的 ThreadLocal 对象，**ThreadLocal 本身就无法回收**——所以才把 key 做成弱引用：外部没人引用 ThreadLocal 时，key 可被 GC 清掉。
  - **坑在哪**：key 被清掉后，Entry 变成 `key == null, value 还在` 的"stale entry"；**value 是强引用**，被 `Thread → threadLocals → table → Entry → value` 这条强引用链牵住，**只要线程还活着，value 就回收不掉**。如果 value 是大对象（连接、缓存、上下文），就是**内存泄漏**（严格说不是"泄漏无主内存"，是"value 被长命线程无意中强引用"，还伴随**脏数据**：线程池复用线程时，上一个任务残留的 value 会被下一个任务误读）。
  - `ThreadLocalMap` 的自我保护：`get()/set()/remove()` 时会做探测清理（`expungeStaleEntry`）把 key==null 的 entry 顺手清掉——但这是**机会主义清理**，线程不被使用、或者一直只读不写，就不会触发。
  - **结论（必背）**：ThreadLocal **必须 `try/finally { tl.remove(); }`**；不要依赖弱引用。用 `ThreadLocal.withInitial()` 也一样。
  - 用一句话区分：**弱引用解决的是"ThreadLocal 对象自己不泄漏"，`remove()` 解决的是"value 不泄漏、不串数据"**。

- **要点 5（finalize 为什么被废弃，Cleaner 怎么用）**

  - `finalize()` 的五大原罪：① **不保证执行**（JVM 退出/`System.exit` 时不会跑）；② **执行时机不可控**（对象死了可能过好几个 GC 周期才被 Finalizer 线程调用，对象"复活"），大对象堆积直接拖垮 GC；③ 只能执行一次，且**异常会被吞掉**（finalize 抛异常不阻断任何东西，只打印）；④ Finalizer 线程只有一条、优先级低，**能成为性能瓶颈**；⑤ `finalize` 里把 `this` 赋给静态字段就能**复活对象**，让 GC 语义变得不可推理。
  - 替代方案：**`AutoCloseable` + `try-with-resources`**（确定性释放，首选）；无法让调用方关闭时用 **`java.lang.ref.Cleaner`**（JDK 9+，内部就是一个 `PhantomReference` + ReferenceQueue + 后台清理线程）。
  - Cleaner 正确写法与"永远不清理"的坑：
    ```java
    public class NativeResource implements AutoCloseable {
        private static final Cleaner CLEANER = Cleaner.create();
        private final Cleaner.Cleanable cleanable;
        private final long handle;   // 堆外资源句柄

        public NativeResource(long handle) {
            this.handle = handle;
            // ⚠️ 清理动作必须是静态的、且不能捕获 this（或任何能回到 this 的引用）
            this.cleanable = CLEANER.register(this, new CleanupTask(handle));
        }
        @Override public void close() { cleanable.clean(); }   // 显式释放，幂等

        static final class CleanupTask implements Runnable {
            private final long handle;
            CleanupTask(long handle) { this.handle = handle; }
            @Override public void run() { /* free(handle) */ }
        }
    }
    ```
    **坑**：如果 `Runnable` 用 lambda 写成 `() -> free(this.handle)`，匿名类就会**捕获 `this`**，于是 `Cleaner → CleanupTask → this` 又建立了强引用，对象永远可达、**永远不会被清理**（"用 Cleaner 反而内存泄漏"）。Cleaner 规范明确警告：清理动作不能引用被注册的对象。

#### 深入理解

- 类比：**强引用 = 你手里攥着的钥匙**；**软引用 = 占位条（座位紧张时被回收）**；**弱引用 = 便签纸（一擦桌子就没了）**；**虚引用 = 火化通知书（只剩通知，骨灰盒里什么都拿不到）**。
- 一张图记住回收流程：
  ```
  对象只剩 Soft/Weak 可达
      → GC 标记阶段发现
      → 判定强度（Soft 看内存压力，Weak 直接清）
      → referent = null（对象可被回收）
      → Reference 入队 ReferenceQueue
      → 应用线程 poll/remove → 做清理（WeakHashMap 摘 entry / Cleaner 释放堆外内存）
  ```
- **引用强度排序必记**：Strong > Soft > Weak > Phantom，越往后越"容易被回收"。Phantom 并不"比 Weak 更容易回收"，它是**对象已经没了才轮到你**，语义是"最强（最弱的存在感）"。
- 为什么现代不推荐软引用缓存：软引用何时被清由 GC 策略决定（堆越大越宽容、堆小立刻清），缓存命中率不可预测；JDK 官方和各大缓存库都倾向使用**有界强引用 + LRU/W-TinyLFU 淘汰 + 过期时间**，把控制权收回来。

#### 代码示例

```java
import java.lang.ref.*;
import java.util.*;

public class ReferenceDemo {
    public static void main(String[] args) throws InterruptedException {
        // ① WeakReference + ReferenceQueue：死亡通知的正确打开方式
        ReferenceQueue<Object> queue = new ReferenceQueue<>();
        Object payload = new byte[1024 * 1024];           // 1MB，方便观察
        WeakReference<Object> weak = new WeakReference<>(payload, queue);
        payload = null;                                    // 只剩弱引用可达
        System.gc();                                       // ⚠️ 只是"建议"，不保证立即发生
        Reference<? extends Object> dead = queue.poll();
        System.out.println("已回收并收到通知: " + (dead == weak)); // true（大多数情况下）
        System.out.println("weak.get() = " + weak.get());          // null

        // ② WeakHashMap：value 不能反向引用 key，否则 key 永不回收
        Map<Object, String> cache = new WeakHashMap<>();
        Object key = new Object();
        cache.put(key, "meta");
        key = null;
        System.gc();
        // 任意一次 map 操作会触发 expungeStaleEntries()，entry 之后会消失
        System.out.println("弱缓存 size = " + cache.size());

        // ❌ 反例：value 强引用 key → key 强可达 → 弱引用形同虚设，永久残留
        // Map<Object, Object> leak = new WeakHashMap<>();
        // Object k = new Object();
        // leak.put(k, List.of(k));   // value 里的 List 引用着 k
        // k = null;
        // System.gc();
        // System.out.println(leak.size());  // 1，永远清不掉

        // ③ PhantomReference：get() 永远 null，只能等通知
        ReferenceQueue<Object> pq = new ReferenceQueue<>();
        Object o = new Object();
        PhantomReference<Object> phantom = new PhantomReference<>(o, pq);
        System.out.println("phantom.get() = " + phantom.get()); // null
        o = null;

        // ④ ThreadLocal：用完必须 remove()，不要指望弱引用帮你兜底
        ThreadLocal<StringBuilder> TL = new ThreadLocal<>();
        try {
            TL.set(new StringBuilder("request-ctx"));
            // ... 业务逻辑
        } finally {
            TL.remove();   // 断开 value 的强引用链，防止泄漏 + 防止线程复用串数据
        }
    }
}
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---------|---------|-----------|
| 软引用要等 OOM 才回收 | 内存吃紧时、抛出 OOM 之前的 GC 就会清；HotSpot 还受 `SoftRefLRUPolicyMSPerMB` 策略影响，存活时间不可控 | 软引用是"内存不够就清"，不是"报了 OOM 才清" |
| 弱引用对象"立刻"就没了 | 下一次 GC 才清，前提是只剩弱引用可达；`System.gc()` 只是建议 | 弱引用是"下次 GC 见"，不是"赋值完就见" |
| 虚引用和弱引用一样能 `get()` 到对象 | `PhantomReference.get()` **永远返回 null**，只能靠 ReferenceQueue 收通知，必须传 queue | 虚引用只能"听死讯"，取不到"人" |
| ThreadLocal 内存泄漏是弱引用造成的 | 弱引用是**保护**（让 key 可被回收）；泄漏来自 Entry 的 **value 强引用** 被长命线程持有 | key 弱引用防 key 泄漏，`remove()` 防 value 泄漏 |
| 加了弱引用/软引用缓存就不用管内存 | 才不管用：value 反向引用 key 会让弱引用失效，软引用又不可控 | 弱引用要查引用链，软引用要查堆压力，都不如显式有界缓存 |
| `finalize()` 是靠谱的资源释放手段 | 不保证执行、时机不可控、异常被吞、可让对象复活；JDK 9 起已废弃，JDK 18 JEP 421 标记为待移除 | 释放资源只认 `try-with-resources` 和 `Cleaner` |
| Cleaner 注册的清理任务写成 lambda 捕获 `this` 也没事 | 捕获 `this` 会重新形成强引用链，对象永不被回收 → 永不清理 | 清理任务必须**不引用**被注册对象，否则 Cleaner 失效 |

---

### 🔗 关联知识

- **JVM 可达性分析**：GC Roots 强可达 → 不可达后进入 `finalize` 判定 → 真正回收；引用类型是"不可达但按强度延迟回收"的第四种可达性（软/弱/虚可达）。见 JVM 模块"四种引用"表。
- **ThreadLocal 与并发**：`ThreadLocalMap` 用开放地址法（线性探测）而非链表；`InheritableThreadLocal` 在创建线程时拷贝；线程池复用线程导致脏数据/泄漏，是并发模块高频追问点。
- **堆外内存与零拷贝**：`DirectByteBuffer` 分配堆外内存，靠 `Cleaner`（JDK 8 的 `sun.misc.Cleaner`，JDK 9+ 的 `java.lang.ref.Cleaner`）在 GC 时释放；Netty 的 `ByteBuf` 用引用计数做确定性释放，就是为了摆脱对 GC 时机的依赖。
- **I/O 与关闭**：`AutoCloseable` + try-with-resources（见 Java基础 026 题）是 Cleaner 的"确定性版本"，能显式关就显式关。
- **缓存设计**：Caffeine 的 W-TinyLFU、Guava Cache 的强引用有界淘汰，对比软/弱引用缓存"不可控存活"的缺陷；Spring 的 `ConcurrentReferenceHashMap` 用弱引用 key 支撑 Bean 缓存。


---

## 28. Integer 自动装箱/拆箱与 IntegerCache：这几行输出什么，为什么？

> **模块**：Java基础 | **难度**：⭐⭐ | **日期**：2026-12-22

### 📋 题目

不运行，直接说出下面每一行 `System.out.println` 的输出，并解释原因：

```java
public class IntegerTest {
    public static void main(String[] args) {
        Integer a = 127, b = 127;
        Integer c = 128, d = 128;
        Integer e = new Integer(127);
        Integer f = Integer.valueOf(127);
        Long g = 127L;

        System.out.println(a == b);        // ①
        System.out.println(c == d);        // ②
        System.out.println(a == e);        // ③
        System.out.println(a == f);        // ④
        System.out.println(a.equals(e));   // ⑤
        System.out.println(a.equals(g));   // ⑥
        System.out.println(a == 127);      // ⑦
        System.out.println(127 == g);      // ⑧
    }
}
```

追问（面试官常顺手往下问）：

1. 缓存范围是多少？能不能改？
2. `Integer i = null; int j = i;` 会怎样？
3. 为什么 `Long`、`Short`、`Boolean` 也做了类似处理，而 `Double` 没有？
4. 这个缓存设计在性能上有什么意义，又有哪些“翻车”场景？

---

### ✍️ 参考答案

**一句话本质**：`Integer a = 127` 编译后会变成 `Integer.valueOf(127)`，而 `valueOf` 对 -128~127 内的值返回同一个缓存对象（享元模式），超出范围才 `new`；`==` 比的是对象地址（引用类型之间）或拆箱后的数值（引用与基本类型之间），`equals` 比的是数值但还要求类型相同。

#### 代码输出

| 行 | 输出 | 原因 |
|---|---|---|
| ① `a == b` | `true` | 127 在缓存区间内，`valueOf` 两次返回同一个 `IntegerCache.cache[255]` 对象 |
| ② `c == d` | `false` | 128 超出缓存上限，每次 `valueOf` 都 `new Integer(128)`，两个不同对象 |
| ③ `a == e` | `false` | `new` 一定在堆上创建新对象，与缓存对象地址不同 |
| ④ `a == f` | `true` | `a` 本身就是 `valueOf(127)`，和 `f` 拿到同一个缓存对象 |
| ⑤ `a.equals(e)` | `true` | `Integer.equals` 比的是 `intValue()` |
| ⑥ `a.equals(g)` | `false` | `a` 是 `Integer`，`g` 是 `Long`，`equals` 先判断 `instanceof Integer`，类型不同直接 `false` |
| ⑦ `a == 127` | `true` | 一侧是基本类型，编译器拆箱成 `a.intValue() == 127` |
| ⑧ `127 == g` | `true` | 同理，`g` 拆箱成 `long 127` 与 `int 127` 比较，数值相等 |

> 注：`new Integer(int)` 从 Java 9 起被标记为 `@Deprecated`，官方建议一律用 `valueOf` 或直接赋值。

#### 关键点

- **自动装箱/拆箱是编译期语法糖**：`Integer a = 127;` → `Integer a = Integer.valueOf(127);`；`int x = a;` → `int x = a.intValue();`（用 `javap -c` 能看到）。
- **`IntegerCache` 是享元模式**：`Integer` 内部有一个静态内部类 `IntegerCache`，类初始化时把 -128~127 共 256 个 `Integer` 预先造好放进 `Integer[] cache`，`valueOf(i)` 命中区间就 `return cache[i + (-IntegerCache.low)]`。
- **缓存范围**：默认 `low = -128`，`high = 127`（JDK 6 起下限固定 -128，不再像早期那样受 `-XX:AutoBoxCacheMax` 影响）。上限可以用 JVM 参数 `-Djava.lang.Integer.IntegerCache.high=1000` 调大，但代码里要取最小值且最大只能到 `Integer.MAX_VALUE - 129`（源码里做了这个封顶）。
- **同类缓存**：`Byte`、`Short`、`Long` 缓存 -128~127（Long 不可调）；`Character` 缓存 0~127；`Boolean` 直接返回 `TRUE/FALSE` 两个常量。`Float`、`Double` 因为取值连续、做缓存意义不大，**没有缓存**，所以 `Double d1 = 1.0, d2 = 1.0; d1 == d2` 是 `false`。
- **`equals` 的契约**：`Integer.equals` 源码只有两行——`obj instanceof Integer` 为真才比较 `value`，所以 `Integer(1).equals(Long(1L))` 是 `false`，`Integer(1).equals(1)` 也是 `false`（`1` 装箱成 `Integer`？不——这里参数传的是 `int`，会装箱成 `Integer`，所以其实为 `true`；要小心的是 `equals(null)` 返回 `false`，`equals("1")` 返回 `false`）。
- **拆箱会 NPE**：`Integer i = null; int j = i;` 相当于 `i.intValue()`，直接 `NullPointerException`。三元运算符混用基本类型和包装类型也容易踩：`Integer x = null; Integer y = true ? x : 0;` 会因为表达式整体被拆箱而抛 NPE。

#### 深入理解

把它想成“**一次性批发的小整数**”：-128~127 这些值太常用了，JVM 干脆开学时批发 256 个放在货架上，`valueOf` 是来取货的，取到的是同一件货；128 以上没有备货，每个顾客都得现做一件，所以地址不同。`new Integer` 则是“我不要货架上的，我要现做”，地址必然不同。

一句话记：**`==` 看地址（对象之间）/ 看数值（有基本类型参与），`equals` 看数值且看类型**。所以业务比较值一律用 `equals`，更稳的是 `Objects.equals(x, y)` 或先转 `int` 再比。

#### 代码示例

`Integer.valueOf` 的核心逻辑（简化自 JDK 8 源码）：

```java
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)   // 默认 -128 ~ 127
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);                                  // 超出范围新建
}

private static class IntegerCache {
    static final int low = -128;
    static final int high;   // 默认 127，可由 java.lang.Integer.IntegerCache.high 调大（有上限）
    static final Integer cache[];
    static {
        int h = 127;
        String integerCacheHighPropValue = sun.misc.VM.getSavedProperty("java.lang.Integer.IntegerCache.high");
        if (integerCacheHighPropValue != null) {
            int i = parseInt(integerCacheHighPropValue);
            i = Math.max(i, 127);
            h = Math.min(i, Integer.MAX_VALUE - 129);   // 封顶，防止数组过大/溢出
        }
        high = h;
        cache = new Integer[(high - low) + 1];
        int j = low;
        for (int k = 0; k < cache.length; k++)
            cache[k] = new Integer(j++);
    }
}
```

验证命令行参数的效果：

```bash
java -Djava.lang.Integer.IntegerCache.high=1000 IntegerTest
# 此时 ② 的 c == d 也会变成 true
```

---

### ⚠️ 常见误区

| 错误理解 | 正确理解 | 一句话区分 |
|---|---|---|
| `Integer a = 127` 就是调了构造方法 | 语法糖，实际是 `Integer.valueOf(127)` | 反编译一眼可见，别被写法骗了 |
| `==` 对 Integer 比较的是值 | 两个 Integer 之间比的是**地址** | 只有一侧是 int 时才拆箱比数值 |
| 装箱缓存是 JVM 做的（像栈上分配） | 是 `IntegerCache` 静态数组 + `valueOf` 判断，纯 Java 代码 | 缓存是“代码逻辑”，不是“JVM 优化” |
| 缓存范围永远是 -128~127 | 上限可被 `-Djava.lang.Integer.IntegerCache.high` 调大 | 下限 -128 固定，上限可配 |
| `a.equals(g)` 会把 Long 转成 int 再比 | 类型不同直接返回 false | `equals` 不看数值跨类型 |
| `null` 的 Integer 只是不能参与运算 | 赋值给 `int` 也会 NPE | 拆箱即 `intValue()`，null 调方法必炸 |
| `Double` 也有 127 缓存 | `Double`/`Float` 没有缓存 | 浮点用 `==` 本来就不可靠，用 `BigDecimal` 或误差比较 |

---

### 🔗 关联知识

- **`==` vs `equals` vs `hashCode`**：`equals` 重写必须重写 `hashCode`，否则 HashMap 取值取不到（`HashMap` 先用 `hashCode` 定位桶，再用 `equals` 比较）。
- **字符串常量池**：`String s = "abc"` 走常量池，`new String("abc")` 在堆上，和 `Integer` 缓存是一对“同款对比题”。
- **自动装箱性能**：循环里 `Long sum = 0L; sum += i;` 每次都在装箱，比 `long` 慢数倍；集合里存 `Integer`/`Long` 也是装箱开销，热点循环用基本类型数组。
- **泛型不能装基本类型**：`List<int>` 不合法，只能 `List<Integer>`，这是装箱机制延伸到集合的体现。
- **`Integer` 与 `int` 的三元运算**：`true ? Integer : int` 会让整体提升为 `int`，null 时 NPE，是线上排查过的经典问题。
- **Redis / 数据库里的小整数**：Redis 的 `int` 编码、MySQL 的 `TINYINT` 都在做类似“小值省空间”的取舍，思路相通。
- **享元模式（Flyweight）**：IntegerCache、Boolean.TRUE/FALSE、`Pool` 化连接都是这个模式，设计模式模块会再遇到。


---
