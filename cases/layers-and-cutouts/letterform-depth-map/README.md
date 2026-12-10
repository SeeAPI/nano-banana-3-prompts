# A word sculpted into a canyon

![Letter-shaped cliffs in the creator’s final landscape.](preview.webp)

*Letter-shaped cliffs in the creator’s final landscape. [Example by @fofrAI on X](https://x.com/fofrAI/status/2130455749734363175).*

## Workflow

Floating letters → Inverted depth map → Canyon landscape

*Text to Image → Image to Image*

## How to try it

1. Choose a short word with an identifiable silhouette. Keep the depth-map and landscape steps in the same conversation.
2. Run the prompts below in order.
3. Trace the valleys against the lettering in the first frame to see which contours survived.

## Prompt

*SeeAPI adaptation. The preview shows the creator’s original example.*

### Turn 1

```text
Make a wide image of the word “[word]” as thick freestanding letters, viewed slightly from above. Vary their distance from the camera so their silhouettes overlap only at the edges.
```

### Turn 2

```text
Turn this view into a grayscale depth map, then invert its near and far values. Use that inverted image as a terrain guide for a sunlit canyon. Let the letter edges become cliffs and gullies. Keep the camera aligned with the original view and make every visible surface rock, scrub or sand.
```

## Source

[@fofrAI on X](https://x.com/fofrAI/status/2130455749734363175)
