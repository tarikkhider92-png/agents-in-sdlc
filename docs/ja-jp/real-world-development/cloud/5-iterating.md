---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードのドキュメント作成、関連ゲーム機能の実装、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、ほかのチーム メンバーのレビューを有効にする前に改善しましょう。

### シナリオ

生成 AI を使っても、ソフトウェア設計や DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。チーム全体のレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ無監督でタスクを実行するため、安全性を保つ制約が設けられています。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みはコード作成用のブランチに限定されます。
- Cloud agent は GitHub Actions 上で一時的な独立環境を作成して実行されます。
- GitHub Actions workflow の実行には、人間による承認が必要です。
- MCP サーバーを含む[外部リソースへのアクセスは既定で制限][agent-firewall]されています。

## 生成されたドキュメントをレビューする

まず、Copilot cloud agent がコードにドキュメントを追加した最初のプルリクエスト (PR) を、GitHub.com の標準的な PR インターフェイスで確認します。

> [!NOTE]
> PR を確認するとき、Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は MCP サーバーなどの外部リソースへのアクセスが既定で制限されているため、これは**想定された動作**です。必要であれば、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリを開きます。
2. **Pull Requests** を選択して PR の一覧を表示します。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が付きます。作業が完了するまで待ってください。数分かかることがあるため、休憩したり、これまでに学んだことを振り返ったりしてもかまいません。

4. 準備ができたら **Files changed** タブを選択し、変更を確認します。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc の doc comment などのドキュメントを確認します。具体的な変更内容は状況によって異なります。演習 2 の冒頭で確認したカスタム instruction file による TSDoc、TypeScript 規約、コメント ヘッダーを探してください。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示を確認します。
8. 承認待ちの workflow がある場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションに workflow が登録されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot とやり取りすることもできます。チーム メンバーと同様に PR のコメントやコードへのインライン コメントで Copilot にメンションすると、コメントを受けて新しいセッションが始まり、変更に対応します。結果は確率的に変わるため、依頼内容を一律に指定することはできません。たとえば、次のような変更を依頼できます。

- 各コード ファイルの先頭に、役割を説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc の doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. ドキュメントへの変更を依頼するコメントを追加し、ユーザーと同じように **@copilot** をメンションします。上記の例から選ぶか、コードベースに必要なドキュメントについて依頼します。
2. **View Session** を選択し、Copilot の作業を確認します。更新用の新しいセッションが始まります。
3. **Back to pull request** を選択して PR に戻れます。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わると、PR に新しい commit が追加されます。
5. **Files changed** タブで変更をレビューします。

満足するまで反復できます。完了したら、PR をドラフトからレビュー可能な状態にして `main` にマージできます。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

次に、ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow が承認待ちになっていることを確認します。
7. 承認待ちの workflow がある場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションに workflow が登録されます。単一 Astro アプリのプロジェクト チェックが成功するまで待ちます。
9. **省略可能:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能が実装されました。cloud agent にコメントで更新を依頼し、作業を反復できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc の doc comment を追加したりできます（この Issue はカスタム命令を更新する前に割り当てたためです）。以前と同じように、**Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタム エージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 の mission control で追加依頼したライト モードが含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付きます。完了するまで数分待ってください。

4. **Files changed** タブで生成されたコードをレビューします。
5. 次の点に注意して実装を確認します。
   - モードを切り替える UI component
   - ユーザー設定を保持する local storage の使用
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更
   - アクセシビリティ属性（ARIA label、キーボード操作など）
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の承認待ちを示す表示を確認します。
8. 承認待ちの workflow があれば **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションに workflow が登録されます。単一 Astro アプリのプロジェクト チェックが成功するまで待ちます。
10. **省略可能:** Codespace でブランチを切り替えて、アクセシビリティ機能を手動でテストできます。ターミナルで次のコマンドを実行し、`<branch-name>` を Copilot が作成したブランチ名に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ブラウザーでハイ コントラストとライト モードの切り替えをテストします。ページを再読み込みしても設定が保持されることを確認してください。

アクセシビリティ用カスタム エージェントが、アクセシビリティのベスト プラクティスに沿って Copilot の実装を案内したことがわかります。改善点があれば、ほかの PR と同様にコメントで **@copilot** に更新を依頼できます。

## 省略可能な演習 — 作業の委任を続ける

Cloud agent は、バックログの実作業を任せ、その間に別の作業を進めるときに役立ちます。リポジトリに Issue を追加して Copilot に割り当ててみてください。たとえば、次のような作業があります。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。レッスンを通して、次のことを行いました。

- リポジトリのカスタム instruction file を確認し、cloud agent の出力に及ぼす影響を調べました。
- Issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認しました。
- アクセシビリティ用カスタム エージェントを作成して、ハイ コントラストとライト モードの切り替えを実装しました。
- Copilot agents ページを mission control として使い、進行中のアクセシビリティ セッションを監視して案内しました。
- Copilot のプルリクエストをレビューし、`@copilot` に変更を依頼し、workflow を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかの環境のハーネスでは、ここで学んだ内容をさらに実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan、Autopilot、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent との連携を使い、ターミナルから変更をレビューして公開します。

自分のリポジトリでは、次のような取り組みを試してください。

- リファクタリングやテスト カバレッジの Issue を cloud agent に割り当てます。
- 別の分野向けにカスタム エージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
