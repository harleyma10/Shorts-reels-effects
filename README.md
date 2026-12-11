# Shorts Reels Effects

35 video effects for talking-head reels and shorts, made to run inside Claude Code. Drop in your video, type an effect name, and Claude edits the clip: text behind your head, glass widgets, LED signs, checklists, punch-ins and more. Also does word-by-word captions and pause trimming.

By **Harley Digital** ([@harley.digital](https://www.instagram.com/harley.digital/)). Full guide: [harley.digital/guides/shorts-reels-effects](https://harley.digital/guides/shorts-reels-effects)

![All 35 effects](assets/preview.jpg)

## Install

Paste this into Claude Code:

> Install the skill from github.com/harleyma10/Shorts-reels-effects into ~/.claude/skills/shorts-reels-effects

Or in a terminal, then restart Claude Code:

```
git clone https://github.com/harleyma10/Shorts-reels-effects ~/.claude/skills/shorts-reels-effects
```

The first time you use it, Claude installs the Python packages (about 2 minutes) and asks for your name and handle.

## Use

Drag a talking-head video into Claude Code and type an effect name with the timing:

```
use shorts reels effects
red-collage EDIT from 0 to 3s
led-sign "CLAUDE EDITS" when I say Claude
checklist of the edit steps at 8s
```

Or ask for everything at once: `edit this into a reel` cuts the pauses, adds captions and puts effects on your key words.

## Needs

- Claude Code
- Python 3.10 to 3.13 and `ffmpeg` (Claude installs them if missing)

## Credits

Effects engine by Vibha Ramprakash (claude-video-effects, MIT). Captions, pause trimming, sound effects and several effects by Adam Digital ([claude-reel-effects](https://github.com/adamgodigital/claude-reel-effects), MIT). This version picks and tunes the effects that held up in testing, and adds Windows setup. See `LICENSE`.

Fonts in `fonts/`, models in `models/` and brand logos in `assets/logos.json` keep their own licences (`fonts/*.txt`, `models/NOTICE.md`). Logos are trademarks of their owners.
