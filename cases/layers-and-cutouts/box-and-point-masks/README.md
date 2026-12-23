# Color masks picked out by boxes and points

![A breakfast table photo beside its segmentation map: six objects in solid colors on black, three chosen by boxes and three by points.](preview.webp)

*A breakfast table photo beside its segmentation map: six objects in solid colors on black, three chosen by boxes and three by points. [Example from the Google AI Studio guide](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3).*

## Workflow

Photo and coordinates → Segment the marked objects → Flat-color mask

*Image to Image*

## How to try it

1. Upload your photo and replace the coordinates. Values run from 0 to 1000; a box is [ymin, xmin, ymax, xmax] and a point is [y, x]. The coordinates below fit only the guide’s breakfast photo.
2. Give each object its own hex color and keep the final background entry at #000000.
3. Check that every mask covers only the object you marked and has crisp edges without shading.

## Prompt

*Original prompt from the Google AI Studio guide “Promptable Visual Perception with Nano Banana 3”.*

```text
Generate a flat-color segmentation map aligned 1:1 with this image corresponding to the following geometric prompt annotations (normalized [0, 1000] coordinates where box_2d is [ymin, xmin, ymax, xmax] and point is [y, x]). Segment only the exact object specified by each box_2d or point using its exact mask_hex_color, and render everything else in pure black (#000000). No outlines, no shading, no gradients, no original textures, just crisp solid flat color masks:
[
  {"box_2d": [40, 236, 438, 458], "mask_hex_color": "#E63946"},
  {"box_2d": [98, 600, 376, 820], "mask_hex_color": "#00B4D8"},
  {"box_2d": [720, 628, 918, 862], "mask_hex_color": "#9B5DE5"},
  {"point": [680, 390], "mask_hex_color": "#FFB703"},
  {"point": [505, 930], "mask_hex_color": "#38B000"},
  {"point": [615, 650], "mask_hex_color": "#F72585"},
  {"label": "segmentation background", "mask_hex_color": "#000000"}
]
```

## Source

[Google AI Studio guide](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)
