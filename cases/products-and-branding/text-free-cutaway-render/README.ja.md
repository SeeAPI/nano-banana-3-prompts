# 外側にラベルを付けるための文字なし3D断面図

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![白地の3Dレンダリング2枚と、そのまわりの引き出し線と中国語のラベル。機械式腕時計のムーブメントがサファイアガラスからローターまで層ごとに浮かび、セミオートのエスプレッソマシンは外装の4分の1が切り取られ、水タンク、銅製ボイラー、ポンプ、ポルタフィルターが見える。](preview.webp)

*白地の3Dレンダリング2枚と、そのまわりの引き出し線と中国語のラベル。機械式腕時計のムーブメントがサファイアガラスからローターまで層ごとに浮かび、セミオートのエスプレッソマシンは外装の4分の1が切り取られ、水タンク、銅製ボイラー、ポンプ、ポルタフィルターが見える。引き出し線と文字は作者が HTML で加えたもので、モデルが生成したのは文字なしのレンダリングです。 [@AXIS95277](https://x.com/AXIS95277/status/2135933345351737505)*

## ワークフロー

対象物と5〜6個の内部部品 → 余白を取り文字を入れない分解図か断面図をレンダリング → 外側にラベルを付けられる製品の分解図

*テキストから画像を生成*

## 試し方

1. プロンプトをひとつ選び、自分の対象物とその実際の部品5〜6個に置き換えます。構成は縦の分解か4分の1断面のどちらかひとつを残します。
2. 4:3 でプロンプトを実行します。
3. 拡大して、部品の重複、文字、数字、ロゴがないこと、余白が真っ白であることを確認し、HTML やスライドでラベルを加えます。

## 英語プロンプト

*AXIS实验室（@AXIS95277）が X の記事（中国語）で紹介した2つのプロンプトをそのまま掲載しています。*

### 機械式腕時計のムーブメント

```text
45-degree three-quarter elevated isometric 3D exploded cutaway studio render of a luxury mechanical wristwatch movement, centered cleanly in the frame occupying about 55% of the canvas with generous empty pure white margins on all four sides reserved for external layout annotations. Vertically and diagonally separated into six distinct floating layers along a crisp central explosion axis with clear air gaps between every sub-assembly: top domed clear sapphire crystal, minimalist brushed-silver watch dial with plain thin baton hour markers and faceted steel hands, stainless steel outer case ring with fluted crown, intricate open mechanical movement plate showing gleaming brass gear train and coiled mainspring barrel plus deep crimson synthetic ruby jewel bearings and blued-steel micro screws, exposed brass balance wheel with fine hairspring, and skeletonized brushed-metal oscillating rotor at the bottom. Tactile industrial design studio photography, diffused softbox lighting, crisp metallic edges, realistic micro-brushed steel and satin brass textures, set on a completely uniform seamless pure #FFFFFF white background with zero floor horizon, zero gradient backdrop, and zero dark drop shadow on outer edges. Strictly text-free isolated visual: zero text, zero letters, zero numbers, zero Chinese or English characters, zero dial numerals, zero brand logos, zero leader lines, zero arrows, zero dots, zero callout labels, and zero watermarks anywhere in the image.
```

### エスプレッソマシン

```text
45-degree three-quarter elevated isometric 3D architectural cutaway and semi-exploded studio render of a classic semi-automatic espresso machine, centered cleanly in the frame occupying about 55% of the canvas with generous empty pure white margins on all four sides reserved for external layout annotations. Precision quarter-section housing cut open cleanly to expose six unmistakable physical internal sub-assemblies with clear visual separation: removable clear rear water reservoir tank with visible clean water level, compact brass-and-steel rotary vibration pump at lower rear, cylindrical brushed-copper main brewing boiler wrapped with coiled copper heating tubing and brass pressure pipes, polished chrome brew group head and stainless dispersion shower screen in front, detached stainless steel portafilter handle with perforated filter basket and compacted dark-brown espresso coffee puck floating slightly below the group head with a clean air gap, and articulated stainless steel steam wand extending on the right side. Tactile industrial design studio product render, diffused softbox lighting, crisp machined metal and warm copper reflections, completely uniform seamless pure #FFFFFF white background with zero floor horizon, zero backdrop gradient, and zero outer edge shadows. Strictly text-free isolated visual: zero text, zero letters, zero numbers, zero gauge dial numerals, zero Chinese or English characters, zero brand badges or logos, zero leader lines, zero arrows, zero dots, zero callout labels, and zero watermarks anywhere in the image.
```

## 出典

[@AXIS95277](https://x.com/AXIS95277/status/2135933345351737505)

[製品とブランディング](../../../README.ja.md#category-products-and-branding)
