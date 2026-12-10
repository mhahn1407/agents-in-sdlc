---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前面的练习中，你让 Copilot 云智能体处理了三项独立任务，目标是改善用户体验并添加功能。虽然云智能体具备异步、自主运行能力，但监控这些任务仍然很重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在这个任务控制中心，可以查看所有打开拉取请求的智能体任务，探索已执行操作，甚至引导进行中的会话。

在本课程中，你将：

- 浏览智能体页面以监控云智能体任务。
- 引导进行中的会话以请求其他功能。

## 场景

分配智能体创建高对比度模式后，团队认为此时增加浅色模式也很合适。既然正在更新网站样式并添加切换功能，那么同时实现浅色模式就更合理。你希望引导智能体的工作，让它同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

下面查看分配给 Copilot 云智能体的所有任务当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。应能看到已分配给 Copilot 的任务，包括：
   - 为代码库更新文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3.选择一个运行中的任务，并审查 Copilot 已执行的操作。操作可能包括：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   -执行完成分配任务所需的步骤。

> [!NOTE]
> 列出的具体步骤会随 Copilot 工作状态和采用的方案而变化。

4. 也留意右侧出现的拉取请求（PR）窗格，可借此查看 PR 和已更改文件，以便进一步监控。

## 引导云智能体

已查看活动任务，下面请求 Copilot 在处理高对比度模式时同时实现浅色模式切换。

1.选择与添加高对比度模式相关的会话。具体标题会随 Copilot 使用的名称和当前工作状态而变化。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2.观察会话几分钟，直到它表示已完成设置并开始工作。看到如下内容时即可确认：
3. 在 **Steer active session while Copilot is working**对话框中添加以下提示词：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的云智能体任务及“Steer active session while copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4.按 <kbd>Enter</kbd>发送提示词。
5. 留意 Copilot 如何确认提示词并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会处理更新后的任务！发送消息后，它会在完成当前步骤后将新请求纳入流程。

与之前一样，这可能需要几分钟；现在正好暂停并回顾已学习和探索的内容。

## 总结与后续步骤

本课探索了 Copilot 智能体页面：它是监控和引导 GitHub Copilot 云智能体任务的中央控制中心。借助任务控制中心，可以跟踪所有活动和已完成任务、审查执行的工作，甚至重定向进行中的任务以调整范围或提供更多指导。

你探索了以下概念：

- 使用任务控制中心和智能体页面监控云智能体任务。
- 重定向进行中的会话以请求附加功能。

Copilot 正在完成无障碍功能，现在可以关注[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
