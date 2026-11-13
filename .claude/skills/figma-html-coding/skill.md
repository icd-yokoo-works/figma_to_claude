# Figma → HTML + Tailwind コーディング(コーディングのみ)

Figmaからデザインを取得し、HTML + Tailwind CSSで実装するところまでを担当する。
Static Site Generatorとして Astroを使用する (https://astro.build/)
Playwrightでの撮影・pixelmatch比較・差分の修正ループは **`figma-html-compare-fix` スキル** が担当する(このスキルでは行わない)。

## 前提

- Figma MCPサーバーが接続されていること(`get_design_context` / `get_screenshot` / `get_variable_defs` / `get_metadata`)。
- Figma MCPサーバーが接続できなかった場合は、推測で進めず、処理を中断し、設定方法、確認方法を明示する。
- `node -v` でNode.jsが使えること。

## Step 1. Figmaからデザインを取得

1. ユーザーからFigmaのURL(node-id付き)を受け取る。PC/SPなど比較対象のフレームを全て確認する。
2. `figma:figma-design-to-code` スキルがある場合は、`get_design_context` を呼ぶ前に必ず読み込んでその指示に従う。
3. フレームごとに以下を取得する:
   - `get_metadata` … フレームの **幅・高さ** を記録(これがビューポート幅になる)
   - `get_design_context` … レイアウト・スタイル情報
   - `get_variable_defs` … 色・フォント・余白などの変数
   - `get_screenshot` … 正解画像。`.compare/design/<frame>.png` に保存(次工程の比較で使う)
4. 画像・アイコンは `assets/` に書き出す。仮画像やプレースホルダで代用しない。
5. フレーム名・幅・高さの一覧をユーザーに提示する。

## Step 2. HTML + Tailwind CSS + Astro でコーディング

### コーディングの進め方

1. **Figmaの変数とコンポーネントを確認**: `get_variable_defs` で取得した色・フォント・余白などの変数を把握し、Figmaのコンポーネント構造を理解する。
2. **design.mdファイルを確認**: プロジェクト内に`.*/**/design.md`ファイルがある場合はそちらも確認する。
3. **パーツ単位でコーディング**: まず個別のコンポーネント（ボタン、カード、ナビゲーションなど）を作成し、動作確認する。
4. **ページ全体を構築**: パーツを組み合わせて、最終的なページ全体を完成させる。
5. **レスポンシブ対応**: コンポーネント、ページレイアウトを確認し、レスポンシブ設定を行う。適宜、SPのレイアウト（Figmaデータ）を要求する。

### 実装の詳細

- Tailwind v4 CLIを使う:
  ```bash
  npm i -D tailwindcss @tailwindcss/cli
  npx @tailwindcss/cli -i src/input.css -o dist/output.css
  ```
- `get_variable_defs` の値は `src/input.css` の `@theme` にトークンとして定義し、クラスから参照する
  (例: `--color-primary: #1a73e8;` → `bg-primary`)。任意値(`bg-[#...]`)は最小限にする。
- フォントはFigmaと同じファミリー・ウェイトを読み込む(Google Fonts等)。フォント違いは差分の最大要因になる。
- レスポンシブはFigmaのフレーム幅を基準にブレークポイントを決める(例: SP 375 / PC 1440 → `md:` 以上をPC)。
- セマンティックなHTML(header / main / section / nav / footer、見出し階層、alt属性)で書く。

### グローバルスタイルのリセット（重要）

プロジェクトに `src/styles/global.css` などのグローバルスタイルが存在する場合、`a`、`p`、`button`、`h1-h6` タグに対してデフォルトスタイルが適用される可能性がある。**Figmaデザインのstateに忠実に再現するため、各コンポーネント内で以下のスタイルを明示的にリセットすること**:

- **`a` タグ**:
  - `text-decoration: none;` または `no-underline`
  - `color: inherit;` でグローバルカラーを無効化（Figmaの色を優先）
  - `margin: 0;` `padding: 0;`
  - hover時の `text-decoration: underline;` も無効化が必要な場合は `hover:no-underline`

- **`p` タグ**:
  - `margin: 0;` または `m-0`
  - `margin-bottom: 0;` または `mb-0`

- **`button` タグ**:
  - グローバルスタイルの `padding`、`min-height`、`border-radius` などを上書き
  - 必要に応じて `all: unset;` でリセット後、Figmaスタイルを適用

- **`h1-h6` タグ**:
  - `margin: 0;` または `m-0`
  - `font-size`、`font-weight`、`line-height` をFigma通りに指定

**実装例**:
```astro
<a href="..." class="no-underline hover:no-underline">
  <p class="m-0 mb-0 text-[#2f2c77]">タイトル</p>
</a>
```


### HTMLタグの使い分けルール

Figmaのテキストレイヤーはタグ情報を持たない。**タグは見た目ではなく、文章の意味で決める。** 見た目(サイズ・太さ・色)はTailwindクラスで合わせる。

- **文章(1つ以上の文のまとまり)は `<p>`。** 見た目だけの理由で `<div>` にしない。独立した短いラベル・注記・キャプションも「文」として独立していれば `<p>`(図に付く場合は `<figcaption>`)。
- **`<span>` は、段落や見出しの中の一部だけ** 装飾・改行制御したいときに使う(例: 数値と単位、一部の強調、改行位置の固定)。`<span>` は inline 要素なので、ブロックのレイアウト(幅・余白・flex)のためには使わない。
- **`<div>` はレイアウト用の入れ物**(カードの枠、グリッド、flexコンテナなど)。テキストを直接 `<div>` に入れない。意味のあるまとまりは `<section>` / `<article>` / `<nav>` / `<ul><li>` を優先する。
- **見出しは `<h1>`〜`<h6>` を階層通りに使う。** 見た目のサイズ調整のために階層を飛ばさない(サイズはクラスで指定)。
- **一覧は `<ul>` / `<ol>`。** 項目と値の対や数値データは `<dl>` や `<table>` を検討する。
- **カード全体がリンク(`<a>`)の場合**: `<a>` の中にブロック要素を入れることは HTML5 で許されるが、カード内のテキスト(日付・カテゴリ・説明文)は「文の意味」で `<p>` か `<span>` を選び、見出しは `<h2>`〜`<h4>` を使う。カード内でタグの選び方をカードごとに変えず、同じコンポーネントでは同じタグ構成にする。
- 迿うときは「これは文章か。レイアウトの入れ物か。文章の一部か」を基準に、文章→`<p>`、入れ物→`<div>`、一部→`<span>` とする。
- タグを選んだ理由が説明できないときは、独自判断で作らずユーザーに確認する。

## 成果物とディレクトリ構成

```
project/
├─ src/input.css          # @import "tailwindcss"; と @theme(トークン)
├─ index.html             # 成果物(<link href="dist/output.css">)
├─ dist/output.css        # Tailwindビルド結果
├─ assets/                # Figmaから書き出した画像・SVG
└─ .compare/design/<frame>.png  # Figmaの正解画像
```

## 完了条件

- 全フレームの `.compare/design/<frame>.png`、`index.html`、ビルド済み `dist/output.css`、`assets/` が揃っている。
- フレーム名・幅・高さの一覧をユーザーに提示した。
- 次に `figma-html-compare-fix` スキルでスクリーンショット比較・修正に進む(ユーザーが希望した場合)。