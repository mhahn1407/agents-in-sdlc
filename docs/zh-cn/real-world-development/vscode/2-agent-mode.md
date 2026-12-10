---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也涉及多个文件，并需要运行测试、调试和修复遗漏项等操作。Copilot 智能体模式可以让工作更加自主：它像开发人员一样探索现有项目结构，执行必要更新，运行测试并修复发现的问题。

> [!NOTE]
> Copilot 是概率性工具，实际修改可能与示例不同。应审查行为和实现，而不是期待完全相同的代码。

## 场景

Tailspin Toys 的目录正在增长，用户需要按类别和发行商筛选游戏。你将从已有的 GitHub议题开始，使用 Copilot Chat 智能体模式实现筛选功能。

## 准备分支

1. 返回 Codespace。
2. 打开集成终端并更新 `main`：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-vscode
   ```

3. 在 VS Code 中打开 Copilot Chat。
4. 确信会话处于智能体模式，而不是普通聊天模式。

## 规划并实现

向 Copilot 提供议题和清晰目标。例如：

```plaintext
Implement the issue for filtering games by category and publisher. First inspect the existing project structure and explain the files you expect to change. Then implement the feature across the UI and data layer, add tests, run the relevant checks, and report the result.
```

Copilot 会探索项目、定位相关组件和数据访问代码，然后提出或直接应用修改。智能体可能需要读取多个文件、运行命令并迭代修复失败。

审查智能体执行的每个步骤。接受合理修改时，应逐项检查差异，而不是一次性接受全部内容。

## 验证实现

实现完成后，审查以下内容：

- 类别筛选是否只显示匹配类别的游戏。
- 发行商筛选是否只显示匹配发行商的游戏。
- 类别和发行商组合筛选是否按预期组合。
- 重置筛选时是否恢复完整目录。
- 没有匹配结果时是否显示空状态。
- 新测试是否覆盖主要行为。

运行项目检查，并请 Copilot 修复失败项：

```plaintext
Run the project's relevant tests and checks. Fix failures caused by this implementation and summarize what passed.
```

审查结果中的真实命令和输出，不要只依赖摘要。

## 在浏览器中检查

启动应用并打开集成浏览器或 VS Code转发的端口：

```plaintext
Start the app and leave the development server running so I can inspect the filtering feature.
```

确认端口可用后，选择 **Open in Browser**，逐项尝试筛选、组合筛选、重置和空结果。

## 总结与后续步骤

你已使用 Copilot 智能体模式跨 UI、数据层和测试协调实现筛选功能，并在浏览器中验证结果。下一课将连接 Playwright MCP，在真实浏览器中进一步自动验证。

| [← 上一课：自定义指令][previous-lesson] | [下一课：使用 Playwright MCP 测试功能 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
