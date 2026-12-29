# A five-layer parallax lighthouse from one prompt

![On the left, layer 1 alone: a starry violet sunset over a calm sea; on the right, all five layers stacked, with a cliff-top lighthouse casting its beam, foggy sea stacks, a sailboat on teal waves and pine branches framing the foreground.](preview.webp)

*On the left, layer 1 alone: a starry violet sunset over a calm sea; on the right, all five layers stacked, with a cliff-top lighthouse casting its beam, foggy sea stacks, a sailboat on teal waves and pine branches framing the foreground. Two frames from the author’s video of the unmodified layers; the labels under each frame are part of the video. [Example by @LyalinDotCom on X](https://x.com/LyalinDotCom/status/2137702605379850442).*

## Workflow

One scene description → Generate five back-to-front layers with transparent backgrounds → Parallax-ready PNG stack

*Text to Image*

## How to try it

1. Install the gemini-api CLI and set up a paid-tier Gemini API key. You can change the scene and the five layers inside the quotes, listed from back to front.
2. Run the command. It takes a little over a minute and saves five numbered files, layer-1.png to layer-5.png.
3. Check that layers 2–5 are transparent and that each layer is painted on behind its visible edges, then stack them in order and pan them at different speeds to see that no gaps open up.

## Prompt

*Original command by Dmitry Lyalin (@LyalinDotCom), from the article on X.*

```text
gemini-api image 'Make a 5-layer parallax diorama of a coastal lighthouse at twilight as 5 separate PNGs, back to front: full starry sunset sky, distant foggy sea stacks, rocky cliff with glowing lighthouse, small sailboat on rolling waves, and foreground pine branches. Keep layers 2–5 transparent.' \
  --background transparent \
  --image-size 1K \
  --aspect-ratio 16:9 \
  --output-mime-type image/png \
  --thinking-level high \
  --out ./layer.png
```

## Source

[@LyalinDotCom on X](https://x.com/LyalinDotCom/status/2137702605379850442)
