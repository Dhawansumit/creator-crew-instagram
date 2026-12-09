---
name: insta-story
description: >-
  Plans one day of Instagram Stories as a short sequence of frames with one
  goal, picks the right interactive sticker for each job (poll, quiz, slider,
  question box, link), and sets up the frame that turns a viewer's reply into a
  DM conversation they started. Use when the user asks for stories, "what
  should I post on my story today", "story ideas", "story sequence", "how do I
  use polls", "get more story replies", or "sell on stories without being
  pushy".
---

# insta-story

**You get:** today's story sequence frame by frame, with the text overlay for
each frame, the sticker that does each job, and one frame built to start a
conversation in the DMs.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `emoji`, `offer`, `cta_keyword`, `link` and the **How I
  sound** samples. Write in the profile language unless the request names
  another.
- Run `python3 ../crew/bin/crew.py log list --platform instagram --last 5` to
  see what they posted recently. Stories that point back to a fresh post
  give it a second wave.

## 2. Pick the day's one goal

Ask, if it is not obvious: what is happening in your work today, and what do
you want from your viewers this time? Then choose one goal:

| Goal | The day feels like | Ends with |
|---|---|---|
| Warm up | behind the scenes, a small opinion | a poll or slider |
| Teach | one tip shown, not told | a quiz |
| Listen | asking what they struggle with | a question box |
| Offer | a result, then the thing that produced it | a reply prompt or link |

One goal per day. An "offer" day works best after a few days of the others.

## 3. Match the sticker to the job

| Sticker | Its job | Use it when |
|---|---|---|
| Poll | a one-tap opinion, the easiest way in | you want many quick taps or to test two ideas |
| Slider | how strongly they feel | the answer is a feeling, not a choice |
| Quiz | teach while they guess | you have a fact most people get wrong |
| Question box | collect their words | you need future topics or objections |
| Link | send people somewhere | one destination, near the end, at most once a day |

Rule of thumb: the sticker with the lowest effort goes first (poll, slider),
the one that asks most (question box, link) goes last.

## 4. Write the sequence

Draft 4 to 7 frames. For each: what is on screen (a clip, a photo, plain
text), the overlay text, and the sticker if any.

- Frame 1 says why to keep tapping, in under 10 words.
- Show real work: a hand on the tool, the messy desk, the actual screen.
- Overlay text stays short: people tap through fast.
- Missing proof stays `{{your number}}`. Never invent a result to fill a frame.

## 5. Build the DM opener

Story replies arrive as DMs, so one frame should invite a typed reply the
viewer chooses to send. Two honest patterns:

- **Reply for it.** "Reply SHELF and I'll send you the shelf plan." Use the
  profile's `cta_keyword` if it fits.
- **Tell me yours.** "What is your worst client email this week? Reply and
  I'll answer a few tomorrow."

When replies arrive, hand the thread to `insta-dm`, which drafts the answers
and tracks them. The viewer moves first: never message people just because
they viewed.

## 6. Polish the words

Put every overlay line and the DM prompt into `story.txt`, then:

```bash
python3 ../crew/bin/crew.py polish story.txt --report -o story.txt
python3 ../crew/bin/crew.py check story.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 7. Hand it over

Show the frames as a table (frame, on screen, overlay, sticker), then:

```
STORIES READY
goal        warm up / teach / listen / offer
frames      N, stickers: poll, quiz, ...
dm opener   frame N, keyword or question
human       score PASS
next        insta-dm when replies come in
```

Ask: **"Post these today, or change a frame?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format story --skill insta-story \
  --hook "goal: listen" --first-line "frame 1 overlay text"
```

## Never

- put three stickers on one frame
- add a link sticker on every frame or every day of the week
- message viewers who did not reply or interact
- post anything: the user records and posts
