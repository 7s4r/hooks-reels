# hooks-reels

An agent skill that writes, scores and rewrites the first 3 seconds of a Reel, TikTok or YouTube Short.

- 3 variants per request: voice, on-screen text, first frame
- 20 formulas, a hook checklist, and a first frame and length checklist
- Learns from the creator's own skip rates, best and worst videos alike
- No invented numbers, no fake testimonials, no promise of virality

## Install

Copy this folder into `.claude/skills/hooks-reels/`, or load `SKILL.md` in any agent that reads skills.

## Use

> Give me 3 hooks for a reel about cleaning a coffee machine.

> This reel loses people at the start. Here is the script. Fix the opening.

## Changelog

- **1.1**: first frame and length checklist (a face or a comparison at frame 0, a complete phrase on screen, about 15 seconds, product last), checked on the video file itself
- **1.0**: first version

## Licence

MIT
