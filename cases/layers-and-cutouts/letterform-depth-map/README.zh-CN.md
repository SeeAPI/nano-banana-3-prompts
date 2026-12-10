# 把一个单词雕成峡谷

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![作者的最终风景图中，字形变成了峭壁。](preview.webp)

*作者的最终风景图中，字形变成了峭壁。 [@fofrAI](https://x.com/fofrAI/status/2130455749734363175)*

## 工作流

立体字 → 反转深度图 → 峡谷地貌

*文生图 → 图生图*

## 操作步骤

1. 选轮廓鲜明的短单词，在同一对话中依次执行两段提示词。
2. 把最终的沟壑和第一张图的字形对齐比较，找出保留下来的边缘。

## 英文提示词

*SeeAPI 根据创作者的案例改写。预览展示创作者的示例。*

### 第 1 轮

```text
Make a wide image of the word “[word]” as thick freestanding letters, viewed slightly from above. Vary their distance from the camera so their silhouettes overlap only at the edges.
```

### 第 2 轮

```text
Turn this view into a grayscale depth map, then invert its near and far values. Use that inverted image as a terrain guide for a sunlit canyon. Let the letter edges become cliffs and gullies. Keep the camera aligned with the original view and make every visible surface rock, scrub or sand.
```

## 来源

[@fofrAI](https://x.com/fofrAI/status/2130455749734363175)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
