---
title: "レッスン 7 - QA エージェントを作成して使用する"
description: "Issue の要件、quality-checks スキル、Playwright MCP を組み合わせる QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルで自動チェックを実行し、Playwright MCPでブラウザーのフィルタリング体験を確認しました。次は、明確に定義された QA プロセスを持つカスタムエージェントにこれらの機能をまとめます。

このレッスンでは、次を行います。

- カスタムエージェントが指示、スキル、MCPツールをどのように組み合わせるかを確認する
- 再利用可能な品質保証プロファイルを作成し、内容を確認する
- QA エージェントを選択し、フィルタリング Issue の要件に照らして結果を確認する

## シナリオ

Tailspin Toysでは、プルリクエストを作成する前に要件、コード品質、自動チェック、テストカバレッジ、ブラウザー上の動作を一貫して確認したいと考えています。カスタムエージェントは QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは Markdown プロファイルで定義する Copilot の専門的な役割です。プロファイルには目的、指示、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLIで選択します。

リポジトリの指示はチームの標準を定義し、`quality-checks` スキルは反復可能なチェックをまとめ、Playwright MCP はブラウザー操作ツールを提供します。QA プロファイルは、これらの機能を要件評価とレポート作成にどのように使用するかを Copilot に指示します。

## QA プロファイルを作成する

機能の PR を作成する前に、再利用可能な QA プロファイルを作成します。プロファイルには実行するチェックと守るべき境界を定義します。

1. Codespaceへ戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. デフォルト エージェントに次のプロンプトを送信します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

エージェントを使用する前に、意図した QA ワークフローと境界が設定されていることを確認します。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターを確認します。`description` は必須です。`name` は省略可能ですが、表示名として設定すると分かりやすくなります。
3. プロファイルの指示で、要件を起点にリポジトリの指示へ従い、`quality-checks` スキルと Playwright MCP を使用することを確認します。
4. 根拠付きで結果を報告し、実装コードの変更前に確認し、コミットや PR を作成しないことを確認します。
5. 責務または境界が不足している場合は、続行前にデフォルト エージェントへ修正を依頼します。

## Issue に対して QA を実行する

会話開始時に Copilot CLI がプロジェクト エージェントを読み込みます。プロファイル作成後に同じフィルタリングの会話を再開し、QA を選択します。

1. 次のプロンプトを送信します。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後は利用可能なエージェントの一覧に表示されない場合があります。その場合もエージェントは存在し、上記のコマンドで有効化できます。

2. QA エージェントに機能を確認させます。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントの作業が完了したら、提供されたレポートを確認します。

## まとめと次のステップ

ワークフローに再利用可能な専門エージェントを追加し、その成果を確認しました。次は[フィルタリング、カスタマイズ、QA の成果を機能 PR にまとめ、Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用カスタムエージェントを作成する][create-agents]
- [カスタムエージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
