# 软件工程硕士 · Python 后端 / AI Agent

关注 Python 后端、AI 应用开发和检索评测。目前通过三个可独立运行、可跨服务联调的项目，实践 API 接入支持场景中的数据一致性、工具调用与诊断质量验证。

## 项目展示

| 项目 | 业务功能 | 核心技术 |
|---|---|---|
| [API 接入支持门户](https://github.com/wangyr1116/api-portal) | 订单退款、失败证据采集、主动报障、工单处理与确认 | FastAPI、MySQL、事务、行锁、幂等 |
| [Support Agent](https://github.com/wangyr1116/support-agent) | 动态诊断、固定流程、受控复测、排障会话恢复 | DeepSeek、MCP、Tool Calling、SQLite、SSE |
| [RAG QA System](https://github.com/wangyr1116/rag-qa-system) | 版本化技术文档检索、退款排障知识库、检索评测 | FAISS、BM25、RRF、Cross-Encoder |

```mermaid
flowchart LR
    P[API 门户 / MySQL] <-->|HTTP 工单与结果| S[Support Agent / Workflow]
    S -->|检索证据| R[RAG 服务]
    S -->|保存排障历史| D[SQLite]
```

### API 接入支持门户

- 模拟退款 API 的部分退款、金额超限、状态冲突与响应未知等情况。事务内加订单行锁，配合幂等键与唯一约束防止并发超额及重复退款。
- 通过 `request_id` 关联脱敏失败证据，支持主动描述问题及重复提交幂等。保存复测运行记录和接入方确认状态。
- 28 项自动化测试通过，覆盖 MySQL 事务回滚、并发与工单状态迁移。

### Support Agent

- 固定 Workflow 与动态 Agent 共用只读查询工具、受控测试执行器和 SQLite 排障历史。动态模式通过 MCP 自主决定查询路径，证据不足时请求补充信息。
- 支持隔离订单复测、原幂等键重放、冲突阻断及结果回填重试；独立问答入口通过 SSE 流式返回。
- 真实模型与 MCP 对照实验中，两种模式在 12 条沙箱开发/验收工单均通过。Agent 工具调用中位数为 5.5（固定流程 7），但总调用数为 71（固定流程 68），中位耗时约 7.50 秒（固定流程 0.37 秒）。明确规则优先使用固定流程，动态调查的泛化收益待进一步评测。[实验报告](https://github.com/wangyr1116/support-agent/blob/main/docs/M3_FINAL_VERIFICATION.md)

### RAG QA System

- 组织 Pydantic 两套版本的官方文档，支持版本检索与来源追溯；独立退款 Runbook 语料为排障助手提供证据。
- FAISS 与 BM25 双路召回经 RRF 融合，可选 Cross-Encoder 重排。24 题 FastAPI 开发集 Top-3 命中由 19/24 到 22/24，中位新增延迟约 171 ms。
- 保留离线评测与留出集；退款知识库 6 条证据题 Top-5 命中 6/6。上述均为小样本证据检索指标。

## 技术与学习方向

`Python` · `FastAPI` · `MySQL` · `SQLite` · `MCP` · `SSE` · `RAG` · `Git` · `uv`

持续学习数据库、计算机网络、Python 并发与 AI 应用工程。项目使用本地合成业务数据；关注可复现测试、异常处理和技术取舍。
