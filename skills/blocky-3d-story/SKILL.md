---
name: blocky-3d-story
description: Create viral 9:16 3D blocky character story Shorts (Roblox R6 / Odd Little Towns style) in Remotion + @remotion/three. Use when the user asks for Roblox-style 3D animation, blocky R6 characters, first-person mystery/comedy town stories, dramatic close-up camera punch-ins, or viral yellow black-outlined Shorts captions.
---

# Blocky 3D Story Shorts (`@remotion/three`)

Encodes the visual, narrative, and editing grammar of viral short-form 3D blocky story animations (such as *Odd Little Towns*).

## 1. Blocky R6 Character Model (`BlockyCharacter`)
- **Proportions:** Rounded cylindrical head (`radius ~0.34, height ~0.62`), rectangular box torso (`0.72 x 0.84 x 0.38`), and hinged box limbs (`arm 0.30 x 0.80 x 0.30`, `leg 0.33 x 0.84 x 0.33`) pivoted at shoulders and hips.
- **Expressive 2D Face (`CanvasTexture`):** Draw crisp eyes with white catchlights, angled eyebrows, and swappable mouths (`neutral`, `determined`, `angry`, `happy`, `shocked`) on a 256×256 canvas mapped to the front face plane of the head.
- **Modular Headgear & Props:** Support party cone hats, swim caps, medals, or hair blocks so background crowd characters and the protagonist are instantly distinguishable.
- **Deterministic Poses:** Drive `dance`, `walk`, `diveReady`, `shout`, and `jump` strictly from `useCurrentFrame()` and `fps` — never `useFrame()`.

## 2. High-Contrast Scene & Lighting Grammar
- **Contrast Worlds:** Pair warm/saturated party interiors (pink/magenta lights, patterned walls, bunting flags) against cold, moody, or crisp blue-white training/night locations (tiled floors, blue sky windows, water lanes).
- **Dramatic Framing:**
  - **Establishing / Crowd shot:** Eye-level or slightly wide framing showing characters dancing/moving together.
  - **Hero Isolation shot:** Low-angle or diagonal framing putting the lone protagonist high above a tiled room or diving board.
  - **Punch-in Close-Up:** Sudden camera cut right in front of the character's determined face (`camZ ~ 1.65`) with subtle frame-driven camera shake on shout beats (`"HUSS!"`).

## 3. First-Person Storytelling & Pacing
- Fast cuts every **2.5–4.5 seconds** (`75–135` frames @ 30fps).
- Structure: **Town Rule / Crowd Contrast** → **Hero Choice / Isolation** → **Intense Action / Shout Close-Up** → **Payoff / Twist**.

## 4. Viral Shorts Captions (`ViralCaption3D`)
- Bold uppercase condensed/sans typography (`fontWeight: 900`), vibrant **yellow (`#FACC15`)** fill with thick **black outline** (`WebkitTextStroke` + layered drop-shadow) centered in the lower-middle safe zone (`bottom: 280px` or `center` punch-up on shouts) with snappy spring pop-in per word/phrase.
