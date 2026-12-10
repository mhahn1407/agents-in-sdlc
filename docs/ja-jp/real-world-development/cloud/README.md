---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot クラウド エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[**GitHub Copilot クラウド エージェント**](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent) を使用すると、GitHub Copilot がクラウドで非同期に作業できます。GitHub で作業を割り当てると、クラウド エージェントがバックグラウンドでリポジトリを調査し、変更を行ってプルリクエストを作成します。

この演習では、クラウド エージェントが従うカスタム指示を追加し、GitHub Issue を割り当てて実装を依頼します。カスタムエージェントでアプローチを調整し、エージェントダッシュボードでセッションを監視および制御し、プルリクエストを確認して作業を反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. カスタム指示][ex1] | コンテキスト | クラウド エージェントが従うカスタム指示を追加する |
| [2. クラウド エージェント][ex2] | 非同期エージェント | Copilot クラウド エージェントに Issue を割り当てる |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視して制御する |
| [5.反復][ex5] | 確認 | プルリクエストを確認し、Copilot の作業を反復改善する |

## 前提条件

- [ ] アクティブな **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを持つ GitHub アカウント
- [ ] 自分のアカウントまたは組織で Copilot クラウド エージェントを有効化済み

> [!TIP]
> 有料プランを利用していませんか？認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランにはエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれるため、すべての演習を完了できます。

> [!NOTE]
> クラウド エージェントは Copilot Free を除くすべてのプランで利用できます。Business または Enterprise の場合は、管理者が組織で有効化する必要があります。

> [!NOTE]
> このワークショップでは MCP は扱いません。Copilotで MCP サーバーを使用する方法は、[CLI ワークショップ](../cli/)または [VS Code ワークショップ](../vscode/)を参照してください。

## 開始する

**[演習 0: 前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[callout-student-plan-education]: https://github.com/education/students
