# CLAUDE.md

この保管庫は、株式会社アイケーファーム(愛知県西尾市の農業法人)の会社サイト https://ik-farm.jp です。Create React App で作ってあり、画面の文章はすべて日本語です。

このファイルに書くのはサイトの作業のことだけです。会社全体の決まりごと(返事は日本語、削除は本人に頼む、共有PCの注意など)は、Claude Code の覚え書き(MEMORY.md)にあります。

## 公開のしかた(いちばん大事)

- 本番は **Cloudflare Pages**(プロジェクト名 ikfarm-website)。**`master` へ push すると自動でビルドされ、公開される**。公開のために打つコマンドは無い
- push の前に、必ず社長に確認する
- **`npm run deploy` と gh-pages コマンドは使わない**(2026-09-26 に package.json から削除済み)。`gh-pages` ブランチは、旧URL(ikfarm2059.github.io/ikfarm-website)から ik-farm.jp へ転送するページ専用。上書きすると転送が壊れる
- Cloudflare Pages は1ファイル25MBまで。超えると公開が止まる(動画は圧縮してから入れる)

## コマンド

| すること | コマンド |
|---|---|
| 手元で動かす(http://localhost:3000) | `npm start` |
| 公開用にビルドする(`build` フォルダ) | `npm run build` |
| テスト | `npm test` |

## 作り

| 場所 | 中身 |
|---|---|
| `src/index.js` | 入口。ページの割り当て(`/` = トップ、`/sales` = 販売ページ) |
| `src/Layout.js` | 全ページ共通の枠(ヘッダーのメニュー・フッター) |
| `src/components/HomePage.js` | トップページ。各セクションをこの順に並べる: 会社紹介 → 社長あいさつ → 商品 → 日々の仕事 → 採用 → お問い合わせ → 会社情報 |
| `src/components/` | セクションごとの部品(`AboutUs`・`PresidentMessage`・`Products`・`WorkDaily`・`CompanyMessage`・`Contact`・`CompanyInfo`・`Sales` など) |
| `src/data/` | 画面に出す文章とデータ(`siteContent.js`・`productData.js`・`workDailyData.js`)。**文章を直すときはまずここ** |
| `src/assets/` | 写真・動画・ロゴ |
| `public/` | そのまま配るファイル(アイコン・`privacy.html`・`terms.html`・`_redirects`) |
| `public/ig/` | Instagram・Threads の予約投稿に使う動画と画像の置き場(`https://ik-farm.jp/ig/…` で配る)。ファイル名は半角英数 |

`src/components/Home.js` は古いトップページで、今は使っていません。

## 気をつけること

- **リンクのハッシュが2つになる**: `createHashRouter` を使っているので、セクションへのリンクは `/#/#company-message` の形になる。ブラウザは最初の `#` しか見ないため、外から直接開かれたときのスクロールは `src/Layout.js` の `useTargetSectionScroll` が受け持つ
- `package.json` の `homepage` は `"."`(相対パス)のままにする
- サイトの主な目的は**採用(新しい人の募集)**。文章や見た目を変えるときはこの軸で考える

## 主な部品

React 18 / React Router 6(`react-router-dom`・`react-router-hash-link`) / React Icons 5 / Testing Library
