---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot クラウド エージェントの演習を開始する前に、必要な準備を行います。Tailspin Toys リポジトリのコピーを作成し、指示ファイルを編集してクラウド エージェントの作業を確認できる [codespace][codespaces] を起動します。

## ラボ リポジトリを設定する

[テンプレート][template-repository]からリポジトリのインスタンスを作成します。作成されたリポジトリには演習に必要なファイルが含まれます。

1. 新しいブラウザー ウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボ リポジトリ ページで **このテンプレートを使用** を選択し、**新しいリポジトリを作成** を選択してコピーを作成します。

   ![このテンプレートを使用ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントで受講している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる組織にリポジトリを作成します。

   ![リポジトリ テンプレート設定を入力](../../../_images/ex0-repository-settings.png)

4. 後で使用するリポジトリ パス（**組織名またはユーザー名/リポジトリ名**）を記録します。

## codespace を作成する

作成したリポジトリに移動し、緑色の **Code** ボタンを選択します。**Codespaces** タブから **+** ボタンを選択して新しい Codespace を作成します。

[GitHub Codespaces][codespaces] はブラウザーからコードを作成、実行、デバッグできるクラウド開発環境です。

![このテンプレートを使用ボタン](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後の演習でもこの codespace を使用します。ブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの [dev container][dev-containers] 内で実行できます。どちらもスムーズに進めるために必要な前提条件を備えています。

## まとめ

ラボ リポジトリと codespace の準備が完了しました。

## 次のステップ

クラウド エージェントが従うカスタム指示を追加します。[演習 1: カスタム指示][next-lesson]へ進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
