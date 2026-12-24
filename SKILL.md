---
name: design-furniture-artisan
description: "furniture brand landing-page design study — 'artisan' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'artisan'-style furniture brand site aesthetic. Made by Hand. Built to Last. furniture brandの「artisan」テーマLPのデザイン参照スキル。"
---

# design-furniture-artisan

A landing-page **design study** for a fictional **artisan**-theme furniture brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「artisan」テーマのfurniture brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'artisan'-style furniture brand site — match its palette, typography and layout discipline.
- **JP:** 「artisan」系のfurniture brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, CSS (design tokens in `:root` at the top of `<style>`) and vanilla JS (end of `<body>`) / ページ全体。CSS の変数は `<style>` の先頭の `:root`、JS は末尾
- `spec.md` — design decisions, plus the button and layout rules / 設計の決定と、ボタンと配置の決まり
- `DESIGN_LEARNINGS.md` — why it looks this way, and what to carry over / この形にした理由と、次に効くこと
- `README.md` — brand context and series links / ブランドの背景とシリーズへのリンク

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
**furniture design research series** の「アルチザン」ペルソナ作品。

「burl」はオーク等の樹木に生じる美しい不規則な木目（瘤）のこと。クラフト志向の購買層（25〜45代）が求める「誰が、どこで、どう作ったか」という問いに、新聞・カタログ的なエディトリアルレイアウトで答える。製品より職人と素材を前面に出す設計。

---

### Brand
| | |
|--|--|
| **Brand** | BURL |
| **Tagline** | Made by Hand. Built to Last. |
| **Aesthetic** | 職人工房カタログ × 新聞エディトリアル |
| **Target Persona** | 25–45代、職人技と素材工程を重視するクラフト志向 |
| **Color** | Kraft Paper `#F5EDDE` + Ink `#1F1810` + Rust `#8B3829` + Moss `#485C38` |
| **Text colors** | 本文 Ink、添え書き `#6B5C4A`、苔緑の上 `#DED8C8`。細い線 `#C8BAA2` は文字に使わない |
| **Display Font** | DM Serif Display |
| **Spec Font** | IBM Plex Mono（400・600） |
| **Body Font** | Outfit（400。日本語は端末のゴシック） |
| **Buttons** | 置いていない。足すなら標準16px・小14px、高さ46px、太さ600、角丸0 |
| **Section rhythm** | 上下の余白は 3.5rem（820px以下）／5rem（821px以上） |

---

### Design Approach
ウェブ的な「滑らかさ」を意図的に排除し、**工房カタログがデジタルになったもの**として設計した。

- **新聞マストヘッド**: 発行号と産地の1行、題字と左右の耳（作り手・創業年）、目次の1行。上に固定しない
- **不規則ヒーローグリッド**: CSS Grid named areasで「紙面割り付け」を再現
- **製品テーブルリスト**: カードグリッドではなく、品番・素材・価格・リードタイムを1行に並べた注文書形式。素材名の横に、その木の色の板を積んだ小さな絵を置く
- **IBM Plex Mono**: 発行号・目次・注文表・仕様書をタイプライター体に。「手書きの仕様書」的誠実さ
- **Makersセクション**: 職人の手元の写真と経歴を、苔緑の地に並べる
- **積む動き**: 動くのは注文表の素材の板だけ。はじめて見えたときと触れたときに、行の板が持ち上がり、下から順に落ちて重なり、止まる

**排除したUI要素**: ローダー・マーキー・grain・カスタムカーソル・スクロールで現す演出

---

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), [Outfit](https://fonts.google.com/specimen/Outfit)
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in `:root` (top of the `<style>` in `index.html`: color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **頭は3段で詰める / Three tight rows at the top.** 発行号 → 題字と左右の耳 → 目次1行。360px で最初の写真が上から180px以内に始まるようにする。 / Folio line, nameplate with ears, one-line index. Never sticky.
- **色は役で分ける / One role per color.** 錆び赤は引用・小さな見出し・目次の下線だけ。仕切り線の色を文字に使わない。 / Rust only for the quote, small labels and the index underline; the hairline color is never text.
- **表は `<table>` のまま subgrid で組む / Real table, subgrid rows.** スマホでは「品番と値段／品名／素材／納期と寸法」の4段に積み替え、値段と寸法は右端にそろえる。 / Restack into four lines on phones, with price and size flush right.
- **動きは素材の板に1か所だけ / Motion on the material swatch only.** 触れた行の板が下から順に落ちて止まる。文字や写真を隠してから現す演出は付けない。 / Boards drop bottom-first and settle; never hide text or photos behind a scroll reveal.
- **日本語は語のまとまりで折る / Break Japanese by phrase.** 短い文は `.ph`（`inline-block`）で包み、語の途中や1〜2文字だけの行を作らない。 / Wrap phrases in `.ph` so no word splits and no stray last line.
- **写真は中身を見て選ぶ / Look at every photo.** 工房・手元・木目・木の椅子。架空の職人に別人の顔を当てず、他社のロゴが写ったものは使わない。 / Workshop, hands, grain, wooden chairs; no stranger's face for a fictional maker, no visible logos.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
