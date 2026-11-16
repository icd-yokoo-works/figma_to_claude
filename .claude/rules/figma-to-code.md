# Figma → Code 変換ルール

Figmaデザインからコードへ変換する際の基本ルールを定義します。

## 1. デザイン情報の取得

### 必須情報
- **メタデータ**: フレームの幅・高さ（ビューポート設定に使用）
- **デザインコンテキスト**: レイアウト・スタイル情報
- **変数定義**: 色・フォント・余白などのデザイントークン

### 取得手順
1. FigmaのURLからfileKeyとnodeIdを抽出
2. **`get_variable_defs` でデザイントークンを取得（初回のみ・最優先）**
   - カラー、スペーシング、タイポグラフィなどのVariablesを取得
   - `src/styles/global.css` の `@theme` ブロックに変換・定義
3. `get_metadata` でフレーム寸法を取得
4. `get_design_context` でレイアウト情報を取得

**重要**: 初回コーディング時は、`get_variable_defs` を最初に実行し、デザイントークンを定義してから実装を開始すること。これにより、ハードコードされた値（`bg-[#...]`, `p-[17px]`）を使用せず、一貫性のあるスタイリングが可能になります。

## 2. デザイントークン（Variables）の扱い

### 初回コーディング時の処理手順

#### ステップ1: FigmaのVariablesを取得
Figma MCP serverを使用して、VariablesをJSON形式で取得します。

**取得方法**:
```javascript
// Figma MCP server経由で取得
get_variable_defs(fileKey)
```

取得されるデータ例：
```json
{
  "colors": {
    "brand/primary": "#2f2c77",
    "brand/secondary": "#e8344a",
    "neutral/white": "#ffffff",
    "neutral/gray-100": "#f3f4f6"
  },
  "spacing": {
    "section/vertical": "80px",
    "section/horizontal": "40px",
    "gap/large": "32px"
  },
  "typography": {
    "font-family/heading": "Noto Sans JP",
    "font-size/heading-lg": "48px",
    "font-weight/bold": "700"
  }
}
```

#### ステップ2: CSS変数化
取得したVariablesを、`src/styles/global.css` にCSS変数として定義します。

**命名規則**:
- Figmaの階層構造を維持: `brand/primary` → `--color-brand-primary`
- カテゴリプレフィックス: `color-`, `spacing-`, `font-size-` など
- ケバブケース（kebab-case）を使用

**global.css への記述例**:
```css
@layer base {
  :root {
    /* Colors */
    --color-brand-primary: #2f2c77;
    --color-brand-secondary: #e8344a;
    --color-neutral-white: #ffffff;
    --color-neutral-gray-100: #f3f4f6;

    /* Spacing */
    --spacing-section-vertical: 5rem;
    --spacing-section-horizontal: 2.5rem;
    --spacing-gap-large: 2rem;

    /* Typography */
    --font-family-heading: "Noto Sans JP", sans-serif;
    --font-size-heading-lg: 3rem;
    --font-weight-bold: 700;
  }
}
```

#### ステップ3: Tailwind v4へのマッピング

**方法A: `src/styles/global.css` の `@theme` ディレクティブを使用（推奨）**

Tailwind CSS v4では、`@theme` ブロックでカスタムトークンを直接定義します。

```css
@import "tailwindcss";

@theme {
  /* Colors - Figma Variables */
  --color-brand-primary: #2f2c77;
  --color-brand-secondary: #e8344a;
  --color-neutral-white: #ffffff;
  --color-neutral-gray-100: #f3f4f6;
  --color-neutral-gray-500: #6b7280;

  /* Spacing - Figma Variables */
  --spacing-section-vertical: 5rem;
  --spacing-section-horizontal: 2.5rem;
  --spacing-gap-large: 2rem;
  --spacing-gap-medium: 1.5rem;
  --spacing-gap-small: 1rem;

  /* Typography - Figma Variables */
  --font-family-heading: "Noto Sans JP", sans-serif;
  --font-family-body: "Noto Sans JP", sans-serif;
  --font-size-heading-lg: 3rem;
  --font-size-heading-md: 2rem;
  --font-size-body-lg: 1.125rem;
  --font-size-body-md: 1rem;
  --font-weight-bold: 700;
  --font-weight-medium: 500;
  --font-weight-regular: 400;
}
```

**使用例**:
```html
<!-- カラー -->
<div class="bg-brand-primary text-neutral-white">
  プライマリカラーの背景
</div>

<!-- スペーシング -->
<section class="py-section-vertical px-section-horizontal gap-gap-large">
  セクション
</section>

<!-- タイポグラフィ -->
<h1 class="font-heading text-heading-lg font-bold">
  見出し
</h1>
```

**方法B: `tailwind.config.js` を使用（Tailwind v3以前）**

※ Tailwind v4では `@theme` が推奨されますが、v3以前の場合は以下の方法を使用します。

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  theme: {
    extend: {
      colors: {
        'brand-primary': 'var(--color-brand-primary)',
        'brand-secondary': 'var(--color-brand-secondary)',
        'neutral-white': 'var(--color-neutral-white)',
        'neutral-gray-100': 'var(--color-neutral-gray-100)',
      },
      spacing: {
        'section-vertical': 'var(--spacing-section-vertical)',
        'section-horizontal': 'var(--spacing-section-horizontal)',
        'gap-large': 'var(--spacing-gap-large)',
      },
      fontFamily: {
        'heading': 'var(--font-family-heading)',
        'body': 'var(--font-family-body)',
      },
    },
  },
}
```

### 重要原則

1. **任意値の使用を最小限に**
   - `bg-[#2f2c77]` ではなく `bg-brand-primary` を使用
   - `p-[80px]` ではなく `py-section-vertical` を使用

2. **Figmaの階層構造を維持**
   - Figmaで `brand/primary` なら CSS変数も `--color-brand-primary`
   - 一貫性のある命名規則を保つ

3. **単位の変換**
   - Figmaの `px` を `rem` に変換（1rem = 16px）
   - 例: `80px` → `5rem`

4. **更新の容易性**
   - Figma Variablesが更新されたら、CSS変数のみを更新
   - HTMLのクラス名は変更不要

### 自動化ツール（オプション）

以下のツールを使用すると、VariablesのCSS変数化を自動化できます：

- **Figma MCP Server**: `get_variable_defs` で取得し、スクリプトで変換
- **Tokens Studio (Figmaプラグイン)**: JSONエクスポート → CSS変数変換
- **Variables2CSS (Figmaプラグイン)**: CSS変数を直接エクスポート

### 完全な例

```css
/* src/styles/global.css */
@import "tailwindcss";

@theme {
  /* ========================================
     Figma Variables - Colors
     ======================================== */
  --color-brand-primary: #2f2c77;
  --color-brand-secondary: #e8344a;
  --color-neutral-white: #ffffff;
  --color-neutral-black: #000000;
  --color-neutral-gray-50: #f9fafb;
  --color-neutral-gray-100: #f3f4f6;
  --color-neutral-gray-500: #6b7280;
  --color-neutral-gray-900: #111827;

  /* ========================================
     Figma Variables - Spacing
     ======================================== */
  --spacing-section-vertical: 5rem;        /* 80px */
  --spacing-section-horizontal: 2.5rem;    /* 40px */
  --spacing-gap-large: 2rem;               /* 32px */
  --spacing-gap-medium: 1.5rem;            /* 24px */
  --spacing-gap-small: 1rem;               /* 16px */

  /* ========================================
     Figma Variables - Typography
     ======================================== */
  --font-family-heading: "Noto Sans JP", sans-serif;
  --font-family-body: "Noto Sans JP", sans-serif;

  --font-size-heading-xl: 3.5rem;          /* 56px */
  --font-size-heading-lg: 3rem;            /* 48px */
  --font-size-heading-md: 2rem;            /* 32px */
  --font-size-heading-sm: 1.5rem;          /* 24px */

  --font-size-body-lg: 1.125rem;           /* 18px */
  --font-size-body-md: 1rem;               /* 16px */
  --font-size-body-sm: 0.875rem;           /* 14px */

  --font-weight-bold: 700;
  --font-weight-medium: 500;
  --font-weight-regular: 400;

  --line-height-tight: 1.25;
  --line-height-normal: 1.5;
  --line-height-relaxed: 1.75;
}
```

## 3. フォント

### 重要原則
**フォントの違いは差分の最大要因になる。Figmaと完全に一致させる。**

### チェック項目
- フォントファミリー（例: Noto Sans JP）
- フォントウェイト（400, 500, 700 など）
- フォントサイズ
- line-height（行間）
- letter-spacing（字間）

### 実装
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
```

## 4. スペーシング

### flex-gap パターン推奨
margin-based ではなく flex-gap-based を使用:

```html
<!-- 推奨 -->
<div class="flex flex-col gap-8">
  <div>...</div>
  <div>...</div>
</div>

<!-- 非推奨 -->
<div>
  <div class="mb-8">...</div>
  <div>...</div>
</div>
```

### 理由
- Figmaのオートレイアウトと対応
- 要素の追加・削除が容易
- 最後の要素の余白調整が不要

## 5. 画像とアセット

### 保存場所
- `public/images/` または `assets/`
- カテゴリごとにサブディレクトリ作成（例: `images/hero/`, `images/topics/`）

### 注意点
- **仮画像やプレースホルダは使用しない**
- Figmaから実際の画像を書き出す
- SVGはそのまま保存、PNGは適切な解像度で書き出す
- alt属性を適切に設定（装飾画像は空文字）

## 6. セクション構成

### 基本パターン
```html
<section id="topics" class="flex flex-col gap-28 items-center py-32 md:py-52 w-full">
  <div class="flex flex-col gap-28 items-start max-w-[1280px] px-10 w-full">
    <!-- コンテンツ -->
  </div>
</section>
```

### ポイント
- セクションは `flex flex-col` で縦積み
- 最大幅コンテナで中央寄せ
- パディングとギャップで余白を統一的に管理

## 7. グリッドレイアウト

### カードグリッドの例
```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-16 md:gap-28">
  <article class="bg-white border border-[#e5e7eb] overflow-hidden flex flex-col h-full">
    <!-- カードコンテンツ -->
  </article>
</div>
```

### ポイント
- モバイルは1カラム、タブレット2カラム、PC3カラム
- `gap` でカード間隔を統一
- カードは `flex flex-col h-full` で高さを揃える

## 8. ビルドプロセス

### Tailwind CSS v4
```bash
npx @tailwindcss/cli -i src/input.css -o dist/output.css
```

### Astro
```bash
npm run dev    # 開発サーバー起動
npm run build  # 本番ビルド
```

## 9. 差分チェック

### Figma公式デザインスキル (frontend-design) を使用

実装完了後、Figmaデザインとの差分を確認するには、`/frontend-design` スキルを使用します。

**手順**:
1. 開発サーバーを起動（`npm run dev`）
2. `/frontend-design` スキルを実行
3. FigmaのURL（またはfileKeyとnodeId）と、実装したページのURLを指定
4. スキルが自動的にFigmaデザインと実装を比較し、差分を指摘

**利点**:
- Playwright + pixelmatch による画像比較より高速
- 視覚的な差分だけでなく、構造やスタイルの差分も検出
- 修正提案を自動生成

**例**:
```
/frontend-design
Figma URL: https://www.figma.com/design/[fileKey]/[fileName]?node-id=[nodeId]
実装URL: http://localhost:4321
```

## 10. 完成条件チェックリスト

### デザイントークン（初回のみ）
- [ ] Figma Variables を `get_variable_defs` で取得済み
- [ ] `src/styles/global.css` の `@theme` ブロックに全デザイントークンを定義済み
- [ ] カラー変数がFigmaの階層構造を維持している（例: `--color-brand-primary`）
- [ ] スペーシング変数がpxからremに変換されている
- [ ] フォント変数（family, size, weight）が定義されている
- [ ] 任意値（`bg-[#...]`, `p-[17px]`）を使用せず、カスタムクラスを使用

### アセット
- [ ] Figmaから実際の画像を書き出し、`public/images/` に保存済み
- [ ] SVG/PNG画像が適切な解像度で保存されている

### スタイリング
- [ ] フォントが正しく読み込まれている（Google Fonts等）
- [ ] `dist/output.css` がビルド済み
- [ ] グローバルスタイルのリセットが適用されている

### HTML構造
- [ ] HTMLがセマンティックに記述されている（header, main, section, article等）
- [ ] alt属性が適切に設定されている

### レスポンシブ
- [ ] モバイルファーストで記述されている
- [ ] 主要なブレークポイント（md:, lg:）で調整されている
- [ ] レスポンシブ対応が完了している

### 差分チェック
- [ ] `/frontend-design` スキルでFigmaデザインとの差分を確認済み
- [ ] 指摘された差分をすべて修正済み
