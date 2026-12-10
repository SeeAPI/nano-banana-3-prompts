# 给每颗石榴籽分配一种颜色

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![石榴原照和给每颗籽粒着色的遮罩。](preview.webp)

*石榴原照和给每颗籽粒着色的遮罩。 [@pratishhhhh](https://x.com/pratishhhhh/status/2130380879981924682)*

## 工作流

水果照片 → 识别单颗籽粒 → 生成纯色遮罩

*图生图*

## 操作步骤

1. 上传一张清晰的俯拍照片，尽量让物体彼此分明。
2. 检查挨在一起的籽粒。每颗可见的籽粒应有独立、连续的颜色，果皮和桌面应为黑色。

## 英文提示词

*SeeAPI 根据创作者的案例改写。预览展示创作者的示例。*

```text
Turn this pomegranate photograph into an instance mask at the same size. Fill each visible seed with one solid color, selecting a different color wherever two seeds touch. Follow the visible contour of each seed. Paint the rind, pith, plate and tabletop pure black. Remove highlights, textures and antialiased outlines from the mask.
```

## 来源

[@pratishhhhh](https://x.com/pratishhhhh/status/2130380879981924682)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
