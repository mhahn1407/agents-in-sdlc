---
title: "演習 1 - カスタム指示（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI の作業ではコンテキストが重要です。タスクを特定の方法で実行する必要がある場合、または Copilot が参照すべき背景情報がある場合は、そのコンテキストを渡す必要があります。[指示ファイル][instruction-files]はコード生成に関するガイダンスを提供する主要な方法です。

この演習では次を行います。

- リポジトリのカスタム指示とパス別の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント規約が Copilot に渡る仕組みを確認する
- 現在の指示を使用してフィルタリング用の最初のデータスライス（publishers ヘルパー）を生成する
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加する
- 同じプロンプトを再実行し、新しい規約が適用されたコードを確認する
- 指示の更新とフィルタリング用ヘルパーを `main` にコミットし、次の演習で更新されたガイダンスを使用できるようにする

> [!CAUTION]
> 生成されるコードは設定した規約と完全に一致しない場合があります。Copilot は確定的ではありません。この演習では、指示更新後に振る舞いの傾向が変わることを確認します。出力を文字単位で一致させる必要はありません。

## 指示ファイル

### シナリオ

Tailspin Toys には開発規約があります。

- データ層には常にユニット テストを追加する
- UI はダークモードでモダンなデザインにする
- コードには TSDoc ドキュメント コメントを追加する
- 各ファイルの先頭に目的を説明するコメント ブロックを追加する

指示ファイルを使用すると、Copilot がチームの規約に沿った作業ができます。

### カスタム指示

カスタム指示はコーディング規約、ライブラリ、コメント形式などのコンテキストを Copilot に提供します。リポジトリ全体または特定のファイル種別に適用できます。

- `.github/copilot-instructions.md`: リポジトリの全リクエストに送信されるプロジェクトレベルの指示です。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに適用するパス別の指示です。

> [!NOTE]
> IDE で指示ファイルは Copilot Chat のコード生成に使用されます。Copilot Chat、Copilot CLI、クラウド エージェントはリポジトリ レベルの指示と `applyTo` を持つパス別の指示を使用します。

## プロジェクトの指示ファイルを確認する

1. `.github/copilot-instructions.md` を開き、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
2. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの指示ファイルを確認します。
3. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` が `**/*.test.ts` に適用されることを確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、ほかの指示ファイルやプロジェクト ファイルへの参照を確認します。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** はコーディング規約を定義しますが、まだ TSDoc コメントとファイルヘッダーを必須としていません。

## 変更用ブランチを作成する

1. 前の演習から codespaceへ戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）でターミナルを開きます。
3. 次のコマンドでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示更新前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> codespaceに戻り、Copilot Chat パネルを開いて **New Chat** を選択します。

1. 前の演習のエディター タブを閉じます。
2. `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント一覧から **Agent** を選択します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調査し、ヘルパーとテストを更新することを確認します。
6. 提案されたヘルパーは `db` クライアントを最初の引数とする型付き関数で、publishers 配列を返します。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクションを見つけます。
3. 次の Markdown を既存の規約の下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## プロンプトを再実行して変更を確認する

1. Copilot Chatで **New Chat** を選択し、コンテキストをクリアします。
2. `src/lib/publishers.ts` を開きます。
3. 前と同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. ファイルの先頭に目的を説明するコメント ブロックが追加されることを確認します。
5. 関数に目的、引数、戻り値を説明する TSDoc コメントが追加されることを確認します。

## 指示をコミットしてブランチをプッシュする

1. 次のコマンドで変更を確認します。

   ```bash
   git status
   ```

2. 指示ファイルと Copilot が変更したヘルパー関連ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

`git status`でテストなどの追加ファイルがある場合は、コミット前にそれらもステージしてください。

## プルリクエストを作成してマージする

1. Copilot Chat を開き、Agent モードを選択します。
2. 次のプロンプトで関連 Issue を検索し、変更内容を説明する PR を作成します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. GitHub 操作を許可する場合は、表示されたコマンドを確認して **Allow** を選択します。
4. PRを作成したら、マージと `main` への切り替えを依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

GitHub 操作とシェル コマンドを許可する場合は、表示されたコマンドを確認して **Allow** を選択します。許可後、Copilot が PR をマージし、ローカルの `main` を最新状態へ更新します。

## まとめと次のステップ

指示ファイルから Copilot がコンテキストを取得する仕組みを確認し、新しいリポジトリ標準を追加しました。次は、更新された指示を [エージェント モード][next-lesson]で使用します。

## リソース

- [GitHub Copilot カスタマイズ向け指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [カスタム指示の個人設定][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[awesome-copilot]: https://github.com/github/awesome-copilot
