---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建一个结合议题要求、quality-checks 技能和 Playwright MCP 的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。现在，将这些能力整合到具有明确 QA 流程的自定义智能体中。

在本课程中，你将：

- 创建用于质量检查的自定义智能体。
- 为智能体提供需求、技能和浏览器验证能力。
- 使用该智能体审查筛选功能。

## 自定义智能体

自定义智能体是存储在 `.github/agents` 中的 Markdown 文件。每个文件通过 YAML 前置元数据定义名称和描述，并通过提示词说明智能体的职责、方法和约束。

## 创建 QA 智能体

1. 在存储库中创建 `.github/agents/qa.md`。
2. 添加自定义智能体所需的 `name` 和 `description`。
3. 说明智能体应：
   - 读取议题及验收标准。
   -运行 `quality-checks` 技能。
   - 使用 Playwright MCP 验证浏览器行为。
   -区分通过项、失败项和需要人工判断的项目。
   - 不自行修改功能，除非明确要求修复。

保持指令具体，避免让智能体自行扩大任务范围。

## 使用 QA 智能体

在 Copilot CLI 中选择新创建的 QA 智能体，并请它审查筛选功能：

```plaintext
Review the filtering feature against its GitHub issue. Run the quality-checks skill, use Playwright MCP to verify the browser behavior, and report requirement coverage, test gaps, failures, and evidence. Do not modify the implementation unless I ask.
```

审查报告中的每项结论，并核对实际测试、浏览器证据和代码差异。若测试确实缺少关键场景，再请求添加测试；若现有证据已充分，不要为了制造测试而新增测试。

## 总结与后续步骤

你已创建并使用一个可复用的 QA 自定义智能体，将需求、技能和浏览器验证整合到一个检查流程中。接下来，将筛选实现、指令、技能更新、QA 结果和测试一起审查并合入：[创建并合并功能 PR][next-lesson]。

[next-lesson]: ../8-create-pull-request/
