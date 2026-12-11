---
name: shorts-reels-effects
description: Edit talking-head reels and shorts with 50 video effects (red-collage, split-headline, led-sign, logo-link, glass-widgets, checklist, liquid-glass-graph, messages, reject-stamp, lean-in and more), word-by-word captions and pause trimming. Effects track the speaker's face and can sit behind their head. Use when the user says "use shorts reels effects", asks to edit a talking-head video, add captions or cut pauses, or types an effect name (with or without a slash), for example "red-collage from 2 to 5s".
---

# Shorts Reels Effects

The user is usually not technical. Keep replies short, do the work for them, and never ask them to run commands themselves.

Paths below are relative to this skill's folder (the folder this SKILL.md is in); use its absolute path in commands. `PY` means `.venv/Scripts/python.exe` on Windows and `.venv/bin/python` on Mac or Linux.

Once this skill is on, a bare effect name is a command for the rest of the session: "glass-widgets at 4s" means run that effect. A leading slash is fine too.

## 1. First run: set up (once)

1. `ffmpeg` and `ffprobe` must be on the PATH. If missing, install them (Windows: `winget install ffmpeg`, Mac: `brew install ffmpeg`).
2. If `.venv` is missing: `python -m venv .venv`, then `PY -m pip install -q -r requirements.txt`. Python 3.10 to 3.13 works.
3. Run `PY scripts/fx.py --profile`. If it says `not set yet`, ask once for their name and Instagram handle and save them: `PY scripts/fx.py --profile "Their Name" "@theirhandle"`.

## 2. Work out what they want

- Video: the user drags the file into the chat, or gives a path. A vertical phone video works best.
- One effect: `red-collage from 3 to 6 seconds`: just that effect.
- Captions: "add captions": the `captions` effect over the whole clip, style `clean` unless they pick `bold`, `pill` or `grey`.
- Cut the pauses: "cut the pauses", "remove the silences": step 3.
- Full edit: "edit this", "make it a reel": the full edit recipe below.
- Match their words to the effect list. Unsure? Show them the list.

## 3. Cut the pauses (only when asked, or in a full edit)

`PY scripts/trim.py <video> <video-name>_trim.mp4`, then work on the trimmed file. Tell them how much time it saved. Do this before planning: every time after a cut moves.

## 4. Find the words (timing and captions)

`PY scripts/words.py <video>` prints each word with its time and saves `<video>.words.json`. Use it for "on the word X" or "when I say ...". Fix misheard names and numbers in the `.words.json` before rendering, keeping one entry per word. Short windows look best: 1.5 to 4 seconds per effect.

## 5. Draft, check, render

1. Write the plan next to their video as `<video-name>_effects.json`:
   ```json
   {"effects": [
     {"fx": "logo-link", "start": 0.0, "end": 2.0, "text": "anthropic|claude"},
     {"fx": "red-collage", "start": 4.6, "end": 7.2, "text": "EDIT", "lines": "ONE CLIP.|ZERO APPS."},
     {"fx": "captions", "style": "clean", "keywords": "claude"}
   ]}
   ```
2. Check frames first: `PY scripts/fx.py --plan <plan.json> <video> <folder>/check.png --still 1.2,5.0`, using the middle of each effect. Look at the PNGs yourself and fix text, timing or options if something covers the face, is cut off, unreadable, or two things fight for the same spot.
3. Render: `PY scripts/fx.py --plan <plan.json> <video> <video-name>_effects.mp4`. It keeps their voice and adds quiet sound effects (`--no-sfx` for none). Add `--width 2160` for 4K.
4. Tell them where the file is, and to watch it before posting.

A single effect needs no plan: `PY scripts/fx.py red-collage <video> <out.mp4> --start 3 --end 6 --text "EDIT" --opt key=value`.

## Full edit recipe

1. Cut the pauses, get the words, fix names.
2. Captions on, style `clean`, with `keywords` set to product names and numbers.
3. One effect every 3 to 6 seconds, 1.5 to 4 seconds each, landing on the spoken word. Hook: `logo-link` when two brands are named, otherwise `red-collage` or `led-sign`. Lists: `checklist` or `todo`. Numbers: `liquid-glass-graph`. Comparisons: `swipe` or `tier-list`. Punchlines: `reject-stamp`, `lean-in`, `impact-zoom`. Intros: `lower-third`. Polish: `film-look`, `focus-pull`, `handheld`, `light-leak` between points. Call to action: `comment-box`.
4. Never stack two big effects at once.

## The 50 effects

| Effect | What it does | Options (all optional) |
|---|---|---|
| `red-collage` | Black and white you, a giant red word behind, three lines slam in | `text` (red word), `lines` (with `\|`), `tag` |
| `split-headline` | A headline card slides down and pushes you to the bottom half | `text` (lines with `\|`), `hl` (highlighted word), `pill` |
| `headline-box` | A punch-in with a two-line headline, the second line in a white box | `text` (lines with `\|`), `zoom` |
| `cover-star` | You become a magazine cover, title behind your head | `text` (title), `lines` (with `\|`), `issue`, `color` |
| `led-sign` | The lights drop and a glowing LED sign types itself out behind you | `text` (lines with `\|`), `color`, `push` |
| `backdrop-word` | A giant word drops in behind you | `text`, `color` (hex), `font` (`bold` or `serif`) |
| `huge-strike` | One huge serif word wipes in behind your head, then a red line crosses it out | `text`, `at` (seconds into the effect when the strike lands, default 0.6) |
| `crayon-write` | A red crayon writes your word behind your head, then underlines it and flies off | `text` |
| `match-cut` | News pages cut on one word, locked in a red box behind your head | `text` (the word, default Claude), `color` |
| `logo-link` | Two real brand logos pop in beside your face, joined by a dashed line that runs behind your head | `text` (two brands with `\|`, e.g. `anthropic\|claude`), `label` (names under the tiles, with `\|`), `logo` (your own logo files with `\|`) |
| `glass-widgets` | Frosted glass widgets and mini artifacts float around your head, plus an Edited by Claude pill | `text` (big number), `name`, `handle`, `look` (`simple` for the 3-widget version) |
| `checklist` | A Claude task list under your chin: each step spins, then ticks green | `text` (`step::meta\|...`), `title` |
| `liquid-glass-graph` | A liquid glass card under your chin: a green graph climbs while the number counts up | `text` (label), `from`, `to` (e.g. `197K`, `59%`), `color` |
| `apple-toggles` | An iPhone settings card under your chin flips its switches on, one line at a time | `text` (rows with `\|`), `ticks` (seconds with `\|`), `color` |
| `messages` | iMessage notifications pop in one after another, creamy glass with a soft glow, stacking up above the bottom of the frame | `text` (messages with `\|`), `title` (default Messages), `y` |
| `todo` | A checklist card beside your head ticks off as you talk | `text` (items with `\|`), `ticks` (video seconds with `\|`), `title` |
| `comment-box` | An Instagram comment bar types a word and posts it | `text` (default EFFECTS) |
| `reject-stamp` | A big red stamp slams onto the screen | `text`, `color`, `angle`, `y` |
| `scribble` | Marker doodles draw themselves around you | `text` (label), `color` |
| `tape-label` | A level strip of yellow tape with your line lands on your chest, kept off your face | `text` |
| `pause-point` | Freezes the frame and points at you with a hand-drawn arrow | `text` (label), `color`, `label_x` |
| `reel-frame` | Your video shrinks into an Instagram reel card | `text` (handle) |
| `uninstall` | A glitchy uninstall bar breaks the frame apart | `text` |
| `countdown-flip` | A 3, 2, 1 flip clock above your head | `from` |
| `lineup` | Numbered tiles fan out in an arc above your head | `text` (tile names joined with `\|`) |
| `tier-list` | A tier list drops in and an item flies into S tier | `title`, `item`, `others` |
| `timeline` | A dark red film grade with an editing timeline, a REC timecode and a glowing playhead | `text` (title), `sub`, `tc` |
| `swipe` | A before and after slider sweeps across you | `grade` (the "after" look) |
| `wave-trim` | A dark panel above your head shows your voice; the red dotted silence on both ends collapses until only your words are left (a visual only: to really cut pauses, use step 3) | none |
| `lean-in` | A fast punch-in on one word | `zoom` (default 1.45, max 2), `speed` |
| `slow-push` | A slow cinematic push-in to your face while the room melts out of focus | `zoom` (default 1.6), `blur` |
| `locked-on` | Corner brackets snap onto your face, the camera follows you | `zoom` (default 1.35), `text` (tag) |
| `over-the-shoulder-zoom` | The camera pushes into one top corner and a see-through liquid glass graph pops beside your head (line climbs, number counts up), pulls back, then the other corner with a second, related bar graph. Your head stays in front | `text` (two labels with `\|`), `to` (two numbers with `\|`, e.g. `197K\|672K`), `zoom` (default 2.0) |
| `halftone-paper` | A cream paper page: you cut out bottom-right with a halftone shadow, your spoken words building at the top with red serif keywords | `keywords` (with `\|`), `text` (your own headline instead of your words), `scale`, `x` |
| `dot-reveal` | Your shot builds out of glowing dots, then snaps to the full picture | `color`, `cell` |

| `spotlight` | Kills the lights, keeps you lit | `text` (glowing word behind you), `color`, `push` |
| `moody` | A moody cinematic colour grade with a soft vignette | `grade` (`moody`, `bw`, `warm`, `cool`, `pop`), `vignette` |

### Pro finishing effects

Quiet effects a professional editor reaches for. Use them under or between the big ones.

| Effect | What it does | Options (all optional) |
|---|---|---|
| `film-look` | Cinema bars slide in, a film grade, soft halation and grain. Bars always sit on top of other effects | `bars` (default 0.1 of the height), `grain` |
| `focus-pull` | The room racks out of focus while you stay sharp, like a fast cinema lens | `speed` (seconds, default 0.6) |
| `lower-third` | A clean broadcast name strap wipes in beside you | `text` (name, default your profile name), `sub` (second line, default your handle), `color` (accent line), `y` |
| `impact-zoom` | A hard punch-in with a radial zoom blur and a quick flash on the hit word | `zoom` (default 1.3) |
| `light-leak` | A warm film light leak washes across the frame, good between two points | `color`, `strength` (default 0.75) |
| `handheld` | Subtle handheld camera drift, like a shoulder rig. Makes a locked-off shot feel alive | `amount` (default 1) |

### Effects that need your own material

Use these only when the user gives the material: reel covers or screenshots with `--images <folder>`, b-roll, or one screenshot.

| Effect | What it does | Options (all optional) |
|---|---|---|
| `noise` | Your reels pile up behind your head, one every quarter second | `images` (folder of screenshots or clips), `size` |
| `orbit` | Your reels circle your head: in front at the bottom, behind at the top | `images`, `count`, `speed`, `size` |
| `carousel-spin` | Your reels spin around you in a 3D carousel, then slow to a stop | `images`, `count`, `size`, `turns` |
| `phone-fan` | Your reels fan out like a hand of phones under a headline | `images`, `text` (lines with `\|`) |
| `place-in-grid` | You shrink into the centre tile of your 3x3 profile grid, then 8 reels pop in around you with view counts | `images` (folder of your reels or covers), `views` (9 counts with `\|`, the 9th is yours) |
| `broll-split` | B-roll on top with a price-tag sticker, you below | `images`, `text` (tag) |
| `card-drop` | You slide down and a floating card with a screenshot pops in above you | `image` (path to a screenshot), `fit` (`cover` to fill the card), `text` (shown if there's no image) |

`scripts/fx.py --list` shows every effect in the engine. The ones not listed above did not pass review and are not supported.
