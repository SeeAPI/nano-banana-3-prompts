# A product photo split into table, jar, label and props

![A photo of an amber hand cream jar on a wooden desk, next to four parts split from it: the empty desk, the props behind it, the bare jar and the label on its own.](preview.webp)

*A photo of an amber hand cream jar on a wooden desk, next to four parts split from it: the empty desk, the props behind it, the bare jar and the label on its own. Transparent areas are shown as a checkerboard. [Example by @uyui_ai on X](https://x.com/uyui_ai/status/2131974032891539726).*

## Workflow

Product photo → Split by part → Background plus transparent product, label and props

*Image to Image*

## How to try it

1. Upload a product photo and replace `[PRODUCT]` and `[LABEL]` with what is in it.
2. Run the prompt through the API with PNG output and the transparent-background setting turned on. The author has not tried it in the Gemini app.
3. Compare the filled-in table and the glass under the label with the original photo. Those areas are invented, so do not rely on them for packaging or ingredient text.

## Prompt

*SeeAPI translation of the paste-ready Japanese request in the author’s article. The author tested a shorter version of it once through the API. The preview shows the creator’s original example.*

```text
Split this photo into separate images, one for each part.
Parts: background / [PRODUCT] / [LABEL] / everything else
Make the area around every part except the background transparent.
Where something is hidden behind an object, fill it in so it continues naturally.
```

## Source

[@uyui_ai on X](https://x.com/uyui_ai/status/2131974032891539726) · [Author’s article (in Japanese)](https://note.com/uyui_ai/n/n2d8db52c4c63)
