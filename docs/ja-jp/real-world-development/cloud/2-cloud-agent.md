---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

多くの組織が技術的負債に悩んでいます。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能要望などがその例です。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより大きな課題に集中できるようにします。

Copilot cloud agent を使って、次のことを確認します。

- コード生成環境をカスタマイズする方法
- 操作を安全に行う方法
- Issue の範囲を明確に定義する重要性
- Issue を Copilot に割り当てる方法

## シナリオ

Tailspin Toys には、解消したい技術的負債があります。最初のサイトを開発した委託先は、ドキュメントを十分に作成していませんでした。まず、アプリケーションのエクスポートされたすべての関数に TSDoc の doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのゲームを表示し、利用者がさらに閲覧できるようにします。まずは UX の受け入れテストに使える簡単な実装を希望しています。優先度の高い Issue がほかにあるため、これは現在ブロッカーになっています。

このような作業は後回しになりがちです。Copilot cloud agent に非同期で依頼すれば、開発者は別の作業を進め、後から結果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドで作業できます。たとえば、[GitHub Issue を Copilot に割り当て][assign-issue]ます。割り当て後、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境を準備して、作業を開始します。実行中または完了後にセッションを確認できます。解決案のレビュー準備ができると、プルリクエストで通知されます。

## 適切な範囲の指示が重要

GitHub Copilot を使っても、考える作業を省略できるわけではありません。単純に見える操作にも複雑さが伴います。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階的に進めて学び、試し、調整しましょう。生成 AI を加えても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

これまでの演習では、カスタム命令が Copilot をどのように案内するかを確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、このリポジトリの instruction file を読み、後でその効果を確認できるようにします。リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc の doc comment に関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が命令を `**/*.test.ts` に限定していることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、これらの命令に沿った TSDoc、TypeScript 規約、コメント ヘッダーを含むプルリクエストが作成されます。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を準備する

人が作業するときと同じく、コードの作成には環境の準備とセットアップ スクリプトが必要な場合があります。Copilot にタスクを割り当てる場合も同様です。

Cloud agent は [GitHub Actions][github-actions] を使って作業環境を作成します。作業開始前に実行する特別なセットアップ ワークフロー `.github/workflows/copilot-setup-steps.yml` を用意すると、必要な開発ツールと依存関係を使用できるようになります。このラボ用のワークフローは事前に設定されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用にマイグレーションとシードを行った SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限の権限を設定します。Copilot の操作には専用の token が与えられます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリを clone する場合は `contents: read` 権限が必要です。clone しない場合、手順の完了後に Copilot が自動で clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストに必要なデータを用意するため、ローカル SQLite データベースを migrate して seed します。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub workflow と似ていますが、次の点に注意してください。

- `copilot-setup-steps` という単一の job があり、Copilot がプルリクエストに取り組む前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブから手動で実行できます。Copilot が実行するのを待たずに、ワークフローをテストできます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、古いままになっていたり、まったく存在しなかったりするプロジェクトは少なくありません。こうした技術的負債は、生産性を落とし、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を支援できるため、cloud agent に割り当てるのに適した Issue です。後の演習で結果をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択します。

    ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルのプルリクエスト (PR) を開きます。表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot が PR に todo リストを表示するまで、数分かかることがあります。Copilot は先ほどのワークフローを実行して環境を作成し、プロジェクトを分析して、問題への最適な対応方法を検討しています。

13. todo リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot のセッション表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するには、ウィンドウを更新する必要がある場合があります。

16. セッションをスクロールし、Copilot がコードを調査して状態を把握し、計画を立て、コードを作成する様子を確認します。

処理には数分かかります。cloud agent の主な利点は非同期に作業できることです。別の Issue を割り当てたあと、この機能を活用してアプリケーションの実装に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent では作業を分担できます。デザイン チーム向けの関連ゲーム欄は短時間で作れるかもしれませんが、その時間を別の作業に使えるよう、cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. 空のテンプレートを使うには **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択します。

    ![Issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことがわかります。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 件目の依頼に取り組んでいます。Copilot cloud agent は SWE と同じように動作するため、常時監視する必要はありません。完了後にレビューしましょう。次はカスタム エージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。Issue を Copilot に割り当てると、非同期に作業させることができます。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などを依頼できます。

次のことを確認しました。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- Issue の範囲を明確に定義する重要性
- Issue を Copilot に割り当てる方法

Cloud agent がバックグラウンドで作業する間に、カスタム エージェントを作成して使用します。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム命令にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
