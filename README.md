# 软件工程硕士 · Python 后端 / AI 应用开发

| 项目 | 业务功能 | 核心技术 |
|---|---|---|
| [API 接入支持门户](https://github.com/wangyr1116/api-portal) | 模拟支付渠道、异步退款、对账补偿与异常建单 | FastAPI、MySQL、事务、行锁、幂等、Webhook |
| [Support Agent](https://github.com/wangyr1116/support-agent) | 规则优先的混合诊断、MCP 只读工具、受控复测、排障历史 | Tool Calling、MCP、Workflow、SQLite、SSE |
| [RAG QA System](https://github.com/wangyr1116/rag-qa-system) | 动态文档知识库、混合检索、Redis 缓存及检索评测 | FAISS、BM25、RRF、Cross-Encoder、Redis、SQLite |

## 异步退款与故障恢复

[![退款提交、主动查单、签名回调和终态保护](assets/refund-backend.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-backend.svg)

[API Portal 源码](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split) · [7 个故障场景](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md) · [跨服务验收 18/18，保留数据卷重建容器后恢复检查 11/11](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/SPLIT_SANDBOX.md)

## 工单排障与只读 Agent

[![Workflow 如何核对原单、Agent 如何补查，以及程序如何复核证据](assets/refund-investigation.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-investigation.svg)

[Support Agent 源码](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split) · [Workflow 与 Agent 对照实验](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md)

在 30 条独立留出的合成工单中，固定流程和 Agent 各通过 28 条。11 条应当转人工的工单中，固定流程正确转交了 9 条，Agent 正确转交了 11 条，但耗时更长。

[DeepSeek API 补查实验](docs/refund-retry-comparison.md)使用模拟工具对比了 4 个合成场景。固定流程通过 3 项，增加一次原单重查后与 Hybrid 均通过 4 项。对于短暂的查询超时，按原编号重查一次就能确认结果，无需调用模型。

## [RAG 知识库](https://github.com/wangyr1116/rag-qa-system)与效果评测

知识库为工单排障提供可追溯的手册片段。系统用 SQLite 保存文档和版本，用 Redis 缓存检索结果。缓存超时时仍可在本地检索。

在 100 道合成题中，33 道用于留出测试。其中 30 道可回答题里，融合检索有 27 道在前三条结果中找到了指定证据，BM25 有 24 道。在全部 90 道可回答题上，BM25 的首条相关结果平均排名更靠前。[实验报告](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)

## 本地运行

使用 [Docker Compose 部署](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split#快速部署推荐) 时，将 API Portal 和 Support Agent 切换到 `delivery/refund-split` 分支，RAG QA System 使用 `main` 分支。
