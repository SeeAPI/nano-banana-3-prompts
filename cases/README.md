# Case guide

## Repository layout

```text
README.md
cases/
  <category>/
    <case-name>/
      README.md
      preview.webp
```

Keep a case’s prompts, workflow, and source links in its own README. Store any additional inputs or output images beside it. Reuse the same preview in the home page table and the case page.

## Categories

| Category | Directory under `cases/` | What belongs here |
| --- | --- | --- |
| Portraits | `portraits/` | Photography centered on a sitter, including lighting, pose, and wardrobe edits |
| Posters & Typography | `posters-and-typography/` | Posters, lettering, and layout edits |
| Products & Branding | `products-and-branding/` | Product photography, packaging, and product views |
| Layers & Cutouts | `layers-and-cutouts/` | Layer separation, masks, and transparent assets |
| Characters & Game Assets | `characters-and-game-assets/` | Character consistency, sprite sheets, and game art |

Give each case one home based on its main result. Add the category to the README when its first case is ready.

## Home page gallery

Group cases by category. For an edit, show the input and output side by side. Link the preview and case title to the case page. In the Workflow cell, put the title on the first line, the generation mode on the second, and the steps on the third. Use Text to Image for text-only input, Image to Image for a reference image, and Text to Image → Image to Image when later turns edit the generated image.

| Preview | Workflow | Source |
| --- | --- | --- |
| Linked thumbnail or before-and-after pair | **Case title**<br><em>Generation mode</em><br>Input → Action → Result | Creator name linked to the original post. Add a direct prompt link when it appears in a reply. |

Copy the [case template](_template/README.md) into the category directory to start a new case.
