# Relight

Relight a single image in real time, with your cursor as the light.

Give it one render plus AI-generated **normal**, **depth** and **gloss** maps, and a WebGL shader relights the image per pixel:

- **Normal**: which way each surface faces, so it brightens toward the light
- **Depth**: what blocks the light, giving soft moving shadows (ray-marched through the depth map)
- **Gloss**: how sharp the highlight is, so polished metal shines and plastic stays satin

It also has a **2.5D camera**: as the mouse moves, the depth map shifts near and far parts by different amounts, with correct occlusion, so the image moves like a 3D scene. Click to pin the light, then look around. **Motion** sets how far it moves and **Focus depth** sets which depth stays still.

It's one self-contained `index.html` with no dependencies and no build step. Images stay in your browser and are never uploaded.

**Live:** https://foxybotyy.github.io/relight/

## Examples

- **Cave** (`examples/cave/`): a cave photo plus normal, depth and gloss maps made with Nano Banana 3. This one loads first on the live page.
- **Macro pad**: a procedural demo generated in the page. Its maps are exact, so it's a good reference for what clean maps look like.

## Use it

1. Open the live page, or serve this folder locally (e.g. `python -m http.server`). The cave scene needs a web server; opened straight from disk, the page shows the gadget demo.
2. Move your mouse: you're the light, and the scene tilts in 3D. The dock at the bottom has:
   - **Scene**: Cave, Gadget, or **Yours** once you add a photo
   - **Mood**: one-click lights (Torch, Sunset, Moon, Neon, flickering Campfire)
   - **Play**: 3D on/off, Pin the light, and hold **Before** to see the original
3. **Use your photo** opens a 1-2-3 guide: add your photo, copy each prompt into an image AI (e.g. Nano Banana 3) to make the normal, depth and gloss maps, then drop them in. Files named `*normal*`, `*depth*`, `*gloss*` and `*albedo*` sort themselves.
4. **Tweak** has every slider (brightness, light height, 3D movement, bumpiness, shine, shadows) and an under-the-hood view of each map. **Save** exports the current view at full resolution.

Keys: hold <kbd>Space</kbd> for the original, <kbd>P</kbd> pins the light, <kbd>D</kbd> toggles 3D, and the scroll wheel sets the light height.

Only a depth map? Normals are worked out from it. Add a **flat colour** (albedo) version of the photo for the cleanest relighting.

### If the lighting looks odd

The fixes are in step 3 of the photo guide:

| What you see | Fix |
| --- | --- |
| Light from above makes it darker | 🙃 flips the normal map's green channel (DirectX-style map) |
| Light from the left lights the wrong side | ↔️ flips the red channel (the cave's normal map needs this) |
| Close things act far away | 🔭 inverts the depth map |
| The wrong things are shiny | ✨ inverts the gloss map (it was a roughness map) |
