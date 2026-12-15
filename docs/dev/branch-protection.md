# ブランチ保護ルール

## ブランチ戦略

```
main (本番環境)
  ↑ PR (devからのみ、CIで強制)
dev (開発統合環境)
  ↑ PR (作業ブランチから)
feat/*, feature/*, fix/*, docs/* 等 (開発ブランチ)
```

## 保護ルール

### mainブランチ（最も厳格）

- **直接push禁止**: PRを通してのみマージ可能
- **devブランチからのみマージ可**: GitHub Actions (`check-branch-policy`) で強制
- **ステータスチェック必須** (`strict: true`): ベースブランチの最新状態への追従と、以下 2 つの必須チェックの Pass が必要
  - `check-branch-policy` (`.github/workflows/branch-protection.yml`)
  - `build-and-test` (`.github/workflows/ci.yml`)
- **署名済みコミット必須**: verified commits のみ受付 (`required_signatures: true`)
- **force push禁止**: 履歴改変を防止 (`allow_force_pushes: false`)
- **削除禁止**: ブランチ削除を防止 (`allow_deletions: false`)
- **管理者も従う**: リポジトリオーナーも保護ルールに従う (`enforce_admins: true`)
- **会話解決必須**: PR内のコメントを全て解決してからマージ (`required_conversation_resolution: true`)
- **PRレビュー承認数**: 0 (`required_approving_review_count: 0`、一人開発用設定)

**運用ルール**:
- devブランチからのPRのみ受け付け（`check-branch-policy` で強制）
- マージ方法: Squash and merge推奨
- リリースタグ: マージ後に`v0.x.x`タグを付与

### devブランチ（統合用）

- **直接push禁止**: PRを通してのみマージ可能
- **ステータスチェック必須** (`strict: true`): `main` と同じく、ベースブランチの最新状態への追従と以下 2 つの必須チェックの Pass が必要
  - `check-branch-policy` (`.github/workflows/branch-protection.yml`)
  - `build-and-test` (`.github/workflows/ci.yml`)
- **署名済みコミット必須**: verified commits のみ受付 (`required_signatures: true`)
- **force push禁止**: 履歴改変を防止 (`allow_force_pushes: false`)
- **削除禁止**: ブランチ削除を防止 (`allow_deletions: false`)
- **管理者も従う**: リポジトリオーナーも保護ルールに従う (`enforce_admins: true`)
- **会話解決必須**: PR内のコメントを全て解決してからマージ (`required_conversation_resolution: true`)
- **PRレビュー承認数**: 0 (`required_approving_review_count: 0`)

**運用ルール**:
- `feat/*`・`feature/*`・`fix/*`・`docs/*` 等の作業ブランチからのPRを受け付け（`branch-protection.yml` の `dev` チェック自体はブランチ名制限なし）
- マージ方法: Merge commit推奨
- 定期的にmainへPRを作成

### featureブランチ（保護なし）

開発の柔軟性を保つため保護ルールは適用しない

## 現行設定サマリー（main / dev 共通）

2026-12-15 時点の実設定（`main` と `dev` で同一）:

| 項目 | 設定値 |
|---|---|
| `required_status_checks.strict` | `true` |
| `required_status_checks.contexts` | `["check-branch-policy", "build-and-test"]` |
| `enforce_admins` | `true` |
| `required_pull_request_reviews.required_approving_review_count` | `0` |
| `dismiss_stale_reviews` / `require_code_owner_reviews` / `require_last_push_approval` | `false` |
| `restrictions` | `null` |
| `required_linear_history` | `false` |
| `allow_force_pushes` / `allow_deletions` / `block_creations` | `false` |
| `required_conversation_resolution` | `true` |
| `lock_branch` / `allow_fork_syncing` | `false` |
| `required_signatures` | `true` |

## 設定方法・確認コマンド

```bash
# ブランチ保護ルールを設定
./scripts/setup/setup-branch-protection.sh

# 設定確認（全項目）
gh api repos/TomoTom0/YuGiOh-NEXT/branches/main/protection
gh api repos/TomoTom0/YuGiOh-NEXT/branches/dev/protection

# 主要項目の確認
gh api repos/TomoTom0/YuGiOh-NEXT/branches/main/protection --jq '{strict: .required_status_checks.strict, contexts: .required_status_checks.contexts, enforce_admins: .enforce_admins.enabled, signatures: .required_signatures.enabled, conversation: .required_conversation_resolution.enabled}'
gh api repos/TomoTom0/YuGiOh-NEXT/branches/dev/protection --jq '{strict: .required_status_checks.strict, contexts: .required_status_checks.contexts, enforce_admins: .enforce_admins.enabled, signatures: .required_signatures.enabled, conversation: .required_conversation_resolution.enabled}'
```

## 変更経緯

- **初期設定**: `check-branch-policy` のみを `main` / `dev` の必須ステータスチェックとして設定
- **2026-12-15 (TASK-654 / Item 133)**: `.github/workflows/ci.yml` の `build-and-test` job を `dev`・`main` の必須ステータスチェックに追加し、`scripts/setup/setup-branch-protection.sh` と本書を実設定に同期

## 署名済みコミットの設定

### SSH署名（推奨）

```bash
# SSH署名を有効化
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

# GitHubにSSH公開鍵を登録
# Settings → SSH and GPG keys → New SSH key → Key type: Signing Key
```

### GPG署名

```bash
# GPGキーを生成
gpg --full-generate-key

# GPGキーをリスト表示
gpg --list-secret-keys --keyid-format=long

# 公開鍵をエクスポート
gpg --armor --export YOUR_KEY_ID

# GitHubに公開鍵を登録
# Settings → SSH and GPG keys → New GPG key

# Gitに署名を設定
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
```

## 注意事項

### 一人開発での制約

- **承認必須は設定しない**: 自分のPRを自分で承認できないため
- **PRは必須**: 直接pushは禁止して、変更履歴を明確に保つ
- **署名必須**: コミットの真正性を保証

### 必須ステータスチェックの仕組み

以下の 2 つの GitHub Actions ワークフローが `main` / `dev` 双方で必須ステータスチェックとして設定されています：

- `.github/workflows/branch-protection.yml` (`check-branch-policy`)
  - `main`へのPRは`dev`からのみ許可
  - `dev`へのPRはブランチ名制限なし（運用上 `feat/*`・`feature/*`・`fix/*`・`docs/*` 等を使用）
- `.github/workflows/ci.yml` (`build-and-test`)
  - `build:prod`・`vitest` 単体テスト・`type-check`（`scripts/ci-summary.sh` による失敗伝播を含む）を実行。詳細は [ci.md](./ci.md) を参照

**仕組み**:
1. PRが作成・更新されると両ワークフローが実行
2. `check-branch-policy` がブランチポリシーを、`build-and-test` がビルド・テスト・型チェックを検証
3. いずれかが失敗、またはベースブランチより古い状態（`strict: true`）の場合はマージ不可
4. 両チェックが成功し最新状態であればマージ可能

## トラブルシューティング

### コミットがverifiedにならない

SSH/GPG署名が設定されていない場合、上記の「署名済みコミットの設定」を実施してください。

### 既存のコミットに署名を追加

```bash
git rebase --exec 'git commit --amend --no-edit -n -S' -i HEAD~N
```

### 緊急時にmainへ直接pushしたい

1. GitHub Web UI → Settings → Branches → main
2. "Do not allow bypassing the above settings"を一時的に無効化
3. 緊急対応を実施
4. 再度有効化
