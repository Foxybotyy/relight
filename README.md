# Relight

Relight a single image in real time, with your cursor as the light.

Give it one render plus AI-generated **normal**, **depth** and **gloss** maps, and a WebGL shader relights the image per pixel:

- **Normal**: which way each surface faces, so it brightens toward the light
- **Depth**: what blocks the light, giving soft moving shadows (ray-marched through the depth map)
- **Gloss**: how sharp the highlight is, so polished metal shines and plastic stays satin

It's one self-contained `index.html` with no dependencies and no build step. Images stay in your browser and are never uploaded.

**Live:** https://foxybotyy.github.io/relight/

## Examples

- **Cave** (`examples/cave/`): a cave photo plus normal, depth and gloss maps made with Nano Banana 3. This one loads first on the live page.
- **Macro pad**: a procedural demo generated in the page. Its maps are exact, so it's a good reference for what clean maps look like.

## Use it

1. Open the live page, or serve this folder locally (e.g. `python -m http.server`). The cave example needs a web server; opened straight from disk, the page shows the macro pad demo.
2. Make the maps from your render with an image model (e.g. Nano Banana 3, one edit per map, 4K). The prompts are in the side panel under **Map prompts**, with copy buttons.
3. Drop the render and maps onto the page. Files named `*normal*`, `*depth*`, `*gloss*` and `*albedo*` go into the right slots automatically.
4. Move the mouse to move the light. Click to pin it, scroll to change its height, and hold Space to see the original.

Only a depth map? Normals are worked out from it. Add an **albedo** (flat-lit) version of the render for the cleanest relighting.

### Fixes

| Problem | Toggle |
| --- | --- |
| Light from above makes things darker | Flip normal green (DirectX-style map) |
| Light from the left lights right-facing surfaces | Flip normal red (the cave's normal map needs this) |
| Shadows go the wrong way / near looks far | Invert depth |
| Matte parts shine, shiny parts don't | Invert gloss (it's a roughness map) |

**Save PNG** exports the current view at full resolution.
