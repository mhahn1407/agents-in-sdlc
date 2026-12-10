---
title: "レッスン 2 - 星評価を追加する: クイックウィン"
description: "Copilot CLI を使用してゲームカードに小さな変更を加え、転送されたブラウザーで確認し、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI のインストールと会話を試したところで、プロジェクトへの最初の変更を行います。変更は小さくします。ゲームにはすでにデータとして星評価があり、ゲーム詳細ページでは表示されていますが、ホームページのゲームカードにはまだ表示されていません。エージェントに既存の評価を表示させ、変更を確認し、最初のプルリクエストとしてマージします。

このレッスンでは、次を行います。

- 機能ブランチで Copilot に絞った会話を開始する
- エージェントにプロジェクトへ小さな変更を依頼する
- `/diff`で変更を確認する
- アプリを起動し、転送されたブラウザーで変更を確認する
- 最初のプルリクエストを作成してマージする

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。ただし、ホームページのゲームカードにはタイトル、カテゴリ、出版社、説明しか表示されていません。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。小さく独立した変更なので、最初のセッションに適しています。

## 会話の構成

**会話**は、Copilot CLI でタスクを進める場所です。Copilot appとは異なり、通常の CLI 会話では専用の worktreeを作成せず、ターミナルで現在チェックアウトしているリポジトリと Git ブランチを使用します。保存された会話では後から同じやり取りを再開でき、ファイルとブランチはディスク上の通常の Git 状態として残ります。

会話には次の3要素があります。

- プロンプトとエージェントの回答
- プロジェクト調査とファイル編集時のツール アクティビティ
- `/diff`で確認できる変更

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を始めます。

1. Codespaceへ戻ります。
2. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押します。
3. Copilot が起動していない場合は、次のコマンドを使用します。

   ```bash
   copilot --yolo
   ```

4. `/new`スラッシュコマンドを入力して <kbd>Enter</kbd>キーを押し、新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを調査し、ゲーム詳細の表示に使用するファイルを特定し、必要なコードを作成します。これで Copilot CLI を使って新機能を追加しました。

## 差分を確認する

小さな変更でも、生成 AI の変更はすべてマージ前に確認してください。

1. `/diff`を入力し、変更されたファイルをすべて確認します。
2. 評価が設定されている場合は数値が表示され、`starRating`が `null`の場合は `No rating yet`が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. 確認が完了したら、<kbd>Esc</kbd>キーを押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確定的ではなく確率的に動作するため、実装はワークショップの例と完全に一致しない場合があります。特定の実装ではなく、動作を確認してください。

## 変更を確認する

コードを読むだけで動作すると決めつけないため、Copilot に Web サイトを起動させ、Codespaces が転送するブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321`を利用可能だと通知したら、**Open in Browser**を選択します。
3. ゲームカードに評価が 5 点満点で表示されることを確認します。
4. Copilot にサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成したため、プルリクエスト（PR）を作成して新しいコードをプロジェクトへマージします。

1. デフォルト エージェントに変更をコミットするよう依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create`を入力します。Copilot CLI は既存のコミットをプッシュして PR を作成し、PR URLを表示します。
3. <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら、Copilot CLI が表示した URL を選択して PR を開きます。
4. 変更ファイルとチェックを確認します。
5. 問題がなければ **Merge pull request** を選択し、マージを確認します。
6. Codespaceへ戻り、`/exit`で Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

GitHub Copilot CLI を使用して、最初の変更を公開しました。具体的には次を完了しました。

- 機能ブランチで絞った Copilot の会話を開始した
- エージェントにゲームカードへの小さな変更を依頼した
- `/diff`で変更を確認した
- アプリを起動し、転送されたブラウザーで星評価を確認した
- 最初のプルリクエストを作成してマージした

次は、[フィルタリング Issue から開始し、Plan モードと Autopilot モードを使用][next-lesson]して、より大きな機能を構築します。

## リソース

- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
