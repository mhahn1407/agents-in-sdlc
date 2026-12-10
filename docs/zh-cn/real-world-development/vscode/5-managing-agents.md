---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

使用智能体模式时，Copilot 会自主探索代码库、提出修改、编辑文件并运行命令。由于工作在本机实时发生，VS Code 中的 Copilot Chat 会逐项显示工具调用和文件编辑。你可以在编辑器中审查差异，接受或拒绝独立更改，并通过后续提示继续引导工作。

## 监控会话

无障碍智能体工作时，留意：

- 它读取了哪些文件。
- 它计划修改哪些组件和样式。
- 它运行了哪些测试或检查。
- 是否出现需要输入或批准的步骤。
-最终差异是否符合议题。

如果智能体卡住或偏离目标，可发送简短后续提示明确指出需要修正或停止的内容。

## 引导扩展工作

在高对比度模式实现后，团队可能希望同时支持浅色模式。向正在工作的智能体发送以下请求：

```plaintext
Add a light mode alongside the high contrast mode. Provide a switch for users to select their desired display mode. Preserve the user's selection in local storage and keep keyboard and screen-reader behavior accessible.
```

审查智能体对提示的响应，并确认：

- 浅色和高对比度模式都实现了。
- 切换组件可通过键盘操作。
- 用户偏好持久保存。
- 现有页面及测试仍然正常。

不要只接受最终摘要，应审查差异和实际验证证据。

## 完成工作

确认实现及测试通过后，提交变更并继续发布拉取请求。若发现遗漏，可继续发送后续提示，直至结果可审查且符合验收标准。

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
