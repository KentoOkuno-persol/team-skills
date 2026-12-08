# team-skills

Phase1.5 のレビュー運用で使う Claude Code のスキル。

- 流れ: `ai-pre-review`（AI 事前レビューの実行と、指摘を Jira のサブタスク1枚にまとめる補助ツール）→ 作成者が結果を確認して成果物を直す → `review-request`（人のレビューの依頼）
- `ai-pre-review`: 成果物の種別から、下記の種別ごとのレビュースキルを自動で選んで実行し、確認を得てから、指摘を Phase1.5 のタスク直下のサブタスク1枚（`AI事前レビュー（成果物名）`）にまとめて書く。忘れないための置き場で、承認の条件ではない
- `review-request`: 種別・リスク階層・観点の判定、Jira 起票（人のレビュー、ガイドライン差異チェック）、Teams「210_個人顧客サービス」に投げる連絡文の作成。AI 事前レビューは実行しない（`ai-pre-review` の結果を状況として読む）
- 種別ごとのレビュー: `design-doc-review` / `procedure-review` / `iac-review` / `guideline-review` / `openapi-review` / `app-code-review` / `env-config-review` / `record-review`
- `adr-review` は、このリポジトリに含めていない（決定記録のレビュー。別途用意する）
- レビュアーの名簿は、スキルに書かない。Confluence「Phase1.5 レビュー運用ルール（案）」の6章「レビュアー管理」が正本

運用の手順は、Confluence「Phase1.5 レビュー手順書」を参照する。

## セットアップ

### 事前に必要なもの

- Claude Code（CLI、またはデスクトップアプリの Code タブ。デスクトップ版は「デスクトップアプリで使う場合」を参照）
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

3. Claude Code を再起動し、`/` を入力して `ai-pre-review` と `review-request` が候補に出ることを確認する。

### デスクトップアプリで使う場合

Claude のデスクトップアプリ（Mac / Windows）の **Code** タブで使う手順。スキルの中身と置き場所は CLI と同じ。

1. **アプリを入れる**
   - https://claude.ai/claude-code/desktop-download からダウンロードする（macOS は Intel と Apple Silicon の両対応。Windows は x64 版。ARM64 の Windows は別のインストーラー）。
   - アプリを起動して Anthropic アカウントでサインインし、**Code** タブを開く。Pro、Max、Ultra、Team、Enterprise のいずれかの契約が要る。Code タブを使うだけなら、Node.js と CLI は要らない。
   - チャットのタブと Cowork のタブは、`~/.claude/skills/` を読まない。このスキルは **Code タブ**で使う。
2. **スキルを置く**
   - 上の「インストール」の手順 1〜2 と同じ。ターミナルで `git clone` し、`~/.claude/skills/` にコピー（またはリンク）する。ターミナルが使えないときは、`skills/` の中の各フォルダを、手で `~/.claude/skills/` にコピーしてもよい。
   - アプリの再起動は要らない（スキルのフォルダの変更は、セッション中に検知される）。出てこないときは、入力欄で `/reload-skills` を実行する。
3. **Atlassian の MCP をつなぐ**
   - 公式ドキュメントに、デスクトップアプリ向けの Atlassian の手順は書かれていない。次のどちらかで試し、**デスクトップアプリで接続できたかを、実機で確認する**。
     - アプリの設定の Connectors に Atlassian があれば、そこから追加して認証する。
     - ターミナルから、Atlassian の公式手順のとおりに追加し、Code タブのセッションで `/mcp` を実行して認証する。URL は Atlassian の公式ページ（https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/）で確認する。

       ```sh
       claude mcp add --transport http atlassian https://mcp.atlassian.com/v2/mcp
       ```
   - CLI で追加した設定が、デスクトップアプリの Code タブに共有されるかは、公式ドキュメントに記載がない。見えないときは、Code タブで新しいセッションを開く。それでも見えないときは、アプリを終了して開き直す。
4. **`gh` を入れる**: ターミナルで `gh auth login` を済ませる。Code タブのセッションで `gh auth status` が通ることを確認する。
5. **動作確認**: 作業フォルダを選んで新しいセッションを開き、入力欄で `/` を入力して `ai-pre-review` と `review-request` が出ることを確認する（**+** → **Slash commands** からも選べる）。`/ai-pre-review` または `/review-request` を実行すると、成果物の URL と Jira のチケットを尋ねられる。どちらも、確認で必ず止まるので、OK を出さなければ、Jira には何も作られない。

### 更新

- リンクで置いた場合: `git pull`
- コピーで置いた場合: `git pull` のあと、手順2のコピーを再実行する

### 動作確認

Claude Code で `/ai-pre-review`（または `/review-request`）を実行する。成果物の URL と、対応する Jira のチケットを尋ねられる。`ai-pre-review` は指摘の起票の確認、`review-request` は判定結果の確認で必ず止まるので、OK を出さなければ、Jira には何も作られない。

### うまくいかないとき

| 症状 | 確認すること |
| --- | --- |
| `/ai-pre-review` や `/review-request` が候補に出ない | `~/.claude/skills/ai-pre-review/SKILL.md`、`~/.claude/skills/review-request/SKILL.md` があるか。Claude Code を再起動したか |
| Atlassian に接続できない、権限エラー | `/mcp` で再認証する。Jira と Confluence のサイトに、自分のアカウントの権限があるか |
| デスクトップアプリで `/ai-pre-review` や `/review-request` が出ない | Code タブで開いているか（チャットと Cowork のタブは `~/.claude/skills/` を読まない）。`/reload-skills` を実行したか。新しいセッションを開いたか |
| デスクトップアプリで Atlassian が見えない | Connectors か `/mcp` で追加と認証をしたか。CLI で追加した設定が共有されるかは公式に記載がない。新しいセッションを開くか、アプリを開き直す |
| PR の成果物が読めない | `gh auth login` を済ませたか。対象のリポジトリを読める権限があるか |
| 決定記録（ADR）で `adr-review` が見つからない | このリポジトリには含まれていない。別途用意する |
