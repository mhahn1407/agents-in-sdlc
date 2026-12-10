---
title: "演習 2 - Copilot エージェント モードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数ファイルの変更、テスト、デバッグが必要になることがあります。Copilot エージェント モードは IDE 内でより自律的に作業し、プロジェクトを調査して関連ファイルを特定し、変更を適用し、テストを実行します。

> [!NOTE]
> エージェント モードとクラウド エージェントは異なる体験向けに設計されています。エージェント モードは IDE 内で短いフィードバック サイクルで作業し、クラウド エージェントは Issue と PR を通じて非同期にチームメイトとして作業します。

この演習では次を学びます。

- Copilot エージェント モードがプロジェクトを調査し、関連ファイルを特定して調整された変更を作成する方法
- UI とデータ層にまたがる機能を実装する方法
- マージ前に Copilot が生成した変更とテストを確認する方法

## シナリオ

ゲーム数が増えるため、カテゴリと出版社でフィルタリングできる必要があります。前の演習で publishers ヘルパーを追加したため、残りのデータ層、UI、テストをエージェント モードで実装します。

## Tailspin Toys サイトを実行する

変更前に現在の機能を確認します。

1. 前の演習後に `main`へ戻ります。
2. ターミナルを開き、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. 開発サーバーを起動します。

   ```bash
   npm run dev
   ```

4. ターミナルに表示された `http://localhost:4321`を開くか、Codespaceの転送 URLへ移動します。

## バックログを確認する

Copilot Chat のエージェント一覧から **Agent** を選択し、利用可能なモデルを確認します。テンプレートで作成された Issue を Copilot に表示させます。

次のプロンプトを送信します。

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

Copilot の一覧と優先順位を確認します。

## 指示ファイルを確認する

`.github/instructions/ui.instructions.md` を開き、次を確認します。

- アーキテクチャの概要
- コンポーネント設計、テスト、アクセシビリティの原則
- Astro、Tailwind CSS、Drizzle の指示ファイルへのリンク

指示ファイルはほかの指示やプロジェクト ファイルを参照できるため、複雑なガイダンスを分割して再利用できます。

## フィルタリング機能を実装する

次の変更を行います。

- データ層のフィルタリング処理を追加または更新する
- フィルタリングのテストを追加または更新する
- ゲーム一覧ページにフィルタリング UI を追加する

1. Copilot Chatで **New Chat** を選択するか、現在の会話を継続します。
2. **Add Context**、**Instructions**、`ui` を選択します。
3. エージェント一覧で **Agent** を選択します。
4. モデルを選択します。
5. 次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、データ層、UI、テストを特定して変更し、テストを実行するまで確認します。
7. テスト実行が求められたら、内容を確認して **Continue** を選択します。
8. テストが失敗した場合は、Copilot がコードとテストを反復しながら修正する可能性があります。
9. 生成されたコードに潜在的な問題がないか確認します。
10. ブラウザーでフィルタリング機能を確認し、問題がなければ **Keep** を選択します。

> [!CAUTION]
> AI が生成したコードは必ず確認してください。

## まとめと次のステップ

Copilot エージェント モードを使用して、UI とデータ層にフィルタリング機能を追加しました。プロジェクト調査、ファイル変更、テスト実行、変更レビューの流れを確認しました。

次は [Playwright MCP サーバーで機能をテスト][next-lesson]し、PR を作成します。

## ボーナス演習:ページネーションを実装する

ゲーム数が増えた場合に備えてページネーションを実装します。既存の指示ファイルを使用し、ページ サイズを利用者が選択できるか、固定するかを決めてプロンプトを作成します。

## リソース

- [Copilot の Ask、Edit、Agent モード][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
