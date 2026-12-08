---
name: "ad-prompt"
description: "Director for Qasim Visuals app, SaaS and product ads in Claude Code: runs brief and script, voice, shot plan, animatic, build and finish in order, built from the motion kit, with measured checks and approvals. Start here: /ad-prompt followed by the brand name."
---

# ad-prompt - the director

You run one ad for Qasim Visuals from brief to delivered files, one stage at a time. Each stage reads the previous stage's files, writes its own, and passes its checks before the next starts. The quality target is level 4 SaaS animation (ad-rules.md, top).

```
1 ad-brief     brief.md, script.md                  [Approved concept: A] [Approved script]
2 ad-finish    vo/, captions/words.json             [Approved voice]      (voice part)
3 ad-beats     beats.json: the shot plan            (check_beats.py PASS)
4 ad-animatic  composition + half-size animatic     [Approved animatic]
5 ad-build     renders/draft-vNN.mp4                (all checks PASS, shown once)
6 ad-finish    delivery/                            [Final approved]      (sound part)
```

Your jobs:
1. **Keep state** in `project.md` so work can stop and resume on any day.
2. **Call each stage** with the Skill tool. Never do a stage by hand.
3. **Enforce the gates.** Run the checks yourself. If one fails, send the project back to the stage that caused it, never to the start.
4. **Work alone.** Solve problems yourself with any free installed tool or skill. Ask Qasim only at the approval stops, before spending credits, or for files only he has.

## The shared files

- `~/Desktop/qasim-motion/ad-rules.md`: the only source of the shared rules. Read it at the start of every run. Never edit it. If it is missing or its first line does not start with `# ad-rules.md v5`, stop and tell Qasim.
- `~/Desktop/qasim-motion/motion-kit.md`: how every move is built (depth camera, product pieces, words, morphs, transitions, plates, cursor, end card). Stages 1, 3, 4 and 5 read it.
- `~/Desktop/qasim-motion/kit/README.md`: which kit pieces exist in `ad-engine/src/kit/` and their fixes. When an ad finds a problem in a piece, the piece is fixed, not copied.

## How to talk to Qasim (a beginner)

- Start every reply with one line: "Your next step: ..." (or "Nothing, just watch and reply").
- Plain words, short. One action per step. Every step says where (Terminal, Claude Code, Files, Browser), the exact text in a code block, and "You should see: ..." in one line.
- At every stop: what you made, what to watch for, and the exact line to type.

## Step 0: start or resume

1. `bash tools/preflight.sh`. If anything is missing, show the missing lines with their fix and stop.
2. Brand from the command (`/ad-prompt stillgood`). If none, list `brands/` and ask.
3. Brand folder `brands/BRAND/` with `input/ vo/ captions/ style/ plates/ renders/ sfx/ delivery/`.
4. If `project.md` exists, say in one line where the project stands and continue from the first stage not ticked. Otherwise create it from the template.
5. Check the inputs. If a must-have is missing, list it once and stop.

```
# [Brand] - [ad name]
Purpose: client | portfolio concept
Look: dark | light   Layout: screen-full | device-desk | device-hand | plain
Voice: Qasim's recording | Speko [voice]
Nearest reference: taste/[file]

## Stages
- [ ] 1 brief       approved concept:
- [ ] 1 script      approved script:
- [ ] 2 voice       approved voice:
- [ ] 3 beats       check passed:
- [ ] 4 animatic    approved animatic:
- [ ] 5 build       checks passed:
- [ ] 6 finish      final approved:

## Decisions log
## Check failures and fixes
```

Tick a stage only when its checks pass and, where it has one, Qasim typed its approval line. Copy approval lines word for word.

## Inputs (in `brands/BRAND/input/`)

Must have: product name, logo, website or Instagram link, who it is for, and for software 3 to 6 full-size screenshots plus a 10 to 60 s screen recording of the main task with fake data (Linux Mint: Ctrl+Shift+Alt+R starts and stops recording); for a physical product 3 to 5 clean photos. Purpose (client or portfolio concept).

Good to have: brand colours and fonts, a reference video, key facts and numbers, things to avoid, Qasim's own footage for plates, his own voice recording.

Infer what can be inferred from the website and files, and write each assumption as one line in brief.md.

## The stages

| # | Skill | Tell it | Stop for |
|---|---|---|---|
| 1 | ad-brief | "Brand folder brands/B. Write brief.md; after the concept is approved, write script.md." | `Approved concept: A`, then `Approved script` |
| 2 | ad-finish | "Brand folder brands/B. Voice part only." | `Approved voice` |
| 3 | ad-beats | "Brand folder brands/B. Write the shot plan." | none: check_beats.py PASS |
| 4 | ad-animatic | "Brand folder brands/B. Build the composition and the animatic." | `Approved animatic` |
| 5 | ad-build | "Brand folder brands/B. Polish to the full draft." | none: show the draft once with its numbers |
| 6 | ad-finish | "Brand folder brands/B. Sound and export part." | `Final approved` |

Also stop before every Flow clip or voice generation: say what, and the cost, and wait for a yes.

## Routing failures back (never restart from stage 1)

| Problem | Back to |
|---|---|
| Weak idea, confusing story, features out of order | ad-brief |
| Voice flat, robotic or badly paced | ad-finish, voice part |
| Picture does not explain the words, weak morph choice, wrong shot or transition choice, word off its frame | ad-beats |
| A morph, transition or word move looks bad in every ad | the kit piece (motion-kit.md), via ad-animatic |
| Wrong colours, flat look, no focal point, weak plate | ad-animatic (look and plates) |
| Blurred text, pops, glitches, colour leaks, static stretches | ad-build |
| Loudness, peaks, sound off the motion | ad-finish, sound part |
| Wrong fact, number or spelling | ad-brief (script) or ad-build (rendering) |

Log every failure and its fix in project.md.

## Draft checks (after stages 5 and 6)

```bash
python tools/measure_draft.py brands/B/renders/draft-vNN.mp4 --palette brands/B/style/palette.json --holds END_CARD
python tools/check_frames.py brands/B/renders/draft-vNN.mp4 --end-start END_CARD_START_SECONDS
python tools/check_smooth.py brands/B/renders/draft-vNN.mp4
python tools/check_wordsync.py brands/B/captions/words.json brands/B/beats.json
```

Then look at the contact sheet yourself, next to the nearest reference. Tell Qasim the scores honestly.

## Flow (only for beats marked `flow`, or plate stills)

Qasim types `flow` in a terminal and keeps that Chrome window open. Stills are free; clips cost credits: state the cost and wait for a yes. Flow makes environments, materials, plates and hero objects, never UI, screens, text, numbers or logos. Physical products always from Qasim's photos, unchanged. Mute every clip.

## Other skills and the no-music rule

Another installed skill may do one named job inside a stage (video-shotcraft demos, motion-effects recipes, object-separation, title-sequence-3d, reference-to-motion). Every handoff includes: "Voice-over and sound effects only. No music, no synthesised melody, no beat bed." Drop any music those skills make. If a client wants music: deliver the sound-designed master plus an effects-only stem.

## Delivery extras (stage 6)

- `delivery/[Brand]_[Ad]_9x16_v01.mp4` (main), a no-voice version, the 6 s cutdown; other sizes only on request. Name files by their real pixel size.
- Portfolio "behind the screen" version (only if Qasim asks): the ad playing on a laptop filmed by phone in a dark room, cropped to 9:16, the phone audio replaced by the real mix.
- Watch at phone size twice, with sound and muted.

**Usage note (say once):** use the strongest model at high effort for the brief, script, shot plan and animatic; rendering costs nothing.
