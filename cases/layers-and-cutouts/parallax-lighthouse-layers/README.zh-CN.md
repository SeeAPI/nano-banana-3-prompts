# 一条提示词生成五层视差灯塔

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![左边是单独的第 1 层：平静海面上缀满星星的紫色晚霞；右边是五层叠在一起的效果：悬崖上的灯塔亮着光束，远处是雾中的海蚀柱，帆船行驶在青绿色的浪上，前景有松枝框住画面。](preview.webp)

*左边是单独的第 1 层：平静海面上缀满星星的紫色晚霞；右边是五层叠在一起的效果：悬崖上的灯塔亮着光束，远处是雾中的海蚀柱，帆船行驶在青绿色的浪上，前景有松枝框住画面。截自作者展示未修改图层的视频，画面下方的标签是视频里自带的。 [@LyalinDotCom](https://x.com/LyalinDotCom/status/2137702605379850442)*

## 工作流

一段场景描述 → 由后往前生成五个透明底图层 → 可直接做视差的 PNG 图层组

*文生图*

## 操作步骤

1. 安装 gemini-api CLI，并准备付费层级的 Gemini API 密钥。引号里的场景和五个图层可以换成自己的，按由后往前的顺序写。
2. 运行命令。大约一分多钟后会存下五个带编号的文件：layer-1.png 到 layer-5.png。
3. 检查第 2–5 层是否是透明底，每层在可见边缘后面是否也画满了内容；再按顺序叠起来，以不同速度平移，看看会不会露出空隙。

## 英文提示词

*原文照录 Dmitry Lyalin（@LyalinDotCom）在 X 文章里给出的命令。*

```text
gemini-api image 'Make a 5-layer parallax diorama of a coastal lighthouse at twilight as 5 separate PNGs, back to front: full starry sunset sky, distant foggy sea stacks, rocky cliff with glowing lighthouse, small sailboat on rolling waves, and foreground pine branches. Keep layers 2–5 transparent.' \
  --background transparent \
  --image-size 1K \
  --aspect-ratio 16:9 \
  --output-mime-type image/png \
  --thinking-level high \
  --out ./layer.png
```

## 来源

[@LyalinDotCom](https://x.com/LyalinDotCom/status/2137702605379850442)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
