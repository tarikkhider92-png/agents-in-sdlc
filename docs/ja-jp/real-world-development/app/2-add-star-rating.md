---
title: "レッスン 2 - 星評価の追加: 小さな成果"
description: "GitHub Copilot app で最初の agent session を開始し、ゲーム カードに小さな変更を加え、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認し、クイックチャットを試しました。次は **agent session** を開始し、プロジェクトに最初の変更を加えます。変更は小さなものです。ゲーム データにはすでに星評価がありますが、ホーム ページのゲーム カードにはまだ表示されていません。agent に表示を依頼し、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次のことを行います。

- agent session を開始し、session の構成を学びます。
- 小さく焦点を絞った変更を agent に依頼します。
- workspace の diff ビューで変更をレビューします。
- アプリをローカルで実行し、ブラウザーで変更を確認します。
- 最初のプルリクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードに表示されるのは、タイトル、カテゴリ、パブリッシャー、説明だけです。ウォームアップとして、agent に既存の評価を各カードへ表示させます。最初の session に適した、範囲の小さい変更です。

## Session の構成

**Session** は、それぞれ独立した workspace で実行される agent との会話です。各 session には専用の **Git worktree とブランチ**が割り当てられます。そのため、ある session で機能を追加しながら、別の session でバグを修正しても、変更が衝突しません。session はサイドバーでリポジトリごとにグループ化され、選択すると切り替えられます。

Session 内には、agent との**会話**、ファイルを調査・編集する agent の**ツール操作**、変更ファイルとその diff が表示されます。

## Session を開始して変更を依頼する

新しい session を開始して、プロジェクトを調べ、機能を実装します。[アプリのセットアップ][prior-lesson]で、GitHub リポジトリからプロジェクトを追加しました。そのリポジトリで新しい session を作成し、変更を依頼します。

1. GitHub Copilot app を開くか、すでに開いている場合は戻ります。
2. サイドバー上部の **+** を選択して session を開始します。
3. リポジトリとして `tailspin-toys` を選択します。
4. プロンプト欄の下で **new working tree** と **Interactive** mode を選択します。次のプロンプトを使って変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> キーを押して、Copilot にプロンプトを送信します。

Copilot app はまず新しい worktree（プロジェクトの分離されたコピー）を作成します。次に、機能追加に必要なファイルを探してプロジェクトを調べ、コードを作成します。これで Copilot app を使った新機能の追加は完了です。

## Diff をレビューする

小さな変更であっても、AI が生成した変更はマージ前にすべてレビューしてください。Copilot app で変更を確認します。

1. アプリ右上の **Toggle review panel** を選択します。開いたパネルで **Changes** を選ぶと、変更されたファイルと diff が表示されます。

    ![Create PR の右側に Toggle review panel ボタンがある、GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる中心的なファイル `GameCard.astro` に、コードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` の場合は "No rating yet" と表示する、次のような小さなブロックです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確率的に動作するため、出力されるコードは上記と完全には一致しない場合があります。大まかに同じ内容であることを確認してください。

## 変更を確認する

ブラウザーを開く前に、agent が実行した自動チェックの結果を確認します。テストが数値の `starRating` と `null` の場合の表示をカバーしていることを確認してください。前提条件が不足していたり、チェックがスキップされたりした場合は合格ではありません。インストール要求があれば、承認前に内容を確認してください。

コードを読んだだけで動作すると判断するのではなく、Copilot に Web サイトを起動させ、ブラウザー Canvas で UI を確認します。

> [!TIP]
> Canvas は Copilot app 内で利用できるインタラクティブなウィジェットです。後のレッスンでカスタム Canvas を調べて作成しますが、ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトで、Copilot にアプリの起動とブラウザー Canvas の表示を依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価が設定されたゲーム カードに、5 点満点の評価が表示されていることを確認します。
4. 終了したら、次のプロンプトを使って、この session で起動した開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初のプルリクエストを開いてマージする

機能を作成できました。次はプルリクエスト (PR) を作成し、新しいコードを既存のコードベースにマージします。

1. 右上の **Create PR** を選択します。
2. 求められた場合は **Sign in with your browser** を選択し、認証手順に従います。
3. PR の作成に対応する Issue が必要であるというリポジトリ ポリシーを Copilot が説明した場合は、その手順に従うことを確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビュー パネルで PR を開きます。ここで必要に応じてレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択し、PR をマージします。

## まとめと次のステップ

GitHub Copilot app を使って、最初の変更をリリースできました。このレッスンでは、次のことを行いました。

- agent session を開始し、session の構成を学びました。
- ゲーム カードに小さく焦点を絞った変更を行うよう agent に指示しました。
- workspace の diff ビューで変更をレビューしました。
- アプリをローカルで実行し、ブラウザーで星評価を確認しました。
- PR 1 を作成し、チェックを確認して明示的にマージしました。

次は[フィルタリング Issue から開始し、Plan mode と Autopilot mode を使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app で agent session を操作する][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
