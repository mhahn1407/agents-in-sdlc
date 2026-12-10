---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI。具体包括：

- 准备 Codespace、安装 Copilot CLI、浏览项目并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选议题出发，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，然后自定义现有的 `quality-checks` 技能并运行单元测试、代码检查和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并通过真实浏览器探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，用于评估需求、覆盖率、技能结果和浏览器验证证据。
- 审查完整的筛选变更，并授权 Agent Merge 合并筛选功能的 PR。
- 探索用于管理上下文、模型、共享和可选云委派的斜杠命令。

## 实际交付成果

研讨会包含两个 PR里程碑；每个里程碑都基于更新后的 `main` 建立独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确表示尚未评分的状态。
2. **筛选和质量工作流：** 实现筛选功能，更新指令并应用于该功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选功能到打开对应的 PR，你始终使用同一个对话和分支。为简化研讨会，这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己的浏览器检查，以及 Copilot 经 MCP 在浏览器中进行的探索。`quality-checks` 技能运行单元测试、代码检查和类型检查，并以新的格式报告结果。QA 将这些结果与需求和测试覆盖率审查结合起来，然后再审查 PR。

新增测试应弥补真正的空缺；如果 QA 无需新增测试，仍然可以是正确的。授权合并前，应审查代码和验证证据，并在变更后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具决定了它的工作质量。本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。可在不同对话中复用这些自定义设置，并根据团队需求进行调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专业角色，MCP 服务器用于连接外部工具。不要只看智能体的摘要，应审查实际变更和工具结果。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前理清方案，使用 **Interactive** 持续参与聚焦变更，使用 **Autopilot** 处理边界明确的任务。日常修改可使用速度较快的模型，复杂工作可使用能力更强的模型。

基础设施之外，上下文同样重要。清楚说明要构建**什么**、**为什么**以及**如何**做，会显著改变产出。

## 进一步探索

核心工作流已经完成，另有一些值得了解的 CLI 功能：

- `/review`：请代码审查智能体分析变更。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离一个独立任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

熟悉任何工具的最好方法就是持续使用它。可将其用于生产代码、个人项目，也可用于构想多年的小型应用。与团队分享学习成果，也向团队学习。与往常一样，继续探索文档。

如果想通过终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。如需比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
