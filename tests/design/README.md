# tests/design/ — conditions.toml 展開計画

## 背景

TASK-319で判明した問題: `docs/api/deck-detail-parser.md`にAIが実装から推測して書いた仕様記載に誤りがあり（例: モンスター/魔法/罠3セクションを「必須」と誤記載、実際は任意）、それを信じてテストを書くと「推測を推測で検証する」循環に陥っていた。

対策として、実装コード（一次情報）を人（AI含む）が直接読み、分岐・throw文・返り値を転記した`conditions.toml`を検証対象ファイルごとに作成し、テストは`[covers:<id>]`タグでこの条件をカバーしたことを明示する。試作として`tests/design/deck-detail-parser/conditions.toml`を作成済み（856行の実装から73条件、TASK-319）。

このREADMEは、src/配下219実装ファイル（下記「対象範囲の現状」参照。試作済みのdeck-detail-parser.tsを含む）のうち、残り218ファイルへの展開計画を定める。TASK-321で作成、TASK-322でcodexレビュー済み（指摘反映はTASK-324）。母数219は`find src -type f \( -name "*.ts" -o -name "*.vue" \) | grep -v -E '\.test\.|\.spec\.|__tests__'`の出力に基づく（このコマンドの再実行で常に検証可能）。

## 対象範囲の現状

```
src/ 実装ファイル: 219 (*.test.ts等のテストファイルは除く。型定義ファイルは含む＝下記types/19のうちロジックを持たないものはTier対象外として扱う)
  components/    57
  utils/         53
  content/       24
  composables/   20
  types/         19  ← ロジックを持たない型定義のみなら対象外
  options/       15
  services/       8
  api/            7
  stores/         6
  constants/      5  ← ロジックを持たない定数のみなら対象外
  styles/,popup/,config/,background/ 各1

scripts/ 実装ファイル: 上記src/計画の対象外。ただしテスト・検証基盤のコードは
個別に条件化する（例: scripts/debug/setup/lib/browser-config.sh → browser-config/。TASK-466）
```

全ファイルへの展開は非現実的な工数（試作1ファイル=856行で73条件、相応の読解時間を要した）。優先順位付けと機械抽出の併用で工数を抑える。

## 1. 優先順位基準

以下の順で階層化する。同一階層内はファイルサイズ（行数）が大きい＝分岐が多いものを優先。

### Tier A（最優先）: 「推測混入リスクが高い」かつ「バグ影響が大きい」

ディレクトリ単位だけでなく、以下の**性質基準**のいずれかに該当するファイルをTier Aとする（ディレクトリ横断で判定する）:

- 既存テストが `docs/api/*.md` や記憶ベースで書かれている疑いのあるファイル（= 一次情報を読み直さずに書かれた可能性があるもの）
- `tests/README.md`記載の「重要なテスト対象」関連ファイル: 型ガード(`type-guards.ts`)、DOM操作(`safe-dom-query.ts`)、デッキimport/export、PNG metadata、URL state、シャッフル
- パーサー系(`content/parser/*`)・API系(`api/*`)・store系(`stores/*`): 分岐が多く、誤りがユーザーに直接影響する
- **外部I/O・永続化・キャッシュを伴うファイル**: `chrome.storage`/`localStorage`/IndexedDB操作、外部fetch（`src/services/`, `src/background/`含む）— 失敗時の挙動が推測で書かれやすく実データで壊れやすい
- **非同期処理・リトライ・競合状態を含むファイル**: Promise chain、リトライロジック、レースコンディション対策コード
- **データ破壊を伴う処理**: デッキ削除・上書き・マイグレーション等、誤りが不可逆な影響を与える処理
- **権限・設定判定を伴うファイル**: `src/config/`、機能フラグ判定

行数降順は同一階層内の着手順を決める補助指標に留め、変更頻度・過去の障害履歴（tm closed/doneの中の「バグ」「修正」系タスクが指す実装）・外部依存の有無を優先指標とする。

対象ディレクトリ目安: `src/content/parser/`, `src/api/`, `src/stores/`, `src/services/`, `src/background/`, `src/config/`, `src/utils/`のうちdeck-import/export・png-metadata・url-state・deck-cache・unified-cache-db等の中核ユーティリティ

### Tier B: ロジックを持つがTier Aほど影響範囲が広くない

- `src/composables/`（Vue composable、状態管理ロジックあり）
- `src/utils/`の残り（フォーマッタ・変換系等、局所的なロジック）
- `src/content/`の残り（DOM操作系だがparser以外）
- `src/services/`のうち、上記Tier A性質基準（外部I/O・永続化・非同期リトライ等）に該当しないもの

### Tier C: 低優先

- `src/components/`, `src/options/components/`: Vueコンポーネントは大半がtemplate/表示ロジックで、条件分岐は限定的。ロジックを持つ`<script setup>`部分のみ対象とし、templateのv-if等は「表示条件」として簡潔に記載する程度に留める
- `src/popup/`

### 対象外（conditions.toml不要）

- `src/types/`: 型定義のみでロジックを持たないファイルは対象外。型ガード関数(`type-guards.ts`)のような実行時ロジックを含むものはTier A
- `src/constants/`: 定数定義のみのファイルは対象外
- `src/styles/`, `shims-vue.d.ts`

## 2. 条件粒度の基準

過剰な分岐列挙（trivialなnull連鎖チェック等の機械的網羅）を避け、以下を条件として書き出す:

- **書く**: 意味のある分岐（throw条件、早期return、異なる返り値を生む条件分岐、副作用の有無が変わる条件、デフォルト値のフォールバック）
- **書く**: 「入力Aの場合はBを優先しCは無視する」のような優先順位・排他条件
- **書かない**: 型システムで保証済みの分岐（TypeScriptのnarrowingで到達不能なelse等）
- **書かない**: 単純なgetter/setterやprops受け渡しのみのVueコンポーネント全体
- **書かない**: ログ出力のみで、返り値・副作用・処理継続の有無に差が無い分岐（例: 単なる`console.debug`呼び出し）
- **書く**: ログ出力を伴うが、その後に行を捨てる／処理をスキップする／異なる値を返す等、返り値や副作用に差が生じる分岐（例: `console.error`後に該当データを結果から除外する等）。ログの有無ではなく、その前後で挙動が分岐するかどうかで判断する

（TASK-322のcodexレビューで、旧基準「ログ出力のみの分岐は書かない」は`console.error`後にデータを破棄する分岐まで除外してしまう危険な表現だったため修正）

目安: deck-detail-parser.tsの実績（856行/73条件 ≈ 12行に1条件）はDOM検証+パース処理という分岐密度が高いファイルの数値であり、他ファイルでそのまま目標値にはしない。ファイルの性質（分岐密度）に応じて可変とし、無理に条件数を稼がない。

## 3. 機械抽出（AST解析）との役割分担

TASK-319での確認事項: AST解析で機械的に作れるのは以下の骨格まで。

- throw文の一覧（メッセージ文字列付き）
- 早期return（ガード節）の一覧
- 関数引数のデフォルト値
- switch/case、単純なif-elseの分岐点リスト

これらは**下書き（骨格）**として自動生成し、人（AI）が以下を追記する形にする（AST単体では条件のgiven/expectの意味付けができないため）:

- 分岐に至る具体的な`given`条件（どんな入力・状態のときか）
- 複合条件（`&&`/`||`の組み合わせ、ループ内条件、非同期処理の競合条件等）の意味
- `expect_throw`/`expect_return`/`expect_no_throw`等の期待値

TASK-322のcodexレビューで「導入要否を後で判断」では219ファイル展開時の抜け（TASK-324で判明したhead/body要素なしthrowの条件化漏れ等）を防げないと指摘された。そのため、Phase 2（Tier A展開）着手前に、最低限以下の機械抽出をスクリプト化する:

- 対象ファイルのexport関数一覧
- 各関数内のthrow文・return文・if/switch分岐点の一覧（骨格のみ、given/expectは付けない）
- `conditions.toml`の`target_function`に存在するが、実装側のexport関数一覧には対応する条件が1件も無いもの（条件化漏れの検出）

このスクリプトはTASK-323（展開実行）着手前に用意し、各ファイルの`conditions.toml`作成後に実行して「throw文はあるが条件化されていない」等の抜けを機械的に検出する運用とする。

## 4. 検証タイミングと方法

条件を書いただけでは「実装から読み取った条件」の正しさが担保されない（AIの誤読リスクは残る）。以下の手順で検証する。

1. 対象ファイルの`conditions.toml`を作成（実装コードを直接読んで転記、docs/*.mdは参照しない）
2. 既存テストに`[covers:<id>]`タグを付与、または不足分を新規テストとして追加
3. `tests/sample/`・`tests/combine/data/`の実HTML/実データ、またはユニットテストのfixtureで実際にテストを実行し、`expect_throw`/`expect_return`等が実装の実挙動と一致することを確認する（推測で書いた場合はここで不一致が検出される）
4. 全件PASSしたファイルのみ「検証済み」とし、`conditions.toml`の`[meta]`に検証情報を追記する運用とする

TASK-322のcodexレビューで、`verified = true`という単一フラグ（ファイル単位・手動運用）は「タグだけ付けて検証済みと自称できてしまう」弱点を指摘された。そのため`[meta]`には以下を記録する:

```toml
[meta]
feature = "..."
source_file = "src/..."
verified = true
verified_at = "2026-08-05"       # 検証を実施した日付
verified_by = "claude" | "human" | "codex"  # 誰が検証したか
test_command = "mise run test:vitest -- tests/unit/parser/deck-detail-parser.test.ts"  # 実行して全件PASSしたコマンド
source_hash = "<git blob hashやcommit hash等>"  # 検証対象にした実装のバージョン。以降このハッシュから実装が変わっていれば再検証が必要と判断できる
```

さらに、3節のAST抽出スクリプトによる「未カバーtarget_function検出」と、`[covers:<id>]`タグが実際に全conditionを網羅しテストがPASSしているかのチェックを、Phase 2着手前にCI（`mise run test:vitest`実行フロー、またはlint相当のチェックスクリプト）に組み込む。これが無い間は`verified = true`は自己申告に留まる点に留意する。

このチェックスクリプトはTASK-480で実装済み: `uv run python scripts/design/verify-conditions.py`（coversタグdangling検出・網羅検査・schema検証・excluded構造検証・source_lines自動同期。設計: `docs/design/verify-conditions.md`）。legacy形式source_lines（実装行番号参照）のcorpus移行はTASK-489で実施する。

DOM構造に依存しないロジック（純粋関数のutils等）は該当するユニットテストの実行のみで足り、HTML fixtureは不要。

## 5. 進め方（フェーズ）

| フェーズ | 内容 | 対象 |
|---|---|---|
| Phase 0（完了） | 試作・手法確立 | deck-detail-parser.ts |
| Phase 1（完了） | TASK-321計画のcodexレビュー | 本ドキュメント + Phase 0成果物 |
| Phase 1.5（完了） | codex指摘の反映（TASK-324）+ AST骨格抽出スクリプトの最小実装（TASK-325） | 本ドキュメント・試作conditions.toml・`scripts/design/extract-ast-skeleton.ts` |
| Phase 1.6（完了） | Tier A候補から3ファイルを試行し、粒度・検証フロー・AST抽出の有効性を再調整（TASK-326） | `tests/design/forbidden-limited/`, `tests/design/url-state/`, `tests/design/card-detail/` |
| Phase 2 | Tier A本展開 | parser/api/stores/services(外部I/O系)/background/config/中核utils |
| Phase 3 | Tier B展開 | composables/残りutils/content |
| Phase 4 | Tier C展開（必要な範囲のみ） | components（script setupのロジック部分のみ） |

codexレビューの結論（TASK-322）: 「この計画のまま全体展開に入るのはまだ早い。母数修正・coverage/verifiedの自動検査・AST骨格抽出の最小実装・試作conditionsの抜け修正を済ませ、その後Tier Aを数ファイルだけ追加試行して粒度を再調整する進め方が安全」。Phase 1.5/1.6はこの指摘を反映したステップ。

Tier C（Vueコンポーネント57+15ファイル）は工数対効果が低いため、全件展開ではなく「過去にバグが出た/複雑な条件分岐を持つコンポーネントのみ」に絞る運用とする。展開要否はTier A/B完了後に改めて判断する。

### Tier C着手の実績（2026-09-13時点・TASK-331）

Tier A/Bの実質完了（残りはロジック薄い要確認ファイルのみ）を受けてTier C着手を判断。棚卸し（バグ履歴×script複雑度）の結果、以下を条件化済み:

- hover-tooltip: 1件目（fail 0達成の実証例）
- load-dialog: TASK-479トピック4（29条件+excluded 6件）
- deck-edit-layout: TASK-331/487/462統合（100条件+excluded 10件・旧40it実装非検証テストをtests/unit/content/deck-edit-layout.test.tsへ全廃再設計・E2E 8ファイルへcovers付与・verified記録済み）。Tier C最大ファイル（script 969行）での実例。上記件数は2026-09-13時点。その後TASK-493で4条件を取り下げ、TASK-642（2026-11-29）でDeckSectionへのcards受け渡しの2条件をdeck-sections-receive-no-cardsの1条件に置き換えた（2026-11-29時点: 95条件+excluded 12件）
- category-dialog: TASK-488（16条件+excluded 6件・旧21it中19itの実装非検証テストを廃しtests/unit/components/CategoryDialog.test.tsを17itへ全面再設計・全it covers付き・verified記録済み）
- import-export-dialog: TASK-500（42条件+excluded 9件・unitテスト未存在のためtests/unit/components/ImportExportDialog.test.tsを43itで新規作成・全it covers付き・verified記録済み）。CSV/TXTエクスポート・インポートプレビューの2タブ構成で、依存モジュール（deck-import/deck-export/create-deck-recipe-image）はmock差し替えで委譲条件のみ検証
- image-dialog-layout: TASK-511（10条件+excluded 3件・テスト先行で実装前に条件書・テスト作成→実装後にverified記録）。ImageDialog.vueから位置・サイズ計算を純関数src/utils/image-dialog-layout.tsへ抽出したもの（抽出元はTier C componenteだが条件書の対象はutils）。結合挙動（popupStyle反映・position:fixed化・resizeリスナ）はtests/unit/components/ImageDialog.test.tsでcoversタグなしに検証
- image-dialog-component: TASK-572（Tier C第23号・17条件+excluded 5件・既存tests/unit/components/ImageDialog.test.tsへcoversタグを付与し不足分11itを追加・全it covers付き・verified記録済み）。ImageDialog.vue本体（730行）のscriptロジック（初期化と設定の検証付き復元/保存・プレビュー再生成のgeneration token・QR/Sideトグル・フッターdebounce・ダウンロードの引数と成否分岐・閉じる流れ・レイアウト結合）。レイアウト計算本体はimage-dialog-layout条件書、起動側はimage-dialog条件書へ委譲。feature名は起動側（content/deck-recipe/imageDialog.ts）と分けるためimage-dialog-componentとした
- search-filter-dialog: TASK-504（30条件+excluded 17件・旧8it中4itの実装非検証テストを廃しtests/unit/components/SearchFilterDialog.test.tsを30itへ全面再設計・全it covers付き・verified記録済み）。removeHeaderChipへspellType/trapType case追加のバグ修正を実施済み（TDD red→green）。履歴実行のstructuredClone回帰（Vue reactive proxyへのDataCloneError・git e18997b起因）はtoRaw併用で解消済み。executeHistorySearch冒頭の範囲外indexガードは到達不能な防御コードとして条件から除外（2026-10-27 codexレビュー指摘。公開経路の相当挙動はhistory-execute-unknown-item-is-noopが検証）。TASK-508で33条件化（世代ガード系3条件を新設・lacks-generation-guardをrespectsへ改名）
- filter-tab: TASK-505（Tier C第6号・38条件+excluded 7件で全面条件化・tests/unit/components/FilterTab.test.tsを53itへ展開・全it covers付き・verified記録済み）。TASK-506テスト先行Phaseの最小4条件（id維持）を土台に、template配線の表示契約（カードタイプ/レベル/リンク/Pスケール/ATK・DEF/発売日・選択済みchip）とemit透過ラッパー15イベント（引数形状別8条件へ集約・it.each集約）、ローカルscript分岐（activeStatTab・maxDate・種族/モンスタータイプラベルフォールバック）を条件化。読み取り系8関数の内部挙動はuse-filter-logic条件書（38条件）が保証するため二重条件書せず配線のみ。条件書作成中にuseFilterLogic#isFieldDisabledのcardType推論フォールバックがstore経由では到達不能（exclusionResultのfieldStatesがcreateInitialResultで全フィールド事前登録されるため）であることを確認し、該当条件の記載を実態に合わせた
- deck-metadata: TASK-532（Tier C第7号・28条件+excluded 6件で全面条件化・旧7itの実装非検証テストを廃しtests/unit/components/DeckMetadata.test.tsを28itへ全面再設計・全it covers付き・verified記録済み）。DeckMetadata系1/4ファイル目の親コンポーネント。子5種（DeckMetadataHeader/TagDialog/CategoryDialog/DeckMetadataTags/DeckMetadataDescription）はカスタムstub（propsをdata属性描画+操作ボタンでemit）で配線のみ検証し内部挙動は各子の条件書（category-dialog既存・他は第8号以降）へ委譲。template配線5条件（子props初期値・??フォールバック・tagList変換・deckCardRefs連結・deckCards重複cid除去/不在スキップ）+onMounted 5条件（メタデータロード・categoryLabelMap構築・非ja stale時ローカライズ更新とja/新鮮時スキップ・更新失敗時維持）+watch同期4条件（スカラー再同期・カテゴリ/タグIDフィルタのロード済み/未ロード分岐）+更新関数12条件（toggle/select型ガード有効無効/comment v-model/categories/tags更新のマッチング呼否・remove不在ID noop）+ダイアログ表示状態2条件。deck-metadata-loader/language-detector/unified-cache-dbはmodule mock、pinia実物
- tag-dialog: TASK-551（Tier C第9号・27条件+excluded 9件・unitテスト未存在のためtests/unit/components/TagDialog.test.tsを27itで新規作成・全it covers付き・verified記録済み）。DeckMetadata系3ファイル目のTagDialog（975行）。選択/emit 6条件+modelValue同期（配列置換/deep watch）2条件+再オープン時のフィルタ・検索リセット（グループタブは維持）2条件+グループタブ/グループ順ソート/検索/フィルタ合成4条件+枚数フィルタ10条件（attr・raceの1/4基準と神属性・幻神獣族の1枚特例、others常時除外、type固定7枚基準、エクストラ系はエクストラ7枚基準、モンスター0枚時はattr/raceが全表示される現行挙動を含む）+ラベルフォールバック/data-type導出/属性アイコン3条件。tag-master-data/image-utilsは実物で呼び出し結果のUI反映のみ検証し、関数本体は各モジュールへ委譲。作業中に発見した到達不能分岐（race枚数フィルタのcreatorgod特例はTAG_ID_TO_RACEに対応IDが無い）とモンスター0枚時の表示の意図確認はTASK-552/TASK-553へ分離起票

- deck-metadata-header: TASK-544（TASK-331 Tier C第8号・23条件+excluded 7件・旧4itをDeckMetadataHeader.test.tsの46itへ全面再設計・全it covers付き・verified記録済み）。DeckMetadata系2/4ファイル目のHeader（806行）。computed/lifecycle/外クリック/dropdown開閉/select emit（'-1'未設定を含む）/align-right位置調整/メニュー読取/デッキコード発行・コピー/dno watch/auto系/template表示を条件化。deckType '-1'非対称はTASK-545で解消済み。到達不能だったalign-right位置調整はTASK-546でadjustAlignRightのref解決をnextTick後に修正して有効化し条件化（src変更あり・source_hash更新）
- deck-metadata-tags: TASK-554（TASK-331 Tier C第10号・7条件+excluded 4件・unitテスト未存在のためtests/unit/components/DeckMetadataTags.test.tsを12itで新規作成・全it covers付き・verified記録済み）。DeckMetadata系4ファイル目のTags（177行・表示専用）。タグチップ描画（modelTags順・チップ全体はタグ→カテゴリ順）1+data-type導出3（getMonsterTypeFromLabel実物でfusion/synchro/xyz/link/ritual/pendulumの6種・tagId不在時の空テキスト/空data-type・タイプ名不含ラベルの空data-type）+カテゴリチップ描画（modelCategories順）1+catIdフォールバック1+空モデル1。tag-master-dataは実物で呼び出し結果のUI反映のみ検証し関数本体は委譲。defineEmitsのremove-tag/remove-categoryが一度もemitされず親DeckMetadataの削除ハンドラ（実装済み）がデッドコードになっている不具合疑いはTASK-555へ分離起票
- deck-metadata-description: TASK-556（TASK-331 Tier C第11号・5条件+excluded 4件・unitテスト未存在のためtests/unit/components/DeckMetadataDescription.test.tsを9it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。DeckMetadata系5ファイル目（最終）のDescription（104行・v-model制御textarea）。初期表示1（computed getがprops.modelValueを返す＝ローカル状態なし）+文字数カウント1（${modelValue.length}/${COMMENT_MAX}・COMMENT_MAXはDECK_FIELD_LIMITS実物=2000から期待値を組み立て）+入力emit1（1 inputで1回・入力全文payload・制御コンポーネントのためemitペイロードを検証）+親prop更新の表示反映1（textarea値と文字数カウントの両方）+maxlength属性1（'2000'）。DECK_FIELD_LIMITSは実物でUI反映のみ検証し定数本体は委譲。ラベル/placeholder固定文字列は状態分岐なしのためexcluded。不具合疑いなし（分離起票なし）
- practice-zone-row: TASK-557（TASK-331 Tier C第12号・3条件+excluded 3件・unitテスト未存在のためtests/unit/components/PracticeZoneRow.test.tsを7it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント1ファイル目のZoneRow（33行・row propとdefault slotのみの表示ラッパー）。静的基底クラス1+row-Nクラス1（他rowクラスの排他含む）+default slotの描画位置1。scoped SCSS・defineProps宣言はexcluded。本コンポーネントはsrc内のどこからもimportされていない未使用コンポーネント（PracticeFieldが同等の行構造を自前で描画）であることを発見し、統合または削除の整備はTASK-558へ分離起票（利用経路はexcludedに記録）
- practice-drag-overlay: TASK-559（TASK-331 Tier C第13号・8条件+excluded 4件・unitテスト未存在のためtests/unit/components/PracticeDragOverlay.test.tsを13itで新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント2ファイル目のDragOverlay（102行・props/emitsなし、usePracticeDragState購読とoverlayStyle computedのみ）。非ドラッグ時非表示1+メイン画像src2（draggingImageUrl優先／null時はchrome.runtime.getURLの裏面へfallback）+裏向き重ね画像2（draggingFaceDown∧表面画像あり∧裏面と異なる場合のみ表示／他ケースは非表示）+スタックプレビュー矩形1（draggingStackTop null/true/false）+overlayスタイル2（left/top=pos-offset・width/height=cardSize・pos更新の反応反映／transform回転有無・transformOrigin=offset）。composable本体はuse-practice-drag-state条件書へ委譲しテストでもモックしない。overlayStyleの静的定数部とscoped SCSSはexcluded。不具合疑いなし（分離起票なし）
- practice-shared-emz-row: TASK-560（TASK-331 Tier C第14号・5条件+excluded 4件・unitテスト未存在のためtests/unit/components/PracticeSharedEMZRow.test.tsを5itで新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント3ファイル目のSharedEMZRow（122行・props/emitsなし、実storeとcomposable経由でPracticeSlot 2件へ描画・転送）。EMZスロット2件のprops束縛1（zones.extraMonster[i]・zone/slot-index/stack-direction・cardSize、store更新の反映含む）+根源要素CSS変数1（practiceCardSizePixels・設定変更で 36/53→60/88）+card-action転送1（executeAction(action, cardId, 0)）+card-drop転送1（handleCardDrop・targetZone=extraMonster/targetSlotIndex=i/fieldIndex=0、fromZone/fromSlotIndexは不転送）+deck-card-drop転送1（handleExternalCardDrop・同コンテキスト）。PracticeSlotはカスタムstub、転送先composableはmodule mock、storeは実物。hovered1（代入のみで未読）は観測不能な内部状態としてexcluded。不具合疑いなし（分離起票なし）
- practice-slot-controls: TASK-561（TASK-331 Tier C第15号・10条件+excluded 3件・unitテスト未存在のためtests/unit/components/PracticeSlotControls.test.tsを17it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント4ファイル目のSlotControls（123行・props駆動の表示専用、store非依存）。表示可否1（visible=falseで非描画・true化で描画）+deck構成1（Draw/Shuffleの順・mdiアイコン）+draw無効化1（deckEmpty=trueのみ）+shuffle無効化1（length<=1、境界含む）+deck emit1（draw/shuffleDeck）+extraトグル表示1（revealExtraでtitle Reveal/Hide・mdiEye/mdiEyeOff切替）+extra無効化1（length=0）+extra emit1（revealExtraToggle）+他ゾーン1（クイックアクション0件・メニューのみ）+メニューemit1（open-menu）。クリックの.stop修飾子は親側統合挙動としてexcluded。不具合疑いなし（分離起票なし）
- practice-card-stack: TASK-563（TASK-331 Tier C第16号・10条件+excluded 4件・unitテスト未存在のためtests/unit/components/PracticeCardStack.test.tsを22itで新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント5ファイル目のCardStack（185行・DeckCardラッパー）。ルートclass・サイズ1（direction-<生prop>クラス+cardWidth/Height、directionクラスに対応するSCSSルールは無く配置はinline styleが担う）+可視カード選択2（通常: 末尾maxVisible件キャップ／deck・extra裏向きモード: 表向きの両端・片端・無しの選択とforceRevealでの回避）+DeckCard props1（uuid=instanceId ?? ''含む）+オフセットstyle1（effectiveDirection優先: deck両端表向きはright-up・片端はnone）+バッジ1（総件数・0件で非表示）+転送4（card-click／practice-action→card-action／practice-dragstart同名／practice-dragend→card-dragend）。DeckCardはカスタムstub。defineEmitsのcard-dragstart/practice-action/practice-dragendが未emitで、特にcard-dragstartは親PracticeSlotがlistenするのに発火せずドラッグ開始経路が死んでいる疑いをTASK-562へ分離起票。dragOver prop（未使用）もexcluded
- practice-control-panel: TASK-564（TASK-331 Tier C第17号・7条件+excluded 4件・unitテスト未存在のためtests/unit/components/PracticeControlPanel.test.tsを9it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント6ファイル目のControlPanel（245行・fieldIndex propのみ、practice store実物へ呼び出し・表示）。アクションボタン1（Draw/Draw 2/Shuf H/Shuf EXがstoreアクションへfieldIndexを転送、fieldIndex=0/1両方で検証）+2Pボタン3（fieldIndex=0のみ表示／twoDeckModeでtitle切替とactive／クリックでtoggle-two-deck emit）+ゾーン件数1（7行がfieldIndexでzones/zones2を切替、EMはextraMonster.flat()）+selectedクラス1+ゾーン行クリック1（selectZone(ゾーン名のみ)）。storeは実物、アクションはspyで引数観測、表示は状態seedで検証。不具合疑いなし（分離起票なし）
- practice-zone-info-panel: TASK-566（TASK-331 Tier C第18号・11条件+excluded 5件・unitテスト未存在のためtests/unit/components/PracticeZoneInfoPanel.test.tsを23it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント7ファイル目のZoneInfoPanel（316行・propsなし、store選択状態を購読）。未選択表示1+ヘッダー1（ZONE_LABELS全10ゾーン・getCards件数）+CardList props1（unique-id=zone-<zone>-<slotIndex>・force-reveal常時true）+ソートorder受け渡し1（deck/extraはdeckSortMode初期fa-br_asc・update:sort-orderで更新、他はactual_asc固定）+ソート素通し1（非deck／actual／全表向き）+dragstart2（uuid→カード解決・setDragData・startDrag・dragstart emit／未知uuidは無発火）+dragend1+practice-action転送3（moveToHand/moveToDeckBottomのmoveCard引数・対象外と未知uuidは無呼び出し）。CardListはカスタムstub、storeとdrag状態は実物。選択中カードのアクション経路（selectedPracticeCard/handleAction/getCardActions/emit action）はtemplateにUIが無く到達不能なデッドパスとしてTASK-565へ分離起票。レシピcomparatorの順序はdeck-card-sorter条件書へ委譲
- practice-player-panel: TASK-568（TASK-331 Tier C第19号・7条件+excluded 4件・unitテスト未存在のためtests/unit/components/PracticePlayerPanel.test.tsを12it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント8ファイル目のPlayerPanel（319行・propsなし、practice/deck-edit両storeの状態を表示）。P1デッキ名1（getDeckName・空で(No Name)）+P1プレビュー1（deckInfo.dnoのサムネイル有無）+P1ボタン群1（open-deck/save-deck[0]/resetPractice(0)/hard-reset emit）+P2未初期化1（(No Deck)・3ボタンdisabled・Openはopen-deck-p2 emit）+P2デッキ名とクリア1+P2プレビュー1（p2DeckDnoのサムネイル）+P2ボタン群1（open-deck-p2/save-deck[1]/ResetとHard Resetの双方がresetPractice(1)直呼び）。両store実物、resetPracticeはspy。P2 Hard Resetだけemitでない非対称はTASK-567へ分離起票。load-deck-p2はTASK-550の判断待ち論点として条件化対象外（excludedに記録）
- practice-slot: TASK-569（TASK-331 Tier C第20号・12条件+excluded 5件・unitテスト未存在のためtests/unit/components/PracticeSlot.test.tsを34it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント9ファイル目のSlot（333行・ドロップ受け入れと四分円オーバーレイ）。ルート状態・空表示1（has-cards/is-empty・'0'ラベル）+CardStack props1（dragOverの追随含む）+slot-click1+カードイベント転送1（4イベント同引数）+四分円構成1（deck 3件/extra 2件/空 2件/有 4件・gyは非表示）+四分円active系1（dragQuarter一致・span-fullは上下のみ・active-facedownは裏向き予測）+faceDown通知1（deck上下・gy常時false・他は下のみtrue）+stackTop通知1（ゾーン・有無・位置の規則表）+dragleaveリセット1+drop転送2（practice系はcard-dropに元zone/slotIndexとdraggingPos由来dropPos・deck系はcid/ciid文字列化）+drop無視1（データなし・無効zone・emptyカード）。CardStackはカスタムstub、composableとdrag-dataガードは実物、ドラッグイベントは実要素dispatch+dataTransfer付与で再現。不具合疑いなし（分離起票なし）
- practice-hand-area: TASK-570（TASK-331 Tier C第21号・12条件+excluded 4件・unitテスト未存在のためtests/unit/components/PracticeHandArea.test.tsを23it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント10ファイル目のHandArea（433行・手札/Tempの2領域とドロップ）。レイアウト2（2Pモードはtwo-deck-modeクラス+Temp→Hand横並び／通常はreversedで順序入替）+カード描画2（hand/tempのDeckCard props、tempは有件時のみ）+カードサイズfallback1（両props指定時のみ・他はsettings 36x53）+gap計算1（1件/8件は2px・10件は-4px）+drag-overクラス1（手札→Tempの切替とleave解除）+手札カード上drop2（insertIndexはカード左右で index/index+1・deck系も同計算）+領域drop2（手札領域はcard-drop/deck-card-drop・Temp領域はtemp-系、固定dropPos）+カードイベント転送1（practice-dragstartは (card, event) へ変換）。DeckCardはカスタムstub、settings storeとdrag-dataガードは実物。不具合疑いなし（分離起票なし）
- practice-field: TASK-571（TASK-331 Tier C第22号・12条件+excluded 5件・unitテスト未存在のためtests/unit/components/PracticeField.test.tsを22it（it.each展開含む）で新規作成・全it covers付き・verified記録済み）。Practice系Vueコンポーネント11ファイル目（最終）のField（538行・全ゾーン配置とイベント束ねの統合コンポーネント）。DragOverlay表示1（fieldIndex=0のみ）+初期化ゲート1（initialized/initialized2・field-opponent）+カードサイズ・CSS変数1（通常はpracticeCardSize、2P時は2P用）+EMZ行1（hideEMZで非表示・2P時はP2 banishが先頭に4件）+スロット束縛1（ゾーン別props規則・fieldIndexでzones切替）+コントロール表示1（hover連動）+コントロールprops1（deck-empty/reveal-extra）+HandArea束縛1+ゾーン選択1（selectZone+activeTab）+アクション処理1（cardIdなし分岐・executeAction委譲）+ドロップ処理1（dropHandlerへコンテキスト変換・HandArea分はhand/temp）+P2専用ハンドラ1（fieldIndex=1固定・drawのみ）。子4種はカスタムstub、store実物、composableはmodule mock。空実装ハンドラ（handleCardClick等）と未使用のdrag状態購読はexcluded。不具合疑いなし（分離起票なし）
- chat-panel: TASK-573（TASK-331 Tier C第24号・18条件+excluded 4件・unitテスト既存のためtests/unit/components/ChatPanel.test.tsを41it（it.each展開含む）へ拡張（既存1it+追加分）・全it covers付き・verified記録済み）。ChatPanel.vue本体（537行・デッキ編集のAIチャットUI）。TASK-507テスト先行Phaseの回帰条件1件（searchResults直接渡し・id維持）を土台に、送信ガード1（空/空白/送信中）+送信フロー1（trim済みuserメッセージ・入力クリア・chat引数のrequest/apiKey/focusedCard・応答assistantメッセージ）+履歴上限1（直近10件）+エラー表示1+中断メッセージ1+停止ボタン1（AbortSignal abort）+ツールコールバック1（toolメッセージ追加・toolResultDataは成功時のみ）+ツール結果要約1（summarizeToolResult・14ケースをit.each）+ツール引数表示1（formatToolArgs・11ケースをit.each）+ツール行表示/開閉トグル1+deckSections解決1（quantity複製・cache miss除外）+storeRefs委譲1（addCard/removeCard/moveCard/getDeckState/getCardsBySection/getCardInfoById）+カードリンク補完1（ツール結果3形状→{{名前|id}}化）+pendingChatMessage自動送信1+Enter/Shift+Enter1+ローディング表示1+HH:MM時刻1。chat/ChatAbortErrorとgetCardInfoはmodule mock、useCardLinksは{{名前|cardId}}分割の忠実stub、storeは実物（deckStoreアクションはspy）。formatToolArgsのargs無し分岐とaddCard戻り値undefinedフォールバックは型上到達不能な防御コードとして条件書に注記。不具合疑いなし（分離起票なし）

残るTier C候補（棚卸し結果はTASK-331 body参照）: なし。TASK-331棚卸しで挙げたTier C候補は全ファイル完了（DeckMetadata系: 親DeckMetadata.vue TASK-532、Header 第8号TASK-544、TagDialog 第9号TASK-551、Tags 第10号TASK-554、Description 第11号TASK-556、CategoryDialog TASK-488。Practice系11ファイル: ZoneRow 第12号TASK-557、DragOverlay 第13号TASK-559、SharedEMZRow 第14号TASK-560、SlotControls 第15号TASK-561、CardStack 第16号TASK-563、ControlPanel 第17号TASK-564、ZoneInfoPanel 第18号TASK-566、PlayerPanel 第19号TASK-568、Slot 第20号TASK-569、HandArea 第21号TASK-570、Field 第22号TASK-571。ImageDialog.vue本体: 第23号TASK-572〔image-dialog-component条件書〕。ChatPanel: 第24号TASK-573で全面条件化〔TASK-507回帰条件をid維持で包含〕）

各Phase完了時、TASK-323（展開実行）側で進捗をtmに記録し、次ファイルに着手する前にPhase内の優先順位（性質基準→ファイルサイズ降順）を`tm get`のbodyに残す。

### Phase 1.6の知見（TASK-326）

API系(`src/api/forbidden-limited.ts`, 209行)・utils中核でクラス実装のもの(`src/utils/url-state.ts`, 166行)・store系(`src/stores/card-detail.ts`, 158行)の3ファイルでconditions.toml作成→テストへの`[covers:<id>]`付与→実行という一連の流れを試行し、以下が判明した。

- **AST抽出スクリプトの検出漏れをこの試行で発見・修正した**: Phase1.5時点の実装はトップレベルの`export function`宣言しか検出できず、`url-state.ts`のようなクラスstaticメソッド（`export class Foo { static bar() {} }`）は0件として検出していた。TASK-326でexportクラスの各メソッド（static/instance）とexport const代入のアロー関数/関数式も検出するよう拡張した（`scripts/design/extract-ast-skeleton.ts`）。
- **Piniaストアの検出漏れはTASK-319で解消した**: Phase1.6時点では`defineStore(id, () => { const foo = () => {...}; return {foo} })`パターン（Setup Store）で、`defineStore(...)`の戻り値がCallExpressionであるため公開される各アクションを検出できなかった（`card-detail.ts`で実証、0件検出）。TASK-319で`extract-ast-skeleton.ts`にPinia Setup Store対応を追加し、`defineStore`のfactory関数内でローカル定義されreturnオブジェクトで公開される関数を`useFooStore#actionName`として検出できるようにした（`src/stores/`配下6ファイル全てSetup Store形式であることを確認済み）。`card-detail.ts`のconditions.tomlの`target_function`もこの形式に合わせて更新した。既知の限界として残るのは、Piniaの Options Store形式（`defineStore(id, {state, actions})`）とfactory関数の戻り値がオブジェクトリテラルでない場合（本プロジェクトでは未使用のパターン）。
- **非exportのヘルパー関数は「未カバー検出」の対象外**: AST抽出スクリプトはexport関数（+クラスメソッド等）のみを走査するため、`forbidden-limited.ts`の`extractCardsFromSection`/`extractEffectiveDateFromHtml`等、意味のある分岐を持つ非export関数は未カバー検出の対象にならない。実際にはこれらにも粒度基準に沿って人手でconditionsを書いたが、機械チェックでの担保は無い。
- **grain実績**: 158〜209行の3ファイルでそれぞれ9件・27件・18件、計54条件（≈1条件/6〜17行）となった。Phase0のdeck-detail-parser.ts（12行/条件）と比べ、URLパラメータ分岐が密集するurl-state.tsは条件密度が高く、setter主体のcard-detail.tsは低い。「ファイルの性質に応じて可変」という2節の方針が実データで裏付けられた。
- **検証不能な条件が存在した**: `card-detail.ts`の`goBack`にはhistory/historyIndexの不整合時のフォールバック（`?? null`）があるが、これらのrefはストアのreturnオブジェクトに公開されておらず、公開APIのみでは不整合状態を作れないため検証できなかった。該当conditionには`verified = false`と`unverifiable_reason`を付記して区別する運用とした（4節の`[meta].verified`とは別に、condition単位でも検証可否を記録する必要がある）。
- **AST抽出スクリプトが実際に条件記載漏れを検出した実例**: `url-state.ts`のconditions.toml初稿では`URLStateManager.syncSettingsToURL`のセクション自体を丸ごと書き漏らしていたが、`extract-ast-skeleton.ts --conditions ...`を実行した際に「未カバーのexport関数」として検出され、その場で条件・テストを追加できた。TASK-322のcodexレビューが懸念していた「抜け検出」が実データで機能することを確認できた。
- 3ファイルとも全conditionに対応するテストを追加/タグ付けし、`mise run test:vitest`で全件PASSを確認済み（forbidden-limited: 44件、url-state: 47件、card-detail: 25件）。

## 6. codexへの委任検討（TASK-323）

機械的な下書き生成（3節）や、粒度基準が固まった後の反復作業（同じパターンの条件を多数のファイルに適用する等）はcodexへの委任候補。判断はTASK-322のレビュー結果を踏まえTASK-323で行う。
