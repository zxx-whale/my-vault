---
title: Spring AI 知识文档
tags: [SpringAI, LLM, RAG, FunctionCalling, 面试, Java]
created: 2026-12-28
---

# Spring AI 知识文档

> 学习目标：说清 Spring AI 的定位与核心抽象、能按场景搭出 ChatClient / Tool Calling / RAG 三条主线、能答对「Spring AI vs LangChain4j」「RAG 召回优化」「Function Calling 原理」这类面试题。

> ⚠️ **版本提醒（全文通用）**：Spring AI 是较新的项目，API 在 **0.x（里程碑）→ 1.0（GA）** 之间有过**破坏性变更**（最典型：starter 命名、`ChatClient` 引入、`@Tool` 注解、包名调整）。本文以 **1.0.x** 为主线，凡涉及可能随版本变化的**类名、注解、配置键**，都会显式标注「**版本差异，以官方文档为准**」。**不要凭记忆照抄本文的任何签名上生产，落地前用官方文档 / IDE 补全核对。**

---

## 一、Spring AI 是什么

**Spring AI 是 Spring 官方推出的 AI 应用开发框架**，把「调用大模型 + 拼 Prompt + 挂工具 + 建知识库」这几件事，按 Spring 一贯的方式（**依赖注入 + 自动配置 + 面向接口**）封装起来。

一句话定位：**它是 Java 世界的「LLM 应用脚手架」，目标是让写 AI 应用像写普通 Spring 应用一样自然。**

### 1.1 核心目标

| 目标 | 说明 |
| --- | --- |
| **模型无关（Portable API）** | 一套 `ChatClient` 代码，换个配置就能从 OpenAI 切到 DeepSeek / 通义 / Ollama |
| **与 Spring 生态无缝集成** | 自动配置、Starter 依赖、`@Bean`、`application.yml`、Actuator、Micrometer 全打通 |
| **覆盖 AI 应用主流能力** | Chat、Embedding、图像、语音、Tool Calling、RAG、Advisor、评估 |
| **企业级关注点不缺位** | 可观测性、上下文记忆、内容过滤、结构化输出 |
| **不锁定供应商** | 接口抽象层与具体模型解耦，避免被某个厂商 API 绑死 |

### 1.2 对比：Spring AI vs LangChain4j vs 直接用 HTTP SDK

| 维度 | Spring AI | LangChain4j | 直接用 HTTP SDK（HttpClient/WebClient） |
| --- | --- | --- | --- |
| 出身 | **Spring 官方** | 社区（后来加入 Quarkus 生态） | 各家厂商官方 |
| 与 Spring Boot | **原生**：Starter + 自动配置 + yml | 有 Spring Boot Starter，但非亲儿子 | 无，全靠自己写 |
| 编程风格 | 面向接口、依赖注入、`ChatClient` 流畅链 | 面向接口，也有 `AiServices` 声明式 | 纯手搓请求/解析 |
| 模型抽象 | `ChatModel` / `EmbeddingModel` 等统一接口 | 类似的统一接口 | 每个厂商一套 API |
| RAG / ETL | 内置 Reader→Splitter→Writer 管道 | 内置更成熟（早期功能更多） | 全部自己实现 |
| Tool Calling | `@Tool` 注解（1.0） | `@Tool` 注解（更早） | 自己解析 tool_calls |
| 生态/成熟度 | 较新，迭代快，**API 仍在变** | 功能更全、社区实践更多 | 最灵活、最底层 |
| 学习成本 | Spring 用户最低 | 中等 | 最高（什么都要自己写） |
| 适合谁 | **已是 Spring 技术栈的团队** | 非 Spring / 想用更多现成组件 | 只调一两个接口的轻量场景 |

**结论**：
- 团队本来就用 **Spring Boot** → 首选 Spring AI，集成成本最低。
- 想要**功能最全、踩坑资料最多** → LangChain4j 目前略胜。
- 只是**临时调个接口、不想引框架** → 直接 `WebClient` 更省事。
- 三者并非互斥；底层都是 HTTP + JSON，理解原理后可自由切换。

---

## 二、核心抽象（Portable API）

Spring AI 的设计精髓：**所有模型调用都收敛到几个接口**，业务代码只依赖接口，不依赖具体厂商。

### 2.1 五大模型接口

| 接口 | 作用 | 典型实现（具体类名以官方文档为准） |
| --- | --- | --- |
| **`ChatModel`** | 对话模型（文本进、文本/多模态出） | `OpenAiChatModel`、`OllamaChatModel` |
| **`ChatClient`** | `ChatModel` 的**上层流畅封装**，日常开发主力 | 由 `ChatClient.create(chatModel)` 构建 |
| **`EmbeddingModel`** | 文本转向量（RAG 的基石） | `OpenAiEmbeddingModel`、`OllamaEmbeddingModel` |
| **`ImageModel`** | 文生图 | `OpenAiImageModel`、`StabilityAiImageModel` |
| **`AudioModel`** 家族 | 语音转写 / 语音合成 | 1.0 拆成 `AudioTranscriptionModel`、`AudioSpeechModel`（**版本差异，以官方文档为准**） |

> 补充：还有 `ModerationModel`（内容审核）、`RerankModel`（重排，较新）。类名随版本变化，落地前核对。

### 2.2 ChatModel 与 ChatClient 的关系

```
业务代码
   │
   ▼
ChatClient  ← 流畅 API（业务更愿意用这一层）
   │  内部持有
   ▼
ChatModel   ← 统一接口（call(Prompt) → ChatResponse）
   │  由某个 Starter 自动配置出具体实现
   ▼
OpenAiChatModel / OllamaChatModel / ...  ← 各厂商适配
   │  HTTP
   ▼
OpenAI / DeepSeek / 通义 / Ollama ...
```

- **`ChatModel`** 是**底层接口**：`ChatResponse call(Prompt prompt)`，输入输出都是「消息对象」。
- **`ChatClient`** 是**上层门面**：让写调用像写 builder 一样顺，日常几乎都直接用它。

### 2.3 「Portable API」到底省了什么

假设今天用 OpenAI，明天要切 DeepSeek：

| 做法 | 用 Spring AI | 不用框架 |
| --- | --- | --- |
| 业务代码 | **一行不改** | 可能全改 |
| 切换动作 | 改 `application.yml` 的 `base-url` + `model` | 改请求地址、鉴权、请求体、响应解析 |
| Embedding 换模型 | 改配置，注意**维度一致性** | 重新对齐向量格式 |

**这就是模型无关设计的价值：把「厂商差异」关在适配层里，业务层只认接口。**

---

## 三、环境搭建

### 3.1 版本基线

| 项 | 要求 |
| --- | --- |
| JDK | **17+**（Spring Boot 3.x 的硬性要求），推荐 21 |
| Spring Boot | **3.4 / 3.5+**（不同 Spring AI 版本要求的 Boot 版本不同，**以官方文档为准**） |
| 构建 | Maven 或 Gradle |
| Spring AI | 1.0.x（GA） |

### 3.2 Starter 依赖（关键：1.0 命名变了）

> 🔴 **版本差异（重要）**：0.x 时代的 starter 叫 `spring-ai-openai-spring-boot-starter`；**1.0 起改为 `spring-ai-starter-model-<厂商>`**。别用旧名字，会拉不到或拉到过时版本。

| 能力 | 1.0 starter（**以官方文档为准**） | 0.x 旧名（已废弃） |
| --- | --- | --- |
| OpenAI 对话 | `spring-ai-starter-model-openai` | `spring-ai-openai-spring-boot-starter` |
| Ollama 本地 | `spring-ai-starter-model-ollama` | `spring-ai-ollama-spring-boot-starter` |
| 向量库：PGVector | `spring-ai-starter-vector-store-pgvector` | 命名类似，**核对为准** |
| 向量库：Redis | `spring-ai-starter-vector-store-redis` | — |

Maven 示例（版本从 **Spring AI BOM** 统一管理）：

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.ai</groupId>
      <artifactId>spring-ai-bom</artifactId>
      <version>1.0.x</version> <!-- 版本差异，以官方文档为准 -->
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
  </dependency>
</dependencies>
```

> 注意：Spring AI 早期里程碑版本曾需要单独配置 **Milestone 仓库**；GA 后应从 Maven Central 即可获取。**若拉不到依赖先确认仓库配置——以官方文档为准。**

### 3.3 `application.yml` 配置

OpenAI：

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}          # 别硬编码，用环境变量
      base-url: https://api.openai.com    # 换厂商只改这里
      chat:
        options:
          model: gpt-4o
          temperature: 0.7                # 0~2，越低越确定
          max-tokens: 2048
      embedding:
        options:
          model: text-embedding-3-small
```

> 🔴 **版本差异**：配置键在 0.x→1.0 有过调整（例如 `spring.ai.openai.chat.options.*` 的结构、部分键名）。**以官方文档的当前配置页为准，不要照抄旧博客。**

切换 DeepSeek（走 OpenAI 兼容接口，见第十一章）：**只改 `base-url` 和 `model`**，业务代码不动。

### 3.4 最小可运行示例

```java
@RestController
class HelloController {

    private final ChatClient chatClient;

    // ChatClient.Builder 由 Starter 自动装配
    HelloController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/chat")
    String chat(@RequestParam String q) {
        return chatClient.prompt()
                .user(q)
                .call()
                .content();
    }
}
```

跑起来访问 `/chat?q=你好` 就能得到模型回复——这就是「像写普通 Spring 应用一样写 AI 应用」的样子。

---

## 四、ChatClient 流式 API

### 4.1 三件套：`prompt()` → `user()` → `call()`

```java
// 只要文本
String text = chatClient.prompt()
        .user("用一句话解释什么是 RAG")
        .call()
        .content();

// 要完整响应对象（含元数据、token 用量等）
ChatResponse resp = chatClient.prompt()
        .user("你好")
        .call()
        .chatResponse();
```

返回值一览（**具体方法名以官方文档为准**）：

| 方法 | 返回 | 用途 |
| --- | --- | --- |
| `.content()` | `String` | 只要正文 |
| `.chatResponse()` | `ChatResponse` | 要元数据 / token 统计 |
| `.entity(Class)` | 映射后的对象 | **结构化输出** |
| `.stream().content()` | `Flux<String>` | **流式**输出 |

### 4.2 流式：`.stream()`

```java
// 返回 Flux<String>，适合 SSE / WebFlux 逐字返回
Flux<String> flux = chatClient.prompt()
        .user("写一首关于春天的短诗")
        .stream()
        .content();
```

> 流式的价值：**首字延迟低、体感快**。Web 场景通常配合 SSE（`text/event-stream`）推给前端。

### 4.3 结构化输出：`.entity(Class)`

让模型**按你给的 Java 类型**输出，框架负责把 JSON 反序列化成对象。

```java
record ActorFilms(String actor, List<String> movies) {}

ActorFilms result = chatClient.prompt()
        .user("列出成龙的 3 部代表作")
        .call()
        .entity(ActorFilms.class);
```

| 要点 | 说明 |
| --- | --- |
| 原理 | 框架自动追加「按此 JSON Schema 输出」的指令，再解析回复 |
| 返回类型 | POJO / record / `List<T>` / `Map`，**以官方文档为准** |
| 可靠性 | 模型不一定 100% 合规，**生产要加校验 + 兜底** |

### 4.4 多模态输入

```java
// 文本 + 图片（示例，构造方式以官方文档为准）
String desc = chatClient.prompt()
        .user(u -> u.text("这张图里是什么？")
                    .media(MimeTypeUtils.IMAGE_PNG, new ClassPathResource("demo.png")))
        .call()
        .content();
```

> 多模态依赖**模型本身支持**（如 GPT-4o、通义千问 VL 等）。**不支持视觉的模型传图会被拒或忽略**——这是一类常见坑（见第十三章）。

---

## 五、Prompt 与消息角色

### 5.1 三种消息角色

| 角色 | 作用 | 类比 |
| --- | --- | --- |
| **System** | 设定全局人设/规则，优先级最高 | 「你是专业的中文客服，只回答产品问题」 |
| **User** | 用户本轮输入 | 用户的问题 |
| **Assistant** | 模型的历史回复 | 上一轮答复（供上下文用） |

```java
chatClient.prompt()
        .system("你是严谨的中文技术助手，回答简洁准确")
        .user("解释一下 JWT")
        .call()
        .content();
```

### 5.2 PromptTemplate（带占位符的模板）

```java
PromptTemplate tpl = new PromptTemplate("""
        你是{role}。
        请用不超过{words}字回答：{question}
        """);
Prompt p = tpl.create(Map.of(
        "role", "资深 Java 工程师",
        "words", "100",
        "question", "什么是依赖注入"
));
// 交给 ChatModel 或 ChatClient（用法以官方文档为准）
```

> 模板的意义：把「提示词」从代码里抽出来，便于复用与统一维护。

### 5.3 多轮会话上下文：ChatMemory + Advisor

大模型**本身无状态**，多轮对话靠**把历史消息再喂回去**实现。

```java
ChatMemory memory = MessageWindowChatMemory.builder()
        .maxMessages(20)                 // 只保留最近 20 条，防 token 爆炸
        .build();

ChatClient client = builder
        .defaultAdvisors(ChatMemoryAdvisor.builder(memory).build())
        .build();

// 同一个 conversationId 的多次调用自动带上历史
client.prompt().user("我叫东哥").call().content();
client.prompt().user("我叫什么？").call().content(); // 能记住
```

| 概念 | 说明 |
| --- | --- |
| `ChatMemory` 接口 | 记忆的抽象，按 `conversationId` 分桶 |
| `MessageWindowChatMemory` | 只留最近 N 条（**最常用**） |
| `InMemoryChatMemory` | 内存存，重启丢，**仅适合 demo** |
| `JdbcChatMemory` 等 | 持久化到库，**类名以官方文档为准** |

> ⚠️ **上下文管理是工程重点**：无脑全量回传历史，token 会线性膨胀、成本飞涨、还容易超长。**滑动窗口 / 摘要压缩**是常规解法。

---

## 六、【重点】Tool Calling（Function Calling）

**让模型能「调用你的 Java 方法」**——模型自己决定要不要调、调哪个、传什么参数；你的代码负责真正执行。

### 6.1 原理流程图

```
用户提问："北京现在天气怎么样？"
   │
   ▼
ChatModel 把 【prompt + 工具清单(名称/描述/参数JSON Schema)】 发给 LLM
   │
   ▼
LLM 判断：需要调用 getWeather(city="北京")
   │  返回 tool_calls（不是自然语言，而是结构化调用请求）
   ▼
Spring AI 解析 tool_calls，反射执行本地 @Tool 方法
   │  得到返回值 "晴, 26℃"
   ▼
把结果作为 ToolResponse 消息【再次】发给 LLM
   │
   ▼
LLM 基于工具结果生成最终自然语言回答："北京今天晴，26℃。"
```

**关键点：模型只负责「决定调用」，真正执行的是你的 Java 方法。**

### 6.2 用 `@Tool` 声明（1.0 方式）

> 🔴 **版本差异（重点）**：0.x 用 `FunctionCallback` / `FunctionCallbackWrapper` + `java.util.function.Function` Bean；**1.0 引入 `@Tool` 注解**，写法更接近 LangChain4j。注解与工具类的**包名、类名以官方文档为准**（例如 `org.springframework.ai.tool.annotation.Tool`）。

```java
@Component
class WeatherTools {

    @Tool(description = "查询指定城市的实时天气")
    String getWeather(@ToolParam(description = "城市名，如 北京") String city) {
        return city + " 今天晴，26℃";
        // 真实场景：调用天气 API
    }
}
```

### 6.3 挂到 ChatClient 上

```java
ChatClient client = builder
        .defaultTools(new WeatherTools())     // 方法名以官方文档为准
        .build();

String answer = client.prompt()
        .user("北京现在天气怎么样？")
        .call()
        .content();       // 模型自动决定调用 getWeather
```

`ToolCallback` 是工具的抽象（每个 `@Tool` 方法会被包装成一个 callback）：

| 概念 | 说明 |
| --- | --- |
| `@Tool` | 声明一个可被模型调用的方法 |
| `ToolCallback` | 工具的运行时抽象（名称/描述/入参Schema/执行逻辑） |
| `MethodToolCallbackProvider` / `ToolCallbacks.from(bean)` | 从 `@Tool` 注解的 Bean 生成回调集合（**类名以官方文档为准**） |
| `.tools(...)` / `.defaultTools(...)` | 在调用或默认级别挂载工具 |

### 6.4 完整示例

```java
@SpringBootApplication
public class App {

    @Component
    static class Tools {
        @Tool(description = "两数相加")
        double add(@ToolParam(description = "第一个数") double a,
                   @ToolParam(description = "第二个数") double b) {
            return a + b;
        }
    }

    @Bean
    ApplicationRunner run(ChatClient.Builder builder, Tools tools) {
        return args -> {
            ChatClient client = builder.defaultTools(tools).build();
            String r = client.prompt()
                    .user("帮我算一下 12 加 30 等于多少")
                    .call()
                    .content();
            System.out.println(r);   // 模型会调用 add(12,30)，再答"等于 42"
        };
    }
}
```

### 6.5 注意事项（踩坑预警）

| 注意点 | 说明 |
| --- | --- |
| **模型必须支持工具** | 不是所有模型/版本都支持 tool calling；不支持会直接报错或忽略 |
| **描述要写清楚** | `description` 是模型判断「要不要用」的唯一依据，**描述烂=调用乱** |
| **参数要可序列化** | 入参/返回值需能被框架转成 JSON |
| **避免死循环** | 模型可能反复调用，需限制最大工具调用次数（**配置项以官方文档为准**） |
| **安全边界** | 工具可能删数据/发钱！**执行前做权限校验，别让模型直接触发高危操作** |
| **别把大结果全塞回** | 工具返回几百 KB 会把上下文撑爆，**应裁剪/摘要后再回传** |

---

## 七、【重点】RAG（检索增强生成）

**RAG = 先检索知识库，再把检索结果塞进 Prompt，让模型「照着资料回答」。** 解决「模型不知道你的私有数据 / 会胡说」的问题。

### 7.1 ETL Pipeline 全流程

```
                    ┌──────────── 建库（离线/一次性）─────────────┐
文档源(PDF/MD/HTML/DB/网页)
   │  ① Reader (DocumentReader)  读取并统一成 Document
   ▼
Document 列表（content 文本 + metadata 元数据）
   │  ② Splitter/Transformer (TokenTextSplitter)  按 token/语义切片
   ▼
Chunk 列表（每片几百 token，带来源元数据）
   │  ③ Writer（EmbeddingModel 转向量 + 写入 VectorStore）
   ▼
VectorStore（存：向量 + 原文 chunk + metadata）
                    └──────────────────────────────────────────┘

                    ┌──────────── 问答（在线/每次提问）──────────┐
用户问题
   │  ④ EmbeddingModel 把问题转向量
   ▼
查询向量 ──相似度检索 topK──▶ 召回最相关的 K 个 chunk
   │
   ▼
⑤ 拼 Prompt：把【召回片段】+【原始问题】一起发给 ChatModel
   │
   ▼
ChatModel 生成回答（并可带上来源引用）
                    └──────────────────────────────────────────┘
```

### 7.2 核心组件

| 阶段 | 接口 | 常见实现（**类名以官方文档为准**） |
| --- | --- | --- |
| Read | `DocumentReader` | `TextReader`、`JsonReader`、`MarkdownDocumentReader`、`PagePdfDocumentReader`、`TikaDocumentReader`（万能格式） |
| Split | `DocumentTransformer` / `TextSplitter` | `TokenTextSplitter`（最常用） |
| Write | `DocumentWriter` | 任何 `VectorStore` 都实现了写能力 |
| 存储/检索 | `VectorStore` | 见第八章选型表 |

### 7.3 Document

`Document` 是 RAG 的基本单位：**一段文本 + 一份元数据**。

```java
Document doc = new Document(
        "Spring AI 是 Spring 官方的 AI 应用框架。",              // 文本内容
        Map.of("source", "intro.md", "chapter", "1")          // 元数据（用于过滤/引用溯源）
);
```

元数据（metadata）是**引用溯源**和**按条件过滤**的基础，建库时务必保留来源、页码、标题等。

### 7.4 相似度检索

```java
// 用问题向量找最相似的 K 个片段
List<Document> docs = vectorStore.similaritySearch(
        SearchRequest.builder()
                .query("什么是 RAG")
                .topK(4)
                .similarityThreshold(0.7)   // 低于阈值不要（防胡编）
                .build());
```

| 参数 | 含义 |
| --- | --- |
| `topK` | 返回最相似的几条 |
| `similarityThreshold` | 相似度下限，过滤掉不相关片段 |
| `filterExpression` | 按 metadata 过滤（如 `source == 'manual.pdf'`），**语法以官方文档为准** |

### 7.5 QuestionAnswerAdvisor：一问一答链

最省事的 RAG 封装：**自动**「问题转向量 → 检索 → 拼上下文 → 调用模型」。

```java
ChatClient client = builder
        .defaultAdvisors(
                QuestionAnswerAdvisor.builder(vectorStore)
                        .searchRequest(SearchRequest.builder().topK(4).build())
                        .build())
        .build();

String answer = client.prompt()
        .user("RAG 的流程是什么？")
        .call()
        .content();   // 底层已自动完成检索 + 增强
```

> `QuestionAnswerAdvisor` 把 RAG 的「检索 + 拼装」步骤做成 Advisor，**业务代码只管提问**，非常清爽。**类名/构造方式以官方文档为准。**

### 7.6 完整代码骨架

```java
// ① 建库（启动时或离线任务里做一次）
@Component
class Indexer {

    private final VectorStore vectorStore;

    Indexer(VectorStore vectorStore) { this.vectorStore = vectorStore; }

    void build() {
        // Reader
        List<Document> raw = new TextReader(new ClassPathResource("knowledge/faq.md"))
                .get();

        // Splitter
        TokenTextSplitter splitter = new TokenTextSplitter();  // 参数以官方文档为准
        List<Document> chunks = splitter.apply(raw);

        // Writer（写入时自动调用 EmbeddingModel 转向量）
        vectorStore.add(chunks);
    }
}
```

```java
// ② 问答（在线）
@Service
class QaService {

    private final ChatClient client;

    QaService(ChatClient.Builder builder, VectorStore vectorStore) {
        this.client = builder
                .defaultAdvisors(
                        QuestionAnswerAdvisor.builder(vectorStore)
                                .searchRequest(SearchRequest.builder().topK(4).build())
                                .build())
                .build();
    }

    String ask(String question) {
        return client.prompt().user(question).call().content();
    }
}
```

---

## 八、VectorStore 选型对比

`VectorStore` 是**统一接口**（`add` / `delete` / `similaritySearch`），底层可换任意实现。

| 实现 | 部署/依赖 | 适用场景 | 优点 | 缺点 |
| --- | --- | --- | --- | --- |
| **SimpleVectorStore** | 无（纯内存） | 学习、单测、demo | 零依赖、启动即用 | 重启丢、不能扩展、数据量小 |
| **Redis** | 已有 Redis 7+ | 已有 Redis、中小量 | 复用现有中间件、可持久化 | 需 Redis Stack / 向量模块 |
| **PGVector** | PostgreSQL + 扩展 | **企业主流**、与业务库同栈 | 关系库事务一体、运维熟悉、生态成熟 | 超大规模性能不如专用库 |
| **Milvus** | 独立集群 | **海量向量**（千万~亿级） | 专为向量设计、可水平扩展 | 部署重、运维复杂 |
| **Qdrant** | 独立服务 | 中大规模、要强过滤 | 过滤性能好、API 简洁、Rust 高性能 | 需额外部署 |
| **Elasticsearch** | ES 8.x | **已有 ES**、想 hybrid 检索 | 关键词+向量一体、全文检索强 | 向量能力相对晚、资源吃得多 |

> 还有 Chroma、Weaviate、Neo4j、MongoDB Atlas、Pinecone、Azure AI Search 等，**支持列表以官方文档为准**。

**选型口诀**：
- **学习/demo** → SimpleVectorStore
- **公司已有 PG** → PGVector（最省心）
- **已有 Redis / ES** → 就地复用，别新引入组件
- **千万级以上** → Milvus / Qdrant 专用库
- **要 hybrid（关键词+语义）** → Elasticsearch

---

## 九、Advisor 机制

**Advisor = 拦在 ChatModel 前后的「可复用拦截器」**，负责日志、记忆、内容过滤、RAG 增强等在多个调用间共享的逻辑。

### 9.1 调用链位置

```
ChatClient.prompt()
   │
   ▼
Advisor 链（对请求做前置处理：拼记忆 / 检索 / 过滤）
   │
   ▼
ChatModel（真正调用大模型）
   │
   ▼
Advisor 链（对响应做后置处理：日志 / 校验）
   │
   ▼
返回给业务
```

### 9.2 内置常用 Advisor（**类名以官方文档为准**）

| Advisor | 作用 |
| --- | --- |
| `ChatMemoryAdvisor` | 注入多轮会话记忆 |
| `QuestionAnswerAdvisor` | RAG：检索 + 增强 |
| `SimpleLoggerAdvisor` | 把请求/响应打到日志 |
| `SafeGuardAdvisor` | 内容护栏：命中敏感词就拦下 |
| `MessageChatMemoryAdvisor` / `PromptChatMemoryAdvisor` | 记忆的不同注入策略（**版本差异**） |
| `VectorStoreChatMemoryAdvisor` | 把长期记忆存进向量库 |

### 9.3 自定义 Advisor

思路：实现 Advisor 接口（或继承其基类），在「调用前」「调用后」两个钩子里加逻辑。

```java
// 骨架，具体接口方法以官方文档为准
class TokenLogAdvisor implements CallAdvisor {

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest req, CallAdvisorChain chain) {
        long start = System.currentTimeMillis();
        ChatClientResponse resp = chain.nextCall(req);  // 放行到下一环/模型
        long cost = System.currentTimeMillis() - start;
        // 从 resp 中取 token 用量
        System.out.println("耗时 " + cost + "ms，用量 " + resp.chatResponse().getMetadata().getUsage());
        return resp;
    }

    @Override public String getName() { return "TokenLogAdvisor"; }
    @Override public int getOrder() { return 100; }  // 顺序，越小越靠前
}
```

> ⚠️ Advisor 的**接口名、方法名（`adviseCall` / `call` 等）随版本变化较大**，务必以官方文档为准。

---

## 十、可观测性与评估

### 10.1 Micrometer 指标

Spring AI 把模型调用接入了 **Micrometer Observation**，直接进 Actuator / Prometheus：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,observations
```

可观测到：**调用耗时、请求次数、token 用量、错误率**等。

### 10.2 token 统计

从响应的元数据里取：

```java
ChatResponse resp = client.prompt().user("你好").call().chatResponse();
var usage = resp.getMetadata().getUsage();   // 方法名以官方文档为准
long in  = usage.getPromptTokens();
long out = usage.getCompletionTokens();
```

> ⚠️ **不是所有模型都返回 token 用量**（本地 Ollama 等常见缺失）。成本核算要留兜底。

### 10.3 Evaluation 模块

Spring AI 提供**评估**能力，用来量化「回答好不好」：

| 评估器 | 评估什么 |
| --- | --- |
| `RelevancyEvaluator` | 回答与问题/上下文是否相关 |
| `FactCheckingEvaluator` | 回答是否被上下文支持（防幻觉） |

通常需引入评估相关依赖（`spring-ai-evaluation` 或 test 支持），**模块与类名以官方文档为准**。

### 10.4 防幻觉（hallucination）三件套

| 手段 | 做法 |
| --- | --- |
| **引用溯源** | 把召回片段的 metadata 带进回答，标注「来自 X 文档」 |
| **相似度阈值** | `similarityThreshold` 过滤不相关片段，**没依据就别硬答** |
| **护栏 Advisor** | 用 `SafeGuardAdvisor` 或自定义 Advisor 拦截违规/无依据输出 |
| **Prompt 约束** | System 里明确「只依据以下资料回答，资料没有就说不知道」 |

**核心思想：让模型的回答「有据可查」，而不是凭记忆编。**

---

## 十一、模型接入对比

核心优势：**换模型基本只改配置**。

| 模型 | starter（**1.0，以官方文档为准**） | base-url | 关键配置 | 特点 |
| --- | --- | --- | --- | --- |
| **OpenAI** | `spring-ai-starter-model-openai` | `https://api.openai.com` | `api-key`、`model: gpt-4o` | 标杆、生态全、贵、需代理 |
| **DeepSeek** | 走 **OpenAI 兼容**（复用 openai starter 改名/换url） | `https://api.deepseek.com` | `model: deepseek-chat` | **便宜、中文强**、兼容 OpenAI 接口 |
| **Ollama（本地）** | `spring-ai-starter-model-ollama` | `http://localhost:11434` | `model: qwen2.5` / `llama3` | **本地跑、隐私好、免费**、需本地算力 |
| **阿里百炼（通义）** | 社区项目 `spring-ai-alibaba`（非官方核心，**以项目文档为准**） | 百炼平台地址 | `api-key`、对应模型名 | 国内合规、中文好、生态完整 |

**DeepSeek 接入示例（复用 OpenAI 兼容）：**

```yaml
spring:
  ai:
    openai:
      base-url: https://api.deepseek.com
      api-key: ${DEEPSEEK_API_KEY}
      chat:
        options:
          model: deepseek-chat
```

**切换成本对比**：

| 切换 | 代码改动 | 配置改动 | 主要风险 |
| --- | --- | --- | --- |
| OpenAI ↔ DeepSeek | 0 | base-url + key + model | 兼容性细节差异 |
| 云端 ↔ Ollama | 0 | starter + base-url | 本地性能、能力弱、无 token 统计 |
| 换 Embedding 模型 | 0 | embedding 配置 | **向量维度变化 → 必须重建库** |

---

## 十二、完整项目实战：基于知识库的智能问答

**目标**：文档入库 → 向量检索 → 流式输出 → 引用溯源。

### 12.1 结构

```
src/main/
├── resources/
│   ├── application.yml
│   └── docs/                # 待入库的原始文档
└── java/.../
    ├── config/VectorStoreConfig.java
    ├── etl/DocIndexer.java          # 文档入库
    ├── rag/QaService.java           # 检索 + 生成
    └── web/ChatController.java      # SSE 流式接口
```

### 12.2 依赖

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-vector-store-pgvector</artifactId> <!-- 或 SimpleVectorStore -->
</dependency>
```

### 12.3 文档入库

```java
@Component
class DocIndexer {
    private final VectorStore vectorStore;

    DocIndexer(VectorStore vectorStore) { this.vectorStore = vectorStore; }

    @EventListener(ApplicationReadyEvent.class)
    void index() throws Exception {
        // 读取目录下所有 markdown，统一切分入库
        var reader = new TextReader(new ClassPathResource("docs/faq.md"));
        List<Document> docs = reader.get();

        // 补上来源 metadata，供引用溯源
        docs.forEach(d -> d.getMetadata().put("source", "faq.md"));

        var chunks = new TokenTextSplitter().apply(docs);
        vectorStore.add(chunks);
        System.out.println("入库片段数：" + chunks.size());
    }
}
```

### 12.4 检索 + 生成（带引用）

```java
@Service
class QaService {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;

    QaService(ChatClient.Builder builder, VectorStore vectorStore) {
        this.vectorStore = vectorStore;
        this.chatClient = builder
                .defaultSystem("你是知识库助手。只依据提供的资料回答，资料不足时明确说“资料中没有”。")
                .build();
    }

    // 手动 RAG，便于拿到来源做溯源
    String ask(String question) {
        List<Document> hits = vectorStore.similaritySearch(
                SearchRequest.builder().query(question).topK(4).similarityThreshold(0.6).build());

        String context = hits.stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n---\n"));

        String answer = chatClient.prompt()
                .user(u -> u.text("资料：\n{context}\n\n问题：{q}")
                            .param("context", context)
                            .param("q", question))
                .call()
                .content();

        // 引用溯源：把命中的来源附在回答后
        String sources = hits.stream()
                .map(d -> String.valueOf(d.getMetadata().get("source")))
                .distinct().collect(Collectors.joining("、"));
        return answer + "\n\n来源：" + sources;
    }
}
```

### 12.5 流式输出（SSE）

```java
@RestController
class ChatController {

    private final QaService qa;
    ChatController(QaService qa) { this.qa = qa; }

    @GetMapping(value = "/chat/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    Flux<String> stream(@RequestParam String q) {
        // 简化：直接把 answer 按流返回；真实项目用 chatClient.stream().content()
        return Flux.just(qa.ask(q));
    }
}
```

> 生产要点：SSE 记得设 `produces = text/event-stream`、处理超时与断连、注意**中文编码**（第十三章）。

---

## 十三、常见坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| **模型不支持 tools** | 传了工具报错 / 直接被忽略 | 确认模型能力，别对不支持 tool calling 的模型挂 `@Tool` |
| **流式中文乱码** | 前端收到问号/方块 | 统一 UTF-8；SSE 确保响应头 `charset=UTF-8` |
| **SSE 超时** | 长回答中途断开 | 调大网关/Nginx `proxy_read_timeout`，做心跳 |
| **向量维度不匹配** | `add` 或 `similaritySearch` 报维度错 | **换 Embedding 模型后必须重建向量库**；库表维度与模型一致 |
| **token 超长** | 报 context length 超限 | 切片别太大、历史做滑动窗口/摘要、控制 `topK` |
| **代理/网络不通** | 连接超时、502 | 配代理、`base-url` 核对、内网确认出网策略 |
| **cost 失控** | 账单暴涨 | 限制 `max-tokens`、监控 token、缓存重复问题、选便宜模型 |
| **starter 名字用了旧的** | 依赖拉不到 / 版本冲突 | 1.0 用 `spring-ai-starter-model-xxx`（**以官方文档为准**） |
| **api-key 硬编码提交进 Git** | 密钥泄露 | 用环境变量/配置中心，泄露立即轮换 |
| **结构化输出偶尔失败** | `entity` 解析异常 | 加校验 + 重试/兜底，别假定 100% 合规 |

---

## 十四、面试必答清单（≥12 题）

1. **Spring AI 是什么？解决什么问题？** —— Spring 官方 AI 应用框架，把模型调用/工具/RAG 按 Spring 方式封装，让 Java 团队低门槛做 AI 应用。
2. **Spring AI vs LangChain4j 有什么区别？** —— 出身（官方 vs 社区）、Spring 集成度、成熟度、API 风格；团队是 Spring 栈首选 Spring AI。
3. **核心抽象有哪些？ChatModel 和 ChatClient 什么关系？** —— ChatModel 是底层接口，ChatClient 是上层流畅封装。
4. **「模型无关 / Portable API」怎么实现的？** —— 接口抽象 + Starter 自动配置，换厂商只改配置。
5. **ChatClient 流式输出怎么用？** —— `.stream().content()` 返回 `Flux<String>`，配 SSE 逐字推前端。
6. **结构化输出怎么实现？** —— `.entity(Class)`，框架注入 JSON Schema 约束，再反序列化。
7. **多轮会话上下文怎么管理？** —— `ChatMemory` + `ChatMemoryAdvisor`，按会话 ID 存历史，滑动窗口防 token 爆炸。
8. **Function Calling 的原理是什么？** —— 把工具的名称/描述/参数 Schema 给模型，模型返回「要调哪个方法、传什么参」，**本地执行后再把结果回传**，模型据此生成回答。
9. **`@Tool` 和旧版 `FunctionCallback` 的区别？** —— 1.0 引入注解式 `@Tool`（更简洁），0.x 用 `FunctionCallback`；**版本差异，以官方文档为准**。
10. **RAG 的原理？** —— 检索增强生成：文档切片入库 → 问题向量检索 topK → 拼进 Prompt → 模型**依据资料**回答，缓解幻觉与私有数据盲区。
11. **RAG 召回怎么优化？** —— 切片策略（按语义/固定 token/带重叠）、hybrid 检索（关键词+向量）、rerank 重排、metadata 过滤、调 topK/阈值。
12. **VectorStore 怎么选型？** —— 看规模与已有组件：demo 用内存、企业用 PGVector、海量用 Milvus/Qdrant、hybrid 用 ES。
13. **Advisor 是什么？能做什么？** —— 模型调用前后的可复用拦截器：日志、记忆、RAG、内容过滤；可自定义。
14. **怎么防止模型胡说（幻觉）？** —— 引用溯源 + 相似度阈值 + 护栏 Advisor + Prompt 强约束「无依据就说不知道」。
15. **token 成本怎么控？** —— 控上下文长度、限 max-tokens、监控用量、缓存、选性价比模型。

---

## 十五、API / 注解速查表

### 15.1 核心 API

```java
// —— ChatClient 三件套 ——
chatClient.prompt().user("...").call().content();          // String
chatClient.prompt().user("...").call().chatResponse();     // ChatResponse
chatClient.prompt().user("...").call().entity(Foo.class);  // 结构化
chatClient.prompt().user("...").stream().content();        // Flux<String> 流式

// —— ChatModel 底层 ——
ChatResponse r = chatModel.call(new Prompt(messages));

// —— Embedding ——
float[] v = embeddingModel.embed("文本");                    // 方法名以官方文档为准
List<float[]> vs = embeddingModel.embed(List.of("a","b"));

// —— VectorStore ——
vectorStore.add(documents);
vectorStore.delete(ids);
vectorStore.similaritySearch(
    SearchRequest.builder().query(q).topK(4).similarityThreshold(0.7).build());

// —— 记忆 ——
ChatMemory mem = MessageWindowChatMemory.builder().maxMessages(20).build();
```

### 15.2 注解

| 注解 | 作用 |
| --- | --- |
| `@Tool` | 声明一个可被模型调用的工具方法（**1.0**） |
| `@ToolParam` | 描述工具方法的参数（名称/说明） |
| `@Bean` / `@Component` | 把工具类交给 Spring 管理，便于批量注册 |

> 注解的**包名与确切语义随版本变化**，落地前用 IDE 补全确认为准。

### 15.3 关键配置键（**以官方文档为准**）

```yaml
spring.ai.openai.api-key            # 鉴权
spring.ai.openai.base-url           # 换厂商的开关
spring.ai.openai.chat.options.model # 模型名
spring.ai.openai.chat.options.temperature
spring.ai.openai.chat.options.max-tokens
spring.ai.openai.embedding.options.model
```

### 15.4 1.0 相对 0.x 的主要变更（记忆锚点）

| 项 | 0.x | 1.0 |
| --- | --- | --- |
| Starter 命名 | `spring-ai-openai-spring-boot-starter` | `spring-ai-starter-model-openai` |
| 上层 API | 直接 `ChatModel` | 新增 `ChatClient` |
| 工具声明 | `FunctionCallback` Bean | `@Tool` 注解 |
| 保姆级向导 | …… | …… |

> ⚠️ **以上仅为常见记忆点，完整变更请以官方「升级指南 / Migration Guide」为准。**

---

## 结语

Spring AI 的路线图很清晰：**用 Spring 的语言，把 AI 应用的复杂度压回框架里。**
掌握三条主线就够了——
- **ChatClient**：把「调模型」写顺；
- **Tool Calling**：让模型「会用手」；
- **RAG**：让模型「读你的资料」。

剩下的 Advisor、Embedding、向量库、可观测性，都是围绕这三条主线的加固。
**唯一红线：API 在演进，任何签名/类名/配置键，落地前一律以官方文档为准，不凭记忆照抄。**
