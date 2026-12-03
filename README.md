# Codex 主控多 Agent 分工

一套可安装的 Codex 技能。Codex 按任务复杂度组织会商，提交方案与总时长供用户审批，再拆解任务、协调执行和独立验收。本次公开的是 2026 年 12 月的工作流版本。

![Codex 主控多 Agent 分工流程图（横版）](docs/workflow-landscape.jpg)

[横版原图](docs/workflow-landscape.jpg) · [竖版原图](docs/workflow-portrait.jpg) · [文字流程与 Mermaid 源码](skills/codex-led-delegation/references/flowchart.md)

两张流程图由 Gemini 绘制。可执行的分工规则以 [SKILL.md](skills/codex-led-delegation/SKILL.md) 和[调用与交接](skills/codex-led-delegation/references/dispatch.md)为准。

## 使用方式

复制整个 [codex-led-delegation](skills/codex-led-delegation/) 目录到自己的 Codex 技能目录，保留 agents 和 references。需要协作时说「分工」，或显式调用 $codex-led-delegation。涉及 Antigravity 或 DeepSeek Harness 的步骤，需要相应 CLI 和可用账号。使用哪条路径取决于任务复杂度、可用模型和用户授权。

## 分工

| 任务 | 角色 |
| --- | --- |
| 澄清需求、整合方案、核心实现 | Codex。Astra 规划时可请 GPT-6.2 Sol 子代理分批只读已有文件 |
| 发散备选、分析方案风险 | Gemini 4 Carbon High 与 Claude Opus 5.5 High，按复杂度选用 |
| 查找和整理资料、撰写报告、制作用户版成果 | Gemini 4 Neon High |
| 规则明确的批量执行 | DSH CLI |
| 独立验收 | 未参与实施的 GPT-6.2 Sol 高推理会话 |

外部资料研究使用反重力项目内的可见会话，逐篇标明论文出处和 Gemini 总结。自动返工最多两轮，执行、验收和返工共用经用户审批的总时长。
