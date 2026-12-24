# BURL — design-furniture-artisan

> **架空ブランド注記**: BURLは本デザイン研究のために作成した架空ブランドです。実在のブランド・店舗・商品ではありません。

---

## Overview

**furniture design research series** の「アルチザン」ペルソナ作品。

「burl」はオーク等の樹木に生じる美しい不規則な木目（瘤）のこと。クラフト志向の購買層（25〜45代）が求める「誰が、どこで、どう作ったか」という問いに、新聞・カタログ的なエディトリアルレイアウトで答える。製品より職人と素材を前面に出す設計。

---

## Brand

| | |
|--|--|
| **Brand** | BURL |
| **Tagline** | Made by Hand. Built to Last. |
| **Aesthetic** | 職人工房カタログ × 新聞エディトリアル |
| **Target Persona** | 25–45代、職人技と素材工程を重視するクラフト志向 |
| **Color** | Kraft Paper `#F5EDDE` + Ink `#1F1810` + Rust `#8B3829` + Moss `#485C38` |
| **Display Font** | DM Serif Display |
| **Spec Font** | IBM Plex Mono |
| **Body Font** | Outfit |

---

## Design Approach

ウェブ的な「滑らかさ」を意図的に排除し、**工房カタログがデジタルになったもの**として設計した。

- **新聞マストヘッド**: 発行号と産地の1行、題字と左右の耳（作り手・創業年）、目次の1行。上に固定しない
- **不規則ヒーローグリッド**: CSS Grid named areasで「紙面割り付け」を再現
- **製品テーブルリスト**: カードグリッドではなく、品番・素材・価格・リードタイムを1行に並べた注文書形式。素材名の横に、その木の色の板を積んだ小さな絵を置く
- **IBM Plex Mono**: 発行号・目次・注文表・仕様書をタイプライター体に。「手書きの仕様書」的誠実さ
- **Makersセクション**: 職人の手元の写真と経歴を、苔緑の地に並べる
- **積む動き**: 動くのは注文表の素材の板だけ。はじめて見えたときと触れたときに、行の板が持ち上がり、下から順に落ちて重なり、止まる

**排除したUI要素**: ローダー・マーキー・grain・カスタムカーソル・スクロールで現す演出

---

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display), [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), [Outfit](https://fonts.google.com/specimen/Outfit)
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```

---

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-furniture-artisan
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-furniture-artisan
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-furniture-artisan`). / エージェント再起動後、`description` に基づき自動マッチします。

## Series

このリポジトリは **furniture design research series** の一作です。

| Theme | Brand | Aesthetic | Persona | Site |
|-------|-------|-----------|---------|------|
| nordic | HVILE | 北欧オーガニック | 30–45代、素材重視の住まい手 | [design.furniture-nordic.riumu.net](https://design.furniture-nordic.riumu.net/) |
| luxury | VELA | ラグジュアリー・アトリエ | 40–60代、ラグジュアリー層 | [design.furniture-luxury.riumu.net](https://design.furniture-luxury.riumu.net/) |
| **artisan** | **BURL** | **職人工房・カタログ** | **25–45代、クラフト志向** | [design.furniture-artisan.riumu.net](https://design.furniture-artisan.riumu.net/) |
| urban | BLOC | アーバン・グラフィック | 20–35代、都市生活者 | [design.furniture-urban.riumu.net](https://design.furniture-urban.riumu.net/) |
