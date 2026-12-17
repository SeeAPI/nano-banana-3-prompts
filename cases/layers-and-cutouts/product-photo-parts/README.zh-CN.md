# 一张商品照拆成桌面、瓶身、标签和杂物

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![木桌上琥珀色护手霜瓶的照片，旁边是拆出来的四部分：空桌面、后方杂物、无标签的瓶身和单独的标签。](preview.webp)

*木桌上琥珀色护手霜瓶的照片，旁边是拆出来的四部分：空桌面、后方杂物、无标签的瓶身和单独的标签。棋盘格表示透明区域。 [@uyui_ai](https://x.com/uyui_ai/status/2131974032891539726)*

## 工作流

商品照片 → 按部件拆分 → 背景加透明的商品、标签和杂物

*图生图*

## 操作步骤

1. 上传商品照片，把 `[PRODUCT]` 和 `[LABEL]` 换成图里的物品。
2. 通过 API 运行提示词，输出设为 PNG，并打开透明背景设置。作者没有在 Gemini App 里试过。
3. 把补出来的桌面、标签下的玻璃和原照片对比。这些部分是模型推测的，包装和成分文字不能以此为准。

## 英文提示词

*作者文章里给了一段可直接粘贴的日文请求，SeeAPI 译成英文。作者实际只通过 API 测过一次更短的写法。预览展示创作者的示例。*

```text
Split this photo into separate images, one for each part.
Parts: background / [PRODUCT] / [LABEL] / everything else
Make the area around every part except the background transparent.
Where something is hidden behind an object, fill it in so it continues naturally.
```

## 来源

[@uyui_ai](https://x.com/uyui_ai/status/2131974032891539726) · [作者的日文文章](https://note.com/uyui_ai/n/n2d8db52c4c63)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
