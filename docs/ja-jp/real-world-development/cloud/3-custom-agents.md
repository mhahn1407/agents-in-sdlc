---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフローの特定のタスクや分野に合わせた専門 AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義すると、特定の作業を効果的に案内できます。

チームの専門知識を再利用可能なエージェントとして定義できます。たとえば、[WCAG][wcag]への準拠を確認するアクセシビリティ エージェント、セキュリティコーディング規約を適用するセキュリティ エージェント、テストパターンを統一するテスト エージェントがあります。

カスタムエージェントは `.github/agents` の Markdown ファイル、または `~/.copilot/agents` に定義します。各ファイルには少なくとも `name` と `description` を含む YAML フロントマターを指定し、続けて動作と専門知識を定義する Markdown プロンプトを記述します。

### カスタムエージェントとエージェント スキルの違い

カスタムエージェントと[エージェント スキル][agent-skills-concept]はどちらも Markdown で定義し、AI に操作方法を伝えます。区別するには、カスタムエージェントを作業者、スキルをツールと考えると分かりやすいです。

カスタムエージェントは独自のコンテキスト ウィンドウを持ち、スキルやほかのエージェントを組み合わせて作業できます。

> [!NOTE]
> カスタムエージェントに唯一の正しい作成方法はありません。環境やシナリオに合わせてテストし、反復改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的能力や設定の違いにかかわらず、すべての利用者がクラウドファンディング プラットフォームを利用できるよう、高アクセシビリティを目指しています。利用者から、現在のダーク テーマではテキストと背景のコントラストが不足して読みづらいとのフィードバックがありました。

デザイン チームは利用者がオン・オフを切り替えられるハイ コントラスト モードを実装するよう依頼しました。アクセシビリティは重要な要件なので、カスタムエージェントを使用して機能を生成します。

## アクセシビリティ カスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはあらかじめ用意されています。内容を確認し、Copilot がどのように案内されるかを理解します。

1. codespaceへ戻り、`.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML フロントマターを確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` のフロントマターが必要です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイトを生成する際の主要な責務
   - アクセシビリティのベストプラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある落とし穴と誤り

## Issue を作成して割り当てる

Mission control は環境内のすべてのエージェントを操作する中心の場所です。タスクを Copilot クラウド エージェントに割り当て、進行状況を監視し、追加の案内を提供できます。

1. リポジトリへ移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` を設定します。
6. **Description** に次を設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選択します。
9. カスタムエージェントの一覧から **Accessibility agent** を選択します。

   ![カスタムエージェントとアクセシビリティを強調したクラウド エージェント割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた専門 AI アシスタントである [カスタムエージェント][custom-agents]を確認しました。

確認した内容は次のとおりです。

- カスタムエージェントの定義
- カスタムエージェントへのタスク割り当て

Copilot がハイコントラスト モードを実装している間、Mission control の [エージェント セッションの監視と誘導][next-lesson]へ進めます。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使用する準備][enterprise-custom-agents]

| [← 前のレッスン: GitHub Copilot クラウド エージェント][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
