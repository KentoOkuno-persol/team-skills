# team-skills

Phase1.5 のレビュー運用で使う Claude Code のスキル。

- 入口: `review-request`（種別・リスク階層・観点の判定、Jira 起票、AI 事前チェックの自動実行、Teams「210_個人顧客サービス」に投げる連絡文の作成）
- 種別ごとのレビュー: `design-doc-review` / `procedure-review` / `iac-review` / `guideline-review` / `openapi-review` / `app-code-review` / `env-config-review` / `record-review`
- `adr-review` は、このリポジトリに含めていない（決定記録のレビュー。別途用意する）
- レビュアーの名簿は、スキルに書かない。Confluence「Phase1.5 レビュー運用ルール（案）」の6章「レビュアー管理」が正本

運用の手順は、Confluence「Phase1.5 レビュー手順書」を参照する。

## セットアップ

### 事前に必要なもの

- Claude Code
- Atlassian の MCP（Jira と Confluence に読み書きできること）。`claude mcp list` で `atlassian` が接続済みと出ること。未接続なら、Claude Code の `/mcp` で認証する
- GitHub CLI（`gh`）。PR の成果物（IaC、OpenAPI、アプリのコード）のレビューで使う。`gh auth status` で確認する
- このリポジトリを読める GitHub の権限

### インストール

1. リポジトリを取得する。

   ```sh
   git clone https://github.com/KentoOkuno-persol/team-skills.git
   cd team-skills
   ```

2. スキルを置く（どちらか一方）。同名のスキルがあると上書きされる。

   - コピー

     ```sh
     mkdir -p ~/.claude/skills
     cp -R skills/* ~/.claude/skills/
     ```

   - リンク（`git pull` だけで更新できる）

     ```sh
     mkdir -p ~/.claude/skills
     for d in skills/*; do ln -sfn "$(cd "$d" && pwd)" ~/.claude/skills/"$(basename "$d")"; done
     ```

   特定のリポジトリだけで使う場合は、`<そのリポジトリ>/.claude/skills/` に置く。

3. Claude Code を再起動し、`/` を入力して `review-request` が候補に出ることを確認する。

### 更新

- リンクで置いた場合: `git pull`
- コピーで置いた場合: `git pull` のあと、手順2のコピーを再実行する

### 動作確認

Claude Code で `/review-request` を実行する。成果物の URL と、対応する Jira のチケットを尋ねられる。判定結果の確認で必ず止まるので、OK を出さなければ、Jira には何も作られない。

### うまくいかないとき

| 症状 | 確認すること |
| --- | --- |
| `/review-request` が候補に出ない | `~/.claude/skills/review-request/SKILL.md` があるか。Claude Code を再起動したか |
| Atlassian に接続できない、権限エラー | `/mcp` で再認証する。Jira と Confluence のサイトに、自分のアカウントの権限があるか |
| PR の成果物が読めない | `gh auth login` を済ませたか。対象のリポジトリを読める権限があるか |
| 決定記録（ADR）で `adr-review` が見つからない | このリポジトリには含まれていない。別途用意する |
