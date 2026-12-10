# ゆずソーダ缶のラベルをレイヤーごとに配色

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![作者の比較動画から Nano Banana 3 側を抜粋。3つの分離素材と再配色した缶。](preview.webp)

*作者の比較動画から Nano Banana 3 側を抜粋。3つの分離素材と再配色した缶。 [@Intelligence_ai](https://x.com/Intelligence_ai/status/2130405887844164092)*

## ワークフロー

缶の画像 → 缶・ラベル・果実を分離 → HEXカラーで再構成

*参照画像から生成・編集*

## 試し方

1. 柑橘の絵とアクセントのストライプが1本入った缶の画像を用意し、最初のプロンプトで素材を分けます。
2. 各素材と元画像を次のプロンプトの参照にします。赤みのあるオレンジがストライプに収まり、ラベルが缶の曲面に沿っているか確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

### ステップ 1

```text
From this yuzu soda mockup, isolate three assets on transparent backgrounds: the bare aluminum can, the label artwork without the fruit, and the yuzu illustration. Preserve the metal highlights, the lettering and the contours of the fruit.
```

### ステップ 2

```text
Wrap the label back onto the original can and place the fruit artwork in its original position. Use #F4E9D8 for the label ground, #F2C230 for the fruit, #2F6B3A for the leaves and #C8553D for the accent stripe. Keep the aluminum rim exposed and match the perspective and lighting of the original photograph.
```

## 出典

[@Intelligence_ai](https://x.com/Intelligence_ai/status/2130405887844164092)

[製品とブランディング](../../../README.ja.md#category-products-and-branding)
