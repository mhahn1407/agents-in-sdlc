---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、指示、スキル更新、QA プロファイル、テストをまとめて確認し、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、指示の更新、スキル更新、QA プロファイル、テストを1つのブランチに保存しました。これらをまとめて確認し、プルリクエストを作成します。星評価の PR は手動でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常、機能、指示更新、スキル更新、QA エージェントは別々の PR に分けます。ワークショップでは簡略化のため、フィルタリングと品質ワークフローを1つの会話とブランチにまとめ、この PRに含めています。

このレッスンでは、次を行います。

- Agent Merge とマージ ライフサイクルの自動化を理解する
- 機能変更全体と検証証跡を確認する
- フィルタリング PR を作成する
- レビュー後に Agent Merge を有効化し、PR がマージされたことを確認する

## シナリオ

フィルタリングのワークフロー全体で、Copilot に計画、実装、検証を任せました。Tailspin Toysでは、残りの PR 作業を自動化しながら、マージ承認は開発者が管理したいと考えています。

## Agent Merge の概要

**Agent Merge** は PR をマージするために必要な作業を自動化します。有効にすると、Copilot は失敗した CI チェックの修正、レビュー コメントへの対応、必要に応じたリベースを実行し、リポジトリで許可されている場合は GitHub 自動マージを有効化します。

これまでの演習では **Merge pull request** を自分で選択しました。Agent Merge を有効化する前に変更を確認し、準備が完了していることを判断してください。

## Agent MergeでPRを管理する

すべてのコードを作成したら、まとめて確認し、PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespaceへ戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd>キーを押します。
4. `/pr create` を実行して新しい PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効化します。
6. Copilot が PR の CI を監視します。すべて成功するとマージを実行します。
7. `PR #14 was squash-merged successfully.` に似た Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、マージキュー、リポジトリ設定、権限を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されている場合にレビュー済みのマージを手動で完了します。

## まとめと次のステップ

コード生成、テスト、検証、PR 作成など、開発プロセスの複数の部分を自動化しました。次は、コンテキスト、モデル、セッション共有、オプションのクラウド委任に使用する[その他の Copilot CLI スラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLIでプルリクエストを管理する][manage-prs]
- [Copilot CLIコマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
