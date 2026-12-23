# 从照片生成表面法线图

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![一张有两辆购物车的街景照片、它的表面法线图，以及去掉前面那辆购物车后的第二张法线图。](preview.webp)

*一张有两辆购物车的街景照片、它的表面法线图，以及去掉前面那辆购物车后的第二张法线图。 [Google AI Studio 指南](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)*

## 工作流

照片 → 逐像素的表面朝向 → 法线图（可去掉遮挡物）

*图生图*

## 操作步骤

1. 上传表面清楚的照片，运行第一段提示词。
2. 想看前景物体后面是什么，就把第二句接在提示词末尾，写明要去掉的物体和它后面的表面。
3. 检查颜色：朝向镜头的面是浅蓝，朝上的是浅绿，朝左的是粉红。

## 英文提示词

*原文照录，来自 Google AI Studio 指南《Promptable Visual Perception with Nano Banana 3》。*

### 法线图

```text
Generate a camera-space 3D surface normal map aligned 1:1 with every pixel (+x right, +y up, +z toward viewer; R=(1-nx)/2*255, G=(1+ny)/2*255, B=(1+nz)/2*255): camera-facing (+Z) is light blue (128,128,255), left (-X) is pinkish red (255,128,128), right (+X) is teal (0,128,128), up (+Y) is light green (128,255,128), down (-Y) is purple (128,0,128), stripping away lighting, shadows, and textures.
```

### 可选：去掉遮挡物

```text
Predict the surface normals as if the closest shopping cart in the foreground had completely disappeared (treat it as transparent), reconstructing the clean normals of the second cart, concrete bollard, brick edging, and flat sidewalk behind it.
```

## 来源

[Google AI Studio 指南](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
