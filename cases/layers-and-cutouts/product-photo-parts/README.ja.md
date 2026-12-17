# 商品写真をテーブル、瓶、ラベル、小物に分ける

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![木の机に置いた琥珀色のハンドクリームの瓶の写真と、そこから分けた4つのパーツ。何もない机、奥の小物、ラベルのない瓶、ラベル単体。](preview.webp)

*木の机に置いた琥珀色のハンドクリームの瓶の写真と、そこから分けた4つのパーツ。何もない机、奥の小物、ラベルのない瓶、ラベル単体。透明部分は市松模様で表示しています。 [@uyui_ai](https://x.com/uyui_ai/status/2131974032891539726)*

## ワークフロー

商品写真 → パーツごとに分割 → 背景と、透過した商品・ラベル・小物

*参照画像から生成・編集*

## 試し方

1. 商品写真をアップロードし、`[PRODUCT]` と `[LABEL]` を写っている物に置き換えます。
2. 出力を PNG にして透過背景の設定をオンにし、API でプロンプトを実行します。作者は Gemini アプリでは試していません。
3. 補完された机やラベルの下のガラスを元の写真と見比べます。これらはモデルの推測で描かれた部分なので、パッケージや成分表示の根拠にはしないでください。

## 英語プロンプト

*作者の記事にある、そのまま貼り付けて使える日本語の依頼文を SeeAPI が英訳したものです。作者が API で実際に試したのは、これより短い書き方の1回だけです。プレビューには作者の作例を掲載しています。*

```text
Split this photo into separate images, one for each part.
Parts: background / [PRODUCT] / [LABEL] / everything else
Make the area around every part except the background transparent.
Where something is hidden behind an object, fill it in so it continues naturally.
```

## 出典

[@uyui_ai](https://x.com/uyui_ai/status/2131974032891539726) · [作者の記事](https://note.com/uyui_ai/n/n2d8db52c4c63)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
