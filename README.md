# hooks-reels

An agent skill that writes, scores and rewrites the first 3 seconds of a Reel, TikTok or YouTube Short.

- 3 variants per request: voice, on-screen text, first frame
- 120 formulas: 20 visual ones, plus 100 sorted by 10 psychology triggers
- 20 retention phrases, sorted by where they go in the video
- A hook checklist, a first frame and length checklist, and a pace, loop and safe zone checklist
- Learns from the creator's own skip rates, best and worst videos alike
- No invented numbers, no fake testimonials, no promise of virality

## Install

Copy this folder into `.claude/skills/hooks-reels/`, or load `SKILL.md` in any agent that reads skills.

## Use

> Give me 3 hooks for a reel about cleaning a coffee machine.

> This reel loses people at the start. Here is the script. Fix the opening.

## Changelog

- **1.3**: pace, loop and safe zone checklist (no static shot over 4 seconds, an ending that echoes the hook, margins for text on a 1080 x 1920 frame)
- **1.2**: 100 formulas by psychology trigger (from rediumvex/viral-hooks-skill, MIT) and 20 retention phrases by position
- **1.1**: first frame and length checklist (a face or a comparison at frame 0, a complete phrase on screen, about 15 seconds, product last), checked on the video file itself
- **1.0**: first version

## Licence

MIT. The 100 formulas come from [rediumvex/viral-hooks-skill](https://github.com/rediumvex/viral-hooks-skill), also MIT: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
