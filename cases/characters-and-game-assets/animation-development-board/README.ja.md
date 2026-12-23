# 3D短編アニメの開発ボードとオープニングカット

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![「The Lost Wind Chime」の縦長の開発ボード。少女と子猫のキャラクターシートと8コマの絵コンテが並び、隣には縁側でガラスの風鈴を見上げる少女の完成したオープニングカット。](preview.webp)

*「The Lost Wind Chime」の縦長の開発ボード。少女と子猫のキャラクターシートと8コマの絵コンテが並び、隣には縁側でガラスの風鈴を見上げる少女の完成したオープニングカット。 [@HeyAbhishek](https://x.com/HeyAbhishek/status/2134624156025286661)*

## ワークフロー

ストーリー設定 → キャラクターシートと8コマの絵コンテ → 完成したオープニングカット

*テキストから画像を生成 → 参照画像から生成・編集*

## 試し方

1. ステップ 1 はアスペクト比 9:16 で実行します。自分の物語にするときは、タイトル、2人のキャラクター、キーアイテム、8コマの内容を差し替え、レイアウトと一貫性の指示は残します。
2. 同じチャットでステップ 2 を 16:9 で実行し、1コマ目を単独で描き起こします。
3. ボードとカットを見比べ、少女の服、子猫の模様、風鈴が一致しているか確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

### ステップ 1

```text
Create one vertical 9:16 image: a professional 3D animation development board for an original, emotional animated short film titled “The Lost Wind Chime”. The board has two sections, a character design sheet and a storyboard of eight fully rendered frames, on a warm off-white background with subtle production notes, red storyboard borders, blue camera-movement arrows, small handwritten notes and organized color swatches. It should look like a real production document from a top animation studio, in high-end theatrical 3D: stylized proportions, finely sculpted faces, expressive eyes, detailed hair strands, realistic fabric, individually groomed fur, soft global illumination, subtle subsurface scattering, warm volumetric sunlight and cinematic depth of field.

Section A, character design. The girl: a cheerful, slightly lonely 10-year-old with soft round cheeks, warm brown eyes, faint freckles and short black hair in a messy ponytail with a few loose strands. She wears an oversized pastel-yellow summer dress, a small brown crossbody satchel, white ankle socks, brown shoes and a tiny sunflower hair clip. Show her in front, side and three-quarter views, a full-body standing pose, curious, laughing and gently smiling expressions, kneeling toward a kitten, and holding a glass wind chime. The kitten: tiny, fluffy, gray and white, with slightly oversized green eyes, a small pink nose, gray ears, a white muzzle and chest, and a gray tail with a white tip. Show it in front, side and three-quarter views, sitting, jumping, tilting its head, reaching with one paw and sleeping. The hero object: a delicate transparent Japanese glass wind chime painted with blue flowers, with a small clapper and a pale blue paper strip, showing accurate reflections, refraction and sunlight passing through. Add small material studies and pastel color swatches.

Section B, storyboard. Eight frames in a two-column grid, each a finished frame from a premium animated feature, with identical character designs throughout. Frame 1: a wide shot of the girl on an old wooden countryside porch looking up at the wind chime, the kitten half hidden behind flowers, golden sunlight through the glass. Frame 2: a low-angle close-up of the kitten peeking at her through sunflowers. Frame 3: an extreme close-up of the chime swaying, sunlight refracting into moving patterns. Frame 4: the girl kneels and lowers the chime toward the kitten, which cautiously raises one paw. Frame 5: a close-up of the kitten tapping the paper strip while she watches with delight. Frame 6: she laughs as the kitten climbs into her lap and presses its face against her hand. Frame 7: the chime hangs from the porch again; she sits with the kitten asleep in her lap in warm light. Frame 8: a wide shot of the two on the porch above green hills at a golden sunset, the chime in the foreground.

Set everything in a peaceful Japanese countryside in summer: a traditional wooden house, a weathered porch, lush grass, sunflowers, distant mountains, a soft blue sky, fluffy clouds and floating dust. Use realistic lens perspective, soft shadows, bounce light, atmospheric depth and gentle rim light, and write small camera directions, lens information, timing notes and movement arrows beside each frame. Keep every character and environment perfectly consistent across the whole image.
```

### ステップ 2

```text
Using the storyboard you just created, recreate FRAME 1 as a standalone cinematic 16:9 image.
Preserve the exact character designs, facial features, clothing, kitten markings, wind chime, environment, lighting and 3D animation style.
Show the girl looking at the glass wind chime while the tiny kitten peeks through the flowers nearby.
Make both characters clearly visible.
Add detailed hair strands, soft fur, realistic glass reflections, warm sunlight and cinematic depth of field.
Render this as a finished frame from a premium 3D animated feature film.
Remove all storyboard borders, annotations, arrows, text and reference sheet elements.
Output only one full-screen cinematic image.
```

## 出典

[@HeyAbhishek](https://x.com/HeyAbhishek/status/2134624156025286661) · [オープニングカットのプロンプト](https://x.com/HeyAbhishek/status/2134624172794118455)

[キャラクターとゲーム素材](../../../README.ja.md#category-characters-and-game-assets)
