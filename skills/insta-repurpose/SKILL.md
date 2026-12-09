---
name: insta-repurpose
description: >-
  Turns one long piece (a YouTube video, podcast episode, webinar, newsletter
  or blog post) into a week of Instagram Reels, carousels and stories that each
  make sense to someone who never saw the original. Finds clip-worthy moments
  in a timestamped transcript with the shorts tool. Use when the user says
  "repurpose this", "turn my podcast into reels", "clips from my video", "get
  a week of posts out of this newsletter", "content from my blog", or pastes a
  transcript or long article.
---

# insta-repurpose

**You get:** a week of Instagram pieces mined from one source, each with its
own hook, its own format and a reason to exist on its own, ready to go to
`insta-reel` or `insta-carousel` for the full draft.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `hours_per_week`, `posting_days`, `cta_keyword` and **How I
  sound**. Write in the profile language unless the request names another,
  even if the source is in a different language.
- Read `~/.claude/creator/trends/instagram.md` if it exists: those formulas
  decide which moments to lead with.

## 2. Take in the source

| They have | Do this |
|---|---|
| a transcript with timestamps (.srt, .vtt, Whisper .json) | run `shorts` (step 3), then read the full text |
| a video with no transcript | ask them to export captions from their editor or host first |
| a newsletter, blog post or show notes | read it and mark every claim, story, number and list |

Only use what the source says. If a number in the source has no context, keep
it out or flag it for the user to confirm.

## 3. Find the clips (transcripts only)

```bash
python3 ../crew/bin/crew.py shorts episode.srt --count 8 --min 15 --max 60
```

Show the list. It ranks by how well each window opens and stands alone, and
neighbouring windows can share the same opening line: keep only one of
those. A clip that needs tidying can go through
`python3 ../crew/bin/crew.py cuts episode.srt` for the filler and retakes to
trim in the editor.

## 4. Map the week

Pick 5 to 8 pieces, fewer if their hours are tight. Spread the jobs:

| Job | Best format | Where it comes from |
|---|---|---|
| Reach new people | Reel (a clip or a fresh script) | the boldest claim or the best story |
| Earn saves | carousel | any list, framework or step sequence |
| Spark replies | story with a poll or question | the most debatable point |
| Show proof | Reel or carousel | a before and after, a real result |
| Drive to the original | story with a link | last, once the week has warmed people up |

**The stand-alone test**: read each piece as a stranger who never saw the
source. If it needs "as I said in the episode" to make sense, rewrite it until
it does not.

## 5. Write a hook for each piece

Put one hook per line in `hooks.txt` and score Reel hooks, then carousel covers:

```bash
python3 ../crew/bin/crew.py hook hooks.txt --platform reel
python3 ../crew/bin/crew.py hook covers.txt --platform caption
```

Rework anything under 55 before it goes in the plan. Use different formulas
across the week.

## 6. Polish the plan

Save the week (piece, format, hook, three-line outline, source timestamp or
paragraph) as `week.txt`, then:

```bash
python3 ../crew/bin/crew.py polish week.txt --report -o week.txt
python3 ../crew/bin/crew.py check week.txt
```

Fix every flagged line by hand.

## 7. Hand it over

Show the week as a table, then:

```
WEEK FROM ONE SOURCE
source      title, length or word count
pieces      N reels, N carousels, N story days
clips       N from shorts, N rewritten
hooks       all 55+, N different formulas
human       score PASS
next        insta-plan to put these on dates, then insta-reel per piece
```

Ask: **"Schedule these, or swap a piece?"**

On yes, log each piece as planned:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format reel --skill insta-repurpose \
  --status planned --hook "Formula Name" --first-line "the hook" --notes "from: source title 12:40"
```

## Never

- post the same clip twice with a new caption and call it new
- make a piece that only works if they saw the original
- add claims or numbers the source does not contain
- use music or footage from the source that the user does not own
