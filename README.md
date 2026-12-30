# Python 后端与 AI 应用开发

软件工程硕士在读，关注 Python 后端开发、智能工单排障与技术文档检索。

## 异步退款与智能工单排障系统

退款请求超时后，商家可能还不知道支付渠道是否已经受理。这个项目使用模拟支付渠道和合成数据，验证系统怎样避免重复退款，以及支持人员如何追踪原单。三个服务分别负责处理退款、调查工单和检索技术文档。

| 项目 | 主要功能 | 核心技术 |
|---|---|---|
| [API Portal](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split) | 处理退款，核对渠道结果，异常时自动建单 | FastAPI、MySQL、Outbox |
| [Support Agent](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split) | 核对工单证据，按需补查并回填建议 | Workflow、Tool Calling、MCP |
| [RAG QA System](https://github.com/wangyr1116/rag-qa-system) | 检索排障手册，返回相关段落与出处 | BM25、FAISS、RRF、Redis |

[本地部署](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split#快速部署推荐) · [故障实验](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md) · [工单评测](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md) · [检索评测](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)

## 异步退款与故障恢复

[![退款提交、主动查单、签名回调和终态保护](assets/refund-backend.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-backend.svg)

商家和渠道使用独立的数据库与账号。为检验超时、重试和重复通知对退款金额的影响，我在沙箱中复现了 [7 个故障场景](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md)。分库版通过了 [18 项跨服务验收和 11 项保留数据卷的容器重建恢复检查](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/SPLIT_SANDBOX.md)。

## 工单排障与只读 Agent

[![Workflow 如何核对原单、Agent 如何补查，以及程序如何复核证据](assets/refund-investigation.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-investigation.svg)

[30 条留出工单的对照实验](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md)中，固定流程与 Agent 均通过 28 条。对其中 11 条应转人工的工单，固定流程正确转交 9 条，Agent 正确转交 11 条。两者的中位耗时分别为 162 毫秒和 10.7 秒。

[另一次小规模实验](https://github.com/wangyr1116/wangyr1116/blob/main/docs/refund-retry-comparison.md)比较了调用模型和直接重试的效果。在 4 个使用模拟工具的场景中，给固定流程增加一次原单重查后，它和混合方案都通过了全部检查。对于已有明确退款编号的短暂查询超时，我会优先选择有限重试。

## 技术文档检索与问答

[知识库](https://github.com/wangyr1116/rag-qa-system)为支持人员提供带出处的排障手册片段。文档更新后，系统使用新的索引版本隔离旧缓存。Redis 超时时，服务仍可从本地索引检索。

[检索评测](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)覆盖 100 道合成题。在 30 道可回答的留出题上，融合检索有 27 道在前三条结果中找到了指定证据，BM25 有 24 道。扩大到全部 90 道可回答题后，BM25 的首条相关结果排名表现更好。
