---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

カスタムエージェントは、特定のタスクや分野に合わせた専門的な Copilot アシスタントです。リポジトリの `.github/agents` フォルダーに Markdown プロファイルとして定義します。

カスタムエージェントとエージェント スキルは補完関係にあります。カスタムエージェントは作業を調整する専門家、スキルは反復可能な操作を提供するツールとして捉えると分かりやすいです。

## シナリオ

Tailspin Toys はアクセシビリティを重視しており、ハイコントラスト モードを追加します。アクセシビリティ専門のカスタムエージェントを確認し、Copilot に使用させます。

## アクセシビリティ カスタムエージェントを確認する

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を持つ YAML フロントマターを確認します。
3. コード生成、アクセシビリティのベストプラクティス、HTML/CSS/JavaScript の例、よくある落とし穴を確認します。

## カスタムエージェントを使用する

Copilot Chatでカスタムエージェントを選択し、ハイコントラスト モードの要件を伝えます。

```plaintext
Implement a high contrast mode for the Tailspin Toys website. Add a toggle, persist the setting in browser local storage, follow accessibility best practices, and add tests.
```

変更をレビューし、ブラウザーでモード切り替えとキーボード操作を確認します。

## まとめと次のステップ

カスタムエージェントが専門知識と制約を再利用可能な形で Copilot に提供する仕組みを確認しました。次はセッションを監視し、追加の指示を渡します。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
