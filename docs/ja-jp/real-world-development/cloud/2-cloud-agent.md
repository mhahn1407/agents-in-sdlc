---
title: "演習 2 - GitHub Copilot クラウド エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に取り組めず困っている組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がないためバックログに滞留した機能要望があります。GitHub Copilot クラウド エージェントは、コードの更新や機能追加を自律的に実行します。作業が完了すると、人間の開発者が確認できるドラフト PR を作成します。定型作業を任せられるため、開発者は大きな課題に集中できます。

この演習では次を確認します。

- コード生成環境のカスタマイズ
- 操作を安全に実行する方法
- スコープを明確にした Issue の重要性
- Issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toysには対処すべき技術的負債があります。最初のサイト作成時の担当者がドキュメントを十分に整備していなかったため、ドキュメントはほぼありません。まず、アプリケーション内のすべてのエクスポートされた関数に TSDoc コメントを追加します。

デザイン チームはゲームの検索体験も改善したいと考えています。各ゲームの詳細ページに、同じカテゴリの関連ゲームを表示し、利用者がさらに閲覧できるようにします。現時点では UX を検証できる実装があれば十分です。

この2つは優先度が下がりがちな作業で、Copilot クラウド エージェントへの割り当てに適しています。エージェントが非同期に作業し、開発者がほかの作業に集中しながら、完了後に Copilot の成果を確認できます。

## GitHub Copilot クラウド エージェントの概要

[GitHub Copilot クラウド エージェント][copilot-agents]は、人間の開発者と同様にバックグラウンドで作業できます。[GitHub Issue を Copilot に割り当てる][assign-issue]方法などがあります。割り当てると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境をセットアップしてタスクを開始します。作業中または完了後にセッションを確認できます。提案を確認できる状態になると、プルリクエストで通知されます。

## スコープを明確にすることの重要性

GitHub Copilot にすべてを任せられるわけではありません。単純に見える操作でも詳細を確認すると複雑になることがあります。[Copilot クラウド エージェント向けのタスクスコープ設定][cloud-agent-best-practices]を慎重に行ってください。AI ペア プログラマーとして段階的に作業し、状況に合わせて調整します。

## このリポジトリのカスタム指示

前の演習では、カスタム指示が Copilot をどのように案内するかを確認しました。Copilot クラウド エージェントに作業を割り当てる前に、リポジトリに含まれる指示ファイルを読み取り専用で確認します。

GitHub のリポジトリ ページまたは実行中の codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc コメントの要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターが `**/*.test.ts` ファイルに指示を適用していることを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てるときは、生成された PR に TSDoc コメント、TypeScript の規約、ファイル コメントヘッダーが反映されているか確認してください。

## Copilot クラウド エージェントの開発環境を設定する

コード作成には、特定の環境とセットアップ スクリプトが必要です。Copilot にタスクを割り当てる場合も同様です。

クラウド エージェントは作業環境に [GitHub Actions][github-actions] を使用します。[セットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に環境を構成できます。ワークフローは `.github/workflows/copilot-setup-steps.yml` に設定します。必要な開発ツールと依存関係を利用できます。

演習用に環境はあらかじめ構成されています。Node.js、プロジェクト依存関係、エンドツーエンド テスト用のブラウザー バイナリ、移行およびシード済みの SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

- `copilot-setup-steps` ジョブは、Copilot が PR の作業を開始する前に GitHub Actions で実行します。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動でテストできます。

## ドキュメントを追加する

ドキュメントの重要性は理解されていますが、情報が古いか存在しないプロジェクトは少なくありません。対処されない技術的負債になり、保守性と新規参加者の理解を妨げます。Copilot はドキュメント作成に適しているため、クラウド エージェントに割り当てるのに適した Issue です。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` を設定します。
6. **Description** に次を設定します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。

   ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを開きます。
11. `[WIP]: Code lacks documentation` に似たタイトルの、新しく生成された PR を開きます。
12. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> todo リストが表示されるまで数分かかる場合があります。Copilot は環境を作成し、プロジェクトを分析し、問題への対処方法を決定します。

13. タスクの一覧を確認します。
14. PR タイムラインを確認し、作業開始の更新が表示されるまで待ちます。
15. **View session** ボタンを選択します。

   ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されない場合は、ブラウザー ウィンドウを更新してください。

16. ライブ セッションを確認し、Copilot がコードを調査、計画、実装する流れを確認します。

## ゲーム詳細ページに関連ゲーム セクションを追加する

クラウド エージェントは作業を分割できるため、開発者は別の作業に集中しながらエージェントに機能追加を任せられます。

1. github.com のリポジトリへ戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` を設定します。
6. **Description** に次を設定します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。
9. **Assign** を選択します。

Issue の最初のコメントに目の絵文字（👀）が表示されれば、Copilot が作業を開始しています。

## まとめと次のステップ

このレッスンでは [GitHub Copilot クラウド エージェント][copilot-agents]を確認しました。Issue を割り当てると、技術的負債の解消、新機能の追加、フレームワーク移行の支援などを非同期で実行できます。

次は[カスタムエージェント][next-lesson]を作成して使用します。クラウド エージェントは [MCP サーバー][cloud-agent-mcp]とカスタム指示も利用できます。

## リソース

- [Copilot クラウド エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウド エージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
