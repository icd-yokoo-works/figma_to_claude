# レスポンシブ対応ルール

Tailwind CSS を使用したレスポンシブデザインの実装ルールを定義します。

## 1. 基本方針

### モバイルファースト
Tailwind CSS はモバイルファーストなので、**クラスはモバイル向けを基準に記述し、ブレークポイント以上で上書き**する。

```html
<!-- モバイル: 縦積み、PC: 横並び -->
<div class="flex flex-col md:flex-row gap-4">
  ...
</div>
```

## 2. ブレークポイント

### Tailwind CSS デフォルト
- `sm:` 640px 以上（スマートフォン横向き）
- `md:` 768px 以上（タブレット）
- `lg:` 1024px 以上（PC）
- `xl:` 1280px 以上（大画面PC）
- `2xl:` 1536px 以上（超大画面）

### Figmaフレーム幅との対応
Figmaのフレーム幅を基準にブレークポイントを決める:

- **SP**: 375px → 基準（プレフィックスなし）
- **Tablet**: 768px → `md:` 以上
- **PC**: 1280px → `md:` または `lg:` 以上

**例**:
```html
<!-- SP 375px / PC 1280px の場合 -->
<section class="py-16 md:py-32">
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 md:gap-16">
    ...
  </div>
</section>
```

## 3. レスポンシブパターン

### パターン1: レイアウト方向
```html
<!-- モバイル: 縦積み、PC: 横並び -->
<div class="flex flex-col md:flex-row gap-6">
  <div class="w-full md:w-1/2">コンテンツ1</div>
  <div class="w-full md:w-1/2">コンテンツ2</div>
</div>
```

### パターン2: グリッドカラム数
```html
<!-- モバイル: 1列、タブレット: 2列、PC: 3列 -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <div>カード1</div>
  <div>カード2</div>
  <div>カード3</div>
</div>
```

### パターン3: パディング・マージン
```html
<!-- モバイル: 小さめ、PC: 大きめ -->
<section class="px-4 md:px-10 py-16 md:py-32">
  ...
</section>
```

### パターン4: フォントサイズ
```html
<!-- モバイル: 小さめ、PC: 大きめ -->
<h1 class="text-3xl md:text-5xl lg:text-6xl font-bold">
  見出し
</h1>
```

### パターン5: 高さ
```html
<!-- モバイル: 低め、PC: 高め -->
<section class="h-[350px] md:h-[600px] lg:h-[870px]">
  ...
</section>
```

### パターン6: 表示/非表示
```html
<!-- モバイルのみ表示 -->
<div class="block md:hidden">
  モバイルメニュー
</div>

<!-- PCのみ表示 -->
<div class="hidden md:block">
  PCメニュー
</div>
```

### パターン7: 画像切り替え
```html
<!-- picture要素で画像を切り替え -->
<picture>
  <source media="(min-width: 768px)" srcset="/images/hero-pc.jpg">
  <img src="/images/hero-sp.jpg" alt="ヒーロー画像">
</picture>

<!-- または Tailwind で表示切り替え -->
<img src="/images/hero-sp.jpg" alt="" class="block md:hidden">
<img src="/images/hero-pc.jpg" alt="" class="hidden md:block">
```

## 4. コンテナ幅

### 基本パターン
```html
<section class="w-full">
  <div class="max-w-screen-xl mx-auto px-4 md:px-10">
    <!-- コンテンツ -->
  </div>
</section>
```

### 幅の制限
- `max-w-screen-sm` (640px)
- `max-w-screen-md` (768px)
- `max-w-screen-lg` (1024px)
- `max-w-screen-xl` (1280px)
- `max-w-screen-2xl` (1536px)
- 任意値: `max-w-[1280px]`

## 5. ギャップとスペーシング

### レスポンシブなギャップ
```html
<!-- モバイル: gap-4 (1rem = 16px)、PC: gap-8 (2rem = 32px) -->
<div class="flex flex-col gap-4 md:gap-8 lg:gap-16">
  ...
</div>
```

### セクション間のスペーシング
```html
<!-- モバイル: py-12、タブレット: py-16、PC: py-32 -->
<section class="py-12 md:py-16 lg:py-32">
  ...
</section>
```

## 6. タイポグラフィ

### レスポンシブなフォントサイズ
```html
<!-- 見出し -->
<h1 class="text-2xl md:text-4xl lg:text-5xl font-bold">大見出し</h1>
<h2 class="text-xl md:text-3xl lg:text-4xl font-bold">中見出し</h2>
<h3 class="text-lg md:text-2xl lg:text-3xl font-medium">小見出し</h3>

<!-- 本文 -->
<p class="text-sm md:text-base lg:text-lg">本文テキスト</p>
```

### 行間
```html
<!-- モバイル: leading-relaxed、PC: leading-loose -->
<p class="leading-relaxed md:leading-loose">
  長い文章の場合は行間を調整...
</p>
```

## 7. ナビゲーション

### ハンバーガーメニューパターン
```html
<nav class="flex items-center justify-between">
  <!-- ロゴ -->
  <a href="/" class="flex items-center">
    <img src="/logos/logo.svg" alt="ロゴ" class="h-8 md:h-12">
  </a>

  <!-- モバイル: ハンバーガーボタン -->
  <button class="block md:hidden" aria-label="メニュー">
    <svg class="w-6 h-6">...</svg>
  </button>

  <!-- PC: 通常メニュー -->
  <ul class="hidden md:flex gap-6">
    <li><a href="#about">会社概要</a></li>
    <li><a href="#topics">トピックス</a></li>
    <li><a href="#contact">お問い合わせ</a></li>
  </ul>
</nav>
```

## 8. 画像のレスポンシブ対応

### object-fit で比率維持
```html
<!-- カバー（切り抜き） -->
<img src="..." alt="..." class="w-full h-48 md:h-72 object-cover">

<!-- コンテイン（全体表示） -->
<img src="..." alt="..." class="w-full h-48 md:h-72 object-contain">
```

### アスペクト比固定
```html
<!-- 16:9 -->
<div class="aspect-video">
  <img src="..." alt="..." class="w-full h-full object-cover">
</div>

<!-- 4:3 -->
<div class="aspect-4/3">
  <img src="..." alt="..." class="w-full h-full object-cover">
</div>
```

## 9. テスト環境

### ブラウザの開発者ツール
1. Chrome DevTools を開く（F12）
2. デバイスツールバーを有効化（Ctrl+Shift+M / Cmd+Shift+M）
3. 主要なデバイスサイズでテスト:
   - iPhone SE (375px)
   - iPad (768px)
   - Desktop (1280px)

### Figma公式デザインスキル (frontend-design) での確認

レスポンシブ対応の確認には、`/frontend-design` スキルを使用します。

**手順**:
1. 開発サーバーを起動（`npm run dev`）
2. 各ブレークポイント（SP, Tablet, PC）ごとに `/frontend-design` スキルを実行
3. FigmaのURL（フレーム指定）と、実装したページのURLを指定
4. スキルが自動的にFigmaデザインと実装を比較し、差分を指摘

**例（SPサイズ）**:
```
/frontend-design
Figma URL: https://www.figma.com/design/[fileKey]/[fileName]?node-id=[SP-nodeId]
実装URL: http://localhost:4321
```

**例（PCサイズ）**:
```
/frontend-design
Figma URL: https://www.figma.com/design/[fileKey]/[fileName]?node-id=[PC-nodeId]
実装URL: http://localhost:4321
```

## 10. チェックリスト

### デザイン取得時
- [ ] Figma で SP / Tablet / PC の全フレームを確認
- [ ] 各フレームの幅・高さを記録
- [ ] ブレークポイントを決定

### 実装時
- [ ] モバイルファーストで記述
- [ ] 主要なブレークポイント（md:, lg:）で調整
- [ ] グリッドのカラム数を調整
- [ ] パディング・マージン・ギャップを調整
- [ ] フォントサイズを調整
- [ ] 画像の切り替え・リサイズを実装

### テスト時
- [ ] Chrome DevTools で各デバイスサイズを確認
- [ ] `/frontend-design` スキルで各ブレークポイント（SP, Tablet, PC）のFigmaデザインと比較
- [ ] 指摘された差分をすべて修正
- [ ] 横向き・縦向きの両方を確認
- [ ] タッチ操作を考慮（ボタンサイズ、タップ領域）

## 11. よくある問題と対処法

### 問題1: モバイルで横スクロールが発生
**原因**: 要素の幅が viewport を超えている
**対処**: `w-full` + `max-w-full` + `overflow-hidden` を追加

```html
<section class="w-full max-w-full overflow-hidden">
  ...
</section>
```

### 問題2: PCで余白が大きすぎる/小さすぎる
**原因**: レスポンシブなスペーシングが未設定
**対処**: `py-12 md:py-24 lg:py-32` のように段階的に指定

### 問題3: 画像が潰れる・伸びる
**原因**: アスペクト比が保たれていない
**対処**: `object-cover` または `aspect-*` を使用

```html
<img src="..." class="w-full h-auto object-cover">
```

### 問題4: フォントサイズが読みにくい
**原因**: レスポンシブなフォントサイズが未設定
**対処**: `text-base md:text-lg lg:text-xl` のように調整
