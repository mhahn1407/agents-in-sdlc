---
title: "演習 1 - カスタム指示（クラウド エージェント）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウド エージェント →][next-lesson]

生成 AI の作業ではコンテキストが重要です。[指示ファイル][instruction-files]を使うと、Copilot が何をするかだけでなく、どのように作業するかを理解できます。

この演習では次を行います。

- リポジトリのカスタム指示とパス別の指示ファイルからプロジェクト情報が Copilot に渡る仕組みを確認する
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する

> [!NOTE]
> VS Code と CLI のワークショップとは異なり、クラウド エージェントは GitHub Issue 上で非同期に作業するため、before/after プロンプトで即時比較する演習ではありません。後の演習で生成された PR を確認すると、指示の効果が分かります。

## 指示ファイル

### シナリオ

Tailspin Toys には開発規約があります。

- データ層には常にユニット テストを追加する
- UI はダークモードとモダンなデザインを使用する
- コードには TSDoc コメントを追加する
- 各ファイルの先頭に目的を説明するコメント ブロックを追加する

指示ファイルにより、Copilot はチームの実装規約に沿った作業ができます。

### カスタム指示

カスタム指示はコーディング規約、ライブラリ、コメント形式などのコンテキストを Copilot に提供します。リポジトリ全体または特定のファイル種別に適用できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリの全リクエストに送信されるプロジェクトレベルの指示です。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに適用するパス別の指示です。

> [!NOTE]
> IDE で指示ファイルは Copilot Chat のコード生成に使用されます。Copilot Chat、Copilot CLI、クラウド エージェントはリポジトリ レベルの指示と `applyTo` を持つパス別の指示を使用します。

## プロジェクトのカスタム指示ファイルを確認する

リポジトリに含まれる指示ファイルを確認します。

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` フィールドと `**/*.test.ts` の適用範囲を確認します。
5. `.github/instructions/drizzle.instructions.md` を確認し、ほかの指示ファイルへの参照を確認します。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** はコーディング標準を定義しますが、まだ TSDoc コメントとファイルヘッダーを必須としていません。

## 新しいリポジトリ標準を追加する

ドキュメントを TSDoc コメントとファイルレベルのコメントヘッダーとしてコード内に残す規則を追加します。

1. codespace ターミナルでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. **Code formatting requirements** セクションを見つけます。
4. 既存の規約の下に次を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. ファイルを保存します。

リポジトリ レベルの指示はプロジェクト全体の標準に使用し、パス別の `*.instructions.md` は特定の言語、ファイル種別、タスクに使用します。

## 指示の更新をコミット、プッシュ、マージする

クラウド エージェントは Issue の対象ブランチから指示を読み取ります。次の演習で Issue を割り当てる前に、変更を `main` に反映します。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。

> [!TIP]
> このワークショップでは `main` に直接コミットしても構いません。ブランチ手順は実際のプロジェクトでの作業方法を再現するためのものです。

## まとめと次のステップ

指示ファイルから Copilot がコンテキストを取得する仕組みを確認し、リポジトリ全体の標準を追加しました。クラウド エージェントが生成する PR にこの標準が反映されるか確認します。

次は[最初の Issue を Copilot クラウド エージェントに割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ向け指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [より良いカスタム指示を書くための 5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルとカスタムエージェントのリポジトリ][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
