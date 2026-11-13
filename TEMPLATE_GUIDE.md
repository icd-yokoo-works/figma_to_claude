# テンプレート使用ガイド

このプロジェクトを新しいプロジェクトのベースとして使用する方法を説明します。

## 📦 テンプレートに含まれるもの

### ✅ 残すべきファイル（コアテンプレート）

```
astro-tailwind-template/
├── .claude/              # Claude Code制作フロー（カスタマイズ可能）
├── .gitignore            # Git除外設定
├── public/               # 静的ファイル用ディレクトリ（空）
│   ├── images/
│   ├── icons/
│   └── logos/
├── src/
│   ├── components/       # 再利用可能なコンポーネント
│   ├── layouts/          # ページレイアウト
│   ├── pages/            # ページファイル
│   └── styles/
│       └── global.css    # Tailwind CSS設定
├── astro.config.mjs      # Astro設定
├── package.json          # 依存関係定義
├── package-lock.json     # 依存関係ロック
├── setup.cjs             # セットアップスクリプト
├── tsconfig.json         # TypeScript設定
├── README.md             # プロジェクト説明
└── TEMPLATE_GUIDE.md     # このファイル
```

### ❌ 削除済みのファイル（プロジェクト固有）

以下は既に削除されています：
- `node_modules/` - 依存関係（npm installで再生成）
- `.astro/` - ビルドキャッシュ（自動生成）
- `dist/` - ビルド出力（自動生成）
- `.compare/` - デザイン比較ツール（元プロジェクト固有）
- `.env.local` - 環境変数（プロジェクト固有）
- `.mcp.json` - MCP設定（プロジェクト固有）
- `download-assets.sh` - アセットダウンロードスクリプト（元プロジェクト固有）
- `public/images/*` - プロジェクト固有の画像

---

## 🚀 新しいプロジェクトの始め方

### ステップ1: テンプレートのコピー

```bash
# テンプレートを新しいプロジェクトディレクトリにコピー
cp -r astro-tailwind-template my-new-project
cd my-new-project
```

### ステップ2: プロジェクト情報の更新

#### 2.1 package.json

```json
{
  "name": "my-project-name",
  "description": "My project description"
}
```

#### 2.2 README.md

プロジェクトに合わせてREADME.mdを更新

### ステップ3: 依存関係のインストール

```bash
npm install
```

### ステップ4: 開発サーバーの起動

```bash
npm run dev
```

http://localhost:4321/ でサイトを確認

---

## 🎨 カスタマイズ

### 1. カラースキームの変更

`src/styles/global.css` を編集：

```css
@theme {
  /* プライマリカラー */
  --color-bg-primary: #ffffff;
  --color-text-default: #000000;
  --color-accent-primary: #3b82f6;  /* お好みの色に */

  /* ... */
}
```

### 2. 画像の追加

```bash
# public/ディレクトリに画像を配置
public/
├── images/
│   └── hero-banner.jpg
├── icons/
│   └── logo.svg
└── logos/
    └── company-logo.png
```

### 3. コンポーネントのカスタマイズ

`src/components/` 内のコンポーネントを編集、または新規作成

### 4. ページの追加

`src/pages/` に新しい `.astro` ファイルを作成

例: `src/pages/about.astro` → http://localhost:4321/about

---

## 🛠 Claude Code制作フロー

### .claudeディレクトリの活用

このテンプレートには、Claude Codeを使った効率的な制作フローが含まれています。

#### PROMPT_SAMPLES.md

プロジェクト固有のプロンプトサンプルを記録：

```markdown
# よく使うプロンプト

## コンポーネント作成
「○○のコンポーネントを作成してください」

## デザイン調整
「デザインとの差分を確認して修正してください」
```

**カスタマイズ方法:**
1. `.claude/PROMPT_SAMPLES.md` を開く
2. プロジェクト固有の内容に書き換える
3. チームで共有して、効率的な開発を実現

---

## 📝 ベストプラクティス

### 1. Git管理

```bash
# 初期化
git init
git add .
git commit -m "Initial commit from template"

# リモートリポジトリに接続
git remote add origin <your-repo-url>
git push -u origin main
```

### 2. 環境変数

プロジェクト固有の環境変数は `.env.local` を作成：

```bash
# .env.local（.gitignoreで除外済み）
PUBLIC_API_URL=https://api.example.com
SECRET_KEY=your-secret-key
```

### 3. デプロイ前の確認

```bash
# ビルドテスト
npm run build

# プレビュー
npm run preview
```

---

## 🔧 トラブルシューティング

### 問題: npm installでエラーが発生

```bash
# node_modulesとロックファイルを削除して再インストール
rm -rf node_modules package-lock.json
npm install
```

### 問題: Tailwind CSSのスタイルが適用されない

1. `src/styles/global.css` が正しくインポートされているか確認
2. `astro.config.mjs` でTailwindプラグインが設定されているか確認
3. 開発サーバーを再起動

```bash
# Ctrl+C で停止後
npm run dev
```

### 問題: `@apply` でエラーが発生

Tailwind CSS v4では `@apply` の互換性に問題がある場合があります。

**解決策:** 直接CSSプロパティを使用

```css
/* ❌ 問題が発生する可能性 */
.my-class {
  @apply text-white font-bold;
}

/* ✅ 推奨 */
.my-class {
  color: white;
  font-weight: 700;
}
```

---

## 📚 参考リンク

- [Astro Documentation](https://docs.astro.build/)
- [Tailwind CSS v4 Documentation](https://tailwindcss.com/)
- [Claude Code](https://claude.com/claude-code)

---

## 💡 次のステップ

1. ✅ テンプレートをコピー
2. ✅ 依存関係をインストール
3. ✅ プロジェクト情報を更新
4. ⬜ デザインに合わせてカラースキームを調整
5. ⬜ コンポーネントをカスタマイズ
6. ⬜ コンテンツを追加
7. ⬜ ビルド＆デプロイ

**Happy Coding! 🎉**
