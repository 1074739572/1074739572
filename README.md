## 👤 高志伟 | Zhiwei Gao | 202412491457@nuist.edu.cn

**AI 应用工程 | Agent Systems**

- 关注气象领域 AI 应用、知识系统与可靠的 Agent 工程实践。
- 南京信息工程大学人工智能硕士在读。
- 目前在亚信科技实习；曾在科大讯飞实习。
- 研究生阶段参与国家气象服务相关的 AI 业务，持续把领域知识转化为可落地的软件能力。

> 我关心的不只是 Agent 能不能持续执行，更是它能不能拿出可复现的证据证明交付正确。

## 📄 简历 / Resume

- [📄 下载 PDF 简历（高志伟 · AI 应用开发工程师）](https://github.com/1074739572/1074739572/blob/main/简历成品_v2.pdf)

## 🧭 重点开源项目

- [`ProofTask`：可验证的自主编码执行器](https://github.com/1074739572/claude-code_exchange) [![GitHub stars](https://img.shields.io/github/stars/1074739572/claude-code_exchange.svg?style=flat-square&color=3b8686)](https://github.com/1074739572/claude-code_exchange)
  - 面向复杂代码仓库改动的 Agent Harness，将一次模糊需求收敛为可独立验收的交付单元。
  - `Goal -> Task -> Acceptance Cases -> Test Binding -> Evidence -> Delivery`
  - 每个 Task 绑定仓库真实收集到的测试 selector，模型不能编造验证命令。
  - 新生成的测试必须在实现前失败；没有零退出码机器证据和严格 clean check，Task 不能完成。
  - Goal 最终交付会重新运行所有 Task 的绑定测试，再执行全局回归，避免后续改动破坏已完成工作。

## 🔬 正在深入

`Goal-driven Agents` `Test Generation` `Agent Evaluation` `RAG` `Weather Intelligence`

<sub>📍 Nanjing, China · 欢迎交流可靠 Agent 与气象 AI 应用。</sub>
