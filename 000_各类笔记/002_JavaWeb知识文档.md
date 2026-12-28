---
title: JavaWeb 知识文档
tags: [JavaWeb, HTML, CSS, JavaScript, Vue, Ajax, Maven, Tomcat, HTTP, Servlet, SpringBoot, JDBC, MVC, 面试]
created: 2026-12-28
---

# JavaWeb 知识文档

> 章节顺序严格按课程 xmind 大纲：**前端（HTML&CSS → JavaScript → Vue+Ajax）→ 后端（Maven → Web 基础知识 → SpringBootWeb）**，其后补 JDBC、MVC 三层、部署调试、前端工程化四个大纲外章节，最后是高频面试点合集 + 面试清单 + 坑表 + 速查表。
> 学习目标：能把**一次请求从浏览器到数据库再回到浏览器**这条链路讲完整；能答对 HTTP、Cookie/Session/Token、转发/重定向、Filter/Interceptor、跨域这五道必问题。

---

## 〇、先看全局：一次请求到底走了哪些路

这张图是整份文档的目录，后面每一章都是在放大其中某一格。

```
浏览器地址栏输入  http://localhost:8080/app/user/list?page=1
        │
        ▼
[1] DNS 解析：localhost → 查 hosts 文件 → 127.0.0.1（没有 hosts 才走 DNS 服务器）
        │
        ▼
[2] TCP 三次握手：与 127.0.0.1:8080 建立连接（HTTP/1.1 默认长连接）
        │
        ▼
[3] 浏览器发 HTTP 请求报文
        GET /app/user/list?page=1 HTTP/1.1
        Host: localhost:8080
        Cookie: JSESSIONID=xxxx
        Accept: application/json
        │
        ▼
[4] Tomcat Connector（Coyote）监听 8080 → 解析报文 → 封装成 HttpServletRequest / HttpServletResponse
        │
        ▼
[5] Mapper 组件按 URL 找容器：Context(/app) → Wrapper → 命中的 Servlet
        │
        ▼
[6] Filter 链（字符编码 / 登录校验 / 日志）—— 全部 doFilter 通过才进 Servlet
        │
        ▼
[7] Servlet.service() → DispatcherServlet → Controller → Service
        │
        ▼
[8] Mapper/DAO → JDBC 从连接池借 Connection → 发 SQL → MySQL 执行 → ResultSet
        │
        ▼
[9] 结果封装成对象 → Jackson 序列化成 JSON → 写入 Response
        │
        ▼
[10] Filter 回程逻辑（记录耗时）→ Tomcat 拼装响应报文 → 写回 socket
        │
        ▼
[11] 浏览器拿到 200 + JSON → 前端 Vue 渲染 → 用户看到列表
```

**记住三段职责**，后面所有面试题都能挂到这三段上：

| 阶段 | 谁负责 | 出问题时的典型现象 |
| --- | --- | --- |
| 前端 | HTML/CSS/JS/Vue + 浏览器 | 白屏、样式错乱、跨域报错、参数没传过去 |
| 传输 | HTTP + Tomcat + 网络 | 404、405、502、超时、跨域预检失败 |
| 后端 | Servlet/SpringMVC + Service + JDBC | 500、数据不对、事务没回滚、慢 SQL |

---

# 第一部分 前端

## 一、HTML & CSS

### 1.1 HTML 是什么

HTML（HyperText Markup Language）是**超文本标记语言**，负责页面的**结构**。它只是标记，不是编程语言——没有变量、没有循环、没有判断。

一个最小页面：

```html
<!DOCTYPE html>          <!-- 声明 H5 文档类型，不写会进怪异模式 -->
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">                          <!-- 必须写在最前面，否则中文乱码 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  <!-- 移动端适配 -->
    <title>页面标题</title>
</head>
<body>
    <h1>一级标题</h1>
    <p>段落</p>
</body>
</html>
```

### 1.2 常用标签

| 分类 | 标签 | 说明 |
| --- | --- | --- |
| 标题 | `h1`~`h6` | 一个页面只建议一个 `h1`（SEO） |
| 段落 | `p` | 自带上下间距 |
| 换行 / 分割线 | `br` / `hr` | 单标签，没有闭合 |
| 文本语义 | `strong`(粗) `em`(斜) `del`(删除线) `ins`(下划线) `mark`(高亮) | 语义化写法，比 `b`/`i` 好 |
| 容器 | `div`（块级） / `span`（行内） | 没有语义，纯布局用 |
| 链接 | `a href="..." target="_blank"` | `target="_blank"` 建议加 `rel="noopener"` |
| 图片 | `img src alt width height` | `alt` 是图片加载失败时的替代文字，无障碍必需 |
| 列表 | `ul>li`（无序） `ol>li`（有序） `dl>dt>dd`（自定义） | 导航菜单用 `ul` |
| 语义标签 | `header` `nav` `main` `section` `article` `aside` `footer` | H5 新增，见 1.5 |
| 多媒体 | `video` `audio` `source` | `controls` 属性显示控件 |
| 表单 | `form` `input` `select` `textarea` `button` `label` | 见 1.3 |

**块级 vs 行内**（面试常问）

| | 块级 block | 行内 inline |
| --- | --- | --- |
| 典型标签 | `div p h1 ul li form` | `span a strong img input` |
| 独占一行 | 是 | 否，多个并排 |
| 能设宽高 | 是 | 否（`img`/`input` 例外，属于替换元素） |
| 盒模型 | 完整 | 上下 margin 不生效 |

`display` 可以互转：`display: block / inline / inline-block / flex / none`。

### 1.3 表单（后端最关心的一块）

```html
<form action="/app/user/login" method="post" enctype="application/x-www-form-urlencoded">
    <label for="username">用户名</label>
    <input type="text" id="username" name="username" placeholder="请输入用户名" required>

    <label for="pwd">密码</label>
    <input type="password" id="pwd" name="password" minlength="6" required>

    <input type="radio" name="gender" value="1" checked> 男
    <input type="radio" name="gender" value="0"> 女

    <input type="checkbox" name="hobby" value="java"> Java
    <input type="checkbox" name="hobby" value="vue"> Vue

    <select name="city">
        <option value="bj">北京</option>
        <option value="sh">上海</option>
    </select>

    <textarea name="remark" rows="3"></textarea>
    <input type="file" name="avatar">
    <input type="date" name="birthday">
    <input type="hidden" name="token" value="abc123">

    <button type="submit">提交</button>
    <button type="reset">重置</button>
</form>
```

**必记规则**

| 规则 | 为什么 |
| --- | --- |
| **`name` 属性是提交的关键**，没有 `name` 后端收不到 | 后端靠 `name` 取值：`request.getParameter("username")` |
| 单选/复选的 `name` 要相同，靠 `value` 区分 | 不写 `value` 提交的是 `on` |
| `enctype` 默认 `application/x-www-form-urlencoded` | **上传文件必须改成 `multipart/form-data`**，否则后端拿不到文件 |
| `method` 默认是 **GET** | 有敏感数据/长度大必须写 `POST` |
| `label for` 要和 input 的 `id` 一致 | 点文字也能聚焦输入框 |

**GET 提交 vs POST 提交的表单差异**

| | GET（默认） | POST |
| --- | --- | --- |
| 参数位置 | 拼在 URL 后面 `?a=1&b=2` | 放在请求体 |
| 可见性 | 地址栏能看到 | 看不到（但 F12 能看到，不算加密） |
| 长度 | 受浏览器/服务器 URL 长度限制（约 2KB~8KB） | 理论无限制（受 `maxPostSize` 限制） |
| 可收藏/可刷新重提交 | 可收藏，刷新无害 | 刷新会弹"重新提交表单" |
| 幂等 | 是 | 否 |

### 1.4 表格

```html
<table border="1">
    <caption>用户列表</caption>
    <thead>
        <tr><th>ID</th><th>姓名</th><th>操作</th></tr>
    </thead>
    <tbody>
        <tr><td>1</td><td>张三</td><td><a href="/del?id=1">删除</a></td></tr>
        <tr><td colspan="2">合计</td><td>1 条</td></tr>   <!-- 跨列 -->
    </tbody>
</table>
```

| 标签 | 作用 |
| --- | --- |
| `thead` / `tbody` / `tfoot` | 表头/表体/表尾，便于样式和语义 |
| `th` | 表头单元格，默认加粗居中 |
| `colspan` | 横向跨列 |
| `rowspan` | 纵向跨行 |

> 表格只用于**展示数据**。页面布局用 `div + flex/grid`，别用表格套。

### 1.5 语义化

用**含义正确的标签**，而不是一堆 `div`。

```html
<!-- 差：看不出结构 -->
<div class="header"><div class="nav">...</div></div>
<div class="content"><div class="post">...</div></div>

<!-- 好：标签本身说明含义 -->
<header>
    <nav>...</nav>
</header>
<main>
    <article>...</article>
    <aside>侧边栏</aside>
</main>
<footer>版权</footer>
```

**好处**：① 利于 SEO（爬虫能读懂结构）② 利于无障碍（读屏软件）③ 代码可读性好，团队协作清晰 ④ 移动端/其他设备更容易适配。

### 1.6 CSS 选择器

| 选择器 | 写法 | 说明 | 优先级权重 |
| --- | --- | --- | --- |
| 标签 | `div` | 所有 div | 1 |
| 类 | `.box` | 最常用 | 10 |
| ID | `#app` | 页面内唯一 | 100 |
| 通配 | `*` | 所有元素，性能差 | 0 |
| 并集 | `h1, h2` | 一起设样式 | — |
| 交集 | `div.box` | 既是 div 又有 box 类 | 11 |
| 后代 | `ul li` | ul 里所有 li（含孙子） | 相加 |
| 子代 | `ul > li` | 只直接子元素 | 相加 |
| 相邻兄弟 | `h1 + p` | 紧挨着的下一个 | 相加 |
| 通用兄弟 | `h1 ~ p` | 后面所有同级 p | 相加 |
| 属性 | `input[type="text"]` | 表单常用 | 10 |
| 伪类 | `:hover` `:first-child` `:nth-child(2n)` `:focus` `:checked` | 状态 | 10 |
| 伪元素 | `::before` `::after` `::placeholder` | 生成内容 | 1 |
| 群组否定 | `:not(.active)` | 排除 | 取括号内 |

**优先级口诀**：`!important > 行内 style > ID > 类/属性/伪类 > 标签/伪元素 > 通配`

同级时**后写的赢**（层叠）。想省事就少用 `!important`，它会把后续维护变成地狱。

```css
/* 常用组合：清除默认样式 + 统一盒模型 */
* { margin: 0; padding: 0; box-sizing: border-box; }
```

### 1.7 样式引入方式（三种）

| 方式 | 写法 | 作用范围 | 优先级 | 场景 |
| --- | --- | --- | --- | --- |
| 行内样式 | `<div style="color:red">` | 当前标签 | 最高（除非 `!important`） | 动态计算、临时调试 |
| 内部样式 | `<style>` 写在 `head` | 当前页面 | 中 | 单页 demo |
| 外部样式 | `<link rel="stylesheet" href="a.css">` | 多页面共用 | 低（看引入顺序） | **项目标准做法** |

```html
<link rel="stylesheet" href="/css/index.css">
```

`@import` 也能引入，但它是**串行加载**（必须等 CSS 下载完才继续），会阻塞渲染，项目里别用。

### 1.8 常用属性

| 分类 | 属性 | 常用值 |
| --- | --- | --- |
| 文字 | `color` `font-size` `font-weight` `font-family` `text-align` `line-height` `text-decoration` | `#333` `16px` `700` `center` `1.5` `none` |
| 背景 | `background-color` `background-image` `background-size` `background-position` | `cover` `center` |
| 尺寸 | `width` `height` `max-width` `min-height` | `100%` `100vw` |
| 边框 | `border` `border-radius` `box-shadow` | `1px solid #ddd` `8px` |
| 间距 | `margin`（外） `padding`（内） | `10px 20px`（上下 左右） |
| 布局 | `display` `position` `float` `flex` `grid` `z-index` | 见下 |
| 溢出 | `overflow` | `hidden` `auto` `scroll` |
| 过渡 | `transition` `transform` `animation` | `all .3s` |

**position 五种定位**

| 值 | 参照物 | 是否脱离文档流 | 典型用途 |
| --- | --- | --- | --- |
| `static` | 默认，无定位 | 否 | — |
| `relative` | 自身原位置 | 否（占位保留） | 给绝对定位的子孙当参照 |
| `absolute` | 最近的已定位祖先（否则 `html`） | 是 | 弹窗、角标、下拉菜单 |
| `fixed` | 浏览器视口 | 是 | 顶部导航、回到顶部按钮 |
| `sticky` | 滚动到阈值后变 fixed | 否 | 吸顶表头 |

**flex 常用**（现在布局首选）

```css
.box {
    display: flex;
    justify-content: space-between;  /* 主轴：start end center space-between space-around */
    align-items: center;             /* 交叉轴 */
    flex-wrap: wrap;                 /* 换行 */
    gap: 16px;
}
.box .item { flex: 1; }              /* 平分剩余空间 */
```

### 1.9 盒子模型（面试必问）

每个元素都是一个盒子，由内到外四层：

```
┌───────────────────────── margin（外边距，透明，不影响背景） ─────────────────────────┐
│  ┌────────────────────── border（边框） ──────────────────────┐                      │
│  │  ┌──────────────── padding（内边距） ────────────────┐     │                      │
│  │  │            content（内容区 width × height）        │     │                      │
│  │  └───────────────────────────────────────────────────┘     │                      │
│  └────────────────────────────────────────────────────────────┘                      │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

**两种盒模型**（这是考点）

| | `content-box`（标准/W3C，默认） | `border-box`（IE/怪异） |
| --- | --- | --- |
| `width` 指的是 | 只有内容区 | 内容 + padding + border |
| 设 `width:200px; padding:10px; border:1px` 实际占宽 | 200 + 20 + 2 = **222px** | **200px**（内容被压缩成 178px） |
| 布局感受 | 改 padding 会撑大盒子，算起来烦 | 所见即所得，改 padding 不撑破布局 |

```css
* { box-sizing: border-box; }   /* 项目里几乎都这么设 */
```

**margin 塌陷 / 合并**（常被追问）

- 相邻兄弟元素：上下 margin 会合并，取**较大值**，不是相加。
- 父子元素：父元素没有 padding/border 时，子的 `margin-top` 会"穿透"到父元素外面。
- 解决：父元素加 `overflow: hidden` / `padding-top` / `border-top`，或改用 flex 布局（flex 子项不塌陷）。

---

## 二、JavaScript

### 2.1 三大组成

```
                ┌───────────────────────────────┐
                │        JavaScript             │
                └───────────────┬───────────────┘
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
  ECMAScript               BOM                     DOM
  语法核心：               Browser Object Model    Document Object Model
  变量/类型/运算符/       浏览器窗口对象：        网页文档对象：
  流程控制/函数/对象      window location         document.getElementById
  (ES6/ES2015 起每年更新) history navigator       querySelector / 事件
                          screen setTimeout
```

| 组成 | 管什么 | 代表 API |
| --- | --- | --- |
| ECMAScript | 语言本身的语法和内置对象 | `let` / `const` / `Promise` / `Array` / `JSON` |
| BOM | 浏览器窗口，**没有标准**，各浏览器有差异 | `window.location.href`、`window.history.back()`、`alert()`、`localStorage` |
| DOM | 页面结构，有 W3C 标准 | `document.querySelector()`、`element.innerText`、`addEventListener` |

> 一句话区分：**ECMAScript 是"语言"，BOM 是"浏览器"，DOM 是"页面"。**

### 2.2 引入方式

| 方式 | 写法 | 场景 |
| --- | --- | --- |
| 内部 | `<script> console.log(1) </script>` | 单页测试 |
| 外部 | `<script src="/js/app.js"></script>` | **项目标准**，可缓存、可复用 |
| 行内（事件属性） | `<button onclick="fn()">` | 不推荐，难维护 |

**位置很关键**：`<script>` 会**阻塞 HTML 解析**（要下载并执行完才继续解析）。

```html
<!-- 差：放在 head 里，此时 body 还没解析，document.querySelector 拿到 null -->
<head><script src="app.js"></script></head>

<!-- 好 1：放在 body 末尾 -->
<body>...</body>
<script src="app.js"></script>

<!-- 好 2：defer —— 异步下载，DOM 解析完后按顺序执行（推荐） -->
<script src="app.js" defer></script>

<!-- async —— 异步下载，下载完立即执行，顺序不保证（适合统计脚本） -->
<script src="stat.js" async></script>
```

| 属性 | 下载 | 执行时机 | 顺序 |
| --- | --- | --- | --- |
| 无 | 同步阻塞 | 立即 | 保证 |
| `defer` | 并行 | DOM 解析完 | **保证** |
| `async` | 并行 | 下载完就执行 | 不保证 |

### 2.3 书写规范

```javascript
// 1. 语句结尾加分号（可选，但混用易踩 ASI 坑：return 后换行会被自动补分号）
// 2. 变量一律 const 优先，需要改再用 let，永不用 var
const BASE_URL = '/app';      // 常量全大写
let count = 0;

// 3. 命名：小驼峰 handleClick / 类名大驼峰 UserService / 常量全大写
// 4. 严格比较 ===，不用 ==（'1' == 1 为 true，'1' === 1 为 false）
// 5. 单个文件一个模块，导出用 export
```

### 2.4 输出语句

| 语句 | 输出到 | 用途 |
| --- | --- | --- |
| `console.log(x)` | 浏览器控制台 | **调试主力**，F12 → Console |
| `console.error/warn/info(x)` | 控制台（带颜色） | 分级日志 |
| `console.table(arr)` | 控制台表格 | 看对象数组 |
| `alert(x)` | 弹窗 | 简单提示，会阻塞 |
| `document.write(x)` | 直接写进页面 | 只在页面加载期有效，会覆盖整页，别用 |
| `element.innerText = x` | 写进 DOM 节点 | 真正把内容显示到页面上 |

```javascript
const user = { id: 1, name: '张三' };
console.log(user);          // {id: 1, name: '张三'}
console.table([user]);      // 表格展示，看列表数据最爽
document.querySelector('#tip').innerText = '登录成功';
```

### 2.5 基础语法

#### 2.5.1 变量与声明

| 关键字 | 作用域 | 变量提升 | 重复声明 | 可重新赋值 |
| --- | --- | --- | --- | --- |
| `var` | 函数作用域 | 有（值为 `undefined`） | 允许 | 是 |
| `let` | 块级 `{}` | 有但**暂时性死区**（TDZ） | 报错 | 是 |
| `const` | 块级 | 同上 | 报错 | 否（对象内部属性可改） |

```javascript
if (true) { var a = 1; let b = 2; }
console.log(a);   // 1  —— var 泄漏到外面
console.log(b);   // ReferenceError —— let 只在块里

const user = { name: 'A' };
user.name = 'B';  // 可以：const 锁的是引用，不是内容
// user = {};     // 报错
```

#### 2.5.2 数据类型

| 分类 | 类型 | 说明 | 示例 |
| --- | --- | --- | --- |
| 基本（原始） | `number` | 所有数字都是浮点，`NaN` 也是 number | `1`、`1.5`、`NaN` |
| | `string` | 单/双/反引号（模板字符串） | `` `你好${name}` `` |
| | `boolean` | | `true` / `false` |
| | `undefined` | 声明未赋值 | `let a;` |
| | `null` | 主动置空 | `let a = null;` |
| | `symbol` | ES6，唯一值 | `Symbol('id')` |
| | `bigint` | ES2020 | `10n` |
| 引用 | `object` | 含数组、函数、Date、Map… | `{}`、`[]`、`function(){}` |

```javascript
typeof 1            // 'number'
typeof 'a'          // 'string'
typeof undefined    // 'undefined'
typeof null         // 'object'  ← 历史 bug，面试爱问
typeof []           // 'object'  ← 数组也是 object
Array.isArray([])   // true  ← 判断数组用这个
typeof function(){} // 'function'
```

**隐式转换坑**

```javascript
'1' + 1        // '11'   + 号遇字符串就拼接
'1' - 1        // 0      其他运算符转数字
1 == '1'       // true   宽松相等会转类型
null == undefined  // true
NaN == NaN     // false  ← 判断 NaN 用 Number.isNaN()
0.1 + 0.2      // 0.30000000000000004  浮点精度，金额用整数分存
```

#### 2.5.3 运算符

| 类别 | 运算符 |
| --- | --- |
| 算术 | `+ - * / % **` |
| 比较 | `> < >= <= == != === !==` |
| 逻辑 | `&&` `\|\|` `!`（短路求值，`a && b()` 常用作判空后调用） |
| 赋值 | `= += -= *= /=` |
| 三元 | `条件 ? 值1 : 值2` |
| 其他 | `??`（空值合并，只有 null/undefined 才取右）、`?.`（可选链，`obj?.a?.b`） |

```javascript
const name = user?.name ?? '匿名';   // 比 || 安全：0 和 '' 不会被误判
```

#### 2.5.4 流程控制

```javascript
// if / else if / else
if (score >= 90) { level = 'A'; }
else if (score >= 60) { level = 'B'; }
else { level = 'C'; }

// switch：注意 case 穿透，必须 break
switch (status) {
    case 1: console.log('待支付'); break;
    case 2: console.log('已支付'); break;
    default: console.log('未知');
}

// for
for (let i = 0; i < 3; i++) { console.log(i); }

// for...of：遍历值（数组、字符串、Map、Set）
for (const item of [10, 20]) { console.log(item); }

// for...in：遍历键（对象属性名，数组会拿到索引字符串）
for (const key in { a: 1, b: 2 }) { console.log(key, obj[key]); }

// forEach：不能 break，注意它与 for 的区别（面试常问）
[1, 2, 3].forEach((v, i, arr) => console.log(v, i, arr));

// while / do-while
while (n < 5) { n++; }
do { n--; } while (n > 0);
```

### 2.6 函数

```javascript
// 1. 声明式（有提升，可在定义前调用）
function add(a, b) { return a + b; }

// 2. 函数表达式（不提升）
const sub = function (a, b) { return a - b; };

// 3. 箭头函数（ES6）—— 没有自己的 this，继承外层
const mul = (a, b) => a * b;
const obj = () => ({ id: 1 });       // 返回对象要加括号

// 4. 默认参数 + 剩余参数
function sum(...nums) { return nums.reduce((a, b) => a + b, 0); }
function hello(name = '访客') { return `你好 ${name}`; }
```

**普通函数 vs 箭头函数的 this**（高频）

```javascript
const user = {
    name: '张三',
    say()  { console.log(this.name); },   // this = user     → 张三
    say2() { setTimeout(() => console.log(this.name), 0); } // 箭头继承 say2 的 this → 张三
};
const f = user.say;
// f();  // undefined —— this 丢失，这就是要 bind 的原因
const g = user.say.bind(user);
g();     // 张三
```

| | 普通函数 | 箭头函数 |
| --- | --- | --- |
| `this` | 调用时决定（谁调用指向谁） | 定义时继承外层，**改不了** |
| `arguments` | 有 | 没有，用 `...args` |
| 能否 `new` | 能 | 不能 |
| 能否当构造函数/原型方法 | 能 | 不建议 |

### 2.7 对象

#### 2.7.1 自定义对象

```javascript
// 字面量（最常用）
const user = {
    id: 1,
    name: '张三',
    tags: ['java', 'vue'],
    say() { return `${this.name} 说你好`; },      // 方法简写
    get upperName() { return this.name.toUpperCase(); }  // getter
};

user.age = 20;                 // 动态加属性
delete user.age;               // 删属性
user.say();

// 三种遍历
Object.keys(user);             // ['id','name','tags','say']
Object.values(user);
Object.entries(user);          // [['id',1], ...]

// 解构 + 展开（Vue/React 里天天用）
const { id, name: userName, ...rest } = user;
const copy = { ...user, age: 18 };

// 构造函数（老写法，了解即可）
function Person(name) { this.name = name; }
const p = new Person('李四');
// class 写法
class Student {
    constructor(name) { this.name = name; }
    hello() { return `我是 ${this.name}`; }
}
```

#### 2.7.2 内置对象

| 对象 | 常用方法 | 说明 |
| --- | --- | --- |
| `Array` | `push/pop/shift/unshift` `slice/splice` `map/filter/reduce/find/findIndex/some/every` `includes/join/sort/reverse` `flat` | **`map/filter/reduce` 必须会** |
| `String` | `length/indexOf/includes/startsWith/endsWith/slice/substring/substr/split/replace/replaceAll/trim/toUpperCase` | 字符串不可变，方法都返回新串 |
| `Number` | `toFixed(2)` `parseInt` `parseFloat` `Number()` | `toFixed` 返回字符串 |
| `Math` | `Math.round/floor/ceil/random/max/min/abs/pow` | `Math.random()` 是 [0,1) |
| `Date` | `new Date()` `getFullYear/getMonth/getDate/getTime` `toLocaleString` | `getMonth()` **从 0 开始** |
| `JSON` | `JSON.stringify(obj)` `JSON.parse(str)` | 前后端数据交换标准 |
| `RegExp` | `/^\d{11}$/.test(str)` `str.replace(/\s/g, '')` | 校验手机号/邮箱 |
| `Map/Set` | `new Map().set(k,v).get(k)` `new Set([1,1,2])` | Set 去重：`[...new Set(arr)]` |

```javascript
// 最常考的四个数组方法
const list = [{ id: 1, age: 20 }, { id: 2, age: 30 }];
const ids   = list.map(u => u.id);              // [1, 2]       映射
const adults= list.filter(u => u.age >= 25);    // [{id:2,..}]  过滤
const total = list.reduce((sum, u) => sum + u.age, 0);  // 50    归约
const one   = list.find(u => u.id === 2);       // {id:2,...}   查找首个

// splice 会改原数组，slice 不会（面试爱考）
const arr = [1, 2, 3, 4];
arr.slice(1, 3);        // [2,3]  原数组不变
arr.splice(1, 2);       // 返回 [2,3]，原数组变 [1,4]
```

### 2.8 JS 事件监听

```javascript
const btn = document.querySelector('#btn');

// 1. 推荐：addEventListener（可绑多个，可指定阶段，可移除）
function handleClick(e) {
    console.log('点击了', e.target);   // e.target 是真正触发的元素
    e.preventDefault();                // 阻止默认行为（如 a 跳转、表单提交）
    e.stopPropagation();               // 阻止冒泡
}
btn.addEventListener('click', handleClick);
btn.removeEventListener('click', handleClick);   // 移除必须传同一个函数引用

// 2. DOM0 方式（会覆盖前一个）
btn.onclick = () => console.log('只保留最后一个');

// 3. 事件委托：绑在父元素上，靠冒泡统一处理（列表渲染必用）
document.querySelector('#list').addEventListener('click', e => {
    if (e.target.matches('.del')) {
        e.target.closest('li').remove();
    }
});
```

**三个阶段**：捕获（window → target）→ 目标 → 冒泡（target → window）。`addEventListener(type, fn, true)` 第三参为 `true` 时在捕获阶段触发。

**常用事件**

| 类型 | 事件 |
| --- | --- |
| 鼠标 | `click` `dblclick` `mousedown` `mouseup` `mouseover` `mouseout` `mousemove` |
| 键盘 | `keydown` `keyup` `keypress`（`e.key` / `e.keyCode`） |
| 表单 | `submit` `reset` `input` `change` `focus` `blur` |
| 页面 | `DOMContentLoaded`（DOM 就绪）、`load`（含图片资源）、`scroll`、`resize` |
| 移动/其他 | `touchstart` `touchend` `dragstart` `drop` |

### 2.9 JS 模块化（export / import）

一个文件一个模块，用 `export` 暴露、`import` 引入。**必须用 `<script type="module">`**，否则浏览器报 `Cannot use import statement outside a module`。

```javascript
// utils/request.js —— 具名导出（推荐，导多个）
export const BASE_URL = '/app';
export function get(url) { return fetch(BASE_URL + url).then(r => r.json()); }
export default function request(config) { /* ... */ }   // 默认导出只能一个

// main.js —— 引入
import request, { BASE_URL, get } from './utils/request.js';   // 默认 + 具名
import * as api from './utils/request.js';                     // 整体引入
import './style.css';                                          // 只执行不取值
```

```html
<script type="module" src="/js/main.js"></script>
```

| 写法 | 说明 |
| --- | --- |
| `export const a = 1` | 具名导出，可多个 |
| `export default fn` | 默认导出，一个模块仅一个，引入时名字随意 |
| `import { a } from './x.js'` | 具名引入，名字必须对上 |
| `import x from './x.js'` | 默认引入 |
| `import * as m from './x.js'` | 命名空间引入 |
| `export { a as b }` | 改名导出 |

**模块化的意义**：① 避免全局变量污染 ② 依赖关系显式（谁能用谁一目了然）③ 支持按需加载和 tree-shaking（打包时删掉没用的代码）。Vue/React 项目全靠这套，Vite 打包时也是按 ESM 静态分析。

---
## 三、Vue + Ajax

### 3.1 Vue 是什么 / 声明式渲染

Vue 是**渐进式 JavaScript 框架**：核心只做视图层，需要路由加 Vue Router、需要状态管理加 Pinia，可以按需渐进引入。

**命令式 vs 声明式**——这是理解 Vue 的分水岭：

```javascript
// 命令式（原生 DOM）：我告诉浏览器"怎么做"——先找元素，再改内容，再改属性
const el = document.querySelector('#msg');
el.innerText = '你好';

// 声明式（Vue）：我只描述"数据和视图的对应关系"，数据变了视图自动变
// 模板里写 {{ msg }}，我改 msg 的值就完事
```

```html
<!-- 用 CDN 直接体验，无需构建（学习/小项目足够） -->
<div id="app">
    <p>{{ msg }}</p>
    <p>{{ user.name }} 今年 {{ user.age }} 岁</p>
    <p>{{ 1 + 1 }}</p>                    <!-- 支持简单表达式，不支持语句 -->
</div>
<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
<script>
const { createApp, ref, reactive } = Vue;
createApp({
    setup() {
        const msg  = ref('你好，Vue');           // 基本类型用 ref
        const user = reactive({ name: '张三', age: 20 }); // 对象用 reactive
        return { msg, user };                    // 必须 return 才能被模板用
    }
}).mount('#app');
</script>
```

**MVVM 模型**

```
    View（模板/HTML）  ←── 数据绑定 ──→  ViewModel（Vue 实例）  ←──→  Model（data/接口数据）
         用户看到的东西                   自动同步的中间层                业务数据
```

Vue 监听 Model 变化 → 自动更新 View；View 上的输入 → 通过 `v-model` 自动写回 Model。**你不用再手动操作 DOM**。

> Vue 3 的响应式原理：`ref/reactive` 用 **Proxy** 拦截 get/set。Vue 2 用的是 `Object.defineProperty`，改数组下标、加新属性都无法监听——这是 Vue 2 的著名坑。

### 3.2 指令

指令是 `v-` 开头的特殊属性，用来把数据"绑"到 DOM 上。

| 指令 | 作用 | 示例 |
| --- | --- | --- |
| `v-text` | 设置文本（会覆盖原内容，不解析 HTML） | `v-text="msg"` |
| `v-html` | 设置 HTML（**XSS 风险，只用于可信内容**） | `v-html="richText"` |
| `v-show` | 切 `display:none`，DOM 还在 | `v-show="visible"` |
| `v-if` / `v-else-if` / `v-else` | 真删/重建 DOM | `v-if="score>90"` |
| `v-for` | 循环渲染，**必须加 `:key`** | `v-for="(item, i) in list" :key="item.id"` |
| `v-on` / `@` | 绑定事件 | `@click="handleClick(item)"` |
| `v-bind` / `:` | 绑定属性（单向：数据→视图） | `:src="imgUrl"` `:class="{active: isOn}"` |
| `v-model` | 双向绑定（表单专用） | `v-model="form.username"` |
| `v-slot` / `#` | 插槽内容 | `<template #header>` |
| `v-once` | 只渲染一次（性能优化） | `v-once` |
| `v-pre` | 跳过编译，原样显示 `{{ }}` | 展示模板代码时用 |
| `v-cloak` | 编译完成前隐藏（配合 CSS，避免闪烁） | `[v-cloak]{display:none}` |

```html
<div id="app">
    <!-- 条件：频繁切换用 v-show，条件很少变用 v-if -->
    <p v-if="type === 'A'">A 类</p>
    <p v-else-if="type === 'B'">B 类</p>
    <p v-else>其他</p>

    <!-- 列表：key 用唯一 id，别用 index（删中间项会错位） -->
    <ul>
        <li v-for="(u, index) in users" :key="u.id">
            {{ index + 1 }}. {{ u.name }}
            <button @click="remove(u.id)">删除</button>
        </li>
    </ul>

    <!-- 绑定：class 支持对象/数组写法 -->
    <div :class="{ active: isActive, 'text-red': hasError }"></div>
    <div :class="['box', isActive ? 'on' : '']"></div>

    <!-- 事件修饰符 -->
    <form @submit.prevent="onSubmit">        <!-- 阻止默认提交 -->
    <div @click.self="close">...</div>      <!-- 只点自己时触发 -->
    <a @click.stop="go">...</a>             <!-- 阻止冒泡 -->
</div>
```

**`v-if` vs `v-show`**（高频对比）

| | `v-if` | `v-show` |
| --- | --- | --- |
| 手段 | 增删 DOM 节点 | 改 `display` |
| 初始渲染开销 | 条件为假时不渲染，省 | 总会渲染，费 |
| 切换开销 | 大（要销毁/重建组件） | 小 |
| 适用 | 条件很少变（权限、登录态） | 频繁切换（tab、弹窗开关） |

### 3.3 双向绑定 `v-model`

```html
<input v-model="form.username">                      <!-- 等价于 :value + @input -->
<input v-model.lazy="form.username">                 <!-- 失焦/回车才同步 -->
<input v-model.number="form.age">                    <!-- 转数字，否则是字符串 -->
<input v-model.trim="form.username">                 <!-- 去首尾空格 -->

<input type="checkbox" v-model="form.agree">         <!-- 绑定布尔 -->
<input type="checkbox" value="java" v-model="form.hobbies">  <!-- 绑定数组 -->
<select v-model="form.city"><option value="bj">北京</option></select>
```

**原理**（面试爱问）：`v-model` 是语法糖

```
<input v-model="msg">
   ↓ 展开
<input :value="msg" @input="msg = $event.target.value">
```

Vue 2 对组件默认是 `value + input`，Vue 3 改成 `modelValue + update:modelValue`：

```html
<!-- 子组件 MyInput.vue -->
<script setup>
const props = defineProps(['modelValue']);
const emit  = defineEmits(['update:modelValue']);
</script>
<template>
    <input :value="modelValue" @input="emit('update:modelValue', $event.target.value)">
</template>

<!-- 父组件 -->
<MyInput v-model="msg" />
<MyInput v-model:title="pageTitle" />   <!-- 多个 v-model -->
```

### 3.4 组件

**单文件组件（SFC）**，一个 `.vue` 文件 = 模板 + 逻辑 + 样式：

```html
<!-- components/UserCard.vue -->
<script setup>
import { ref, defineProps, defineEmits } from 'vue';

// 父传子：props（只读，子组件不能改）
const props = defineProps({
    user: { type: Object, required: true },
    size: { type: String, default: 'md' }
});

// 子传父：emit 事件
const emit = defineEmits(['del', 'edit']);
const isOpen = ref(false);      // 组件自己的状态
</script>

<template>
    <div class="card" :class="size">
        <span>{{ user.name }}</span>
        <button @click="emit('edit', user.id)">编辑</button>
        <button @click="emit('del', user.id)">删除</button>
    </div>
</template>

<style scoped>
.card { border: 1px solid #ddd; padding: 8px; }
</style>
```

```html
<!-- 父组件使用 -->
<script setup>
import { ref } from 'vue';
import UserCard from './components/UserCard.vue';

const users = ref([{ id: 1, name: '张三' }]);
function onDel(id) { users.value = users.value.filter(u => u.id !== id); }
</script>

<template>
    <UserCard v-for="u in users" :key="u.id" :user="u" size="lg"
              @del="onDel" @edit="onEdit" />
</template>
```

**组件通信四种方式**

| 方式 | 方向 | 写法 |
| --- | --- | --- |
| props | 父 → 子 | 子 `defineProps`，父 `:user="u"` |
| emit | 子 → 父 | 子 `defineEmits(['del'])` + `emit('del', id)`，父 `@del="fn"` |
| 插槽 slot | 父 → 子（传模板） | 子 `<slot name="header">默认</slot>`，父 `<template #header>...</template>` |
| provide / inject | 跨层级（祖 → 孙） | 祖 `provide('key', v)`，孙 `inject('key')` |
| Pinia | 任意组件共享 | 全局状态库，中大型项目用 |

> `scoped` 样式只作用于当前组件（编译后加 `data-v-xxx` 属性选择器）。想穿透改子组件内部样式用 `:deep(.el-input__inner)`。

### 3.5 生命周期

Vue 3 **组合式 API**钩子（`<script setup>` 里直接用）：

| 阶段 | 钩子 | 典型用途 |
| --- | --- | --- |
| 实例创建前/后 | `setup()` 执行期间（没有 beforeCreate/created 了，逻辑写在 setup 顶层） | 初始化数据 |
| 挂载前 | `onBeforeMount` | 极少用 |
| **挂载完成** | `onMounted` | **发请求取列表、操作 DOM、初始化图表**（此时 DOM 已存在） |
| 更新前 | `onBeforeUpdate` | 更新前保存滚动位置 |
| 更新后 | `onUpdated` | 数据变化后操作 DOM（别在这里改状态，会死循环） |
| **卸载前** | `onBeforeUnmount` | **清除定时器、解绑事件、取消请求**（防内存泄漏） |
| 卸载后 | `onUnmounted` | 清理完毕 |
| keep-alive 专属 | `onActivated` / `onDeactivated` | 缓存组件进入/离开 |

```javascript
import { onMounted, onBeforeUnmount, ref } from 'vue';

const list = ref([]);
let timer = null;

onMounted(async () => {
    const res = await fetch('/app/user/list');
    list.value = await res.json();
    timer = setInterval(refresh, 30000);
});

onBeforeUnmount(() => {
    clearInterval(timer);      // 不清就是内存泄漏 + 报错
});
```

Vue 2 选项式对应关系：`beforeCreate` / `created` / `beforeMount` / `mounted` / `beforeUpdate` / `updated` / `beforeDestroy` / `destroyed`。

> **面试问"mounted 里为什么能拿到 DOM"**：因为 mounted 在首次渲染并把真实 DOM 插入页面之后才调用；`created` 时只有数据，DOM 还不存在。

### 3.6 路由（简述）

Vue Router 4 是官方路由，做**单页应用（SPA）的页面切换**：URL 变了但不刷新页面，只替换组件。

```javascript
// router/index.js
import { createRouter, createWebHistory } from 'vue-router';

const routes = [
    { path: '/', redirect: '/home' },
    { path: '/home', component: () => import('../views/Home.vue') },      // 懒加载
    { path: '/user/:id', component: () => import('../views/UserDetail.vue'), props: true },
    { path: '/:pathMatch(.*)*', component: () => import('../views/NotFound.vue') }
];

const router = createRouter({
    history: createWebHistory(),    // 干净 URL；createWebHashHistory() 是 #/home
    routes
});

// 全局前置守卫：登录校验的标准位置
router.beforeEach((to, from, next) => {
    const token = localStorage.getItem('token');
    if (to.path !== '/login' && !token) next('/login');
    else next();
});

export default router;
```

```html
<!-- App.vue -->
<router-link to="/home">首页</router-link>
<router-view></router-view>
```

```javascript
// 组件内取参数和跳转
import { useRoute, useRouter } from 'vue-router';
const route  = useRoute();       // 读：route.params.id / route.query.page
const router = useRouter();      // 写：router.push('/home') / router.replace()
```

| 模式 | URL 形态 | 需要服务端配置 | 说明 |
| --- | --- | --- | --- |
| history | `/user/1` | **需要**（Nginx `try_files` 回退 index.html） | 好看，主流 |
| hash | `/#/user/1` | 不需要 | `#` 后不发请求，兼容老浏览器 |

### 3.7 Ajax：三种发请求的方式

Ajax（Asynchronous JavaScript and XML）= **不刷新整页，用 JS 后台发请求并局部更新页面**。

#### 3.7.1 原生 XMLHttpRequest（了解原理）

```javascript
const xhr = new XMLHttpRequest();
xhr.open('POST', '/app/user/login');                 // 方法、URL
xhr.setRequestHeader('Content-Type', 'application/json');
xhr.onreadystatechange = function () {
    // readyState: 0 未初始化 1 已 open 2 已收到响应头 3 接收中 4 完成
    if (xhr.readyState === 4) {
        if (xhr.status >= 200 && xhr.status < 300) {
            console.log(JSON.parse(xhr.responseText));
        } else {
            console.error('失败', xhr.status);
        }
    }
};
xhr.send(JSON.stringify({ username: 'a', password: '1' }));
```

缺点：回调嵌套（回调地狱）、要手动判断状态、取消和超时处理麻烦。所以有了 axios / fetch。

#### 3.7.2 axios（项目主力）

```javascript
// 1. 基本用法
axios.get('/app/user/list', { params: { page: 1, size: 10 } })   // GET 参数用 params
     .then(res => console.log(res.data));

axios.post('/app/user', { name: '张三', age: 20 })               // POST 数据直接用对象（自动 JSON）
     .then(res => console.log(res.data));

// 2. 拦截器：统一加 token、统一处理错误（面试常问"怎么统一处理 401"）
const instance = axios.create({
    baseURL: '/app',
    timeout: 10000,
    headers: { 'Content-Type': 'application/json' }
});

instance.interceptors.request.use(config => {
    const token = localStorage.getItem('token');
    if (token) config.headers.Authorization = `Bearer ${token}`;
    return config;
});

instance.interceptors.response.use(
    res => {
        const { code, data, msg } = res.data;      // 后端统一响应体
        if (code === 200) return data;             // 直接返回业务数据
        alert(msg);
        return Promise.reject(new Error(msg));
    },
    err => {
        if (err.response?.status === 401) {        // 未登录/过期
            localStorage.removeItem('token');
            location.href = '/login';
        }
        return Promise.reject(err);
    }
);

// 3. async/await 写法（最常用）
async function loadList() {
    try {
        const list = await instance.get('/user/list', { params: { page: 1 } });
        users.value = list;
    } catch (e) {
        console.error(e);
    }
}
```

#### 3.7.3 fetch（浏览器原生，无需依赖）

```javascript
// fetch 返回的是 Response，需要再调 .json() 才拿到数据
const res = await fetch('/app/user/list?page=1', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: '张三' }),
    credentials: 'include'          // 跨域带 Cookie 必须写
});

if (!res.ok) throw new Error('HTTP ' + res.status);   // ★ fetch 不会因 4xx/5xx 而 reject
const data = await res.json();
```

**三者对比**（表格记住）

| | XMLHttpRequest | fetch | axios |
| --- | --- | --- | --- |
| 来源 | 浏览器原生 | 浏览器原生 | 第三方库 |
| 语法 | 事件回调，啰嗦 | Promise | Promise |
| 4xx/5xx 是否 reject | 否（要自己判断 status） | **否**（要判 `res.ok`） | **是**（走 catch） |
| 自动 JSON 解析 | 否 | 否（还要 `.json()`） | 是（`res.data`） |
| 请求/响应拦截器 | 无 | 无（要自己封装） | **有** |
| 取消请求 | `xhr.abort()` | `AbortController` | `CancelToken`/`signal` |
| 浏览器兼容 | 全 | 不支持 IE | 全（内部就是 XHR） |
| 项目选型 | 只在原理题里出现 | 轻量脚本、Service Worker | **企业项目默认** |

### 3.8 异步回调与 Promise

**回调地狱**：请求 A 成功后要请求 B，B 成功后要 C —— 层层嵌套，错误处理重复。

```javascript
// 回调地狱
getUser(id, user => {
    getOrders(user.id, orders => {
        getDetail(orders[0].id, detail => {
            render(detail);       // 缩进三层，改一个需求要命
        }, err => console.error(err));
    }, err => console.error(err));
}, err => console.error(err));
```

**Promise**：一个代表"未来结果"的对象，三种状态 `pending → fulfilled / rejected`，**状态一旦改变就不可逆**。

```javascript
const p = new Promise((resolve, reject) => {
    setTimeout(() => Math.random() > 0.5 ? resolve('成功') : reject(new Error('失败')), 100);
});

p.then(v => console.log(v))
 .catch(e => console.error(e.message))
 .finally(() => console.log('无论成败都执行'));   // 关 loading 放这里

// 链式调用解决嵌套
getUser(id)
    .then(user => getOrders(user.id))
    .then(orders => getDetail(orders[0].id))
    .then(render)
    .catch(err => console.error(err));       // 一个 catch 兜住全链
```

| 静态方法 | 行为 |
| --- | --- |
| `Promise.all([p1,p2])` | 全成功才成功，任一失败立即失败（**并发请求常用**） |
| `Promise.allSettled([...])` | 等全部结束，返回每个的成功/失败状态，不中断 |
| `Promise.race([...])` | 第一个结束的（成功或失败）决定结果（**超时控制常用**） |
| `Promise.any([...])` | 第一个**成功**的返回，全失败才 reject |
| `Promise.resolve(v)` / `reject(e)` | 快速造一个已敲定的 Promise |

```javascript
// 并发取三个接口，比串行快 3 倍
const [user, orders, notice] = await Promise.all([
    api.getUser(), api.getOrders(), api.getNotice()
]);

// 超时控制
const timeout = (ms) => new Promise((_, rej) => setTimeout(() => rej(new Error('超时')), ms));
await Promise.race([api.getSlowData(), timeout(3000)]);
```

**async / await**：Promise 的语法糖，让异步代码写得像同步。

```javascript
async function load() {           // async 函数返回值自动包成 Promise
    try {
        const user = await getUser(1);        // await 等结果，不阻塞主线程
        const orders = await getOrders(user.id);
        return orders;
    } catch (e) {
        console.error(e);                     // 等价于 .catch
    } finally {
        loading.value = false;
    }
}
```

> **面试点：`await` 后面跟的是什么？** 会把值转成 Promise 并等待其 settled；非 Promise 值直接当已 resolve 处理。`await` 只能在 `async` 函数或模块顶层使用（ES2022 顶层 await）。

**事件循环（顺手记）**：JS 单线程，同步代码走主栈；异步任务分**微任务**（Promise.then、queueMicrotask、MutationObserver）和**宏任务**（setTimeout、setInterval、I/O、事件回调）。每轮宏任务执行完，先把**微任务队列清空**，再取下一个宏任务。所以 `setTimeout(fn, 0)` 一定排在 `Promise.then` 之后。

### 3.9 跨域与 CORS

**什么是跨域**：浏览器**同源策略**限制——协议、域名、端口三者任一不同就是跨域。

| 页面地址 | 请求地址 | 是否跨域 | 原因 |
| --- | --- | --- | --- |
| `http://localhost:5173` | `http://localhost:8080/app` | **是** | 端口不同 |
| `http://a.com` | `https://a.com` | **是** | 协议不同 |
| `http://a.com` | `http://api.a.com` | **是** | 域名不同（子域也算） |
| `http://a.com:80` | `http://a.com` | 否 | 80 是 http 默认端口 |

> 跨域**不是请求没发出去，而是响应被浏览器拦下了**。F12 能看到请求 200，但 Console 报 `has been blocked by CORS policy`。所以"后端日志有记录但前端拿不到数据"是正常现象。

**为什么要有同源策略**：防止恶意站点用你的 Cookie 去调你的银行接口。限制的是**读取响应**，不是发送请求。

**解决方案**

| 方案 | 做法 | 适用 |
| --- | --- | --- |
| **CORS**（标准方案） | 后端返回 `Access-Control-Allow-*` 响应头 | 前后端分离，**主流** |
| 代理 | 开发用 Vite/webpack proxy；生产用 Nginx 反代 | 同源化，最简单 |
| JSONP | `<script src="...?callback=fn">` | 只支持 GET，老古董，别用 |
| 同源部署 | 前端打包后丢进后端 static 或同一 Nginx | 单机小项目 |

**CORS 关键响应头**

| 响应头 | 作用 |
| --- | --- |
| `Access-Control-Allow-Origin` | 允许的源，`*` 或具体域名（带 Cookie 时**不能为 `*`**） |
| `Access-Control-Allow-Methods` | 允许的方法，如 `GET,POST,PUT,DELETE` |
| `Access-Control-Allow-Headers` | 允许的自定义请求头，如 `Content-Type,Authorization` |
| `Access-Control-Allow-Credentials` | `true` 表示允许带 Cookie |
| `Access-Control-Max-Age` | 预检结果缓存秒数，减少 OPTIONS 次数 |

**简单请求 vs 预检请求**

- 简单请求：方法为 `GET/HEAD/POST`，且 `Content-Type` 仅限 `text/plain`、`multipart/form-data`、`application/x-www-form-urlencoded`。直接发，浏览器检查响应头即可。
- 否则（如 `Content-Type: application/json`、带 `Authorization`、用 `PUT/DELETE`）→ 浏览器先自动发一个 **OPTIONS 预检**，后端必须放行 OPTIONS 并返回上述头，才发真实请求。
- **这就是"POST 一个 json 接口却看到两个请求（OPTIONS + POST）"的原因**。

**Spring Boot 两种放行写法**

```java
// 方式一：全局配置（推荐）
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOriginPatterns("*")     // 允许携带 Cookie 时用 Patterns，不能用 "*"
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}

// 方式二：单个接口/控制器
@CrossOrigin(origins = "http://localhost:5173")
@RestController
public class UserController { }
```

```javascript
// Vite 开发代理：前端请求 /api 由 Vite 转发到 8080，浏览器看到的是同源
// vite.config.js
export default {
    server: {
        proxy: {
            '/api': { target: 'http://localhost:8080', changeOrigin: true, rewrite: p => p.replace(/^\/api/, '') }
        }
    }
};
```

---

# 第二部分 后端

## 四、Maven

### 4.1 Maven 是什么 / 三大作用

Maven 是 Java 的**项目管理和构建工具**。它解决三件手工做很痛苦的事：

| 作用 | 没有 Maven | 有 Maven |
| --- | --- | --- |
| **依赖管理** | 手动下载 jar 丢进 `lib`，还得自己找它依赖的 jar（传递依赖地狱） | 写坐标，自动下载 jar **及其所有传递依赖** |
| **统一项目结构** | 每个人目录乱放，新人接手一脸懵 | 约定 `src/main/java`、`src/main/resources`、`src/test/java` |
| **构建生命周期** | 手敲 `javac`、`jar`、`copy` 一堆命令 | `mvn clean package` 一条命令走完编译、测试、打包 |

> 一句话：**Maven 用"约定优于配置"把 Java 项目的目录、依赖、构建流程标准化了。**

### 4.2 核心：坐标 GAV

每个 jar 靠**坐标**唯一确定，就像身份证：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>      <!-- G：组织/公司，反写域名 -->
    <artifactId>spring-boot-starter-web</artifactId> <!-- A：项目/模块名 -->
    <version>3.2.0</version>                         <!-- V：版本号 -->
    <scope>compile</scope>                           <!-- 可选：作用域 -->
</dependency>
```

| 元素 | 含义 | 类比 |
| --- | --- | --- |
| `groupId` | 组织标识，通常是反写域名 | 姓 |
| `artifactId` | 模块名 | 名 |
| `version` | 版本 | 第几代 |
| `packaging` | 打包方式：`jar`(默认) / `war` / `pom` | — |
| `classifier` | 同一版本的不同产物（如 `-sources`） | — |

坐标唯一确定一个构件在仓库中的路径：`仓库根/groupId 转斜杠/artifactId/version/artifactId-version.jar`。

### 4.3 依赖传递

A 依赖 B，B 依赖 C → A 自动拿到 C，**不用显式声明**。

```
你的项目 ──→ spring-boot-starter-web ──→ spring-webmvc ──→ spring-core
                                              │
                                              └──→ jackson-databind
```

**传递会带来版本冲突**，靠两条规则解决：

| 规则 | 含义 | 例子 |
| --- | --- | --- |
| **路径最短优先** | 离你最近的依赖赢 | 你直接依赖 `C:1.0`（路径 1），B 依赖 `C:2.0`（路径 2）→ 用 1.0 |
| **路径相同，先声明优先** | 同层级时，`pom.xml` 里写在前面的赢 | 两个 starter 都传 C，靠前的生效 |

```bash
mvn dependency:tree          # 查看依赖树，排冲突第一命令
mvn dependency:tree -Dverbose   # 显示被省略（冲突）的依赖
```

**排除依赖**（只要某个传递依赖不要）：

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>some-starter</artifactId>
    <version>1.0</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>   <!-- 排除它自带的日志实现 -->
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

**可选依赖**（`optional=true`）：这个依赖**不往下传递**，只给当前模块自己用。用于"我这个库提供了 Redis 支持，但你不一定用"的场景。

```xml
<dependency>
    <groupId>redis.clients</groupId>
    <artifactId>jedis</artifactId>
    <version>5.0.0</version>
    <optional>true</optional>
</dependency>
```

| | `exclusions`（排除） | `optional`（可选） |
| --- | --- | --- |
| 站在谁的角度 | **使用者**：我不要你带进来的那个 | **提供者**：我这个依赖你别继承 |
| 生效方向 | 切断这条传递链 | 不往下传 |
| 常见场景 | 日志/JSON 实现冲突 | 多适配器类库（jedis/lettuce 二选一） |

### 4.4 作用域 scope

| scope | 编译期 | 测试期 | 运行期 | 会打进 jar/war | 典型依赖 |
| --- | --- | --- | --- | --- | --- |
| `compile`（默认） | ✅ | ✅ | ✅ | ✅ | spring-core、commons-lang3 |
| `test` | ❌ | ✅ | ❌ | ❌ | junit、mockito、spring-boot-starter-test |
| `provided` | ✅ | ✅ | ❌（容器提供） | ❌ | servlet-api、lombok、tomcat（打 war 时） |
| `runtime` | ❌ | ✅ | ✅ | ✅ | mysql-connector-j、JDBC 驱动 |
| `system` | ✅ | ✅ | ✅ | ❌ | 本地 jar，**不推荐**（不可移植） |
| `import` | — | — | — | — | 只用于 `dependencyManagement` 导入 BOM |

**最容易错的两条**：
- `lombok` 用 `provided`（编译期生成代码，运行时不需要）。Spring Boot 里通常不写 scope，因为 starter 已经处理好了。
- `mysql-connector-j` 用 `runtime`（只靠反射加载驱动类，编译期不直接引用）。

### 4.5 仓库

```
本地仓库 ~/.m2/repository
     ↑ 没有就往下找
私服 Nexus（公司内网）  http://nexus.company.com/repository/maven-public/
     ↑ 没有就往下找
中央仓库 https://repo.maven.apache.org/maven2/
```

```xml
<!-- ~/.m2/settings.xml —— 配阿里云镜像，国内必做，速度差 10 倍 -->
<mirrors>
    <mirror>
        <id>aliyun</id>
        <mirrorOf>central</mirrorOf>
        <name>aliyun maven</name>
        <url>https://maven.aliyun.com/repository/public</url>
    </mirror>
</mirrors>
```

**为什么要私服**：① 内网速度快 ② 公司内部 jar 不能传中央仓库 ③ 中央仓库挂了还有本地的 ④ 统一管控依赖版本，防止有人引了带漏洞的包。

### 4.6 pom.xml 结构

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- ① 本项目坐标 -->
    <groupId>com.example</groupId>
    <artifactId>demo-web</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- ② 继承父工程 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>

    <!-- ③ 属性：统一版本变量 -->
    <properties>
        <java.version>17</java.version>
        <mybatis-plus.version>3.5.5</mybatis-plus.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- ④ 依赖 -->
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-boot-starter</artifactId>
            <version>${mybatis-plus.version}</version>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <!-- ⑤ 依赖版本管理：只声明版本，不实际引入 -->
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.alibaba</groupId>
                <artifactId>druid-spring-boot-starter</artifactId>
                <version>1.2.20</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- ⑥ 构建插件 -->
    <build>
        <finalName>demo</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### 4.7 生命周期与常用命令

Maven 有**三套独立生命周期**：`clean`（清理）、`default`（构建，核心）、`site`（文档）。执行某个阶段会**自动执行它前面的所有阶段**。

```
default 生命周期（简化）：
validate → compile → test → package → verify → install → deploy
   校验      编译      跑测试    打 jar/war   校验     装到本地仓库   推到远程/私服
```

| 命令 | 效果 |
| --- | --- |
| `mvn clean` | 删掉 `target` 目录 |
| `mvn compile` | 编译 `src/main/java` 到 `target/classes` |
| `mvn test` | 跑 `src/test/java` 的单元测试 |
| `mvn package` | 打 jar/war 到 `target`（**不装进本地仓库**） |
| `mvn install` | package + 装进本地仓库 `~/.m2`（**多模块联调必用**） |
| `mvn deploy` | install + 推到远程私服 |
| `mvn clean package -DskipTests` | 打包跳过测试（赶时间用，别在 CI 里用） |
| `mvn -U clean package` | 强制更新 SNAPSHOT 依赖 |
| `mvn dependency:tree` | 看依赖树 |
| `mvn help:effective-pom` | 看合并父工程后的最终 pom（排查"版本怎么被改的"神器） |

> **`package` 和 `install` 的区别**（面试爱问）：`package` 只产出到本项目 `target`，别的项目引不到；`install` 会把产物装到本地仓库，兄弟模块才能依赖到。

### 4.8 进阶：父子工程（继承 + 聚合）

**为什么要有**：微服务/多模块项目里，10 个模块都要写 spring-boot 版本、编码、编译插件——重复且容易不一致。

```xml
<!-- 父工程 pom.xml：packaging 必须是 pom -->
<project>
    <groupId>com.example</groupId>
    <artifactId>demo-parent</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <modules>                          <!-- 聚合：一次构建所有子模块 -->
        <module>demo-common</module>
        <module>demo-service</module>
        <module>demo-web</module>
    </modules>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencyManagement>             <!-- 继承：统一版本，子模块不用写 version -->
        <dependencies>
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>demo-common</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

```xml
<!-- 子工程 -->
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>demo-parent</artifactId>
        <version>1.0.0</version>
        <relativePath>../pom.xml</relativePath>
    </parent>
    <artifactId>demo-web</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>demo-common</artifactId>   <!-- 不写 version，从父工程继承 -->
        </dependency>
    </dependencies>
</project>
```

| 概念 | 干什么 | 关键点 |
| --- | --- | --- |
| **继承** | 子模块复用父的 `properties` / `dependencyManagement` / `build` | 父工程 `packaging=pom` |
| **聚合** | 父工程 `<modules>` 里列出子模块，在父目录一条命令构建全部 | 聚合不要求继承关系，但通常一起用 |
| `dependencies` vs `dependencyManagement` | 前者**真正引入**，后者**只管版本**，子模块引用时不用写 version | 子模块写了 version 会覆盖父的 |
| `import` scope | 把别人的 BOM（如 `spring-boot-dependencies`）整包导入 `dependencyManagement` | 只能用在 `dependencyManagement` 里，`type` 必须 `pom` |

```bash
# 多模块常用
mvn -pl demo-web -am clean package     # 只构建 demo-web 及其依赖的模块
mvn -pl demo-common install            # 只装公共模块
```

---
## 五、Web 基础知识

### 5.1 Tomcat

#### 5.1.1 作用

Tomcat 是 **Servlet 容器**（也叫 Web 容器 / Web 服务器）。它做四件事：

1. 监听端口，接收 HTTP 请求（**Connector**）
2. 把请求报文解析成 `HttpServletRequest` 对象
3. 按 URL 找到对应的 Servlet 并调用它（**Container**）
4. 把 `HttpServletResponse` 写回成响应报文

```
最简理解：
    浏览器  ←── HTTP 报文 ──→  Tomcat  ←── Java 对象 ──→  你的 Servlet
             （字符串）            （翻译官）        （业务代码）
```

> 纯静态页面（HTML/CSS/图片）Tomcat 也能直接返回（默认 Servlet 处理），有 Servlet 才需要它做容器。Nginx 更适合静态资源，Tomcat 更适合跑 Java。

#### 5.1.2 目录结构

```
apache-tomcat-10.x/
├── bin/          启停脚本：startup.sh / shutdown.sh / catalina.sh（Windows 用 .bat）
│                 catalina.sh 才是真正入口，startup 只是它的包装
├── conf/         配置
│   ├── server.xml        ★ 核心：端口、Connector、Host、Context 都在这
│   ├── web.xml           全局 web.xml：默认 Servlet、欢迎页、MIME、Session 超时
│   ├── context.xml       全局 Context 配置（JNDI 数据源）
│   ├── tomcat-users.xml  管理后台账号（manager-gui）
│   └── logging.properties
├── lib/          容器和所有 WebApp 共享的 jar（servlet-api.jar、jsp-api.jar 在这）
├── logs/         catalina.out（标准输出+错误）、access_log（访问日志）
├── temp/         临时文件
├── webapps/      ★ 部署目录：丢 war 包或文件夹进来就能访问
│   ├── ROOT/     根应用，访问 http://localhost:8080/ 就是它
│   └── docs/     自带文档应用
└── work/         JSP 编译后的 .java/.class 缓存（出诡异问题可以先删它）
```

#### 5.1.3 部署方式（三种）

| 方式 | 做法 | 特点 |
| --- | --- | --- |
| **丢 webapps**（最简单） | 把 `app.war` 或整个文件夹放进 `webapps/` | 启动自动解压部署；删掉目录即卸载 |
| **改 server.xml**（不推荐） | `<Host>` 里加 `<Context path="/app" docBase="D:/myapp" />` | 改配置要重启，写死路径 |
| **独立 Context 文件**（推荐） | 在 `conf/Catalina/localhost/` 下建 `app.xml`，内容 `<Context docBase="D:/myapp" />` | 不需要重启整个容器，热部署 |

**访问路径公式**：`http://主机:端口/ContextPath/资源路径`

```xml
<!-- server.xml 关键片段 -->
<Server port="8005" shutdown="SHUTDOWN">        <!-- 8005：关闭端口，telnet 发 SHUTDOWN 可关 -->
  <Service name="Catalina">
    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000" redirectPort="8443" />   <!-- 8080：HTTP 端口 -->
    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true" />
    </Engine>
  </Service>
</Server>
```

#### 5.1.4 默认端口与改端口

| 端口 | 用途 |
| --- | --- |
| **8080** | HTTP 请求（最常改的） |
| 8005 | SHUTDOWN 关闭指令端口 |
| 8009 | AJP 协议（配合 Apache httpd，现代项目基本不用） |
| 8443 | HTTPS（`redirectPort`） |

**8080 被占用的处理**（Mac/Linux 上也常遇到）：

```bash
# Windows
netstat -ano | findstr :8080
taskkill /PID <进程号> /F
# 或者直接改端口
```

```xml
<Connector port="8081" protocol="HTTP/1.1" ... />
```

> Spring Boot 起步就是 8080，和本机 Tomcat 撞端口是新手第一个 404/连接拒绝来源。改 `server.port=8081` 即可。

#### 5.1.5 启动原理简述（面试简答版）

```
1. 读 server.xml，实例化 Server → Service → Connector + Engine
2. Engine 下建 Host(localhost) → 扫描 appBase(webapps) 下的应用 → 每个应用建一个 Context
3. Context 启动时创建类加载器（WebAppClassLoader，独立于系统类加载器）
4. 解析 web.xml / 扫描 @WebServlet，把 <url-pattern, Servlet> 注册进 Mapper
5. 对 load-on-startup 的 Servlet 调 init()
6. Connector 启动 acceptor 线程，开始 accept 连接
7. 请求进来 → 分给 worker 线程 → 解析 → 按 Mapper 找 Wrapper → 调 service()
```

**Tomcat 的两个核心组件**（能说出来就够面试用）

| 组件 | 职责 |
| --- | --- |
| **Connector（Coyote）** | 处理 Socket 通信和 HTTP 协议解析，把字节流变成 `ServletRequest` |
| **Container（Catalina）** | 处理 Servlet 逻辑，四级容器：`Engine → Host → Context → Wrapper`（Wrapper 里就是一个 Servlet） |

**Mapper 组件**：保存"URL 路径 → 具体 Servlet 实例"的映射表，靠它实现"一个端口跑多个应用"。Tomcat 自己的类加载器也是**打破双亲委派**的经典案例（各 WebApp 的类互相隔离）。

### 5.2 HTTP 协议

#### 5.2.1 是什么

HTTP（HyperText Transfer Protocol）= **超文本传输协议**，应用层协议，基于 TCP，**请求-响应模型**，**无状态**，默认端口 80（HTTPS 443）。

**特点**：简单、灵活（可传任意类型，靠 `Content-Type` 标注）、无状态（所以要 Cookie/Session 补）、HTTP/1.1 默认长连接（`Connection: keep-alive`）。

#### 5.2.2 请求报文结构

```
POST /app/user/login HTTP/1.1          ← ① 请求行：方法 + URL + 协议版本
Host: localhost:8080                   ← ② 请求头（Header），key: value
User-Agent: Mozilla/5.0 ...
Content-Type: application/json
Content-Length: 42
Cookie: JSESSIONID=8A3F...
                                       ← ③ 空行（必须有，标志头部结束）
{"username":"admin","password":"123"}  ← ④ 请求体（Body），GET 一般没有
```

#### 5.2.3 响应报文结构

```
HTTP/1.1 200 OK                        ← ① 状态行：版本 + 状态码 + 原因短语
Server: Apache-Coyote/1.1              ← ② 响应头
Content-Type: application/json;charset=UTF-8
Content-Length: 68
Set-Cookie: JSESSIONID=8A3F...; Path=/app; HttpOnly
                                       ← ③ 空行
{"code":200,"msg":"成功","data":{...}}  ← ④ 响应体
```

#### 5.2.4 请求方法

| 方法 | 语义 | 幂等 | 安全 | 说明 |
| --- | --- | --- | --- | --- |
| **GET** | 查询资源 | ✅ | ✅ | 参数在 URL，可缓存、可收藏 |
| **POST** | 提交/新建 | ❌ | ❌ | 数据在 body，重复提交会建多条 |
| **PUT** | 全量更新/替换 | ✅ | ❌ | 幂等：调 10 次结果一样 |
| **PATCH** | 局部更新 | ❌ | ❌ | 只改传了的字段 |
| **DELETE** | 删除 | ✅ | ❌ | 删已删的仍返回成功即幂等 |
| HEAD | 只要响应头，不要 body | ✅ | ✅ | 探活、看文件大小/是否改动 |
| OPTIONS | 询问服务器支持哪些方法 | ✅ | ✅ | **CORS 预检就用它** |
| TRACE | 回显请求（调试） | ✅ | ✅ | 有 XST 风险，生产应禁用 |

> **幂等**：执行一次和执行 N 次，**服务器状态**结果相同。所以"用 GET 做删除"是错的——爬虫/预加载会误删。

#### 5.2.5 状态码

| 码 | 含义 | 常见场景 / 你要做什么 |
| --- | --- | --- |
| **200** | OK | 正常 |
| 201 | Created | POST 新建成功，常配 `Location` 头 |
| 204 | No Content | 成功但无返回体（DELETE 常返回它） |
| **301** | 永久重定向 | 域名换新（`http→https`），浏览器会缓存，慎用 |
| **302** | 临时重定向 | 未登录跳登录页（`response.sendRedirect` 就是它） |
| 304 | Not Modified | 协商缓存命中，浏览器用本地缓存，省流量 |
| 307 | 临时重定向（保方法） | 302 会把 POST 变 GET，307 不会 |
| **400** | Bad Request | 参数格式错、JSON 解析失败（Spring 抛 `HttpMessageNotReadableException`） |
| **401** | Unauthorized | **未认证**（没登录/token 无效） |
| **403** | Forbidden | **已认证但无权限**（登录了但没这个角色） |
| **404** | Not Found | URL 写错、没映射到这个路径、静态资源路径错 |
| **405** | Method Not Allowed | 路径对但方法不对（接口是 POST，你发了 GET） |
| 406 | Not Acceptable | 后端返回类型和 `Accept` 不匹配 |
| 408 | Request Timeout | 请求超时 |
| 413 | Payload Too Large | 上传文件超限（`max-file-size`） |
| 415 | Unsupported Media Type | `Content-Type` 不支持（忘写 `application/json`） |
| 429 | Too Many Requests | 限流 |
| **500** | Internal Server Error | 后端代码抛异常（**看日志第一现场**） |
| 502 | Bad Gateway | 网关（Nginx）连不上后端 / 后端挂了 |
| 503 | Service Unavailable | 服务不可用（重启中、线程池满） |
| 504 | Gateway Timeout | 网关等后端超时（接口太慢） |

**记忆口诀**：`2xx 成功`、`3xx 重定向`、`4xx 客户端错（你错了）`、`5xx 服务端错（它错了）`。

#### 5.2.6 常见请求头 / 响应头

| 请求头 | 作用 |
| --- | --- |
| `Host` | 目标主机:端口（HTTP/1.1 必带，虚拟主机靠它区分） |
| `User-Agent` | 浏览器/客户端标识 |
| `Accept` | 能接受的响应类型，如 `application/json` |
| `Accept-Encoding` | 支持的压缩方式 `gzip, br` |
| `Accept-Language` | 语言偏好 |
| `Content-Type` | **请求体的格式**（`application/json`、`multipart/form-data`、`application/x-www-form-urlencoded`） |
| `Content-Length` | body 字节数 |
| `Cookie` | 浏览器自动带上本域的 Cookie |
| `Authorization` | 认证凭证，如 `Bearer <jwt>` |
| `Referer` | 从哪个页面跳来的（防盗链、来源统计） |
| `If-None-Match` / `If-Modified-Since` | 协商缓存，配合 ETag/Last-Modified |
| `Origin` | 跨域时标明来源（CORS 判断依据） |

| 响应头 | 作用 |
| --- | --- |
| `Content-Type` | **响应体格式**，如 `application/json;charset=UTF-8` |
| `Content-Length` | 响应体长度 |
| `Content-Encoding` | 压缩方式 |
| `Set-Cookie` | 下发 Cookie（`HttpOnly` 防 JS 读取，`Secure` 只走 HTTPS，`SameSite` 防 CSRF） |
| `Location` | 重定向目标（配 301/302） |
| `Cache-Control` | 强缓存策略，`max-age=3600`、`no-cache`、`no-store` |
| `ETag` / `Last-Modified` | 协商缓存标识 |
| `Access-Control-Allow-Origin` | CORS 放行源 |

#### 5.2.7 GET vs POST（面试必答，见第十章详版）

一句话版：**GET 查、POST 改；GET 参数在 URL、POST 在 body；GET 幂等可缓存、POST 不幂等不缓存；两者都是明文，安全性上没本质区别，敏感数据靠 HTTPS。**

#### 5.2.8 无状态与 Cookie / Session

HTTP 天生无状态：**同一个浏览器发两个请求，服务器认不出是同一个人**。所以需要"会话跟踪"。

```
第一次登录：
浏览器 ──POST /login──→ 服务器
                          ① 校验通过 → 创建 Session(id=ABC)，存进内存
                          ② 响应 Set-Cookie: JSESSIONID=ABC
浏览器 保存 Cookie(JSESSIONID=ABC)

后续请求：
浏览器 ──GET /user/list──→ 服务器
        Cookie: JSESSIONID=ABC
                          ③ 按 id 从 Session 池取出登录信息 → 认识你了
```

| | Cookie | Session |
| --- | --- | --- |
| 存哪 | **客户端**（浏览器） | **服务端**（Tomcat 内存/Redis） |
| 存什么 | 少量文本（单域约 4KB/个） | 任意对象 |
| 安全性 | 低（用户可见可改） | 高（客户端只有 id） |
| 服务器压力 | 无 | 有（用户多则内存吃紧） |
| 分布式 | 天然支持 | **需共享**（Session 复制/粘性/Redis 集中存） |
| 生命周期 | `maxAge`（`-1` 关浏览器失效，`0` 立即删） | `session-timeout`（默认 30 分钟） |

详见第十章 Cookie vs Session vs Token 全对比。

### 5.3 Servlet

#### 5.3.1 是什么

Servlet 是 **Java 写的服务端小程序**，运行在 Servlet 容器（Tomcat）里，负责**接收请求、处理业务、返回响应**。它是 JavaWeb 的基石——SpringMVC 的 `DispatcherServlet` 本身就是一个 Servlet。

```java
// 最原始写法（Servlet 3.0 之前是 5.3.2 里的 3 步，现在一个注解搞定）
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {

    @Override
    public void init(ServletConfig config) throws ServletException {
        System.out.println("init 只执行一次，servletName=" + config.getServletName());
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        String name = req.getParameter("name");
        resp.setContentType("text/html;charset=UTF-8");
        resp.getWriter().write("<h1>你好，" + name + "</h1>");
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        req.setCharacterEncoding("UTF-8");     // POST 中文乱码必须第一行设
        doGet(req, resp);
    }

    @Override
    public void destroy() {
        System.out.println("destroy：容器关闭/应用卸载时执行一次，释放资源");
    }
}
```

#### 5.3.2 生命周期（必背）

```
                     ┌─────────────────────────────────────────────┐
   容器启动/首次请求  │ 1. 实例化：Class.forName().newInstance()     │  只一次
        │            │ 2. init(ServletConfig)：初始化，读配置参数    │  只一次
        ▼            └─────────────────────────────────────────────┘
   ┌─────────┐
   │ service │ ←── 每个请求都调一次（HttpServlet 内部按 method 分发到 doGet/doPost…）
   └────┬────┘
        │  （N 个请求，N 次 service）
        ▼
   ┌─────────┐
   │ destroy │ ←── 容器正常关闭 / 应用 reload / 调用 shutdown 时一次
   └─────────┘
```

| 阶段 | 调用次数 | 谁调 | 注意 |
| --- | --- | --- | --- |
| 实例化 | **1 次** | 容器 | 反射无参构造 |
| `init(ServletConfig)` | **1 次** | 容器 | 可读 `init-param`；**耗时初始化放这里** |
| `service(req, resp)` | **每请求 1 次** | 容器 | `HttpServlet` 里按 `getMethod()` 分发 |
| `destroy()` | **1 次** | 容器 | 关连接池、停线程 |

**三条必答结论**：
1. **Servlet 是单例的**，容器只创建一个实例，多个请求共用 → 所以**成员变量不是线程安全的**，别把请求数据存成员变量（要存就存 `ThreadLocal` 或局部变量）。
2. `init` 默认在**第一次请求**时才执行（懒加载）。想提前初始化就配 `load-on-startup`（值 ≥0，越小越先）。
3. `service` 是并发执行的，`init/destroy` 是串行的。

```xml
<!-- web.xml 里配 load-on-startup -->
<servlet>
    <servlet-name>hello</servlet-name>
    <servlet-class>com.example.HelloServlet</servlet-class>
    <init-param>
        <param-name>encoding</param-name>
        <param-value>UTF-8</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>hello</servlet-name>
    <url-pattern>/hello</url-pattern>
</servlet-mapping>
```

#### 5.3.3 Servlet 3.0 注解配置

Servlet 3.0 之前只能写 `web.xml`；3.0 起支持注解，**零 XML**。

| 注解 | 替代的 XML | 常用属性 |
| --- | --- | --- |
| `@WebServlet` | `<servlet>` + `<servlet-mapping>` | `value`/`urlPatterns`、`loadOnStartup`、`initParams` |
| `@WebFilter` | `<filter>` + `<filter-mapping>` | `urlPatterns`、`dispatcherTypes` |
| `@WebListener` | `<listener>` | — |
| `@MultipartConfig` | `<multipart-config>` | `maxFileSize`、`maxRequestSize` |
| `@WebInitParam` | `<init-param>` | `name`、`value` |

```java
@WebServlet(name = "userServlet", urlPatterns = {"/user/*", "/u/*"}, loadOnStartup = 1)
@WebFilter(urlPatterns = "/*", dispatcherTypes = {DispatcherType.REQUEST, DispatcherType.FORWARD})
@WebListener
```

**URL 匹配规则**（容易问）

| 模式 | 说明 | 例 |
| --- | --- | --- |
| 精确 | 完全相等 | `/user/list` |
| 目录 | 以 `/` 开头、`/*` 结尾 | `/user/*` |
| 扩展名 | `*.do` `*.action` | `*.do` |
| 缺省 | `/` | 兜底，处理静态资源 |
| 任意 | `/*` | 拦截所有（SpringMVC 的 DispatcherServlet 就是 `/`） |

优先级：**精确 > 目录 > 扩展名 > 缺省**。

> Spring Boot 内嵌 Tomcat 不再扫 `@WebServlet`，要用得加 `@ServletComponentScan`，或注册 `ServletRegistrationBean`（更常用）。

#### 5.3.4 请求对象 / 响应对象

```java
// ───── HttpServletRequest：读请求 ─────
String name    = req.getParameter("name");              // 单个参数（query 或 form）
String[] hob   = req.getParameterValues("hobby");       // 多值（复选框）
Map<String,String[]> all = req.getParameterMap();       // 全部参数
String body    = req.getReader().lines().collect(Collectors.joining()); // 读 body（只能读一次！）

String uri     = req.getRequestURI();                   // /app/user/list
String url     = req.getRequestURL().toString();        // http://localhost:8080/app/user/list
String ctx     = req.getContextPath();                  // /app
String method  = req.getMethod();                       // GET
String ip      = req.getRemoteAddr();                   // 客户端 IP
String header  = req.getHeader("User-Agent");
Cookie[] cs    = req.getCookies();
HttpSession s  = req.getSession();                      // 没有就创建
Object login   = s.getAttribute("loginUser");           // ★ 取会话数据
req.setAttribute("msg", "保存成功");                     // 存进 request 域（转发可带走）
req.getRequestDispatcher("/ok.jsp").forward(req, resp); // 转发

// ───── HttpServletResponse：写响应 ─────
resp.setStatus(200);
resp.setContentType("application/json;charset=UTF-8");  // 必须在 getWriter 之前设
resp.setHeader("X-Token", "abc");
resp.getWriter().write("{\"code\":200}");               // 字符流，写文本
resp.getOutputStream().write(bytes);                    // 字节流，写文件/图片（二者不能同时用）
resp.sendRedirect("/app/login");                        // 重定向
resp.addCookie(new Cookie("theme", "dark"));
```

**四大作用域**（数据能带多远）

| 作用域 | 存法 | 生命周期 | 跨请求 |
| --- | --- | --- | --- |
| page | 局部变量 | 当前 JSP 页面 | ❌ |
| **request** | `req.setAttribute` | 一次请求（转发内有效） | ❌ 重定向就没了 |
| **session** | `session.setAttribute` | 一次会话（默认 30 分钟） | ✅ |
| **application** | `getServletContext().setAttribute` | 整个应用（重启才清） | ✅ 所有用户共享 |

> 记忆："转发能带走 request，重定向不能"——因为重定向是**两次请求**。

#### 5.3.5 转发 vs 重定向（必背）

```
【转发 forward】—— 服务器内部跳转，一次请求
浏览器 ──①/one──→ ServletA ──内部 forward ──→ ServletB
       ←───────────── ②响应（浏览器只发了一次请求，地址栏不变）

【重定向 redirect】—— 浏览器重新发请求，两次请求
浏览器 ──①/one──→ ServletA
       ←──② 302 Location:/two
       ──③/two──→ ServletB
       ←──④ 响应（地址栏变成 /two）
```

| | **转发 forward** | **重定向 redirect** |
| --- | --- | --- |
| 发起者 | 服务器内部（`RequestDispatcher`） | 浏览器（收到 302 后再发） |
| 请求次数 | **1 次** | **2 次** |
| 地址栏 | **不变** | **改变** |
| 能否访问外部站点 | 不能（只能应用内部） | 能（跳淘宝、跳 https 都行） |
| request 域数据 | **能带走** | **带不走**（新的 request） |
| 能否转发到 WEB-INF | 能 | 不能 |
| 效率 | 高（一次请求） | 低（多一次往返） |
| 代码 | `req.getRequestDispatcher("/b").forward(req,resp)` | `resp.sendRedirect("/app/b")` |
| 典型场景 | 查询后跳结果页、MVC 里跳视图 | 登录成功跳主页、支付完成跳订单页 |

**POST 后的最佳实践（PRG 模式）**：`POST 提交 → 重定向 → GET 展示`。这样用户刷新不会重复提交订单。这就是为什么"下单成功后地址栏变了"。

#### 5.3.6 Filter 过滤器

Filter 在 Servlet **之前/之后**执行，能拦所有请求（包括静态资源），做**横切**工作：编码、鉴权、日志、跨域、压缩。

```java
@WebFilter(urlPatterns = "/*")
public class LoginFilter implements Filter {

    // 放行的白名单
    private static final List<String> WHITE = List.of("/login", "/register", "/css/", "/js/");

    @Override
    public void init(FilterConfig config) { }   // 1. 启动时一次

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest  req  = (HttpServletRequest) request;
        HttpServletResponse resp = (HttpServletResponse) response;

        req.setCharacterEncoding("UTF-8");       // 统一编码，省得每个 Servlet 写
        resp.setCharacterEncoding("UTF-8");

        String uri = req.getRequestURI();
        boolean free = WHITE.stream().anyMatch(uri::contains);
        Object user = req.getSession().getAttribute("loginUser");

        if (free || user != null) {
            chain.doFilter(request, response);   // ★ 放行：调下一个 Filter 或 Servlet
        } else {
            resp.sendRedirect(req.getContextPath() + "/login");
            // 不放行 = 直接 return，请求到此为止
        }
        // 这行代码在 Servlet 执行完回来后才执行（可在这里算耗时）
    }

    @Override
    public void destroy() { }                    // 3. 关闭时一次
}
```

**执行顺序**（多个 Filter 时）

```
请求 → Filter1 前置 → Filter2 前置 → Servlet → Filter2 后置 → Filter1 后置 → 响应
        （像洋葱，一层包一层；chain.doFilter 是"进入下一层"的分界线）
```

| 注册方式 | 顺序怎么定 |
| --- | --- |
| `web.xml` | 按 `<filter-mapping>` **声明顺序** |
| `@WebFilter` 注解 | **不确定**（容器实现相关，别依赖） |
| Spring Boot `@Component` | 按 `@Order` 或类名字母序（不可控，不推荐） |
| Spring Boot `FilterRegistrationBean` | 用 `setOrder(n)`，**明确可控，推荐** |

#### 5.3.7 Listener 监听器

监听**应用/会话/请求**的生命周期事件，常用来做初始化、统计在线人数。

| 监听器接口 | 监听什么 | 典型用途 |
| --- | --- | --- |
| `ServletContextListener` | 应用启动/关闭 | **启动时加载配置、预热缓存、初始化连接池** |
| `ServletContextAttributeListener` | application 域属性变化 | 配置热更新 |
| `HttpSessionListener` | session 创建/销毁 | **统计在线人数** |
| `HttpSessionAttributeListener` | session 属性变化 | 登录日志 |
| `ServletRequestListener` | 请求创建/销毁 | 全链路耗时统计 |
| `HttpSessionBindingListener` | 对象被存入/移出 session | 对象自己感知 |

```java
@WebListener
public class AppInitListener implements ServletContextListener {
    @Override
    public void contextInitialized(ServletContextEvent sce) {
        System.out.println("应用启动，开始加载字典缓存...");
        sce.getServletContext().setAttribute("startTime", System.currentTimeMillis());
    }
    @Override
    public void contextDestroyed(ServletContextEvent sce) {
        System.out.println("应用关闭，释放资源");
    }
}
```

#### 5.3.8 会话管理：Cookie vs Session vs Token

完整对比见 **第十章 10.4**（那是面试主战场）。这里只记三种方案的定位：

| 方案 | 一句话 |
| --- | --- |
| Cookie | 客户端存小段文本，**是所有方案最终落地的载体** |
| Session | 服务端存会话对象，客户端只拿 `JSESSIONID`；**有状态**，集群要共享 |
| Token/JWT | 服务端不存，客户端存凭证，每次带在 `Authorization` 头；**无状态**，天然支持分布式 |

### 5.4 SpringBootWeb 入门

#### 5.4.1 为什么用 Spring Boot 做 Web

传统 SSM 要配一堆 XML、装外部 Tomcat、打 war 包。Spring Boot：

- **起步依赖**：一个 `spring-boot-starter-web` 带来 SpringMVC + 内嵌 Tomcat + Jackson
- **自动配置**：按 classpath 推断你要什么，零 XML
- **内嵌容器**：`java -jar` 直接跑，不用装 Tomcat
- 约定：启动类放最外层包，自动扫描其下所有 `@Component`

```java
@SpringBootApplication   // = @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

```yaml
# application.yml
server:
  port: 8080
  servlet:
    context-path: /app     # 应用前缀，访问要带 /app
    session:
      timeout: 30m
spring:
  mvc:
    static-path-pattern: /**   # 静态资源映射
```

#### 5.4.2 注解式 Controller

```java
@RestController                    // = @Controller + @ResponseBody（返回值直接写 JSON）
@RequestMapping("/users")          // 类级前缀
public class UserController {

    @Autowired
    private UserService userService;      // 构造器注入更好，这里演示用字段

    // ① 查：GET /users?page=1&size=10
    @GetMapping
    public Result<PageResult<User>> page(@RequestParam(defaultValue = "1") int page,
                                         @RequestParam(defaultValue = "10") int size,
                                         @RequestParam(required = false) String keyword) {
        return Result.ok(userService.page(page, size, keyword));
    }

    // ② 路径参数：GET /users/5
    @GetMapping("/{id}")
    public Result<User> detail(@PathVariable Long id) {
        return Result.ok(userService.getById(id));
    }

    // ③ 新增：POST /users，body 是 JSON
    @PostMapping
    public Result<Long> save(@RequestBody @Valid UserDTO dto) {
        return Result.ok(userService.save(dto));
    }

    // ④ 修改：PUT /users/5
    @PutMapping("/{id}")
    public Result<Void> update(@PathVariable Long id, @RequestBody UserDTO dto) {
        userService.update(id, dto);
        return Result.ok();
    }

    // ⑤ 删除：DELETE /users/5
    @DeleteMapping("/{id}")
    public Result<Void> delete(@PathVariable Long id) {
        userService.remove(id);
        return Result.ok();
    }

    // ⑥ 上传：POST /users/avatar（multipart）
    @PostMapping("/avatar")
    public Result<String> upload(@RequestParam("file") MultipartFile file) throws IOException {
        String url = userService.upload(file);
        return Result.ok(url);
    }
}
```

| 注解 | 说明 |
| --- | --- |
| `@RestController` | 返回对象自动 JSON 序列化（Jackson） |
| `@Controller` | 返回字符串被当视图名，要 JSON 得加 `@ResponseBody` |
| `@RequestMapping` | 通用映射，`method` 可限定 |
| `@GetMapping/@PostMapping/@PutMapping/@DeleteMapping/@PatchMapping` | 语义化简写 |
| `@RequestParam` | 取 query/form 参数；`required`、`defaultValue`、`name` |
| `@PathVariable` | 取路径占位符 `{id}` |
| `@RequestBody` | 取请求体并反序列化（JSON → 对象），**一个方法只能有一个** |
| `@RequestHeader` / `@CookieValue` | 取请求头 / Cookie 值 |
| `@ModelAttribute` | 表单对象绑定（form-urlencoded） |
| `@Valid` / `@Validated` | 触发 JSR-303 校验，配合 `@NotBlank` 等 |
| `@CrossOrigin` | 单接口开跨域 |

#### 5.4.3 参数接收全对照（对照表最好记）

| 前端怎么发 | 后端怎么接 | 说明 |
| --- | --- | --- |
| `GET /u?page=1&size=10` | `@RequestParam int page` | 名字不一致用 `@RequestParam("page")` |
| `GET /u/5` | `@PathVariable Long id` + `@GetMapping("/{id}")` | RESTful 风格 |
| `POST` JSON body | `@RequestBody UserDTO dto` | 必须 `Content-Type: application/json` |
| `POST` 表单 | `UserDTO dto`（不加注解，靠 POJO 绑定） | `application/x-www-form-urlencoded` |
| `POST` 复选框多值 | `@RequestParam List<String> hobby` 或 `String[] hobby` | — |
| `POST` 文件 | `@RequestParam MultipartFile file` 或 `MultipartFile[] files` | `multipart/form-data` |
| `POST` 日期 | `@DateTimeFormat(pattern="yyyy-MM-dd") LocalDate d` | 格式不匹配报 400 |
| Header | `@RequestHeader("Authorization") String token` | — |
| Cookie | `@CookieValue("JSESSIONID") String sid` | — |
| 全部参数 | `HttpServletRequest req` | 兜底方案 |

**常见 400 原因**：JSON 字段类型不匹配、日期格式错、`@RequestBody` 少了注解（表单提交却用 `@RequestBody`）、字段非空校验失败。Spring Boot 3 里字段校验失败默认抛 `MethodArgumentNotValidException`。

#### 5.4.4 统一响应

**为什么要统一**：前端只写一套判断逻辑（`code === 200` 就是成功），不用每个接口 if/else。

```java
@Data
public class Result<T> {
    private Integer code;     // 200 成功，其他为业务错误码
    private String  msg;
    private T       data;

    public static <T> Result<T> ok(T data)          { return build(200, "成功", data); }
    public static <T> Result<T> ok()                { return build(200, "成功", null); }
    public static <T> Result<T> fail(String msg)    { return build(500, msg, null); }
    public static <T> Result<T> fail(int c, String m) { return build(c, m, null); }

    private static <T> Result<T> build(int code, String msg, T data) {
        Result<T> r = new Result<>();
        r.code = code; r.msg = msg; r.data = data;
        return r;
    }
}
```

**全局异常处理**（配合统一响应，前端永远拿到 `{code,msg,data}`）

```java
@RestControllerAdvice                     // = @ControllerAdvice + @ResponseBody
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)          // 自定义业务异常
    public Result<Void> handleBiz(BusinessException e) {
        return Result.fail(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)   // 参数校验失败
    public Result<Void> handleValid(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
                      .map(FieldError::getDefaultMessage)
                      .collect(Collectors.joining("; "));
        return Result.fail(400, msg);
    }

    @ExceptionHandler(Exception.class)                  // 兜底，别把堆栈返回给前端
    public Result<Void> handleAll(Exception e) {
        log.error("未捕获异常", e);
        return Result.fail(500, "系统繁忙，请稍后重试");
    }
}
```

**拦截器 HandlerInterceptor**（SpringMVC 提供，比 Filter 更"业务"）

```java
@Component
public class TokenInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse resp, Object handler) {
        // 只拦 Controller 方法，静态资源天然不过；能拿到 HandlerMethod（反射注解）
        if (req.getRequestURI().contains("/login")) return true;
        String token = req.getHeader("Authorization");
        if (token == null) { resp.setStatus(401); return false; }  // false = 中断
        return true;
    }
    @Override public void postHandle(...)  { }   // Controller 之后、视图渲染前
    @Override public void afterCompletion(...) { }// 整个请求完成后（异常也会走，适合清理）
}

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Autowired private TokenInterceptor tokenInterceptor;
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(tokenInterceptor)
                .addPathPatterns("/**")
                .excludePathPatterns("/login", "/static/**", "/error");
    }
}
```

---
## 六、JDBC

> 这一章是大纲外补充，但**必须懂**：MyBatis 的 `#{}` 为什么安全、连接池为什么必要、事务为什么会失效，根源全在 JDBC 这一层。

### 6.1 JDBC 是什么

JDBC（Java DataBase Connectivity）= **Java 访问数据库的标准接口**。JDK 只定义接口（`java.sql.*`），具体实现由各家数据库厂商提供（MySQL 的 `mysql-connector-j`、Oracle 的 `ojdbc`）。

```
你的代码 ──→ java.sql.Driver / Connection / Statement ...（接口，JDK 自带）
                          ↑ 实现
              mysql-connector-j（驱动 jar，运行期靠 SPI 自动加载）
                          ↓
                       MySQL 服务器
```

**核心五个对象**

| 对象 | 作用 |
| --- | --- |
| `DriverManager` | 管理驱动、创建连接 |
| `Connection` | 一个数据库连接（**昂贵资源**，用完必须还） |
| `Statement` / `PreparedStatement` | 执行 SQL |
| `ResultSet` | 结果集，游标逐行读 |
| `DataSource` | 连接池入口（现代写法，见 6.4） |

### 6.2 原生六步（背下来，面试让手写）

```java
public User findById(Long id) {
    String url  = "jdbc:mysql://localhost:3306/demo?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8";
    String user = "root", pwd = "123456";

    Connection conn = null;
    PreparedStatement ps = null;
    ResultSet rs = null;
    try {
        // ① 加载驱动（JDBC 4.0 之后可省略，SPI 自动加载，但写了不报错）
        Class.forName("com.mysql.cj.jdbc.Driver");
        // ② 获取连接
        conn = DriverManager.getConnection(url, user, pwd);
        // ③ 准备 SQL（用 ? 占位）
        ps = conn.prepareStatement("select id, name, age from t_user where id = ?");
        // ④ 设置参数（下标从 1 开始！）
        ps.setLong(1, id);
        // ⑤ 执行
        rs = ps.executeQuery();
        // ⑥ 遍历结果集
        if (rs.next()) {
            User u = new User();
            u.setId(rs.getLong("id"));
            u.setName(rs.getString("name"));
            u.setAge(rs.getInt("age"));
            return u;
        }
        return null;
    } catch (SQLException e) {
        throw new RuntimeException("查询用户失败", e);
    } finally {
        // 逆序关闭，每个都要判空（关闭顺序：rs → ps → conn）
        close(rs); close(ps); close(conn);
    }
}
```

**执行 SQL 的三个方法**

| 方法 | 用于 | 返回 |
| --- | --- | --- |
| `executeQuery()` | SELECT | `ResultSet` |
| `executeUpdate()` | INSERT / UPDATE / DELETE / DDL | `int` 影响行数 |
| `execute()` | 不确定时 | `boolean`（true 表示有结果集） |

**ResultSet 取值**

```java
while (rs.next()) {                          // next() 移动游标，返回是否有行
    rs.getLong("id");                        // 按列名（推荐，可读）
    rs.getString(2);                         // 按序号（从 1 开始，效率略高）
    rs.wasNull();                            // 判断上一个 getXxx 是否为 NULL（基本类型无法区分 0 和 null）
    rs.getObject("create_time", LocalDateTime.class);   // 新版可直接取时间类型
}
```

### 6.3 Statement vs PreparedStatement（重点，`#{}` 的根源）

```java
// ❌ Statement：字符串拼接 → SQL 注入
String sql = "select * from t_user where username = '" + name + "' and password = '" + pwd + "'";
// 攻击者传 name = "admin' -- "，密码随便填，SQL 变成：
// select * from t_user where username = 'admin' -- ' and password = 'xxx'
// -- 后面全被注释，直接以 admin 身份登录成功
Statement st = conn.createStatement();
ResultSet rs = st.executeQuery(sql);

// ✅ PreparedStatement：? 占位，参数走独立通道
PreparedStatement ps = conn.prepareStatement(
        "select * from t_user where username = ? and password = ?");
ps.setString(1, name);    // 无论 name 里写了什么，都只当"值"，不参与 SQL 语法解析
ps.setString(2, pwd);
ResultSet rs2 = ps.executeQuery();
```

| | Statement | PreparedStatement |
| --- | --- | --- |
| SQL 形式 | 拼接字符串 | `?` 占位符 |
| SQL 注入 | **有风险** | **免疫**（参数不当语法解析） |
| 预编译 | 每次都要数据库编译 | SQL 模板**只编译一次**，可复用执行计划 |
| 性能 | 批量时差 | 批量/重复执行快（`addBatch`/`executeBatch`） |
| 可读性 | 引号地狱 | 清晰 |
| 二进制数据 | 不能直接传 | `setBinaryStream` / `setBlob` |
| 用于 | DDL、动态表名 | **所有带参数的 DML/查询（99% 场景）** |

**为什么 `?` 能防注入（面试标准答案）**

> 因为 SQL 的**编译发生在参数传入之前**。`prepareStatement` 时数据库已经把 SQL 模板解析成执行计划，`?` 的位置被固定为"一个值"。之后 `setString` 传进来的内容只会被当作数据填充，不会被重新解析成 SQL 语法。而字符串拼接是**先拼成完整 SQL 再交给数据库解析**，用户输入就成了 SQL 的一部分。

**这就解释了 MyBatis 的两个符号**：

| 符号 | 底层 | 安全性 | 用途 |
| --- | --- | --- | --- |
| `#{}` | **PreparedStatement 的 `?`** | 安全 | 所有参数值 |
| `${}` | **字符串直接拼接** | 有注入风险 | 表名、列名、`order by` 字段等**不能用 `?` 的位置**（必须白名单校验） |

```xml
<!-- #{} → where name = ? ，值安全 -->
<select id="findByName" resultType="User">
    select * from t_user where name = #{name}
</select>

<!-- ${} → where name = '张三'，直接拼，只能用于结构部分 -->
<select id="findByColumn" resultType="User">
    select * from t_user order by ${column}
</select>
```

> 所以"为什么 MyBatis 用 `#{}` 而不是 `${}`"和"JDBC 为什么用 PreparedStatement"是**同一个问题**。

### 6.4 连接池（Druid / HikariCP）

**为什么必须用池**：建立一个 MySQL 连接要 TCP 握手 + 认证 + 会话初始化，**耗时 几十~几百 ms**。每次请求都新建连接，QPS 上不去，数据库连接数还会被打爆（MySQL 默认 `max_connections=151`）。

```
无池：每个请求  create → 用 → close（真关闭）      → 慢、连接数暴涨

有池：启动时建 N 个连接放进池子
      请求来了 → 借一个（borrow） → 用 → 还回池子（return，不真关）
      池子空了 → 等待（maxWait）→ 超时报错
```

| | **HikariCP** | **Druid** |
| --- | --- | --- |
| 定位 | **Spring Boot 2.x 起默认**，极致性能 | 阿里出品，功能全 |
| 性能 | 目前最快（字节码优化、无锁集合） | 略慢于 Hikari |
| 监控 | 较少（靠 Micrometer） | **内置 SQL 监控页** `/druid/index.html` |
| 防注入 | 无 | 内置 WallFilter |
| 选型 | 追求性能、新项目默认 | 需要 SQL 审计/监控面板（国内项目常见） |

**核心参数**（记住这几个就够）

| 参数 | Hikari 名 | Druid 名 | 建议 |
| --- | --- | --- | --- |
| 最小空闲 | `minimumIdle` | `minIdle` | 5 |
| 最大连接 | `maximumPoolSize` | `maxActive` | CPU 核数 × 2 + 磁盘数，一般 10~20 |
| 获取超时 | `connectionTimeout` | `maxWait` | 30s（别设 0 无限等） |
| 空闲回收 | `idleTimeout` | `minEvictableIdleTimeMillis` | 10 分钟 |
| 连接存活检测 | `keepaliveTime` | `validationQuery` + `testWhileIdle` | 必配 MySQL `select 1`，否则 `Communications link failure` |

```yaml
# Spring Boot：默认 Hikari，只改参数
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/demo?useSSL=false&serverTimezone=Asia/Shanghai
    username: root
    password: 123456
    hikari:
      minimum-idle: 5
      maximum-pool-size: 20
      connection-timeout: 30000
```

```xml
<!-- 换 Druid：加 starter 即可，Boot 会优先用 Druid -->
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-starter</artifactId>
    <version>1.2.20</version>
</dependency>
```

```yaml
spring:
  datasource:
    druid:
      url: jdbc:mysql://localhost:3306/demo
      username: root
      password: 123456
      initial-size: 5
      min-idle: 5
      max-active: 20
      max-wait: 30000
      validation-query: select 1
      test-while-idle: true
      stat-view-servlet:
        enabled: true
        login-username: admin
        login-password: admin
```

> **连接池最常见的线上事故**：`maximumPoolSize` 设太小 + 有慢 SQL → 连接被占满 → 后续请求全卡在 `connectionTimeout` → 整个服务雪崩。所以池大小和 SQL 耗时是一起看的。

### 6.5 事务控制

```java
Connection conn = null;
try {
    conn = dataSource.getConnection();
    conn.setAutoCommit(false);            // ★ 关闭自动提交，开启事务
    // ... 多条 DML
    conn.commit();                        // 全部成功才提交
} catch (Exception e) {
    if (conn != null) conn.rollback();    // 任一失败全部回滚
    throw e;
} finally {
    if (conn != null) conn.setAutoCommit(true);   // 恢复，归还池
    close(conn);
}
```

**ACID**

| 特性 | 含义 | 靠什么保证 |
| --- | --- | --- |
| **A** 原子性 | 要么全成功要么全失败 | undo log（回滚日志） |
| **C** 一致性 | 约束不被破坏（转账前后总额相等） | 由 A+I+D 共同保证，是目的 |
| **I** 隔离性 | 并发事务互不干扰 | 锁 + MVCC |
| **D** 持久性 | 提交后宕机也不丢 | redo log（重做日志） |

**隔离级别与问题**

| 级别 | 脏读 | 不可重复读 | 幻读 | MySQL 默认 |
| --- | --- | --- | --- | --- |
| READ UNCOMMITTED | ✅会 | ✅会 | ✅会 | |
| READ COMMITTED（Oracle 默认） | ❌ | ✅会 | ✅会 | |
| **REPEATABLE READ** | ❌ | ❌ | 基本不会（InnoDB 间隙锁解决大部分） | **✔** |
| SERIALIZABLE | ❌ | ❌ | ❌ | 串行，性能差 |

```sql
select @@transaction_isolation;                              -- 查看
set session transaction isolation level read committed;       -- 设置
```

**JDBC 事务为什么"会失效"**（提前埋个伏笔，`@Transactional` 同源问题）
- 事务是**同一个 Connection** 上的概念。如果两次操作用了两个不同连接，就不是一个事务。
- 所以 Spring 的 `@Transactional` 本质是：把同一个 `Connection` 绑定到当前线程（`ThreadLocal`），让 Service 里所有 Mapper 用同一个连接。
- 推论：**同类内部方法调用 `this.method()` 不走代理 → 事务失效**；**异常被自己 catch 掉 → 不回滚**；**非 public 方法 → 代理拦不到**。

### 6.6 MyBatis 为何出现（过渡到 005 文档）

原生 JDBC 的四大痛点，正是 MyBatis 要解决的：

| 痛点 | 原生 JDBC | MyBatis |
| --- | --- | --- |
| 样板代码多 | 六步 + 关闭 + 异常，查一个对象 30 行 | 一个接口方法 + 一条 SQL |
| 参数绑定繁琐 | `ps.setXxx(1, ...)` 顺序易错 | `#{name}` 按名字绑 |
| 结果映射手写 | `rs.getString("name")` 加列就要改代码 | `resultType` 自动映射（驼峰自动转） |
| SQL 散落 | 拼在 Java 字符串里，无法统一管理/优化 | 集中在 XML/注解，可 review、可复用 `<sql>` |
| 连接管理 | 手动借还 | 集成连接池，自动管理 |
| 动态条件 | 大量 if 拼 `and xxx` | `<if>` `<where>` `<foreach>` |

> 一句话：**JDBC 是"发动机"，MyBatis 是"整车"**。MyBatis 底层就是 JDBC + 反射 + 动态代理，`#{}` 就是 `PreparedStatement` 的 `?`。
> 详情见 `005_MyBatis与MyBatisPlus知识文档.md`。

---

## 七、MVC 三层架构与前后端分离演进

### 7.1 什么是 MVC

MVC 是一种**代码组织思想**，把"数据、显示、控制"分开：

| 角色 | 职责 | JavaWeb 里的对应 |
| --- | --- | --- |
| **M**odel | 数据 + 业务规则 | JavaBean / Service / 数据库 |
| **V**iew | 展示 | JSP / Thymeleaf / HTML + Vue |
| **C**ontroller | 接收请求、调 Model、选 View | Servlet / SpringMVC Controller |

**MVC 解决什么**：视图改了不动业务；业务改了不动视图。一个人改 JSP 不会踩到别人的 SQL。

### 7.2 三层架构（和 MVC 不是一回事！）

```
┌───────────────────────────────────────────────────────────┐
│  表现层 / Web 层（Controller）                             │
│  收请求、参数校验、调 Service、封装响应                     │
│  @RestController / Result<T> / 参数 DTO                    │
└──────────────────────────┬────────────────────────────────┘
                           │ 只能往下调，不能反向
┌──────────────────────────▼────────────────────────────────┐
│  业务逻辑层（Service）                                     │
│  核心业务规则、事务边界、多表编排、调用多个 Mapper          │
│  @Service / @Transactional / BusinessException             │
└──────────────────────────┬────────────────────────────────┘
                           │
┌──────────────────────────▼────────────────────────────────┐
│  数据访问层（Mapper / DAO）                                │
│  只做 CRUD，一条 SQL 一件事，不含业务判断                   │
│  MyBatis Mapper / MyBatis-Plus BaseMapper                  │
└──────────────────────────┬────────────────────────────────┘
                           ▼
                       MySQL
```

**MVC vs 三层架构**（面试常拿来挖坑）

| | MVC | 三层架构 |
| --- | --- | --- |
| 层面 | **表现层内部**的分工 | **整个应用**的纵向分层 |
| 目的 | 解耦"显示"与"控制" | 解耦"接口"、"业务"、"数据" |
| 关系 | 三层架构的**表现层**通常用 MVC 实现 | 一个系统可以不用 MVC，但一般都要分层 |

> 标准答案：**MVC 是表现层的设计模式，三层架构是应用的垂直分层；SpringMVC 的 C 就是 MVC 的 Controller，而 Service/Mapper 属于三层架构的后两层，不参与 MVC。**

### 7.3 各层职责划分（写代码的边界感）

| 层 | 该做 | 不该做 | 反例 |
| --- | --- | --- | --- |
| Controller | 接参、校验格式、调 Service、返回统一响应、转换 DTO/VO | 写 SQL、写业务判断、开事务 | 在 Controller 里 `if (balance < amount)` |
| Service | 业务规则、事务、编排多个 Mapper、抛业务异常 | 直接操作 `HttpServletRequest`、拼 JSON | 在 Service 里 `response.getWriter()` |
| Mapper | 一条 SQL 一件事、返回 Entity/PO | 做业务判断、调别的 Service | `select` 完在 Mapper 里算折扣 |

**实体类的四种叫法**（别混）

| 类型 | 用在哪 | 特点 |
| --- | --- | --- |
| **Entity / PO** | Mapper ↔ 数据库 | 和表一一对应，别加业务字段 |
| **DTO** | 前端 → Controller | 只含前端能传的字段（**防越权改 id/status**） |
| **VO** | Controller → 前端 | 只含前端要看的字段（**防泄露密码、手机号**） |
| **BO** | Service 内部 | 业务组合对象，可选 |

> 为什么不能直接用 Entity 接参/返回：用户可以在请求体里塞 `id`、`role=admin`、`balance=999999`，直接映射到 Entity 就是**越权漏洞**（Mass Assignment）。

### 7.4 演进史：Servlet+JSP → 前后端分离

```
【阶段一 1998-2010：Servlet + JSP + JavaBean（Model1/Model2）】
浏览器 ──请求──→ Servlet(Controller) ──→ JavaBean(Service/DAO) ──→ DB
                    │
                    └── forward 到 JSP ──→ JSP 里写 <% %> 拼 HTML ──→ 返回整页 HTML

问题：JSP 里混着 Java 代码和 HTML，前端改个按钮要后端发版；页面全靠服务端渲染，
      每次交互都整页刷新；JSP 编译报错难排查。

【阶段二 2010-2015：SSM（Spring + SpringMVC + MyBatis）+ JSP/FreeMarker】
分层清晰了，但仍然是"服务端渲染"，动静仍然没分离。AJAX 开始局部刷新。

【阶段三 2015-今：前后端分离】
前端（Vue/React SPA，独立仓库、独立部署）  ←── HTTP/JSON 接口 ──→  后端（SpringBoot）
           Nginx 托管静态资源                      RESTful API

优点：① 前端独立发版，不依赖后端  ② 后端只出接口，可同时服务 App/小程序/大屏
     ③ 前端工程化（Vite/TS/组件库）  ④ 职责边界清晰，可并行开发
代价：① 跨域问题  ② 首屏慢（要等 JS 下载执行）③ SEO 差（可选 SSR/预渲染解决）
     ④ 接口契约要维护（Swagger/OpenAPI）
```

| 对比项 | Servlet + JSP | 前后端分离 |
| --- | --- | --- |
| 谁生成 HTML | 服务端（JSP 模板） | 浏览器（Vue 渲染） |
| 数据格式 | request 域 + 整页 HTML | JSON |
| 页面跳转 | 服务端 forward / redirect | 前端路由（不刷新） |
| 部署 | 打 war 丢 Tomcat | 前端 dist 上 Nginx，后端 jar 单独跑 |
| 联调 | 一起改一个工程 | 靠接口文档 + Mock |
| 首屏 | 快 | 慢（需优化：路由懒加载、CDN、SSR） |
| SEO | 好 | 差 |

**当前主流形态**

```
用户浏览器
   │  https://www.demo.com
   ▼
Nginx（443）── /            → /usr/share/nginx/html   （前端 dist 静态文件）
   │        └─ /api/**      → proxy_pass http://backend:8080  （反向代理，顺便解决跨域）
   ▼
Spring Boot（8080，内嵌 Tomcat）
   Controller → Service → Mapper → MySQL / Redis
```

> 这样部署后**同源了，跨域问题自然消失**——这也是生产环境最常用的跨域解法。

---

## 八、部署与调试

### 8.1 静态资源放哪

| 场景 | 位置 | 访问方式 |
| --- | --- | --- |
| **Spring Boot 默认** | `src/main/resources/static/` | `http://localhost:8080/文件名`（无 static 前缀） |
| Spring Boot 也可 | `resources/public/`、`resources/META-INF/resources/`、`resources/resources/` | 同上，四个目录都扫 |
| 传统 war 项目 | `webapp/` 目录（`src/main/webapp`） | `http://localhost:8080/项目名/文件名` |
| 前后端分离（**主流**） | 前端 `dist/` 丢给 **Nginx** | Nginx root 指向 dist |
| 上传的文件 | **绝不能放项目目录**（重新部署就没了） | 独立目录 + Nginx 映射或对象存储 OSS |

```yaml
# 自定义静态资源目录 + 上传文件映射（本地开发常用）
spring:
  web:
    resources:
      static-locations: classpath:/static/, file:./upload/
```

```java
// 把磁盘目录映射成 URL（生产建议用 OSS 或 Nginx，别让 Tomcat 传文件）
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/upload/**")
                .addResourceLocations("file:D:/data/upload/");
    }
}
```

**顺序坑**：`@RequestMapping("/**")` 或拦截器 `/**` 会把静态资源也拦掉，导致 JS/CSS 404。解决：拦截器 `excludePathPatterns("/static/**", "/favicon.ico")`。

### 8.2 常见错误码排错表

| 现象 | 最可能原因 | 怎么查 |
| --- | --- | --- |
| **404** | URL 写错 / 少了 `context-path` / Controller 没被扫描到（不在启动类同级或子包）/ 静态资源路径错 / Nginx 没转发 | F12 Network 看实际请求 URL；看启动日志有没有 `Mapped "{[/xxx]}"` |
| **405** | 方法不对（前端 GET，接口只写了 `@PostMapping`） | 看 Network 的 Request Method；看后端映射日志 |
| **400** | JSON 字段类型不匹配 / 日期格式错 / `@RequestBody` 用在表单上 / 校验失败 | 看后端日志 `HttpMessageNotReadableException`、`MethodArgumentNotValidException` |
| **415** | 忘写 `Content-Type: application/json` | 看请求头 |
| **401 / 403** | 没带 token / token 过期 / 无权限 | 看 `Authorization` 头；看拦截器日志 |
| **500** | 后端抛异常（空指针、SQL 错、类型转换） | **看 catalina.out / 控制台第一个 `Caused by`**，那是根因 |
| **502** | Nginx 连不上后端（后端没启动/端口错/防火墙） | `curl http://127.0.0.1:8080/actuator/health` |
| **504** | 后端太慢，Nginx 超时 | 查慢 SQL、`proxy_read_timeout` |
| 中文乱码 | 编码不统一（GET 的 URI 编码 / 响应 `Content-Type` 没写 charset） | `server.servlet.encoding.charset=UTF-8` + `force=true` |
| 跨域报错 | 没配 CORS 或预检没放行 OPTIONS | 看 Console 报错里的 `Access-Control-Allow-*` |
| 静态资源 404 | 被拦截器/安全框架拦了，或路径带了 `/static` 前缀 | 直接浏览器打开 URL 试 |
| `Port 8080 was already in use` | 端口被占 | `netstat -ano \| findstr :8080` |

**500 排错铁律**：日志里从上往下找**第一个 `Caused by`**，那才是根因；最外层异常往往是"包装过的"（如 `ServletException` 包着 `NullPointerException`）。

### 8.3 浏览器 F12 Network 怎么看请求

打开 F12 → **Network** 面板 → 勾选 `Preserve log`（防止跳转丢记录）→ 操作页面 → 点具体请求。

| 标签 | 看什么 |
| --- | --- |
| **Headers** | ① Request URL 对不对 ② Request Method ③ Status Code ④ Request Headers（`Content-Type`、`Authorization`、`Cookie`）⑤ Response Headers（`Set-Cookie`、`CORS` 头） |
| **Payload**（旧版叫 Request Payload / Form Data） | **前端到底传了什么**——参数没收到先看这里 |
| **Preview / Response** | 后端返回的原始内容（JSON 报错信息常在这） |
| **Timing** | 时间花在 DNS / 连接 / 等待(TTFB) / 下载 哪一段 |
| **Console** | JS 报错、跨域报错、`console.log` 输出 |

**排查三板斧（照顺序走）**

```
① 请求发出去了吗？      Network 里有没有这条请求
        │ 没有 → 前端代码问题（事件没绑上、被 e.preventDefault 拦了、URL 拼错）
        ▼ 有
② 状态码是多少？
   4xx → 我的问题：参数/路径/方法/权限
   5xx → 后端问题：去翻服务端日志
   200 但数据不对 → 看 Response，再查后端 SQL
        │
        ▼
③ 前端渲染了吗？        Elements 面板看 DOM 有没有变，Console 有没有报错
```

**curl 复现**（比浏览器更能定位是前端还是后端问题）

```bash
curl -i -X POST http://localhost:8080/app/users \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer xxx" \
     -d '{"name":"张三","age":20}'
```

如果 curl 也 500 → 后端问题；curl 正常但浏览器报错 → 前端问题或跨域问题。

### 8.4 部署命令（速查）

```bash
# 后端
mvn clean package -DskipTests
java -jar demo-1.0.0.jar --server.port=8080
nohup java -jar demo.jar > app.log 2>&1 &        # 后台跑

# 传统 war 部署
cp demo.war $TOMCAT_HOME/webapps/
$TOMCAT_HOME/bin/startup.sh

# 前端
npm run build            # 产物在 dist/
scp -r dist/* root@server:/usr/share/nginx/html/
```

```nginx
# Nginx 托管 SPA + 反代后端（关键：try_files 解决刷新 404）
server {
    listen 80;
    server_name www.demo.com;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;    # history 路由必配，否则刷新页面 404
    }
    location /api/ {
        proxy_pass http://127.0.0.1:8080/;   # 末尾斜杠会去掉 /api 前缀
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

> 详细 Nginx 配置见 `007_Nginx知识文档.md`，容器化部署见 `006_Docker知识文档.md`。

---

## 九、前端工程化简述

### 9.1 为什么要工程化

手写 `<script src>` 的时代问题：依赖顺序靠人记、没有模块打包、不能写 Sass/TS、改一行要手动刷缓存、多人协作产物不一致。工程化 = **把"开发体验"和"生产性能"分开**：开发用模块/TS/热更新，构建时压缩合并加 hash。

### 9.2 npm / pnpm

| | npm | pnpm |
| --- | --- | --- |
| 安装速度 | 一般 | **快 2~3 倍**（硬链接复用） |
| 磁盘占用 | 每个项目一份 `node_modules` | **全局仓库 + 硬链接**，省 70% |
| 幽灵依赖 | 有（能引到没声明的包） | **没有**（严格 node_modules 结构） |
| 锁文件 | `package-lock.json` | `pnpm-lock.yaml` |
| 命令 | `npm i / npm run dev` | `pnpm i / pnpm dev` |

```bash
npm init -y                     # 生成 package.json
npm install vue axios           # 装到 dependencies（运行时需要）
npm install -D vite eslint      # 装到 devDependencies（只在开发/构建用）
npm uninstall axios
npm run dev                     # 跑 package.json scripts 里的 dev

npm config set registry https://registry.npmmirror.com   # 国内换源
```

**`package.json` 关键字段**

| 字段 | 作用 |
| --- | --- |
| `dependencies` | 运行时依赖（vue、axios）→ **会被打进产物** |
| `devDependencies` | 构建期依赖（vite、eslint、sass）→ 不进产物 |
| `scripts` | `dev` / `build` / `preview` / `lint` |
| `type: "module"` | 用 ESM 语法 |
| 版本号 `^1.2.3` | `^` 允许次版本升级，`~` 只允许补丁，无前缀锁定 |

> **`node_modules` 绝不进 Git**，靠 `package.json` + 锁文件还原。`^` 号和锁文件同时存在才保证"我装的和同事装的一样"。

### 9.3 Vite

Vite = 开发服务器 + 打包器。核心两点：

1. **开发时不用打包**：利用浏览器原生 ESM，按需编译单个文件，启动**毫秒级**（webpack 项目大了要几分钟）。
2. **生产用 Rollup 打包**：Tree-shaking、代码分割、压缩、加 hash。

```bash
npm create vite@latest my-app -- --template vue
cd my-app && npm i && npm run dev
```

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [vue()],
    base: './',                     // 部署到子目录时改这里，否则资源 404
    server: {
        port: 5173,
        proxy: {                    // 开发期跨域靠代理
            '/api': {
                target: 'http://localhost:8080',
                changeOrigin: true,
                rewrite: p => p.replace(/^\/api/, '')
            }
        }
    },
    build: {
        outDir: 'dist',
        sourcemap: false,           // 生产别开，会暴露源码
        rollupOptions: {
            output: {
                manualChunks: { element: ['element-plus'], vue: ['vue', 'vue-router'] }
            }
        }
    }
});
```

### 9.4 打包产物与部署

```bash
npm run build
# dist/
# ├── index.html
# └── assets/
#     ├── index-a1b2c3d4.js      ← hash 用于长缓存，内容变了文件名就变
#     └── index-e5f6g7h8.css
```

| 要点 | 说明 |
| --- | --- |
| **文件名 hash** | 内容变了 hash 变，可以设 `Cache-Control: max-age=31536000, immutable`，用户永远拿最新 |
| `index.html` **不能长缓存** | 它是入口，必须 `no-cache`，否则用户永远加载旧版本 |
| **history 路由** | Nginx 必须配 `try_files $uri $uri/ /index.html`，否则刷新 404 |
| **base 路径** | 部署在 `/admin/` 下要设 `base: '/admin/'`，否则 JS 404 白屏 |
| gzip / brotli | Nginx `gzip on` 可再省 60% 体积 |
| 环境变量 | `VITE_API_BASE` 写在 `.env.production`，用 `import.meta.env.VITE_API_BASE` 读取（**只暴露 VITE_ 前缀**） |

```bash
# 本地验证产物（别用 dev server 验证，行为不一样）
npm run preview
```

---
# 第三部分 高频面试点

> 前面各章是"知识"，这一章是"答案"。九个问题必须能**脱稿讲 1 分钟以上**，每个都给出「一句话结论 + 展开 + 追问应对」。

## 十、高频面试点讲透

### 10.1 HTTP 与 HTTPS

**一句话**：HTTPS = HTTP + TLS，在 HTTP 和 TCP 之间加了一层加密，默认端口从 80 变 443。

```
HTTP ：  应用层 HTTP  ────────────────────────→  TCP  →  IP
HTTPS：  应用层 HTTP  →  TLS/SSL（加密+认证） →  TCP  →  IP
```

| | HTTP | HTTPS |
| --- | --- | --- |
| 端口 | 80 | **443** |
| 明文/加密 | 明文，可被中间人抓包篡改 | 加密，防窃听、防篡改 |
| 身份认证 | 无（不知道对面是不是真网站） | **有证书**，CA 签发，防钓鱼/防 DNS 劫持 |
| 性能 | 快 | 多 TLS 握手（1~2 个 RTT），可用 TLS1.3 + 会话复用优化 |
| 证书 | 不需要 | 需要（免费 Let's Encrypt 也有） |
| SEO | 无优势 | 搜索引擎加权，浏览器标"不安全" |

**HTTPS 加密为什么用两种算法**（这是真正的考点）

```
① 非对称加密（RSA/ECDHE）：安全但慢，只用来"协商出对称密钥"
② 对称加密（AES）：快，用协商出的密钥加密真正的业务数据
```

**握手流程（TLS 1.2 简化 4 步）**

```
客户端                                          服务器
  │ ① ClientHello：支持的版本/加密套件/随机数R1 ──→ │
  │ ←── ② ServerHello：选定套件/随机数R2 + 证书 ── │
  │ ③ 校验证书（CA 链、域名、有效期）              │
  │    用证书公钥加密 PreMaster（RSA 密钥交换）──→ │
  │    双方用 R1+R2+PreMaster 算出同一个对称密钥    │
  │ ←── ④ Finished（之后全用对称密钥）───────────→ │
  │ ══════ 加密的 HTTP 报文 ══════                 │
```

> **追问"证书能防什么"**：防中间人。中间人没有合法私钥，无法解密；伪造证书浏览器会报警。**追问"为什么不全程非对称"**：非对称加解密慢几十倍，大流量扛不住。

### 10.2 GET vs POST

**一句话**：GET 是"我要看"，POST 是"我要改"；语义不同，而不是"安全/不安全"的区别。

| 维度 | GET | POST |
| --- | --- | --- |
| 语义（RFC 7231） | 获取资源，**安全且幂等** | 处理数据，**非安全非幂等** |
| 参数位置 | URL query（`?a=1&b=2`） | 请求体 body |
| 长度限制 | 受 URL 长度限制（浏览器约 2KB，服务器 `maxHttpHeaderSize` 8KB） | 理论无限（`maxPostSize` 默认 2MB） |
| 编码 | 只能 URL 编码（ASCII），中文要 `encodeURIComponent` | 支持任意编码，可传文件 |
| 缓存 | 可被浏览器/CDN 缓存 | 默认不缓存 |
| 书签/历史 | 可收藏、可回退 | 不可 |
| 幂等 | ✅ 重复请求无副作用 | ❌ 重复提交会建多条 |
| 刷新行为 | 无害 | 弹"确认重新提交表单" |
| 日志/Referer 泄露 | 参数会进服务器日志、Referer 头 | body 不进日志，相对安全 |

**必须纠正的三个误区**

| 误区 | 真相 |
| --- | --- |
| "POST 比 GET 安全" | **错**。两者都是明文（除非 HTTPS），F12 都能看到。POST 只是不显示在地址栏、不进日志，敏感数据必须靠 HTTPS |
| "GET 只能传 2KB" | 是**浏览器/服务器实现限制**，不是 HTTP 协议规定 |
| "POST 会产生两个 TCP 包" | 老掉牙的说法。现代浏览器先发 header，服务器回 100-continue 再发 body，但**这是实现细节，不能当标准答案**，且多数场景就是一个包 |

**怎么答得漂亮**：先说"语义区别是根本"，再说参数位置、幂等性、缓存、长度，最后补一句"它们安全性上没有本质区别，都要靠 HTTPS"。

### 10.3 状态码

**一句话**：5 个类别，重点记 200/301/302/304/400/401/403/404/405/500/502/504。

| 类别 | 含义 | 记忆 |
| --- | --- | --- |
| 1xx | 信息 | 100 Continue（大文件上传用） |
| 2xx | 成功 | 200 OK、201 Created、204 No Content |
| 3xx | 重定向 | 301 永久、302 临时、304 协商缓存 |
| 4xx | **客户端错** | 400 参数、401 未认证、403 无权限、404 不存在、405 方法错、415 类型错、429 限流 |
| 5xx | **服务端错** | 500 代码异常、502 网关连不上、503 不可用、504 网关超时 |

**最容易混的三组**

| 对比 | 区别 |
| --- | --- |
| **401 vs 403** | 401 = **你是谁不知道**（没登录/token 失效 → 应该跳登录）；403 = **知道你是谁，但你不配**（登录了但没角色权限 → 提示无权限） |
| **301 vs 302** | 301 永久，浏览器会缓存（下次直接跳，不再问服务器）→ **配错很难回滚**；302 临时，每次都问。换域名用 301，登录跳转用 302 |
| **404 vs 405** | 404 = **路径不存在**；405 = 路径存在但**方法不支持**。404 说明你 URL 拼错了，405 说明你该用 POST 却用了 GET |

**304 是什么**：浏览器带 `If-None-Match: <etag>` 来问"我这份缓存还能用吗"，服务器回 304 + 空 body，**省流量**。这不叫"错误"，是协商缓存命中。

### 10.4 Cookie vs Session vs Token / JWT

**一句话**：Cookie 是"存哪"，Session 是"服务端记着"，Token 是"客户端自己带着凭证，服务端不记"。

```
【Session 模式：有状态】
浏览器                         服务器（内存/Redis）
Cookie: JSESSIONID=ABC  ──→   Session池[ABC] = {userId:1, name:张三}
                              ↑ 每个用户一条，服务器要存

【JWT 模式：无状态】
浏览器                         服务器
Authorization: Bearer eyJhbGci...  ──→  验签（用密钥算一遍签名）
                                        ✓ 通过 → 直接从 payload 里读 userId
                                        ✗ 不通过 → 401
                              ↑ 服务器什么都不存
```

**三方对比表**

| 维度 | Cookie | Session | Token / JWT |
| --- | --- | --- | --- |
| 存储位置 | 客户端（浏览器） | **服务端**（内存/Redis） | 客户端（localStorage/Cookie） |
| 服务端是否存状态 | 否 | **是** | **否（无状态）** |
| 容量 | 单个约 4KB，每域约 50 个 | 无限制（占服务端内存） | 受 header 大小限制（别塞太多） |
| 跨域 | 受同源策略限制 | 靠 Cookie 传 id，同样受限 | **天然跨域**（放 header 即可） |
| 集群/分布式 | 天然支持 | **需 Session 共享**（Redis/粘性/复制） | **天然支持**，无需共享 |
| 移动端/小程序 | 支持差 | 支持差 | **友好** |
| 注销/踢人 | — | 服务端删 Session 即失效 | **难**（签发了就有效到过期，需黑名单） |
| 能否篡改 | 能（用户可改） | 不能（只有 id 在客户端） | **不能**（改了签名就错） |
| 防 CSRF | 需 `SameSite` | 需 `SameSite`/token | 天然免疫（不靠 Cookie 自动携带） |
| 典型场景 | 记住主题、语言、跟踪 id | 传统单体后台管理 | **前后端分离、App、微服务** |

**Session 共享的三种做法**（追问必考）

| 方案 | 做法 | 缺点 |
| --- | --- | --- |
| Session 复制 | Tomcat 集群互相同步 | 用户多时网络风暴 |
| 粘性会话（sticky） | Nginx `ip_hash` 固定打到同一台 | 一台挂了用户就掉线，负载不均 |
| **集中存储（Redis）** | `spring-session-data-redis`，Session 存 Redis | **主流方案**，加个依赖就完事 |

**JWT 结构**（三部分，用 `.` 分隔）

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 . eyJzdWIiOiIxMjMiLCJuYW1lIjoi5byg5LiJIiwiZXhwIjoxNzAwMDAwMDAwfQ . dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
└────────── Header ──────────┘   └──────────────── Payload ────────────────┘   └────────── Signature ──────────┘
   {"alg":"HS256","typ":"JWT"}       {"sub":"123","name":"张三","exp":...}         HMACSHA256(base64(header)+"."+base64(payload), 密钥)
```

| 部分 | 内容 | 是否加密 |
| --- | --- | --- |
| Header | 算法、类型 | **只是 Base64 编码，可解码** |
| Payload | 业务声明（userId、exp 过期时间、iat 签发时间） | **只是 Base64 编码，可解码** |
| Signature | 用密钥对前两段签名 | 用于**防篡改**，不是加密 |

> **关键认知**：JWT **不是加密的**，只是签名防篡改。**绝不能在 payload 里放密码、手机号等敏感信息**（任何人 base64 解码就能看）。

**JWT 的三个硬伤（说出来加分）**

1. **无法主动失效**：签发后到过期前一直有效。解决：短有效期（15min）+ Refresh Token，或维护黑名单（这就又有状态了）。
2. **体积大**：每次请求都带，比 `JSESSIONID` 大几十倍。
3. **续期麻烦**：不能像 Session 那样滑动过期，只能重新签发。

**选型建议**：单体后台管理 → Session（简单）；前后端分离/App/微服务 → JWT 或 **Opaque Token + Redis**（可撤销，兼顾无状态和可控）。

### 10.5 转发 vs 重定向

**一句话**：转发是**服务器内部一次请求**（地址栏不变，request 域带得走）；重定向是**浏览器两次请求**（地址栏变，request 域带不走）。

| | forward | redirect |
| --- | --- | --- |
| 请求次数 | 1 | 2 |
| 谁发起 | 服务器 | 浏览器（收到 302 后） |
| 地址栏 | 不变 | 变 |
| request 域 | 保留 | 丢失 |
| 能否跨应用/跨域 | 不能 | 能 |
| 能否访问 WEB-INF | 能 | 不能 |
| 底层 | `RequestDispatcher.forward()` | `response.sendRedirect()` → 302 + Location |
| 性能 | 好 | 多一次往返 |

**怎么选**（有判断标准才叫会）

| 场景 | 选 | 原因 |
| --- | --- | --- |
| 查询后展示结果页，要把数据带到页面 | **forward** | request 域能带走 |
| 登录成功跳主页 | **redirect** | 地址栏要变，刷新不能重复提交 |
| POST 提交表单成功后 | **redirect（PRG）** | 防重复提交 |
| 跳外部网站 / 跳 https | **redirect** | forward 只能应用内部 |
| 拦截器/权限不足跳登录 | **redirect** | 需要用户看到新 URL |

### 10.6 Servlet 生命周期

**一句话**：实例化一次 → `init` 一次 → `service` 每请求一次 → `destroy` 一次。

```
容器启动或首次请求
      │
      ├─ 1. 实例化（反射调无参构造）       ── 1 次
      ├─ 2. init(ServletConfig)           ── 1 次（读 init-param，做重初始化）
      │
      ├─ 3. service(req, resp)            ── N 次（并发！内部按 method 分发 doGet/doPost）
      │
      └─ 4. destroy()                     ── 1 次（容器正常关闭/应用卸载）
```

**必须补的三句**

1. **单例非线程安全**：容器只有一个实例，多线程共用一个对象。**不要在 Servlet 里写成员变量存请求数据**（要存用局部变量或 `ThreadLocal`）。
2. **`init` 默认懒加载**：第一次请求才初始化。`<load-on-startup>1</load-on-startup>` 或 `@WebServlet(loadOnStartup = 1)` 可提前。
3. **`destroy` 不一定执行**：`kill -9` 强杀进程时不会调，所以关键数据别指望在 `destroy` 里落盘。

**追问"HttpServlet 的 service 做了什么"**：把 `ServletRequest` 强转成 `HttpServletRequest`，读 `getMethod()`，`GET → doGet`、`POST → doPost`，其他方法默认返回 405。

### 10.7 Filter 与 Interceptor 的区别

**一句话**：Filter 是 **Servlet 规范**的（容器级，拦所有请求），Interceptor 是 **SpringMVC** 的（框架级，只拦进 Controller 的请求）。

```
请求
 │
 ├─→ Filter1（Servlet 规范，Tomcat 调）   ← 能拦静态资源、能改 request/response 包装
 │    ├─→ Filter2
 │    │    ├─→ DispatcherServlet
 │    │    │     ├─→ Interceptor.preHandle   ← 只拦 Controller 映射，能拿到 HandlerMethod
 │    │    │     ├─→ Controller 方法
 │    │    │     ├─→ Interceptor.postHandle
 │    │    │     └─→ 视图渲染
 │    │    │     └─→ Interceptor.afterCompletion
 │    └─← Filter2 后置
 └─← Filter1 后置
```

| 维度 | **Filter** | **Interceptor** |
| --- | --- | --- |
| 所属规范 | **Servlet 规范**（javax/jakarta.servlet） | **SpringMVC**（Spring 自己的） |
| 谁调用 | Servlet 容器（Tomcat） | DispatcherServlet |
| 拦截范围 | **所有请求**，含静态资源、JSP | **只拦 Controller 请求**（静态资源默认不过） |
| 能否拿到 Spring Bean | 默认不能（Filter 由容器创建，`@Autowired` 注入的可能是 null） | **能**，本身就是 Spring 管理的 Bean |
| 能否拿到方法信息 | 不能（不知道最终哪个方法） | **能**，`HandlerMethod` 可读注解、参数 |
| 粒度 | URL 模式 | URL 模式 + 方法注解 |
| 三个方法 | `init` / `doFilter` / `destroy` | `preHandle` / `postHandle` / `afterCompletion` |
| 典型用途 | 编码、跨域、XSS 包装、请求日志、压缩 | **登录校验、权限注解、幂等、接口耗时统计** |
| 执行顺序 | 在 Interceptor 之前 | 在 Filter 之后 |

**怎么答**：先说"规范和层级不同"，再说"范围不同（Filter 拦一切，Interceptor 只拦 Controller）"，再说"能力不同（Interceptor 能拿 Bean 和方法信息）"，最后给结论："**通用横切用 Filter，业务相关（登录/权限）用 Interceptor**"。

> 顺带一句加分：Spring Security 的过滤器链是 Filter，AOP 是方法级（比 Interceptor 更细，能拦 Service 内部方法）。

### 10.8 跨域产生原因与解决

**一句话**：**浏览器的同源策略**——协议 + 域名 + 端口任一不同就跨域，浏览器会拦住**响应**，不让 JS 读取。

```
页面 http://localhost:5173  ──请求──→  http://localhost:8080/app/user
        ↑ 协议同、域名同、端口不同(5173 vs 8080) → 跨域

请求确实发出去了，后端也确实响应了 200，
但浏览器检查响应头没有 Access-Control-Allow-Origin: http://localhost:5173
→ 拦截响应，JS 拿不到数据，Console 报 CORS 错误
```

| 问题 | 答案 |
| --- | --- |
| 谁在拦？ | **浏览器**（不是服务器，也不是网络） |
| 拦的是什么？ | **响应数据的读取**，请求本身通常已经发出 |
| 为什么要有？ | 防止恶意站点用你的 Cookie 调你的银行接口（CSRF） |
| 服务端受影响吗？ | **不受**，所以后端日志能看到请求，Postman/curl 也正常 |

**三种解法（按推荐度）**

| 方案 | 做法 | 评价 |
| --- | --- | --- |
| **① Nginx 反向代理**（生产首选） | 前端和后端同域，`/api` 转发到后端 | 一次配置，永久同源，无需改代码 |
| **② 后端 CORS**（开发/对外开放 API） | 返回 `Access-Control-Allow-*` 头，Spring 用 `@CrossOrigin` 或 `WebMvcConfigurer` | 标准方案，注意 OPTIONS 预检 |
| ③ 开发代理 | Vite `server.proxy` | 只在开发期有效，**上线必须换 ① 或 ②** |
| ❌ JSONP | `<script>` 加载 | 只支持 GET，有 XSS 风险，已淘汰 |
| ❌ `document.domain` | 只对同主域的子域有效 | 已废弃 |

**必须知道的"预检"细节**

```
简单请求（GET/HEAD/POST + Content-Type 仅限三种）→ 直接发，看响应头
非简单请求（application/json / PUT / DELETE / 自定义头）→ 浏览器先发 OPTIONS
     OPTIONS /app/user
     Origin: http://localhost:5173
     Access-Control-Request-Method: POST
     Access-Control-Request-Headers: content-type
     
     后端必须返回 200 + 允许的头，浏览器才发真正的 POST
```

所以"**POST 一个 JSON 接口，Network 里出现两条记录（OPTIONS + POST）是正常的**"。

**带 Cookie 的跨域**（三处必须同时满足）

```javascript
// 前端
fetch(url, { credentials: 'include' });     // axios: withCredentials: true
```
```java
// 后端：Allow-Origin 不能是 "*"，必须是具体域名
registry.allowedOriginPatterns("*").allowCredentials(true);
```
```javascript
// Cookie 本身
SameSite=None; Secure;   // 跨站必须 None + Secure（HTTPS）
```

### 10.9 MVC 与三层架构（Controller/Service/Mapper 职责）

**一句话**：**MVC 是表现层的设计模式，三层架构是应用的垂直分层**；Controller 属于 MVC 的 C，Service/Mapper 属于三层架构的后两层。

```
              ┌─────────────── 三层架构（纵向）───────────────┐
              │ Controller（表现层）—— 内部用 MVC 组织        │
              │      M: Entity/DTO/VO   V: JSON/HTML          │
              │      C: @RestController                        │
              ├───────────────────────────────────────────────┤
              │ Service（业务层）                              │
              ├───────────────────────────────────────────────┤
              │ Mapper/DAO（数据层）                           │
              └───────────────────────────────────────────────┘
```

| 层 | 职责 | 禁止 | 面试追问的答法 |
| --- | --- | --- | --- |
| **Controller** | 接收请求、参数绑定与校验、调 Service、组装 `Result` | 写业务判断、写 SQL、开事务 | "Controller 只做协议转换，业务一律下沉 Service" |
| **Service** | 业务规则、事务边界、编排多个 Mapper、抛业务异常 | 碰 `HttpServletRequest`、拼 JSON、写 SQL | "事务注解加在 Service 的 public 方法上" |
| **Mapper** | 单表/单条 SQL 的 CRUD | 做业务判断、调别的 Service | "Mapper 只负责取数，不负责判断能不能取" |

**为什么必须分层**（不是八股，是真理由）

1. **可测试**：Service 不依赖 HTTP，单元测试好写。
2. **可复用**：同一个 Service 方法既能被 HTTP 接口调，也能被定时任务/MQ 消费者调。
3. **事务边界清晰**：事务在一个 Service 方法内，不会被 Controller 拆碎。
4. **换 UI 不动业务**：从 JSP 换 Vue，只改 Controller 返回格式。

---

## 十一、面试必答清单（20 题）

每题给「标准答法骨架」，答题时按骨架展开，别背整段。

1. **一次 HTTP 请求从浏览器到数据库再回来，经过哪些环节？**
   → DNS → TCP 三次握手 → HTTP 请求报文 → Tomcat Connector 解析 → Mapper 找 Servlet → Filter 链 → DispatcherServlet → Controller → Service → Mapper → JDBC 连接池 → MySQL → ResultSet → JSON → 响应报文 → 浏览器渲染。

2. **GET 和 POST 的区别？**
   → 语义（查 vs 改）→ 参数位置（URL vs body）→ 幂等（幂等 vs 非幂等）→ 缓存（可缓存 vs 不缓存）→ 长度限制（实现限制）→ **最后纠正：两者都不加密，安全靠 HTTPS**。

3. **常见状态码有哪些？401 和 403 什么区别？**
   → 背 200/301/302/304/400/401/403/404/405/500/502/504；401 是没认证，403 是认证了没权限。

4. **Cookie、Session、Token 的区别？Session 在集群下怎么共享？**
   → Cookie 客户端存、Session 服务端存有状态、Token 客户端存无状态；集群三种方案：复制/粘性/Redis 集中存储，选 Redis。

5. **JWT 的三段结构？它加密了吗？**
   → Header.Payload.Signature；**只是 Base64 编码 + 签名防篡改，不加密**，所以不能放敏感信息；缺点是无法主动失效。

6. **转发和重定向的区别？什么时候用哪个？**
   → 一次请求 vs 两次、地址栏变不变、request 域带不带得走；查询展示用转发，登录成功/防重复提交用重定向（PRG）。

7. **Servlet 生命周期？Servlet 是线程安全的吗？**
   → 实例化 1 次 → init 1 次 → service N 次 → destroy 1 次；**单例，非线程安全**，别用成员变量存请求数据。

8. **Filter 和 Interceptor 的区别？**
   → Servlet 规范 vs SpringMVC；拦所有请求 vs 只拦 Controller；能不能拿 Bean 和方法信息；通用横切用 Filter，登录权限用 Interceptor。

9. **跨域是怎么产生的？有几种解决办法？**
   → 同源策略（协议/域名/端口）+ 浏览器拦响应；Nginx 反代、CORS、开发代理；带 Cookie 要 `Allow-Credentials` + 具体 Origin + SameSite=None;Secure。

10. **为什么要预检请求（OPTIONS）？什么情况会触发？**
    → 非简单请求（JSON、PUT/DELETE、自定义头）浏览器先问服务器是否允许，避免直接发出有副作用的请求。

11. **HTTP 和 HTTPS 的区别？HTTPS 怎么做到安全的？**
    → TLS 加密 + 证书认证 + 443；非对称协商密钥、对称加密数据；证书防中间人。

12. **MVC 和三层架构是一回事吗？Controller/Service/Mapper 各管什么？**
    → 不是；MVC 是表现层模式，三层是应用分层；Controller 只做协议转换，Service 管业务和事务，Mapper 只管 SQL。

13. **Maven 的坐标是什么？依赖冲突怎么解决？**
    → GAV；路径最短优先、同路径先声明优先；用 `dependency:tree` 排查，`exclusions` 排除，`dependencyManagement` 统一版本。

14. **Maven 的 scope 有哪几种？lombok 和 mysql 驱动该用什么？**
    → compile/test/provided/runtime/system/import；lombok 用 provided，驱动用 runtime。

15. **`package` 和 `install` 的区别？为什么要有多模块？**
    → package 只到本项目 target，install 装进本地仓库供别的模块依赖；多模块为了复用公共代码、统一版本、一次构建。

16. **Tomcat 的目录结构和默认端口？怎么部署一个项目？**
    → bin/conf/lib/logs/webapps/work；8080；丢 war 到 webapps，或在 `conf/Catalina/localhost/` 建 Context xml。

17. **JDBC 的六步？Statement 和 PreparedStatement 的区别？**
    → 加载驱动/取连接/预编译 SQL/设参/执行/遍历/关闭；PreparedStatement 预编译 + `?` 占位 → **防 SQL 注入**，这也是 MyBatis `#{}` 的原理。

18. **为什么 MyBatis 的 `#{}` 能防注入，`${}` 不能？**
    → `#{}` 走 PreparedStatement 的 `?`，SQL 先编译再填值，值不参与语法解析；`${}` 是字符串拼接，输入会变成 SQL 的一部分。`${}` 只能用于表名/列名并做白名单。

19. **连接池为什么必要？核心参数怎么设？**
    → 建连接要 TCP + 认证，几十 ms；池化复用；`maximumPoolSize` 别太大（CPU×2+磁盘），`connectionTimeout` 必设，`validationQuery` 防连接失效。Spring Boot 默认 HikariCP。

20. **前端打包后怎么部署？为什么刷新页面会 404？**
    → `npm run build` 出 dist，Nginx 托管；history 路由刷新时 Nginx 找不到 `/user/1` 这个文件 → 配 `try_files $uri $uri/ /index.html`；`index.html` 不缓存，assets 加 hash 长缓存。

---

## 十二、常见坑表

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| 表单 input 没写 `name` | 后端 `getParameter` 拿到 null | 每个要提交的字段必须有 `name` |
| 文件上传没改 `enctype` | 后端 `MultipartFile` 为 null / 参数全空 | `enctype="multipart/form-data"` |
| `box-sizing` 没设 | 加 padding 布局就撑破 | `* { box-sizing: border-box }` |
| `v-for` 用 index 当 key | 删除中间项后输入框内容错位 | 用业务唯一 id |
| `v-if` 和 `v-for` 写同一元素 | Vue3 里 `v-if` 优先级更高，拿不到 item | 外层套 `<template v-for>` |
| `<script>` 放 head 里操作 DOM | `querySelector` 返回 null | 放 body 末尾或用 `defer` |
| `==` 比较 | `'1' == 1` 为 true，类型混乱 | 一律 `===` |
| `arr.splice` 当 `slice` 用 | 原数组被改 | 不改原数组用 `slice` |
| obj 用 `const` 就以为不能改 | 属性还是能改 | `const` 锁引用不锁内容；要冻结用 `Object.freeze` |
| fetch 不判 `res.ok` | 500 也当成功，`res.json()` 解析报错 | `if (!res.ok) throw` |
| axios 忘记 `params` | GET 参数写进 body，后端收不到 | GET 用 `{ params: {...} }` |
| 跨域配置 `Allow-Origin: *` + 带 Cookie | 浏览器直接拒绝 | 用具体域名，配 `allowCredentials(true)` |
| 只在 Vite proxy 里配代理 | 本地好使，上线全 404 | 生产用 Nginx 反代或后端 CORS |
| `@RequestBody` 接表单 | 400 / 参数全 null | 表单用 POJO 绑定，JSON 才用 `@RequestBody` |
| `@RequestParam` 名字对不上 | 400 required parameter missing | 加 `@RequestParam("前端字段名")` 或 `name` 一致 |
| 拦截器拦了 `/**` | 登录页/静态资源也 401，死循环 | `excludePathPatterns("/login","/static/**","/error")` |
| 静态资源放 `static/` 却写 `/static/a.js` | 404 | Spring Boot 默认无前缀，直接 `/a.js` |
| 上传文件存项目目录 | 重新部署文件丢失 | 独立目录 + Nginx 映射，或 OSS |
| 事务方法内部 `this.xxx()` 调用 | 事务不生效 | 走代理（拆到另一个 Bean）或注入自身代理 |
| 事务方法里 catch 掉异常 | 不回滚 | 抛出去，或 `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()` |
| `@Transactional` 加在 private 方法 | 不生效（CGLIB 拦不到） | 只能 public |
| `#{}` 写成了 `${}` | 有 SQL 注入，且预编译失效 | 参数一律 `#{}`，`${}` 只用于结构部分 |
| 一个请求里 `getReader()` 读两次 | 第二次为空 | body 只能读一次，需包装 `ContentCachingRequestWrapper` |
| `getWriter()` 和 `getOutputStream()` 混用 | `IllegalStateException` | 二选一 |
| 响应 `Content-Type` 没写 charset | 中文乱码 | `application/json;charset=UTF-8` |
| `setContentType` 写在 `getWriter` 之后 | 不生效 | 先设头再写流 |
| 端口 8080 被占 | 启动报 `Port 8080 was already in use` | `netstat -ano \| findstr :8080` 杀掉，或改 `server.port` |
| 前端 `base` 没配子目录 | 部署到 `/admin/` 后白屏，JS 404 | `vite.config.js` 里 `base: '/admin/'` |
| 生产开 sourcemap | 源码泄露 | `build.sourcemap: false` |
| Nginx 反代末尾斜杠写错 | `/api/user` 变成 `/api/user` 传给后端 → 404 | `proxy_pass http://backend/`（带斜杠会去掉 location 前缀） |
| JWT 放 localStorage 且无 XSS 防护 | 被 XSS 偷 token | 关键操作配 `HttpOnly` Cookie 或加 CSP |
| Session 存大对象 | 内存暴涨 / Redis 慢 | 只存 id，用时再查 |

---

## 十三、速查表

### 13.1 前端速查

```html
<!-- 常用骨架 -->
<div class="box"><span>文本</span><a href="/x" target="_blank" rel="noopener">链接</a></div>
<img src="a.png" alt="描述">
<ul><li>项</li></ul>
<form action="/api/login" method="post" enctype="multipart/form-data">
    <input type="text" name="username" required>
    <button type="submit">提交</button>
</form>
```

```css
/* 万能开头 */
* { margin: 0; padding: 0; box-sizing: border-box; }
.box { display: flex; justify-content: space-between; align-items: center; gap: 12px; }
.center { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); }
.hide { display: none; }
```

```javascript
// 数组四件套
list.map(x => x.id);  list.filter(x => x.on);  list.reduce((s,x)=>s+x.n,0);  list.find(x=>x.id===id);
// 去重 / 拷贝
[...new Set(arr)];  JSON.parse(JSON.stringify(obj));  const c = { ...obj };
// 请求
const r = await fetch(url, { headers:{'Content-Type':'application/json'}, body: JSON.stringify(d) });
const d = await axios.get(url, { params: { page: 1 } }).then(r => r.data);
```

```html
<!-- Vue 指令速记 -->
{{ msg }}              v-text / v-html
v-if / v-else-if / v-else    v-show
v-for="(item,i) in list" :key="item.id"
:src="url"  :class="{active:on}"  :style="{color:c}"
@click="fn($event)"  @submit.prevent
v-model / .lazy / .number / .trim
```

```javascript
// Vue3 setup 常用
import { ref, reactive, computed, watch, onMounted, onBeforeUnmount } from 'vue';
const list = ref([]);            // list.value 改
const form = reactive({ a: 1 }); // form.a 直接改
const total = computed(() => list.value.length);
watch(() => form.a, (n, o) => console.log(n, o));
onMounted(() => load());
```

### 13.2 后端速查

```java
// 启动类
@SpringBootApplication
public class App { public static void main(String[] a){ SpringApplication.run(App.class,a);} }

// 控制器
@RestController @RequestMapping("/users")
public class UserController {
    @GetMapping                 Result<?> page(@RequestParam(defaultValue="1") int page) {}
    @GetMapping("/{id}")        Result<?> get(@PathVariable Long id) {}
    @PostMapping                Result<?> add(@RequestBody @Valid UserDTO d) {}
    @PutMapping("/{id}")        Result<?> upd(@PathVariable Long id, @RequestBody UserDTO d) {}
    @DeleteMapping("/{id}")     Result<?> del(@PathVariable Long id) {}
    @PostMapping("/upload")     Result<?> up(@RequestParam MultipartFile file) {}
}

// 全局异常 + 统一响应 + 拦截器 + CORS：见 5.4.4
```

```java
// Servlet 三件套
@WebServlet("/hello") class X extends HttpServlet { protected void doGet(...){} }
@WebFilter("/*")      class F implements Filter { public void doFilter(req,resp,chain){ chain.doFilter(req,resp);} }
@WebListener          class L implements ServletContextListener { public void contextInitialized(e){} }
```

```yaml
# application.yml 常用
server:
  port: 8080
  servlet: { context-path: /app, session: { timeout: 30m } }
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/demo?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    username: root
    password: 123456
  servlet: { multipart: { max-file-size: 10MB, max-request-size: 20MB } }
mybatis-plus:
  configuration: { map-underscore-to-camel-case: true }
```

```bash
# Maven
mvn clean package -DskipTests      # 打包
mvn install                        # 装本地仓库
mvn dependency:tree                # 看依赖树
mvn -pl demo-web -am clean package # 只构建某模块及其依赖

# 排错
netstat -ano | findstr :8080                  # Windows 查端口
curl -i -X POST http://localhost:8080/app/x -H "Content-Type: application/json" -d '{}'
tail -f logs/catalina.out                     # 跟日志
```

### 13.3 对照速记（一张表背完面试题）

| 对比 | 关键差异一句话 |
| --- | --- |
| HTTP / HTTPS | 加 TLS，端口 443，证书防中间人 |
| GET / POST | 查 vs 改，URL vs body，幂等 vs 不幂等 |
| 401 / 403 | 没认证 vs 没权限 |
| 301 / 302 | 永久（会缓存）vs 临时（每次问） |
| forward / redirect | 1 次请求地址不变 vs 2 次请求地址变 |
| Cookie / Session | 客户端存文本 vs 服务端存对象 |
| Session / Token | 有状态要共享 vs 无状态难撤销 |
| Filter / Interceptor | Servlet 规范拦全部 vs SpringMVC 拦 Controller |
| MVC / 三层 | 表现层模式 vs 应用纵向分层 |
| `#{}` / `${}` | PreparedStatement 占位 vs 字符串拼接 |
| Statement / PreparedStatement | 拼接易注入 vs 预编译防注入 |
| compile / provided / runtime | 全程 vs 容器提供 vs 只在运行期 |
| package / install | 只到 target vs 装进本地仓库 |
| Hikari / Druid | 默认且最快 vs 自带监控面板 |
| v-if / v-show | 增删 DOM vs 改 display |
| npm / pnpm | 各自 node_modules vs 硬链接全局复用 |
| dev / build | 按需编译毫秒启动 vs Rollup 打包压缩加 hash |

---

> **一句话总结**
> 前端管"看得见"，后端管"算得对"，中间那条 HTTP 链路是两边都要懂的地方。
> 面试真正考的不是背概念，而是：**你能不能把一次请求从地址栏讲到 SQL，再讲回来。**


