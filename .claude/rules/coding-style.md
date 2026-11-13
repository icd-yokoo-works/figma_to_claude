# コーディングスタイルガイド

HTML + Tailwind CSS でのコーディングスタイル規約を定義します。

## 1. HTMLタグの使い分けルール

### 基本原則
**タグは見た目ではなく、文章の意味で決める。**
見た目（サイズ・太さ・色）はTailwindクラスで合わせる。

### `<p>` タグ - 文章・段落

**使用条件**:
- 1つ以上の文のまとまり
- 独立した短いラベル・注記・キャプション（「文」として独立している場合）
- 図に付く場合は `<figcaption>`

**例**:
```html
<!-- 正しい -->
<p class="text-sm text-gray-600">2024年10月15日</p>
<p class="text-lg font-bold">エクシオグループの最新情報</p>

<!-- 間違い: 見た目だけで <div> にしない -->
<div>2024年10月15日</div>
```

### `<span>` タグ - インライン装飾

**使用条件**:
- 段落や見出しの**一部だけ**を装飾したいとき
- 改行位置の固定
- 数値と単位、一部の強調

**例**:
```html
<!-- 正しい: 文の一部を装飾 -->
<p>売上高は<span class="font-bold text-primary">326億円</span>を達成しました。</p>

<!-- 間違い: ブロックレベルのレイアウトに使わない -->
<span class="flex gap-4">...</span>
```

### `<div>` タグ - レイアウト用コンテナ

**使用条件**:
- レイアウト用の入れ物（カードの枠、グリッド、flexコンテナなど）
- テキストを直接入れない
- 意味のあるまとまりは `<section>` / `<article>` / `<nav>` / `<ul><li>` を優先

**例**:
```html
<!-- 正しい: レイアウトコンテナ -->
<div class="flex flex-col gap-8">
  <p>テキスト1</p>
  <p>テキスト2</p>
</div>

<!-- 間違い: テキストを直接入れない -->
<div class="text-lg">テキスト</div>
```

### 見出しタグ `<h1>` 〜 `<h6>`

**使用ルール**:
- 階層通りに使う（h1 → h2 → h3...）
- 見た目のサイズ調整のために階層を飛ばさない
- サイズはTailwindクラスで指定

**例**:
```html
<!-- 正しい -->
<h1 class="text-4xl font-bold">メインタイトル</h1>
<h2 class="text-2xl font-bold">セクションタイトル</h2>
<h3 class="text-xl font-medium">サブセクション</h3>

<!-- 間違い: h3を飛ばして h4 は使わない -->
<h2>セクション</h2>
<h4>サブセクション</h4>
```

### リストタグ `<ul>` / `<ol>` / `<dl>`

**使用ルール**:
- 一覧は `<ul>` / `<ol>`
- 項目と値の対は `<dl>` を検討
- 数値データは `<table>` を検討

**例**:
```html
<!-- ニュース一覧 -->
<ul class="flex flex-col gap-4">
  <li>
    <article>...</article>
  </li>
</ul>

<!-- 定義リスト -->
<dl>
  <dt class="font-bold">売上高</dt>
  <dd class="text-lg">326億円</dd>
</dl>
```

### リンク全体のカード

**ルール**:
- カード全体が `<a>` でラップされることは HTML5 で許容される
- カード内のテキストは「文の意味」で `<p>` か `<span>` を選ぶ
- 見出しは `<h2>`〜`<h4>` を使う
- 同じコンポーネントでは同じタグ構成にする

**例**:
```html
<a href="/news/123" class="block">
  <article class="bg-white border p-6 flex flex-col gap-4">
    <img src="..." alt="" class="w-full h-48 object-cover">
    <div class="flex flex-col gap-3">
      <p class="text-sm text-gray-500">2024.10.15</p>
      <h3 class="text-lg font-bold">ニュースタイトル</h3>
      <p class="text-sm text-gray-700">ニュースの説明文...</p>
    </div>
  </article>
</a>
```

## 2. グローバルスタイルのリセット

### 重要原則
**Figmaデザインに忠実に再現するため、グローバルスタイルを明示的にリセットする。**

プロジェクトに `src/styles/global.css` が存在する場合、以下のタグに注意:

### `<a>` タグのリセット
```html
<a href="..." class="no-underline hover:no-underline text-current">
  <!-- content -->
</a>
```

**リセット項目**:
- `text-decoration: none;` → `no-underline`
- `color: inherit;` → `text-current`
- hover時の `text-decoration: underline;` → `hover:no-underline`
- `margin: 0; padding: 0;` → `m-0 p-0`

### コンポーネント内の `<a>` タグ（重要）

**原則**: header, footer, card, button, badge などのコンポーネント内でリンク `<a>` が設定されている場合、**テキストに共通のhoverスタイルやmargin、paddingが適用されないようにする。**

グローバルCSSで `a:hover` や `a { margin: ...; padding: ...; }` などのスタイルが定義されていると、コンポーネント内のリンクにも意図しないスタイルが適用される。これを防ぐため、コンポーネント内のリンクには必ず以下をリセットする。

**必須リセット**:
```html
<!-- カードコンポーネント -->
<a href="/news/123" class="block no-underline hover:no-underline m-0 p-0">
  <article class="bg-white border p-6">
    <!-- カード内のテキストにもグローバルスタイルが当たらないようにリセット -->
    <p class="m-0 mb-0 text-[#333]">2024.10.15</p>
    <h3 class="m-0 text-lg font-bold">ニュース</h3>
  </article>
</a>

<!-- ボタンコンポーネント -->
<a href="/contact" class="inline-block no-underline hover:no-underline m-0 p-0">
  <button class="bg-primary text-white px-6 py-3 rounded-lg hover:bg-primary-dark">
    お問い合わせ
  </button>
</a>

<!-- ヘッダーナビゲーション -->
<nav>
  <a href="/about" class="no-underline hover:no-underline m-0 p-0 text-gray-700 hover:text-primary">
    会社概要
  </a>
</nav>
```

**チェック項目**:
- [ ] `no-underline` と `hover:no-underline` でアンダーラインを完全に無効化
- [ ] `m-0 p-0` でグローバルな余白をリセット
- [ ] 色は `text-current` または明示的に指定（グローバルの `a { color: ... }` を無効化）
- [ ] hover時の色変更は、コンポーネント固有のクラス（例: `hover:text-primary`）で明示的に指定
- [ ] `display` を明示的に指定（`block`, `inline-block`, `flex` など）

**よくある問題**:
- カードリンク全体に `text-decoration: underline` が適用される → `no-underline hover:no-underline` で解決
- ボタンに意図しない margin/padding が追加される → `m-0 p-0` で解決
- ナビゲーションリンクの色がグローバルスタイルに上書きされる → `text-[色]` で明示的に指定

### `<p>` タグのリセット
```html
<p class="m-0 mb-0">テキスト</p>
```

**リセット項目**:
- `margin: 0;` → `m-0`
- `margin-bottom: 0;` → `mb-0`

### `<button>` タグのリセット
```html
<button class="all-unset bg-primary text-white px-6 py-3 rounded-lg">
  ボタン
</button>
```

**リセット方法**:
- Tailwind の `all-unset` または手動で padding, border, background をリセット
- Figmaのスタイルを適用

### `<h1>` 〜 `<h6>` タグのリセット
```html
<h2 class="m-0 text-2xl font-bold leading-tight">見出し</h2>
```

**リセット項目**:
- `margin: 0;` → `m-0`
- `font-size`, `font-weight`, `line-height` を明示的に指定

## 3. Tailwind CSS スタイリング規約

### 基本原則
**スタイリングはTailwind CSSを使用すること。カラーや余白はハードコードせず、必ず global.css に定義されたFigma由来のカスタムテーマクラスを使用すること。**

### 禁止事項
以下のようなハードコードされた値の使用は**禁止**:
- カラーコード: `bg-[#fff]`, `text-[#333]`, `border-[#e5e7eb]`
- 任意値のスペーシング: `p-[17px]`, `m-[23px]`, `gap-[15px]`
- 任意値のサイズ: `w-[345px]`, `h-[123px]`

### 推奨事項
`global.css` に定義されたカスタムテーマクラスを使用する:

**カラー**:
```html
<!-- 正しい: カスタムテーマクラスを使用 -->
<div class="bg-brand-primary text-brand-white border-brand-gray">
  ...
</div>

<!-- 間違い: ハードコード -->
<div class="bg-[#2f2c77] text-[#ffffff] border-[#e5e7eb]">
  ...
</div>
```

**スペーシング**:
```html
<!-- 正しい: カスタムテーマクラスを使用 -->
<section class="py-section-vertical px-section-horizontal gap-section">
  ...
</section>

<!-- 間違い: 任意値のハードコード -->
<section class="py-[80px] px-[40px] gap-[32px]">
  ...
</section>
```

**フォント**:
```html
<!-- 正しい: カスタムテーマクラスを使用 -->
<h1 class="font-heading text-heading-lg">見出し</h1>
<p class="font-body text-body-md">本文</p>

<!-- 間違い: ハードコード -->
<h1 class="font-[700] text-[48px]">見出し</h1>
<p class="font-[400] text-[16px]">本文</p>
```

### global.css の例
```css
@theme {
  /* ブランドカラー */
  --color-brand-primary: #2f2c77;
  --color-brand-secondary: #e8344a;
  --color-brand-white: #ffffff;
  --color-brand-black: #000000;
  --color-brand-gray: #e5e7eb;

  /* スペーシング */
  --spacing-section-vertical: 5rem;
  --spacing-section-horizontal: 2.5rem;
  --spacing-section: 2rem;

  /* フォント */
  --font-family-heading: "Noto Sans JP", sans-serif;
  --font-family-body: "Noto Sans JP", sans-serif;
  --font-size-heading-lg: 3rem;
  --font-size-body-md: 1rem;
}
```

### 例外
以下の場合のみ、任意値の使用を許容する:
- Figmaデザインで一度しか使われない固有の値
- デザイントークンとして定義するほど汎用性がない値
- プロトタイプ段階での一時的な調整

ただし、その場合もコメントで理由を記載すること:
```html
<!-- 例外: このセクションのみの固有の高さ -->
<section class="h-[870px]">
  ...
</section>
```

## 4. セマンティックHTML

### 構造の例
```html
<body>
  <header class="...">
    <nav class="...">...</nav>
  </header>

  <main>
    <section id="hero" class="...">...</section>
    <section id="topics" class="...">
      <article class="...">...</article>
    </section>
  </main>

  <footer class="...">...</footer>
</body>
```

### ルール
- ページ全体は `<main>` で囲む
- ヘッダーは `<header>` + `<nav>`
- フッターは `<footer>`
- セクションは `<section>` で id 属性を付与
- 独立したコンテンツは `<article>`

## 5. 画像の alt 属性

### ルール
- **意味のある画像**: 内容を説明する alt テキスト
- **装飾画像**: `alt=""` (空文字)
- **リンク内の画像**: リンク先を説明

**例**:
```html
<!-- 意味のある画像 -->
<img src="hero.jpg" alt="エクシオグループ本社ビル">

<!-- 装飾画像 -->
<img src="decoration.svg" alt="">

<!-- リンク内の画像 -->
<a href="/news/123">
  <img src="thumbnail.jpg" alt="新製品発表会の様子">
</a>
```

## 6. クラス名の順序

### 推奨順序（読みやすさのため）
1. レイアウト（flex, grid, block など）
2. 位置・サイズ（w-, h-, p-, m- など）
3. タイポグラフィ（text-, font-, leading- など）
4. 色（bg-, text-, border- など）
5. その他（rounded-, shadow-, hover: など）

**例**:
```html
<div class="flex flex-col gap-8 w-full max-w-screen-xl px-10 py-16 bg-white rounded-lg shadow-md">
  <!-- content -->
</div>
```

## 7. コメント

### ルール
- セクションの区切りにコメント
- 複雑なレイアウトの説明
- 一時的な TODO コメント

**例**:
```html
<!-- Hero Section -->
<section id="hero" class="...">
  ...
</section>

<!-- Topics Section -->
<section id="topics" class="...">
  <!-- TODO: カード3枚目のデータを追加 -->
  ...
</section>
```

## 8. コード整形

### インデント
- 2スペース（Prettier / Astro標準）

### 改行
- 長い class 属性は改行しない（検索性のため）
- ネストが深い場合は適切に改行

### 空行
- セクション間に1行
- 大きなブロック間に1行
