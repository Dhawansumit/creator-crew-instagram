---
name: insta-plan
description: >-
  Plans the creator's Instagram week around the hours they really have: which
  days, which formats (Reels, carousels, stories), which idea on each day, the
  daily engagement block and about 10 accounts to engage with. Writes the plan
  to ~/.claude/creator/plan.md and turns it into a calendar file they can
  import. Use when the user says "plan my week", "content calendar", "what
  should I post this week", "posting schedule", "how often should I post", or
  "I have N hours for Instagram".
---

# insta-plan

**You get:** a week that fits the time they have, a `plan.md` every crew skill
can read, a `plan.ics` file for their calendar app, and a short list of
accounts to spend engagement time on.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator and the evidence

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Read `hours_per_week`, `posting_days` and `timezone`. If one is empty, ask
  for it and save it, for example
  `python3 ../crew/bin/crew.py profile set posting_days Tue, Thu, Sat`.
  Never assume a timezone.
- Read, if present: `~/.claude/creator/trends/instagram.md` (formulas working
  in the niche), `~/.claude/creator/stats/instagram.csv` (their own winners),
  `~/.claude/creator/instagram/review-notes.md` (the three changes from the
  last `insta-review`) and the existing `~/.claude/creator/plan.md` (keep any
  lines for other platforms).

## 2. Fit the week to the hours

Rough costs to start from (adjust once the user tells you their real pace):

| Piece | Rough time |
|---|---|
| Reel (script, film, edit, caption) | 1.5 to 3 hours |
| Carousel (copy, render, caption) | 1 to 2 hours |
| Story day | 10 to 20 minutes |
| Engagement block (comments, replies, DMs) | 15 to 30 minutes a day |

Take engagement time out first, then fill the rest. If the hours cannot cover
one post per posting day, post fewer days rather than rush. Two good posts beat
four thin ones. Say plainly what fits and what does not.

## 3. Choose the mix and the ideas

- Mix by job: Reels to reach new people, carousels to earn saves and shares,
  stories to keep current followers warm.
- Put the formula that is winning in the trend file, or their own best
  performer from stats, on the day their stats say is strongest. With no
  stats yet, use their `posting_days` as given.
- Apply each of the three review changes somewhere in the week and say where.
- One idea per slot, written as a working title a stranger would understand.
- Reuse one long piece if they have it: suggest `insta-repurpose`.

## 4. Write plan.md and the calendar

Write each slot as one line in `~/.claude/creator/plan.md`, using real dates
for the coming week and times in the profile's timezone:

```
2026-12-15 12:30 | instagram | reel | Why my glaze cracked (and the fix)
2026-12-17 19:00 | instagram | carousel | 4 kiln settings for beginners
2026-12-18 | instagram | story | Poll: which mug shape next?
```

A line without a time gets 09:00. Keep any other platforms' lines untouched.
Then build the calendar file:

```bash
python3 ../crew/bin/crew.py calendar ~/.claude/creator/plan.md
```

It writes `~/.claude/creator/plan.ics`. Use `--minutes 60` to block more time
per post, or `--default-time 18:00` for lines without a time. Show the
tool's output, including the timezone line.

## 5. Accounts to engage with

List about 10 accounts: a few bigger ones in the niche, a few at their own
size, a few just below. Take handles only from the trend file, from accounts
the user names, or from pages you can see with a browser tool. Never make up
a handle. For each, one line on why (same audience, active comments, likely
collaborator). Daily comments go through `insta-comment`.

## 6. Hand it over

Show the week as a table (day, time, format, idea, formula), then:

```
WEEK PLANNED
fits        N posts + stories in H of H hours
mix         N reels, N carousels, N story days
evidence    trends yes/no, stats yes/no, review changes applied N of 3
calendar    ~/.claude/creator/plan.ics (timezone)
engage      N accounts listed
next        insta-reel or insta-carousel for the first slot
```

Ask: **"Lock this week in, or move something?"**

On yes, log each slot as planned:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format reel --skill insta-plan \
  --status planned --date 2026-12-15 --first-line "Why my glaze cracked (and the fix)"
```

## Never

- plan more than the hours allow
- invent account handles, follower counts or best times
- overwrite another platform's lines in plan.md
- post anything: the user posts on the planned days
