---
name: "ad-build"
description: "Stage 5 of a Qasim Visuals ad: polishes the approved animatic composition into the full-size draft, then runs a measure-look-fix loop until every check passes and the draft holds up next to the nearest reference."
---

# ad-build (stage 5): polish

The composition already exists and Qasim approved it moving. This stage makes it finished: full size, sharp, smooth, on-palette, with no glitches. Do not redesign beats here; if the plan itself is wrong, go back to ad-beats.

## Read first

1. `~/Desktop/qasim-motion/ad-rules.md` (v5) and `~/Desktop/qasim-motion/motion-kit.md`.
2. `project.md`. Stop unless it has `Approved animatic`, and apply any notes written with it first.
3. `beats.json`, `style/look.md`, `style/compare.png` and its two lines, `renders/moments-vNN.png`, the composition in `ad-engine/src/ads/SLUG/`.

Run commands from the brand folder; tools are in `../../tools/`. Activate the Python environment first: `source ~/Desktop/qasim-motion/.venv/bin/activate`.

## Polish list (do all of it before the first full render)

1. **Sharpness.** At every close and extreme shot, text and UI are crisp at full size. Raise the 2x content scale or use a wider shot if a piece blurs. A screenshot is never shown larger than its real pixels.
2. **Depth and light.** At least 3 layers in most frames; far layers blurred and darker; the focus is the brightest or most contrasting thing. Finish layer on (grain, vignette, optional bloom on the focus).
3. **Smoothness.** No pops: every element enters, exits or travels. Anticipation and follow-through on morphs and big moves. Speed never jumps at camera keys.
4. **Palette.** Every colour from theme.ts. Black-and-white brand: no coloured pixel anywhere.
5. **Words.** Each appears on its spoken frame, stays inside its object and the safe zones, and is sharp when in focus.
6. **Plates.** Graded into the palette, darker than the graphics, never sharper than the focus.
7. **The weak points** named under `style/compare.png`.

## Render

```bash
cd ~/Desktop/qasim-motion/ad-engine
npx remotion render src/index.ts SLUG ../brands/BRAND/renders/draft-v01.mp4 --muted
```

Never overwrite a draft: v01, v02 and so on. Re-render a single beat with `--frames=START-END` while fixing it.

## Measure, look, fix (every round)

1. Measure:
   ```bash
   python ../../tools/measure_draft.py renders/draft-v01.mp4 --palette style/palette.json --holds END_CARD_START-END
   python ../../tools/check_frames.py renders/draft-v01.mp4 --end-start END_CARD_START_SECONDS
   python ../../tools/check_smooth.py renders/draft-v01.mp4
   python ../../tools/check_wordsync.py captions/words.json beats.json
   ```
   (`--mono` on check_frames for a black-and-white brand.) Paste the numbers.
2. Look: a contact sheet at 2 fps, and the moments sheet again (every morph and transition at 0, 25, 50, 75, 100 percent; every click and 6 frames later) at full size. Look for blank cards, stray rings, blurred text that should be sharp, cropped UI, colour leaks.
3. Compare: the draft and the nearest reference side by side at 3 matching moments (hook, signature, end). Score both 1 to 10 on depth and light, camera, morphs, words, overall. A score of 8 or more needs one sentence of evidence.
4. Fix only the failing beats or pieces, re-render only their frames, measure again.

Stop when every check passes and no score is more than 2 below the reference. After 3 rounds, stop anyway and show what remains, with the compare image.

## Stop

Show the draft path, the contact sheet, the compare image, the scores and the check output. Do not start sound. When Qasim says the draft is good, the next stage is the sound part of ad-finish.

## Hard rules

No audio in the draft and no music ever. No invented UI for a real brand. No AI wording in public text. Never hard-code a colour or a cue frame. Never run `npm audit fix --force`. Do not change `remotion.config.ts`.
