# 鼠标悬停就入夜的 SVG 城市海报

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![扁平插画风的城市天际线从中间分开：左边是烈日和桃色云朵下的高楼与蓝色港湾；右边是同一片天际线的夜晚，有弯月、星星、虚线星座和倒映在水面的亮窗，接缝处有一个鼠标指针。](preview.webp)

*扁平插画风的城市天际线从中间分开：左边是烈日和桃色云朵下的高楼与蓝色港湾；右边是同一片天际线的夜晚，有弯月、星星、虚线星座和倒映在水面的亮窗，接缝处有一个鼠标指针。作者的展示图把 SVG 的白天状态和悬停状态左右拼在一起。 [@LyalinDotCom](https://x.com/LyalinDotCom/status/2137216169706660310)*

## 工作流

一句话海报需求 → 生成带 CSS 悬停状态的分层矢量代码 → 可交互的 SVG 和一张 PNG 预览

*文生图*

## 操作步骤

1. 安装 gemini-api CLI（v0.8.0 或更新），配置付费层级的 Gemini API Key；可以修改引号里的场景和效果。
2. 带上 `--task svg_layering` 和 `--thinking-level high` 运行，大约需要 2–4 分钟，会生成 SVG 和一张 PNG 预览。
3. 用浏览器打开 SVG，鼠标移上去检查是否平滑切换、移开后是否恢复，文件里是否没有 script 标签和嵌入的位图。

## 英文提示词

*原文照录 Dmitry Lyalin（@LyalinDotCom）在 X 文章里给出的命令。*

```text
gemini-api image \
  "Make a pure-vector interactive SVG poster of a sunlit city skyline. Using only CSS :hover and no JavaScript, hovering smoothly shifts the sky to night, swaps sun for moon, reveals stars, and lights up building windows." \
  --task svg_layering \
  --thinking-level high \
  --aspect-ratio 3:4 \
  --image-size 2K \
  --out ./skyline-poster.svg
```

## 来源

[@LyalinDotCom](https://x.com/LyalinDotCom/status/2137216169706660310)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
