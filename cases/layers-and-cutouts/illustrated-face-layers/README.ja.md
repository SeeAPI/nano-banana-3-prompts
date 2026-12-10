# イラストの顔を7つのレイヤーに分ける

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![作者の Flow デモから、パーツを重ねた状態と広げた状態の2コマ。](preview.webp)

*作者の Flow デモから、パーツを重ねた状態と広げた状態の2コマ。 [@AIiswonder](https://x.com/AIiswonder/status/2130446073261179064)*

## ワークフロー

キャラクターの正面像 → 7層に分離 → 前髪の下の額を確認

*参照画像から生成・編集*

## 試し方

1. 前髪が額にかかった正面の絵を用意します。分離後、画像編集ソフトで同じ寸法のレイヤーとして重ねます。
2. 髪を非表示にして額の描き足しを確認し、再表示して髪の生え際が元の位置に戻るか確かめます。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
Separate this character portrait into seven aligned transparent layers: hair, eyebrows, eyelashes, eyes, mouth, face and clothing. Keep each part in its original position on a full-size canvas. Reconstruct the forehead and scalp behind the fringe so the face layer also works with the hair hidden. Preserve the original line weight and colors.
```

## 出典

[@AIiswonder](https://x.com/AIiswonder/status/2130446073261179064)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
