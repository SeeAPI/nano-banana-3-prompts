# 都市名をランドマークの形に曲げる

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![白地に黒の文字ロゴを2×2に並べたもの。PARIS がエッフェル塔、NEW YORK が自由の女神、LONDON がビッグ・ベン、SYDNEY がオペラハウスの形になっている。](preview.webp)

*白地に黒の文字ロゴを2×2に並べたもの。PARIS がエッフェル塔、NEW YORK が自由の女神、LONDON がビッグ・ベン、SYDNEY がオペラハウスの形になっている。 [@Gdgtify](https://x.com/Gdgtify/status/2132772654822130101)*

## ワークフロー

4つの題材名 → 文字をシルエットに融合 → 2×2のタイポグラフィ・マーク

*テキストから画像を生成*

## 試し方

1. `[FOUR SUBJECTS]` を、都市や動物、乗り物など形がわかりやすい4つの名前に置き換えます。
2. 16:9 でプロンプトを実行します。
3. マークごとに1文字ずつつづりを確認し、文字を読まなくてもシルエットで題材がわかるかを確かめます。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
2x2 grid, 16:9. One panel each for [FOUR SUBJECTS, e.g. Paris, New York, London, Sydney].

In every panel, turn the subject's name into one compact, sculptural typographic mark. The whole word bends, stacks, stretches and interlocks until its outer silhouette becomes the subject; for a city, use its most recognizable landmark. Do not hide one icon inside one letter: the entire word is the body. The result should sit between a logo, an optical puzzle, a calligram, a modernist poster and visual poetry.

Spelling lock: keep the exact word and the correct letter order. Do not add, omit or rearrange letters to make the drawing easier.

Build each mark like this:
- Read the subject's dominant geometry (tall, wide, arched, circular, triangular, top-heavy, radial and so on) and reorganize the whole word into that shape.
- Give every letter a structural role, such as base, body, head, roof, wing, support, flow or horizon. No letter should look pasted on.
- Let neighboring letters fuse through shared stems, continuous curves, overlapping bowls, nested counters and interlocking diagonals. Remove redundant strokes and use the fewest shapes that express both word and subject.
- Compress long names or stack them in two or three tiers; expand short names so each letter takes a larger role. Do not simply stack text conventionally.
- Let the subject's character shape the letters: graceful subjects get long arcs, heavy ones wide bases, fast ones leaning diagonals, mechanical ones modular rectangles and circles.
- Create one or two ambiguous zones where the eye cannot tell letter from object, or positive from negative space.

From a distance the subject reads first; up close the word appears. The mark succeeds only if the word is readable without explanation, the subject is recognizable without reading, and neither part works without the other.

Composition: one isolated central mark per panel on a large blank field, filling about 30–55% of the panel. No scenery, secondary objects, slogans or decorative icons.

Style: flat vector look, pure solid black shapes on white, crisp edges, no outlines unless the subject needs one, no lighting or dimensional modeling. One subject-derived accent color is allowed if it covers less than 15% of the mark.

Avoid: an icon beside or above the word, ordinary type with decorative imagery, character illustrations, full scenes, gradients, shadows, textures, photorealism, arbitrarily warped letters, illegibility for the sake of cleverness, and repeating the same trick across the four panels.
```

## 出典

[@Gdgtify](https://x.com/Gdgtify/status/2132772654822130101)

[ポスターとタイポグラフィ](../../../README.ja.md#category-posters-and-typography)
