---
name: insta-niche
description: >-
  Helps someone choose what their Instagram account should be about. Asks a few
  questions about interests, skills, time and goals, proposes three to five
  niche options, checks each one against real Reels that are outperforming
  right now, recommends one, and hands over ten starter Reel ideas with scored
  hooks. Use when the user says "help me pick a niche", "what should I post on
  Instagram", "I want to start an Instagram page", "is this niche good",
  "faceless Instagram ideas", or seems unsure what their account is for.
---

# insta-niche

**You get:** an account direction you can keep up week after week, backed by
Reels that are working right now, plus ten first Reel ideas ready for
`insta-reel`.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

`python3 ../crew/bin/crew.py profile --json`. If a niche is already set, ask
whether to test a new direction or sharpen the current one. No profile yet is
fine: this skill can come first and fill the profile at the end.

## 2. Ask five questions, in one message

1. What topics could you post about every week for a year without running dry?
2. What do people compliment you on or ask you about?
3. How many hours a week can you give to Instagram?
4. Face on camera, voice only, or faceless (text, hands, screen, B-roll)?
5. What should the account do for you in a year: income, customers for a
   business, a personal brand, or fun?

Note their language and where their audience lives, from the profile or by asking.

## 3. Propose three to five niches

Specific enough to picture the first ten Reels: not "food" but "15-minute
vegetarian dinners for shift workers".

One card per option:

```
NICHE      name, in one line
FOLLOWER   who follows, and what they want from the account
FORMATS    Reels, carousels, Stories: which carry this niche
FIT        why this suits the creator's answers
MONEY      realistic paths (brand deals, affiliate links, own product, services)
EFFORT     hours per post for this creator's setup; faceless friendly or not
```

Describe how a niche can earn. Never promise what it will earn.

## 4. Check each niche against real evidence

Demand shows up as Reels that beat their own account's usual views. For each
niche, collect 5 to 10 recent Reels into a TSV with the header:

```
account	followers	median	views	hook	url
```

(`median` is the account's typical Reel views, `hook` the first line spoken or
shown.) With a browser tool, search the niche's hashtags and keywords yourself;
otherwise ask the user to paste what they find. Then rank:

```bash
python3 ../crew/bin/crew.py trends niche-a.tsv --platform instagram --min 1.5
```

Note per niche: outliers above 2x, the smallest account that broke out (room
for newcomers), and the hook formulas that repeat.

## 5. Score and recommend

| Niche | Demand | Room for newcomers | Fit | Money paths | Can post 3x a week for a year? | Total |
|---|---|---|---|---|---|---|

Score 1 to 5 each. Recommend one in two sentences and name the runner-up. If
the evidence is thin everywhere, say so and suggest a two-week test: three
Reels in each of the top two niches, compared with `insta-review`.

## 6. Ten starter ideas

Ten Reel ideas for the pick, mixing saveable (how-to, lists) and shareable
(stories, relatable moments). Write a spoken hook for each and score them:

```bash
python3 ../crew/bin/crew.py hook hooks.txt --platform reel
```

Polish the list (`polish --report`, then `check`) before showing it.

## 7. Hand over

```
NICHE PICKED
niche       the recommendation
evidence    N outlier Reels found, smallest breakout account N followers
runner-up   the second choice
first reel  the strongest idea, hook score NN
next        insta-plan to schedule the first two weeks
```

Ask: **"Lock this niche in, or explore another?"**

On yes, show the values, then save them:

```bash
python3 ../crew/bin/crew.py profile set niche "the niche"
python3 ../crew/bin/crew.py profile set audience "the follower"
python3 ../crew/bin/crew.py log add --platform instagram --format research --skill insta-niche --status research --first-line "niche: ..."
```

## Never

- promise followers, views or income
- judge demand by raw views from huge accounts
- recommend a niche the creator said they cannot keep up
- invent example Reels or numbers: every evidence row is a real post
