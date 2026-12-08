---
name: "ad-animatic"
description: "Stage 4 of a Qasim Visuals ad: builds the real Remotion composition from beats.json with the motion kit (depth space, real product pieces, plates, morphs, transitions, words, clicks), renders a fast half-size animatic with voice and placed sounds plus one full-size styled frame, checks them, then stops for Approved animatic."
---

# ad-animatic (stage 4): the ad, moving, early

Qasim judges motion, timing and look here, on a real moving cut, before any polish. The animatic is not a throwaway: it is the real composition at half size. The build stage only polishes it.

## Read first

1. `~/Desktop/qasim-motion/ad-rules.md` (v5) and `~/Desktop/qasim-motion/motion-kit.md` (all of it).
2. `project.md`. Stop unless the beats stage is ticked and `check_beats.py` passes.
3. `beats.json`, `beats.md`, `brief.md`, `captions/words.json`, `vo/vo.wav`, `input/` (logo, screenshots, recording), `~/Desktop/qasim-motion/kit/README.md`, the nearest reference in `taste/`.

## Step 1: look

```bash
python ../../tools/palette.py input/logo.png input/screen-1.png --look dark --out style/palette.json
```
Use the look from brief.md (`dark` or `light`). Open `style/palette.png` and fix any wrong role by hand, saying what changed. Black-and-white brand: ask Qasim once before greying a real screenshot. Choose one display font and one UI font (installed locally or from `@remotion/google-fonts` pinned to 4.0.548). Write `style/look.md` in short lines: palette hex, fonts and sizes, grain, vignette, blur values, plate grade.

## Step 2: product pieces

Write `style/regions.json` for every screenshot the plan uses (motion-kit section 2). Render a crop sheet (each crop labelled with its id) and look at it: every crop must be a clean, whole UI piece with nothing cut off mid-word.

## Step 3: plates

For each beat with `plate`, find a real photo or video that fits the sentence:
1. Qasim's own footage in `input/`.
2. Free stock with a licence that allows commercial use (Pexels, Unsplash, Pixabay): search, download the best match into `plates/`.
3. A free Flow still (say what it will show first; a Flow clip costs credits and needs a yes).
Log each in `plates/sources.csv` (file, source, url, licence), and replace the description in beats.json with the file path. No famous brands, logos or recognisable people's faces in a plate.

## Step 4: kit pieces

List the pieces this plan needs (Space, ScreenLayers, KeyWord styles, each morph method, each transition kind, Plate, Cursor, finish layer). For each one missing in `ad-engine/src/kit/`, or still a draft per `kit/README.md`, build it to motion-kit.md now, in its own file. Do not build a piece inside the ad's folder.

## Step 5: compose

In `ad-engine/src/ads/SLUG/`:
- `theme.ts`: every value from `style/palette.json` and `style/look.md`.
- One component per scene (`scene` in beats.json), taking `width` and `height` so it can render inside a card (push-in and pull-back need this).
- `Ad.tsx`: reads beats.json and words.json; for each beat sets the camera with `shot()`, runs its words, clicks, morph and transition from the data; plays `vo/vo.wav` (copied into `public/`).
- Register composition `SLUG` (1080 by 1920, 30 fps, duration from beats.json) in `src/Root.tsx` without touching others.

No frame number is typed into a component. No colour outside theme.ts.

## Step 6: check the hard moments first (stills, cheap)

For every morph and transition: stills at 0, 25, 50, 75 and 100 percent. For every click: the click frame and 6 frames later. Put them on one sheet (`renders/moments-vNN.png`) and look:
- Can you say what turns into what at 25, 50 and 75 percent?
- Is the focus sharp and the right size for its shot?
- Is anything blank, cropped, overlapping, or off-palette?
Fix and recheck before rendering the whole animatic.

## Step 7: render the animatic with sound

```bash
cd ~/Desktop/qasim-motion/ad-engine
npx remotion render src/index.ts SLUG ../brands/BRAND/renders/animatic-v01-silent.mp4 --scale=0.5 --muted
cd ../brands/BRAND
python ../../tools/sound_cues.py beats.json --lib ~/Desktop/qasim-motion/sfx/kit --out cues.json --plan sound_plan.md
python ../../tools/mix_stems.py cues.json --vo vo/vo.wav --out renders/animatic-mix.wav --hit-db 4 --whoosh-db -2 --tick-db -6
ffmpeg -y -i renders/animatic-v01-silent.mp4 -i renders/animatic-mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -shortest renders/animatic-v01.mp4
```

If `sound_cues.py` reports missing sound folders, fill them with real recorded sounds (earshot, real-sfx or openverse-sfx skills; log each with `tools/sfx_log.py`) and run it again. No music.

Then one full-size still of the signature moment: `npx remotion still src/index.ts SLUG ../brands/BRAND/style/frame.png --frame=N`, and a side-by-side with the nearest reference at its strongest moment: `style/compare.png`.

## Step 8: measure

```bash
python ../../tools/check_frames.py renders/animatic-v01.mp4 --end-start END_CARD_START_SECONDS
python ../../tools/check_smooth.py renders/animatic-v01.mp4
python ../../tools/measure_frame.py style/frame.png --palette style/palette.json --look dark
```
Add `--mono` to check_frames for a black-and-white brand. Fix every FAIL that is not a planned moment, re-render only the frames that changed (`--frames=START-END`), and measure again. At most 3 rounds; then show what remains.

Write two lines under the compare image: where this is weaker than the reference (depth, light, focus, motion, type), and what the build stage will do about it.

## Stop

Show: `renders/animatic-v01.mp4`, `renders/moments-v01.png`, `style/frame.png`, `style/compare.png`, the check output and the two lines. Ask Qasim to watch it twice, once with sound and once muted, and to reply:

```
Approved animatic
```

or with notes. Notes change only what they name: a timing note goes to beats.json, a piece note goes to the kit piece, a look note to theme.ts. Then re-render and show again.

## Hard rules

No music. No invented UI, numbers or logos for a real brand. No caption box. No AI wording in public text. Flow clips only with a yes.
