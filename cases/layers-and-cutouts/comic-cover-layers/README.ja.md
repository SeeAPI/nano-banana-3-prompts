# 漫画の表紙を絵と文字に分ける

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![元の表紙、分離した人物、切り出したタイトル。](preview.webp)

*元の表紙、分離した人物、切り出したタイトル。 [@jiro_favorite](https://x.com/jiro_favorite/status/2130514792804974691)*

## ワークフロー

表紙 → 背景・人物・タイトルを分離 → 重ね直す

*参照画像から生成・編集*

## 試し方

1. タイトルが絵に重なっている、統合済みの表紙画像を用意します。
2. 分けた素材を元の寸法で重ね、髪と文字が重なっていた部分を拡大して確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
Deliver three aligned layers for this illustrated cover. Isolate the title and its outline as one transparent layer, then place the cast on a second transparent layer. Complete the small portions of the characters hidden by the title. Fill their former positions on the background plate using the surrounding colors and texture. Keep the outer canvas and the baseline of the title fixed.
```

## 出典

[@jiro_favorite](https://x.com/jiro_favorite/status/2130514792804974691)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
