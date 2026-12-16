---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直前の演習では、ユーザー エクスペリエンスの改善や機能追加を目的に、GitHub Copilot cloud agent に 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

[GitHub.com の agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

エージェントにハイ コントラスト モードを依頼した後、チームはライト モードも追加するとよいと気づきました。サイトのスタイルと切り替え機能をすでに更新しているため、ライト モードも含めるのが合理的です。エージェントに追加の指示を送り、両方のモードを実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインのタスク一覧を確認します。次のようなタスクが表示されます。
    - コードのドキュメントを更新する
    - ゲーム変更用の API を生成する
    - Web サイトにハイ コントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。たとえば、リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するための各手順などです。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここでは PR と変更ファイルを監視できます。

## Cloud agent に追加の指示を送る

実行中のタスクを確認したので、ハイ コントラスト モードの作業中にライト モードも加えるよう依頼します。

1. ハイ コントラスト モードを追加しているセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状態によって異なります。

    ![Mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を始めるまで数分待ちます。次のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページのクラウド エージェント タスクで、Steer active session while Copilot is working ダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業計画に反映することを確認します。

## Copilot に作業を任せる

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順を終えた後に、新しい依頼を取り入れます。

この作業にも数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視し、案内するための中心となる agents ページを確認しました。mission control では、進行中と完了済みのタスクを追跡し、実行中の作業をレビューして、進行中のタスクの範囲や指示を変更できます。

次のことを行いました。

- mission control と agents ページで cloud agent のタスクを監視しました。
- 進行中のセッションに指示を送り、機能を追加しました。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを反復的に改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
