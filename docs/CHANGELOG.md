# Changelog

このプロジェクトの特筆すべき変更はすべてこのファイルに記録する。

- フォーマットは [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に準拠
- バージョニングは [Semantic Versioning](https://semver.org/lang/ja/) に従う
- バージョン番号・タグ・GitHub Release は GitHub Actions
  （`.github/workflows/version-bump.yml`）が `main` へのスカッシュマージごとに自動採番する
- 作業のたびに `Unreleased` セクションへ変更内容を追記すること（CLAUDE.md 参照）

## [Unreleased]

### Added

- `Template Init` ワークフロー（`.github/workflows/template-init.yml`）を追加。テンプレートから
  作成した初回 push で README をリポジトリ名だけの最小構成に書き換え、`VERSION` を `0.1.0` に
  リセットし、プレースホルダを置換して初期化コミットを積む（実行後に自身と `docs/TEMPLATE_GUIDE.md`
  ・初期化マーカーを削除）。
- 未初期化マーカー `.github/.template-init-pending` を追加。

### Changed

- `version-bump.yml` を、初期化マーカーが残っている間はバージョン bump しないようガード。
- テンプレートの VERSION ドリフト（テンプレ本体の bump 済みバージョンを引き継ぐ問題）とその
  リセット方針を `docs/TEMPLATE_GUIDE.md` / `README.md` に明記。

## [0.1.2] - 2026-07-11

### Added

- テンプレート利用ガイドを `docs/TEMPLATE_GUIDE.md` として分離（旧 README の内容）。

### Changed

- `README.md` を新規プロジェクト用のスケルトンに刷新（テンプレートから作成した repo が
  そのまま自分の README として使える形にし、セットアップ手順とプレースホルダ表を掲載）。

## [0.1.1] - 2026-07-11

### Added

- プロジェクトの初期セットアップ（boilerplate から生成）

### Changed

### Fixed
