---
name: voiceover-id
description: Generate free Indonesian AI voiceover (female id-ID-GadisNeural or male id-ID-ArdiNeural) and word/phrase timing JSON using edge-tts, then sync audio and captions into Remotion compositions. Trigger whenever the user asks to add Indonesian narration, dubbing, TTS, or voiceover ("suara orang ngomong", "voiceover", "isi suara") without paid API keys.
---

# Indonesian Voiceover (`edge-tts`) for Remotion

Generates crisp, natural Indonesian speech MP3s and timing metadata using `edge-tts` (`id-ID-GadisNeural` for female, `id-ID-ArdiNeural` for male), with zero API keys required.

## Voices
- **Female:** `id-ID-GadisNeural` (warm, clear Indonesian narrator)
- **Male:** `id-ID-ArdiNeural` (steady, clear Indonesian narrator)

## Workflow
1. Write scene narration lines sized to fit each scene's duration (`~2.3–2.6` Indonesian words per second at normal rate, or `+5%` to `+10%` rate).
2. Run `python scripts/gen-voiceover.py` to generate MP3 files into `public/vo/` and timing metadata into `src/`.
3. Check the printed audio duration for each scene and ensure each `<TransitionSeries.Sequence>` is at least `audioDuration + 0.8s` so speech is never clipped by transitions.
4. Duck background music to `volume={0.10}`–`0.14` and SFX to `0.35`–`0.45` so voiceover (`volume={1}`) sits clearly on top.
5. Render synced captions inside the 9:16 safe zone (`bottom: 155px`–`185px`) using the generated timing data.
