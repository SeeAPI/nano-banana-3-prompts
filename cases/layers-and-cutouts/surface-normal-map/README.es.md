# Un mapa de normales a partir de una foto

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Una foto callejera con dos carritos de la compra, su mapa de normales y un segundo mapa sin el carrito delantero.](preview.webp)

*Una foto callejera con dos carritos de la compra, su mapa de normales y un segundo mapa sin el carrito delantero. [Guía de Google AI Studio](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)*

## Flujo de trabajo

Foto → Orientación de cada píxel → Mapa de normales, con o sin el objeto que tapa la vista

*Imagen a imagen*

## Cómo probarlo

1. Sube una foto con superficies claras y ejecuta el primer prompt.
2. Para ver lo que hay detrás de un objeto en primer plano, añade la segunda frase al final del prompt e indica el objeto y las superficies que hay detrás.
3. Revisa los colores: las superficies orientadas a la cámara salen azul claro, las que miran hacia arriba verde claro y las que miran a la izquierda rojo rosado.

## Prompt en inglés

*Prompts originales de la guía “Promptable Visual Perception with Nano Banana 3” de Google AI Studio.*

### Mapa de normales

```text
Generate a camera-space 3D surface normal map aligned 1:1 with every pixel (+x right, +y up, +z toward viewer; R=(1-nx)/2*255, G=(1+ny)/2*255, B=(1+nz)/2*255): camera-facing (+Z) is light blue (128,128,255), left (-X) is pinkish red (255,128,128), right (+X) is teal (0,128,128), up (+Y) is light green (128,255,128), down (-Y) is purple (128,0,128), stripping away lighting, shadows, and textures.
```

### Opcional: quitar un objeto que tapa la vista

```text
Predict the surface normals as if the closest shopping cart in the foreground had completely disappeared (treat it as transparent), reconstructing the clean normals of the second cart, concrete bollard, brick edging, and flat sidewalk behind it.
```

## Fuentes

[Guía de Google AI Studio](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
