# 都市名ひとつで作るレトロな旅行ポスター

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md)

![ニューヨークとロンドンのポスター。橋と時計塔が、ティール色の大きな都市名に重なっています。](preview.webp)

*ニューヨークとロンドンのポスター。橋と時計塔が、ティール色の大きな都市名に重なっています。 [@Goodmanprotocol](https://x.com/Goodmanprotocol/status/2130931625492156466)*

## ワークフロー

都市名 → ランドマークと街角を選ぶ → 重なりのあるタイポグラフィポスター

*テキストから画像を生成*

## 試し方

1. `[CITY]` を都市名に置き換えます。ランドマークと通りはモデルが選びます。
2. 2:3 でプロンプトを実行します。
3. 前景の物が見出しに重なっても都市名が読めるか、日本語の表記が正しいかを確認します。

## 英語プロンプト

*作者の作例をもとに SeeAPI が書き直したプロンプトです。プレビューには作者の作例を掲載しています。*

```text
Make a vertical 2:3 vintage Japanese travel-magazine poster for [CITY]. Choose one iconic real landmark and photograph it at eye level from a believable street in that city. Crop a local street element, such as a lamp post, tree or utility pole, tightly along one side of the foreground. Fill the middle ground with everyday traffic and pedestrians, and place one pedestrian mid-stride in the lower foreground.

Set the English city name across the upper third in huge, heavy, condensed uppercase sans-serif type in deep petrol teal. Let foreground objects and parts of the landmark overlap the letters while the name stays readable. Add "Into The" in narrow italics above the headline at the upper right, a large vermilion brush-calligraphy stroke running down the left edge, the city name in Japanese running vertically along the right edge in warm white, and a short three-line Japanese caption near the right side.

Use warm late-afternoon light, a faded cyan sky and restrained colors. Finish with fine 35mm film grain and a faint ivory paper tone. Do not invent landmarks or mix in streets from other cities. No borders, logos or watermarks. Spell all text correctly.
```

## 出典

[@Goodmanprotocol](https://x.com/Goodmanprotocol/status/2130931625492156466)

[ポスターとタイポグラフィ](../../../README.ja.md#category-posters-and-typography)
