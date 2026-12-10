---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]可为特定任务或开发工作流领域创建专用 AI 助手。通过在 `.github/agents`文件夹中使用 Markdown 文件定义智能体，可以提供聚焦指令、最佳实践、编码模式和领域知识，使智能体更有效地执行特定工作。

自定义智能体由项目 `.github/agents`中的 Markdown 文件定义，也可放在全局目录 `~/.copilot/agents`中。每个文件至少包含 `name` 和 `description`的 YAML 前置元数据，后接定义行为、专长和指令的提示词。

## 无障碍场景

Tailspin Toys 致力于确保所有用户都能使用平台。设计团队希望添加高对比度模式，并让用户在浏览器中保存偏好。你将使用已包含的无障碍自定义智能体实现该功能。

1. 打开 `.github/agents/accessibility.md`。
2. 查看 `name`、`description`和智能体职责。
3. 留意它如何规定无障碍检查、编码模式和常见陷阱。

> [!CAUTION]
> 自定义智能体文件必须包含有效的 `name` 和 `description`前置元数据。

## 创建议题

在 GitHub存储库中创建议题，标题设为：

```text
Add high contrast mode to website
```

描述可写为：

```plaintext
We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
```

## 使用自定义智能体

在 Copilot Chat 的智能体选择器中选择 **Accessibility agent**，并将议题交给智能体处理。提示智能体：

- 实现切换界面和高对比度样式。
- 保持现有深色和浅色外观的可读性。
- 使用本地存储保存用户偏好。
-添加或更新必要测试。
- 遵循 WCAG 和项目无障碍约定。

审查智能体提出的差异，确认切换、键盘导航、对比度、ARIA 属性和本地存储行为符合要求。

## 总结与资源

你已审查自定义智能体，并使用它处理无障碍任务。下一课将监控和引导智能体会话。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
