# CHANGE-032: dev依存 cross-spawn の既知脆弱性（GHSA-ghv9-86vm-4v8m）を修理する

## 背景
2027-01-01 の月次セキュリティチェック（テスト実施）で、開発用依存の `cross-spawn 7.0.6`（eslint 10.15.0 経由の推移的依存、`package-lock.json` に固定）に既知の重大脆弱性 GHSA-ghv9-86vm-4v8m / CVE-2026-137199 があることを確認した。Windows でバッチファイル（.bat/.cmd）経由にコマンドを実行する際の引数エスケープ不備で、7.1.0 で修正済み。

公開アプリ（GitHub Pages）には含まれない dev 依存であり、公開アプリへの影響はない。ユーザーが修理PRの作成を承認したため、lockfile を更新して修正版に上げる。

## 仕様
- `package-lock.json` の `cross-spawn` を 7.1.0 以上（eslint の要求範囲 `^7.0.6` 内で解決できる最新）に更新する。
- 更新は `npm update cross-spawn --package-lock-only --ignore-scripts` 等の正規の手順で行い、lockfile を手編集しない。
- `package.json` は変更しない（overrides 等の追加もしない。eslint の範囲が既に修正版を許容しており、lockfile が固定の正であるため）。
- アプリ本体（app.js / index.html / style.css / sw.js / manifest 等）、レシピ、アレルギー二重ガード、CSP、キャッシュ名は一切変更しない。
- 他の依存パッケージのバージョンを巻き添えで上げない。diff が cross-spawn のエントリ（version / resolved / integrity）の範囲に収まること。収まらない場合は作業を止めて報告すること。

## 厳守事項（Codex向け）
- 大きなファイル（app.js等）の内容を表示するな。data URIを含む行を出力するな。
- rg/grep の `-C`（前後行表示）は禁止。検索時は `--max-columns 160` を指定すること。
- 確認は行範囲指定・文字数・ハッシュ等のメタ情報のみで行うこと。
- 未追跡ファイルや既存ファイルの削除・上書きをしないこと。

## 検証
- `package-lock.json` 内の cross-spawn が 7.1.0 以上であること。
- diff が `package-lock.json`（cross-spawn エントリのみ）と本仕様ファイル `CHANGE-032.md` の範囲内であること。
- `npm run lint` エラーゼロ（node_modules が無い場合は、既存の node_modules を使える形で実行するか、実行できない理由を報告すること）。
- 報告フォーマット: 変更ファイル一覧、cross-spawn の更新前→更新後バージョン、lint 結果。
