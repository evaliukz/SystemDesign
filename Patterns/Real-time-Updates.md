# Real-time Updates 实时更新：零基础系统设计笔记

来源：Hello Interview, Real-time Updates（上传 PDF，61 页）。以下按原文主线重新讲解，例子、计算和工程补充用于帮助理解，不代表某个真实产品的内部实现。图片为原 PDF 对应页面截图，保留原图及其上下文。

## 0. 先从一个故事开始（原文 p2–4）

你和同学一起编辑 Google Docs。你打了一个字，他的屏幕几乎立刻出现这个字。为什么他不用按刷新？因为系统有实时更新能力。实时不代表零延迟，而是变化发生后足够快地送达用户。

Client 是你的手机或浏览器；Server 是后台处理请求的电脑；Update Source 是产生变化的地方，比如同学的编辑操作、司机的位置、AI 生成的新 token。

![原文双跳模型](images/real-time-updates-page-04.png)

看图从右往左：变化先到 Server，再到 Client。原文按设计思考顺序把 Server → Client 称为 First Hop，把 Source → Server 称为 Second Hop。不要被编号迷惑，真实消息流是先经过第二跳再经过第一跳。

例如 Alice 给 Bob 发消息，Bob 连着 Server 2，Alice 连着 Server 1。即使 Bob 和 Server 2 有 WebSocket，Server 1 也必须知道如何把消息送到 Server 2。**建立连接和找到正确的连接是两件事。**

## 1. 网络基础：电脑如何说话（p5–9）

把网络想成快递系统。IP 是地址与路线；TCP 是有签收、补寄、按顺序整理的运输服务；HTTP 是包裹里双方约定的业务语言。DNS 像通讯录，把域名转换为 IP 地址。Port（端口）像一栋楼里不同服务的门牌。

| 层 | 技术 | 大白话 |
|---|---|---|
| L3 网络层 | IP | 把数据包送往目标地址，尽力而为，不保证送到或顺序 |
| L4 传输层 | TCP | 建立连接，提供可靠、有序的字节流 |
| L4 传输层 | UDP | 不先建立 TCP 式连接，直接发送数据报，不保证到达或顺序 |
| L7 应用层 | HTTP、WebSocket 等 | 规定应用如何表达请求、响应、消息 |

TCP 的可靠性并不意味着应用一定成功处理消息：连接断掉后，业务仍然需要确认、重试和恢复机制。UDP 也不是必然丢包，只是不提供这些保证。补充：WebRTC 媒体常使用 UDP；HTTP/3 基于 QUIC/UDP，并非所有应用协议都基于 TCP。

![普通 HTTP 请求](images/real-time-updates-page-07.png)

图中 SYN → SYN-ACK → ACK 就像打电话：你在吗？我在，你听得见吗？听得见。建立连接后，客户端发 HTTP GET，服务端返回页面。FIN/ACK 是关闭连接的过程。图展示的是简化的一次连接；现代 HTTP 常复用连接（keep-alive），HTTPS 还涉及 TLS 加密。

RTT 是消息来回一趟的时间。如果单程 50ms，RTT 约 100ms。建立连接需要时间，维持连接也占用内存、socket 和文件描述符等资源。

## 2. Load Balancer：前台分流员（p9–13）

一台服务器不够，就开十台。Load Balancer 决定请求去哪里。L4 像按门牌分流，L7 像拆开业务申请看内容后分流。

![L4 负载均衡](images/real-time-updates-page-10.png)

L4 根据 IP、端口、传输层连接等信息选择后端。同一个 TCP 连接通常保持在同一后端。适合需要持续连接的场景。

![L7 负载均衡](images/real-time-updates-page-12.png)

L7 理解 HTTP，可以把 `/chat` 发给聊天服务，把 `/payment` 发给支付服务，也可以根据 cookie 做亲和路由。通常代理客户端连接，并建立或复用到后端的连接。

| 对比 | L4 | L7 |
|---|---|---|
| 看什么 | IP/端口等 | URL/header/cookie 等 |
| 优势 | 转发开销较低 | 灵活的业务路由 |
| 长连接 | 自然支持 TCP 转发 | 需要正确支持升级、流式响应和超时 |

原文倾向 WebSocket 使用 L4；工程补充：支持 WebSocket 的现代 L7 代理也完全可以使用，不能把 L7 一概排除。

# Part I：First Hop — Server 怎么通知 Client？

## 3. Simple Polling：每隔两秒问一次（p13–16）

你等外卖，每两分钟打电话问老板做好了吗。老板每次都回答，哪怕没做好。浏览器每隔两秒发 GET 请求，服务器查数据库返回新消息或空结果。

```python
# 伪代码
while True:
    updates = GET('/updates?after=last_id')
    display(updates)
    sleep(2)
```

假设 100 万人每 10 秒问一次，平均每秒 100,000 个请求。即使没消息，也会产生请求开销。两秒轮询的等待时间在理想情况下约 0–2 秒，平均约 1 秒，再加网络和处理时间。HTTP keep-alive 可以减少反复建连接的成本，却不能消除空查询。

优点是简单、业务服务容易无状态化、现有 HTTP 基础设施即可。缺点是延迟与空请求。适合订单状态、低频仪表盘、短时间等待任务结果。面试先问：真的需要毫秒级吗？如果几秒足够，不必过度设计。

## 4. Long Polling：问一次，老板做好才回答（p16–20）

你打电话问外卖好了没，老板说别挂电话，做好就告诉你。客户端发 HTTP 请求，服务端先挂起请求；有更新时返回，客户端立刻发下一次请求。没有更新时也会在超时后返回，避免无限等待。

![Long polling 延迟图](images/real-time-updates-page-18.png)

原图假设单程网络延迟 100ms。更新 1 在 t=0 发生，客户端 t=100 收到；更新 2 在 t=10 发生，但下一次请求 t=200 才到服务端，响应 t=300 到客户端，因此第二条延迟 290ms。这个例子假设每次响应结束后才重新请求，第二条消息在后台有保存。

```python
while True:
    try:
        updates = GET('/updates?after=last_id', timeout=25)
        display(updates)
    except NetworkError:
        sleep(1)  # 实际工程用退避和随机抖动
```

比普通 polling 更及时，适合支付完成等低频事件；高频事件时反复 HTTP 往返有开销。每个挂起请求仍占资源。代理超时必须和服务端协调，比如服务端 25 秒返回、代理允许更长时间。这里的无状态指业务数据不必绑定某台机器，不是说没有挂起连接状态。

## 5. SSE：打开一根单向水管（p20–23）

外卖老板不挂电话，做完一道菜就告诉你一道。SSE（Server-Sent Events）允许一次 HTTP 请求持续接收多个事件。Server → Client 单向推送；Client 仍可另发 POST 提交消息或取消任务。

```javascript
const source = new EventSource('/runs/123/stream');
source.onmessage = event => display(event.data);
```

服务端响应类型是 `text/event-stream`，事件示例：

```text
id: 1
data: Hello

id: 2
data: world

```

每个事件以空行结束。浏览器可以立即显示收到的内容，而不是等全部生成完。ChatGPT 的文字流就是这种设计的典型适用场景（不声称真实产品一定采用该具体实现）。

SSE 与 long polling 最大区别：前者一个响应可以发很多事件，后者返回一次就要重新发请求。EventSource 支持自动重连和 Last-Event-ID，但服务器必须有可重放的数据才能补回遗漏消息。自动重连不等于自动恢复数据。

原文用 HTTP/1.1 chunked encoding 解释流式传输；补充：SSE 不强制使用该编码，HTTP/2 也能承载 SSE。代理可能缓冲响应，导致 token 攒到最后才出现；还要考虑 idle timeout、心跳、连接数限制（尤其 HTTP/1.1）。

## 6. WebSocket：双方一直开着对讲机（p24–29）

SSE 像广播，WebSocket 像对讲机，双方随时都能发消息。经典 WebSocket 握手从 HTTP Upgrade 开始，之后在持续连接上交换消息帧。生产环境通常使用加密的 `wss://`。

```javascript
const ws = new WebSocket('wss://example.com/chat');
ws.onmessage = event => display(event.data);
// 连接打开后可以调用 ws.send('hello')
```

适合频繁双向通信：多人协作、聊天输入状态、交互游戏等。不是所有聊天都必须用 WebSocket：如果用户偶尔发送而服务器频繁推送，POST + SSE 也合理。

![WebSocket reference architecture](images/real-time-updates-page-27.png)

图中 User 经 L4 LB 连到 WebSocket Service，再与 Driver Service 通信。WebSocket Service 专门维护连接，Driver Service 处理业务（例如司机位置）。分开以后业务服务可独立扩容、部署，减少连接被业务代码更新打断。

为什么难？假设 Server A 有 10 万条长连接，新增 Server B 并不会自动搬走 A 的旧连接。Least Connections（最少连接数）可把新连接导向较空的机器，但仍要考虑每条连接的流量差异。部署时可以逐步 drain 旧连接，客户端重连并恢复漏掉的消息。心跳检测僵尸连接；慢客户端需要有限发送缓冲、合并更新或断开重连（工程补充）。

## 7. WebRTC：两个人直接通话（p29–33）

视频每秒传大量画面，如果所有数据都经过中央服务器，带宽可能非常昂贵。WebRTC 让两个客户端尽可能直接传音视频或数据。

![WebRTC setup](images/real-time-updates-page-30.png)

图里有三种帮手：Signaling Server 像介绍人，交换连接信息；STUN 像帮你查到外界看到的地址和端口；TURN 像中转站，直连失败时转发数据。NAT 像小区门卫，把内网地址映射到公网地址，外面的人不能随意直接进入。ICE 是寻找并测试可用连接路径的机制。

流程：双方先通过 signaling 交换信息，尝试候选路径，能直连就直连，否则可能通过 TURN 中继。信令本身可以使用 WebSocket/SSE 等机制。多人视频会议也常用媒体服务器（SFU，工程补充），不是所有 WebRTC 都必须纯 P2P。

优点：适合实时媒体、可能减少中心服务器带宽；缺点：连接建立、NAT、防火墙、多人拓扑都更复杂。普通 AI 文本流不需要 WebRTC。

## 8. 第一跳选择题（p34–35）

![原文协议决策树](images/real-time-updates-page-35.png)

| 方法 | 谁主动 | 典型例子 | 主要代价 |
|---|---|---|---|
| Polling | 客户端定时问 | 订单状态 | 空请求、延迟 |
| Long polling | 客户端问，服务器等 | 支付完成 | 每次响应后重新请求 |
| SSE | 服务器持续推 | AI token、股票行情、仪表盘 | 单向、代理缓冲 |
| WebSocket | 双方随时发 | 高频聊天、协作 | 长连接管理 |
| WebRTC | 客户端之间传输 | 视频通话 | NAT、信令、中继 |

口诀：不急就 Polling；偶发但要及时就 Long Polling；单向高频 SSE；双向高频 WebSocket；实时音视频考虑 WebRTC。

# Part II：Second Hop — 新消息怎么找到正确的 Server？

## 9. 重新认识两跳（p36–37）

![第二跳原图](images/real-time-updates-page-36.png)

假设 Bob 的浏览器连 Server 2。订单服务、聊天服务或 GPU Worker 产生了更新，它们不一定就是 Server 2。必须设计后台触发机制。原文提供三种：Pulling via Polling、Pushing via Consistent Hashes、Pushing via Pub/Sub。

## 10. Pulling with Simple Polling：把消息放进公共信箱（p37–40）

![数据库轮询架构](images/real-time-updates-page-38.png)

生产者写 DB，客户端定期请求任意 Server，Server 查询 DB。两者不需要互相认识。

```sql
SELECT * FROM messages
WHERE chat_id = 123 AND seq > 42
ORDER BY seq LIMIT 100;
```

这里 seq 是补充示例中的消息序号，原文用 timestamp 表达读取新消息的思路。实际可以用唯一、有序 cursor，避免相同时间戳漏读。索引可设计为 `(chat_id, seq)`。

优点：简单、持久化数据集中、服务易扩容。缺点：实时性弱，DB 可能被大量空查询打爆。100 万用户每 10 秒查询一次就是 10 万读请求/秒。缓存可以减轻数据库压力，但不能凭空提供即时通知。

## 11. Push 的难题：Bob 到底在哪台服务器？（p40–41）

![Push problems](images/real-time-updates-page-41.png)

图中多个用户连着不同服务器。更新服务不能随便找一台机器，因为 WebSocket/SSE 连接存在于具体进程中。即使共享数据库知道 Bob 的账号，也不代表每台机器都有 Bob 的 socket。

## 12. Simple Hashing：按学号分班（p42–45）

设有 3 台服务器，`server = hash(user_id) % 3`。假设 hash 值为 17，17 % 3 = 2，所以去 Server 2。所有服务使用相同规则和服务器名单，就能算出用户应该连哪里。

ZooKeeper / etcd 是协调服务，可以保存服务器名单、成员状态和配置；不是消息内容数据库，也不是替你发送 WebSocket 消息的服务。

![客户端找到正确服务器](images/real-time-updates-page-43.png)

客户端先连接任意服务器；服务器根据协调服务里的名单计算归属；客户端被引导到正确服务器。该服务器在内存保存 `user_id -> connection(s)` 映射。同一用户可能有手机和电脑两条连接。

![更新找到正确服务器](images/real-time-updates-page-44.png)

Update Server 用同样规则计算目标服务器；目标服务器再查本地连接表，发送给用户。优点是归属可预测，缺点是服务器数量变化时取模结果大面积改变。例如 hash=17，3 台时归属 2，4 台时归属 1；大量用户需要迁移。

## 13. Consistent Hashing：环形分班（p45–50）

把 hash 值排在 0–99 的圆环上。服务器 A 在 20，B 在 50，C 在 80。用户位置 35，顺时针第一个服务器是 B；位置 90 则绕回 A。新增 D 在 40，只需要把原来 (20,40] 区间的用户从 B 移到 D，其他用户不动。

![原文 hash ring 上半部分](images/real-time-updates-page-46.png)

![原文 hash ring 跨页余下部分](images/real-time-updates-page-47.png)

![移除 Server 8 的对比图](images/real-time-updates-page-48.png)

图中移除节点 8 后，受影响区间的用户交给顺时针下一个节点，而不是全体重新分配。均匀分布下，新增一台到 N+1 台时，平均约 1/(N+1) 的 key 迁移；实际取决于分布，virtual nodes 可改善均衡（补充）。

但一致性哈希只是计算归属，不能自动搬运 TCP 连接，也不能保证数据不丢。原文建议迁移时保存新旧映射、逐步断开旧连接并重连、过渡期向新旧服务器都发消息、完成后更新协调状态。补充：双发可能重复，需要 event ID 去重；故障节点上的内存状态仍需从持久存储恢复。

适合每个实体有昂贵状态的场景，比如一个协作文档需要加载内容、处理编辑操作。按 documentId 分配可减少重复加载；按 userId 分配则适合用户级连接。热门文档可能形成热点，不能只靠哈希解决。

## 14. Pub/Sub：订阅广播频道（p50–54）

不想让每个用户必须连固定服务器？引入一个消息中介。Publisher（发布者）把消息发到 Topic（频道），Subscriber（订阅者）收到自己订阅的频道消息。Endpoint Server 就是负责维持客户端连接、转发事件的服务器。

![订阅过程](images/real-time-updates-page-51.png)

Bob 连到任意 Endpoint Server 2。Server 2 订阅 `user:bob`，本地记住这个 topic 对应 Bob 的 socket。Bob 的手机如果连 Server 1，Server 1 也可订阅同一 topic。

![消息发送过程](images/real-time-updates-page-52.png)

Alice 发消息，Update Server 发布到 `user:bob`，Broker 把消息广播给订阅服务器，服务器再转给 Bob。生产者不必知道 Bob 连在哪台机器。

```text
Update Server -> Pub/Sub topic:user:bob
                      |              |
                Endpoint 1      Endpoint 2
                      |              |
                   Bob 手机        Bob 电脑
```

优点：解耦、连接服务器轻量、容易扩容、适合广播。缺点：中介可能成为瓶颈或故障点，多对多连接增加，消息多一跳。Redis Cluster 等可按 topic/key 分片，具体取决于所用 Pub/Sub 实现。Least Connections 可帮助分配新连接。

重要工程补充：Redis Pub/Sub 是即时广播，不为离线订阅者保存消息；Kafka 是可保留并重放的日志，消费者组内通常分摊消息，并不是每个消费者都收到全部消息。Redis Streams 是另一种可按 ID 读取历史的日志结构。三者不能混为一谈。Endpoint 仍然保存本地 socket 映射，只是无需昂贵的业务状态。

| 第二跳 | 如何找到消息 | 适合 | 代价 |
|---|---|---|---|
| DB polling | 客户端来问，查 DB | 不太急 | 查询负担 |
| Consistent hashing | 计算目标服务器 | 昂贵的实体状态 | 协调、迁移、热点 |
| Pub/Sub | 订阅频道 | 轻量连接、大量广播 | Broker 扩容与可靠性 |

# Part III：面试常见深挖（p54–60）

## 15. 断线重连：如何补回遗漏消息？

Bob 收到消息 100 后断网，101–105 在这期间产生。重新连上后，客户端告诉服务器 lastSeenId=100，服务器从 DB 或可重放日志读取 101–105，再继续实时推送。必须处理补历史与实时订阅之间的竞态：可以先订阅并暂存实时事件，再补历史，按序号合并去重。

Heartbeat 像定期问“你还在吗”，用于发现网络断开却没收到关闭通知的 zombie connection。重连用 exponential backoff + jitter，避免服务器重启后所有用户同时重连。

补充：如果日志只保留 10 分钟而用户离线一天，需要从正式数据库或快照重新同步。对于不可丢的消息，不能只依赖 Redis Pub/Sub。客户端按事件 ID 去重，不能轻易宣称 exactly-once。

## 16. Celebrity problem：一个人发消息，百万人收（p57–58）

![分层聚合与广播](images/real-time-updates-page-58.png)

原图把点赞和评论送到 Write Processors，再由 Root Processor 聚合，向多个 Broadcast Nodes 分发，最后推给各自连接的用户。像校长通知各班班主任，班主任再通知全班，而不是校长逐个打电话。

假设 100 万用户都需要一条 1KB 更新，最后一跳总共仍需约 1GB 数据（不含协议开销）。分层分发减少单节点压力，不会消除最终传输成本。可以把同一份更新缓存一次、分区域广播；对点赞计数等允许合并的事件每秒聚合一次，但聊天消息等不可随意丢弃。

## 17. Ordering：为什么消息会乱序？（p58–59）

Alice 发“先吃饭”后发“再写作业”，如果两条消息经过不同服务器和网络路径，第二条可能先到。TCP 只保证同一连接的字节顺序，不保证跨服务器的全局业务顺序。

最简单做法：同一个 chatId 的消息经过同一个逻辑分区或排序服务，分配递增 sequence number。客户端按序号排序，发现缺口就补读。原文也提到 logical timestamps / vector clocks；补充：vector clock 可以表达因果关系和并发关系，并不天然提供全局总序。跨机器物理时间可能有偏差。

## 18. 把全部知识用到 ChatGPT（综合例子，非原文具体架构）

```text
Browser --POST prompt--> Chat Service --> Queue --> GPU Worker
Browser <--SSE---------- Endpoint <--- Redis Stream <-- token deltas
                             |
                       Postgres: 最终聊天记录
```

用户发 prompt 后创建 runId；GPU 生成 token，写入按 runId 区分的短期日志；Endpoint 读取并通过 SSE 发送；断线后按 last event ID 补发；生成完成后将完整回答持久化到 Postgres。这里 SSE 是第一跳，Redis Stream 是第二跳及重放机制，Postgres 是正式记录。Queue 是任务调度，不是浏览器推送协议。

如果换成 WhatsApp：第一跳可用 WebSocket，第二跳可用 Pub/Sub，DB 保存聊天历史以支持离线恢复。如果换成股票仪表盘：第一跳可用 SSE，第二跳用按股票代码订阅的 Pub/Sub，允许合并部分过时价格更新。如果换成 Google Docs：第一跳可用 WebSocket，第二跳可按 documentId 做一致性哈希；同时需要 OT 或 CRDT 解决多人同时编辑的冲突，实时传输本身不能解决冲突。

## 19. 面试官追问与答案

| 问题 | 你应该听到什么 |
|---|---|
| 为什么不用 polling？ | 先明确延迟要求，再算请求量 |
| SSE 和 WebSocket 有什么区别？ | 单向持续响应 vs 双向消息通道；POST+SSE 也是选择 |
| WebSocket 能保证不丢消息吗？ | 不能保证断线期间的业务消息；需要存储和 replay |
| 用户连哪台机器？ | 哈希路由或 Pub/Sub + 本地连接映射 |
| 增加服务器后旧连接怎么办？ | 新连接分流，旧连接 drain、重连、恢复 |
| Redis Pub/Sub 断线怎么办？ | 从 DB/可重放日志补读 |
| 为什么一致性哈希？ | 减少成员变化时的 key 迁移，不是自动恢复 |
| 百万人订阅一个 topic 怎么办？ | 分层广播、分片、缓存、可合并事件批处理 |
| 消息乱序怎么办？ | 每实体分区排序、序号、补读和去重 |
| 慢客户端怎么办？ | 有限缓冲、背压、按语义合并或断开恢复 |

## 20. 自测：先不看答案

1. 100 万客户端每 5 秒 polling 一次，平均多少 RPS？
2. Long polling 和 SSE 哪个需要每收到一次响应就重新请求？
3. AI 文本流为什么不必使用 WebSocket？
4. Bob 连 Server 2，消息却在 Server 1 产生，属于哪一跳问题？
5. Redis Pub/Sub 在订阅者离线时能自动补发吗？
6. Consistent hashing 能自动把旧 TCP 连接搬到新机器吗？
7. TCP 能保证两个不同服务器产生的业务消息全局有序吗？

答案：1. 200,000 RPS；2. Long polling；3. 主要是单向推送，提交请求可用 POST；4. 第二跳；5. 不能；6. 不能；7. 不能。

## 21. 一页速记

```text
先问：多快？多频繁？单向还是双向？能不能丢？
第一跳：Polling / Long Polling / SSE / WebSocket / WebRTC
第二跳：DB Pull / Consistent Hashing / Pub/Sub
可靠性：Heartbeat + Reconnect + Cursor + Replay + Dedup
扩容：Least Connections + Sharding + Hierarchical Fanout
顺序：Per-entity Partition + Sequence Number
```

最重要的一句话：**实时系统不是选一个 WebSocket 就结束了；既要解决如何把消息送到用户，又要解决如何让消息找到持有用户连接的服务器。**
