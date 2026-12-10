---
title: "第 8 课 - 创建并合并功能 PR"
description: "共同审查筛选功能、指令、技能更新、QA 配置和测试，然后创建拉取请求并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试都保存在同一个分支上。现在可以一起审查并打开拉取请求。星级评分的拉取请求由你亲自合并；本次将允许 **Agent Merge** 管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 智能体拆分到多个 PR 中。为简化研讨会，本课程在同一对话和分支中完成完整的筛选与质量工作流，所有工作都进入此拉取请求。

## 审查完整变更

在创建 PR 前，逐项检查：

- 筛选逻辑符合议题。
- 指令更新已应用到相关代码。
- `quality-checks` 技能生成的报告符合预期。
- QA 智能体的结论有测试或浏览器证据支持。
- 新增测试覆盖真正的行为空缺。

可使用 `/diff` 查看完整差异，并让 Copilot 修复审查发现的问题。

## 创建拉取请求

确认所有检查通过后，请 Copilot 创建 PR：

```plaintext
Create a pull request for the filtering and quality workflow. Summarize the feature, instruction updates, skill changes, QA profile, tests, and browser verification. Do not merge it.
```

在 GitHub 中审查 PR 标题、描述、更改文件和检查结果。

## 使用 Agent Merge

如需让 **Agent Merge** 管理合并流程，请选择相应选项并确认合并条件。Agent Merge 可处理 rebase、审查反馈、持续集成问题及合并操作；你仍应审查最终结果和必要批准。

合并前确认：

- 必需检查已通过。
- 没有未解决的审查意见。
- 分支包含预期提交且没有意外修改。
- 部署或审批要求已满足。

合并完成后，更新本地 `main`：

```bash
git checkout main
git pull
```

## 总结与后续步骤

你已共同审查筛选功能及配套自定义设置，创建拉取请求，并使用 Agent Merge 完成合并。接下来，探索用于管理上下文、模型和会话的斜杠命令：[GitHub Copilot CLI 实用工具][next-lesson]。

[next-lesson]: ../9-cli-power-tools/
