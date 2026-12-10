# 拆分时装肖像中的人物与反光

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![时装肖像旁边是作者拆出的两个独立元素。](preview.webp)

*时装肖像旁边是作者拆出的两个独立元素。 [@ximanuki](https://x.com/ximanuki/status/2130356721843573015)*

## 工作流

时装肖像 → 分离人物与特效 → 检查图层边缘

*图生图*

## 操作步骤

1. 选有玻璃或反光叠在人物上的肖像；来源里有作者生成底图的提示词。
2. 拆层后分别放在深浅背景上，检查裙摆和细微高光的边缘。

## 英文提示词

*SeeAPI 根据创作者的案例改写。预览展示创作者的示例。*

```text
Split the attached fashion portrait into aligned layers. Put the model, dress and trailing fabric together on one transparent layer. Keep the floating reflective fragments on another, preserving the faintest edges. Separate foreground glints from the background haze. Rebuild the empty studio floor behind the dress in the background plate. Keep every layer at the original canvas dimensions.
```

## 来源

[@ximanuki](https://x.com/ximanuki/status/2130356721843573015) · [底图提示词](https://x.com/ximanuki/status/2130357213575496177) · [作者的四个图层](https://x.com/ximanuki/status/2130356725471727760)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
