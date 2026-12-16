---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認してレポート形式をカスタマイズし、フィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、動作の手動確認、標準に従うための instruction file の利用、テスト、lint、そのほかの継続的インテグレーション (CI) の作業が必要です。

こうした作業には **agent skill** が適しています。skill は、これらの操作を正しく実行する方法を Copilot に伝えます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果の報告形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では unit test、lint、type check に `quality-checks` skill を使います。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## Instruction、script、resource

Agent skill は再利用可能なタスクの instruction、実行可能な script、補足 resource をまとめ、必要なときに agent が読み込めるようにします。基本的には、skill 名のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown には skill の内容を定義する `name` と `description` の frontmatter、概要、呼び出すべき状況のガイダンスを記載します。必要に応じて、script やほかの resource 用のサブフォルダーも追加できます。

> [!NOTE]
> skill に追加ファイルやフォルダーは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを利用するため、`SKILL.md` のみで構成されています。

skill は、チームで共有・再利用するリポジトリ資産として `.github/skills` に配置するか、ユーザーの skill フォルダー `~/.copilot/skills` に配置できます。

## skill を確認する

Tailspin Toys チームが unit test、lint、type check の実行用に作成した `quality-checks` skill を確認します。

1. Codespace に戻ります。Codespaces editor で `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。description によって、Copilot が skill の呼び出し時期を判断できることを確認します。
3. instruction を読み、テストと lint の手順を Copilot に案内する方法を確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接、または自然言語を使って skill を呼び出せます。skill に 3 種類のチェックを実行させます。

1. Interactive mode のフィルタリング会話に戻ります。
2. 次のプロンプトを送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に出力されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、ツールが報告した内容を明確にするレポートを追加します。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの最後に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

Copilot CLI は会話を再起動しなくても編集済みの skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に出力されたレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。

- unit test、lint、type check 用の `quality-checks` skill を確認しました。
- 結果の報告形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルタリング機能の PR に含めます。次は[Playwright MCP サーバー][next-lesson]を介して Copilot にサイトを直接操作させます。

## skill の例

次のコミュニティ例は参考資料です。追加の作業は必要ありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
