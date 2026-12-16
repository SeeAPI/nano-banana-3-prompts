# ゲームのホーム画面を6つのレイヤーに分ける

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![作者のスライド。ピクセルアートの猫ゲームのホーム画面、Google Flow で分けた6つのレイヤー、透明背景に置いた猫のイラスト。](preview.webp)

*作者のスライド。ピクセルアートの猫ゲームのホーム画面、Google Flow で分けた6つのレイヤー、透明背景に置いた猫のイラスト。ホーム画面は作者が別のモデルで生成し、Google Flow で Nano Banana 3 を使ってレイヤーに分けたものです。スライドは中国語です。 [@huawei6868](https://x.com/huawei6868/status/2132718067482337372)*

## ワークフロー

完成した UI デザイン → レイヤーごとに中身を指定 → 透明なレイヤー6枚

*参照画像から生成・編集*

## 試し方

1. 完成した UI 画像をアップロードし、番号付きリストを書き換えて、必要なレイヤーとそれぞれに入れる要素を指定します。
2. プロンプトを実行します。作者は Google Flow を使っています。
3. 各レイヤーの縁を拡大して確認し、前景を外したあとの背景が補完されているか確かめます。

## 英語プロンプト

*作者の中国語プロンプトを SeeAPI が英訳したものです。プレビューには作者の作例を掲載しています。*

```text
Split this image into six separate layers, each on a transparent background: 1. the cream background; 2. the “猫咪抓画” title text and the white cat peeking out at the top right; 3. the perler-bead pixel art in the center (the orange cat and the flowers); 4. the four colorful container cats (pink, blue, yellow and green); 5. the orange “开始游戏” button; 6. the bottom navigation bar (选关, 图鉴, 每日, 猫咪), with the settings icon at the top left and the star counter at the top right. Keep every layer in its original position and size. After moving the foreground elements away, fill in the background that was hidden behind them.
```

## 出典

[@huawei6868（中国語の記事）](https://x.com/huawei6868/status/2132718067482337372)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
