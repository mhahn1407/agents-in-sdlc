---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验室中，你已让 GitHub Copilot 完成多个改善用户体验和添加功能的任务：为代码添加文档、为设计团队构建可迭代的相关游戏功能，以及实现包含高对比度和浅色模式切换的无障碍功能。下面查看代码更改，并在必要时向 Copilot 提供反馈以改进工作。

### 场景

正如前面多次强调，生成式 AI 的加入不会改变软件设计和 DevOps 的基本原则。始终应审查生成的代码，并遵循正常的 DevOps 流程。基于此审查 GitHub Copilot 为文档、相关游戏和无障碍功能提出的方案，再向团队开放审查。

## 安全性与 GitHub Copilot 云智能体

由于 Copilot 云智能体异步、无人监督地执行任务，系统采用了一系列安全约束：

- Copilot 对存储库只有读取权限，只能向用于编写代码的指定分支写入。
- 云智能体运行在 GitHub Actions 内部，并创建独立的临时环境。
- 运行任何 GitHub Actions 工作流前都需要人工批准。
- 默认限制[对外部资源的访问](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体生成的第一个拉取请求（PR）：为代码添加文档。在 github.com 的标准 PR 界面中完成审查。

> [!NOTE]
> 查看 PR 时可能看到防火墙阻止 GitHub Copilot 的警告。这是**预期行为**，因为默认情况下 Copilot 对外部资源的访问受到限制，包括外部 MCP 服务器调用。如需调整，可[为 Copilot 云智能体自定义或禁用防火墙][agent-firewall]。

1. 返回存储库。
2.选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似 **Add missing documentation**或更具体描述的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会包含 **[WIP]**标志。此时等待 Copilot 完成工作，可能需要几分钟，可以休息或回顾已学到的内容。

4. 准备就绪后，选择 **Files changed**标签页并审查更改。

   ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

5. 查看新更新的代码，包括新创建的 TSDoc 文档注释和其他文档。具体更改可能有所不同。

   浏览差异时，应留意 TSDoc 文档注释、TypeScript 约定和注释头。这些内容来自练习 2 开始时审查的自定义指令文件。

6. 审查更新并确认无误后，返回 **Conversation**标签页并向下滚动。
7. 应能看到有工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

9. 工作流会在 PR 的检查区域排队。若一切正常，项目检查应能通过。整个过程可能需要几分钟。

## 向 GitHub Copilot 请求修改

与 PR 中的 Copilot 协作不是单向流程。可以像标记团队成员一样在 PR 评论或代码行内评论中标记 Copilot。Copilot 会发现这些评论并启动新会话处理请求。由于结果具有非确定性，无法给出固定文本。可请求的修改示例包括：

- 在每个代码文件顶部添加注释头，简要说明用途。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用结构。

1. 添加评论，请 Copilot 修改生成的文档，并使用 **@copilot**标记，如同标记其他用户。可使用上述建议，也可提出其他文档改进要求。
2.选择 **View Session**观看 Copilot 工作。留意 Copilot 如何启动新会话并更新。
3. 可选择 **Back to pull request**返回 PR。

   ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成修改后，PR 中应出现新提交。
5.选择 **Files changed**标签页审查更改。

可持续迭代，直至满意。确认无误后，可将 PR 从草稿转换为准备审查并合入 `main`。

![将 PR 转换为 Ready](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

下面返回 Copilot 为在游戏详情页展示相关游戏议题生成的 PR。

1. 返回 github.com上的存储库。
2.选择 **Pull Requests**标签页。
3.选择标题类似 **Show related games on the game details page**或更具体描述的 PR。
4.选择 **Files changed**标签页审查生成的代码。
5.审查更新并确认无误后，返回 **Conversation**标签页并向下滚动。
6. 应能看到有工作流正在等待批准。
7. 如果工作流正在等待批准，选择 **Approve and run workflows**。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

8.工作流会进入拉取请求的检查队列。若一切正常，项目检查应能通过。
9. **可选：**可在 Codespace 中切换到该分支并手动测试相关游戏功能。打开 Codespace终端并运行以下命令，将 `<branch-name>`替换为 Copilot 创建的分支名，例如 `copilot/fix-8`：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能。与之前一样，可以与云智能体迭代请求更新。例如，可以要求调整展示的相关游戏数量，或确保添加注释头和 TSDoc 注释（请记住：分配此任务时尚未更新自定义指令）。与之前一样，可在 **Conversation**标签页添加评论提出这些请求，Copilot 会启动新会话。

## 审查无障碍功能

最后，审查由无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 分配的高对比度模式，以及练习 4 在任务控制中心请求的浅色模式。

1. 返回 github.com上的存储库。
2.选择 **Pull Requests**标签页。
3.选择标题类似 **Add high contrast mode to website**或更具体描述的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会包含 **[WIP]**标志；此时等待几分钟，直至任务完成。

4.选择 **Files changed**标签页审查生成的代码。
5. 审查实现时重点关注：
   - 用于切换模式的界面组件。
   - 使用本地存储保存用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript代码。

6.审查更新并确认无误后，返回 **Conversation**标签页并向下滚动。
7. 应能看到有工作流正在等待批准。
8. 如果工作流正在等待批准，选择 **Approve and run workflows**。
9. 工作流应排入 PR 的检查队列。若一切正常，项目检查应能通过。
10. **可选：**可切换到该分支并在 Codespace 中手动测试无障碍功能：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，并在浏览器中测试高对比度和浅色模式切换，确认它们按预期工作且跨页面刷新保持。

留意自定义无障碍智能体如何引导 Copilot 按无障碍最佳实践实现这些功能。如发现无障碍问题或改进空间，可像之前的 PR 一样，在评论中标记 **@copilot**请求更新。

## 可选练习 —继续委派

如果能把真实待办事项交给云智能体并将注意力转向其他工作，效果最好。可再为存储库创建几个议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问帮助函数添加输入验证和错误处理。

## 总结

你已完成云智能体学习路径。在这些课程中，你：

- **查看了此存储库附带的自定义指令文件**，并在云智能体输出中观察其效果。
- **将议题分配给 Copilot 云智能体**，并观察其异步设置环境、规划和执行。
- **创建并使用无障碍自定义智能体**，添加高对比度和浅色模式切换。
- **将 Copilot 智能体页面作为任务控制中心**，监控并在会话进行中引导无障碍功能。
- **审查并迭代云智能体的拉取请求**，使用 `@copilot`请求修改并批准工作流。

## 回顾与后续步骤

已完成云智能体学习路径。如需继续探索，其他学习路径可补充这里练习的内容：

- 🖥️ **[VS Code 学习路径](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 学习路径](../../cli/)** — 使用 Plan 和 Autopilot 模式、智能体技能、QA 自定义智能体、Playwright MCP 和 Agent Merge，通过终端交付两个经过审查的变更，并可通过可选 `/delegate`委派给云智能体。

在自己的存储库中，可尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
