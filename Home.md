# AP2 documentation

**AP2** (**Application Primitives**) is a C17 kit for games and tools.

Copyright (c) 2024-2026 Jack Waechter. MIT licensed. See [LICENSE](https://github.com/youthx/AP2/blob/5247cd9942496517757fc2c6eb80e327fcd9be80/LICENSE).

Draw with the short names (`AP_Clear`, `AP_FillRect`, `AP_Present`, `AP_DrawTexture`). They are macros over `AP_Render*`.

## Guides

- [Getting started](getting-started) — install, build, first window
- [Architecture](architecture) — subsystems, modules, coordinate spaces
- [API overview](api-overview) — map of every public header
- [Materials and textures](14-materials-textures) — PBR, specular-glossiness, unlit, custom
- [glTF models](15-gltf-models) — loading `.glb` / `.gltf` (single-file and folder-based)
- [Advanced PBR](16-pbr-advanced) — Cook-Torrance BRDF, normal/metallic-roughness/emissive maps
- [Best practices](17-best-practices) — code organization, memory, performance, debugging
- [Material & 3D API reference](18-api-reference) — full signatures with examples

## Tutorials

### Subjects

1. [Hello window](01-hello-window)
2. [Drawing in 2D](02-drawing-2d)
3. [Textures and sprites](03-sprites-and-textures)
4. [Input](04-input)
5. [Audio](05-audio)
6. [Text and fonts](06-text-and-fonts)
7. [Immediate GUI](07-immediate-gui)
8. [3D](08-3d)
9. [Shaders and post-processing](09-shaders-and-post)
13. [Tilemaps](13-tilemaps)

### Apps and games

10. [Breakout](10-breakout) — bricks, paddle, collision, score
11. [Top-down walker](11-top-down) — WASD/gamepad, camera, spatial SFX
12. [Desktop tool](12-desktop-tool) — inspector-style GUI app

### Advanced, step-by-step

14. [3D: a PBR product scene](14-advanced-3d-scene) — glTF/GLB loading (incl. folder-based models), studio lighting, orbit camera, per-mesh material overrides, post-processing
15. [Retained-mode GUI](15-retained-gui) — `AP2_GuiAdvanced`: windows, layouts, theming, signals, CSS-like styling, embedded canvas widgets
16. [Camera rigs and cinematic post](16-camera-rigs-and-post) — first-person/orbit rigs, screen-space picking, the full post-processing effect catalog
17. [Capstone: a complete application](17-capstone-app) — 3D + tilemap HUD + retained GUI + spatial audio + post, wired into one app

Headers under `include/AP2/` win if a tutorial and a signature disagree.

The [GitHub Pages site](https://youthx.github.io/AP2/) and the [wiki](https://github.com/youthx/AP2/wiki) are published from this folder on each push.
