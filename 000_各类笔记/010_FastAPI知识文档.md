---
title: FastAPI 知识文档
tags: [FastAPI, Python, Web框架, 异步, Pydantic, 面试]
created: 2026-12-28
---

# FastAPI 知识文档

> 版本基准：**FastAPI 0.11x**（0.115 系列）+ **Pydantic v2**（2.9+）+ Python 3.10+。
> 学习目标：能说清 FastAPI 为什么快、能写对 Pydantic 模型与 Depends、能答对异步与依赖注入的面试题、能独立上线一个带鉴权和流式输出的 AI 接口。

---

## 一、FastAPI 是什么

FastAPI 是**基于 Starlette（ASGI 框架）+ Pydantic（数据校验）**的 Python Web 框架，**天生异步**，并且**从类型注解自动生成 OpenAPI 文档**。

**它只是把两个轮子拼起来**

| 组成 | 负责什么 | 类比 |
| --- | --- | --- |
| **Starlette** | ASGI 应用、路由、中间件、请求/响应对象、WebSocket | 骨架（Flask 的位置） |
| **Pydantic** | 请求体/响应体的解析与校验、类型转换、序列化 | 数据关卡（WTForms + Marshmallow 的位置） |
| **FastAPI 自己** | 依赖注入、参数来源识别、自动文档、异常处理整合 | 胶水 + 开发体验 |

所以 FastAPI **不是**又一个从零造的框架，它是"Starlette 的路由能力 + Pydantic 的校验能力 + 依赖注入"的整合层。理解这一点，很多行为（比如 Request 对象是 Starlette 的、ValidationError 是 Pydantic 的）就顺了。

### 1.1 为什么快

关键不在 Python 代码写得多聪明，而在**并发模型**。

| | WSGI（Flask/Django 传统模式） | ASGI（FastAPI/Starlette） |
| --- | --- | --- |
| 接口形态 | 同步函数 `response = app(environ, start_response)` | 异步 `await app(scope, receive, send)` |
| 并发单位 | **进程/线程**，一个请求占一个线程直到返回 | **协程**，一个线程可以同时挂起上千个请求 |
| 等 IO 时 | 线程阻塞，只能靠加线程/加进程硬扛 | 事件循环切去处理别的请求，IO 回来再继续 |
| 长连接/WebSocket | 不支持（需额外方案） | 原生支持 |
| 内存开销 | 每线程约 MB 级栈 | 每协程 KB 级 |

一句话：**WSGI 靠"多开人"，ASGI 靠"一个人同时干很多件事"**。IO 密集场景（调数据库、调大模型 API）差距是数量级的。

FastAPI 文档里"性能媲美 NodeJS/Go"的说法，指的是**框架本身开销小**（Pydantic v2 用 Rust 写的 core 做校验，比 v1 快 5~50 倍），**不是**说你写了 `async def` 就一定快——里面塞个 `time.sleep(3)` 照样卡死全站（见第十五节）。

### 1.2 与 Flask / Django 对比

| 对比项 | FastAPI | Flask | Django |
| --- | --- | --- | --- |
| 类型 | 微框架（路由 + DI + 校验） | 微框架（几乎只有路由） | 全家桶（ORM/Admin/Auth/模板） |
| 异步 | **原生 async** | 2.x 起支持，但生态多为同步 | 3.1+ 支持 async 视图，ORM 仍以同步为主 |
| 数据校验 | **Pydantic，内建** | 无，自己写或装 Marshmallow | Form/DRF Serializer |
| 自动文档 | **内建 /docs、/redoc** | 需 flasgger 等插件 | DRF 需 drf-spectacular |
| 依赖注入 | **内建 Depends** | 无 | 无（靠 middleware/装饰器） |
| ORM | 不自带，常配 SQLAlchemy | 不自带 | **自带 ORM + 迁移** |
| 后台管理 | 无 | 无 | **自带 Admin** |
| 学习曲线 | 中（要懂类型注解 + async） | 低 | 高（东西多） |
| 适合场景 | API 服务、AI 服务后端、微服务 | 小工具、原型 | 内容站、后台系统、需要 Admin 的业务系统 |

**选型口径**：纯 API / 要接大模型 / 要高并发 → FastAPI；要开箱即用的后台管理 → Django；几十行的内部小工具 → Flask。

---

## 二、环境搭建

### 2.1 虚拟环境（必做）

```bash
python -m venv .venv                 # 创建虚拟环境
source .venv/Scripts/activate        # Windows(git-bash) 激活
# source .venv/bin/activate          # macOS / Linux
deactivate                           # 退出
```

虚拟环境的作用：把项目依赖和系统 Python 隔离，避免 A 项目要 pydantic 1.x、B 项目要 2.x 互相打架。

### 2.2 安装

```bash
# 传统方式
pip install "fastapi[standard]"      # 含 uvicorn、httpx、jinja2 等常用件
pip install fastapi uvicorn          # 最小安装（uvicorn 是纯 Python 版）

# uv（快 10~100 倍，现在更推荐）
uv venv
uv pip install "fastapi[standard]"
uv add fastapi uvicorn               # 在已有 pyproject 项目里
```

**按需追加的依赖**（用到才装，别一股脑全装）

| 功能 | 包 |
| --- | --- |
| Form / File 上传 | `python-multipart` |
| `EmailStr` 校验 | `email-validator` |
| 数据库 | `sqlalchemy`、`asyncpg`（PG）或 `aiosqlite` |
| 迁移 | `alembic` |
| 配置 | `pydantic-settings` |
| JWT | `pyjwt` |
| 密码哈希 | `bcrypt`（或 `pwdlib[bcrypt]`） |
| 异步 HTTP | `httpx` |
| 测试 | `pytest`、`pytest-asyncio`（或 `anyio`） |

### 2.3 启动

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

| 参数 | 含义 |
| --- | --- |
| `main:app` | `main.py` 文件里的 `app` 变量（**必须是导入字符串**，不能传对象） |
| `--reload` | 改代码自动重启，**仅开发用** |
| `--host 0.0.0.0` | 允许外部访问（默认 127.0.0.1 只本机） |
| `--port 8000` | 端口 |
| `--workers 4` | 多进程（与 `--reload` 互斥） |
| `--log-level info` | 日志级别 |

最小应用（`main.py`）：

```python
from fastapi import FastAPI

app = FastAPI(title="Demo", version="1.0.0")

@app.get("/")
async def root():
    return {"msg": "hello"}
```

跑起来后访问 `http://127.0.0.1:8000/docs` 就有交互式文档了。

### 2.4 目录结构建议

小项目单文件就行，**别为了分层而分层**。上规模后按下面分：

```
app/
├── main.py              # 创建 app、注册中间件/路由/异常，不放业务
├── core/
│   ├── config.py        # Settings（pydantic-settings）
│   ├── security.py      # JWT、密码哈希、get_current_user
│   └── logging.py
├── api/
│   ├── deps.py          # 公共依赖（get_db、分页、鉴权）
│   └── v1/
│       ├── router.py    # 汇总本版本所有子路由
│       ├── users.py
│       └── chat.py
├── models/              # SQLAlchemy ORM 模型
├── schemas/             # Pydantic 模型（请求/响应）
├── services/            # 业务逻辑（不碰 HTTP，不碰 SQL 细节）
├── repositories/        # 数据访问（只写 SQL/ORM）
└── tests/
```

分层原则：**router 只管参数与响应，service 管业务，repository 管 SQL**。三者单向依赖，不许反向。

---

## 三、路由

### 3.1 路径操作装饰器

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/items")          # 查询
@app.post("/items")         # 新建
@app.put("/items/{id}")     # 全量更新
@app.patch("/items/{id}")   # 局部更新
@app.delete("/items/{id}")  # 删除
@app.head("/items")         # 只取响应头
@app.options("/items")      # CORS 预检
async def handler(): ...
```

用 `APIRouter` 拆文件（工程化必用）：

```python
# app/api/v1/users.py
from fastapi import APIRouter
router = APIRouter(prefix="/users", tags=["users"])

@router.get("")            # 实际路径 /users
async def list_users(): ...

@router.get("/{user_id}")  # 实际路径 /users/{user_id}
async def get_user(user_id: int): ...
```

```python
# app/main.py
from app.api.v1 import users
app.include_router(users.router, prefix="/api/v1")
```

**注意 `@router.get("")` 与 `@router.get("/")` 的区别**：前者是 `/users`，后者是 `/users/`，浏览器访问另一个会 307 重定向。

### 3.2 路径参数 + 类型注解自动转换

```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id, "type": type(item_id).__name__}
```

- 路径里 `{item_id}` 与函数参数**同名**即自动绑定。
- 声明成 `int`，FastAPI 会把 `"42"` 转成 `42`；传 `"abc"` 直接返回 **422**，**函数体根本不会执行**。
- 这就是"用类型注解当校验规则"，不用手写 `try: int(...)`。

带约束（推荐 `Annotated` 写法，0.95+ 官方推荐）：

```python
from typing import Annotated
from fastapi import Path

@app.get("/items/{item_id}")
async def read_item(item_id: Annotated[int, Path(ge=1, le=1000, description="商品ID")]):
    return {"item_id": item_id}
```

枚举限定取值：

```python
from enum import Enum

class ModelName(str, Enum):
    a = "a"
    b = "b"

@app.get("/models/{name}")
async def get_model(name: ModelName):   # 非 a/b 直接 422
    return {"name": name}
```

### 3.3 查询参数

**函数里所有"不是路径参数"的简单类型参数，自动变成查询参数**（`?key=value`）。

```python
@app.get("/items")
async def list_items(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}
# GET /items?skip=20&limit=5
```

### 3.4 可选参数与默认值

```python
from typing import Optional
from typing import Annotated
from fastapi import Query

@app.get("/search")
async def search(
    q: Optional[str] = None,                                  # 可选，默认 None
    tag: Annotated[list[str] | None, Query()] = None,         # ?tag=a&tag=b 多值
    size: Annotated[int, Query(ge=1, le=100)] = 20,           # 带约束
    order: Annotated[str, Query(pattern="^(asc|desc)$")] = "asc",
):
    return {"q": q, "tag": tag, "size": size, "order": order}
```

| 写法 | 是否必填 |
| --- | --- |
| `q: str` | **必填**（不传 422） |
| `q: str = "x"` | 可选，默认 `"x"` |
| `q: Optional[str] = None` | 可选，默认 `None` |
| `q: str \| None = None` | 同上（3.10+ 语法） |

### 3.5 路径操作装饰器常用参数

```python
from fastapi import status

@app.post(
    "/users",
    tags=["users"],                                  # 文档分组
    summary="创建用户",                                # 文档标题
    description="详细说明，支持 Markdown",
    response_model=UserOut,                          # 响应模型（过滤+文档）
    status_code=status.HTTP_201_CREATED,             # 默认 200
    responses={409: {"description": "用户名已存在"}},   # 额外文档化错误
    deprecated=False,                                # 标记废弃
    operation_id="create_user",                      # 自定义 OpenAPI operationId
)
async def create_user(user: UserIn): ...
```

---

## 四、【重点】Pydantic 模型

### 4.1 BaseModel 定义请求体

**当一个参数的类型是 Pydantic 模型时，FastAPI 认为它来自请求体（JSON Body）。**

```python
from pydantic import BaseModel, Field

class ItemIn(BaseModel):
    name: str = Field(min_length=1, max_length=50, description="商品名")
    price: float = Field(gt=0, le=1_000_000, description="单价，必须>0")
    stock: int = Field(default=0, ge=0)
    tags: list[str] = Field(default_factory=list)

@app.post("/items")
async def create_item(item: ItemIn):
    # 走到这里 item 一定是合法的，字段可直接属性访问
    return {"name": item.name, "price": item.price}
```

**核心价值**：校验失败自动 422 + 详细错误定位，函数体里不用写一行 `if not ...`。

### 4.2 字段校验 Field

| 参数 | 适用类型 | 说明 |
| --- | --- | --- |
| `gt` / `ge` | 数值 | 大于 / 大于等于 |
| `lt` / `le` | 数值 | 小于 / 小于等于 |
| `min_length` / `max_length` | str、list | 长度（v2 用这个，**v1 是 min_items/max_items**） |
| `pattern` | str | 正则（**v1 叫 regex**） |
| `multiple_of` | 数值 | 倍数校验 |
| `default` / `default_factory` | 任意 | 默认值 / 可变默认值工厂 |
| `description` / `title` / `examples` | 任意 | 只影响文档 |
| `strict=True` | 任意 | 禁止类型强转 |

自定义校验器（v2 语法）：

```python
from pydantic import BaseModel, Field, field_validator, model_validator

class UserIn(BaseModel):
    name: str = Field(min_length=2, max_length=20)
    phone: str = Field(pattern=r"^1\d{10}$")
    password: str = Field(min_length=8)
    password2: str

    @field_validator("name")                 # 单字段（v1 是 @validator）
    @classmethod
    def no_space(cls, v: str) -> str:
        if " " in v:
            raise ValueError("名字不能含空格")
        return v

    @model_validator(mode="after")           # 跨字段（v1 是 @root_validator）
    def pwd_match(self):
        if self.password != self.password2:
            raise ValueError("两次密码不一致")
        return self
```

### 4.3 模型嵌套

```python
class Address(BaseModel):
    city: str = Field(min_length=1, max_length=32)
    street: str
    zipcode: str = Field(pattern=r"^\d{6}$")

class OrderIn(BaseModel):
    user_name: str
    address: Address                  # 嵌套模型
    items: list[ItemIn] = Field(min_length=1)   # 模型列表
    remark: str | None = None
```

对应请求体：

```json
{
  "user_name": "东哥",
  "address": {"city": "杭州", "street": "文一西路", "zipcode": "310000"},
  "items": [{"name": "A", "price": 9.9}],
  "remark": null
}
```

校验错误会精确到路径，例如 `body -> address -> zipcode`，前端能直接定位到哪个输入框。

### 4.4 response_model 过滤输出字段

**输入模型和输出模型必须分开**——这是安全底线。

```python
class UserIn(BaseModel):
    name: str
    password: str
    is_admin: bool = False

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)   # 允许从 ORM 对象读取
    id: int
    name: str
    # 没有 password，没有 is_admin

@app.post("/users", response_model=UserOut, status_code=201)
async def create_user(u: UserIn):
    return UserOut(id=1, name=u.name)      # 即使返回了多余字段也会被裁掉
```

关键点：
- `response_model` 会对返回值**再做一次校验和裁剪**，模型里没声明的字段一律不输出（防密码泄漏）。
- 返回 ORM 对象（SQLAlchemy 实例）时，模型必须配 `from_attributes=True`，否则报校验错误。
- `response_model_exclude_unset=True`：只输出客户端显式设置过的字段；`response_model_exclude_none=True`：去掉 null 字段。

### 4.5 model_config（v2 写法）

```python
from pydantic import BaseModel, ConfigDict

class User(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,   # 自动去首尾空格
        extra="forbid",              # 多传字段直接报错（默认 ignore 静默丢弃）
        from_attributes=True,        # 允许从对象属性读取（ORM 用）
        populate_by_name=True,       # 允许用字段名填充（配合 alias）
        frozen=False,                # True 则不可变
        validate_default=True,       # 默认值也走校验
    )
    name: str
```

`extra` 三档：`ignore`（默认，静默丢）、`forbid`（报错，**对外 API 推荐**）、`allow`（保留）。

### 4.6 Pydantic v1 vs v2 差异（旧教程代码会直接报错）

| 用途 | v1 写法 | **v2 写法** |
| --- | --- | --- |
| 模型配置 | `class Config: orm_mode = True` | `model_config = ConfigDict(from_attributes=True)` |
| 转字典 | `.dict()` | `.model_dump()` |
| 从字典建 | `.parse_obj(d)` | `.model_validate(d)` |
| 转 JSON | `.json()` | `.model_dump_json()` |
| 字段校验器 | `@validator("x")` | `@field_validator("x")` |
| 跨字段校验 | `@root_validator` | `@model_validator(mode="after")` |
| 正则 | `Field(regex=...)` | `Field(pattern=...)` |
| 长度 | `min_items` / `max_items` | `min_length` / `max_length` |
| 常量 | `Field(const=1)` | `Field(1)` 或 `Literal[1]` |
| 配置基类 | `pydantic.BaseSettings` | `pydantic_settings.BaseSettings`（拆包了） |
| 校验失败异常 | `ValidationError` 结构不同 | `exc.errors()` 里多了 `type`/`url`，`loc` 语义更严 |

**判断口诀**：看到 `class Config`、`.dict()`、`@validator`、`regex=` → 这是 v1 的旧代码，在 v2 环境要改。

---

## 五、参数来源分类表（背下来）

| 来源 | 声明方式 | 示例 | 备注 |
| --- | --- | --- | --- |
| **路径参数** | 参数名 == 路径模板里的名字 | `async def f(item_id: int)` | 必填，无默认值 |
| **查询参数** | 非路径的简单类型参数 | `async def f(q: str = "")` | `?q=x`，可加 `Query()` |
| **请求体 Body** | 参数类型是 Pydantic 模型 / `dict` / `Body()` | `async def f(item: ItemIn)` | JSON |
| **Header** | `Annotated[str, Header()]` | `x_token: Annotated[str, Header()]` | 下划线自动转连字符 |
| **Cookie** | `Annotated[str, Cookie()]` | `session: Annotated[str, Cookie()]` | |
| **Form** | `Annotated[str, Form()]` | 需装 `python-multipart` | `application/x-www-form-urlencoded` |
| **File** | `File()` / `UploadFile` | 需装 `python-multipart` | `multipart/form-data` |
| **Request/Response** | 直接声明类型 | `async def f(request: Request)` | 要自己读原始数据时用 |

```python
from typing import Annotated
from fastapi import Header, Cookie, Form, File, UploadFile, Request

@app.post("/upload")
async def upload(
    request: Request,
    x_token: Annotated[str | None, Header()] = None,      # 请求头 X-Token
    session_id: Annotated[str | None, Cookie()] = None,   # Cookie session_id
    username: Annotated[str, Form()] = ...,               # 表单字段
    file: UploadFile = File(...),                         # 文件
):
    head = await file.read(1024)                          # 只读前 1KB
    return {"name": file.filename, "size": len(head), "token": x_token}
```

`UploadFile` 的优点：底层用 `SpooledTemporaryFile`，小文件在内存、大文件自动落盘，**不会把整个文件读进内存**；`file.size` 可拿到大小（新版 Starlette 提供）。

### 5.1 多个 Body 参数为什么需要 embed

规则：
- **只有一个** Pydantic 模型参数 → 整个 JSON 就是它。
- **多个**模型/dict 参数 → FastAPI 自动按参数名包装成对象。

```python
@app.put("/items/{item_id}")
async def update(item_id: int, item: ItemIn, q: str | None = None):
    ...
# 期望的 body：{"item": {...}, "q": "x"}      ← 注意多了 item 这层
```

**只有一个模型但你想要那层包装**，就显式声明：

```python
from fastapi import Body

@app.put("/items/{item_id}")
async def update(item_id: int, item: Annotated[ItemIn, Body(embed=True)]):
    ...
# body：{"item": {...}}
```

好处是**能给 body 加语义化的键名**，前端调用更清晰，也方便以后加同级的其他 body 参数。混用 `Body()` 声明单值（`importance: Annotated[int, Body()]`）时也会自动变成多 body 模式。

---

## 六、【重点】依赖注入 Depends

`Depends` 是 FastAPI 最有价值的设计：**把"每个接口都要做的事"抽成一个可复用、可测试、可替换的函数**。

### 6.1 函数依赖

```python
from fastapi import Depends, Header, HTTPException

async def verify_token(x_token: str = Header(...)):
    if x_token != "secret":
        raise HTTPException(status_code=400, detail="X-Token 错误")
    return x_token

@app.get("/items", dependencies=[Depends(verify_token)])   # 只要校验，不要返回值
async def list_items(): ...

@app.get("/users")
async def list_users(token: str = Depends(verify_token)):  # 需要返回值
    return {"token": token}
```

依赖函数里的参数**同样走完整解析流程**（可以是查询参数、Header、Body、甚至另一个依赖），所以依赖能拿到任何请求上下文。

### 6.2 类依赖

适合"一组相关参数"打包：

```python
class Pagination:
    def __init__(self, offset: int = 0, limit: int = 20):
        self.offset = offset
        self.limit = limit

@app.get("/items")
async def list_items(p: Pagination = Depends()):
    return {"offset": p.offset, "limit": p.limit}

@app.get("/users")
async def list_users(p: Pagination = Depends()):
    return {"offset": p.offset, "limit": p.limit}
```

`Depends()` 不传参 + 有类型注解（0.95+）会自动用该类构造，等价于 `Depends(Pagination)`。

### 6.3 子依赖（依赖的依赖）

```python
async def get_db() -> AsyncSession: ...

async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),        # 依赖里再依赖
) -> User: ...

@app.get("/me")
async def me(user: User = Depends(get_current_user)):
    return user
```

形成一棵依赖树，FastAPI 会**按需深度优先解析**。

### 6.4 依赖缓存（重要）

**同一个请求内，同一个依赖（函数 + 参数完全相同）只会执行一次**，结果缓存复用。

```python
async def get_db():            # 一次请求里被 3 个依赖用到
    print("open db")
    ...

@app.get("/x")
async def x(a=Depends(get_db), b=Depends(get_db), c=Depends(get_db)):
    ...
# 输出只有一次 "open db"
```

关掉缓存：`Depends(get_db, use_cache=False)`。
**这个默认缓存是性能优化，也是坑的来源**（见 15.2）。

### 6.5 yield 依赖做资源管理（数据库会话的标准写法）

```python
from typing import AsyncGenerator

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with SessionLocal() as session:
        try:
            yield session                  # 请求处理期间用这个 session
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()          # 无论成功失败都释放
```

执行时序：

```
请求进入 → 依赖代码跑到 yield → 交给 endpoint → 响应生成 → 回到 yield 之后继续执行 → 释放资源
```

**0.106+ 的重要变化**：`yield` 之后的退出代码在**响应已经发送之后**执行，所以：
- ✅ 适合：关闭连接、释放锁、清理临时文件。
- ❌ 不适合：在退出代码里 `raise HTTPException`（响应已发出，改不了了），需要中止就在 `yield` 之前判断。

### 6.6 全局依赖

```python
# 整个应用都要鉴权
app = FastAPI(dependencies=[Depends(verify_api_key)])

# 某个路由组都要鉴权
router = APIRouter(prefix="/admin", dependencies=[Depends(require_admin)])
app.include_router(router)
```

常用于：API Key 校验、租户隔离、请求 ID 注入。

### 6.7 依赖注入为什么值得用

| 好处 | 说明 |
| --- | --- |
| 复用 | 鉴权、分页、DB 会话写一次处处用 |
| 可测 | 测试时 `dependency_overrides` 一行替换掉真实依赖 |
| 解耦 | endpoint 不关心"用户怎么来的"，只要拿到 User |
| 自动文档 | 依赖里的 Header/Query 参数会出现在 Swagger 上 |

---

## 七、异步

### 7.1 async def vs def

| 写法 | FastAPI 怎么执行 | 适用 |
| --- | --- | --- |
| `async def` | **直接在事件循环里跑** | 内部全是 `await` 的异步库（httpx、asyncpg、redis.asyncio） |
| `def`（普通函数） | **丢到线程池执行**（anyio，默认上限约 40 线程） | 必须是同步库（requests、psycopg2、pandas、CPU 计算） |

**这是 FastAPI 最贴心的设计**：写成 `def` 也不会阻塞事件循环，因为它在别的线程里跑。所以"我的库是同步的怎么办"的答案就是——**用 `def`，别用 `async def` 包同步代码**。

### 7.2 什么会阻塞事件循环

事件循环是**单线程**的。在 `async def` 里做同步阻塞操作 = 整个服务卡住（不是卡一个请求，是卡所有请求）。

```python
# ❌ 灾难：一行 time.sleep 让整个服务停 3 秒
@app.get("/bad")
async def bad():
    time.sleep(3)
    return {"ok": True}

# ❌ 灾难：requests 是同步库
@app.get("/bad2")
async def bad2():
    r = requests.get("https://api.example.com")   # 阻塞事件循环
    return r.json()

# ❌ 灾难：同步 DB 驱动
@app.get("/bad3")
async def bad3():
    return db.query(User).all()                  # 同步 SQLAlchemy 阻塞
```

**自检清单**（写在 `async def` 里就是错的）：`time.sleep`、`requests.*`、`open()` 大文件、同步 DB 驱动、`pandas` 大计算、同步 Redis 客户端、`subprocess.run`。

修法三选一：
1. 换异步库（httpx / asyncpg / redis.asyncio）。
2. 用 `def` 让 FastAPI 丢线程池。
3. 必须留在协程里就 `await asyncio.to_thread(fn, ...)` 或 `run_in_executor`。

### 7.3 正确调用外部 HTTP

```python
import httpx

# 单次请求
async def call_once():
    async with httpx.AsyncClient(timeout=10.0) as client:
        r = await client.get("https://api.example.com/data")
        r.raise_for_status()
        return r.json()
```

**生产做法：全局复用一个 AsyncClient**（连接池复用，省 TLS 握手），用 lifespan 管生命周期：

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(10.0, connect=3.0), limits=httpx.Limits(max_connections=100))
    yield
    await app.state.http.aclose()

app = FastAPI(lifespan=lifespan)

@app.get("/proxy")
async def proxy(request: Request):
    r = await request.app.state.http.get("https://api.example.com/x")
    return r.json()
```

`on_event("startup")` 已废弃，统一用 `lifespan`。

### 7.4 并发：asyncio.gather

逐个 await 是串行，`gather` 才是并发：

```python
import asyncio

async def fetch(u: str): ...

# ❌ 串行：总耗时 = 3 个之和
a = await fetch("u1")
b = await fetch("u2")
c = await fetch("u3")

# ✅ 并发：总耗时 ≈ 最慢的那个
a, b, c = await asyncio.gather(fetch("u1"), fetch("u2"), fetch("u3"))
```

需要"部分失败不影响整体"：

```python
results = await asyncio.gather(*tasks, return_exceptions=True)
ok = [r for r in results if not isinstance(r, Exception)]
```

**并发控制**（防止一次打 1000 个请求把上游打挂）：

```python
sem = asyncio.Semaphore(10)

async def fetch_limited(u: str):
    async with sem:
        return await fetch(u)

await asyncio.gather(*[fetch_limited(u) for u in urls])
```

---

## 八、数据库

### 8.1 SQLAlchemy 2.0 异步集成

```python
# app/db.py
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

engine = create_async_engine(
    "postgresql+asyncpg://user:pwd@localhost:5432/app",   # 驱动必须带 +asyncpg
    pool_size=10,           # 常驻连接数
    max_overflow=20,        # 峰值可额外开的连接
    pool_pre_ping=True,     # 取连接前 ping，防"连接已被服务器断开"
    pool_recycle=1800,      # 30 分钟回收，绕过 MySQL 8h 超时
    echo=False,
)

SessionLocal = async_sessionmaker(engine, expire_on_commit=False, autoflush=False)
```

| 数据库 | 异步驱动 URL |
| --- | --- |
| PostgreSQL | `postgresql+asyncpg://` |
| MySQL | `mysql+aiomysql://` |
| SQLite | `sqlite+aiosqlite:///./app.db` |

### 8.2 Session 生命周期（yield 依赖）

```python
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with SessionLocal() as session:      # 自动 close
        try:
            yield session
            await session.commit()             # 统一在此提交
        except Exception:
            await session.rollback()
            raise
```

两种口径都行，团队内统一即可：
- **依赖里 commit**（上面这种）：router 里只管 `db.add()`，简单。
- **service 里 commit**：业务能精确控制事务边界，适合复杂场景。

`expire_on_commit=False` 很重要：否则 commit 后访问对象属性会触发隐式 IO，在异步下直接报 `MissingGreenlet`。

### 8.3 模型与 CRUD 分层

```python
# models/user.py
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase): ...

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(index=True)
    email: Mapped[str] = mapped_column(unique=True)
```

```python
# repositories/user_repo.py —— 只碰 SQL
from sqlalchemy import select

class UserRepo:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get(self, uid: int) -> User | None:
        return await self.db.get(User, uid)

    async def by_email(self, email: str) -> User | None:
        return await self.db.scalar(select(User).where(User.email == email))

    async def list(self, offset: int, limit: int) -> list[User]:
        rows = await self.db.execute(select(User).order_by(User.id).offset(offset).limit(limit))
        return list(rows.scalars())

    async def add(self, user: User) -> User:
        self.db.add(user)
        await self.db.flush()          # 拿到自增 id，但不提交
        return user
```

```python
# services/user_service.py —— 只碰业务
class UserService:
    def __init__(self, repo: UserRepo):
        self.repo = repo

    async def register(self, data: UserIn) -> User:
        if await self.repo.by_email(data.email):
            raise HTTPException(409, "邮箱已注册")
        return await self.repo.add(User(**data.model_dump()))
```

```python
# api/v1/users.py —— 只碰 HTTP
@router.post("", response_model=UserOut, status_code=201)
async def create_user(data: UserIn, db: AsyncSession = Depends(get_db)):
    return await UserService(UserRepo(db)).register(data)
```

### 8.4 Alembic 迁移

```bash
pip install alembic
alembic init migrations                  # 生成 migrations/ 目录
```

改 `migrations/env.py` 两处：把 `target_metadata` 指向你的 `Base.metadata`，把 URL 从 settings 读（别写死）。

```bash
alembic revision --autogenerate -m "add users table"   # 对比模型生成迁移脚本（务必人工检查）
alembic upgrade head                                    # 应用
alembic downgrade -1                                    # 回退一步
alembic history                                          # 查看历史
```

**铁律**：`--autogenerate` 只做 diff，不保证对（重命名会变成 drop+add，会丢数据），上线前必须读一遍生成的脚本。

---

## 九、中间件与异常

### 9.1 @app.middleware("http")

```python
import time, uuid
from fastapi import Request

@app.middleware("http")
async def add_trace(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID") or uuid.uuid4().hex
    start = time.perf_counter()
    response = await call_next(request)          # 交给后面的链路
    response.headers["X-Request-ID"] = request_id
    response.headers["X-Process-Time"] = f"{(time.perf_counter() - start) * 1000:.1f}ms"
    return response
```

**注意**：在中间件里 `await request.body()` 会把请求流消费掉，下游 endpoint 就读不到了（需重建 `receive`）。所以中间件尽量只看 headers/path。

中间件执行顺序：**后加的先执行**（add_middleware 是往栈顶压），最外层最先收到请求、最后返回响应。

### 9.2 CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],   # 生产写具体域名
    allow_credentials=True,                      # 允许带 Cookie
    allow_methods=["*"],
    allow_headers=["*"],
    max_age=600,
)
```

### 9.3 HTTPException

```python
from fastapi import HTTPException, status

raise HTTPException(
    status_code=status.HTTP_404_NOT_FOUND,
    detail="用户不存在",
    headers={"WWW-Authenticate": "Bearer"},       # 401 时通常要带
)
```

`detail` 可以是 str，也可以是 dict/list（会原样进 `{"detail": ...}`）。

### 9.4 自定义异常处理器

```python
from fastapi.responses import JSONResponse
from fastapi import Request

class BizError(Exception):
    def __init__(self, code: int, msg: str, http_status: int = 400):
        self.code, self.msg, self.http_status = code, msg, http_status

@app.exception_handler(BizError)
async def biz_handler(request: Request, exc: BizError):
    return JSONResponse(
        status_code=exc.http_status,
        content={"code": exc.code, "msg": exc.msg, "data": None},
    )
```

捕获校验错误（统一 422 的返回格式）：

```python
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    first = exc.errors()[0]
    return JSONResponse(status_code=422, content={
        "code": 422,
        "msg": f"参数错误：{'.'.join(map(str, first['loc']))} {first['msg']}",
        "data": None,
    })
```

### 9.5 统一响应结构

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")

class Resp(BaseModel, Generic[T]):
    code: int = 0
    msg: str = "ok"
    data: T | None = None

@router.get("/users/{uid}", response_model=Resp[UserOut])
async def get_user(uid: int, db: AsyncSession = Depends(get_db)):
    user = await UserRepo(db).get(uid)
    if not user:
        raise HTTPException(404, "用户不存在")
    return Resp(data=UserOut.model_validate(user))
```

泛型 + `response_model=Resp[UserOut]` 能让 Swagger 展示真实的嵌套结构。

---

## 十、安全与鉴权

### 10.1 密码哈希

```python
import bcrypt

def hash_password(pwd: str) -> str:
    return bcrypt.hashpw(pwd.encode(), bcrypt.gensalt()).decode()

def verify_password(pwd: str, hashed: str) -> bool:
    return bcrypt.checkpw(pwd.encode(), hashed.encode())
```

| 方案 | 说明 |
| --- | --- |
| `bcrypt` 直接用 | 推荐，最简单可靠 |
| `pwdlib[bcrypt]` | 现代替代品，FastAPI 官方文档新版用它 |
| `passlib` | 老教程常用，但 **passlib 1.7.4 与 bcrypt>=4.1 不兼容**，会报 `AttributeError: module 'bcrypt' has no attribute '__about__'`，新项目别用 |

绝不能用 md5/sha1 存密码——没有加盐和慢哈希，彩虹表一撞就出。

### 10.2 OAuth2PasswordBearer + JWT 完整流程

```
① POST /auth/login (username, password)
        │ 校验密码
        ▼
② 签发 JWT：{"sub": user_id, "exp": ...}  HS256 签名
        │ 返回 {"access_token": "...", "token_type": "bearer"}
        ▼
③ 前端后续请求带 Authorization: Bearer <token>
        │
        ▼
④ 依赖 get_current_user 解 token → 校验签名/过期 → 查用户 → 注入 endpoint
```

```python
# app/core/security.py
from datetime import datetime, timedelta, timezone
import jwt                                   # PyJWT
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from app.core.config import settings

ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")   # 只用于文档和取 header

def create_access_token(sub: str, minutes: int = 30) -> str:
    payload = {
        "sub": sub,
        "exp": datetime.now(timezone.utc) + timedelta(minutes=minutes),
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.secret_key, algorithm=ALGORITHM)

CRED_ERR = HTTPException(
    status_code=status.HTTP_401_UNAUTHORIZED,
    detail="凭证无效或已过期",
    headers={"WWW-Authenticate": "Bearer"},
)

async def get_current_user(token: str = Depends(oauth2_scheme)) -> str:
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[ALGORITHM])
    except jwt.PyJWTError:                   # 签名错、过期、格式错都在这
        raise CRED_ERR
    sub = payload.get("sub")
    if not sub:
        raise CRED_ERR
    return sub
```

```python
# app/api/v1/auth.py
from typing import Annotated
from fastapi import APIRouter, Depends, HTTPException
from fastapi.security import OAuth2PasswordRequestForm

router = APIRouter(prefix="/auth", tags=["auth"])

@router.post("/login")
async def login(form: Annotated[OAuth2PasswordRequestForm, Depends()],
                db: AsyncSession = Depends(get_db)):
    user = await UserRepo(db).by_name(form.username)
    if not user or not verify_password(form.password, user.hashed_pwd):
        raise HTTPException(401, "用户名或密码错误")
    return {"access_token": create_access_token(str(user.id)), "token_type": "bearer"}
```

受保护接口：

```python
@router.get("/me")
async def me(uid: str = Depends(get_current_user)):
    return {"user_id": uid}
```

`OAuth2PasswordBearer` 带来的副作用：Swagger 上出现 **Authorize** 按钮，能直接登录调试。

### 10.3 API Key 方式（服务间调用更合适）

```python
from fastapi import Security
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key", auto_error=False)

async def verify_api_key(key: str | None = Security(api_key_header)):
    if key not in settings.api_keys:
        raise HTTPException(401, "API Key 无效")
    return key

app = FastAPI(dependencies=[Depends(verify_api_key)])
```

| 方案 | 适合 | 缺点 |
| --- | --- | --- |
| JWT | 面向用户的系统 | 无法即时吊销（除非加黑名单） |
| API Key | 服务间、开放平台 | 长期有效，泄漏风险高，需定期轮换 |
| OAuth2 scopes | 细粒度权限 | 实现复杂 |

**JWT 三条铁律**：密钥进环境变量不进代码；`exp` 必设且别太长；HS256 密钥要够长（32 字节以上随机）。

---

## 十一、自动文档

| 地址 | 内容 |
| --- | --- |
| `/docs` | Swagger UI，可交互调试 |
| `/redoc` | ReDoc，更适合阅读 |
| `/openapi.json` | OpenAPI 3.1 schema（机器可读，可导入 Postman/Apifox） |

```python
app = FastAPI(
    title="用户服务",
    description="## 说明\n支持 **Markdown**",
    version="1.2.0",
    docs_url="/docs",        # 生产可设 None 关闭
    redoc_url="/redoc",
    openapi_tags=[
        {"name": "users", "description": "用户相关"},
        {"name": "chat", "description": "AI 对话"},
    ],
    servers=[{"url": "https://api.example.com", "description": "生产"}],
)
```

深度自定义（加全局鉴权说明）：

```python
def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    schema = get_openapi(title=app.title, version=app.version, routes=app.routes)
    schema["components"]["securitySchemes"] = {
        "Bearer": {"type": "http", "scheme": "bearer", "bearerFormat": "JWT"}
    }
    schema["security"] = [{"Bearer": []}]
    app.openapi_schema = schema
    return schema

app.openapi = custom_openapi
```

**提示**：文档质量 = `summary`/`description`/`response_model` 写得好不好。用 Pydantic 的 `Field(description=...)` 和 `examples`，前端对接能省一半沟通。

---

## 十二、测试

### 12.1 TestClient

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_root():
    r = client.get("/")
    assert r.status_code == 200
    assert r.json()["msg"] == "hello"

def test_create_user_validation():
    r = client.post("/users", json={"name": "a"})       # name 太短
    assert r.status_code == 422
    assert r.json()["detail"][0]["loc"] == ["body", "name"]
```

`TestClient` 底层是 `httpx` + ASGI 直连，**不起真实端口**，很快。

### 12.2 依赖覆盖（测试的核心武器）

```python
from app.db import get_db

class FakeDB:
    def add(self, x): ...
    async def flush(self): ...
    async def commit(self): ...
    async def rollback(self): ...

async def fake_db():
    yield FakeDB()

app.dependency_overrides[get_db] = fake_db     # 全局替换

def test_with_fake():
    with TestClient(app) as c:
        assert c.get("/users").status_code == 200
    app.dependency_overrides.clear()            # 必须清，否则污染其他测试
```

也可以覆盖 `get_current_user` 绕过鉴权：

```python
app.dependency_overrides[get_current_user] = lambda: "test_user"
```

### 12.3 异步测试

```python
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.mark.anyio
async def test_async_endpoint():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as ac:
        r = await ac.get("/items")
    assert r.status_code == 200
```

需要 `pytest-asyncio`（或 `anyio` 插件），`pytest.ini`：

```ini
[pytest]
asyncio_mode = auto
```

**测试要点**：只测对外行为（状态码、响应结构、副作用），不要把实现细节（内部函数名）绑进测试。

---

## 十三、部署

### 13.1 生产启动方式

```bash
# 方式 A：uvicorn 自带多进程（简单，够用）
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4

# 方式 B：gunicorn 管进程 + uvicorn worker（更成熟的进程管理/平滑重启）
pip install gunicorn uvicorn-worker
gunicorn app.main:app \
  -k uvicorn_worker.UvicornWorker \
  -w 4 -b 0.0.0.0:8000 \
  --timeout 120 --graceful-timeout 30 \
  --access-logfile - --error-logfile -
```

**worker 数量**：`(2 × CPU 核数) + 1` 是老经验，实际按"压测 + 内存"定。异步应用单 worker 就能吃满一个核的并发，开太多反而抢 CPU。

注意：新版 uvicorn 已弃用 `uvicorn.workers.UvicornWorker`，改用独立包 `uvicorn-worker`。

### 13.2 Docker 化

```dockerfile
FROM python:3.12-slim
WORKDIR /app
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

```bash
docker build -t user-service:1.0 .
docker run -d -p 8000:8000 --env-file .env --name api user-service:1.0
```

要点：用 `slim` 基础镜像；先 COPY 依赖文件再 COPY 代码（利用层缓存）；**不要**在镜像里放 `.env`，用运行时注入。

### 13.3 nginx 反向代理

```nginx
server {
    listen 80;
    server_name api.example.com;

    client_max_body_size 20m;          # 上传大小限制，防 413

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # SSE / 流式响应必须关缓冲
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 300s;
    }
}
```

### 13.4 配置管理（pydantic-settings）

```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    app_name: str = "user-service"
    debug: bool = False
    database_url: str
    secret_key: str
    llm_base_url: str = "https://api.example.com/v1"
    llm_api_key: str = ""
    cors_origins: list[str] = ["http://localhost:3000"]

settings = Settings()
```

```ini
# .env
DATABASE_URL=postgresql+asyncpg://user:pwd@db:5432/app
SECRET_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
DEBUG=false
```

好处：**启动即校验**，少了配置直接起不来，不会跑到线上才发现 `None`。

### 13.5 日志

```python
import logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s %(message)s",
)
logger = logging.getLogger("app")
```

配合 9.1 的中间件打 `request_id`，就能把一次请求的所有日志串起来。生产建议 JSON 格式（便于 ELK/Loki 采集），可配 `structlog` 或 uvicorn `--log-config`。

---

## 十四、性能与工程化

### 14.1 请求处理流程图

```
        ┌─────────────┐
        │   Client    │  HTTP/1.1 或 HTTP/2
        └──────┬──────┘
               │
   ┌───────────▼────────────────────────────────────────────┐
   │  Uvicorn (ASGI Server)  解析字节流 → scope/receive/send │
   └───────────┬────────────────────────────────────────────┘
               │
   ┌───────────▼────────────────────────────────────────────┐
   │  Middleware 链（CORS → 自定义 → 异常捕获）              │
   └───────────┬────────────────────────────────────────────┘
               │
   ┌───────────▼────────────────────────────────────────────┐
   │  Router 匹配（method + path）→ 定位 endpoint            │
   └───────────┬────────────────────────────────────────────┘
               │
   ┌───────────▼────────────────────────────────────────────┐
   │  依赖解析 Depends 树（同一请求内缓存，只算一次）        │
   └───────────┬────────────────────────────────────────────┘
               │
   ┌───────────▼────────────────────────────────────────────┐
   │  参数解析 + Pydantic 校验 ──失败──▶ 422 直接返回        │
   └───────────┬────────────────────────────────────────────┘
               │ 已校验的 Python 对象
   ┌───────────▼────────────────────────────────────────────┐
   │  执行 endpoint：async def 直接跑 / def 丢线程池         │
   └───────────┬────────────────────────────────────────────┘
               │ 任意返回对象（dict / 模型 / ORM / Response）
   ┌───────────▼────────────────────────────────────────────┐
   │  response_model 序列化 + 字段裁剪（Pydantic）           │
   └───────────┬────────────────────────────────────────────┘
               │
   ┌───────────▼────────────────────────────────────────────┐
   │  Middleware 回程 → Uvicorn 编码 → Client                │
   └─────────────────────────────────────────────────────────┘
```

### 14.2 性能清单

| 项 | 做法 |
| --- | --- |
| 连接池 | `pool_size`/`max_overflow` 按并发调；`pool_pre_ping=True` 必开 |
| 响应序列化 | `ORJSONResponse`（装 `orjson`）比默认 json 快 2~3 倍 |
| 缓存 | Redis 缓存热点查询（`redis.asyncio`），cache-aside 模式 |
| N+1 查询 | 用 `selectinload`/`joinedload` 预加载关联 |
| 分页 | 必须分页，禁止 `SELECT *` 全表返回 |
| 后台任务 | 非关键逻辑（发邮件、写日志、统计）扔 `BackgroundTasks` |
| 大文件 | `StreamingResponse` 流式，不拼接大字符串 |
| gzip | `GZipMiddleware(minimum_size=1000)` |

### 14.3 BackgroundTasks

```python
from fastapi import BackgroundTasks

def send_mail(to: str): ...          # 同步函数也行，会在响应后执行

@app.post("/register")
async def register(data: UserIn, bg: BackgroundTasks):
    bg.add_task(send_mail, data.email)   # 响应先返回，任务后跑
    return {"ok": True}
```

限制：**跑在同一个进程内**，进程重启任务就没了；不适合长任务和需要重试的任务。重任务用 Celery / ARQ / RQ。

### 14.4 定时任务

| 方案 | 特点 |
| --- | --- |
| APScheduler | 进程内，简单，多 worker 会**重复执行**（需加锁或只在一个 worker 开） |
| Celery Beat | 分布式，可靠，需 broker |
| 系统 cron + 单独脚本 | 最土也最稳，不占 web 进程 |

### 14.5 限流

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/search")
@limiter.limit("20/minute")
async def search(request: Request, q: str = ""):
    return {"q": q}
```

注意：slowapi 的内存存储**只在单进程有效**，多 worker 要用 Redis storage。生产更常见是在 nginx/网关层限流。

### 14.6 分层最佳实践

```
router   → 只做：解析参数、调 service、返回 response_model
service  → 只做：业务规则、事务边界、跨表逻辑
repo     → 只做：SQL / ORM 查询
schema   → 只做：请求/响应的形状定义
```

**反模式**：router 里直接写 SQL（测试难、复用难）；service 里 `raise HTTPException`（业务层被 HTTP 绑死，但小项目可接受）；schema 里放业务方法。

---

## 十五、常见坑

| # | 坑 | 现象 | 正确做法 |
| --- | --- | --- | --- |
| 1 | `async def` 里写阻塞代码 | 全站卡顿，QPS 骤降 | 换异步库，或改成 `def`，或 `asyncio.to_thread` |
| 2 | Depends 单例陷阱 | 把 `Depends()` 的返回值当全局单例，跨请求共享 | 依赖**默认每请求执行一次**；要真单例用 `lru_cache` 或 app.state，且注意并发安全 |
| 3 | Pydantic 类型转换 | 传 `"123"` 给 `int` 字段通过了；传 `"true"` 给 `bool` 也通过 | 这是宽松模式（lax）特性，不是 bug；要严就 `ConfigDict(strict=True)` 或 `StrictInt` |
| 4 | CORS 不生效 | 浏览器报 No 'Access-Control-Allow-Origin' | `allow_origins=["*"]` 与 `allow_credentials=True` **不能同时用**；预检 OPTIONS 被 401 拦截（鉴权依赖别拦 OPTIONS） |
| 5 | 路由顺序 | `/users/{user_id}` 写在前，`/users/me` 永远进不去并返回 422 | **静态路由写在动态路由前面** |
| 6 | 上传 413 | 大文件请求被拒 | nginx `client_max_body_size`；应用层自己累计 `file.size` 限制 |
| 7 | `--reload` 上生产 | 占 CPU、文件监听泄漏、崩溃不重启 | 生产用 `--workers`，`--reload` 只在开发 |
| 8 | `expire_on_commit=True` | 报 `MissingGreenlet` | `async_sessionmaker(..., expire_on_commit=False)` |
| 9 | 同步 DB 驱动配 async 路由 | 阻塞事件循环 | URL 必须带 `+asyncpg`/`+aiomysql`/`+aiosqlite` |
| 10 | `Depends` 里 `raise` 在 yield 之后 | 异常吞掉或 500 | 0.106+ 退出代码在响应后执行，判断要放在 `yield` 前 |
| 11 | 忘了装 `python-multipart` | 启动报错 `Form data requires "python-multipart"` | `pip install python-multipart` |
| 12 | response_model 没配 `from_attributes` | 返回 ORM 对象报校验错 | `model_config = ConfigDict(from_attributes=True)` |
| 13 | 在中间件读 body | 下游 endpoint 拿不到 body | 中间件只看 header/path，body 校验交给 Pydantic |
| 14 | 路径参数类型写错 | `item_id: str` 导致 `"1"` 和 `1` 都进同一逻辑 | 该用 `int` 就用 `int`，让框架挡掉脏数据 |
| 15 | 全局异常处理器漏了 `Exception` | 未捕获异常返回 HTML 堆栈 | 加 `@app.exception_handler(Exception)` 兜底，返回 JSON |
| 16 | 老教程的 Pydantic v1 写法 | `Config`/`regex`/`.dict()` 报错或警告 | 统一改 v2：`model_config`/`pattern`/`model_dump()` |

---

## 十六、实战：接大模型的流式 AI 问答接口

需求：请求校验 + JWT 鉴权 + 上游超时重试 + SSE 流式返回 + 错误可感知。

### 16.1 目录

```
app/
├── main.py
├── core/{config.py, security.py}
├── api/v1/chat.py
```

### 16.2 代码骨架

```python
# app/core/config.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    secret_key: str = "dev-only-change-me"
    llm_base_url: str = "https://api.example.com/v1"
    llm_api_key: str = ""
    llm_model: str = "chat-model"
    llm_timeout: float = 60.0

settings = Settings()
```

```python
# app/core/security.py
from datetime import datetime, timedelta, timezone
import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from app.core.config import settings

ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")

def create_access_token(sub: str, minutes: int = 60) -> str:
    now = datetime.now(timezone.utc)
    return jwt.encode(
        {"sub": sub, "iat": now, "exp": now + timedelta(minutes=minutes)},
        settings.secret_key, algorithm=ALGORITHM,
    )

async def get_current_user(token: str = Depends(oauth2_scheme)) -> str:
    err = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="凭证无效或已过期",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[ALGORITHM])
    except jwt.PyJWTError:
        raise err
    sub = payload.get("sub")
    if not sub:
        raise err
    return sub
```

```python
# app/api/v1/chat.py
import asyncio
import json
import logging
from typing import AsyncGenerator, Annotated

import httpx
from fastapi import APIRouter, Depends, HTTPException, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field

from app.core.config import settings
from app.core.security import get_current_user

logger = logging.getLogger("chat")
router = APIRouter(prefix="/chat", tags=["chat"])

# ---------- 请求模型 ----------
class ChatIn(BaseModel):
    question: str = Field(min_length=1, max_length=2000, description="用户问题")
    model: str | None = Field(default=None, description="可选模型名，默认走配置")
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)

# ---------- 上游流式调用 + 重试 ----------
async def stream_upstream(question: str, model: str, temperature: float) -> AsyncGenerator[str, None]:
    url = f"{settings.llm_base_url}/chat/completions"
    headers = {"Authorization": f"Bearer {settings.llm_api_key}"}
    payload = {
        "model": model,
        "temperature": temperature,
        "messages": [{"role": "user", "content": question}],
        "stream": True,
    }
    # 分阶段超时：连接 5s，读 60s（流式必须给足读超时）
    timeout = httpx.Timeout(settings.llm_timeout, connect=5.0)

    for attempt in range(2):                       # 总共 2 次尝试
        try:
            async with httpx.AsyncClient(timeout=timeout) as client:
                async with client.stream("POST", url, json=payload, headers=headers) as resp:
                    resp.raise_for_status()
                    async for line in resp.aiter_lines():
                        if not line.startswith("data: "):
                            continue
                        data = line[6:]
                        if data.strip() == "[DONE]":
                            return
                        delta = json.loads(data)["choices"][0]["delta"].get("content")
                        if delta:
                            # SSE 帧格式：data: <json>\n\n
                            yield f"data: {json.dumps({'delta': delta}, ensure_ascii=False)}\n\n"
            return
        except (httpx.TimeoutException, httpx.TransportError) as e:
            if attempt == 0:
                logger.warning("upstream retry: %s", e)
                await asyncio.sleep(0.5)
                continue
            logger.error("upstream failed: %s", e)
            yield f"data: {json.dumps({'error': '上游服务超时，请重试'}, ensure_ascii=False)}\n\n"
```

```python
# 接口本体
@router.post("")
async def chat(
    body: ChatIn,
    request: Request,
    user_id: str = Depends(get_current_user),
):
    model = body.model or settings.llm_model
    logger.info("chat uid=%s model=%s len=%d", user_id, model, len(body.question))

    return StreamingResponse(
        stream_upstream(body.question, model, body.temperature),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no",     # 关键：禁掉 nginx 缓冲，否则"假流式"
        },
    )
```

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api.v1 import chat, auth

app = FastAPI(title="AI 问答服务", version="1.0.0")
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000"],
                   allow_credentials=True, allow_methods=["*"], allow_headers=["*"])
app.include_router(auth.router, prefix="/api/v1")
app.include_router(chat.router, prefix="/api/v1")
```

### 16.3 前端怎么收

```javascript
const resp = await fetch("/api/v1/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
  body: JSON.stringify({ question: "FastAPI 为什么快？" }),
});
const reader = resp.body.getReader();
const decoder = new TextDecoder();
let buf = "";
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  buf += decoder.decode(value, { stream: true });
  const lines = buf.split("\n\n");
  buf = lines.pop();                        // 留半截下次拼
  for (const line of lines) {
    if (!line.startsWith("data: ")) continue;
    const { delta, error } = JSON.parse(line.slice(6));
    if (error) return console.error(error);
    outputEl.textContent += delta;
  }
}
```

### 16.4 四个必做优化

| 优化 | 原因 |
| --- | --- |
| **复用 httpx.AsyncClient**（放进 lifespan） | 每请求新建客户端 = 每次 TCP+TLS 握手，流式场景尤其伤 |
| **流式期间不解码整包** | 用 `aiter_lines()`，别 `await resp.aread()` |
| **客户端断开要能感知** | `await request.is_disconnected()` 或捕获 `ClientDisconnect`，及时取消上游请求省钱 |
| **上游 key 不进前端** | 全部走服务端代理，前端只认自己的 JWT |

改进示例（客户端断开即取消上游）：

```python
async def stream_with_guard(request: Request, q: str) -> AsyncGenerator[str, None]:
    task = asyncio.create_task(collect_all(q))
    while not task.done():
        if await request.is_disconnected():
            task.cancel()
            return
        await asyncio.sleep(0.1)
    ...
```

---

## 十七、面试必答清单

1. **FastAPI 为什么快？** Starlette 的 ASGI 异步 + Pydantic v2（Rust core）校验快 + 框架开销小。快在并发模型，不在代码。
2. **ASGI 和 WSGI 的区别？** WSGI 同步、一个请求占一个线程；ASGI 异步、单线程跑大量协程、原生支持 WebSocket。
3. **`async def` 和 `def` 在 FastAPI 里有区别吗？** 有。`async def` 在事件循环里跑；`def` 被丢到线程池。用错会阻塞全站。
4. **Pydantic 模型怎么保证入参合法？** 声明类型 + `Field` 约束 + 自定义 validator；失败自动返回 422 且带字段路径。
5. **`response_model` 有什么用？** 过滤输出字段（防泄漏）、统一响应形状、生成文档、二次校验。
6. **为什么请求模型和响应模型要分开？** 输入含密码，输出不能含；两者关注点不同。
7. **Depends 的缓存机制？** 同一请求内，同函数同参数只执行一次，结果复用；`use_cache=False` 关闭。
8. **yield 依赖的执行时机？** 请求处理完、响应发出之后才执行 yield 后的清理代码（0.106+）。
9. **多个 Body 参数为什么要 embed？** 多个模型时 FastAPI 自动按参数名包一层；单模型想包一层需 `Body(embed=True)`。
10. **怎么在 FastAPI 里做鉴权？** `OAuth2PasswordBearer` 取 header → 解 JWT → 依赖注入 `get_current_user` → endpoint 声明依赖即受保护。
11. **密码怎么存？** bcrypt 加盐慢哈希，绝不 md5/sha1；passlib 与 bcrypt 4.x 不兼容，新项目直接用 `bcrypt`。
12. **中间件和依赖的区别？** 中间件包住整个请求（拿不到类型化参数、不参与文档）；依赖能拿到解析好的参数、可复用、可覆盖测试。
13. **怎么测试一个需要 DB 的接口？** `TestClient` + `dependency_overrides[get_db]` 换成假实现，用完 clear。
14. **生产怎么启动？** `uvicorn --workers N` 或 `gunicorn -k uvicorn_worker.UvicornWorker`；`--reload` 严禁上生产。
15. **怎么做流式输出？** `StreamingResponse` + `text/event-stream`，注意 nginx `proxy_buffering off` 和 `X-Accel-Buffering: no`。
16. **CORS 配置的坑？** `allow_origins=["*"]` 不能与 `allow_credentials=True` 共存；预检 OPTIONS 不能被鉴权拦掉。

---

## 十八、API 速查表

```python
# ---------- 应用 ----------
from fastapi import FastAPI, APIRouter, Depends, HTTPException, status, Request, Response
from fastapi import Body, Query, Path, Header, Cookie, Form, File, UploadFile, BackgroundTasks
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.responses import JSONResponse, StreamingResponse, RedirectResponse, FileResponse
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm, APIKeyHeader
from fastapi.exceptions import RequestValidationError
from fastapi.testclient import TestClient
from fastapi.openapi.utils import get_openapi

app = FastAPI(title=, version=, description=, lifespan=, dependencies=, docs_url=)
app.include_router(router, prefix=, tags=, dependencies=)
app.add_middleware(CORSMiddleware, allow_origins=, allow_credentials=, allow_methods=, allow_headers=)
app.exception_handler(Exc)(handler)
app.middleware("http")(fn)

# ---------- 路由 ----------
@router.get/post/put/patch/delete/head/options(path,
    response_model=, status_code=, tags=, summary=, description=,
    responses=, deprecated=, operation_id=)

# ---------- 参数 ----------
item_id: int                                    # 路径参数（名字与模板一致）
q: str = ""                                     # 查询参数
q: Annotated[str, Query(min_length=1, pattern=...)]
item_id: Annotated[int, Path(ge=1)]
x_token: Annotated[str, Header()]               # X-Token 自动转下划线
sid: Annotated[str, Cookie()]
name: Annotated[str, Form()]                    # 需 python-multipart
file: UploadFile = File(...)                    # 需 python-multipart
body: ItemIn                                    # 请求体
body: Annotated[ItemIn, Body(embed=True)]       # 包一层
bg: BackgroundTasks                             # 后台任务
request: Request / response: Response

# ---------- Pydantic v2 ----------
class X(BaseModel):
    model_config = ConfigDict(from_attributes=True, extra="forbid", str_strip_whitespace=True)
    a: int = Field(gt=0, le=100, description="...")
    b: str = Field(min_length=1, max_length=20, pattern=r"^[a-z]+$")
    c: list[str] = Field(default_factory=list)

    @field_validator("b")
    @classmethod
    def check(cls, v): ...
    @model_validator(mode="after")
    def cross(self): ...

x.model_dump() / .model_dump_json()
X.model_validate(obj_or_dict)

# ---------- 依赖 ----------
Depends(fn) / Depends(fn, use_cache=False) / Depends()   # 类依赖
async def dep() -> AsyncGenerator[T, None]:
    yield value

app = FastAPI(dependencies=[Depends(fn)])
APIRouter(prefix=, dependencies=[Depends(fn)])

# ---------- 异常 ----------
raise HTTPException(status_code=404, detail="...", headers={...})

# ---------- 响应 ----------
return StreamingResponse(gen(), media_type="text/event-stream")
return JSONResponse(status_code=400, content={...})
return FileResponse("path", filename="a.pdf")
return RedirectResponse("/new", status_code=307)

# ---------- 测试 ----------
client = TestClient(app); client.get("/x")
app.dependency_overrides[dep] = fake
app.dependency_overrides.clear()

# ---------- 启动 ----------
uvicorn main:app --reload --host 0.0.0.0 --port 8000
uvicorn main:app --workers 4
gunicorn main:app -k uvicorn_worker.UvicornWorker -w 4 -b 0.0.0.0:8000
```

---

## 十九、一句话总纲

> **FastAPI = Starlette 的异步路由 + Pydantic 的强类型校验 + 依赖注入。**
> 记住三条：**类型注解即校验**、**依赖即复用**、**async 里不许阻塞**。前两条让你写得少，第三条让你跑得快。
