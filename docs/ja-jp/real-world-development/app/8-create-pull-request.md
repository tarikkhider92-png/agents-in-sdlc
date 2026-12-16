---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルタリング、命令、skill の更新、QA profile、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、命令の更新、skill の更新、品質保証 (QA) profile、テストは、すべて1つのブランチに保存されています。まとめてレビューして、プルリクエストを開きます。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にマージのライフサイクルを任せます。

> [!NOTE]
> 通常は機能、命令の更新、skill の更新、QA agent を複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルタリングと品質ワークフロー全体を1つの session とブランチで進め、この PR にまとめています。

このレッスンでは、次のことを行います。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びます。
- 機能 PR 全体と検証結果を調べます。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリング機能の開発では、Copilot を使って機能の計画、実装、検証を行いました。Tailspin Toys では、開発者がマージの承認権限を保持したまま、残りの PR 作業を自動化しようとしています。

## Agent Merge について

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、app の session が PR を読み取り、妨げになっている問題（継続的インテグレーション (CI) チェックの失敗、レビュー コメントへの対応、必要なリベースなど）を解決し、GitHub が許可した時点でマージします。バックグラウンドで実行され、app の再起動後も続行され、PR がマージされると自動的に停止します。

ここまでは **Merge pull request** を自分で選択していました。Agent Merge にマージを任せることもできますが、コードの編集とマージには、引き続き明示的な許可が必要です。マージ権限を付与する前に、許可される操作と作業内容を確認してください。

## Agent Merge で PR を管理する

すべてのコードを作成してレビューできたら、Agent Merge に PR のプロセスを任せます。

1. agent picker で **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウン項目を選んだだけでは処理は開始されません。

Agent Merge が開始され、次の作業を行います。

- タイトルと説明を付けてプルリクエストを作成します。
- Issue から session を開始した場合は、関連 Issue を説明文に記載します。
- リベースを行うか、ターゲット ブランチとのマージ競合に対処します。
- CI を監視し、すべてのチェックが合格するようにします。
- ほかの開発者や Copilot code review からのフィードバックを監視し、コメントを解決する更新を行います。
- すべて成功した後、PR を自動的にマージすることもできます。

すべての条件が満たされたら、Agent Merge に PR もマージさせます。

5. マージを許可する前に、PR の diff と検証結果をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** にチェックが入っていることを確認します。
8. 次のように明示的に依頼して、agent にマージを許可します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進行状況を確認し、報告されたブロッカーを解決します。次に進む前に、PR の状態が **Merged** であることを確認してください。マージ権限が有効であることや agent が実行中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge はリポジトリ保護や権限不足を回避しません。ブロッカーを解決してから続行してください。

## まとめと次のステップ

コードの生成、テスト、検証、そしてプルリクエストの処理など、複数の開発プロセスを自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージ ライフサイクルを自動化する方法を学びました。
- 機能 PR 全体と検証結果を調べました。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存の Canvas を使い、トリアージ Canvas を作成して][next-lesson]、agent と一緒に作業を調べ、計画し、視覚化する方法を試します。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
