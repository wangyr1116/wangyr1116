# AI 应用开发与 Python 后端

软件工程硕士在读，关注 AI 在具体业务中的可靠性。我搭建了商家门户和技术支持工作台，让 Agent 沿着交易记录、后台任务和渠道日志排查支付异常。

## 支付与退款异常排查 · 技术支持 Agent

商家可在模拟收银台付款、申请退款，从异常交易建单或直接描述问题。工作台支持排查支付请求失败、退款任务未领取、渠道超时和回调异常。技术人员核实原因后执行处置、回复商家，商家可以确认解决或退回重查。

### 案例 · 一笔 30 元退款超时，钱退了吗？

商家看到提交超时，技术支持却看到后台任务已经完成。两条记录都成立。Worker 完成了提交，渠道仍可能在处理退款。此时先查原单，避免再退一次。

[技术工作台 · Agent 调查](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1)　·　[商家门户 · 异步退款](https://github.com/wangyr1116/api-portal/tree/refund-v1.2.1)　·　[启动双窗口演示](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1#体验工作台)　·　[实验与源码导航](docs/project-evidence.md)

| 商家看到的退款进度 | 技术支持核对的时间线 |
|---|---|
| [![商家发起退款后收到 504](assets/merchant-v121.png)](assets/merchant-v121.png) | [![支持人员核对任务领取和渠道响应](assets/workbench-v121.png)](assets/workbench-v121.png) |

同一笔模拟退款的双端实拍，点击图片可放大。默认规则模式可直接体验，启用 Agent 需配置自己的模型权限。

### 交易和排障如何协作

```mermaid
flowchart TD
    A[商家门户] -->|申请退款| B[MySQL 事务 · 金额预占与 Outbox]
    B --> C[Worker 领取任务]
    C --> D[模拟支付渠道]
    D -->|验签回调| E[退款状态机与结算]
    A -->|异常建单或主动报障| F[技术支持工作台]
    F --> G[Agent 多轮调查]
    G -->|按需读取| H[交易记录 · 任务 · 渠道日志]
    H -->|返回证据| G
    G --> I[引用校验与语义复核]
    I --> J[技术人员核查]
    J -->|授权查单同步| E
    J -->|回复处理结果| A
```

**一笔退款，查单和回调同时到达，怎么避免重复结算？**

同一事务内锁定订单、校验额度、预占金额并写入退款单与 Outbox。Worker 通过 `SKIP LOCKED` 和租约领取任务。遇到超时，系统保留预占，按原退款号查单。查单与回调共用终态更新逻辑，只有首次进入终态才调整金额。

[创建退款](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/app/m5_async_refunds.py#L288) · [任务领取](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/app/m5_jobs.py#L245) · [终态结算](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/app/m5_async_refunds.py#L426)

**商家说“退了两次，只收到一笔”，Agent 从哪查起？**

工作台结合商家补充的线索和订单记录筛选候选，支持确认和改选。选定退款后，Agent 根据已读记录决定下一步查什么，最多两轮、四个工具。追问时沿用本次调查，退款对象或状态变化后重新取证。

[候选与改选](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/refund_followup.py) · [工具选择](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/scripts/agent_case.py#L144) · [追问与补查](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/scripts/demo_investigation.py#L758)

**怎样防止 Agent 把“任务完成”说成“退款成功”？**

数据字典分别定义任务、渠道响应和资金状态。Agent 引用证据生成诊断，服务端按本单快照检查引用和操作范围，同一模型再复核语义。存在争议时由技术人员核查。查单同步和任务恢复需要人工授权。

[诊断与复核](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/scripts/agent_case.py#L95) · [操作条件](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/docs/ACTION_REGISTRY.md)

### 沙箱验收

| 场景 | 核对结果 |
|---|---|
| [查单与回调并发](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/scripts/verify_refund_boundary.py#L48) | 30 元预占归零，累计退款 30 元。重复通知和迟到回调均未再次记账。 |
| [真实模型调查合成工单](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/docs/AGENT_V12.md) | 两笔同额退款中，一笔已成功，另一笔提交超时。Agent 查阅渠道、任务和日志，追问影响范围时补查队列。技术人员查单核对金额后，商家确认解决。 |
| [故障注入与双端回归](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/scripts/check_workbench.cjs) | 模拟任务停滞、渠道超时和通知投递异常，分别核对任务恢复、原单同步和隔离复测。 |

[本地启动商家门户与工作台](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1#体验工作台) · [源码、验收与历史实验](docs/project-evidence.md)

## 技术文档检索与问答

[查看 RAG 项目](https://github.com/wangyr1116/rag-qa-system)　把排障手册切分成可检索的证据片段，回答附原文出处。用 BM25、FAISS、RRF 和可选重排做对照。在 10 组留出事实的 30 种问法中，融合检索前三位命中 27 次，BM25 命中 24 次。
