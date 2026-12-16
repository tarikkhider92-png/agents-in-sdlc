---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を試します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも、データや外部サービスを使ったり、追加の自動化機能を Copilot に提供したりする必要があります。MCP サーバーを使うと、Copilot CLI に組み込まれていないツールやサービスを利用できます。

このレッスンでは、次のことを行います。

- Model Context Protocol (MCP) と、Copilot CLI が MCP を使う仕組みを確認します。
- Playwright MCP サーバーがまだ利用できない場合は追加します。
- エージェントにブラウザーを操作させ、フィルタリング機能を確認します。

## シナリオ

unit test とエンドツーエンド テストは重要ですが、UI の変更を検証するには実際に UI を操作する必要があります。Copilot が利用者と同じように Web サイトを使えるようにし、変更が期待どおり動作する確信を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] を使うと、AI エージェントは外部ツールやサービスと通信し、最新情報にアクセスしたり利用者に代わって操作したりできます。

MCP サーバーは AI エージェントと外部ツールやサービスをつなぎます。それぞれのサーバーは、エージェントが使える異なるツールとリソースを提供します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プルリクエストを管理する API を提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright によるブラウザー自動化機能を提供します。

ほかにも多くの MCP サーバーがあります。GitHub は、サーバーを探してエコシステムに貢献できる [MCP registry][mcp-registry] を運営しています。

> [!CAUTION]
> MCP サーバーはほかの依存関係と同様に扱ってください。利用前にソース コードを確認し、発行元を検証して、セキュリティへの影響を検討します。

## Playwright MCP サーバーを追加する

Playwright MCP がまだ Copilot CLI で利用できない場合は、Copilot が利用者と同じように Web サイトを操作できるよう設定します。

> [!NOTE]
> すでに Playwright MCP が設定されている場合は、ここを飛ばして次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力して MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前として `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバーの種類に **STDIO** を選び、<kbd>Enter</kbd>、次に <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次を入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押してダイアログを閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

以前は機能が期待どおり動作することを手動で確認しました。次は Copilot に Playwright MCP サーバーを使わせます。

1. 次のプロンプトで、Playwright MCP サーバーを使って機能を検証するよう依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常は、MCP サーバーを明示しなくても Copilot が適切なツールを判断します。ただし利用するツールが分かっている場合は、指定すると結果が安定し、token の節約にもなります。

2. Copilot がブラウザーで各手順を実行し、機能を確認する様子を見ます。
3. 結果の報告を読み、すべて期待どおりに動作していることを確認します。

Copilot はアプリを起動し、Playwright で Web サイトを操作し、サーバーを停止して結果を報告します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認しました。

- Model Context Protocol (MCP) と Copilot CLI が MCP を使う仕組みを確認しました。
- Playwright MCP サーバーがなければ追加しました。
- エージェントにブラウザーを操作させ、フィルタリング機能を試しました。

次は skill とブラウザー ツールを組み合わせる [QA カスタム エージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
