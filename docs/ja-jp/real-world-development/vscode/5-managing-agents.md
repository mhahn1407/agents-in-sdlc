---
title: "演習 5 - エージェントを管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

エージェント セッションの進行状況を監視し、フィードバックを使って作業範囲を調整します。

## シナリオ

ハイコントラスト モードに加え、ライトモードも追加するよう依頼します。作業中のエージェント セッションに追加要件を渡します。

## Copilot の進行状況を監視する

Copilot Chat またはエージェント セッション画面で作業の状態を確認します。

- 調査対象のファイル
- 実行中のコマンド
- 作成された変更
- テストと検証結果

## ライトモードの追加を指示する

セッションが作業中の場合、次のプロンプトで追加要件を送ります。

```plaintext
While implementing the high contrast mode, also add a light mode. Add a switch that lets users select their preferred display mode and persist it.
```

Copilot が現在のステップを完了し、新しい要件を作業に組み込むまで確認します。

## 作業セットを確認する

エージェントが提案した変更を確認し、次をテストします。

- ハイコントラスト モード
- ライトモード
- local storageへの設定保存
- キーボード操作
- ページ再読み込み後の設定保持

問題がある場合は具体的な修正内容を指示し、再テストします。

## まとめと次のステップ

エージェント セッションを監視し、実行中に追加要件を提供し、生成された変更を確認しました。次は反復改善を続けます。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
