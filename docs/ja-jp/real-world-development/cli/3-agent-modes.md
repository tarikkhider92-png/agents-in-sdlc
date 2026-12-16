---
title: "レッスン 3 - Agent mode: Plan と Autopilot"
description: "Plan で進め方を決め、Autopilot で Issue に基づくフィルタリングを実装し、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

最初にプロジェクトへ小さな機能を追加しました。より大きな変更には、さらにしっかりとしたプロセスが必要です。GitHub Copilot CLI は組織で使われている既存のフローに沿って、適切な方法で機能を実装するよう設計されています。このレッスンから、典型的なエージェント主導の開発プロセスに沿って、Issue から機能を作成し、コードの妥当性と動作を確認して、最終的にプロジェクトへマージします。

> [!NOTE]
> 機能の作業が終わるまで、同じ会話とブランチを使います。通常はファイル種別ごとに異なるブランチや PR を使いますが、ここでは中核的な概念に集中するため手順を簡略化します。

このレッスンでは、次のことを行います。

- GitHub Issue から Copilot との新しい会話を始めます。
- Plan mode で要件を決めます。
- Autopilot mode で機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

この機能の作業を続けながら、リポジトリの命令を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による検証を追加し、QA agent を作成して、機能の PR を作成します。

## シナリオ

Tailspin Toys のカタログが増え、利用者はカテゴリと発行元でゲームを絞り込みたいと考えています。バックログの Issue に機能要件はありますが、カテゴリを組み合わせる方法など、コーディング前に合意が必要です。Plan mode で決定し、範囲を限定した実装を Autopilot に許可します。

## 背景

AI コーディング エージェントを開発フローに追加しても、基本は変わりません。一般的な開発フローは次のとおりです。

1. 実装内容を記述した Issue から開始します。
2. 作成するものを計画します。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新機能を手動で検証します。
6. プルリクエスト (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> チームや組織によって詳細は異なりますが、一般的には上記のような流れです。

標準的な進め方に従うことで、AI が生成したコードも要件を満たし、手書きのコードと同じレビューを受けられます。

## 会話モード

**会話モード**は、エージェントにどの程度の自律性を与えるかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> でモードを切り替えます。

- **Interactive**: エージェントが変更を提案し、次に進む前に利用者の入力を待ちます。
- **Plan**: エージェントは計画を作成しますが、プロジェクト ファイルを編集できません。
- **Autopilot**: エージェントが自律的にコードを書き、テストを実行し、タスクが完了するまで反復します。

まず Plan mode で計画をレビューし、その後 Autopilot で実装します。

## Issue から開始する

フィルタリングを始める前に、Codespace とリポジトリを準備します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトは `#7` (または同様の番号) から始まります。`#` を使うと、GitHub 上の Issue やプルリクエスト (PR) をコンテキストに追加できます。

## フィルタリング機能を計画する

計画を立てることで、Copilot に作業を任せる前に、機能の実装方法やタスクの進め方を決められます。複雑な作業は、まず計画することをお勧めします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替え、プロンプトの下に **Plan** と表示されていることを確認します。
2. 直前の手順で追加した Issue の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調査して、最適な方法を検討し、計画を作成します。

3. フィルタリングの動作について質問されたら、希望に基づいて回答します。唯一の正解はありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画全体を確認します。
6. 決めた内容と合わない部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画の確認が終わったら、Autopilot で実装します。Autopilot によって、Copilot は作業が完了したと判断するまで反復します。

1. **Accept plan and build on autopilot (recommended)** またはインストール済みバージョンにある同様の項目を選択します。
2. プロンプトの下に **Autopilot** と表示されていることを確認します。
3. Copilot が計画に沿ってコードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに始まる場合があります。事前に計画をレビューしてください。依存関係が見つからない、または port が競合するという報告があれば、チェック完了とみなす前にセットアップの問題を解決します。

## 実装をレビューして検証する

コード生成後は、ほかのコードと同じようにマージ前にレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替えます。モード表示が **Plan** または **Autopilot** ではないことを確認します。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. Issue の要件と計画で決めた内容に照らし合わせます。
4. レビュー後、<kbd>Esc</kbd> を押して差分画面を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新機能を試す

コードを確認したら、アプリを起動して Codespaces の転送 port からサイトを開きます。

1. 次のプロンプトでアプリを起動します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画で決めたとおり、カテゴリ、発行元、またはその組み合わせでフィルターします。
4. リセットと結果なしの動作が Issue と計画に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーを停止させます。

## まとめと次のステップ

会話モードを切り替えながら機能を作成し、レビューしました。

- GitHub Issue から Copilot との会話を始めました。
- Plan mode で要件を決めました。
- Autopilot mode で機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次は[カスタム命令][next-lesson]を使って、コードが文書化されたプラクティスに従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
