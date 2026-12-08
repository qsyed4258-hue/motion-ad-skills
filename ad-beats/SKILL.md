---
name: "ad-beats"
description: "Stage 3 of a Qasim Visuals ad: turns the approved script and its word timing into beats.json, the shot plan: what each sentence shows, the camera, the morphs, transitions, words and clicks, all on the spoken frames. Checked by script, no approval stop."
---

# ad-beats (stage 3): the shot plan

The voice exists. This stage decides what the viewer sees on every frame and writes it as data. The animatic and the build are generated from this file, so a weak plan makes a weak ad. Nothing is drawn or built here.

## Read first

1. `~/Desktop/qasim-motion/ad-rules.md` (v5) and `~/Desktop/qasim-motion/motion-kit.md` (all of it: you are choosing kit pieces).
2. `project.md`. Stop unless it has `Approved script` and `Approved voice`.
3. `script.md`, `brief.md` (concept, lasting object, morph plan, transitions, plates), `captions/words.json` (the clock), the screenshots in `input/`.

Write only `beats.json` and `beats.md` in the brand folder.

## Plan in this order (think before writing JSON)

1. **Sentences.** List each spoken sentence with its first and last word frames from words.json.
2. **Meaning, object, action.** For each sentence: what it means, which object shows it, what that object does. The object is usually the lasting object or a real product piece. Write this before choosing any move. If the picture would only repeat the words, find an action that explains them.
3. **Scenes.** Group sentences into 2 to 4 continuous spaces. Inside a space the camera travels without a cut. Between spaces use a kit transition.
4. **Beats.** One beat per sentence, or two short sentences sharing one idea: 5 to 10 beats. A beat starts 0 to 15 frames before its first word. Beats last 1.2 to 6.5 s.
5. **Morphs.** Place the brief's 2 or 3 signature morphs, each starting within 6 frames of its trigger word. Pick the method from motion-kit section 4: `box` for text or card into a different shape, `letters` only for shared letters, `tiles` for picture into a different picture, `path` for a line into a chart, `count` for a number.
6. **Camera.** For each beat, a `shot` size and the `focus` layer; `shot_to` if the size changes inside the beat. Neighbours differ, at least 3 changes per 10 s, a close or extreme shot at least every 8 s. Big words and morph landings deserve close shots.
7. **Transitions.** Each beat except the last ends with a kit transition (motion-kit section 5) carried by a named object. Use at least 2 kinds from: push-in or pull-back, track-matte, match-cut. Choose by meaning: push-in when we go inside something, pull-back to reveal the bigger picture, track-matte when an action opens the next idea (a button pressed), match-cut when one thing becomes another.
8. **Words.** At most 4 key words per beat, on the object they belong to, each on its spoken frame, with a style from motion-kit section 3 (at most 2 styles plus `marker`). The first beat shows its first words by frame 15.
9. **Clicks and typing** on the frames the script names; the cursor starts 10 to 18 frames earlier.
10. **Plates.** At least 3 beats over a real photo or video that fits the sentence. Name what the plate shows; the file is found in the animatic stage.
11. **End card.** The last beat starts at the tagline or just after the last word: 3.5 s and 15 percent of the ad at most; the ad ends 1.0 to 2.5 s after the last word.
12. **Cutdown.** 6.5 s or shorter, starting with the first beat.

## beats.json

```json
{
  "fps": 30,
  "layout": "screen-full",
  "lasting_object": "the receipt",
  "taglines": ["Never miss the window."],
  "cutdown_6s": [{"id": "b01", "use_s": 2.5}, {"id": "b03", "use_s": 2.0}, {"id": "b07", "use_s": 1.8}],
  "beats": [
    {"id": "b03", "start_s": 6.4, "end_s": 9.6, "scene": "s2",
     "vo": "Scan the receipt once.", "first_word_frame": 198,
     "sentence": {"meaning": "one action saves it", "object": "receipt", "action": "is pulled into the phone and becomes a card"},
     "shot": "medium", "shot_to": "close", "focus": "receipt",
     "copy": ["Scan once"],
     "text_cues": [{"word": "Scan", "frame": 198, "style": "rise"}, {"word": "once", "frame": 214, "style": "marker"}],
     "interactions": [{"type": "click", "frame": 206, "target": "scan-button"}],
     "morph": {"from": "receipt", "to": "receipt card", "word": "once", "start_frame": 214, "end_frame": 244, "method": "tiles"},
     "transition_out": "match-cut", "carrier": "receipt card",
     "plate": "a kitchen counter at night, receipts on it",
     "has_object": true, "signature": true, "flow": false}
  ]
}
```

Fields: `scene` (continuous space id), `vo` (exact spoken words), `first_word_frame` (from words.json), `sentence`, `shot` (`wide`, `medium`, `close`, `extreme`), `shot_to` (optional), `focus` (a layer id), `copy` (the key words on screen), `text_cues` (word, frame, style), `interactions` (type, frame, target; typing adds `chars`), `morph`, `transition_out` (`push-in`, `pull-back`, `track-matte`, `match-cut`, `lens-pass`, `cut`), `carrier` (the object that carries the transition), `plate` (what it shows; replaced by a file path in the animatic stage), `has_object` (the lasting object is on screen), `signature` (exactly one beat), `end_card` (only the last beat; optional `logo_frame`), `flow` (only for a planned Flow clip). Sounds are not written here: `tools/sound_cues.py` places them from these frames.

## beats.md

For Qasim, short: one row per beat with time, what the object does, the shot, the morph or transition, and the key words. Under it: the lasting object, the signature moment, and the 3 plates.

## Checks (run them, paste the output)

```bash
python3 tools/check_beats.py beats.json --words captions/words.json
python3 tools/check_wordsync.py captions/words.json beats.json
```

Fix every FAIL until both say PASS. If a FAIL says the voice is wrong (a missing word, a pace problem), go back to the voice part of ad-finish; never bend the plan around a broken voice.

Then the viewer test, in your head: read only the `sentence.action` column from top to bottom. Does it tell the product's story without the voice? If not, change the actions, not the checks.

## Finish

No approval stop. Show beats.md and both PASS outputs, tick the stage in project.md, and say the next stage is `ad-animatic`.

## Hard rules

No music. No invented UI, numbers or logos for a real brand. No AI wording in copy. The voice and words.json are the clock: move the picture, never the word.
