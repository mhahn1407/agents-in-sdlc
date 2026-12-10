---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文是使用生成式 AI 的关键。如果任务必须按特定方式完成，就应让 Copilot 能访问相应的指导。[指令文件][instruction-files]不仅描述需要生成什么代码，还描述代码应如何组织。筛选功能已经构建完成，现在可以探索 Copilot 使用的指令、添加文档标准并应用于代码。

在本课程中，你将：

- 探索存储库指令和路径作用域指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

## 场景

正如优秀开发团队一样，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是重复代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应说明 `Props` 契约；相关代码变更时，注释应保持同步。
- 保留现有格式和代码检查指导。

通过指令文件，可以确保 Copilot 获取与上述实践一致的正确信息。

## 指令文件

自定义指令允许你向 Copilot 提供上下文和偏好，帮助它更好地理解编码风格和需求。借助该功能，你可以引导 Copilot 给出更相关的建议和代码片段。你可以为整个存储库指定首选编码约定、库和注释类型，也可以为任务级上下文指定特定文件类型的指令。

指令文件分为两类：

- `.github/copilot-instructions.md`：存储库中的单个指令文件，会发送给 Copilot 的**每一次**仓库请求；适合保存大多数请求都需要的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他指令格式及支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的自定义指令文件

启动项目时已经提供了一组指令文件。先浏览现有文件，再进行修改并观察影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，留意项目简介和编码指导。这些指令适用于该存储库中的每次 Copilot 交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。可看到 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置一个 glob，用于确定指令适用哪些文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其指向其他指令文件和现有项目文件的链接。这样可以把大型指令集拆分为较小的可复用文件，并指向 Copilot 生成代码时应参考的示例。

## 更新指令以匹配团队指导

现有文件是良好的起点，但仍有空缺。修改核心的 `copilot-instructions.md`，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到标题为 **Code formatting guidance** 的章节，该章节约位于第 35 行。
2. 将以下内容添加为该章节的最后一项：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

对话开始时，Copilot CLI 会加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，让 Copilot 在保留功能上下文的同时使用新指导。

1. 如果筛选对话仍处于打开状态，输入 `/exit`关闭。
2. 在当前位于 `game-filters-cli` 分支的存储库根目录恢复保存的对话：

   ```bash
   copilot --resume
   ```

   如果出现提示，请选择筛选对话，并确认当前检出的分支是 `game-filters-cli`。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并逐一阅读已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认它们准确说明代码。

## 总结与后续步骤

你探索了 Copilot CLI 如何从指令文件获取上下文，并将一项新标准应用于功能。具体包括：

- 探索存储库指令和路径作用域指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 查看指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保始终运行代码检查和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
