# AI 应用开发与 Python 后端

软件工程硕士在读，关注 AI 在具体业务中的可靠性。我喜欢把模型接到实际可运行的系统里，观察它如何使用工具、核对证据，以及遇到不确定的结果时如何与人协作。

## 退款异常排障系统

**商家发起一笔 30 元退款，等到的却是 HTTP 504。钱退了吗？还要再提交一次吗？**

渠道可能已经受理了请求。技术支持人员需要先查清原单的进度。我用模拟支付渠道和合成工单搭建了商家门户、排障工作台和技术文档知识库，让一笔退款从提交到核验都有记录可查。

[排障工作台](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split) · [退款后端](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split) · [技术文档知识库](https://github.com/wangyr1116/rag-qa-system)

| 商家门户 · 查看异常工单 | 技术支持工作台 · 核对渠道响应 |
|---|---|
| [![商家门户中的退款记录与关联证据](assets/merchant-portal.png)](assets/merchant-portal.png) | [![技术支持工作台中的退款进度、处理建议与渠道记录](assets/refund-workbench.png)](assets/refund-workbench.png) |

两张图来自同一次沙箱演示，点击可放大。退款单尾号 **b2e45d**，门户记录了 30 元预占，工作台显示渠道返回 504。此时应核对原单，避免重复退款。

### 退款超时后，怎么查清原单

**01　保留原单，自动建单**

门户在同一事务中预占可退额度、创建退款单并写入异步任务。Worker 提交超时后，系统保留预占并生成关联工单。幂等键防止重复提交，主动查单与签名回调共用终态校验。

**02　规则与 Agent 多轮查证**

工作台先核对退款归属。启用 Agent 后，它根据每一步的结果选择下一项只读工具。例如，先看渠道响应，再查后台领取日志，最后检查其他退款是否也在积压。程序排除重复选择，为关键检查预留步数，并标明缺失的证据。

**03　沿着证据追问**

“后台任务完成了，为什么还不能告诉商家退款成功？”工作台沿用当前退款和近期调查记录补查。任务完成只说明提交步骤结束，最终状态还要看原单。在 Docker 联调环境中，支持人员还可以检索手册，核对处理规则。

**04　人工处置，隔离复测**

支持人员确认后可以查单并同步原单。若想验证“渠道仍在处理时，系统会不会提前释放额度”，可另建测试单复现。原单未决时标记待跟进，回复草稿由人工确认。

### 商家如何报障和确认结果

付款被拒或响应超时，[模拟收银台](assets/checkout.png)会自动留单。商家可以把故障提交技术支持，也可以直接描述问题。

**另一个案例 · 同一订单有两笔 30 元退款**

支持人员在工单内追问，商家补充订单号或确认退款尾号。查到最终状态后，支持人员审核回复并提交，商家可以确认解决或退回重查。[双窗口演示](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split#双窗口演示) · [沟通实拍](https://github.com/wangyr1116/support-agent/blob/delivery/refund-split/docs/merchant-dialog.png)

[查看 Agent 调查记录与失败案例](https://github.com/wangyr1116/support-agent/blob/delivery/refund-split/eval/refund_v1/LIVE.md)

### 从哪里开始

| 想看什么 | 入口 |
|---|---|
| 模拟收银台、工单沟通与退款调查 | [临时沙箱 · 18746](https://github.com/wangyr1116/support-agent/tree/delivery/refund-split#体验工作台) · [工作台大图](assets/refund-workbench.png) |
| 门户、基础诊断与知识库联调 | [Docker Compose · 18020](https://github.com/wangyr1116/api-portal/tree/delivery/refund-split#快速部署推荐) · [门户大图](assets/merchant-portal.png) |
| 系统如何处理异常 | [真实模型验证](https://github.com/wangyr1116/support-agent/blob/delivery/refund-split/eval/refund_v1/LIVE.md) · [离线回放](https://github.com/wangyr1116/support-agent/blob/delivery/refund-split/eval/refund_v1/README.md) · [故障模拟、部署与检索评测](docs/project-evidence.md) |
