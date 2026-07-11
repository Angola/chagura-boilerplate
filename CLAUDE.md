# CLAUDE.md — 開発ルール（<プロジェクト名>）

このリポジトリで作業するときは、必ず以下のルールに従うこと。
プロダクト仕様・アーキテクチャは `docs/DESIGN.md` を参照。

> このファイルは**ルールのハブ**。各ドメインの詳細（バージョン／変更履歴／セキュリティ／現在地）は
> 専用ファイルに一次情報を置き、ここからは方針だけを示す。

## リポジトリ構成

<!-- 実際の構成に合わせて書き換える。例:
- `apps/api/` — バックエンド
- `apps/web/` — フロントエンド
- `packages/` — 共有パッケージ
- `docs/` — 全プロジェクト横断のドキュメント（リポジトリ最上位に集約）
- ルート直下 — `CLAUDE.md` / `VERSION` / `PROJECT_STATUS.json` / `DECISIONS.json` / `.github`
-->

- **`docs/`** — 全プロジェクト横断のドキュメント・資料は**リポジトリ最上位の `docs/`** に集約する。
- **ルート直下** — `CLAUDE.md` / `VERSION` / `PROJECT_STATUS.json` / `DECISIONS.json` / `.github`。

## 出力・言語

- **応答・作業ログ・コミットメッセージ・PR は原則すべて日本語で書く**（ユーザーが別言語を指定したときのみ従う）。
- コード内の識別子や外部仕様に沿う固有名詞は英語のままでよい。

## ブランチ運用

1. **作業前は必ず `main` ブランチに切り替え、最新化してから作業ブランチを切る**
   ```bash
   git checkout main && git pull origin main && git checkout -b <branch-name>
   ```
2. `main` への直接 push は禁止。変更は必ず PR 経由で取り込む
3. **マージはスカッシュマージのみ**（Merge commit / Rebase merge は使わない）
4. PR タイトルは Conventional Commits 形式（`feat: ...` / `fix: ...` / `docs: ...` / `chore: ...`）。
   スカッシュマージ後のコミットメッセージがバージョン自動更新の判定に使われる（下記）

> 補足：PR は基本 open で作成する（draft にはしない）。

> **補足（プロジェクトごとに調整）**：上記は「`main` 一本＋作業ブランチ」の最小構成。
> リリースを段階管理したい場合は **`develop` ブランチ運用**（`develop` に集約 → `main` へリリース）にする選択肢もある。
> その場合は分岐元・PR 先を `develop` に読み替え、`version-bump.yml` の対象ブランチ（`on.push.branches`）や
> 自動デプロイ先も合わせて変更すること。**ここは各プロジェクトの規模・リリース頻度に応じて後で見直す前提**の項目。

## バージョニング（自動）

- バージョンは `VERSION` ファイルで管理し、GitHub Actions
  （`.github/workflows/version-bump.yml`）が `main` への push（＝スカッシュマージ）
  ごとに自動で bump・タグ付け・GitHub Release 作成を行う
- bump レベルの判定（コミットメッセージ＝PR タイトル由来）:
  - `BREAKING CHANGE` / `feat!:` 等の `!:` / `[major]` → **major**
  - `feat:` / `[minor]` → **minor**
  - それ以外（`fix:` / `docs:` / `chore:` 等） → **patch**
- 手動でタグを打たない・`VERSION` を手で書き換えない
- バージョン更新をスキップしたい場合はコミットメッセージに `[skip version]` を含める

## ドキュメント

- **ドキュメント・資料はすべて `docs/` 配下に書く**
- チェンジログは `docs/CHANGELOG.md`（Keep a Changelog 形式）。
  作業のたびに `Unreleased` セクションへ追記する
- `docs/` には最低限、以下のファイルを維持する:
  - `DESIGN.md` — プロダクト仕様・アーキテクチャ（一次情報）
  - `CHANGELOG.md` — チェンジログ
  - `CODE_READING.md` — コードリーディングガイド（構成・読み方）
  - `DEPLOY.md` — デプロイ手順
- **セキュリティの懸念事項は `docs/SECURITY.md` に書く**。
  新機能・変更でセキュリティ上の懸念が生じたら必ず追記する
- **作業完了時には、該当するドキュメントをすべて最新の状態にアップデートする**

### 記録の 3 分離（現在地 / 決定史 / 変更史）

役割の違う「記録」は 1 ファイルに混ぜず、次の 3 本に分ける（増え続ける履歴で現在地を汚さないため）:

- **現在地** — `PROJECT_STATUS.json`（固定スキーマの JSON・ツールから参照する。増え続けない）
- **決定史（なぜ）** — `DECISIONS.json`（固定スキーマ・**追記専用**。撤回は `superseded_by` に撤回先 DEC id）
- **変更史（何を）** — `docs/CHANGELOG.md`（Keep a Changelog・人が読む・リリース単位・Actions が自動繰り上げ）

`PROJECT_STATUS.json` と `DECISIONS.json` は固定スキーマ（`*.schema.json`）に適合する必要があり、
`.github/workflows/schema-check.yml` が PR ごとに検証する。

## テスト

- **作業完了前に必ずテストを実行し、全テストが通ることを確認する**
- 実装には必ずテストを書く。最低限、以下の観点をカバーすること:
  - **ユニットテスト** — モデル・サービス・関数単位の検証
  - **ユースケースのテスト** — 一連の業務フローの検証
  - **画面遷移のテスト** — E2E で主要導線の遷移を検証（UI がある場合）

## 作業完了チェックリスト

作業を完了とする前に、以下をすべて満たすこと:

- [ ] テストを書いた（ユニット / ユースケース / 画面遷移）
- [ ] 全テストを実行して通った
- [ ] セキュリティ上の懸念を `docs/SECURITY.md` に反映した
- [ ] 該当する docs（`DESIGN.md` / `CODE_READING.md` / `DEPLOY.md` ほか）を更新した
- [ ] `docs/CHANGELOG.md` の `Unreleased` に変更内容を追記した
- [ ] **`PROJECT_STATUS.json` を更新した**（下記「プロジェクトステータス」の必須ルール）
- [ ] 意思決定があれば `DECISIONS.json` に追記した（撤回は `superseded_by`）
- [ ] PR を作成した（スカッシュマージ前提・Conventional Commits 形式のタイトル）

## プロジェクトステータス（PROJECT_STATUS.json）— 必須ルール

- **`PROJECT_STATUS.json`（リポジトリ最上位）はプロジェクトの現在地を示す一次情報。**
  作業前に必ず読み、作業後に必ず更新する。固定スキーマ（`PROJECT_STATUS.schema.json`）に適合させること。
- **作業が完了して PR がマージされたら、必ず `PROJECT_STATUS.json` を最新化すること**（例外なし）。
  更新は変更を含む同じ PR に入れる（コードだけ変更して `PROJECT_STATUS.json` を放置しない）。
- 最低限、次のキーを実態に合わせて更新する:
  - `metadata.last_updated`（＋必要なら `status` / `updated_by`）
  - `current_summary` / `progress_overview` / `current_work` / `next_actions`
  - 完了した作業を `completed_work` に追記（date・version・work・result）
  - 未解決の問題を `open_issues`、解決した問題は `status` を `closed` に
  - `tech_stack` に変化があれば反映
  - `update_log` に1行追記
- **仕様・技術的な意思決定は `PROJECT_STATUS.json` ではなく `DECISIONS.json` に追記する**
  （既存の `decisions` は上書きせず新規オブジェクトを足す。撤回・変更は新規を足し、旧行の
  `superseded_by` に撤回先 DEC id を書く）。`DECISIONS.json` も固定スキーマ（`DECISIONS.schema.json`）に適合させる。
- 現状に合わない記述は放置せず必ず直す。
- 不明な情報は推測せず `unknown` と記録する。
- ステータスを一目で確認したいときは `/project-status` スキルを使う（読み取り＋報告のみ）。
