---
title: JavaSE 知识文档
tags: [Java, JavaSE, 面向对象, 集合, 并发, 面试]
created: 2026-12-28
---

# JavaSE 知识文档

> 学习目标：能把「语法 → 面向对象 → 集合 / IO / 并发 → 高级技术」串成一条线；能画出 HashMap、线程池、双亲委派三张图；能答对 String 不可变、Integer 缓存、== 与 equals 这几个必问题。
>
> 章节顺序严格按课程 xmind 大纲组织，最后两章为大纲外补充（校招必考）。

## 目录

| 章 | 内容 | 重要度 |
| --- | --- | --- |
| 1 | 入门：JDK 组成、cmd 常见命令 | ★ |
| 2 | 基础语法 | ★★ |
| 3 | 程序流程控制 | ★ |
| 4 | 面向对象编程 | ★★★ |
| 5 | 类的基本语法 | ★★★ |
| 6 | 继承 | ★★★ |
| 7 | 多态 | ★★★ |
| 8 | final | ★★ |
| 9 | 单例类（设计模式） | ★★ |
| 10 | 枚举类 | ★★ |
| 11 | 抽象类 | ★★★ |
| 12 | 接口 | ★★★ |
| 13 | 抽象与接口的区别（薄弱点） | ★★★ |
| 14 | 代码块 | ★★ |
| 15 | 内部类 | ★★★ |
| 16 | 函数式编程 | ★★★ |
| 17 | 常用 API：String / ArrayList | ★★★ |
| 18 | 异常 | ★★★ |
| 19 | 泛型 | ★★★ |
| 20 | 集合框架（薄弱点，HashMap 讲透） | ★★★★ |
| 21 | Stream 流 | ★★★ |
| 22 | File、IO 流 | ★★★ |
| 23 | 多线程（薄弱点，线程池讲透） | ★★★★ |
| 24 | 网络编程、即时通信 | ★★ |
| 25 | Java 高级技术（单元测试/反射/注解/动态代理） | ★★★ |
| 26 | 【大纲外】Java 8+ 新特性汇总 | ★★★ |
| 27 | 【大纲外】JVM 基础 | ★★★★ |

---

## 一、入门：JDK 的组成、cmd 常见命令

### 1.1 是什么

**JDK = JVM + 核心类库 + 开发工具**。三层关系必须能画出来：

```
        JDK（java development kit，开发工具包）
┌───────────────────────────────────────────────┐
│  ┌─────────────────────────────────────────┐  │
│  │  JRE（java runtime environment，运行环境）│  │
│  │  ┌───────────────────────────────────┐  │  │
│  │  │  JVM（java virtual machine）       │  │  │
│  │  │  执行 .class 字节码                │  │  │
│  │  └───────────────────────────────────┘  │  │
│  │  + 核心类库（String、ArrayList…）        │  │
│  └─────────────────────────────────────────┘  │
│  + 开发工具：javac（编译）、java（运行）、        │
│    javadoc（文档）、jdb（调试）、jps/jstack…     │  │
└───────────────────────────────────────────────┘
```

| 名词 | 包含什么 | 谁能用 |
| --- | --- | --- |
| JDK | JRE + 编译器 + 工具 | 开发者 |
| JRE | JVM + 核心类库 | 只想运行程序的人 |
| JVM | 执行字节码的虚拟机 | — |

**为什么这么设计（一次编写，到处运行）**：源码编译成与平台无关的 `.class` 字节码，各平台各自实现 JVM 来解释执行。跨平台的是字节码 + JVM，不是 Java 语言本身。

### 1.2 cmd 常见命令（Windows）

| 命令 | 作用 |
| --- | --- |
| `盘符:` | 切换盘符，如 `d:` |
| `cd 目录` | 进入目录；`cd ..` 上一级；`cd \` 回根目录 |
| `dir` | 列出当前目录内容（Linux 是 `ls`） |
| `cls` | 清屏（Linux 是 `clear`） |
| `mkdir 名` / `rd 名` | 建目录 / 删空目录 |
| `del 文件` | 删除文件 |
| `type 文件` | 看文件内容（Linux 是 `cat`） |
| `javac Hello.java` | 编译，生成 `Hello.class` |
| `java Hello` | 运行（**不带 .class**） |
| `java -version` | 看 JDK 版本 |
| `echo %JAVA_HOME%` | 看环境变量（Linux 是 `$JAVA_HOME`） |

### 1.3 面试怎么问

- 「JDK 和 JRE 的区别？」→ JRE 只能运行，JDK = JRE + 开发工具。
- 「Java 为什么跨平台？」→ 编译成字节码，由各平台 JVM 执行；JVM 本身不跨平台。
- 「`java Hello` 为什么不用写 `.class`？」→ 参数是**类名**，JVM 自己去类路径找 `Hello.class`。

---

## 二、基础语法

### 2.1 注释

| 类型 | 写法 | 编译后 | 用途 |
| --- | --- | --- | --- |
| 单行 | `// 内容` | 丢弃 | 行内说明 |
| 多行 | `/* 内容 */` | 丢弃 | 成段说明（**不能嵌套**） |
| 文档注释 | `/** 内容 */` | 保留到 javadoc | 生成 API 文档，可写 `@param @return @author` |

```java
/**
 * 两数相加
 * @param a 加数
 * @param b 被加数
 * @return 和
 */
public static int add(int a, int b) { return a + b; }
```

### 2.2 字面量

```java
100          // 整数
3.14         // 小数（double）
'a'          // 字符，单引号只能一个字符
"abc"        // 字符串，双引号
true/false   // 布尔
null         // 空引用，只能赋给引用类型
0x1F         // 十六进制 31
0b1010       // 二进制 10
1_000_000    // 下划线分隔，JDK7+ 只为人眼服务
10L          // long 字面量
3.14F        // float 字面量
```

**坑**：`'a' + 1` 结果是 `98`（int），不是 `"a1"`；`"" + 'a'` 才是字符串。

### 2.3 变量

```java
int age = 18;              // 声明 + 赋值
int a = 1, b = 2;          // 同类型多个
final double PI = 3.14;    // 常量，只能赋一次值
```

| 位置 | 名称 | 存储 | 默认值 |
| --- | --- | --- | --- |
| 方法/代码块内 | 局部变量 | 栈 | **无默认值，必须先赋值** |
| 类中、方法外 | 成员变量（实例） | 堆（对象里） | 有（0 / 0.0 / false / null） |
| 类中 + static | 静态变量 | 方法区 | 同上 |

作用域原则：**变量只在它所在的那对 `{}` 内有效**；同名局部变量不能重复定义。

### 2.4 标识符

- 组成：字母、数字、`_`、`$`，**不能以数字开头**，不能是关键字，区分大小写。
- 约定（不是语法强制，但要照做）：类名 `UpperCamelCase`；方法/变量 `lowerCamelCase`；常量 `UPPER_SNAKE_CASE`；包名全小写。

### 2.5 数据类型

```
                     ┌─ 基本类型（8 种，值直接存在栈/对象里）
Java 数据类型 ───────┤   整数 4：byte(1B) short(2B) int(4B) long(8B)
                     │   小数 2：float(4B) double(8B)
                     │   字符 1：char(2B, Unicode, 无符号 0~65535)
                     │   布尔 1：boolean（JVM 规范未定大小，通常 1 字节）
                     └─ 引用类型：类、接口、数组、枚举、注解 → 存的是地址
```

| 类型 | 字节 | 范围/说明 | 默认值 |
| --- | --- | --- | --- |
| byte | 1 | -128 ~ 127 | 0 |
| short | 2 | -32768 ~ 32767 | 0 |
| int | 4 | ±21 亿 | 0 |
| long | 8 | 很大，字面量要加 `L` | 0L |
| float | 4 | 精度约 6~7 位，字面量加 `F` | 0.0F |
| double | 8 | 精度约 15~16 位，默认小数类型 | 0.0 |
| char | 2 | 单字符，如 `'中'` | `'\u0000'` |
| boolean | — | true/false | false |

**为什么小数默认 double**：双精度是 IEEE 754 的默认实现，精度更高；要 float 必须显式加 `F`，避免"我以为是 double 结果精度丢了"。

**float/double 不能用于金额**：`0.1 + 0.2 != 0.3`（二进制无法精确表示 0.1）。钱用 `BigDecimal`，且用 `new BigDecimal("0.1")` 字符串构造，用 `compareTo` 比较。

### 2.6 方法

```java
修饰符 返回值类型 方法名(参数列表) {
    方法体;
    return 返回值;      // void 方法可写 return; 直接结束
}
```

- **形参**：定义时的变量；**实参**：调用时传入的值。Java 只有**值传递**（见 4.6）。
- **重载（overload）**：同一类中方法名相同、**参数列表不同**（个数/类型/顺序），与返回值无关。
- 可变参数：`void f(int... nums)`，本质是数组，必须是最后一个参数，一个方法只能有一个。

```java
public static int sum(int... nums) {
    int s = 0;
    for (int n : nums) s += n;   // 当数组用
    return s;
}
sum();          // 0
sum(1, 2, 3);   // 6
```

### 2.7 类型转换

```
byte → short → int → long → float → double
              char ↗
小范围 → 大范围：自动类型转换（隐式）
大范围 → 小范围：强制类型转换（显式，可能丢精度/溢出）
```

```java
int a = 10;
long b = a;              // 自动
int c = (int) 3.99;      // 强制 → 3（截断，不四舍五入）
byte d = (byte) 200;     // 溢出 → -56（200-256）
int e = 'a';             // 97，char 可提升为 int
String s = 1 + 2 + "3";  // "33"（先算 1+2=3，再拼字符串）
String t = "" + 1 + 2;   // "12"
```

**为什么要强制转换**：编译器不保证安全（可能溢出），所以把责任交给你，写 `(类型)` 就是"我知道有风险，我负责"。

### 2.8 运算符

| 类别 | 运算符 | 易错点 |
| --- | --- | --- |
| 算术 | `+ - * / %` | 整数相除丢小数：`5/2 == 2`；`%` 结果符号跟**被除数**走 |
| 自增 | `++ --` | `a++` 先用后加，`++a` 先加后用 |
| 赋值 | `= += -= *= /= %=` | `s += 1` 隐含强转：`short s=1; s+=1;` 能编过 |
| 比较 | `> >= < <= == !=` | 结果一定是 boolean，**不能写成 `1<x<3`** |
| 逻辑 | `&& \|\| !` | `&&` 短路：左边 false 右边不执行 |
| 三元 | `条件 ? a : b` | 两分支类型要兼容 |
| 位运算 | `& \| ^ ~ << >> >>>` | `>>>` 无符号右移，负数会变正 |

```java
int a = 5, b = 2;
System.out.println(a / b);        // 2
System.out.println(a % b);        // 1
System.out.println(1 << 3);       // 8   左移 = 乘 2^n
System.out.println(-8 >> 1);      // -4  算术右移，符号位补 1
System.out.println(-8 >>> 28);    // 15  逻辑右移，高位补 0
```

---
## 三、程序流程控制

### 3.1 分支结构

| 结构 | 写法 | 适用 |
| --- | --- | --- |
| if | `if (条件) {}` | 单条件 |
| if-else | `if () {} else {}` | 二选一 |
| if-else if | 多分支 | 区间判断、范围匹配 |
| switch | `switch (表达式) { case 常量: ...; break; default: }` | **等值**匹配，分支多时更清晰 |
| 三元 | `条件 ? a : b` | 简单二选一赋值 |

```java
int score = 85;
if (score >= 90)      System.out.println("A");
else if (score >= 80) System.out.println("B");
else                  System.out.println("C");

switch (score / 10) {           // switch 支持 byte/short/int/char/String/枚举
    case 9, 10 -> System.out.println("A");   // JDK14+ 新写法，无穿透
    case 8 -> System.out.println("B");
    default -> System.out.println("C");
}
```

**switch 的坑（面试常问）**：
- 老式 `case` 不写 `break` 会**穿透**（继续执行下一个 case）。
- `case` 后面只能跟**常量**，不能写变量或范围（JDK21 才有 `case 1,2 ->` 和模式匹配）。
- `switch(null)` 抛 `NullPointerException`。
- `long/float/double/boolean` 不能做 switch 表达式。

**为什么要穿透这个"缺陷"**：它是有意保留的，可以合并多个 case 执行同一段逻辑（`case 1: case 2: ...`）。

### 3.2 循环结构

| 循环 | 语法 | 什么时候用 |
| --- | --- | --- |
| for | `for (初值; 条件; 步进)` | **次数已知** |
| while | `while (条件)` | 次数未知，先判断后执行 |
| do-while | `do {} while (条件);` | 至少执行一次（如输入校验） |
| 增强 for | `for (类型 变量 : 数组或集合)` | 遍历，不需要下标 |

```java
for (int i = 0; i < 3; i++) System.out.println(i);       // 0 1 2
int i = 0;
while (i < 3) { System.out.println(i); i++; }
do { System.out.println("至少一次"); } while (false);
int[] arr = {1, 2, 3};
for (int n : arr) System.out.println(n);                // 增强 for 不能改元素值
```

**跳转**：`break` 跳出当前层循环；`continue` 跳过本次进入下一次；`return` 直接结束方法。带标签可以跳出多层：`outer: for(...) { for(...) { break outer; } }`

**死循环**：`for(;;)` 或 `while(true)`，必须有 break 出口。

---
## 四、面向对象编程

### 4.1 什么是对象

**对象 = 数据（属性）+ 行为（方法）** 的封装体；**类 = 对象的模板**，对象是类的实例。Java 一切皆对象（除 8 种基本类型）。

面向对象三大特征（+ 一个扩展）：

| 特征 | 一句话 | 落地手段 |
| --- | --- | --- |
| 封装 | 藏细节，只暴露必要接口 | `private` 字段 + getter/setter |
| 继承 | 复用父类，扩展新能力 | `extends` |
| 多态 | 同一行为，不同表现 | 父类引用指向子类对象 |
| （抽象） | 只描述"能做什么"，不写"怎么做" | abstract 类 / 接口 |

```java
public class Car {
    String brand;          // 属性
    int speed;

    void run() {           // 行为
        System.out.println(brand + " 以 " + speed + "km/h 行驶");
    }
}

Car c = new Car();         // 类 → 对象，new 在堆上开辟空间
c.brand = "BYD";
c.speed = 60;
c.run();
```

`new` 干了什么：① 在堆上分配内存并清零（默认值）② 执行构造器 ③ 返回引用地址给栈上的变量 `c`。

### 4.2 快速入门：从面向过程到面向对象

```
面向过程：我要 洗菜 → 切菜 → 炒菜 → 装盘   （按步骤组织代码）
面向对象：找 厨师.做菜()                    （按"谁负责什么"组织代码）
```

以「学生管理系统」为例，对象化后就是：`Student`（数据类）+ `StudentManager`（操作类）+ `Main`（入口），职责单一、可复用、好测试。

### 4.3 为什么这么设计

- 数据和行为绑在一起 → 改内部实现不影响调用方（封装）。
- 用"名词"建模现实世界 → 代码结构 = 业务结构，好沟通。
- 通过继承和多态，新增需求是"加一个子类"，而不是"改一堆 if-else"（开闭原则）。

### 4.4 典型代码：一个完整的类

```java
public class Student {
    private String name;     // 属性私有
    private int age;

    public Student() {}                                  // 无参构造
    public Student(String name, int age) {               // 全参构造
        this.name = name;
        this.age = age;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public void study() { System.out.println(name + " 在学习"); }
}
```

### 4.5 值传递（高频面试点，必讲）

**结论：Java 只有值传递，没有引用传递。**

- 基本类型：传的是**值的副本**，方法内改动不影响外面。
- 引用类型：传的是**地址的副本**（不是引用本身），所以方法内**通过地址改对象内容**外面能看到；但方法内**让引用指向新对象**，外面看不到。

```java
public class PassByValue {
    static void changeInt(int x)      { x = 100; }
    static void changeArr(int[] a)    { a[0] = 100; }
    static void reassign(int[] a)     { a = new int[]{9, 9}; }

    public static void main(String[] args) {
        int n = 1;
        changeInt(n);
        System.out.println(n);        // 1    副本被改，原件不变

        int[] arr = {1, 2};
        changeArr(arr);
        System.out.println(arr[0]);   // 100  同地址，改的是堆里的对象

        reassign(arr);
        System.out.println(arr[0]);   // 100  只是副本改了指向，外面 arr 没变
    }
}
```

```
栈                堆
arr ──► 0x100 ──► [100, 2]
调用 reassign 时：副本 a 也指向 0x100，随后 a = new int[]{9,9} 让副本改指 0x200
→ 0x200 的对象成了垃圾，外面 arr 仍然指向 0x100
```

**面试怎么问**：「Java 是值传递还是引用传递？」→ 值传递；对引用类型传递的是引用的副本，所以出现"能改内容、不能换对象"的现象。追问常见：`swap(a, b)` 为什么交换不了两个对象的引用 → 因为换的只是副本。

### 4.6 重载 vs 重写（高频面试点）

| 维度 | 重载 Overload | 重写 Override |
| --- | --- | --- |
| 位置 | **同一个类**（或父子类中同名不同参） | 父子类之间 |
| 方法名 | 相同 | 相同 |
| 参数列表 | **必须不同**（个数/类型/顺序） | **必须相同** |
| 返回值 | 无关，可任意 | 相同或**子类型**（协变返回） |
| 访问权限 | 无关 | **不能比父类更严格** |
| 异常 | 无关 | 不能抛更宽的受检异常 |
| 绑定时机 | **编译期**（静态分派） | **运行期**（动态分派） |
| static/private/final | 可以重载 | **不能重写**（static 是隐藏） |

```java
class Animal { void eat(String food) { } }
class Dog extends Animal {
    @Override void eat(String food) { }   // 重写
    void eat(int n) { }                   // 重载（参数不同）
    // void eat(String food) throws Exception  ← 报错：不能抛更宽的受检异常
}
```

---
## 五、类的基本语法

### 5.1 构造器（constructor）

```java
public class User {
    private String name;
    private int age;

    public User() { }                       // 无参构造：不写任何构造器时编译器自动送
    public User(String name) { this(name, 0); }   // 构造器重载 + this(...) 调用本类另一个构造器
    public User(String name, int age) {
        this.name = name;                   // this.name 区分成员变量和参数
        this.age = age;
    }
}
```

**规则**：
1. 名字必须和类名相同，**没有返回值类型**（连 void 都不写）。
2. **一旦手写了任一构造器，默认无参构造就不送了**——需要就自己补。
3. `this(...)` 只能放在构造器**第一行**，且不能和 `super(...)` 同时出现。
4. 构造器不能继承、不能被重写、可以被私有化（单例就是这么干的）。

**为什么需要构造器**：创建对象时**一次性完成初始化**，避免"新建出来的对象字段是半成品"。

### 5.2 this 关键字

| 用法 | 含义 |
| --- | --- |
| `this.字段` | 指当前对象的字段（解决同名遮蔽） |
| `this.方法()` | 调用本类方法（可省略） |
| `this(...)` | 调用本类另一个构造器，必须在第一行 |
| `this` 单独用 | 表示当前对象的引用，可作参数/返回值（链式调用） |

**坑**：`this` 不能用在 static 方法里（static 属于类，没有"当前对象"）。

### 5.3 封装

三步：① 字段 `private` ② 提供 `public` 的 getter/setter ③ 在 setter 里做校验。

```java
public class Account {
    private double balance;

    public double getBalance() { return balance; }

    public void setBalance(double balance) {
        if (balance < 0) throw new IllegalArgumentException("余额不能为负");
        this.balance = balance;
    }
}
```

**为什么封装**：字段公开等于把内部结构写进别人的代码里，以后想加校验、改存储方式（比如 balance 改成 long 存分）就会全部编译失败。封装留了一个"改实现不破坏调用方"的缝。

### 5.4 Javabean

**定义**：一种**规范**，不是语法：① 类是 public ② 字段 private ③ 提供 public 无参构造 ④ 提供 public getter/setter ⑤ 通常实现 `Serializable`。

```java
public class Student implements java.io.Serializable {
    private String name;
    private int age;
    public Student() {}
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
```

**谁在用**：MyBatis / Spring / Jackson 全靠**无参构造 + setter 反射**装配对象。少一个无参构造，框架就报 `NoSuchMethodException`——这是最常见的"实体类报错"原因。

### 5.5 static 关键字

**含义**：属于**类**，不属于任何对象；随类加载而初始化，全类共享一份。

| 修饰对象 | 效果 | 调用方式 |
| --- | --- | --- |
| 成员变量 | 静态变量，全类共享 | `类名.变量` |
| 方法 | 静态方法，无 this | `类名.方法()` |
| 代码块 | 类加载时执行一次 | 自动 |
| 内部类 | 静态内部类，可独立创建 | `new Outer.Inner()` |
| 导入 | 静态导入 | `import static java.lang.Math.*;` |

```java
public class Counter {
    private static int count = 0;    // 所有对象共享
    private int id;

    public Counter() { id = ++count; }
    public static int getCount() { return count; }   // 静态方法不能访问 id
}
```

**static 的 4 条铁律（面试背）**：
1. 静态方法里**不能**直接用 `this`、`super`、实例字段/实例方法。
2. 实例方法里**可以**用静态成员。
3. 静态方法**不能被重写**，只能被隐藏（多态对 static 无效）。
4. `static` 与 `abstract` 不能同时修饰同一个方法（一个要类加载就存在，一个要子类实现）。

**为什么这么设计**：static 成员在类加载时就存在，实例成员要 `new` 才有；如果允许静态方法访问实例字段，JVM 根本不知道访问哪个对象的字段。

---
## 六、继承

### 6.1 认识继承

```java
public class Animal {                // 父类 / 超类 / 基类
    private String name;
    public void eat() { System.out.println(name + " 吃东西"); }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

public class Dog extends Animal {    // 子类 / 派生类
    public void bark() { System.out.println("汪汪"); }
}

Dog d = new Dog();
d.setName("旺财");     // 继承来的方法
d.eat();              // 旺财 吃东西
d.bark();
```

**语法**：`class 子类 extends 父类 {}`，Java **单继承**（一个子类只能有一个直接父类），但可以多层继承；所有类默认继承 `Object`。

### 6.2 权限修饰符

| 修饰符 | 本类 | 同包 | 子类（不同包） | 任意 |
| --- | --- | --- | --- | --- |
| `private` | ✅ | ❌ | ❌ | ❌ |
| 缺省（default） | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

**范围记忆**：private < default < protected < public。

**注意**：`protected` 在**不同包子类**中，只能通过 `this`/子类对象访问，不能通过父类对象访问。

### 6.3 继承的特点

- 子类**拥有**父类非私有成员（但不是"复制"，是共享同一份方法定义）。
- 子类可以**扩展**新成员，也可以**重写**父类方法。
- 构造器**不能继承**，但子类构造器一定**先调父类构造器**。
- 私有成员被继承了吗？——**被继承但不可直接访问**，可以间接通过父类的 public 方法使用。
- 不要为了复用而滥用继承：`Dog extends Animal` 是"is-a"；"has-a"（比如 `Car` 有 `Engine`）应该用组合。

### 6.4 方法重写

```java
class Animal {
    public Animal getSelf() { return this; }
    void eat() { System.out.println("动物吃"); }
}

class Cat extends Animal {
    @Override
    public Cat getSelf() { return this; }      // 返回值可以是子类型（协变返回）
    @Override
    void eat() {                               // 权限不能变小：这里保持 default
        super.eat();                           // 想保留父类逻辑就 super.方法()
        System.out.println("猫吃鱼");
    }
}
```

**为什么重写**：父类给的默认实现不够具体，子类要按自己的方式做同一件事——这正是多态的基础。

### 6.5 子类构造器（super）

```java
class Animal {
    private String name;
    public Animal() { System.out.println("Animal 无参"); }
    public Animal(String name) { this.name = name; }
}

class Dog extends Animal {
    public Dog() {
        super();               // 不写也默认有，且必须第一行
    }
    public Dog(String name) {
        super(name);           // 父类没有无参构造时，必须显式调用有参的
    }
}
```

**执行顺序**（面试必答）：

```
父类静态代码块 → 子类静态代码块（仅第一次加载）
→ 父类实例代码块 → 父类构造器
→ 子类实例代码块 → 子类构造器
→ 对象可用
```

**为什么先父后子**：子类构造器里可能用到父类成员，必须保证父类部分先初始化完整。

---

## 七、多态

### 7.1 认识多态

**形式**：父类引用指向子类对象 `Animal a = new Dog();`

**前提**：① 继承或实现 ② 方法重写 ③ 父类引用指向子类对象。

```java
class Animal { void sound() { System.out.println("动物叫"); } }
class Dog extends Animal { @Override void sound() { System.out.println("汪汪"); } }
class Cat extends Animal { @Override void sound() { System.out.println("喵喵"); } }

public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound();                 // 汪汪 —— 编译看左边，运行看右边
        // a.bark();               // 报错：编译期按 Animal 检查，Animal 没有 bark
        Dog d = (Dog) a;           // 向下转型
        d.bark();
    }
}
```

**成员访问规则**（高频）：

| 成员 | 编译看左边 | 运行看右边 |
| --- | --- | --- |
| 方法 | ✅ 决定能否调用 | ✅ 实际执行子类重写版本 |
| 变量 | ✅ | ❌ 用的是**父类的值**（变量不参与多态） |
| static 方法 | ✅ | ❌ 调用父类的 |
| private 方法 | ✅ | ❌ 父类的 |

```java
class A { int x = 1; int getX() { return x; } }
class B extends A { int x = 2; int getX() { return x; } }
A a = new B();
System.out.println(a.x);       // 1
System.out.println(a.getX());  // 2
```

**为什么变量不参与多态**：方法靠**动态分派**（运行期查虚方法表 vtable），字段访问是编译期已经算好的偏移量，没有表可查。

### 7.2 多态的好处

```java
// 没有多态：每加一种动物就要改这个方法
void feed(Animal a) { a.sound(); }        // 有它一个就够了
```

| 好处 | 说明 |
| --- | --- |
| 解耦 | 调用方只依赖父类/接口，不关心具体实现 |
| 可扩展 | 新增子类**不用改**调用代码（开闭原则） |
| 统一类型 | 数组 `Animal[]`、集合 `List<Animal>` 能装所有子类 |
| 便于替换 | 底层实现换了，调用代码零改动 |

### 7.3 多态下的类型转换

| 转换 | 写法 | 规则 | 风险 |
| --- | --- | --- | --- |
| 自动（向上转型） | `Animal a = new Dog();` | 子 → 父，一定安全 | 无，但只能调父类声明的方法 |
| 强制（向下转型） | `Dog d = (Dog) a;` | 父 → 子，必须有 `instanceof` 保护 | 类型不对抛 `ClassCastException` |

```java
Animal a = new Cat();
if (a instanceof Dog d) {        // JDK16+ 模式匹配，省一次强转
    d.bark();
} else {
    System.out.println("不是狗，不能转");
}
```

**坑**：`(Dog) new Animal()` 编译能过、运行必炸——因为堆里那个对象根本不是 Dog。转型是否合法看**对象的真实类型**，不看变量类型。

---

## 八、final

### 8.1 final 可修饰什么

| 位置 | 效果 | 例子 |
| --- | --- | --- |
| 修饰**类** | 不能被继承（"太监类"，无子类） | `public final class String` |
| 修饰**方法** | 不能被子类重写 | `public final void run()` |
| 修饰**变量** | 只能赋值一次 | `final int MAX = 100;` |
| 修饰**引用类型** | 地址不能变，**对象内容可以变** | `final List<String> l = new ArrayList<>(); l.add("a");` ✅ |

```java
final int A = 1;
// A = 2;                          // 编译错误：不能重新赋值

final int[] arr = {1, 2};
arr[0] = 99;                       // 合法！final 锁的是引用，不是内容
// arr = new int[]{3};             // 编译错误

class Foo { final void m() {} }
// class Bar extends Foo { void m() {} }   // 编译错误：不能重写 final
```

**为什么要 final**：① 线程安全（不可变对象天然安全）② 编译器可做内联优化 ③ 表达设计意图（这个值/方法/层次到此为止）。

### 8.2 常量

```java
public static final double PI = 3.14159;
public static final String BASE_URL = "https://api.example.com";
```

**规范**：`public static final` + 全大写 + 下划线；编译期常量（字面量或字面量表达式）会被**内联**到使用处——所以改了常量值，引用它的类如果没重编译，用的还是旧值（这是 `.class` 没全量重编时的经典 bug）。

**面试追问**：`final` 修饰局部变量在匿名内部类里——JDK8 起只要"effectively final"（不被二次赋值）就行，不再强制写 final。

### 8.3 final / finally / finalize（高频面试点）

| 关键字 | 是什么 | 用在哪 | 备考要点 |
| --- | --- | --- | --- |
| `final` | **修饰符** | 类/方法/变量 | 不可继承/重写/重赋值 |
| `finally` | **异常处理块** | try-catch-finally | 一定执行（`System.exit(0)` 或 JVM 崩溃除外） |
| `finalize()` | **Object 的方法** | 对象被 GC 前调用一次 | JDK9 起 `@Deprecated`，**已不推荐**，别用来释放资源 |

```java
try {
    return 1;
} finally {
    System.out.println("finally 一定执行");   // 先打印，再返回值
}
```

**finally 与 return 的顺序（面试绝杀题）**：
1. `try` 里 `return` 算出的返回值先存入临时变量；
2. 执行 `finally`；
3. 若 `finally` 里**没有** return，则返回那个临时值（`finally` 里改局部变量**不影响**结果）；
4. 若 `finally` 里**有** return，则覆盖，直接返回 finally 的值（还会吞掉 try 里的异常）。

```java
static int f() {
    int x = 1;
    try { return x; }          // 临时值 = 1
    finally { x = 99; }        // 改的是局部变量，返回值仍是 1
}
static int g() {
    try { return 1; }
    finally { return 2; }      // 覆盖 → 返回 2
}
```

---

## 九、单例类（设计模式）

**目标**：一个 JVM 里**只有一个实例**，并提供全局访问点。

特征（三条缺一不可）：① 私有构造器 ② 私有静态实例 ③ 公有静态获取方法。

### 9.1 饿汉式

```java
public class Singleton1 {
    // 类加载时就创建，天然线程安全
    private static final Singleton1 INSTANCE = new Singleton1();
    private Singleton1() {}
    public static Singleton1 getInstance() { return INSTANCE; }
}
```

| 优点 | 缺点 |
| --- | --- |
| 写法最简单，无锁，绝对线程安全 | 类一加载就占内存；如果构造里做 IO，启动变慢 |

### 9.2 懒汉式

```java
public class Singleton2 {
    // volatile 防止指令重排导致"拿到未初始化完的对象"
    private static volatile Singleton2 instance;
    private Singleton2() {}
    public static Singleton2 getInstance() {
        if (instance == null) {                       // 第一次检查，避免每次都加锁
            synchronized (Singleton2.class) {
                if (instance == null) {               // 第二次检查，防止并发重复创建
                    instance = new Singleton2();
                }
            }
        }
        return instance;
    }
}
```

**为什么要两次判空**：外层判空挡住绝大多数已创建后的调用，避免无谓加锁；内层判空挡住"同时通过外层检查"的两个线程重复创建。

**为什么要 volatile**：`new Singleton2()` 分三步（分配内存 → 初始化 → 引用赋值），JVM 可能重排为 1-3-2，另一个线程可能拿到"引用非 null 但字段还是默认值"的对象。`volatile` 禁止这种重排并保证可见性。

**更好的写法（静态内部类，面试加分）**：

```java
public class Singleton3 {
    private Singleton3() {}
    private static class Holder {                  // 用到时才加载，天然懒加载
        private static final Singleton3 INSTANCE = new Singleton3();
    }
    public static Singleton3 getInstance() { return Holder.INSTANCE; }
}
```

**枚举单例（《Effective Java》推荐）**：`enum Singleton { INSTANCE; }` —— 线程安全、防反射攻击、防反序列化破坏。

**破坏单例的两种方式**：反射调私有构造、反序列化。普通写法要加防护，枚举写法天然免疫。

---
## 十、枚举类

### 10.1 写法

```java
public enum Season {
    SPRING("春天", 1), SUMMER("夏天", 2), AUTUMN("秋天", 3), WINTER("冬天", 4);

    private final String cnName;
    private final int code;

    Season(String cnName, int code) {      // 构造器只能是 private（不写也是 private）
        this.cnName = cnName;
        this.code = code;
    }
    public String getCnName() { return cnName; }
    public int getCode() { return code; }

    public static Season of(int code) {                       // 自定义查找
        for (Season s : values()) if (s.code == code) return s;
        throw new IllegalArgumentException("非法季节码: " + code);
    }
}
```

其实 `enum` 编译后就是一个 `final class Xxx extends java.lang.Enum`，每个枚举值是该类的 `public static final` 实例。

### 10.2 特点

| 特点 | 说明 |
| --- | --- |
| 类型安全 | 只能取定义好的常量，编译期就拦住乱传值 |
| 天然单例 | 每个枚举值在 JVM 中只有一个实例 |
| 自动继承 `Enum` | 不能再 extends 别的类，但可以实现接口 |
| 自带方法 | `values()` `valueOf(String)` `name()` `ordinal()` `compareTo()` |
| 可带字段/方法/构造器 | 构造器必须私有，枚举值必须写在**第一行**且以 `;` 结尾 |
| switch 友好 | `case SPRING:` 不用写类名 |
| 序列化安全 | 反序列化拿到的还是同一个实例 |

```java
Season s = Season.AUTUMN;
System.out.println(s.name());            // AUTUMN
System.out.println(s.ordinal());         // 2（从 0 开始）
System.out.println(Season.valueOf("WINTER").getCnName());  // 冬天
for (Season x : Season.values()) System.out.println(x);
```

**坑**：
- `ordinal()` 依赖声明顺序，**别拿它当业务码持久化**（顺序一改数据就乱），用自定义 `code`。
- `valueOf("不存在")` 抛 `IllegalArgumentException`，不是返回 null。

### 10.3 应用场景

| 场景 | 例子 |
| --- | --- |
| 状态机/状态值 | `OrderStatus: CREATED, PAID, SHIPPED, CLOSED` |
| 固定选项 | 性别、星期、季节、支付方式 |
| 单例 | `enum Singleton { INSTANCE; }` |
| 策略/类型分发 | 每个枚举值重写抽象方法实现不同行为 |

```java
public enum PayType {
    ALIPAY { public void pay() { System.out.println("支付宝"); } },
    WECHAT { public void pay() { System.out.println("微信"); } };
    public abstract void pay();      // 每个常量各自实现 → 比 if-else 干净
}
```

**为什么用枚举而不是 `static final int`**：int 常量没有类型约束（`setStatus(999)` 也能编过），也没有"遍历所有值""名字"这些能力。

---

## 十一、抽象类

### 11.1 特点

```java
public abstract class Shape {                 // 抽象类
    protected String name;
    public Shape(String name) { this.name = name; }

    public abstract double area();            // 抽象方法：只有声明，没有方法体

    public void print() {                     // 普通方法：可以有实现
        System.out.println(name + " 面积 " + area());   // 调用子类实现 → 模板方法
    }
}

public class Circle extends Shape {
    private final double r;
    public Circle(double r) { super("圆"); this.r = r; }
    @Override public double area() { return Math.PI * r * r; }
}
```

| 规则 | 说明 |
| --- | --- |
| 有抽象方法 → 类必须声明 abstract | 反之不成立（抽象类可以没有抽象方法，如想禁止实例化） |
| **不能 new** | 只能被继承，由子类实例化 |
| 可以有构造器 | 给子类 `super(...)` 用 |
| 可以有字段、静态方法、普通方法、final 方法 | 这是它比接口"重"的地方 |
| 子类要么实现全部抽象方法，要么自己也是抽象类 | — |
| `abstract` 与 `private`/`static`/`final` 不能共存 | 抽象方法就是要给子类实现的 |

### 11.2 好处

1. **强制子类实现**：不实现就编不过，避免"忘了实现某个方法"。
2. **代码复用**：公共字段和公共逻辑写在抽象类，子类只写差异部分。
3. **模板方法模式**：父类固定流程，把可变步骤留给子类（`print()` 里调 `area()` 就是雏形）。

### 11.3 注意事项

- 抽象类**不能实例化**，但可以声明引用：`Shape s = new Circle(2);`
- 抽象类**不能是 final**（final 不许继承，abstract 必须被继承）。
- 抽象方法**不能是 private/static/final**，也不能有方法体。
- `abstract` 类可以继承普通类。

### 11.4 应用场景

- 一组类"**大部分相同、少部分不同**"（如 `InputStream` 的子类们，`HttpServlet`）。
- 想复用代码 + 约束子类必须实现某些方法。
- 需要**非静态非 public 的成员**（接口字段都是 public static final，做不到）。

---

## 十二、接口

### 12.1 概述

```java
public interface Flyable {
    // 编译后自动加 public static final
    int MAX_SPEED = 1000;
    // 编译后自动加 public abstract
    void fly();
}
```

JDK8 之前接口里**只有**：常量 + 抽象方法。JDK8 加默认方法和静态方法，JDK9 加私有方法。

**类可以实现多个接口**：`class Bird extends Animal implements Flyable, Comparable<Bird>`。

### 12.2 接口好处

| 好处 | 说明 |
| --- | --- |
| 多实现 → 补上单继承的短板 | 一个类可以同时是"可飞的""可比较的" |
| 面向接口编程 | 调用方只依赖行为约定，实现随便换（`List list = new ArrayList<>()`） |
| 解耦 + 可测试 | 单元测试里换成 Mock 实现即可 |
| 多态的统一入口 | `void sort(List<? extends Comparable>)` 能接收所有可比较类型 |

### 12.3 JDK8 开始接口新增的 3 种方法

```java
public interface Api {
    void core();                                    // 1. 抽象方法（一直都是）

    default void log(String msg) {                  // 2. 默认方法（JDK8）
        System.out.println("[log] " + msg);
    }

    static Api of() { return new ApiImpl(); }        // 3. 静态方法（JDK8）

    private void check() { }                         // 4. 私有方法（JDK9，供默认方法复用）
}
```

| 方法类型 | 修饰符 | 有方法体 | 谁能调用 | 为什么加 |
| --- | --- | --- | --- | --- |
| 抽象方法 | `public abstract` | ❌ | 子类实现后 | 接口的核心契约 |
| 默认方法 | `public default` | ✅ | 实现类对象 | **接口演进**：给老接口加方法，不想让所有实现类全改一遍（如 `Collection.stream()`） |
| 静态方法 | `public static` | ✅ | `接口名.方法()` | 给接口配工具方法，不用另建 `XxxUtils` |
| 私有方法 | `private` | ✅ | 仅接口内部 | 多个默认方法抽公共逻辑，不外暴露 |

**默认方法的冲突（面试常问）**：一个类同时实现两个接口，两个接口有**同签名**的默认方法 → **编译报错**，必须在类里重写；如果类继承的父类里有同名具体方法，**父类优先**（类优先原则）。

```java
interface A { default void hi() { System.out.println("A"); } }
interface B { default void hi() { System.out.println("B"); } }
class C implements A, B {
    @Override public void hi() { A.super.hi(); }   // 必须显式指定用哪个
}
```

### 12.4 注意事项

- 接口**不能 new**，不能有构造器。
- 接口中的字段**隐式 `public static final`**，必须初始化，不能改。
- 接口方法**隐式 public**，实现时**不能降低权限**（不能写成 default/protected）。
- 接口可以**继承多个接口**：`interface C extends A, B {}`。
- JDK8 的默认方法**不是** abstract，但也**不能**是 final/private（JDK9 后可以有 private 方法）。
- 一个类实现接口却没实现全部抽象方法 → 该类必须声明为 abstract。

---

## 十三、抽象与接口的区别（薄弱点，重点）

### 13.1 对比表

| 维度 | 抽象类 abstract class | 接口 interface |
| --- | --- | --- |
| 关键字 | `extends`（单继承） | `implements`（**多实现**）；接口间 `extends` 可多继承 |
| 成员变量 | 任意（private/protected，可变） | 只能 `public static final` 常量 |
| 方法 | 抽象方法 + 普通方法 + static + final | 抽象 + default + static + private(JDK9) |
| 构造器 | **有**（供子类 super） | **无** |
| 代码复用 | 强（可写状态和逻辑） | 弱（JDK8 前完全不能） |
| 设计语义 | **is-a**，"你是什么" | **can-do / has-a-ability**，"你能做什么" |
| 耦合度 | 高（子类绑死父类） | 低（只依赖行为约定） |
| 扩展影响 | 加抽象方法 → 所有子类都得改 | 加 default 方法 → 实现类**不用改** |
| 典型例子 | `InputStream`、`AbstractList`、`HttpServlet` | `List`、`Comparable`、`Serializable`、`Runnable` |

### 13.2 选用场景

| 你的情况 | 选 |
| --- | --- |
| 多个类**共享状态和公共实现**，只有少数步骤不同 | 抽象类（模板方法） |
| 只定义**能力/契约**，实现可能五花八门、互不相关 | 接口 |
| 需要多重继承式的组合能力 | 接口 |
| 要给已有接口加方法又不能破坏实现类 | 接口 + `default` |
| 既要复用又要多态 | **抽象类实现接口**，子类继承抽象类（`AbstractList implements List`） |

**一句话总结**：抽象类回答"**是什么**"，接口回答"**能干什么**"；拿不准时优先接口（组合优于继承，接口比抽象类更松）。

**面试怎么问**：
- 「抽象类必须有抽象方法吗？」→ 不必须；有抽象方法才必须是抽象类。
- 「接口能有方法体吗？」→ JDK8 后可以（default/static），JDK9 后可加 private。
- 「为什么 Java 单继承？」→ 多继承会有"菱形问题"（两个父类同签名方法该用谁），接口用默认方法 + 显式重写来规避。

---
## 十四、代码块

### 14.1 静态代码块

```java
public class Config {
    static {
        System.out.println("类加载时执行，且只执行一次");
    }
}
```

| 要点 | 说明 |
| --- | --- |
| 执行时机 | **类加载时**，且只执行一次（不管 new 多少次） |
| 用途 | 初始化静态资源：加载配置文件、注册驱动、初始化静态集合 |
| 顺序 | 多个静态块按**书写顺序**执行，且**先于** main 方法 |
| 限制 | 只能用 static 成员，不能用 this |

```java
static {
    // 加载 properties 一次的典型写法
    Properties p = new Properties();
    // ...
}
```

### 14.2 实例代码块

```java
public class User {
    private int id;
    {                        // 实例代码块：每次 new 都会执行
        id = 1;
        System.out.println("实例代码块");
    }
    public User() { System.out.println("构造器"); }
}
new User();   // 输出：实例代码块 → 构造器
```

| 要点 | 说明 |
| --- | --- |
| 执行时机 | **每次创建对象**时，**先于**构造器 |
| 用途 | 多个构造器共用的初始化逻辑（现在更常用 `this(...)` 替代） |
| 位置 | 编译后会被**塞进每个构造器的最前面**（super() 之后） |

### 14.3 三者执行顺序（必背）

```
父类静态块 → 子类静态块
→ 父类实例块 → 父类构造器
→ 子类实例块 → 子类构造器
```

```java
class P { static { System.out.println("P静态"); } { System.out.println("P实例"); } P(){ System.out.println("P构造"); } }
class S extends P { static { System.out.println("S静态"); } { System.out.println("S实例"); } S(){ System.out.println("S构造"); } }
new S();
// P静态 S静态 P实例 P构造 S实例 S构造
new S();   // 静态块不再执行：P实例 P构造 S实例 S构造
```

**为什么这样设计**：静态块服务于"类"的初始化，必须最早且仅一次；实例块是对象初始化的一部分，跟着对象走。

---

## 十五、内部类

**为什么需要内部类**：① 一个类只被另一个类使用，藏起来减少污染 ② 内部类能直接访问外部类的私有成员 ③ 匿名内部类可以"就地实现接口"，省掉一个文件。

### 15.1 成员内部类

```java
public class Outer {
    private int num = 10;

    public class Inner {               // 成员内部类，持有外部类对象引用
        public void show() {
            System.out.println(num);              // 直接访问外部私有
            System.out.println(Outer.this.num);   // 外部类对象.this
        }
    }
}
Outer o = new Outer();
Outer.Inner i = o.new Inner();     // 必须先有外部对象
```

**坑**：成员内部类**不能有静态成员**（JDK16 前），因为它依附于外部实例。

### 15.2 静态内部类

```java
public class Outer {
    private static int count = 1;
    public static class Inner {
        public void show() { System.out.println(count); }   // 只能访问外部静态成员
    }
}
Outer.Inner i = new Outer.Inner();    // 不需要外部对象
```

**用途**：单例的 Holder 模式、Builder 模式、Map 的 `Node`/`Entry`。

### 15.3 局部内部类

```java
public void method() {
    final int x = 5;
    class Local {                 // 定义在方法里，只能在方法内用
        void show() { System.out.println(x); }   // 只能访问 effectively final 的局部变量
    }
    new Local().show();
}
```

**为什么只能访问 final 的局部变量**：局部变量在栈上，方法结束就没了；内部类对象可能活得更久（被返回）。所以编译器把值**复制**进内部类的字段——复制后如果原变量还能改，两边就不一致了，于是强制不可变。

### 15.4 匿名内部类（讲透）

**本质**：没有名字的**局部内部类**，同时完成"定义类 + 创建对象"两件事，**只能创建一个对象**。

```java
// ① 实现接口
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("匿名内部类实现 Runnable");
    }
};
r.run();

// ② 继承抽象类
Animal a = new Animal() {
    @Override public void sound() { System.out.println("喵"); }
};

// ③ 常见于回调/监听器/排序比较器
list.sort(new Comparator<String>() {
    @Override public int compare(String o1, String o2) { return o1.length() - o2.length(); }
});
```

**编译产物**：`Outer$1.class`（`$数字` 就是匿名类），所以匿名类一多，class 文件会爆。

**4 个必须知道的特点**：

| 特点 | 说明 |
| --- | --- |
| 没有类名 | 无法再 new 第二个，无法写构造器 |
| 一次性 | 定义即使用，适合"用完就扔"的实现 |
| 捕获外部变量 | 只能捕获 **effectively final** 的局部变量；可自由访问外部类成员 |
| `this` 语义 | 匿名类里的 `this` 指匿名类对象本身，要外部对象得写 `Outer.this` |

**匿名内部类 → Lambda 的对照（面试常问）**：

```java
// 匿名内部类：6 行
Runnable r1 = new Runnable() { public void run() { System.out.println("hi"); } };
// Lambda：1 行（前提：接口是函数式接口，只有一个抽象方法）
Runnable r2 = () -> System.out.println("hi");
```

**Lambda 不能完全替代匿名内部类**：Lambda 只能用于**函数式接口**；抽象类、多方法接口、需要重写多个方法、需要自己的字段/状态时，还得用匿名内部类。

**坑**：匿名内部类里访问的局部变量必须是 final/effectively final，否则编译报 `Variable 'x' is accessed from within inner class, needs to be final or effectively final`。想改值就用长度为 1 的数组或 `AtomicInteger` 绕（能绕但不优雅）。

---
## 十六、函数式编程

### 16.1 Lambda

**是什么**：Lambda 是**函数式接口**（只有一个抽象方法的接口）的简写实现，本质是"把一个方法当成值传出去"。

```java
// 完整匿名内部类
Comparator<Integer> c1 = new Comparator<Integer>() {
    public int compare(Integer a, Integer b) { return b - a; }
};
// Lambda
Comparator<Integer> c2 = (a, b) -> b - a;
```

**语法三种形态**：

```java
() -> System.out.println("无参");                 // 无参
x -> x * 2                                        // 一个参数，括号可省
(a, b) -> { int s = a + b; return s; }            // 多参数 + 多行，需 return
(str) -> str.length()                             // 参数类型可省（编译器推断）
```

| 规则 | 说明 |
| --- | --- |
| 只能用于函数式接口 | 接口必须有且仅有**一个抽象方法**（`@FunctionalInterface` 可校验） |
| 参数类型可省略 | 靠上下文推断；要写就全写，不能一半写一半省 |
| 单表达式可省 `{}` 和 `return` | 多行必须写 `{}` 和 `return` |
| 不能访问非 final 局部变量 | 与匿名内部类同因（捕获值） |
| `this` 指外部类对象 | 这点和匿名内部类**不同**（匿名类里 this 是自己） |

**为什么引入**：让 Java 能写"行为参数化"——把一段逻辑当参数传，配合 Stream 少写大量 for 循环外加样板代码。底层用 `invokedynamic` 实现，不会像匿名类那样生成 `Xxx$1.class`。

**常用内置函数式接口（背下来）**：

| 接口 | 方法 | 含义 |
| --- | --- | --- |
| `Supplier<T>` | `T get()` | 无入参有返回（生产者） |
| `Consumer<T>` | `void accept(T)` | 有入参无返回（消费者） |
| `Function<T,R>` | `R apply(T)` | 一入一出（转换） |
| `BiFunction<T,U,R>` | `R apply(T,U)` | 两入一出 |
| `Predicate<T>` | `boolean test(T)` | 判断（过滤） |
| `UnaryOperator<T>` | `T apply(T)` | 同类型一入一出 |
| `Runnable` / `Callable` | `run()` / `call()` | 无参无返回 / 有返回 |

```java
Function<String, Integer> len = String::length;
System.out.println(len.apply("hello"));        // 5
Predicate<String> notEmpty = s -> !s.isEmpty();
```

### 16.2 方法引用

**是什么**：Lambda 的进一步简化——当 Lambda 体**只是调用一个已有方法**时，直接引用那个方法。

**四种形式**：

| 形式 | 写法 | 等价的 Lambda | 条件 |
| --- | --- | --- | --- |
| 静态方法引用 | `类名::静态方法` | `x -> 类名.静态方法(x)` | 参数一一对应 |
| 实例方法引用（特定对象） | `对象::实例方法` | `x -> 对象.方法(x)` | 对象已存在 |
| 实例方法引用（任意对象） | `类名::实例方法` | `(a,b) -> a.方法(b)` | 第一个参数当调用者 |
| 构造器引用 | `类名::new` | `x -> new 类名(x)` | 参数匹配某个构造器 |

```java
List<String> list = List.of("bb", "a", "ccc");
list.forEach(System.out::println);              // 对象::实例方法
list.stream().map(String::length);              // 类名::实例方法，s -> s.length()
list.stream().map(Integer::parseInt);           // 类名::静态方法
list.stream().map(StringBuilder::new);          // 构造器引用
String[] arr = list.stream().toArray(String[]::new);
```

**为什么用它**：语义更直白（"就是调这个已有方法"），且比 Lambda 少一层包装。

**坑**：方法引用要求**签名严格匹配**，参数个数/类型/返回值不符就编不过；不要为了用它牺牲可读性。

---

## 十七、常用 API：String、ArrayList

### 17.1 String 概述

```java
String s = "abc";
s = s + "d";          // 不是改原对象，而是产生了新对象 "abcd"
```

**结论：String 是不可变类**。`private final char[] value`（JDK9 起改为 `byte[] value` + `coder`）＋ 类被 `final` 修饰 ＋ 不提供任何修改内部数组的方法。

### 17.2 String 不可变性原理（面试高频，必讲透）

**1）不可变的三个支撑点**

```java
// 简化示意，非源码原文
public final class String {                 // ① 类 final，不能被继承改写行为
    private final byte[] value;             // ② 数组引用 final，创建后不能指向新数组
    private int hash;                       // hash 只算一次，缓存起来

    public String substring(int b, int e) { // ③ 任何"修改"都返回新对象
        return new String(value, b, e - b, coder);
    }
    // 没有任何 setValue / setCharAt
}
```

`private final byte[]` 只保证**引用**不变，数组内容理论上能改——所以还有第四层保护：数组是 private 的，外部拿不到；构造器里做的是拷贝（`Arrays.copyOf`）而不是直接持有外部数组。

**2）为什么设计成不可变（面试要能说 5 条）**

| 理由 | 说明 |
| --- | --- |
| **字符串常量池可行** | 多个引用共享同一个字面量对象，若可变则一处修改全部遭殃 |
| **hashCode 可缓存** | 不可变 → hash 永不变 → 算一次存 `hash` 字段，HashMap 的 key 才靠谱 |
| **线程安全** | 不可变对象天然安全，无需加锁 |
| **安全性** | 类名、路径、SQL、URL 作为参数传给方法时不会被中途篡改（防注入） |
| **性能** | 可自由共享、可缓存、JVM 可做优化 |

**3）不可变的代价**：每次拼接都新建对象。循环里 `s += i` 会产生大量垃圾 → 用 `StringBuilder`（单线程，非线程安全，快）或 `StringBuffer`（方法加 synchronized，线程安全，慢）。

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) sb.append(i);
String result = sb.toString();
```

### 17.3 字符串常量池

```java
String a = "hello";                 // ① 直接进常量池
String b = "hello";                 // ② 复用池中同一个对象
String c = new String("hello");     // ③ 堆上新对象，内容另说
String d = c.intern();              // ④ 返回池中对象

System.out.println(a == b);         // true
System.out.println(a == c);         // false
System.out.println(a == d);         // true
```

```
        字符串常量池（JDK7 起在堆中，属于运行时常量池的一部分）
        ┌───────────────────────────┐
"hello" │  String@0x1 ("hello")     │◄── a, b, d
        └───────────────────────────┘
  堆    ┌───────────────────────────┐
        │  String@0x2 ("hello")     │◄── c   （new 出来的另一个对象）
        └───────────────────────────┘
```

**为什么 JDK7 把常量池从方法区挪到堆**：永久代/方法区空间有限且回收条件苛刻，字符串最容易 OOM；挪到堆里可以像普通对象一样被 GC 回收。

**编译期优化**：`"a" + "b" + "c"` 在编译期就折叠成 `"abc"`，直接进常量池；但含变量的拼接（`"a" + x`）在运行期用 `StringBuilder` 完成。

```java
String x = "a";
String y = x + "b";          // 运行期拼接 → 堆上新对象
System.out.println(y == "ab");   // false
final String z = "a";
System.out.println(z + "b" == "ab");   // true（final 常量参与编译期折叠）
```

### 17.4 == 与 equals（高频面试点）

| 比较 | `==` | `equals()` |
| --- | --- | --- |
| 本质 | 比较**值**（基本类型）或**地址**（引用类型） | 一个方法，默认实现同 `==`，可被重写 |
| 基本类型 | 比值 | 不能用（没有方法） |
| 引用类型 | 比是否同一对象 | String/包装类重写为**比内容** |
| 可重写 | 否 | 是（重写必须同时重写 hashCode） |

```java
String s1 = new String("abc");
String s2 = new String("abc");
System.out.println(s1 == s2);        // false  两个对象
System.out.println(s1.equals(s2));   // true   内容相同

Integer i1 = 127, i2 = 127;
System.out.println(i1 == i2);        // true   128 缓存内，同一对象
Integer i3 = 128, i4 = 128;
System.out.println(i3 == i4);        // false  超出缓存
System.out.println(i3.equals(i4));   // true
```

`Object.equals` 源码就是 `return (this == obj);`，所以**没重写 equals 的类，equals 等于 ==**。

**重写 equals 的五个要求**：自反、对称、传递、一致、与 null 比较返回 false。同时必须重写 `hashCode`，否则 `HashMap/HashSet` 会失效（相等的对象散列到不同桶）。

```java
@Override public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    User u = (User) o;
    return age == u.age && Objects.equals(name, u.name);
}
@Override public int hashCode() { return Objects.hash(name, age); }
```

### 17.5 Integer 128 缓存机制（高频面试点）

**现象**：`Integer a = 127, b = 127; a == b` → true；`Integer c = 128, d = 128; c == d` → false。

**原因**：`Integer` 内部有静态内部类 `IntegerCache`，默认缓存 **-128 ~ 127** 共 256 个对象；自动装箱 `Integer.valueOf(int)` 命中范围就直接返回缓存对象，超出就 `new Integer(i)`。

```java
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)   // 默认 -128~127
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}
```

| 写法 | 结果 |
| --- | --- |
| `Integer a = 100;`（自动装箱） | 走 `valueOf` → 命中缓存 |
| `new Integer(100)` | **强制新对象**，永远 false（已标记废弃） |
| `Integer.parseInt("100")` | 返回 `int`，比较用 `==` 就是比值 |

**为什么缓存这个范围**：统计显示大量装箱值集中在 -128~127（字节范围、索引、状态码），缓存后省掉海量小对象。上限可用 `-XX:AutoBoxCacheMax=` 调整。

**正确比较方式**：① 都用 `equals` ② 先转 `int` 再 `==`（`a.intValue() == b.intValue()`）。

**同类问题**：`Long` 同样有 -128~127 缓存；`Double/Float` **没有**缓存（因为范围内小数无穷多）。

### 17.6 Object 常用方法 / 深浅拷贝（高频面试点）

| 方法 | 作用 | 注意 |
| --- | --- | --- |
| `toString()` | 默认输出 `类名@十六进制hash` | 打印对象建议重写 |
| `equals(Object)` | 默认 `==` | 重写要连 hashCode 一起 |
| `hashCode()` | 返回散列值 | 相等对象 hash 必须相等，反之不成立 |
| `getClass()` | 运行时类 | final，不能重写 |
| `clone()` | 复制对象 | protected，需实现 `Cloneable`，否则抛 `CloneNotSupportedException` |
| `finalize()` | GC 前调用 | 已废弃，别用 |

**浅拷贝**：只复制对象本身和其中的**基本类型字段**，引用类型字段复制的是**地址**（两个对象共用同一个内部对象）。

```java
class Person implements Cloneable {
    String name;
    int[] scores = {90, 80};

    @Override public Person clone() {
        try { return (Person) super.clone(); }        // 浅拷贝：scores 共用
        catch (CloneNotSupportedException e) { throw new AssertionError(); }
    }
}
Person p1 = new Person();
Person p2 = p1.clone();
p2.scores[0] = 100;
System.out.println(p1.scores[0]);   // 100 —— 因为共用同一个数组
```

**深拷贝**：内部引用对象也复制一份，两个对象完全独立。三种实现：

```java
// ① 手动 clone 每一层
@Override public Person clone() {
    Person p = super.clone();
    p.scores = this.scores.clone();       // 数组/集合单独复制
    return p;
}

// ② 序列化再反序列化（最省事，要求所有字段可序列化）
ByteArrayOutputStream bos = new ByteArrayOutputStream();
new ObjectOutputStream(bos).writeObject(this);
Object o = new ObjectInputStream(new ByteArrayInputStream(bos.toByteArray())).readObject();

// ③ JSON 序列化往返（字段需有 getter/setter）
Person copy = JSON.parseObject(JSON.toJSONString(this), Person.class);
```

| 维度 | 浅拷贝 | 深拷贝 |
| --- | --- | --- |
| 引用字段 | 共用同一对象 | 各自独立 |
| 性能 | 快 | 慢（要递归/序列化） |
| 风险 | 改副本影响原件 | 无 |
| 适用 | 对象内全是基本类型/不可变对象（String） | 含可变引用（数组、集合、其他实体） |

### 17.7 String 常用 API

| 方法 | 作用 | 示例 → 结果 |
| --- | --- | --- |
| `length()` | 长度 | `"abc".length()` → 3 |
| `charAt(i)` | 取字符 | `"abc".charAt(1)` → 'b' |
| `indexOf(s)` | 首次下标，无则 -1 | `"abc".indexOf("c")` → 2 |
| `substring(b,e)` | 截取 `[b,e)` | `"abcdef".substring(1,3)` → "bc" |
| `equals(o)` / `equalsIgnoreCase` | 比内容 | — |
| `contains(s)` | 是否包含 | `"abc".contains("b")` → true |
| `startsWith` / `endsWith` | 前后缀 | — |
| `replace(a,b)` | 替换全部 | `"aab".replace("a","x")` → "xxb" |
| `split(regex)` | 按正则切分 | `"a,b".split(",")` → ["a","b"] |
| `trim()` / `strip()` | 去首尾空白 | strip 支持 Unicode 空白 |
| `toUpperCase` / `toLowerCase` | 大小写 | — |
| `isEmpty()` / `isBlank()` | 空串 / 全是空白 | `"  ".isBlank()` → true |
| `toCharArray()` | 转字符数组 | — |
| `String.valueOf(x)` | 任意类型转字符串 | 比 `x + ""` 清晰 |
| `String.join(",", list)` | 拼接 | — |
| `formatted(args)` (JDK15) | 格式化 | `"%s=%d".formatted("a",1)` |

### 17.8 ArrayList 基础

```java
List<String> list = new ArrayList<>();      // 默认容量 10（第一次 add 时才分配）
list.add("a");                              // 尾部追加，均摊 O(1)
list.add(0, "b");                           // 指定位置插入，O(n) 需要挪动元素
list.get(0);                                // 随机访问 O(1)
list.remove("a");                           // 按值删，返回 boolean
list.remove(0);                             // 按索引删，返回被删元素
list.set(0, "c");                           // 替换
list.size(); list.contains("c"); list.isEmpty();
Collections.sort(list);                     // 排序
```

**坑：`remove(int)` vs `remove(Object)`**——`List<Integer>` 里 `list.remove(1)` 删的是**索引 1**，要删值 1 得写 `list.remove(Integer.valueOf(1))`。

---
## 十八、异常

### 18.1 分类

```
                        Throwable（可抛出）
        ┌───────────────────────┴───────────────────────┐
   Error（错误）                                  Exception（异常）
   程序无法处理，别 catch                     ┌────────────┴────────────┐
   OutOfMemoryError                          │                         │
   StackOverflowError              RuntimeException              受检异常 Checked
                                   （非受检/运行期）                （编译期必须处理）
                                   NullPointerException            IOException
                                   ArrayIndexOutOfBoundsException  SQLException
                                   ClassCastException              ClassNotFoundException
                                   ArithmeticException             InterruptedException
                                   NumberFormatException           FileNotFoundException
```

| 类别 | 是否必须处理 | 典型 | 原因 |
| --- | --- | --- | --- |
| Error | 不处理 | OOM、StackOverflow | JVM 层面资源耗尽，代码救不了 |
| RuntimeException | 不强制 | NPE、数组越界、类型转换 | 多半是**代码 bug**，应该改代码而不是 catch |
| 受检异常 | **必须** try 或 throws | IOException、SQLException | 外部环境不可控，强迫调用方做预案 |

**为什么分受检/非受检**：受检异常代表"可预期但不该由程序逻辑负责"的外部故障（文件不存在、网络断了），编译器强制你在签名里声明，让调用方知道有这个风险；运行期异常代表 bug，强制 catch 只会把 bug 藏起来。

### 18.2 处理

```java
try {
    int r = 10 / 0;
} catch (ArithmeticException | NullPointerException e) {     // 多异常捕获（JDK7+），此时 e 是 final
    System.out.println("出错了: " + e.getMessage());
    e.printStackTrace();
} catch (Exception e) {                                     // 范围大的放后面
    throw new RuntimeException("包装后抛出", e);              // 保留原始堆栈
} finally {
    System.out.println("一定执行：关资源");
}
```

| 关键字 | 作用 |
| --- | --- |
| `try` | 放可能出错的代码 |
| `catch` | 捕获并处理，**从上到下匹配，先子类后父类** |
| `finally` | 一定执行，用于释放资源（JDK7+ 推荐 try-with-resources 替代） |
| `throw` | **手动抛出一个异常对象**（方法体内） |
| `throws` | **声明**本方法可能抛哪些异常（方法签名上），交给调用方处理 |

```java
// try-with-resources：自动关闭，逆序关闭，异常不吞
try (BufferedReader br = new BufferedReader(new FileReader("a.txt"));
     PrintWriter pw = new PrintWriter("b.txt")) {
    pw.println(br.readLine());
} catch (IOException e) {
    log.error("复制失败", e);
}
```

**finally 的坑**：`return`/`throw` 写在 finally 里会**吞掉** try 中的异常和返回值；`System.exit(0)` 会让 finally 不执行。

### 18.3 作用

1. **隔离故障**：一处出错不炸整个程序，能给出可读的错误信息。
2. **传递信息**：异常对象带类型、消息、堆栈，比返回错误码信息量大。
3. **强制契约**：受检异常让"可能失败"成为方法签名的一部分。

### 18.4 自定义异常

```java
// 业务异常（运行期，不强制调用方 catch）
public class BusinessException extends RuntimeException {
    private final int code;
    public BusinessException(int code, String msg) {
        super(msg);
        this.code = code;
    }
    public int getCode() { return code; }
}
```

规范：① 继承 `RuntimeException`（业务异常）或 `Exception`（受检）② 至少提供 `(String)` 和 `(String, Throwable)` 两个构造器 ③ 类名以 `Exception` 结尾。

### 18.5 处理方案（工程实践）

| 场景 | 做法 |
| --- | --- |
| 能处理就处理 | 重试、降级、给默认值 |
| 不能处理就抛 | 包装成业务异常向上抛（**保留 cause**） |
| 不要吞异常 | `catch (Exception e) {}` 是最大的坑 |
| 别用异常做流程控制 | 异常创建要填堆栈，性能差；用 if 判断 |
| 全局兜底 | Spring 的 `@RestControllerAdvice` + `@ExceptionHandler` 统一转 JSON |
| 日志 | `log.error("下单失败, orderId={}", id, e)`，把 e 放最后一个参数才会打堆栈 |

---

## 十九、泛型

### 19.1 认识

**是什么**：参数化类型——把"类型"当成参数传入，编译期做类型检查，**避免强制转换和类型不安全**。

```java
List list = new ArrayList();
list.add("a");
list.add(1);
// String s = (String) list.get(1);   // 运行期 ClassCastException

List<String> safe = new ArrayList<>();
safe.add("a");
// safe.add(1);                       // 编译期就报错
String s = safe.get(0);               // 不用强转
```

**为什么要有泛型**：
1. **类型安全**：错误提前到编译期。
2. **免强转**：`get` 直接返回目标类型。
3. **代码复用**：一套 `Box<T>` 适用所有类型，不用为每种类型写一遍。

### 19.2 泛型类

```java
public class Box<T> {                     // T 是类型参数（type parameter）
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; }
}
Box<String> b = new Box<>();
b.set("hi");
String s = b.get();
```

**命名约定**：`T` 类型、`E` 元素、`K`/`V` 键值、`N` 数字、`?` 未知。

### 19.3 泛型接口

```java
public interface Mapper<T, R> {
    R map(T t);
}

// ① 实现时确定类型
public class UserMapper implements Mapper<User, UserVO> {
    public UserVO map(User u) { return new UserVO(u.getId(), u.getName()); }
}

// ② 实现类继续带泛型
public class ListMapper<T, R> implements Mapper<T, R> {
    public R map(T t) { return null; }
}
```

### 19.4 泛型方法与通配符/上下限

```java
// 泛型方法：<T> 写在返回值前
public static <T> T[] swap(T[] arr, int i, int j) {
    T tmp = arr[i]; arr[i] = arr[j]; arr[j] = tmp;
    return arr;
}

// 多个类型参数 + 边界
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

**通配符 `?` 与上下限（PECS 原则）**：

| 写法 | 名字 | 能读 | 能写 |
| --- | --- | --- | --- |
| `List<?>` | 无界 | 只能读成 `Object` | ❌ 只能 add null |
| `List<? extends Number>` | 上限（生产者） | ✅ 读成 Number | ❌ 不能 add（编译器不知道具体子类型） |
| `List<? super Integer>` | 下限（消费者） | 只能读成 Object | ✅ 可以 add Integer |

```java
// Producer Extends：只读取数据用 extends
double sum(List<? extends Number> list) {
    double s = 0;
    for (Number n : list) s += n.doubleValue();
    return s;
}
// Consumer Super：只写入数据用 super
void fill(List<? super Integer> list) {
    for (int i = 0; i < 10; i++) list.add(i);
}
```

**PECS 记忆**：Producer Extends, Consumer Super ——"只出不进用 extends，只进不出用 super"。

**注意**：`List<Object>` 和 `List<String>` **没有继承关系**，`List<String>` 不能传给 `List<Object>` 参数——这正是需要通配符的原因。

### 19.5 类型擦除与支持的类型

**擦除（type erasure）**：泛型**只在编译期存在**，编译后类型参数被擦成**上界**（无界擦成 `Object`），必要时插入强制转换。

```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());   // true，运行时都是 ArrayList

// 编译后大致等价于：
List a = new ArrayList();   // 元素都是 Object
String s = (String) a.get(0);   // 编译器自动插入强转
```

**为什么擦除**：为了**向后兼容**——泛型是 JDK5 引入的，擦除让泛型代码能和 JDK5 之前的旧字节码/旧类库共存。

**擦除带来的 5 个限制（面试高频）**：

| 限制 | 说明 |
| --- | --- |
| 不能 `new T()` | 运行时不知道 T 是什么 → 只能传 `Class<T>` 用反射创建 |
| 不能 `new T[]` | 同上；用 `(T[]) new Object[n]` 或 `Array.newInstance` |
| 不能对泛型类型用 `instanceof` | `x instanceof List<String>` 编译错误，只能 `instanceof List` |
| 不能定义 `static T` 字段/方法 | 静态成员属于类，类型参数属于实例 |
| 不能重载仅参数类型不同的方法 | `f(List<String>)` 和 `f(List<Integer>)` 擦除后签名相同 → 冲突 |
| 不能 catch `catch (T e)` | 运行时异常类型不确定 |

**支持的类型**：泛型参数只能是**引用类型**，不能是基本类型（`List<int>` ❌，必须 `List<Integer>`）。

---
## 二十、集合框架（薄弱点，HashMap 讲透）

### 20.1 整体结构

```
                    Iterable
                       │
                   Collection（单列）
        ┌──────────────┼───────────────┐
      List            Set             Queue
   （有序可重复）   （不可重复）      （队列）
   ArrayList       HashSet          ArrayDeque
   LinkedList      TreeSet          PriorityQueue
   Vector          LinkedHashSet    LinkedList
   CopyOnWriteArrayList

                     Map（双列，键唯一，不属于 Collection）
        ┌──────────────┼───────────────┬────────────────┐
     HashMap        TreeMap        LinkedHashMap    Hashtable
     ConcurrentHashMap               （保留插入序）    Properties
```

| 接口 | 特点 | 常用实现 |
| --- | --- | --- |
| List | 有序、可重复、有索引 | ArrayList、LinkedList |
| Set | 无序、不可重复（靠 equals/hashCode 判重） | HashSet、TreeSet、LinkedHashSet |
| Queue | 先进先出 / 优先级 | ArrayDeque、PriorityQueue |
| Map | 键唯一、键值对 | HashMap、TreeMap、ConcurrentHashMap |

**为什么不用数组**：数组长度固定、增删要自己挪元素、不能自动扩容。集合在数组之上封装了扩容、查找、排序、判重。

### 20.2 List 实现类

**ArrayList**：底层 `Object[] elementData`，查快改慢。

| 操作 | 复杂度 | 原因 |
| --- | --- | --- |
| `get(i)` | O(1) | 数组下标直接定位 |
| `add(e)` 尾部 | 均摊 O(1) | 满了才扩容 |
| `add(i,e)` / `remove(i)` | O(n) | 后续元素整体 `System.arraycopy` 挪位 |

```java
// 扩容核心（JDK8+，简化）
private void grow(int minCapacity) {
    int old = elementData.length;
    int newCap = old + (old >> 1);          // 1.5 倍
    elementData = Arrays.copyOf(elementData, newCap);
}
```

- 默认容量 10，但**第一次 add 才分配**（无参构造给的是空数组 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA`）。
- 扩容 1.5 倍且是**拷贝**，所以**能预估大小就 `new ArrayList<>(1000)`**。

**LinkedList**：底层**双向链表** `Node{item, prev, next}`，改快查慢。

| 操作 | 复杂度 | 原因 |
| --- | --- | --- |
| `get(i)` | O(n) | 从头或尾遍历（`i < size/2` 从头，否则从尾） |
| `add(e)` / `addFirst` / `addLast` | O(1) | 只改指针 |
| `remove(i)` | O(n) 定位 + O(1) 删除 | — |

另外实现了 `Deque`，可以当栈/队列用：`push/pop/offer/poll`。

### 20.3 ArrayList vs LinkedList（高频面试点）

| 维度 | ArrayList | LinkedList |
| --- | --- | --- |
| 底层结构 | 动态数组 | 双向链表 |
| 随机访问 | O(1) ✅ | O(n) ❌ |
| 头部/中间插入删除 | O(n)（挪元素） | O(n)（要先定位）+ O(1) 改指针 |
| 内存 | 连续、省（只有数组 + 冗余容量） | 每个节点多两个指针，**更费内存** |
| 缓存友好 | ✅ 连续内存，CPU 缓存命中高 | ❌ 节点分散 |
| 线程安全 | 都**不安全** | 都**不安全** |
| 适用 | **读多写少**（99% 场景的默认选择） | 频繁头尾增删、当队列/栈用 |

**面试怎么答**：别背"LinkedList 增删快"——**中间插入要先 O(n) 找到位置**，只有"已经持有节点位置"或"头尾操作"才是 O(1)。实际工程里 95% 用 ArrayList，LinkedList 主要在 `Deque` 场景胜出。

**Vector**：方法全 `synchronized`（老 API），已不推荐，要线程安全用 `CopyOnWriteArrayList`。

### 20.4 Set 实现类

**HashSet**：内部就是 `HashMap`，元素当 key，value 是固定占位对象 `PRESENT`。

```java
public HashSet() { map = new HashMap<>(); }
public boolean add(E e) { return map.put(e, PRESENT) == null; }
```

→ **判重靠 `hashCode()` + `equals()`**：先算 hash 定位桶，桶内再用 equals 比。

**LinkedHashSet**：继承 HashSet，内部用 `LinkedHashMap`，多维护一条双向链表**记录插入顺序**，遍历有序但性能略低。

**TreeSet**：底层 `TreeMap`（红黑树），**元素有序**（自然序或 `Comparator`），增删查 O(log n)，元素必须可比较，否则 `ClassCastException`。

| Set | 顺序 | 复杂度 | 判重依据 |
| --- | --- | --- | --- |
| HashSet | 无序 | O(1) | hashCode + equals |
| LinkedHashSet | 插入顺序 | O(1) | 同上 |
| TreeSet | 排序 | O(log n) | compareTo / compare 返回 0 |

**坑**：往 HashSet/HashMap 里放**可变对象**，放进去后改了参与 hash 的字段 → 再也 remove 不掉（找不回原来的桶）。

### 20.5 Map 键值对

```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);                       // 键存在则覆盖，返回旧值
map.get("a");                          // 无则 null
map.getOrDefault("b", 0);              // 无则返回默认值
map.containsKey("a"); map.containsValue(1);
map.remove("a");                       // 返回被删的值
map.size(); map.isEmpty();
map.keySet(); map.values(); map.entrySet();

for (Map.Entry<String, Integer> e : map.entrySet()) {        // 最高效的遍历
    System.out.println(e.getKey() + "=" + e.getValue());
}
map.forEach((k, v) -> System.out.println(k + "=" + v));
map.computeIfAbsent("c", k -> 0);      // 不存在才算并放入，做分组统计神器
map.merge("a", 1, Integer::sum);       // 计数神器
```

**TreeMap**：红黑树，按 key 排序，支持 `firstKey/lastKey/subMap/headMap` 范围查询。**LinkedHashMap**：保留插入序或访问序（`accessOrder=true` 就是 LRU 缓存的经典实现，重写 `removeEldestEntry` 即可）。

### 20.6 HashMap 底层原理（必须讲透）

#### 20.5.1 结构：数组 + 链表 + 红黑树

```
                 table（Node[] 数组，长度 16，永远是 2 的幂）
   index:  0     1     2     3     4     5   ...   15
          ┌───┐┌───┐┌───┐┌───┐┌───┐┌───┐       ┌───┐
          │   ││ ● ││ ● ││   ││ ● ││   │  ...  │ ● │
          └───┘└─┬─┘└─┬─┘└───┘└─┬─┘       └─┬─┘
                  │    │          │           │
               ┌──▼┐ ┌─▼─┐     ┌──▼─┐      ┌──▼─┐
               │N1 │ │N4 │     │N7  │      │N10 │
               └─┬─┘ └───┘     └──┬─┘      └───┘
                 │                │
               ┌─▼─┐          ┌───▼──────┐
               │N2 │          │ 红黑树    │  ← 链表长度 ≥ 8 且数组长度 ≥ 64 时树化
               └─┬─┘          │ (TreeNode)│
                 │            └──────────┘
               ┌─▼─┐
               │N3 │  ← 链表长度 > 8 但数组 < 64 → 先扩容，不树化
               └───┘
```

每个节点：

```java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;      // 缓存 key 的 hash（扰动后）
    final K key;
    V value;
    Node<K,V> next;      // 链表指针
}
```

**为什么是"数组 + 链表 + 红黑树"**：
- 数组：O(1) 定位桶；
- 链表：解决哈希冲突（不同 key 落到同一桶）；
- 红黑树：极端冲突时把 O(n) 查询降到 **O(log n)**，防止哈希洪水攻击（构造一堆同 hash 的 key 打挂服务）。

#### 20.5.2 扰动函数与 hash 计算

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
// 定位桶
int index = (n - 1) & hash;      // n 是数组长度，等价于 hash % n（要求 n 是 2 的幂）
```

```
hashCode:      1010 1101 0011 1001 | 0110 1010 1100 0101
>>> 16:        0000 0000 0000 0000 | 1010 1101 0011 1001
XOR:           1010 1101 0011 1001 | 1100 0111 1111 1100
                                      ↑ 高 16 位掺进低 16 位
index = (n-1) & hash  只取低 4 位（n=16 时）→ 高位的差异也能影响结果
```

**为什么要扰动**：`(n-1) & hash` 只用到 hash 的**低位**。若直接用 `hashCode()`，高位不同的 key 会挤在同一桶（比如一批 key 只差高位）。`h ^ (h >>> 16)` 把高 16 位异或到低 16 位，让高低位都参与运算，**降低冲突率**。用异或而非与/或是为了保留两者的信息（50% 概率取反）。

**为什么容量必须是 2 的幂**：① `(n-1) & hash` 才能等价于取模且**位运算更快**；② `n-1` 的低位全是 1，散列更均匀。所以 `HashMap` 用 `tableSizeFor()` 把传入容量**向上取整到 2 的幂**。

#### 20.5.3 put 流程

```
put(key, value)
  │
  ├─ table 为空？ ──是──► resize() 初始化（默认 16）
  │
  ├─ 计算 index = (n-1) & hash(key)
  │
  ├─ 该桶为空？ ──是──► 直接 new Node 放进去，结束
  │
  └─ 桶不空 ──► 比较桶首节点
        ├─ hash 相等 && (key 同引用 || equals 为 true) → 覆盖 value，返回旧值
        ├─ 首节点是 TreeNode → 走红黑树插入
        └─ 是链表 → 尾插遍历
              ├─ 找到相同 key → 覆盖 value
              └─ 没找到 → 尾插新节点
                    ├─ 链表长度 ≥ 8 且 table.length ≥ 64 → treeifyBin 树化
                    └─ 链表长度 ≥ 8 但 table.length < 64 → resize() 扩容（优先扩容而非树化）
  │
  └─ ++size > threshold(容量×0.75) → resize() 扩容
```

**为什么先扩容再树化**：数组太小时冲突多是因为"桶太少"，扩容就能把节点散开，树化反而浪费空间（树节点内存约是普通节点的 2 倍）。

#### 20.5.4 负载因子 0.75 与扩容 resize

```java
static final float DEFAULT_LOAD_FACTOR = 0.75f;
threshold = capacity * loadFactor;     // 16 * 0.75 = 12，第 13 个元素时扩容
```

| 负载因子 | 冲突 | 空间 | 结论 |
| --- | --- | --- | --- |
| 0.5 | 少 | 浪费一半 | 查快但费内存 |
| **0.75** | 适中 | 适中 | **空间与时间的折中**（源码注释给了泊松分布依据：0.75 时桶内节点数服从 λ≈0.5 的泊松分布，冲突概率足够低） |
| 1.0 | 多 | 最省 | 冲突严重，链表变长 |

**扩容过程（JDK8 的高明之处）**：

- 容量翻倍 `newCap = oldCap << 1`，阈值也翻倍；
- **不需要重新算 hash**：因为容量是 2 的幂，元素新位置只取决于 `hash & oldCap`：

```
oldCap = 16 → n-1 = 0000 1111
newCap = 32 → n-1 = 0001 1111
某个 hash:      0000 10101（低位示例）
  old index = hash & 0000 1111 = 0101
  new index = hash & 0001 1111 = 10101
→ 结果要么是原位置，要么是「原位置 + oldCap」
判断依据：hash & oldCap == 0 ? 原位置 : 原位置 + oldCap
```

于是扩容时把每个桶拆成**低位链 lo** 和**高位链 hi** 两条，分别挂到 `j` 和 `j+oldCap`，**避免了 JDK7 每个节点重新计算 hash 和 index 的开销**。

#### 20.5.5 树化阈值 8 / 退化 6

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `TREEIFY_THRESHOLD` | 8 | 链表长度达 8 尝试树化（还要 table ≥ 64） |
| `UNTREEIFY_THRESHOLD` | 6 | 树节点减少到 6 退化为链表（留 2 的缓冲，避免 7/8 反复横跳） |
| `MIN_TREEIFY_CAPACITY` | 64 | 数组小于 64 时优先扩容而不是树化 |

**为什么是 8**：源码注释说明，在理想散列下桶内节点数服从泊松分布，长度到 8 的概率约 `0.00000006`。也就是说正常情况下几乎不会树化，8 是"极少数极端情况"的兜底门槛；选 8 而不是更小，是因为树节点占内存大、维护成本高。

#### 20.5.6 JDK7 vs JDK8 差异 + 死循环历史问题

| 维度 | JDK7 | JDK8 |
| --- | --- | --- |
| 结构 | 数组 + 链表 | 数组 + 链表 + **红黑树** |
| 插入方式 | **头插法** | **尾插法** |
| hash 计算 | 多次移位异或（更复杂） | `h ^ (h>>>16)` 一次扰动 |
| 扩容时下标 | 每个节点重新 `indexFor` | 拆高低位链，`hash & oldCap` 判断 |
| 并发扩容 | **可能形成环形链表 → get 死循环，CPU 100%** | 头插改尾插 + 拆分逻辑，**不会再成环**（但仍不安全，会丢数据） |

**JDK7 死循环原理（面试加分题）**：

```
线程 A、B 同时触发扩容（transfer），都持有旧 table。
A 执行到一半被挂起，B 完成扩容后链表顺序被反转（头插法）。
A 恢复后按自己记住的旧顺序继续插 → 两个节点互相指向对方 → 形成环。
之后 get 一个不存在的 key，落到这个桶 → while(e != null) 永远出不来 → CPU 飙满。
```

**结论**：HashMap **线程不安全**，多线程必须用 `ConcurrentHashMap`；JDK8 只是修掉了"成环死循环"，并发 put 仍会**丢数据 / size 不准**。

#### 20.5.7 为什么 key 建议用不可变对象

key 的 hash 在 put 时确定，若之后 key 的字段被改 → hash 变了 → `get` 算出的桶对不上，永远找不到。String/Integer 这类不可变类型是最佳 key。

### 20.7 ConcurrentHashMap 简述

| 维度 | JDK7 | JDK8+ |
| --- | --- | --- |
| 并发粒度 | **Segment 分段锁**（默认 16 段，继承 ReentrantLock） | **CAS + synchronized 锁单个桶头节点** |
| 结构 | Segment[] + HashEntry[] | Node[] + 链表 + 红黑树（同 HashMap） |
| 并发度 | 段数（16） | 数组长度（更大） |
| 读操作 | 不加锁（volatile） | 不加锁（volatile） |
| size | 先无锁试算，不行再加锁 | `baseCount` + `CounterCell[]` 分段计数（LongAdder 思路） |

```java
ConcurrentHashMap<String, Integer> cm = new ConcurrentHashMap<>();
cm.put("a", 1);
cm.computeIfAbsent("b", k -> 0);
// 复合操作要用原子方法，别 get 后再 put
cm.merge("a", 1, Integer::sum);
```

**为什么 JDK8 抛弃分段锁**：分段锁粒度还是太粗（一段里多个桶互斥），且 Segment 结构冗余；改成"锁桶头节点 + CAS 无锁写空桶"后，粒度细化到单个桶，并发度大幅提高，内存也更省。

**要点**：不允许 null 键/值（并发场景下 `get` 返回 null 无法区分"不存在"还是"值为 null"）；`size()` 是**估算值**（弱一致）。

---
## 二十一、Stream 流

### 21.1 认识

**是什么**：JDK8 引入的**声明式**数据处理管道——把"要什么"写成链式调用，而"怎么遍历、怎么过滤"交给 Stream。**不存储数据、不改变原集合**（每次操作返回新流）。

```java
// 命令式
List<String> res = new ArrayList<>();
for (String s : list) if (s.startsWith("a")) res.add(s.toUpperCase());
// Stream
List<String> res2 = list.stream().filter(s -> s.startsWith("a"))
                               .map(String::toUpperCase)
                               .collect(Collectors.toList());
```

**为什么用**：① 代码短且意图清晰 ② 天然可并行（`parallelStream`）③ 配合 Lambda 无样板代码。

### 21.2 获取流的 4 种方式

```java
List<String> list = List.of("a", "b");
Stream<String> s1 = list.stream();                       // 集合
Stream<String> s2 = Arrays.stream(new int[]{1, 2});      // 数组
Stream<Integer> s3 = Stream.of(1, 2, 3);                 // 一组值
Stream<String> s4 = Files.lines(Paths.get("a.txt"));      // IO
Stream.iterate(1, n -> n * 2).limit(5);                   // 无限流
Stream.generate(Math::random).limit(5);
```

### 21.3 常用中间方法（返回 Stream，**惰性**，不调用终结方法不执行）

| 方法 | 作用 | 示例 |
| --- | --- | --- |
| `filter(Predicate)` | 过滤 | `.filter(x -> x > 2)` |
| `map(Function)` | 转换 | `.map(String::length)` |
| `flatMap(Function)` | 扁平化（把流中流打平） | `.flatMap(l -> l.stream())` |
| `distinct()` | 去重（依赖 equals/hashCode） | `.distinct()` |
| `sorted()` / `sorted(cmp)` | 排序 | `.sorted(Comparator.comparing(Student::getAge).reversed())` |
| `limit(n)` / `skip(n)` | 截断 / 跳过 | `.limit(3)` |
| `peek(Consumer)` | 调试用，看一眼不改变元素 | `.peek(System.out::println)` |
| `mapToInt/mapToDouble` | 转基本类型流（有 `sum()/average()`） | `.mapToInt(Student::getAge).sum()` |
| `takeWhile` / `dropWhile` (JDK9) | 按条件取/丢前缀 | `.takeWhile(x -> x < 5)` |

```java
// 扁平化：List<List<String>> → List<String>
List<String> all = lists.stream().flatMap(List::stream).collect(Collectors.toList());
```

**惰性求值**：`filter/map` 只是"记下规则"，只有遇到终结方法才会遍历一次数据源 —— 所以 Stream **只能消费一次**，用完再操作抛 `IllegalStateException: stream has already been operated upon or closed`。

### 21.4 终结方法与收集

| 方法 | 作用 |
| --- | --- |
| `collect(Collector)` | 收集成 List/Set/Map/String |
| `forEach(Consumer)` | 遍历（不保证顺序，并行时无序） |
| `count()` / `max` / `min` | 统计 |
| `reduce(BinaryOperator)` | 归约成一个值 |
| `anyMatch` / `allMatch` / `noneMatch` | 短路判断 |
| `findFirst` / `findAny` | 取元素（返回 Optional） |
| `toArray()` | 转数组 |

```java
List<Student> students = ...;
// 过滤 + 映射 + 收集
List<String> names = students.stream()
        .filter(s -> s.getAge() > 18)
        .map(Student::getName)
        .collect(Collectors.toList());

// 分组：按年龄分组
Map<Integer, List<Student>> byAge = students.stream()
        .collect(Collectors.groupingBy(Student::getAge));

// 分区：按条件分两组（key 只有 true/false）
Map<Boolean, List<Student>> part = students.stream()
        .collect(Collectors.partitioningBy(s -> s.getAge() >= 18));

// 统计
long count = students.stream().count();
Optional<Student> oldest = students.stream().max(Comparator.comparing(Student::getAge));
int total = students.stream().mapToInt(Student::getAge).sum();
double avg = students.stream().mapToInt(Student::getAge).average().orElse(0);

// 转 Map（key 重复必须给合并函数，否则抛 IllegalStateException）
Map<Integer, String> m = students.stream()
        .collect(Collectors.toMap(Student::getId, Student::getName, (a, b) -> a));

// 拼接字符串
String joined = students.stream().map(Student::getName).collect(Collectors.joining(",", "[", "]"));
```

**常用 Collector 速记**：`toList/toSet/toMap`、`joining`、`counting/summingInt/averagingInt`、`groupingBy`（可嵌套下游收集器）、`partitioningBy`、`mapping`、`reducing`。

**坑**：① `Collectors.toMap` key 重复会抛异常，必须传 merge 函数；② `toMap` 的 value 不能为 null（`HashMap.merge` 会 NPE）；③ Stream 里改外部集合属于副作用，用 `collect` 而不是 `forEach( list::add )`；④ 并行流默认用 `ForkJoinPool.commonPool`，IO 密集任务别用。

---

## 二十二、File、IO 流

### 22.1 File

**是什么**：文件和目录的**路径抽象**，只能操作"元信息"（名字、大小、增删改查、遍历），**不能读写文件内容**。

```java
File f = new File("D:/test/a.txt");
f.exists(); f.isFile(); f.isDirectory();
f.getName(); f.getPath(); f.getAbsolutePath(); f.length();
f.getParent(); f.lastModified();
f.createNewFile();                       // 不存在才创建，返回是否新建
f.mkdir(); f.mkdirs();                   // 单级 / 多级目录
f.delete();                              // 删文件或空目录（不进回收站！）
f.list(); f.listFiles();                 // 子文件名 / File 数组
```

```java
// 递归删目录（delete 删不了非空目录）
static void deleteDir(File dir) {
    File[] files = dir.listFiles();
    if (files != null) for (File f : files) {
        if (f.isDirectory()) deleteDir(f); else f.delete();
    }
    dir.delete();
}
```

**JDK7+ 推荐 `Path` / `Files`**：`Files.readString(path)`、`Files.writeString`、`Files.copy`、`Files.deleteIfExists`、`Files.walk`。

### 22.2 方法递归

**递归三要素**：① 明确的结束条件（出口）② 每次递归规模缩小 ③ 用返回值把结果带回来。

```java
// 求阶乘
static long fact(int n) {
    if (n <= 1) return 1;          // 出口
    return n * fact(n - 1);        // 规模缩小
}
// 遍历目录下所有文件
static void walk(File dir, int depth) {
    for (File f : dir.listFiles()) {
        System.out.println("  ".repeat(depth) + f.getName());
        if (f.isDirectory()) walk(f, depth + 1);
    }
}
```

**坑**：递归太深 → `StackOverflowError`（每层占一个栈帧，默认栈约 512KB~1MB）；能写成循环就写循环。

### 22.3 字符集

| 字符集 | 特点 | 一个中文占 |
| --- | --- | --- |
| ASCII | 128 个字符，1 字节 | 不支持 |
| GBK | 国标，兼容 ASCII | 2 字节 |
| UTF-8 | 变长（1~4 字节），Unicode 的实现 | 3 字节 |
| UTF-16 | Java 内存中 char 的表示 | 2 或 4 字节 |

```java
byte[] bs = "中".getBytes(StandardCharsets.UTF_8);   // 3 字节
String s = new String(bs, StandardCharsets.UTF_8);
```

**乱码根因**：**编码和解码用的不是同一套字符集**。工程上永远显式指定 `StandardCharsets.UTF_8`，别依赖平台默认（Windows 默认 GBK，Linux 默认 UTF-8）。

### 22.4 IO 流分类

```
                    按方向            按单位
   字节流 ──► InputStream / OutputStream   （一切文件的底层，图片/视频/音频）
   字符流 ──► Reader / Writer              （纯文本，内部用字符集转换）
   缓冲流 ──► BufferedXxx                  （加缓冲，减少磁盘 IO 次数）
   转换流 ──► InputStreamReader / OutputStreamWriter（字节 ↔ 字符，可指定字符集）
   序列化 ──► ObjectInputStream / ObjectOutputStream
```

| 场景 | 用什么 |
| --- | --- |
| 复制任意文件 | `FileInputStream` + `FileOutputStream` |
| 读写文本 | `FileReader/FileWriter` 或 `BufferedReader/Writer` |
| 按行读文本 | `BufferedReader.readLine()` |
| 指定编码 | `InputStreamReader(is, UTF_8)` |
| 对象持久化 | 序列化流（对象需实现 `Serializable`） |
| 大文件高性能 | `BufferedInputStream` + `byte[]` 缓冲 / NIO `FileChannel` |

### 22.5 字节流

```java
// 文件复制（标准写法，try-with-resources 自动关流）
try (InputStream in = new FileInputStream("src.jpg");
     OutputStream out = new FileOutputStream("dst.jpg")) {
    byte[] buf = new byte[8192];
    int len;
    while ((len = in.read(buf)) != -1) {
        out.write(buf, 0, len);
    }
}
```

**为什么用 `byte[]` 缓冲**：一次读 1 字节 = 一次系统调用，10MB 文件就是 1000 万次调用。8KB 缓冲把调用次数降到 1/8192。

### 22.6 字符流

```java
try (Reader r = new FileReader("a.txt", StandardCharsets.UTF_8)) {
    char[] buf = new char[1024];
    int len;
    while ((len = r.read(buf)) != -1) System.out.print(new String(buf, 0, len));
}
```

**字节流 vs 字符流（面试常问）**

| 维度 | 字节流 | 字符流 |
| --- | --- | --- |
| 单位 | 字节（8 bit） | 字符（char/编码单元） |
| 适用 | 所有文件（图片、视频、压缩包） | **纯文本** |
| 编码 | 不处理 | 内部有字符集转换 |
| 基类 | InputStream / OutputStream | Reader / Writer |

**结论**：一切皆字节，字符流 = 字节流 + 编码表。**非文本文件绝不能用字符流**（会把二进制按编码解码，数据损坏）。

### 22.7 缓冲流

```java
try (BufferedReader br = new BufferedReader(new FileReader("a.txt"));
     BufferedWriter bw = new BufferedWriter(new FileWriter("b.txt"))) {
    String line;
    while ((line = br.readLine()) != null) {      // readLine 不返回换行符
        bw.write(line);
        bw.newLine();                             // 手动补换行，跨平台
    }
}
```

**原理**：内部维护 8KB（默认）缓冲区，读时一次填满缓冲区，后续从内存取；写时先写缓冲区，满了或 `flush()/close()` 才真正落盘。**忘 flush 可能丢数据**（close 会 flush，所以务必关流）。

### 22.8 转换流

```java
// 字节流 → 字符流，并指定编码（解决乱码的常用手段）
try (BufferedReader br = new BufferedReader(
        new InputStreamReader(new FileInputStream("gbk.txt"), "GBK"))) {
    System.out.println(br.readLine());
}
```

`InputStreamReader` 是**字节到字符的桥**：把 `InputStream` 的字节按指定字符集解码成 `char`。`OutputStreamWriter` 反之。

### 22.9 序列化

```java
public class User implements Serializable {
    private static final long serialVersionUID = 1L;   // 版本号，强烈建议显式声明
    private String name;
    private transient String password;                  // transient：不参与序列化
}

// 写
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("u.bin"))) {
    oos.writeObject(new User("tom", "123"));
}
// 读
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("u.bin"))) {
    User u = (User) ois.readObject();
}
```

| 要点 | 说明 |
| --- | --- |
| 必须实现 `Serializable` | 空接口，只是"标记"，否则 `NotSerializableException` |
| `serialVersionUID` | 不写会自动生成，字段一改就变 → 反序列化报 `InvalidClassException` |
| `transient` | 该字段不序列化，反序列化后取默认值 |
| `static` 字段 | 不属于对象，不序列化 |
| 父类未实现 Serializable | 父类字段不序列化，但父类必须有**无参构造器**供反序列化调用 |
| 安全 | 反序列化可被利用（gadget 链），别反序列化不可信数据；现代用 JSON |

---
## 二十三、多线程（薄弱点，线程池讲透）

### 23.1 线程是什么

**进程**：操作系统分配资源的最小单位（一个程序运行起来就是一个进程，有自己的内存空间）。
**线程**：CPU 调度的最小单位，进程内的执行流，**共享进程的堆和方法区**，各自有**独立的栈和程序计数器**。

```
        进程（JVM）
┌──────────────────────────────────────────────┐
│  堆（共享：所有对象）                           │
│  方法区（共享：类信息、静态变量、常量池）          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ 线程1     │ │ 线程2     │ │ 线程3     │       │
│  │ 栈(私有)  │ │ 栈(私有)  │ │ 栈(私有)  │       │
│  │ PC(私有)  │ │ PC(私有)  │ │ PC(私有)  │       │
│  └──────────┘ └──────────┘ └──────────┘       │
└──────────────────────────────────────────────┘
```

**为什么共享堆会导致线程安全问题**：多个线程同时读写同一个对象的字段，没有同步就可能互相覆盖（丢失更新）。

### 23.2 创建线程的 4 种方式

```java
// ① 继承 Thread
class MyThread extends Thread {
    @Override public void run() { System.out.println("Thread: " + getName()); }
}
new MyThread().start();

// ② 实现 Runnable（推荐，还能继承别的类）
new Thread(() -> System.out.println("Runnable")).start();

// ③ 实现 Callable + FutureTask（有返回值、能抛异常）
FutureTask<Integer> task = new FutureTask<>(() -> { Thread.sleep(100); return 42; });
new Thread(task).start();
System.out.println(task.get());          // 阻塞拿结果

// ④ 线程池（工程首选）
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> System.out.println("pool"));
pool.shutdown();
```

| 方式 | 返回值 | 抛异常 | 评价 |
| --- | --- | --- | --- |
| Thread | ❌ | ❌ | 类只能单继承，不推荐 |
| Runnable | ❌ | ❌ | 推荐（解耦任务与线程） |
| Callable | ✅ | ✅ | 需要结果/异常时用 |
| 线程池 | ✅ | ✅ | **生产环境唯一正确选择** |

**坑**：`run()` 是普通方法调用（在当前线程同步执行），**`start()`** 才真正启动新线程。`start()` 只能调一次。

### 23.3 常用方法

| 方法 | 作用 |
| --- | --- |
| `start()` | 启动线程，JVM 调用 run() |
| `run()` | 线程执行体 |
| `sleep(ms)` | 休眠，**不释放锁**，需处理 `InterruptedException` |
| `join()` | 等待该线程结束再继续（让异步变同步） |
| `interrupt()` | 中断（设置标志位；sleep/wait 会抛 InterruptedException） |
| `isAlive()` | 是否还活着 |
| `setPriority(1~10)` | 优先级（只是建议，不可靠） |
| `setDaemon(true)` | 守护线程，主线程结束就跟着结束（GC 线程就是） |
| `Thread.currentThread()` | 当前线程对象 |
| `yield()` | 让出 CPU 一次（不保证） |
| `Thread.State` | NEW / RUNNABLE / BLOCKED / WAITING / TIMED_WAITING / TERMINATED |

```java
Thread t = new Thread(() -> {
    try { Thread.sleep(1000); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});
t.start();
t.join();                 // 主线程等 t 结束
```

**注意**：不要用已废弃的 `stop()/suspend()/resume()`（会留下不一致状态/死锁），用标志位 + `interrupt()` 优雅停止。

### 23.4 线程安全

**定义**：多个线程访问同一资源时，程序仍能得到正确结果。三个必要条件（同时满足才出问题）：**多线程** + **共享数据** + **至少一个写操作**。

```java
// 典型问题：i++ 不是原子操作，实际是三步
// 读 i → 计算 i+1 → 写回 i ，中间可能被其他线程插入
class Counter { int count = 0; void inc() { count++; } }
```

**三大特性（JMM 层面）**：

| 特性 | 含义 | 破坏它会导致 |
| --- | --- | --- |
| 原子性 | 操作不可分割 | 丢失更新（i++） |
| 可见性 | 一个线程的修改其他线程能看见 | 读到旧值 |
| 有序性 | 指令不被随意重排 | 半初始化对象 |

**解决手段**：`synchronized`、`Lock`、`volatile`（只保可见性+有序性）、原子类 CAS、不可变对象、`ThreadLocal`（隔离而非共享）、并发容器。

### 23.5 线程同步

#### synchronized（三种用法）

```java
// ① 同步代码块（锁指定对象，粒度小，推荐）
synchronized (this) { count++; }

// ② 同步实例方法（锁 this）
public synchronized void inc() { count++; }

// ③ 同步静态方法（锁 类.class）
public static synchronized void incStatic() { }
```

**原理**：每个对象有一个 monitor（对象头里的 Mark Word 指向），进入时 `monitorenter` 抢锁，退出时 `monitorexit` 释放。锁升级路径：**无锁 → 偏向锁 → 轻量级锁（CAS 自旋）→ 重量级锁（OS 互斥量，挂起线程）**。

**为什么升级**：大多数锁其实没有竞争，偏向锁连 CAS 都省；有轻度竞争用自旋避免线程切换开销；竞争激烈才升级为内核态互斥量。

**3 个必背特性**：① 原子性 ② 可见性（解锁前把变量刷回主内存，加锁时清空工作内存）③ 可重入（同一线程可重复获取同一把锁）。

#### synchronized vs Lock（高频面试点）

| 维度 | synchronized | Lock（ReentrantLock） |
| --- | --- | --- |
| 层级 | JVM 关键字（字节码指令） | JDK 接口/类（AQS 实现） |
| 释放 | **自动**（代码块结束/异常） | **必须 finally 手动 unlock** |
| 可中断 | ❌ 等锁不可中断 | ✅ `lockInterruptibly()` |
| 超时 | ❌ | ✅ `tryLock(timeout)` |
| 公平锁 | ❌ 只有非公平 | ✅ 可设 `new ReentrantLock(true)` |
| 条件变量 | 一个 wait/notify | 多个 `Condition`（精准唤醒） |
| 读写分离 | ❌ | ✅ `ReentrantReadWriteLock` |
| 性能 | JDK6 后优化得很好，一般够用 | 高竞争/需要高级功能时更灵活 |

```java
Lock lock = new ReentrantLock();
lock.lock();
try {
    count++;
} finally {
    lock.unlock();          // 必须放 finally，否则异常会导致永久死锁
}
```

**结论**：优先 `synchronized`（简单、不会漏解锁）；需要超时、可中断、公平、多条件队列时用 `Lock`。

#### wait / notify（配合 synchronized）

```java
synchronized (lock) {
    while (条件不满足) lock.wait();     // 释放锁并等待，被唤醒后重新抢锁
    // 干活
    lock.notifyAll();                   // 唤醒所有等待者
}
```

**坑**：`wait/notify` 必须在持有该对象锁的同步块内调用，否则 `IllegalMonitorStateException`；判断条件必须用 **while 而不是 if**（防止虚假唤醒）。

#### volatile（高频面试点）

**两个语义**：① **可见性**（写立即刷主内存，读强制从主内存读）② **禁止指令重排**（内存屏障）。

**不保证原子性**：`volatile int i; i++` 仍然不安全。

```java
// 正确用法 1：状态标志位
private volatile boolean running = true;
public void stop() { running = false; }

// 正确用法 2：双重检查锁的单例（防止半初始化对象逸出）
private static volatile Singleton instance;
```

**为什么它能禁止重排**：写前插 StoreStore 屏障、写后插 StoreLoad 屏障，读后插 LoadLoad/LoadStore 屏障——本质是告诉 CPU 和编译器"这两条指令不许换序"。

**volatile vs synchronized**

| 维度 | volatile | synchronized |
| --- | --- | --- |
| 原子性 | ❌ | ✅ |
| 可见性 | ✅ | ✅ |
| 有序性 | ✅（禁止重排） | ✅ |
| 阻塞 | 不阻塞 | 可能阻塞 |
| 适用 | 一写多读的状态标志 | 复合操作 / 临界区 |

#### JMM（Java 内存模型）

```
    线程 A                        线程 B
┌──────────────┐            ┌──────────────┐
│ 工作内存      │            │ 工作内存      │
│ (CPU 缓存/寄存器)│          │ (CPU 缓存/寄存器)│
│ 副本 x=0      │            │ 副本 x=0      │
└──────┬───────┘            └──────┬───────┘
       │  read/load               │
       └──────────┬───────────────┘
                  ▼
        ┌──────────────────┐
        │   主内存（堆）     │
        │   x = 0          │
        └──────────────────┘
```

JMM 规定了 8 种原子操作（read/load/use/assign/store/write/lock/unlock）和 **happens-before** 规则。核心规则：

| happens-before 规则 | 含义 |
| --- | --- |
| 程序顺序 | 同一线程内，前面的代码对后面可见 |
| 监视器锁 | 解锁 happens-before 后续加锁 |
| volatile | 写 happens-before 后续读 |
| 线程启动 | `start()` 前的操作对新线程可见 |
| 线程终止 | 线程内所有操作对 `join()` 返回后可见 |
| 传递性 | A→B，B→C 则 A→C |

**为什么需要 JMM**：不同硬件的内存模型不一样，Java 需要一个统一规范告诉开发者"什么情况下能看到别的线程的修改"，否则代码无法跨平台推理。

#### CAS 与原子类

**CAS（Compare And Swap）**：比较内存值与预期值，相等才更新，否则重试。由 CPU 的 `cmpxchg` 指令保证原子性。

```java
// 伪代码
boolean cas(int expected, int newValue) {
    if (memory == expected) { memory = newValue; return true; }
    return false;
}

AtomicInteger ai = new AtomicInteger(0);
ai.incrementAndGet();                  // 内部就是 CAS 自旋
ai.compareAndSet(1, 2);
```

| 原子类 | 用途 |
| --- | --- |
| `AtomicInteger/Long/Boolean` | 基本类型原子操作 |
| `AtomicReference<T>` | 对象引用的原子更新 |
| `AtomicIntegerArray` | 数组元素的原子更新 |
| `LongAdder` | 高并发计数（分段累加，比 AtomicLong 快，sum 略不准） |
| `AtomicStampedReference` | 带版本号，解决 **ABA 问题** |

**CAS 的 3 个问题（必答）**：

| 问题 | 说明 | 解决 |
| --- | --- | --- |
| **ABA** | 值 A→B→A，CAS 以为没变过 | `AtomicStampedReference` 加版本号 |
| **自旋开销** | 竞争激烈时长时间空转烧 CPU | 分段（LongAdder）、退让、改用锁 |
| **只能保证一个变量** | 多变量无法一次 CAS | `AtomicReference` 打包成对象 |

---

### 23.6 线程池（必须讲透）

#### 为什么需要线程池

| 问题 | 线程池的解决 |
| --- | --- |
| 创建/销毁线程开销大（涉及内核态切换） | 线程**复用** |
| 无限制创建线程 → OOM / 系统崩溃 | **控制最大并发数** |
| 无法统一管理、监控、优雅关闭 | 统一调度 + 队列缓冲 |

#### 七大核心参数（背下来）

```java
public ThreadPoolExecutor(
    int corePoolSize,                    // ① 核心线程数（常驻，即使空闲也不销毁，除非 allowCoreThreadTimeOut）
    int maximumPoolSize,                 // ② 最大线程数
    long keepAliveTime,                  // ③ 非核心线程空闲存活时间
    TimeUnit unit,                       // ④ 时间单位
    BlockingQueue<Runnable> workQueue,   // ⑤ 任务队列（核心线程满了先入队）
    ThreadFactory threadFactory,         // ⑥ 线程工厂（自定义线程名，便于排查）
    RejectedExecutionHandler handler     // ⑦ 拒绝策略（队列满 + 线程满时）
)
```

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    4, 8, 60L, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(100),
    r -> new Thread(r, "biz-pool-" + r.hashCode()),
    new ThreadPoolExecutor.CallerRunsPolicy());
```

#### 执行流程（必画）

```
submit(task)
   │
   ├─ 当前线程数 < corePoolSize ? ──是──► 新建核心线程执行
   │
   ├─ 否 ──► 尝试放入 workQueue
   │            ├─ 入队成功 → 等空闲线程来取
   │            └─ 队列满 ──► 当前线程数 < maximumPoolSize ?
   │                            ├─ 是 → 新建非核心线程执行
   │                            └─ 否 → 执行拒绝策略
   │
   └─ 非核心线程空闲超过 keepAliveTime → 销毁，回落到 corePoolSize
```

**关键理解（面试陷阱）**：不是"核心满了就加线程"，而是**核心满了先排队，队列满了才扩到最大线程数**。所以用**无界队列**（`LinkedBlockingQueue` 默认容量 `Integer.MAX_VALUE`）时，`maximumPoolSize` 永远用不上 → 任务堆积到 OOM。

#### 4 种拒绝策略

| 策略 | 行为 | 适用 |
| --- | --- | --- |
| `AbortPolicy`（默认） | 抛 `RejectedExecutionException` | 必须感知失败的核心业务 |
| `CallerRunsPolicy` | **调用者线程自己执行**，形成反压 | 不能丢任务、能接受变慢 |
| `DiscardPolicy` | 静默丢弃，无异常 | 可丢的日志/埋点（有丢数据风险） |
| `DiscardOldestPolicy` | 丢掉队列最老的任务，再提交 | 只关心最新数据（如实时行情） |

#### 队列选择

| 队列 | 特点 | 风险 |
| --- | --- | --- |
| `ArrayBlockingQueue(n)` | **有界**，推荐 | 需预估容量 |
| `LinkedBlockingQueue()` | 默认无界（≈21 亿） | **OOM 元凶** |
| `SynchronousQueue` | 不存储，直接交给线程 | 配合大 max 用（`newCachedThreadPool`） |
| `PriorityBlockingQueue` | 优先级 | 无界 |
| `DelayQueue` | 延时任务 | — |

#### Executors 的 4 个快捷工厂（**阿里规约禁止使用**）

| 方法 | 队列 | 问题 |
| --- | --- | --- |
| `newFixedThreadPool(n)` | 无界 LinkedBlockingQueue | 任务堆积 → **OOM** |
| `newSingleThreadExecutor()` | 无界队列 | 同上 |
| `newCachedThreadPool()` | SynchronousQueue，max=Integer.MAX_VALUE | 线程无限创建 → **OOM** |
| `newScheduledThreadPool(n)` | DelayedWorkQueue 无界 | 同上 |

**结论**：`Executors` 隐藏了队列和最大线程数，无法控制资源 → **必须手写 `new ThreadPoolExecutor(...)`**。

#### 线程数怎么定

| 任务类型 | 公式 | 说明 |
| --- | --- | --- |
| CPU 密集 | `N + 1` | N = CPU 核数，多 1 是为了在偶发缺页时补位 |
| IO 密集 | `2N` 或 `N * (1 + 等待时间/计算时间)` | 线程大部分时间在等 IO |

```java
int cores = Runtime.getRuntime().availableProcessors();
```

#### 提交与关闭

```java
pool.execute(runnable);            // 无返回值，异常会抛给线程（可能被吞）
Future<?> f = pool.submit(task);   // 有返回值，异常封装在 Future 里，get() 时抛出
pool.shutdown();                   // 不再接新任务，执行完队列里的再关
pool.shutdownNow();                // 打断正在执行的任务，返回未执行的任务列表
```

---

### 23.7 并发与并行

| 概念 | 含义 | 类比 |
| --- | --- | --- |
| **并发 Concurrency** | 同一时间段内**交替**执行多个任务（单核也能并发） | 一个人轮流接两个电话 |
| **并行 Parallelism** | 同一时刻**真正同时**执行（必须多核） | 两个人各接一个电话 |

```java
// 并行流：底层 ForkJoinPool.commonPool，默认线程数 = CPU 核数 - 1
list.parallelStream().map(...).collect(...);
```

**注意**：并行流只在**数据量大 + 计算密集 + 无共享状态**时才有收益；IO 密集或数据量小反而更慢（线程切换 + 拆分合并开销）。`commonPool` 被全 JVM 共享，别在里面跑阻塞任务。

**Java 并发工具（了解即可）**：`CountDownLatch`（等 N 个任务做完）、`CyclicBarrier`（N 个线程互相等齐再一起走）、`Semaphore`（限流，控制同时访问数）、`Exchanger`、`CompletableFuture`（异步编排）。

---
## 二十四、网络编程、即时通信

### 24.1 网络基础

| 概念 | 说明 |
| --- | --- |
| IP | 主机在网络中的地址（IPv4 32 位，IPv6 128 位）；`127.0.0.1` 本机回环 |
| 端口 | 区分主机上的应用，0~65535，其中 0~1023 是知名端口（80 HTTP、443 HTTPS、3306 MySQL） |
| 协议 | 通信规则；TCP 可靠面向连接，UDP 不可靠无连接 |
| 域名 | 给人看的名字，DNS 解析成 IP |

**TCP vs UDP（必背表）**

| 维度 | TCP | UDP |
| --- | --- | --- |
| 连接 | 面向连接（三次握手/四次挥手） | 无连接 |
| 可靠性 | 可靠（确认重传、排序、去重） | 不可靠，可能丢包乱序 |
| 传输方式 | 字节流 | 数据报（一包一发） |
| 速度 | 慢（头部 20 字节 + 各种机制） | 快（头部 8 字节） |
| 适用 | 文件传输、HTTP、数据库 | 视频直播、语音、游戏、DNS |

**三次握手为什么是三次**：确认**双方收发能力都正常**。两次的话服务端无法确认客户端能收到自己的包；四次是浪费。

### 24.2 Socket 编程（BIO）

```java
// 服务端
try (ServerSocket server = new ServerSocket(8888)) {
    System.out.println("等待连接...");
    Socket socket = server.accept();                 // 阻塞等客户端
    BufferedReader in = new BufferedReader(
            new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
    PrintWriter out = new PrintWriter(
            new OutputStreamWriter(socket.getOutputStream(), StandardCharsets.UTF_8), true);
    String line = in.readLine();
    out.println("已收到: " + line);
    socket.close();
}

// 客户端
try (Socket socket = new Socket("127.0.0.1", 8888)) {
    PrintWriter out = new PrintWriter(
            new OutputStreamWriter(socket.getOutputStream(), StandardCharsets.UTF_8), true);
    BufferedReader in = new BufferedReader(
            new InputStreamReader(socket.getInputStream(), StandardCharsets.UTF_8));
    out.println("hello");
    System.out.println(in.readLine());
}
```

**BIO 的问题**：`accept()` 和 `read()` 都是**阻塞**的，一个线程只能处理一个连接。1 万个连接就要 1 万个线程 → 内存扛不住。

| 模型 | 特点 | 代表 |
| --- | --- | --- |
| **BIO** | 同步阻塞，一连接一线程 | `ServerSocket` |
| **NIO** | 同步非阻塞，多路复用（Selector） | `SocketChannel` + `Selector`，Netty |
| **AIO** | 异步非阻塞，回调通知 | `AsynchronousSocketChannel` |

### 24.3 即时通信（IM）要点

```
客户端A ──┐
客户端B ──┼──► 服务端（维护 在线用户 → Socket/Channel 映射）
客户端C ──┘         │
                消息路由：A → B 时查表拿到 B 的连接直接写
```

| 问题 | 方案 |
| --- | --- |
| 服务端要主动推消息 | TCP 长连接（WebSocket），不用 HTTP 轮询 |
| 单机连接数上限 | Netty（NIO）+ 多机分片 |
| 消息必达 | 服务端 ACK + 客户端 ACK + 离线消息表 |
| 消息有序 | 单会话单线程投递 / 会话 ID 取模路由 |
| 心跳保活 | 定时 ping/pong，超时断开（防 NAT 超时、半开连接） |
| 消息格式 | 自定义协议（长度 + 类型 + 体）或 Protobuf |

---

## 二十五、Java 高级技术

### 25.1 单元测试（JUnit 5）

```java
class CalculatorTest {
    @Test
    @DisplayName("加法应该正确")
    void add() {
        assertEquals(5, new Calculator().add(2, 3));
        assertThrows(ArithmeticException.class, () -> new Calculator().div(1, 0));
        assertTrue(true);
    }

    @BeforeEach void setUp() { }      // 每个测试前
    @AfterEach  void tearDown() { }
    @BeforeAll  static void init() { } // 类级别，只一次
    @ParameterizedTest               // 参数化
    @ValueSource(ints = {1, 2, 3})
    void positive(int n) { assertTrue(n > 0); }
}
```

| 注解 | 作用 |
| --- | --- |
| `@Test` | 标记测试方法（不能有参数、不能是 private） |
| `@BeforeEach/@AfterEach` | 每个用例前后 |
| `@BeforeAll/@AfterAll` | 全部用例前后（static） |
| `@Disabled` | 跳过 |
| `@DisplayName` | 可读名称 |

**Mockito 常用**：`mock(Xxx.class)` 造假的依赖、`when(foo.bar()).thenReturn(1)` 打桩、`verify(foo).bar()` 校验调用。目的：**只测当前类，外部依赖全隔离**。

### 25.2 反射

**是什么**：运行时**动态获取类信息并操作类**的能力（Class、Field、Method、Constructor）。

```java
Class<?> clazz = Class.forName("com.demo.User");     // ① 全类名（会触发类初始化）
// Class<?> clazz = User.class;                     // ② 类字面量（不初始化）
// Class<?> clazz = user.getClass();                // ③ 对象 getClass()

Object obj = clazz.getDeclaredConstructor().newInstance();       // 无参构造创建
Constructor<?> c = clazz.getDeclaredConstructor(String.class);
Object o2 = c.newInstance("tom");

Field f = clazz.getDeclaredField("name");
f.setAccessible(true);                                // 突破 private（JDK9 模块化后受限）
f.set(o2, "jerry");
System.out.println(f.get(o2));

Method m = clazz.getDeclaredMethod("say", String.class);
m.setAccessible(true);
m.invoke(o2, "hi");
```

| API | 作用 |
| --- | --- |
| `getDeclaredXxx` | 拿到**本类**声明的所有（含 private） |
| `getXxx` | 只拿 **public**（含继承的） |
| `setAccessible(true)` | 关闭访问检查（有性能与安全代价） |

**典型用途**：框架的基石——Spring 的 IOC/DI、MyBatis 的结果集映射、Jackson 的 JSON 序列化、JUnit 找 `@Test` 方法，全靠"读注解 + 反射创建 + 反射赋值"。IDE 的代码提示不算。

**缺点**：① 性能比直接调用慢（可关访问检查缓解）② 编译期无类型检查，错误到运行期才炸 ③ 破坏封装，模块化后受限制。

### 25.3 注解

```java
@Target({ElementType.METHOD, ElementType.TYPE})       // 能用在哪
@Retention(RetentionPolicy.RUNTIME)                   // 保留到什么时候
@Documented
@Inherited
public @interface Log {
    String value() default "";                        // 注解属性（写成方法）
    int slowMs() default 1000;
}
```

| 元注解 | 作用 |
| --- | --- |
| `@Target` | 作用位置：TYPE / METHOD / FIELD / PARAMETER / CONSTRUCTOR / ANNOTATION_TYPE |
| `@Retention` | SOURCE（编译丢弃，如 `@Override`）/ CLASS（默认，class 文件里有但运行期拿不到）/ **RUNTIME**（反射可读，框架都要求这个） |
| `@Documented` | 生成 javadoc 时包含 |
| `@Inherited` | 子类可继承父类的该注解 |

**注解本身不做任何事**——它只是"贴在代码上的标签"，必须有**解析器**（反射遍历）才有效果。

```java
// 解析：找到标了 @Log 的方法并计时
for (Method m : target.getClass().getDeclaredMethods()) {
    if (m.isAnnotationPresent(Log.class)) {
        long s = System.currentTimeMillis();
        m.invoke(target);
        System.out.println(m.getName() + " 耗时 " + (System.currentTimeMillis() - s) + "ms");
    }
}
```

### 25.4 动态代理

**是什么**：运行时**动态生成代理类**，在不改原类的前提下给方法加增强逻辑（日志、事务、权限）。

```java
interface UserService { void save(String name); }
class UserServiceImpl implements UserService { public void save(String n) { System.out.println("保存 " + n); } }

UserService target = new UserServiceImpl();
UserService proxy = (UserService) Proxy.newProxyInstance(
        target.getClass().getClassLoader(),
        target.getClass().getInterfaces(),           // 必须基于接口
        (p, method, args) -> {                       // InvocationHandler
            System.out.println("--- 前置增强 ---");
            Object r = method.invoke(target, args);  // 反射调用目标方法
            System.out.println("--- 后置增强 ---");
            return r;
        });
proxy.save("tom");
```

| 类型 | 实现 | 要求 | 谁在用 |
| --- | --- | --- | --- |
| **JDK 动态代理** | `Proxy` + `InvocationHandler`，生成 `$Proxy0` | 目标**必须实现接口** | Spring AOP 默认 |
| **CGLIB** | 生成子类字节码，重写方法 | 目标**不能是 final** | Spring AOP（无接口时） |

**为什么用代理**：把横切逻辑（日志/事务/缓存）从业务代码里抽出来，业务类保持干净——这就是 AOP 的本质。Spring 事务 `@Transactional` 就是代理在方法前后开/提交事务。

**坑**：JDK 代理里 `method.invoke` 抛出的异常会被包成 `UndeclaredThrowableException`（受检异常未声明时），要 `getCause()` 取原始异常；同类内部方法互调**不会**走代理（`this.save()` 不经过代理对象），所以 `@Transactional` 自调用会失效。

---
## 二十六、【大纲外、校招必考】Java 8+ 新特性汇总

### 26.1 Optional（避免 NPE）

```java
Optional<User> opt = Optional.ofNullable(getUser(id));
String name = opt.map(User::getName).orElse("匿名");            // 有值映射，无值给默认
opt.ifPresent(u -> System.out.println(u.getName()));
User u = opt.orElseThrow(() -> new BusinessException(404, "用户不存在"));
```

| 方法 | 说明 |
| --- | --- |
| `Optional.of(x)` | x 不能为 null，否则 NPE |
| `Optional.ofNullable(x)` | 允许 null |
| `orElse(v)` | 无值返回 v（**v 一定会被求值**） |
| `orElseGet(supplier)` | 无值时**才**调用，惰性 |
| `map / flatMap` | 链式取值 |
| `filter` | 条件过滤 |
| `isPresent / isEmpty` | 是否有值 |

**坑**：`Optional` 设计初衷是**方法返回值**，不要用作字段/参数（不可序列化，且会把判空逻辑扩散）；`orElse` 和 `orElseGet` 在"默认值需要计算"时性能差异明显。

### 26.2 接口默认方法

见第十二章：`default` 让接口可以演进而不破坏已有实现（`Collection.stream()`、`List.sort()` 都是这么加的）。多接口冲突必须显式重写 + `A.super.method()`。

### 26.3 日期时间 API（JSR-310，替代 Date/Calendar）

**为什么废弃 Date**：① 可变、线程不安全 ② 月份从 0 开始、年份从 1900 起（反人类）③ `SimpleDateFormat` 非线程安全 ④ 时区处理混乱。

| 类 | 用途 |
| --- | --- |
| `LocalDate` | 日期（年月日） |
| `LocalTime` | 时间（时分秒） |
| `LocalDateTime` | 日期 + 时间（**无时区**） |
| `ZonedDateTime` | 带时区 |
| `Instant` | 时间戳（UTC） |
| `Duration` / `Period` | 时间间隔 / 日期间隔 |
| `DateTimeFormatter` | 格式化（**线程安全**，替代 SimpleDateFormat） |

```java
LocalDate d = LocalDate.now();                       // 2026-12-28
LocalDate d2 = LocalDate.of(2026, 12, 28);
LocalDate d3 = d.plusDays(7).minusMonths(1);         // 不可变，返回新对象
boolean after = d.isAfter(d2);
int year = d.getYear();
LocalDateTime dt = LocalDateTime.now();
String s = dt.format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
LocalDateTime parsed = LocalDateTime.parse("2026-12-28 10:00:00",
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
long days = ChronoUnit.DAYS.between(d2, d);
```

**注意**：`yyyy` 是年份，`YYYY` 是**周所在的年**（跨年时可能差一年，这是经典 bug）；月份 `MM` 大写、分钟 `mm` 小写、24 小时 `HH`。

### 26.4 其他常用新特性（一句话版）

| 版本 | 特性 |
| --- | --- |
| 8 | Lambda、Stream、Optional、默认方法、新日期 API、`CompletableFuture` |
| 9 | 模块化 `module-info`、`List.of()` 不可变集合、接口私有方法、`var`（局部变量，10 转正） |
| 10 | `var` 局部变量类型推断 |
| 11 | `String.isBlank/strip/lines/repeat`、`Files.readString`、单文件运行 `java A.java` |
| 14 | `switch` 表达式 `case ->`（12 预览 / 14 转正）、`record`（预览） |
| 15 | 文本块 `"""..."""`、`instanceof` 模式匹配（16 转正） |
| 16 | `record` 转正、`instanceof` 模式匹配转正 |
| 17 | **LTS**：密封类 `sealed` 转正、增强 switch 模式匹配（预览） |
| 21 | **LTS**：虚拟线程（`Thread.ofVirtual()`）、模式匹配 for switch、`SequencedCollection` |

```java
// 文本块（SQL/JSON 用起来很爽）
String sql = """
        SELECT id, name FROM user
        WHERE age > 18
        ORDER BY id
        """;
// record：不可变数据载体，自动生成 getter/equals/hashCode/toString
public record Point(int x, int y) { }
// 密封类：限定谁能继承
public sealed interface Shape permits Circle, Square { }
```

---

## 二十七、【大纲外、校招必考】JVM 基础

### 27.1 运行时数据区

```
┌──────────────────────────────────────────────────────┐
│                     JVM 运行时数据区                    │
├──────────────────────┬───────────────────────────────┤
│  线程私有               │  线程共享                        │
│  ┌────────────────┐  │  ┌─────────────────────────┐   │
│  │ 程序计数器 PC    │  │  │ 堆 Heap                  │   │
│  │ （当前字节码行号）│  │  │  对象实例、数组            │   │
│  ├────────────────┤  │  │  ├ 新生代 Young（Eden+S0+S1）│  │
│  │ 虚拟机栈         │  │  │  └ 老年代 Old              │   │
│  │ 栈帧：局部变量表  │  │  └─────────────────────────┘   │
│  │ 操作数栈、返回地址 │  │  ┌─────────────────────────┐   │
│  ├────────────────┤  │  │ 方法区（JDK8+ 元空间 Meta） │   │
│  │ 本地方法栈        │  │  │ 类信息、静态变量、常量池    │   │
│  └────────────────┘  │  └─────────────────────────┘   │
└──────────────────────┴───────────────────────────────┘
        另：直接内存（DirectByteBuffer，堆外，NIO 用）
```

| 区域 | 存什么 | 会抛什么错 |
| --- | --- | --- |
| 程序计数器 | 当前指令地址（唯一不会 OOM 的区域） | — |
| 虚拟机栈 | 栈帧（局部变量、操作数栈） | `StackOverflowError`（栈深）/ OOM |
| 本地方法栈 | native 方法调用 | 同上 |
| 堆 | 对象、数组 | `OutOfMemoryError: Java heap space` |
| 方法区/元空间 | 类结构、静态变量、运行时常量池、JIT 代码 | `OutOfMemoryError: Metaspace` |

**JDK8 的重大变化**：永久代 PermGen → **元空间 Metaspace**（从堆内挪到**本地内存**），避免永久代大小固定导致的 `PermGen space` OOM；字符串常量池在 JDK7 已挪到堆。

**为什么栈私有、堆共享**：栈帧是方法调用链，每个线程独立；对象需要被多线程共享引用，只能放共享区。

### 27.2 对象创建与内存布局

```
new Object()
  │ ① 类加载检查（类没加载过先加载）
  │ ② 分配内存（指针碰撞 / 空闲列表；TLAB 减少竞争）
  │ ③ 内存清零（保证字段有默认值）
  │ ④ 设置对象头（Mark Word：hash、GC 分代年龄、锁标志；Klass Pointer：类型元数据）
  │ ⑤ 执行 <init> 构造器
  ▼
对象头(12B) + 实例数据 + 对齐填充(8 字节对齐)
```

**指针压缩**：64 位 JVM 默认开启 `-XX:+UseCompressedOops`，对象头 16B→12B，引用 8B→4B，省内存。

### 27.3 GC：怎么判断垃圾

| 算法 | 说明 | 问题 |
| --- | --- | --- |
| 引用计数 | 每个对象记引用数，为 0 就回收 | **无法解决循环引用**（Java 不用） |
| **可达性分析**（Java 用） | 从 **GC Roots** 出发遍历，走不到的就是垃圾 | — |

**GC Roots 包括**：虚拟机栈中局部变量引用的对象、方法区静态变量引用的对象、常量引用的对象、本地方法栈 JNI 引用的对象、活跃线程、同步锁持有的对象。

**四种引用**：

| 引用 | 回收时机 | 用途 |
| --- | --- | --- |
| 强引用 `new` | 永不主动回收 | 普通对象 |
| 软引用 `SoftReference` | 内存不足时回收 | 缓存 |
| 弱引用 `WeakReference` | 下次 GC 必回收 | `ThreadLocalMap` 的 key、WeakHashMap |
| 虚引用 `PhantomReference` | 随时，仅用于收到回收通知 | 堆外内存清理（DirectByteBuffer） |

### 27.4 GC 算法

| 算法 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 标记-清除 | 标记存活/垃圾，直接清 | 简单 | **产生内存碎片**、效率低 |
| 标记-复制 | 存活对象复制到另一半 | 无碎片、快 | **浪费一半空间**（用于新生代） |
| 标记-整理 | 标记后把存活对象向一端移动 | 无碎片 | 移动成本高（用于老年代） |
| 分代收集 | 按对象年龄分区，各区用不同算法 | 综合最优 | — |

### 27.5 分代收集

```
       堆
┌──────────────────────────────┬────────────────────┐
│  新生代 Young（1/3）           │ 老年代 Old（2/3）    │
│ ┌───────┬────┬────┐          │                    │
│ │ Eden  │ S0 │ S1 │          │  存活久的大对象      │
│ │  8    │ 1  │ 1  │          │  大数组             │
│ └───────┴────┴────┘          │                    │
└──────────────────────────────┴────────────────────┘
   Minor GC（频繁、快）              Major/Full GC（慢、STW 长）
```

**为什么分代**：绝大多数对象"朝生夕死"（弱代假说）。新生代用复制算法（存活少，复制成本低），老年代用标记-整理（存活多，不能浪费一半空间）。

**对象晋升老年代的条件**：① 年龄达阈值（默认 15，`-XX:MaxTenuringThreshold`）② **大对象直接进老年代**（`-XX:PretenureSizeThreshold`）③ **动态年龄判定**（Survivor 中同龄对象总和超过一半，年龄 ≥ 该年龄的直接晋升）④ Survivor 空间不足，**分配担保**进老年代。

**对象分配流程**：`Eden` 放不下 → `Minor GC` → 存活对象进 `S0`（`S0`↔`S1` 来回复制，年龄+1）→ 年龄够/放不下 → 老年代 → 老年代满 → `Full GC`。

**垃圾收集器**（了解即可）：

| 收集器 | 特点 |
| --- | --- |
| Serial / Serial Old | 单线程，STW，客户端模式 |
| ParNew | Serial 多线程版，配合 CMS |
| Parallel Scavenge / Parallel Old | **吞吐量优先**，JDK8 默认 |
| CMS | 并发标记清除，**低停顿**，有碎片和 Concurrent Mode Failure |
| G1（JDK9+ 默认） | 分 Region，可预测停顿模型，兼顾吞吐与延迟 |
| ZGC / Shenandoah | 超低停顿（<10ms），大堆场景 |

### 27.6 类加载与双亲委派

**类的生命周期**：加载 → 验证 → 准备 → 解析 → 初始化 → 使用 → 卸载。

| 阶段 | 关键动作 |
| --- | --- |
| 加载 | 通过全类名获取二进制字节流，生成 Class 对象 |
| 验证 | 文件格式、元数据、字节码、符号引用验证 |
| 准备 | 为**静态变量**分配内存并赋**零值**（`static int a = 1` 此时 a=0） |
| 解析 | 符号引用 → 直接引用 |
| 初始化 | 执行 `<clinit>()`，即静态变量赋值 + 静态代码块 |

**触发初始化的 6 种情况（有且仅有）**：`new`、访问静态字段/静态方法、反射、初始化子类（先初始化父类）、`main` 所在类、`MethodHandle` 解析结果。

**双亲委派模型**：

```
                       ┌────────────────────────┐
   Bootstrap ClassLoader│ 加载 JAVA_HOME/lib/rt.jar│  C++ 实现，null
                       │ (java.lang.* 等核心类)    │
                       └───────────▲────────────┘
                                   │ ① 先委派父加载器
                       ┌───────────┴────────────┐
   Extension/Platform  │ 加载 JAVA_HOME/lib/ext │
   ClassLoader         └───────────▲────────────┘
                                   │ ② 父加载不了再委派上去
                       ┌───────────┴────────────┐
   Application         │ 加载 classpath（自己写的）│
   ClassLoader         └───────────▲────────────┘
                                   │ ③ 都不行，自己加载
                       ┌───────────┴────────────┐
   Custom ClassLoader  │ 自定义（热部署/隔离）      │
                       └────────────────────────┘
```

**流程**：收到加载请求 → 先交给父加载器 → 父再交给父 → 顶层加载不了才逐层向下尝试自己加载。

**为什么这么设计**：
1. **安全**：防止自定义 `java.lang.String` 冒充核心类（父加载器先加载了，子加载器不会再加载）。
2. **唯一性**：同一个类在 JVM 中只被加载一次，避免重复加载导致类型不一致。

**打破双亲委派的场景（加分项）**：JDBC 的 `DriverManager` 需要加载厂商实现（用 `Thread.currentThread().getContextClassLoader()`）；Tomcat 的 WebApp 隔离（每个应用一个 ClassLoader，先自己加载）；OSGi 热部署。

### 27.7 常见内存溢出

| 错误 | 原因 | 排查/解决 |
| --- | --- | --- |
| `java.lang.OutOfMemoryError: Java heap space` | 对象太多/泄漏，堆不够 | dump 堆（`-XX:+HeapDumpOnOutOfMemoryError`），用 MAT 找大对象；查是否有集合只增不减 |
| `OutOfMemoryError: Metaspace` | 动态生成类过多（CGLIB/反射/热部署） | 加大 `-XX:MaxMetaspaceSize`；查是否反复创建 ClassLoader |
| `OutOfMemoryError: GC overhead limit exceeded` | GC 花了 98% 时间却只回收不到 2% | 同上，本质是堆太小或内存泄漏 |
| `OutOfMemoryError: unable to create new native thread` | 线程数超过系统限制 | 减少线程/用线程池；调 `ulimit` |
| `OutOfMemoryError: Direct buffer memory` | 堆外内存（NIO）没释放 | 检查 `ByteBuffer.allocateDirect` |
| `StackOverflowError` | 递归太深/栈帧太大 | 改递归为循环；`-Xss` 调大 |
| `PermGen space`（JDK7-） | 永久代满 | 升级 JDK8+ 或调 `-XX:MaxPermSize` |

**调优参数速记**：

```bash
-Xms512m -Xmx512m              # 堆初始/最大（生产设成一样，避免动态扩容）
-Xmn256m                       # 新生代大小
-Xss1m                         # 单线程栈
-XX:MetaspaceSize=128m
-XX:+PrintGCDetails -Xlog:gc*  # GC 日志（JDK9+ 用 -Xlog）
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp
```

---
## 二十八、面试必答清单

> 优先级：★ 一定要会（几乎必问）；★★ 加分项（能讲原理）。

**基础语法**

1. ★ JDK、JRE、JVM 的关系？Java 为什么跨平台？
2. ★ `int` 和 `Integer` 的区别？自动装箱/拆箱在什么情况下出问题（NPE）？
3. ★ `==` 和 `equals` 的区别？为什么重写 equals 必须重写 hashCode？
4. ★ `Integer a = 128, b = 128; a == b` 为什么是 false？（-128~127 缓存）
5. ★ Java 是值传递还是引用传递？`swap(a,b)` 为什么换不了？
6. ★ `String s = "a" + "b"; s == "ab"` 为什么是 true，而含变量拼接就是 false？
7. ★ `final`、`finally`、`finalize` 三者的区别？finally 和 return 谁先执行？
8. ★ 重载和重写的区别？重写有哪些限制（权限、返回值、异常）？
9. ★ 基本类型有哪些？`byte` 的范围？`float` 能存金额吗？

**面向对象**

10. ★ 封装/继承/多态各自解决什么问题？多态的三个前提？
11. ★ 成员变量和方法在多态下的表现为什么不同？（动态分派 vs 编译期偏移量）
12. ★ 向上转型和向下转型的区别？`instanceof` 有什么用？
13. ★ 抽象类和接口的区别？分别什么时候用？（对比表 + is-a / can-do）
14. ★ 接口能有方法体吗？JDK8 的 default 方法解决了什么问题？
15. ★ 为什么 Java 是单继承？多接口默认方法冲突怎么解决？
16. ★ 静态代码块、实例代码块、构造器的执行顺序？父子类的完整顺序？
17. ★ static 能修饰什么？静态方法为何不能访问实例成员？
18. ★ 匿名内部类能访问哪些外部变量？为什么必须 effectively final？和 Lambda 的区别？
19. ★ 饿汉式和懒汉式单例的区别？双重检查锁为什么要加 volatile？
20. ★ 枚举为什么天然线程安全、天然单例？`ordinal()` 能不能当业务码？

**集合（重点）**

21. ★★ HashMap 的底层结构？put 的完整流程？
22. ★★ 为什么容量必须是 2 的幂？扰动函数 `h ^ (h>>>16)` 起什么作用？
23. ★★ 负载因子为什么是 0.75？扩容机制是怎样的（JDK8 怎么避免重算 hash）？
24. ★★ 树化阈值为什么是 8？退化阈值为什么是 6？数组小于 64 时为什么不树化？
25. ★★ JDK7 的 HashMap 在并发扩容时为什么会死循环？JDK8 怎么修的？修完就安全了吗？
26. ★ HashMap 和 Hashtable、ConcurrentHashMap 的区别？
27. ★★ ConcurrentHashMap JDK7 分段锁 和 JDK8 CAS+synchronized 的差异？
28. ★ ArrayList 和 LinkedList 的区别？为什么实际开发几乎都用 ArrayList？
29. ★ ArrayList 的扩容机制？默认容量是多少？什么时候才真正分配数组？
30. ★ HashSet 怎么判重？往 HashSet 放可变对象会有什么问题？
31. ★ HashMap、LinkedHashMap、TreeMap 的区别？LinkedHashMap 怎么实现 LRU？
32. ★ 为什么 HashMap 的 key 建议用不可变对象（String/Integer）？

**API 与 IO**

33. ★★ String 为什么不可变？不可变带来哪些好处（至少说 4 条）？
34. ★ 字符串常量池在哪？`new String("a")` 创建了几个对象？`intern()` 干什么？
35. ★ String、StringBuilder、StringBuffer 的区别？
36. ★ 深拷贝和浅拷贝的区别？怎么实现深拷贝？
37. ★ 字节流和字符流的区别？什么时候只能用字节流？
38. ★ 为什么要有缓冲流？`flush()` 和 `close()` 的关系？
39. ★ 序列化要注意什么？`serialVersionUID` 和 `transient` 的作用？
40. ★ 受检异常和非受检异常的区别？为什么 NPE 不强制 catch？

**泛型 / Stream / 并发 / JVM**

41. ★★ 什么是类型擦除？它带来了哪些限制（至少 3 条）？
42. ★ `List<? extends T>` 和 `List<? super T>` 的区别？PECS 原则？
43. ★ Stream 的中间操作和终结操作有什么区别？为什么流只能消费一次？
44. ★★ 创建线程有几种方式？`run()` 和 `start()` 的区别？
45. ★★ `synchronized` 和 `Lock` 的区别？各适合什么场景？
46. ★★ `volatile` 的两个语义？为什么不保证原子性？双重检查锁为什么必须加它？
47. ★★ 线程池的 7 个参数？任务提交的完整流程（为什么不是核心满了就加线程）？
48. ★★ 4 种拒绝策略分别是什么？为什么不推荐 `Executors`？
49. ★ 线程数怎么定（CPU 密集 / IO 密集）？`shutdown` 和 `shutdownNow` 的区别？
50. ★★ CAS 是什么？ABA 问题怎么解决？原子类和锁怎么选？
51. ★ JMM 的三大特性？happens-before 有哪些规则？
52. ★★ JVM 内存区域划分？堆和栈分别存什么？为什么 JDK8 用元空间替代永久代？
53. ★★ 怎么判断对象是垃圾？GC Roots 有哪些？三种 GC 算法各有什么优缺点？
54. ★ 为什么分代收集？对象什么时候进老年代？
55. ★★ 双亲委派模型是什么？为什么需要它？什么场景会打破它？
56. ★ OOM 有哪几种？`StackOverflowError` 和 OOM 的区别？
57. ★ 反射的原理和代价？动态代理 JDK 和 CGLIB 的区别？
58. ★ `@Transactional` 为什么会失效？（自调用不走代理 + 同类方法）

---

## 二十九、常见坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| 用 `==` 比较 String / Integer | 明明内容一样却 false | 一律 `equals`；Integer 先转 int |
| `Integer` 拆箱时值为 null | 莫名 NPE | 包装类型参与运算前判空，或直接用基本类型 |
| `0.1 + 0.2 != 0.3` | 金额算错 | 用 `BigDecimal`，且用**字符串**构造、`compareTo` 比较 |
| `Arrays.asList()` 返回的 List 调 add | `UnsupportedOperationException` | 它返回固定长度视图，要可变就 `new ArrayList<>(Arrays.asList(...))` |
| `List.of()` / `Map.of()` 想改内容 | 同上，不可变集合 | 明确需要可变就别用它 |
| `List<Integer>.remove(1)` | 删的是索引不是值 | 删值用 `remove(Integer.valueOf(1))` |
| foreach 里 `list.remove()` | `ConcurrentModificationException` | 用 `Iterator.remove()` 或 `removeIf()` |
| `HashMap` 里 key 是可变对象 | put 进去后 get 不到 | key 用 String/Integer 等不可变类型 |
| `Collectors.toMap` key 重复 | `IllegalStateException` | 传 merge 函数 `(a,b)->a` |
| 循环里 `s += str` | 内存暴涨、GC 频繁 | 用 `StringBuilder` |
| `SimpleDateFormat` 当静态成员 | 多线程解析出错误日期 | 用 `DateTimeFormatter`（线程安全） |
| `switch` 忘了 break | 穿透执行多个分支 | 用 JDK14+ 的 `case ->` 写法 |
| `catch (Exception e) {}` 空吞 | 出错了却查不到 | 至少 `log.error`，或包装后重抛并带 cause |
| `finally` 里 return | 覆盖返回值、吞掉异常 | finally 只做资源释放 |
| 匿名内部类改外部局部变量 | 编译不过 | 局部变量保持 effectively final |
| 子类构造器没调 `super(参数)` | 父类无无参构造时编译失败 | 显式 `super(x)`，且在**第一行** |
| 重写 equals 没重写 hashCode | HashSet/HashMap 行为异常 | 两个一起重写（IDE 生成） |
| 静态方法里用 `this` | 编译错误 | static 无 this |
| `Executors.newFixedThreadPool` | 无界队列 → OOM | 手写 `ThreadPoolExecutor` + 有界队列 + 自定义拒绝策略 |
| 线程池里 `submit` 吞异常 | 任务失败但没人知道 | 用 `execute` 或对 `Future.get()` 做处理 |
| `synchronized` 锁 String 常量 | 看似无效/互相干扰 | 锁 `private final Object lock = new Object();` |
| 序列化实体没写 `serialVersionUID` | 加个字段就反序列化失败 | 显式声明 |
| `Files`/流没关 | 文件句柄泄漏、数据没落盘 | try-with-resources |
| `new BigDecimal(0.1)` | 得到 0.1000000000000000055 | 用 `new BigDecimal("0.1")` |
| `substring` 循环截取大字符串 | 老 JDK 内存泄漏 | JDK7+ 已修复（复制而非共享数组） |
| 并行流里做 IO | 比串行还慢，还拖累 commonPool | 并行流只用于 CPU 密集的大数据量计算 |
| `@Transactional` 同类方法互调 | 事务不生效 | 通过代理对象调用 / 拆到另一个 Bean |

---

## 三十、常用 API 速查表

```java
// ============ String ============
"abc".length()                     // 3
"abc".charAt(1)                    // 'b'
"abcabc".indexOf("c")              // 2
"abcdef".substring(1, 3)           // "bc"
"a,b,c".split(",")                 // ["a","b","c"]
"a".equals("a") / equalsIgnoreCase
"".isEmpty() / "  ".isBlank()
" a ".trim() / strip()
"ab".contains("a") / startsWith / endsWith
"aab".replace("a","x")
String.join("-", list)
String.valueOf(123)
String.format("%s=%d", "a", 1)
"abc".toCharArray() / getBytes(UTF_8)

// ============ StringBuilder ============
sb.append(x) / insert(i,x) / deleteCharAt(i) / reverse() / toString() / length()

// ============ 包装类 ============
Integer.parseInt("123")            // → int
Integer.valueOf("123")             // → Integer（走缓存）
Integer.MAX_VALUE / MIN_VALUE
Integer.toBinaryString(10)         // "1010"
i.intValue() / doubleValue()
自动装箱拆箱：Integer i = 1; int j = i;

// ============ Arrays ============
Arrays.toString(arr)
Arrays.sort(arr) / sort(arr, cmp)
Arrays.asList(1,2,3)               // 固定长度，不能 add
Arrays.copyOf(arr, newLen)
Arrays.fill(arr, 0)
Arrays.binarySearch(sortedArr, key)

// ============ Collections ============
Collections.sort(list)
Collections.reverse(list)
Collections.max(list) / min(list)
Collections.unmodifiableList(list)
Collections.emptyList()
Collections.frequency(list, x)
Collections.shuffle(list)

// ============ List ============
list.add(e) / add(i,e) / get(i) / set(i,e)
list.remove(i)              // 按索引，返回元素
list.remove(Object)         // 按值，返回 boolean
list.indexOf(e) / contains(e) / size() / isEmpty() / clear()
list.subList(a,b)           // 视图 [a,b)
list.sort(Comparator)

// ============ Map ============
map.put(k,v) / get(k) / getOrDefault(k,dv)
map.containsKey(k) / containsValue(v)
map.remove(k) / size() / isEmpty() / clear()
map.keySet() / values() / entrySet()
map.forEach((k,v)->{})
map.computeIfAbsent(k, key->new ArrayList<>())
map.merge(k, 1, Integer::sum)
map.putIfAbsent(k,v)
Map.of("a",1,"b",2)         // 不可变

// ============ Set ============
set.add(e) / remove(e) / contains(e) / size()
new TreeSet<>(Comparator) / new LinkedHashSet<>()

// ============ Stream ============
list.stream() / Arrays.stream(arr) / Stream.of(...)
.filter(p) / map(f) / flatMap(f) / distinct() / sorted(cmp)
.limit(n) / skip(n) / peek(c)
.collect(Collectors.toList() / toSet() / toMap(k,v,(a,b)->a) / joining(",") / groupingBy(f) / partitioningBy(p) / counting() / summingInt(f))
.count() / forEach(c) / anyMatch / allMatch / noneMatch
.max(cmp) / min(cmp) / findFirst() / reduce(0, Integer::sum)
mapToInt(f).sum() / average() / max()

// ============ Optional ============
Optional.of(x) / ofNullable(x) / empty()
opt.map(f) / flatMap(f) / filter(p)
opt.orElse(v) / orElseGet(sup) / orElseThrow()
opt.ifPresent(c) / isPresent() / isEmpty()

// ============ 日期时间 ============
LocalDate.now() / LocalDate.of(2026,12,28)
d.plusDays(7) / minusMonths(1) / withYear(2025)
d.getYear() / getMonthValue() / getDayOfMonth() / getDayOfWeek()
LocalDateTime.now() / atStartOfDay()
dt.format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"))
LocalDateTime.parse(str, fmt)
Duration.between(t1,t2).toMinutes()
ChronoUnit.DAYS.between(d1,d2)

// ============ File 与 IO ============
new File(path).exists() / isFile() / length() / listFiles()
Files.readString(Path) / writeString(Path, str, UTF_8)
Files.copy / move / deleteIfExists / createDirectories
new FileInputStream / FileOutputStream
new FileReader / FileWriter
new BufferedReader(br).readLine()
new BufferedWriter(bw).write(s) / newLine() / flush()
new InputStreamReader(is, UTF_8)
new ObjectInputStream / ObjectOutputStream

// ============ 线程 ============
new Thread(r, "name").start()
Thread.currentThread() / sleep(ms) / join() / interrupt()
Thread.State 枚举
new ThreadPoolExecutor(core, max, keepAlive, unit, queue, factory, handler)
pool.execute(r) / submit(callable) / shutdown() / shutdownNow()
Future.get() / get(timeout, unit) / cancel(true)
CompletableFuture.supplyAsync(sup).thenApply(f).thenAccept(c).exceptionally(e->null).join()
CountDownLatch(n).countDown() / await()
Semaphore(n).acquire() / release()
AtomicInteger.incrementAndGet() / compareAndSet(a,b) / getAndAdd(n)

// ============ 反射 ============
Class.forName("全类名") / obj.getClass() / Xxx.class
clazz.getDeclaredConstructor(参数类型).newInstance()
clazz.getDeclaredFields() / getDeclaredMethods()
field.setAccessible(true); field.set(obj, v); field.get(obj)
method.invoke(obj, args)
clazz.isAnnotationPresent(A.class) / getAnnotation(A.class)

// ============ 集合工具 ============
Objects.equals(a,b) / Objects.hash(...) / Objects.requireNonNull(x,"msg")
Objects.isNull(x) / nonNull(x)
```

---

> **复习建议**：① 三张图默写——HashMap 结构 + put 流程、线程池执行流程、双亲委派；② 十个高频点各写一段 100 字的口述稿（String 不可变、Integer 缓存、== 与 equals、HashMap、ArrayList vs LinkedList、接口 vs 抽象类、重载 vs 重写、final 三兄弟、值传递、深浅拷贝）；③ 面试前一天只刷「面试必答清单」和「常见坑」。
