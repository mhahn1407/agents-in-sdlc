---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据议题构建筛选功能，并使用 Interactive 模式审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前面我们为项目添加了一个小功能，但更大的变更需要更完善的流程。GitHub Copilot CLI 能融入组织现有的工作流程，帮助你以正确方式构建正确的内容。本课程是智能体驱动开发流程系列中的第一课：先使用议题生成新功能，再确保代码有效、功能符合预期，并最终成功合并。

> [!NOTE]
> 在整个功能工作流中，你将使用同一个对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里采用简化流程，以便聚焦核心概念。

在本课程中，你将：

- 从 GitHub 议题发起新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续完成该功能时，你还会更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并打开功能 PR。

## 场景

Tailspin Toys 的目录持续扩展，访问者需要按类别和发行商缩小游戏范围。待办事项议题描述了功能，但类别组合等细节需要在编写代码前达成共识。你将使用 Plan 模式解决这些决策，再用 Autopilot 在限定范围内实现。

## 背景

在开发流程中引入 AI 编码智能体不会改变软件开发的基本原则；相反，这些原则会变得更加重要。大多数开发人员遵循以下流程：

1. 从描述待办工作的议题开始。
2. 制定需要构建的方案。
3. 构建并审查代码。
4.运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7.代码审查通过且持续集成成功后合并。

> [!NOTE]
> 不同团队和组织的具体流程可能有所差异，但大多都是上述流程的不同变体。

坚持这一标准流程，可以确保 AI 生成的代码满足既定要求，并接受与手写代码相同的审查。

## 对话模式

**对话模式**决定智能体拥有多少自主权。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换模式：

- **Interactive**：你与智能体协作。智能体提出修改，并在继续前等待输入。
- **Plan**：智能体先制定计划，并禁止编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直至任务完成。

先从 Plan 模式开始，审查计划，再使用 Autopilot 实现。

## 从议题开始

开始筛选功能工作前，返回 Codespace，确认存储库和终端已准备好。

1. 返回 Codespace。如果已停止，请先重启。
2. 确信星级评分 PR 已合并。
3. 如果终端未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选功能创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd> 两次打开 **Issues** 标签页。
7.按 <kbd>A</kbd>显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的议题。
9.按 <kbd>C</kbd>将议题添加到提示词，并返回 **Session** 标签页。

注意提示词现在以 `#7`（或类似编号）开头。`#` 用于将 GitHub 议题或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划使你能够在交给 Copilot 前，确定功能实现或任务处理的方案。对于复杂工作，花一点时间规划始终值得。下面切换到 Plan 模式，请 Copilot 创建计划。

1.按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式。确认提示词下方的模式指示器显示 **Plan**。
2. 在上一步添加的议题引用后，输入以下提示词：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始制定计划：先探索项目，再确定最佳方案。

3. 过程中，Copilot 可能询问筛选能力应如何工作。根据自己的决定回答。这里没有固定答案！
4.计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 如果计划中有不符合你决策的部分，请 Copilot 修改。

## 批准 Autopilot

计划已编写并审查完成，现在可以实现它了。下面使用 Autopilot，让 Copilot 完成实现。

Autopilot 会持续迭代，直至它认为任务已完成。

1.选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中名称相近的选项。
2. 确信提示词下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实现，因此请先审查计划。若 Copilot 报告缺少依赖项或端口冲突，应先解决环境问题，再将检查视为完成。

## 审查并验证实现

生成代码后，应先审查，再像处理任何其他代码一样合并。下面同时审查代码并启动网站，确认一切正常。

1.按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2.输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题以及规划时所作决策进行比较。
4.审查代码后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot 修复任何失败项。

## 探索新功能

代码看起来没问题，但能运行吗？像之前一样启动应用，并通过 Codespaces 转发的端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及计划中约定的组合筛选。
4. 确信重置及空结果行为符合议题和你的决策。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结与后续步骤

你使用了不同的对话模式来构建和审查功能。在本课程中，你：

- 从 GitHub 议题发起新的 Copilot 对话。
- 在 Plan 模式中定义需求。
- 使用 Autopilot 模式实现新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，深入了解代码的生成方式，确保其遵循文档化规范：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
