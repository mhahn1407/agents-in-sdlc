---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

很少有组织能完全摆脱技术债务，未解决的安全问题、需要更新的遗留代码，以及因缺少时间而长期搁置在待办事项中的功能请求，都属于技术债务。GitHub Copilot 云智能体可自主执行更新代码、添加功能等任务。智能体完成工作后，会生成供人工开发人员审查的草稿 PR，从而把重复性任务交给智能体，加快开发进度，并让开发人员专注于更重要的工作。

你将通过 Copilot 云智能体探索以下内容：

- 自定义生成代码的环境。
- 确信操作以安全方式执行。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初负责创建网站第一版的承包商留下了不理想的文档，准确地说，文档几乎不存在。首先，团队希望为应用中所有导出函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验，希望每款游戏的详情页都能展示相关游戏，也就是同类别中的其他作品，方便用户继续浏览。此阶段不需要完善实现，只需一个可用于接受度测试的原型。该需求目前是阻塞项，但还有优先级更高的议题。

这两个任务都容易被长期搁置，因此非常适合分配给 Copilot 云智能体。它可以异步处理任务，让开发人员继续处理其他工作；完成后再由开发人员审查 Copilot 的工作并确认结果符合预期。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以在后台执行任务，方式与人类开发人员类似。与人类协作一样，任务有多种交付方式，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求跟踪进度、准备环境并开始处理任务。任务进行中或完成后，都可以查看 Copilot 的会话。方案准备好供审查时，Copilot 会在拉取请求中提醒你。

## 明确界定指令范围的重要性

GitHub Copilot 并不能省略思考。看似直接的操作，在深入分析后也可能包含复杂性，因此请[留意如何为 Copilot 云智能体界定任务范围][cloud-agent-best-practices]。可将它视为 AI结对编程伙伴：分阶段工作、学习、实验并根据结果调整。生成式 AI 的加入不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其如何引导 Copilot。如果已经完成自定义指令动手练习，就已经看到 `.github/copilot-instructions.md` 的效果；如果没有，现在是快速查看的好时机。分配工作给 Copilot 云智能体前，先只读查看存储库已有的指令文件，以便稍后观察其效果。

在存储库的 GitHub Web 界面中打开以下文件；如果已有运行中的 Codespace，也可在那里查看：

- `.github/copilot-instructions.md` — 审查 **Code standards**章节，尤其是 TypeScript 约定和 TSDoc 注释要求。
- `.github/instructions/unit-tests.instructions.md` — 留意作用域指令前置元数据 `applyTo`，它将这些指令限定到 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation`议题分配给云智能体时，应留意生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript约定和注释头；这些内容来自指令文件。本课程稍后会再次说明。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境并运行若干设置脚本，以确保环境状态正常。将任务分配给 Copilot 时也一样，Copilot 的工作方式与软件工程师相似。

云智能体使用 [GitHub Actions][github-actions]搭建工作环境。可以创建[特殊设置工作流][setup-workflow]，将配置放在 `.github/workflows/copilot-setup-steps.yml`中，让智能体开始工作前运行。该工作流可提供所需开发工具和依赖项。本实验室已预先配置该工作流，以保证流程顺畅并支持学习：Copilot 可使用 Node.js、项目依赖项、端到端测试所需的浏览器，以及迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Migrate + seed the local SQLite database
        run: npm run db:setup
```

该文件与其他 GitHub 工作流相似，但有几个关键点：

- 它包含名为 `copilot-setup-steps` 的单个作业。Copilot 开始处理拉取请求前，GitHub Actions 会执行该作业。
- `workflow_dispatch`触发器允许在存储库的 **Actions**标签页中手动运行工作流，有助于验证工作流是否正常运行，而无需等待 Copilot 调用。

## 添加文档

所有人都理解文档的重要性，但多数项目要么信息过期，要么完全缺少文档。这类技术债务往往得不到处理，会降低生产力、增加维护代码库的难度，并让新开发人员更难融入团队。Copilot 擅长创建文档，因此这是分配给 Copilot 云智能体的理想议题。它会在后台生成所需文档，稍后的练习中再由你审查。

1. 在新浏览器标签页中打开 github.com 上的存储库。
2.选择 **Issues** 标签页。
3.选择 **New issue**打开新议题对话框。
4.选择 **Blank issue**创建议题。
5. 将 **Title**设置为 `Code lacks documentation`。
6. 将 **Description**设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7.选择 **Create**创建议题。
8.在右侧选择 **Assign to Copilot**打开分配对话框。

   ![将 Copilot 分配给议题](../../../_images/shared-assign-copilot.png)

9.选择 **Assign**。

在下一节中，Copilot 开始处理议题后，打开新拉取请求并审查；通常标题类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现，请等待片刻后刷新。

## 向游戏详情页添加相关游戏分区

Copilot 云智能体的一大优势是可分担工作：你专注于一组任务时，它可以专注于另一组任务。为设计团队添加相关游戏分区也许不会耗费很长时间，但节省的时间可用于其他工作。现在将任务分配给 Copilot 云智能体！

1. 返回 github.com 上的存储库。
2.选择 **Issues** 标签页。
3.选择 **New issue**打开新议题对话框。
4.选择 **Blank issue**使用空白模板。
5. 将 **Title**设置为 `Show related games on the game details page`。
6. 将 **Description**设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7.选择 **Create**创建议题。
8.在右侧选择 **Assign to Copilot**打开分配对话框。
9.选择 **Assign**。

片刻之后，议题第一个评论可能出现一组 👀，表示 Copilot 正在处理！

![Copilot 使用眼睛表情表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正认真处理第二个请求。Copilot 云智能体的工作方式与软件工程师相似，无需持续监控；任务完成后再审查即可。接下来关注创建和使用自定义智能体。

## 总结与后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。借助云智能体，可以异步分配议题给 Copilot，以处理技术债务、创建新功能或迁移框架。

你探索了以下概念：

- 自定义生成代码的环境。
- 确信操作以安全方式执行。
- 明确界定议题范围的重要性。
- 将议题分配给 Copilot。

云智能体正在后台工作，现在可以关注创建和使用自定义智能体。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用前面已探索的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
