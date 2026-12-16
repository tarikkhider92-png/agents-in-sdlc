---
title: "レッスン 1 - GitHub Copilot app をインストールする"
description: "GitHub Copilot app をインストールして、テンプレートから作成したリポジトリを接続し、ワークスペースを確認してクイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリです。GitHub Copilot CLI を基盤として GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをそのまま利用できます。自分ですべての作業を行うのではなく、それぞれ独立した workspace で複数の agent を並行して動かし、繰り返し作業を自動化するワークフロー向けに設計されています。Node.js とプロジェクトのコピーを準備できたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトをアプリに追加します。
- テンプレートから自動作成されたバックログなど、workspace の使い方を確認します。
- クイックチャットを試して、アプリ自体について質問します。

## シナリオ

チームは、増え続けるバックログに対応するため AI agent を導入しています。Copilot app を使うと、Issue の選択、agent の実行、変更のレビュー、プルリクエストのマージを一か所から指示できます。このレッスンではアプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン（Pro、Pro+、Business、Enterprise）を利用してください。Copilot Business または Copilot Enterprise では、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 用のバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用中のプラットフォーム向けのアプリをダウンロードし、ページに記載された手順でインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、画面の案内に従って GitHub.com または GHE.com アカウントでサインインします。データ所在地に対応する GitHub Enterprise Cloud を使う場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使用する場合は、最初にクラウド アカウントでオンボーディングを完了します。その後 **Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従って、ブラウザーでアプリを認証します。

5. オンボーディングでリポジトリの選択が表示されたら、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリ選択をスキップし、オンボーディング後に追加することもできます。
6. テーマの選択が表示されたら選び、オンボーディングを完了します。
7. サイドバーの **Sessions** でリポジトリを探します。すでに表示されていれば、再度追加する必要はありません。
8. リポジトリがまだ接続されていない場合は、**Sessions** の横にある **+** を選択してセッションを作成し、**Add GitHub repository** を選びます。前提条件のレッスンで控えた owner と repository 名を入力します。
9. リポジトリがサイドバーに表示されることを確認します。このレイアウトでは `tailspin-toys` などのリポジトリ フォルダーが **Sessions** の下にまとまり、その下に個々のセッションが表示されます。

## Workspace を確認する

プロジェクトを接続したら、アプリの使い方を確認します。サイドバーには次の領域があります。

- **New** — 新しいチャット セッションを開始します。
- **Pull requests** — アプリの GitHub ネイティブ統合を通じてプルリクエストを表示します。アプリを離れずに PR の参照やフィルター、CI 状態の確認、レビューができます。
- **Issues** — GitHub Issue を表示し、参照やフィルター、Issue からのセッション開始を行います。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済み agent task です。todo リスト、定期保守、繰り返し作業に役立ちます。振り返りで次のステップとして紹介しますが、ワークショップ内の別演習ではありません。
- **Customize** — MCP サーバー、プラグイン、skill などのコンポーネントを追加します。Playwright MCP の設定に使います。
- **Chats** — ブランチや独自 workspace を必要としない、質問やブレインストーミング向けの軽い会話です。最初のチャットを開始すると表示されます。表示されない場合は **Sessions** の横にある **+** を選択してチャットを開始します。
- **Sessions** — リポジトリ フォルダーと、その中の agent session をまとめます。`tailspin-toys` のようなリポジトリ名を選ぶとリポジトリ ビューが開き、その下の session を選ぶと会話に戻ります。各 session は独立した workspace を使うため、変更を競合させずに複数実行できます。星評価の追加で最初の session を開始します。

ワークショップを進めながら、workspace の使い方を確認します。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法が分からない場合や、実現できるか分からないことがあれば、Copilot が案内してくれます。

### 用意されたバックログを確認する

ほとんどのプロジェクトにはバックログがあり、Tailspin Toys も例外ではありません。テンプレートから作成されたバックログを確認します。

1. サイドバーの **Sessions** で Tailspin Toys のリポジトリ フォルダーを選択します。配下にある個別の session ではありません。次に、リポジトリの上部ナビゲーションで **Issues** を選択します。
2. Issue 番号ではなく、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。それぞれの Issue から agent session を開始できます。最初の小さな変更を終えた後、フィルタリング Issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧には、Copilot app に追加したリポジトリの項目だけが自動的に表示されます。ほかのリポジトリの作業項目も確認するには、そのリポジトリをアプリに追加してください。

## クイックチャットを試す

アプリ自体について質問すると、アプリの使い方をすぐに確認できます。**quick chat** を使うと、ブランチや worktree を作らずに質問やブレインストーミングができます。セッションを作る必要のない短い質問に適しています。

1. サイドバーで **Chats** の横にある **+** を選択して新しいチャットを開きます。まだ **Chats** が表示されていない場合は **Sessions** の横の **+** で最初のチャットを開始します。
2. アプリの session の仕組みについて質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各 session が独立した Git worktree で実行され、変更を競合させずに複数の agent を並列で動かせることがわかります。会話は続けることも、新しいチャットを開始することもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して workspace を確認できました。

- アプリをインストールして GitHub にサインインしました。
- GitHub リポジトリからプロジェクトを追加しました。
- workspace の使い方を確認し、**Issues** でバックログを見つけました。
- クイックチャットで、その場で答えが必要な質問をしました。

次は[最初の agent session を開始し][next-lesson]、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app で agent session を操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
