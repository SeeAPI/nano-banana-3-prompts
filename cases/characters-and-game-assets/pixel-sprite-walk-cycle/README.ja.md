# スタイル見本から作るピクセルアートの歩行アニメ

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![作者の手順図。東京の女子高生の見本スプライトをサイバーパンクのハッカーに描き替え、グレーの歩行マネキン4体に当てはめて、歩行の8フレームを仕上げている。](preview.webp)

*作者の手順図。東京の女子高生の見本スプライトをサイバーパンクのハッカーに描き替え、グレーの歩行マネキン4体に当てはめて、歩行の8フレームを仕上げている。図中の注記は作者によるもので、中国語です。 [@Cayden970207](https://x.com/Cayden970207/status/2131992017899303320)*

## ワークフロー

見本スプライト → キャラクターを描き替えて歩行マネキンに着せる → 8フレームの歩行アニメ

*参照画像から生成・編集*

## 試し方

1. 作者のリポジトリから `studio_64` の見本カード `jp_urban_nb3_card.png` と、同じ向きの歩行マネキンカード（例: `ref2_walk_SE_h0.png` と `ref2_walk_SE_h1.png`）をダウンロードします。ステップ 1 のキャラクターの段落を自分のデザインに書き換えます。
2. ステップ 1 では見本カードをアップロードして 1:1 で実行します。ステップ 2 ではステップ 1 の結果を Image 1、`h0` カードを Image 2 として 16:9 で実行します。ステップ 3 ではステップ 2 の結果と `h1` カードをアップロードし、16:9 で実行します。
3. 8フレームを並べるか作者の抽出スクリプトで切り出し、頭の高さがそろっているか、左右の脚が交互に出ているか、マゼンタのふちが残っていないかを確認します。

## 英語プロンプト

*作者のテンプレート A1、B、C をもとに SeeAPI が書き直し、作者の作例のキャラクターを当てはめたプロンプトです。プレビューには作者の作例を掲載しています。*

### ステップ 1

```text
Redesign the pixel-art character in Image 1 as a new original character. Keep Image 1’s pixel craft exactly: the same virtual pixel block size, head-to-body ratio, closed 1px dark colored outline, four-tone shading and eye style, and the same standing angle and compact silhouette.

New character: a cyberpunk hacker girl with a dark indigo bob, glowing goggles pushed up on her head, a black cropped tech jacket, a dark pleated skirt, holographic wristbands and black combat boots. Use electric cyan (#00F0FF) and amber orange (#FF8C24) for the neon accents, keep the outfit to three or four signature colors, and avoid magenta and pink so the character separates cleanly from the background.

Face: expressive 2 × 3 jewel eyes with a dark top lash, a colored iris and a 1px white catchlight, framed by side locks. No mouth line and no heavy eyebrows.

Place the character on a flat, solid #FF00FF magenta background. Keep every pixel a crisp square block, with no ground shadow, anti-aliasing, blur, text or labels.
```

### ステップ 2

```text
Dress the four grayscale mannequin poses in Image 2 as the exact character from Image 1. Keep every pixel block position, limb angle, foot placement and body silhouette from Image 2.

Output a 16:9 horizontal strip of four frames on a flat, solid #FF00FF magenta background. Match Image 2’s coarse 160 × 90 virtual pixel grid, with the character about 54–59 blocks tall and the head about 17–19 blocks wide. Every virtual pixel is a crisp square block, with no sub-pixel lines, blur, anti-aliasing, magenta halo, ground shadow, text or labels. Keep each frame inside its own slot with a clean magenta gap, so nothing touches the next frame.

Image 2 color-codes the limbs: bright silver is the character’s right arm, right leg and torso, deep slate is the left arm and left leg, and mid gray is the head and waist. Follow each frame’s left-right swap and stride exactly. The camera is a 2:1 isometric view facing southeast (three-quarter front right).

Keep the identity, hair volume, goggles and palette identical in all four frames, but let the head, neck and shoulders move together with the mannequin’s gentle walk bob. Keep the same jewel-eye face, with no mouth line or heavy eyebrows.
```

### ステップ 3

```text
Continue the pixel-art character from Image 1 onto the four opposite-stride mannequin poses in Image 2 (frames 5 to 8).

Keep the same 160 × 90 virtual pixel grid and block size, and the exact palette, hairstyle, outfit details, outline color and face from Image 1. Follow Image 2’s opposite-leg and opposite-arm poses pixel for pixel, with bright silver as the right limbs and deep slate as the left limbs. Output a 16:9 strip on a flat, solid #FF00FF magenta background with clean magenta gaps between the four frames, and no blur, anti-aliasing, ground shadow or labels.
```

## 出典

[@Cayden970207（中国語の記事）](https://x.com/Cayden970207/status/2131992017899303320) · [作者のテンプレートとマネキン素材](https://github.com/cayden970207/nb3-pixel-character-craft)

[キャラクターとゲーム素材](../../../README.ja.md#category-characters-and-game-assets)
