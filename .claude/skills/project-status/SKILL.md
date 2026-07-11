---
name: project-status
description: >-
  このプロジェクトの「今のステータス」を確認して報告する。PROJECT_STATUS.json（現在地）と
  DECISIONS.json（意思決定史）を読み、現在の VERSION・最新コミット・作業ブランチ・オープン PR/CI
  など生きたリポジトリの状態と突き合わせて、現在地・進捗・次のアクション・未解決課題を要約する。
  さらに PROJECT_STATUS.json が実態とズレていれば差分を指摘する。
  「プロジェクトの進捗」「ステータス確認」「今どこまで進んでる？」「project status」などで使う。
---

# プロジェクトステータス確認

このリポジトリの現在地を、一次情報 `PROJECT_STATUS.json` と生きたリポジトリ状態を突き合わせて
報告する。**このスキルは読み取り＋報告のみ。ファイルの変更・コミットはしない**
（更新が必要なら報告の最後に提案する）。

## 手順

1. **一次情報を読む**
   - 最上位の `PROJECT_STATUS.json` を読む（`metadata` / `current_summary` / `progress_overview` /
     `current_work` / `next_actions` / `open_issues` / `update_log`）。
   - `DECISIONS.json` の `decisions`（特に `superseded_by` が null の＝有効な決定）を読む。
   - 補助として `VERSION`、`docs/CHANGELOG.md` の `## [Unreleased]` と直近リリース節を読む。

2. **生きた状態を集める**（読み取りのみ）
   - バージョン: `cat VERSION`
   - 直近の履歴: `git log --oneline -8`、現在ブランチ: `git branch --show-current`
   - 作業ツリー: `git status --short`（未コミットの変更があるか）
   - テスト件数の目安: プロジェクトのテストディレクトリでテスト関数/ブロック数を数える
     （言語に応じて。例: `grep -rhoE "def test_|it\(|test\(" <test dir> | wc -l`）
   - オープン PR と CI（github MCP が使えるとき。ToolSearch で
     `mcp__github__list_pull_requests` / `mcp__github__pull_request_read` を読み込む）:
     オープン PR を列挙し、各 PR の check-runs（CI）結論を確認する。
     使えない場合はスキップし、その旨を明記する。

3. **突き合わせて要約する**（簡潔・日本語）
   - **現在地**: バージョン / `metadata.status` / `current_summary` の要点。
   - **エリア別進捗**: `progress_overview` を、生きた状態（テスト件数・最近マージされた変更）で補正して提示。
   - **直近の完了**: `completed_work` ＋ CHANGELOG の Unreleased/直近リリースから要点。
   - **進行中 / 次のアクション**: `current_work`・`next_actions`・オープン PR/CI 状況。
   - **未解決課題**: `open_issues`（status が closed のものは除く）。
   - **有効な決定**: `DECISIONS.json` のうち `superseded_by` が null の主要な決定。
   - **ドリフト指摘**: `PROJECT_STATUS.json` の記述が実態と食い違う箇所を列挙
     （例: `metadata.last_updated` や version が古い、完了済みが `completed_work` に無い、
     解決済みの課題が open のまま、決定が現在の方針と矛盾）。

4. **更新の提案**
   - ドリフトがあれば「`PROJECT_STATUS.json` を最新化しますか？」と提案する
     （CLAUDE.md のルール上、作業完了・マージ後は必ず更新するため）。
   - 実際の更新は別途、対象の変更と同じ PR で行う。更新後は固定スキーマに適合する必要がある
     （`.github/workflows/schema-check.yml` が検証）。

## 出力の形

- 見出し＋短い箇条書き＋必要なら小さな表。ターミナルで読みやすい範囲に収める。
- 数字（バージョン・テスト件数・PR 番号・CI 結論）は生きた状態から取った実測値を使い、
  推測が必要な箇所は「推定」と明示する。不明は `unknown`。
