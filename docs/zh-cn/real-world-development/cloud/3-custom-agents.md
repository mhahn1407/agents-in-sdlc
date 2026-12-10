---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可以为开发工作流中的特定任务或领域创建专用 AI 助手。通过在存储库的 `.github/agents` 文件夹中使用 Markdown 文件定义智能体，你可以提供聚焦指令、最佳实践、编码模式和领域知识，使 Copilot 更有效地执行特定类型的工作。团队可以把专业知识固化为可复用智能体：例如，一个无障碍智能体可强制遵循 [WCAG][wcag]要求，一个安全智能体可遵循安全编码实践，一个测试智能体可保持一致的测试模式。

自定义智能体由项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可放在全局目录 `~/.copilot/agents` 中。每个文件至少包含 `name` 和 `description` 的 YAML 前置元数据，后接定义智能体行为、专长和指令的 Markdown 提示词。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有一定重叠：两者主要通过 Markdown 文件定义，也都告诉 AI 如何执行操作。最简洁的区分是：**自定义智能体是执行者**，**技能是工具**。

自定义智能体拥有自己的上下文窗口，可在工作时编排技能或其他智能体。本实验室中的无障碍自定义智能体会根据无障碍指南审查并更新网站；它在工作中可以调用拉取请求工作流技能或用于运行和管理测试的技能。

> [!NOTE]
> 编写自定义智能体没有唯一正确的方式。与其他 AI 功能一样，应通过测试和迭代找到适合环境与场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

在本课中，你将探索：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保所有用户都能访问众筹平台，无论视力能力或偏好如何。最近的反馈表明，一些用户觉得当前深色主题的文字与背景对比度不足，难以阅读。为解决这一无障碍问题，设计团队要求实现可由用户切换的高对比度模式。

由于无障碍支持至关重要，应尽快完成实现。下面使用自定义智能体生成该功能。

## 审查无障碍自定义智能体

此存储库已包含一个无障碍自定义智能体。下面审查其内容，以了解它将如何引导 Copilot。

返回 Codespace，然后审查无障碍自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 查看包含 `name` 和 `description`字段的 YAML 前置元数据。

> [!CAUTION]
> 自定义智能体必须包含带有 `name` 和 `description`的前置元数据。

3. 接着浏览并审查后续章节，了解智能体将如何：
   - 为无障碍网站生成代码时履行核心职责。
   - 遵循无障碍最佳实践。
   - 使用 HTML、CSS 和 JavaScript 示例。
   -列出常见陷阱和错误。

## 创建并分配议题

任务控制中心是管理环境中所有智能体的中央位置。你可以将任务分配给 Copilot 云智能体、监控任务，甚至重定向任务并提供更多指导。下面先分配一个创建高对比度模式的任务。

1. 打开存储库。
2.选择 **Issues** 标签页。
3.选择 **New issue**打开新议题对话框。
4.选择 **Blank issue**创建议题。
5. 将 **Title**设置为 `Add high contrast mode to website`。
6. 将 **Description**设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7.选择 **Create**创建议题。
8.在右侧选择 **Assign to Copilot**打开分配对话框。
9. 从智能体列表中选择 **Accessibility agent**。

   ![云智能体分配界面，其中突出显示自定义智能体和 Accessibility](../../../_images/ex5-select-custom-agent.png)

10.选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结与后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域的专用 AI 助手。借助自定义智能体，可以将团队专业知识和标准固化为可复用智能体，从而让 Copilot 更有效地执行特定类型的工作。

你探索了以下概念：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

Copilot 正在实现高对比度模式，现在可以关注从任务控制中心[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织准备使用自定义智能体][org-custom-agents]
- [为企业准备使用自定义智能体][enterprise-custom-agents]

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
