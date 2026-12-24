# BURL — design-furniture-artisan Spec

**Status:** Approved  
**Author:** torifo  
**Created:** 2026-05-19  
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
クラフト志向の購買層（25〜45代）は「誰が作ったか」「どう作られたか」を知りたいが、既存の工芸系家具サイトは製品写真を並べるだけで、制作プロセスや職人の顔が見えない。また「おしゃれなEC」に仕立てようとして、クラフト本来の泥臭さや誠実さが失われているケースが多い。

### Goal
「BURL」という架空のアルチザン家具工房のサイトを、**新聞・カタログ的エディトリアルレイアウト**で実装する。製品より「作り手・素材・工程」を前面に出し、ウェブデザイン的なスムーズさよりも印刷物的な誠実さを優先する。

### Non-Goals
- EC機能（カート・決済）
- ローダー・マーキー・grain overlay・カスタムカーソル
- スムーズなアニメーション（アパレル/HVILEとの差別化）

### Background
- BURLは架空ブランド（burl = 木の瘤。美しい不規則な木目）
- `design-furniture-artisan` リポジトリ予定
- 「整ったUIを捨てて、印刷物的な誠実さを選ぶ」実験

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | クラフト志向 (25–45代) | 誰がどこで作ったかを最初に知りたい | 職人への信頼を持ってから商品を見られる |
| US-02 | 同上 | 製品の素材・工程・サイズを詳細に確認したい | 「合うかどうか」を一切の曖昧さなく判断できる |
| US-03 | 同上 | スクロールせず全体を俯瞰したい | 新聞を広げるように全貌をつかめる |
| US-04 | 同上 | モバイルでも同じ情報密度を得たい | 外出先でもカタログとして機能する |

### Acceptance Criteria (EARS notation)

**US-01: Makerセクション**
- WHEN ページを開いた THEN ヘッダーに職人名・創業年・産地がマストヘッドとして表示される
- WHEN Makersセクションに到達した THEN 職人の手元の写真と経歴が2カラムで表示される

**US-02: 製品カタログ（リスト形式）**
- WHEN 商品リストを見た THEN 品番・製品名・素材・価格・リードタイムが1行に収まった形式で表示される
- WHEN 商品行にホバーした THEN その行の背景色が変わり、素材の板が下から順に積み直される

**US-03: エディトリアルヒーロー**
- WHEN ページトップを見た THEN 不規則コラムグリッド（メイン画像大+サブ画像2点+引用文）が並置されている
- WHEN 360px幅で閲覧した THEN コラムが1列に積み直される

---

## 3. Functional Requirements

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| FR-01 | マストヘッド（新聞ヘッダー：ブランド名＋発行号・日付） | P0 | 題字の左右に耳（作り手・創業年）、下に目次を1行 |
| FR-02 | 不規則ヒーローグリッド（メイン画像8/12＋サブ2枚＋引用文） | P0 | CSS Grid named areas |
| FR-03 | 工程解説セクション（3カラムテキスト、中央に画像） | P1 | 印刷組版的 |
| FR-04 | 製品カタログ（テーブルリスト形式、4製品） | P0 | グリッドカードなし |
| FR-05 | Makersセクション（職人2名：手元の写真+名前+経歴） | P1 | 顔は載せない |
| FR-06 | モノスペース仕様書（IBM Plex Monoで製品仕様を表示） | P1 | タイプライター感 |
| FR-07 | 動きは注文表の素材の板だけ。スクロールで現す演出は置かない | P2 | 文字も写真も最初から見せる |
| FR-08 | モバイル対応 | P0 | 360px基準、コラム→1列 |

---

## 4. Architecture

### Page Structure

```
index.html
├── p.folio                  # 発行号と産地の1行
├── header.masthead          # 題字と左右の耳（作り手・創業年）
├── nav.toc                  # 目次の1行（Process / Catalogue / Makers / Spec）
├── section.hero-editorial   # 不規則グリッドヒーロー
├── section.process          # 工程解説（3カラム）
├── section.catalog          # 製品カタログ（テーブルリスト）
├── section.makers           # 職人紹介（2カラム）
├── section#spec             # 仕様書と修理・引き取り・記録
└── footer.simple            # 1〜2行のシンプルフッター
```

### Key Design Decisions

| Decision | Chosen | Rationale | Rejected alternatives |
|----------|--------|-----------|----------------------|
| 製品表示 | テーブルリスト形式 | 注文書・カタログ的。工房の誠実さを体現 | カードグリッド（ECっぽい） |
| ヒーロー | 不規則CSS Grid（named areas） | 新聞の「紙面レイアウト」感 | フルスクリーン写真（HVILEと被る） |
| ナビ | 題字の下に目次を1行（固定なし） | スクロールで消えてもよい。カタログは通読する | 固定ナビ（ウェブ的すぎる） |
| アニメーション | 注文表の素材の板を積む動き1か所だけ | 印刷物は最初からそこにある。隠さずに、木の重さだけを見せる | slideUp（ARCH/HVILEと被る）、見えたら現す演出（速く流すと写真が出ないまま残る） |
| 写真 | 工房・手元・瘤の木目・木の椅子 | 作り手と素材が主役。架空の職人に別人の顔を当てない | 肖像写真、完成した部屋の写真 |
| Grain/Cursor | なし | 装飾より情報。工房の誠実さを優先 | あり |

---

## 5. Design System

### Color Palette
```css
--bg:     #F5EDDE;   /* クラフト紙 */
--fg:     #1F1810;   /* インク */
--tile:   #EADCC8;   /* 貼り込みの紙（引用・仕様書の地） */
--rust:   #8B3829;   /* 錆び赤（引用・小さな見出し・目次の下線） */
--moss:   #485C38;   /* 苔緑（Maker section） */
--on-moss:#DED8C8;   /* 苔緑の上の本文 */
--border: #C8BAA2;   /* 薄い仕切り線だけ。文字には使わない */
--muted:  #6B5C4A;   /* 添え書きの文字 */
```

### Typography
```css
--font-serif: 'DM Serif Display', Georgia, serif;
--font-mono:  'IBM Plex Mono', monospace;
--font-sans:  'Outfit', sans-serif;
```
- Google Fonts: `DM+Serif+Display` + `IBM+Plex+Mono:wght@400;600` + `Outfit:wght@400`

### Spacing Philosophy
- セクション間は `border-top` のみ。padding controlで余白を作る
- 1px borderが「ページの折り目」として機能する

---

## 9. Testing Strategy (Visual QA)

| Layer | Scenarios |
|-------|-----------|
| Desktop (1280px) | 不規則グリッド確認、注文表に触れたときの板の動き、3カラム |
| Mobile (360px) | 1列化、題字の帯が84px以下、目次が1行、注文表の値段と寸法の右端 |
| タイポグラフィ | DM Serif Display・IBM Plex Mono読み込み確認 |

---

## 10. Implementation Notes

- ヒーローのCSS Grid: `grid-template-areas` で名前付き配置。`grid-template-columns: 8fr 4fr`、縦は `auto 1fr auto`。写真の高さは `aspect-ratio` で決め、右下の椅子だけ残りの高さいっぱいに伸ばす
- 製品テーブル: `<table>` の行を subgrid で並べ、6列の幅を全部の行で共有する。820px以下は「品番と値段／品名／素材／納期と寸法」の4段に積み替える
- マストヘッドは `position: sticky; top: 0` で固定（スクロール後も見える）ではなく `position: static` を選択
- Makersセクションは `display: grid; grid-template-columns: 1fr 1fr; gap: 4rem`
- IBM Plex Monoは発行号・目次・注文表・仕様書・フッターに使用（フォント混在でクラフト感を出す）

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| 頭 | 発行号の1行 → 題字と左右の耳 → 目次の1行。360pxで題字の帯は84px以下、最初の写真は上から180px以内に始める。上に固定しない |
| 目次 | 文字14px・高さ46px。4語で360pxの1行に入れる。触れると下線が左から伸び（0.25秒）、押すと0.97倍に沈む |
| ボタン | 置いていない。足すときは標準16px・小14px、高さはどちらも46px、太さ600、角丸0。塗りは最初の画面に1つまで |
| 節の上下 | 狭い画面3.5rem・広い画面5rem（`--sec`）。左右の端は `--edge` でそろえる |
| 文字の色 | 本文 `--fg`、添え書き `--muted`、苔緑の上は `--on-moss`。`--border` は線だけ |
| 文字の大きさ | 本文16px以上、添え書きは12px以上 |
| その店らしい動き | 注文表の素材の板。はじめて見えたときと触れたときに、行の板が持ち上がり、下から順に落ちて重なり、止まる（0.45秒）。手本は UI Moments の Stack Blocks |
