# 1つのプロンプトで作る5層パララックスの灯台

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![左は第1レイヤーのみ。穏やかな海の上に星が瞬く紫の夕焼け。右は5層を重ねた状態で、崖の上の灯台が光を放ち、霧に包まれた海食柱、ティールの波に乗る帆船、手前を縁取る松の枝が見える。](preview.webp)

*左は第1レイヤーのみ。穏やかな海の上に星が瞬く紫の夕焼け。右は5層を重ねた状態で、崖の上の灯台が光を放ち、霧に包まれた海食柱、ティールの波に乗る帆船、手前を縁取る松の枝が見える。作者が未加工のレイヤーを見せた動画から切り出したフレームで、下のラベルは動画に入っているものです。 [@LyalinDotCom](https://x.com/LyalinDotCom/status/2137702605379850442)*

## ワークフロー

1つのシーン説明 → 奥から手前へ透明背景のレイヤーを5枚生成 → そのままパララックスに使えるPNGレイヤー一式

*テキストから画像を生成*

## 試し方

1. gemini-api CLI をインストールし、有料枠の Gemini API キーを用意します。引用符内のシーンと5つのレイヤーは、奥から手前の順に書けば差し替えられます。
2. コマンドを実行します。1分あまりで、layer-1.png から layer-5.png まで番号付きの5ファイルが保存されます。
3. 2〜5枚目が透明背景であること、各レイヤーが見えている端の裏側まで描き込まれていることを確認します。順番に重ねて別々の速さで動かし、すき間が出ないかを見ます。

## 英語プロンプト

*Dmitry Lyalin（@LyalinDotCom）が X の記事で紹介したコマンドをそのまま掲載しています。*

```text
gemini-api image 'Make a 5-layer parallax diorama of a coastal lighthouse at twilight as 5 separate PNGs, back to front: full starry sunset sky, distant foggy sea stacks, rocky cliff with glowing lighthouse, small sailboat on rolling waves, and foreground pine branches. Keep layers 2–5 transparent.' \
  --background transparent \
  --image-size 1K \
  --aspect-ratio 16:9 \
  --output-mime-type image/png \
  --thinking-level high \
  --out ./layer.png
```

## 出典

[@LyalinDotCom](https://x.com/LyalinDotCom/status/2137702605379850442)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
