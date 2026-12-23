# A surface normal map from a photo

![A street photo of two shopping carts, its surface normal map, and a second normal map with the front cart removed.](preview.webp)

*A street photo of two shopping carts, its surface normal map, and a second normal map with the front cart removed. [Example from the Google AI Studio guide](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3).*

## Workflow

Photo → Per-pixel surface directions → Normal map, with or without the occluder

*Image to Image*

## How to try it

1. Upload a photo with clear surfaces and run the first prompt.
2. To see what is behind a foreground object, add the second sentence to the end of the prompt, naming the object and the surfaces behind it.
3. Check the colors: surfaces facing the camera should be light blue, upward-facing ones light green and left-facing ones pinkish red.

## Prompt

*Original prompts from the Google AI Studio guide “Promptable Visual Perception with Nano Banana 3”.*

### Normal map

```text
Generate a camera-space 3D surface normal map aligned 1:1 with every pixel (+x right, +y up, +z toward viewer; R=(1-nx)/2*255, G=(1+ny)/2*255, B=(1+nz)/2*255): camera-facing (+Z) is light blue (128,128,255), left (-X) is pinkish red (255,128,128), right (+X) is teal (0,128,128), up (+Y) is light green (128,255,128), down (-Y) is purple (128,0,128), stripping away lighting, shadows, and textures.
```

### Optional: remove an occluder

```text
Predict the surface normals as if the closest shopping cart in the foreground had completely disappeared (treat it as transparent), reconstructing the clean normals of the second cart, concrete bollard, brick edging, and flat sidewalk behind it.
```

## Source

[Google AI Studio guide](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)
