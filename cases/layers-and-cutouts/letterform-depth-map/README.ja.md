# 文字の形を峡谷にする

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![作者の完成画像では文字の輪郭が崖になっています。](preview.webp)

*作者の完成画像では文字の輪郭が崖になっています。 [@fofrAI](https://x.com/fofrAI/status/2130455749734363175)*

## ワークフロー

立体文字 → 深度マップを反転 → 峡谷の地形

*テキストから画像を生成 → 参照画像から生成・編集*

## 試し方

1. 輪郭を識別しやすい短い単語を選びます。深度マップから風景にするまで、同じ会話で順に実行します。
2. 最初の文字の輪郭と谷筋をたどり、どの線が地形として残ったかを確かめます。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

### ステップ 1

```text
Make a wide image of the word “[word]” as thick freestanding letters, viewed slightly from above. Vary their distance from the camera so their silhouettes overlap only at the edges.
```

### ステップ 2

```text
Turn this view into a grayscale depth map, then invert its near and far values. Use that inverted image as a terrain guide for a sunlit canyon. Let the letter edges become cliffs and gullies. Keep the camera aligned with the original view and make every visible surface rock, scrub or sand.
```

## 出典

[@fofrAI](https://x.com/fofrAI/status/2130455749734363175)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
