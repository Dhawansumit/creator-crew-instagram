---
name: insta-trends
description: >-
  Finds what is actually working in the creator's Instagram niche right now:
  collects 10 to 30 Reels (by browsing if a browser tool is available, or with
  the user), ranks each by how far it beat its own account's usual views, names
  the hook formula behind the winners and saves a trend file every other
  Instagram skill reads. Use when the user asks "what's working in my niche",
  "find viral reels", "trend research", "what should I copy", "swipe file",
  "competitor research", or "why do their reels pop off".
---

# insta-trends

**You get:** a ranked list of Reels that beat their own account's normal by
the widest margin, the formulas behind them, and a saved trend file at
`~/.claude/creator/trends/instagram.md` that `insta-reel`, `insta-carousel`
and `insta-plan` read automatically.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `audience` and `language`. Look for Reels in the language the
  creator posts in.
- If a trend file already exists and is under two weeks old, show it and ask
  whether to refresh it or use it as it is.

## 2. Pick where to look

Agree on 5 to 10 accounts in the niche, mixed in size. Small accounts matter
most: a Reel that did 20 times its account's normal on 3,000 followers tells
you more than a celebrity's average post. Good sources: accounts the creator
already watches, the niche's hashtags, and the Reels tab of Instagram search
for their keyword.

## 3. Collect 10 to 30 Reels

**With a browser tool** (for example Claude in Chrome), open the public pages
the user is already signed in to and read the numbers on screen. Never ask for
or type a password, and stop if Instagram shows a login wall or a robot check:
hand those steps back to the user.

**Without one**, walk the user through it: open an account's Reels tab, note
the view counts on the latest 9 to 12 Reels, and send them to you.

For each Reel record one row in `reels.tsv` (tab separated):

```
account	followers	median	views	hook	url
@clayandkiln	6200	2100	58000	I priced my mugs wrong for two years	https://...
```

- `median`: the middle view count of that account's recent Reels. Work it out
  from the numbers you collected; it is the fair baseline.
- `hook`: the first spoken line or the first screen text, word for word.
- Unknown median? Leave it empty. The tool falls back to views per follower
  and marks it with a star as a weaker baseline.
- Never estimate a view count you did not see.

## 4. Rank them

```bash
python3 ../crew/bin/crew.py trends reels.tsv --platform instagram --save
```

Show the table. By default it keeps Reels at 2x their baseline or more; use
`--min 3` when the list is long and you want only the clearest outliers.
Rows marked `unclassified` matched no formula in `../crew/data/hooks.json`:
read those hooks yourself and name the pattern.

## 5. Read the pattern

Look past the hook text. For the top five, note what they share:
- the formula (which appears most in **Formulas that are working**)
- the length band and the format (talking head, screen recording, hands only)
- the promise: a number, a mistake, a contrarian claim, a reveal
- what the viewer gets by the end

Write three formulas in plain words the creator can reuse, each with one
example line in their voice and niche. Mark which ones the creator has never
tried, using `python3 ../crew/bin/crew.py log list --platform instagram`.

## 6. Hand it over

```
TRENDS SAVED
reels       N collected, N at 2x or more
top         N.Nx  [formula]  @account
formulas    Formula A (N), Formula B (N), Formula C (N)
untried     the formula they have not used yet
saved       ~/.claude/creator/trends/instagram.md
next        insta-reel on the top formula, or insta-plan for the week
```

Ask: **"Want a Reel built on the top formula?"**

On yes, log the research so `insta-review` can later compare it with results:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format research --skill insta-trends \
  --status research --hook "Top Formula" --notes "N reels, top N.Nx"
```

Then start `insta-reel` with that formula.

## Never

- rank by raw views (big accounts always win on views and teach nothing)
- copy a hook word for word: reuse the structure, write new words
- invent or round up numbers you did not see
- log in, bypass a login wall or solve a robot check for the user
