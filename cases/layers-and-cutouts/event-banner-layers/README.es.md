# Un banner de evento separado en fondo, personas y texto

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Un banner de un curso en japonés con una mujer que sostiene un móvil y un pequeño robot, junto a las tres capas en que se separó: fondo, figuras y texto.](preview.webp)

*Un banner de un curso en japonés con una mujer que sostiene un móvil y un pequeño robot, junto a las tres capas en que se separó: fondo, figuras y texto. Imágenes del artículo en japonés del autor. [@ynakayu](https://x.com/ynakayu/status/2131537332662939742)*

## Flujo de trabajo

Datos del evento → Cuatro opciones de banner → Capas de fondo, figuras y texto

*Texto a imagen → Imagen a imagen*

## Cómo probarlo

1. En el Paso 1, rellena el evento, la fecha, el ponente y el idioma del texto. Escribe el número de variantes en el prompt, porque la app no tiene un ajuste de cantidad.
2. Elige un banner y ejecuta el Paso 2 en el mismo chat. El autor lo hizo con el plan gratuito de la app de Gemini.
3. Lee cada línea de texto, porque el modelo añadió frases que no se pidieron. Comprueba que el fondo está completo detrás de las figuras.

## Prompt en inglés

*Traducción de SeeAPI de las peticiones en japonés del artículo del autor, con los datos del evento convertidos en marcadores. La vista previa muestra el ejemplo del creador.*

### Paso 1

```text
An announcement image for [EVENT, e.g. a beginner's introductory course on generative AI]. [DATE AND TIME], online. Include an illustration of [PRESENTER, e.g. the female instructor] and a small robot. Write the text in [LANGUAGE]. Landscape 16:9. Make 4 variations.
```

### Paso 2

```text
Split this image into 3 layers: the background, the person and the robot, and the text.
```

## Fuentes

[@ynakayu](https://x.com/ynakayu/status/2131537332662939742) · [Artículo del autor (en japonés)](https://note.com/findujp/n/n9028809dda0a)

[Capas y recortes](../../../README.es.md#category-layers-and-cutouts)
