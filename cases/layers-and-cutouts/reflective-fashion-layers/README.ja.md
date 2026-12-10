# 反射を含むファッション写真を分解

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![ファッションポートレートと、作者が分離した2つの要素。](preview.webp)

*ファッションポートレートと、作者が分離した2つの要素。 [@ximanuki](https://x.com/ximanuki/status/2130356721843573015)*

## ワークフロー

ポートレート → 人物と効果を分離 → 輪郭を確認

*参照画像から生成・編集*

## 試し方

1. ガラスや反射が人物に重なる画像を用意します。元画像の生成プロンプトも出典から確認できます。
2. 分けた画像を暗い背景と明るい背景に重ね、ドレスの裾と淡いハイライトを確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
Split the attached fashion portrait into aligned layers. Put the model, dress and trailing fabric together on one transparent layer. Keep the floating reflective fragments on another, preserving the faintest edges. Separate foreground glints from the background haze. Rebuild the empty studio floor behind the dress in the background plate. Keep every layer at the original canvas dimensions.
```

## 出典

[@ximanuki](https://x.com/ximanuki/status/2130356721843573015) · [元画像のプロンプト](https://x.com/ximanuki/status/2130357213575496177) · [作者が掲載した4層](https://x.com/ximanuki/status/2130356725471727760)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
