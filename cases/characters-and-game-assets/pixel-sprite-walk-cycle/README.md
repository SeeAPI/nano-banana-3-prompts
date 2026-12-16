# A pixel-art walk cycle from a style starter

![The creator’s walkthrough: a Tokyo schoolgirl starter sprite restyled as a cyberpunk hacker, four gray walk mannequins and the eight finished walk frames.](preview.webp)

*The creator’s walkthrough: a Tokyo schoolgirl starter sprite restyled as a cyberpunk hacker, four gray walk mannequins and the eight finished walk frames. The labels are the creator’s, in Chinese. [Example by @Cayden970207 on X](https://x.com/Cayden970207/status/2131992017899303320).*

## Workflow

Starter sprite → Restyle, then dress walk mannequins → Eight-frame walk cycle

*Image to Image*

## How to try it

1. From the author’s repository, download the `studio_64` starter card `jp_urban_nb3_card.png` and the walk mannequin cards for one direction, such as `ref2_walk_SE_h0.png` and `ref2_walk_SE_h1.png`. Rewrite the character paragraph in Turn 1 for your own design.
2. Turn 1: upload the starter card and run at 1:1. Turn 2: upload the Turn 1 result as Image 1 and the `h0` card as Image 2, at 16:9. Turn 3: upload the Turn 2 result and the `h1` card, at 16:9.
3. Line up the eight frames, or use the author’s extraction script, and check that the head stays level, the legs alternate and no magenta fringe remains.

## Prompt

*SeeAPI adaptation of the author’s templates A1, B and C, with the author’s example character filled in. The preview shows the creator’s original example.*

### Turn 1

```text
Redesign the pixel-art character in Image 1 as a new original character. Keep Image 1’s pixel craft exactly: the same virtual pixel block size, head-to-body ratio, closed 1px dark colored outline, four-tone shading and eye style, and the same standing angle and compact silhouette.

New character: a cyberpunk hacker girl with a dark indigo bob, glowing goggles pushed up on her head, a black cropped tech jacket, a dark pleated skirt, holographic wristbands and black combat boots. Use electric cyan (#00F0FF) and amber orange (#FF8C24) for the neon accents, keep the outfit to three or four signature colors, and avoid magenta and pink so the character separates cleanly from the background.

Face: expressive 2 × 3 jewel eyes with a dark top lash, a colored iris and a 1px white catchlight, framed by side locks. No mouth line and no heavy eyebrows.

Place the character on a flat, solid #FF00FF magenta background. Keep every pixel a crisp square block, with no ground shadow, anti-aliasing, blur, text or labels.
```

### Turn 2

```text
Dress the four grayscale mannequin poses in Image 2 as the exact character from Image 1. Keep every pixel block position, limb angle, foot placement and body silhouette from Image 2.

Output a 16:9 horizontal strip of four frames on a flat, solid #FF00FF magenta background. Match Image 2’s coarse 160 × 90 virtual pixel grid, with the character about 54–59 blocks tall and the head about 17–19 blocks wide. Every virtual pixel is a crisp square block, with no sub-pixel lines, blur, anti-aliasing, magenta halo, ground shadow, text or labels. Keep each frame inside its own slot with a clean magenta gap, so nothing touches the next frame.

Image 2 color-codes the limbs: bright silver is the character’s right arm, right leg and torso, deep slate is the left arm and left leg, and mid gray is the head and waist. Follow each frame’s left-right swap and stride exactly. The camera is a 2:1 isometric view facing southeast (three-quarter front right).

Keep the identity, hair volume, goggles and palette identical in all four frames, but let the head, neck and shoulders move together with the mannequin’s gentle walk bob. Keep the same jewel-eye face, with no mouth line or heavy eyebrows.
```

### Turn 3

```text
Continue the pixel-art character from Image 1 onto the four opposite-stride mannequin poses in Image 2 (frames 5 to 8).

Keep the same 160 × 90 virtual pixel grid and block size, and the exact palette, hairstyle, outfit details, outline color and face from Image 1. Follow Image 2’s opposite-leg and opposite-arm poses pixel for pixel, with bright silver as the right limbs and deep slate as the left limbs. Output a 16:9 strip on a flat, solid #FF00FF magenta background with clean magenta gaps between the four frames, and no blur, anti-aliasing, ground shadow or labels.
```

## Source

[@Cayden970207 on X (article in Chinese)](https://x.com/Cayden970207/status/2131992017899303320) · [Author’s templates and mannequins](https://github.com/cayden970207/nb3-pixel-character-craft)
