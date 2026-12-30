# 软件工程硕士 · Python 后端 / AI 应用开发

关注 Python 后端、Agent/RAG 工程和可靠业务系统。以下三个仓库围绕 API 接入故障诊断组成一套本地可运行的退款支持沙箱，可独立演示，也可使用 Docker Compose 联调。

> **模拟退款故障实验** · [Portal 交付分支](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split) · [Support 交付分支](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split)
>
> [7 个故障场景](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md)涵盖请求未到达渠道、受理后超时、回调确认丢失等情况。分库版通过[跨服务验收 18/18、保留数据卷重建容器后的恢复检查 11/11](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/SPLIT_SANDBOX.md)。复现请将 Portal 和 Support 同时切到 `delivery/refund-split`，RAG 保持 main。

## 项目展示

| 项目 | 业务功能 | 核心技术 |
|---|---|---|
| [API 接入支持门户](https://github.com/wangyr1116/api-portal) | 异步退款、金额预占、Outbox、对账补偿、异常工单及人工确认 | FastAPI、MySQL、事务、行锁、幂等、Webhook |
| [Support Agent](https://github.com/wangyr1116/support-agent) | 规则优先的混合诊断、MCP 只读工具、受控复测、排障历史 | Tool Calling、MCP、Workflow、SQLite、SSE |
| [RAG QA System](https://github.com/wangyr1116/rag-qa-system) | 动态文档知识库、混合检索、Redis 缓存及检索评测 | FAISS、BM25、RRF、Cross-Encoder、Redis、SQLite |

```mermaid
flowchart LR
    U[退款申请] --> P[Portal / MySQL]
    P --> O[Outbox / Worker]
    O --> C[模拟支付渠道]
    P -->|主动查单| C
    C -->|签名回调| P
    P -->|异常工单| S[Support / Agent & Workflow]
    S -->|只读查询与诊断回填| P
    S --> R[RAG 检索服务]
    R --> K[SQLite 知识库]
    R --> X[Redis 缓存]
    P --> V[接入方确认结案]
```

### 退款一致性与异步补偿

- 退款预占与 Outbox 同一事务提交，订单行锁和幂等键保护余额；渠道调用在事务外执行，结果未知保留预占，通过原任务、查询、Webhook 或对账确定终态。
- Worker 支持租约、退避、死信、受控重放，异常退款自动生成关联工单。
- 真实 MySQL 与模拟渠道验收中，异步退款 8/8、任务队列 7/7、死信重放 7/7；[业务与部署报告](https://github.com/wangyr1116/api-portal/blob/main/docs/M5_DOCKER_DEPLOYMENT_REPORT.md)。

### Agent 与 Workflow 的选型

- 交付分支的异步退款工单按原单证据处理，归属冲突转人工。一般工单可由只读 Agent 补查。7 个场景的 16 份快照均由固定流程处理，未验证 Agent 增益。
- M4 原始 30 道合成留出工单实验中，两种模式均通过 28/30；Agent 合理转人工 11/11，Workflow 9/11。混合策略已通过真实模型单例冒烟，仍待独立三模式评测。[对照实验](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md)

### RAG 知识库与效果评测

- 文档增删改、来源和版本过滤，SQLite 持久化元数据，重启恢复 FAISS/BM25 索引。Redis 检索缓存通过索引版本隔离、TTL 与失败降级保持可用性。
- 100 道合成检索题含 33 道留出题；30 道可回答留出题上 RRF Top-3 命中 27/30，BM25 为 24/30；90 道可回答题整体 BM25 排名表现更优。指标针对证据检索。[实验报告](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)

## 运行与验证

- [一键部署与五分钟故障演示](https://github.com/wangyr1116/api-portal#快速部署推荐)
- 历史单库版业务闭环及跨服务 Trace 13/13；容器业务冒烟 14/14、命名卷恢复 7/7。
- 本机使用模拟支付渠道和合成业务数据；部署范围为单机多服务与命名卷恢复。

## 技术与学习方向

`Python` · `FastAPI` · `MySQL` · `SQLite` · `Redis` · `Docker Compose` · `MCP` · `SSE` · `RAG` · `Git`
