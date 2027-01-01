# CHANGE-028: Apple Human Interface Guidelines に沿ったデザイン作り直し

## 背景・目的
- ユーザー依頼（2026-12-19）:「Apple の Human Interface Guidelines に載っとってデザインを作り直してくんないすか？」
- 現行デザインは緑グラデーション背景＋ガラスモーフィズム（DESIGN-GLASS.md）。これを HIG の原則（Clarity / Deference / Depth、iOS のシステムカラー・タイポグラフィ・リスト表現）に沿って作り直す。
- 最優先軸は従来どおり「人間が直感的に扱える」こと。

## スコープ（変更してよいもの）
- `style.css` の全面書き換え（主作業）。
- `index.html` の最小限の構造・メタ変更のみ:
  - `theme-color` を新しい背景色（ライト/ダーク）に合わせる。
  - 必要なら見出し階層を保ったままクラス付与程度の変更。文言・要素の追加削除はしない（絵文字含め現行テキストは維持）。
- `sw.js` のキャッシュ名を `mealprep-v3` → `mealprep-v4` に上げる（app shell 変更のため必須）。それ以外の sw.js ロジックは変更しない。

## 禁止事項
- `app.js` は変更しない（機能・データ・レシピ・アレルギー二重ガード・価格計算すべて現行維持）。
- ボタンの文言を変更しない。非活性化でラベルを変えない（CHANGE-026/027 の決定を維持）。非活性スタイルは確定ボタンと揃えた現行方針を踏襲する。
- 外部フォント・外部CSS・画像・CDN を追加しない（CSP `default-src 'none'` のまま動くこと）。システムフォントのみ。
- 大きなファイルの内容を表示しない。確認は行範囲指定・`rg --max-columns 200` を使う（`-C` 前後行表示は禁止）。

## デザイン要件（HIG 準拠ポイント）
1. **カラー**: iOS システムカラー相当を CSS 変数で定義する。
   - 背景: systemGroupedBackground 相当（ライト `#f2f2f7` / ダーク `#000`）。
   - カード・行: secondarySystemGroupedBackground 相当（ライト `#fff` / ダーク `#1c1c1e`）。
   - 文字: label / secondaryLabel / tertiaryLabel 相当の3階層。
   - 区切り線: separator 相当（半透明のヘアライン）。
   - アクセント（tint）: 緑系を1色だけ（ライト `#248a3d`〜`#34c759` 系、ダークは明るめ）。警告は systemOrange 系、破壊的操作は systemRed 系。
   - グラデーション背景・ガラスぼかし・強い影・文字の text-shadow は廃止（Deference: コンテンツが主役）。
2. **タイポグラフィ**: `-apple-system` 系システムフォント。iOS のタイプスケール相当:
   - Large Title: h1 約 34px / bold / letter-spacing -0.02em 程度。
   - Title/Headline: h2 約 20–22px bold、カード見出し 17px semibold。
   - Body 17px、Subheadline 15px、Footnote/Caption 13px・12px。
   - 価格・数量は tabular-nums 維持。
3. **リスト表現**: iOS の inset grouped list 風。
   - メニュー/定番カードと買い物リスト行は、白（ダークは `#1c1c1e`）の角丸（10–12px）グループ背景に、行間はヘアライン区切り。行ごとに浮かせた影付きカードにしない。
   - セクション見出し（h2/h3）はグループの外に置く小さめの見出しスタイル（secondaryLabel 色、または Headline）。白文字＋影は廃止。
   - 選択状態（`.on`）は tint 色のチェック＋行背景の淡い tint、またはチェックマーク表示で明確に。枠線の二重リング等は使わない。
   - チェックボックスは iOS リマインダー風の円形チェックを維持してよいが、色は tint に統一。
   - 完了行（`.done`）は secondaryLabel 色＋取り消し線で弱める（現行方針維持）。
4. **ボタン・バー**:
   - 下部固定バー（`.fixbar`）は iOS の material 相当: 半透明背景＋ `backdrop-filter: blur(20px) saturate(180%)`、上端ヘアライン、safe-area 対応維持。
   - 主ボタンは tint 塗り・白文字・角丸 12–14px・高さ 50px 前後。非活性時は不透明度を下げる（ラベル不変）。
   - 副ボタン（選び直す等）は tint 色テキストまたは淡いグレー塗り（systemGray5 相当）。「全部リセット」は systemRed テキスト。
   - タップ領域は最低 44px を確保（HIG 推奨）。
5. **レイアウト・余白**: コンテンツ最大幅 640px 維持。左右余白 16–20px、セクション間 24–32px の 8pt グリッド寄せ。safe-area inset 維持。
6. **ダークモード**: `prefers-color-scheme: dark` で上記システムカラーのダーク値に切り替える。コントラスト比は本文で 4.5:1 以上を目安にする。
7. **アクセシビリティ**: `:focus-visible` のアウトライン（tint 色）を付ける。`prefers-reduced-motion` では transition を無効化する。タップ時の scale アニメーションは控えめにするか廃止。
8. レシピ画面（`.rc`）・料理画像（`.dish-img`）・合計表示（`.total`）・アレルギー表示（`.allergy`）も同じシステムカラー/タイプスケールに統一する。アレルギー表示は警告として視認できること（systemOrange 系テキスト＋⚠維持）。

## 検証
- `npm run lint` がエラーゼロ（app.js 未変更でも実行する）。
- `index.html` / `style.css` / `sw.js` の差分が上記スコープ内であること（`git diff --stat` と差分確認）。
- CSP を変更していないこと。外部リソース参照が増えていないこと。
- ライト/ダーク両方で、選択状態・完了行・非活性ボタン・下部バーが判別できる配色であること（色値の根拠を報告に書く）。

## 報告フォーマット
- 変更ファイル一覧と各変更の要約。
- 採用したカラー値（ライト/ダーク）と HIG 上の対応（systemGroupedBackground 等）。
- lint 結果。
- 残した判断・未確認事項があれば明記。
