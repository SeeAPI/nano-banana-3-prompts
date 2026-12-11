# 输入城市名，生成复古旅行海报

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![纽约和伦敦两张海报，大桥和钟楼叠在蓝绿色的城市名大字前方。](preview.webp)

*纽约和伦敦两张海报，大桥和钟楼叠在蓝绿色的城市名大字前方。 [@Goodmanprotocol](https://x.com/Goodmanprotocol/status/2130931625492156466)*

## 工作流

城市名 → 选定地标和街景 → 层次交叠的字体海报

*文生图*

## 操作步骤

1. 把 `[CITY]` 换成城市名，地标和街道交给模型挑选。
2. 按 2:3 画幅运行提示词。
3. 检查前景物体压住标题后，城市名是否仍然清晰可读，日文是否书写正确。

## 英文提示词

*SeeAPI 根据创作者的案例改写。预览展示创作者的示例。*

```text
Make a vertical 2:3 vintage Japanese travel-magazine poster for [CITY]. Choose one iconic real landmark and photograph it at eye level from a believable street in that city. Crop a local street element, such as a lamp post, tree or utility pole, tightly along one side of the foreground. Fill the middle ground with everyday traffic and pedestrians, and place one pedestrian mid-stride in the lower foreground.

Set the English city name across the upper third in huge, heavy, condensed uppercase sans-serif type in deep petrol teal. Let foreground objects and parts of the landmark overlap the letters while the name stays readable. Add "Into The" in narrow italics above the headline at the upper right, a large vermilion brush-calligraphy stroke running down the left edge, the city name in Japanese running vertically along the right edge in warm white, and a short three-line Japanese caption near the right side.

Use warm late-afternoon light, a faded cyan sky and restrained colors. Finish with fine 35mm film grain and a faint ivory paper tone. Do not invent landmarks or mix in streets from other cities. No borders, logos or watermarks. Spell all text correctly.
```

## 来源

[@Goodmanprotocol](https://x.com/Goodmanprotocol/status/2130931625492156466)

[海报与字体排版](../../../README.zh-CN.md#category-posters-and-typography)
