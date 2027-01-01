# CHANGE-033: セキュリティ保守の自動化（承認・マージ・ブランチ削除まで）

作成: Muse AI（2027-01-01、ユーザーの「コード修正も含めて全部自動」指示による）

## 背景

- 月次セキュリティ保守と修理PRは Muse AI が担当しているが、GitHub 書き込みは
  Muse の仕様上、毎回ユーザーの承認カードが必要で、常時許可にできない。
- 承認・マージ・ブランチ削除まで無人化するため、実行を GitHub 側
  （Dependabot + GitHub Actions + リポジトリ設定）へ移す。

## 変更内容

1. `.github/dependabot.yml`
   - npm 依存を週1回チェックし、更新PRを自動作成する。
   - 脆弱性修正（Dependabot security updates）はリポジトリ設定側で有効化する。
2. `.github/workflows/ci.yml`
   - PR と main への push で `npm ci --ignore-scripts` + `npm run lint` を実行する。
3. `.github/workflows/security-auto-merge.yml`
   - 対象PR: Dependabot のPR、または同一リポジトリの `feature/fix-*` ブランチからのPR
     （Muse AI のセキュリティ修理PR）。
   - lint が通ったら自動承認し、マージする。ブランチ削除はリポジトリ設定
     （Automatically delete head branches）で行う。
   - フォークからのPRは対象外。`pull_request_target` で PR head を checkout するが、
     対象を同一リポジトリ内ブランチと Dependabot に限定し、`npm ci --ignore-scripts`
     で install script を実行しない。

## 範囲外・禁止事項

- アプリ本体（index.html / app.js / style.css / sw.js）の変更はしない。
- 卵・そば・うなぎの除外ガードに触れない。
- 機能追加・レシピ変更・デザイン変更は自動化の対象にしない。
  自動マージ対象は Dependabot PR と `feature/fix-*` ブランチのみ。

## 検証

- YAML 構文チェック。
- このPR自体は `feature/security-automation` ブランチのため自動マージ対象外
  （手動マージ）。マージ後、minimatch 修理PR（`feature/fix-minimatch`）で
  自動承認・マージ・ブランチ削除が無人で通ることを実地検証する。
- リポジトリ設定（Dependabot alerts / security updates / auto-delete head branches /
  Allow auto-merge）はブラウザで有効化し、設定画面で確認する。

## 残る手作業

- Muse AI が修理PRを作る際の GitHub 書き込み承認カードは Muse の仕様上残る。
  PR作成後の承認・マージ・ブランチ削除は無人になる。
