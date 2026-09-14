# Job Scheduler System Design

> 核心心智模型：
> **DB 负责"别忘了未来有哪些活"，
> Watcher提前把快到点的活搬进 Queue，
> Queue 负责"到点叫 Worker"；
> Worker 挂了靠Visibility Timeout 重新派活；
> 因为可能重复执行，所以 Task 必须Idempotent。**

## 1. Requirements

### Functional

-   Users should be able to schedule jobs to be executed immediately, at a future date, or on a recurring schedule (ie. "every day at 10:00 AM").
-   Users should be able monitor the status of their jobs.

### Non-functional

-   The system should be highly available (availability > consistency).
-   The system should execute jobs within 2s of their scheduled time.
-   The system should be scalable to support up to 10k jobs per second.
-   The system should ensure at-least-once execution of jobs.

------------------------------------------------------------------------

## 2. 要和Interviewer讨论definition是什么？ 

-   `Task` 是可复用的工作定义，例如 `send_email`
-   `Job` 是带 schedule 和parameters 的具体任务实例

为什么 Job Definition 和 Execution Instance 要分开？

Recurring job 例如"每天 10 点发报告"只有一个 Job definition，但每天都有一个具体 Execution：

``` text
Job: Daily Report at 10 AM
          ↓
Mon 10:00 Execution
Tue 10:00 Execution
Wed 10:00 Execution
```

所以：

``` text
Jobs table
- job_id
- user_id
- task_id
- schedule
- parameters

Executions table
- time_bucket
- execution_time + job_id
- job_id
- user_id
- status
- attempt
```

这样不需要不断扫描、计算数据库里所有 CRON expressions才知道"接下来谁该执行"。

------------------------------------------------------------------------

## 3. Time Bucket 与 Hot Partition

最重要的 access pattern 是：接下来几分钟有哪些 executions 要运行？

因此用 execution time 的 hour bucket 做 partition key：

``` python
time_bucket = (execution_time // 3600) * 3600
```

查询 upcoming jobs 只需 current/next bucket。

但 10K jobs/sec 时，当前小时的 writes 全打到同一个 bucket，会形成：

``` text
Current Hour
    ↓
Same Partition
    ↓
🔥 Hot Partition
```

解决：**Write Sharding**

``` text
10AM#shard_0
10AM#shard_1
...
10AM#shard_N
```

写入随机分散；读取时并行 query 当前 bucket 的所有 shards，再 merge。

**记忆：Time bucket 优化读；Write sharding 解决它制造的写热点。**

------------------------------------------------------------------------

## 4. 为什么不能每 2 秒 Poll DB？

为了 ±2 秒 precision，直觉方案是：

``` text
Every 2 seconds
→ query DB for due jobs
```

但 10K jobs/sec 意味着一次可能处理约 20K jobs，还包括 DB latency、network、serialization、dispatch 和 worker startup。

所以 DB polling frequency 会直接限制 scheduling precision，并给 DB 带来持续重负载。

因此引出这道题最关键的 Senior 设计：

# Two-Phase Scheduler

------------------------------------------------------------------------

## 5. Two-Phase / Two-Layer Scheduling

### Phase 1 --- Durable Long-Term Scheduling

DB 保存所有未来 Execution。

Watcher 周期性查询：

``` text
未来约 5 分钟要执行的 jobs
```

### Phase 2 --- Precise Near-Term Delivery

Watcher 把这些 executions 放进支持 delayed delivery 的 Queue：

``` text
Executions DB
      ↓
    Watcher
      ↓
 jobs due soon
      ↓
Delayed Message Queue
      ↓
    Workers
```

核心：

> **Database = durability + long-term scheduling**\
> **Queue = near-term precise delivery**

------------------------------------------------------------------------

## 6. 为什么 SQS 很适合？

假设现在 10:00，job 要 10:03 执行：

``` text
send message with ~180 sec delay
       ↓
message exists but invisible
       ↓
10:03 becomes visible
       ↓
Worker receives it
```

材料中的设计提前约 5 分钟把 jobs 搬到 SQS，而 SQS Delivery Delay 最长 15
分钟，因此窗口足够。

注意：Delivery Delay 是 minimum delay，不是 hard real-time guarantee。

### 新建的近未来 Job

如果 Watcher 10:00 已扫完，而用户 10:01 新建一个 10:02 执行的
job，等下次 Watcher 就晚了。

所以：

``` text
scheduled_time < now + scheduling_window
        ↓
directly enqueue to SQS with delay
```

否则留在 DB，等 Watcher 搬运。

------------------------------------------------------------------------

## 7. Worker Execution

``` text
SQS
 ↓
Worker receives message
 ↓
Execute Task
 ↓
Update Execution Status
 ↓
Delete message on success
```

常见 status：

``` text
PENDING
IN_PROGRESS
RETRYING
COMPLETED
FAILED
```

steady 10K jobs/sec + 2s precision 的 workload，材料偏向
containers：可以 pre-warm worker pool，并按 queue depth
autoscale。Lambda 更弹性，但 cold start 可能影响 precision，而且 steady
high-volume 下成本可能更高。

------------------------------------------------------------------------

# 8. Visible Failure vs Invisible Failure

## Visible Failure

Worker 还活着，并明确知道 task 报错：

``` text
try execute
   ↓
exception
   ↓
log
update RETRYING
retry with exponential backoff
```

例如：

``` text
Retry 1 → 5s
Retry 2 → 25s
Retry 3 → 125s
```

超过 retry limit：

``` text
FAILED / DLQ
```

## Invisible Failure

更难的是：

``` text
Worker receives Job
       ↓
starts processing
       ↓
💥 Worker crashes
```

Worker 已经死了，所以没机会报告 failure。

大白话：

> **活着的 worker 会说"我失败了"；死掉的 worker
> 不会说话，所以系统必须靠别的机制发现这份活没有完成。**

------------------------------------------------------------------------

# 9. Approach 1 --- Worker Health Checks

``` text
Monitoring Service
      ↓
GET /health
      ↓
Thousands of Workers
```

连续几次 health check 不响应，就认为 worker failed 并重新分配 job。

问题： - thousands of workers → polling 很重； - network glitch 会造成
false positive； - health checker 和 scheduler 还要协调"哪些 jobs
属于这个 worker"； - monitoring service 自己也可能挂。

所以它能做，但为了 job ownership/failure recovery 会引入额外
infrastructure 和 coordination。

------------------------------------------------------------------------

# 10. Approach 2 --- Job Leasing

大白话：

> **Worker 不是永久拿走 Job，而是把 Job "租"一小段时间。**

``` text
Job 123
leased_to = Worker A
lease_until = 10:30:15
```

Worker 还在运行就不断续租：

``` text
10:30:00
→ extend lease to 10:30:30
```

Worker crash：

``` text
heartbeat stops
→ lease expires
→ Worker B can acquire Job
```

这叫：

``` text
Temporary Ownership + Expiration
```

### Lease 的麻烦

1.  **大量 renewal writes**：高吞吐系统里 heartbeat 会制造大量 DB
    updates。
2.  **Clock synchronization**：不同 worker 时钟不一致可能导致误判 lease
    expiration。
3.  **Network partition**：

``` text
Worker A still executing
but cannot reach DB to renew
        ↓
lease expires
        ↓
Worker B acquires job
        ↓
A and B may both execute
```

所以 lease 并不能神奇地提供 exactly-once。

------------------------------------------------------------------------

# 11. Approach 3 --- SQS Visibility Timeout

这是本题最漂亮的答案，因为：

> **SQS 已经替我们实现了类似 Job Lease 的机制。**

``` text
Message visible
      ↓
Worker A receives it
      ↓
Message becomes invisible
      ↓
Worker A owns processing window
```

成功：

``` text
execute successfully
→ delete message
```

Worker crash：

``` text
message not deleted
      ↓
visibility timeout expires
      ↓
message visible again
      ↓
Worker B retries
```

不用额外维护： - worker health polling - DB lease table - lease-expiry
scanner

------------------------------------------------------------------------

# 12. Long-Running Jobs：Heartbeat

假设：

``` text
Visibility Timeout = 30 sec
Job duration = 5 min
```

如果不续：

``` text
30 sec later
→ message visible
→ Worker B may start same job
```

所以 Worker A 定期：

``` text
every ~15 sec
→ ChangeMessageVisibility()
→ extend timeout
```

这就是 **heartbeat**。

``` text
Worker alive
→ heartbeat
→ keep extending lease

Worker crashes
→ heartbeat stops
→ timeout expires
→ another worker retries
```

### 为什么不直接设 10 分钟 timeout？

如果 Worker 第 5 秒就挂：

``` text
10-minute timeout
→ recovery may wait almost 10 minutes
```

而：

``` text
30-sec timeout + heartbeat
```

可以兼顾：

-   long-running jobs
-   fast failure recovery

**记忆：Visibility Timeout = Lease；ChangeMessageVisibility = Heartbeat
/ Renew Lease。**

------------------------------------------------------------------------

# 13. Health Check vs DB Lease vs SQS

  --------------------------------------------------------------------------
  Approach                大白话                  主要问题
  ----------------------- ----------------------- --------------------------
  Health Check            不停问                  polling、false
                          Worker"你还活着吗？"    positives、额外协调

  DB Job Lease            Worker 定期给 Job       renewal
                          的租约续费              writes、clock、partition

  SQS Visibility Timeout  Queue 自带临时 Job      本题最简单，failure
                          ownership               recovery built in
  --------------------------------------------------------------------------

Senior 面试回答：

> **I would use SQS visibility timeout as a lease on the job, and extend
> it periodically for long-running tasks. If the worker crashes, the
> heartbeat stops and the message automatically becomes visible for
> another worker.**

------------------------------------------------------------------------

# 14. At-Least-Once 为什么意味着 Duplicate Execution？

考虑最关键的 failure window：

``` text
Worker A receives Job
       ↓
performs side effect successfully
       ↓
💥 crashes BEFORE deleting SQS message
       ↓
visibility timeout expires
       ↓
Worker B receives same Job
       ↓
executes again
```

Queue 无法知道 A 是：

``` text
crashed BEFORE side effect
```

还是：

``` text
completed side effect
but crashed BEFORE ACK
```

为了保证"不丢 Job"，系统必须 retry。

因此：

> **At-least-once = no lost jobs, but duplicate execution is possible.**

这会自然引出 **Idempotency**。

------------------------------------------------------------------------

# 15. Idempotency 大白话

> **同一个 operation 做一遍和重复做很多遍，最终业务结果一样。**

❌ 非 idempotent：

``` text
increment balance by $100
```

执行两遍：

``` text
+$200
```

✅ 更容易 idempotent：

``` text
set payment status = PAID
```

执行很多遍仍然：

``` text
PAID
```

------------------------------------------------------------------------

# 16. Idempotency Approaches

## A. 什么都不做

``` text
receive duplicate
→ execute again
```

欢迎邮件会发多封，转账可能转多次。现实系统通常不可接受。

## B. Dedup Table

执行前：

``` text
Have I processed execution_id X?
 ├─ Yes → Skip
 └─ No  → Execute
```

可以用：

``` text
execution_id = job_id + scheduled_execution_time
```

问题： - 每个 job 多 DB operations； - table 要 cleanup； - naive
`check → execute → insert` 仍存在 race window。

## C. Naturally Idempotent Operation + Idempotency Key

更 robust：

``` text
Every execution carries a unique idempotency_key
```

下游 service 使用这个 key 去重。

例如：

``` text
job123-20260913T100000
```

第一次：

``` text
perform payment
→ store result for key
```

重试：

``` text
same key
→ return previous result
→ don't charge again
```

也尽量把：

``` text
increment counter
```

改造成类似：

``` text
set counter to X
```

或使用 conditional operations。

------------------------------------------------------------------------

# 17. Reliability 的完整推理链

Senior 面试最值得掌握的是这条链，而不是背 SQS API：

``` text
Worker can crash
      ↓
Need Retry
      ↓
Retry can duplicate execution
      ↓
At-Least-Once
      ↓
Need Idempotency
```

也就是：

> **Failure recovery solves lost work, but creates duplicate-work risk;
> idempotency solves that new problem.**

------------------------------------------------------------------------

# 18. Final Architecture

``` text
Client
  ↓
API Gateway
  ↓
Scheduler Service
  ↓
┌───────────────────────────────┐
│ Job Store / DynamoDB          │
│                               │
│ Jobs                          │
│ - jobId                       │
│ - userId                      │
│ - taskId                      │
│ - params                      │
│ - schedule                    │
│                               │
│ Executions                    │
│ - time bucket + write shard   │
│ - execution time              │
│ - jobId                       │
│ - status                      │
│ - attempt                     │
└──────────────┬────────────────┘
               ↓
            Watcher
     polls executions due soon
               ↓
        ┌───────────────┐
        │ SQS           │
        │ Delivery Delay│
        │ Visibility    │
        │ Retry/Backoff │
        │ DLQ           │
        └──────┬────────┘
               ↓
          Worker Pool
       ↙       ↓       ↘
   Worker    Worker    Worker
               ↓
        Execute Task
               ↓
       Downstream Service
       + Idempotency Key
               ↓
       Update Execution Status
```

Query side：

``` text
Client
 ↓
Query Service
 ↓
Executions GSI
(user_id + execution_time)
```

------------------------------------------------------------------------

# 19. End-to-End Lifecycle

``` text
1. User creates Job
        ↓
2. Persist Job definition
        ↓
3. Create Execution instance
        ↓
4. Future execution remains durable in DB
        ↓
5. Watcher finds executions due within ~5 min
        ↓
6. Send to SQS with Delivery Delay
        ↓
7. At scheduled time message becomes visible
        ↓
8. Worker receives it
        ↓
9. Visibility Timeout starts
        ↓
10. Long job periodically heartbeats
        ↓
11. Execute with idempotency key
        ↓
Success:
  update COMPLETED → delete message

Visible Failure:
  RETRYING → exponential backoff → FAILED/DLQ

Invisible Failure:
  heartbeat stops → visibility expires
  → message visible → another worker retries
```

------------------------------------------------------------------------

# 20. Senior SDE 面试怎么主动 Drive Conversation

不要等 interviewer 问：

> "What happens if a worker goes down?"

你应该主动说：

> **We have an at-least-once requirement, so I'd like to consider both
> visible task failures and invisible worker failures.**

然后：

> **For invisible failures, instead of building a separate worker
> health-monitoring system, I can use SQS visibility timeout as a lease.
> For long-running jobs, workers periodically extend the timeout as a
> heartbeat.**

再主动指出新的问题：

> **This means duplicate execution is possible if a worker completes the
> side effect but crashes before deleting the message, so task handlers
> and downstream side effects must be idempotent.**

这体现 Senior-level 思路：

``` text
Requirement
   ↓
Failure Mode
   ↓
Design Mechanism
   ↓
New Failure Mode introduced
   ↓
Mitigation
```

------------------------------------------------------------------------

# 21. Senior Interview 主线

``` text
Requirements
   ↓
10K jobs/sec
2-sec precision
At-least-once
   ↓
Job vs Execution
   ↓
Time Bucket
   ↓
Hot Partition
→ Write Sharding
   ↓
2-sec precision problem
   ↓
Two-Phase Scheduler
   ↓
DB → Watcher → Delayed Queue
   ↓
Worker Failure
   ↓
Visibility Timeout + Heartbeat
   ↓
At-Least-Once
   ↓
Duplicate Execution
   ↓
Idempotency
```

如果你能自己把这条因果链讲出来，比单纯画出 architecture diagram 更接近
Senior SDE bar。

------------------------------------------------------------------------

# 22. Interview Cheat Sheet

  -----------------------------------------------------------------------
  Interviewer asks...                 First thing to think
  ----------------------------------- -----------------------------------
  Recurring jobs?                     Job definition vs Execution
                                      instance

  Find upcoming jobs?                 Time bucket

  Bucket becomes hot?                 Write sharding

  Execute within 2 sec?               Two-phase scheduler

  Why two phases?                     DB durability + Queue precision

  New job due in \<5 min?             Direct delayed enqueue

  Why SQS?                            Delay + visibility timeout + DLQ

  Visible failure?                    Retry + exponential backoff

  Worker crashes?                     Visibility timeout

  Long-running job?                   Heartbeat / extend visibility

  Why not health checks?              polling + false positives +
                                      coordination

  Why not DB lease?                   renewal writes + clocks +
                                      partitions

  Can job execute twice?              Yes: at-least-once

  How prevent duplicate side effect?  Idempotency

  Best idempotency mechanism?         execution idempotency key +
                                      conditional downstream operation

  10K writes/sec?                     partition design + write sharding

  Scale workers?                      queue depth + autoscaling
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 23. 三句话一定要记住

### Two-Phase Scheduling

``` text
DB = durable long-term schedule
Queue = precise near-term delivery
```

### Invisible Failure

``` text
Visibility Timeout = temporary job lease
Heartbeat = renew the lease
```

### At-Least-Once

``` text
At-Least-Once
→ duplicates possible
→ Idempotency required
```

------------------------------------------------------------------------

# 24. 最终大白话总结

> **Job Scheduler 就是：DB 负责"别忘了未来有哪些活"，Watcher
> 提前把快到点的活搬进 Queue，Queue 负责"到点叫 Worker"；Visibility
> Timeout 负责"Worker
> 死了以后把活重新放出来"；因为重新派活可能让同一个任务做两遍，所以真正的业务操作必须
> Idempotent。**

------------------------------------------------------------------------

# 25. Senior Answer --- 可直接练习

> **I would use a two-phase scheduling architecture: a durable database
> stores long-term execution state, while a watcher moves near-term
> executions into a delayed queue for precise delivery. For worker
> failures, I would use the queue's visibility timeout as a lease and
> periodically extend it for long-running tasks. Since this gives us
> at-least-once rather than exactly-once execution, I would require task
> handlers and downstream side effects to be idempotent, typically using
> an execution-level idempotency key.**
