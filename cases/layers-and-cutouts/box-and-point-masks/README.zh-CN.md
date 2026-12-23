# 用框和点指定对象的纯色蒙版

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![早餐桌照片和它的分割图：黑底上六个纯色物体，三个用框选、三个用点选。](preview.webp)

*早餐桌照片和它的分割图：黑底上六个纯色物体，三个用框选、三个用点选。 [Google AI Studio 指南](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)*

## 工作流

照片和坐标 → 分割标出的物体 → 纯色蒙版

*图生图*

## 操作步骤

1. 上传照片并替换坐标。坐标范围是 0 到 1000，框写成 [ymin, xmin, ymax, xmax]，点写成 [y, x]。下面的坐标只适用于指南里的早餐照片。
2. 每个物体用一个单独的色值，最后一项背景保持 #000000。
3. 检查每块蒙版是否只盖住你标的物体，边缘是否干脆、没有明暗。

## 英文提示词

*原文照录，来自 Google AI Studio 指南《Promptable Visual Perception with Nano Banana 3》。*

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

## 来源

[Google AI Studio 指南](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
