# Máscaras de color elegidas con cajas y puntos

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Una foto de una mesa de desayuno junto a su mapa de segmentación: seis objetos en colores planos sobre negro, tres elegidos con cajas y tres con puntos.](preview.webp)

*Una foto de una mesa de desayuno junto a su mapa de segmentación: seis objetos en colores planos sobre negro, tres elegidos con cajas y tres con puntos. [Guía de Google AI Studio](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)*

## Flujo de trabajo

Foto y coordenadas → Segmentar los objetos marcados → Máscara de colores planos

*Imagen a imagen*

## Cómo probarlo

1. Sube tu foto y cambia las coordenadas. Los valores van de 0 a 1000; una caja es [ymin, xmin, ymax, xmax] y un punto es [y, x]. Las coordenadas de abajo solo sirven para la foto de desayuno de la guía.
2. Da a cada objeto su propio color hexadecimal y deja la última entrada del fondo en #000000.
3. Comprueba que cada máscara cubra solo el objeto marcado y tenga bordes nítidos sin sombreado.

## Prompt en inglés

*Prompt original de la guía “Promptable Visual Perception with Nano Banana 3” de Google AI Studio.*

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

## Fuentes

[Guía de Google AI Studio](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
