# Una palabra esculpida en un cañón

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Acantilados con forma de letras en el paisaje final del autor.](preview.webp)

*Acantilados con forma de letras en el paisaje final del autor. [@fofrAI](https://x.com/fofrAI/status/2130455749734363175)*

## Flujo de trabajo

Letras en relieve → Mapa de profundidad invertido → Paisaje de cañón

*Texto a imagen → Imagen a imagen*

## Cómo probarlo

1. Elige una palabra corta de silueta reconocible. Ejecuta los dos prompts en orden dentro de la misma conversación.
2. Sigue los valles del paisaje y compáralos con las letras originales para ver qué contornos se conservaron.

## Prompt en inglés

*Prompt adaptado por SeeAPI a partir del trabajo del creador. La vista previa muestra el ejemplo del creador.*

### Paso 1

```text
Make a wide image of the word “[word]” as thick freestanding letters, viewed slightly from above. Vary their distance from the camera so their silhouettes overlap only at the edges.
```

### Paso 2

```text
Turn this view into a grayscale depth map, then invert its near and far values. Use that inverted image as a terrain guide for a sunlit canyon. Let the letter edges become cliffs and gullies. Keep the camera aligned with the original view and make every visible surface rock, scrub or sand.
```

## Fuentes

[@fofrAI](https://x.com/fofrAI/status/2130455749734363175)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
