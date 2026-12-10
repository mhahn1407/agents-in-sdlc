---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2つのプルリクエスト、再利用可能なカスタマイズ、関連リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使用して、Tailspin Toys の一連のワークフローを完了しました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認してフィルタリング Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認し、最初の PR を手動でマージしました。
- フィルタリング Issue から開始し、Plan モードで計画し、Autopilot モードで実装し、Interactive モードで確認しました。
- カスタム指示を使用し、既存の `quality-checks` スキルをカスタマイズしてユニット テスト、lint、型チェックを実行しました。
- Playwright MCP サーバーを追加し、実ブラウザーでフィルタリングを確認しました。
- QA カスタムエージェントを作成して選択し、要件、カバレッジ、スキル結果、ブラウザー証跡を評価しました。
- フィルタリングの変更全体を確認し、フィルタリング PR に Agent Merge を承認しました。
- コンテキスト、モデル、共有、オプションのクラウド委任のスラッシュコマンドを確認しました。

## 作成した成果

ワークショップには、更新した `main` から作成した2つのブランチに対応する PR マイルストーンがあります。

1. **星評価:** ゲームカードに既存の `starRating` と明示的な未評価状態を表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、指示を更新して適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを含めます。

## 検証の種類

自動テスト、ブラウザーでの手動確認、MCP経由の Copilot のブラウザー確認を組み合わせました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は要件とテストカバレッジを確認した結果をまとめました。

テストは実際の不足を埋める必要があります。新しいテストを追加せずに正しい QA 結果を得られる場合もあります。マージ承認前にコードと証跡を確認し、変更後に影響する証跡を更新します。

## ベストプラクティス

Copilot に与えるコンテキストとツールは成果を左右します。指示、スキル、QA プロファイル、MCP サーバーをチームのニーズに合わせて再利用し、必要に応じて調整します。

- 指示は標準を定義する
- スキルは反復可能なタスクを説明する
- カスタムエージェントは専門的な役割を定義する
- MCP サーバーは外部ツールを接続する

タスクに合うモードとモデルを選択します。計画には **Plan**、集中した変更では**Interactive**、スコープが明確なタスクでは **Autopilot** を使用します。

## さらに確認する内容

- `/review`でコードレビュー エージェントに変更を分析させる
- `/rubber-duck`で問題を説明し、別の視点を得る
- `/fleet`で独立したサブタスクを並列実行する
- `/worktree`で別タスクを隔離する
- `/delegate`で Copilot クラウド エージェントにタスクを送る

## 次のステップ

ツールに習熟するには継続して使用することが重要です。実務のコード、個人プロジェクト、以前から作りたいアプリに活用し、チームと学びを共有してください。

ターミナルから Tailspin Toys を拡張するには、オプションの [Foundry Backer Concierge シリーズ][foundry]へ進んでください。[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot クラウド エージェント ワークショップ][cloud]と比較することもできます。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLIでプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
