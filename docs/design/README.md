# 設計ドキュメント

機能設計と仕様に関するドキュメントです。

## ディレクトリ構成

- **[category/](./category/)** - カテゴリ・タグ機能
- **[functions/](./functions/)** - 各種機能仕様
- **[archive/](./archive/)** - 過去バージョンの設計資料
  - `v0.4.0/` - v0.4.0設計
  - `phase2.md` - Phase 2設計
  - `phase2-shuffle-feature.md` - シャッフル機能設計
  - `cache-db.md` - 旧キャッシュDB設計
  - `testing-strategy.md` - 旧テスト戦略

## ファイル

- [card-info-cache.md](./card-info-cache.md) - カード情報キャッシュ仕様
- [verify-conditions.md](./verify-conditions.md) - tests/design条件書検証script（verify-conditions.py）設計
- [option-page.md](./option-page.md) - オプションページ設計
- [search-condition.md](./search-condition.md) - 検索条件設計
- [search-condition-limit.yml](./search-condition-limit.yml) - 検索条件制限ルール
- [solo-practice.md](./solo-practice.md) - 一人回し機能 要件定義
- [solo-practice-tech.md](./solo-practice-tech.md) - 一人回し機能 技術設計
- [practice-slot-menu-redesign.md](./practice-slot-menu-redesign.md) - PracticeSlotMenuDialog リデザイン要件定義
- [practice-slot-menu-redesign-tech.md](./practice-slot-menu-redesign-tech.md) - PracticeSlotMenuDialog リデザイン技術設計
- [loader-early-loading-tech.md](./loader-early-loading-tech.md) - ロード画面の最初の描画前表示（loader.js 先行読み込み・TASK-510）技術設計
- [deck-recipe-history.md](./deck-recipe-history.md) - デッキレシピ差分履歴管理 (v0.8.0) 要件定義 (決定事項 D1〜D12 は確定済み (2026-12-20、工学側)。実装は仕様化と単位ごとの tm 起票の後、TASK-676)
