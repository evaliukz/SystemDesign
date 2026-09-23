# Design ChatGPT — Interviewer Master Notes（Senior SDE 面试官版）

> 目标：不是背一份“标准答案”，而是让你作为 interviewer 能判断 candidate 的设计是否真正解决了问题、trade-off 是否自洽、哪里值得追问，以及哪些回答只是堆 buzzwords。
>
> **题目边界（按原材料）**：把 LLM 当 black box，只设计 serving system；text-in/text-out；重点是 streaming、有限 GPU capacity 的 scheduling，以及长 conversation 的 cost。本文在保留原题框架的基础上，增加“面试官视角”的解释、追问和判断标准。

---

# 0. 一句话看透这道题

这题表面是 “Design ChatGPT.”

真正考的是：

```text
普通 CRUD Chat
      ↓
长时间 LLM inference
      ↓
必须 Streaming
      ↓
Streaming connection 会断
      ↓
需要 resumable stream
      ↓
GPU 是稀缺资源
      ↓
需要 Queue + Admission Control + Scheduling
      ↓
GPU 单请求效率低
      ↓
Continuous Batching
      ↓
多租户抢同一 GPU pool
      ↓
Fairness + Tier Priority + Token Budget
      ↓
Conversation 越聊越长
      ↓
Prefix Cache + Summarization
```

**面试官真正要观察的不是 candidate 能不能画出这些 box，而是他能不能不断回答：**

1. 当前设计哪里会坏？
2. 为什么会坏？
3. 新组件解决的到底是哪一个 failure mode / bottleneck？
4. 新组件又带来了什么 trade-off？
5. 系统 overload 时怎么办？

---

# 1. Requirements：先把问题钉死

## 1.1 Functional Requirements

原题只有两个核心功能：

1. 用户在 chat 中发送 prompt，收到 AI-generated response。
2. 用户能查看历史 chat，并继续 conversation；之前的 context 要带入新 prompt。

Out of scope：

- editing / branching messages
- image/audio/video
- sharing/collaboration
- tools/function calling/web browsing
- full-text search

这非常重要，因为 **candidate 不应该花 20 分钟设计模型训练、vector DB、web search 或 multimodal pipeline。**

### 面试官判断

优秀 candidate 会主动说：“I’ll treat the model as a black box and focus on the serving path.”

如果一开始就在讲 transformer architecture、training pipeline、RLHF，说明 scope control 有问题。

---

## NFR 才是这道题真正的主体

原题给出的核心 NFR：

```text
Low TTFT (< ~500ms)
Fault-tolerant streaming
Availability > strong consistency for conversation state
GPU-constrained scalability
Fair allocation across Free / Plus / Pro
```

原材料使用的量级是：

```text
~20k prompts/sec peak
~120k concurrent streaming generations
```

这些数字不是让 candidate 算精确容量，而是告诉他：**这不是普通 API server scaling 问题，真正 scarce resource 是 GPU inference capacity。**

---

## 一个很重要的指标：TTFT

## TTFT = Time To First Token

用户：

```text
点击 Send
   ↓
……
   ↓
看到第一个 token
```

这段时间就是 TTFT。

为什么不是只关心 total latency？

假设答案需要 20 秒生成：

### System A

```text
0 sec    send
20 sec   整个答案突然出现
```

### System B

```text
0 sec    send
0.5 sec  第一个 token
1 sec    开始看到文字
...
20 sec   generation complete
```

虽然 total completion time 都是 20 秒，但 B 的 UX 完全不同。

所以：**LLM product latency is perceptual latency. TTFT often matters more to UX than total generation time.**

面试官可以追问: “What contributes to TTFT?”

好答案应该想到至少：

```text
network latency
API / queue waiting
prompt assembly
tokenization
scheduler waiting
prefill
model routing / cold cache
```

Senior candidate 不一定全部列出，但如果把 TTFT 单纯理解成 HTTP latency，理解明显不够深。

---

# 2. Core Entities

最初三个：

```text
User
Chat
Message
```

可以大致理解为：

```text
User
- userId
- tier

Chat
- chatId
- userId
- title
- createdAt
- updatedAt

Message
- messageId
- chatId
- role
- content
- tokenCount
- createdAt
```

后面会增加最重要的第四个 entity：

```text
Run
```

这是这道题非常值得观察的 modeling insight。

---

# 3. API 第一版

```http
POST /chats → { chatId }

POST /chats/{chatId}/messages

Body:
{
  "content": "Explain LSM tree"
}

GET /chats?cursor=...
GET /chats/{chatId}/messages?cursor=...
```

为什么 cursor pagination？

因为：

```text
heavy user → thousands of chats
long conversation → thousands of messages
```

不要一次全部返回。

一个小 security signal： userId 应来自 authenticated identity/session，而不是信任 request body 里的 userId。

但 authentication 本身不是这题主线，不要让 candidate 在 JWT 上浪费 10 分钟。

---

# 4. Naive HLD：先设计一个会工作的版本

```text
Web Client
    |
    v
API Gateway
    |
    v
Chat Service
   /       \
  v         v
Postgres   Inference Service
               |
               v
              GPU
```

职责：

### Chat Service

```text
chat/message CRUD
load conversation
assemble prompt
invoke inference
persist response
```

最好是 stateless application tier，可以 horizontal scale。

### Postgres

System of record：

```text
Chats
Messages
later: Runs
```

这题并不要求 Postgres；DynamoDB/Cassandra 等都可以，只要 candidate 能解释 access pattern 和 trade-off。

它的全名是 PostgreSQL，是一种非常常见的关系型数据库（relational database）。

在这道 Design ChatGPT 题里，你先不用把它想复杂。把它理解成：Postgres = ChatGPT 后台真正长期保存聊天记录的数据库。

#### 在这道题里 Postgres 到底存什么？

假设你打开 ChatGPT，新建一个聊天：

User: 什么是 Redis？
Assistant: Redis 是一种……

后台需要把这些东西永久记下来。否则你明天重新打开网页，conversation 就没了。

所以数据库里可以有：

Postgres
│
├── users
│
├── chats
│
├── messages
│
└── runs

例如 chats：

chat_id     user_id     title                 created_at
---------------------------------------------------------
123         Eva         System Design         2026-09-22
456         Eva         Python Practice       2026-09-21

messages：

message_id   chat_id   role        content
--------------------------------------------------------
001          123       user        什么是 Redis？
002          123       assistant   Redis 是一种...
003          123       user        那 Redis Stream 呢？
004          123       assistant   Redis Stream 是...

于是你明天打开 chat_id=123：

SELECT *
FROM messages
WHERE chat_id = 123
ORDER BY created_at;

就可以把以前的 conversation 找回来。

这正是原题的设计：Postgres 保存 chats 和 messages，作为系统的持久化存储。

#### 那句话 “System of record” 是什么意思？

这个词在 System Design 面试里非常重要。

System of Record = 最终权威数据源 / 正式账本。

大白话：大家意见不一致的时候，我最终相信谁？答案就是 System of Record。

例如我们的 architecture 后来有：

#### Inference Service

GPU worker pool。

关键 architecture insight：

```text
Chat tier = cheap CPU/stateless tier
Inference tier = expensive GPU-bound tier
```

所以必须分开 scale。

---

# 5. Functional Requirements

## Requirement 1: Users should be able to send a prompt and receive an AI-generated response

<img width="1275" height="536" alt="image" src="https://github.com/user-attachments/assets/40bc9833-964d-49dd-a669-2668f1bf7d10" />

The user types a prompt, and the client sends a POST request to /chats/{chatId}/messages.

The API Gateway authenticates the request and forwards it to the Chat Service.

The Chat Service writes the user's message to the messages table.

The Chat Service makes a synchronous call to the Inference Service, which runs the prompt through the model and returns the full completion once it's done.

The Chat Service writes the assistant message back to the messages table and returns it to the client.

Functional requirements 满足了。但是现在 interviewer 应该问： “What is wrong with this design?”

至少两个问题：

```text
Problem 1: no streaming → terrible TTFT
Problem 2: Chat Service directly sends work to GPU → no admission control / scheduling
```
这就是整个后半场的入口。

## Requirement 2:  Chat History Read Path（历史记录读取） 和 Context Carry-over（上下文延续）

<img width="1269" height="564" alt="image" src="https://github.com/user-attachments/assets/6ea0f1db-786c-4445-a3fe-240406c07674" />

用户希望第二天回来后，能够看到过去的聊天记录，打开某个旧对话后继续聊天，并让模型表现得像“记得”之前聊过的内容。
这里实际上需要解决两个问题：Chat History Read Path（历史记录读取） 和 Context Carry-over（上下文延续）。

不需要引入新的服务，可以直接利用现有的 Postgres chats/messages 表 + Chat Service。对于历史记录，提供 GET /chats 获取用户的聊天列表，并按照最近活跃时间排序，通过 cursor pagination 支持 sidebar 分页加载；
提供 GET /chats/{chatId}/messages 获取某个 conversation 的历史消息，同样使用 cursor pagination，避免一次加载一个超长 conversation 的所有消息。

对于上下文延续，当用户在已有 chatId 中发送新消息时，Chat Service 从 Postgres 查询该 chat 的历史 messages → 按创建时间排序 → 保留 user/assistant role 拼接历史消息和新的 user message 
→ 将完整 prompt 发送给 Inference Service → 得到模型回复 → 把新的 assistant message 写回 messages 表。
因此模型本身实际上并没有永久“记忆”，而是系统在每一次 inference 前重新把历史 conversation 放进 prompt，从而让模型表现得像记得之前的内容。
这是最简单可行的设计，但存在两个明显问题：
① Context Window： conversation 足够长后，完整历史会超过模型最大上下文长度；
② Cost/Latency： 每一轮都重新发送完整 history，input tokens 会越来越多，因此成本和 latency 都会随 conversation 增长。
后续可以通过 summarization（压缩旧历史） 和 prefix caching（缓存重复的历史前缀） 来优化这两个瓶颈。



---

# 6. Deep Dive: 

# Deep Dive #1：Token Streaming

Streaming LLM tokens is a textbook realtime updates problem. 
The browser needs a live push channel from the server. 
The backend needs a way to get each token from the worker that generated it over to the server holding the user's connection.
The same transport options (long-polling, SSE, WebSockets) and the same backend fanout show up in live comments, collaborative editing, and live dashboards.


## 6.1. 为什么 polling 不好

Polling 的本质是：Client 主动、周期性地向 Server 发请求。

```text

Client                         Server
  |                              |
  | ------ GET /status --------> |   Client 发起 polling request
  | <------- response ---------- |   Server 立即返回当前状态
  |                              |
  |       wait 2 seconds         |
  |                              |
  | ------ GET /status --------> |
  | <------- response ---------- |
  |                              |
  |       wait 2 seconds         |
  |                              |
  | ------ GET /status --------> |
  | <------- response ---------- |

可以简化成：

Client  ==================>  Server
        client → server
```

最笨的方法：

```text
Client → GET /run/123 every 300ms
```

假设 120k concurrent streams：

```text
120,000 / 0.3 ≈ 400,000 polls/sec
```

而大量请求：

```text
“有新 token 吗？”
“No.”
```

浪费巨大。

另外 TTFT 被 polling interval 额外限制：

```text
token at t=100ms
next poll at t=300ms
→ user waits extra 200ms
```

而且 token 会一坨一坨出现。

结论：**Streaming generation is a server-push problem, not a polling problem.**

<img width="1281" height="498" alt="image" src="https://github.com/user-attachments/assets/219ce383-1d3c-44a6-a747-0bd9fefffa5e" />

---

## 6.2. WebSocket 

WebSocket 本质是：Client 和 Server 建立一个长期保持的双向连接（persistent, bidirectional connection）。连接建立后，双方都可以随时主动发消息，不需要 Client 不断 polling。

```text

Client                              Server
   |                                   |
   | ---- HTTP Upgrade Request ------> |
   | <--- 101 Switching Protocols ---- |
   |                                   |
   | ===== WebSocket Connection ====== |
   |                                   |
   | -------- message ---------------->|
   | <--------------- message -------- |
   | <--------------- message -------- |
   | -------- message ---------------->|
   |                                   |
   | ===== connection stays open ===== |

简化成：

Client <================> Server
       bidirectional
```

适合：

```text
multiplayer games
collaborative editing
bidirectional realtime messaging
```

优点：

- full duplex
- low latency
- flexible

缺点：

- stateful persistent connection
- protocol upgrade
- more connection/proxy complexity
- 对本题可能能力过剩

---

## 6.3. Server Sent Events

Server-Sent Events（SSE） 本质是：Client 建立一个长期 HTTP 连接，之后 Server 可以持续通过这个连接向 Client 推送事件/数据。

和 WebSocket 最大区别：SSE 主要是单向 Server → Client，而 WebSocket 是双向通信。

```text

Client                              Server
   |                                   |
   | ---- GET /events ---------------> |
   |                                   |
   | <--------- event/data ----------- |
   | <--------- event/data ----------- |
   | <--------- event/data ----------- |
   |                                   |
   | ===== HTTP connection stays open =|

Client <================ Server
       server → client
```

Server-Sent Events 是 one-way server push。

这恰好符合 generation：

```text
Prompt: POST request
Tokens: server → client stream
Cancel: another POST request
```

所以 candidate 说：“I’d use SSE because generation traffic is predominantly server-to-client.” 这是很好的 reasoning。

但作为 interviewer 不要把 “SSE” 当唯一正确答案。

如果 candidate 选择 WebSocket，并能解释：

```text
we may later support bidirectional realtime controls
we already operate WebSocket infrastructure
we want one unified channel
```

也是合理答案。

真正评分的是： **能不能解释 transport choice，而不是能不能猜中标准答案。**

## 简要比较三种模式：

```text
Polling:
Client ---- HTTP Request ----> Server
Client <--- HTTP Response ---- Server
       重复很多次


SSE:
Client ---- HTTP Request ----> Server
Client <===================== Server
        HTTP 长连接
        Server 持续 push


WebSocket:
Client ---- HTTP Upgrade ----> Server
Client <--- 101 Upgrade ------ Server

Client <=====================> Server
        WebSocket Protocol
        双向长连接
```

Polling = repeated HTTP requests；SSE = long-lived HTTP connection；WebSocket = starts with HTTP handshake, then upgrades to the WebSocket protocol.

HTTP 和 WebSocket 是不同的应用层通信协议。

```text
HTTP:
Client -------- request -------> Server
Client <------- response ------- Server

典型模式：request → response


WebSocket:
Client <=======================> Server
        persistent connection
        双方随时发 message

典型模式：bidirectional communication
```
不过它们有关系：WebSocket 通常先通过 HTTP 建立连接并请求 Upgrade，然后切换成 WebSocket protocol。

---

# 6.4.后端内部service之间streaming：gRPC

外部：

```text
Chat Service
      |
     SSE
      |
 Browser
```

内部：

```text
GPU Worker
    |
server-streaming gRPC
    |
Chat Service
```

这里的 gRPC 可以先理解成：**gRPC = 后端服务之间通信的一种 RPC 框架。它通常使用 HTTP/2 + Protocol Buffers，而且天然支持 streaming。**

在这道 LLM Chat System Design 里，它主要负责 Inference Service → Chat Service 的 token streaming。

先看整个链路, 模型生成一个回答的时候，实际上有两段连接：

```text
Browser              Chat Service              Inference Service
   |                      |                           |
   |                      | ---- gRPC request ------> |
   |                      |                           |
   |                      | <==== token = "The" ===== |
   | <==== SSE "The" ==== |                           |
   |                      | <==== token = "answer" == |
   | <==== SSE "answer" = |                           |
   |                      | <==== token = "is" ====== |
   | <==== SSE "is" ===== |                           |
```
所以：

Inference Service =====gRPC=====> Chat Service =====SSE=====> Browser

这里 gRPC 用于后端内部通信，SSE 用于 Chat Service → Browser。

### gRPC 到底是什么？RPC = Remote Procedure Call。

大白话就是：像调用本地函数一样调用另一个服务器上的函数。

例如 Chat Service 想让 Inference Service 生成回答，概念上像：generate(prompt)

但 generate() 实际并不在 Chat Service 机器上，而在：

Chat Service                     Inference Service

generate(prompt)  -------------> generate(prompt)

gRPC 帮你处理底层的网络通信。通常会用 Protocol Buffers（protobuf） 定义双方的 typed contract，例如概念上：

service InferenceService {
    rpc Generate(Prompt) returns (stream Token);
}

最值得注意的是：returns (stream Token)

意思就是：Chat Service 发一次 request，Inference Service 可以持续返回很多个 Token message。

#### 为什么这里不能用普通 HTTP request/response？
因为普通http没有streaming功能，而是一大坨

#### 为什么内部不用 WebSocket？

WebSocket 当然也能 streaming：

Chat Service <=============> Inference Service

但这里并不需要真正的双向聊天。

---

# 7. 重点：为什么需要 Run Entity？

这是一个非常值得拿来判断 candidate modeling maturity 的点。

目前数据库可能只有：

User
Chat
Message

为什么 Message 不够？ 其中 Message 更适合表示已经存在的聊天内容：

Message
- messageId
- chatId
- role: user / assistant
- content: "Here is the answer..."

但用户发送问题之后，assistant answer 并不是马上存在的。

中间可能经历：
```text
User sends message
       ↓
waiting in queue
       ↓
model starts inference
       ↓
token token token...
       ↓
      ???
   /   |    \
done failed cancelled
```

比如模型生成到一半："The capital of France is..."

突然 inference worker crash 了。这时候你不能说已经有一个完整的 Assistant Message，因为生成过程失败了。

## 7.1 所以需要一个新的 entity：Run

**Run = one attempt to generate an assistant response，也就是：一次生成 assistant response 的尝试。**

### Run 有自己的 lifecycle

```text
Run
 ├── runId
 ├── chatId
 ├── messageId
 ├── status
 ├── model
 ├── inputTokens
 └── outputTokens
```

```text
其中 status：
queued
   ↓
streaming
   ↓
 ┌───────────────┐
 ↓       ↓       ↓
done   failed  cancelled
```


一个例子：
```text
runId = 123
chatId = abc
messageId = user_msg_456 //哪个 user message 触发了这次 generation
status = streaming
model = gpt-x
inputTokens = 1200
outputTokens = 350 
```

```text
User Message
     |
     +---- Run #1 → failed
     |
     +---- Run #2 → done
                       |
                       ↓
               Assistant Message
```

核心 distinction：

```text
Message = conversation artifact
Run = one generation attempt / execution lifecycle
```
Message 是最终聊天记录；Run 是产生这个结果的一次 execution attempt。
这和很多异步系统里的 Job Attempt 很像。

## 7.2 API 因此被拆成两步

以前：

```http
POST /messages
(wait 30 sec) → complete response
```
问题是 Client 要等整个 inference 完成。

现在有了 Run，POST 不负责等结果。

第一步：创建任务

```http
Client
   |
   | POST /chats/123/messages
   | {"content": "Explain WebSocket"}
   v
Chat Service
   |
   | save user message
   | create Run
   v
Postgres

Client <--- { runId: "run_789" }
```
POST /chats/{chatId}/messages → 生成了一个run就create了一个{ runId } 立即返回{
  "runId": "run_789"
}

第二步： Client 用 runId 建立 SSE

```http
GET /runs/{runId}/stream
```

Client 拿到：runId = run_789

再请求：GET /runs/run_789/stream

为什么是 GET？因为浏览器原生：new EventSource(url)建立 SSE 时使用的是 GET request。

所以作者特意强调：Keeping that stream on a GET matters because the browser's native EventSource API only opens GET requests.

这样：

```text
Create work ≠ Observe work
```

**这是一个很通用的 long-running-task design pattern。**

## 7.3 为什么 runId 特别重要？

因为之后所有异步操作都可以围绕它。

例如用户点：Stop generating

系统可以：POST /runs/run_789/cancel

找到：run_789，然后取消对应 inference。

Retry：Run #789 → failed
```text
Retry
   ↓
Run #790 → queued
```

Queue：
```text
run_790
   ↓
Queue
   ↓
Worker
```

Billing：
```text
run_790

inputTokens  = 10,000
outputTokens = 800
model        = GPT-X
```

都可以通过 Run 来追踪。所以作者说：queue、workers、cancellation path 全部 refer to the same run.

---

# 8. Deep Dive #2：Chat Service 挂了怎么办？

现在：

```text
GPU Worker
   |
 gRPC
   |
Chat Service A
   |
 SSE
   |
Client
```
这个可以工作，但是one fixed server sits between this user and the model for the full 30 seconds. 
The Chat Service instance holding the SSE connection is also the one holding the gRPC stream from the worker, 
so one specific instance has to sit in the middle for the entire generation. 
Our Chat Service tier is stateless, horizontally scaled behind a load balancer, and redeployed all day long, which makes that instance disappearing mid-generation routine.
What we want is to separate the worker producing tokens from the Chat Service instance delivering them. 
The worker shouldn't need to know which instance is holding the user's connection, 
and when a client reconnects and lands on a different instance, that instance should be able to pick up the same run where the last one left off.

如果 Chat Service A deploy/crash：GPU continues generating BUT client connection disappears

Client reconnect 可能被 LB 发到：Chat Service B，B 不知道刚才的 token。

这说明：**producer 和 delivery server 被绑死了。** 我们需要 decouple。

## 8.1 第一反应：Redis Pub/Sub

<img width="1277" height="590" alt="image" src="https://github.com/user-attachments/assets/59061f3a-9d54-4326-90be-8000185770bd" />

变成：

```text
GPU Worker
     |
 publish token
     v
Redis Pub/Sub
     |
 subscribe
     v
Chat Service
     |
    SSE
     v
Client
```

channel：run:{runId}

优点：
worker 不关心哪个 Chat Service

Chat Service 不关心哪个 GPU worker

这就是 decoupling。

但是 interviewer 马上追：“What happens during reconnect?”

###  Pub/Sub 最大的问题：它没有 replay，没有buffer存东西

假设：

```text
token 1
token 2
token 3

Chat Service crashes

token 4   ← nobody subscribed
token 5   ← nobody subscribed
token 6   ← nobody subscribed

new Chat Service subscribes

token 7
token 8
```

用户看到：1 2 3 7 8，4–6 永久消失。

Redis Pub/Sub： **fire-and-forget**

只给当时在线的 subscriber。

所以它解决：routing decoupling
但没有解决：replay / catch-up

这是很好的 interviewer trap：“You said Pub/Sub solves reconnect. Does it really?”

---

## 8.2 Redis Streams

需要的是：

```text
append-only short-lived log
```

每个 token：

```text
XADD run:123 * token="hello"
```

产生 ID：

```text
1700000000-0
1700000000-1
...
```

Chat Service：

```text
XREAD from lastSeenId
```

于是：

```text
Worker
   |
  XADD
   v
Redis Stream
   |
 XREAD
   v
Chat Service
   |
  SSE
   v
Client
```

Client/Chat Service 记住：

```text
last seen sequence / stream ID
```

断线：

```text
lastSeen = 105
```

重连：

```text
give me entries > 105
```

先 catch up：

```text
106
107
108
```

然后继续 live stream。

---

### Redis Stream 是不是 system of record？

**不是。**

这点一定要问。

原题 architecture：

```text
Redis Stream
= temporary streaming state

Postgres
= durable conversation state
```

generation 完成后：

```text
complete assistant message
        ↓
     Postgres
```

Redis stream：

```text
MAXLEN
TTL
```

完成后很快回收。

为什么？

如果永久保存每个 token：

```text
120k streams
× thousands of token entries
× metadata
```

成本和复杂度没有必要。

题目明确不要求：

> durable persistence of every token.

所以：

> **Redis Stream protects short reconnect gaps; Postgres protects the final conversation.**

---

### 为什么 stream delta，而不是 full text snapshot？

错误：

```text
H
He
Hel
Hell
Hello
...
```

假设 N tokens。

传输量：

```text
1 + 2 + 3 + ... + N
≈ O(N²)
```

正确：

```text
H
e
l
l
o
```

即：

> **token delta / chunk delta**

总量 O(N)。

Senior candidate 如果主动说到这一点是很好的 bandwidth-awareness signal。

---

## 完整 streaming path

```text
Client
   |
 POST prompt
   v
Chat Service
   |
 create Message + Run
   |
 return runId
   v
Client
   |
 GET /runs/{id}/stream (SSE)
   v
Any Chat Service instance
   |
 XREAD
   v
Redis Stream <---- XADD ---- GPU Worker
```

最终：

```text
GPU Worker
    |
complete assistant message
    v
Postgres
```

---

# 9.Deep Dive #3：GPU Scheduling

现在隐藏着一句危险的话：

```text
Chat Service sends prompt to an inference worker
```

面试官应该问：

> “What if every worker is busy?”

GPU 不像普通 CPU web tier 可以瞬间 autoscale。

所以：

```text
Chat Service
    |
    v
Request Queue
    |
    v
GPU Worker Pool
```

Worker pull：

```text
I have capacity
→ pull next request
```

而不是 front end 强推。

---

# 21. Queue 到底解决什么？

不是简单一句：

> “Queue makes system scalable.”

更准确：

> **Queue decouples bursty arrival rate from bounded processing rate.**

假设：

```text
incoming = temporarily 20k req/sec
GPU service capacity = 15k req/sec
```

短暂 burst：

```text
Queue absorbs 5k/sec backlog
```

burst 过去：

```text
GPU drains backlog
```

于是：

```text
temporary overload
→ increased queue latency
```

而不是：

```text
temporary overload
→ immediate failure storm
```

---

# 22. 但 Queue 不是魔法：sustained overload

这是面试官一定应该追问的。

如果：

```text
arrival λ = 20k/s
service μ = 15k/s
```

持续一分钟：

```text
backlog += 5k × 60
        = 300k jobs
```

持续十分钟：

```text
3 million jobs
```

queue 只是把 failure 从：

```text
server overload
```

变成：

```text
unbounded waiting
```

所以必须有：

```text
Admission Control
Backpressure
Queue bound
Timeout / rejection
Capacity-aware scheduling
```

Senior candidate 应该意识到：

> **A queue handles bursts, not permanent capacity shortage.**

这是一个非常重要的 grading point。

---

# 23. Admission Control

系统应该能说：

```text
“We are too busy.”
```

而不是：

```text
“Sure!”
→ queue for 5 minutes
```

可以根据：

```text
queue depth
estimated wait time
tier
user quota
GPU utilization
```

决定：

```text
accept
queue
degrade
reject 429/503
```

这叫：

> **load shedding / admission control**

作为 interviewer，candidate 如果只会不断加 queue、cache、replica，而不讨论 overload behavior，通常还没有达到很成熟的 Senior 系统思维。

---

# 24. GPU 为什么需要 batching？

这是这道题最 AI-infra 的部分。

非常大白话：

GPU memory 里放着巨大的 model weights。

每生成一个 token，需要使用大量 weights 做 forward pass。

如果只服务一个 sequence：

```text
load/use huge model weights
→ produce 1 token
```

GPU 的 arithmetic capacity 没被充分利用。

如果同时处理很多 sequences：

```text
same model weights
     ↓
sequence A → next token
sequence B → next token
sequence C → next token
...
```

一次 weight movement 可以服务更多计算。

这就是 batching 带来的 throughput 提升。

---

# 25. Prefill vs Decode —— interviewer 最好额外知道

原材料没有重点展开，但你作为 interviewer 应该知道这个 distinction。

LLM inference 粗略分：

## Prefill

处理整个 input prompt：

```text
"Explain distributed locks ..."
```

一次处理很多 input tokens。

通常更偏 compute-heavy。

## Decode

之后：

```text
token 1
token 2
token 3
...
```

autoregressive：

```text
next token depends on previous tokens
```

所以一步一步生成。

Decode 常受到 memory bandwidth / KV cache 等因素强烈影响。

候选人不需要一定主动讲 prefill/decode，但如果岗位偏 AI infra，这可以成为很好的深挖方向。

---

# 26. Fixed Batching 的问题

假设 batch：

```text
A → 10 tokens
B → 20 tokens
C → 2000 tokens
D → 50 tokens
```

fixed batch 如果必须一起结束：

```text
A done
B done
D done

but batch waits for C
```

大量 capacity 被浪费。

---

# 27. Continuous Batching

核心：

> **谁完成谁立即退出，新 request 立即补进 batch。**

例如：

```text
t0:
[A B C D]

A finishes

t1:
[E B C D]

B finishes

t2:
[E F C D]
```

batch 尽量保持满。

生产 inference engines（例如 vLLM/TGI 类系统）会使用类似思想提高 throughput。

一句话：

> **Queue keeps workers fed; continuous batching keeps the GPU itself fed.**

---

# 28. Latency vs Throughput Trade-off

batch 越大：

```text
GPU utilization ↑
throughput ↑
```

但为了凑 batch：

```text
queue wait ↑
TTFT ↑
```

所以不能无限追求最大 batch。

Scheduler 要在：

```text
TTFT
throughput
GPU utilization
fairness
```

之间权衡。

这是非常好的 Staff/Senior follow-up：

> “Would you always maximize batch size?”

正确答案应该是：

> No.

---

# 29. Deep Dive #4：Multi-Tenant Fairness

现在有：

```text
Free
Plus
Pro
```

所有人共享有限 GPU。

问题：

```text
User A:
100 concurrent 30k-token requests

User B:
1 short question
```

如果 FIFO：

```text
A 可以占满 queue / GPU
```

所以需要 fairness。

---

# 30. 为什么 global rate limit 不够？

例如：

```text
Global limit = 20k requests/sec
```

某个用户：

```text
19k requests/sec
```

剩下所有用户：

```text
1k
```

global rate limit 并没有解决 noisy neighbor。

---

# 31. Per-user concurrency limit

例如：

```text
Free → 1 active run
Plus → 5
Pro → 20
```

Redis：

```text
active_runs:{userId}
```

开始：

```text
INCR
```

结束/cancel：

```text
DECR
```

这至少防止单个用户独占 worker pool。

但还不够。

---

# 32. 为什么 request count 不是 GPU cost？

两个请求：

```text
Request A:
input 20 tokens
output 30 tokens

Request B:
input 25,000 tokens
output 10,000 tokens
```

都是：

```text
1 request
```

成本却完全不同。

所以：

> **rate-limit the scarce resource, not merely the API call.**

本题 proxy：

```text
tokens
```

---

# 33. Token-based quota

可以：

```text
Token Bucket per user
```

比如：

```text
Free bucket
Plus bucket
Pro bucket
```

tier 决定：

```text
capacity
refill rate
concurrency cap
queue priority
```

Input token 数在 prompt assembly 后已知。

Output token 未知。

怎么办？

---

# 34. Reserve max output

例如：

```text
input = 2,000 tokens
max_output = 4,000
```

admission 时 reserve：

```text
6,000
```

最后实际：

```text
output = 1,200
```

退回：

```text
2,800
```

好处：

> 不会生成到一半突然发现 quota 没了，然后硬砍 response。

坏处：

> worst-case reservation 比较保守，会降低用户可并发吞吐。

这就是标准 trade-off。

---

# 35. Tier-aware Priority Queue

现在 queue：

```text
Priority Queue
```

例如概念上：

```text
Pro
Plus
Free
```

但 **strict priority 是危险的**。

如果 Pro 永远很多：

```text
Free → starvation
```

所以生产系统更可能使用：

```text
weighted fair queuing
reserved capacity
aging
per-tier quotas
```

例如：

```text
60% paid
30% free
10% flexible
```

或者 dynamic weights。

面试里 candidate 只要主动意识到 starvation，就是很强的 signal。

---

# 36. Fairness 不等于 Priority

这是你作为 interviewer 很值得掌握的 distinction：

```text
Priority
= 谁先

Fairness
= 谁不能无限饿死别人

Quota
= 谁最多能用多少

Admission control
= 系统什么时候不再接新工作

Scheduling
= 接下来的 GPU capacity 分给谁
```

很多 candidate 会把这些混成“rate limiter”。

你可以据此追问。


|      | Load Balancer                | Rate Limiter                |
| ---- | ---------------------------- | --------------------------- |
| 大白话  | **这批请求该分给谁？**                | **这个请求该不该放进去？**             |
| 目的   | 分散流量，避免某台 server 太忙          | 限制流量，防止过载/滥用                |
| 动作   | 转发请求                         | 允许或拒绝/延迟请求                  |
| 常见依据 | server load、round robin、健康状态 | user/API key/IP 的 QPS、quota |
| 超限结果 | 换一台 server                   | `429 Too Many Requests`     |

```text
                  Rate Limiter
                       |
Users -------> 请求能不能进？
                       |
                    allowed
                       ↓
                 Load Balancer
                 /     |      \
                ↓      ↓       ↓
             Server1 Server2 Server3
```
---

# 37. Deep Dive #5：Conversation 越来越长

Naive：

```text
Turn 1:
[A]

Turn 2:
[A B]

Turn 3:
[A B C]

Turn 50:
[A B C ... 50]
```

每次重新发送整个 conversation。

两个问题：

```text
1. Input processing cost grows
2. Eventually exceeds context window
```

---

# 38. 最简单方案：Truncation

只留：

```text
last N messages
```

优点：

```text
simple
bounded context
bounded cost
```

缺点：

```text
assistant suddenly forgets old facts
```

所以只能算 baseline。

---

# 39. Prefix / KV Caching

这是本题很重要的高级点。

连续 conversation：

### Turn 1

```text
System
A
```

### Turn 2

```text
System
A
B
```

### Turn 3

```text
System
A
B
C
```

大量 prefix 完全一样。

LLM 处理 token 后会产生 attention 的 intermediate state：

```text
KV cache
```

如果 prefix 不变：

```text
System + A + B
```

没必要每次重新计算。

可以 reuse cached prefix state，只计算：

```text
new tail
```

所以：

```text
prefix caching
→ lower prefill compute
→ lower latency
→ lower cost
```

---

# 40. Prefix cache 最大的限制

不是无限 memory。

GPU memory 还需要：

```text
model weights
active KV caches
batch working state
```

所以 prefix cache 会 eviction：

```text
LRU-like
```

用户隔一天回来：

```text
cache cold
→ rebuild
```

因此它是：

```text
performance optimization
```

不是：

```text
durable memory
```

---

# 41. Conversation-aware routing

既然：

```text
Worker A already has Chat 123 prefix cached
```

下一 turn 最好：

```text
Chat 123 → Worker A
```

而不是：

```text
→ Worker B
```

这叫：

```text
cache affinity / conversation-aware routing
```

但注意新的 trade-off：

```text
cache locality
vs
load balancing
```

如果 A 已经满了：

```text
wait for warm A?
or route to cold B?
```

这就是很好的高级追问。

---

# 42. Prefix cache 解决不了 context-window ceiling

即使：

```text
1 million old tokens are free to recompute
```

如果模型 context window 只有：

```text
128k
```

还是放不进去。

所以需要：

```text
Summarization
```

---

# 43. Rolling Summary

Prompt 变成：

```text
System Prompt

Summary of old history:
- user is building X
- decided Y
- constraint Z

Recent turns verbatim:
Turn 47
Turn 48
Turn 49
Turn 50

New prompt
```

因此：

```text
old history → compressed
recent history → exact
```

这是：

```text
bounded context
+
reasonable memory fidelity
```

---

# 44. Summarization 的问题

不是免费的：

```text
extra model call
```

也不是 lossless：

```text
old detail may disappear
```

还有一个很 subtle 的 interaction：

如果每轮都 rewrite summary：

```text
prefix changes
→ prefix cache invalidated
```

所以可能：

```text
summary every K turns
```

而不是每 turn。

这是一个非常漂亮的 cross-layer trade-off：

```text
memory quality
vs
context size
vs
prefix cache stability
vs
cost
```

---

# 45. Cancellation

用户点：

```text
Stop generating
```

SSE 是：

```text
server → client
```

所以不能指望 SSE 自己承担 client control path。

单独：

```http
POST /runs/{runId}/cancel
```

Chat Service：

```text
Run.status = CANCELLED
```

然后向 worker 发：

```text
cancel signal
```

worker 在 token/batch boundary 检查：

```text
cancelled?
→ remove sequence
```

立即释放 GPU capacity。

---

# 46. Disconnect != Cancel

这是很重要的 semantics。

用户 Wi-Fi 断：

```text
SSE disconnect
```

不应该：

```text
cancel generation
```

因为用户可能马上 reconnect。

所以：

```text
network disconnect
≠
user intent to cancel
```

generation 可以继续。

Reconnect：

```text
Redis Stream catch-up
```

如果已经结束：

```text
fetch final Message from Postgres
```

---

# 47. Final Architecture

```text
                         +----------------------+
                         |      PostgreSQL      |
                         | Chat / Message / Run |
                         +----------+-----------+
                                    ^
                                    |
                                    |
+---------+       +-------------+   |
| Browser |------>| API Gateway |---+
+----+----+       +------+------+   
     |                   |
     | POST prompt       v
     |            +-------------+
     |            | Chat Service|
     |            |  stateless  |
     |            +------+------+ 
     |                   |
     |                   | admission / quota
     |                   v
     |            +------------------+
     |            | Tier-aware Queue |
     |            +--------+---------+
     |                     |
     |                     v
     |             +---------------+
     |             | GPU Scheduler |
     |             +-------+-------+
     |                     |
     |          +----------+----------+
     |          |                     |
     |          v                     v
     |      +-------+             +-------+
     |      | GPU A |             | GPU B |
     |      +---+---+             +---+---+
     |          |                     |
     |          +----------+----------+
     |                     |
     |                  XADD token deltas
     |                     v
     |              +--------------+
     +-- SSE <------+ Redis Stream |
                    | run:{runId}  |
                    +--------------+
```

GPU serving layer：

```text
Priority scheduling
+ continuous batching
+ prefix/KV caching
+ cancellation
```

Chat layer：

```text
conversation persistence
prompt assembly
summarization
quota/admission
```

Streaming layer：

```text
SSE
Redis Streams
resume sequence
```

---

# 48. End-to-End：一次 prompt 到底发生什么？

假设用户：

```text
“Explain consistent hashing”
```

## Step 1

```text
POST /chats/123/messages
```

Chat Service：

```text
save User Message
```

## Step 2

load：

```text
summary
recent turns
system prompt
```

assemble prompt。

## Step 3

tokenize / calculate input token count。

## Step 4

check：

```text
user quota
concurrency
tier
system capacity
```

## Step 5

create：

```text
Run 987
status = QUEUED
```

return：

```json
{"runId": 987}
```

## Step 6

Client：

```text
GET /runs/987/stream
```

SSE established。

## Step 7

generation request：

```text
→ priority queue
```

## Step 8

GPU scheduler：

```text
select worker
possibly favor warm prefix
```

## Step 9

worker 加入 continuous batch。

## Step 10

model generates token：

```text
"Consistent"
```

worker：

```text
XADD run:987 token=Consistent
```

## Step 11

Chat Service：

```text
XREAD
```

然后：

```text
SSE → Browser
```

## Step 12

generation 完成：

```text
persist complete Assistant Message
Run.status = DONE
record input/output tokens
refund unused token reservation
```

## Step 13

Redis Stream：

```text
TTL expires
```

清理。

---

# 49. Failure Matrix —— 面试官最好能随手追

| Failure | Expected behavior |
|---|---|
| Browser disconnect | generation continues; reconnect SSE |
| Chat Service dies | reconnect to another instance + resume Redis Stream |
| Redis Pub/Sub gap | unacceptable if no replay; motivate Stream/log |
| Redis Stream loses temporary data | final message remains durable in DB once complete; live recovery may degrade |
| GPU worker dies mid-generation | Run must fail/retry according to serving semantics; candidate should discuss whether regeneration can reproduce exact prefix |
| Queue overload | admission control / load shedding |
| One user floods system | per-user concurrency/token quota |
| Paid traffic floods system | avoid starving free users via weighted/reserved capacity |
| User presses Stop | explicit cancellation, reclaim GPU |
| Conversation too long | summary/truncation/retrieval |
| Prefix cache miss | recompute prefix; correctness unaffected |
| DB temporarily unavailable | candidate should discuss write/read failure semantics rather than silently losing final state |

特别注意 GPU worker mid-generation：

> **“resume from exact token” 并不像 Chat Service reconnect 那么简单。**

如果 inference worker 自己死了，它的 live model/KV state 可能一起没了。重新在另一 worker 上恢复通常可能需要重建 prompt/prefix，甚至重新生成。Redis Stream 可以保存“已经给用户看的 token”，但这并不自动保存模型内部 execution state。

这是很适合 interviewer 区分“stream transport fault tolerance”和“inference execution fault tolerance”的地方。

---

# 50. Redis Stream 的一个 subtle point

Candidate 说：

> “Redis Streams gives exactly-once tokens.”

你应该警觉。

Redis Stream 可以帮助：

```text
replay
sequence
dedup by ID
```

但 network reconnect 本身仍可能造成：

```text
client 收到了 token
ACK/lastSeen 没持久化
connection dies
replay token
```

所以 client 最好根据：

```text
sequence ID
```

deduplicate。

更准确：

> **At-least-once delivery + sequence-based dedup can provide exactly-once-like rendering.**

不要随便承诺 distributed exactly-once。

---

# 51. 一个更深入的 Scheduler 思维模型

Scheduler 实际上可能优化多个 objective：

```text
minimize TTFT
maximize GPU utilization
maximize tokens/sec
respect tier priority
avoid starvation
preserve cache locality
respect KV-memory limits
```

这些目标可能冲突。

例如：

```text
Request A
warm cache on GPU1

GPU1 busy
GPU2 idle but cold
```

选择：

```text
wait GPU1
→ better cache reuse
→ worse TTFT

route GPU2
→ worse compute cost
→ better TTFT
```

真正成熟的 candidate 会讨论这种 trade-off，而不是说：

> “Use load balancer.”

---

# 52. 面试官追问题库

下面是你实际 interview 时最有价值的部分。

## Level 1：基础

### Q1
Why not return the full response over normal HTTP?

期待：

```text
bad TTFT
poor UX
long-held request
streaming better
```

### Q2
SSE vs WebSocket?

期待：

```text
SSE one-way server push
WebSocket bidirectional
generation mostly one-way
```

### Q3
Why separate Chat Service from Inference Service?

期待：

```text
different resource profiles
CPU/stateless vs GPU/expensive
independent scaling
```

---

# 53. Level 2：Senior

### Q4
Chat Service dies halfway through generation. What happens?

期待 candidate 发现：

```text
direct gRPC → Chat Service coupling
```

然后提出：

```text
intermediate stream/log
reconnect/resume
```

### Q5
Why isn't Redis Pub/Sub sufficient?

期待：

```text
no history
messages during subscriber gap are lost
```

### Q6
Why Redis Stream?

期待：

```text
append-only
IDs
resume after last-seen
short-lived replay
```

### Q7
Why not store every token in Postgres?

期待：

```text
write amplification
huge write QPS
unnecessary durability
DB is system of record for final message
```

---

# 54. Level 3：GPU / AI Infra

### Q8
Why queue before GPUs?

不要接受只有：

> scalability.

期待：

```text
bounded expensive worker pool
burst smoothing
pull-based capacity
decouple arrival from service rate
```

### Q9
What if queue grows forever?

这是 Senior 分水岭。

期待：

```text
queue doesn't solve sustained overload
admission control
backpressure
load shedding
bounded wait
```

### Q10
Why continuous batching?

期待：

```text
GPU throughput
different sequence lengths
replace completed sequences immediately
keep batch full
```

### Q11
Why not make batch size enormous?

期待：

```text
throughput vs latency
queueing delay
KV memory constraints
TTFT
```

---

# 55. Level 4：Fairness

### Q12
Why isn't requests-per-second a good quota?

期待：

```text
requests have wildly different token cost
```

### Q13
How do you prevent one user from taking the whole cluster?

期待组合：

```text
per-user concurrency
token budget
queue fairness
```

### Q14
How do paid tiers get better service without starving free users?

期待：

```text
weighted scheduling
reserved floor/capacity
aging
not strict infinite priority
```

---

# 56. Level 5：Conversation Context

### Q15
Why not send full history forever?

期待：

```text
cost
latency
context window
```

### Q16
What does prefix caching solve?

期待：

```text
repeated stable prompt prefix
reuse KV/intermediate state
reduce repeated prefill
```

### Q17
What does prefix caching NOT solve?

这是很好的 trap：

```text
context window size
durable memory
all cache misses
```

### Q18
Why summarize?

期待：

```text
bounded context while retaining old gist
```

### Q19
What's the downside?

期待：

```text
lossy
extra inference
may invalidate prefix cache
```

---

# 57. Level 6：非常好的高级追问

### Q20
User closes browser. Should generation stop?

理想：

```text
No.
disconnect != cancel
```

### Q21
Why?

```text
temporary network failure
reconnect support
generation may already have spent GPU work
```

### Q22
How does explicit cancel work?

```text
POST cancel
Run state
control signal
worker removes sequence
```

### Q23
What if cancel races with completion?

好答案会想到：

```text
conditional state transition
DONE vs CANCELLED
idempotent cancel
```

---

# 58. Candidate 常见“听起来高级但其实不够”的回答

## 1. “Use Kafka for everything.”

追：

> Why Kafka for per-run token streaming?

Kafka 能做，但：

```text
operational overhead
partitioning
retention
consumer semantics
```

可能比 short-lived Redis Stream 重。

重点不是 Kafka 错，而是：

> 是否匹配 problem shape？

---

## 2. “Use WebSocket because real time.”

追：

> Do we need bidirectional communication?

看他能不能解释。

---

## 3. “Autoscale GPUs.”

追：

> How quickly can GPU capacity actually come online, and what happens before then?

如果没有 queue/admission/backpressure 思维，不够成熟。

---

## 4. “Use Redis cache.”

追：

> What exactly is the key/value? What failure or latency are you fixing?

避免 buzzword architecture。

---

## 5. “Use rate limiting.”

追：

> Requests or tokens? Per user or global? How does tiering work?

---

## 6. “Use a queue.”

追：

> What happens when arrival rate exceeds service rate for 20 minutes?

这是非常有效的 Senior probe。

---

# 59. Senior Candidate 应该主动识别什么？

按原题期望，Senior 不应该把大量时间花在 CRUD HLD。

应该快速建立：

```text
Client
Chat Service
DB
Inference
```

然后主动 deep dive 至少两个核心问题：

```text
streaming/reconnect
GPU scheduling/batching
fairness
conversation cost
```

一个强 Senior 往往会主动说：

> “The GPU pool is the scarce resource, so I want admission control and a queue in front of inference.”

或者：

> “If the serving instance holding the SSE connection dies, we need resumable stream state independent of that instance.”

这些是非常好的 ownership signal。

---

# 60. Mid-level vs Senior vs Strong Senior

## Mid-level

通常做到：

```text
reasonable API/data model
basic DB
SSE/WebSocket
queue before workers
```

需要 interviewer 提示：

```text
reconnect?
GPU batching?
queue overload?
```

## Senior

应该：

```text
快速完成 HLD
主动发现 streaming failure
理解 Pub/Sub replay problem
queue + admission control
continuous batching
fairness
conversation cost
```

## Strong Senior / AI Infra leaning

可能进一步讨论：

```text
prefill vs decode
KV cache pressure
cache-aware routing
scheduler objectives
batch latency trade-offs
worker failure vs transport failure
weighted fairness
load shedding
token reservation
```

不要求 candidate 全部覆盖；关键是 deep dive 是否有因果推理。

---

# 61. 一个建议的 45 分钟 Interview Flow

## 0–5 min — Requirements

让 candidate 定义：

```text
FR
NFR
scale
scope
```

如果 5 分钟还在 feature brainstorming，拉回来。

## 5–10 min — API + Data Model

期待：

```text
Chat
Message
User
basic endpoints
```

Run 可以晚一点自然出现。

## 10–15 min — Basic HLD

期待：

```text
Client
Gateway
Chat Service
DB
Inference
```

然后问：

> “A response may take 30 seconds. How would you improve the experience?”

## 15–25 min — Streaming

追：

```text
SSE vs WS
Run
Chat Service crash
Pub/Sub issue
replayable stream
```

## 25–35 min — GPU Scheduling

追：

```text
queue
sustained overload
admission control
continuous batching
```

## 35–42 min — Fairness / Context

任选一个：

```text
token quotas + tier fairness
```

或者：

```text
prefix caching + summary
```

## 42–45 min — Failure / wrap-up

问一个 killer question：

> “Walk me through what happens if the Chat Service dies after the user has already seen 300 tokens.”

或者：

> “Traffic is 30% above GPU capacity for 20 minutes. What happens?”

---

# 62. Interviewer Rubric

不要简单按“有没有说 Redis”打分。

可以看五个维度：

| Dimension | 看什么 |
|---|---|
| Problem framing | scope/NFR/scale 是否抓对 |
| Architecture | component boundary 是否合理 |
| Failure reasoning | 能否主动找 failure mode |
| Trade-offs | 是否解释 why，而不是只报 technology |
| Depth | 能否深入 streaming/GPU/fairness/context 至少两个 |

强 candidate 的语言通常是：

```text
“This solves X, but introduces Y.”

“Under a temporary burst this queue helps, but under sustained overload it only increases waiting time, so I also need admission control.”

“Pub/Sub decouples the producer from the connection server, but it doesn't solve replay.”

“Prefix caching reduces repeated prefill work, but it doesn't extend the model context window.”
```

这些句型背后体现的是 **system reasoning**。

---

# 63. 你作为面试官最需要掌握的 10 个 distinction

```text
1. TTFT
   ≠ total generation latency

2. SSE
   ≠ WebSocket

3. Message
   ≠ Run

4. Pub/Sub
   ≠ replayable Stream

5. Redis Stream
   ≠ durable conversation DB

6. Queue
   ≠ infinite capacity

7. Rate limit
   ≠ admission control
   ≠ scheduler fairness

8. Request count
   ≠ compute cost

9. Prefix caching
   ≠ summarization

10. Client disconnect
    ≠ user cancellation
```

如果这 10 个你全部能讲透，基本已经比只背标准答案的 candidate 高一个层次。

---

# 64. 最后的“一张图记整题”

```text
                          ┌──────────────┐
                          │   Postgres   │
                          │ Chat/Msg/Run │
                          └──────▲───────┘
                                 │
User                             │ final state
 │                               │
 │ POST prompt                   │
 ▼                               │
Gateway → Chat Service ──────────┘
             │
             │ quota / admission
             ▼
      Tier-aware Queue
             │
             ▼
        GPU Scheduler
             │
      ┌──────┴──────┐
      ▼             ▼
   GPU Worker    GPU Worker
   continuous    continuous
    batching      batching
      │
      │ token delta
      ▼
 Redis Stream run:{id}
      │
      │ XREAD / resume
      ▼
 Chat Service instance
      │
      │ SSE
      ▼
    Browser
```

Conversation side：

```text
Old History
    │
    ├── Rolling Summary
    │
Recent Turns
    │
    ├── exact text
    │
New Prompt
    │
    ▼
Prompt
    │
    ├── Prefix/KV Cache
    ▼
Inference
```

---

# 65. 最终面试官心法

这题不要寻找一个“正确 architecture diagram”。

真正的问题链条是：

```text
Can it work?
      ↓
Can it stream?
      ↓
Can streaming survive failures?
      ↓
Can scarce GPU capacity absorb bursts?
      ↓
What happens under sustained overload?
      ↓
Can GPU utilization stay high?
      ↓
Can tenants share it fairly?
      ↓
Can long conversations remain affordable?
```

每解决一个问题，再问：

> **“What breaks next?”**

这就是这道题最好的 interviewer 思维方式。

---

# Appendix A — 30 秒标准题目复述

> Design a text-only ChatGPT-like conversational AI serving system. Users can create chats, send prompts, receive streamed model responses, browse old conversations, and continue them with prior context. Treat the LLM as a black box. Optimize for low TTFT, resilient streaming, high availability, efficient use of constrained GPU capacity, fair sharing across product tiers, and manageable cost as conversations grow.

---

# Appendix B — Candidate 如果非常强，可以继续追的方向

这些属于扩展，不是原题核心：

```text
Tensor parallelism
Pipeline parallelism
NVLink / InfiniBand bottlenecks
Speculative decoding
Prefill/decode disaggregation
Semantic response caching
Model routing
Safety moderation while streaming
Cross-chat retrieval/memory
Multi-region inference routing
GPU failure recovery
KV cache migration
```

作为 interviewer，不要因为 candidate 没讲这些就扣普通 Senior 分；但 AI infra 岗位可以从这里继续深入。

---

# Appendix C — 最短 Cheat Sheet

```text
FR:
prompt → response
history → resume

NFR:
low TTFT
resumable streaming
availability
GPU scarcity
fairness

Streaming:
gRPC internal
SSE external
Run entity
Redis Stream for replay

GPU:
Queue absorbs burst
Admission control handles sustained overload
Continuous batching improves utilization

Fairness:
per-user concurrency
token budget
tier-aware weighted scheduling

Context:
prefix/KV cache → cheaper repeated prefix
summary → stay within context window

Durability:
Redis Stream = temporary
Postgres = final source of truth

Cancellation:
disconnect != cancel
explicit cancel reclaims GPU
```
