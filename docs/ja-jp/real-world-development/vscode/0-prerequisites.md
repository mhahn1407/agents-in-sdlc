---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の演習を開始する前に、必要な準備を行います。Tailspin Toys リポジトリのコピーを作成し、作業用の [codespace][codespaces] を起動し、エディターで GitHub Copilot Chat を使用できることを確認します。

## ラボ リポジトリを設定する

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボ リポジトリ ページで **このテンプレートを使用** を選択し、**新しいリポジトリを作成** を選択します。

   ![このテンプレートを使用ボタン](../../../_images/ex0-use-template.png)

3. 作成元の組織または個人アカウントで GitHub Copilot にアクセスできることを確認します。
4. 作成したリポジトリ パス（**organization-or-user-name/repository-name**）を記録します。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログも自動的に作成されます。

## codespace を作成する

1. 作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。
3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

[GitHub Codespaces][codespaces] はブラウザーからコードを作成、実行、デバッグできるクラウド開発環境です。

> [!CAUTION]
> 後の演習でもこの codespace を使用します。ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの [dev container][dev-containers] で実行できます。

## GitHub Copilot Chat とエージェント モードを使用する

GitHub Copilot Chat エージェント モードを使用するには、IDE に GitHub Copilot Chat 拡張機能が必要です。

> [!TIP]
> 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace からインストール][copilot-chat-extension]できます。

1. codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されない場合は、codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などのメッセージを入力し、Enter キーを押します。
4. 認証が必要な場合は、GitHub アカウントでサインインします。
5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボ リポジトリと codespace の準備が完了しました。

## 次のステップ

[演習 1: カスタム指示][next-lesson]へ進み、プロジェクトの規約を Copilot に教えます。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
