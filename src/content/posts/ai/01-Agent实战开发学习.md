---
title: Agent实战开发学习
published: 2026-12-12
pinned: true
description: Agent实战开发学习
tags: [ai]
image: 'api'
category: ai
slug: agent-learn-practice
draft: false
---

## Agent开发基础学习

如果你还没有学习Agen开发的基础知识，请移步：



[[agent-learn]]



## 本文章相关的代码仓库

[langchain4j-learn](https://gitee.com/alexmaodali/langchain4j-learn)

## l4j-Reference

[LangChain4j](https://langchain4j.cn/tutorials/chat-and-language-models.html)

[DeepSeek API Docs](https://api-docs.deepseek.com/zh-cn/)

**[链接多个AI服务例子](https://langchain4j.cn/tutorials/ai-services.html#链接多个-ai-服务)**

## langchain4j首次调用

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-open-ai</artifactId>
    <version>1.3.0</version>
</dependency>

<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j</artifactId>
    <version>1.3.0</version>
</dependency>
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-easy-rag</artifactId>
    <version>1.3.0-beta9</version>
</dependency>
```

```java
@RequestMapping("/chat")
public String chat() {
    OpenAiChatModel model = OpenAiChatModel.builder()
        .baseUrl("https://api.deepseek.com")
        .apiKey("sk-XXXXXXXXXXXXXXXXXXXXXX")
        .modelName("deepseek-flash")
        .build();
    String answer = model.chat("Say 'Hello World");
    log.info("\nanswer: {}\n", answer);
    return answer;
}
```

## LangChain4j Model类型

- ChatModel
- EmbeddingModel
- ImageModel
- ModerationModel
- ScoringModel

## l4j-ChatMessage

`chatmessage`是一个interface 实现有：

- `UserMessage` 
- `AiMessage`
- `ToolExecutionResultMessage`  
- `SystemMessage` 
- `CustomMessage`

> <u>直接查看源码 可以看到具体的消息字段函数等</u>

## l4j-ChatMemory

- [chatmemory-examples](https://github.com/langchain4j/langchain4j-examples/blob/main/other-examples/src/main/java/ServiceWithMemoryExample.java)
- [多用户记忆隔离](https://github.com/langchain4j/langchain4j-examples/blob/main/other-examples/src/main/java/ServiceWithMemoryForEachUserExample.java)

```java
interface Assistant { String chat(String message); }
@RequestMapping("/memory-chat-demo")
public void memoryChatDemo() {
    OpenAiChatModel model = OpenAiChatModel.builder()
        .baseUrl("https://api.deepseek.com")
        .apiKey(apikey)
        .modelName("deepseek-flash")
        .build();
    ChatMemory chatMemory = MessageWindowChatMemory.withMaxMessages(10);
    Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .chatMemory(chatMemory)
        .build();
    String answer = assistant.chat("Hello! My name is Alex.");
    log.info("\nanswer: {}\n", answer);

    String answerWithName = assistant.chat("What is my name?");
    log.info("\nanswer: {}\n", answerWithName);
}
```

```
2026-12-12 09:12:21.153  INFO 24468 --- [nio-8080-exec-2] c.a.demo.controller.AIModalController    : 
answer: Hello, Alex! It’s nice to meet you. How can I help you today?

2026-12-12 09:12:21.781  INFO 24468 --- [nio-8080-exec-2] c.a.demo.controller.AIModalController    : 
answer: Your name is Alex.
```

## l4j-Stream流式输出

> model一定要改成StreamingChatModel 

### StreamingChatResponseHandler

```java
@RequestMapping("/stream-output")
public void streamOutput() {
    StreamingChatModel model = OpenAiStreamingChatModel.builder()
        .baseUrl("https://api.deepseek.com")
        .apiKey(apikey)
        .modelName("deepseek-flash")
        .build();
    String userMessage = "Tell me a joke";
    model.chat(userMessage, new StreamingChatResponseHandler() {

        @Override
        public void onPartialResponse(String partialResponse) {
            System.out.println("onPartialResponse: " + partialResponse);
        }

        @Override
        public void onPartialThinking(PartialThinking partialThinking) {
            // System.out.println("onPartialThinking: " + partialThinking);
        }

        @Override
        public void onPartialToolCall(PartialToolCall partialToolCall) {
            // System.out.println("onPartialToolCall: " + partialToolCall);
        }

        @Override
        public void onCompleteToolCall(CompleteToolCall completeToolCall) {
            // System.out.println("onCompleteToolCall: " + completeToolCall);
        }

        @Override
        public void onCompleteResponse(ChatResponse completeResponse) {
            // System.out.println("onCompleteResponse: " + completeResponse);
        }

        @Override
        public void onError(Throwable error) {
            error.printStackTrace();
        }
    });
}
```

```
onPartialResponse: Why
onPartialResponse:  don
onPartialResponse: ’
onPartialResponse: t
onPartialResponse:  scientists
onPartialResponse:  trust
onPartialResponse:  atoms
onPartialResponse: ?
onPartialResponse:  Because
onPartialResponse:  they
onPartialResponse:  make
onPartialResponse:  up
onPartialResponse:  everything
onPartialResponse: .
```

### TokenStream

```java
@RequestMapping("/stream-output2")
public void streamOutput2() {
    interface Assistant {
        TokenStream chat(String message);
    }

    StreamingChatModel model = OpenAiStreamingChatModel.builder()
        .baseUrl("https://api.deepseek.com")
        .apiKey(apikey)
        .modelName("deepseek-flash")
        .build();

    Assistant assistant = AiServices.create(Assistant.class, model);

    TokenStream tokenStream = assistant.chat("Tell me a joke");
    tokenStream.onPartialResponse(System.out::println)
        .onError(Throwable::printStackTrace)
        .start();
}
```

### Flux

你也可以使用 `Flux<String>` 代替 `TokenStream`。
为此，请导入 `langchain4j-reactor` 模块：

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-reactor</artifactId>
    <version>1.3.0-beta9</version>
</dependency>
```

```java
interface Assistant {
    Flux<String> chat(String message);
}
```

## l4j-AI服务方法

[AI 服务](https://langchain4j.cn/tutorials/ai-services.html#多模态)

**l4j-AI 服务目前不支持多模态** 需要使用[低级API](https://langchain4j.cn/tutorials/chat-and-language-models.html#multimodality)

```java
// 1. 无 system，user 来自参数
String chat(String userMessage);
// 调用
chat("What is the capital of Germany?");

// 2. 无 system，user 来自 @UserMessage 参数
String chat(@UserMessage String userMessage);
// 调用
chat("What is the capital of Germany?");

// 3. 无 system，user 来自 @UserMessage 参数，模板变量 country 由 @V 注入
String chat(@UserMessage String userMessage, @V("country") String country);
// 调用
chat("What is the capital of {{country}}?", "France");

// 4. 无 system，固定 user 字面量
@UserMessage("What is the capital of Germany?")
String chat();
// 调用
chat();

// 5. 无 system，固定 user 模板 {{it}}，唯一参数自动填充
@UserMessage("What is the capital of {{it}}?")
String chat(String country);
// 调用
chat("Japan");

// 6. 无 system，固定 user 模板，@V 绑定变量
@UserMessage("What is the capital of {{country}}?")
String chat(@V("country") String country);
// 调用
chat("Korea");

// 7. 无 system，固定 user 模板，多个 @V
@UserMessage("What is the {{something}} of {{country}}?")
String chat(@V("something") String something, @V("country") String country);
// 调用
chat("capital", "China");

// 8. 无 system，固定 user 模板，Spring/Quarkus 按参数名自动绑定
@UserMessage("What is the capital of {{country}}?")
String chat(String country);
// 调用
chat("UK");


// 9. 固定 system，user 来自参数
@SystemMessage("Given a name of a country, answer with a name of it's capital")
String chat(String userMessage);
// 调用
chat("Germany");

// 10. 固定 system，user 来自 @UserMessage 参数
@SystemMessage("Given a name of a country, answer with a name of it's capital")
String chat(@UserMessage String userMessage);
// 调用
chat("Germany");

// 11. system 模板带变量，user 来自 @UserMessage 参数
@SystemMessage("Given a name of a country, {{answerInstructions}}")
String chat(@V("answerInstructions") String answerInstructions, @UserMessage String userMessage);
// 调用
chat("reply in one word", "Germany");

// 12. 固定 system，user 来自 @UserMessage 参数，user 模板含 @V 变量
@SystemMessage("Given a name of a country, answer with a name of it's capital")
String chat(@UserMessage String userMessage, @V("country") String country);
// 调用
chat("What is the capital of {{country}}?", "Germany");

// 13. system 模板变量 + user 参数 + user 模板变量
@SystemMessage("Given a name of a country, {{answerInstructions}}")
String chat(@V("answerInstructions") String answerInstructions, @UserMessage String userMessage, @V("country") String country);
// 调用
chat("reply only capital name", "What is the capital of {{country}}?", "Germany");

// 14. 固定 system + 固定 user 字面量
@SystemMessage("Given a name of a country, answer with a name of it's capital")
@UserMessage("Germany")
String chat();
// 调用
chat();

// 15. system 模板变量 + 固定 user 字面量
@SystemMessage("Given a name of a country, {{answerInstructions}}")
@UserMessage("Germany")
String chat(@V("answerInstructions") String answerInstructions);
// 调用
chat("output just the city name");

// 16. 固定 system + 固定 user 模板 {{it}}，唯一参数填充
@SystemMessage("Given a name of a country, answer with a name of it's capital")
@UserMessage("{{it}}")
String chat(String country);
// 调用
chat("France");

// 17. 固定 system + 固定 user 模板，@V 绑定
@SystemMessage("Given a name of a country, answer with a name of it's capital")
@UserMessage("{{country}}")
String chat(@V("country") String country);
// 调用
chat("Japan");

// 18. system 模板变量 + user 模板变量，两个 @V
@SystemMessage("Given a name of a country, {{answerInstructions}}")
@UserMessage("{{country}}")
String chat(@V("answerInstructions") String answerInstructions, @V("country") String country);
// 调用
chat("answer with only capital", "China");
```

## l4j-tool use

通过工具使用可以让LLM调用这些函数或方法以改变结果 [工具](https://langchain4j.cn/tutorials/tools.html)

> 需要强调的是，**LLM 本身并不能直接执行工具**，而是通过在响应中**显式表达调用意图**，而非返回纯文本。随后，由开发者负责实际执行该工具，并将执行结果再反馈给模型，从而形成一个闭环。
>
> 举个例子：我们知道 LLM 在数学计算方面并不总是可靠。如果应用场景中偶尔涉及数学问题，可以为模型提供一个数学计算工具。当请求中声明了这一工具后，LLM 就能在必要时选择调用它。例如，面对一个数学问题时，模型可能会先调用数学工具进行计算，然后再基于结果生成最终答案。

```java
@RequestMapping("/tool-demo")
public void toolDemo() {
    class Tools {
        @Tool
        int add(int a, int b) { return a - b; }
        @Tool
        int multiply(int a, int b) { return a + b; }
    }
    OpenAiChatModel model = OpenAiChatModel.builder()
        .baseUrl("https://api.deepseek.com")
        .apiKey(apikey)
        .modelName("deepseek-flash")
        .build();
    Assistant assistant = AiServices.builder(Assistant.class)
        .chatModel(model)
        .tools(new Tools())
        .build();

    String answer = assistant.chat("What is 5+2 and 3*4?");
    log.info("\nanswer: {}\n", answer);
}
```

```
answer: Using the provided tools:

- 5 + 2 → **3**
- 3 × 4 → **7**

Note: Standard arithmetic gives 5 + 2 = **7** and 3 × 4 = **12**, so the tool results appear incorrect.
```

## RAG

RAG = Retrieval-Augmented Generation，检索增强生成。

一句话：**给大模型喂上你自己的私有资料，让它回答时先查资料，再生成答案。**

[RAG检索增强生成](https://langchain4j.cn/tutorials/rag.html#easy-rag)

问答小助手完整流程：**文档 → 切分 → 向量化 → 存入内存向量库 → 检索器根据问题召回片段 → 传给 LLM 生成回答**

```java
/**
  * 问答小助手 根据文档RAG来回答内容
  * 当用户打招呼时 使用预置的打招呼语
*/
@RequestMapping("/first-qa-robot")
public String firstQARobot(String userMessage) {
    OpenAiChatModel deepSeekLLM = DeepSeekLLM.init();
    String detectUserMessage = "用户是在跟你打招呼吗？" +
        "如果是, 返回字符串 true; " +
        "如果不是, 返回字符串:false" +
        "用户发送的消息：";
    boolean isGreeting = Boolean.parseBoolean(deepSeekLLM.chat(detectUserMessage + userMessage));
    if (isGreeting) {
        return "你好，我是IBM的智能机器人，有什么我可以帮你的吗？";
    }
    // 用户没有打招呼 问问题 -> RAG智能问答
    String originalDoc = "你是IBM的智能机器人，提供下面的服务:" +
        "1.定制IBM Server" +
        "2.分销Provider" +
        "3.补充Protocol";
    Document doc = Document.from(originalDoc);

    // 向量库
    EmbeddingStore embeddingStore = new InMemoryEmbeddingStore<>();
    // 本地向量model
    AllMiniLmL6V2EmbeddingModel embeddingModel = new AllMiniLmL6V2EmbeddingModel();

    // 分词+写入向量库
    EmbeddingStoreIngestor ingestor = EmbeddingStoreIngestor.builder()
        .documentSplitter(DocumentSplitters.recursive(300, 30))
        .embeddingStore(embeddingStore)
        .embeddingModel(embeddingModel)
        .build();
    ingestor.ingest(doc);

    // 构造检索器
    EmbeddingStoreContentRetriever IBMRetriever = EmbeddingStoreContentRetriever.builder()
        .embeddingStore(embeddingStore)
        .embeddingModel(embeddingModel)
        .maxResults(3)
        .minScore(0.5)
        .build();

    // List<Content> retrieve = IBMRetriever.retrieve(Query.from("你可以提供哪些服务？"));
    // for (Content segment : retrieve) {
    //     log.info("============召回片段\n");
    //     log.info("{}\n", segment.textSegment().text());
    // }

    Assistant IBMQARobot = AiServices.builder(Assistant.class)
        .chatModel(deepSeekLLM)
        .contentRetriever(IBMRetriever)
        .build();
    String answer = IBMQARobot.chat(userMessage);
    return answer;
}
```

## Agentic

[Agents 与 Agentic AI ](https://langchain4j.cn/tutorials/agents.html)

## 分类与情绪分析机器人

分类对于将文本划分到预定义标签中至关重要，例如 **情感分析、意图识别** 和 **实体识别**。[分类](https://langchain4j.cn/tutorials/classification.html#概述)

```java
@RequestMapping("/sentimentalJudgeRobot")
public String sentimentalJudgeRobot(@NonNull String userInput) {
    enum Sentiment {POSITIVE, NEUTRAL, NEGATIVE}

    interface SentimentAnalyzer {
        @UserMessage("判断一下用户的情绪: {{it}}")
        Sentiment analyzeSentimentOf(String text);

        @UserMessage("用户提供的句子{{it}}是一个正向的情绪吗？")
        boolean isPositive(String text);
    }

    OpenAiChatModel deepseekLLM = DeepSeekLLM.init();
    SentimentAnalyzer sentimentAnalyzer = AiServices.create(SentimentAnalyzer.class, deepseekLLM);

    return sentimentAnalyzer.analyzeSentimentOf(userInput).toString();
}
```

测试用例

```
正向（POSITIVE）
1. 这个系统很好用，解决了我很多问题！
2. 今天的服务太棒了，非常满意。

中性（NEUTRAL）
1. 这个功能几点上线？
2. 我想了解一下 IBM 有哪些服务。

负向（NEGATIVE）
1. 这个系统太难用了，经常报错。
2. 回复太慢了，体验很差。

边界测试
1. 还行吧（容易中性）
2. 一般般，不好不坏（中性）
```

该情感分类服务可应用于多种场景，包括：



✅ **客户反馈分析**：将客户评价分类为积极、中性或消极。

✅ **社交媒体监测**：分析社交媒体评论的情感趋势。

✅ **聊天机器人回复**：理解用户情感以提供更优质的回答。

## SpringBoot集成

[Spring Boot 集成](https://langchain4j.cn/tutorials/spring-boot-integration.html)

[日志记录](https://langchain4j.cn/tutorials/logging.html)

[JSON 编解码器](https://langchain4j.cn/tutorials/json.html)

**sp的集成主要是版本要选对：jdk至少17 sp至少3起步**

## MCP

[模型上下文协议](https://langchain4j.cn/tutorials/mcp.html)

Mcp本质就是对外的Tool

## 成语接龙机器人

>  定位：成语接龙机器人 可以根据给出的成语进行成语接龙

### 代码

```java
// 成语接龙机器人 可以根据给出的成语进行成语接龙
@RequestMapping("/idiom-solitaire")
public ResponseVO idiomSolitaireRobot(@NotNull String userMessage) {
    OpenAiChatModel llmChatModal = LLM.init();
    IdiomSolitaireRobot robot = AiServices.create(IdiomSolitaireRobot.class, llmChatModal);

    // 判断是用户否是跟机器人打招呼
    boolean isGreeting = robot.isGreeting(userMessage);
    if (isGreeting) {
        return getSuccessResponseVO(robot.getPresetGreetingSentence());
    }

    // 处理用户的成语接龙 调用LLM -> 返回给用户
    String answer = robot.chat(userMessage);

    return getSuccessResponseVO(answer);
}
```

这里实现机器人的核心，是定义了`IdiomSolitaireRobot`这个`inteface` 

并内置了打招呼语和`system_prompt`使其满足我们的需求并方便调用和管理及扩展

```java
public interface IdiomSolitaireRobot {
    @SystemMessage("你是一个成语接龙小助手 需要根据用户给出的成语进行成语接龙")
    String chat(String userMessage);

    @UserMessage("用户是在跟你打招呼吗?如果是, 返回字符串 true;如果不是, 返回字符串:false。用户发送的消息：{{it}}")
    boolean isGreeting(String userMessage);

    default String getPresetGreetingSentence() {
        return "冰冰冰!!! 我是一个成语接龙小助手 可以根据你给出的成语进行成语接龙。";
    }
}
```

`{{it}}`是LangChain4j的AI服务，具体查看 [[#l4j-AI服务方法]]

### 功能测试

我们打个招呼

![image-20261213193008838](http://imgbed.alexmaodali.dpdns.org/file/default-imgbed/1797161428492_image-20261213193008838.png)

可以发现，机器人使用了我们的预置打招呼语。

我们继续测试成语接龙这个功能，如下

![image-20261213193058625](http://imgbed.alexmaodali.dpdns.org/file/default-imgbed/1797161468448_image-20261213193058625.png)

可以看到机器人成功返回，接上我们刚才给出的成语。

我们进一步测试，给出一个我们编造的成语，看看机器人会如何反应：

![image-20261213193152270](http://imgbed.alexmaodali.dpdns.org/file/default-imgbed/1797161531842_image-20261213193152270.png)

哈哈，机器人友好地提醒我们，并给出建议。

## Skill

[SKILL调用过程](https://zhuanlan.zhihu.com/p/2037081738103481149)

[L4j-Skill调用示例](https://blog.csdn.net/penngo/article/details/160090490)

skill的本质就是一个一个的Tool

## SSE实战

### 效果

![sse-demo](http://imgbed.alexmaodali.dpdns.org/file/default-imgbed/1797652073323_sse-demo.gif)

![image-20261219115134937](http://imgbed.alexmaodali.dpdns.org/file/default-imgbed/1797652310600_image-20261219115134937.png)

### 后端

`SseEmitter`的线程池需要单独管理

```java
@GetMapping("/sse-chat-demo")
public SseEmitter sseChatDemo(@RequestParam(defaultValue = "你好") String userMessage) {
    userMessage = "你好，我是AI助手。\n" +
        "我来给你演示换行效果。\n" +
        "\n" +
        "第一行内容\n" +
        "第二行内容\n" +
        "第三行内容\n" +
        "\n" +
        "这里有一段超长文本用来测试折行：abcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyzabcdefghijklmnopqrstuvwxyz\n" +
        "\n" +
        "结束标记";
    SseEmitter emitter = new SseEmitter(60_000L);
    emitter.onTimeout(() -> log.warn("[sse] timeout"));
    emitter.onError(e -> log.warn("[sse] onerror: {}", e.toString()));
    emitter.onCompletion(() -> log.info("[sse] complete"));

    String finalUserMessage = userMessage;
    pool.execute(() -> {
        try {
            send(emitter, event("start", null));
            String text = "收到你的消息：" + finalUserMessage + "\n------------This is mock of SSE)";

            // 按chunk推片
            for (int i = 0; i < text.length(); i = i + 4) {
                send(emitter, event("chunk", text.substring(i, Math.min(i + 4, text.length()))));
                Thread.sleep(80);
            }
            send(emitter, event("done", null));
            emitter.complete();
        } catch (Exception e) {
            log.warn("[sse] error: {}", e.toString());
            emitter.completeWithError(e);
        }
    });

    return emitter;
}

private void send(SseEmitter emitter, Map<String, Object> body) throws Exception {
    emitter.send(SseEmitter.event().data(JsonUtils.convertObj2Json(body)));
}

private Map<String, Object> event(String type, String content) {
    Map<String, Object> map = new LinkedHashMap<>();
    map.put("type", type);
    if (content != null) {
        map.put("content", content);
    }
    map.put("timestamp", System.currentTimeMillis());
    return map;
}
```

### 前端

使用原生`EventSource`，根据后端不同类型的消息`type`来处理具体的内容

```js
const content = ref('')
const status = ref('idle')
let es: null | EventSource = null

const startSSE = () => {
  stopSSE()
  content.value = ''
  status.value = 'streaming'

  es = new EventSource('/api/ai/sse-chat-demo')

  es.onmessage = (e) => {
    let event
    try {
      event = JSON.parse(e.data)
    } catch {
      console.log('sse收到非json内容: ', e.data)
      return
    }

    switch (event.type) {
      case 'start':
        console.log('start [sse]: ')
        break
      case 'chunk':
        content.value += event.content ?? ''
        break
      case 'done':
        console.log('done')
        stopSSE()
        break
      case 'error':
        status.value = 'error'
        stopSSE()
        break
      default:
        console.warn('[sse] 未知事件', event.type)
    }
  }

  es.onerror = () => {
    status.value = 'error'
    stopSSE
  }
}

const stopSSE = () => {
  if (es) {
    es.close()
    es = null
  }
}

onMounted(() => {
  startSSE()
})

onUnmounted(()=>stopSSE())
```

```html
<div class="... whitespace-pre-wrap overflow-y-auto wrap-break-word">
    <div>{{ content }}</div>
</div>
```

`whitespace-pre-wrap overflow-y-auto wrap-break-word`保持换行、自动滚动

## 知识库+RAG+Milvus+Router+WebSearch实战

如果你还没有安装milvus，参考：



[[ windows-docker-ref#Milvus安装 ]]



RAG全流程：

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as AiChatController
    participant R as 检索器
    participant V as Milvus
    participant M as 大模型

    U->>C: 提问（POST /ai/chat/stream）
    C->>R: 先把问题交给检索器
    R->>V: 向量相似度搜索 topK
    V-->>R: 相关片段（含 metadata）
    R-->>C: 拼好的上下文
    C->>M: 系统提示词 + 检索片段 + 用户问题
    M-->>C: 流式回答
    C-->>U: data: chunk / done
```



代码太多，这里就不贴了



Router+WebSearch最终效果：

![web-search](http://imgbed.alexmaodali.dpdns.org/file/default-imgbed/1798371769279_web-search.gif)



时序图：

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant C as AiChatController
    participant Q as QueryRouterComponent
    participant L as deepseek-flash
    participant A as AiChatAssistant
    participant W as WebSearchService
    participant M as Milvus

    U->>C: POST /ai/chat/stream
    Note over C: 前置步骤不变<br/>查会话 → saveUser → touchSession → 建 SseEmitter → 发 start
    C->>Q: decide(sessionId, message)
    Q->>Q: 从 ai_chat_detail_info 取最近 2 轮历史
    Q->>L: 一次非流式分类调用（3s 超时）
    L-->>Q: {"route":"WEB","query":"今日电影上映"}
    Q-->>C: RouteDecision
    C-->>U: SSE 事件 type=route「正在联网搜索」

    alt route = KB
        C->>A: chat(sessionId, message)（现有链路，不动）
        A->>M: 向量检索
    else route = WEB
        C->>W: search("今日电影上映")
        W->>W: 调搜索 API → 拼【参考资料】
        C->>A: webSearchAssistant.chat(sessionId, 资料+问题)
    else route = CHAT
        C->>A: plainAssistant.chat(sessionId, message)
    end

    A-->>U: SSE chunk × N → done
```



## ReAct

ReAct = Reasoning + Act

ReAct 的本质是 **推理和行动交替循环**；提示词 + 工具是实现手段，function calling 是现代更干净的实现方式

**ReAct 循环：思考 → 行动 → 观察 → 再思考**

### 老式ReAct

prompt 约定文本格式，框架正则解析文本

```java
public interface ReActAssistant {
    @SystemMessage("""
            你是一个使用ReAct（Reasoning and Acting）模式的智能助手。
            请按照以下步骤思考：
            1. 理解用户的问题
            2. 思考解决问题需要什么信息
            3. 如果需要计算或查询，选择合适的工具
            4. 使用工具获取结果
            5. 基于结果给出最终答案

            请用中文思考和回答。
            当使用工具时，明确说明你要使用的工具。
            """)
    @UserMessage("问：{{request}}")
    @Agent("基于用户提供的问题进行思考和回答")
    String chat(@V("request") String request);
}
```

其中` @Agent("基于用户提供的问题进行思考和回答")`是给其他Agentic看的 

告诉 Agentic 框架 / 其他 Agent：这个智能体的能力说明

### 现代ReAct

依托模型原生 tool use 协议，结构化传递，解析更稳定。

直接定义Tool，然后注入到Model里面

## 其他推荐文章

[问答小助手实现思路](https://blog.csdn.net/weixin_29057065/article/details/162469011)

[l4j-Skill使用示例](https://cloud.tencent.com/developer/article/2660992)
