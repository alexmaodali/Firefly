---
title: Agent开发学习
published: 2026-12-06
pinned: true
description: Agent开发学习
tags: [ai]
image: 'api'
category: ai
slug: agent-learn
draft: false
---

## Agent实战开发学习

如果你有Agen开发的基础知识，请移步：



[[agent-learn-practice]]



## Agent开发学习

### 开发本质

Agent开发，就是围绕LLM构建一套能够自主执行任务、可靠交付结果的软件系统

### Agent 学习路线

1. Agent 基础原理
	- Token
	- Context Window
	- 模型 API
	- Temperature
	- Streaming
	- Function Calling
	- Prompt Engineering
	- Context Engineering
	- Agent Loop
	- 目标：理解模型如何工作，并从零开发一个最小的 Agent
2. Agent 能力扩展
	- Tool：调用 API、搜索、读写文件、执行代码
	- MCP：连接外部系统
	- RAG / 知识工程：利用专业知识
	- Memory：保存长期信息
	- Skill：封装可复用的任务能力
	- 目标：构建 Agent 的行动能力
3. Agent 架构与运行
	- Planning：任务分解与计划制定
	- Workflow：管理执行流程
	- SubAgent / Multi-Agent：多 Agent 协作
	- Harness：工具编排、上下文管理
	- Sandbox：安全的执行环境
	- 状态管理：任务状态、异常处理、执行恢复
	- 目标：设计复杂执行系统
4. Agent 产品与工程化
	- Evaluation：效果评估与质量控制
	- Observability：日志、追踪与监控
	- 权限控制：用户权限、工具权限、安全机制
	- 成本优化：模型调用成本、资源管理
	- 前端交互：对话界面、任务管理、用户反馈
	- 工程化落地：从 Demo 到可用的产品
	- 目标：交付可靠的 Agent 产品

## py环境

```bash
python -m venv .venv
# windows
.venv\Scripts\activate
pip install tavily-python tiktoken
```

## Agent核心

```
LLM: OpenAI
Tools: get_price + get_weather ...
Context: messages -> system_prompt+user_prompt
AgentLoop: 循环调用输出结果
```

## ReACT思路

```
Thought
Action
Observation
UserPrompt -> Thought -> Action -> Observation -> Thoutht -> Action ...
一直循环 知道输出 FinalAnswer
```

## ReACT核心

ReACT核心就是维护一个messages列表，每个role承担不同的职责

```json
[
	{"role": "system", "content": "你是一个智能问答助手..."},
    {"role": "user", "content": "今天是那一年？"},
    {"role": "assistant", "content": "null", "tool_calls": [
        {"id": "call_1", "type": "function", "function": {"name":"get_year", "arguments": ...}}
    ]},
	{"role": "tool", "tool_call_id": "call_1", "content": "\"arguments\": ...}"},
]
```

## Agent = LLM + Harness

Agent = LLM + Harness 除了LLM所做的围绕Agent的操作都可以称作Harness

```
Harness
- Tool
- Context
- AgentLoop
- Runtime
- Memory + RAG + Skill
```

拿写代码的Codex举例

```
Harness
- Tool: 查找文件 读取文件
- Context: 每一次探索的结果累计的上下文代码
- AgentLoop: 为了完成用户的任务而开启的调用循环
- Runtime: 一些运行时 比如node环境 bash环境
- Memory + RAG + Skill: 有了记忆、检索、技能能让Codex更好运作
```

## LLM WorkFlow Agent

- LLM: 直接通过调用大语言模型来做事 容易幻觉 上下文不友好
- WorkFlow: 预编排做事的流程 缺乏数据时结果可能不理想 但流程可预测
- Agent: LLM+Harness 不容易幻觉 有工具调用 但流程无法控制

## Token

```
Input -> Tokenizer -> TokenIds -> Embedding -> Transfomer
```

为什么一般来讲输入token比输出token便宜？

```
因为Decoder-Only模型分两个部分
1.Prefill 处理输入 一次读取的模型权重可用于多个Token GPU算力更容易被从分利用 该操作是并行的
2.Decode  处理输出 只能逐Token输出 每一步都读取权重与KV 容易受到带宽限制
```

## Prompt Caching

又叫做前缀缓存，跨请求可以命中缓存

> 因为我们每一次与LLM对话都会带上之前的对话的信息，而这些信息在之前的对话中已经被LLM内部处理成了KV-Cache，所以在后面调用的时候，就可以复用这些前缀缓存的结果，而不用重新计算。只计算新增的内容。

## Context Window

Context Window就是LLM能一次处理Token的容量，比如`1M`，代表一次输入+输出Token最大为1M容量，超过就会断开失败

所以进行复杂任务时，就会使用Context的管理策略，来减少传输的容量。比如ACP、服务器Memory存储、SKILL、RAG等

## SSE

为什么需要SSE？传统的异步请求，只能在LLM调用完后，由服务器相应给客户端。虽然也能实现，但是呢，体验不好。因为复杂的LLM的调用可能会很久。那么就需要SSE来流式输出，这样可以实时看到LLM的响应。

```
Content-Type: text/event-stream
reseponse content:
data: {"type" "chat.start"}

data: {"type" "message.delta", "content": "Agent"}

data: {"type" "message.delta", "content": "Developing"}

data: {"type" "message.delta", "content": "IS"}

data: {"type" "message.delta", "content": "Easy!"}

data: {"type" "chat.end"}
```

空行代表本条事件结束，JSON内容需要结合实际业务进行统一约定。

如果自己来解析SSE的响应，可以，但是很麻烦。**指的注意的是有专门处理SSE的包：**

```
npm install @microsoft/fetch-event-source
```

服务端与客户端约定**统一的事件类型和数据结构**，界面据此选择渲染方式：

- `message.delta`：追加回答
- `tool.started`：更新工具执行状态
- `tool.completed`：标记工具执行完成
- `run.completed`：结束任务并展示结果
- `run.failed`：结束任务并展示错误

## A2UI

A2UI又叫做`Agent to User Interface` 用来规定AI与用户交互的协议

```json
{
  "type": "ui.question",
  "question": "你希望使用哪种语言开发 Agent？",
  "options": ["Python", "JavaScript", "Java"],
  "multiple": false
}
```

## MCP

MCP是统一的工具定义协议 Modal Context Protocol

- MCP Client: 使用MCP的一方

- MCP Server: 定义MCP的一方，一个server下面可以有多个Tool

MCP 标准化

- 通信方式
- 消息格式
- 身份鉴权
- 服务发现
- 能力描述

MCP HOST：统一的MCP Client管理

## SKILL

SKILL可以让LLM按需进行调用，能否复用经验

```
目录
refrences/
scripts/
assets/
```

skill-content
- name
- desc
- content