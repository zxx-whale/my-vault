---
title: Python 语法知识文档（Java 开发者视角）
tags: [Python, 语法, Java对比, AI应用, 面试]
created: 2026-12-28
---

# Python 语法知识文档（Java 开发者视角）

> 学习目标：用 Java 的已知结构去映射 Python，把「Java 没有的」和「写法不同会踩坑的」讲透。
> 读完应能：看懂 FastAPI / LangChain / LangGraph 项目代码，自己写出装饰器、生成器、async 接口，不被动态类型和缩进坑到。
>
> 假设你已会：JavaSE、SpringBoot、MyBatis。本文不教编程入门，只讲差异。

---

## 一、Python 是什么

### 1.1 三句话定义

- **解释型**：没有编译成字节码再交给虚拟机的显式 `javac` 步骤（Python 也会偷偷生成 `.pyc` 字节码缓存，但没有独立的编译期）。
- **动态类型**：变量本身没有类型，类型挂在**对象**上，运行时才检查。`a = 1` 之后 `a = "x"` 完全合法。
- **强类型**：不做隐式类型转换。`"1" + 1` 直接抛 `TypeError`，不会像 JS 那样拼成 `"11"`。

一句话：**动态类型 + 强类型**（JS 是动态弱类型，Java 是静态强类型，Python 在另一格）。

### 1.2 与 Java 的本质差异

| 维度 | Java | Python |
| --- | --- | --- |
| 执行方式 | 源码 → `javac` 字节码 → JVM 执行 | 源码 → CPython 逐行解释（内部先编成字节码） |
| 类型检查 | 编译期静态检查，类型写死在声明里 | 运行时动态检查，注解只是「提示」不给运行时约束 |
| 类型声明 | `String name = "x";` 必须写 | `name = "x"`，注解可选：`name: str = "x"` |
| 面向对象 | 一切必须写在类里，`main` 是静态方法 | 一切皆对象，但**允许函数和语句裸奔在模块顶层** |
| 代码块 | `{ }` 大括号 | **缩进**（4 空格），缩进错 = 语法错或逻辑错 |
| 接口 | `interface` + 实现类 | 没有 `interface` 关键字，靠**鸭子类型** / `Protocol` / ABC |
| 泛型 | 编译期擦除的泛型 `List<String>` | 类型注解 + `list[str]`，运行时基本不检查 |
| 并发 | 多线程真并行（共享内存） | **GIL** 限制同一时刻只有一个线程跑字节码；真并行要用多进程 |
| 内存 | JVM GC（分代） | CPython 引用计数 + 分代 GC 兜底循环引用 |
| 包管理 | Maven/Gradle + `pom.xml` | pip + `requirements.txt` / `pyproject.toml` |
| 构建产物 | `.jar` / `.war` | 通常直接跑源码；发布用 wheel（`.whl`） |
| 启动速度 | JVM 慢启动 | 快，但重型库（torch）导入慢 |

### 1.3 鸭子类型（duck typing）

「如果它走起来像鸭子、叫起来像鸭子，那它就是鸭子」——**不看类型，只看有没有这个方法**。

```python
class FileSaver:
    def save(self, data: str) -> None:
        print("存文件:", data)

class DbSaver:
    def save(self, data: str) -> None:
        print("存数据库:", data)

def persist(saver, data):   # 不声明 saver 的类型
    saver.save(data)        # 只要有 save 方法就能跑

persist(FileSaver(), "hello")
persist(DbSaver(), "hello")
```

Java 里你得先定 `interface Saver { void save(String d); }`，两个类都 `implements`。Python 这里**不需要任何声明**，代价是写错了要到运行到那一行才报错——所以才需要类型注解 + mypy（见第十二、十五章）。

### 1.4 CPython 与 PyPy

| 实现 | 说明 | 用不用 |
| --- | --- | --- |
| **CPython** | 官方实现，C 语言写的，99% 的人在用 | 默认就用它 |
| **PyPy** | JIT 编译，纯 Python 计算密集代码快 3~5 倍 | 有 C 扩展（numpy/torch）时反而慢，AI 场景不用 |
| **Jython / IronPython** | 跑在 JVM / .NET 上 | 基本已死，别碰 |

你 `python --version` 看到的几乎一定是 CPython。后文说「解释器」都指 CPython。

### 1.5 版本差异（3.10+ 必知）

| 版本 | 关键新特性 | 影响 |
| --- | --- | --- |
| 3.10 | `match/case` 结构化模式匹配；`X \| Y` 联合类型写法 | 可以少写 `Optional` |
| 3.11 | `ExceptionGroup`/`except*`；`tomllib` 进标准库；速度提升约 25% | 异常处理更强 |
| 3.12 | **PEP 695** 新泛型语法 `class Box[T]:`、`type Alias = ...`；f-string 大改（可嵌套引号、可换行） | 写库的人受益 |
| 3.13 | **实验性 free-threaded 构建**（可关 GIL，PEP 703）、实验性 JIT（PEP 744）、新交互式 REPL | 生产别急用，生态还在适配 |

> 写 AI 应用建议 **3.11 / 3.12**：库兼容性最好。3.13 的无 GIL 版本叫 `python3.13t`，装包经常没有预编译 wheel，会现场编译到崩溃。

> **Java 人注意**：不要把「动态类型」理解成「随便写」。Python 的类型错误不在编译期暴露，而是运行到那行才炸——线上事故往往发生在「这条分支平时不走」的时候。

---

## 二、环境与工具链（Java 人最容易懵的地方）

### 2.1 `python` vs `python3` vs `py`

| 命令 | 平台 | 说明 |
| --- | --- | --- |
| `python` | Windows 安装包一般都有 | 可能是 Python，也可能是 Microsoft Store 的假入口 |
| `python3` | Linux/macOS 必有 | Windows 官方安装包**默认不创建**，容易 `command not found` |
| `py` | 仅 Windows | Python Launcher，`py -3.12` 可指定版本，最靠谱 |
| `where python` / `which python3` | — | 看实际指向哪个 exe |

**PATH 的坑**：Windows 上装了多个 Python，`python` 指向哪个取决于 PATH 顺序。用 `py -0p` 列出所有已安装版本及路径：

```bash
py -0p
#  -V:3.12 *        C:\Users\徐\AppData\Local\Programs\Python\Python312\python.exe
#  -V:3.11          C:\Users\徐\AppData\Local\Programs\Python\Python311\python.exe
```

Java 类比：这就是 `JAVA_HOME` + 多 JDK 切换，只不过 Python 没有 `JAVA_HOME` 这种统一入口，全靠 PATH。

### 2.2 pip：包管理器

```bash
python -m pip --version          # 永远用 python -m pip，别裸 pip（可能指向另一个 Python）
python -m pip install requests
python -m pip install "fastapi==0.115.0"   # 锁版本
python -m pip install -U pip               # 升级 pip 自己
python -m pip list
python -m pip show fastapi
python -m pip uninstall requests
```

`python -m pip` 和 `pip` 的区别：前者保证「用当前这个 python 解释器对应的 pip」，后者可能因为 PATH 指向别的环境。**装包装错环境是新手第一大坑**。

### 2.3 虚拟环境 venv：对应 Maven 的「项目隔离」

Java 每个项目靠 `pom.xml` 声明依赖，Maven 本地仓库 `~/.m2` 全局共享，版本冲突靠依赖调解。

Python 默认**所有包装进全局 site-packages**，A 项目要 `pandas 1.5`、B 项目要 `pandas 2.2` 就打架。所以每个项目一个 **venv**（独立目录，独立 site-packages）。

```bash
# 创建（在项目根目录，生成 .venv 目录）
python -m venv .venv

# 激活
.venv\Scripts\activate          # Windows cmd/PowerShell
source .venv/bin/activate       # Linux/macOS/Git Bash
# 激活后命令行前缀出现 (.venv)

# 退出
deactivate
```

| 概念 | Java/Maven | Python |
| --- | --- | --- |
| 依赖声明 | `pom.xml` `<dependencies>` | `requirements.txt` / `pyproject.toml` |
| 依赖存放 | `~/.m2/repository`（全局共享） | 每个 venv 一份 `site-packages`（隔离） |
| 锁版本 | `pom.xml` 精确版本 | `requirements.txt` 精确 `==` 或 `uv.lock` |
| 传递依赖 | Maven 自动解析 | pip 自动解析（但不如 Maven 严谨） |
| 构建命令 | `mvn package` | 一般不需要构建，直接 `python main.py` |

### 2.4 requirements.txt vs pyproject.toml

**requirements.txt**（老派、最通用）：

```text
fastapi==0.115.0
uvicorn[standard]==0.30.6
pydantic>=2.8,<3.0
python-dotenv==1.0.1
```

```bash
python -m pip install -r requirements.txt
python -m pip freeze > requirements.txt    # 导出当前环境（会把间接依赖也写进去）
```

**pyproject.toml**（现代标准，PEP 621）：

```toml
[project]
name = "my-ai-app"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.30",
    "pydantic>=2.8",
]

[project.optional-dependencies]
dev = ["pytest>=8", "ruff>=0.6", "mypy>=1.11"]

[tool.ruff]
line-length = 100
```

```bash
python -m pip install -e ".[dev]"   # 可编辑安装 + dev 依赖
```

区别一句话：`requirements.txt` 只记「装什么」，`pyproject.toml` 还能记「项目元信息、工具配置、可选依赖组」，是现在的标准。SpringBoot 项目里 `pom.xml` 的角色 ≈ `pyproject.toml`。

### 2.5 工具链选型：pip / uv / poetry / pip-tools

| 工具 | 定位 | 建议 |
| --- | --- | --- |
| **pip + venv** | 官方最基础 | 必须会，任何环境都有 |
| **uv** | Rust 写的极速替代品，兼容 pip 命令，自带锁文件 | **新项目首选**，装包快 10~100 倍 |
| **poetry** | 依赖管理 + 打包一体 | 老项目常见，锁文件 `poetry.lock` |
| **pip-tools** | `requirements.in` → 编译出 `requirements.txt` | 只需要「锁死版本」时用 |

uv 常用命令（和 pip 几乎一一对应）：

```bash
uv venv                       # 建 .venv
uv pip install fastapi        # 装包（比 pip 快得多）
uv pip install -r requirements.txt
uv add fastapi                # 写入 pyproject.toml 并安装
uv sync                       # 按 uv.lock 精确还原环境
uv run python main.py         # 不激活 venv 直接跑
```

### 2.6 国内镜像配置（网络受限必做）

阿里云 PyPI 镜像：`https://mirrors.aliyun.com/pypi/simple/`

**方式一：命令行一次性指定**

```bash
python -m pip install fastapi -i https://mirrors.aliyun.com/pypi/simple/
```

**方式二：写进配置文件（推荐，永久生效）**

```bash
python -m pip config set global.index-url https://mirrors.aliyun.com/pypi/simple/
python -m pip config set global.trusted-host mirrors.aliyun.com
python -m pip config list      # 确认
```

配置文件位置：

| 系统 | 路径 |
| --- | --- |
| Windows | `%APPDATA%\pip\pip.ini` |
| Linux/macOS | `~/.config/pip/pip.conf`（老版本 `~/.pip/pip.conf`） |

内容长这样：

```ini
[global]
index-url = https://mirrors.aliyun.com/pypi/simple/
trusted-host = mirrors.aliyun.com
timeout = 120
```

**uv 的镜像**（uv 不读 pip.ini）：

```bash
set UV_DEFAULT_INDEX=https://mirrors.aliyun.com/pypi/simple/     # Windows
export UV_DEFAULT_INDEX=https://mirrors.aliyun.com/pypi/simple/  # bash
```

或写进 `pyproject.toml`：

```toml
[[tool.uv.index]]
url = "https://mirrors.aliyun.com/pypi/simple/"
default = true
```

### 2.7 三种运行方式

```bash
python main.py                 # 最常用
python -m package.module       # 以模块方式跑（会先执行包的 __init__.py，导入路径不同）
python -c "print(1+1)"         # 执行一行
python -i main.py              # 跑完进交互式，方便调试
```

Java 类比：`java -jar app.jar` ≈ `python main.py`；`java -cp ... com.x.Main` ≈ `python -m x.main`。

> **Java 人注意**：Java 有 `JAVA_HOME` 和 Maven 帮你隔离，Python 什么都没有——**每进一个项目，先确认 `.venv` 激活了没有**（看命令行前缀 / `sys.executable`）。装错环境后 `ModuleNotFoundError` 会浪费你半小时。

---

## 三、基础语法速成

### 3.1 变量与动态类型

```python
x = 1
print(type(x))     # <class 'int'>
x = "hello"        # 合法：变量只是名字，重新绑定到 str 对象
print(type(x))     # <class 'str'>

# 类型注解：给人和 mypy 看的，运行时不强制
name: str = "东哥"
age: int = 30
```

Java 的 `int x = 1;` 是「盒子有类型，装的东西必须匹配」；Python 是「名字只是标签，贴到哪个对象上都行」。

**变量是引用**，赋值不复制对象：

```python
a = [1, 2, 3]
b = a          # b 和 a 指向同一个 list
b.append(4)
print(a)       # [1, 2, 3, 4]  ← 改一个全变
```

Java 里 `List b = a;` 也是引用语义，这点一致。但 Java 的 `int` 是值类型，Python 连 `int` 都是对象引用（不可变，所以看起来像值）。

### 3.2 基本类型

| 类型 | 示例 | 说明 |
| --- | --- | --- |
| `int` | `1`, `-5`, `10**100` | **任意精度**，不会溢出（Java 的 `long` 会） |
| `float` | `3.14`, `1e-5` | 双精度，等于 Java `double` |
| `complex` | `1+2j` | 复数，AI 里偶尔见 |
| `bool` | `True` / `False` | 首字母大写，是 `int` 子类（`True == 1`） |
| `str` | `"abc"`, `'abc'`, `"""多行"""` | 不可变，Unicode |
| `None` | `None` | 空值，对应 Java `null`，但它是**对象**，有类型 `NoneType` |
| `bytes` | `b"abc"` | 字节串，网络/文件用 |

```python
print(2 ** 100)        # 1267650600228229401496703205376，Java 早溢出了
print(10 / 3)          # 3.3333333333333335  真除法，结果是 float
print(10 // 3)         # 3                   整除（向下取整）
print(10 % 3)          # 1
print(-7 // 2)         # -4  ← 向下取整，不是向零取整！Java 是 -3
print(divmod(10, 3))   # (3, 1)  商和余数一起返回
```

### 3.3 字符串

```python
s = "Hello"
print(s.upper())            # HELLO
print(s.lower())            # hello
print(s.strip())            # 去首尾空白
print(s.replace("l", "L"))  # HeLLo（返回新串，原串不变）
print(s.split(","))         # ['Hello']
print("-".join(["a", "b"])) # a-b
print(s.startswith("He"))   # True
print(len(s))               # 5
print(s[0], s[-1])          # H o   负索引从末尾数
print(s[1:3])               # el    切片，见第四章
```

字符串**不可变**：所有方法都返回新串。Java 的 `String` 同理。

多行字符串 = 文档字符串：

```python
text = """
第一行
第二行
"""
```

### 3.4 运算符

| 类别 | 运算符 | 备注 |
| --- | --- | --- |
| 算术 | `+ - * / // % **` | `/` 永远是 float，整除用 `//` |
| 比较 | `== != < > <= >=` | `==` 比值，`is` 比身份 |
| 逻辑 | `and or not` | **不是** `&& || !`，且短路求值 |
| 成员 | `in` / `not in` | `"a" in "abc"`、`3 in [1,2,3]` |
| 身份 | `is` / `is not` | 是否**同一个对象**（比内存地址） |
| 位运算 | `& \| ^ ~ << >>` | 和 Java 一样 |
| 三元 | `a if cond else b` | 顺序和 Java 相反 |
| 海象 | `:=` | 表达式里赋值（3.8+） |

```python
age = 20
print("成年" if age >= 18 else "未成年")

# 链式比较（Java 没有）
x = 5
print(0 < x < 10)        # True，等价于 0 < x and x < 10

# 逻辑运算返回的是操作数本身，不是 bool
print(1 and 2)           # 2
print(0 or "default")    # default   ← 常用作默认值
print(None or "default") # default

# 海象运算符
if (n := len("abc")) > 2:
    print(n)             # 3
```

`and/or` 返回操作数这一点很重要，`config.get("x") or 10` 是 Python 惯用法（注意 `0`、`""` 也会被当成假值）。

### 3.5 输入输出与 f-string

```python
name = input("请输入名字: ")     # 返回 str，永远别忘 int() 转换
age = int(input("年龄: "))

# f-string（3.6+，最推荐）
print(f"{name} 今年 {age} 岁，明年 {age + 1} 岁")
print(f"{3.14159:.2f}")          # 3.14   保留两位
print(f"{1234567:,}")            # 1,234,567  千分位
print(f"{0.25:.1%}")             # 25.0%
print(f"{name!r}")               # '东哥'   调用 repr
print(f"{age:>10}")              # 右对齐宽度 10
print(f"{age:0>5}")              # 00030

# 3.12+ 支持嵌套同名引号和多行
data = {"k": "v"}
print(f"{data["k"]}")            # 3.12 之前这里要写 data['k']
```

其他格式化方式（老代码会见到，新代码别用）：

```python
print("%s 今年 %d 岁" % (name, age))       # % 格式化，Python 2 风格
print("{} 今年 {} 岁".format(name, age))   # str.format
```

**print 的可选参数**：

```python
print("a", "b", sep="-", end="!\n")   # a-b!
```

### 3.6 注释与 docstring

```python
# 单行注释

"""
这是模块/函数/类的 docstring（文档字符串），不是普通注释。
用 __doc__ 能取到，help() 会显示，Sphinx 靠它生成文档。
"""

def add(a: int, b: int) -> int:
    """两数相加。

    Args:
        a: 第一个加数
        b: 第二个加数

    Returns:
        两数之和
    """
    return a + b

print(add.__doc__)
```

Java 的 Javadoc `/** ... */` ≈ Python 的 docstring `"""..."""`。区别：docstring 是**运行时存在的对象**（`func.__doc__`），Javadoc 是编译期抽取的注释。

### 3.7 缩进规则

```python
if True:
    print("4 个空格")     # 推荐：永远是 4 个空格
    if True:
        print("8 个空格")
```

规则：
- 同一代码块缩进必须**完全一致**，混用 Tab 和空格会报 `TabError`。
- 冒号 `:` 结尾的行表示「下面开始一个块」。
- 空行不影响语义（模块级函数之间建议 2 个空行）。
- 没有 `;` 结尾，一行一条语句；真要写两条可以用 `;`，但别这么干。

```python
# 单行 if（简单场景可读性还行）
if x > 0: print("正数")

# 反例：一行塞太多
a = 1; b = 2; print(a + b)
```

> **Java 人注意**：大括号没了，缩进就是语法。IDE 里把「显示空白字符」打开，能立刻看出 Tab 混用。复制网上的代码最容易在这里翻车。

---

## 四、数据结构四件套（重点）

### 4.1 与 Java 集合的对应关系

| Python | Java 对应 | 有序 | 可变 | 重复元素 | 查找复杂度 |
| --- | --- | --- | --- | --- | --- |
| `list` | `ArrayList` | 是 | 是 | 允许 | 索引 O(1)，`in` O(n) |
| `tuple` | 无直接对应（近似 `record` / 不可变 List） | 是 | **否** | 允许 | 索引 O(1) |
| `dict` | `HashMap`（3.7+ 保持插入序） | 是（插入序） | 是 | key 唯一 | O(1) |
| `set` | `HashSet` | **否**（打印顺序不保证） | 是 | 不允许 | O(1) |
| `frozenset` | 不可变 Set | 否 | 否 | 不允许 | O(1)，可做 dict key |

### 4.2 list

```python
nums = [3, 1, 2]
nums.append(4)          # 尾部加     [3,1,2,4]
nums.insert(0, 9)       # 指定位置插  [9,3,1,2,4]
nums.remove(3)          # 删第一个值为 3 的元素
last = nums.pop()       # 弹出尾部（pop(0) 弹头部，O(n)）
nums.sort()             # 原地排序，返回 None！
nums.sort(reverse=True)
nums.reverse()
print(nums.index(2))    # 找下标
print(nums.count(1))    # 计数
nums.extend([7, 8])     # 追加另一个可迭代对象（对比 append 只加一个元素）
```

**`sort()` vs `sorted()` 是最经典的坑**：

```python
a = [3, 1, 2]
b = a.sort()        # a 被排好，b 是 None
c = sorted(a)       # a 不变，c 是新 list
```

Java 的 `Collections.sort(list)` 返回 void，你会自然写成 `list.sort()`，这里没错；但别写 `b = a.sort()`。

**list 是引用**，赋值/传参不复制：

```python
a = [1, 2]
b = a
b.append(3)
print(a)            # [1, 2, 3]

c = a.copy()        # 浅拷贝
d = a[:]            # 浅拷贝（切片）
import copy
e = copy.deepcopy(a)  # 深拷贝
```

### 4.3 tuple：不可变序列

```python
t = (1, 2, 3)
print(t[0], t[-1])      # 1 3
# t[0] = 9              # TypeError

single = (1)            # 这是 int，不是 tuple！
single = (1,)           # 一个元素的 tuple 必须带逗号
empty = ()

a, b = (1, 2)           # 解包
print(t.count(1), t.index(2))
```

用途：
1. **多返回值**（函数 return 多个值其实返回 tuple）。
2. **可哈希**：能当 dict 的 key、set 的元素（list 不行）。
3. 表达「这条记录不该被改」，比 list 更安全。

```python
point = (3, 4)
cache = {(0, 0): "原点", point: "点A"}    # tuple 做 key
```

### 4.4 dict

```python
user = {"name": "东哥", "age": 30}
print(user["name"])              # 东哥
print(user.get("email"))         # None，不报错
print(user.get("email", "无"))    # 无，给默认值
user["email"] = "a@b.com"        # 新增/覆盖
del user["age"]                  # 删除，不存在会 KeyError
print(user.pop("age", None))     # 安全删除
print("name" in user)            # 判断 key 是否存在（不是 value）

for k, v in user.items():
    print(k, v)
print(list(user.keys()), list(user.values()))
user.update({"age": 31, "city": "杭州"})
```

**`d["x"]` 和 `d.get("x")` 的区别**：前者 key 不存在抛 `KeyError`，后者返回 `None`。Java 的 `map.get()` 返回 null，所以 Java 人容易以为 `d["x"]` 也返回 None——**这是最高频的线上 500 来源之一**。

**dict 的 key 必须可哈希**：`int/str/tuple/frozenset` 行，`list/dict/set` 不行。

### 4.5 set

```python
s = {1, 2, 3}            # 注意：空集合是 set()，{} 是空 dict！
s.add(4)
s.discard(2)             # 不存在也不报错（remove 会 KeyError）
print(3 in s)            # O(1)

a = {1, 2, 3}
b = {3, 4}
print(a | b)             # 并集 {1,2,3,4}
print(a & b)             # 交集 {3}
print(a - b)             # 差集 {1,2}
print(a ^ b)             # 对称差 {1,2,4}
print(a.issubset({1,2,3,4}))   # True
```

**去重最快写法**：`list(set(items))`（但顺序丢失）；要保序用 `list(dict.fromkeys(items))`。

```python
items = [3, 1, 3, 2, 1]
print(list(dict.fromkeys(items)))   # [3, 1, 2] 保序去重
```

### 4.6 切片（Java 没有，重点）

语法：`seq[start:stop:step]`，**左闭右开**，省略即到头。

```python
a = [0, 1, 2, 3, 4, 5]
print(a[1:4])      # [1, 2, 3]      下标 1,2,3
print(a[:3])       # [0, 1, 2]
print(a[3:])       # [3, 4, 5]
print(a[-2:])      # [4, 5]         最后两个
print(a[::2])      # [0, 2, 4]      隔一个取一个
print(a[::-1])     # [5,4,3,2,1,0]  反转（最常用技巧）
print(a[1:-1])     # [1,2,3,4]      掐头去尾
print(a[10:])      # []             越界不报错
```

切片对 `str`、`list`、`tuple`、`bytes` 都通用：

```python
s = "abcdef"
print(s[::-1])         # fedcba
print(s[2:5])          # cde
```

**切片是浅拷贝**：`b = a[:]` 得到新 list，但内部元素还是同一批对象。

步长为负时，start 默认是末尾、stop 默认是开头：

```python
print(a[::-1])         # 全反转
print(a[4:1:-1])       # [4, 3, 2]
```

### 4.7 推导式（重点）

**列表推导式**：`[表达式 for 变量 in 可迭代 if 条件]`

```python
nums = [1, 2, 3, 4, 5]

squares = [n * n for n in nums]                 # [1,4,9,16,25]
evens = [n for n in nums if n % 2 == 0]         # [2,4]
pairs = [(x, y) for x in range(2) for y in range(2)]
# [(0,0),(0,1),(1,0),(1,1)]  嵌套循环，外层在前

# 等价 Java：
# List<Integer> squares = nums.stream().map(n -> n*n).collect(toList());
# List<Integer> evens = nums.stream().filter(n -> n%2==0).collect(toList());
```

**字典推导式**：

```python
d = {n: n * n for n in range(5)}          # {0:0, 1:1, 2:4, 3:9, 4:16}
flipped = {v: k for k, v in d.items()}    # 键值互换
```

**集合推导式**：

```python
s = {n % 3 for n in range(10)}            # {0, 1, 2}
```

**生成器表达式**：`(表达式 for ...)`，惰性求值，不占内存（详见第八章）。

```python
gen = (n * n for n in range(10**8))       # 瞬间创建，不占 800MB
print(sum(gen))                            # 边算边加
```

**推导式的边界**：不要塞复杂逻辑，超过一个 `for` + 一个 `if` 就该改写成普通循环。副作用（print、append 到外部）不要写在推导式里——违背「表达式」语义。

### 4.8 解包与 `*args` / `**kwargs`

```python
# 序列解包
a, b, c = [1, 2, 3]
first, *rest = [1, 2, 3, 4]     # first=1, rest=[2,3,4]
head, *mid, tail = [1,2,3,4,5]  # head=1, mid=[2,3,4], tail=5

# 交换变量（Java 要临时变量）
x, y = 1, 2
x, y = y, x

# 星号解包进函数调用
def add(a, b, c):
    return a + b + c

args = [1, 2, 3]
print(add(*args))               # 等价 add(1,2,3)
kwargs = {"a": 1, "b": 2, "c": 3}
print(add(**kwargs))            # 等价 add(a=1,b=2,c=3)

# 合并
merged = [*[1, 2], *[3, 4]]     # [1,2,3,4]
d1 = {"a": 1}; d2 = {"b": 2}
print({**d1, **d2})             # {'a':1,'b':2}，后者覆盖前者
```

函数定义里的 `*args/**kwargs` 见第六章。

**常见坑：dict 解包时重复 key 后者覆盖，且不报错**：

```python
print({**{"a": 1}, **{"a": 2}})   # {'a': 2}
```

> **Java 人注意**：`list` 就是 `ArrayList`，`dict` 就是 `HashMap`，放心用。真正要改肌肉记忆的是三件事：① `dict` 用 `[]` 取值缺失会抛异常；② `sort()` 原地改且返回 None；③ 切片 `[a:b]` 不包含 b。
---

## 五、流程控制

### 5.1 if / elif / else

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:          # 不是 else if
    grade = "B"
elif score >= 60:
    grade = "C"
else:
    grade = "D"
print(grade)               # B
```

Python 没有 `switch`（3.10 起有 `match`，见 5.7）。条件不需要括号，但可以加。

**真值判断**（重要）：以下值在 `if` 里都是假：

```python
# False, None, 0, 0.0, "", [], {}, set(), tuple()
if not []:
    print("空列表是假的")

# 惯用法：判空
items = []
if not items:
    print("空")

# 坑：0 和 "" 也会被判成假
count = 0
print(count or 10)      # 10  ← 想判断有没有值，结果 0 被换掉了
```

所以「判断是否为 None」要用 `is None`，不要用 `if not x`：

```python
x = 0
if x is None:      # 正确：只判断 None
    ...
if not x:          # 错误语义：0 也会进来
    ...
```

### 5.2 for-in（不是 for(int i)）

Python 的 `for` 是**遍历可迭代对象**，没有三段式：

```python
# Java:  for (int i = 0; i < 5; i++) System.out.println(i);
for i in range(5):
    print(i)               # 0 1 2 3 4

fruits = ["apple", "banana"]
for f in fruits:
    print(f)

for ch in "abc":
    print(ch)              # a b c

for k, v in {"a": 1}.items():
    print(k, v)
```

要下标就用 `enumerate`，不要 `for i in range(len(x))`：

```python
fruits = ["a", "b"]
for i, f in enumerate(fruits):          # 默认从 0
    print(i, f)
for i, f in enumerate(fruits, start=1): # 从 1
    print(i, f)
```

### 5.3 while

```python
n = 3
while n > 0:
    print(n)
    n -= 1          # 没有 n-- / ++n，只能 -= 1
```

Python **没有** `++` / `--` 运算符。写 `n++` 是语法错误（`n++` 会被解析成 `n + (+1)`？不，是 SyntaxError）。

### 5.4 range

```python
range(5)          # 0,1,2,3,4
range(2, 5)       # 2,3,4
range(0, 10, 2)   # 0,2,4,6,8
range(10, 0, -2)  # 10,8,6,4,2
len(range(5))     # 5
list(range(3))    # [0,1,2]
```

`range` 是**惰性对象**，不占内存，`range(10**9)` 瞬间创建。它不支持切片赋值，但支持切片读取。

### 5.5 zip：并行遍历

```python
names = ["东哥", "小明"]
ages = [30, 25]
for name, age in zip(names, ages):
    print(name, age)

# 长度不同时以短的为准
print(list(zip([1, 2, 3], "ab")))     # [(1,'a'), (2,'b')]

# 想以长的为准
from itertools import zip_longest
print(list(zip_longest([1, 2], "ab", fillvalue=0)))

# 经典：转置矩阵
matrix = [[1, 2, 3], [4, 5, 6]]
print([list(row) for row in zip(*matrix)])   # [[1,4],[2,5],[3,6]]

# 构建 dict
keys = ["a", "b"]
vals = [1, 2]
print(dict(zip(keys, vals)))          # {'a': 1, 'b': 2}
```

### 5.6 break / continue / for-else（Python 独有）

```python
for n in [1, 3, 5, 8]:
    if n % 2 == 0:
        print("找到偶数", n)
        break
else:
    print("没找到偶数")      # 循环正常跑完（没 break）才执行
```

`for-else` 的 else 在**没有 break** 时执行。Java 里得用个 flag 变量，Python 直接省掉。同理 `while-else`。

**典型用途**：查找失败提示。

```python
def find_user(users, uid):
    for u in users:
        if u["id"] == uid:
            return u
    else:
        raise LookupError(f"用户 {uid} 不存在")
```

### 5.7 match / case（3.10+，比 switch 强）

```python
def handle(cmd):
    match cmd:
        case "start":
            return "启动"
        case "stop" | "halt":        # 多个值
            return "停止"
        case ["go", direction]:      # 解构 list
            return f"向 {direction} 走"
        case {"type": "move", "x": x, "y": y}:   # 解构 dict
            return f"移动到 {x},{y}"
        case int() | float() as num: # 类型匹配 + 绑定
            return f"数字 {num}"
        case _:
            return "未知"

print(handle(["go", "north"]))       # 向 north 走
print(handle({"type": "move", "x": 1, "y": 2}))  # 移动到 1,2
```

注意：`case` 里的变量是**捕获**不是比较，`case SOME_CONST:` 会把任何值绑定到 `SOME_CONST`，要比较常量得写 `case Color.RED:`（点号形式才当值用）。这个坑先记住结论即可。

### 5.8 with 上下文管理器（vs try-with-resources）

```python
# Java:
# try (BufferedReader br = new BufferedReader(new FileReader("a.txt"))) {
#     System.out.println(br.readLine());
# }

# Python:
with open("a.txt", encoding="utf-8") as f:
    print(f.readline())
# 离开 with 自动关闭，异常也会关
```

`with` 靠两个魔术方法：`__enter__`（进入，返回值给 `as`）和 `__exit__`（退出，负责清理）。

```python
class Timer:
    def __enter__(self):
        import time
        self.t0 = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc, tb):
        import time
        print(f"耗时 {time.perf_counter() - self.t0:.4f}s")
        return False        # False = 不吞异常；True = 吞掉

with Timer():
    sum(range(10**6))
```

**一次开多个**：

```python
with open("in.txt", encoding="utf-8") as fin, open("out.txt", "w", encoding="utf-8") as fout:
    fout.write(fin.read())
```

`contextlib.contextmanager` 可以用生成器写上下文管理器（第九章讲完生成器回来看）：

```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print(f"<{name}>")
    yield
    print(f"</{name}>")

with tag("div"):
    print("内容")
```

> **Java 人注意**：`for` 只有 for-each 语义，没有三段式；想按下标遍历用 `enumerate`，想并行遍历用 `zip`。`with` 就是 try-with-resources，但没有「必须实现 AutoCloseable」的编译期约束——忘记 `with` 打开文件不会报错，只会泄漏句柄。

---

## 六、函数

### 6.1 定义与调用

```python
def greet(name: str = "世界") -> str:
    return f"你好，{name}"

print(greet())
print(greet("东哥"))
print(greet(name="东哥"))     # 关键字参数
```

- 没有 `throws` 声明，异常随时可能抛。
- 返回类型注解 `-> str` 只是提示。
- 没有 `void`，不写 `return` 就返回 `None`。
- 函数是**对象**，可以赋值、传参、返回（这是装饰器的基础）。

```python
f = greet
print(f("东哥"))          # 函数可以赋值给变量
print(type(greet))        # <class 'function'>
```

### 6.2 参数的五种形态

```python
def demo(a, b=2, *args, c, d=4, **kwargs):
    print(a, b, args, c, d, kwargs)

demo(1, 3, 5, 6, c=7, e=8)
# 1 3 (5, 6) 7 4 {'e': 8}
```

| 形态 | 写法 | 说明 |
| --- | --- | --- |
| 位置参数 | `a` | 必传 |
| 默认参数 | `b=2` | 可省 |
| 可变位置 | `*args` | 收集成 tuple |
| 仅关键字 | `c`（在 `*args` 后） | 必须写 `c=` |
| 可变关键字 | `**kwargs` | 收集成 dict |

单独一个 `*` 可以强制后面的参数必须用关键字传：

```python
def create(name, *, age, city="杭州"):
    ...

create("东哥", age=30)          # 对
# create("东哥", 30)            # TypeError
```

### 6.3 默认参数陷阱（必讲，笔试高频）

```python
def add_item(item, bucket=[]):      # 错！
    bucket.append(item)
    return bucket

print(add_item(1))    # [1]
print(add_item(2))    # [1, 2]   ← 不是 [2]！
```

原因：默认值在**函数定义时求值一次**，之后所有调用共享同一个 list 对象。

正确写法：

```python
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

同理 `def f(d={})`、`def f(s=set())` 都错。**默认值只能用不可变对象**（`None`、数字、字符串、tuple、`frozenset`）。

### 6.4 多返回值（本质是 tuple）

```python
def divmod2(a, b):
    return a // b, a % b        # 返回 tuple

q, r = divmod2(10, 3)           # 解包
print(q, r)                     # 3 1

result = divmod2(10, 3)
print(result)                   # (3, 1)
print(result[0])
```

Java 要造个 DTO 或 `Map.Entry`，Python 直接返回 tuple。

### 6.5 作用域 LEGB

```
L (Local)     → 函数内部
E (Enclosing) → 外层函数（闭包）
G (Global)    → 模块级
B (Builtin)   → 内置（print、len）
```

查找顺序 L → E → G → B。

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        # x = "local"      # 有这句就是 local
        print(x)           # 没这句，找到 enclosing
    inner()

outer()                    # enclosing
```

**修改外层变量要声明**：

```python
count = 0

def inc():
    global count      # 没有这句会 UnboundLocalError
    count += 1

def make_counter():
    n = 0
    def counter():
        nonlocal n    # 改外层函数的变量用 nonlocal
        n += 1
        return n
    return counter
```

**经典坑**：函数里只要对某名字**赋过值**，整个函数内它都是局部变量，读也会报错：

```python
x = 1
def f():
    print(x)     # UnboundLocalError
    x = 2        # 因为这行，x 被判定为局部
```

### 6.6 闭包

内层函数记住外层函数的变量，外层返回后变量依然存活。

```python
def multiplier(factor):
    def mul(x):
        return x * factor     # factor 来自外层
    return mul

double = multiplier(2)
triple = multiplier(3)
print(double(5), triple(5))   # 10 15
```

对应 Java 的 lambda 捕获 effectively final 变量，但 Python 捕获的是**变量本身**（晚绑定，见第十六章）。

### 6.7 lambda

只能写**单个表达式**，不能有语句：

```python
square = lambda x: x * x
print(square(4))              # 16

add = lambda a, b=1: a + b

# 典型用途：排序 key
users = [{"name": "b", "age": 30}, {"name": "a", "age": 25}]
users.sort(key=lambda u: u["age"])
print(users)
```

Java 的 lambda 也差不多，但 Java 的能写块 `{}`，Python 的不能——复杂逻辑请用 `def`。

### 6.8 内置高阶函数

```python
nums = [1, 2, 3, 4]

# map：映射
print(list(map(lambda x: x * 2, nums)))          # [2,4,6,8]
print([x * 2 for x in nums])                     # 推导式更 Pythonic

# filter：过滤
print(list(filter(lambda x: x % 2 == 0, nums)))  # [2,4]
print([x for x in nums if x % 2 == 0])

# sorted：排序（返回新 list）
print(sorted(nums, reverse=True))
words = ["bb", "a", "ccc"]
print(sorted(words, key=len))                    # ['a','bb','ccc']
print(sorted(words, key=lambda w: (len(w), w)))  # 多级排序

# reduce：归约（3.x 移到 functools）
from functools import reduce
print(reduce(lambda a, b: a + b, nums, 0))       # 10

# any / all
print(any(x > 3 for x in nums))     # True
print(all(x > 0 for x in nums))     # True

# max/min 带 key
print(max(users, key=lambda u: u["age"]))
```

> **Java 人注意**：Python 的 `def` 就是方法，`self` 要自己写（见第七章）；默认参数在定义时求值，**可变默认值是真实 bug 源头**；`lambda` 只能一个表达式，别硬塞。

---

## 七、面向对象（重点）

### 7.1 最小类

```python
class User:
    species = "human"                 # 类属性，所有实例共享

    def __init__(self, name: str, age: int = 0):
        self.name = name              # 实例属性
        self.age = age

    def greet(self) -> str:           # 实例方法，self 必须显式写
        return f"我是 {self.name}"

u = User("东哥", 30)
print(u.greet())                      # 我是 东哥
print(u.species, User.species)        # human human
print(u.__dict__)                     # {'name': '东哥', 'age': 30}
```

### 7.2 为什么 self 要显式写

Python 的方法本质是**普通函数**，存在类里；通过实例调用时，实例被自动塞进第一个参数：

```python
print(User.greet)        # <function User.greet at 0x...>  未绑定
print(u.greet)           # <bound method User.greet of ...> 已绑定 u
print(u.greet())         # 等价 User.greet(u)
```

Java 的 `this` 是编译器隐式注入的；Python 没有编译器做这事，所以**第一个参数必须手写**，名字约定叫 `self`（其实叫啥都行，但别乱来）。

```python
class Weird:
    def method(this):        # 能跑，但没人这么写
        return this

print(Weird().method())
```

### 7.3 三种方法

```python
class Temperature:
    unit = "C"

    def __init__(self, value):
        self.value = value

    def show(self):                      # 实例方法：能访问实例和类
        return f"{self.value}{self.unit}"

    @classmethod
    def from_fahrenheit(cls, f):         # 类方法：第一个参数是类，常用于替代构造器
        return cls((f - 32) * 5 / 9)

    @staticmethod
    def is_freezing(c):                  # 静态方法：不碰 self/cls，就是放类里的函数
        return c <= 0

t = Temperature.from_fahrenheit(212)
print(t.show())                          # 100.0C
print(Temperature.is_freezing(-1))       # True
```

| 类型 | 第一个参数 | 能访问 | 用途 |
| --- | --- | --- | --- |
| 实例方法 | `self` | 实例 + 类 | 绝大多数 |
| 类方法 | `cls` | 类（含子类） | 工厂方法、读配置 |
| 静态方法 | 无 | 都不能 | 工具函数归类 |

### 7.4 继承与 super

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)        # 必须手动调父类构造
        self.breed = breed

    def speak(self):
        return f"{self.name}: 汪汪"

d = Dog("旺财", "柴犬")
print(d.speak())                       # 旺财: 汪汪
print(isinstance(d, Animal))           # True
print(issubclass(Dog, Animal))         # True
```

Java 的 `super()` 不写也会隐式调无参构造；Python **不写就完全不调**，父类属性不会初始化。

### 7.5 多继承与 MRO

```python
class A:
    def who(self): return "A"

class B(A):
    def who(self): return "B"

class C(A):
    def who(self): return "C"

class D(B, C):
    pass

print(D().who())          # B
print(D.__mro__)          # (D, B, C, A, object)
```

MRO 用 **C3 线性化**：保证每个类只出现一次、子类在父类前、声明顺序优先。`super()` 不是「调父类」，而是「调 MRO 里的下一个」——这是多继承能协作的基础。

```python
class Base:
    def __init__(self):
        print("Base")
        super().__init__()

class Left(Base):
    def __init__(self):
        print("Left")
        super().__init__()

class Right(Base):
    def __init__(self):
        print("Right")
        super().__init__()

class Diamond(Left, Right):
    def __init__(self):
        print("Diamond")
        super().__init__()

Diamond()
# Diamond → Left → Right → Base，Base 只执行一次
```

Java 是单继承 + 接口默认方法，Python 直接多继承，但**工程上建议最多一个实现父类 + 若干 mixin**，否则 MRO 调试很痛苦。

### 7.6 魔术方法（dunder）

| 魔术方法 | 触发时机 | Java 对应 |
| --- | --- | --- |
| `__init__` | 构造 | 构造器 |
| `__str__` | `str(x)`、`print(x)`、f-string | `toString()` |
| `__repr__` | `repr(x)`、交互式直接回车 | 无（调试用） |
| `__eq__` | `==` | `equals()` |
| `__hash__` | `hash(x)`、放进 set/dict | `hashCode()` |
| `__len__` | `len(x)` | `size()` |
| `__iter__` | `for x in obj` | `iterator()` |
| `__next__` | `next(it)` | `hasNext()/next()` 合并 |
| `__call__` | `obj()` | 无（函数对象） |
| `__enter__/__exit__` | `with` | `AutoCloseable` |
| `__getitem__` | `obj[k]` | `get(k)` |
| `__contains__` | `x in obj` | `contains()` |
| `__add__` | `+` | 无运算符重载 |
| `__lt__` 等 | `<`、排序 | `Comparable` |

```python
class Money:
    def __init__(self, amount, currency="CNY"):
        self.amount = amount
        self.currency = currency

    def __str__(self):
        return f"{self.amount} {self.currency}"

    def __repr__(self):
        return f"Money({self.amount!r}, {self.currency!r})"

    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return (self.amount, self.currency) == (other.amount, other.currency)

    def __hash__(self):
        return hash((self.amount, self.currency))

    def __add__(self, other):
        if self.currency != other.currency:
            raise ValueError("币种不同")
        return Money(self.amount + other.amount, self.currency)

    def __len__(self):
        return len(str(self.amount))

m = Money(10) + Money(5)
print(m)                # 15 CNY      ← __str__
print(repr(m))          # Money(15, 'CNY')
print(m == Money(15))   # True
print(len(m))           # 2
print({m: "钱包"})       # 能做 dict key（有 __hash__）
```

**`__str__` vs `__repr__`**：`__str__` 给人看（print），`__repr__` 给开发者看（调试、容器打印）。只定义 `__repr__` 时 `str()` 会退化用它；只定义 `__str__` 时容器里打印还是难看的默认地址。**两个都写，或至少写 `__repr__`**。

**定义了 `__eq__` 不定义 `__hash__`，对象就不可哈希了**（Python 会把 `__hash__` 置 None），放进 set 会 `TypeError`。

### 7.7 迭代相关魔术方法

```python
class Countdown:
    def __init__(self, start):
        self.start = start

    def __iter__(self):
        n = self.start
        while n > 0:
            yield n
            n -= 1

    def __getitem__(self, i):
        return self.start - i

    def __contains__(self, v):
        return 0 < v <= self.start

for x in Countdown(3):
    print(x)              # 3 2 1
print(Countdown(3)[0])    # 3
print(2 in Countdown(3))  # True
```

### 7.8 property

把方法伪装成属性，做读写控制：

```python
class Person:
    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if not 0 <= value <= 150:
            raise ValueError("年龄不合法")
        self._age = value

    @property
    def is_adult(self):          # 只读派生属性
        return self._age >= 18

p = Person(30)
print(p.age)          # 30     不带括号
p.age = 40
print(p.is_adult)     # True
# p.age = 200         # ValueError
# p.is_adult = True   # AttributeError: can't set attribute
```

Java 里靠 `getAge()/setAge()`，Python 用 `@property` 让调用方写 `p.age`。这也是为什么 Python 代码里看不到 getter——**先写裸属性，需要校验时再升级成 property，调用方不用改**。

### 7.9 没有真正的 private

```python
class Account:
    def __init__(self):
        self.public = 1
        self._protected = 2      # 约定：别碰（实际能碰）
        self.__private = 3       # 名字改写，不是真私有

a = Account()
print(a._protected)          # 2，能访问，只是「说好了别碰」
print(a.__private)           # AttributeError
print(a._Account__private)   # 3  ← name mangling 后能访问
print(a.__dict__)            # {'public': 1, '_protected': 2, '_Account__private': 3}
```

规则：
- `_name`：**约定**内部使用，`from module import *` 不会导出它。
- `__name`：编译期改写成 `_类名__name`，防子类意外覆盖，**不是安全机制**。
- `__name__`（前后双下划线）：系统保留，别自创。
- 真正的封装靠**模块边界 + 文档 + code review**，语言层面不拦你。

### 7.10 dataclass（省掉样板代码）

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: int
    y: int = 0
    tags: list[str] = field(default_factory=list)   # 可变默认值必须用 factory

p = Point(1, 2)
print(p)                       # Point(x=1, y=2, tags=[])
print(p == Point(1, 2))        # True，自动生成 __eq__
p.tags.append("a")

@dataclass(frozen=True)        # 不可变 + 可哈希，可做 dict key
class Config:
    host: str = "localhost"
    port: int = 8000

@dataclass(slots=True)         # 3.10+，省内存、防手滑加属性
class Slim:
    a: int

print(Config())
```

自动生成：`__init__`、`__repr__`、`__eq__`。`order=True` 还会生成比较方法。对应 Java 14 的 `record`，但 Python 的 dataclass 可变、可继承、可加方法。

**注意**：`@dataclass` 不校验类型，`Point("a", "b")` 照样构造成功。要校验用 pydantic（FastAPI 用的就是它）。

### 7.11 抽象基类 ABC

```python
from abc import ABC, abstractmethod

class Repository(ABC):
    @abstractmethod
    def get(self, key: str) -> dict:
        ...

    @abstractmethod
    def save(self, key: str, value: dict) -> None:
        ...

    def exists(self, key: str) -> bool:      # 普通方法可以有实现
        return self.get(key) is not None

class MemoryRepo(Repository):
    def __init__(self):
        self.data = {}

    def get(self, key):
        return self.data.get(key)

    def save(self, key, value):
        self.data[key] = value

# Repository()          # TypeError: Can't instantiate abstract class
r = MemoryRepo()
r.save("a", {"x": 1})
print(r.exists("a"))    # True
```

对应 Java 的 `abstract class` + `interface`。**但 Python 里不继承 ABC 也能跑**（鸭子类型），ABC 的价值是「提前报错 + 表达意图」。

### 7.12 `__slots__`（可选，省内存）

```python
class User:
    __slots__ = ("name", "age")     # 禁止动态加属性，省 __dict__
    def __init__(self, name, age):
        self.name = name
        self.age = age

u = User("a", 1)
# u.email = "x"     # AttributeError
```

百万级对象时能省 30%~50% 内存。普通业务代码用 `@dataclass(slots=True)` 即可。

> **Java 人注意**：`self` 必须写；`super().__init__()` 必须手动调；没有 `private`，`_`/`__` 只是约定；`==` 默认比身份，要比值必须自己写 `__eq__`（dataclass 帮你写）。

---

## 八、迭代器与生成器（重点）

### 8.1 三个概念的区别

| 概念 | 定义 | 例子 | 能否重复遍历 |
| --- | --- | --- | --- |
| 可迭代对象 Iterable | 实现了 `__iter__`，能放进 `for` | `list`、`str`、`dict`、`range` | 能（每次 `iter()` 拿新迭代器） |
| 迭代器 Iterator | 实现了 `__iter__` + `__next__`，有状态 | `iter([1,2])`、文件对象 | **不能**，耗尽就空 |
| 生成器 Generator | 用 `yield` 或生成器表达式造出来的迭代器 | `def g(): yield 1` | **不能** |

```python
nums = [1, 2, 3]        # 可迭代对象
it = iter(nums)         # 迭代器
print(next(it))         # 1
print(next(it))         # 2
print(next(it))         # 3
# print(next(it))       # StopIteration

for x in nums:          # for 内部自动调 iter() + next()
    print(x)

# 迭代器只能走一次
it = iter(nums)
print(list(it))         # [1,2,3]
print(list(it))         # []  已耗尽
```

`for` 的本质：

```python
it = iter(obj)
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    # 循环体
```

### 8.2 yield 执行流程

```python
def gen():
    print("A")
    x = yield 1
    print(f"收到 {x}")
    yield 2
    print("结束")

g = gen()
print("创建完，还没执行")
print(next(g))       # 打印 A，返回 1
print(next(g))       # 打印 收到 None，返回 2
# next(g)            # 打印 结束，抛 StopIteration
```

执行流程（关键：**遇到 yield 就暂停并交出控制权，下次 next 从暂停处继续**）：

```
调用 gen()           → 只创建生成器对象，函数体一行都没跑
   │
next(g) ────────────► 开始执行
   │                  print("A")
   │                  x = yield 1  ── 暂停！把 1 交给调用方
   ▼                                   （x 还没赋值）
调用方拿到 1
   │
next(g) ────────────► 从 yield 1 处恢复
   │                  x = None（next 传的是 None）
   │                  print("收到 None")
   │                  yield 2  ── 暂停，交出 2
   ▼
调用方拿到 2
   │
next(g) ────────────► 恢复，print("结束")
                     函数返回 → 抛 StopIteration
```

`send` 可以给 yield 表达式传值：

```python
def echo():
    while True:
        received = yield
        print("收到:", received)

e = echo()
next(e)          # 预热到第一个 yield
e.send("hello")  # 收到: hello
e.send("world")
```

实际业务里 `send` 很少用，知道有这回事即可。

### 8.3 生成器表达式

```python
# 列表推导式：立刻算完，占内存
squares_list = [x * x for x in range(10**7)]     # 约 400MB

# 生成器表达式：惰性，几乎不占内存
squares_gen = (x * x for x in range(10**7))      # 几百字节

print(next(squares_gen))     # 0
print(sum(squares_gen))      # 边算边加

# 函数调用可省略一层括号
print(sum(x * x for x in range(10)))
```

### 8.4 为什么省内存

```
列表推导式：
┌──────────────────────────────────────┐
│ [0, 1, 4, 9, 16, ...  1000万个元素]  │  全部在内存里
└──────────────────────────────────────┘

生成器：
┌──────────────┐
│ 当前值 + 状态 │  →  next() 时现算一个，算完就丢
└──────────────┘
```

生成器只保存「算到哪了」的栈帧，不保存结果集。10 亿行日志用生成器能跑，用 list 直接 OOM。

### 8.5 实战：分批读大文件

```python
def read_in_chunks(path, size=1024 * 1024):
    """按字节块读，适合超大文件。"""
    with open(path, "rb") as f:
        while chunk := f.read(size):
            yield chunk

def read_lines_batched(path, batch_size=1000):
    """按行分批，适合导入数据库。"""
    batch = []
    with open(path, encoding="utf-8") as f:
        for line in f:                 # 文件对象本身就是迭代器，逐行读不占内存
            batch.append(line.rstrip("\n"))
            if len(batch) >= batch_size:
                yield batch
                batch = []
        if batch:
            yield batch

for batch in read_lines_batched("big.log", 2):
    print(batch)
```

**文件对象逐行迭代**是 Python 最实用的特性之一：`for line in f` 不会把整个文件读进内存，Java 里得套 `BufferedReader`。

### 8.6 无限序列与流水线

```python
def fib():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

from itertools import islice
print(list(islice(fib(), 10)))    # [0,1,1,2,3,5,8,13,21,34]

# 生成器流水线：每级都惰性
lines = (line.strip() for line in open("a.txt", encoding="utf-8"))
non_empty = (l for l in lines if l)
lengths = (len(l) for l in non_empty)
print(sum(lengths))
```

### 8.7 生成器的注意事项

1. **只能遍历一次**，第二次是空的。需要多次遍历就 `list()` 存下来（但就失去省内存的意义）。
2. **不要在生成器里做必须执行完的清理**，中途 `break` 会触发 `GeneratorExit`，`with` 里的清理会跑（生成器被 GC 时也会 close）。
3. 调试时看不到内容，`print(gen)` 只显示 `<generator object ...>`，要看内容得 `list(gen)`（小数据才行）。

> **Java 人注意**：Java 的 `Stream` 也是惰性的，但 Stream 是「一次性管道 + 终止操作触发」；Python 生成器是**函数暂停/恢复**，可以在任意 `yield` 处停住，写起来更像「可中断的函数」。`yield` 不是 `return`，函数没结束。

---

## 九、装饰器（重点）

### 9.1 函数是一等公民

```python
def hello():
    return "hi"

f = hello                 # 赋值
print(f())                # 调用

def call_twice(fn):       # 当参数
    return fn() + fn()

print(call_twice(hello))  # hihi

def make_greeter(word):   # 当返回值
    def greet(name):
        return f"{word}, {name}"
    return greet

print(make_greeter("你好")("东哥"))
```

Java 的方法不能这样传（只能传方法引用给函数式接口），Python 的函数就是普通对象。

### 9.2 闭包实现装饰器

需求：在每个函数执行前后打日志。

```python
def log_calls(fn):
    def wrapper(*args, **kwargs):
        print(f"→ 调用 {fn.__name__}，参数 {args} {kwargs}")
        result = fn(*args, **kwargs)
        print(f"← {fn.__name__} 返回 {result}")
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b

# 等价于：add = log_calls(add)
print(add(1, 2))
```

输出：

```
→ 调用 add，参数 (1, 2) {}
← add 返回 3
3
```

这就是装饰器的全部本质：**接收函数，返回新函数**。`@` 只是语法糖。

调用链：

```
add(1,2)
  └─► wrapper(1,2)
        ├─ print 进入日志
        ├─ fn(1,2)  ← 原 add
        └─ print 退出日志
```

### 9.3 `@wraps`：别把原函数信息弄丢

```python
import functools

def log_calls(fn):
    @functools.wraps(fn)          # 复制 __name__/__doc__/__module__
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@log_calls
def add(a, b):
    """两数相加"""
    return a + b

print(add.__name__)     # 不加 wraps 是 "wrapper"，加了才是 "add"
print(add.__doc__)      # 两数相加
```

不加 `@wraps` 的后果：日志里全是 `wrapper`，FastAPI 靠函数签名生成文档时也会错乱。**写装饰器必加 `@functools.wraps`**。

### 9.4 带参数的装饰器（三层）

```python
import functools

def retry(times=3, delay=0.5):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            import time
            last = None
            for i in range(times):
                try:
                    return fn(*args, **kwargs)
                except Exception as e:
                    last = e
                    print(f"第 {i+1} 次失败: {e}")
                    if i < times - 1:
                        time.sleep(delay)
            raise last
        return wrapper
    return decorator

@retry(times=2, delay=0)
def flaky():
    raise ValueError("boom")

# flaky()  # 打印两次失败后抛 ValueError
```

记忆：`@retry(times=2)` 先执行 `retry(times=2)` 得到 `decorator`，再 `decorator(flaky)`。**三层结构 = 最外层收装饰器参数**。

### 9.5 类装饰器

```python
class CountCalls:
    def __init__(self, fn):
        self.fn = fn
        self.count = 0
        functools.update_wrapper(self, fn)

    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"{self.fn.__name__} 第 {self.count} 次调用")
        return self.fn(*args, **kwargs)

@CountCalls
def say(name):
    print("hello", name)

say("a")
say("b")
print(say.count)      # 2
```

类装饰器适合需要**保存状态**的场景（计数、缓存）。函数装饰器用闭包存状态也行，但类更直观。

### 9.6 实战四件套

**计时**：

```python
import time, functools

def timer(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        t0 = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(f"{fn.__name__} 耗时 {time.perf_counter()-t0:.3f}s")
    return wrapper
```

**重试**：见 9.4。

**日志**：

```python
import logging

def logged(fn):
    @functools.wraps(fn)
    def wrapper(*args, **kwargs):
        logging.info("调用 %s", fn.__name__)
        return fn(*args, **kwargs)
    return wrapper
```

**缓存**（标准库直接给）：

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)

print(fib(30))          # 瞬间出结果
print(fib.cache_info()) # hits/misses

# 3.9+ 无长度限制版本
from functools import cache

@cache
def slow(x):
    return x * 2
```

**多个装饰器叠加**（下近上远）：

```python
@timer
@logged
def work():
    ...

# 等价 work = timer(logged(work))
# 执行顺序：timer 的外壳 → logged 的外壳 → 原函数
```

### 9.7 对比 Java 注解 + AOP（必须讲清）

| 维度 | Java 注解 + AOP | Python 装饰器 |
| --- | --- | --- |
| 本质 | 注解只是**元数据**，本身不做事 | 装饰器是**函数**，运行时真的包裹原函数 |
| 生效方式 | 需要 Spring 扫描 + 动态代理/CGLIB 织入 | 定义时立刻执行 `f = deco(f)`，无容器 |
| 作用对象 | 方法/类/字段/参数 | 函数/类（不能直接装饰语句） |
| 能否改参数 | 通过 `ProceedingJoinPoint.proceed(args)` | 直接改 `*args/**kwargs` 再调 |
| 运行开销 | 代理调用 + 反射，较重 | 一次额外函数调用，很轻 |
| 依赖 | 需要 Spring 容器 / AspectJ | 零依赖，纯语言特性 |
| 顺序控制 | `@Order` / 切点优先级 | 叠加顺序即包装顺序 |
| 典型用途 | `@Transactional`、`@Cacheable`、`@Log` | 计时、重试、缓存、鉴权、路由注册 |

**关键差异一句话**：Java 的 `@Transactional` 能生效，是因为 Spring 在启动时给 Bean 生成了代理对象；如果自己 `new` 一个对象，注解完全不生效。Python 的 `@deco` 在**定义那一刻**就把函数换掉了，没有「容器」这一层，所以永远生效——也因此没法像 Spring 那样按配置开关。

```python
# Java 思维对照：这相当于手写一个 AOP 代理，但语法只要一个 @
def require_admin(fn):
    @functools.wraps(fn)
    def wrapper(user, *args, **kwargs):
        if not user.get("is_admin"):
            raise PermissionError("需要管理员")
        return fn(user, *args, **kwargs)
    return wrapper
```

FastAPI 的 `@app.get("/")` 就是装饰器：它把函数注册进路由表并原样返回（见 010 文档）。LangChain 的 `@tool` 同理，把函数包装成工具描述。

> **Java 人注意**：装饰器不是注解，是「函数套函数」。`@app.get()` 这类带括号的，是「先调工厂、再用返回的装饰器包函数」。看到 `@xxx` 别去源码里找扫描器，直接看 `xxx` 函数返回了什么。
---

## 十、异常处理

### 10.1 基本结构

```python
try:
    n = int("abc")
except ValueError as e:
    print("转换失败:", e)
else:
    print("没出异常才执行:", n)
finally:
    print("无论如何都执行")
```

| 块 | 执行条件 |
| --- | --- |
| `try` | 总是 |
| `except` | 匹配到异常才执行，可写多个 |
| `else` | **没有异常**时执行（放「成功后的后续逻辑」，避免被 try 包住） |
| `finally` | 总是执行，即使 `return` / `raise` |

### 10.2 多个 except 与合并捕获

```python
try:
    data = {}
    value = data["missing"]
except (KeyError, IndexError) as e:     # 多个类型用元组
    print("key 或下标错误:", e)
except TypeError:
    print("类型错误")
except Exception as e:                  # 兜底（放在最后）
    print("未知错误:", type(e).__name__, e)
```

**顺序有讲究**：子类异常必须写在父类前面，否则永远匹配不到。

```python
try:
    pass
except Exception:      # 反例：这条放最前
    ...
except KeyError:       # 永远轮不到（已被上面的 Exception 截走）
    ...
```

### 10.3 异常层级

```
BaseException
├── SystemExit              # sys.exit()
├── KeyboardInterrupt       # Ctrl+C
├── GeneratorExit
└── Exception               # ← 业务异常都在这一支
    ├── ArithmeticError
    │   └── ZeroDivisionError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── ValueError
    ├── TypeError
    ├── AttributeError
    ├── NameError
    ├── OSError                  # IOError 是它的别名
    │   ├── FileNotFoundError
    │   ├── PermissionError
    │   └── ConnectionError
    ├── RuntimeError
    ├── StopIteration
    └── ImportError
        └── ModuleNotFoundError
```

**`except Exception` 不会吞掉 `KeyboardInterrupt` 和 `SystemExit`**——这是设计上的好处（Ctrl+C 还能停）。永远别写裸 `except:`，它连 Ctrl+C 都吞。

### 10.4 raise

```python
def withdraw(balance, amount):
    if amount <= 0:
        raise ValueError(f"金额必须为正: {amount}")
    if amount > balance:
        raise RuntimeError("余额不足")
    return balance - amount

# 重新抛出
try:
    withdraw(10, 20)
except RuntimeError:
    print("记录日志")
    raise                 # 原样再抛，保留栈

# 异常链（保留根因，强烈推荐）
try:
    int("x")
except ValueError as e:
    raise RuntimeError("解析配置失败") from e

# 不想要链
raise RuntimeError("x") from None
```

`from e` 对应 Java 的 `new RuntimeException(e)`，`__cause__` 就是 cause，打印时显示 "The above exception was the direct cause of..."。

### 10.5 自定义异常

```python
class AppError(Exception):
    """项目异常基类。"""

class NotFoundError(AppError):
    def __init__(self, resource: str, id_: str):
        self.resource = resource
        self.id = id_
        super().__init__(f"{resource} {id_} 不存在")

class ValidationError(AppError):
    pass

try:
    raise NotFoundError("用户", "42")
except NotFoundError as e:
    print(e)               # 用户 42 不存在
    print(e.resource)      # 用户
```

规范：
- 继承 `Exception`（不要继承 `BaseException`）。
- 项目里定义一个基类，方便上层统一捕获。
- 异常名以 `Error` 结尾。
- 别用异常做正常流程控制（性能差且难读）。

### 10.6 EAFP vs LBYL

| 风格 | 含义 | 写法 |
| --- | --- | --- |
| **EAFP** | 先做，出错再处理（Python 风格） | `try: d[k] except KeyError` |
| **LBYL** | 先检查，再执行（Java 风格） | `if k in d: d[k]` |

```python
d = {"a": 1}

# LBYL
if "a" in d:
    print(d["a"])

# EAFP
try:
    print(d["a"])
except KeyError:
    print("没有")
```

Python 社区偏好 EAFP：一次查找 vs 两次查找，且避免 TOCTOU（检查和使用之间状态变了）。但**简单判空用 `d.get(k)` 更直接**。

### 10.7 与 Java checked/unchecked 的区别

| 维度 | Java | Python |
| --- | --- | --- |
| 分类 | `Exception`（checked）vs `RuntimeException`（unchecked） | **全部 unchecked**，没有 throws 声明 |
| 编译期检查 | 必须 catch 或 throws | 无，运行到才炸 |
| 声明 | `void f() throws IOException` | 无 |
| 强制处理 | checked 必须处理 | 全靠自觉 + 文档 |
| finally | 有 | 有（语义相同） |
| try-with-resources | 有 | `with` |
| 多异常捕获 | `catch (A \| B e)`（Java 7+） | `except (A, B) as e` |
| 异常链 | `initCause` / 构造器 | `raise ... from e` |

**实践建议**：
- 只捕获你**能处理**的异常。
- 捕获后要么处理、要么加日志再 `raise`，别静默 `pass`。
- 对外 API（FastAPI）用自定义异常 + 全局 handler 转 HTTP 状态码（010 文档会讲）。

> **Java 人注意**：没有 checked 异常不代表不用管异常。`FileNotFoundError`、`KeyError` 都是运行时才出现，写文件/取字典时该防就防。别用裸 `except:`，它连 Ctrl+C 都吞。

---

## 十一、模块与包

### 11.1 模块 vs 包

- **模块**：一个 `.py` 文件（`utils.py` → 模块名 `utils`）。
- **包**：一个目录，含 `__init__.py`（Python 3.3+ 有命名空间包可以不要，但常规项目都写）。

```
myapp/
├── __init__.py
├── main.py
├── core/
│   ├── __init__.py
│   ├── config.py
│   └── db.py
└── api/
    ├── __init__.py
    └── routes.py
```

Java 的包名 `com.example.app` 对应目录 `com/example/app`；Python 的包就是目录层级，导入路径从**项目根**或 `sys.path` 开始。

### 11.2 import 的几种写法

```python
import json                       # 导入模块，用 json.dumps
import numpy as np                # 起别名
from pathlib import Path          # 导入具体名字
from collections import OrderedDict, defaultdict
from . import sibling             # 相对导入（同包）
from ..core import config         # 上级包
```

**不要写 `from x import *`**：污染命名空间，看不出名字从哪来。

### 11.3 `if __name__ == "__main__"`

```python
# calculator.py
def add(a, b):
    return a + b

if __name__ == "__main__":
    # 只有直接 python calculator.py 才执行
    # 被 import 时不执行
    print(add(1, 2))
```

`__name__` 的值：
- 直接运行：`"__main__"`
- 被导入：模块名 `"calculator"`

对应 Java 的 `public static void main`，但更灵活：一个文件既能当脚本跑，也能当库被导入。

### 11.4 `__init__.py` 的作用

```python
# myapp/core/__init__.py
from .config import settings
from .db import get_db

__all__ = ["settings", "get_db"]     # 控制 from myapp.core import * 导出什么
```

这样外部可以：

```python
from myapp.core import settings      # 不用写到 config 层
```

**注意**：`__init__.py` 在包第一次被导入时执行，别在里面写重逻辑（比如连数据库），否则任何子模块导入都会触发。

### 11.5 相对导入的坑

```python
# myapp/api/routes.py
from ..core.config import settings     # 正确：往上两级
```

直接 `python myapp/api/routes.py` 会报：

```
ImportError: attempted relative import with no known parent package
```

因为此时 `routes.py` 是顶层脚本，没有「父包」概念。正确跑法：

```bash
python -m myapp.api.routes        # 从项目根，以模块方式运行
```

**结论**：项目内的相对导入只在「以包的方式运行」时有效。要么统一 `python -m`，要么全用绝对导入 `from myapp.core.config import settings`（推荐，IDE 也更好跳转）。

### 11.6 sys.path 与导入查找顺序

```python
import sys
print(sys.path)
# ['', 'C:\\...\\Lib', 'C:\\...\\site-packages', ...]
```

查找顺序：
1. 脚本所在目录（或 `''` 当前目录）
2. `PYTHONPATH` 环境变量
3. 标准库目录
4. `site-packages`（第三方包）

临时加路径：

```python
import sys
sys.path.insert(0, "/path/to/project")
```

但**别在业务代码里这么干**，正确做法是把项目装成可编辑包（`pip install -e .`）或用 `python -m`。

### 11.7 常见导入错误

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'x'` | 没装 / 装错 venv / 路径不对 | `python -m pip install x`，确认 `sys.executable` |
| `ImportError: cannot import name 'y' from 'x'` | 名字不存在 / 循环导入 | 检查拼写，拆循环依赖 |
| `ImportError: attempted relative import...` | 直接跑了包内文件 | 用 `python -m 包.模块` |
| `AttributeError: module 'x' has no attribute 'y'` | 自己有个 `x.py` 遮蔽了标准库/三方库 | 改名，别叫 `json.py`、`random.py`、`logging.py` |
| 循环导入 | A 导 B，B 又导 A | 把 import 放进函数内、抽公共模块、用 `TYPE_CHECKING` |

**循环导入**典型解法：

```python
from typing import TYPE_CHECKING
if TYPE_CHECKING:            # 只给类型检查用，运行时不导入
    from myapp.models import User

def f(u: "User") -> None:    # 字符串注解，延迟解析
    ...
```

> **Java 人注意**：Java 的包名是全局唯一的反向域名，Python 的模块名是**全局扁平**的——你自己的 `utils.py`、`config.py` 很容易和别的包撞名。项目内用绝对导入 + `python -m`，能避开 90% 的导入问题。

---

## 十二、常用标准库

### 12.1 os / pathlib

**新代码用 `pathlib`**，`os.path` 只维护老代码。

```python
from pathlib import Path

p = Path("data") / "logs" / "app.log"     # 用 / 拼路径，跨平台
print(p)                                   # data\logs\app.log

print(p.exists(), p.is_file(), p.is_dir())
print(p.suffix, p.stem, p.name, p.parent)  # .log app app.log data\logs

p.parent.mkdir(parents=True, exist_ok=True)  # 递归建目录，已存在不报错
p.write_text("hello", encoding="utf-8")
print(p.read_text(encoding="utf-8"))

for f in Path(".").glob("*.py"):           # glob 匹配
    print(f)

for f in Path(".").rglob("*.py"):          # 递归匹配
    print(f)

print(Path.cwd())                          # 当前目录
print(Path.home())
print(Path(__file__).resolve().parent)     # 当前文件所在目录（最常用）
```

`os` 仍有用的地方：

```python
import os
print(os.environ.get("PATH"))
print(os.getenv("HOME", "/tmp"))
os.makedirs("a/b", exist_ok=True)
print(os.listdir("."))
print(os.cpu_count())
```

### 12.2 sys

```python
import sys
print(sys.version)          # 3.12.x ...
print(sys.executable)       # 当前解释器路径 ← 排查环境问题的第一命令
print(sys.argv)             # 命令行参数，argv[0] 是脚本名
print(sys.platform)         # 'win32' / 'linux'
sys.exit(1)                 # 退出码
```

### 12.3 json

```python
import json

data = {"name": "东哥", "age": 30, "tags": ["a", "b"]}

s = json.dumps(data, ensure_ascii=False, indent=2)   # 中文不转义
print(s)

d = json.loads(s)
print(d["name"])

# 文件读写
with open("a.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
with open("a.json", encoding="utf-8") as f:
    print(json.load(f))
```

**必写 `ensure_ascii=False`**，否则中文变成 `\u4e1c\u54e5`。

不支持的类型（`datetime`、`set`、自定义对象）会报 `TypeError`，要传 `default=`：

```python
from datetime import datetime
print(json.dumps({"t": datetime.now()}, default=str, ensure_ascii=False))
```

### 12.4 datetime

```python
from datetime import datetime, date, timedelta, timezone

now = datetime.now()                          # 本地时间，无时区
utc = datetime.now(timezone.utc)              # 带时区（推荐）
print(now.strftime("%Y-%m-%d %H:%M:%S"))
print(now.isoformat())                        # 2026-12-28T14:00:00

d = datetime.strptime("2026-12-28", "%Y-%m-%d")
print(d + timedelta(days=1))                  # 2026-12-29 00:00:00
print(d.weekday())                            # 0=周一
print(date.today())

# 时间戳
print(now.timestamp())
print(datetime.fromtimestamp(0, tz=timezone.utc))
```

**坑**：`datetime.now()` 是「naive」的（无时区），和带时区的相减会 `TypeError`。统一用 `datetime.now(timezone.utc)`，展示时再转本地。

### 12.5 re

```python
import re

text = "订单 A123 金额 99 元，订单 B456 金额 120 元"

m = re.search(r"订单 (\w+)", text)
print(m.group(1))                     # A123

print(re.findall(r"订单 (\w+)", text))   # ['A123', 'B456']
print(re.match(r"订单", text))           # 只从开头匹配
print(re.sub(r"\d+", "#", text))         # 替换所有数字
print(re.split(r"[，,]", text))           # 按中英文逗号切

# 命名分组
m = re.search(r"(?P<code>[A-Z]\d+)", text)
print(m.group("code"))                   # A123

# 编译复用（循环里必须）
pattern = re.compile(r"\d+")
print(pattern.findall(text))

# 预定义字符类
# \d 数字  \w 单词字符  \s 空白  . 任意（不含换行）
# * 0+  + 1+  ? 0/1  {n,m} 数量  ^ 开头  $ 结尾
```

**重要**：`re.match` 只匹配开头，`re.search` 匹配任意位置，`re.fullmatch` 要求整串匹配。Java 的 `matches()` 对应 `fullmatch`，`find()` 对应 `search`。

**原始字符串 `r"..."`**：正则里大量 `\d`、`\w`，不加 `r` 会被 Python 先当转义处理。**永远用 `r""` 写正则**。

### 12.6 collections

```python
from collections import Counter, defaultdict, deque, namedtuple

# Counter：计数
c = Counter("abracadabra")
print(c.most_common(2))          # [('a', 5), ('b', 2)]
print(c["a"])                    # 5，不存在的 key 返回 0

# defaultdict：缺 key 自动建
dd = defaultdict(list)
dd["x"].append(1)                # 不会 KeyError
dd2 = defaultdict(int)
dd2["cnt"] += 1

# deque：双端队列，两端 O(1)
q = deque([1, 2, 3])
q.appendleft(0)
q.append(4)
print(q.popleft(), q.pop())      # 0 4
q.rotate(1)                      # 右旋

# namedtuple：带字段名的 tuple
Point = namedtuple("Point", ["x", "y"])
p = Point(1, 2)
print(p.x, p[0])                 # 1 1
```

### 12.7 itertools

```python
from itertools import (
    chain, islice, groupby, product, combinations, permutations, count, cycle, repeat
)

print(list(chain([1, 2], [3, 4])))          # [1,2,3,4] 拼接
print(list(islice(range(100), 3)))          # [0,1,2] 切片（惰性）
print(list(product([1, 2], "ab")))          # 笛卡尔积
print(list(combinations([1, 2, 3], 2)))     # 组合
print(list(permutations([1, 2, 3], 2)))     # 排列

# groupby：必须先按 key 排序！
data = [("a", 1), ("b", 2), ("a", 3)]
data.sort(key=lambda x: x[0])
for k, group in groupby(data, key=lambda x: x[0]):
    print(k, list(group))

# 无限迭代器
for i in islice(count(10), 3):
    print(i)                                 # 10 11 12
```

### 12.8 typing 与类型注解

```python
from typing import Optional, Union, Any, Callable, Iterable, Sequence, Literal, TypedDict

def find(uid: int) -> Optional[dict]:        # 可能返回 None
    ...

def parse(x: Union[int, str]) -> str:        # 3.10+ 可写 int | str
    ...

def apply(fn: Callable[[int], int], x: int) -> int:
    return fn(x)

def total(nums: Iterable[float]) -> float:
    return sum(nums)

Mode = Literal["r", "w", "a"]                # 只能是这几个字面量

class UserDict(TypedDict):                   # dict 的结构化类型
    name: str
    age: int
```

**内置泛型**（3.9+，不用再 `from typing import List`）：

```python
def f(items: list[int], mapping: dict[str, int], pair: tuple[int, str]) -> set[str]:
    return {str(i) for i in items}
```

**mypy 检查**：

```bash
python -m pip install mypy
mypy app/ --strict
```

```python
def add(a: int, b: int) -> int:
    return a + b

add("1", 2)      # 运行不报错，mypy 报：Argument 1 has incompatible type "str"
```

类型注解**运行时不生效**（除非用 pydantic / FastAPI 的依赖注入去读它）。它的价值是：IDE 补全、mypy 静态检查、FastAPI 自动生成 OpenAPI 文档。

### 12.9 其他常用

| 模块 | 用途 |
| --- | --- |
| `random` | `random.randint`, `random.choice`, `random.shuffle`, `random.sample` |
| `math` | `math.sqrt`, `math.ceil`, `math.floor`, `math.isclose`, `math.inf` |
| `time` | `time.time()`, `time.perf_counter()`, `time.sleep()` |
| `uuid` | `uuid.uuid4()` |
| `hashlib` | `hashlib.sha256(b"x").hexdigest()` |
| `base64` | `base64.b64encode` / `b64decode` |
| `subprocess` | 调外部命令（`subprocess.run([...], capture_output=True, text=True)`） |
| `argparse` | 命令行参数解析 |
| `functools` | `lru_cache`, `partial`, `reduce`, `wraps` |
| `contextlib` | `contextmanager`, `suppress`, `ExitStack` |

> **Java 人注意**：`json.dumps` 默认把中文转成 `\uXXXX`，必须 `ensure_ascii=False`；`re.match` 只匹配开头（Java 的 `matches()` 对应 `fullmatch`）；`datetime.now()` 没有时区，跨时区系统一律用 UTC 存、本地展示。

---

## 十三、文件与 IO

### 13.1 open 的模式

| 模式 | 含义 | 文件不存在 | 会清空 |
| --- | --- | --- | --- |
| `"r"` | 只读（默认） | 报错 | — |
| `"w"` | 只写 | 创建 | **是** |
| `"a"` | 追加 | 创建 | 否 |
| `"x"` | 独占创建 | 报错 | — |
| `"r+"` | 读写 | 报错 | 否 |
| `"b"` | 二进制（搭配上面） | — | — |

```python
with open("a.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.writelines(["第二行\n", "第三行\n"])

with open("a.txt", encoding="utf-8") as f:
    print(f.read())              # 全部读成 str
    # f.readline()               # 读一行
    # f.readlines()              # 读成 list
```

### 13.2 为什么必须写 encoding="utf-8"

Windows 中文系统默认编码是 **GBK**（`locale.getpreferredencoding()` 返回 `cp936`）。不写 `encoding`：

```python
open("a.txt", "w").write("中文")     # Windows 上写成 GBK
open("a.txt").read()                 # 换台机器（Linux UTF-8）读 → UnicodeDecodeError
```

**结论**：所有文本 IO 都显式写 `encoding="utf-8"`。二进制模式（`"rb"`）不需要也不能写。

### 13.3 with 自动关闭

```python
with open("a.txt", encoding="utf-8") as f:
    data = f.read()
# 这里 f 已关闭，即使中间抛异常
```

不用 `with` 的后果：异常时文件句柄不释放，Windows 上还会锁文件删不掉。

### 13.4 大文件逐行读

```python
with open("big.log", encoding="utf-8") as f:
    for line in f:                # 逐行，内存只占一行
        if "ERROR" in line:
            print(line.rstrip())
```

**不要** `f.readlines()` 读几个 G 的文件——会全部进内存。

### 13.5 CSV

```python
import csv

rows = [["name", "age"], ["东哥", 30], ["小明", 25]]

with open("a.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)

with open("a.csv", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):
        print(row)               # {'name': '东哥', 'age': '30'}

# 字典写
with open("b.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerow({"name": "东哥", "age": 30})
```

**`newline=""` 必须加**：否则 Windows 上每行之间会多一个空行（`\r\r\n`）。

### 13.6 JSON 文件

```python
import json

with open("a.json", "w", encoding="utf-8") as f:
    json.dump({"a": 1}, f, ensure_ascii=False, indent=2)

with open("a.json", encoding="utf-8") as f:
    data = json.load(f)
```

大数据集用 `jsonlines`（每行一个 JSON 对象），可以流式处理：

```python
with open("big.jsonl", encoding="utf-8") as f:
    for line in f:
        obj = json.loads(line)
```

### 13.7 路径与目录操作

```python
from pathlib import Path
import shutil

p = Path("out")
p.mkdir(parents=True, exist_ok=True)

# 复制/移动/删除
shutil.copy("a.txt", "out/a.txt")
shutil.copytree("src", "dst")
shutil.move("a.txt", "out/")
Path("out/a.txt").unlink(missing_ok=True)     # 3.8+
shutil.rmtree("out", ignore_errors=True)

# 文件大小
print(Path("a.txt").stat().st_size)

# 临时文件
import tempfile
with tempfile.NamedTemporaryFile("w", suffix=".txt", delete=False, encoding="utf-8") as t:
    t.write("x")
    print(t.name)
```

> **Java 人注意**：`open()` 不写 `encoding` 在 Windows 上是 GBK，跨平台必炸；`csv` 必写 `newline=""`；`f.read()` 一次读全文件，大文件请 `for line in f` 或分块读。
---

## 十四、并发（重点）

### 14.1 GIL 是什么

**GIL（Global Interpreter Lock）**是 CPython 解释器里的一把全局锁：**同一时刻只允许一个线程执行 Python 字节码**。

```
       ┌──────────────── CPython 进程 ────────────────┐
       │                                              │
线程1 ─┤──[ 拿到 GIL ]── 执行字节码 ──[ 释放 ]──┐      │
线程2 ─┤        （等 GIL）              ┌───────┘      │
线程3 ─┤                               ▼              │
       │                       同一时刻只有一个线程在跑 │
       └──────────────────────────────────────────────┘
```

要点：
- **GIL 是 CPython 的实现细节**，不是 Python 语言规范。Jython/PyPy 没有。
- 线程在 **IO 阻塞**（读文件、网络、`time.sleep`）时会**主动释放 GIL**，所以多线程对 IO 密集仍有效。
- **CPU 密集**（纯计算、图像处理）多线程无法并行，只会互相抢锁，甚至更慢。
- 3.13 有实验性 free-threaded 构建（`python3.13t`），生产暂不建议。
- numpy/torch 的重计算在 C 层会释放 GIL，所以「Python 调用 numpy」能真并行。

### 14.2 三种并发模型对比

| 维度 | `threading` | `multiprocessing` | `asyncio` |
| --- | --- | --- | --- |
| 并行能力 | 受 GIL 限制，CPU 密集无效 | 真并行（多进程，多核） | 单线程，不并行只并发 |
| 适用场景 | IO 阻塞 + 老同步库 | **CPU 密集**（计算、编码） | **大量 IO 并发**（HTTP、DB） |
| 开销 | 线程 ~8MB 栈 | 进程重（启动几十 ms~秒） | 协程极轻（KB 级） |
| 共享数据 | 共享内存（要加锁） | 各自独立（要 Queue/Pipe） | 共享内存（单线程天然安全） |
| 代码风格 | 同步 `def` | 同步 `def` | `async def` + `await` |
| 调试 | 一般 | 麻烦 | 一般 |
| 典型库 | `requests`、`pymysql` | `concurrent.futures.ProcessPoolExecutor` | `httpx.AsyncClient`、`asyncpg`、FastAPI |

**选择口诀**：

```
等 IO（网络/磁盘）  ──► asyncio（首选）或 threading（库不支持 async 时）
算 CPU（大量计算）  ──► multiprocessing / ProcessPoolExecutor
两者都有            ──► asyncio 主循环 + run_in_executor 丢线程/进程池
```

### 14.3 threading

```python
import threading, time

def work(n):
    time.sleep(0.5)
    print(f"任务 {n} 完成")

threads = [threading.Thread(target=work, args=(i,)) for i in range(3)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print("全部完成")

# 线程池（推荐，别手动管理线程）
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(lambda x: x * 2, range(5)))
print(results)     # [0,2,4,6,8]
```

共享变量要加锁：

```python
lock = threading.Lock()
count = 0

def inc():
    global count
    with lock:              # 等价 Java synchronized 块
        count += 1
```

### 14.4 multiprocessing

```python
from concurrent.futures import ProcessPoolExecutor

def cpu_heavy(n):
    return sum(i * i for i in range(n))

if __name__ == "__main__":        # Windows 上必须，否则子进程重复导入
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(cpu_heavy, [10**6] * 4)))
```

**Windows 注意**：`multiprocessing` 用 spawn 启动（不是 fork），入口必须包在 `if __name__ == "__main__":` 里，否则无限递归创建进程。

进程间传数据要可 pickle：lambda、打开的文件句柄、数据库连接都不能传。

### 14.5 async/await 语法

```python
import asyncio

async def fetch(name, delay):
    print(f"{name} 开始")
    await asyncio.sleep(delay)        # 模拟 IO，注意不是 time.sleep！
    print(f"{name} 结束")
    return name

async def main():
    result = await fetch("A", 1)      # 顺序执行，等 1 秒
    print(result)

asyncio.run(main())                   # 程序入口，创建事件循环
```

规则：
- `async def` 定义**协程函数**，调用它**不会执行**，只返回协程对象。
- `await` 只能在 `async def` 里用。
- `await` 后面必须是「可等待对象」（协程、Task、Future）。
- **`time.sleep()` 会阻塞整个事件循环**，必须用 `asyncio.sleep()`。

### 14.6 事件循环：单线程怎么"并发"

```
                    ┌─────────── 事件循环（单线程）───────────┐
                    │                                        │
  任务A: 发请求 ──► 注册回调，挂起 ─┐                        │
  任务B: 发请求 ──► 注册回调，挂起 ─┼─► 循环检查：谁好了？    │
  任务C: 发请求 ──► 注册回调，挂起 ─┘                        │
                    │        │                               │
                    │        ▼                               │
                    │   A 的响应到了 → 恢复 A 执行           │
                    │   B 的响应到了 → 恢复 B 执行           │
                    │   C 的响应到了 → 恢复 C 执行           │
                    └────────────────────────────────────────┘

  关键：等待期间线程不闲着，去跑别的任务。总耗时 ≈ 最慢那个，不是三者相加。
```

对比线程：线程靠**操作系统调度 + 切换栈**；协程靠**程序自己让出（await）+ 保存少量状态**，切换成本低一个数量级，所以能开几万个。

### 14.7 并发执行：gather / create_task

```python
import asyncio, time

async def fetch(name, delay):
    await asyncio.sleep(delay)
    return f"{name} 完成"

async def main():
    t0 = time.perf_counter()

    # 并发：三个一起跑，总耗时约 1 秒
    results = await asyncio.gather(
        fetch("A", 1),
        fetch("B", 1),
        fetch("C", 1),
    )
    print(results)
    print(f"耗时 {time.perf_counter()-t0:.2f}s")

    # gather 默认一个失败就抛；要全部跑完再报：
    results = await asyncio.gather(
        fetch("X", 0.1),
        fetch("Y", 0.2),
        return_exceptions=True,       # 异常作为结果返回，不中断
    )
    print(results)

asyncio.run(main())
```

`create_task`：立刻排进事件循环，不阻塞当前协程。

```python
async def main():
    task = asyncio.create_task(fetch("后台", 1))
    print("我先干别的")
    result = await task              # 需要结果时再等
    print(result)

    # 3.11+ 结构化并发：自动等待 + 统一异常
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch("a", 0.1))
        t2 = tg.create_task(fetch("b", 0.2))
    print(t1.result(), t2.result())
```

**常用控制**：

```python
async def main():
    # 超时
    try:
        await asyncio.wait_for(fetch("慢", 5), timeout=1)
    except asyncio.TimeoutError:
        print("超时")

    # 同步阻塞函数丢线程池，别卡事件循环
    return await asyncio.to_thread(blocking_io, "arg")   # 3.9+

# 限并发（防止打爆下游）
sem = asyncio.Semaphore(10)

async def limited(i):
    async with sem:
        return await fetch(str(i), 0.1)
```

### 14.8 为什么 AI 应用重度依赖 asyncio

AI 应用的耗时几乎全是**等**：等 LLM API 返回（几秒到几十秒）、等向量库检索、等数据库、等工具调用。CPU 几乎不干活。

- FastAPI 的 `async def` 路由 → 一个 worker 能同时扛几百个请求（010 文档）。
- LangChain 的 `ainvoke` / `astream` → 流式输出 token，首字延迟从 3 秒降到 0.3 秒（011 文档）。
- LangGraph 的节点并行 → 多个工具/子图同时跑（012 文档）。
- 如果用同步 `requests` + `time.sleep` 式阻塞，一个请求就把整个 worker 卡死。

```python
# 典型 AI 接口：并发查三个数据源再喂给 LLM
async def build_context(q: str) -> str:
    docs, history, profile = await asyncio.gather(
        search_docs(q),
        load_history(q),
        load_profile(q),
    )
    return f"{docs}\n{history}\n{profile}"
```

> **Java 人注意**：Java 的线程是真并行，Python 的多线程在 CPU 密集时是假的。写 FastAPI 时**路由里所有 IO 都必须 `await`**，混进一个 `requests.get()` 或 `time.sleep()` 就会拖垮整个事件循环——这是从 SpringBoot 转过来最容易犯的错。

---

## 十五、工程化

### 15.1 项目目录结构

```
my-ai-app/
├── pyproject.toml
├── README.md
├── .env                      # 本地配置，不进 git
├── .env.example              # 模板，进 git
├── .gitignore
├── src/
│   └── myapp/
│       ├── __init__.py
│       ├── main.py           # 入口（FastAPI app）
│       ├── config.py         # 配置
│       ├── api/
│       │   ├── __init__.py
│       │   └── routes.py
│       ├── services/         # 业务逻辑
│       ├── models/           # pydantic 模型
│       └── utils/
└── tests/
    ├── conftest.py
    └── test_api.py
```

对应 SpringBoot 的分层：`controller` ≈ `api/`、`service` ≈ `services/`、`entity/dto` ≈ `models/`、`config` ≈ `config.py`。区别是 Python 没有强制分层，靠目录约定。

### 15.2 日志 logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s - %(message)s",
)
logger = logging.getLogger(__name__)     # 每个模块一个，用模块名

logger.debug("调试")
logger.info("用户 %s 登录", user_id)      # 用 %s 占位，别用 f-string
logger.warning("慢查询 %.2fs", 1.23)
logger.error("失败", exc_info=True)       # 带堆栈，等价 logger.exception
```

**为什么用 `%s` 不用 f-string**：f-string 会**无论日志级别都先拼好字符串**；`%s` 只在真的要输出时才格式化。高频日志下性能差好几倍。

**别用 `print` 打日志**：没有级别、没有时间、没法重定向、没法按模块过滤。

配置字典（生产常用）：

```python
from logging.config import dictConfig

dictConfig({
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {"default": {"format": "%(asctime)s %(levelname)s %(name)s %(message)s"}},
    "handlers": {
        "console": {"class": "logging.StreamHandler", "formatter": "default"},
        "file": {
            "class": "logging.handlers.RotatingFileHandler",
            "filename": "app.log",
            "maxBytes": 10 * 1024 * 1024,
            "backupCount": 5,
            "encoding": "utf-8",
            "formatter": "default",
        },
    },
    "root": {"level": "INFO", "handlers": ["console", "file"]},
})
```

### 15.3 配置管理

**环境变量 + .env**：

```bash
# .env
DATABASE_URL=postgresql://localhost/app
OPENAI_API_KEY=sk-xxx
DEBUG=true
```

```python
import os
from dotenv import load_dotenv

load_dotenv()                        # 读 .env 到 os.environ
print(os.getenv("DATABASE_URL"))
print(os.getenv("DEBUG", "false").lower() == "true")
```

**pydantic-settings（推荐，带类型校验）**：

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    database_url: str = "sqlite:///app.db"
    openai_api_key: str = ""
    debug: bool = False
    max_workers: int = 8

settings = Settings()
print(settings.debug, settings.max_workers)
```

好处：启动时就校验（缺 key 直接报错，而不是跑到一半 500）、IDE 有补全、类型自动转换（`"true"` → `True`）。这就是 FastAPI 项目的标准配置方式。

### 15.4 pytest

```python
# tests/test_calc.py
import pytest
from myapp.calc import add, div

def test_add():
    assert add(1, 2) == 3

def test_div_zero():
    with pytest.raises(ZeroDivisionError):
        div(1, 0)

@pytest.mark.parametrize("a,b,expected", [
    (1, 1, 2),
    (0, 0, 0),
    (-1, 1, 0),
])
def test_add_many(a, b, expected):
    assert add(a, b) == expected
```

```bash
pytest -v                        # 详细
pytest -k "add"                  # 按名字过滤
pytest --cov=myapp               # 覆盖率（需 pytest-cov）
pytest -x                        # 首个失败即停
```

**fixture**（相当于 JUnit 的 `@BeforeEach`，但可组合）：

```python
import pytest

@pytest.fixture
def client():
    from fastapi.testclient import TestClient
    from myapp.main import app
    with TestClient(app) as c:
        yield c

def test_health(client):
    assert client.get("/health").status_code == 200
```

`conftest.py` 里的 fixture 全目录共享。`monkeypatch` 可替换环境变量/函数，`tmp_path` 给临时目录。

### 15.5 代码规范

| 工具 | 作用 | 命令 |
| --- | --- | --- |
| **ruff** | lint + format（替代 flake8/isort/black 的一部分） | `ruff check --fix .` / `ruff format .` |
| **black** | 格式化（不妥协） | `black .` |
| **isort** | import 排序 | `isort .` |
| **mypy** | 静态类型检查 | `mypy src/` |
| **pre-commit** | 提交前自动跑上面这些 | `pre-commit install` |

PEP 8 关键几条：
- 缩进 4 空格，行宽 88（black 默认）或 100。
- 模块/包名 `snake_case`，类名 `PascalCase`，常量 `UPPER_CASE`。
- 函数之间 2 个空行，类方法之间 1 个空行。
- import 分三组：标准库 / 第三方 / 本地，组间空行。

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]    # pycodestyle, pyflakes, isort, pyupgrade, bugbear

[tool.mypy]
python_version = "3.11"
strict = true
```

### 15.6 依赖锁定与 CI

```bash
# 开发
uv add fastapi
uv add --dev pytest ruff mypy

# 锁定（生成 uv.lock）
uv lock

# CI 里精确还原
uv sync --frozen
```

GitHub Actions 最小配置：

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
- run: pip install uv && uv sync --frozen
- run: uv run ruff check .
- run: uv run mypy src/
- run: uv run pytest -q
```

> **Java 人注意**：`logging` 就是 logback，但**每个模块用 `getLogger(__name__)`**，不要用 root logger；配置用 pydantic-settings 而不是散落的 `os.getenv`；pytest 的 `assert` 就是断言，不需要 `assertEquals`，失败时 pytest 会自己展开变量值。

---

## 十六、性能与常见坑总表

### 16.1 可变默认参数（最高频）

```python
def bad(item, bucket=[]):        # 所有调用共享同一个 list
    bucket.append(item)
    return bucket

print(bad(1), bad(2))            # [1] [1, 2]

def good(item, bucket=None):
    bucket = [] if bucket is None else bucket
    bucket.append(item)
    return bucket
```

### 16.2 浅拷贝 vs 深拷贝

```python
import copy

a = [[1, 2], [3, 4]]
b = a                  # 同一对象
c = a.copy()           # 浅拷贝：外层新 list，内层还是同一批
d = copy.deepcopy(a)   # 深拷贝：递归全复制

a[0].append(9)
print(b)               # [[1,2,9],[3,4]]
print(c)               # [[1,2,9],[3,4]]  内层共享，跟着变
print(d)               # [[1,2],[3,4]]     完全独立
```

切片 `a[:]`、`list(a)`、`dict(d)` 都是浅拷贝。嵌套结构要独立必须 `deepcopy`。

### 16.3 整数缓存与 `is`

```python
a = 256; b = 256
print(a is b)        # True（CPython 缓存 -5~256）
a = 257; b = 257
print(a is b)        # False（不同对象，交互式/不同代码块下）
print(a == b)        # True

x = None
print(x is None)     # 对：None 是单例，永远用 is
```

**规则**：`is` 只用于 `None`、`True`、`False`、哨兵对象。**比值一律 `==`**。别用 `is` 比数字/字符串，结果依赖实现细节。

### 16.4 循环里删元素

```python
nums = [1, 2, 2, 3]

# 错：边遍历边删，会跳元素
for n in nums:
    if n == 2:
        nums.remove(n)

# 对：遍历副本
for n in nums[:]:
    if n == 2:
        nums.remove(n)

# 更好：推导式重建
nums = [n for n in nums if n != 2]

# dict 同理
d = {"a": 1, "b": 2}
for k in list(d):
    if d[k] == 1:
        del d[k]
```

### 16.5 闭包晚绑定

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])      # [2, 2, 2]  不是 [0,1,2]

# 修法：默认参数在定义时绑定
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])      # [0, 1, 2]
```

循环里创建闭包（回调、线程任务）都会踩。

### 16.6 浮点精度

```python
print(0.1 + 0.2)                 # 0.30000000000000004
print(0.1 + 0.2 == 0.3)          # False

import math
print(math.isclose(0.1 + 0.2, 0.3))   # True

from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))  # 0.3  金额计算用这个
```

**钱永远别用 float**，用 `Decimal` 或「分」为单位的 int。

### 16.7 字符串拼接性能

```python
# 错：循环里 +=，每次创建新串，O(n²)
s = ""
for x in items:
    s += x

# 对：join 一次分配，O(n)
s = "".join(items)
```

### 16.8 其他高频坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| `dict[k]` 取不存在 key | `KeyError` | `d.get(k, default)` |
| `list.sort()` 返回值 | 得到 `None` | 用 `sorted()` 或分开写 |
| `"1" + 1` | `TypeError` | 显式 `int()` / `str()` |
| `range(5)[0] = 1` | 不可变 | 转 `list` |
| `except:` 裸捕获 | 吞掉 Ctrl+C | `except Exception:` |
| `open()` 不写 encoding | Windows GBK 乱码 | `encoding="utf-8"` |
| `time.sleep` 在 async 里 | 阻塞事件循环 | `await asyncio.sleep` |
| 变量名 `list`/`dict`/`str` | 遮蔽内置 | 换名 `items`/`mapping` |
| 模块名叫 `json.py` | 导入自己，标准库失效 | 改名 |
| `a = b = []` | 同一对象 | 分别赋值 |
| `if x:` 判 0/"" | 误判 | `if x is not None:` |
| 多线程改共享变量 | 数据错乱 | 加锁或用队列 |
| 类属性放可变对象 | 所有实例共享 | 放 `__init__` 或用 `field(default_factory=...)` |

### 16.9 性能小贴士

- 用内置函数（`sum`、`max`、`any`、`sorted`）而不是手写循环，C 层实现快得多。
- 字符串拼接用 `join`，拼接大量文本用 `io.StringIO`。
- 成员判断用 `set`/`dict`（O(1)）而不是 `list`（O(n)）。
- 热点函数加 `@lru_cache`。
- 真的慢再用 `cProfile` 定位，别凭感觉优化：

```bash
python -m cProfile -s cumtime main.py | head -20
```

> **Java 人注意**：`is` 不是 `==`；`0.1+0.2 != 0.3` 在 Java 里一样，但 Python 的 `==` 更常被误用于浮点；循环里删元素、闭包晚绑定这两个坑 Java 也有，但 Python 因为没有编译期警告，更容易漏。

---

## 十七、Java vs Python 对比总表

| 主题 | Java | Python |
| --- | --- | --- |
| 运行方式 | 编译成字节码，JVM 执行 | 解释执行（CPython），可有 `.pyc` 缓存 |
| 类型系统 | 静态、强类型、编译期检查 | 动态、强类型、运行时检查 |
| 类型声明 | 必须 | 可选注解，靠 mypy 检查 |
| 入口 | `public static void main(String[])` | `if __name__ == "__main__":` |
| 代码块 | `{}` | 缩进 |
| 语句结束 | `;` | 换行 |
| 字符串 | `String`，不可变，`+` 拼接 | `str`，不可变，`join`/f-string |
| 格式化 | `String.format("%s", x)` | f-string `f"{x}"` |
| 数组/列表 | `int[]` / `ArrayList<T>` | `list`（动态数组，什么都能放） |
| 不可变序列 | `List.of()` | `tuple` |
| 映射 | `HashMap<K,V>` | `dict`（3.7+ 保插入序） |
| 集合 | `HashSet<T>` | `set` |
| 空值 | `null` | `None` |
| 判空 | `x == null` | `x is None` |
| 相等 | `equals()` / `==`（引用） | `==`（值）/ `is`（身份） |
| 哈希 | `hashCode()` | `__hash__` |
| 打印对象 | `toString()` | `__str__` / `__repr__` |
| 构造器 | `ClassName(...)`，隐式 `super()` | `__init__(self, ...)`，手动 `super().__init__()` |
| this | 隐式 | `self` 显式第一个参数 |
| 访问控制 | `public/private/protected` | `_` / `__` 约定（无强制） |
| 接口 | `interface` + `implements` | 鸭子类型 / `Protocol` / `ABC` |
| 继承 | 单继承 + 多接口 | 多继承 + MRO |
| 泛型 | 编译期擦除 | 类型注解 + `TypeVar`，运行时不检查 |
| 枚举 | `enum` | `enum.Enum` |
| 数据类 | `record` | `@dataclass` |
| 异常 | checked / unchecked | 全部 unchecked |
| 异常声明 | `throws` | 无 |
| 资源关闭 | try-with-resources | `with` |
| 多返回值 | 需 DTO / `Map.Entry` | tuple 直接返回 |
| 函数 | 必须属于类（除 lambda） | 一等公民，可独立存在 |
| 匿名函数 | lambda（可写块） | lambda（只能一个表达式） |
| 高阶函数 | `Stream.map/filter` | `map/filter/sorted` + 推导式 |
| 装饰/增强 | 注解 + AOP 动态代理 | 装饰器（函数包裹） |
| 并发（IO） | 线程池 / NIO / Reactor | `asyncio` / `threading` |
| 并发（CPU） | 多线程真并行 | `multiprocessing`（GIL 限制线程） |
| 异步写法 | `CompletableFuture` / `@Async` | `async/await` |
| 包管理 | Maven / Gradle | pip / uv / poetry |
| 依赖声明 | `pom.xml` / `build.gradle` | `requirements.txt` / `pyproject.toml` |
| 依赖隔离 | 本地仓库 + 依赖调解 | 每项目一个 venv |
| 构建 | `mvn package` → jar | 一般无构建；打包用 `build` 出 wheel |
| 测试框架 | JUnit + Mockito | pytest + pytest-mock |
| 断言 | `assertEquals` | `assert` |
| Mock | Mockito | `unittest.mock` / `monkeypatch` |
| 日志 | SLF4J + Logback | `logging` |
| 配置 | `application.yml` + `@ConfigurationProperties` | `.env` + pydantic-settings |
| 代码规范 | Checkstyle / Spotless | ruff / black |
| 静态检查 | 编译器 + SpotBugs | mypy / ruff |
| Web 框架 | SpringBoot | FastAPI / Django / Flask |
| ORM | MyBatis / JPA | SQLAlchemy / SQLModel |
| 文档 | Javadoc | docstring + Sphinx / mkdocs |

> **Java 人注意**：这张表建议打印出来贴显示器旁边。前两周你会反复查「Python 里 HashMap 叫啥」——查三次就记住了。
---

## 十八、面试 / 自测清单（20 题）

> 先自己答，再点开答案。答不出 12 题以上，建议回头重读对应章节。

**1. Python 是动态类型还是弱类型？**

<details><summary>答案</summary>
动态 + 强类型。类型在运行时确定（动态），但不做隐式转换（强），`"1" + 1` 抛 TypeError。
</details>

**2. `is` 和 `==` 的区别？什么时候必须用 `is`？**

<details><summary>答案</summary>
`is` 比对象身份（`id()`），`==` 比值。判 `None`、`True`、`False`、哨兵必须用 `is`；其余一律 `==`。小整数（-5~256）和部分字符串会被缓存，`is` 结果不可依赖。
</details>

**3. list、tuple、dict、set 各自对应 Java 什么？哪个能当 dict 的 key？**

<details><summary>答案</summary>
list≈ArrayList，tuple≈不可变记录，dict≈LinkedHashMap（保插入序），set≈HashSet。可哈希的才能做 key：tuple（元素也可哈希）、int、str、frozenset；list/dict/set 不行。
</details>

**4. `a = [1,2]; b = a; b.append(3)` 之后 `a` 是什么？怎么避免？**

<details><summary>答案</summary>
`[1,2,3]`，因为赋值只复制引用。避免：`b = a.copy()` / `a[:]`（浅拷贝），嵌套结构用 `copy.deepcopy`。
</details>

**5. 切片 `a[1:4]` 包含哪些下标？`a[::-1]` 是什么？**

<details><summary>答案</summary>
下标 1、2、3（左闭右开）。`a[::-1]` 是反转副本。
</details>

**6. 列表推导式和生成器表达式的区别？**

<details><summary>答案</summary>
`[...]` 立刻算完并占内存；`(...)` 返回生成器，惰性求值，只保存状态，可处理超大数据。生成器只能遍历一次。
</details>

**7. 可变默认参数为什么危险？正确写法？**

<details><summary>答案</summary>
默认值在函数定义时求值一次，所有调用共享同一对象。正确：默认 `None`，函数内 `if x is None: x = []`。
</details>

**8. `self` 是什么？为什么必须显式写？**

<details><summary>答案</summary>
实例本身。Python 方法就是普通函数，通过实例调用时实例被作为第一个位置参数传入，没有编译器隐式注入 this。
</details>

**9. 实例方法、类方法、静态方法的区别？**

<details><summary>答案</summary>
实例方法收 `self`，能访问实例和类；类方法 `@classmethod` 收 `cls`，常用于替代构造器；静态方法 `@staticmethod` 不收，就是挂在类里的普通函数。
</details>

**10. Python 有真正的私有属性吗？`__x` 发生了什么？**

<details><summary>答案</summary>
没有。`_x` 是约定；`__x` 被 name mangling 成 `_类名__x`，防意外覆盖，但仍可访问。安全靠进程/接口边界，不靠语言。
</details>

**11. `__str__` 和 `__repr__` 的区别？**

<details><summary>答案</summary>
`__str__` 给人看（print/f-string），`__repr__` 给开发者看（调试、容器打印）。至少写 `__repr__`，最好两个都写。
</details>

**12. 可迭代对象、迭代器、生成器的区别？**

<details><summary>答案</summary>
可迭代对象实现 `__iter__`，可反复 for；迭代器实现 `__iter__`+`__next__`，有状态、只能走一次；生成器是用 `yield` 或生成器表达式创建的迭代器。
</details>

**13. `yield` 的执行流程？函数里出现 yield 后调用它会发生什么？**

<details><summary>答案</summary>
调用只创建生成器对象，函数体不执行；每次 `next()` 执行到下一个 `yield` 暂停并返回值，下次从暂停处继续；函数结束抛 `StopIteration`。
</details>

**14. 装饰器的本质？`@wraps` 有什么用？**

<details><summary>答案</summary>
本质是 `f = deco(f)`，接收函数返回新函数。`@wraps` 把原函数的 `__name__`/`__doc__`/签名信息复制到 wrapper，避免日志和框架识别错误。
</details>

**15. Python 装饰器和 Java 注解 + AOP 的本质区别？**

<details><summary>答案</summary>
Java 注解只是元数据，靠 Spring 容器启动时生成代理才生效，自己 new 的对象注解无效；Python 装饰器在定义时立刻替换函数，无需容器，永远生效，但没有「按配置开关」的容器层。
</details>

**16. `for...else` 的 else 什么时候执行？**

<details><summary>答案</summary>
循环正常跑完（没有被 `break`）时执行。用来替代「查找失败」的 flag 变量。
</details>

**17. 什么是 GIL？它影响什么、不影响什么？**

<details><summary>答案</summary>
CPython 的全局解释器锁，同一时刻只有一个线程执行字节码。影响 CPU 密集型多线程（不能并行）；不影响 IO 密集型（阻塞时释放锁）、多进程、以及 C 扩展内部释放 GIL 的计算（numpy）。
</details>

**18. threading、multiprocessing、asyncio 怎么选？**

<details><summary>答案</summary>
IO 密集优先 asyncio（库不支持 async 时用 threading）；CPU 密集用 multiprocessing/ProcessPoolExecutor；混合场景 asyncio + `to_thread`/进程池。
</details>

**19. `async def` 函数直接调用会执行吗？`time.sleep` 在协程里有什么问题？**

<details><summary>答案</summary>
不会，只返回协程对象，要 `await` 或 `asyncio.run`。`time.sleep` 会阻塞整个事件循环，所有协程停摆，必须 `await asyncio.sleep`。
</details>

**20. 为什么 FastAPI / LangChain 这类 AI 应用重度使用 asyncio？**

<details><summary>答案</summary>
AI 应用耗时几乎全在等外部 IO（LLM API、向量库、DB、工具调用），CPU 空闲。async 让单线程在等待时切换去处理其他请求/任务，一个 worker 可扛大量并发；流式输出也依赖 async 迭代器。
</details>

**加分题：解释 `if __name__ == "__main__":` 的作用。**

<details><summary>答案</summary>
直接运行脚本时 `__name__` 是 `"__main__"`，被 import 时是模块名。用它区分「当脚本跑」和「当库导入」，避免导入时执行测试代码。
</details>

---

## 十九、常见坑总表（按场景速查）

| # | 场景 | 错误写法 | 正确写法 |
| --- | --- | --- | --- |
| 1 | 函数默认值 | `def f(x, a=[])` | `def f(x, a=None)` + 内部建 |
| 2 | 取 dict | `d["k"]`（可能不存在） | `d.get("k", default)` |
| 3 | 排序 | `b = a.sort()` | `b = sorted(a)` |
| 4 | 判 None | `if not x:`（0/"" 也进） | `if x is None:` |
| 5 | 比值 | `if a is 3:` | `if a == 3:` |
| 6 | 拷贝 | `b = a`（想复制） | `b = a.copy()` / `deepcopy` |
| 7 | 循环删元素 | `for x in a: a.remove(x)` | `for x in a[:]` 或重建 list |
| 8 | 闭包 | `[lambda: i for i in ...]` | `[lambda i=i: i ...]` |
| 9 | 浮点比较 | `0.1+0.2 == 0.3` | `math.isclose` / `Decimal` |
| 10 | 拼字符串 | 循环 `s += x` | `"".join(parts)` |
| 11 | 文件编码 | `open(p)` | `open(p, encoding="utf-8")` |
| 12 | CSV | 不写 `newline=""` | `open(..., newline="")` |
| 13 | JSON 中文 | `json.dumps(d)` | `ensure_ascii=False` |
| 14 | 正则 | `"\d+"` | `r"\d+"` |
| 15 | 异步阻塞 | 协程里 `time.sleep`/`requests` | `asyncio.sleep` / `httpx` / `to_thread` |
| 16 | 多线程计数 | `count += 1` 无锁 | `threading.Lock` / `Queue` |
| 17 | Windows 多进程 | 顶层直接跑 | 包 `if __name__ == "__main__":` |
| 18 | 导入 | 脚本里 `from ..x import y` 直接跑 | `python -m 包.模块` |
| 19 | 模块命名 | 自己写 `json.py`/`random.py` | 换名，别遮蔽标准库 |
| 20 | 类属性 | `class A: items = []` | 放 `__init__` 或 `field(default_factory=list)` |
| 21 | 异常 | `except:` / `except Exception: pass` | 捕获具体类型，记录并处理 |
| 22 | 可变对象做 key | `{k: v for k in [[1]]}` | 用 tuple |
| 23 | 比较链 | `a < b < c` 误以为逐个比较 | 它等价 `a<b and b<c`（其实是优点） |
| 24 | 整数除法 | 以为 `/` 得整数 | 整除用 `//`，注意负数向下取整 |
| 25 | 迭代器复用 | 生成器遍历两次 | 第二次为空，需要就 `list()` |

---

## 二十、语法速查表

### 20.1 基础

```python
x = 1; y = "s"; z = None; b = True
a, b = 1, 2                  # 多赋值
a, b = b, a                  # 交换
x: int = 1                   # 注解
print(f"{x}")                # f-string
s = """多行"""
type(x); isinstance(x, int); len(s)
int("1"); float("1.5"); str(1); bool(0)
```

### 20.2 容器

```python
lst = [1, 2]; lst.append(3); lst.extend([4]); lst.pop(); lst[0]; lst[-1]
tup = (1, 2); one = (1,)
d = {"a": 1}; d.get("b", 0); d["c"] = 3; d.items(); d.keys(); d.values()
s = {1, 2}; s.add(3); s.discard(1); s | {4}; s & {2}
seq[1:3]; seq[::-1]; seq[::2]
[x*2 for x in lst if x > 1]
{k: v for k, v in d.items()}
{x % 2 for x in lst}
(x*2 for x in lst)           # 生成器
```

### 20.3 控制流

```python
if a and not b:
    ...
elif c:
    ...
else:
    ...

for i in range(5): ...
for i, v in enumerate(lst, 1): ...
for a, b in zip(xs, ys): ...
while cond: ...

for x in xs:
    if skip:
        continue
    if stop:
        break
else:                        # 没 break 才执行
    ...

with open(p, encoding="utf-8") as f:
    ...

match v:
    case 1 | 2:
        ...
    case _:
        ...
```

### 20.4 函数

```python
def f(a, b=1, *args, c, d=2, **kwargs) -> int:
    """doc"""
    return a

f(1, 2, 3, c=4, e=5)
lambda x: x * 2
sorted(xs, key=lambda x: x[1], reverse=True)
map(f, xs); filter(f, xs); sum(xs); any(xs); all(xs); max(xs, key=f)
```

### 20.5 类

```python
class A(Base):
    attr = 1
    def __init__(self, x):
        super().__init__()
        self.x = x
    def m(self): ...
    @classmethod
    def cm(cls): ...
    @staticmethod
    def sm(): ...
    @property
    def p(self): ...
    @p.setter
    def p(self, v): ...

@dataclass
class P:
    x: int
    y: int = 0
```

### 20.6 异常

```python
try: ...
except (ValueError, KeyError) as e: ...
except Exception as e: ...
else: ...
finally: ...
raise ValueError("msg")
raise RuntimeError("msg") from e
class MyError(Exception): pass
```

### 20.7 文件 / JSON / 路径

```python
with open(p, "r", encoding="utf-8") as f: data = f.read()
with open(p, "w", encoding="utf-8") as f: f.write(s)
for line in open(p, encoding="utf-8"): ...
json.dumps(d, ensure_ascii=False, indent=2); json.loads(s)
json.dump(d, f, ensure_ascii=False); json.load(f)
Path(p).exists(); Path(p).read_text(encoding="utf-8")
Path(p).parent.mkdir(parents=True, exist_ok=True)
```

### 20.8 异步

```python
async def f():
    await g()
    async with session.get(url) as r:
        ...
    async for chunk in stream:
        ...

async def main():
    await asyncio.gather(t1, t2)
    task = asyncio.create_task(coro)
    await asyncio.wait_for(coro, timeout=3)
    await asyncio.to_thread(blocking_fn, arg)

asyncio.run(main())
```

### 20.9 常用命令

```bash
python -m venv .venv
.venv\Scripts\activate              # Windows
source .venv/bin/activate           # Linux/macOS
python -m pip install -r requirements.txt
python -m pip install -i https://mirrors.aliyun.com/pypi/simple/ 包名
python -m pip config set global.index-url https://mirrors.aliyun.com/pypi/simple/
python -m pytest -v
python -m cProfile -s cumtime main.py
uv venv && uv pip install fastapi && uv run python main.py
```

---

## 附录：推荐学习顺序

1. 第一~五章：语法 + 容器，两天过一遍，用 `python -i` 边敲边验证。
2. 第六~七章：函数 + 类，重点写 3 个小类（带 `__eq__`、`property`、继承）。
3. 第八~九章：生成器 + 装饰器，手写一个 `@retry` 和一个分批读文件。
4. 第十~十三章：异常/模块/标准库/IO，够用就行，用到再查。
5. 第十四章：asyncio，写完 010 FastAPI 文档后回来看，会更有感觉。
6. 第十五章：工程化，照着自己项目搭一遍 pyproject + pytest + ruff。

**配套文档**：010 FastAPI（async 路由）、011 LangChain（`ainvoke`/链式调用）、012 LangGraph（节点并行）。
