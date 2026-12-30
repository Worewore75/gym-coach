# gym-coach

FIT-EASY秦野店 トレーニング・コーチ v2。単一の `index.html` で動くWebアプリです。
記録はブラウザの localStorage に保存されます。

## きなこ連携（GitHub自動同期）

記録をプライベートなGitHubリポジトリへ自動保存し、AIエージェント（きなこ）が
分析できるようにする機能です。

- 同期先の初期値: `Worewore75/gym-coach-data`（プライベート）/ `main` / `training-data.json`
- 同期データには Gemini APIキーと GitHubトークンは含まれません
  （JSON書き出しも同様に秘密情報を除外します）
- トークンはアプリを使うブラウザの localStorage 内にのみ保存されます

### 初回設定

1. GitHub で Fine-grained personal access token を作成する
   - Repository access: データ用リポジトリ（`gym-coach-data`）だけを選択
   - Repository permissions: Contents を **Read and write**
   - 有効期限は短め（例: 90日）推奨
2. アプリの「⚙️ 秦野店・設定」→「🐱 きなこ連携」にトークンを貼り、
   「同期設定を保存」→「今すぐ同期する」を押す
3. 以後は記録を保存するたびに、数秒後に自動で同期されます

公開リポジトリには絶対に同期しないでください（体重などの個人データが公開されます）。
