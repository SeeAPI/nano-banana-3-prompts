# An SVG skyline poster that turns to night on hover

![A flat illustrated city skyline split down the middle: on the left, towers under a blazing sun and peach clouds above a blue harbor; on the right, the same skyline at night with a crescent moon, stars, dotted constellations and lit windows reflected in the water, with a mouse pointer at the seam.](preview.webp)

*A flat illustrated city skyline split down the middle: on the left, towers under a blazing sun and peach clouds above a blue harbor; on the right, the same skyline at night with a crescent moon, stars, dotted constellations and lit windows reflected in the water, with a mouse pointer at the seam. The author’s showcase image places the SVG’s day state and hover state side by side. [Example by @LyalinDotCom on X](https://x.com/LyalinDotCom/status/2137216169706660310).*

## Workflow

One-line poster request → Generate layered vector code with a CSS hover state → Interactive SVG plus a PNG preview

*Text to Image*

## How to try it

1. Install the gemini-api CLI (v0.8.0 or later) and set up a paid-tier Gemini API key. You can change the scene and the effect inside the quotes.
2. Run it with `--task svg_layering` and `--thinking-level high`. It takes about 2–4 minutes and writes an SVG plus a PNG preview.
3. Open the SVG in a browser and hover over it to check that it changes smoothly and returns when the pointer leaves, and that the file has no script tags or embedded bitmaps.

## Prompt

*Original command by Dmitry Lyalin (@LyalinDotCom), from the article on X.*

```text
gemini-api image \
  "Make a pure-vector interactive SVG poster of a sunlit city skyline. Using only CSS :hover and no JavaScript, hovering smoothly shifts the sky to night, swaps sun for moon, reveals stars, and lights up building windows." \
  --task svg_layering \
  --thinking-level high \
  --aspect-ratio 3:4 \
  --image-size 2K \
  --out ./skyline-poster.svg
```

## Source

[@LyalinDotCom on X](https://x.com/LyalinDotCom/status/2137216169706660310)
