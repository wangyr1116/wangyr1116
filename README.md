# AI 可靠性与 Python 后端开发

软件工程硕士在读，关注 AI 在实际业务中的可靠性。我用退款排障研究两个问题：证据不足时，Agent 能否明确说出还缺什么？涉及资金操作时，程序如何守住权限边界？

[工作台可靠性验证](https://github.com/wangyr1116/support-agent/blob/delivery/refund-split/eval/refund_v1/README.md) · 20 条合成用例离线回放，保留了一个通过审核却缺乏证据的反例。

## 异步退款与智能工单排障系统

**两个演示入口**　[工单调查工作台](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split#体验工作台)（18746）使用临时沙箱，演示追问、人工查单和隔离复测。[Docker Compose 联调](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split#快速部署推荐)（18020）用于基础诊断、门户与知识库联调、数据恢复。两者均需 Support 和 Portal 的 `delivery/refund-split` 分支，Compose 另配 RAG 的 `main`。

## 一笔 30 元退款，提交返回 504，能再退一次吗？

先查原单。504 只说明这次请求没有及时收到结果，渠道可能已经受理。

1. **保留额度，追踪原单。** 门户在同一事务中预占额度、保存退款和异步任务。Worker 提交超时后，门户保留预占并关联异常工单。
2. **对照时间线。** 支持人员核对任务领取日志与渠道响应。可选的模型调查根据已有记录选择只读工具。即使提交任务已完成，程序仍会检查退款状态，拦截缺乏依据的到账结论。
3. **分开处理原单和测试单。** 人工确认“查单并同步”后才向渠道查原单。若要验证查单仍在处理时是否保留额度，可另建测试单隔离复测。原单仍未知时标记待跟进，回复由人工确认，此沙箱未接入结案操作。

<details>
<summary>查看历史沙箱运行截图（旧版按钮文案）</summary>

[![沙箱实拍：左侧选择异常工单，中央核对调查建议，右侧查看渠道 504 响应](assets/refund-workbench.png)](assets/refund-workbench.png)

*本地合成工单，截图启用了可选模型调查。默认演示可离线查看记录和执行规则操作。*

</details>

| 项目 | 主要功能 | 核心技术 |
|---|---|---|
| [API Portal](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split) | 处理退款，核对渠道结果，异常时自动建单 | FastAPI、MySQL、Outbox |
| [Support Agent](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split) | 核对工单证据，按需补查并生成回复草稿 | Workflow、Tool Calling、MCP |
| [RAG QA System](https://github.com/wangyr1116/rag-qa-system) | 检索排障手册，返回相关段落与出处 | BM25、FAISS、RRF、Redis |

[本地部署](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split#快速部署推荐) · [故障实验](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md) · [工单评测](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md) · [检索评测](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)

## 分库版验收 · 异步退款与故障恢复

[![退款提交、主动查单、签名回调和终态保护](assets/refund-backend.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-backend.svg)

商家和渠道使用独立的数据库与账号。为检验超时、重试和重复通知对退款金额的影响，我在沙箱中复现了 [7 个故障场景](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/FAULT_SUITE.md)。分库版通过了 [18 项跨服务验收和 11 项保留数据卷的容器重建恢复检查](https://github.com/wangyr1116/api-portal/blob/delivery/refund-split/docs/SPLIT_SANDBOX.md)。

## 历史对照实验 · 基础诊断流程

以下实验评估基础诊断策略，未评测新版工作台的多轮追问或条件审核。

[![Workflow 如何核对原单、Agent 如何补查，以及程序如何复核证据](assets/refund-investigation.svg)](https://github.com/wangyr1116/wangyr1116/blob/main/assets/refund-investigation.svg)

[30 条留出工单的对照实验](https://github.com/wangyr1116/support-agent/blob/main/docs/M4_HOLDOUT_EXPERIMENT_REPORT.md)中，固定流程与 Agent 均通过 28 条。对其中 11 条应转人工的工单，固定流程正确转交 9 条，Agent 正确转交 11 条。两者的中位耗时分别为 162 毫秒和 10.7 秒。

[另一次小规模实验](https://github.com/wangyr1116/wangyr1116/blob/main/docs/refund-retry-comparison.md)比较了调用模型和直接重试的效果。在 4 个使用模拟工具的场景中，给固定流程增加一次原单重查后，它和混合方案都通过了全部检查。对于已有明确退款编号的短暂查询超时，我会优先选择有限重试。

## 技术文档检索与问答

[知识库](https://github.com/wangyr1116/rag-qa-system)为支持人员提供带出处的排障手册片段。文档更新后，系统使用新的索引版本隔离旧缓存。Redis 超时时，服务仍可从本地索引检索。

[检索评测](https://github.com/wangyr1116/rag-qa-system/blob/main/docs/M5_KNOWLEDGE_PERSISTENCE_REPORT.md)覆盖 100 道合成题。在 30 道可回答的留出题上，融合检索有 27 道在前三条结果中找到了指定证据，BM25 有 24 道。扩大到全部 90 道可回答题后，BM25 的首条相关结果排名表现更好。
