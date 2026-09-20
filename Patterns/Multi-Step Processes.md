# Multi-Step Processes / Saga / Durable Execution

> 这类题的本质不是"怎么按顺序调用几个API"，而是：**一个业务流程跨越多个服务、可能持续几分钟到几天，中间任何机器、网络、第三方服务甚至人工步骤都可能失败，系统如何还能记住进度、正确重试、必要时撤销已经完成的步骤，并最终收敛到一个合理状态。**

题型：Uber, Payment, Notification system

------------------------------------------------------------------------

# 先用一个例子理解问题

电商订单可能是：

``` text
Place Order
   ↓
Charge Payment
   ↓
Reserve Inventory
   ↓
Create Shipping Label
   ↓
Wait for Warehouse Worker
   ↓
Ship
   ↓
Send Confirmation Email
```

看起来只是一个 flow chart，但现实里每一步都可能出问题：

``` text
Charge Payment -> 💥 Server crashes

Reserve Inventory -> ❌ Out of stock

Create Label -> ❌ Shipping service down

Wait for Pickup -> ⏳ Could take hours

Send Email -> ❌ Email provider timeout
```

而且某些步骤已经产生了不可忽略的 side effect：

``` text
Payment 已经扣了
Inventory 后来失败
```

你不能简单返回：500 Internal Server Error，因为钱已经扣了。

所以真正的问题是： **如何可靠地执行一个跨多个系统的 long-running stateful process？**

<img width="727" height="518" alt="image" src="https://github.com/user-attachments/assets/19b6c588-3646-4544-815d-4c6e7e9d2936" />


------------------------------------------------------------------------

# 方案一：Single Server 

最简单的代码可能是：

``` text
async function fulfillOrder(order: Order): Promise<OrderResult> {
    try {
      await chargePayment(order);
      await reserveInventory(order);

      // Woops, server crashed here! Sorry, customer!

      await createShippingLabel(order);
      await sendConfirmationEmail(order);
      return { success: true };
    } catch (error) {
      return { success: false, error: error.message };
    }
}
```

如果一切永远不失败，它完全可以工作。

<img width="430" height="402" alt="image" src="https://github.com/user-attachments/assets/af38964e-d536-4055-9e65-ff309fa5492a" />


## 为什么普通 Single Server 不够？

但现实中：

``` text
chargePayment()     ✅
reserveInventory()  ✅
                   💥 server crash
createLabel()       ?
sendEmail()         ?
```

Server 重启后，如果所有进度只存在 memory：

``` text
“我刚才做到哪里了？” → 不知道
```

更严重的是：Payment Gateway 可能不是同步返回，而是几分钟后发 webhook。

如果你有：

``` text
Load Balancer
 ├─ API Server A
 ├─ API Server B
 └─ API Server C
```

A 发起 payment，但 webhook 回来可能落到 C。

如果 workflow state 只存在 A 的 memory：C: “这是什么订单？”

因此： **Long-running workflow state 不能依赖某一台 application server 的memory。**


------------------------------------------------------------------------

## 解决方案："那我每一步都写 DB 不就行了吗？"

<img width="477" height="409" alt="image" src="https://github.com/user-attachments/assets/164c1b89-5762-4f37-a96a-08bc895358e9" />


可以先改成：

``` text
Step 1 succeeds → save progress

Step 2 succeeds → save progress

Step 3 succeeds → save progress
```

例如：

``` text
Order State DB

order_123:
payment = COMPLETED
inventory = COMPLETED
shipping = PENDING
```

这样 server crash 后，新 server 至少知道做到哪里了。

但问题只是刚刚开始。

The database remembers our progress, but it doesn't act on it. 如果 DB 里有：shipping = PENDING， DB 本身不会站起来说："这个订单卡了 20 分钟，我应该重新执行 shipping。"  
If a server dies mid-order, the row just sits there. Something has to notice the stalled order, decide which step is safe to retry, 
and claim the work without a second server grabbing it at the same time. That's a poller, a locking scheme, and retry logic, all hand-rolled

你还得自己实现：

``` text
Poller
Retry logic
Timeout detection
Locking / ownership
Deduplication
Compensation
Callback routing
State machine
Observability
```

于是你的 application 慢慢变成：

``` text
Business Logic
+
Distributed Systems Infrastructure
+
Retry State Machine
+
Locking
+
Compensation
+
Timers
+
Recovery
```

这就是为什么复杂 multi-step process 很容易变成 spaghetti code。

------------------------------------------------------------------------

# 方案二： 核心 Pattern -- Saga

当一个业务流程：

-   跨多个 services；
-   每一步自己 commit；
-   后面的步骤失败时，需要撤销前面的效果；

通常就进入 **Saga** 的世界。

## Saga 是什么？

大白话： **Saga = 一连串独立的小 transaction；每个 forward step 都准备一个compensation。后面失败了，就倒着把已经做过的事情尽量撤销。**

例如：

``` text
Forward:

Charge Payment
      ↓
Reserve Inventory
      ↓
Create Shipment
```

如果 Shipment 失败：

``` text
Create Shipment ❌
       ↓
Release Inventory
       ↓
Refund Payment
```

也就是：

``` text
Forward Action          Compensation
------------------------------------------
Charge Payment       → Refund Payment
Reserve Inventory    → Release Inventory
Create Shipment      → Cancel Shipment
```

### Saga 不是传统 Transaction Rollback

这个区别非常重要。

数据库 transaction：

``` text
BEGIN

update A
update B
update C

COMMIT
```

如果失败：

``` text
ROLLBACK
```

像是什么都没发生。

Saga 不一样：

``` text
Charge Payment       ← 已经真的扣钱
Reserve Inventory    ← 已经真的占库存
```

它们是不同 services 的独立 committed operations。

Saga 的"rollback"其实是：再做一个新的业务操作

例如，Charge $100，不能真的把历史删除，而是：Refund $100

所以更准确叫 **Compensating Transaction** 而不是 database rollback。

------------------------------------------------------------------------

## 为什么不用一个巨大的 Distributed Transaction / 2PC？

直觉可能是：

``` text
Payment
Inventory
Shipping
Email

全部放进一个 transaction
```

现实里通常不可行。Two-phase commit keeps every participant locked while the slowest one decides。

因为流程可能：

``` text
等待 payment gateway 几分钟
等待 warehouse 几小时
等待 customer signature 几天
```

你不可能：

``` text
lock inventory for 3 days
hold DB transaction for 3 days
```

而且第三方 Payment Gateway 根本不会参加你的 transaction protocol。

所以 Saga 接受一个现实： **跨服务的业务流程通常无法获得传统数据库那种瞬间 atomicity。**

它选择：Each step commits independently + Compensate if later step fails

代价是： **Temporary inconsistency**

例如：

``` text
Payment charged
but shipping not completed yet
```

这段时间 Order 可以显示：PENDING / PROCESSING

最终再收敛到：COMPLETED

或者：FAILED + REFUNDED

------------------------------------------------------------------------

### Compensation 自己也会失败

这是 Senior 面试非常值得主动说的一点。

很多人会说：Inventory failed → refund payment

但：refundPayment()也是网络调用，也可能：

``` text
timeout
500
worker crash
payment provider unavailable
```

所以：**Compensation is not magic rollback. Compensation itself needs retries, idempotency, observability, and sometimes human intervention.**

最终可能需要：

``` text
Refund retry #1
Refund retry #2
Refund retry #3
        ↓
still failing
        ↓
Manual Review / Support Queue
```

------------------------------------------------------------------------

# Saga 的两种协调方式：Choreography vs Orchestration

                Choreography                 Orchestration
  ------------- ---------------------------- --------------------------
  Coordinator   没有                         有
  Flow          隐含在 event subscriptions   明确写在一个地方
  Coupling      较松                         coordinator 知道整个流程
  适合          中等复杂度、独立 services    复杂 stateful workflow
  Debug         需要追 event chain           workflow history 更直观
  Change flow   可能改多个 event contracts   集中修改 workflow

一句话：

> **Choreography = everyone reacts.**\
> **Orchestration = one coordinator directs.**

------------------------------------------------------------------------

## Saga协调方案一： Choreography：没有总导演

大白话： **每个 service 只知道："我看到某个 event，就做自己的事，然后再发一个 event。"**

例如：

``` text
OrderPlaced
    ↓
Payment Worker
    ↓
PaymentCharged
    ↓
Inventory Worker
    ↓
InventoryReserved
    ↓
Shipping Worker
    ↓
OrderShipped
    ↓
Email Worker
```

没有一个 central coordinator 在说：

``` text
Step 1
Step 2
Step 3
```

而是 event 自己推动整个流程。像舞蹈：每个人知道自己的动作，但没有一个人逐步指挥所有人。

------------------------------------------------------------------------

### Event-Driven Choreography

<img width="862" height="589" alt="image" src="https://github.com/user-attachments/assets/b5faa974-605e-44ed-a696-c768a4da3444" />

通常用 durable event log，例如 Kafka。

The event store does double duty: it holds the entire history of the system, and it drives the next steps. 

Whenever something happens that we need to react to, we write an event to the store. 

Workers (ordinary service processes subscribed to the log) consume events, perform their work, and emit new events.

So the payment worker sees "OrderPlaced" and calls our payment service. 

When the payment service calls back later with the status, the Payment Worker emits "PaymentCharged" or "PaymentFailed". 

The inventory worker sees "PaymentCharged" and emits "InventoryReserved" or "InventoryFailed". And so on. 

Compensation flows the same way, just backwards: the payment worker also subscribes to "InventoryFailed", and reacts by issuing the refund and emitting "PaymentRefunded".

Our API service is now just a thin initiating wrapper around the event store. When the order request comes in, we emit an "OrderPlaced" event 
and the system springs to life to carry the event through the system. Rather than services exposing APIs, they are now just workers who consume events.

这里的 emit 大白话就是：“发出一个事件 / 发布一条消息，告诉其他系统：这件事发生了。” 

API 收到订单后并不是自己继续调用 Payment → Inventory → Shipping，而是先发出 OrderPlaced event，然后其他 worker 根据自己订阅的 event 接力。

------------------------------------------------------------------------

### 这套 Choreography 的优点

### Fault Tolerance

Durable log 保存 event，worker crash 后可以继续。Workers consume the log as a consumer group, committing their position only after an event is fully processed. 
If a worker dies, its partitions are reassigned and the next worker resumes from the last committed position, so nothing is lost. 
Some events may get processed twice in the handoff, which is why workers need to be idempotent 因此又回到一个老朋友： **Consumer / Activity must be idempotent.**

### Scalability

增加 consumer workers，直到受到 partition count 限制。

### Audit Trail

Event log 本身记录：

``` text
OrderPlaced
PaymentCharged
InventoryReserved
ShipmentCreated
...
```

### Loose Coupling

新的 reaction 可以作为新的 consumer 加进去。

------------------------------------------------------------------------

### Choreography 最大的问题：Flow 变得隐形，不能scale，只能处理mid-level complex problem

小流程：A → B → C，Choreography 很舒服。

但复杂流程可能变成下面，很多order的多个状态散落，没法串行起来。

``` text
OrderPlaced
 ├→ Payment
 ├→ Fraud
 ├→ Notification
 └→ Analytics

PaymentCharged
 ├→ Inventory
 ├→ Receipt
 └→ Loyalty

InventoryFailed
 ├→ Refund
 ├→ Notification
 └→ Support
```

然后你问： "整个 Order Fulfillment 的完整流程在哪里？"

答案可能是：没有一个地方。

它散落在：

``` text
Payment Worker subscriptions
Inventory Worker subscriptions
Shipping Worker subscriptions
Email Worker subscriptions
...
```

所以复杂度高以后： **The implicit flow becomes the problem.**

------------------------------------------------------------------------


## Saga协调方案二：Workflow Orchestration

Orchestration 大白话就是：“统一指挥、统一协调，让一堆不同的人/服务按照一个流程配合工作。” 这个词原本就有“指挥乐团”的感觉。Orchestra = 管弦乐团，orchestration = 把大家组织起来、按顺序协调演奏。

复杂 workflow 时，我们希望有一个：Durable Coordinator

明确知道：

``` text
Step 1 completed
Step 2 completed
Currently waiting for Step 3
If Step 3 fails → compensate 2 → compensate 1
```

并且 coordinator crash 以后：another machine can continue

这就是 Workflow System / Durable Execution Engine 的价值。

------------------------------------------------------------------------

## Orchestration实现方法一：Durable Execution Engines

大白话： **把普通的业务流程代码变成"死了还能接着跑"的代码。**

Durable execution is a way to write long-running code that can move between machines and survive system failures and restarts. 
Instead of losing all progress when a server crashes or restarts, durable execution systems automatically resume workflows from their last successful step on a new, running host. 
Most durable execution engines use code to describe the workflow. You write a function that represents the workflow, and the engine handles the orchestration of it.

The most popular durable execution engine is **Temporal, a 2019 fork of Cadence**, the engine its founders built at Uber after working on AWS's Simple Workflow Service. 
The lineage shows: it's mature, open source, and used by many large companies.
For example, here's a simple workflow in Temporal:

<pre>
const {
    processPayment,
    reserveInventory,
    shipOrder,
    sendConfirmationEmail,
    refundPayment
} = proxyActivities<Activities>({
    startToCloseTimeout: '5 minute',
    retry: {
        maximumAttempts: 3,
    }
});

async function myWorkflow(input: Order): Promise<OrderResult> {
    const paymentResult = await processPayment(input);

    if(paymentResult.success) {
        const inventoryResult = await reserveInventory(input);

        if(inventoryResult.success) {
            await shipOrder(input);
            await sendConfirmationEmail(input);
            return { success: true };
        } else {
            await refundPayment(input);
            return { success: false, error: "Inventory reservation failed" };
        }
    } else {
        return { success: false, error: "Payment failed" };
    }
}
</pre>

If this looks a lot like the single-server orchestration we saw earlier, that's because it is! 
The big difference is how this code is run, and it's worth understanding in some detail because it'll help you understand what's actually going on here.

### 详解Temporal 的两个核心概念

Temporal 类 durable engine 里最重要的是：Workflow，Activity

#### Workflow **Recipe / orchestration logic**

负责：

``` text
先做什么
后做什么
if/else
retry policy
等待什么
失败怎么 compensation
```

#### Activity **真正碰外部世界的操作**

例如：

``` text
charge card
query database
reserve inventory
send email
call shipping API
```

记忆：

``` text
Workflow = brain
Activity = hands
```

或者：

``` text
Workflow = recipe
Activity = cooking action
```

#### 为什么 Workflow 必须 Deterministic？

Deterministic意思：given the same inputs and history, it always makes the same decisions

Temporal 的恢复核心是：Replay 

假设历史：

``` text
processPayment → success
reserveInventory → success
```

然后：

``` text
💥 Workflow Worker crashes
```

新的 worker 会：

``` text
从 workflow function 顶部重新运行
```

你可能会问：

> 那不是又 charge 一次钱吗？

不会。

因为 Temporal 有 History。

------------------------------------------------------------------------

### Temporal Replay 大白话

第一次：

``` text
Workflow starts

processPayment()
    ↓
really execute Activity
    ↓
result = success
    ↓
record into History

reserveInventory()
    ↓
really execute
    ↓
result = success
    ↓
record into History

💥 crash
```

恢复：

``` text
new Workflow Worker
      ↓
rerun Workflow from top
      ↓
processPayment()
```

Temporal 看 History：

``` text
这个 Activity 已经成功过
```

于是：

``` text
return recorded result
```

而不是重新调用 payment service。

同理：

``` text
reserveInventory() → return recorded result
```

直到：

``` text
shipOrder()
```

History 没有结果：

``` text
→ schedule new Activity
→ live execution continues
```

所以：**Replay 不是重新执行所有 side effects，而是重新执行 workflow decision logic；已经完成的 Activity 用历史结果代替。**

------------------------------------------------------------------------

#### 为什么 Determinism 很重要？

Replay 时：

``` text
same input
+
same history
```

必须走：

``` text
same decisions
```

否则：

第一次：

``` text
if random() > 0.5:
    chargePayment()
```

Replay：

``` text
random() 变了
→ 走另一条 branch
```

History 就无法和 code 对上。

所以：

> **Workflow code must be deterministic.**

Network calls、DB reads、真实 random/time 等 nondeterministic side effects 应放到 Activity。

------------------------------------------------------------------------

### Activity 为什么必须 Idempotent？

虽然 Temporal 不会故意重新执行一个已经明确记录成功的Activity，但存在灰色窗口：

``` text
Activity calls Payment API
       ↓
Payment succeeds
       ↓
💥 Activity Worker crashes
       ↓
success result never reaches Temporal
```

Temporal 看到：“I don't know whether it succeeded.”

为了 reliability：retry Activity，所以 Payment Activity 可能执行第二次。

因此：

> **Workflow = deterministic**\
> **Activity = idempotent**

这是 Temporal 面试最重要的一组概念。

------------------------------------------------------------------------

### Temporal Architecture

<img width="714" height="618" alt="image" src="https://github.com/user-attachments/assets/17aee940-5d6d-4f7e-8393-6d117ee4ab09" />


Temporal Server：**Bookkeeper / coordinator，不运行你的 business code。**

Workflow Worker： 执行 workflow logic，决定下一步是什么。

Activity Worker： 真正调用外部 service。

History DB： 保存 workflow decisions 和 Activity results。



### `await processPayment()` 背后到底发生什么？

代码看起来：await processPayment()


但 Workflow Worker 并不是自己调用 Payment Service。

实际：

``` text
Workflow Worker
      ↓
“Temporal，请 schedule processPayment Activity”
      ↓
Temporal Server
      ↓
Activity Task Queue
      ↓
Activity Worker
      ↓
Payment Service
      ↓
Activity Result
      ↓
Temporal History
      ↓
Workflow resumes
```

这就是 durable execution 的"魔法"所在。

------------------------------------------------------------------------

### Long Wait：Workflow 怎么等 30 天？

假设：

``` text
Send contract
     ↓
Wait for customer signature
     ↓
could take 30 days
```

普通 server 当然不能：

``` text
sleep(30 days)
```

更不能占一个 thread 30 天。

Workflow Engine 会：

``` text
persist workflow state
      ↓
release worker
      ↓
no CPU/thread held
      ↓
wait for external Signal
```

签名 webhook 到达：

``` text
Signing Service
      ↓
Workflow Engine API
      ↓
Signal workflow_123
      ↓
Workflow wakes up
      ↓
continue
```

所以： **Durable wait ≠ thread sleeping.**

等待期间主要保存的是：

``` text
persisted state + durable timer
```

------------------------------------------------------------------------

#### Signal 是什么？

大白话： **Signal = 外部世界发给某个正在等待的 workflow 的"继续通知"。**

例如：

``` text
Workflow:
“我等 customer 签字”

Customer signs
      ↓
Webhook
      ↓
Signal(workflow_id)
      ↓
Workflow wakes up
```

特别适合：

-   human approval
-   driver acceptance
-   payment webhook
-   document signing
-   external callback

------------------------------------------------------------------------

## Orchestration实现方法二： Managed Workflow Systems

另一类 orchestration 不是"代码式 Workflow"，而是定义 state machine /DAG。

典型：

``` text
AWS Step Functions
Google Cloud Workflows
Azure Durable Functions
```

例如：

``` text
ProcessPayment
      ↓
Check Result
   ↙       ↘
Success   Failure
  ↓          ↓
Reserve    End
Inventory
```

通常通过 JSON/YAML/DSL 或 IaC 定义。

Here's the same order fulfillment workflow in AWS Step Functions:
<pre>
{
  "Comment": "Order fulfillment workflow",
  "StartAt": "ProcessPayment",
  "States": {
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:processPayment",
      "Next": "CheckPaymentResult",
      "Catch": [
        {
          "ErrorEquals": ["States.TaskFailed"],
          "Next": "PaymentFailed"
        }
      ]
    },
    "CheckPaymentResult": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.paymentResult.success",
          "BooleanEquals": true,
          "Next": "ReserveInventory"
        }
      ],
      "Default": "PaymentFailed"
    },
    /** More and more lines of ugly, declarative JSON ... **/
  }
}
</pre>

------------------------------------------------------------------------

### 两种实现方法的比较： Temporal vs Step Functions

#### Temporal

``` text
Workflow = code
```

优势：

-   loops
-   conditions
-   complex branching
-   long-running workflows
-   rich history
-   expressive

代价：

-   自己运营 Temporal，或者使用 Temporal Cloud
-   团队需要理解 deterministic replay model

#### Step Functions

``` text
Workflow = state machine
```

优势：

-   managed/serverless
-   visual workflow
-   少运维

代价：

-   logic 必须适应 state-machine model
-   相比普通代码表达能力受限

面试里通常： **具体选哪个没有"唯一正确答案"；重要的是你能解释 recovery model、tradeoff 和为什么适合当前场景。**

------------------------------------------------------------------------

### Apache Airflow 为什么不完全一样？

Airflow 很适合：

``` text
Scheduled Batch
ETL
Data Pipeline
```

例如：

``` text
Extract
  ↓
Transform
  ↓
Load
```

但它不是主要为：

``` text
user-facing
event-driven
long-running interactive workflows
```

设计的。

所以：

``` text
Daily data pipeline → Airflow 很自然
Order fulfillment / payment saga → Temporal / Step Functions 更自然
```

------------------------------------------------------------------------

# 什么时候应该想到 Workflow Engine？

看到这些词，脑子里亮灯：

``` text
multi-step
long-running
stateful
retry
compensation
human approval
webhook callback
wait hours/days
partial failure
audit history
```

尤其 interviewer 说：

> "If X fails, undo Y."

或者："We need all steps to eventually complete or compensate."

这是非常明显的 Saga / Workflow signal。

<img width="735" height="576" alt="image" src="https://github.com/user-attachments/assets/c1cb8865-179b-4b04-a8e1-da852ee5e748" />


------------------------------------------------------------------------

# 什么时候不要用？

Workflow engine 不是万能锤子。

## Simple Async Task

``` text
resize image
send one email
```

通常：

``` text
Message Queue + Worker
```

就够了。

## Simple CRUD

``` text
GET user
UPDATE profile
```

不用 workflow。

## Latency-Sensitive Synchronous Request

客户端就在等 50ms response，workflow 可能是多余 overhead。

## Millions of Tiny Low-Value Operations

每个 Activity 都需要 engine round trips/history writes，可能不值得。

Senior 的成熟表现是：

> **Start simple. Introduce a workflow engine only when the
> failure/state/orchestration problem justifies it.**

------------------------------------------------------------------------

# Deep Dive：Saga Coordinator Crash 怎么办？

问题：

``` text
Payment       ✅
Inventory     ✅
Shipping      pending

💥 coordinator crashes
```

恢复后必须知道：

``` text
Payment done
Inventory done
Shipping not done
```

所以需要：

## Durable Progress

手写方案：

``` text
checkpoint every completed step in DB
```

然后 recovery coordinator：

``` text
load state
→ determine next step
→ resume / compensate
```

Workflow Engine 帮你自动做这个 bookkeeping。

Temporal：

``` text
History
→ Replay
→ Resume
```

------------------------------------------------------------------------

# Deep Dive：Workflow Code 更新怎么办？

这是 Senior/Staff 很喜欢问的。

假设现在有：

``` text
10,000 loan workflows
```

旧流程：

``` text
A → B → C → D → E
```

你 deploy 新版本：

``` text
A → B → NEW COMPLIANCE CHECK → C → D → E
```

那些已经跑到 D 的 workflow 怎么办？

不能简单假设：

``` text
所有 running workflow 自动套新代码
```

否则 replay/history 可能对不上。


## 解决方法一：Workflow Versioning

最简单：

``` text
Workflow V1
A → B → C

Workflow V2
A → B → X → C
```

规则：

``` text
Existing executions → V1
New executions      → V2
```

优点：

``` text
simple
safe
```

缺点：如果 compliance change 必须立刻作用于 existing workflows，就不够。

# 解决方法二：Workflow Migration / Patch

可以把所有job停下来，patch再重新跑，因为temporal是会查history log的，再继续就好了。

Durable engine 可以用 deterministic patch：

With durable execution engines, you'll often use a "patch" to decide deterministically which path a given workflow should take. The patched() call returns true for new executions (and for in-flight ones that reach this point for the first time), so they run the new behavior. Executions whose recorded history already extends past this point from running the old code return false and stay on the legacy behavior. That way a single deploy can serve both old and new workflows without breaking replay.

<pre>
if (workflow.patched("change-behavior")) {
  await a.newBehavior();    // new executions take this path
} else {
  await a.legacyBehavior(); // workflows that ran before the patch stay here
}
</pre>

核心思想：**根据 workflow 已经记录的 history，确定这个 execution 应该继续走 old path 还是 new path，而且这个决定必须在 replay 时保持 deterministic。**

这避免 deploy 新代码后把正在运行的 workflows 弄坏。

------------------------------------------------------------------------

# Deep Dive：Workflow History 太大怎么办？"How do we keep the workflow state size in check?"

Temporal recovery 要 replay history。

如果 workflow：

``` text
runs for months
loops millions of times
```

History 可能越来越大：

``` text
Event 1
Event 2
...
Event 1,000,000
```

恢复越来越贵。

## 第一步：不要把巨大 payload 塞进 workflow history。

尽量传：

``` text
order_id
document_id
object_key
```

而不是：100 MB object


## 第二步： Continue-as-New

对于长期循环 workflow：

``` text
Old Workflow
huge history
      ↓
capture current state
      ↓
Continue-as-New
      ↓
New Workflow Run
fresh empty history
+
current state
```

注意： **不是重新从业务 Step 1 开始。**

而是：

``` text
新的 workflow run
从当前 logical state 继续
但 history 清空重新积累
```

一句话： **Continue-as-New = carry forward current state, drop old execution history.**

------------------------------------------------------------------------

# Deep Dive：External Events 怎么办？

例如：

``` text
Send document
      ↓
Wait for signature
      ↓
5 minutes or 5 days
```

不要：

``` text
while not signed:
    poll DB every second
```

而是：

``` text
Workflow waits on Signal
```

Webhook：

``` text
Customer signs
    ↓
Signing Provider webhook
    ↓
Signal workflow_id
    ↓
Workflow resumes
```

等待期间：

``` text
no dedicated thread
no worker memory
```

只有 durable persisted state。

<pre>
   const documentSigned = defineSignal<[SignatureData]>('documentSigned');

// sendForSignature, sendReminder, etc. are proxied activities
async function documentSigningWorkflow(docId: string) {
  let signature: SignatureData | undefined;
  setHandler(documentSigned, (data) => { signature = data; });

  await sendForSignature(docId);

  // Wait up to 30 days for the signature
  if (!(await condition(() => signature !== undefined, '30 days'))) {
    await sendReminder(docId);

    // One more week, then give up
    if (!(await condition(() => signature !== undefined, '7 days'))) {
      await cancelDocument(docId);
      return;
    }
  }

  await processSignature(signature);
}
</pre>

------------------------------------------------------------------------

# Deep Dive："How do you make Step X exactly once?"

严格来说，跨网络很难获得真正的 exactly-once delivery。

考虑：

``` text
Activity → Email Provider
             ↓
          email sent
             ↓
💥 Activity crashes before recording success
```

Workflow Engine：

``` text
不知道 email 到底发没发
```

只能 retry。

所以真正的工程目标通常是：

``` text
At-least-once attempts + Idempotent effect ≈ Exactly-once business effect
```

## Idempotency Key

例如：

``` text
idempotency_key = order_123_confirmation_email
```

第一次：

``` text
receive key
→ perform action
→ record completed
```

重试同一个 key：

``` text
already completed
→ don't repeat side effect
```

但是 naive：

``` text
check key
→ perform action
→ record key
```

仍然有 crash window。

## IN_PROGRESS / COMPLETED Pattern

可以把状态变成：

``` text
NONE
   ↓
IN_PROGRESS
   ↓
external side effect
   ↓
COMPLETED
```

Retry：

``` text
COMPLETED
→ skip

NONE
→ execute

IN_PROGRESS
→ ambiguous
→ reconciliation
```

例如 email：

``` text
IN_PROGRESS
```

意味着： "我们不知道 email provider 到底有没有收到。"

不要盲目再发，可以：

``` text
query provider
manual reconciliation
delayed retry with provider idempotency key
```

这是比"建一个 dedup table"更成熟的回答。


## Exactly-Once 最准确的说法

不要在 Senior 面试里轻易说： "Temporal guarantees exactly-once execution."

更准确： **Activity attempts may be at-least-once. We use idempotency to make repeated attempts produce an effectively exactly-once business effect.**

记忆：

``` text
Exactly-once delivery ❌
At-least-once attempts + idempotency ✅
```

------------------------------------------------------------------------

# Choreography vs Workflow Engine 决策

``` text
Is it multi-step?
   │
   ├─ No → simple API / queue
   │
   └─ Yes
       ↓
Does it need retries / compensation / long waits?
       │
       ├─ No → simple application orchestration may suffice
       │
       └─ Yes
           ↓
Is the flow moderate and services intentionally independent?
           │
           ├─ Yes → Event-driven choreography
           │
           └─ No / flow very complex
               ↓
          Workflow Orchestration
          Temporal / Step Functions
```

------------------------------------------------------------------------

# Queue vs Workflow Engine

这个特别容易混。

## Queue

擅长：

``` text
“这里有一个 task，谁有空谁处理。”
```

例如：

``` text
Image uploaded
→ queue
→ resize worker
```

## Workflow Engine

擅长：

``` text
“这是一个有状态的多步骤故事；
做完 A 才做 B；
B 失败要 undo A；
然后等人类 3 天；
收到 webhook 后继续 C。”
```

一句话：

> **Queue distributes work; Workflow Engine manages the lifecycle and
> state of a process.**

Workflow Engine 底层自己也通常会使用 queue。

------------------------------------------------------------------------

# Job Scheduler vs Workflow Engine

你刚学完 Job Scheduler，这两个也可以一起区分：

## Job Scheduler

主要解决：

``` text
WHEN should this task run?
```

重点：

``` text
scheduled time
delayed delivery
retry
worker execution
```

## Workflow Engine

主要解决：

``` text
WHAT should happen next after this step?
```

重点：

``` text
state
dependencies
branching
compensation
long waits
recovery
```

当然两者有 overlap：

``` text
timers
retries
durability
workers
```

但 mental model 不同。

------------------------------------------------------------------------

# 45. Senior SDE 面试里怎么讲这道 Pattern

一个很好的主动展开方式：

> **This operation spans several independently committed services, so a
> normal database transaction isn't sufficient. I would model it as a
> saga. For a moderately complex, loosely coupled flow, event-driven
> choreography could work, but once the workflow has substantial
> branching, compensation, long waits, or human interaction, I'd prefer
> explicit orchestration with a durable workflow engine.**

然后继续：

> **The workflow state must survive worker crashes. With Temporal, the
> engine persists workflow history and reconstructs state through
> deterministic replay. External side effects live in Activities, and
> Activities must be idempotent because an ambiguous failure can cause
> retries.**

最后主动说：

> **I'd also design compensations as first-class operations: they can
> fail too, so they need retries, idempotency, observability, and
> eventually a manual reconciliation path.**

这三段基本把 Senior signal 全打出来了。

------------------------------------------------------------------------

# 46. Interview Cheat Sheet

  Interviewer 给出的信号          你应该想到
  ------------------------------- ---------------------------------------------
  多个 services 连续操作          Saga / Workflow
  后一步失败要撤销前一步          Compensation
  不能长时间持有 transaction      Saga
  Services 很独立、event-driven   Choreography
  流程复杂、branching 很多        Orchestration
  Process crash 后继续            Durable progress / history
  Temporal 怎么恢复               Deterministic Replay
  Workflow vs Activity            decision logic vs side effect
  Activity 为什么 idempotent      ambiguous completion + retry
  等 webhook / 人工审批几天       Signal + durable wait
  Workflow 跑几个月               History growth
  History 太大                    Continue-as-New
  Deploy 新 workflow code         Versioning / Patch / Migration
  "Exactly once"                  at-least-once attempts + idempotent effect
  Compensation 失败               retry + idempotency + manual reconciliation
  一个简单 async task             Queue，不要上 workflow engine
  ETL batch pipeline              Airflow 更自然

------------------------------------------------------------------------

# 最重要的 6 个公式式记忆

``` text
1. Multi-Service + Partial Failure
   → Saga
```

``` text
2. Saga
   = Forward Steps + Compensating Actions
```

``` text
3. Choreography
   = Events drive the flow

   Orchestration
   = Coordinator drives the flow
```

``` text
4. Temporal
   = Durable History + Deterministic Replay
```

``` text
5. Workflow = deterministic
   Activity = idempotent
```

``` text
6. At-least-once attempts
   + Idempotency
   ≈ Exactly-once business effect
```

------------------------------------------------------------------------

#  一张图串起整章

``` text
Business Process
      ↓
A → B → C → D
      ↓
“What if something fails?”
      ↓
Need durable state + retry
      ↓
“What if C fails after A/B committed?”
      ↓
Need compensation
      ↓
Saga
      ↓
┌──────────────────────────────┐
│ How should Saga coordinate?  │
└──────────────┬───────────────┘
               ↓
       ┌───────┴────────┐
       ↓                ↓
Choreography       Orchestration
Events             Coordinator
Kafka              Workflow Engine
                         ↓
                   Temporal / Step Fn
                         ↓
             Durable progress/history
                         ↓
                   Crash recovery
                         ↓
              Retry ambiguous Activity
                         ↓
                    Idempotency
```

------------------------------------------------------------------------

# 最终大白话总结

> **普通代码的问题是：机器一死，脑子里的流程进度就没了；Saga
> 解决"跨服务做了一半失败了怎么办"，靠 compensation
> 把已经完成的业务效果反向补偿；Choreography 让各服务靠 event
> 自己接力，Orchestration 则让一个 durable coordinator
> 明确掌握整个流程。Temporal 这类 Durable Execution Engine 更进一步，把
> workflow 的每一步结果记进 history，机器挂了就在另一台机器上 replay
> decision logic，从原来的业务位置继续。因为外部 Activity
> 存在"做成功了但 ACK 丢了"的灰色窗口，所以 Activity 仍然必须
> idempotent。**

------------------------------------------------------------------------

# Senior Interview 一段话版本

> **For a long-running process that spans multiple independently
> committed services, I would model the operation as a saga rather than
> trying to hold a distributed transaction. Each forward step should
> have an appropriate compensating action. For a moderately complex and
> loosely coupled workflow, event-driven choreography can work, but for
> complex branching, long waits, or human interaction, I would prefer
> explicit orchestration with a durable workflow engine such as
> Temporal. The engine persists workflow progress and can recover
> through deterministic replay, while external side effects are executed
> as idempotent activities. I would also treat compensations as
> first-class failure-prone operations with their own retries and
> reconciliation path.**
