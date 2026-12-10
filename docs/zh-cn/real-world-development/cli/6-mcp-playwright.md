---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分。应用还需要处理数据、连接外部服务，并为 Copilot 提供更多自动化能力。MCP 服务器可让 Copilot 使用 CLI 内置功能之外的工具和服务。

在本课程中，你将：

- 在 Copilot CLI 中检查现有 MCP 配置。
- 启动应用并连接 Playwright MCP。
- 在浏览器中验证筛选行为。

## MCP 服务器

**模型上下文协议（MCP）**允许 Copilot 连接外部工具和服务。Playwright MCP 服务器可让智能体操作真实浏览器、导航页面并检查界面。

## 检查 MCP 状态

1. 返回筛选功能所在的 Copilot CLI 会话。
2. 输入 `/mcp`并查看已配置服务器及其状态。
3. 确信 Playwright 服务器可用；如果未列出，请按照项目提供的说明配置它。

## 启动应用

请 Copilot 启动应用并将端口转发到浏览器：

```plaintext
Start the app and leave the development server running so I can inspect the filtering feature.
```

当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。

## 使用 Playwright MCP 验证

请 Copilot 使用浏览器工具验证筛选功能：

```plaintext
Use Playwright MCP to verify category and publisher filtering, combinations of filters, reset behavior, and empty results. Report exactly what passed and failed, with screenshots or observations where useful.
```

审查智能体的操作和证据，不要只依赖摘要。确认类别筛选、发行商筛选、组合筛选、重置和空结果状态都符合议题及之前的决策。

## 总结与后续步骤

你已通过 MCP 将浏览器工具连接到 Copilot，并使用真实浏览器验证筛选功能。接下来，将质量检查技能与 MCP 验证结合到专用的 QA 自定义智能体中：[创建并使用 QA 智能体][next-lesson]。

[next-lesson]: ../7-qa-agent/
