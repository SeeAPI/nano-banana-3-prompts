# Una foto de producto separada en mesa, tarro, etiqueta y accesorios

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Una foto de un tarro ámbar de crema de manos sobre un escritorio de madera, junto a las cuatro partes separadas: el escritorio vacío, los objetos del fondo, el tarro sin etiqueta y la etiqueta sola.](preview.webp)

*Una foto de un tarro ámbar de crema de manos sobre un escritorio de madera, junto a las cuatro partes separadas: el escritorio vacío, los objetos del fondo, el tarro sin etiqueta y la etiqueta sola. Las zonas transparentes se muestran como un tablero de ajedrez. [@uyui_ai](https://x.com/uyui_ai/status/2131974032891539726)*

## Flujo de trabajo

Foto de producto → Separación por partes → Fondo más producto, etiqueta y accesorios transparentes

*Imagen a imagen*

## Cómo probarlo

1. Sube una foto de producto y sustituye `[PRODUCT]` y `[LABEL]` por lo que aparece en ella.
2. Ejecuta el prompt a través de la API con salida PNG y la opción de fondo transparente activada. El autor no lo ha probado en la app de Gemini.
3. Compara la mesa rellenada y el cristal bajo la etiqueta con la foto original. Esas zonas son inventadas, así que no te fíes de ellas para el envase ni para la lista de ingredientes.

## Prompt en inglés

*Traducción de SeeAPI de la petición en japonés, lista para pegar, que aparece en el artículo del autor. El autor solo probó una vez una versión más corta a través de la API. La vista previa muestra el ejemplo del creador.*

```text
Split this photo into separate images, one for each part.
Parts: background / [PRODUCT] / [LABEL] / everything else
Make the area around every part except the background transparent.
Where something is hidden behind an object, fill it in so it continues naturally.
```

## Fuentes

[@uyui_ai](https://x.com/uyui_ai/status/2131974032891539726) · [Artículo del autor (en japonés)](https://note.com/uyui_ai/n/n2d8db52c4c63)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
