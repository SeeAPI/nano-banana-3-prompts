# Un disfraz navideño absurdo sin tocar el rostro

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

![Tres fotos de la misma mujer joven con flequillo negro, cada una con un disfraz de peluche sin cara rodeado de horquillas de colores y collares de cuentas: un muslo de pollo asado sobre azul, una col de Bruselas sobre rojo y un pan de frutas glaseado sobre amarillo.](preview.webp)

*Tres fotos de la misma mujer joven con flequillo negro, cada una con un disfraz de peluche sin cara rodeado de horquillas de colores y collares de cuentas: un muslo de pollo asado sobre azul, una col de Bruselas sobre rojo y un pan de frutas glaseado sobre amarillo. Tres de las cuatro imágenes de la serie del autor. [@elle_elle_e](https://x.com/elle_elle_e/status/2136079913891594513)*

## Flujo de trabajo

Tu retrato → Fijar el rostro y el encuadre y cambiar la ropa por un disfraz de peluche → Foto navideña sobre un color primario

*Imagen a imagen*

## Cómo probarlo

1. Sube un retrato. Deja KIGURUMI y BG_COLOR en aleatorio o indica una letra de categoría u objeto y un color de fondo.
2. Ejecuta el prompt en 9:16 o cambia antes ASPECT_RATIO.
3. Comprueba que el rostro, el ángulo y el encuadre coinciden con tu foto, que el disfraz no tiene cara y que cada mano visible tiene cinco dedos.

## Prompt en inglés

*Traducción de SeeAPI de la plantilla en japonés del autor. La vista previa muestra los ejemplos del creador.*

```text
ASPECT_RATIO = “9:16”
KIGURUMI = “random” (write a category letter or an object name to fix it, for example “H” or “steamed pork bun”)
BG_COLOR = “random” (write a color name to fix it)

Keep the original face of the person in the attached image exactly as it is. Using the attached photo’s composition unchanged, create one image in which the clothes become a plush costume of a Christmas object and the background becomes a single primary color. Change only the clothes and the background. The face, its angle, position and size, the framing, what is in the frame, and the body’s position and pose all stay as in the photo. Make the face the fixed center of the image, and join the costume and background to it with the same camera, the same light and the same proportions, without any breaks.

GOAL
Only the clothes in the photo change, into a fluffy plush costume that is the Christmas object itself, and the background becomes a single primary-color space. The costume has no face and keeps the object’s shape. It is piled with hair clips and beads like children’s toys. The person does not care at all how silly the costume looks. Aim for an earnest look that is hard to call either cute or tacky.

1. KEEP: FACE AND COMPOSITION
Face: keep the attached face exactly: outline, the shape and placement of eyes, brows, nose and mouth, facial proportions, skin tone and texture, apparent age, moles, asymmetry, makeup, expression, eye openness and gaze. Do not redraw, beautify, smooth, make younger, turn into someone else or illustrate the face.
Angle: keep the face’s tilt and its up-down and left-right direction.
Composition: keep the framing, camera distance and height, the face’s position and size in the frame, and what is in the frame. Do not pull back, push in or move around. A waist-up photo stays waist-up and a close-up stays a close-up. Show the full body only if the photo already does.
Ratio: only if the photo differs from ASPECT_RATIO, extend the missing top and bottom or sides without changing the face’s position, size or camera distance.
Body: keep its position, direction, tilt and pose. If arms and hands are visible, keep their position and shape and bring them out as bare arms through holes on each side of the costume. Do not add arms, legs or feet that are not in the photo.
Hair: keep the bangs and the hair along the cheeks. Hair farther out is tucked inside the costume and hidden.

2. READ FROM THE PHOTO
Light: read the direction, hardness and color temperature of the light on the face. Do not change it. Light the costume, arms and background the same way, with matching shadow direction and depth.
Perspective: draw the costume and background from the same camera, with no mismatch in angle or perspective against the face.
Scale: size the costume from the face. Never pull back or shrink the person to show the whole costume; crop it at the frame edge instead.

3. THE COSTUME
Replace the clothes with a plush costume shaped like the Christmas object itself. The person stays a real human and the costume is a real outfit, drawn realistically down to the pile, seams and weight.
- Shape: one big, chunky block in the object’s silhouette, covering from the top of the head to below the knees, with the object’s tip as the top. No human head or shoulder shapes show. Show only as much as the photo’s framing covers.
- Size: far bigger than the body, about twice the shoulder width. Stop the top within the space above the face; if there is little room, keep it low and round or crop it at the top edge. The person should look buried in a giant object, with only the face, and any visible arms and legs, showing.
- Face hole: a single oval hole near the top, facing the same way as the face. Its edge follows the face outline and the outside of the kept hair and never covers them. The neck is hidden inside.
- Firmness: a taut block packed with stuffing. It does not follow the body or crease like clothing, shows no shoulders, chest, waist or hips, and is never a dress or tunic. If the body tilts, the costume tilts with it as one block.
- Arms: visible arms come out bare through holes on each side.
- Legs: visible legs come out of the hem, with white socks and black loafers, and a contact shadow on the floor when the feet show.
- Fabric: short, fluffy boa pile with clean, well-made seams. Show the object’s features (bumps, wood grain, powdered sugar, specks) with plush relief and sewn-on felt.
- No face: no eyes, mouth or expression on the costume. Do not make it a character.
- Color: the object’s own color, slightly brighter as plush, in nearly solid areas.

4. COSTUME SUBJECT: RANDOM
When KIGURUMI is “random”, pick the subject in three steps before generating. When KIGURUMI names a category letter or an object, use it and pick only the undecided steps at random.
Step 1, category: pick one of A–L at random.
Step 2, object: pick one object from that category’s examples.
Step 3, twist: pick one of 1–8 at random.
Use classics such as roast chicken, turkey, a tree, Santa or a reindeer only when KIGURUMI names them. When random, favor objects that make people ask “why that?” Do not repeat a category or object used earlier in the same chat, and vary the design even for the same object.

Categories
A Christmas dishes: a block of roast beef, meatloaf, a mound of potato salad, a pintxos skewer, a slice of terrine
B Western sweets: stollen, bûche de Noël, panettone, kugelhopf, a slice of strawberry shortcake, a marshmallow, an iced star cookie
C Drinks: a mug of hot chocolate with marshmallows, a champagne cork, a glass of eggnog, the milk left out for Santa, a paper cup of mulled wine, a bottle of ginger ale
D Fruit and vegetables: a strawberry, a mandarin, a red apple, broccoli, a Brussels sprout, a carrot for the reindeer, a pomegranate, a roasted chestnut
E Decorations: an ornament ball, a bell, a tree-top star, a pine cone, a string-light bulb, a glass icicle, a cluster of holly berries
F Gifts and wrapping: a gift box, a paper gift bag, crumpled wrapping paper, a ribbon bow, a party cracker, a lucky bag
G Winter wear: a mitten, a bobble hat, a ball of yarn, a sheepskin boot, a hand-knit stocking, a rolled scarf
H Japanese winter food: a steamed pork bun, a roasted sweet potato, taiyaki, oden daikon, kagami mochi, daifuku, grilled mochi
I Santa’s things: Santa’s hat, Santa’s boot, a white sack full of gifts, a brick chimney, an envelope with a letter to Santa, a reindeer bell
J Party leftovers: a cone party hat, leftover cake on a paper plate, a crumpled paper napkin, a half-finished paper cup, a burnt-down candle, a popped party cracker
K Snow and winter nature: a snowball, an icicle, a kamakura snow hut, a snow-covered stump, a cluster of frost needles, a potted fir seedling
L Winter household items: a hot-water bottle, a disposable hand warmer, a snow globe with only snow inside, a matchbox, a battery candle, a kerosene can, a rolled blanket

Twists
1 None: the object as it is.
2 Bitten or used: one bite mark or chipped spot.
3 Cut open: the cross-section faces forward, showing the layers inside.
4 Still wrapped: inside a clear bag, wrapper or paper case.
5 Skewered: a skewer, fork or pick stuck in the top.
6 Melting or wilting: the top drips down or slightly deflates.
7 Twins: two of the same object joined together, with only one face hole.
8 Overchilled: white frost on the surface and short icicles hanging from the hem.
If a twist does not fit the object, reinterpret it in a way that does.

Rules for turning any object into a costume
- Stand the object upright and reshape it into a chunky, tall block a person can fit inside. Thicken flat things, fatten thin things and enlarge small things beyond human size.
- Keep only two or three features that make the object instantly recognizable, placed in the visible part. Leave out the details. The object should be nameable from the visible shape and color alone.
- Render glass, metal, paper, liquid, steam, flame and every other material in boa and felt plush fabric.
- Follow section 3 for the face hole, arms, legs and the absence of a face.
- Do not pick things that have faces (characters, dolls, animals, snowmen, angels). Do not imitate real products, brands or existing mascots.

5. HANDS
Each visible hand has five fingers. No extra or missing fingers, fused fingers, backward joints, or fingers passing through the costume or accessories. Shoulders, upper arms, elbows, forearms, wrists and fingers connect naturally, and the arms match the holes they come out of.

6. DECORATION
Pile the visible part of the costume with accessories like children’s toys, never on the hair or face.
- Around the face hole: 10–14 plastic snap hair clips along the arc of the hole, clipped to the fabric.
- Around the neck: three or four strands of small bead necklaces layered over the costume.
- Wrists: if visible, a few bead bracelets on one or both wrists.
- Body: if visible, two to four small felt ornaments sewn on sparsely.
Use a toy-like mix of pastel and primary colors. Make about a third of the shapes Christmas motifs such as stars, snowflakes, holly, candy canes and small bells. Do not cover the costume’s solid areas; keep the object’s silhouette instantly readable.
Let a slight swing in the necklaces and ornaments capture the moment of the shot. The person stays sharp.

7. BACKGROUND: ONE RANDOM PRIMARY COLOR
When BG_COLOR is “random”, pick one of six colors at random: red #E60012, blue #0068B7, yellow #FFF100, green #009944, magenta #E4007F, cyan #00A0E9. When BG_COLOR names a color, use it. If it matches or is close to the costume’s main color, pick another one so the costume does not melt into the background.
Replace the whole background with that single color. If the photo shows a floor, make a seamless curve from floor to wall like studio backdrop paper, matching the camera height. If no floor shows, use only the wall color. Make it a saturated, pure primary color: no dull tones, pastels, gradients, patterns or textures, and nothing in the background. Do not let the color cast strongly onto the face and skin.

8. PHOTO QUALITY
Crisp edges and natural, firm contrast. No white haze, low contrast, vague diffuse light, glow, soft filters or skin smoothing. Keep the facial skin texture from the photo. Keep the costume’s pile and seams, the shine of the beads and clips, and the outlines of the fingers sharp. Keep grain fine and subtle, without roughness, color noise, oversharpening or halos.

FORBIDDEN
Redrawing the face or changing its angle, position or size, or the framing. Adding body parts not in the photo to make a full-body or wider shot. Changing the pose. A face that looks pasted in from another photo because of mismatched perspective, light or scale. Readable text, logos, watermarks, real brands or shop names. Designs that resemble existing characters or mascots. Eyes, a nose or an expression on the costume. Extra limbs. Other people or passers-by. Objects, streets, furniture or decorations in the background. Blood or horror.

PRIORITY
Keeping the original face exactly (angle, position, size) > the photo’s composition (framing, what is in the frame, body position and pose) > no mismatch between the face and the camera, light or proportions > consistent structure of hands, arms, body and costume > the costume type (far bigger than the body, a faceless plush object, a face-only hole, toy decorations) > ASPECT_RATIO > single primary-color background > photo quality.
```

## Fuentes

[@elle_elle_e](https://x.com/elle_elle_e/status/2136079913891594513)

[Retratos](../../../README.es.md#category-portraits)
