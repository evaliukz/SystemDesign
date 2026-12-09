# Scaling Writes：从零学会写扩容

来源：Hello Interview — Scaling Writes（2025-07-09）。中文类比、计算和工程补充为学习用改写，页码对应上传 PDF。

## 1. 为什么写比读难？（2–4 页）
想象学校登记学生成绩。读成绩可以复印很多份，但修改成绩必须让权威记录正确更新。数据库写入可能涉及 CPU、磁盘持久化、索引、网络、锁与复制。原文图显示两种压力：突然暴涨的峰值，以及长期持续增长。
![原文第 3 页图示](images/scaling-writes-page-03.png)
四种策略：单机优化与选库、Sharding/Partitioning、Queue/Load Shedding、Batching/Hierarchical Aggregation。不要为了面试而过度设计。

## 2. Vertical Scaling 与容量估算（4–5 页）
先换更强的电脑：CPU、RAM、SSD、网络。假设每秒 20k 条、每条 500 bytes，原始数据流量约 10 MB/s；但 WAL、索引、复制和协议会增加实际负载。先测瓶颈，不能只用带宽推断数据库 QPS。单机优化简单，但有硬件上限与成本。

## 3. Database Choices：为什么 Cassandra 写得快？（5–7 页）
把图书馆账本想成两种：每次翻到旧页修改，或先在新页追加变更，之后整理。Cassandra 的典型写路径是 commit log + memtable，之后 flush 为 SSTable，再 compaction 合并。顺序追加和批量整理有利于高写吞吐，但读可能需要查多个结构。B-tree 数据库也有 WAL，并非每次写都立即随机落盘；性能取决于工作负载。原文给的吞吐数字只是示意，不是产品保证。
| 数据库类型 | 适合例子 |
|---|---|
| Cassandra / LSM | 大量事件写入、按 key 查询 |
| InfluxDB / TimescaleDB | 带时间戳的监控指标 |
| LevelDB | 本地有序 KV 存储 |
| ClickHouse | 批量写入、分析查询 |
减少不必要索引、优化 WAL/group commit 可以降低写成本。不能为了速度随意关闭必要约束或持久化保证。读写优化经常互相牵制。

## 4. Horizontal Sharding：十个快递站分包裹（7–10 页）
一台服务器每秒能处理 1,000 次写，十台理想情况下 10,000 次。关键是每台只负责一部分数据，而不是十台都写同样的数据。Redis Cluster 通过 key 哈希得到 slot，再用 slot map 找负责节点；实际 Redis 使用 CRC16 和 16384 slots。客户端维护路由信息，迁移时需要更新映射。Consistent hashing 是另一种分配方式。
![原文第 8 页图示](images/scaling-writes-page-08.png)
```python
# 简化示例，不是 Redis Cluster 的真实算法
shard = stable_hash(user_id) % num_shards
```
不要用国家作为唯一分片键：大国流量可能压垮一台，小国服务器却闲着。哈希 userId 通常更均匀，但超级活跃用户仍可能形成热点。选 key 同时考虑读取是否要访问所有分片。
![原文第 10 页图示](images/scaling-writes-page-10.png)

## 5. Vertical Partitioning：把不同工作分给不同办公室（11–13 页）
Horizontal 分行（学生 A-M 与 N-Z）；Vertical 分列（成绩和健康档案分开）。原文社交帖子例子：post_content 保存正文，post_metrics 保存高频点赞/浏览计数，post_analytics 保存追加式事件。正文读多写少，可用传统索引；计数高频更新，可用专门计数存储；分析数据可用列式或时间序列数据库。代价是跨表/跨库组合、事务与一致性更复杂。
![原文第 11 页图示](images/scaling-writes-page-11.png)
![原文第 12 页图示](images/scaling-writes-page-12.png)

## 6. Queue：快递站的等待区（13–15 页）
Kafka/SQS 放在 App 与 DB 之间，先接受任务，Worker 按数据库能承受的速度写入。客户端收到 accepted 不等于数据库已经提交；可返回任务 ID 并查询状态。
![原文第 14 页图示](images/scaling-writes-page-14.png)
假设平时 1,000/s，峰值 4,000/s 持续 10 秒，数据库容量 2,000/s：积压 (4,000-2,000)*10=20,000 条。恢复平时流量后净消化 1,000/s，需要 20 秒清空。若流量长期 4,000/s，队列永远越积越多。Queue 只能削峰，不能创造容量。Autoscaling 也需要时间。
工程补充：设置队列上限、监控最老消息年龄、重试退避、死信队列；至少一次投递可能重复，使用 eventId 幂等去重。数据库提交后才确认消息，仍需处理提交成功但 ACK 丢失的情况。

## 7. Load Shedding：忙不过来先保重要业务（15–16 页）
Uber 司机每几秒报告位置。如果只需要最新位置，旧位置排队一分钟后已经没用。可以减少上报频率或拒绝部分更新，优先保留较新的位置。原文图用距离上次更新 15 秒作为示例阈值。
![原文第 16 页图示](images/scaling-writes-page-16.png)
但如果是 Strava 完整运动轨迹，丢位置可能破坏路线；如果是付款、订单或审计日志，更不能随意丢弃。应明确哪些写允许丢、哪些必须持久化；对不可丢请求可以明确拒绝并让客户端安全重试。429/503 与退避可用于过载保护。

## 8. Batching：攒够一箱再送（16–19 页）
每次写入都有固定开销：网络往返、事务启动、日志刷新。假设每次固定 2ms，每条额外 0.1ms，100 次单写需要约 210ms；合成一批约 12ms（示意，不是实测）。Application layer 可从 Kafka 读取并批量写库；如果内存是唯一数据来源，进程崩溃会丢掉未提交的批次。Intermediate processing 可将同一 post 的点赞增量合并。
![原文第 18 页图示](images/scaling-writes-page-18.png)
```python
from collections import Counter
counts = Counter(event.post_id for event in batch)
for post_id, delta in counts.items():
    db.atomic_increment(post_id, delta)
```
100 个同一帖子的点赞可以合成一次 +100；100 个不同帖子的点赞可能仍需更新 100 行，只减少网络和事务开销。重放 batch 会重复加数，需设计幂等处理。Database layer 可用 group commit 或调整持久化刷新策略。工程补充：Redis AOF 常见 everysec 配置并非原文所述通用 100ms 默认值；应核对具体版本和配置，不能牺牲未获允许的耐久性。

## 9. Hierarchical Aggregation：班长、年级长、校长（19–22 页）
直播间有百万观众，每个人的评论和点赞都要通知其他人。直接让一台服务器处理所有输入并广播给所有观众会过载。
![原文第 20 页图示](images/scaling-writes-page-20.png)
第一步：Broadcast Nodes 分组负责观众连接。Root 只向各广播节点发更新，节点再发给自己的观众。这样减少 Root 的 fan-out（扇出），但总末端投递仍然存在。
![原文第 21 页图示](images/scaling-writes-page-21.png)
第二步：Write Processors 按 commentId 分组接收事件，在短窗口内聚合计数，再交给 Root 合并。Root 不必逐条处理所有点赞，降低 fan-in（扇入）。
![原文第 22 页图示](images/scaling-writes-page-22.png)
```text
观众 → Write Processors → Root Reducer → Broadcast Nodes → 观众
       局部计数              合并全局结果       分组广播
```
例如 100 个处理器每秒各收 1,000 条可合并事件，若每个只输出 10 个聚合结果，Root 每秒收到约 1,000 条而非 100,000 条。独立评论正文不能简单合并成计数；需要保留必要事件。窗口增加延迟，计数需要去重，平均值要合并 sum/count 而不是简单平均各组平均值。

## 10. 何时使用与何时不用（23–24 页）
Instagram：按 userId 分片，内容和指标分离。News Feed：明星发帖写扩散巨大，考虑 fan-out-on-read 与普通用户 fan-out-on-write 混合。Search：索引构建和预处理适合批量。直播评论：分层聚合和广播。低流量系统不要无端增加队列与分片。每种方案都需要证明业务允许其代价。

## 11. Deep Dive：Resharding 不停机搬家（24–25 页）
从 8 个仓库增加到 16 个。直接停机搬所有货会影响服务。原文建议逐步迁移与双写。工程补充：先建立新路由和迁移状态，复制历史数据，再用 CDC 或可靠双写追平增量，校验后切换读写，最后清理旧数据。双写本身不是原子操作，可能一边成功一边失败；需要版本、重试、对账与切换协议，避免旧数据覆盖新数据。迁移期间不要盲目优先读尚未完成的新分片。

## 12. Deep Dive：Hot Key（25–27 页）
明星帖子每秒 100,000 个点赞，即使普通帖子均匀分片，这一个 key 仍会压垮单个分片。把一个计数拆成 100 个子计数，每个理想承担 1,000/s。读取时求和。
![原文第 26 页图示](images/scaling-writes-page-26.png)
```python
bucket = stable_hash(event_id) % 100
increment(f'post:{post_id}:likes:{bucket}')
# 读取：sum(get_all_buckets(post_id))
```
Split All Keys：所有 key 固定拆 k 份，简单但读放大、额外计数记录占空间。Dynamic Split：仅热点拆分，省资源但需要读写双方知道拆分规则。可以让读者始终查全部可能子键，或发布带版本的拆分元数据。动态迁移要避免重复计数和漏计数。拆分适合可聚合计数，不适合必须原子修改的用户档案；银行余额也不能仅靠拆分求和来保证不透支。

## 13. 面试速记与自测（27–29 页）
| 问题 | 答案 |
|---|---|
| 单机还有资源？ | 先优化硬件、索引、写路径 |
| 长期写入超过容量？ | 分片或提升处理容量 |
| 短时流量峰值？ | 有界队列，确认可接受延迟 |
| 旧位置不再有价值？ | 按业务允许范围丢弃/合并 |
| 同一计数大量更新？ | Batch / 分桶计数 |
| 百万观众实时互动？ | 分层聚合 + 广播节点 |
| 分片后单 key 仍热？ | 可聚合数据拆子键 |

英文面试表达：I would estimate the steady-state and peak write throughput first. If one database is insufficient, I would shard by a key that balances load and preserves important access patterns. For short bursts, I would use a bounded queue, and for aggregatable events, I would batch updates.

**心法：分开写（Sharding）、攒着写（Queue）、合并写（Batch）、分层写（Aggregation）、必要时少写（Load Shedding）。**


## 附录：原文全部页面（保留所有图片与图注）

以下为原 PDF 页面渲染，便于对照原文；正文已嵌入重点图示。

### 原文第 1 页

![原文第 1 页](images/scaling-writes-page-01.png)

### 原文第 2 页

![原文第 2 页](images/scaling-writes-page-02.png)

### 原文第 3 页

![原文第 3 页](images/scaling-writes-page-03.png)

### 原文第 4 页

![原文第 4 页](images/scaling-writes-page-04.png)

### 原文第 5 页

![原文第 5 页](images/scaling-writes-page-05.png)

### 原文第 6 页

![原文第 6 页](images/scaling-writes-page-06.png)

### 原文第 7 页

![原文第 7 页](images/scaling-writes-page-07.png)

### 原文第 8 页

![原文第 8 页](images/scaling-writes-page-08.png)

### 原文第 9 页

![原文第 9 页](images/scaling-writes-page-09.png)

### 原文第 10 页

![原文第 10 页](images/scaling-writes-page-10.png)

### 原文第 11 页

![原文第 11 页](images/scaling-writes-page-11.png)

### 原文第 12 页

![原文第 12 页](images/scaling-writes-page-12.png)

### 原文第 13 页

![原文第 13 页](images/scaling-writes-page-13.png)

### 原文第 14 页

![原文第 14 页](images/scaling-writes-page-14.png)

### 原文第 15 页

![原文第 15 页](images/scaling-writes-page-15.png)

### 原文第 16 页

![原文第 16 页](images/scaling-writes-page-16.png)

### 原文第 17 页

![原文第 17 页](images/scaling-writes-page-17.png)

### 原文第 18 页

![原文第 18 页](images/scaling-writes-page-18.png)

### 原文第 19 页

![原文第 19 页](images/scaling-writes-page-19.png)

### 原文第 20 页

![原文第 20 页](images/scaling-writes-page-20.png)

### 原文第 21 页

![原文第 21 页](images/scaling-writes-page-21.png)

### 原文第 22 页

![原文第 22 页](images/scaling-writes-page-22.png)

### 原文第 23 页

![原文第 23 页](images/scaling-writes-page-23.png)

### 原文第 24 页

![原文第 24 页](images/scaling-writes-page-24.png)

### 原文第 25 页

![原文第 25 页](images/scaling-writes-page-25.png)

### 原文第 26 页

![原文第 26 页](images/scaling-writes-page-26.png)

### 原文第 27 页

![原文第 27 页](images/scaling-writes-page-27.png)

### 原文第 28 页

![原文第 28 页](images/scaling-writes-page-28.png)

### 原文第 29 页

![原文第 29 页](images/scaling-writes-page-29.png)
