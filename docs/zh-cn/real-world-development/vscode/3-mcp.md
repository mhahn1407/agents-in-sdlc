---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你已使用智能体模式构建筛选功能。在打开拉取请求前，应确认它在浏览器中确实可用。无需亲自逐步操作，而是连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器验证功能。

在本练习中，你将：

- 启用或检查 Playwright MCP 服务器。
- 请 Copilot 在浏览器中测试筛选功能。
- 根据浏览器证据修正问题并发布分支。

## 连接 Playwright MCP

1. 在 VS Code 中打开 Copilot Chat。
2. 选择或配置 Playwright MCP 服务器。
3. 确信服务器已显示为已连接，并且 Copilot 能访问浏览器工具。

如环境要求授权或安装浏览器，请按照提示完成必要设置。

## 启动应用

请 Copilot 启动应用并保留开发服务器：

```plaintext
Start the app and leave the development server running so I can test the filtering feature.
```

当端口 `4321`可用时，在 VS Code 中打开转发的浏览器。

## 使用 Playwright 验证

请 Copilot 使用 Playwright 测试主要场景：

```plaintext
Use Playwright to test category filtering, publisher filtering, combined filters, reset behavior, and empty results. Report each result and stop to ask before changing code.
```

审查浏览器操作和截图或文本证据，并核对实际界面。Copilot 检查失败时，请请求修复并重新运行测试。

## 发布分支并打开 PR

验证通过后：

1. 在 Source Control中审查差异并提交筛选实现。
2. 发布分支。
3. 打开拉取请求，并在 PR 中确认检查已通过。

不要合并前仍存在未解决失败的分支。

## 总结与资源

你已连接 Playwright MCP，并让 Copilot 使用真实浏览器验证筛选功能。下一课将审查并使用无障碍自定义智能体。

- [Playwright MCP][playwright-mcp]
- [VS Code 中的 Copilot Chat][copilot-chat]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[playwright-mcp]: https://github.com/microsoft/playwright-mcp
[copilot-chat]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
