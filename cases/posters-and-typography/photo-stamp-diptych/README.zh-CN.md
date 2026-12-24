# 上实拍、下单色铜版邮票的双联海报

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [Español](README.es.md)

![三张双联海报，上半是照片，下半是一枚单色铜版邮票：下雨的水乡小巷配蓝色石桥邮票，手冲咖啡吧台配棕色手冲壶邮票，海岸灯塔配靛蓝灯塔邮票。](preview.webp)

*三张双联海报，上半是照片，下半是一枚单色铜版邮票：下雨的水乡小巷配蓝色石桥邮票，手冲咖啡吧台配棕色手冲壶邮票，海岸灯塔配靛蓝灯塔邮票。作者的系列共有四张，这里展示其中三张，从作者的排版图中裁出。 [@AXIS95277](https://x.com/AXIS95277/status/2134632892202426441)*

## 工作流

场景和墨色 → 上方实拍、下方铜版邮票 → 3:4 双联海报

*文生图*

## 操作步骤

1. 画幅设为 3:4 运行第一段提示词。换主题时只改 Cell 2（照片场景）和 Cell 3（墨色和邮票图案）；第二段列出了作者的另外三个版本。
2. Cell 1、Cell 4、Cell 5 保持不动，它们固定了平直的分割线、纸色和禁止文字的规则。
3. 放大检查分割线和邮票。作者实测时分割比例常常变成 50/50 而不是 60/40，邮戳有时画成三圈，照片里的灯笼或书脊上还会出现模糊的假文字。

## 英文提示词

*SeeAPI 将作者的中文提示词译成英文。预览展示创作者的示例。*

### 江南雨巷

```text
[Cell 1 · Format and split] A vertical 3:4 art-print diptych poster. One clean, perfectly straight horizontal line divides the image strictly into two parts: the upper part, about 60% of the height, is a full-bleed real photograph running edge to edge; the lower part, about 40% of the height, is a clean, warm off-white cotton-paper ground (#FAF8F4) for a minimal layout with generous white space. The boundary is crisp and level, with no gradient transition, no torn-paper edge and no colored blocks.
[Cell 2 · Upper photo] Natural-light documentary photography with a 35mm prime lens: an old bluestone lane in a Jiangnan water town in fine early-morning rain, the wet stone paving glistening, whitewashed houses with dark tiled roofs and soft warm lamps under the eaves, and in the distance the back of a passer-by with a plain oil-paper umbrella walking down the lane. Natural film texture; the photo runs full width with no border or text.
[Cell 3 · Lower engraved stamp] In the exact center of the lower paper area, place one classic horizontal rectangular vintage postage stamp with even white semicircular perforations all around and a very fine inner frame line. Inside, the stamp is strictly limited to Prussian blue (#1B3A5C) ink: a single-color, finely engraved copperplate line drawing of a Jiangnan stone arch bridge, a covered wupeng boat and gentle ripples on the water, with delicate parallel hatching and cross-hatching to build tone. Pure single-color ink printed on warm white paper; never use color photography, gradient coloring or a second colored ink.
[Cell 4 · Minimal postmark and white space] Only at the lower-right edge of the stamp, lightly overprint one minimal abstract postmark of two fine concentric circles with wavy lines, in faint ink of the stamp’s color. The postmark and the stamp contain no text, letters or denomination numbers at all. Keep ample clean warm-white paper space around the stamp, with no geometric blocks or extra small icons.
[Cell 5 · No-text rule] Neither half of the poster may contain any Chinese characters, Latin letters, Arabic numerals, postage values, pseudo-text, decorative outer frames, signatures or watermarks.
```

### 其他版本：替换 Cell 2 和 Cell 3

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

## 来源

[@AXIS95277](https://x.com/AXIS95277/status/2134632892202426441) · [作者的提示词（中文文章）](https://x.com/AXIS95277/article/2134632892202426441)

[海报与字体排版](../../../README.zh-CN.md#category-posters-and-typography)
