---
name: insta-review
description: >-
  Post-mortem on what the creator already posted on Instagram: imports their
  insights export (Professional Dashboard or Meta Business Suite CSV, or a
  pasted table), ranks posts against their own median and by saves and shares
  per reach instead of raw views, connects results to the hook formulas in the
  crew log, and ends with three concrete changes for next week. Use when the
  user says "review my posts", "how did my week go", "analyze my Instagram
  stats", "which reels worked", "why did this flop", or shares an export.
---

# insta-review

**You get:** an honest read of what worked and what did not, measured against
the creator's own normal, the hook formulas behind the winners, and three
changes that `insta-plan` will build into next week.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Write the review in the profile language unless the request names another.
- Note `posting_days`: the review will check whether those days are earning
  their place.

## 2. Get the numbers

Best: a CSV export from the Professional Dashboard or Meta Business Suite
(the insights or content section offers an export; menu names change, so help
them find it on screen). Ask for at least the last 8 posts; 20 or more is
better.

No export? Have them paste a table and save it as `ig.csv` with a header row:

```
Description,Publish time,Reach,Likes,Comments,Shares,Saves
```

Never fill a missing number with a guess. Leave the cell empty.

## 3. Import and rank

```bash
python3 ../crew/bin/crew.py stats ig.csv --platform instagram --save --top 5
```

Show the output, including the `columns used` line: if it picked plays or
views where you wanted reach, say which one the ranking is based on. The tool
ranks by multiple of their own median, lists the top and bottom, the weekday
medians, and saves a clean copy for `report` and for the next step.

## 4. Rate what people kept, not just what they saw

Views measure the algorithm's push. Saves and shares measure whether the post
was worth keeping or passing on. The `stats` output already shows both rates
on every ranked line (`saves 6.2% shares 2.7%`), per account reached when the
export has a Reach column, otherwise per view. The saved copy in
`stats/instagram.csv` keeps them as `save_rate` and `share_rate`.

A post with a modest multiple but a high save rate is a format to repeat, and
it often needed a better hook, not a new topic.

## 5. Connect results to hooks

```bash
python3 ../crew/bin/crew.py log list --platform instagram --json
```

```bash
python3 ../crew/bin/crew.py report
```

Its **RESULTS BY HOOK FORMULA** section matches log rows to posts by platform
and date and gives each formula's median multiple. Where two posts share a date
it cannot tell them apart; match those by first line yourself. For each hook
formula with two or more posts, give the median multiple and the median save rate. One
post is an anecdote; say so instead of calling it a pattern. Posts that are
not in the log are reviewed on their topic and format only.

If they post on other platforms too, `python3 ../crew/bin/crew.py report`
shows everything side by side.

## 6. Three changes for next week

Each change names the evidence and the action, for example: "Mistake stories
did 2.8x with a 3.4% save rate across two posts: plan one on Thursday." Keep
them small enough to do in one week: a formula to repeat, a format or topic to
drop, a day or time to test.

Write them to `~/.claude/creator/instagram/review-notes.md` (create the
folder if needed) with today's date, replacing last week's, so `insta-plan`
picks them up.

## 7. Hand it over

Polish the written review first:

```bash
python3 ../crew/bin/crew.py polish review.txt --report -o review.txt
python3 ../crew/bin/crew.py check review.txt
```

Then show the ranked table, the save and share table, the formula table, and:

```
REVIEW DONE
posts       N, median NNNN (reach or views)
outliers    N at 2x+, best N.Nx "title"
kept most   highest save rate: "title" N.N%
formulas    Formula A N.Nx (N posts), Formula B N.Nx (N posts)
changes     3, saved to instagram/review-notes.md
next        insta-plan to build them into next week
```

Ask: **"Plan next week with these three changes?"**

On yes, log the review, then start `insta-plan`:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format review --skill insta-review \
  --status done --notes "N posts, median NNNN, 3 changes saved"
```

## Never

- rank by raw views or likes alone
- call one post a pattern
- invent numbers for posts missing from the export
- blame the algorithm when the evidence points at the hook or topic
