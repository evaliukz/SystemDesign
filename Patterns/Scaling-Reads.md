# Scaling Reads：从零学会读扩容

来源：Hello Interview — Scaling Reads（2025-07-16）。以下中文解释、数字例子和面试补充为学习用改写，页码对应上传 PDF。

## 1. 为什么读会压垮数据库？（原文 2–3 页）
想象学校只有一个图书管理员。一个学生写一本书，却有一千个人要借阅。Instagram 发一次照片，之后每次打开首页都可能查作者、点赞、评论等几十项信息。读写比可能达到 100:1。QPS 是每秒请求数；一个 API 请求可能产生多次数据库查询。假设每秒 2,000 次首页请求，每次 50 次查询，就是 100,000 DB QPS。先测 CPU、磁盘、网络、慢查询与 p99 延迟，再决定扩容。

原文路线：先优化单库，再横向扩容，最后增加外部缓存。实际工程中也可以先加缓存，取决于瓶颈。

## 2. Index：给数据库做一本目录（4–5 页）
没有目录时，找一个学生要翻完百万张登记卡；有按姓名排序的目录，就可以快速定位。B-tree 像多层目录，支持范围与排序；Hash 适合等值查找；全文和地理查询需要专用索引。B-tree 查找通常近似 O(log n)，但返回大量结果仍需额外工作。
![原文第 4 页图示](images/scaling-reads-page-04.png)
```sql
CREATE INDEX idx_users_email ON users(email);
SELECT * FROM users WHERE email = 'a@example.com';
```
复合索引 `(status, created_at)` 通常适合按 status 或 status 加时间查询，不一定适合仅按时间查询。用 EXPLAIN 验证执行计划。索引不是免费的：插入和更新时也要维护目录。不要盲目给每列加索引。

## 3. Vertical Scaling：换更强的电脑（5–6 页）
增加 RAM 可以让更多数据页留在内存，SSD 降低随机 I/O 延迟，更多 CPU 核心提高并发处理能力。就像给管理员换更大的桌子和更快的电脑，不需要立刻新建图书馆。上限是硬件、成本和单机故障域。
![原文第 6 页图示](images/scaling-reads-page-06.png)

## 4. Denormalization：把常用资料放在一起（7–9 页）
原本订单、用户、商品分别放在三个柜子，每次查看订单都要去三个柜子找资料（JOIN）。把订单展示需要的字段提前复制到 order_summary，就能一次读取。
![原文第 8 页图示](images/scaling-reads-page-08.png)
```sql
SELECT user_name, product_name, price FROM order_summary WHERE order_id=123;
```
代价：重复存储、更新多个位置、可能不一致。工程补充：订单成交价本来就应该是历史快照，不能随商品当前价格变化；用户显示名是否同步则取决于业务。
Materialized View（物化视图）是提前计算并保存结果。比如商品有 10 万条评分，不必每次打开页面都计算 AVG，而是后台定期刷新平均分。普通 View 通常保存查询定义而非结果。物化视图有刷新成本与新鲜度问题。

## 5. Read Replica：复印多本书（10–12 页）
Leader 接受写入，Follower 保存副本并处理读。假设每台副本能处理 10k 读/秒，三台理想情况下分担 30k 读/秒，但主库仍承担所有写入和复制开销。副本还可以用于故障切换。
![原文第 11 页图示](images/scaling-reads-page-11.png)
异步复制：主库先确认，再把变化传给副本。你刚改头像，刷新却看到旧头像，这就是 replication lag。同步复制等待指定副本确认，增加写延迟；工程补充：确认收到日志不一定等于已应用，不能仅凭同步复制就承诺所有副本读取强一致。Read-your-writes 可以通过短期读主库或等待副本追上指定日志位置实现。

## 6. Sharding：把不同书分到不同图书馆（12–14 页）
Replica 是每个馆都有全部书；Shard 是每个馆只拥有一部分书。Functional sharding 按业务分开 Posts、Users、Likes；Geographic sharding 按地区分开数据。也可以按 userId 哈希分行。每个分片的数据更小，但跨分片查询需要网络调用和合并，慢分片可能拖累整体延迟。纯读瓶颈往往优先考虑缓存或副本。
![原文第 13 页图示](images/scaling-reads-page-13.png)
![原文第 14 页图示](images/scaling-reads-page-14.png)

## 7. Cache-aside：把热门书放在桌面（15–16 页）
Redis/Memcached 保存热门查询结果。缓存命中（hit）直接返回；未命中（miss）才查数据库并填充缓存。假设 100k 读/秒、95% hit rate，数据库约承受 5k 读/秒（不含刷新等额外流量）。缓存不是权威数据库。
![原文第 16 页图示](images/scaling-reads-page-16.png)
```python
def get_user(uid):
    key = f'user:{uid}'
    value = cache.get(key)
    if value is not None: return value
    value = db.get_user(uid)
    cache.set(key, value, ttl=300)
    return value
```
TTL 是有效期；eviction 是内存不足时淘汰，两者不同。缓存自身也有 CPU、内存和网络上限。

## 8. Cache Invalidation：旧复印件怎么处理？（16–17 页）
| 策略 | 大白话 | 代价 |
|---|---|---|
| TTL | 每五分钟换一份菜单 | 期间可能旧 |
| Write-through invalidation（原文术语） | 写库后立即更新或删除缓存 | 写路径变慢，失败和竞态需处理 |
| Write-behind invalidation（原文术语） | 把失效通知放队列 | 有延迟窗口 |
| Tagged invalidation | 给相关缓存贴标签，整组失效 | 维护依赖关系 |
| Versioned keys | 新菜单用新版本号 | 版本查询与旧键清理 |
工程补充：TTL 应根据允许陈旧时间设定，但单独 TTL 并不保证严格的新鲜度上界，例如读到滞后副本后重新填充缓存。异步失效不等同于异步写数据库。

## 9. CDN：把书送到离读者最近的地方（17–19 页）
西雅图的用户不必每次访问远方的源站；边缘节点可以缓存公共图片、视频、商品页面或可共享 API 响应。CDN hit 时源站不必处理该请求。注意 cache key、授权、Cookie、Cache-Control；私人消息不能进入共享公共缓存。原文强调共享内容，工程上私有浏览器缓存仍可在合适的安全策略下使用。
![原文第 18 页图示](images/scaling-reads-page-18.png)

## 10. 面试场景与不该使用的情况（19–21 页）
Bitly：短链接映射很少改变，可缓存很久，但删除、禁用仍需处理。Ticketmaster：活动详情可缓存，购票必须在权威库存上原子校验。News Feed：预计算活跃用户首页，分页，只加载最常看的内容。YouTube：元数据和缩略图缓存，观看数允许延迟。小系统先用单库；Uber 位置上报优先看写；协作编辑优先实时同步。降低延迟和降低数据库负载并非同一目标。

## 11. Deep Dive：数据越多查询越慢（21–22 页）
一千万行、每行 200 bytes，完整扫描约 2 GB。即使只找一个 email，也可能扫描大量数据。先用 EXPLAIN 检查索引与扫描，再考虑分片。复合索引顺序与查询过滤、排序模式有关。

## 12. Deep Dive：Hot Key 与 Request Coalescing（23–24 页）
明星发帖，50 万人同时读取同一个 Redis key。即使缓存命中，单个节点也可能被网络和 CPU 压垮。Request coalescing（请求合并）像全班只派一个人去办公室拿答案，其他人等待同一个 Future。它主要减少并发回源或重复后端操作，不能自动解决缓存节点自身的网络瓶颈。
```python
# 概念伪代码：同一 key 共享一次正在执行的加载
if key in inflight:
    return await inflight[key]
# 原子注册共享任务，完成或失败后清理
```
Key fanout：将相同内容复制到 10 个 key，分布到不同节点，随机选一个读。50 万 QPS 理想分为每节点 5 万。代价是 10 份存储与更新协调；必须确认这些 key 实际分散到不同节点。

## 13. Deep Dive：Cache Stampede（24–26 页）
热门首页 12 点整过期，十万人同时查数据库，像食堂关掉自助餐台后所有人挤进厨房。解决方法：分布式锁只让一个请求重建（需超时、失败兜底）；概率提前刷新，越接近过期越可能触发后台更新；后台定时刷新关键热点。工程补充：随机 TTL 可以分散不同 key 同时过期，但不能单独解决一个热门 key 的并发 miss。后台刷新失败仍需兜底；不能无限返回旧数据。

## 14. Deep Dive：版本化缓存与立即更新（26–28 页）
旧地址存 event:123:v42，新地址存 event:123:v43。数据库事务同时更新地址和版本。读取时先取得版本，再查对应内容。晚到的旧请求只能填 v42，不会覆盖 v43。
工程补充：如果版本指针本身陈旧，读者仍会拿到 v42；严格新鲜度要求版本来源可靠，且内容与版本必须匹配。旧版本需要 TTL 清理。复杂 Feed/Search 不容易用单一版本表示，可用显式失效或 deleted-items cache：先过滤已删除帖子，再后台重建 Feed。涉及权限撤销时，应使用可靠的授权检查，不能只依赖可能过期的删除缓存。

## 15. 面试速记与自测（29–30 页）
| 问题 | 答案 |
|---|---|
| 查询慢但 QPS 不高？ | 先看执行计划、索引、数据模型 |
| 很多不同 key 的读？ | 副本、分片，按需求选 |
| 大量重复读？ | Cache-aside / CDN |
| 热 key 命中仍过载？ | 复制热点并分散流量 |
| 热 key 过期击穿？ | 合并请求、提前刷新 |
| 购买最后一张票？ | 权威库存原子校验，不信缓存 |

英文面试表达：I would first measure the read bottleneck and optimize query patterns. For repeated reads, I would add caching with a freshness policy. For diverse reads, I would consider replicas and partitioning, while accounting for replication lag.

**心法：少查（缓存）、快查（索引）、分开查（副本/分片）、提前算（物化视图）。**


## 附录：原文全部页面（保留所有图片与图注）

以下为原 PDF 页面渲染，便于对照原文；正文已嵌入重点图示。

### 原文第 1 页

![原文第 1 页](images/scaling-reads-page-01.png)

### 原文第 2 页

![原文第 2 页](images/scaling-reads-page-02.png)

### 原文第 3 页

![原文第 3 页](images/scaling-reads-page-03.png)

### 原文第 4 页

![原文第 4 页](images/scaling-reads-page-04.png)

### 原文第 5 页

![原文第 5 页](images/scaling-reads-page-05.png)

### 原文第 6 页

![原文第 6 页](images/scaling-reads-page-06.png)

### 原文第 7 页

![原文第 7 页](images/scaling-reads-page-07.png)

### 原文第 8 页

![原文第 8 页](images/scaling-reads-page-08.png)

### 原文第 9 页

![原文第 9 页](images/scaling-reads-page-09.png)

### 原文第 10 页

![原文第 10 页](images/scaling-reads-page-10.png)

### 原文第 11 页

![原文第 11 页](images/scaling-reads-page-11.png)

### 原文第 12 页

![原文第 12 页](images/scaling-reads-page-12.png)

### 原文第 13 页

![原文第 13 页](images/scaling-reads-page-13.png)

### 原文第 14 页

![原文第 14 页](images/scaling-reads-page-14.png)

### 原文第 15 页

![原文第 15 页](images/scaling-reads-page-15.png)

### 原文第 16 页

![原文第 16 页](images/scaling-reads-page-16.png)

### 原文第 17 页

![原文第 17 页](images/scaling-reads-page-17.png)

### 原文第 18 页

![原文第 18 页](images/scaling-reads-page-18.png)

### 原文第 19 页

![原文第 19 页](images/scaling-reads-page-19.png)

### 原文第 20 页

![原文第 20 页](images/scaling-reads-page-20.png)

### 原文第 21 页

![原文第 21 页](images/scaling-reads-page-21.png)

### 原文第 22 页

![原文第 22 页](images/scaling-reads-page-22.png)

### 原文第 23 页

![原文第 23 页](images/scaling-reads-page-23.png)

### 原文第 24 页

![原文第 24 页](images/scaling-reads-page-24.png)

### 原文第 25 页

![原文第 25 页](images/scaling-reads-page-25.png)

### 原文第 26 页

![原文第 26 页](images/scaling-reads-page-26.png)

### 原文第 27 页

![原文第 27 页](images/scaling-reads-page-27.png)

### 原文第 28 页

![原文第 28 页](images/scaling-reads-page-28.png)

### 原文第 29 页

![原文第 29 页](images/scaling-reads-page-29.png)

### 原文第 30 页

![原文第 30 页](images/scaling-reads-page-30.png)
