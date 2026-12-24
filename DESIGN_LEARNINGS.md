# BURL Design Learnings

## 目的

クラフト志向ペルソナ（25–45代）は「誰が作ったか」「どう作られたか」を家具そのものより先に知りたい。BURLでは、新聞・カタログ的なエディトリアルレイアウトで、製品の前に職人と素材を見せる設計を選んだ。

BURLは架空ブランドであり、実在の店舗・商品ではない。

---

## 「整ったUIを捨てる」という判断

BURLの設計における最も重要な判断は、**ウェブ的な滑らかさを意図的に排除した**こと。

| 捨てたもの | 代わりに選んだもの |
|-----------|------------------|
| スクロールで現す演出 | なし（文字も写真も最初から見せる） |
| カードグリッド | テーブルリスト（注文書形式） |
| 固定ナビ | 題字の下の目次1行（スクロールで流れる） |
| ローダー・マーキー・grain | なし |
| ライフスタイル写真 | 工房・素材・職人の手元 |

「丁寧に作られた印刷物」を参照点にした。ウェブサイトではなく、**工房カタログがデジタルになったもの**として設計する。

---

## レイアウト

```
マストヘッド → ヒーロー（不規則グリッド）→ 工程解説（3カラム）
→ 製品カタログ（テーブルリスト）→ Makersセクション → 仕様書 → フッター
```

### ヒーローの不規則グリッド

```css
.hero-editorial {
  display: grid;
  grid-template-columns: 8fr 4fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "main quote"
    "main suba"
    "subb suba";
}
```

新聞の紙面割り付けを参照。「メイン記事 + 関連写真 + 引用文」という構造が自然に視線を誘導する。

### 製品カタログ（`<table>` を CSS Grid で組む）

```css
.catalog-list { display: grid; grid-template-columns: repeat(6, auto); column-gap: 1rem; }
.catalog-list :is(thead, tbody, tr) {
  display: grid;
  grid-column: 1 / -1;
  grid-template-columns: subgrid;
  /* 品番 / 製品名 / 素材 / 価格 / リードタイム / 寸法 */
}
.catalog-list tbody tr:hover { background-color: var(--hover); }
```

subgrid で6列の幅を全部の行が共有する。スマホでの積み替えもCSSだけで済み、読み上げには表のまま伝わる。

---

## CSS

主要な判断:

```css
:root {
  --bg:   #F5EDDE;   /* クラフト紙。冷たい白を排除 */
  --rust: #8B3829;   /* 見出しアクセント。錆びた釘の色 */
  --font-serif: 'DM Serif Display', Georgia, serif;
  --font-mono:  'IBM Plex Mono', monospace;   /* スペック・品番 */
}
```

フォントの混在（DM Serif Display + IBM Plex Mono）が「印刷物的な誠実さ」を生む。見出しは組版的セリフ、仕様書はタイプライター。

---

## マストヘッドの設計

```css
.folio {
  border-bottom: 1px solid var(--border);
  font-family: var(--font-mono);
  font-size: .75rem;
  /* "Issue 001 / Spring 2026" と "Made in Hida, Japan" */
}
.masthead {
  border-bottom: 2px solid var(--fg);   /* 太い線が新聞感 */
  display: grid;
  grid-template-columns: 1fr auto 1fr;  /* 左の耳 / 題字 / 右の耳 */
}
```

マストヘッドを `position: static` にしたのは意図的。スクロールで消えることで「カタログをめくる」感覚が生まれる。

---

## フォント

- Display: `DM Serif Display` — 書籍組版的。Playfair Displayより現代的で、Cormorant Garamondより温度がある
- Mono: `IBM Plex Mono` — 発行号・目次・注文表・仕様書に使用。タイプライターで書かれた注文書のような誠実さ
- Body: `Outfit weight 400` — 読み取りやすさのベース

---

## アニメーション

- スクロールで現す演出は置かない。印刷物は「現れる」のではなく「最初からそこにある」
- 注文表の素材の板だけが動く。はじめて見えたときと触れたときに、行の板が持ち上がり、下から順に落ちて重なり、止まる（0.45秒）
- 目次は下線が左から伸びる（0.25秒）。押すと0.97倍に沈む

---

## furniture シリーズとの対比

| 軸 | VELA（luxury） | BURL（artisan） |
|----|----------------|----------------|
| 構造 | Chapter全画面 | 新聞エディトリアルフロー |
| 製品表示 | 1製品1章 | テーブルリスト（複数並記） |
| ナビ | 固定サイドドット | 題字の下の目次（静的） |
| フォント | Playfair Display | DM Serif Display + IBM Plex Mono |
| アクセント | ゴールド #B8945A | 錆び赤 #8B3829 |
| アニメーション | opacity + translate / 1s | 注文表の板を積む動きだけ / 0.45s |
| 背景 | ニュートラルホワイト #FAFAF8 | クラフト紙 #F5EDDE |

---

## 2026-12 の見直し

- 「見えたら現す」演出は、速く流されると出ないまま残る。最初から見せて、動きは見えている物に付ける。
- 題字の左右に「耳」を置くと、作り手や創業年を縦に積まずに済み、スマホで最初の写真が約90px早く見える。
- 素材名の横に小さな板の絵を置くと、文字だけの注文表でも木の違いが一目で分かる。合わせる素材（紐・鉄）は上の1枚で描き分ける。
- 写真は番号で選ばず、本番の枠の比率で切り抜いて中身を見てから決める。架空の職人には顔でなく手元の写真を使う。
