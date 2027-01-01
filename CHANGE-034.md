# CHANGE-034: dev依存 minimatch を脆弱性修正版へ更新

作成: Muse AI（2027-01-01、Socket.dev確認で発見）

## 背景

- Socket.dev の個別確認で、開発用依存 minimatch 11.0.9 に CVE 2件を確認した。
  - CVE-2026-141513 / GHSA-xq7j-5r5p-hj4q（中、CVSS 6.5）:
    ネストした extglob による正規表現DoS。影響範囲 >=11.0.0 <11.0.10
  - CVE-2026-141514 / GHSA-3924-r96c-gp9w（低、CVSS 3.7）:
    `__proto__` キーによる共有マッチャキャッシュ汚染。影響範囲 >=11.0.6 <11.0.10
- 修正版は 11.0.10。minimatch は eslint 経由の推移的依存で、公開アプリには含まれない。

## 変更内容

- `package-lock.json` の minimatch を 11.0.10 以上へ更新する（lockfile のみ）。
- `package.json` は変更しない。overrides は追加しない。

## 禁止事項

- アプリ本体（index.html / app.js / style.css / sw.js）を変更しない。
- 卵・そば・うなぎの除外ガードに触れない。
- lockfile を手編集しない。npm コマンドで更新する。
- 大きなファイルの内容を表示しない。rg/grep の -C 禁止、--max-columns 指定。

## 検証

- `npm ci --ignore-scripts` が成功し、minimatch が 11.0.10 以上であること。
- `npm run lint` が exit 0 であること。
- diff が minimatch の version/resolved/integrity 行のみであること。
- このPR（feature/fix-minimatch）は CHANGE-033 の自動化で、lint通過後に
  自動承認・マージ・ブランチ削除されることを実地検証する。
