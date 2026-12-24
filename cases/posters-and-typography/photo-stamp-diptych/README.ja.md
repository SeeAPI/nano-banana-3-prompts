# 上に写真、下に単色の銅版切手を置いた2段ポスター

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![上に写真、下に単色の銅版画切手を配した2段構成のポスター3枚。雨の水郷の路地には青い石橋の切手、ハンドドリップのコーヒーカウンターには茶色のケトルの切手、海辺の灯台には藍色の灯台の切手。](preview.webp)

*上に写真、下に単色の銅版画切手を配した2段構成のポスター3枚。雨の水郷の路地には青い石橋の切手、ハンドドリップのコーヒーカウンターには茶色のケトルの切手、海辺の灯台には藍色の灯台の切手。作者のシリーズ4枚のうち3枚を、作者のレイアウト画像から切り出して掲載しています。 [@AXIS95277](https://x.com/AXIS95277/status/2134632892202426441)*

## ワークフロー

場面とインクの色 → 上に写真、下に銅版画の切手 → 3:4 の2段ポスター

*テキストから画像を生成*

## 試し方

1. アスペクト比 3:4 で1つ目のプロンプトを実行します。テーマを変えるときは Cell 2（写真の場面）と Cell 3（インクの色と切手の図柄）だけを変えます。2つ目のブロックに作者のほか3バージョンがあります。
2. Cell 1、4、5 はそのまま残します。まっすぐな分割線、紙の色、文字を入れないルールを固定する部分です。
3. 分割線と切手を等倍で確認します。作者の検証では、分割が 60/40 ではなく 50/50 になりやすく、消印が三重の円になることがあり、写真の提灯や本の背には読めない偽の文字がうっすら出ました。

## 英語プロンプト

*作者の中国語プロンプトを SeeAPI が英訳したものです。プレビューには作者の作例を掲載しています。*

### 江南の雨の路地

```text
[Cell 1 · Format and split] A vertical 3:4 art-print diptych poster. One clean, perfectly straight horizontal line divides the image strictly into two parts: the upper part, about 60% of the height, is a full-bleed real photograph running edge to edge; the lower part, about 40% of the height, is a clean, warm off-white cotton-paper ground (#FAF8F4) for a minimal layout with generous white space. The boundary is crisp and level, with no gradient transition, no torn-paper edge and no colored blocks.
[Cell 2 · Upper photo] Natural-light documentary photography with a 35mm prime lens: an old bluestone lane in a Jiangnan water town in fine early-morning rain, the wet stone paving glistening, whitewashed houses with dark tiled roofs and soft warm lamps under the eaves, and in the distance the back of a passer-by with a plain oil-paper umbrella walking down the lane. Natural film texture; the photo runs full width with no border or text.
[Cell 3 · Lower engraved stamp] In the exact center of the lower paper area, place one classic horizontal rectangular vintage postage stamp with even white semicircular perforations all around and a very fine inner frame line. Inside, the stamp is strictly limited to Prussian blue (#1B3A5C) ink: a single-color, finely engraved copperplate line drawing of a Jiangnan stone arch bridge, a covered wupeng boat and gentle ripples on the water, with delicate parallel hatching and cross-hatching to build tone. Pure single-color ink printed on warm white paper; never use color photography, gradient coloring or a second colored ink.
[Cell 4 · Minimal postmark and white space] Only at the lower-right edge of the stamp, lightly overprint one minimal abstract postmark of two fine concentric circles with wavy lines, in faint ink of the stamp’s color. The postmark and the stamp contain no text, letters or denomination numbers at all. Keep ample clean warm-white paper space around the stamp, with no geometric blocks or extra small icons.
[Cell 5 · No-text rule] Neither half of the poster may contain any Chinese characters, Latin letters, Arabic numerals, postage values, pseudo-text, decorative outer frames, signatures or watermarks.
```

### ほかのバージョン：Cell 2 と Cell 3 を差し替え

```text
Pour-over coffee bar · deep roast brown (#4A2C1D)
Cell 2: 50mm prime lens; warm late-afternoon sun slanting through the wooden window of a pour-over coffee bar on an old street, amber coffee dripping slowly from a glass dripper into a server, soft steam rising in the backlight, a dark wooden counter with real texture.
Cell 3 subject: a gooseneck pour-over kettle, a glass dripper and a few coffee beans.

Autumn ginkgo book stall · pine-soot green (#1F3D2F)
Cell 2: 50mm prime lens; a wooden second-hand book stall under golden ginkgo trees in late autumn, dappled afternoon light on stacked old book spines and pages, a few golden ginkgo leaves on the ground, clear, mellow air.
Cell 3 subject: a stack of old hardcover books and two open ginkgo leaves.

Coastal lighthouse · deep-sea indigo (#192F4E)
Cell 2: 35mm prime lens; coastal rocks and a white lighthouse in the cool blue hour at dusk, deep blue waves lapping dark rocks, a soft pale-orange glow on the far horizon, an open, restrained composition.
Cell 3 subject: a lighthouse on coastal rocks, waves and a small single-sail boat.
```

## 出典

[@AXIS95277](https://x.com/AXIS95277/status/2134632892202426441) · [作者のプロンプト（中国語の記事）](https://x.com/AXIS95277/article/2134632892202426441)

[ポスターとタイポグラフィ](../../../README.ja.md#category-posters-and-typography)
