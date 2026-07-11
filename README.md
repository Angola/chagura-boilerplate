# <プロジェクト名>

<一言でこのプロダクトは何か>

> このリポジトリは [`chagura-boilerplate`](https://github.com/Angola/chagura-boilerplate)
> テンプレートから作成されています。**まずこの README を自分のプロジェクト用に書き換えてください。**
> テンプレート自体の使い方・設計思想は `docs/TEMPLATE_GUIDE.md` を参照（セットアップ後は削除可）。

## セットアップ（テンプレートから作成した直後にやること）

1. **プレースホルダを置換**（`<...>` を全文検索して置換）：

   | プレースホルダ | 意味 |
   | --- | --- |
   | `<プロジェクト名>` | プロダクト名／コードネーム |
   | `<owner>/<repo>` | GitHub のオーナー／リポジトリ名 |
   | `<一言でこのプロダクトは何か>` | この README / `PROJECT_STATUS.json` の 1 行説明 |

2. **リポジトリ設定**：`Settings > General > Pull Requests` で **Squash merging のみ** を許可する
   （バージョン自動採番 `version-bump.yml` がスカッシュコミットのメッセージ＝PR タイトルを前提にしているため）。
3. `CLAUDE.md` の「リポジトリ構成」を実際の構成に合わせて書き換える。
4. `PROJECT_STATUS.json` の `metadata`（project_name / owner / last_updated など）を埋める。
5. `docs/DESIGN.md` に §1 から実際のプロダクト定義を書く。
6. `VERSION` は `0.1.0` のまま開始（以降は GitHub Actions が自動更新するので手で触らない）。
7. 不要になった `docs/TEMPLATE_GUIDE.md` を削除する。

## 開発ルール

このリポジトリの開発ルール（ブランチ運用・バージョニング・ドキュメント・完了チェックリスト）は
**`CLAUDE.md`** に集約されている。作業前に必ず読むこと。

- **現在地** → `PROJECT_STATUS.json`（固定スキーマ・ツールから参照）
- **決定史（なぜ）** → `DECISIONS.json`（追記専用・撤回は `superseded_by`）
- **変更史（何を）** → `docs/CHANGELOG.md`（Keep a Changelog）
- **設計** → `docs/DESIGN.md` ／ **セキュリティ** → `docs/SECURITY.md`

## プロジェクト概要

<!-- ここから下を、このプロダクトの説明に書き換える。以下は雛形。 -->

### 何を作るか

<プロダクトの目的・解く課題・対象ユーザー>

### 技術スタック

<選定した技術。`docs/DESIGN.md` §2 と `PROJECT_STATUS.json` の tech_stack にも反映する>

### セットアップ / 開発

```bash
# 例: 依存インストール・起動手順など、技術選定後に記載する
```

### デプロイ

デプロイ手順は `docs/DEPLOY.md` を参照。
