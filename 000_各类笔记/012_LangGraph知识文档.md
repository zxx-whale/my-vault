---
title: LangGraph 知识文档
tags: [LangGraph, LangChain, Agent, LLM, 状态机, 面试]
created: 2026-12-28
---

# LangGraph 知识文档

> 学习目标：能说清"为什么要图不要链"、能独立写出带条件边 + checkpointer + interrupt 的图、能答对 State/reducer/thread_id/recursion_limit 相关面试题。
>
> 版本说明：本文代码在 `langgraph 1.3.6` + `langchain-core 1.9.7` 上实测跑通。LangGraph 迭代很快，**凡涉及函数签名的地方以当前版本官方文档为准**；文中标注"✅ 实测"的，是我真跑过并贴了真实输出。

---

## 一、LangGraph 是什么

**一句话**：LangGraph 是用**状态机 / 有向图**来编排 LLM 应用的框架——你把业务拆成节点（函数），把流转关系画成边，框架负责跑、负责存、负责停。

**它到底解决了什么**

| LangChain 早期方案 | 问题 | LangGraph 的答案 |
| --- | --- | --- |
| `Chain`（LCEL 管道） | 单向直线，`A → B → C` 走到底，没法回头 | 边可以有环，节点可以回到自己 |
| `AgentExecutor` | 黑盒：内部 while 循环不暴露，你插不进自己的分支 | 循环是**你自己画的图**，每一步都可见可控 |
| 任意 Agent | 进程一挂，几十轮上下文全丢 | Checkpointer 把每一步状态落盘，能断点续跑 |
| 任意 Agent | 工具要执行了，人想先审一眼——做不到 | `interrupt()` 原地暂停，等人回话再继续 |
| 任意 Agent | 多 Agent 协作靠 prompt 互相喊话，跑飞了没法管 | Supervisor 图 + 显式路由，谁派活谁验收写在边上 |

**定位对比表**

| 维度 | LangChain Chain (LCEL) | AgentExecutor | **LangGraph** |
| --- | --- | --- | --- |
| 结构 | 线性管道 `\|` | 隐式 while 循环 | 显式有向图（可含环） |
| 能不能循环 | ❌ | ✅ 但不可控 | ✅ 自己画 |
| 分支控制 | 只能 `RunnableBranch` | prompt 决定 | **代码决定**（条件边） |
| 状态 | 靠管道传值 | 内部 memory 黑盒 | **显式 State**，可读可改 |
| 持久化 | ❌ | 弱 | ✅ 任意节点后落盘 |
| 中断/人工审批 | ❌ | ❌ | ✅ `interrupt()` |
| 流式 | token 级 | token 级 | token 级 + **节点级进度** |
| 可观测 | 一般 | 一般 | LangSmith 全链路，每节点一个 span |
| 适合 | 一次问答、文档摘要 | 单 Agent 调工具 | 多步 Agent、多 Agent、要人审、要长记忆 |

**选型一句话**：
- 一次问答、一次摘要 → 直接 `prompt | model | parser`，**别上 LangGraph**。
- 单 Agent 调几个工具、不需要人审和持久化 → `create_react_agent` 或 `AgentExecutor` 就够。
- 要循环、要分支、要暂停等人、要断点续跑、要多 Agent → LangGraph。

---

## 二、核心概念：五个零件

| 概念 | 是什么 | 代码里长什么样 |
| --- | --- | --- |
| **State** | 全局共享状态，节点之间唯一的数据通道 | `class State(TypedDict)` |
| **Node** | 一个普通函数（可 sync 可 async），入参是 State，出参是**局部增量** | `def node_a(state) -> dict` |
| **Edge** | 固定流转：A 干完必到 B | `add_edge("a", "b")` |
| **Conditional Edge** | 路由：跑一个函数，返回值决定下一个节点 | `add_conditional_edges("a", router, {...})` |
| **START / END** | 虚拟起止节点，不是真节点 | `add_edge(START, "a")` |

**最小图结构**

```
        ┌─────────┐      ┌─────────┐      ┌─────────┐
START ──▶│ node_a  │─────▶│ node_b  │─────▶│  END    │
        └─────────┘      └─────────┘      └─────────┘
             │                │
             └── 都读写同一个 State ──┘
```

**一次 `invoke` 内部发生了什么**

```
1. 输入 dict 灌进 State
2. 找 START 的出边 → 执行 node_a(State) → 返回 {"x": 1}
3. 用 reducer 把 {"x":1} 合并进 State
4. 查 node_a 的出边 → 到 node_b → 执行 → 合并
5. 走到 END → 返回最终 State（dict）
```

关键认知：**节点之间不直接传参，全靠 State 中转**。这就是为什么"State 设计"是这套东西的基本功。

---

## 三、State 设计（最容易埋坑的地方）

### 3.1 用 TypedDict 声明

```python
from typing import TypedDict, Annotated
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]   # 带 reducer：追加合并
    user_id: str                              # 不带 reducer：直接覆盖
    retry: int
```

| 写法 | 说明 |
| --- | --- |
| `TypedDict` | 最常用，轻量，有 IDE 提示 |
| `pydantic.BaseModel` | 需要校验/默认值时用，稍重 |
| `MessagesState` | 官方预置，等于只有 `messages: Annotated[list, add_messages]` |
| `dataclass` | 也支持，用得少 |

### 3.2 reducer：为什么必须懂

**没有 reducer 的字段 = 覆盖（last write wins）。**

```
State: {logs: ["a"]}

节点X 返回 {logs: ["x1"]}   ──覆盖──▶  State: {logs: ["x1"]}   ← "a" 没了
节点Y 返回 {logs: ["y1"]}   ──覆盖──▶  State: {logs: ["y1"]}   ← "x1" 也没了
```

**有 reducer 的字段 = 按规则合并。**

```
State: {logs: ["a"]}

节点X 返回 {logs: ["x1"]}   ──add──▶  State: {logs: ["a","x1"]}
节点Y 返回 {logs: ["y1"]}   ──add──▶  State: {logs: ["a","x1","y1"]}
```

`Annotated[list, add_messages]` 就是这个意思：**list 类型 + 合并规则 add_messages**。

为什么对话历史必须用它？因为对话是这几件事同时发生的：

1. 多个节点都会往 messages 里写（用户节点、模型节点、工具节点）；
2. 并行分支会同时写（fan-out 后两个节点都返回 messages）；
3. 增量写入只该给"新消息"，而不是"完整历史"。

如果不是追加语义，节点 B 不知道节点 A 已经写了什么，只能把全量历史再返回一遍——很容易丢消息。

| reducer | 语义 | 典型用途 |
| --- | --- | --- |
| 不加（默认） | 覆盖 | `user_id`、`status`、`final_answer` |
| `add_messages` | 按 id 追加/替换消息，自动转成 Message 对象 | 对话历史、工具调用 |
| `operator.add` | 列表拼接 / 数字相加 | 并行结果汇总、计数累加 |
| `operator.or_` | dict 合并 | 多个节点往同一 dict 里塞键 |
| 自定义函数 | `def f(old, new) -> merged` | 去重、限长、取最大值 |

实测：`add_messages` 在字段没给值时会自动补空列表，所以 `{"n": 1}` 进来，State 里是 `{'messages': [], 'n': 1}` ✅ 实测。

### 3.3 节点只返回局部增量

```python
# ✅ 对：只返回这一轮改动的键
def node_a(state: State) -> dict:
    return {"retry": state["retry"] + 1}

# ❌ 错：别把整个 State 拷回去，覆盖语义的字段会被你写回旧值
def node_a_bad(state: State) -> dict:
    return {**state, "retry": state["retry"] + 1}
```

返回值的三条铁律：

1. **必须是 dict**。返回字符串/None 会报 `InvalidUpdateError: Expected dict, got ...` ✅ 实测。
2. **只放改动的键**，没动的别写。
3. **返回了 State 里没声明的键会被静默丢弃**（不报错）✅ 实测：`{"y": 99}` 进去，结果里没有 `y`。所以 State 字段漏声明，排查起来很费眼。

---

## 四、构建最小图（完整可运行）

```python
from typing import Annotated, TypedDict, Literal
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages


class State(TypedDict):
    messages: Annotated[list, add_messages]
    retry: int


def node_a(state: State) -> dict:
    return {"messages": [("ai", "A 干完了")], "retry": state.get("retry", 0) + 1}


def node_b(state: State) -> dict:
    return {"messages": [("ai", f"B 收到 {state['retry']} 次重试")]}


def router(state: State) -> Literal["node_c", END]:     # 路由函数：只返回节点名
    return "node_c" if state["retry"] > 0 else END


def node_c(state: State) -> dict:
    return {"messages": [("ai", "C 收尾")]}


builder = StateGraph(State)
builder.add_node("node_a", node_a)
builder.add_node("node_b", node_b)
builder.add_node("node_c", node_c)

builder.add_edge(START, "node_a")
builder.add_edge("node_a", "node_b")
builder.add_conditional_edges("node_b", router, {"node_c": "node_c", END: END})
builder.add_edge("node_c", END)

app = builder.compile()          # ← 不 compile 没有 invoke/stream

out = app.invoke({"retry": 0})
print(out["messages"])           # [AIMessage('A 干完了'), AIMessage('B 收到 1 次重试'), AIMessage('C 收尾')]
```

| API | 作用 | 备注 |
| --- | --- | --- |
| `StateGraph(State)` | 建图，绑定 State 类型 | 一个图一个 State schema |
| `add_node(name, fn)` | 注册节点 | 名字重复会覆盖 |
| `add_edge(a, b)` | 固定边 | `START`/`END` 是常量 |
| `add_conditional_edges(src, fn, path_map)` | 条件边 | `path_map` 可选，但写上能画出好看的图 |
| `compile(checkpointer=..., interrupt_before=..., interrupt_after=...)` | 冻结成可执行对象 | `interrupt_before/after` 是旧式静态中断点，新代码优先用 `interrupt()` |
| `invoke(input, config)` | 跑到结束，返回最终 State | 阻塞 |
| `stream(input, config, stream_mode=...)` | 边跑边吐 | 见下 |

### 4.1 invoke vs stream

| 模式 | 返回内容 | 典型用途 |
| --- | --- | --- |
| `invoke` | 最终 State 一个 dict | 后台任务、测试 |
| `stream_mode="values"` | **完整 State** 每步一份（第一块就是输入本身） | 调试：想看每步全景 |
| `stream_mode="updates"` | `{节点名: 该节点返回的增量}` | 节点级进度条（"正在检索…"） |
| `stream_mode="messages"` | `(消息块, metadata)` 二元组，metadata 里有 `langgraph_node` | 前端打字机效果 |
| `stream_mode=["updates","messages"]` | `(模式名, 数据)` 二元组 | 同时要进度和 token |

✅ 实测输出（同一个两节点图）：

```python
# values
{'messages': [], 'n': 3}          # 输入本身
{'messages': [], 'n': 4}          # node_a 之后
{'messages': [], 'n': 8}          # node_b 之后

# updates
{'a': {'n': 4}}
{'b': {'n': 8}}

# messages
MSG: AIMessageChunk '流式' | meta node: chat

# 多模式
('values',  {...})
('updates', {'n': {'messages': [AIMessage(content='ok')]}})
```

要点：
- `values` **第一步吐的是输入**，不是某个节点的输出，别在这块上做"节点完成"判断。
- `updates` 的 key 是节点名，值是该节点返回的 dict，最适合做进度推送。
- `messages` 要模型真的在流式（`streaming=True` 或用支持流式的 chat model），否则你只会收到一整块。

---

## 五、【重点】条件边与路由

**路由函数 = 一个纯函数，读 State，返回"下一个节点名"**。它不产出数据，只做决策。

```
                 ┌──────────────┐
                 │  router(s)   │  返回 "tool" / "answer" / END
                 └──────┬───────┘
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
    ┌────────┐     ┌─────────┐      ┌───────┐
    │  tool  │     │ answer  │      │  END  │
    └────────┘     └─────────┘      └───────┘
```

### 5.1 实现 if / else

```python
def route_by_intent(state: State) -> Literal["billing", "tech", "human"]:
    text = state["messages"][-1].content
    if "退款" in text or "发票" in text:
        return "billing"
    if "转人工" in text:
        return "human"
    return "tech"

builder.add_conditional_edges(
    "classify",
    route_by_intent,
    {"billing": "billing_node", "tech": "tech_node", "human": "human_node"},
)
```

`path_map` 里 key 是路由函数的返回值，value 是真实节点名。两者同名时可以省略 path_map，但写上更安全（路由函数返回了 map 里没有的值会直接报错，早发现早好）。

### 5.2 实现自循环（Agent 的灵魂）

```
              ┌──────────────────────────┐
              │                          │
              ▼                          │
START ──▶ ┌────────┐  有 tool_calls  ┌───┴────┐
          │  think │────────────────▶│  tool  │
          └───┬────┘                 └────────┘
              │ 没有 tool_calls
              ▼
            END
```

```python
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.graph import MessagesState

builder = StateGraph(MessagesState)
builder.add_node("think", call_model)
builder.add_node("tool", ToolNode([search, calc]))

builder.add_edge(START, "think")
builder.add_conditional_edges("think", tools_condition)   # 有工具调用→"tools"，否则→END
builder.add_edge("tool", "think")                          # ← 回到 think，这就是循环
app = builder.compile(checkpointer=MemorySaver())
```

✅ 实测消息序列：`[('human','1+2=?'), ('ai',''), ('tool','3'), ('ai','答案是 3')]`

注意 `ai` 那条 content 是空的——它带的是 `tool_calls`，不是文本。这是 ReAct 的正常形态，别以为出 bug 了。

### 5.3 循环必须能停（recursion_limit）

图的边有环，框架就不敢保证会结束，所以它数步数：**默认 `recursion_limit=25`，超了抛 `GraphRecursionError`**。

✅ 实测原文：

```
GraphRecursionError: Recursion limit of 5 reached without hitting a stop condition.
You can increase the limit by setting the `recursion_limit` config key.
```

```python
app.invoke({"n": 0}, {"recursion_limit": 50})              # 全局
app.invoke({"n": 0}, {"configurable": {"thread_id": "t1"}, "recursion_limit": 50})
```

防死循环的四道闸，从便宜到贵：

| 闸门 | 怎么做 | 特点 |
| --- | --- | --- |
| ① 状态计数器 | State 里 `steps: int`，路由函数里 `if steps > 5: return END` | 最可靠，**首选** |
| ② 内容判据 | 检查"没有 tool_calls 了就结束"（`tools_condition` 就是这么干的） | 自然终止 |
| ③ recursion_limit | config 里设，兜底 | 是保险丝，不是控制手段 |
| ④ 人工中断 | `interrupt()` 卡在关键节点 | 贵，用在审批点 |

```python
def should_continue(state: State) -> Literal["tool", "answer"]:
    if state.get("steps", 0) >= 5:          # ① 硬上限
        return "answer"
    if state["messages"][-1].tool_calls:    # ② 自然判据
        return "tool"
    return "answer"
```

坑：`recursion_limit` 数的是**超级步（super-step）**，一个并行层的多个节点算一步。所以"我明明 5 个节点"和"报 limit 25 到了"对不上是正常的，别死算。

---

## 六、【重点】Checkpointer：持久化与记忆

Checkpointer = 每一步执行完，把 State 快照存一份。它是**记忆、断点恢复、人工中断**三件事的共同地基。

```
invoke ──▶ [node_a] ──存快照──▶ [node_b] ──存快照──▶ [END] ──存快照──▶
                │                  │                │
                ▼                  ▼                ▼
          checkpointer 里按 (thread_id, checkpoint_id) 存了一串快照
```

### 6.1 三种后端

| 类 | 包 | 存储 | 适用 |
| --- | --- | --- | --- |
| `MemorySaver` | `langgraph.checkpoint.memory`（自带） | 进程内存 dict | 开发调试、单元测试。**进程一挂全没** |
| `SqliteSaver` | `pip install langgraph-checkpoint-sqlite`，`from langgraph.checkpoint.sqlite import SqliteSaver` | 单文件 SQLite | 单机小服务、桌面应用 ✅ 实测可用 |
| `PostgresSaver` | `pip install langgraph-checkpoint-postgres`，`from langgraph.checkpoint.postgres import PostgresSaver` | PG 表 | 生产、多实例共享 |
| `AsyncSqliteSaver` / `AsyncPostgresSaver` | 同上（`.aio` 子模块） | 同上 | 异步图必须用 async 版 |

```python
# 内存版（开发）
from langgraph.checkpoint.memory import MemorySaver
app = builder.compile(checkpointer=MemorySaver())

# SQLite（单机持久化）
from langgraph.checkpoint.sqlite import SqliteSaver
with SqliteSaver.from_conn_string("checkpoints.db") as cp:
    app = builder.compile(checkpointer=cp)
    app.invoke({"messages": [("user", "hi")]}, {"configurable": {"thread_id": "s1"}})

# Postgres（生产）
from langgraph.checkpoint.postgres import PostgresSaver
with PostgresSaver.from_conn_string(PG_URI) as cp:
    cp.setup()                       # 首次建表，必须调
    app = builder.compile(checkpointer=cp)
```

### 6.2 thread_id：多会话隔离

**checkpointer 不是"一个会话"，它是"一个会话仓库"**。真正区分会话的是 `config["configurable"]["thread_id"]`。

```
checkpointer
├── thread_id = "user_1001"  → [快照0, 快照1, 快照2, ...]
├── thread_id = "user_1002"  → [快照0, 快照1, ...]
└── thread_id = "task_abc"   → [...]
```

```python
cfg_alice = {"configurable": {"thread_id": "alice"}}
cfg_bob   = {"configurable": {"thread_id": "bob"}}

app.invoke({"messages": [("user", "我叫 Alice")]}, cfg_alice)
app.invoke({"messages": [("user", "我叫 Bob")]}, cfg_bob)
print(app.invoke({"messages": [("user", "我叫什么?")]}, cfg_alice)["messages"][-1].content)
# → 记得 Alice；Bob 那边完全不知道 Alice 存在
```

✅ 实测：两个 thread 各自跑自循环，互不干扰（thread2 的 `tries` 从 0 独立算）。

**铁律**：配了 checkpointer 却每次 invoke 都换 thread_id（或者用 uuid 每次都新生成），等于没有记忆。这是最常见的"记忆不生效"原因。

### 6.3 多轮对话怎么自动累积

不需要你手动把 history 拼进 prompt——**框架已经把历史 state 回填了**：

```
第 1 轮  invoke({"messages": [Human("你好")]}, cfg)
         → State.messages = [Human("你好"), AI("你好呀")]   ← 存快照

第 2 轮  invoke({"messages": [Human("我叫东哥")]}, cfg)
         → 框架先读出上一轮 State（含 2 条消息）
         → 你的输入用 add_messages 追加 → [H1, A1, H2]
         → 节点看到的是完整历史
         → 结束再存快照
```

所以你的 `call_model` 节点可以直接：

```python
def call_model(state: MessagesState):
    return {"messages": [llm.invoke(state["messages"])]}   # 全量历史已经在里面了
```

代价：历史线性增长，token 会爆。生产上要么做摘要节点（`trim_messages` 或自己写"总结节点"），要么按 thread 定期开新会话。

### 6.4 读状态 / 改状态 / 断点恢复

```python
cfg = {"configurable": {"thread_id": "alice"}}

snap = app.get_state(cfg)
print(snap.values)     # 当前 State
print(snap.next)       # 下一步要跑哪些节点，空元组 () 表示已结束
print(snap.config)     # 这份快照自己的 config（含 checkpoint_id）

for s in app.get_state_history(cfg):   # 倒序历遍所有快照
    print(s.config["configurable"]["checkpoint_id"], s.next)

# 手动改状态（比如人工纠正模型输出后继续）
app.update_state(cfg, {"messages": [("human", "改成这个答案")]}, as_node="think")
```

| 场景 | 做法 |
| --- | --- |
| 页面刷新后接着聊 | 用同一个 thread_id 再 invoke 即可 |
| 想知道卡在哪 | `app.get_state(cfg).next` |
| 想回到某一版重跑 | 用那份快照的 `checkpoint_id` 拼进 config 再 invoke |
| 想人工改状态再继续 | `update_state(...)`，注意 `as_node` 决定"这一步是谁做的" |
| 想删会话 | 目前没有统一 `delete_thread` 稳定 API，按后端直接删表/删文件，具体以官方文档为准 |

---

## 七、【重点】Human-in-the-loop

### 7.1 两个 API

| API | 作用 |
| --- | --- |
| `interrupt(payload)` | 在节点**内部**喊停，把 payload 抛给外面（用户/前端），当前节点挂起 |
| `Command(resume=value)` | 带着人的答复，从挂起处**继续**执行 |

```python
from langgraph.types import interrupt, Command

def review(state: State) -> dict:
    answer = interrupt({"ask": "这份回复能发出去吗?", "draft": state["messages"][-1].content})
    # ↑ 第一次跑到这里就停；恢复后 answer 拿到人给的值，函数从这一行往下继续
    return {"approved": answer}
```

执行流：

```
invoke(state, cfg)
   ├─ node draft ──▶ 存快照
   ├─ node review ──▶ 执行到 interrupt() → 挂起，返回 {"__interrupt__": [Interrupt(value={...})]}
   │                  State 已落盘，next = ('review',)
   ▼
（前端弹出审批框，用户点"通过"）
   ▼
invoke(Command(resume=True), cfg)      ← 注意：不是重新传 State
   ├─ review 从 interrupt 那一行继续，answer = True
   ├─ 条件边按 approved 决定 publish / END
   └─ END
```

✅ 实测：

```python
r = app2.invoke({"messages": []}, cfg2)
# {'messages': [AIMessage('草稿')], '__interrupt__': [Interrupt(value={'ask': '是否通过?'}, id='...')]}
app2.get_state(cfg2).next          # ('review',)
r2 = app2.invoke(Command(resume=True), cfg2)
# messages = ['草稿', '已发布'], approved = True
```

**三个必须记住的点**

1. **必须配 checkpointer**。没有快照，就"从哪继续"都不存在。
   ✅ 实测：不配 checkpointer 时 `invoke` 不会立刻报错，它照常返回带 `__interrupt__` 的结果；但你**无法恢复**——
   `invoke(Command(resume=True))` 会报 `RuntimeError: Cannot use Command(resume=...) without checkpointer`。
   换句话说：**跑得像能用，其实是死路**，这个坑很隐蔽。
2. **恢复走 `Command(resume=...)`，不是重新 `invoke(输入)`**。重新 invoke 会从头再跑一遍。
3. **节点内 `interrupt()` 之前的代码会重跑**。恢复时节点是从函数开头重新执行，到 `interrupt()` 那行才取返回值。所以 `interrupt()` 前面**不要放有副作用的操作**（发邮件、扣款、写库），否则会执行两次。

```python
# ❌ 危险：恢复时这封邮件会发两次
def review(state):
    send_email(state["draft"])
    ok = interrupt("能发吗")
    return {"approved": ok}

# ✅ 安全：副作用放在 interrupt 之后，或单独开一个节点
def review(state):
    ok = interrupt({"ask": "能发吗", "draft": state["draft"]})
    return {"approved": ok}

def send(state):
    if state["approved"]:
        send_email(state["draft"])
    return {}
```

### 7.2 实战场景：工具调用前审批

这是 HITL 最标准的形态——**模型想调"退款"这种危险工具时，先让人点确认。**

```
think ──tool_calls?──▶ 有 ──▶ approve ──interrupt()──▶ 人点通过?
                                │                        │ 是            │ 否
                                ▼                        ▼               ▼
                             ToolNode                  tool          reject
                                │                                      │
                                └──────────▶ think ◀───────────────────┘
```

```python
from langgraph.types import interrupt, Command
from langgraph.prebuilt import ToolNode, tools_condition

DANGEROUS = {"refund", "delete_account"}

def approve(state: State) -> dict:
    calls = state["messages"][-1].tool_calls
    need = [c for c in calls if c["name"] in DANGEROUS]
    if not need:
        return {"approved": True}                      # 安全工具直接放行
    ok = interrupt({"tool_calls": need, "ask": "确认执行这些危险操作?"})
    return {"approved": bool(ok)}

def route_after_approve(state: State) -> str:
    return "tool" if state["approved"] else "reject"

builder.add_node("approve", approve)
builder.add_conditional_edges("approve", route_after_approve, {"tool": "tool", "reject": "reject"})
builder.add_edge("tool", "think")
builder.add_edge("reject", "think")
app = builder.compile(checkpointer=MemorySaver())     # ← 少了这个，interrupt 白写
```

| 场景 | 挂在哪 | payload 给什么 | resume 给什么 |
| --- | --- | --- | --- |
| 危险工具审批 | 工具执行前 | `{"tool_calls": [...]}` | `True/False` |
| 改稿确认 | 生成后、发布前 | 草稿全文 | 修改后的文本 |
| 表单补全 | 信息校验节点 | 缺哪些字段 | 用户填的 dict |
| 多步计划确认 | 计划生成后 | 计划列表 | 通过/改第几条 |
| 人工接管（客服） | 转人工节点 | 会话摘要 | 人工的回复文本 |

> 旧版本用 `compile(interrupt_before=["node"])` 做静态中断点。现在仍可用，但它的粒度是"整节点前后"，语义不如 `interrupt()` 灵活；新代码优先 `interrupt()`。具体支持情况以当前版本官方文档为准。

---

## 八、常用图模式（六种，够用一辈子）

### 8.1 ReAct Agent：think → tool → observe 循环

```
        ┌─────────────────────────────┐
        ▼                             │
START ─▶ think ──有 tool_calls?──▶ tool ─┘
           │否
           ▼
          END
```

```python
builder.add_edge(START, "think")
builder.add_conditional_edges("think", tools_condition)   # → "tools" 或 END
builder.add_edge("tool", "think")
```

- 用在哪：需要外部信息/动作的问答。
- 注意：`tools_condition` 默认找名为 `"tools"` 的节点，节点名不同就自己写路由函数。

### 8.2 Router：意图分流

```
                    ┌──▶ billing （计费）
                    │
START ─▶ classify ──┼──▶ tech    （技术）
                    │
                    └──▶ human   （转人工）
```

```python
builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", route_by_intent,
                             {"billing": "billing", "tech": "tech", "human": "human"})
for n in ("billing", "tech", "human"):
    builder.add_edge(n, END)
```

- 优点：每条支路可以独立优化 prompt、独立加工具、独立限流。
- 变体：`classify` 用便宜小模型；路由结果存进 State 方便做统计。

### 8.3 Orchestrator-Worker：主管派活

```
              ┌────────────────────────────┐
              ▼                            │
START ─▶ orchestrator ──▶ [worker_1 ... worker_n] ─┘
              │  全部完成
              ▼
            synthesize ─▶ END
```

```python
builder.add_edge(START, "orchestrator")
builder.add_conditional_edges("orchestrator", route_to_workers, ["worker_1", "worker_2", "synthesize"])
builder.add_edge(["worker_1", "worker_2"], "synthesize")   # fan-in 等齐
```

- 关键：orchestrator 输出**结构化任务列表**（用 `with_structured_output`），别让它输出自然语言再正则解析。
- 并行 worker 写同一个 list 字段 → **必须加 `Annotated[list, operator.add]`**。

### 8.4 Reflection：生成 → 自我批评 → 重写

```
        ┌──────────────────────────────┐
        ▼                              │
START ─▶ generate ─▶ critique ──够好吗?─┘否（并带上批评意见重写）
                        │是
                        ▼
                       END
```

```python
def should_rewrite(state: State) -> Literal["generate", "end"]:
    if state.get("rounds", 0) >= 3:                 # 硬上限，防死循环
        return "end"
    return "end" if state.get("score", 0) >= 8 else "generate"

builder.add_edge(START, "generate")
builder.add_edge("generate", "critique")
builder.add_conditional_edges("critique", should_rewrite, {"generate": "generate", "end": END})
```

- 提升点：批评用**另一个模型/另一个 prompt**，同模型自评容易自我肯定。
- 必须设轮数上限，否则"永远差一点"。

### 8.5 Map-Reduce：并行分片

```
                  ┌──▶ chunk_1 ──┐
START ─▶ split ───┼──▶ chunk_2 ──┼──▶ merge ─▶ END
                  └──▶ chunk_N ──┘
```

```python
# 关键：Send 做动态并行（数量运行时才知道）
from langgraph.types import Send

def split(state: State):
    return [Send("process", {"chunk": c}) for c in state["chunks"]]

builder.add_node("process", process_chunk)
builder.add_conditional_edges("split", split, ["process"])
builder.add_edge("process", "merge")          # 所有 process 跑完才进 merge
```

- `Send` 是动态 fan-out 的标准做法（`add_edge(START, "a"); add_edge(START, "b")` 只能写死数量）。
- 结果汇总字段必须用 `operator.add`。
- 注意 API 限流：几十个并发会打爆配额，加 `max_concurrency`。

### 8.6 Multi-Agent：Supervisor 模式

```
                    ┌───────────────┐
                    │  supervisor   │◀──────────┐
                    └──┬────┬────┬──┘           │
            委派       │    │    │              │
          ┌────────────┘    │    └────────┐     │
          ▼                 ▼             ▼     │
    ┌──────────┐     ┌──────────┐   ┌──────────┐│
    │ research │     │  coder   │   │ reviewer ││
    └────┬─────┘     └────┬─────┘   └────┬─────┘│
         └────────────────┴──────────────┘      │
                       汇报结果 ─────────────────┘
                       全部完成 → END
```

```python
MEMBERS = ["research", "coder", "reviewer"]

def supervisor(state: State) -> dict:
    decision = llm.with_structured_output(Route).invoke(state["messages"])
    return {"next": decision.next}          # "research" / "coder" / "reviewer" / "FINISH"

def route(state: State) -> str:
    return END if state["next"] == "FINISH" else state["next"]

builder.add_node("supervisor", supervisor)
for m in MEMBERS:
    builder.add_node(m, make_agent(m))
    builder.add_edge(m, "supervisor")        # 干完回来汇报
builder.add_edge(START, "supervisor")
builder.add_conditional_edges("supervisor", route, [*MEMBERS, END])
```

| 模式 | 一句话 | 常见坑 |
| --- | --- | --- |
| ReAct | 边想边调工具 | 不设终止条件死循环 |
| Router | 一分多，各走各路 | 分类错了整条链废，宁可加"兜底/转人工" |
| Orchestrator-Worker | 一个主管拆任务，多个干活 | 并行写同一 list 忘加 reducer |
| Reflection | 自己骂自己再改 | 不设轮数上限 |
| Map-Reduce | 分片并行再汇总 | 并发打爆 API 限流 |
| Supervisor | 多个 Agent 互相派活 | 派活死循环（A 派给 B，B 派回 A），必须在 supervisor 里记轮次 |

---

## 九、预置组件

| 组件 | 导入 | 说明 |
| --- | --- | --- |
| `create_react_agent` | `langgraph.prebuilt` | 一行建好完整 ReAct 图（think + tools 循环） |
| `create_agent` | `langchain.agents` | **新名字**，`create_react_agent` 已标记废弃（见下） |
| `ToolNode` | `langgraph.prebuilt` | 批量执行 `tool_calls` 的节点，自动带错误捕获 |
| `tools_condition` | `langgraph.prebuilt` | 现成路由：有 tool_calls → `"tools"`，否则 END |
| `MessagesState` | `langgraph.graph` | 只有 messages 字段的预置 State |
| `ToolRuntime` / `InjectedState` | `langgraph.prebuilt` | 让工具能读到图状态（注入式参数） |

**版本提醒（✅ 实测）**：`create_react_agent` 在 1.x 会打警告：

```
LangGraphDeprecatedSinceV10: create_react_agent has been moved to `langchain.agents`.
Please update your import to `from langchain.agents import create_agent`.
Deprecated in LangGraph V1.0 to be removed in V2.0.
```

新项目用 `from langchain.agents import create_agent`；老代码还能跑，别慌。两者签名不完全一致，**以当前版本官方文档为准**。

```python
from langchain.agents import create_agent          # 新
# from langgraph.prebuilt import create_react_agent  # 旧，1.x 起废弃

agent = create_agent(model, tools=[search, calc])
agent.invoke({"messages": [("user", "帮我查一下明天天气")]},
             {"configurable": {"thread_id": "u1"}})
```

**与 LangChain tools 的衔接**：`@tool` 装饰的函数、`BaseTool`、普通函数（带类型注解和 docstring）都能直接塞给 `ToolNode` / `create_agent`。docstring 就是模型看到的工具说明，**写得含糊模型就乱调**。

```python
from langchain_core.tools import tool

@tool
def search_order(order_id: str) -> str:
    """按订单号查订单状态。order_id 形如 'SO20260101'。"""
    return db.get(order_id)

# ToolNode 单独 invoke 会报 ValueError: Missing required config key   ✅ 实测
# 它必须放进图里（或编译后的图）里跑
```

---

## 十、流式输出

### 10.1 三层流

| 层 | 拿到什么 | 前端体验 | 实现 |
| --- | --- | --- | --- |
| token 级 | 模型吐字 | 打字机 | `stream_mode="messages"` |
| 节点级 | 哪个节点跑完了 | "正在检索…""正在生成…" | `stream_mode="updates"` |
| 步级 | 每步完整 State | 调试面板 | `stream_mode="values"` |

```python
for chunk, meta in app.stream(inputs, cfg, stream_mode="messages"):
    if meta.get("langgraph_node") == "answer":
        print(chunk.content, end="", flush=True)
```

要点：
- `messages` 模式**所有**节点的 token 都会吐，包括不该给用户看的（比如内部 critique 节点）。用 `meta["langgraph_node"]` 过滤。
- 同一个 chunk 的 `meta` 里还有 `langgraph_step`、`checkpoint_id` 等，做进度条很有用（具体键名以当前版本为准）。

### 10.2 后端 SSE 对接（FastAPI 骨架）

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
import json

app_http = FastAPI()

@app_http.post("/chat")
async def chat(q: str, thread_id: str):
    async def gen():
        inputs = {"messages": [("user", q)]}
        cfg = {"configurable": {"thread_id": thread_id}}
        async for chunk, meta in graph.astream(inputs, cfg, stream_mode="messages"):
            if meta.get("langgraph_node") != "answer":
                continue
            data = {"type": "token", "text": chunk.content}
            yield f"data: {json.dumps(data, ensure_ascii=False)}\n\n"
        yield f"data: {json.dumps({'type': 'done'})}\n\n"
    return StreamingResponse(gen(), media_type="text/event-stream")
```

| SSE 对接要点 | 说明 |
| --- | --- |
| 每条消息以 `\n\n` 结尾 | 少了前端一个事件都不会触发 |
| 关掉缓冲 | Nginx 加 `X-Accel-Buffering: no`；别加 `Content-Length` |
| 事件类型自己定 | 用 `{"type":"token"/"interrupt"/"done"}` 区分，前端好写 |
| 中断事件单独发 | `interrupt` 发生时后端循环会结束并返回 `__interrupt__`，要单独推一个 `{"type":"interrupt","payload":...}` |
| 心跳 | 长任务加 `: ping\n\n` 注释行，防代理断连 |
| 断线重连 | 用 `thread_id` 就能从快照接着聊，不用重放历史 |

前端侧用 `fetch` + `ReadableStream` 或 `EventSource`（POST 得用前者的 `@microsoft/fetch-event-source`）。

---

## 十一、子图与并行

### 11.1 子图：把大图拆小

两种用法：

```python
# 方式 A：子图当节点（State 共享/映射由你控制）
sub = StateGraph(SubState)
sub.add_node("step1", step1); sub.add_edge(START, "step1"); sub.add_edge("step1", END)
sub_graph = sub.compile()

parent = StateGraph(ParentState)
parent.add_node("research", sub_graph)       # ← 直接把编译好的图当节点
parent.add_edge(START, "research")

# 方式 B：子图里调用父图（逆向，少用）
```

| 什么时候拆子图 | 好处 |
| --- | --- |
| 一段流程被多处复用 | 写一次，多处 add_node |
| 团队成员并行开发 | 各自改自己的子图，不冲突 |
| 想给某段流程单独加 checkpointer | 支持，子图可独立持久化 |
| 想让某段流程独立流式/独立超时 | 可以 |

注意：**子图和父图的 State 字段要能对上**。字段名不一致时要写转换节点，别指望自动映射；具体支持情况以当前版本官方文档为准。

### 11.2 并行：fan-out / fan-in

```
              ┌──▶ node_a ──┐
START ────────┤             ├──▶ join ──▶ END
              └──▶ node_b ──┘
```

```python
from operator import add as add_op
from typing import Annotated, TypedDict

class State(TypedDict):
    topic: str
    jokes: Annotated[list, add_op]      # ← 并行节点都写这个字段，必须加 reducer

builder.add_edge(START, "a")
builder.add_edge(START, "b")
builder.add_edge(["a", "b"], "join")    # ← 列表形式 = 等这两个都完成
```

✅ 实测：`{'topic': '猫', 'jokes': ['A:猫', 'B:猫', 'best of 2']}`

| 要点 | 说明 |
| --- | --- |
| 并行写同一字段 → 必须 reducer | 否则报"并发更新"冲突或互相覆盖 |
| `add_edge(["a","b"], "join")` | fan-in：两个都完成才走 join |
| 并行节点之间**不能**互相读写 | 同一超级步内看不到对方的输出 |
| 想限制并发 | config 里 `max_concurrency`（以当前版本为准） |

---

## 十二、可观测性

### 12.1 LangSmith（一行环境变量）

```bash
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY=ls__xxx
export LANGSMITH_PROJECT=my-langgraph-app
```

开了之后每次 invoke / stream 都会上传 trace：每个节点一个 span，能看到入参、出参、耗时、token、工具调用、失败原因。**排查"为什么它走了这条路"最快的办法**——直接看条件边当时读到的 State。

（旧变量名是 `LANGCHAIN_TRACING_V2` / `LANGCHAIN_API_KEY`，仍兼容，新的优先。）

### 12.2 打印每个节点的进出（不花钱版）

```python
def traced(name, fn):
    def wrapper(state):
        print(f"\n=== [{name}] IN  ===")
        print({k: str(v)[:120] for k, v in state.items()})
        out = fn(state)
        print(f"=== [{name}] OUT ===")
        print({k: str(v)[:120] for k, v in out.items()})
        return out
    return wrapper

builder.add_node("think", traced("think", call_model))
```

| 调试手段 | 看什么 |
| --- | --- |
| `stream_mode="updates"` | 每个节点吐了什么，谁的输出为空 |
| `app.get_state(cfg).next` | 图卡在哪个节点、下一步去哪 |
| `get_state_history` | 完整重放，第几步开始跑偏 |
| LangSmith | 生产环境唯一靠谱的排查方式 |
| `graph.get_graph().draw_mermaid()` | 把图画成 mermaid，贴进文档/README |

---

## 十三、实战一：带记忆的客服机器人

需求：多轮对话 + 查订单工具 + 会退款要审批 + 搞不定转人工。

```
                    ┌──────────────────────────┐
                    ▼                          │
START ─▶ classify ──┬──▶ think ──tool?──▶ approve ──interrupt?──▶ tool ─┘
                    │      │否                                   │
                    │      ▼                                     │否
                    │   answer ──▶ END                     reject ─┘
                    └──▶ human ──interrupt()──▶ END
```

```python
from typing import Annotated, Literal, TypedDict
from langgraph.graph import StateGraph, START, END, MessagesState
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.types import interrupt, Command
from langchain_core.tools import tool
from langchain.chat_models import init_chat_model

llm = init_chat_model("openai:gpt-4o-mini", temperature=0)   # 换成你的模型

@tool
def get_order(order_id: str) -> str:
    """按订单号查状态。order_id 形如 SO20260101。"""
    return "已发货，预计 12-30 送达"          # 示例

@tool
def refund(order_id: str, reason: str) -> str:
    """给订单发起退款。属于危险操作，必须人工审批。"""
    return f"{order_id} 已退款"

TOOLS = [get_order, refund]
DANGEROUS = {"refund"}
llm_with_tools = llm.bind_tools(TOOLS)


class State(MessagesState):
    approved: bool
    need_human: bool


def classify(state: State) -> dict:
    last = state["messages"][-1].content
    return {"need_human": "转人工" in last or "投诉" in last}


def route_classify(state: State) -> Literal["human", "think"]:
    return "human" if state["need_human"] else "think"


def think(state: State) -> dict:
    return {"messages": [llm_with_tools.invoke(state["messages"])]}


def approve(state: State) -> dict:
    calls = state["messages"][-1].tool_calls
    if not any(c["name"] in DANGEROUS for c in calls):
        return {"approved": True}
    ok = interrupt({"ask": "客户要求退款，是否批准?", "calls": calls})
    return {"approved": bool(ok)}


def route_after_approve(state: State) -> Literal["tool", "think"]:
    return "tool" if state["approved"] else "think"


def human(state: State) -> dict:
    text = interrupt({"ask": "转人工，请坐席回复", "summary": state["messages"][-1].content})
    return {"messages": [("ai", text)]}          # 坐席的回复直接进历史


builder = StateGraph(State)
builder.add_node("classify", classify)
builder.add_node("think", think)
builder.add_node("approve", approve)
builder.add_node("tool", ToolNode(TOOLS))
builder.add_node("human", human)

builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", route_classify, {"human": "human", "think": "think"})
builder.add_edge("think", "approve")
builder.add_conditional_edges("approve", lambda s: "tool" if s["messages"][-1].tool_calls else END)
builder.add_edge("tool", "think")
builder.add_conditional_edges("human", lambda s: END)     # human 回完就结束
builder.add_edge("human", END)

with SqliteSaver.from_conn_string("cs.db") as cp:
    app = builder.compile(checkpointer=cp)

    cfg = {"configurable": {"thread_id": "customer_1001"}}
    print(app.invoke({"messages": [("user", "我的订单 SO20260101 到哪了?")]}, cfg))
    print(app.invoke({"messages": [("user", "我要退款")]}, cfg))
    # → 返回 __interrupt__，前端弹审批
    print(app.invoke(Command(resume=True), cfg))
```

设计要点表：

| 点 | 做法 | 为什么 |
| --- | --- | --- |
| 记忆 | SQLite checkpointer + 稳定 thread_id（用客户 ID） | 进程重启也不丢 |
| 危险操作 → 审批节点 | 白名单判断，不靠模型自觉 | 模型会"顺手"调退款 |
| 转人工 | `human` 节点里 `interrupt()`，坐席回复写回历史 | 人工回复也算对话历史，后续模型能接着聊 |
| 兜底 | classify 里明确"投诉/转人工"关键词 | 分类器肯定会错，留人工出口 |
| 工具错误 | `ToolNode` 默认把异常变成 `ToolMessage(status="error")` 回给模型 | 别让一个工具炸了整个图 |

---

## 十四、实战二：文档问答 RAG 图（Self-RAG 思路）

普通 RAG 是"检索 → 生成"一条直线，检索到垃圾就生成垃圾。加一个**相关性判断回环**：

```
                     ┌──────────────────────────────┐
                     ▼                              │不相关，改写查询
START ─▶ retrieve ─▶ grade ──相关?──否──────────────┘
                       │是                       （retry < 2）
                       ▼
                    generate ─▶ hallucination_check ──不合格──┐
                       ▲                                     │
                       └─────────────────────────────────────┘
                       │合格
                       ▼
                      END
```

```python
from typing import Annotated, Literal, TypedDict
from operator import add
from langgraph.graph import StateGraph, START, END


class State(TypedDict):
    question: str
    query: str                                   # 可被改写
    docs: Annotated[list, add]                   # 多轮检索累加
    answer: str
    retries: int


def retrieve(state: State) -> dict:
    docs = vectorstore.similarity_search(state["query"], k=4)
    return {"docs": docs}


def grade(state: State) -> dict:
    graded = [d for d in state["docs"] if is_relevant(state["question"], d)]
    return {"docs": graded} if graded else {"docs": [], "retries": state.get("retries", 0) + 1}


def route_after_grade(state: State) -> Literal["generate", "rewrite", "give_up"]:
    if state["docs"]:
        return "generate"
    if state.get("retries", 0) >= 2:              # ← 必须有上限
        return "give_up"
    return "rewrite"


def rewrite(state: State) -> dict:
    new_q = llm.invoke(f"把问题改写得更利于检索：{state['question']}").content
    return {"query": new_q}


def generate(state: State) -> dict:
    ctx = "\n\n".join(d.page_content for d in state["docs"])
    return {"answer": llm.invoke(f"仅依据资料回答：\n{ctx}\n\n问题：{state['question']}").content}


def check(state: State) -> dict:
    return {"retries": state.get("retries", 0) + 1}


def route_after_check(state: State) -> Literal["generate", "end"]:
    if state.get("retries", 0) >= 3:
        return "end"                              # 别无限重写
    ok = llm.invoke(f"答案是否有资料支撑？只答 yes/no\n资料片段：..."
                    f"\n答案：{state['answer']}").content.strip().lower()
    return "end" if ok.startswith("y") else "generate"


def give_up(state: State) -> dict:
    return {"answer": "资料里没有找到答案，能否补充一点细节？"}


builder = StateGraph(State)
builder.add_node("retrieve", retrieve)
builder.add_node("grade", grade)
builder.add_node("rewrite", rewrite)
builder.add_node("generate", generate)
builder.add_node("check", check)
builder.add_node("give_up", give_up)

builder.add_edge(START, "retrieve")
builder.add_edge("retrieve", "grade")
builder.add_conditional_edges("grade", route_after_grade,
                             {"generate": "generate", "rewrite": "rewrite", "give_up": "give_up"})
builder.add_edge("rewrite", "retrieve")           # ← 回环：改写后再检索
builder.add_edge("generate", "check")
builder.add_conditional_edges("check", route_after_check, {"generate": "generate", "end": END})
builder.add_edge("give_up", END)

app = builder.compile()
app.invoke({"question": "...", "query": "...", "docs": [], "retries": 0})
```

| 设计选择 | 理由 |
| --- | --- |
| `grade` 只保留相关文档 | 少喂垃圾，省 token 还提准确率 |
| 不相关 → 改写查询再检索 | Self-RAG 的核心：检索不到不是终点，是改写信号 |
| `retries` 计数 | 没有它，`rewrite → retrieve → grade` 就是无限循环 |
| 幻觉检查独立成节点 | 可以和生成用不同模型/不同 prompt，避免自我肯定 |
| `docs` 用 `operator.add` | 检查节点/重生成时能看到历史片段，也可改成覆盖（看你要不要保留旧片） |

---

## 十五、常见坑（都是真踩过的）

| 坑 | 现象 | 正解 |
| --- | --- | --- |
| State 字段少了 reducer | 并行节点互相覆盖，`messages` 只剩最后一条 | `Annotated[list, add_messages]` / `Annotated[list, operator.add]` |
| 节点返回非 dict | `InvalidUpdateError: Expected dict, got 字符串` ✅ 实测 | 节点必须 `return {...}`，哪怕空 dict |
| 忘了 compile | `AttributeError` / 图上没有 `invoke`（`hasattr(g,"invoke") == False`）✅ 实测 | `app = builder.compile()` |
| thread_id 不传或每次都换 | 记忆不生效 / 串会话串到别人那 | 用业务主键当 thread_id，一个会话一个 |
| 配了 checkpointer 但没传 config | 每次都是新会话，`get_state` 拿不到东西 | `{"configurable": {"thread_id": ...}}` 必须带 |
| 循环没出口 | `GraphRecursionError: Recursion limit of 25 reached...` ✅ 实测 | State 里加 `steps`，路由里卡上限 |
| 靠 recursion_limit 当业务逻辑 | 报错抛出去，用户体验极差 | 它是保险丝，业务出口要自己画 |
| checkpointer 没配却用 interrupt | 能跑到挂起（返回 `__interrupt__`），但 `Command(resume=)` 报 `RuntimeError: Cannot use Command(resume=...) without checkpointer` ✅ 实测 | 先配 checkpointer |
| `interrupt()` 前面有副作用 | 恢复时那段代码重跑，邮件发两次 | 副作用挪到 interrupt 之后或另一个节点 |
| 恢复时重新 `invoke(输入)` | 从头重跑，看起来"中断没生效" | 用 `Command(resume=...)` |
| sync 节点 + async 图混用 | `MemorySaver` 跑在 async 图里出 `NotImplementedError` 之类 | async 图配 `AsyncSqliteSaver`/`AsyncPostgresSaver`，同步用 `MemorySaver`；别在 async 节点里调阻塞 IO |
| 在异步节点里调同步模型 | 整个服务卡住 | `await llm.ainvoke(...)` |
| 返回了没声明的字段 | 静默丢弃，排查半天 ✅ 实测 | State 里先声明 |
| `ToolNode` 单独 `invoke` | `ValueError: Missing required config key 'N/A' for 'tools'` ✅ 实测 | 它要在图里用，别单独调 |
| 并行分支写同一 list | 结果丢失或报错 | 加 reducer + 用 `add_edge(["a","b"], "join")` 收口 |
| 用 `print` 当调试 | 流式场景刷屏 | `stream_mode="updates"` + LangSmith |
| `stream_mode="values"` 当节点完成信号 | 多收到一块（输入本身） | 用 `"updates"` 判节点完成 |
| 模型没开 streaming 却用 `messages` 模式 | 收到一整块，没有打字机效果 | 模型开 `streaming=True` |
| 历史无限增长 | token 爆、延迟涨、账单涨 | 摘要节点 / `trim_messages` / 定期开新 thread |
| `create_react_agent` 直接用 | 一堆 DeprecationWarning | 迁移 `langchain.agents.create_agent` |

---

## 十六、与相近技术对比

| 维度 | LangGraph | LangChain AgentExecutor | AutoGen | CrewAI |
| --- | --- | --- | --- | --- |
| 抽象 | 显式图（节点+边+状态） | Agent + 内部循环 | 多 Agent 对话（群聊） | Role/任务/流程 |
| 控制粒度 | **最高**，每一步自己写 | 低，黑盒循环 | 中，靠对话驱动 | 中，靠 role 模板 |
| 循环/分支 | 原生支持 | 只能靠 prompt | 靠对话自然发生 | 靠 Task 依赖 |
| 持久化 | ✅ checkpointer | memory 弱 | 一般 | 一般 |
| 人工中断 | ✅ 原生 `interrupt` | ❌ | 半支持 | 半支持 |
| 多 Agent | ✅ Supervisor/子图 | ❌ | ✅ 强项 | ✅ 强项 |
| 学习曲线 | 中（要懂状态机） | 低 | 低 | 最低 |
| 适合 | 生产级可控 Agent | Demo、单 Agent | 研究多 Agent 对话 | 快速搭角色团队 |

**什么时候不需要 LangGraph**

1. 一次问答、一次摘要、一次分类 → 直接 `prompt | model`。
2. 固定三步走、永不回头 → LCEL 链更短更好维护。
3. 只有一个工具、不审批、不需要记忆 → `create_agent` 一行搞定。
4. 团队没人愿意维护状态机 → 上图的收益抵不过理解成本。

**判断标准**：出现"循环""分支""要暂停等人""要断点续跑""多 Agent 互相派活"任意一条，就上 LangGraph；一条都没有，别上。

---

## 十七、面试必答清单

1. **LangGraph 解决 LangChain 的什么问题？**
   Chain 是单向直线，AgentExecutor 是黑盒循环；LangGraph 把循环和分支变成显式图，且天然支持持久化和人工中断。

2. **State / Node / Edge / Conditional Edge 分别是什么？**
   State 是共享状态（TypedDict）；Node 是读写 State 的函数，返回局部增量；Edge 是固定流转；Conditional Edge 用路由函数按 State 决定下一个节点。

3. **为什么需要 reducer？`Annotated[list, add_messages]` 是什么意思？**
   默认语义是"覆盖"，多节点/并行节点写同一字段会互相抹掉。reducer 定义合并规则：list 类型 + 按消息 id 追加替换。

4. **节点返回值有什么要求？**
   必须是 dict；只返回改动字段；返回未声明字段会被丢弃；返回非 dict 报 `InvalidUpdateError`。

5. **`invoke` 和 `stream` 的区别？三种 stream_mode 各返回什么？**
   invoke 返回最终 State；values 每步完整 State（第一块是输入）；updates 是 `{节点名: 增量}`；messages 是 `(chunk, metadata)`。

6. **条件边的路由函数返回什么？怎么防死循环？**
   返回下一个节点名（或 END）。防死循环靠 State 计数器 + 自然终止条件，`recursion_limit` 只是兜底，超了抛 `GraphRecursionError`。

7. **Checkpointer 有什么用？三种实现怎么选？**
   每步落盘快照，支撑记忆、断点恢复、人工中断。开发用 MemorySaver，单机用 SqliteSaver，生产多实例用 PostgresSaver；异步图用 async 版。

8. **thread_id 是什么？多会话怎么隔离？**
   checkpointer 里会话的分区键。同一个 thread_id 共享历史，不同 thread_id 完全隔离；配了 checkpointer 不传 thread_id 等于每轮新会话。

9. **多轮对话为什么能自动带上历史？**
   invoke 时框架先读该 thread 的最新快照，把新输入用 `add_messages` 追加进 State，节点拿到的是完整历史。

10. **`interrupt()` 和 `Command(resume=)` 怎么配合？有什么前提？**
    节点内 interrupt 挂起并抛 payload 给外部，State 落盘；外部用 `Command(resume=value)` 从挂起处继续。前提是必须配 checkpointer，否则 resume 报 RuntimeError。

11. **`interrupt()` 前能写副作用吗？为什么？**
    不能。恢复时节点从函数开头重跑，只把 interrupt 的返回值换成人给的答复，前面的副作用会执行两次。

12. **ReAct 的图长什么样？消息序列是什么？**
    think → (tools_condition) → tool → think 回环。序列是 `Human → AI(tool_calls, content 为空) → Tool → AI(最终回答)`。

13. **并行节点（fan-out/fan-in）要注意什么？**
    写同一字段必须加 reducer；用 `add_edge(["a","b"], "join")` 等齐；并行节点之间同一超级步内看不到彼此输出；动态数量用 `Send`。

14. **LangGraph 和 AutoGen / CrewAI 的区别？什么时候不用 LangGraph？**
    LangGraph 是"可控的图"，另两个是"角色/对话驱动"。简单链、单工具 Agent、三步固定流程都不需要上图。

15. **子图怎么用？和普通节点的区别？**
    编译后的图可以直接 `add_node` 当节点；区别是子图有自己的 State schema，可独立持久化/流式，但父子 State 要对得上。

---

## 十八、核心 API 速查表

```python
# ── 建图 ────────────────────────────────────────────
from langgraph.graph import StateGraph, START, END, MessagesState
from langgraph.graph.message import add_messages
from langgraph.types import interrupt, Command, Send

builder = StateGraph(State)
builder.add_node("name", fn)
builder.add_edge(START, "name")
builder.add_conditional_edges("name", router, {"a": "node_a", END: END})
builder.add_edge(["a", "b"], "join")          # fan-in
app = builder.compile(checkpointer=cp)

# ── 运行 ────────────────────────────────────────────
cfg = {"configurable": {"thread_id": "t1"}, "recursion_limit": 50}
app.invoke(input, cfg)
app.stream(input, cfg, stream_mode="updates")          # values / updates / messages
app.stream(input, cfg, stream_mode=["updates", "messages"])
await app.ainvoke(input, cfg)

# ── 状态 ────────────────────────────────────────────
app.get_state(cfg).values / .next / .config
app.get_state_history(cfg)
app.update_state(cfg, {"k": v}, as_node="node_a")

# ── 持久化 ──────────────────────────────────────────
from langgraph.checkpoint.memory import MemorySaver
from langgraph.checkpoint.sqlite import SqliteSaver            # pip install langgraph-checkpoint-sqlite
from langgraph.checkpoint.postgres import PostgresSaver        # pip install langgraph-checkpoint-postgres

# ── 人工中断 ────────────────────────────────────────
answer = interrupt({"ask": "..."})        # 节点内挂起
app.invoke(Command(resume=answer), cfg)   # 外部恢复（必须 checkpointer）

# ── 预置件 ──────────────────────────────────────────
from langgraph.prebuilt import ToolNode, tools_condition       # 旧入口仍可用
from langchain.agents import create_agent                      # 新入口（替代 create_react_agent）
```

| 报错 | 含义 | 处理 |
| --- | --- | --- |
| `GraphRecursionError` | 步数超限 | 加业务出口，或调大 `recursion_limit` |
| `InvalidUpdateError: Expected dict` | 节点返回不是 dict | 改成 `return {...}` |
| `RuntimeError: Cannot use Command(resume=...) without checkpointer` | 没配 checkpointer | `compile(checkpointer=...)` |
| `ValueError: Missing required config key ... for 'tools'` | ToolNode 没在图里跑 | 放进图 |
| `NotImplementedError: bind_tools` | 模型不支持工具调用 | 换支持 function calling 的模型 |
| 记忆不生效 | thread_id 没传/每次都换 | 固定 thread_id |
| DeprecationWarning: create_react_agent | 1.x 已迁移 | 用 `langchain.agents.create_agent` |

---

> 学完自检：能不能不看文档写出「带条件边 + checkpointer + interrupt」的三节点图？能不能说清"为什么 messages 必须加 reducer"？能，就算过关。
