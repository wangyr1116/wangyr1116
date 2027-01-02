# AI 应用开发与 Python 后端

软件工程硕士在读，关注 AI 在具体业务中的可靠性。我用支付沙箱复现退款故障，观察 Agent 能查到哪些证据、什么时候需要人来判断。

## 一笔 30 元退款超时，钱退了吗？

商家看到提交超时，技术支持却看到后台任务已经完成。两条记录都成立。Worker 完成了提交，渠道仍可能在处理退款。此时先查原单，避免再退一次。

[技术工作台 · Agent 调查](https://github.com/wangyr1116/support-agent/tree/refund-v1)　·　[商家门户 · 异步退款](https://github.com/wangyr1116/api-portal/tree/refund-v1)　·　[启动双窗口演示](https://github.com/wangyr1116/support-agent/tree/refund-v1#体验工作台)　·　[实验与源码导航](docs/project-evidence.md)

| 商家看到的退款进度 | 技术支持核对的时间线 |
|---|---|
| [![商家发起退款后收到 504](assets/merchant-progress-v1.png)](assets/merchant-progress-v1.png) | [![支持人员核对任务领取和渠道响应](assets/support-logs-v1.png)](assets/support-logs-v1.png) |

两张图来自同一笔模拟退款，尾号 `e52ea1`。点击可放大。图中使用规则查证，开启 Agent 后可查看每一步选择的工具。

### 从报障到解决

1. **提交退款。** 门户在同一事务内预占金额、创建退款单和异步任务。Worker 提交超时后保留预占，商家可从进度页提交工单。
2. **找到具体交易。** 商家也可以只说“同一单退了两次，客户只收到一笔”。技术人员按尾号、时间和金额核对候选，确认后在原工单继续查。
3. **按证据调查。** Agent 从渠道、后台任务、商家日志和影响范围中分步选择只读工具。追问“其他退款也这样吗”时，沿用本次调查，针对性补查。
4. **处置与确认。** 工作台按业务记录核验结论。技术人员授权查单或恢复任务，核对终态和金额后回复商家。商家确认解决或退回重查。复测另建隔离订单。

### 哪些地方值得用模型？

- [理解商家描述](https://github.com/wangyr1116/support-agent/tree/refund-v1/eval/clarification)　16 条合成表述中，模型正确处理 14 条，规则处理 12 条。但两笔退款金额或尾号相同时，模型也会猜错，所以工作台保留人工确认。
- [判断退款卡在哪一步](https://github.com/wangyr1116/support-agent/tree/refund-v1/eval/investigation)　10 张沙箱工单上，Agent 调整了查询顺序，没有减少工具读取。模型初判中的 4 次无依据归因被规则拦下，固定流程也能处理这组标准场景。

## 技术文档检索与问答

[查看 RAG 项目](https://github.com/wangyr1116/rag-qa-system)　把排障手册切分成可检索的证据片段，回答附原文出处。用 BM25、FAISS、RRF 和可选重排做对照。在 10 组留出事实的 30 种问法中，融合检索前三位命中 27 次，BM25 命中 24 次。
