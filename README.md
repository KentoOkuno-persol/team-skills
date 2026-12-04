# team-skills

Phase1.5 のレビュー運用で使う Claude Code のスキル。

- 入口: `review-request`（種別・リスク階層・観点の判定、Jira 起票、AI 事前チェックの自動実行）
- 種別ごとのレビュー: `design-doc-review` / `procedure-review` / `iac-review` / `guideline-review` / `openapi-review` / `app-code-review` / `env-config-review` / `record-review`
- `adr-review` は、このリポジトリに含めていない（決定記録のレビュー。別途用意する）
- レビュアーの名簿は、スキルに書かない。Confluence「Phase1.5 レビュー運用ルール（案）」の7章が正本

使うときは、`skills/` の中身を `~/.claude/skills/`（または各リポジトリの `.claude/skills/`）に置く。
