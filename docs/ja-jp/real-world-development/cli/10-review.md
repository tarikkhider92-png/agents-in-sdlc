---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、フィルタリングの Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング Issue から開始し、Plan mode で方法を決め、Autopilot mode で実装し、Interactive mode でレビューしました。
- カスタム命令でエージェントを案内し、既存の `quality-checks` skill をカスタマイズして、unit test、lint、type check を実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加して、実際のブラウザーでフィルタリングを確認しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーでの根拠を評価しました。
- フィルタリングの変更全体をレビューし、Agent Merge による PR のマージを許可しました。
- コンテキスト、モデル、共有、省略可能な cloud agent への委任に使えるスラッシュ コマンドを確認しました。

## 公開した変更

ワークショップでは、更新済みの `main` からそれぞれ独立したブランチを作り、2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価の状態をゲーム カードに表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` の報告形式をカスタマイズし、QA profile を作成して関連テストを追加します。

ワークショップを簡潔にするため、フィルタリングの計画から PR 作成までを同じ会話とブランチで進め、1 つの PR にまとめました。

## 複数の方法で検証する

自動テスト、自分で行うブラウザーの確認、MCP 経由の Copilot によるブラウザー操作でコードを確認しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で結果を報告します。QA はこれらの結果と要件、テスト カバレッジをまとめて確認してから PR を作成します。

テストは実際の不足を補うものである必要があります。QA の実行で追加テストが不要と判断されることもあります。マージを許可する前にコードと根拠をレビューし、変更後は影響する検証結果を更新してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールが作業内容を左右します。このワークショップでは、命令を更新し、skill をカスタマイズし、QA profile を作成し、MCP サーバーを設定しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整できます。命令は標準を定め、skill は繰り返し作業を記述し、カスタム エージェントは専門 role を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。作成前の検討には **Plan**、変更を細かく確認するには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業にはより高性能なモデルを選びます。

環境と同様にコンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、出力が大きく変わります。

## さらに試す

主要なワークフローを完了しました。Copilot CLI の機能をさらに確認する場合は、次のコマンドを試せます。

- `/review` で code review agent に変更の分析を依頼します。
- `/rubber-duck` で問題を説明し、別の視点から検討します。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` でタスクを Copilot cloud agent に送信します。

## 次のステップ

ツールの使い方を上達させるには、実際に使い続けることが一番です。製品コード、趣味のコード、ずっと作りたかった小さなアプリなどで活用してください。チームと学びを共有し、互いの経験から学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys をさらに拡張するには、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境を比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認します。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
