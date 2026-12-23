# 枠と点で対象を指定する単色マスク

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![朝食のテーブルの写真と、そのセグメンテーションマップ。黒地に6つの物体が単色で塗られ、3つは枠、3つは点で指定されている。](preview.webp)

*朝食のテーブルの写真と、そのセグメンテーションマップ。黒地に6つの物体が単色で塗られ、3つは枠、3つは点で指定されている。 [Google AI Studio のガイド](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)*

## ワークフロー

写真と座標 → 指定した物体を切り分ける → 単色のマスク

*参照画像から生成・編集*

## 試し方

1. 写真をアップロードし、座標を置き換えます。値は0〜1000で、枠は [ymin, xmin, ymax, xmax]、点は [y, x] です。下の座標はガイドの朝食写真専用です。
2. 物体ごとに別の16進カラーを割り当て、最後の背景の項目は #000000 のままにします。
3. 各マスクが指定した物体だけを覆い、陰影のないくっきりした輪郭になっているか確認します。

## 英語プロンプト

*Google AI Studio のガイド「Promptable Visual Perception with Nano Banana 3」のプロンプトをそのまま掲載しています。*

```text
Generate a flat-color segmentation map aligned 1:1 with this image corresponding to the following geometric prompt annotations (normalized [0, 1000] coordinates where box_2d is [ymin, xmin, ymax, xmax] and point is [y, x]). Segment only the exact object specified by each box_2d or point using its exact mask_hex_color, and render everything else in pure black (#000000). No outlines, no shading, no gradients, no original textures, just crisp solid flat color masks:
[
  {"box_2d": [40, 236, 438, 458], "mask_hex_color": "#E63946"},
  {"box_2d": [98, 600, 376, 820], "mask_hex_color": "#00B4D8"},
  {"box_2d": [720, 628, 918, 862], "mask_hex_color": "#9B5DE5"},
  {"point": [680, 390], "mask_hex_color": "#FFB703"},
  {"point": [505, 930], "mask_hex_color": "#38B000"},
  {"point": [615, 650], "mask_hex_color": "#F72585"},
  {"label": "segmentation background", "mask_hex_color": "#000000"}
]
```

## 出典

[Google AI Studio のガイド](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
