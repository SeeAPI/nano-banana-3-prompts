# Un ciclo de caminata en pixel art a partir de un sprite base

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![El proceso del creador: un sprite base de colegiala de Tokio rediseñado como hacker cyberpunk, cuatro maniquíes grises de caminata y los ocho fotogramas finales.](preview.webp)

*El proceso del creador: un sprite base de colegiala de Tokio rediseñado como hacker cyberpunk, cuatro maniquíes grises de caminata y los ocho fotogramas finales. Las anotaciones son del creador, en chino. [@Cayden970207](https://x.com/Cayden970207/status/2131992017899303320)*

## Flujo de trabajo

Sprite base → Rediseño y maniquíes de caminata → Ciclo de caminata de ocho fotogramas

*Imagen a imagen*

## Cómo probarlo

1. Descarga del repositorio del autor la tarjeta base `jp_urban_nb3_card.png` de `studio_64` y las tarjetas de maniquí de caminata de una misma dirección, como `ref2_walk_SE_h0.png` y `ref2_walk_SE_h1.png`. Reescribe el párrafo del personaje del paso 1 con tu diseño.
2. Paso 1: sube la tarjeta base y ejecuta en 1:1. Paso 2: sube el resultado del paso 1 como Image 1 y la tarjeta `h0` como Image 2, en 16:9. Paso 3: sube el resultado del paso 2 y la tarjeta `h1`, en 16:9.
3. Alinea los ocho fotogramas, o usa el script de extracción del autor, y comprueba que la cabeza se mantiene a la misma altura, que las piernas se alternan y que no queda borde magenta.

## Prompt en inglés

*Prompt adaptado por SeeAPI a partir de las plantillas A1, B y C del autor, con el personaje de su ejemplo. La vista previa muestra el ejemplo del creador.*

### Paso 1

```text
Redesign the pixel-art character in Image 1 as a new original character. Keep Image 1’s pixel craft exactly: the same virtual pixel block size, head-to-body ratio, closed 1px dark colored outline, four-tone shading and eye style, and the same standing angle and compact silhouette.

New character: a cyberpunk hacker girl with a dark indigo bob, glowing goggles pushed up on her head, a black cropped tech jacket, a dark pleated skirt, holographic wristbands and black combat boots. Use electric cyan (#00F0FF) and amber orange (#FF8C24) for the neon accents, keep the outfit to three or four signature colors, and avoid magenta and pink so the character separates cleanly from the background.

Face: expressive 2 × 3 jewel eyes with a dark top lash, a colored iris and a 1px white catchlight, framed by side locks. No mouth line and no heavy eyebrows.

Place the character on a flat, solid #FF00FF magenta background. Keep every pixel a crisp square block, with no ground shadow, anti-aliasing, blur, text or labels.
```

### Paso 2

```text
Dress the four grayscale mannequin poses in Image 2 as the exact character from Image 1. Keep every pixel block position, limb angle, foot placement and body silhouette from Image 2.

Output a 16:9 horizontal strip of four frames on a flat, solid #FF00FF magenta background. Match Image 2’s coarse 160 × 90 virtual pixel grid, with the character about 54–59 blocks tall and the head about 17–19 blocks wide. Every virtual pixel is a crisp square block, with no sub-pixel lines, blur, anti-aliasing, magenta halo, ground shadow, text or labels. Keep each frame inside its own slot with a clean magenta gap, so nothing touches the next frame.

Image 2 color-codes the limbs: bright silver is the character’s right arm, right leg and torso, deep slate is the left arm and left leg, and mid gray is the head and waist. Follow each frame’s left-right swap and stride exactly. The camera is a 2:1 isometric view facing southeast (three-quarter front right).

Keep the identity, hair volume, goggles and palette identical in all four frames, but let the head, neck and shoulders move together with the mannequin’s gentle walk bob. Keep the same jewel-eye face, with no mouth line or heavy eyebrows.
```

### Paso 3

```text
Continue the pixel-art character from Image 1 onto the four opposite-stride mannequin poses in Image 2 (frames 5 to 8).

Keep the same 160 × 90 virtual pixel grid and block size, and the exact palette, hairstyle, outfit details, outline color and face from Image 1. Follow Image 2’s opposite-leg and opposite-arm poses pixel for pixel, with bright silver as the right limbs and deep slate as the left limbs. Output a 16:9 strip on a flat, solid #FF00FF magenta background with clean magenta gaps between the four frames, and no blur, anti-aliasing, ground shadow or labels.
```

## Fuentes

[@Cayden970207 (artículo en chino)](https://x.com/Cayden970207/status/2131992017899303320) · [Plantillas y maniquíes del autor](https://github.com/cayden970207/nb3-pixel-character-craft)

[Personajes y recursos para videojuegos](../../../README.es.md#category-characters-and-game-assets)
