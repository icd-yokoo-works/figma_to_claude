# スクリーンショット比較・修正(撮影 → 比較 → 修正ループ)

実装済みHTMLのスクリーンショットをPlaywrightで撮り、Figmaの正解画像と **pixelmatch(Node.jsライブラリ)** で比較し、
ユーザー確認を挟みながら差分を直していく。コーディング(Figma取得・HTML+Tailwind実装)は `figma-html-coding` スキルが担当する。
ImageMagickは使わない(npmパッケージのみで完結し、Windows/Mac共通で動く)。

比較の基本は **「赤重ね」**: デザインを明るい赤、実装を濃い赤にして乗算で重ねる。
**明るい赤と濃い赤のずれ(二重に見える部分)がなくなるまで調整する。**

**重要: `.compare/shot.mjs` と `.compare/compare.mjs` は初回に1度だけ作成する。** 2回目以降のイテレーションでは、保存済みスクリプトをそのまま実行するだけでよい(このスキルのスクリプト部分を読み直さない)。

## 前提

- `figma-html-coding` の成果物が揃っていること: `index.html`、ビルド済み `dist/output.css`、`.compare/design/<frame>.png`、各フレームの幅。
- 初回のみツールを確認・導入する:

```bash
node -v
npm i -D playwright pngjs pixelmatch
npx playwright install chromium
```

- `pngjs` / `pixelmatch` はネイティブバイナリ不要の純JavaScript。管理者権限なしで入る。
- `package.json` に `"type": "module"` が無い場合でも、スクリプトは `.mjs` なのでそのまま動く。

## ディレクトリ構成(.compare)

```
.compare/
├─ design/<frame>.png  # Figmaの正解画像
├─ actual/<frame>.png  # Playwright撮影
├─ diff/<frame>-iterN* # 比較結果(画像・ビューア)
├─ shot.mjs            # 撮影スクリプト
└─ compare.mjs         # 比較スクリプト
```

## Step 3. Playwrightで撮影

`.compare/shot.mjs` を作成:

```js
// usage: node .compare/shot.mjs <url> <width> <out.png> [design.png]
// design.png を渡すと、その画像幅 ÷ width から倍率(1x/2x)を自動で合わせる
import fs from 'node:fs';
import { chromium } from 'playwright';
import { PNG } from 'pngjs';

const [url, width, out, designPath] = process.argv.slice(2);
const w = Number(width);
let scale = 1;
if (designPath) {
  const dw = PNG.sync.read(fs.readFileSync(designPath)).width;
  scale = dw / w;
}
const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: w, height: 800 }, deviceScaleFactor: scale });
await page.goto(url, { waitUntil: 'networkidle' });
await page.evaluate(() => document.fonts.ready);
// アニメーション・カーソル点滅を止めて結果を安定させる
await page.addStyleTag({ content: '*,*::before,*::after{animation:none!important;transition:none!important;caret-color:transparent!important}' });
await page.screenshot({ path: out, fullPage: true });
await browser.close();
console.log(`saved ${out} (viewport ${w}px, scale ${scale})`);
```

実行例(**width はFigmaフレームの幅**、第4引数にデザイン画像を渡して倍率を自動一致させる):

```bash
node .compare/shot.mjs "file://$PWD/index.html" 1440 .compare/actual/pc.png .compare/design/pc.png
```

- Windows(PowerShell)では URL を `file:///C:/path/to/index.html` の形式で渡す。開発サーバーがあれば `http://localhost:xxxx` でよい。
- 撮影前に `dist/output.css` がビルド済みであることを確認する。

## Step 4. 比較(pixelmatch + 赤重ね + ビューア)

`.compare/compare.mjs` を作成:

```js
// usage: node .compare/compare.mjs <design.png> <actual.png> <outPrefix>
// 例:   node .compare/compare.mjs .compare/design/pc.png .compare/actual/pc.png .compare/diff/pc-iter1
import fs from 'node:fs';
import path from 'node:path';
import { PNG } from 'pngjs';
import pixelmatch from 'pixelmatch';

const [designPath, actualPath, outPrefix] = process.argv.slice(2);
if (!outPrefix) { console.error('usage: node compare.mjs <design.png> <actual.png> <outPrefix>'); process.exit(1); }

const read = (p) => PNG.sync.read(fs.readFileSync(p));
const d0 = read(designPath), a0 = read(actualPath);

if (d0.width !== a0.width) {
  console.error(`幅が一致しません design=${d0.width}px actual=${a0.width}px。` +
    `shot.mjs に design 画像を渡して倍率を合わせて撮り直してください。`);
  process.exit(2);
}

const W = d0.width, H = Math.max(d0.height, a0.height);
// 短い方を白で延長して高さを揃える
const pad = (img) => {
  const out = new PNG({ width: W, height: H });
  out.data.fill(255);
  img.data.copy(out.data, 0, 0, img.data.length);
  return out;
};
const d = pad(d0), a = pad(a0);
const diff = new PNG({ width: W, height: H });

const diffPixels = pixelmatch(d.data, a.data, diff.data, W, H, {
  threshold: 0.1,   // 色の許容差(0〜1)。小さいほど厳しい。微妙な色違いも拾うなら 0.05
  includeAA: false, // アンチエイリアス差は無視
  alpha: 0.2,       // 背景を薄く残して位置が分かるようにする
});

// 左右並べ: design | actual | diff
const side = new PNG({ width: W * 3, height: H });
[d, a, diff].forEach((img, i) => PNG.bitblt(img, side, 0, 0, W, H, W * i, 0));

// 50%オーバーレイ
const overlay = new PNG({ width: W, height: H });
for (let i = 0; i < d.data.length; i += 4) {
  for (let c = 0; c < 3; c++) overlay.data[i + c] = (d.data[i + c] + a.data[i + c]) >> 1;
  overlay.data[i + 3] = 255;
}

// 2色オニオンスキン: デザイン=赤、実装=シアン。一致部分は黒〜グレー、ずれは赤/シアンに分かれる
const onion = new PNG({ width: W, height: H });
const lum = (b, i) => (b[i] * 0.299 + b[i + 1] * 0.587 + b[i + 2] * 0.114);
for (let i = 0; i < d.data.length; i += 4) {
  const ld = lum(d.data, i), la = lum(a.data, i);
  onion.data[i] = la; onion.data[i + 1] = ld; onion.data[i + 2] = ld; onion.data[i + 3] = 255;
}

// 赤重ね用: 白はそのまま、濃い部分ほど指定色になる「赤インク」画像を作る
// デザイン=明るい赤、実装=濃い赤。乗算で重ねると、一致部分は1つの形に、ずれは2重に見える
const tint = (img, [r, g, b]) => {
  const out = new PNG({ width: W, height: H });
  for (let i = 0; i < img.data.length; i += 4) {
    const ink = 1 - lum(img.data, i) / 255;
    out.data[i] = 255 - ink * (255 - r);
    out.data[i + 1] = 255 - ink * (255 - g);
    out.data[i + 2] = 255 - ink * (255 - b);
    out.data[i + 3] = 255;
  }
  return out;
};

fs.mkdirSync(path.dirname(outPrefix), { recursive: true });
fs.writeFileSync(`${outPrefix}-onion.png`, PNG.sync.write(onion));
const dRed = tint(d, [255, 90, 110]), aRed = tint(a, [150, 0, 25]);
const red = new PNG({ width: W, height: H }); // 乗算で重ねた静止画(Claudeの確認用)
for (let i = 0; i < red.data.length; i++) red.data[i] = (i % 4 === 3) ? 255 : dRed.data[i] * aRed.data[i] / 255;
fs.writeFileSync(`${outPrefix}-design-red.png`, PNG.sync.write(dRed));
fs.writeFileSync(`${outPrefix}-actual-red.png`, PNG.sync.write(aRed));
fs.writeFileSync(`${outPrefix}-red.png`, PNG.sync.write(red));

// ブラウザで操作できる比較ビューア
const rel = (p) => path.relative(path.dirname(outPrefix), p).split(path.sep).join('/');
fs.writeFileSync(`${outPrefix}-viewer.html`, viewerHtml({
  design: rel(designPath), actual: rel(actualPath), diff: path.basename(`${outPrefix}.png`),
  onion: path.basename(`${outPrefix}-onion.png`),
  designRed: path.basename(`${outPrefix}-design-red.png`),
  actualRed: path.basename(`${outPrefix}-actual-red.png`), W: d0.width, H,
  title: path.basename(outPrefix),
}));
fs.writeFileSync(`${outPrefix}.png`, PNG.sync.write(diff));
fs.writeFileSync(`${outPrefix}-side.png`, PNG.sync.write(side));
fs.writeFileSync(`${outPrefix}-overlay.png`, PNG.sync.write(overlay));

const rate = (diffPixels / (W * H) * 100).toFixed(2);
console.log(JSON.stringify({
  diffPixels, diffRate: `${rate}%`,
  width: W, designHeight: d0.height, actualHeight: a0.height,
  heightDiff: a0.height - d0.height,
  outputs: [`${outPrefix}.png`, `${outPrefix}-side.png`, `${outPrefix}-red.png`,
            `${outPrefix}-overlay.png`, `${outPrefix}-onion.png`],
  viewer: `${outPrefix}-viewer.html`,
}, null, 2));

function viewerHtml({ design, actual, diff, onion, designRed, actualRed, W, H, title }) {
  return `<!doctype html><html lang="ja"><meta charset="utf-8"><title>Diff: ${title}</title>
<style>
body{margin:0;font:13px system-ui,sans-serif;background:#2b2b2b;color:#eee}
.bar{position:sticky;top:0;z-index:9;display:flex;flex-wrap:wrap;gap:12px;align-items:center;padding:8px 12px;background:#111}
.bar button{background:#333;color:#eee;border:1px solid #555;border-radius:4px;padding:4px 10px;cursor:pointer}
.bar button.on{background:#e8344a;border-color:#e8344a}
.stage{position:relative;margin:16px auto;background:#fff}
.stage img{position:absolute;left:0;top:0;width:100%;user-select:none;-webkit-user-drag:none}
#swipeLine{position:absolute;top:0;bottom:0;width:2px;background:#e8344a;display:none;cursor:ew-resize}
small{color:#aaa}
</style>
<div class="bar">
  <b>${title}</b>
  <span id="modes"></span>
  <small>赤重ね: 明るい赤=デザイン / 濃い赤=実装。2つの赤が1つに重なれば一致</small>
  <label>不透明度 <input id="op" type="range" min="0" max="100" value="50"> <span id="opv">50%</span></label>
  <span>ずらし X:<b id="ox">0</b> Y:<b id="oy">0</b>px</span>
  <small>矢印キー=1px / Shift+矢印=10px / 0=リセット / Space=点滅切替</small>
</div>
<div class="stage" id="stage" style="width:${W}px;height:${H}px;zoom:var(--z,1)">
  <img id="base" src="${actual}">
  <img id="top" src="${design}">
  <div id="swipeLine"></div>
</div>
<script>
const modes={red:'赤重ね',overlay:'重ねる',difference:'差の絶対値',swipe:'スワイプ',blink:'点滅',onion:'2色重ね',diff:'pixelmatch'};
const $=id=>document.getElementById(id);
const base=$('base'),topImg=$('top'),line=$('swipeLine'),stage=$('stage');
let mode='overlay',ox=0,oy=0,timer=null,swipeX=${W}/2;
for(const[k,v]of Object.entries(modes)){const b=document.createElement('button');b.textContent=v;b.dataset.m=k;b.onclick=()=>set(k);$('modes').append(b)}
function apply(){
  const op=$('op').value/100;$('opv').textContent=$('op').value+'%';
  topImg.style.transform='translate('+ox+'px,'+oy+'px)';$('ox').textContent=ox;$('oy').textContent=oy;
  topImg.style.mixBlendMode='normal';topImg.style.clipPath='none';line.style.display='none';
  clearInterval(timer);topImg.style.visibility='visible';base.src='${actual}';topImg.src='${design}';topImg.style.display='block';
  if(mode==='red'){base.src='${actualRed}';topImg.src='${designRed}';topImg.style.opacity=op*2>1?1:op*2;topImg.style.mixBlendMode='multiply'}
  if(mode==='overlay'){topImg.style.opacity=op}
  if(mode==='difference'){topImg.style.opacity=1;topImg.style.mixBlendMode='difference';}
  if(mode==='swipe'){topImg.style.opacity=1;topImg.style.clipPath='inset(0 0 0 '+swipeX+'px)';line.style.display='block';line.style.left=swipeX+'px'}
  if(mode==='blink'){topImg.style.opacity=1;timer=setInterval(()=>topImg.style.visibility=topImg.style.visibility==='hidden'?'visible':'hidden',500)}
  if(mode==='onion'){base.src='${onion}';topImg.style.display='none'}
  if(mode==='diff'){base.src='${diff}';topImg.style.display='none'}
  document.querySelectorAll('#modes button').forEach(b=>b.classList.toggle('on',b.dataset.m===mode));
}
function set(m){mode=m;apply()}
$('op').oninput=apply;
stage.addEventListener('mousemove',e=>{if(mode!=='swipe'||!(e.buttons&1))return;const r=stage.getBoundingClientRect();swipeX=Math.max(0,Math.min(${W},(e.clientX-r.left)*${W}/r.width));apply()});
stage.addEventListener('mousedown',e=>{if(mode==='swipe'){e.preventDefault();stage.dispatchEvent(new MouseEvent('mousemove',e))}});
addEventListener('keydown',e=>{const s=e.shiftKey?10:1;
  if(e.key==='ArrowLeft')ox-=s;else if(e.key==='ArrowRight')ox+=s;else if(e.key==='ArrowUp')oy-=s;else if(e.key==='ArrowDown')oy+=s;
  else if(e.key==='0'){ox=oy=0}else if(e.key===' '){set(mode==='blink'?'overlay':'blink')}else return;e.preventDefault();apply()});
// 画面幅に収める
const fit=()=>stage.style.setProperty('--z',Math.min(1,(innerWidth-32)/${W}));addEventListener('resize',fit);fit();
set('red');
</script></html>`;
}
```

実行例:

```bash
node .compare/compare.mjs .compare/design/pc.png .compare/actual/pc.png .compare/diff/pc-iter1
```

出力:
- `pc-iter1-red.png` … **赤重ね**の静止画(明るい赤=デザイン、濃い赤=実装)。Claudeが確認する主画像
- `pc-iter1-viewer.html` … ユーザーがブラウザで操作する比較ビューア(下記)
- `pc-iter1-side.png` … デザイン | 実装 | 差分 の横並び
- `pc-iter1.png` … pixelmatchの差分画像(赤=ずれているピクセル)
- `pc-iter1-overlay.png` / `pc-iter1-onion.png` … 50%重ね / 2色重ね
- 標準出力のJSON … 差分率・高さの差

### 比較ビューア(`-viewer.html`)

ブラウザで開くと、デザインと実装を重ねて確認できる(最初は「赤重ね」モード)。

- モード: 赤重ね / 重ねる(透明度) / 差の絶対値 / スワイプ / 点滅 / 2色重ね / pixelmatch
- 不透明度スライダーで上に重ねたデザインの濃さを変える
- 矢印キーで重ね位置を1px(Shift併用で10px)ずつ動かし、「ずらし X/Y」の値で **何pxずれているか測れる**
- `0` でずらしをリセット、`Space` で点滅切り替え

開き方: Mac `open .compare/diff/pc-iter1-viewer.html` / Windows `start .compare\diff\pc-iter1-viewer.html`

注意:
- 高さの差(`heightDiff`)はそれ自体が重要な指標(余白・行間・フォントサイズのずれ)なので必ず報告する。
- 上の方の要素の高さがずれると、それより下は全部ずれる。差分率の数字だけでなく、赤重ね画像で「二重になり始める位置」を見る。

## Step 5. ユーザー確認 → 修正(ループ)

ゴールは **赤重ねで明るい赤と濃い赤のずれ(二重)がなくなること**。
各イテレーションの最後に **必ずユーザーに確認する**。自動で次のループに進まない。

1. Readツールで `-red.png` を見て、二重になっている箇所を上から順に特定する。必要なら `-side.png` も見る。
   - 濃い赤が下にずれている → 実装側の要素が下にある(上の余白・行間・高さが大きい)
   - 文字が二重で大きさが違う → フォントサイズ/ウェイト/ファミリー違い
2. ずれ量はビューアのずらし機能で測れる。ユーザーが測った値(例: 「Y:36px」)を伝えてきたら、その値をもとに修正する。
3. ユーザーに以下を簡潔に提示する:
   - フレームごとの差分率・高さの差(前回からの変化も)
   - 二重になっている主な箇所と推定原因(例: 「見出しが36px下にずれている。ヒーロー上部のpaddingが大きい」)
   - 次に行う修正案
   - ビューアのパス(ユーザーに開いて確認してもらう)
4. AskUserQuestionで次の行動を確認する:
   - 提案した修正で続行
   - 特定箇所だけ修正(ユーザーが指示)
   - 完了する
5. 承認されたら修正し、**保存済みスクリプトだけで** 次の3コマンドを回す(スキルを読み直さない)。イテレーション番号 N を増やす:
   ```bash
   npx @tailwindcss/cli -i src/input.css -o dist/output.css
   node .compare/shot.mjs "file://$PWD/index.html" <Figmaフレーム幅> .compare/actual/<frame>.png .compare/design/<frame>.png
   node .compare/compare.mjs .compare/design/<frame>.png .compare/actual/<frame>.png .compare/diff/<frame>-iterN
   ```
   フレームが複数(PC/SPなど)ある場合は、フレームごとに実行する。

### 調整時の優先順位

1. フォント(ファミリー・ウェイト・サイズ・line-height・letter-spacing)
2. レイアウト骨格(コンテナ幅・カラム・gap・padding)
3. 要素サイズ(画像・ボタン・アイコン)
4. 色・角丸・影・ボーダー

大きなずれから、ページの上から順に直す。上のずれを直すと下の要素の二重も一緒に解消されることが多い。

### 差分として許容してよいもの

- テキストのアンチエイリアス・サブピクセルの違い(赤重ねで輪郭がわずかににじむ程度)
- OSによるフォントレンダリング差
- Figma上の仮テキストと実データの違い(ユーザーに確認の上)

## 完了時

- フレームごとの最終差分率・イテレーション回数・残った差分とその理由をまとめて報告する。
- `.compare/` は成果物に含めない(`.gitignore` 推奨)ことを伝える。