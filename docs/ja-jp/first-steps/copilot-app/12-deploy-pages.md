---
title: "レッスン 12 - GitHub Pages にサイトをデプロイする"
description: "GitHub Copilot アプリを使用して Pages のワークフローを設定し、プルリクエストを確認し、公開中の Space Quiz を検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使用して Space Quiz を公開します。Copilot はワークフローの準備とデプロイを案内できますが、変更の確認と公開サイトの検証は学習者自身の責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイ設定を依頼する
- マージ前にワークフローとプルリクエストを確認する
- デプロイを確認し、公開されたサイトを検証する

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が試せる簡単な方法が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイムへの依存を追加せずに公開 URL から利用できます。

## Copilot にデプロイを準備させる

> [!WARNING]
> プルリクエストの作成ではコードがコミットおよびプッシュされる場合があります。プロンプトを送信する前に、承認設定と宛先リポジトリを確認してください。**すべてを承認**している場合は、追加の確認プロンプトが表示されないことがあります。

`space-quiz` の Copilot アプリ セッションで、このプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストを確認する

1. リポジトリに README がない場合にのみ README が追加されたことを確認します。
2. ワークフローのビルドおよびデプロイ手順、トリガー、権限を含むプルリクエストの変更を確認します。
3. ワークフローが未マージのプルリクエストではなく既定のブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分を確認します。マージを承認する前に、必要なプルリクエスト チェックがすべて通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントにレビュー済みのプルリクエストをマージし、リポジトリの Pages 設定を変更してサイトを公開する権限を与えます。確認とレビューを完了し、リポジトリとプルリクエストを再確認してから送信してください。

確認したプルリクエストの番号に `<PR_NUMBER>` を置き換え、次の別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた Space Quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages のステップを含む GitHub Actions の Deploy website の成功した実行、公開中の Space Quiz を示す図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行を完了まで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化またはマージを実行できない場合は、エージェントの指示に従ってください。デプロイが完了し、ライブサイトが表示されるまでタスクは完了したものとして扱わないでください。

## まとめと次のステップ

Space Quiz はライブサイトとして公開され、エージェントの報告を信頼するだけではなくデプロイを確認しました。[レッスン 13: 振り返りと次のステップ][next-lesson]へ進んでください。

[next-lesson]: ../13-review/
