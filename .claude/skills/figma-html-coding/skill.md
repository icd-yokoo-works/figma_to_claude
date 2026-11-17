# Figma → HTML + Tailwind コーディング(コーディングのみ)

Figmaからデザインを取得し、HTML + Tailwind CSSで実装するところまでを担当する。
Static Site Generatorとして Astroを使用する (https://astro.build/)
Playwrightでの撮影・pixelmatch比較・差分の修正ループは **`figma-html-compare-fix` スキル** が担当する(このスキルでは行わない)。

## 参照ルール

詳細なコーディングルールは以下を参照:
- `.claude/rules/figma-to-code.md` - Figma→Code変換の詳細ルール
- `.claude/rules/coding-style.md` - HTMLタグの使い分け、グローバルスタイルリセット
- `.claude/rules/responsive.md` - レスポンシブ対応パターン

## 前提

- Figma MCPサーバーが接続されていること(`get_design_context` / `get_screenshot` / `get_variable_defs` / `get_metadata`)。
- Figma MCPサーバーが接続できなかった場合は、推測で進めず、処理を中断し、設定方法、確認方法を明示する。
- `node -v` でNode.jsが使えること。

## Step 1. Figmaからデザインを取得

1. ユーザーからFigmaのURL(node-id付き)を受け取る。PC/SPなど比較対象のフレームを全て確認する。
2. `figma:figma-design-to-code` スキルがある場合は、`get_design_context` を呼ぶ前に必ず読み込んでその指示に従う。
3. フレームごとに `get_metadata`, `get_design_context`, `get_variable_defs`, `get_screenshot` を取得する（詳細は `figma-to-code.md` 参照）。
4. 画像・アイコンは `public/images/` に書き出す。仮画像やプレースホルダで代用しない。
5. フレーム名・幅・高さの一覧をユーザーに提示する。

## Step 2. HTML + Tailwind CSS + Astro でコーディング

### コーディングの進め方

1. **Figmaの変数とコンポーネントを確認**: `get_variable_defs` で取得した変数を把握し、Figmaのコンポーネント構造を理解する。
2. **design.mdファイルを確認**: プロジェクト内に`.*/**/design.md`ファイルがある場合はそちらも確認する。
3. **パーツ単位でコーディング**: 個別のコンポーネント（ボタン、カード、ナビゲーションなど）を作成する。
4. **ページ全体を構築**: パーツを組み合わせて、最終的なページ全体を完成させる。
5. **レスポンシブ対応**: コンポーネント、ページレイアウトを確認し、レスポンシブ設定を行う。適宜、SPのレイアウト（Figmaデータ）を要求する。

### 実装時の注意点

- **Tailwind v4とデザイントークン**: `figma-to-code.md` の手順に従う
- **HTMLタグの使い分け**: `coding-style.md` の「HTMLタグの使い分けルール」を参照
- **グローバルスタイルのリセット**: `coding-style.md` の「グローバルスタイルのリセット」を参照
- **レスポンシブ対応**: `responsive.md` のパターンとブレークポイント設定を参照

## 成果物

詳細なディレクトリ構成は `figma-to-code.md` を参照。

主要な成果物:
- `src/styles/global.css` - Tailwind v4 の読み込み + `@theme` によるデザイントークン定義
- `src/layouts/BaseLayout.astro` - 共通レイアウト（Header / Footer / フォント読み込み）
- `src/components/*.astro` - 再利用コンポーネント（Header, Footer, Card, Button など）
- `src/pages/index.astro` - ページ実装（その他ページは `src/pages/<path>/index.astro`）
- `public/images/` - 画像・SVG（アイコンは `public/icons/`、ロゴは `public/logos/`）
- `dist/` - `npm run build` によるビルド結果（Tailwind は `@tailwindcss/vite` 経由で自動ビルド）

## 完了条件

- [ ] `src/styles/global.css` の `@theme` にFigma Variables由来のデザイントークンが定義済み
- [ ] 任意値（`bg-[#...]`, `p-[17px]` など）を使わず、テーマクラスで実装済み（例外はコメントで理由を記載）
- [ ] 共通パーツが `src/components/` にコンポーネント化され、`BaseLayout.astro` 経由で使用されている
- [ ] `src/pages/index.astro`（および対象ページ）が実装済み
- [ ] 画像が `public/images/` に保存済み（仮画像・プレースホルダなし）
- [ ] `npm run build` がエラーなく完了する
- [ ] フレーム名・幅・高さの一覧をユーザーに提示済み
- [ ] 次工程: `npm run dev` で開発サーバーを起動し、`/frontend-design` スキルでFigmaデザインとの差分確認・修正（ユーザーが希望した場合）