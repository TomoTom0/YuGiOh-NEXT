# 開発計画 (phase 一覧)

遊戯王NEXT の開発 phase、現 phase、各 phase の完了条件、次 phase への残件を 1 か所にまとめる。
根拠は `docs/dev/roadmap.md`、`docs/changelog/` (v0.3.0〜v0.7.2 と unreleased)、`configs/features.toml`、`docs/design/solo-practice.md`、tm の台帳、dev 履歴の PR 題名だけ。
記録から確定できない点は「不明」と書き、tm に起票する。作業履歴や経緯はここに書かない (tm の body へ)。

本プロジェクトに「フェーズ N」という正式な段階定義はない。release 版 (changelog) と roadmap の項目を phase として扱う。

## 1. 現 phase

**v0.7.x の保守段階。v0.7.2 (2026-09-17) が最新 release で、以降の変更は unreleased に溜まっている。次 phase の v0.8.0 は設計待ち。単位1 (履歴の記録) は実装後に revert されており、要件定義の決定事項 (D1〜D12) は確定済み (2026-12-20、工学側。実装は仕様化と単位ごとの tm 起票の後)。** (2026-12-20 時点)

- 根拠: `docs/changelog/README.md` の最新版が v0.7.2。`docs/changelog/unreleased.md` に TASK-494・495・504〜508・543・648・649 等の修正・内部改善が未 release で残る。dev の直近は conditions 移行 (TASK-489 の一部)・CI 整備 (TASK-650・651・654)・スラッシュコマンド (TASK-656) など保守・基盤整備。
- v0.8.0 (デッキレシピ差分履歴管理) は設計待ち。履歴の記録 (単位1) は PR #179 で実装・merge されたが、設計の確認を経ないままだったため PR #180 で revert された。要件定義 (目的・単位・要件・完了条件) は [`design/deck-recipe-history.md`](../design/deck-recipe-history.md) にあり、決定事項 D1〜D12 は 2026-12-20 に工学側で確定済み。次は仕様化と単位ごとの tm 起票 (TASK-676)。時期は未定。
- v0.7.3 相当の release は v0.8.0 の実装に先行させる (要件定義の D12 で確定)。時期・条件は TASK-677 で決める。

## 2. phase 一覧

| phase | 内容 | 状態 | 根拠 |
|---|---|---|---|
| v0.3.x | 独自デッキ編集画面・多言語対応基盤・オプションページ拡張 | release 済み (v0.3.0 2025-11-13、v0.3.1 2025-11-14) | changelog v0.3.0・v0.3.1 |
| v0.4.x | 検索・フィルター強化、ソート 7 種、カテゴリ/タグ自動分類、設定ダイアログ刷新 | release 済み (v0.4.0〜v0.4.5、2025-11-22〜11-30) | changelog v0.4.0〜、`design/archive/v0.4.0/` |
| v0.5.x | トースト通知、Promise タイムアウト、API レート制限キュー ほか | release 済み (v0.5.0〜v0.5.10、2025-12-02〜12-16) | changelog v0.5.0〜 |
| v0.6.x | Import/Export ダイアログ統合、サムネイルキャッシュ最適化、リミットレギュレーション (v0.6.12) | release 済み (v0.6.0〜v0.6.12、2025-12-18〜2026-08-28) | changelog v0.6.0〜v0.6.12 |
| v0.7.x | GENESYS を本番有効化 (v0.7.0)、Import/Export 刷新 (v0.7.1)、regulation 切替 (v0.7.2) | v0.7.2 まで release 済み。以降は unreleased | changelog v0.7.0〜v0.7.2、unreleased |
| v0.8.0 | デッキレシピ差分履歴管理 (履歴管理・差分表示) | 設計待ち。単位1 (履歴の記録) は #179 で実装後に #180 で revert。要件定義の決定事項は確定済み (2026-12-20、工学側) | roadmap、PR #179・#180、`design/deck-recipe-history.md` |
| 一人回し (practice) | 独自デッキ管理画面・一人で仮回し・2 デッキ同時 | 開発ビルドのみ (`practice = "dev-only"`)。release 時期未定 | roadmap、`configs/features.toml`、changelog v0.6.12 の [開発中] 表記 |
| 生成 AI 連携 (chat) | カードテキストのリンク化・シナジー強調 ほか | 本番無効 (`chat = false`)。公開準備中 | roadmap、`dev/feature/first-llm.md`、changelog v0.6.12 |

## 3. 各 phase の完了条件

プロジェクトに phase ごとの完了条件の定義はない。release 済みの phase は changelog への記載を完了の記録とみなす。計画中の phase の条件は未確定 (v0.8.0 は要件定義の決定事項が確定済みで仕様は未着手、一人回しと生成 AI 連携は不明)。

### release 済み (v0.3.x〜v0.7.x)

- 完了の記録: `docs/changelog/v<版>.md` の存在と changelog README の一覧。release 前に何を通すかの品質ゲートは `release-prep` skill 側にあり、本リポジトリの docs には記載がない。
- v0.4.0 の記録に「テスト全面修正 (370 件全て通過)」とある。他の版での同種の記録は版ごとに異なる。

### v0.8.0 (デッキレシピ差分履歴管理)

- 完了条件: 要件定義の決定事項は確定済み (2026-12-20、工学側)、仕様は未着手。[`design/deck-recipe-history.md`](../design/deck-recipe-history.md) に単位構成 (記録・差分表示・復元)・要件・完了条件と、確定した決定事項 D1〜D12 (v0.8.0 に含める単位は 1・2、記録の契機、保存先、復元の意味など) を記載 (TASK-676)。
- 実装の前提: 仕様化と単位ごとの tm 起票 (要件定義の確定は済み)。仕様を経ない実装はしない (#179 が #180 で revert された経緯)。

### 一人回し (practice)

- 完了条件 (production 公開の基準): 不明。`docs/design/solo-practice.md` は要件・操作設計を記述するが、公開の条件は書かれていない (TASK-678)。
- 現況: 開発ビルドで有効。関連する未解決の欠陥・デッドコードが tm にある (TASK-550・558・562・565・567)。

### 生成 AI 連携 (chat)

- 完了条件: 不明。`first-llm.md` は提案の優先度順一覧で、公開条件は記載がない (TASK-678 で practice と合わせて確認する)。

## 4. 次 phase への残件

| 残件 | 状態 | ID・根拠 |
|---|---|---|
| 次 phase (v0.8.0 含む) の定義・完了条件 | 要件定義の決定事項は確定済み。次は仕様化と単位ごとの tm 起票 | TASK-676、`design/deck-recipe-history.md` |
| unreleased (v0.7.3 相当) の release 方針 | 不明 | TASK-677 |
| practice / chat の production 公開条件 | 不明 | TASK-678 |
| conditions.toml corpus の test-structure 適合 | todo (移行 PR は多数 merge 済みだが tm は未完了のまま) | TASK-489 |
| CI の失敗伝播・build 型エラー解消 | 一部 merge 済み (#300・#302・#304・#305)、残りは進行中・未着手 | TASK-650・651・652・653 |
| スラッシュコマンドの整合 (数値・日付範囲、docs 実態合わせ) | 進行中・未着手 | TASK-656・658・663・666 |
| docs 索引と実ツリーの全面突合 | 未着手 | TASK-665・669 |
| practice 周りのデッドコード・経路欠落 | 未着手 | TASK-550・558・562・565・567 |
| README.md の機能ベース再構成 | 未着手 | TASK-531 |

上表は 2026-12-20 時点の `tm ls` に基づく。優先度の低い個別不具合 (TASK-333・352・353 など) は網羅していない。tm の正本を参照すること。

## 5. 更新方針

- phase の状態・完了条件・残件が変わったら、同じ PR でこの文書を更新する (`docs/README.md` 索引の更新方針に従う)。
- 記録から確定できない点は推測で埋めず「不明」と書いて tm に起票する。
