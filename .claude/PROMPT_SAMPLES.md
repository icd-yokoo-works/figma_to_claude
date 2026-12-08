# Figmaデザイン実装 - プロンプトサンプル集

このプロジェクトでFigmaデザインをAstro + Tailwind CSS v4で実装する際の、効率的なプロンプトサンプル集です。

---

## 📋 基本テンプレート（初回実装時）

### パターンA: 新規ページの完全実装

```
/figma-html-coding

以下のFigmaデザインを実装してください:

【実装対象】
- コンポーネント
@https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx

- PC版: 
@https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx

- SP版: 
@https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx


【要件】
- Astro 7.x + Tailwind CSS v4で実装
- セマンティックなHTML（header/main/section/nav等）
- レスポンシブ対応（PC: 1280px / SP: 375px）
- Figmaの変数（色・フォント・余白）を活用
- 画像・アイコンは全てFigmaから取得

【確認事項】
1. フレームの幅・高さを確認
2. 使用されている色・フォント変数を確認
3. コンポーネント構造を確認

```

### パターンB: コンポーネント単位での実装

```
/figma-html-coding

以下のFigmaコンポーネントを実装してください:
https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx

【実装対象コンポーネント】
- ヘッダーナビゲーション
- ヒーローセクション
- カードコンポーネント
- フッター

【ディレクトリ構成】
- src/components/ 以下に各コンポーネントを作成
- 再利用可能な形で実装

【スタイル要件】
- Tailwind CSS v4のユーティリティクラスを使用
- グローバルスタイル（src/styles/global.css）のリセットを考慮
- props経由でバリエーション対応
```

---

## 🔄 追加実装・拡張時

### パターンC: 既存ページへのセクション追加

```
既存の [ページ名] に以下のセクションを追加してください:
https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx

【追加位置】
- [既存セクション名] の下に配置

【既存との統一事項】
- 既存コンポーネントを再利用（src/components/から）
- 既存の余白・グリッドシステムに合わせる
- カラーパレットは既存と統一

【実装後】
- ビルドエラーがないか確認
- レスポンシブ対応を確認
```

### パターンD: バリエーション・状態の追加

```
[コンポーネント名] に以下の状態・バリエーションを追加してください:
https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx

【追加する状態】
- ホバー状態
- アクティブ状態
- ディセーブル状態

【実装方法】
- Tailwind CSS のホバー修飾子を使用（hover:, focus:, disabled: 等）
- アクセシビリティ対応（aria属性、キーボード操作）
```

---

## 🎨 デザイン比較・修正時

### パターンF: 特定箇所の修正指示

```
Figmaデザインとの比較の結果、以下の箇所に差分があります:

【差分箇所と修正内容】
1. ヘッダー部分
   - 実装が36px下にずれている
   - padding-top を調整してください

2. 見出しフォント
   - サイズが異なる（実装: 24px / デザイン: 28px）
   - text-[28px] に変更

3. カード間の余白
   - gap が不足（実装: 16px / デザイン: 24px）
   - gap-6 に変更
```

---

## 🛠️ よくあるパターン別

### パターンG: レスポンシブ対応の強化

```
以下のページのレスポンシブ対応を強化してください:
[ページ名]

【対応内容】
- タブレット対応（768px - 1024px）
- 横長画像のアスペクト比維持
- テキストの折り返し最適化
- ナビゲーションメニューのモバイル対応

【Figmaデザイン】
- SP版: https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx
- タブレット版: （あれば）
```

### パターンH: パフォーマンス最適化

```
実装済みページのパフォーマンスを最適化してください:

【最適化項目】
1. 画像の最適化
   - WebP形式への変換
   - レスポンシブ画像（srcset）の追加
   - 遅延読み込み（loading="lazy"）

2. CSS の最適化
   - 未使用のTailwindクラスを削除
   - カスタムプロパティの整理

3. Astroビルドの最適化
   - コンポーネントの静的生成確認
   - バンドルサイズの確認
```

### パターンI: アクセシビリティ対応

```
以下のページにアクセシビリティ対応を追加してください:
[ページ名]

【対応項目】
- セマンティックHTML の見直し
- ARIA属性の追加（role, aria-label, aria-hidden）
- キーボードナビゲーション対応
- フォーカス表示の最適化
- カラーコントラストの確認（WCAG AA準拠）
- スクリーンリーダー対応
```

---

## 📊 効率的な指示のポイント

### ✅ 良い指示の例

```
/figma-html-coding

トップページのヒーローセクションを実装してください:
https://www.figma.com/design/xxxxxxxx?node-id=123-456

【実装要件】
- PC版 (1280px): node-id 123-456
- SP版 (375px): node-id 123-789
- 背景画像はFigmaから取得（public/images/に配置）
- 見出しはh1タグ、Google Fonts "Noto Sans JP" Bold使用
- CTAボタンは再利用可能なコンポーネントとして作成（src/components/Button.astro）

【レイアウト】
- コンテナ最大幅: 1200px
- 左右パディング: PC 120px / SP 16px
- 縦方向の余白: PC 160px / SP 80px
```

### ❌ 避けるべき曖昧な指示

```
このページを作ってください（FigmaのURLのみ）
```

---

## 🎯 段階的な実装フロー

### ステップ1: デザイン確認

```
以下のFigmaデザインの構造を確認してください:
https://www.figma.com/design/xxxxxxxx?node-id=xxx-xxx

【確認項目】
- フレームサイズ（PC/SP）
- 使用されているコンポーネント一覧
- カラー変数・フォント変数
- 画像・アイコンの数と種類
```

### ステップ2: コンポーネント実装

```
確認した構造に基づき、以下の順序で実装してください:

1. 共通コンポーネント（優先）
   - Button
   - Card
   - Navigation

2. レイアウトコンポーネント
   - Header
   - Footer
   - Container

3. ページ固有セクション
   - Hero
   - Features
   - Contact
```

### ステップ3: ページ組み立て

```
作成したコンポーネントを使用して、以下のページを組み立ててください:

- src/pages/index.astro
  - Heroセクション
  - Featuresセクション
  - Contactセクション
  - Footerを含める

【レイアウト】
- 各セクションはsectionタグで区切る
- 適切な余白（section間: 80px PC / 40px SP）
```

---

## 💡 Tips: より効率的な指示のために

### 1. 具体的なnode-idを指定
❌ 「トップページを実装して」
✅ 「https://www.figma.com/design/xxx?node-id=123-456 のフレームを実装して」

### 2. 優先順位を明示
「以下の順序で実装:
1. ヘッダー（最優先）
2. ヒーローセクション
3. その他のセクション」

### 3. 制約条件を明記
「画像は全てWebP形式で、public/images/に配置」
「フォントはNoto Sans JP、ウェイトはRegular(400)とBold(700)のみ」

### 4. 完了条件を定義
「ビルドエラーなし」
「全てのリンクが動作する」

---

## 📁 プロジェクト構成の参照

```
プロジェクト構成:
- Astro 7.4.11
- Tailwind CSS 4.3.5 (@tailwindcss/vite)
- TypeScript 5.3.0

ディレクトリ:
src/
├── components/  # 再利用可能なコンポーネント
├── layouts/     # ページレイアウト
├── pages/       # ページファイル（ルーティング）
├── styles/      # グローバルCSS
└── env.d.ts

public/
├── images/      # 画像ファイル
├── icons/       # アイコン
└── logos/       # ロゴ
```

---

このサンプル集を参考に、Figmaデザインの実装を効率的に進めてください。
