---
title: "演習 3 - Playwright MCPでテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Playwright MCP サーバーを設定し、ブラウザーからフィルタリング機能をテストします。

## MCPとは

Model Context Protocol (MCP) は、AI アプリケーションがツールやデータ ソースへ接続する標準です。Playwright MCP サーバーはブラウザー操作ツールを提供します。

## MCP設定を確認する

リポジトリまたは VS Code 設定に MCP サーバーが登録されているか確認します。利用可能なツール一覧で Playwright が表示されることを確認します。

## Playwright MCP サーバーを追加する

Copilot Chat に Playwright MCP サーバーを追加し、必要な権限を確認します。サーバーを起動し、ブラウザー操作ツールが利用可能になるまで待ちます。

## サーバーを起動して信頼する

MCP サーバーを起動するときは、開発環境で実行するサーバーとツールであることを確認します。信頼を確認してから続行します。

## フィルタリング機能をテストする

1. ブラウザーで Tailspin Toys を開きます。
2. Copilot にフィルタリング機能を確認するよう依頼します。
3. カテゴリまたは出版社を選択し、ゲーム一覧が要件に一致することを確認します。
4. 結果がない場合やフィルターをクリアする場合を含め、主要な操作をテストします。

```plaintext
Use Playwright MCP to open the Tailspin Toys site and test the filtering feature. Verify category and publisher filters, clearing filters, and the empty result state. Report pass/fail evidence.
```

> [!NOTE]
> 外部ツールは作業を変更する前にユーザーの確認を求める場合があります。プロンプトと実行内容を確認してください。

## ブランチをプッシュしてPRを作成する

テストが通過し、ブラウザーで動作を確認したら、変更をコミットしてブランチをプッシュします。GitHubでプルリクエストを作成し、フィルタリングの実装とテスト結果を説明します。

## まとめと次のステップ

MCP サーバーを設定し、Playwrightでフィルタリング機能を確認し、変更をPRでレビューできる状態にしました。次は[カスタムエージェント][next-lesson]を確認します。

## リソース

- [VS Code の MCP サーバー][mcp-vscode]
- [Model Context Protocol][mcp]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-vscode]: https://code.visualstudio.com/docs/copilot/chat/mcp-servers
[mcp]: https://modelcontextprotocol.io/
