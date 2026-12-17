# 活动横幅拆成背景、人物和文字三层

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![一张日文课程横幅，画面里是拿手机的女子和小机器人；旁边是拆出来的三层：背景、人物和文字。](preview.webp)

*一张日文课程横幅，画面里是拿手机的女子和小机器人；旁边是拆出来的三层：背景、人物和文字。图片来自作者的日文文章。 [@ynakayu](https://x.com/ynakayu/status/2131537332662939742)*

## 工作流

活动信息 → 四版横幅 → 背景、人物、文字三层

*文生图 → 图生图*

## 操作步骤

1. 第 1 轮填好活动、日期、讲师和文字语言。App 没有选张数的按钮，要在提示词里写明张数。
2. 选一张横幅，在同一个对话里运行第 2 轮。作者用的是 Gemini App 免费版。
3. 逐行读图里的文字，模型加了没要求的字句。再检查人物后面的背景有没有补全。

## 英文提示词

*作者文章里的请求原文是日文，SeeAPI 译成英文，并把活动信息改成占位符。预览展示创作者的示例。*

### 第 1 轮

```text
An announcement image for [EVENT, e.g. a beginner's introductory course on generative AI]. [DATE AND TIME], online. Include an illustration of [PRESENTER, e.g. the female instructor] and a small robot. Write the text in [LANGUAGE]. Landscape 16:9. Make 4 variations.
```

### 第 2 轮

```text
Split this image into 3 layers: the background, the person and the robot, and the text.
```

## 来源

[@ynakayu](https://x.com/ynakayu/status/2131537332662939742) · [作者的日文文章](https://note.com/findujp/n/n9028809dda0a)

[图层与抠图](../../../README.zh-CN.md#category-layers-and-cutouts)
