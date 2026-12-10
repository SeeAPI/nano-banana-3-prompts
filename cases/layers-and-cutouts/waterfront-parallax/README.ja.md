# 水辺の写真を4層の視差素材に

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![元の街並み、補完した背景、切り出した前景の被写体。](preview.webp)

*元の街並み、補完した背景、切り出した前景の被写体。 [@aloneyue1988](https://x.com/aloneyue1988/status/2130509825062871158)*

## ワークフロー

街の写真 → 奥行き別に4層に分離 → 重ねて視差を確認

*参照画像から生成・編集*

## 試し方

1. 前景がはっきりした街の写真を選び、プロンプトの物体名を実際の被写体に置き換えます。
2. 4枚の原点をそろえて重ねます。手前の層を少し動かし、現れた路面のつながりを確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
Separate this photograph into four images on the original canvas. First make a clean background plate with distant buildings and pavement, filling areas hidden by foreground objects. Next isolate the distant people and stalls. In the third image isolate the plants that cross the frame. In the fourth isolate the nearest person and sign. Use transparent surroundings for the three foreground planes. Preserve each object’s position, scale and edge detail.
```

## 出典

[@aloneyue1988](https://x.com/aloneyue1988/status/2130509825062871158)

[レイヤーと切り抜き](../../../README.ja.md#category-layers-and-cutouts)
