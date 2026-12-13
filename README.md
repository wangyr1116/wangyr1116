# Hi, I'm wyr 👋

软件工程硕士在读，关注 **LLM 应用开发、RAG 与 Agent 工程**。目前主要通过两个可运行项目，练习检索评测、工具调用、状态持久化和后端接口设计。

## Featured Projects

### [RAG QA System](https://github.com/wangyr1116/rag-qa-system)

面向版本化技术文档的检索增强问答系统。当前默认加载 Pydantic 1.10 与 2.7 两套官方资料，可针对同一问题切换版本并查看不同证据。

- 使用 MiniLM + FAISS 与 BM25 双路召回，通过 RRF 融合；支持可选 Cross-Encoder 重排。
- 16 篇 Pydantic 官方文档按标题和 token 预算切为 677 个文本块，保留版本、来源与内容哈希。
- 提供 `/search`、`/prepare`、`/query` 等 FastAPI 接口和浏览器页面，展示候选证据、引用标签与阶段耗时。
- 在 12 条 Pydantic 双版本开发用例中，Top-3 指定证据命中由 RRF 的 **7/12** 提升到重排后的 **10/12**；本机接口耗时中位数由 **12.1 ms** 增至 **182.7 ms**。
- 保留冻结留出集与离线评测脚本，明确区分“证据命中”“引用标签匹配”和“答案正确”。

> 当前边界：实验样本仍小，结果不代表稳定泛化；尚未完成系统性的回答质量、拒答可靠性和生产性能评测。

### [Support Agent](https://github.com/wangyr1116/support-agent)

基于 DeepSeek Tool Calling 的只读技术支持 Agent 原型，将工单查询、资料检索和可恢复排障流程连接起来。

- 通过 MCP 子进程查询只读 SQLite 工单，并调用 RAG `/search` 接口检索 FastAPI 资料。
- 支持按工单类别选择排障策略，并记录模型实际执行的工具、参数、结果和失败原因。
- 使用 SQLite 保存排障会话：支持刷新后找回、同一工单多会话、补充报错详情、生成建议、复测续办和确认解决。
- 为模型轮数、工具次数和检索重试设置明确上限；超时或工具失败时保留已经取得的结果，并返回结构化错误。
- 提供 FastAPI 接口、网页演示和离线模拟验证；模型与检索可用固定响应替代，MCP 与 SQLite 链路仍真实运行。

> 当前边界：工单为虚构数据，系统只读；候选资料不能自动证明实际根因，排障结果仍需用户复测确认。

## Tech Stack

`Python` · `FastAPI` · `Pydantic` · `Sentence Transformers` · `FAISS` · `BM25` · `Cross-Encoder` · `MCP` · `SQLite` · `Git` · `uv`

## Current Focus

- 为 RAG 补充更系统的鲁棒性与变形测试，继续记录失败案例，而不只看单一命中率。
- 完善 Agent 工作流的可观测性、失败恢复和可复现验证。
- 持续学习 Python、LLM 原理、检索评测与后端工程。

GitHub: [wangyr1116](https://github.com/wangyr1116)
