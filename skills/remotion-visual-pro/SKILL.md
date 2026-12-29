---
name: remotion-visual-pro
description: Curated visual toolkit for video-ai using @remotion/lottie, d3 charts, and lightweight @remotion/three 3D scenes driven deterministically by useCurrentFrame(). Use whenever adding vector Lottie stickers/icons, animated data charts/infographics (D3), or lightweight 3D logos/objects to a Remotion composition. Enforces hardware-safe settings and blocks conflicting browser-time animation libraries.
---

# Remotion Visual Pro (Lottie + D3 + Lightweight 3D)

Curated extension skill for `video-ai` combining compatible visual libraries cleanly inside Remotion.

## 1. D3 Animated Data Charts (`d3`)
- Use `d3` (`scaleLinear`, `scalePoint`, `line`, `area`, `curveMonotoneX`, `arc`, `pie`) **purely for math and SVG path calculation**.
- Render the resulting `<svg>`, `<path>`, `<circle>`, and `<text>` via React JSX — **never** use `d3.select()` or `d3.transition()` inside Remotion.
- Animate line drawing with `strokeDasharray` / `strokeDashoffset` or `interpolate()` driven by `useCurrentFrame()` and `fps` (with `extrapolateLeft/Right: "clamp"` and non-linear easing).

## 2. Lottie Vector Animations (`@remotion/lottie`)
- Place `.json` Lottie files in `public/lottie/` (loaded via `staticFile()`) or fetch verified JSON with `delayRender()` / `continueRender()`.
- Use `<Lottie animationData={data} style={{ width, height }} />` from `@remotion/lottie`.
- Keep Lottie playback synchronized to Remotion's timeline; wrap in `<Sequence>` for exact entrance timing.

## 3. Lightweight 3D (`@remotion/three` + `three`)
- Always wrap 3D elements inside `<ThreeCanvas width={width} height={height}>` with `<ambientLight>` and `<directionalLight>`.
- **Never** use `useFrame()` from `@react-three/fiber` or wall-clock `requestAnimationFrame()` — every rotation, position, and scale MUST come from `useCurrentFrame()`.
- Keep geometry lightweight (`<= 32` segments, avoid heavy post-processing shaders or high-res environment maps) so renders stay fast on integrated GPUs.
- Any `<Sequence>` inside `<ThreeCanvas>` must set `layout="none"`.

## 4. Excluded / Conflicting Libraries (Do NOT mix into `video-ai`)
- **`react-spring`, `animejs`:** Wall-clock animation engines break deterministic frame-by-frame rendering. Use Remotion's `spring()` and `interpolate()` instead.
- **`openfilm`, `motion-canvas`:** Separate video frameworks — keep them in `c:\Users\Ican\project\animasi-ai`.
- **`audiocraft`, `ECCV2022-RIFE`, `blender`:** Heavy CUDA/3D desktop tools unsuitable for fast local CPU/integrated-GPU Remotion rendering.
