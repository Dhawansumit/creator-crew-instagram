---
name: insta-caption
description: >-
  Writes the caption that sits under an Instagram post or Reel: an opening line
  that works inside the roughly 125 characters shown before "more", a search
  keyword in the visible part, 3 to 5 specific hashtags and exactly one call to
  action, all checked with the preview tool. Use when the user says "write a
  caption", "caption for this reel", "what do I put under this post", "fix my
  caption", "which hashtags", or has a finished Reel or carousel and no text.
---

# insta-caption

**You get:** a caption ready to paste, where the part people see before
tapping "more" does real work, the phrase people search for is visible, the
tags are few and relevant, and there is one ask, not four.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `emoji`, `cta_keyword`, `link`, the **How I sound** samples
  and **Words I never use**. Write in the profile language unless the request
  names another.
- Run `python3 ../crew/bin/crew.py log list --platform instagram --last 5`. If
  the Reel or carousel this caption belongs to is there, keep its hook formula
  in mind so the caption adds to it instead of repeating it.

## 2. Pin down three facts

If any of these is unclear, ask them together in one message:

> What is the post (paste the script or slides, or describe it)? What one
> thing should a viewer do after reading? Which words would someone type into
> Instagram search to find this?

The search phrase matters: Instagram search reads captions, so a plain
description of the topic ("sourdough for beginners", "knee pain after
running") should appear naturally in the first two lines.

## 3. Two openings, scored

The opening is the first line. It has to make sense on its own and fit the
visible window. Do not repeat the Reel's spoken hook word for word: give a
second angle (the number, the surprise, who it is for). Write two openings
from different formulas in `../crew/data/hooks.json`, one per line, and score:

```bash
python3 ../crew/bin/crew.py hook openings.txt --platform caption --detail
```

Keep the winner. Under 55 usually means the point is fuzzy, so ask what the
post actually proves before rewording.

## 4. Build the caption

| Block | Holds | Size |
|---|---|---|
| Opening | the winning line | inside the visible window |
| Keyword line | the search phrase plus why it matters to the reader | one sentence |
| Body | the useful part: steps, the story, the real numbers | short paragraphs |
| Ask | one action | one line |
| Tags | 3 to 5 hashtags | last line |

- **One ask.** If they are giving something away and `cta_keyword` is set, use
  "Comment WORD". Otherwise pick one of save, share with someone, or follow.
- **Links.** Caption links are not clickable. Say "link in bio" only if the
  profile has a `link`.
- **Hashtags.** 3 to 5: one for the topic, one for the audience, one narrow
  niche tag. Skip giant tags that describe nothing (#reels, #love).
- **Length.** A light Reel needs two or three lines. A carousel people save
  can carry a longer body. Instagram caps captions at roughly 2,200 characters.
- Emoji only as the profile's `emoji` field allows. Missing proof stays
  `{{your number}}`.

## 5. Preview the feed view

```bash
python3 ../crew/bin/crew.py preview caption.txt --platform instagram \
  --keywords "sourdough,beginner"
```

Show the box. Fix every `FIX` and `WARN` (warm-up opening, first line past the
cut, keyword hidden, too many tags, no ask found) and run it again until every
line says `ok`.

## 6. Polish

```bash
python3 ../crew/bin/crew.py polish caption.txt --report -o caption.txt
python3 ../crew/bin/crew.py check caption.txt
```

Rewrite anything flagged for a human edit by hand, then check again. PASS is
68 or higher.

## 7. Hand it over

Show the caption in a code block exactly as it should be pasted, the preview
box, then:

```
CAPTION READY
opening     [formula] score / band
visible     NNN chars, keyword shown yes/no
tags        N
ask         the one action
human       score PASS
next        insta-replies once comments arrive
```

Ask: **"Paste this, or change something?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format caption --skill insta-caption \
  --hook "Formula Name" --first-line "the opening line"
```

## Never

- spend the visible window on a greeting or a warm-up sentence
- stack two or more asks in one caption
- use tags that have nothing to do with the post
- invent results, clients or numbers
- post anything: the user pastes and posts
