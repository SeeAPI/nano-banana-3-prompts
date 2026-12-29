# Un faro con parallax de cinco capas a partir de un solo prompt

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![A la izquierda, solo la capa 1: un atardecer violeta y estrellado sobre un mar en calma; a la derecha, las cinco capas superpuestas, con un faro en lo alto de un acantilado proyectando su haz, farallones entre la niebla, un velero sobre olas turquesa y ramas de pino que enmarcan el primer plano.](preview.webp)

*A la izquierda, solo la capa 1: un atardecer violeta y estrellado sobre un mar en calma; a la derecha, las cinco capas superpuestas, con un faro en lo alto de un acantilado proyectando su haz, farallones entre la niebla, un velero sobre olas turquesa y ramas de pino que enmarcan el primer plano. Fotogramas del vídeo en el que el autor muestra las capas sin modificar; las etiquetas bajo cada fotograma forman parte del vídeo. [@LyalinDotCom](https://x.com/LyalinDotCom/status/2137702605379850442)*

## Flujo de trabajo

Una descripción de la escena → Generar cinco capas de atrás hacia delante con fondo transparente → Conjunto de PNG listo para parallax

*Texto a imagen*

## Cómo probarlo

1. Instala la CLI gemini-api y configura una clave de la API de Gemini del nivel de pago. Puedes cambiar la escena y las cinco capas entre comillas, enumeradas de atrás hacia delante.
2. Ejecuta el comando. Tarda algo más de un minuto y guarda cinco archivos numerados, de layer-1.png a layer-5.png.
3. Comprueba que las capas 2 a 5 tienen fondo transparente y que cada capa está pintada también detrás de sus bordes visibles; después apílalas en orden y desplázalas a distintas velocidades para ver que no se abren huecos.

## Prompt en inglés

*Comando original de Dmitry Lyalin (@LyalinDotCom), tomado de su artículo en X.*

```text
gemini-api image 'Make a 5-layer parallax diorama of a coastal lighthouse at twilight as 5 separate PNGs, back to front: full starry sunset sky, distant foggy sea stacks, rocky cliff with glowing lighthouse, small sailboat on rolling waves, and foreground pine branches. Keep layers 2–5 transparent.' \
  --background transparent \
  --image-size 1K \
  --aspect-ratio 16:9 \
  --output-mime-type image/png \
  --thinking-level high \
  --out ./layer.png
```

## Fuentes

[@LyalinDotCom](https://x.com/LyalinDotCom/status/2137702605379850442)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
