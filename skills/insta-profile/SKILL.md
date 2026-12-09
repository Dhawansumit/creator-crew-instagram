---
name: insta-profile
description: >-
  Grades an Instagram profile on a 100-point, twelve-check rubric (photo,
  name field search phrase, handle, bio audience, payoff, proof, next step,
  link, highlights, pinned posts, recent grid, account setup), then rewrites
  the weakest parts first. Use when the user says "review my profile", "audit
  my Instagram", "rewrite my bio", "what should my bio say", "why don't people
  follow me", "optimize my profile", or shares a profile screenshot.
---

# insta-profile

**You get:** a score out of 100 with the points lost on each check, then a
rewritten name field, bio, highlight list and pinned post plan, in the order
that wins back the most points for the least work.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found). Rubric: `rubric.json` in this folder.

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `audience`, `offer`, `link`, `cta_keyword`, `handle_instagram`,
  **Proof I can use** and **How I sound**. Write in the profile language
  unless the request names another.
- If `~/.claude/creator/stats/instagram.csv` exists, its top rows are the best
  candidates for pinned posts.

## 2. See the profile as a visitor does

Ask for one of these, whichever is easiest for them:
- a screenshot of the profile on a phone, plus the highlight names, or
- the text pasted in: name field, handle, bio, link, highlight names, what is
  pinned, and a line on the last nine posts.

With a browser tool, you can open their public profile page instead. Never
ask for their password.

## 3. Score each check

Open `rubric.json`. For each of the twelve checks decide full (1), partial
(0.5) or missing (0) using the descriptions there, multiply by the weight and
add up. Show a table:

| Check | Weight | Verdict | Points | Why |
|---|---|---|---|---|

Total out of 100, then the band from `bands` (strong 85+, solid 65+, needs
work below). A check you could not see is `unknown`: leave it out and give
the score as points out of the weights you could judge. Quote what you saw for every verdict, so the user can disagree
with a specific line.

## 4. Sort the fixes

Order the checks by points lost, largest first. On a tie, the one marked
`quick` in the rubric goes first. Most people can fix the top three in ten
minutes.

## 5. Rewrite, in that order

- **Name field**: their name plus the phrase people search, about 30 to 60
  characters (Instagram allows roughly 64). It is searchable, so plain words
  beat clever ones.
- **Bio**: who it is for, what they get, one proof, one next step. Keep it
  within roughly 150 characters. Proof only from **Proof I can use**;
  otherwise write `{{your number}}`. Give two versions with different angles.
- **Link**: say where it should land and what that page needs above the fold.
- **Highlights**: three to six names, short enough to read under the circle,
  with a "start here" style highlight first.
- **Pinned posts**: name the actual posts to pin from their stats or grid, and
  the job each does. If one is missing, suggest which skill makes it
  (`insta-reel`, `insta-carousel`).
- Handle and grid changes are slow fixes: suggest, do not push.

## 6. Polish

Put the name field and both bio versions in `bio.txt`, then:

```bash
python3 ../crew/bin/crew.py polish bio.txt --report -o bio.txt
python3 ../crew/bin/crew.py check bio.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 7. Hand it over

Show the score table, then the rewrites in fix-first order, then:

```
PROFILE SCORED
score       NN / 100  (band)
lost most   check A (-N), check B (-N), check C (-N)
after fixes about NN / 100 if the top three are done
human       score PASS
next        insta-plan to keep the grid on promise
```

Ask: **"Use bio version A or B, or adjust one?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format profile --skill insta-profile \
  --first-line "the chosen bio first line" --notes "score NN, projected NN"
```

## Never

- give points for things you could not see (mark them unknown instead)
- put invented credentials, follower counts or client names in a bio
- tell them to buy followers, follow-for-follow, or use engagement pods
- change the profile for them: the user edits it in the app
