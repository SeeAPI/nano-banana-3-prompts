# An event banner split into background, people and text

![A Japanese course banner with a woman holding a phone and a small robot, next to the three layers it was split into: background, figures and text.](preview.webp)

*A Japanese course banner with a woman holding a phone and a small robot, next to the three layers it was split into: background, figures and text. Images from the author’s Japanese article. [Example by @ynakayu on X](https://x.com/ynakayu/status/2131537332662939742).*

## Workflow

Event details → Four banner options → Background, figure and text layers

*Text to Image → Image to Image*

## How to try it

1. In Turn 1, fill in the event, date, presenter and text language. Write the number of variations in the prompt, because the app has no count setting.
2. Pick one banner, then run Turn 2 in the same chat. The author did this on the free plan of the Gemini app.
3. Read every line of text, because the model added phrases that were not requested. Check that the background is filled in behind the figures.

## Prompt

*SeeAPI translation of the Japanese requests in the author’s article, with the event details turned into placeholders. The preview shows the creator’s original example.*

### Turn 1

```text
An announcement image for [EVENT, e.g. a beginner's introductory course on generative AI]. [DATE AND TIME], online. Include an illustration of [PRESENTER, e.g. the female instructor] and a small robot. Write the text in [LANGUAGE]. Landscape 16:9. Make 4 variations.
```

### Turn 2

```text
Split this image into 3 layers: the background, the person and the robot, and the text.
```

## Source

[@ynakayu on X](https://x.com/ynakayu/status/2131537332662939742) · [Author’s article (in Japanese)](https://note.com/findujp/n/n9028809dda0a)
