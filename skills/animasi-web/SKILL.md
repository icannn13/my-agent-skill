---
name: animasi-web
description: Interactive web animations, generative art, 2D WebGL particles, and live browser audio using p5.js, PixiJS, Anime.js, Tone.js, or Motion Canvas inside animasi-ai. Use when the user wants interactive browser visuals, generative canvas sketches, or standalone web animations separate from Remotion video-ai.
---

# Web & Interactive Animation Stack (`animasi-ai`)

This workspace holds animation tools and creative coding libraries that conflict with Remotion's React frame-by-frame renderer or serve standalone interactive web animation workflows:

- **OpenFilm (`openfilm/openfilm`)**: HTML/CSS `film.html` + `window.film.frame(t)` video agent workflow.
- **Motion Canvas (`motion-canvas/motion-canvas`)**: Standalone TypeScript generator (`yield*`) motion-graphics framework (`npx @motion-canvas/cli` / `npm create @motion-canvas`).
- **Generative Canvas & WebGL (`p5.js`, `pixijs`)**: Interactive sketches, particle systems, and generative art (`c:\Users\Ican\.gemini\config\skills\algorithmic-art` also pairs well with `p5.js`).
- **DOM/SVG Timelines (`animejs`) & Interactive Audio (`Tone.js`)**: Real-time browser animations and Web Audio synthesizers.

## Rule
Keep these projects cleanly inside `c:\Users\Ican\project\animasi-ai` so they never interfere with deterministic Remotion renders in `c:\Users\Ican\project\video-ai`.
