# ザクロの粒をひと粒ずつ色分けする

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![元のザクロ写真と粒ごとに色分けしたマスク。](preview.webp)

*元のザクロ写真と粒ごとに色分けしたマスク。 [@pratishhhhh](https://x.com/pratishhhhh/status/2130380879981924682)*

## ワークフロー

果実の写真 → 粒を個別に識別 → 単色マスク

*参照画像から生成・編集*

## 試し方

1. 個々の対象を見分けやすい、鮮明な真上からの写真を用意します。
2. 隣り合う粒に注目します。各粒がひと続きの別々の色で塗られ、皮とテーブルが黒いかを確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
Turn this pomegranate photograph into an instance mask at the same size. Fill each visible seed with one solid color, selecting a different color wherever two seeds touch. Follow the visible contour of each seed. Paint the rind, pith, plate and tabletop pure black. Remove highlights, textures and antialiased outlines from the mask.
```

## 出典

[@pratishhhhh](https://x.com/pratishhhhh/status/2130380879981924682)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
