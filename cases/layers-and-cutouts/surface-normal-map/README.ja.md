# 写真から表面法線マップを作る

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![2台のショッピングカートが写った街の写真、その表面法線マップ、手前のカートを取り除いた2枚目の法線マップ。](preview.webp)

*2台のショッピングカートが写った街の写真、その表面法線マップ、手前のカートを取り除いた2枚目の法線マップ。 [Google AI Studio のガイド](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)*

## ワークフロー

写真 → ピクセルごとの面の向き → 法線マップ（手前の物の除去も可）

*参照画像から生成・編集*

## 試し方

1. 面がはっきりした写真をアップロードし、1つ目のプロンプトを実行します。
2. 手前の物の後ろを見たいときは、2つ目の文をプロンプトの末尾に加え、取り除く物とその奥の面を書き込みます。
3. 色を確認します。カメラを向いた面は水色、上向きの面は薄緑、左向きの面はピンクがかった赤になります。

## 英語プロンプト

*Google AI Studio のガイド「Promptable Visual Perception with Nano Banana 3」のプロンプトをそのまま掲載しています。*

### 法線マップ

```text
Generate a camera-space 3D surface normal map aligned 1:1 with every pixel (+x right, +y up, +z toward viewer; R=(1-nx)/2*255, G=(1+ny)/2*255, B=(1+nz)/2*255): camera-facing (+Z) is light blue (128,128,255), left (-X) is pinkish red (255,128,128), right (+X) is teal (0,128,128), up (+Y) is light green (128,255,128), down (-Y) is purple (128,0,128), stripping away lighting, shadows, and textures.
```

### オプション：手前の物を取り除く

```text
Predict the surface normals as if the closest shopping cart in the foreground had completely disappeared (treat it as transparent), reconstructing the clean normals of the second cart, concrete bollard, brick edging, and flat sidewalk behind it.
```

## 出典

[Google AI Studio のガイド](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
