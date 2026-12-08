---
name: "ad-finish"
description: "Stages 2 and 6 of a Qasim Visuals ad. Voice part (stage 2): sentence-by-sentence human-sounding voice-over from script.md, word timing, stops for Approved voice. Sound part (stage 6): sound on every visible event from beats.json, mix, mux, 6-second cutdown, QC, stops for Final approved."
---

# ad-finish (stage 2, voice part, and stage 6, sound part)

The same skill runs twice. The caller says which part. Voice part first, before any beats exist. Sound part last, after the build passed.

## Read first (both parts)

1. `~/Desktop/qasim-motion/ad-rules.md` (v5: sections 8 sound, 9 voice, 12 export).
2. `brands/<brand>/project.md`. Say in one line which part you are doing.

Work inside the brand folder. Activate the tools in every terminal: `source ~/Desktop/qasim-motion/.venv/bin/activate`. Tools: `~/Desktop/qasim-motion/tools/`.

---

# PART A: VOICE (stage 2)

Stop unless `project.md` has `Approved script`. Reads `script.md` only; there are no beats yet.

Goal: a voice that does not sound like a machine, timed word by word, that every later stage follows.

## A1. Prepare the lines

Copy the Spoken line column of `script.md` into `vo/script.txt`, one sentence per line, in order. Make a second list `vo/say.txt` of the same lines written for the voice engine:

- Numbers as words ("two days", not "2 days"; "ninety-nine dollars", not "$99"). Dates and times as people say them.
- Brand and product names spelled the way they sound if the engine might get them wrong (note the respelling next to the line; the captions keep the real spelling).
- Punctuation sets the pace: a comma for a small breath, a full stop for a longer one, a dash for a turn. No ellipses, no capitals for emphasis, no exclamation marks unless the line is shouted.
- Contractions stay. Rewrite any line that sounds written when read aloud, and tell Qasim what you changed (the script was approved, so ask before changing its meaning).

## A2. Choose the voice

Three ways, best first. Ask Qasim which, in one short question, unless project.md already says.

1. **Qasim records it himself** (best for realness): phone, quiet room, soft furnishings, 15 cm from the mouth, one sentence per take, two takes of each. He sends the files; put them in `vo/lines/` as `01.wav`, `02.wav`... (convert with `ffmpeg -i in.m4a -ar 48000 -ac 1 vo/lines/01.wav`).
2. **Speko** (Qasim's default, voice "Jameson" first): costs his Speko credits, so say what you will generate (number of lines, characters) and wait for a yes. Never any other paid voice service.
3. **earshot is for sound effects, not voices.** Do not use it for speech.

For Speko: search voices that match the tone in script.md (`voices_search`), pick two or three, and synthesize only the first sentence in each into `vo/test/`. Qasim listens and chooses in chat. Do not generate the rest before he picks.

## A3. Generate sentence by sentence

One file per sentence, never the whole script at once, so one bad sentence can be redone alone: `vo/lines/01.wav`, `02.wav`... (mono or stereo, any sample rate; the assembler converts to 48 kHz).

Listen-check each file with a measurement (you cannot hear it): duration, peak below -1 dBFS, no clipping, no long silence inside. If a line is much faster or slower than its neighbours (words per second differs by more than 25 percent), regenerate it with different punctuation, not a speed setting.

## A4. Assemble

```bash
python tools/assemble_vo.py vo/lines --out vo/vo.wav --gap 0.25 --lead 0.3 --tail 0.5
```

It trims each file's silence, joins the sentences with breath-sized gaps, puts 0.3 s of room tone before the first word and 0.5 s after the last, and runs soft room tone (-58 dBFS) under everything so gaps are never digital silence. For a pause that matters (before the turn, before the tagline) use `--gaps 0.2,0.3,0.55,...` with one value per join, 0.15 to 0.6 s. Writes `vo/vo.wav` and `vo/lines.json`.

## A5. Time every word

```bash
python tools/transcribe_vo.py vo/vo.wav --out captions
python tools/check_voice.py captions/words.json vo/script.txt --wav vo/vo.wav
```

`check_voice.py` must PASS: spoken words match the script (95 percent or more), pace 2.3 to 2.9 words per second, spoken length 12 to 30 s, first word by 0.6 s, sentence gaps 0.1 to 0.8 s, no gap inside a sentence over 0.6 s, peak at or below -1 dBFS. Fix by regenerating only the failing sentence and assembling again. Over 30 s: the script is too long; tell Qasim to cut a feature (back to ad-brief), never speed the voice.

Keep `captions/words.json`, `captions/captions.json`, `captions/captions.srt`. Words.json is the clock for the whole ad.

## A6. Stop

Show: voice used, total length, words per second, the PASS output, and the path of `vo/vo.wav` so he can play it. Ask him to listen with this checklist: sounds like a person talking, not reading; no odd stress; no chopped breaths; numbers and names right; he would not be embarrassed to post it. Reply to type:

`Approved voice`

Write it into project.md only after he types it, with the voice name and the length. If he asks for changes, redo only the sentences he names and run A4 and A5 again.

---

# PART B: SOUND AND EXPORT (stage 6)

Stop unless the build passed its checks (`measure_draft.py`, `check_wordsync.py`, `check_frames.py` and `check_smooth.py`) and Qasim said the draft is good. Reads: `beats.json`, `captions/words.json`, `vo/vo.wav`, newest `renders/draft-vNN.mp4`.

## B1. Sounds placed from the plan

The voice leads. No music or beat bed, ever. Every visible event gets its sound automatically from beats.json (ad-rules.md section 8):

```bash
python tools/sound_cues.py beats.json --lib ~/Desktop/qasim-motion/sfx/kit --out cues.json --plan sound_plan.md
```

It puts a tick on clicks, key presses on typing, a soft whoosh through each morph, a thump on each landing (a deep hit on the signature morph), a whoosh peaking on every transition, and the logo hit; it merges events closer than 4 frames and never repeats the same file twice in a row.

If it reports a missing folder, fill `sfx/kit/tick`, `type`, `whoosh`, `thump`, `hit`, `logo` with real recorded sounds, several per folder: the `earshot` skill first (free, local), then `real-sfx`, `openverse-sfx`, `real-sound`. Never musical notes, bells, chimes or synth stings. Log each file:

```bash
python tools/sfx_log.py add sfx/kit/whoosh/NAME.wav --source SOURCE --url URL --licence LICENCE --author AUTHOR
python tools/sfx_log.py check sfx/
```

Then look at the draft's moments sheet: any visible event with no sound in `sound_plan.md` (a landing the plan does not know about) gets a cue added by hand to cues.json.

## B2. Mix

```bash
python tools/mix_stems.py cues.json --vo vo/vo.wav --out mix.wav --hit-db 4 --whoosh-db -2 --tick-db -6
```

It places each sound so its loudest moment lands on its frame, sets levels relative to the voice, limits, and masters to -14 LUFS with true peak at or below -1 dBTP. Read its printed line. Listen-check with `earshot` (you cannot hear): the voice must stay clear in every sentence; if effects mask it, lower them with `--whoosh-db` or `--tick-db`. Keep the room tone: never gate the gaps to silence.

## B3. Captions

No burnt-in subtitle layer (ad-rules.md section 6). The key words are already inside the picture. Keep `captions/captions.srt` as a sidecar.

## B4. Mux and export

```bash
ffmpeg -y -i renders/draft-vNN.mp4 -i mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -ar 48000 -movflags +faststart -shortest master.mp4
```

## B5. Six-second cutdown

Use `cutdown_6s` from beats.json. Cut video and audio at the same points; cut the voice only on word edges (use words.json, never mid-word), 40 ms fades on every cut, fade out the last 0.15 s, then level:

```bash
ffmpeg-normalize cutdown_raw.mp4 -nt ebu -t -14 -tp -1 -c:a aac -b:a 192k -ar 48000 -o cutdown.mp4
```

6.5 s or shorter, hook on frame 0.

## B6. QC and delivery

```bash
python tools/qc_delivery.py master.mp4 cutdown.mp4 --out delivery
python tools/sfx_log.py credits
```

It checks codec, 1080 by 1920, 30 fps, yuv420p, audio and video length gap, loudness within 1 LU of -14, true peak, clipping, and the cutdown length, and writes `delivery/qc_report.md`, a thumbnail and `thumbnail-safe.png`. Open `thumbnail-safe.png` and look at it yourself (red bands are Instagram's UI). Fix only the failing part (loudness or peak: redo the mix; length gap: re-mux; safe zone: back to ad-build for that beat), then run QC again.

## Stop

Show `delivery/qc_report.md`, the thumbnail and the sound list with licences. Ask for:

`Final approved`

Write it into project.md only after Qasim types it. Never post or send anything.

## Hard rules

- No music, in any form, even if a reference had it.
- Flow and the voice Qasim approved are the only things that spend credits; ask before each use.
- No AI wording in anything public (captions, credits, file names).
- The credits file lists recorded sounds only; no platform or tool names in anything public unless Qasim says so.
- Never speed the voice or the picture to fit; change the script or the content instead.
