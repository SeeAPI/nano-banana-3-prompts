# Un cartel SVG de una ciudad que se hace de noche al pasar el ratón

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Un horizonte urbano en ilustración plana dividido por la mitad: a la izquierda, torres bajo un sol radiante y nubes color melocotón sobre un puerto azul; a la derecha, el mismo horizonte de noche con luna creciente, estrellas, constelaciones punteadas y ventanas iluminadas reflejadas en el agua, con un puntero del ratón en la unión.](preview.webp)

*Un horizonte urbano en ilustración plana dividido por la mitad: a la izquierda, torres bajo un sol radiante y nubes color melocotón sobre un puerto azul; a la derecha, el mismo horizonte de noche con luna creciente, estrellas, constelaciones punteadas y ventanas iluminadas reflejadas en el agua, con un puntero del ratón en la unión. La imagen de presentación del autor coloca lado a lado el estado de día del SVG y el estado al pasar el ratón. [@LyalinDotCom](https://x.com/LyalinDotCom/status/2137216169706660310)*

## Flujo de trabajo

Petición de cartel en una frase → Generar código vectorial por capas con un estado hover en CSS → SVG interactivo y una vista previa en PNG

*Texto a imagen*

## Cómo probarlo

1. Instala la CLI gemini-api (v0.8.0 o posterior) y configura una clave de la API de Gemini de nivel de pago. Puedes cambiar la escena y el efecto entre las comillas.
2. Ejecútalo con `--task svg_layering` y `--thinking-level high`. Tarda unos 2–4 minutos y genera un SVG y una vista previa en PNG.
3. Abre el SVG en un navegador y pasa el ratón por encima para comprobar que cambia con suavidad y vuelve al retirar el puntero, y que el archivo no tiene etiquetas script ni mapas de bits incrustados.

## Prompt en inglés

*Comando original de Dmitry Lyalin (@LyalinDotCom), tomado de su artículo en X.*

```text
gemini-api image \
  "Make a pure-vector interactive SVG poster of a sunlit city skyline. Using only CSS :hover and no JavaScript, hovering smoothly shifts the sky to night, swaps sun for moon, reveals stars, and lights up building windows." \
  --task svg_layering \
  --thinking-level high \
  --aspect-ratio 3:4 \
  --image-size 2K \
  --out ./skyline-poster.svg
```

## Fuentes

[@LyalinDotCom](https://x.com/LyalinDotCom/status/2137216169706660310)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
