# Astro + Tailwind CSS プロジェクトテンプレート

Astro + Tailwind CSS v4で構築された、企業サイト・IR情報サイト向けのプロジェクトテンプレートです。
Claude Codeを活用したAI駆動型開発フローを採用しています。

## 📋 目次

- [技術スタック](#技術スタック)
- [クイックスタート](#クイックスタート)
- [Claude Code開発フロー](#claude-code開発フロー)
- [プロジェクト構成](#プロジェクト構成)
- [カスタマイズ](#カスタマイズ)
- [デプロイメント](#デプロイメント)

---

## 技術スタック

### フレームワーク・ライブラリ
- **Astro** 7.4.11 - 静的サイトジェネレーター
- **Tailwind CSS** 4.3.5 - ユーティリティファーストCSSフレームワーク
- **TypeScript** 5.3.0 - 型安全な開発

### 開発ツール（事前準備）
- **Node.js** >= 22.22.0 
  https://nodejs.org/ja/download
- **git**
  https://git-scm.com/install/windows
- **Claude Code** - AI駆動型開発環境（オプション）
- エディタ、VS Code、 Zed、 Cursorなど
  
  環境設定 ※VS Codeの場合
  ```
  【ターミナルのデフォルトをgitに変更する】
  1. VS Codeで Ctrl + Shift + P（Macは Cmd + Shift + P）を押し、コマンドパレットを開きます。
  2. Terminal: Select Default Profile（日本語表示の場合は「ターミナル: 既定のプロファイルの選択」）と入力して選択します。
  3. 表示される一覧から Git Bash を選択します。
  ```

---

## クイックスタート

### 1. 依存関係のインストール

```bash
npm install
```

### 2. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで http://localhost:4321/ にアクセス

### 3. ビルド

```bash
npm run build
```

ビルド結果は `dist/` ディレクトリに出力されます。

### 4. プレビュー

```bash
npm run preview
```

---

## Claude Code開発フロー

このテンプレートは、Claude Codeを使った効率的な開発フローを想定しています。

### .claudeディレクトリ

- **PROMPT_SAMPLES.md** - プロジェクト固有のプロンプトサンプル集
- **skills/** - カスタムスキル（必要に応じて追加）

### 推奨される開発フロー

1. **デザイン確認**: Figma等のデザインツールで要件を確認
2. **Claude Codeで実装**: AI支援により効率的にコンポーネントを実装
3. **ビジュアル確認**: ブラウザで表示を確認
4. **反復改善**: Claude Codeと対話しながら調整

---

## プロジェクト構成

```
.
├── .claude/              # Claude Code設定・プロンプトサンプル
├── public/               # 静的ファイル（画像、アイコンなど）
│   ├── images/          # 画像ファイル
│   ├── icons/           # アイコンファイル
│   └── logos/           # ロゴファイル
├── src/
│   ├── components/      # Astroコンポーネント
│   ├── layouts/         # レイアウトコンポーネント
│   ├── pages/           # ページファイル
│   └── styles/          # グローバルスタイル
│       └── global.css   # Tailwind CSS設定
├── astro.config.mjs     # Astro設定
├── package.json
├── tsconfig.json
└── README.md
```

---

## カスタマイズ

### 1. プロジェクト情報の変更

`package.json` を編集：

```json
{
  "name": "your-project-name",
  "description": "Your project description"
}
```

### 2. カラー・テーマのカスタマイズ

`src/styles/global.css` の `@theme` セクションを編集：

```css
@theme {
  /* Colors */
  --color-bg-primary: #ffffff;
  --color-text-default: #000000;
  /* ... */
}
```

### 3. 画像の配置

`public/` ディレクトリに画像を配置：

- `public/images/` - コンテンツ画像
- `public/icons/` - アイコン
- `public/logos/` - ロゴ

### 4. コンポーネントの追加

`src/components/` にAstroコンポーネントを追加し、`src/pages/` で使用します。

---

## デプロイメント

### Netlify

```bash
npm run build
```

`dist/` ディレクトリをデプロイ

### Vercel

```bash
npx vercel
```

### 静的ホスティング

```bash
npm run build
```

`dist/` ディレクトリの内容を任意の静的ホスティングサービスにアップロード

---

## ライセンス

このテンプレートは自由に使用・改変できます。

---

## サポート

問題が発生した場合：

1. `node_modules` と `.astro` を削除して再インストール
   ```bash
   rm -rf node_modules .astro
   npm install
   ```

2. Tailwind CSS v4の互換性問題が発生した場合
   - `@apply` ディレクティブの使用を最小限に
   - 直接CSSプロパティを使用することを推奨

---

**Happy Coding with Claude Code! 🚀**
