# イベントバナーを背景、人物、文字に分ける

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![スマートフォンを持つ女性と小さなロボットが描かれた日本語の講座バナーと、そこから分けた背景、人物、文字の3レイヤー。](preview.webp)

*スマートフォンを持つ女性と小さなロボットが描かれた日本語の講座バナーと、そこから分けた背景、人物、文字の3レイヤー。画像は作者の記事から引用しています。 [@ynakayu](https://x.com/ynakayu/status/2131537332662939742)*

## ワークフロー

イベント情報 → バナー4案 → 背景・人物・文字のレイヤー

*テキストから画像を生成 → 参照画像から生成・編集*

## 試し方

1. ステップ 1 でイベント、日時、講師、文字の言語を入れます。アプリには枚数の設定がないので、作る枚数をプロンプトに書きます。
2. バナーを1枚選び、同じチャットでステップ 2 を実行します。作者は Gemini アプリの無料プランで試しています。
3. モデルが頼んでいない文言を加えていたので、文字を1行ずつ読みます。人物の後ろの背景が補完されているかも確認します。

## 英語プロンプト

*作者の記事にある日本語の依頼文を SeeAPI が英訳し、イベント情報をプレースホルダーにしたものです。プレビューには作者の作例を掲載しています。*

### ステップ 1

```text
An announcement image for [EVENT, e.g. a beginner's introductory course on generative AI]. [DATE AND TIME], online. Include an illustration of [PRESENTER, e.g. the female instructor] and a small robot. Write the text in [LANGUAGE]. Landscape 16:9. Make 4 variations.
```

### ステップ 2

```text
Split this image into 3 layers: the background, the person and the robot, and the text.
```

## 出典

[@ynakayu](https://x.com/ynakayu/status/2131537332662939742) · [作者の記事](https://note.com/findujp/n/n9028809dda0a)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
