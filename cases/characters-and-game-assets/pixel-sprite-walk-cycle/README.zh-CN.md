# 从风格母版做出像素角色行走动画

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![作者的流程图：东京少女母版被改成赛博朋克黑客少女，再套上四个灰色行走白模，最后得到八帧行走动画。](preview.webp)

*作者的流程图：东京少女母版被改成赛博朋克黑客少女，再套上四个灰色行走白模，最后得到八帧行走动画。 [@Cayden970207](https://x.com/Cayden970207/status/2131992017899303320)*

## 工作流

风格母版 → 改人设，再套行走白模 → 八帧行走动画

*图生图*

## 操作步骤

1. 从作者的仓库下载 `studio_64` 的母版卡 `jp_urban_nb3_card.png`，以及同一方向的行走白模卡，例如 `ref2_walk_SE_h0.png` 和 `ref2_walk_SE_h1.png`。把第 1 轮里描述角色的段落改成你的设计。
2. 第 1 轮上传母版卡，按 1:1 运行；第 2 轮把第 1 轮的结果作为 Image 1、`h0` 卡作为 Image 2，按 16:9 运行；第 3 轮上传第 2 轮的结果和 `h1` 卡，按 16:9 运行。
3. 把八帧排在一起，或用作者的提取脚本切帧，检查头部是否保持水平、左右腿是否交替、有没有残留的品红边。

## 英文提示词

*SeeAPI 根据作者的模板 A1、B 和 C 改写，并填入了作者示例中的角色。预览展示创作者的示例。*

### 第 1 轮

```text
Redesign the pixel-art character in Image 1 as a new original character. Keep Image 1’s pixel craft exactly: the same virtual pixel block size, head-to-body ratio, closed 1px dark colored outline, four-tone shading and eye style, and the same standing angle and compact silhouette.

New character: a cyberpunk hacker girl with a dark indigo bob, glowing goggles pushed up on her head, a black cropped tech jacket, a dark pleated skirt, holographic wristbands and black combat boots. Use electric cyan (#00F0FF) and amber orange (#FF8C24) for the neon accents, keep the outfit to three or four signature colors, and avoid magenta and pink so the character separates cleanly from the background.

Face: expressive 2 × 3 jewel eyes with a dark top lash, a colored iris and a 1px white catchlight, framed by side locks. No mouth line and no heavy eyebrows.

Place the character on a flat, solid #FF00FF magenta background. Keep every pixel a crisp square block, with no ground shadow, anti-aliasing, blur, text or labels.
```

### 第 2 轮

```text
Dress the four grayscale mannequin poses in Image 2 as the exact character from Image 1. Keep every pixel block position, limb angle, foot placement and body silhouette from Image 2.

Output a 16:9 horizontal strip of four frames on a flat, solid #FF00FF magenta background. Match Image 2’s coarse 160 × 90 virtual pixel grid, with the character about 54–59 blocks tall and the head about 17–19 blocks wide. Every virtual pixel is a crisp square block, with no sub-pixel lines, blur, anti-aliasing, magenta halo, ground shadow, text or labels. Keep each frame inside its own slot with a clean magenta gap, so nothing touches the next frame.

Image 2 color-codes the limbs: bright silver is the character’s right arm, right leg and torso, deep slate is the left arm and left leg, and mid gray is the head and waist. Follow each frame’s left-right swap and stride exactly. The camera is a 2:1 isometric view facing southeast (three-quarter front right).

Keep the identity, hair volume, goggles and palette identical in all four frames, but let the head, neck and shoulders move together with the mannequin’s gentle walk bob. Keep the same jewel-eye face, with no mouth line or heavy eyebrows.
```

### 第 3 轮

```text
Continue the pixel-art character from Image 1 onto the four opposite-stride mannequin poses in Image 2 (frames 5 to 8).

Keep the same 160 × 90 virtual pixel grid and block size, and the exact palette, hairstyle, outfit details, outline color and face from Image 1. Follow Image 2’s opposite-leg and opposite-arm poses pixel for pixel, with bright silver as the right limbs and deep slate as the left limbs. Output a 16:9 strip on a flat, solid #FF00FF magenta background with clean magenta gaps between the four frames, and no blur, anti-aliasing, ground shadow or labels.
```

## 来源

[@Cayden970207（中文长文）](https://x.com/Cayden970207/status/2131992017899303320) · [作者的模板和白模](https://github.com/cayden970207/nb3-pixel-character-craft)

[角色与游戏素材](../../../README.zh-CN.md#category-characters-and-game-assets)
