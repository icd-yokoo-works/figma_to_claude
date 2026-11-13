# ”your_project_name" web版

## プロジェクト概要
Astroを使用したStatic Site Generatorベースの構成です。

## 技術スタック
- **Framework**: Astro (Static Site Generator)
- **言語**: TypeScript / JavaScript
- **スタイリング**: Tailwind CSS v4 (Vite Plugin統合)
- **ノードバージョン**: 22.22.0 以上

## プロジェクト構成

### ディレクトリ構造（※適宜変更する）
```
Root/
├── src/
│   ├── layouts/          # レイアウトコンポーネント
│   │   ├── BaseLayout.astro           # 基本レイアウト
│   │   ├── PageLayout.astro           # ページ用レイアウト
│   │   └── NewsLayout.astro           # ニュース用レイアウト
│   ├── pages/            # ページファイル（ファイルベースルーティング）
│   │   ├── index.astro               # トップページ
│   │   ├── message/
│   │   │   └── index.astro           # 代表メッセージ
│   │   ├── financial/
│   │   │   └── index.astro           # 業績
│   │   └── news/
│   │       ├── index.astro           # ニュース一覧
│   │       └── [slug].astro          # ニュース詳細ページ
│   ├── components/       # 再利用可能なコンポーネント
│   │   ├── Header.astro
│   │   ├── Footer.astro
│   │   ├── Navigation.astro
│   │   ├── Card.astro
│   │   ├── Button.astro
│   │   └── ...
│   ├── content/          # コンテンツ（Markdown）
│   │   └── news/         # ニュース記事
│   │       ├── 2026-11-02-news1.md
│   │       └── 2026-11-03-news2.md
│   ├── styles/           # グローバルスタイル
│   │   ├── global.css    # グローバルスタイル（Tailwind v4対応）
│   │   └── input.css     # Tailwind v4設定（@theme ディレクティブ）
│   ├── utils/            # ユーティリティ関数
│   │   ├── date.ts       # 日付フォーマッティング
│   │   ├── slug.ts       # スラッグ生成
│   │   └── ...
│   └── types/            # TypeScript型定義
│       └── content.ts
├── public/               # 静的アセット
│   ├── images/
│   ├── documents/        # PDF等のダウンロードファイル
│   └── ...
├── astro.config.mjs      # Astro設定（Tailwind v4統合）
├── tsconfig.json         # TypeScript設定
├── package.json
└── CLAUDE.md             # このファイル
```

### コンテンツ構成

#### ページ一覧
| ページ | パス | 説明 | コンテンツ形式 |
|--------|------|------|----------------|
| トップページ | `/` | サイトホーム | Astro |
| 代表メッセージ | `/message/` | 代表メッセージ | Astro |
| 業績 | `/financial/` | 業績 | Astro |
| ニュース一覧 | `/news/` | ニュース記事一覧 | 動的生成 |
| ニュース詳細 | `/news/[slug]/` | 個別ニュース記事 | Markdown |

#### Markdownファイル構成

**ニュース記事** (`src/content/news/`)
```yaml
---
title: "ニュースタイトル"
date: 2024-01-15
slug: "news-title-1"
category: "お知らせ" | "決算" | "イベント"
---
記事本文
```

**ページコンテンツ** (`src/content/pages/`)
```yaml
---
title: "ページタイトル"
lastUpdated: 2024-01-15
---
ページ本文
```

## セットアップ

### 1. 依存関係のインストール
```bash
npm install
```

### 2. 開発サーバーの起動
```bash
npm run dev
```

### 3. ビルド
```bash
npm run build
```

### 4. プレビュー
```bash
npm run preview
```

## 開発ガイドライン

### ページの追加

#### 静的ページの作成
1. `src/pages/` に `.astro` ファイルを作成
2. レイアウトをインポートして使用

```astro
---
import PageLayout from '@layouts/PageLayout.astro';
---

<PageLayout title="ページタイトル">
  <h1>ページコンテンツ</h1>
</PageLayout>
```

#### Markdownコンテンツの使用
1. `src/content/` フォルダにMarkdownファイルを作成
2. ページでコンテンツをクエリして表示

```astro
---
import { getCollection } from 'astro:content';
import NewsLayout from '@layouts/NewsLayout.astro';

const news = await getCollection('news');
---

<NewsLayout>
  {news.map(article => (
    <h2>{article.data.title}</h2>
  ))}
</NewsLayout>
```

### コンポーネントの作成
- 再利用可能なコンポーネントは `src/components/` に配置
- 大文字で始まるファイル名を使用（例: `Card.astro`）
- プロップスでカスタマイズ可能に

### スタイリング
- Tailwind CSS v4を使用（`class="..."`で使用）
- デザイントークンは `src/styles/input.css` の `@theme` ディレクティブに定義
- グローバルスタイルは `src/styles/global.css` に配置
- コンポーネントスコープのスタイルは `<style>` タグ内に記述
- 設定ファイル不要（`astro.config.mjs` で `@tailwindcss/vite` プラグインを使用）

### ニュース記事の追加方法
1. `src/content/news/YYYY-MM-DD-title.md` というファイル名で作成
2. フロントマターでメタデータを指定

```markdown
---
title: "ニュースタイトル"
date: 2024-01-15
slug: "news-title"
category: "お知らせ"
---

## 記事内容

記事の本文をここに記述します。
```

### ブランチング戦略
- `main` - 本番環境
- `develop` - 開発環境
- `feature/*` - 機能開発
- `fix/*` - バグ修正

## 主な機能要件
- [x] トップページ
- [x] 代表メッセージページ
- [x] 業績ページ
- [ ] ニュース一覧・詳細ページ
- [ ] レスポンシブデザイン
- [ ] ページネーション（ニュース）
- [ ] OGP設定
- [ ] SEO最適化
- [ ] アクセシビリティ対応

## 環境設定

### 環境変数
`.env.example` を参考に `.env` ファイルを作成してください。

```env
# サイト設定
PUBLIC_SITE_URL=https://example.com
PUBLIC_SITE_TITLE=”your_project_name"
PUBLIC_SITE_DESCRIPTION=”site_name

# ビルド設定
NODE_ENV=production
```

## コンポーネント設計

### 共通コンポーネント一覧

| コンポーネント | 役割 | 使用箇所 |
|---|---|---|
| `Header` | サイトヘッダー | 全ページ |
| `Footer` | サイトフッター | 全ページ |
| `Navigation` | グローバルナビゲーション | Header内 |
| `Card` | 情報カード | トップページ |
| `Button` | ボタン | 各ページ |
| `Breadcrumb` | パンくずリスト | 各ページ |

### レイアウトの構成

```
BaseLayout (最上位)
├── Header
├── Navigation
├── Slot (コンテンツ)
├── Footer
└── Scripts
```

## スタイルガイドライン

### カラーパレット
```css
/* プライマリカラー */
--color-primary: #1a365d;      /* 濃紺 */
--color-primary-light: #2c5aa0; /* 薄紺 */

/* ニュートラルカラー */
--color-white: #ffffff;
--color-black: #000000;
--color-gray-50: #f9fafb;
--color-gray-100: #f3f4f6;
--color-gray-200: #e5e7eb;
--color-gray-500: #6b7280;
```

### フォント設定
- 見出し: 「游ゴシック体」「メイリオ」等の sans-serif
- 本文: 「游明朝体」「ヒラギノ明朝」等の serif
- コード: 「Courier New」「Consolas」等の monospace

### レスポンシブブレークポイント
```css
- sm: 375px
- md: 768px
- lg: 1280px
```

## デプロイメント

### ビルド
```bash
npm run build
# 出力: dist/ ディレクトリ
```

### デプロイ先オプション


## トラブルシューティング