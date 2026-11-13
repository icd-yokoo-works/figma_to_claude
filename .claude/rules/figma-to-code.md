# Figma → Code 変換ルール

Figmaデザインからコードへ変換する際の基本ルールを定義します。

## 1. デザイン情報の取得

### 必須情報
- **メタデータ**: フレームの幅・高さ（ビューポート設定に使用）
- **デザインコンテキスト**: レイアウト・スタイル情報
- **変数定義**: 色・フォント・余白などのデザイントークン
- **スクリーンショット**: 正解画像（`.compare/design/<frame>.png` に保存）

### 取得手順
1. FigmaのURLからfileKeyとnodeIdを抽出
2. `get_metadata` でフレーム寸法を取得
3. `get_design_context` でレイアウト情報を取得
4. `get_variable_defs` でデザイントークンを取得
5. `get_screenshot` で正解画像を保存

## 2. デザイントークンの扱い

### Tailwind v4での実装
- `src/input.css` の `@theme` ディレクティブにトークンを定義
- 変数名は `--color-primary`、`--spacing-section` のような形式
- クラス名から直接参照: `bg-primary`、`gap-section`
- **任意値 (`bg-[#...]`) は最小限に抑える**

### 例
```css
@import "tailwindcss";

@theme {
  --color-primary: #2f2c77;
  --color-secondary: #e8344a;
  --spacing-section: 8rem;
  --font-family-base: "Noto Sans JP", sans-serif;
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

## 9. 完成条件チェックリスト

- [ ] 全フレームの `.compare/design/<frame>.png` が保存されている
- [ ] `src/input.css` にデザイントークンが定義されている
- [ ] フォントが正しく読み込まれている
- [ ] `dist/output.css` がビルド済み
- [ ] 画像が `public/images/` または `assets/` に保存されている
- [ ] HTMLがセマンティックに記述されている
- [ ] レスポンシブ対応が完了している
