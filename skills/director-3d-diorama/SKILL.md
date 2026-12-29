---
name: director-3d-diorama
description: Directing, 3D diorama staging, hinged door/window reveals, camera choreography, paper-craft lighting, and whimsical music-box scoring inspired by Lemo-Opuscar and mg-styles-15, built natively for Remotion + @remotion/three. Use when the user asks for a 3D diorama film, advent-calendar reveal, miniature world, paper-popup 3D stage, or camera flythrough across multiple 3D rooms.
---

# Director 3D Diorama (Remotion + Three.js)

Combines the directing & material craft from `Lemo-Opuscar` (`DIRECTOR.md`, `paper-popup`) and `mg-styles-15` inside Remotion's deterministic `<ThreeCanvas>` pipeline.

## 1. Camera Choreography (Never Static)
- Compute camera position and lookAt target strictly from `useCurrentFrame()` and `fps` with `Easing.bezier(...)` / `spring()` — **never** `useFrame()`.
- Use smooth **S-curve glides** (`easeInOutCubic` / `Easing.bezier(0.65, 0, 0.35, 1)`) between rooms, holding briefly (`~0.6s`) on each opened window so the viewer reads the miniature sign and sees its action.
- End with a signature **hero zoom-out** revealing the full miniature building, surrounding snow houses, warm candles, and an editorial summary placard dropping smoothly from above.

## 2. Materials & Miniature Staging
- **Warm tactile palette:** Deep brick red (`#A62B24`), cream trim (`#FAF0DC`), pine green accents (`#1F513F`), warm gold (`#E6B24A`), and cosy amber window light (`#FFD580`) against a cool twilight blue night sky (`#141E30`).
- **Crisp Signage via CanvasTexture:** Render sharp typography and line-art drawings (like `line-art-animation`'s `gait()`) onto offscreen 2D `<canvas>` textures (`THREE.CanvasTexture`) mapped onto wooden plaques and room back-walls, avoiding external font-file failures inside WebGL.
- **Hinged Doors:** Pivot each door around its outer vertical edge (`group` at hinge X) rotating from `0` to `~115°` with a bouncy spring + slight overshoot just before the camera arrives.

## 3. Hardware-Safe 3D Rules (Integrated GPUs)
- Keep geometry clean (`<= 24`–`32` segments), skip expensive shadow maps / multi-pass post-processing shaders, and fake soft glow with warm emissive materials + additive/translucent halo planes.
- Keep `dpr={1}` on `<ThreeCanvas>` for fast 1080×1920 headless rendering.

## 4. Whimsical Score & Foley
- Synthesize a deterministic **music-box / glockenspiel melody + warm pad** synced to room transitions, with crisp wooden door-pop chimes (`2`–`3` frames before each door swings open).
