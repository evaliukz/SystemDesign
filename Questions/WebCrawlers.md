# Web Crawler System Design

## 1. Problem & Requirements

设计一个大规模 Web Crawler：从一组 **seed URLs**
出发，自动抓取网页、提取文本，并继续发现新的 URL。这里假设文本用于后续
LLM training；模型训练、图片/视频、JavaScript 动态页面和 authentication
不在核心范围内。

**Functional requirements** 
1. 从 seed URLs 开始 crawl。It's wise to ask your interviewer about the seed URLs. Are they provided to you, or do you need to come up with them yourself? In almost all cases, the seed URLs will be provided to you. But this question shows that you are thinking holistically about the problem. If they're not, you can discuss a few strategies for coming up with them, like starting with the most popular search engines, news sites, social media platforms, and/or web directories.
2. 提取每个网页的 text data 并保存。

**Non-functional requirements** 
- **Fault tolerance**：worker 失败不能丢progress。
- **Politeness**：遵守 `robots.txt`，不能压垮目标网站。
- **Efficiency**：假设 5 天内完成。 - **Scalability**：假设约 10B pages。

规模假设：

``` text
10B pages
Average transfer size ≈ 2 MB/page
Deadline = 5 days
```

面试时 BOE calculation 不必一开始就做；当 throughput/scaling decision真正需要数字时再估算。

------------------------------------------------------------------------

## 2. Basic Data Flow

``` text
1. Take seed URL from frontier and request IP from DNS
2. Fetch HTML from external server using IP
3. Extract text data from the HTML.
4. Store the text data in a database.
5. Extract any linked URLs from the web pages and add them to the list of URLs to crawl.
6. Repeat steps 1-5 until all URLs have been crawled.
```

这道题本质上不是 CRUD system，而是一个 **large-scale asynchronous data-processing pipeline**。

------------------------------------------------------------------------

## 3. Initial High-Level Design

``` text
                 ┌────────────────┐
Seed URLs ──────>│ Frontier Queue │
                 └───────┬────────┘
                         ↓
                 ┌────────────────┐
                 │    Crawler     │
                 │ DNS + Fetch    │
                 │ Parse + Links  │
                 └──────┬────┬────┘
                        │    │
                        ↓    └────→ New URLs → Frontier
                  Blob Storage
                   Text Data
```
<img width="1100" height="592" alt="image" src="https://github.com/user-attachments/assets/f849d00d-c232-4cb6-96e8-20967f85b9c2" />

```
什么叫做Frontier？
已经知道的世界          未知的世界
───────────────┬────────────────
 Crawled       │ Not discovered
               │
        ↑ Frontier ↑
   已发现但尚未处理

为什么不直接叫 Queue？

这个区别很重要。Frontier 是逻辑概念，Queue 是实现它的数据结构 / infrastructure。

Frontier
= 当前所有“已经发现、等待进一步探索”的对象

Queue
= 我们管理这些 frontier items 的一种实现方式
```


核心组件：

  **Frontier Queue**   保存 waiting-to-be-crawled URLs
  
  **Crawler**          DNS resolve、fetch HTML、extract text/URLs
  
  **DNS**              domain → IP
  
  **Blob Storage**     大规模、低成本、durable 地保存 HTML/text

初始方案能工作，但 Crawler 承担太多职责；接下来根据 NFR 逐步改进。

------------------------------------------------------------------------

# Possible Deep Dive

## Deep Dive 1:  How can we ensure we are fault tolerant and don't lose progress? → Multi-Stage Pipeline

Crawler 同时做 DNS、fetch、parse、store、extract links。任何一步失败都可能影响整个 URL processing。
尤其 **fetch external website** 最容易失败：server down、timeout、slow response、large page等。

因此把系统拆成 stages：

<img width="1144" height="597" alt="image" src="https://github.com/user-attachments/assets/36d8c656-d29b-4882-b4e4-57be55eb10a1" />

URL Fetcher: This stage fetches the HTML of the web page from the external server. If there is a failure, we can retry the fetch without losing progress on the rest of the data. We will store the raw HTML in blob storage for later processing.

Text & URL Extraction: This stage extracts the text data from the HTML and extracts any linked URLs to add to the frontier queue. There is an argument that text extraction and URL extraction should be separate stages, but these tasks are both simple and can be done in parallel without much overhead so I'd prefer to simplify the design and combine them into a single stage.

In order to make this work, we need to add some additional state. We'll add a Metadata DB (DynamoDB is fine here. PostgreSQL/MySQL could also work) with a table for URLs that have been fetched and processed. As a starting point, this will store the link to the blob storage where the HTML is stored and the link to the blob storage where the text data is stored. This is important because it is an anti-pattern to store the raw HTML in the queue itself. Queues are not optimized for large payloads and it would be expensive to store the HTML in the queue. Instead, the queue message will just be the id of the URL in the Metadata DB.

Importantly, this not only helps with fault tolerance but also allows us to be robust to changing requirements. You can imagine that the ML team consuming this data wants to change the text extraction process. A simple example could be including image alt text in the extracted text. If we have a separate stage for text extraction, we can easily swap out the text extraction function without needing to redo the expensive part of fetching the web pages.

增加 Metadata DB，例如：

``` text
URL
-----
id
url
htmlS3Link
textS3Link
lastCrawlTime
status
hash
depth
```

Domain metadata：

``` text
Domain
-------
domain
robots
lastCrawlTime
```

### 为什么 Pipeline 很重要？

If you get a data processing question like this, your first thought should be to break the system down into smaller, pipelined stages. Pipelining allows you to isolate failures to a single stage and retry that stage without losing progress on the rest of the data. It also allows us to scale each stage independently and optimize each stage for its specific task.

**Failure isolation**：Fetch failed 只 retry Fetch；Parse failed 只retry Parse。
    
**Independent scaling**：Fetcher backlog 就扩 Fetcher；Parsing Queue堆积就扩 Parser。
    
**Reprocessing**：raw HTML 已保存，如果 ML team 修改 text extraction logic，可以重新 parse，而不必重新 crawl Internet。

> **Data-processing system → first think about pipelining.**

### 为什么 HTML 不放 Queue？

错误：Queue Message = URL + 2MB HTML -> Queue 不适合 large payloads。

正确：

``` text
Large HTML → Blob Storage
Small URL ID / reference → Queue
```

记忆： **Queue carries references; Blob Storage carries large payloads.**

------------------------------------------------------------------------

# Deep Dive 2: What about if we fail to fetch a URL? - Retry, Visibility Timeout & DLQ

## Solution 1: 最差的retry就是failure → in-memory sleep → retry

worker 一挂，timer 就丢了，而且几秒后网站也未必恢复。

### Solution 2: 可用的 Kafka + Manual Exponential Backoff

Kafka does not support retries out of the box, but we could implement them ourselves. We could have a separate topic for failed URLs and a separate service that reads from this topic and retries the fetch with exponential backoff. In order to know how much to backoff, we could store the time that the next fetch should occur in the message itself. When a consumer reads a message, it will check the time and if it is in the future, it will wait until that time to retry the fetch.
This can work, it's just complex to implement and maintain.

### Solution 3: 最好的 SQS + Exponential Backoff 

本设计选择 **SQS**。SQS 的关键机制：

SQS doesn't have a built-in exponential backoff setting, but it provides the primitives to build one cleanly. The key mechanism is the visibility timeout: when a consumer receives a message but doesn't delete it, the message becomes visible again after the visibility timeout expires (default 30 seconds, configurable up to 12 hours).
To implement exponential backoff, we use the ChangeMessageVisibility API to dynamically adjust the timeout based on the ApproximateReceiveCount attribute, which tracks how many times a message has been received. For example, after each failed fetch, we calculate the next visibility timeout as and call ChangeMessageVisibility to set it. This keeps the message hidden until we're ready to retry.

Challenges： We don't want to retry indefinitely. After a certain number of failures (configured via the queue's redrive policy using maxReceiveCount), the message is automatically moved to a dead-letter queue (DLQ). For our purposes, we'll consider the site offline after 5 retries.

<img width="1132" height="596" alt="image" src="https://github.com/user-attachments/assets/e24d3b86-1fbe-4ac0-8fb1-009d0dcd0db5" />

### Kafka vs SQS

**Kafka**：message 保留在 log；consumer 成功处理后 commit offset。worker crash 后，未 commit 的 work 可重新处理。

**SQS**：message 在显式 delete 前一直存在；worker crash 后 visibility timeout 到期，message 自动重新出现。

本题偏向 SQS，因为 visibility timeout、retry/backoff primitives、DLQ 和managed scaling 更直接。

> 技术选型没有唯一正确答案；面试重点是解释 trade-off。

### 这道题需要Durable Retry  +  Exponential Backoff  +  DLQ， 每个都是什么意思？

#### Worker Crash

``` text
Crawler receives message
        ↓
Message becomes invisible
        ↓
Crawler crashes before delete
        ↓
Visibility Timeout expires
        ↓
Message becomes visible again
        ↓
Another worker retries
```

成功 fetch 并保存 HTML 后才 delete/ack message，因此 crawler crash 不会让 URL 永久丢失。

#### Exponential Backoff

``` text
Retry 1 → short delay
Retry 2 → longer delay
Retry 3 → even longer
...
```
可以根据 receive count 计算下一次 visibility timeout。

#### DLQ

不能无限 retry：

``` text
Failure
  ↓
Backoff + Retry
  ↓
Max retries reached
  ↓
DLQ
```

例如连续失败 5 次后，把 URL 当作 offline / poison work。

------------------------------------------------------------------------

# Deep Dive 3:  Politeness & robots.txt

Crawler 必须尊重目标网站资源。

``` text
Politeness = robots.txt + crawl delay + per-domain rate limiting
```

示例：

``` text
User-agent: *
Disallow: /private/
Crawl-delay: 10
```

抓取前检查 domain 的 robots rules：

``` text
Allowed?
 ├─ No  → ACK + Skip
 └─ Yes → Check Crawl Delay
```

`Crawl-delay` 并不是官方 Robots Exclusion Protocol标准的一部分，但本题把尊重它作为 polite crawling policy。

## Crawl Delay + Multiple Crawlers

如果 domain 最近刚被访问：lastCrawlTime + crawlDelay > now

不要让 worker 原地 `sleep()`，而应该：

``` text
ChangeMessageVisibility
→ defer message
→ worker handles another URL
```

但多个 crawler 可能同时读取 stale `lastCrawlTime`：

``` text
Crawler A ─┐
           ├→ same domain
Crawler B ─┘
```

两者都认为自己可以 crawl。

可以使用 per-domain atomic lock，例如：Redis SET NX + TTL

TTL 对应 crawl delay。拿不到 lock 的 crawler 延迟该 SQS message。

## Per-Domain Rate Limiting + Jitter

假设：1 request / second / domain

多个 crawler 必须共享 global per-domain state，可用 centralized Redis rate limiter，例如 sliding window。

注意这并不意味着整个 crawler 只有 1 request/sec。系统可以同时访问millions of different domains：

``` text
domain A → 1 req/sec
domain B → 1 req/sec
domain C → 1 req/sec
...
Aggregate → thousands req/sec
```

### Jitter

Jitter = 大家别一起重试，给每个人的等待时间随机加一点点差异。

``` text
比如有 10,000 个 crawler 同时请求一个服务，服务挂了。大家都用了 retry：

第一次失败
   ↓
所有人 wait 1 second
   ↓
1 秒后
   ↓
10,000 个 worker 同时醒来
   ↓
💥 又同时打服务器

这就是 Thundering Herd（惊群效应）——像一大群牛同时冲过来。

即使服务器刚恢复，也可能瞬间又被打挂：

Server 恢复
   ↓
😌
   ↓
10,000 workers 同时 retry
   ↓
💥 Server 又挂了
Jitter 怎么解决？

不要让所有人都精确等 1 秒，而是随机抖一下等待时间：

Worker A → wait 0.83 sec
Worker B → wait 1.12 sec
Worker C → wait 0.97 sec
Worker D → wait 1.25 sec
Worker E → wait 0.91 sec

于是 retry 被摊开
```

Exponential Backoff= 失败越多，等得越久

Jitter= 在等待时间里加入随机性

加入随机 delay：Exponential Backoff + Jitter, 可以避免 synchronized retries。

<img width="1163" height="603" alt="image" src="https://github.com/user-attachments/assets/62887532-faa4-4ac1-b79a-3433a059ce43" />


------------------------------------------------------------------------

# Deep Dive 4: Scaling to 10B Pages in 5 Days

Crawler 是 **I/O intensive** workload，主要瓶颈包括：

``` text
Network bandwidth
DNS
Remote server latency
Rate limiting
Politeness
Retries
```

假设一台 network-optimized machine：200 Gbps

页面平均：2 MB/page

理论上：

``` text
200 Gbps / 8 / 2 MB
≈ 12,500 pages/sec
```

考虑实际 server latency、DNS、rate limiting 等，只假设 30% utilization：

``` text
≈ 3,750 pages/sec/machine
```

单机抓 10B pages：

``` text
10B / 3,750
≈ 30.9 days
```

8 台：

``` text
30.9 / 8
≈ 3.9 days
```

满足 5-day requirement。

真实 production capacity 应通过 load testing 和 metrics
决定；面试估算重点是展示 reasoning，而不是数字绝对准确。

### Parsing Worker Autoscaling

Parser：

``` text
Download HTML from S3
→ Extract Text + URLs
→ Store Text
```

可以根据：

``` text
Parsing Queue Depth
```

动态 autoscale。

``` text
Queue grows
   ↓
Add Workers

Queue shrinks
   ↓
Remove Workers
```

可使用 Lambda、ECS/Fargate 等 compute。

> **Queue depth is a natural autoscaling signal for asynchronous
> workers.**

------------------------------------------------------------------------

# 13. DNS --- Hidden Bottleneck

普通 application 中 DNS 很容易被忽略，但 crawler 每秒访问大量不同
domains：

``` text
Thousands of requests/sec
+
Millions of domains
```

DNS lookup 可能需要多次 network round trips，因此可能成为 bottleneck。

优化：

### DNS Cache

``` text
example.com → resolve once → cache IP → reuse
```

### Multiple DNS Providers

``` text
Crawler
   ↓
Round Robin
 ↓   ↓   ↓
DNS1 DNS2 DNS3
```

减少单 provider 的 rate-limit pressure。

Senior 面试里主动指出 DNS bottleneck 是很好的 practical insight。

------------------------------------------------------------------------

# 14. URL-Level Deduplication

多个网页可能发现同一个 URL：

``` text
Page A ─┐
Page B ─┼→ Page X
Page C ─┘
```

在 enqueue 前检查 Metadata DB：

``` text
URL already exists?
 ├─ Yes → Skip
 └─ No  → Enqueue
```

这叫：

> **URL-Level Deduplication**

它避免重复 fetch 已知 URL。

------------------------------------------------------------------------

# 15. Content-Level Deduplication

URL dedup 仍不够，因为：

``` text
example.com
www.example.com
```

甚至不同 domains 都可能返回完全相同的 content。

因此 fetch HTML 后：

``` text
HTML
 ↓
Hash(content)
 ↓
Have we seen this hash?
 ├─ Yes → Skip expensive parsing
 └─ No  → Continue
```

可以把 `hash` 存 Metadata DB，并建立 index / GSI。

原设计认为 Bloom Filter 虽然可以讨论，但这里 database index 往往更简单
practical。

区别：

  Dedup               Timing         Saves
  ------------------- -------------- --------------------------------
  **URL Dedup**       Before fetch   network fetch
  **Content Dedup**   After fetch    duplicate parsing/storage work

------------------------------------------------------------------------

# 16. Crawler Traps

某些 link structures 会让 crawler 无限深入或循环：

``` text
A → B → C → D → ...
```

或者页面不断生成新 links。

解决：

``` text
Maximum Crawl Depth
```

其中 depth 是从 seed 开始的 **link hops**：

``` text
Seed   depth 0
 ↓
A      depth 1
 ↓
B      depth 2
```

Metadata DB 保存 `depth`。超过阈值（例如 15--20）就停止该 branch。

注意：

> **Depth = link hops, not URL path segments.**

------------------------------------------------------------------------

# 17. Final Architecture

``` text
                           ┌──────────────────┐
Seed / New URLs ─────────> │ Frontier SQS     │
                           └────────┬─────────┘
                                    ↓
                           ┌──────────────────┐
                           │ Crawlers         │
                           │ robots check     │
                           │ rate limit       │
                           │ DNS cache/lookup │
                           │ fetch HTML       │
                           └───────┬──────────┘
                                   ↓
              ┌────────────────────┴─────────────────┐
              ↓                                      ↓
       ┌──────────────┐                       ┌─────────────┐
       │ S3 Raw HTML  │                       │ Metadata DB │
       └──────┬───────┘                       │ URL/Domain  │
              │                               └─────────────┘
              ↓
       ┌──────────────┐
       │ Parsing SQS  │
       └──────┬───────┘
              ↓
       ┌────────────────┐
       │ Parsing Worker │
       │ content hash   │
       │ extract text   │
       │ extract URLs   │
       └─────┬─────┬────┘
             │     │
             ↓     └────→ URL Dedup → Frontier
       ┌───────────┐
       │ S3 Text   │
       └───────────┘
```

Supporting state:

``` text
Redis
├── per-domain locks
├── rate limiting
└── DNS cache

SQS
├── visibility timeout
├── retry/backoff
└── DLQ

Metadata DB
├── URL status
├── Domain/robots state
├── S3 references
├── content hash
└── crawl depth
```

------------------------------------------------------------------------

# 18. End-to-End Flow

``` text
URL discovered
    ↓
URL-level dedup
    ↓
Frontier SQS
    ↓
Crawler
    ↓
Check robots.txt
    ↓
Check crawl delay / per-domain rate limit
    ↓
DNS cache / resolution
    ↓
Fetch HTML
    ↓
Store Raw HTML in S3
    ↓
Update Metadata
    ↓
ACK Frontier message
    ↓
Parsing SQS
    ↓
Parser downloads HTML
    ↓
Content hash dedup
    ↓
Extract Text + URLs
   ↓              ↓
S3 Text        URL Dedup
                  ↓
              Frontier
```

------------------------------------------------------------------------

# 19. Failure Cheat Sheet

  Failure / Problem                  Solution
  ---------------------------------- --------------------------------------------
  Crawler crashes                    SQS visibility timeout → message reappears
  Temporary fetch failure            Exponential backoff
  Permanent repeated failure         DLQ
  Parser crashes                     Durable Parsing Queue
  Same URL discovered repeatedly     URL-level dedup
  Different URLs have same content   Content hash dedup
  Too many requests to one domain    Per-domain rate limiter / lock
  Workers retry simultaneously       Jitter
  DNS bottleneck                     DNS cache + multiple providers
  Infinite link graph                Maximum crawl depth

------------------------------------------------------------------------

# 20. Additional Deep Dives

### Dynamic Content

JavaScript-rendered content can require a headless browser such as
Puppeteer.

### Large Files

可以先发 HTTP `HEAD`，查看 `Content-Length`，超过阈值（例如 10MB）就
skip。

### Continuous Crawling

如果从 one-time crawl 变成持续更新，可以增加：

``` text
Metadata DB
    ↓
URL Scheduler
    ↓
Frontier
```

Scheduler 根据 `lastCrawlTime`、popularity 等决定 recrawl time。

### Priority Crawling

可以使用 multiple SQS queues：

``` text
High Priority
Medium Priority
Low Priority
```

Crawler 优先消费 high-priority queue。

------------------------------------------------------------------------

# 21. Senior SDE Interview Strategy

Senior candidate 不应该只停在：

``` text
Queue → Crawler → S3
```

推荐主动推进：

``` text
Requirements
   ↓
Simple Data Flow
   ↓
High-Level Design
   ↓
Fault Tolerance
→ Pipeline + SQS + Retry + DLQ
   ↓
Politeness
→ robots.txt + per-domain coordination
   ↓
Scaling
→ I/O throughput + horizontal scaling
   ↓
Hidden Bottleneck
→ DNS
   ↓
Efficiency
→ URL + Content Dedup
   ↓
Crawler Traps
→ Max Depth
```

Senior 的关键不是背具体 AWS API，而是：

> **用 requirements 驱动 architecture，并主动发现
> reliability、scalability 和 performance bottlenecks。**

------------------------------------------------------------------------

# 22. Interview Answer Template

> I'll start with a URL frontier. Crawler workers will resolve DNS and
> fetch pages, store raw HTML in blob storage, and send references to a
> separate parsing stage that extracts text and discovers new URLs.

> Fetching external websites is failure-prone, so I'll decouple fetching
> and parsing with durable queues. This lets each stage retry and scale
> independently.

> SQS is a reasonable choice because visibility timeout allows
> unfinished work to become available again after worker failures, while
> repeated failures can be moved to a DLQ.

> Since crawlers run concurrently, I'll also enforce robots.txt rules
> and global per-domain rate limits, using shared state such as Redis
> for per-domain coordination.

> Finally, I'll horizontally scale the I/O-bound fetchers across many
> domains, cache DNS, deduplicate URLs before fetching, deduplicate
> content by hash after fetching, and autoscale parsers based on queue
> depth.

------------------------------------------------------------------------

# 23. Final Interview Cheat Sheet

  Interviewer asks...                  Think...
  ------------------------------------ -----------------------------------------
  Basic crawl flow?                    Frontier → Fetch → Parse → Discover
  Why pipeline?                        Failure isolation + independent scaling
  Worker crashes?                      Durable Queue + Visibility Timeout
  Website temporarily fails?           Exponential Backoff
  Keeps failing?                       DLQ
  Where store HTML?                    Blob Storage, not Queue
  Respect website?                     robots.txt + crawl delay
  Multiple crawlers hit same domain?   Per-domain coordination
  Retry storm?                         Jitter
  Scale to 10B?                        I/O horizontal scaling + BOE
  Parser scaling?                      Queue-depth autoscaling
  Hidden bottleneck?                   DNS
  Same URL?                            URL-level dedup
  Same content, different URLs?        Content hash
  Infinite crawl?                      Maximum depth
  Continuous updates?                  URL Scheduler

------------------------------------------------------------------------

# 24. One-Line Mental Model

``` text
Seed URLs
   ↓
Dedup
   ↓
Frontier Queue
   ↓
Polite + Rate-Limited Fetchers
   ↓
Raw HTML Blob Storage
   ↓
Parsing Queue
   ↓
Parsing Workers
   ↓
Text Storage + Newly Discovered URLs
   ↓
Repeat
```

> **Web Crawler 的核心不是"不断发 HTTP requests"，而是一个
> fault-tolerant、polite、horizontally scalable asynchronous
> pipeline：durable queues 管 progress/retry，blob storage
> 存大对象，metadata 管状态，per-domain coordination 保证
> politeness，dedup、DNS cache 和 autoscaling 提高效率。**
