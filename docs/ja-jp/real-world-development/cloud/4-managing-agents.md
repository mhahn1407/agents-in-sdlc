---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、Copilot クラウド エージェントにユーザー体験の改善と機能追加を任せました。クラウド エージェントは非同期かつ自律的に動作しますが、タスクの進行状況を監視できることは重要です。

GitHub.com の [エージェント ページ][agents-page]を使うと、オープンなプルリクエストを持つすべてのエージェント タスクを確認できます。実行中のセッションを確認し、追加の案内を提供できます。

このレッスンでは次を行います。

- エージェント ページでクラウド エージェントのタスクを監視する
- 実行中のセッションに追加機能を依頼する

## シナリオ

ハイコントラスト モードの追加を依頼した後、チームはライトモードも追加することにしました。すでにスタイルと切り替え機能を更新しているため、ライトモードも含めるのが自然だと判断しました。

## Copilot クラウド エージェントのタスクを確認する

1. [Copilot エージェント ページ](https://github.com/copilot/agents)へ移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。
3. 実行中のタスクを選択し、リポジトリのチェックアウト、環境作成、MCP サーバーのセットアップなど、Copilot が実行した手順を確認します。

> [!NOTE]
> 表示される手順は Copilot の作業状態と実行方法によって異なります。

4. 右側のプルリクエスト ペインで、変更されたファイルを確認できます。

## クラウド エージェントを誘導する

ハイコントラスト モードのセッションを選択し、ライトモードの切り替えも追加するよう依頼します。

1. ハイコントラスト モードを追加しているセッションを選択します。

   ![Mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで実行中のセッション誘導ダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd>キーを押します。
5. Copilot がプロンプトを認識し、作業フローに反映することを確認します。

## Copilot に作業を任せる

更新されたタスクを Copilot に任せます。送信時点で作業中のステップが完了すると、新しい要件を作業フローに組み込みます。

## まとめと次のステップ

このレッスンでは、GitHub Copilot クラウド エージェントを監視し案内する [エージェント ページ][agents-page]を確認しました。Copilot が作成したプルリクエストを[反復改善][next-lesson]します。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の成果を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
