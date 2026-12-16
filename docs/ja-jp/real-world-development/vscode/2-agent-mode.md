---
title: "演習 2 - Copilot agent mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さな更新でも、通常は複数のファイルを変更し、テストを実行する必要があります。開発者は関連ファイルを探し、変更を行い、テストし、問題を修正します。作業が完了するまで同じ流れを繰り返します。

Copilot Agent Mode は、IDE でより自律的に作業するよう設計されています。開発者と同様にプロジェクト構造を調べ、必要なファイルを更新し、テストなどのタスクを実行し、見つかった問題を修正します。Agent Mode を使ってサイトに機能を追加してみましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験を提供します。Agent mode は IDE 内で動作し、素早くやり取りしながら進めます。Cloud agent は Issue とプルリクエストを通してやり取りし、チーム メンバーのように非同期で作業します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、複数ファイルにわたる変更を行う方法
- UI とデータ レイヤーにまたがる新機能を GitHub Copilot Agent Mode で実装する方法
- Copilot Agent Mode が生成した変更とテストをレビューしてからコードベースにマージする方法

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと発行元で絞り込めるようにします。前の演習で publishers helper を追加しました。残りのデータ レイヤー、UI、テストを Copilot Agent Mode で仕上げます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。これは開発者をテーマにしたボード ゲームのクラウドファンディング サイトです。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。独立したバックエンド API やクライアント側 UI framework はありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` task を使います。

1. 前の演習の続きとして Codespace に戻ります。ブランチは `main` になっているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. `main` を更新し、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くか確認するダイアログが表示されたら、**x** を選択して閉じます。

5. ターミナルに表示された `http://localhost:4321` のリンクを、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して、サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。これは Codespace の Web サーバーへのプライベート トンネルです。

### Web サイトを確認する

サイトでは、ボード ゲームの一覧と詳細を確認できます。

- **Home Page**: タイトル、画像、説明を含むボード ゲームの一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細ページを表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習の前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、手順内で説明します。

テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に用意されます。GitHub Copilot に項目を表示してもらいましょう。

1. Chat ビューの agents ドロップダウンで **Agent** を選択します。Agent は自律的に計画し、複数ファイルの変更、ターミナル コマンド、ツールを実行できます。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨するものではありません。ワークショップ作成時に Claude Sonnet 4.5 を使ったため、手順ではこのモデルを指定しています。コード提案を比較的揃え、体験を安定させることを意図しています。ただし LLM は確率的に動作するため、説明と異なる提案が表示されることがあります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは同様に完了できるはずです。

3. 次のプロンプトを送信し、バックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. すべての Issue を一覧表示するコマンドの実行を許可するには **Continue** を選択します。
5. Copilot が作成した Issue の一覧を確認します。

Copilot が利用者にとって役立つと思われる順に項目を優先付けしたことを確認します。

## Instruction file を確認する

Agent にコード生成を依頼する前に、作業のコンテキストを Copilot に渡す instruction file を確認します。Web サイトへの機能追加方法を説明する [UI instruction file](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の進め方に関するガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要
   - component 設計、テスト容易性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle などのファイル種別ごとの instruction file へのリンク

> [!TIP]
> Instruction file からほかの instruction file やプロジェクトのファイルを参照できます。パスは instruction file の場所からの相対パスです。命令を再利用でき、複雑な内容を小さな単位に分け、例やテンプレートを提示できます。

## フィルタリング機能を実装する

フィルタリングには、少なくとも次の 3 つの更新が必要です。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加または調整します。
- フィルタリングの動作を確認するテストを追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

マージ前にテストを実行し、成功させる必要があります。Copilot Agent Mode にこれらの作業を依頼します。

1. Copilot の現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、UI instruction file を追加します。

   ![UI instruction file の選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agents ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue をもとに、次のプロンプトで機能の実装を依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、関連するファイルを探す様子を確認します。データ レイヤーの helper、UI、テストを見つけてファイルを変更し、テストを実行します。

   ![Copilot がプロジェクト ファイルを調査しているスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの更新、テストの実行などを行います。タスクやコードベースの複雑さによって数分かかることがあります。作業中にコード エディターに **Keep** と **Undo** が表示される場合があります。完了後はすべての変更に対して操作が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテスト実行の確認を求めるダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりする場合があります。Copilot はコード生成とテストを反復し、エラーが見つからなくなるまで作業します。

   ![Copilot Agent Mode の完了済み Chat セッションのスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成コードに問題がないか確認します。

> [!CAUTION]
> Copilot を含め、AI ツールが生成したコードは必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加する方法を確認しました。

- UI とデータ レイヤーにまたがる新機能を実装しました。
- プロジェクトを調査して関連ファイルを特定し、複数ファイルにわたる変更を行いました。
- コードベースにマージする前に、変更とテストをレビューしました。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習 – ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習で学んだ方法を使い、Copilot にページネーションを追加してもらいます。

- instruction file など、既存のベスト プラクティスに従います。
- 利用者がページ サイズを選べるようにするか、値を固定するかを検討します。
- 希望する実装に必要なガイダンスをプロンプトで伝えます。
- Copilot に変更とコンテキストを伝えながら反復する場合があります。これは Copilot を使う通常の進め方です。

## リソース

- [Copilot の ask、edit、agent mode: 機能と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
