---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト管理、モデル選択、セッション共有、オプションのクラウド委任のスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI には、高度な機能、内部情報、追加設定を操作するスラッシュコマンドが多数あります。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。次に追加の便利なコマンドを確認します。

このレッスンでは、次を行います。

- `/context` と `/compact`で会話コンテキストの管理を確認する
- `/model`で利用可能なモデルを確認する
- `/share`でセッションをエクスポートまたは共有する方法を確認する
- 並列作業、worktree、クラウド エージェントへの委任を確認する

## シナリオ

主要な CLI ワークフローは完了しました。次はコンテキスト管理、モデル切り替え、セッション共有、[Copilot クラウド エージェント][about-cloud-agent]へのオプションの委任を確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキスト ウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動圧縮し、スラッシュコマンドで確認または圧縮できます。

1. Codespaceへ戻り、リポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域によるコンテキスト分割を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話が短い場合は大きく変わらないことがあります。

> [!NOTE]
> コンテキスト ウィンドウが満杯になると、Copilot CLI は自動的に圧縮します。タイミングを選択する場合は `/compact` を使用します。無関係のタスクに切り替える場合は、`/clear` または `/new`で新しい会話を開始します。

## モデルを選択する

モデルごとに得意分野が異なります。Copilot CLI の `/model`で利用可能なモデルを一覧表示し、選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを使用するか、別のモデルを選択します。<kbd>Esc</kbd>キーで一覧を閉じます。

## セッションを共有する

チームで協力して学習を共有すると、AIツールの活用が向上します。`/share`はセッションを Markdown または HTML にエクスポートし、共有可能なリンクを作成するか、GitHub gist を公開できます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ローカルの Markdown エクスポートには `/share file`など目的に合う宛先を選択します。
3. 公開前にエクスポート内容を確認します。プロンプト、回答、プロジェクト詳細が含まれる場合があります。

## オプション:スケールアウトまたは委任

主要ワークショップは完了しました。Copilot CLIには、規模の大きい作業向けのコマンドがあります。

- `/fleet`は独立したサブタスクをサブエージェントへ分割し、並列実行します。
- `/worktree`は別タスク用の隔離された Git worktree を作成します。
- `/delegate`はタスクを Copilot クラウド エージェントへ送信し、非同期に作業させます。

これらは追加の worktree またはリモート作業を作成する可能性があるため任意です。スコープを明確にした新しいタスクから試し、通常のワークフローで結果を確認してください。

## まとめと次のステップ

スラッシュコマンドを使用すると、Copilot CLIの設定、セッション共有、内部動作の確認ができます。次は、[学習内容と次のステップ][next-lesson]を振り返ります。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot クラウド エージェントについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
