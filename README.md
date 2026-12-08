# ENJOY JAPAN 
https://saklinemustak13.github.io/Enjoy_Japan_Final/

**Your guide to everyday life in Japan.**
日本で暮らす外国人のための生活ガイドサイトです。

東京マルチ・AI専門学校 WEBエンジニア科2年 卒業制作（032 サクリン）

## サイトの目的 / Purpose

日本のマナー、生活のルール、交通ルール、便利な日本語を、外国人にわかりやすく紹介します。
English, বাংলা (Bangla), and 日本語 are supported.

## ページ / Pages

| File | Page | Theme |
|---|---|---|
| `index.html` | Home (top page) | Red · sakura petals |
| `daily.html` | Daily Life & Manners | Sakura pink · 暮 |
| `everyday.html` | Everyday Japan | Indigo · 街 |
| `traffic.html` | Traffic & Getting Around | Navy route line · 道 |
| `culture.html` | Communication & Culture | Red seal · 和 |

## 機能 / Features

- 3つの言語の切り替え（EN / বাংলা / 日本語）。`data-en` `data-bn` `data-ja` 属性を使い、選んだ言語は `localStorage` に保存されます。
- スクロールに合わせたアニメーション（IntersectionObserver）
- 透明 → 白に変わるヘッダー、スクロール進捗バー、トップへ戻るボタン
- スマートフォン用メニュー（Escキーで閉じる）
- 日本語フレーズの「聞く」ボタン（ブラウザの音声読み上げ）
- 桜の花びら、ゆっくり動くグラデーション、青海波（せいがいは）模様
- 交通ページのチェックリスト（端末に保存）、文化ページのクイズ
- `prefers-reduced-motion`（動きを減らす設定）に対応

## 使った技術 / Built with

HTML / CSS / JavaScript（フレームワーク・ライブラリは使っていません）

## フォルダ構成 / Folder structure

```text
Enjoy-Japan/
├── css/
│   ├── reset.css
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── site/           ← favicon, app icon, share image
│   └── web/            ← images used by the pages (unsplash/ = photos)
├── index.html
├── daily.html
├── everyday.html
├── traffic.html
├── culture.html
└── sitemap.xml
```

## 画像 / Images

All images are stored in this repository (no images are loaded from other websites).

### Photos — Unsplash (free [Unsplash License](https://unsplash.com/license))

| File | Used on | Unsplash photo ID |
|---|---|---|
| `images/web/unsplash/tokyo-rainy-street.jpg` | home – hero, share image | `photo-1540959733332-eab4deabeeaf` |
| `images/web/unsplash/lantern-alley.jpg` | home – places | `photo-1528360983277-13d401cdc186` |
| `images/web/unsplash/tokyo-night-crossing.jpg` | home – places | `photo-1542051841857-5f90071e7989` |
| `images/web/unsplash/tokyo-shop-signs.jpg` | home – places | `photo-1503899036084-c55cdd92da26` |
| `images/web/unsplash/kyoto-pagoda.jpg` | home – places, culture section | `photo-1493976040374-85c8e12f0c0e` |
| `images/web/unsplash/japanese-breakfast.jpg` | home – habits | `photo-1653220329192-ce4d725d352a` |
| `images/web/unsplash/shibuya-crossing.jpg` | everyday – hero | `photo-1569272955884-48ca11e03183` |
| `images/web/unsplash/kimono-ojigi.jpg` | culture – hero | `photo-1724240953313-80567f5fa72f` |

### Illustrations

`images/web/` holds smaller copies (max 1200px) of the illustrations. The large originals were removed from the repository on 2026-12-08 (they are still in the git history).

| File | Used on | Source |
|---|---|---|
| `images/web/sumimasen.jpg` | culture – すみません | AI-generated with ChatGPT (OpenAI) — recorded in the original file's Content Credentials |
| `images/dialy_life_and_manners.jpg` | daily – hero | ✍️ please fill in |
| `images/web/aisatsu.jpg` | daily – greetings | ✍️ please fill in |
| `images/web/gomi.jpg` | daily – garbage | ✍️ please fill in |
| `images/web/shizuka.jpg` | daily – quiet in public | ✍️ please fill in |
| `images/web/itadakimasu.jpg` | daily – eating | ✍️ please fill in |
| `images/onsen-manners.jpg` | home, daily – onsen | ✍️ please fill in |
| `images/web/conbini.jpg` | everyday – konbini | ✍️ please fill in |
| `images/web/atm.jpg` | everyday – ATM | ✍️ please fill in |
| `images/web/restaurant.jpg` | everyday – restaurant | ✍️ please fill in |
| `images/web/pharmacy.jpg` | everyday – pharmacy | ✍️ please fill in |
| `images/emergency-119.jpg` | everyday – emergency | ✍️ please fill in |
| `images/web/train.jpg` | traffic – trains | ✍️ please fill in |
| `images/web/cycle.jpg` | traffic – bicycles | ✍️ please fill in |
| `images/web/road-crossing.jpg` | traffic – walking | ✍️ please fill in |
| `images/web/escalator.jpg` | traffic – escalators | ✍️ please fill in |
| `images/web/arigatou.jpg` | culture – ありがとう | ✍️ please fill in |
| `images/web/onegaishimasu.jpg` | culture – お願いします | ✍️ please fill in |
| `images/web/line.jpg` | culture – waiting in line | ✍️ please fill in |
| `images/web/shops.jpg` | culture – shops | ✍️ please fill in |
| `images/web/customs.jpg` | culture – customs | ✍️ please fill in |

### Site icons and share image

`images/site/` — favicon, app icon and the share image (`og.jpg`, made from the Unsplash photo above). Made for this site.
