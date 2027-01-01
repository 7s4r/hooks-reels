---
name: hooks-reels
description: Writes, scores and rewrites the hook (first 3 seconds) of a Reel, TikTok or YouTube Short, using the creator's own skip-rate data when available. Use it when the user asks for a hook, an opening line or a first frame, pastes a video script to open, or says a short video loses viewers at the start.
version: "1.3"
license: MIT
---

# Hooks for short videos

Goal: more people stay past the first 3 seconds, and the video keeps the promise the hook makes. A good hook improves the odds. It does not guarantee views, so never say it will.

## Workflow

1. **Frame it.** From the request, work out the topic, the audience, the language and what the video really shows. Ask one question only if the topic is missing. Write in the audience's language, with local idioms.
2. **Find the concrete detail.** Look in the script for an object, a gesture, a visible mistake or a sourced number. If there is none, suggest one and say it is a suggestion.
3. **Use the creator's data if there is any.** See "Learn from the account's numbers". Skip this step when there is none.
4. **Write 3 variants**, each from a different formula. Start with `references/formulas.md` (20 formulas that show something on screen). If none fits, open `references/formulas-100.md` (100 formulas in 10 psychology triggers) and respect its "Only if" lines. When the user gives a script, also suggest one re-hook from `references/phrases-20.md` for around second 5.
5. **Run the checklists** (hook, then first frame and length, then pace, loop and safe zone when there is a script or a video) and rewrite whatever fails.
6. **Recommend one**, with the reason in one sentence, and say how to test it.

## Output

For each variant:

- **Voice**: 12 words at most, spoken in under 3 seconds
- **On-screen text**: 3 to 7 words that add to the voice instead of repeating it
- **First frame**: what is visible at second 0, already in action, with no logo or intro
- **Formula**: its name, or its ID for the list of 100
- **Re-hook** (when there is a script): the phrase and the second where it goes

To fix an existing hook, first say in one sentence what makes people leave, then give the 3 variants.

## Hook checklist: every answer must be yes

1. Does it make sense with the sound off, to someone who has never heard of the brand?
2. Is there one precise thing to look at, rather than a vague threat or promise?
3. Does it open a question that the video answers?
4. Is the product name left out of the first sentence, unless this audience already looks for it?
5. Is every number, quote and result true, with a source?
6. Does the first frame show the subject of the sentence?

## First frame and length checklist

If the user has their own video rules, read them first: they win over this list.

1. **Something to look at**: frame 0 shows a face or two things to compare. Never an empty background, a logo or a title alone.
2. **Words already there**: one complete phrase of 3 to 7 words is on screen at frame 0. It does not wait for an animation or for word-by-word captions, which often show only "You get this" at that point.
3. **Muted test**: frame 0 alone shows what is odd or interesting.
4. **Length**: about 15 seconds, or less if the story is over sooner. That is roughly 30 to 35 spoken words in all.
5. **Product last**: the brand appears only in the final seconds.

A strong format to try first: "Which one is real?", with a person, their double and a twist. Use fictional or AI-generated people, and label them.

When the video file exists, check the file and not the script: extract the real first frame and read the real duration, for example with `ffmpeg -i video.mp4 -frames:v 1 frame0.png` and `ffprobe video.mp4`. If you can't open the file, say that this check is still to do.

These are starting points to test on the account, not proven laws.

## Pace, loop and safe zone checklist

Use it when there is a script or a video file. These are practical guides, not guarantees, and the user's own video rules win over them.

1. **Pace**: no shot lasts more than 4 seconds without a visible change (a cut, a zoom, a new element). Flag each shot that is too long, with the second where it starts.
2. **Loop**: the last line picks up a word or an image from the hook, so that the end leads back to the start. Skip it if it sounds forced or weakens the call to action.
3. **Safe zone (1080 x 1920)**: keep text, faces and logos between y = 270 and y = 1250, at least 65 px from the left edge and 230 px from the right edge, where the buttons are. The top, bottom and left margins (14%, 35% and 6%) are the ones third-party guides give for Reels ads, and the right margin is a cautious estimate. They are not confirmed for organic Reels or other platforms, so check the preview on a phone.

## Learn from the account's numbers

Use figures from a connected analytics tool, an export or a screenshot. Never estimate them.

1. Sort by skip rate or 3-second retention first, then by shares per view. Views alone do not judge a hook.
2. Compare the best videos AND the worst. Studying only the winners does not show what makes the difference.
3. Read the spoken opening and the first frame when you can. A caption is not always the hook: say so if captions are all you have.
4. Under about 1,000 views per video, call the result a lead to test, not a rule.
5. Show the user a short table (opening, skip rate, shares per view) and at most 3 leads.

## Test it properly

Same video, same length, only the hook changes: voice, text and first frame. Publish at the same time of day a few days apart, or use the platform's trial feature if the account has one. Compare skip rate, not views.

## Never

- Invented results, testimonials, follower counts or statistics.
- "90% of people...", "nobody talks about this" or "secret" without proof, even when a formula or phrase in the lists suggests it.
- Telling viewers that something happened to them when nothing shows it. Write "may", or show an example.
- A real person, account or brand presented as fraudulent. Use a fictional example and label it.
