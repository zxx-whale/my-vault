---
title: LangChain 知识文档
tags: [LangChain, LLM, RAG, Agent, Python, 面试]
created: 2026-12-28
---

# LangChain 知识文档（Python 版）

> 学习目标：能画出 LangChain 的生态分层与六大模块、能手写 LCEL 链、能讲清 RAG 两阶段链路、能答对 Agent / Memory / 版本迁移的面试题。
>
> 版本说明：本文针对 `langchain 0.3.x` 系列（`langchain-core` / `langchain` / `langchain-community` / `langchain-openai`）编写。LangChain 的 API 迭代非常快，**凡本文标注「以当前版本官方文档为准」的地方，落地前必须去官方文档核对签名**，不要照抄。

---

## 一、LangChain 是什么

LangChain 是一个**用 LLM 搭应用的开发框架**。它本身不训练模型，也不提供模型能力，它解决的是「把模型接进真实业务」时的一堆脏活。

### 1.1 它到底解决什么痛点

| 痛点 | 裸调 SDK 的样子 | LangChain 的做法 |
| --- | --- | --- |
| 模型接口不统一 | OpenAI 一套、Claude 一套、通义一套，换模型要改全站代码 | 统一成 `ChatModel` 接口，换模型只换一行 `ChatOpenAI` → `ChatAnthropic` |
| 上下文管理 | 自己维护 messages 列表，自己截断，自己拼历史 | `ChatPromptTemplate` + `RunnableWithMessageHistory` |
| 工具调用 | 自己拼 JSON Schema、自己解析 `tool_calls`、自己回传结果 | `@tool` + `bind_tools` + `ToolMessage`，框架代劳协议细节 |
| 检索增强 | 自己切文档、自己算向量、自己拼 prompt | Loader / Splitter / VectorStore / Retriever 一条链 |
| 组合与编排 | 一堆 if-else 串步骤，异步和流式要各写一遍 | LCEL 管道符，`invoke/stream/batch` 自动都有同步+异步 |
| 可观测性 | 打 print，出了幻觉不知道哪一步坏的 | Callbacks + LangSmith 全链路追踪 |

一句话：**LangChain 把「调模型」抽象成「拼乐高」**，每块乐高都实现同一套 `Runnable` 协议，所以能随便串联。

### 1.2 生态分层（必须能画出来）

```
┌──────────────────────────────────────────────────────────┐
│  你的应用代码                                              │
├──────────────────────────────────────────────────────────┤
│  langchain            ← 高层编排：Agent、Retriever 组合、    │
│                          chains、记忆的“胶水”               │
├──────────────────────────────────────────────────────────┤
│  langchain-community  ← 第三方集成大杂烩：几百种 Loader、    │
│                         VectorStore、工具（质量参差）        │
├──────────────────────────────────────────────────────────┤
│  langchain-openai / langchain-anthropic / langchain-ollama │
│  langchain-chroma / langchain-postgres ...                 │
│                       ← 官方维护的“provider 包”，一个厂商一个 │
├──────────────────────────────────────────────────────────┤
│  langchain-core       ← 最底层、最稳定：Runnable 协议、      │
│                         Message、Prompt、Parser、Tool 抽象  │
└──────────────────────────────────────────────────────────┘
```

| 包 | 作用 | 稳定性 |
| --- | --- | --- |
| `langchain-core` | 所有抽象接口（Runnable / BaseMessage / BaseTool / BaseRetriever） | 最稳定，几乎不破坏兼容 |
| `langchain` | 高层组件：`create_tool_calling_agent`、`AgentExecutor`、内置 chain | 中等 |
| `langchain-community` | 社区集成：`PyPDFLoader`、`FAISS`、各种 API 封装 | 变动最大 |
| `langchain-openai` 等 | 官方 provider 包，一个厂商一个包，按需安装 | 较稳定 |

**为什么要拆这么细？**
老版本（0.0.x）全塞在 `langchain` 一个包里，装一次拖几百个依赖、升级一次全炸。0.1 之后按「抽象 / 编排 / 集成 / 厂商」拆开，你可以只装 `langchain-core` + `langchain-openai` 写最小应用，升级时互不牵连。

**安装（按需，不要全装）**

```bash
pip install langchain langchain-openai langchain-community langchain-chroma
pip install pypdf                  # PDF 解析
pip install tiktoken               # token 计数
```

---

## 二、核心抽象总览：六大模块

整个 LangChain 就是这六块拼起来的：

```
                         ┌─────────────────────┐
                         │      Callbacks      │  ← 横切：追踪/日志/token 统计
                         └──────────┬──────────┘
                                    │ 挂在所有 Runnable 上
        ┌───────────────┬───────────┼───────────┬───────────────┐
        │               │           │           │               │
 ┌──────▼─────┐  ┌──────▼─────┐ ┌───▼────┐ ┌────▼─────┐  ┌──────▼─────┐
 │  Model I/O │  │  Retrieval │ │ Chains │ │  Memory  │  │   Agents   │
 │ 模型输入输出│  │  检索增强  │ │ 链式编排│ │ 多轮记忆 │  │  自主决策  │
 └──────┬─────┘  └──────┬─────┘ └───┬────┘ └────┬─────┘  └──────┬─────┘
        │               │           │           │               │
   Prompt/Model/    Loader/Splitter  LCEL     历史消息管理    Tools + 循环
   Parser           /Embedding/VS   管道符    session_id     直到给出答案
```

| 模块 | 解决什么 | 核心类 |
| --- | --- | --- |
| Model I/O | 统一调模型 | `ChatOpenAI`、`ChatPromptTemplate`、`StrOutputParser` |
| Retrieval | 让模型读你的资料 | `PyPDFLoader`、`RecursiveCharacterTextSplitter`、`Chroma`、`Retriever` |
| Chains | 把步骤串起来 | `RunnableSequence`（`|` 的产物）、`RunnableParallel` |
| Memory | 记住上一轮说了什么 | `RunnableWithMessageHistory` |
| Agents | 让模型自己决定调什么工具 | `@tool`、`AgentExecutor` |
| Callbacks | 看得见内部发生了什么 | `BaseCallbackHandler`、LangSmith |

---

## 三、Model I/O

### 3.1 初始化 ChatModel

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-4o-mini",                      # 模型名，以当前版本官方文档为准
    api_key="sk-xxx",                         # 或读环境变量 OPENAI_API_KEY
    base_url="https://api.openai.com/v1",     # 换成中转/兼容网关（DeepSeek、vLLM 都能这么接）
    temperature=0,                            # 0 稳定可复现，写代码/抽取用 0；创意写作用 0.7~1
    max_tokens=1024,
    timeout=60,
    max_retries=2,
)
```

| 参数 | 作用 | 建议 |
| --- | --- | --- |
| `model` | 模型标识 | 生产固定版本号，别用 `latest` |
| `api_key` | 密钥 | 走环境变量，**不要进代码仓库** |
| `base_url` | 接口地址 | 国内常用中转或兼容端点（DeepSeek/通义/vLLM 均兼容 OpenAI 协议） |
| `temperature` | 随机性 | 抽取/分类/代码 → 0；文案 → 0.7 |
| `max_tokens` | 输出上限 | 按业务设，别留默认无限 |

**注意**：`base_url` 必须是**不带 `/chat/completions`** 的根地址，写全路径是最常见的 404 原因。

### 3.2 四种调用方式（核心 API）

```python
# 1) 单条同步
resp = model.invoke("用一句话解释什么是向量数据库")
print(resp.content)

# 2) 批量（框架内部并发，比 for 循环快得多）
resps = model.batch(["问题一", "问题二", "问题三"])
print([r.content for r in resps])

# 3) 流式（打字机效果，必须用于 C 端）
for chunk in model.stream("写一段 100 字的自我介绍"):
    print(chunk.content, end="", flush=True)

# 4) 异步（FastAPI / 高并发场景）
resp = await model.ainvoke("你好")
```

| 方法 | 返回 | 用途 | 异步版 |
| --- | --- | --- | --- |
| `invoke(input)` | `AIMessage` | 普通一问一答 | `ainvoke` |
| `batch([...])` | `list[AIMessage]` | 批量、离线跑数据 | `abatch` |
| `stream(input)` | 迭代器 `Iterator[AIMessageChunk]` | 前端流式输出 | `astream` |

**为什么必须用 `stream`？** 大模型首 token 延迟 1~2 秒、全量要 10 秒以上。流式让用户 1 秒就看到字，体感差异巨大。

### 3.3 消息类型

`invoke("字符串")` 只是语法糖，内部会被包成 `HumanMessage`。多轮、工具、系统提示都必须显式用消息对象：

```python
from langchain_core.messages import (
    SystemMessage, HumanMessage, AIMessage, ToolMessage,
)

messages = [
    SystemMessage(content="你是一个严谨的中文技术助手，回答不超过 80 字。"),
    HumanMessage(content="LCEL 是什么？"),
    AIMessage(content="LangChain 的表达式语言，用管道符组合 Runnable。"),
    HumanMessage(content="它有什么好处？"),
]
resp = model.invoke(messages)
```

| 消息类型 | role | 谁产生 | 典型用途 |
| --- | --- | --- | --- |
| `SystemMessage` | system | 开发者 | 设定人设、约束、输出格式 |
| `HumanMessage` | user | 用户 | 提问 |
| `AIMessage` | assistant | 模型 | 回答；**带 `tool_calls` 时表示要调工具** |
| `ToolMessage` | tool | 开发者回填 | 工具执行结果，必须带 `tool_call_id` 对应请求 |

```
HumanMessage ──▶ 模型 ──▶ AIMessage(tool_calls=[{id, name, args}])
                                   │
                    执行工具，构造 ToolMessage(tool_call_id=..., content="结果")
                                   │
                                   ▼
                        再发回模型 ──▶ 最终 AIMessage(content="...")
```

### 3.4 结构化输出 `with_structured_output`

让模型**直接返回 Pydantic 对象**，不用自己 `json.loads`：

```python
from pydantic import BaseModel, Field
from typing import Literal

class Ticket(BaseModel):
    """工单抽取结果"""
    title: str = Field(description="一句话概括问题")
    category: Literal["退款", "物流", "质量", "其他"] = Field(description="问题分类")
    urgency: int = Field(description="紧急程度 1-5，5 最紧急", ge=1, le=5)
    order_id: str | None = Field(default=None, description="订单号，没有就留空")

structured = model.with_structured_output(Ticket)
result = structured.invoke("我的订单 20241201 三天没发货了，很急！")
print(result.category, result.urgency)   # 直接就是属性访问
```

原理（两种实现，`method` 参数控制，**以当前版本官方文档为准**）：
- `function_calling`（默认）：把 Pydantic schema 转成工具定义，让模型 `tool_calls` 输出，框架解析；
- `json_mode`：要求模型返回 JSON，再用 Pydantic 校验。DeepSeek 等不支持严格 function calling 的模型可改用这个。

**要点**：`Field(description=...)` 不是装饰，是**给模型的提示**，写得好坏直接决定抽取准确率。

---

## 四、Prompt

### 4.1 `PromptTemplate`（纯文本，用于补全模型）

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template(
    "把下面这段中文翻译成{language}，只输出译文：\n{text}"
)
print(prompt.format(language="英文", text="今天天气不错"))
```

### 4.2 `ChatPromptTemplate`（主流，强烈推荐）

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是{role}，回答不超过{limit}字。"),
    MessagesPlaceholder("history"),          # 历史消息占位，可空
    ("human", "{question}"),
])

prompt.invoke({
    "role": "资深后端工程师",
    "limit": 100,
    "history": [],
    "question": "什么是幂等？",
})
```

`("human", "...")` 是 `HumanMessagePromptTemplate` 的简写，底层等价。

### 4.3 `MessagesPlaceholder` 的作用

它是**「消息列表的插槽」**。Agent 的 `agent_scratchpad`（中间思考/工具调用记录）、多轮对话的 `history` 都靠它塞进去。没有它，你没法把「变长的消息数组」拼进模板。

### 4.4 部分变量 `partial`（固定一半，留一半）

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是{company}的客服，语气{style}。"),
    ("human", "{question}"),
])

# 把公司固定死，运行时只传 question
bound = prompt.partial(company="东哥科技", style="专业且简短")
bound.invoke({"question": "怎么退款？"})
```

`partial` 的两个杀手级用法：
1. **注入格式指令**：`PydanticOutputParser.get_format_instructions()` 太长，用 partial 塞进 system 里，用户无感；
2. **生产环境裁参**：模板里的固定文案不应暴露给调用方。

### 4.5 少样本 `FewShotPromptTemplate`

```python
from langchain_core.prompts import FewShotPromptTemplate, PromptTemplate

examples = [
    {"input": "这个手机太卡了", "output": "性能"},
    {"input": "包装破损了", "output": "质量"},
    {"input": "什么时候能到", "output": "物流"},
]
example_prompt = PromptTemplate.from_template("输入：{input}\n分类：{output}")

few_shot = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    prefix="把用户反馈分类到：性能/质量/物流/其他。示例：",
    suffix="输入：{text}\n分类：",
    input_variables=["text"],
)
```

对话场景用 `FewShotChatMessagePromptTemplate`（chat 版本），本质一样。

**为什么要 few-shot？** 分类边界靠描述说不清（"卡"算性能还是质量？），给 3~5 个例子比写 500 字规则有效得多。

---

## 五、【重点】LCEL（LangChain Expression Language）

### 5.1 一句话原理

**所有组件都是 `Runnable`，`|` 把它们串成 `RunnableSequence`。**

`Runnable` 协议只有几个方法，全部组件都实现：

```
Runnable 协议
├── invoke(input, config)        → output
├── batch(inputs, config)        → list[output]
├── stream(input, config)        → Iterator[output]
├── ainvoke / abatch / astream   → 异步版本
└── get_graph() / get_prompts()  → 自省
```

**这就是 LCEL 最大的价值**：你写一条链，**自动同时获得同步、异步、流式、批量、重试、回调追踪**，不用为每种调用方式重写一遍逻辑。以前 `LLMChain.stream()` 和 `.ainvoke()` 要各自维护，现在协议统一了。

### 5.2 管道符的语义

```python
chain = a | b | c
chain.invoke(x)   ==  c.invoke( b.invoke( a.invoke(x) ) )
```

`a` 的输出类型必须是 `b` 的输入类型。类型对不上会在**运行时**报错（不是编译期），所以链的每一段输出形状要心里有数。

### 5.3 三个必会组件

| 组件 | 作用 | 典型用法 |
| --- | --- | --- |
| `RunnableParallel` | **并行**跑多路，结果合并成 dict | 同时算 context 和传 question |
| `RunnablePassthrough` | **原样透传**输入 | 把用户问题原封不动带到下游 |
| `RunnableLambda` | 把**普通函数**包装成 Runnable | 自定义格式转换、读数据库 |

还有 `RunnablePassthrough.assign(k=fn)`：在保留原 dict 的基础上**加一个字段**，RAG 里最常用。

### 5.4 完整链式示例（可直接跑）

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import (
    RunnableParallel, RunnablePassthrough, RunnableLambda,
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是{role}，回答不超过 60 字。"),
    ("human", "{question}"),
])
model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
parser = StrOutputParser()

# 最基础的三段式：Prompt → Model → Parser
chain = prompt | model | parser

print(chain.invoke({"role": "老师", "question": "什么是 LCEL？"}))

# 流式：链上任何位置都不用改
for token in chain.stream({"role": "老师", "question": "讲讲 RAG"}):
    print(token, end="")

# 批量：自动并发
print(chain.batch([
    {"role": "老师", "question": "什么是 Embedding？"},
    {"role": "老师", "question": "什么是 VectorStore？"},
]))
```

**并行 + 透传 + 自定义函数**：

```python
# 两路并行：一路统计字数（本地函数），一路走模型（慢）
stats = RunnableLambda(lambda x: {"chars": len(x["question"])})
answer = prompt | model | parser

parallel = RunnableParallel(
    stats=stats,
    answer=answer,
    raw=RunnablePassthrough(),        # 原输入也带出来
)

print(parallel.invoke({"role": "助手", "question": "你好"}))
# {"stats": {"chars": 2}, "answer": "...", "raw": {...}}
```

```
                       ┌──▶ RunnableLambda(统计) ──┐
input ──▶ RunnableParallel                          ├──▶ {stats, answer, raw}
                       └──▶ prompt|model|parser ───┘
```

### 5.5 `assign` 增量加工（RAG 的骨架写法）

```python
from langchain_core.runnables import RunnablePassthrough

step1 = RunnablePassthrough.assign(
    question=lambda x: x["question"].strip(),   # 清洗
)

# RAG 里最经典的写法：原 dict 里加一个 context 字段
rag_input = RunnablePassthrough.assign(
    context=lambda x: retrieve(x["question"]),
)
```

**`assign` 和 `Parallel` 的区别**：`Parallel` 的输出**替换**输入；`assign` 是**在输入上追加 key**，原字段全保留。RAG 链路必须用 `assign`，否则 `question` 就丢了。

### 5.6 调试链

```python
chain.get_graph().print_ascii()   # 把链画成 ASCII 图，排错神器
```

输出形如：

```
    ┌─────────────┐
    │ PromptInput │
    └──────┬──────┘
    ┌──────▼──────┐
    │ ChatPrompt  │
    └──────┬──────┘
    ┌──────▼──────┐
    │ ChatOpenAI  │
    └──────┬──────┘
    ┌──────▼──────┐
    │ StrParser   │
    └─────────────┘
```

---

## 六、输出解析

### 6.1 为什么需要 Parser

模型返回的是 `AIMessage`（一段文本）。下游要的是 `str` / `dict` / 对象。Parser 干两件事：**提取**（从消息里拿 `content`）+ **校验**（JSON 坏了、缺字段要报错而不是悄悄传脏数据）。

### 6.2 三个常用 Parser

```python
from langchain_core.output_parsers import (
    StrOutputParser, JsonOutputParser, PydanticOutputParser,
)

# 1) 只要纯文本 —— 90% 的场景
StrOutputParser()

# 2) 要 dict（仍会做一次 json.loads，失败抛 OutputParserException）
JsonOutputParser()

# 3) 要强类型对象 + 自动生成格式指令
from pydantic import BaseModel, Field

class Summary(BaseModel):
    topic: str = Field(description="主题")
    points: list[str] = Field(description="3 条要点")

parser = PydanticOutputParser(pydantic_object=Summary)

prompt = ChatPromptTemplate.from_messages([
    ("system", "总结下面文本。\n{format_instructions}"),
    ("human", "{text}"),
]).partial(format_instructions=parser.get_format_instructions())

chain = prompt | model | parser
summary: Summary = chain.invoke({"text": "……长文……"})
```

| Parser | 输出 | 是否校验 | 适用 |
| --- | --- | --- | --- |
| `StrOutputParser` | `str` | 否 | 直接展示给用户 |
| `JsonOutputParser` | `dict` | JSON 合法性 | 传给下游代码 |
| `PydanticOutputParser` | Pydantic 对象 | 强校验（类型/范围） | 生产环境结构化数据 |

### 6.3 `with_structured_output` vs `PydanticOutputParser`

| | `with_structured_output` | `PydanticOutputParser` |
| --- | --- | --- |
| 实现 | 走模型原生 function calling / json mode | 靠 prompt 里塞格式指令 + 事后解析 |
| 可靠性 | **高**（模型被约束） | 中（模型可能不听话） |
| 模型要求 | 需支持工具或 JSON 模式 | 任何模型 |
| 代码量 | 一行 | 要拼 format_instructions |
| 建议 | **首选** | 老模型/无工具能力的备用方案 |

---

## 七、【重点】RAG 完整链路

RAG（Retrieval-Augmented Generation）= **先查资料，再让模型基于资料回答**。解决三个问题：模型不知道你的私有数据、知识过期、胡编乱造。

必须分成**两个阶段**理解——很多人面试栽在这里：把「索引」和「检索」混成一坨讲。

### 7.1 索引阶段（离线，跑一次）

```
  原始文档              切片                 向量化               入库
┌──────────┐   ┌──────────────────┐   ┌────────────┐   ┌──────────────┐
│ PDF/Word │──▶│ TextSplitter     │──▶│ Embeddings │──▶│ VectorStore  │
│ 网页/DB  │   │ chunk_size=800   │   │ text-embed │   │ Chroma/FAISS │
│ Markdown │   │ chunk_overlap=100│   │ ding-3-small│  │ 持久化到磁盘  │
└──────────┘   └──────────────────┘   └────────────┘   └──────────────┘
     │                  │                    │                  │
  Document           Document[]           float[]            (id, vector,
  (page_content      (每个 chunk 一个     (1536 维)           metadata, text)
   + metadata)        Document)
```

### 7.2 检索阶段（在线，每次提问都跑）

```
用户提问 "报销标准是多少？"
        │
        ▼
   Embeddings（同一个模型！）──▶ query 向量
        │
        ▼
   VectorStore 相似度检索 ──▶ top-k 相关 chunk（带 metadata 便于溯源）
        │
        ▼
   拼 Prompt：system + 资料 + 问题
        │
        ▼
      LLM ──▶ 回答（流式）
        │
        ▼
   引用溯源：从 chunk.metadata["source"] 拿文件名/页码一起返回
```

**关键**：索引和检索**必须用同一个 Embedding 模型**，否则向量空间不一致，检索结果等于随机。

### 7.3 索引阶段代码

```python
from langchain_community.document_loaders import TextLoader, PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

# 1) 加载
docs = PyPDFLoader("data/员工手册.pdf").load()      # → list[Document]
# docs = TextLoader("data/faq.txt", encoding="utf-8").load()
# from langchain_community.document_loaders import UnstructuredFileLoader  # 支持 docx/pptx/html

# 2) 切片
splitter = RecursiveCharacterTextSplitter(
    chunk_size=800,          # 每片目标长度（按字符计）
    chunk_overlap=100,       # 相邻片重叠，防止句子被拦腰截断
    separators=["\n\n", "\n", "。", "！", "？", "；", " ", ""],  # 按语义优先级切
)
chunks = splitter.split_documents(docs)
print(f"切成 {len(chunks)} 片")

# 3) 向量化 + 4) 入库（一步完成）
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")  # 以当前版本官方文档为准
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db",     # 落盘，下次直接 load
)
```

| Loader | 支持类型 | 依赖 |
| --- | --- | --- |
| `TextLoader` | 纯文本 | 无 |
| `PyPDFLoader` | PDF（按页切分，metadata 带页码） | `pypdf` |
| `UnstructuredFileLoader` | docx/pptx/html/eml 等 | `unstructured`（重，装得慢） |
| `DirectoryLoader` | 整个目录批量加载 | 按文件类型选子 loader |

### 7.4 `chunk_size` / `chunk_overlap` 怎么选（高频面试题）

| 参数 | 过小 | 过大 |
| --- | --- | --- |
| `chunk_size` | 语义被切碎，检索到但答案不完整 | 噪声多、占 token、检索精度下降、一召回就挤爆上下文 |
| `chunk_overlap` | 边界信息丢失（问题答案跨越两片） | 存储和检索成本翻倍，重复内容多 |

**经验值**：

| 文档类型 | chunk_size | overlap |
| --- | --- | --- |
| FAQ / 短问答（一句一答） | 200~400，或**直接按问答对切** | 0~30 |
| 通用技术文档 | 600~1000 | 100~150 |
| 长篇制度/合同 | 1000~1500 | 150~200 |
| 代码仓库 | 按函数切（`Language.PYTHON`） | 0 |

**一句话**：`chunk_size` 应该约等于「一个完整语义单元」的长度，不是拍脑袋取 1000。

### 7.5 检索阶段：Retriever 的四种用法

```python
# 1) 最简：as_retriever
retriever = vectorstore.as_retriever(search_kwargs={"k": 4})
docs = retriever.invoke("报销标准是多少")

# 2) 直接相似度检索（带分数，便于设阈值过滤）
docs_with_score = vectorstore.similarity_search_with_score("报销标准", k=4)
# [(Document, 0.83), ...]  分数含义取决于距离度量，越小越相似

# 3) MMR（最大边际相关性）：解决「召回的全是同一段重复内容」
retriever = vectorstore.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 4, "fetch_k": 20, "lambda_mult": 0.5},
)
# fetch_k=20 先取 20 条，再从中挑 4 条「既相关又互不重复」的
# lambda_mult：1 = 纯相关，0 = 纯多样，0.5 折中

# 4) 多查询（MultiQuery）：一个问法召回差，就让 LLM 生成 3 个同义问法并行检索
from langchain.retrievers.multi_query import MultiQueryRetriever

mq_retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(search_kwargs={"k": 4}),
    llm=model,
)
docs = mq_retriever.invoke("年假怎么算")   # 内部会扩展成 "带薪年假天数""年假折算规则" 等
```

| 检索策略 | 解决什么 | 代价 |
| --- | --- | --- |
| `similarity` | 基础召回 | 最快 |
| `mmr` | 结果重复、多样性差 | 略慢（多取再筛） |
| `MultiQuery` | 用户问法和文档措辞不一致 | 多次 LLM 调用 |
| 混合检索（BM25 + 向量） | 专有名词/编号精确匹配差 | 需要额外索引 |
| 重排（Rerank） | top-k 里混进不相关片段 | 多一个 Cross-Encoder 模型 |

**重排（Rerank）最小实现**：

```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import CrossEncoderReranker
from langchain_community.cross_encoders import HuggingFaceCrossEncoder

reranker = CrossEncoderReranker(
    model=HuggingFaceCrossEncoder(model_name="BAAI/bge-reranker-base"),
    top_n=3,
)
compression_retriever = ContextualCompressionRetriever(
    base_compressor=reranker,
    base_retriever=vectorstore.as_retriever(search_kwargs={"k": 20}),  # 先粗召回 20
)
# 粗召回 20 → 精排取 3，是工业界标配：向量检索求「快而全」，重排求「准」
```

### 7.6 拼接 Prompt + 引用溯源

```python
def format_docs(docs):
    return "\n\n".join(
        f"[{i+1}] {d.page_content}\n(来源: {d.metadata.get('source','?')} "
        f"第 {d.metadata.get('page', '?')} 页)"
        for i, d in enumerate(docs)
    )

prompt = ChatPromptTemplate.from_messages([
    ("system", "只根据【资料】回答。资料里没有就说「资料未提及」，不要编。"
               "回答末尾用 [编号] 标注引用来源。\n\n【资料】\n{context}"),
    ("human", "{question}"),
])
```

**引用溯源的三要素**：① chunk 的 `metadata` 里带 `source`/`page`；② prompt 要求模型标编号；③ 接口把 `docs` 的 metadata 一起返回前端，用户点得开原文。

---

## 八、VectorStore 选型 & Embeddings

### 8.1 五种主流向量库对比

| 维度 | Chroma | FAISS | PGVector | Milvus | Qdrant |
| --- | --- | --- | --- | --- | --- |
| 形态 | 嵌入式 / 也能起服务 | **纯库**（无服务） | PostgreSQL 插件 | 独立分布式服务 | 独立服务 |
| 部署成本 | 极低（pip 即用） | **最低** | 低（复用现有 PG） | 高（集群） | 中（Docker 一个） |
| 数据量 | 万~百万 | 万~百万（内存） | 百万~千万 | 亿级 | 千万~亿 |
| 持久化 | 内置目录 | 手动 `save_local` | PG 自带 | 内置 | 内置 |
| 元数据过滤 | 支持 | **弱**（需自己处理） | **强（SQL）** | 强 | 强 |
| 混合检索 | 弱 | 无 | 强（SQL + 向量） | 强 | 强 |
| 适合场景 | 原型、小工具、本地知识库 | 离线批处理、一次性检索 | 已有 PG 的业务系统 | 大规模生产 | 生产、性价比高 |

**选择口诀**：
- 做 demo / 个人知识库 → **Chroma**（零运维，一行 `persist_directory` 就落盘）；
- 已有 PostgreSQL → **PGVector**（不用多养一套服务，还能和业务表 join，能上事务）；
- 亿级、要分片 → **Milvus**；
- 想要生产级但不想养集群 → **Qdrant**；
- FAISS 是**索引库不是数据库**，别拿它当存储用（删除、更新、过滤都很别扭）。

### 8.2 Embeddings 模型选择

| 模型 | 维度 | 特点 |
| --- | --- | --- |
| `text-embedding-3-small` | 1536 | 便宜、够用，**默认选它** |
| `text-embedding-3-large` | 3072 | 效果更好，成本约 6 倍 |
| `bge-large-zh-v1.5` | 1024 | 中文强，可本地跑（`HuggingFaceEmbeddings`） |
| `bge-m3` | 1024 | 多语言 + 长文本，中文场景热门 |
| `text2vec-large-chinese` | 1024 | 老牌中文模型 |

**三条铁律**：
1. **索引和查询必须用同一个模型、同一版本**，换模型 = 全量重建索引；
2. 维度不同不能混用一个 collection（1536 维的库塞不进 1024 维的向量）；
3. 中文场景优先中文优化的模型（bge 系列），OpenAI 的 embedding 对中文也不差但贵。

---

## 九、Memory 与多轮会话

### 9.1 老 API 已废弃

`ConversationBufferMemory` / `ConversationSummaryMemory` 这类 `langchain.memory` 下的类在 0.3 起**已标记废弃**，官方推荐 **`RunnableWithMessageHistory`**。面试被问到老类，答「语义没错但已不推荐，新项目用 RunnableWithMessageHistory」。

### 9.2 标准写法

```python
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个简洁的中文助手。"),
    MessagesPlaceholder("history"),     # 历史插槽，名字要和下面 history_messages_key 对上
    ("human", "{question}"),
])
chain = prompt | model | StrOutputParser()

store: dict[str, InMemoryChatMessageHistory] = {}

def get_session_history(session_id: str) -> InMemoryChatMessageHistory:
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

chat = RunnableWithMessageHistory(
    chain,
    get_session_history,
    input_messages_key="question",    # 本轮输入
    history_messages_key="history",   # 对应 MessagesPlaceholder 的名字
)

cfg = {"configurable": {"session_id": "user-001"}}   # 会话隔离的关键
chat.invoke({"question": "我叫东哥"}, config=cfg)
print(chat.invoke({"question": "我叫什么？"}, config=cfg).content)   # 能答出"东哥"
```

### 9.3 会话隔离 `session_id`

`session_id` 是**唯一的会话分隔符**：同一个 id 共享历史，不同 id 完全隔离。

```
user-001 ──▶ history_A ──▶ 独立上下文
user-002 ──▶ history_B ──▶ 独立上下文
```

**生产要求**：`session_id` 必须来自**服务端可信来源**（登录用户 id + 会话 id），**不能直接用前端传的任意字符串**——否则 A 用户传 `session_id=user-002` 就能读到 B 的对话，这是真实发生过的越权漏洞。

### 9.4 历史太长怎么办（必答）

| 策略 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **滑动窗口** | 只保留最近 N 轮 | 简单、可控 | 丢掉早期关键信息 |
| **摘要压缩** | 超过阈值后让 LLM 把旧历史总结成一段 | 保住要点、省 token | 多一次调用、细节丢失 |
| **向量化召回** | 历史全部入库，每轮检索相关历史 | 长期记忆、可无限长 | 复杂、可能召回噪声 |
| **混合** | 近期原文 + 远期摘要 | 工业界主流 | 实现较重 |

```python
# 滑动窗口最小实现
def trim(history: list, max_messages: int = 10):
    return history[-max_messages:]
```

**token 预算原则**：`历史 + 检索资料 + 本轮问题 + 输出预留` 之和必须小于模型上下文窗口，留 20% 余量。

---

## 十、Tools 与 Function Calling

### 10.1 `@tool` 装饰器

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """查询指定城市的实时天气。

    Args:
        city: 中文城市名，例如 "北京"、"上海"。
    """
    return f"{city}：晴，25℃，微风"

@tool
def calc(expression: str) -> str:
    """计算数学表达式，例如 "2*3+1"。只支持四则运算。"""
    return str(eval(expression, {"__builtins__": {}}, {}))   # 示例用，生产务必白名单校验
```

**关键**：函数的 **docstring 就是工具的说明书**，模型完全靠它决定是否调用、怎么填参数。写得含糊 = Agent 用错工具。

### 10.2 `bind_tools` + 手工处理一轮

```python
llm_with_tools = model.bind_tools([get_weather, calc])

resp = llm_with_tools.invoke("北京今天天气怎么样？")
print(resp.tool_calls)
# [{'name': 'get_weather', 'args': {'city': '北京'}, 'id': 'call_abc123', 'type': 'tool_call'}]

# 执行工具，结果用 ToolMessage 回传（tool_call_id 必须对上）
if resp.tool_calls:
    call = resp.tool_calls[0]
    result = get_weather.invoke(call["args"])      # tool 对象本身也是 Runnable
    tool_msg = ToolMessage(content=result, tool_call_id=call["id"])

    final = llm_with_tools.invoke([
        HumanMessage("北京今天天气怎么样？"), resp, tool_msg,
    ])
    print(final.content)
```

```
┌─────────┐  tool_calls   ┌──────────┐  ToolMessage  ┌─────────┐
│  Model  │ ────────────▶ │ 执行工具  │ ────────────▶ │  Model  │ ──▶ 自然语言答案
└─────────┘               └──────────┘               └─────────┘
```

注意 `ToolMessage` 的 `tool_call_id`：模型一次可能并发调 3 个工具，**靠 id 对应**哪个结果属于哪个请求。漏了就报 "tool_call_id not found"。

### 10.3 工具设计要点

| 要点 | 反例 | 正例 |
| --- | --- | --- |
| 描述写清「什么时候用」 | `"""查询天气"""` | `"""查询指定城市的实时天气，用户问今天/现在天气时使用。"""` |
| 参数简单、扁平 | `def f(payload: dict)` | `def f(city: str, date: str = "today")` |
| 参数可枚举就枚举 | `status: str` | `status: Literal["paid", "unpaid"]` |
| 返回值给模型看，不是给机器看 | 返回 `{"code":0,"data":{...}}` | 返回「北京 晴 25℃」 |
| 错误要**返回**而不是抛出 | `raise ValueError` 整条链崩 | `return "查询失败：城市不存在，请确认城市名"` |
| 工具数量 5~10 个 | 塞 50 个工具 | 分领域拆成多个 Agent，或用路由先分类 |

**为什么要限制工具数量？** 工具定义全部塞进 prompt，50 个工具 = 几千 token 的 schema + 模型选择困难，准确率断崖下跌。

---

## 十一、Agent

### 11.1 Agent 与 Chain 的本质区别

| | Chain | Agent |
| --- | --- | --- |
| 执行路径 | **写死的**（A→B→C） | **模型动态决定**，步数不固定 |
| 决定权 | 开发者 | 模型 |
| 可预测性 | 高 | 低 |
| 成本 | 低（固定次数调用） | 高（可能多轮循环） |
| 适用 | 流程确定的场景（RAG 问答、翻译、抽取） | 需要选工具、多步推理（查订单→查物流→算退款） |

**一句话**：能用 Chain 解决就别上 Agent。Agent 是「不知道要几步」时的兜底，不是高级版的 Chain。

### 11.2 `create_tool_calling_agent`（推荐）

```python
from langchain.agents import create_tool_calling_agent, AgentExecutor

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个助手。能算数就用 calc，能查天气就用 get_weather，不要瞎猜。"),
    ("human", "{input}"),
    MessagesPlaceholder("agent_scratchpad"),   # 中间步骤（工具调用记录）由框架填
])

agent = create_tool_calling_agent(model, [get_weather, calc], prompt)
executor = AgentExecutor(
    agent=agent,
    tools=[get_weather, calc],
    verbose=True,             # 打印思考过程，调试必备
    max_iterations=5,         # 防止无限循环
    max_execution_time=30,    # 防止跑飞
    handle_parsing_errors=True,
    return_intermediate_steps=True,
)

result = executor.invoke({"input": "北京天气怎么样？如果 25 度，乘以 2 是多少？"})
print(result["output"])
```

### 11.3 AgentExecutor 循环原理（必须画出来）

```
        ┌──────────────────────────────────────────┐
        │                                          │
        ▼                                          │
   ┌─────────┐   有 tool_calls    ┌─────────┐     │
   │  LLM    │ ────────────────▶ │ 执行工具 │     │
   │ (思考)   │                   │ (行动)   │     │
   └────┬────┘                   └────┬────┘     │
        │ 无 tool_calls                │ 结果      │
        │                        ┌─────▼─────┐    │
        │                        │ 观察结果   │────┘
        │                        │ 追加进上下文│
        ▼                        └───────────┘
   ┌─────────┐
   │ 最终答案 │
   └─────────┘
```

这就是 **ReAct 循环**：**Thought（想）→ Action（调工具）→ Observation（看结果）→ 再 Thought**，直到模型不再要求调工具为止。

### 11.4 ReAct 提示词思路

ReAct 的核心是教模型按固定格式输出：

```
你可以使用以下工具：
{tools}

按以下格式回答：
Question: 用户的问题
Thought: 我该想什么
Action: 工具名[输入]
Observation: 工具返回的结果
...（重复 Thought/Action/Observation）
Thought: 我知道答案了
Final Answer: 最终回答
```

`create_react_agent`（**纯文本版，靠正则解析 Action**，与 tool-calling 版是两套东西）就是把这套模板固化。它不依赖模型的 function calling 能力，任何模型都能用，但**解析脆弱、容易格式乱**。

> 版本提醒：`langchain.agents.create_react_agent` 与 `langgraph.prebuilt.create_react_agent` 同名不同物，新版官方更推 LangGraph 版本。**实际使用前以当前版本官方文档为准**，别照抄旧教程。

### 11.5 什么时候该上 Agent

✅ 该上：需要多步工具调用、需要根据结果决定下一步、开放式任务。
❌ 不该上：单轮问答、固定流程、RAG 检索（一条 LCEL 链就够）。

---

## 十二、Callbacks 与可观测性

### 12.1 Callbacks 是什么

横切机制：链上每个 Runnable 开始/结束/出错/产生 token 时都会回调。用来做**日志、耗时统计、token 计费、流式转 WebSocket**。

```python
from langchain_core.callbacks import BaseCallbackHandler

class TimerHandler(BaseCallbackHandler):
    def on_llm_start(self, serialized, prompts, **kwargs):
        import time; self.t0 = time.time()

    def on_llm_end(self, response, **kwargs):
        import time
        print(f"[LLM] 耗时 {time.time() - self.t0:.2f}s")

model.invoke("你好", config={"callbacks": [TimerHandler()]})
```

### 12.2 token 统计（两种方式）

```python
# 方式一：AIMessage 自带 usage_metadata（langchain-core 较新版本）
resp = model.invoke("你好")
print(resp.usage_metadata)
# {'input_tokens': 8, 'output_tokens': 12, 'total_tokens': 20}

# 方式二：OpenAI 专用回调（老版本 API，以当前版本官方文档为准）
from langchain_community.callbacks.manager import get_openai_callback
with get_openai_callback() as cb:
    model.invoke("你好")
    print(cb.total_tokens, cb.total_cost)
```

### 12.3 LangSmith 追踪（生产必备）

```bash
export LANGCHAIN_TRACING_V2=true
export LANGCHAIN_API_KEY=lsv2_xxx
export LANGCHAIN_PROJECT=my-rag-app
```

配好环境变量后**代码一行不改**，所有链的每一步（prompt 原文、模型输出、工具入参、耗时、token）都会上传到 LangSmith，能在网页上逐节点回放。

**为什么重要**：RAG 出问题时你根本不知道是「检索没召回到」还是「召回到了模型没用」还是「prompt 写坏了」。LangSmith 把每一层拆开给你看。自建替代品：Langfuse（开源，可私有部署）。

### 12.4 本地调试三板斧

| 手段 | 用法 |
| --- | --- |
| `chain.get_graph().print_ascii()` | 看链的结构对不对 |
| `AgentExecutor(verbose=True)` | 看 Agent 每次思考/调工具 |
| `langchain.debug = True` | 全局打印所有内部事件 |

---

## 十三、完整实战：本地 PDF 知识库问答 Bot

需求：扫描 `./pdfs` 下所有 PDF → 切片入库 → 带引用流式回答 → 多轮可追问。

```python
"""pdf_qa.py —— 本地 PDF 知识库问答（索引一次，之后直接问）"""
import os
from pathlib import Path

from langchain_community.document_loaders import PyPDFDirectoryLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

DB_DIR = "./chroma_db"
PDF_DIR = "./pdfs"
MODEL = "gpt-4o-mini"          # 以当前版本官方文档为准
EMBED = "text-embedding-3-small"

# ---------- 1. 索引（已建过就跳过） ----------
def build_index() -> Chroma:
    embeddings = OpenAIEmbeddings(model=EMBED)
    if Path(DB_DIR).exists():
        return Chroma(persist_directory=DB_DIR, embedding_function=embeddings)

    docs = PyPDFDirectoryLoader(PDF_DIR).load()          # 每页一个 Document，metadata 带 source/page
    if not docs:
        raise SystemExit(f"{PDF_DIR} 下没有可加载的 PDF")

    splitter = RecursiveCharacterTextSplitter(
        chunk_size=800, chunk_overlap=100,
        separators=["\n\n", "\n", "。", "！", "？", "；", " ", ""],
    )
    chunks = splitter.split_documents(docs)
    # 页码从 0 开始，转成人类可读的 1 起
    for c in chunks:
        if "page" in c.metadata:
            c.metadata["page"] = int(c.metadata["page"]) + 1
    print(f"加载 {len(docs)} 页 → 切成 {len(chunks)} 片")
    return Chroma.from_documents(chunks, embeddings, persist_directory=DB_DIR)

vectorstore = build_index()
retriever = vectorstore.as_retriever(search_type="mmr",
                                     search_kwargs={"k": 4, "fetch_k": 20})

# ---------- 2. 组装 RAG 链 ----------
def format_docs(docs):
    blocks = []
    for i, d in enumerate(docs, 1):
        src = os.path.basename(d.metadata.get("source", "?"))
        page = d.metadata.get("page", "?")
        blocks.append(f"[{i}] {d.page_content}\n(来源: {src} 第{page}页)")
    return "\n\n".join(blocks)

prompt = ChatPromptTemplate.from_messages([
    ("system",
     "你是文档问答助手。只依据【资料】回答；资料没有就回答「资料中未提及」，禁止编造。\n"
     "回答末尾用 [编号] 标注引用，例如 [1][3]。\n\n【资料】\n{context}"),
    MessagesPlaceholder("history"),
    ("human", "{question}"),
])

model = ChatOpenAI(model=MODEL, temperature=0)

chain = (
    RunnablePassthrough.assign(context=lambda x: format_docs(retriever.invoke(x["question"])))
    | prompt
    | model
    | StrOutputParser()
)

# ---------- 3. 多轮会话 ----------
_sessions: dict[str, InMemoryChatMessageHistory] = {}
def get_history(sid: str):
    return _sessions.setdefault(sid, InMemoryChatMessageHistory())

chat = RunnableWithMessageHistory(
    chain, get_history,
    input_messages_key="question",
    history_messages_key="history",
)

# ---------- 4. 流式主循环 ----------
def ask(question: str, session_id: str = "cli"):
    cfg = {"configurable": {"session_id": session_id}}
    print("答：", end="", flush=True)
    for token in chat.stream({"question": question}, config=cfg):
        print(token, end="", flush=True)
    print()

    # 引用溯源：把本轮命中的片段来源也打出来
    for d in retriever.invoke(question)[:3]:
        print(f"  · {os.path.basename(d.metadata.get('source','?'))} "
              f"第 {d.metadata.get('page','?')} 页")

if __name__ == "__main__":
    print("PDF 知识库问答，输入 q 退出")
    while (q := input("\n问：").strip()) not in {"q", "quit", "exit"}:
        if q:
            ask(q)
```

**这条链的每一环都在用本文前面讲的东西**：

| 环节 | 用到的知识点 |
| --- | --- |
| `PyPDFDirectoryLoader` + `RecursiveCharacterTextSplitter` | 第 7 章索引阶段 |
| `OpenAIEmbeddings` + `Chroma` | 第 7、8 章 |
| `as_retriever(search_type="mmr")` | 第 7.5 检索策略 |
| `RunnablePassthrough.assign` + `format_docs` | 第 5.5 LCEL |
| `MessagesPlaceholder("history")` | 第 4.3 |
| `RunnableWithMessageHistory` + `session_id` | 第 9 章 |
| `StrOutputParser` + `stream` | 第 6、5 章 |
| 引用编号 + metadata 回传 | 第 7.6 |

**上线前至少要补的三件事**（本文故意没写，属于生产加固）：① 把 `InMemoryChatMessageHistory` 换成 Redis/DB 持久化；② 加历史裁剪防 token 超限（第 9.4）；③ 加 rerank 提升精度（第 7.5）。

---

## 十四、常见坑（真实踩过的）

| 坑 | 现象 | 原因 | 修复 |
| --- | --- | --- | --- |
| `chunk_size` 太大 | 检索到 1 片，但答案藏在另一片里；token 暴涨 | 一片塞了多个主题，向量被"平均"成四不像 | 降到 600~800，按语义分隔符切 |
| `chunk_size` 太小 | 召回一堆碎片，模型拼不出答案 | 语义单元被切断 | 加大 + 提高 overlap；FAQ 类直接按问答对切 |
| embedding 维度不一致 | 报 `dimension mismatch` / 检索结果随机 | 建索引和查询用了不同模型/不同版本 | 固定模型版本，换模型必须全量重建 |
| 检索召回差 | 明明文档里有，模型说"未提及" | 纯向量检索对专有名词/编号不敏感 | 加 MMR、MultiQuery、混合检索、rerank |
| token 超限 | `context_length_exceeded` | 历史 + 检索资料 + prompt 撑爆窗口 | 裁剪历史、减少 k、压缩 context、换长上下文模型 |
| **context 淹没**（lost in the middle） | 资料明明给了，模型答错/忽略 | 关键信息放在长 context 中间，模型注意力衰减 | 少而精（k=3~4 + rerank），关键信息放开头或结尾 |
| Agent 无限循环 | 一直调同一个工具，`max_iterations` 才停 | 工具返回信息不足以让模型判断完成 | 设 `max_iterations`、优化工具返回值、prompt 明确终止条件 |
| 版本升级 API 报错 | `ImportError` / `module has no attribute` | 0.0→0.1→0.3 大改：`langchain.llms` 拆包、`LLMChain` 废弃、memory 废弃 | 锁版本；按官方 migration guide 改；旧教程代码不可直接跑 |
| `base_url` 写全路径 | 404 | 写了 `/v1/chat/completions` | 只写到 `/v1` |
| `ToolMessage` 漏 id | `tool_call_id not found` | 并发工具调用时结果对不上请求 | 严格用 `call["id"]` 回填 |
| 忘了 `persist_directory` | 重启后向量库空了 | Chroma 默认内存模式 | 传 `persist_directory`；老版本还需 `persist()`（新版自动） |
| 每次都重建索引 | 启动慢、烧钱 | 启动时无条件 `from_documents` | 判断目录已存在就 `Chroma(persist_directory=...)` 直接加载 |

**版本迁移速查（0.0.x → 0.3.x）**：

| 旧写法 | 新写法 |
| --- | --- |
| `from langchain.chat_models import ChatOpenAI` | `from langchain_openai import ChatOpenAI` |
| `from langchain.llms import OpenAI` | `from langchain_openai import OpenAI`（补全模型已基本淘汰） |
| `LLMChain(llm=..., prompt=...)` | `prompt \| model \| parser`（LCEL） |
| `ConversationBufferMemory` | `RunnableWithMessageHistory` |
| `initialize_agent(...)` | `create_tool_calling_agent` + `AgentExecutor`，或直接用 LangGraph |
| `from langchain.vectorstores import Chroma` | `from langchain_chroma import Chroma` |

---

## 十五、与相近技术对比

### 15.1 LangChain vs LlamaIndex vs Spring AI vs 裸调 SDK

| 维度 | LangChain | LlamaIndex | Spring AI | 裸调 SDK |
| --- | --- | --- | --- | --- |
| 语言 | Python / JS | Python / TS | Java / Spring | 各语言官方 SDK |
| 强项 | **编排 + 生态最广**、Agent、工具集成多 | **RAG / 索引**最深（各种索引、查询引擎、Node 体系） | 与 Spring 生态无缝，企业 Java 项目首选 | 零依赖、完全可控、无抽象税 |
| 弱项 | 抽象层厚、版本变动快、调试要绕一层 | 编排/Agent 不如 LangChain 灵活 | RAG 高级特性少、社区小 | 什么都要自己写（切分/向量/工具协议/流式） |
| 学习成本 | 中（抽象多） | 中高（概念多） | 低（会 Spring 就会） | 低但工作量大 |
| 适合 | 快速搭 LLM 应用、PoC 到生产 | 文档密集型 RAG、复杂检索 | Java 后端团队接入大模型 | 简单场景、极致性能与可控性 |
| 生产建议 | 简单场景杀鸡用牛刀，注意锁版本 | 复杂 RAG 首选 | Java 团队默认 | 接口简单、需求稳定时反而最优 |

**怎么选（务实版）**：
- 就一个「调模型 + 一个 prompt」，**裸调 SDK** 最省事，几百行搞定，还没有升级噩梦；
- 要 RAG + 工具 + 多轮 → LangChain；
- RAG 特别重（多层索引、路由、复杂查询） → LlamaIndex，或者两者混用（LlamaIndex 做检索，LangChain 做编排）；
- Java 团队 → Spring AI，别硬上 Python。

### 15.2 LangChain vs LangGraph（什么时候该换）

| 维度 | LangChain | LangGraph |
| --- | --- | --- |
| 模型 | **链式（DAG）**：单向流动，不回头 | **图（有环）**：节点 + 边 + 状态 |
| 控制流 | 线性/并行，无循环 | 支持循环、条件分支、人工介入（human-in-the-loop） |
| 状态管理 | 靠 dict 传递 | 显式 `State` + checkpoint 持久化，可断点续跑 |
| 多智能体 | 别扭（要自己套） | **原生**（supervisor / swarm / 子图） |
| 调试 | `print_ascii` | 可视化图 + 时间旅行（回到任意历史状态） |
| 适合 | RAG、单步摘取、线性流程 | 长任务 Agent、审批流、多 Agent 协作、需要人工确认 |

**换 LangGraph 的信号**（出现任意两条就该换）：
1. 需要**循环**：Agent 试错、自我反思、多轮工具直到满足条件；
2. 需要**人工审批**：中间停下来等人确认再继续；
3. 需要**状态持久化**：任务跑一半崩了要能续；
4. 需要**多智能体**：主管分配任务、多个专家协作；
5. 你的 LangChain 链开始出现一堆 `if/while` 和全局变量。

反之，一条 LCEL 链能跑通的，**别为了用 LangGraph 而用**。

---

## 十六、面试必答清单

1. **LangChain 解决什么问题？** —— 统一模型接口、上下文管理、工具调用协议、检索管线、可观测性；本质是 Runnable 抽象 + 乐高式组合。
2. **六个核心模块分别是什么？** Model I/O、Retrieval、Chains、Memory、Agents、Callbacks。
3. **`invoke` / `batch` / `stream` / `ainvoke` 区别？** 同步单条 / 批量并发 / 流式迭代 / 异步单条；LCEL 链自动全部具备。
4. **LCEL 的 `|` 原理？** 所有组件实现 `Runnable` 协议，`|` 生成 `RunnableSequence`，前者输出即后者输入；统一获得异步、流式、批量、回调。
5. **`RunnableParallel` / `RunnablePassthrough` / `RunnableLambda` / `assign` 区别？** 并行合并 / 原样透传 / 函数包装 / 在输入上追加字段。
6. **为什么要 Parser？** 提取 `content` + 校验格式，避免脏数据流入下游。
7. **`with_structured_output` 和 `PydanticOutputParser` 区别？** 前者走原生 function calling/json mode，更可靠；后者靠 prompt 指令 + 事后解析，兼容任何模型。
8. **RAG 的两个阶段？** 索引（Loader→Splitter→Embedding→VectorStore，离线一次）与检索（查向量→拼 prompt→生成→溯源，在线每次）。
9. **`chunk_size` / `chunk_overlap` 怎么定？** 按语义单元定，FAQ 200~400、技术文档 600~1000，overlap 取 size 的 10%~20%。
10. **向量库怎么选？** 原型 Chroma；有 PG 用 PGVector；亿级 Milvus；生产性价比 Qdrant；FAISS 是索引库非数据库。
11. **检索召回差怎么优化？** MMR 增多样性、MultiQuery 扩展问法、混合检索补专名、rerank 精排、调 chunk 与 k。
12. **多轮会话怎么实现？** `RunnableWithMessageHistory` + `MessagesPlaceholder("history")` + `session_id` 隔离；旧 `ConversationBufferMemory` 已废弃。
13. **历史太长怎么办？** 滑动窗口 / LLM 摘要 / 向量化召回 / 近期原文+远期摘要混合。
14. **Agent 和 Chain 区别？** Chain 路径写死、成本可控；Agent 由模型动态决定步骤与工具，灵活但不可预测、成本高。
15. **AgentExecutor 循环原理？** Thought → Action（tool_calls）→ Observation（ToolMessage 回填）→ 再 Thought，直到无 tool_calls；必须设 `max_iterations`。
16. **Function Calling 的完整消息流转？** AIMessage(tool_calls) → 执行 → ToolMessage(tool_call_id 对应) → 再请求模型。
17. **工具设计要点？** 描述写清何时用、参数扁平可枚举、返回自然语言、错误返回不抛异常、工具数控制在 5~10。
18. **为什么要 LangSmith？** RAG 出错时无法定位是检索、prompt 还是模型的问题，全链路追踪逐节点回放。
19. **LangChain 和 LlamaIndex 怎么选？** 通用编排 Agent 选 LangChain，重 RAG 选 LlamaIndex，可混用。
20. **什么时候换 LangGraph？** 需要循环、人工审批、状态持久化、多智能体时。

---

## 十七、核心 API 速查表

```python
# ===== 模型 =====
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
model = ChatOpenAI(model=..., api_key=..., base_url=..., temperature=0)
model.invoke(x) / .batch([...]) / .stream(x) / await .ainvoke(x)
model.with_structured_output(PydanticModel)
model.bind_tools([tool1, tool2])

# ===== 消息 =====
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage, ToolMessage

# ===== Prompt =====
from langchain_core.prompts import (
    PromptTemplate, ChatPromptTemplate, MessagesPlaceholder,
    FewShotPromptTemplate,
)
ChatPromptTemplate.from_messages([...]) / .from_template("...")
prompt.partial(k=v)          # 固定部分变量
prompt.invoke({...})         # 渲染成 PromptValue

# ===== LCEL =====
from langchain_core.runnables import (
    RunnableParallel, RunnablePassthrough, RunnableLambda,
)
chain = prompt | model | parser
RunnablePassthrough.assign(k=fn)      # 追加字段
chain.get_graph().print_ascii()

# ===== Parser =====
from langchain_core.output_parsers import (
    StrOutputParser, JsonOutputParser, PydanticOutputParser,
)
PydanticOutputParser(pydantic_object=M).get_format_instructions()

# ===== 文档 / 切片 =====
from langchain_community.document_loaders import (
    TextLoader, PyPDFLoader, PyPDFDirectoryLoader, UnstructuredFileLoader,
)
from langchain_text_splitters import RecursiveCharacterTextSplitter
RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=100).split_documents(docs)

# ===== 向量库 =====
from langchain_chroma import Chroma                 # 新版专用包
from langchain_community.vectorstores import FAISS
Chroma.from_documents(docs, embeddings, persist_directory="./db")
Chroma(persist_directory="./db", embedding_function=embeddings)
vs.as_retriever(search_type="mmr", search_kwargs={"k":4,"fetch_k":20})
vs.similarity_search(q, k=4) / .similarity_search_with_score(q, k=4)

# ===== 会话记忆 =====
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
RunnableWithMessageHistory(chain, get_history,
    input_messages_key="question", history_messages_key="history")
invoke(..., config={"configurable": {"session_id": "..."}})

# ===== 工具 / Agent =====
from langchain_core.tools import tool
from langchain.agents import create_tool_calling_agent, AgentExecutor
@tool
def f(x: str) -> str:
    """说明何时使用以及参数含义"""
AgentExecutor(agent=..., tools=[...], verbose=True, max_iterations=5)

# ===== 可观测 =====
resp.usage_metadata            # token 统计
# env: LANGCHAIN_TRACING_V2 / LANGCHAIN_API_KEY / LANGCHAIN_PROJECT
langchain.debug = True         # 全局调试
```

---

## 十八、一页纸总结

```
痛点           →  LangChain 的答案
─────────────────────────────────────────────
换模型要改代码  →  ChatModel 统一接口 + 各 provider 包
上下文自己拼    →  ChatPromptTemplate + MessagesPlaceholder
多轮记不住      →  RunnableWithMessageHistory + session_id
工具协议复杂    →  @tool + bind_tools + ToolMessage
检索要自己写    →  Loader/Splitter/Embedding/VectorStore/Retriever
步骤串不起来    →  LCEL 管道符（自动同步/异步/流式/批量）
出了幻觉查不到  →  Callbacks + LangSmith
流程要循环/审批  →  换 LangGraph
```

**最后一句话**：LangChain 的价值在「统一抽象 + 组合能力」，不在「它替你实现了什么」。理解 `Runnable` 协议，整篇文档就通了；不理解它，就只是在背 API。
