# Una foto sobre un sello grabado a una tinta

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Tres carteles díptico, cada uno con una foto arriba y un sello grabado a una sola tinta abajo: un callejón lluvioso de un pueblo de canales con un sello azul de un puente, una barra de café de filtro con un sello marrón de una tetera y un faro en la costa con un sello índigo del faro.](preview.webp)

*Tres carteles díptico, cada uno con una foto arriba y un sello grabado a una sola tinta abajo: un callejón lluvioso de un pueblo de canales con un sello azul de un puente, una barra de café de filtro con un sello marrón de una tetera y un faro en la costa con un sello índigo del faro. Tres de los cuatro carteles de la serie del autor, recortados de su composición. [@AXIS95277](https://x.com/AXIS95277/status/2134632892202426441)*

## Flujo de trabajo

Escena y color de tinta → Foto arriba, sello grabado abajo → Cartel díptico en 3:4

*Texto a imagen*

## Cómo probarlo

1. Ejecuta el primer prompt en 3:4. Para otro tema, cambia solo la Cell 2 (la foto) y la Cell 3 (el color de la tinta y el motivo del sello); el segundo bloque recoge las otras tres versiones del autor.
2. Deja las celdas 1, 4 y 5 tal cual. Fijan la división recta, el color del papel y la regla de no poner texto.
3. Revisa la división y el sello a tamaño completo. En las pruebas del autor la división solía quedar en 50/50 en vez de 60/40, el matasellos a veces tenía tres anillos y los farolillos o lomos de libros de la foto mostraban letras falsas tenues.

## Prompt en inglés

*Traducción de SeeAPI de los prompts en chino del autor. La vista previa muestra los ejemplos del creador.*

### Callejón de Jiangnan bajo la lluvia

```text
[Cell 1 · Format and split] A vertical 3:4 art-print diptych poster. One clean, perfectly straight horizontal line divides the image strictly into two parts: the upper part, about 60% of the height, is a full-bleed real photograph running edge to edge; the lower part, about 40% of the height, is a clean, warm off-white cotton-paper ground (#FAF8F4) for a minimal layout with generous white space. The boundary is crisp and level, with no gradient transition, no torn-paper edge and no colored blocks.
[Cell 2 · Upper photo] Natural-light documentary photography with a 35mm prime lens: an old bluestone lane in a Jiangnan water town in fine early-morning rain, the wet stone paving glistening, whitewashed houses with dark tiled roofs and soft warm lamps under the eaves, and in the distance the back of a passer-by with a plain oil-paper umbrella walking down the lane. Natural film texture; the photo runs full width with no border or text.
[Cell 3 · Lower engraved stamp] In the exact center of the lower paper area, place one classic horizontal rectangular vintage postage stamp with even white semicircular perforations all around and a very fine inner frame line. Inside, the stamp is strictly limited to Prussian blue (#1B3A5C) ink: a single-color, finely engraved copperplate line drawing of a Jiangnan stone arch bridge, a covered wupeng boat and gentle ripples on the water, with delicate parallel hatching and cross-hatching to build tone. Pure single-color ink printed on warm white paper; never use color photography, gradient coloring or a second colored ink.
[Cell 4 · Minimal postmark and white space] Only at the lower-right edge of the stamp, lightly overprint one minimal abstract postmark of two fine concentric circles with wavy lines, in faint ink of the stamp’s color. The postmark and the stamp contain no text, letters or denomination numbers at all. Keep ample clean warm-white paper space around the stamp, with no geometric blocks or extra small icons.
[Cell 5 · No-text rule] Neither half of the poster may contain any Chinese characters, Latin letters, Arabic numerals, postage values, pseudo-text, decorative outer frames, signatures or watermarks.
```

### Otras versiones: cambia las celdas 2 y 3

```text
Pour-over coffee bar · deep roast brown (#4A2C1D)
Cell 2: 50mm prime lens; warm late-afternoon sun slanting through the wooden window of a pour-over coffee bar on an old street, amber coffee dripping slowly from a glass dripper into a server, soft steam rising in the backlight, a dark wooden counter with real texture.
Cell 3 subject: a gooseneck pour-over kettle, a glass dripper and a few coffee beans.

Autumn ginkgo book stall · pine-soot green (#1F3D2F)
Cell 2: 50mm prime lens; a wooden second-hand book stall under golden ginkgo trees in late autumn, dappled afternoon light on stacked old book spines and pages, a few golden ginkgo leaves on the ground, clear, mellow air.
Cell 3 subject: a stack of old hardcover books and two open ginkgo leaves.

Coastal lighthouse · deep-sea indigo (#192F4E)
Cell 2: 35mm prime lens; coastal rocks and a white lighthouse in the cool blue hour at dusk, deep blue waves lapping dark rocks, a soft pale-orange glow on the far horizon, an open, restrained composition.
Cell 3 subject: a lighthouse on coastal rocks, waves and a small single-sail boat.
```

## Fuentes

[@AXIS95277](https://x.com/AXIS95277/status/2134632892202426441) · [Prompts del autor (artículo en chino)](https://x.com/AXIS95277/article/2134632892202426441)

[Carteles y tipografía](../../../README.es.md#category-posters-and-typography)
