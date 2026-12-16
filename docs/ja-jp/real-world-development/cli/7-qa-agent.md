---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザー上のフィルタリング動作を確認しました。次に、明確な QA プロセスを持つカスタム エージェントにこれらの機能をまとめます。

このレッスンでは、次のことを行います。

- カスタム エージェントが instruction、skill、MCP ツールをどのように使うかを確認します。
- 再利用可能な品質保証プロファイルを作成し、内容を確認します。
- QA agent を選択し、フィルタリング Issue に照らして結果をレビューします。

## シナリオ

Tailspin Toys はプルリクエスト (PR) を作る前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫してレビューしたいと考えています。カスタム エージェントに QA プロセスを調整させ、再利用できるレポートを作成します。

## カスタム エージェントとは

カスタム エージェントは、Markdown profile で定義する Copilot の特化バージョンです。目的、指示、利用できるツールを説明します。このワークショップでは `.github/agents/qa.agent.md` に QA role を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。リポジトリの命令はチーム標準を定めます。`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA profile は、それらを使って要件を評価し、結果を報告する方法を Copilot に示します。既存の機能を置き換えたり、別の会話を必要としたりするものではありません。

## QA profile を作成する

機能の PR を作成する前に、再利用可能な QA profile の作成を Copilot に依頼します。QA が行うチェックと守るべき境界を明確にします。

1. Codespace に戻り、フィルタリングの会話が Interactive mode であることを確認します。
2. default agent に次のプロンプトでカスタム エージェントを作成させます。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

新しいエージェントを使う前に、Copilot が意図した QA ワークフローと境界を設定したことを確認します。不完全または範囲の広すぎる agent が、検証だけを頼んだ機能を変更することを防ぎます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略できますが、設定すると agent の表示名が明確になります。
3. QA が要件を起点とし、リポジトリの命令に従い、`quality-checks` skill と Playwright MCP を使うことを確認します。
4. QA が根拠を示して報告し、実装コードを変更する前に確認を求め、変更を commit したりプルリクエストを作成したりしないことを確認します。
5. これらの責務や境界が不足している場合は、default agent に修正を依頼してから次に進みます。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクト agent を読み込みます。profile を作成した後、フィルタリングの会話を再開して QA を選択します。これにより、Issue と計画の内容を会話から引き継げます。

1. 次のプロンプトで agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 新たに作成した agent が利用可能な agent 一覧に表示されない場合がありますが、上記のコマンドで有効にできます。

2. 次のプロンプトで QA agent に機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業します。
4. 完了したら、結果のレポートを確認します。

## まとめと次のステップ

再利用可能な専門 role をワークフローに追加し、QA の結果をレビューしました。

- カスタム エージェントが instruction、skill、MCP ツールを使う方法を確認しました。
- 再利用可能な品質保証 profile を作成して確認しました。
- QA agent を選択し、フィルタリング Issue に照らして結果をレビューしました。

実装、skill の更新、QA profile、テスト、検証レポートの準備ができました。次は[機能 PR と Agent Merge][next-lesson]を使って作業をまとめます。

## リソース

- [Copilot CLI 用のカスタム エージェントを作成する][create-agents]
- [カスタム エージェントの設定][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
