# 退款工作台 V1.2.1 · 工程与实验

[按步骤运行](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1#体验工作台) · [商家截图](../assets/merchant-v121.png) · [技术工作台截图](../assets/workbench-v121.png) · [验收记录](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/docs/AGENT_V12.md)

```mermaid
flowchart TD
 A[商家申请退款] --> B[同一事务：预占金额、退款单、Outbox]
 B --> C[Worker 领取原任务]
 C --> D[模拟渠道]
 D -->|签名回调| E[终态校验与结算]
 C -->|卡住或超时| F[退款进度页提交工单]
 G[商家主动报障] --> H[确认订单和具体退款]
 F --> H
 H --> I[Agent 多轮只读取证]
 I --> J[核验归属与证据]
 J -->|缺少证据| K[追问或定向补查]
 K --> I
 J --> R[语义复核与人工判断]
 R -->|人工授权| L[查原单或恢复任务]
 L --> E
 E --> M[核对订单金额并回复]
 M --> N[商家确认或退回重查]
```

| 从问题看源码 | 实现与验证 |
|---|---|
| 如何防止超额或重复退款 | [退款事务与回调](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/app/m5_async_refunds.py) · [任务领取](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/app/m5_jobs.py) · [并发和迟到回调测试](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/scripts/verify_refund_boundary.py) |
| 商家说“不是这笔”怎么办 | [候选与确认](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/refund_followup.py) · [重新关联](https://github.com/wangyr1116/api-portal/blob/refund-v1.2.1/app/demo_report_links.py) · [浏览器回归](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/scripts/check_report_ui.cjs) |
| 什么证据允许恢复任务 | [调查和核验](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/scripts/demo_investigation.py) · [五种情形](https://github.com/wangyr1116/support-agent/blob/refund-v1.2.1/docs/WORKSPACE_FLOW.md) |
| 早期模型与规则对照 | [10 张工单配对回放](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1/eval/investigation) · [16 组固定证据](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1/eval/refund_rc) · [16 条模糊描述](https://github.com/wangyr1116/support-agent/tree/refund-v1.2.1/eval/clarification) |

V1.2.1 双窗口演示使用两个仓库的 `refund-v1.2.1` 分支和临时 MySQL。下文的分库联调、早期实验、RAG 评测各有独立环境和样本。

## 分库版验收 · 异步退款与故障恢复

[![退款提交、主动查单、签名回调和终态保护](../assets/refund-backend.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-backend.svg)

商家和渠道使用独立的数据库与账号。为检验超时、重试和重复通知对退款金额的影响，我在沙箱中复现了 [7 个故障场景](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md)。分库版通过了 [18 项跨服务验收和 11 项保留数据卷的容器重建恢复检查](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/SPLIT_SANDBOX.md)。

## 历史对照实验 · 基础诊断流程

以下实验评估基础诊断策略，未评测新版工作台的多轮追问或条件审核。

[![Workflow 如何核对原单、Agent 如何补查，以及程序如何复核证据](../assets/refund-investigation.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-investigation.svg)

[30 条留出工单的对照实验](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md)中，固定流程与 Agent 均通过 28 条。11 条需要补充信息或人工介入的工单中，固定流程按预期停止 9 条，Agent 按预期停止 11 条。两者的中位耗时分别为 162 毫秒和 10.7 秒。

[另一次小规模实验](https://github.com/wangyr1116/wangyr1116/blob/main/docs/refund-retry-comparison.md)比较了调用模型和直接重试的效果。在 4 个使用模拟工具的场景中，给固定流程增加一次原单重查后，它和混合方案都通过了全部检查。对于已有明确退款编号的短暂查询超时，我会优先选择有限重试。

## 技术文档检索与问答

[知识库](https://github.com/wangyr1116/rag-qa-system)为支持人员提供带出处的排障手册片段。文档更新后，系统使用新的索引版本隔离旧缓存。Redis 超时时，服务仍可从本地索引检索。

[检索评测](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)覆盖 100 道合成题。在 10 个留出事实组的 30 种可回答问法上，融合检索有 27 道在前三条结果中找到了指定证据，BM25 有 24 道。扩大到全部 90 道可回答题后，BM25 的首条相关结果排名表现更好。
