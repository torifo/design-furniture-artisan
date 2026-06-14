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
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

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
| **Color** | Kraft Paper `#F5EDDE` + Ink `#1F1810` + Rust `#8B3829` |
| **Display Font** | DM Serif Display |
| **Spec Font** | IBM Plex Mono |
| **Body Font** | Outfit |

---

### Design Approach
ウェブ的な「滑らかさ」を意図的に排除し、**工房カタログがデジタルになったもの**として設計した。

- **新聞マストヘッド**: ロゴ・発行号・日付を同一ラインに。固定ナビなし
- **不規則ヒーローグリッド**: CSS Grid named areasで「紙面割り付け」を再現
- **製品テーブルリスト**: カードグリッドではなく、品番・素材・価格・リードタイムを1行に並べた注文書形式
- **IBM Plex Mono**: 製品仕様のみタイプライター体。「手書きの仕様書」的誠実さ
- **Makersセクション**: 職人の顔と経歴を最終セクションに配置

**排除したUI要素**: ローダー・マーキー・grain・カスタムカーソル・スムーズなtranslateYアニメーション

---

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), [Outfit](https://fonts.google.com/specimen/Outfit)
- ビルドツール不要

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
