---
title: "演習 6 - Playwright MCP で機能を検証する"
authors:
  - geektrainer
lastUpdated: 2026-07-20
---

Playwright MCP を使用して、Copilot CLI にブラウザーを操作させ、実装を検証します。

## シナリオ

フィルタリング機能などの変更がブラウザー上で正しく動作するか確認します。MCP サーバーを介してブラウザー操作とテストを実行します。

## Model Context Protocol (MCP) とは

MCP は AI アプリケーションがツールやデータ ソースへ安全に接続するための標準です。Playwright MCP サーバーは、ブラウザー操作やアクセシビリティ確認などのツールを提供します。

## Playwright MCP サーバーを追加する

リポジトリまたは CLI 設定で Playwright MCP サーバーを登録し、Copilot CLI にツールが表示されることを確認します。

> [!NOTE]
> 外部ツールを実行する前に、要求された権限とアクセス範囲を確認してください。

## Copilot に Playwright で機能を確認させる

対象ページ、操作手順、期待する結果を Copilot に伝えます。ブラウザーでページを開き、フィルターやナビゲーションを実行し、スクリーンショットまたはテスト結果を確認します。

## まとめと次のステップ

MCP を通じてブラウザー検証を実行し、機能の動作を確認しました。次は QA エージェントを作成します。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
