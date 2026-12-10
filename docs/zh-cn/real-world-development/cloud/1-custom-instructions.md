---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

上下文对于生成式 AI 至关重要。如果任务必须按特定方式完成，或者 Copilot 应了解背景信息，就应确保这些上下文可供访问。[指令文件][instruction-files]用于提供此类指导，让 Copilot 不仅理解要做什么，也理解应如何完成。

在本练习中，你将：

- 探索项目级上下文、编码指南和文档标准如何通过存储库自定义指令及路径作用域指令文件传递给 Copilot。
- 将新的存储库级标准添加到 `.github/copilot-instructions.md`。

> [!NOTE]
> 与 VS Code 和 CLI 路径不同，这里不会运行对比式的“修改前/修改后”提示词。Copilot 云智能体在 GitHub 议题上异步工作，难以实时并排展示影响。稍后审查云智能体创建的拉取请求时，你会看到指令文件的影响。

## 指令文件

### 场景

作为优秀的开发团队，Tailspin Toys 为开发实践制定了一套指南和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加注释块，说明该文件的用途。

通过指令文件，可以确保 Copilot 获取与上述实践一致的信息。

### 自定义指令

自定义指令允许你向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。借助该功能，你可以指定首选编码约定、库以及希望包含的注释类型。指令可以作用于整个存储库，也可以针对任务级上下文作用于特定文件类型。

指令文件分为两类：

- `.github/copilot-instructions.md`：存储库使用的单个指令文件，会发送给该存储库的**每一个**请求。该文件应包含项目级信息，例如技术栈、正在构建的内容、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型创建的指令文件，可为 TypeScript、Astro 等语言或创建 UI 组件、新单元测试等任务提供指南。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令以及带有 `applyTo` 前置元数据的 `*.instructions.md` 文件。
>
> 此外，Copilot [支持使用其他标准的指令文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md`。

### 管理指令文件的最佳实践

本研讨会范围之外不展开完整的指令文件编写讨论。示例项目中的文件提供了一种代表性做法。总体而言：

- 将 `copilot-instructions.md` 聚焦于项目级指导，例如正在构建的内容、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（单元测试、Astro 组件、数据层）或特定任务提供指令。
- 使用自然语言，保持指导清晰，并提供代码应采用或不应采用何种形式的示例。

创建指令文件没有唯一方式，使用 AI 也没有唯一方式。通过实验可以找到最适合项目的方案。

> [!TIP]
> 使用 GitHub Copilot 的项目应包含完善的指令文件集合。浏览本项目时，你会看到面向 [UI 更新][ui-instructions]、[Astro][astro-instructions]等多种任务的文件。
>
> Copilot 也可帮助生成指令文件。不同工作界面略有差异，例如 VS Code 中是 **Configure Chat → Generate Agent Instructions**，Copilot CLI 中是 `/init`；相关课程会在适用位置说明。
>
> 是否需要模板或起点？可浏览 [awesome-copilot][awesome-copilot]，其中包含大量指令文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

花一点时间阅读此存储库附带的指令文件：包含一个核心 `copilot-instructions.md`，以及面向各种任务的 `*.instructions.md` 文件。在编辑器或 GitHub Web 界面中打开它们。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简要说明以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等章节。在 **Code standards** 下查看嵌套的 **GitHub Actions Workflows** 指导；这些要求适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并浏览，其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段：它以相对于存储库根目录的 glob 决定指令适用哪些文件。例如，所有匹配 `**/*.test.ts` 的 TypeScript 测试文件都会匹配。
5. 查看为本项目创建单元测试所用的专门指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。留意其指向其他指令文件（如 `unit-tests.instructions.md`）及项目现有文件的链接。这样可以把大型指令集拆分为较小的可复用文件，并指向 Copilot 生成代码时应参考的示例（其中路径相对于指令文件，而不是存储库根目录）。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 已记录项目编码标准，但尚未要求代码内文档。下一步你将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的存储库标准

接下来只需在此编辑一次：添加一项项目级规则，要求文档以 TSDoc 注释和文件级注释头留在代码中。稍后你分配议题时，云智能体会读取该规则。

编辑前，先创建工作分支（云智能体会从议题指定的分支读取指令，但仍应整齐提交修改）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

正如前面所强调，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。下面确保存储库编码标准被清楚记录，以改善代码建议。

1.重新打开 `.github/copilot-instructions.md`。
2. 找到约第 27 行附近的 **Code formatting requirements**章节。留意它如何记录项目编码标准，但尚无代码内文档规则——这就是之前生成的帮助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与前一课相同，指令文件既可在存储库级别（`.github/copilot-instructions.md`）用于全局指导，也可使用 `*.instructions.md` 文件针对特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级标准，适合放在存储库级文件中。

## 提交、推送并合并指令更新

云智能体从议题指定的分支读取指令文件。下一练习将议题分配给 Copilot 时，Copilot 会从 `main` 创建分支，因此指令更改必须先进入 `main`。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。下一练习分配议题时，云智能体便会读取这些指令。

> [!TIP]
> 如果只想在本研讨会中直接使用 `main`，可跳过分支并直接提交到 `main`。保留分支步骤是为了让研讨会更贴近真实项目中的处理方式。

## 总结与后续步骤

你探索了 Copilot 如何从项目指令文件获取上下文，并在 `.github/copilot-instructions.md`中新增了存储库级标准。后续云智能体生成的拉取请求将体现该标准。

下一步，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
