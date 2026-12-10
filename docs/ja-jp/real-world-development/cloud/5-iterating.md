---
title: "演習 5: GitHub Copilot の成果を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業を確認する

このラボでは、ユーザー体験の改善と機能追加を中心に複数のタスクで GitHub Copilot を活用しました。ドキュメント、関連ゲーム機能、ハイコントラスト モードとライトモードを追加しました。コード変更を確認し、必要に応じてフィードバックを送ります。

## セキュリティと GitHub Copilot クラウド エージェント

クラウド エージェントは監督なしで非同期に作業するため、安全性を確保する制約があります。

- リポジトリへの読み取り権限と、エージェントが使用するブランチへの書き込み権限のみを持ちます。
- GitHub Actions 内の個別の一時的な環境で実行します。
- GitHub Actions ワークフローの実行には人間の承認が必要です。
- MCP サーバーを含む外部リソースへのアクセスは既定で制限されています。

## 生成されたドキュメントを確認する

1. リポジトリへ戻ります。
2. **Pull Requests** を選択します。
3. `Add missing documentation` に似たタイトルの PR を開きます。
4. **Files changed** タブで変更を確認します。
5. 新しく追加された TSDoc コメント、TypeScript の規約、ファイルヘッダーを確認します。

> [!NOTE]
> Copilot が作業中の場合は、PR に **[WIP]** が表示されます。完了するまで数分待ちます。

6. 問題がない場合は、**Conversation** タブへ戻り、承認待ちのワークフローを確認します。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![承認してワークフローを実行する](../../../_images/shared-approve-workflows.png)

## GitHub Copilot に変更を依頼する

PR コメントまたはコードのインラインコメントで `@copilot` をメンションし、変更を依頼できます。

- 各コード ファイルの先頭に目的を説明するコメントヘッダーを追加する
- TypeScript ファイルと Astro ファイルに TSDoc コメントを追加する
- Astro アプリの構造を説明する README を作成する

変更が完了したら、新しいコミットを確認し、**Files changed** タブで差分を確認します。ドラフト PR をレビュー可能な状態へ変更し、問題がなければ main ブランチへマージできます。

## 関連ゲーム機能を確認する

ゲーム詳細ページに関連ゲームを表示する PR を確認します。

1. リポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. `Show related games on the game details page` に似たタイトルの PR を開きます。
4. **Files changed** タブで生成されたコードを確認します。
5. 必要なら codespace の PR ブランチへ切り替え、機能を手動でテストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

## アクセシビリティ機能を確認する

カスタムアクセシビリティ エージェントが実装したハイコントラスト モードとライトモードを確認します。

1. リポジトリへ戻ります。
2. **Pull Requests** タブを選択します。
3. `Add high contrast mode to website` に似たタイトルの PR を開きます。
4. 次を確認します。
   - モード切り替え UI
   - ユーザー設定を保存する local storage
   - ハイコントラスト モードとライトモードの CSS
   - ARIA ラベルやキーボード ナビゲーション
   - モード切り替えを管理する JavaScript または TypeScript

> [!NOTE]
> アクセシビリティ上の懸念がある場合は、`@copilot` をメンションして更新を依頼できます。

## オプションの演習:委任を継続する

クラウド エージェントに実際のバックログ項目を任せ、ほかの作業に集中できます。候補は次のとおりです。

- ゲーム詳細ページに支援者関心登録フォームを作成する
- ゲーム一覧ページにページネーションを実装する
- データ アクセスヘルパーに入力検証とエラー処理を追加する

## まとめ

クラウド エージェント ワークショップで次の作業を完了しました。

- カスタム指示ファイルを確認し、クラウド エージェントの成果への影響を確認しました。
- Issue を Copilot クラウド エージェントに割り当て、非同期に作業させました。
- アクセシビリティ カスタムエージェントを作成して使用し、ハイコントラスト モードとライトモードを追加しました。
- エージェント ページでセッションを監視し、作業中に追加の指示を渡しました。
- プルリクエストを確認し、フィードバックを繰り返しながら改善しました。

## まとめと次のステップ

クラウド エージェント ワークショップは完了です。ほかのワークショップと組み合わせると学習範囲を広げられます。

- **[VS Code ワークショップ](../../vscode/)** - IDE で Copilot Chat エージェント モードと MCP 統合を確認します。
- **[CLI ワークショップ](../../cli/)** - Plan モード、Autopilot モード、スキル、QA エージェント、Playwright MCP、Agent Merge を使用します。

独自のリポジトリでは、リファクタリングやテスト カバレッジの Issue をクラウド エージェントに割り当ててみてください。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウド エージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウド エージェントのファイアウォール設定][agent-firewall]

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
