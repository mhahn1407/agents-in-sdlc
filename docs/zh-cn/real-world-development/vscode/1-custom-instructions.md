---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

上下文对于生成式 AI 至关重要。如果任务必须按特定方式完成，或者 Copilot 应了解背景信息，就应确保这些上下文可访问。多种方式可向 Copilot 提供特定上下文，其中包括[指令文件][instruction-files]，用于说明代码生成时应遵循的规范。

在本练习中，你将：

- 探索项目级上下文、编码指南和文档标准如何通过存储库自定义指令及路径作用域指令文件传递给 Copilot。
- 添加与项目代码和团队实践一致的新标准。
- 在复制或修改代码前查看 Copilot 接收到的上下文。

## 场景

Tailspin Toys 的开发实践包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应使用 TSDoc 文档注释为代码添加文档。
- 每个文件顶部应有说明用途的注释块。

通过指令文件，可以确保 Copilot 获取这些实践要求。

## 指令文件

自定义指令提供上下文、偏好和约束，帮助 Copilot 理解项目。常见指令文件有：

- `.github/copilot-instructions.md`：适用于存储库中大多数 Copilot请求的项目级指导。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务的路径作用域指导。

> [!NOTE]
> 在 VS Code 中，指令主要影响 Copilot Chat 的代码生成，不影响基本代码补全或下一步编辑建议。

## 探索指令文件

1. 在 VS Code 中打开 `.github/copilot-instructions.md`。
2. 查看项目说明、技术栈、代码标准和存储库结构。
3. 打开 `.github/instructions`文件夹并浏览其中文件。
4. 打开 `.github/instructions/unit-tests.instructions.md`，留意顶部的 `applyTo`字段以及适用的测试文件范围。
5. 打开 `.github/instructions/drizzle.instructions.md`，查看项目如何把数据层规则拆分为可复用文件，并引用其他指令和示例。

## 添加存储库标准

在 `.github/copilot-instructions.md`中找到 **Code formatting requirements**章节，并添加以下规则：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件。此后 Copilot 在该存储库中生成代码时应遵循这些标准。

## 验证影响

向 Copilot 提出一个小型、明确的修改请求，例如为单个数据访问模块添加文档或测试，并审查差异。确认生成代码是否包含：

- 解释用途和参数的 TSDoc 注释。
- 文件顶部的用途说明。
- 与现有格式和测试约定一致的实现。

如结果不符合指令，应在提示词中明确指出，并迭代直至差异符合要求。

## 总结与资源

你已探索 Copilot 如何使用存储库级和路径作用域指令，并添加了新的文档标准。下一课将使用智能体模式添加筛选功能。

- [Copilot 自定义指令][instruction-files]
- [Awesome Copilot 指令与智能体集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[awesome-copilot]: https://github.com/github/awesome-copilot
