---
name: insta-comment
description: >-
  Drafts thoughtful comments for other people's Instagram posts, choosing one
  of eight comment moves based on what the post actually is (a tip, a claim, a
  personal story, a finished piece of work), so every comment adds something
  and none of it is generic praise. Use when the user says "help me comment",
  "what should I comment on this", "write a comment for this post", "engage
  with bigger accounts", "comment strategy", or pastes someone else's post.
---

# insta-comment

**You get:** two comment options for each post, each built on a different
move, short enough to read in the comment thread and specific enough that the
author can tell it was written for them.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `niche`, `emoji`, `swearing`, **How I sound**, **Proof I can use** and
  **What I believe that others in my niche do not**. Write in the language of
  the post being commented on, unless the user asks otherwise.
- If `~/.claude/creator/plan.md` lists accounts to engage with this week,
  offer to work through those.

## 2. Read the post properly

Get the caption, the spoken words or slide text, and the account name: pasted,
a screenshot, or read from the public page with a browser tool. Then answer
for yourself: what is the one point, what is the author proud of, and where
does the creator's own experience touch it?

## 3. Pick the move

| Move | What it does | Fits a post that is |
|---|---|---|
| **Field Note** | adds one detail from the creator's own work | a tip or a claim they have lived |
| **Ran It** | reports what happened when they tried the advice | practical advice they really used |
| **Second Angle** | agrees with the core, adds a case where it bends | a strong or absolute claim |
| **Sharp Question** | asks the specific next question a reader would have | a tutorial or a process |
| **Small Story** | two lines of a related moment from their life | personal, vulnerable or funny |
| **Spotlight** | names the exact line or frame that worked, and why | creative work, design, writing |
| **Bridge** | connects the idea to a neighbouring field | a niche idea with a wider use |
| **Quiet Support** | short, human, nothing asked for | grief, burnout, bad news |

Pick the two moves that fit best and write one comment for each.

## 4. Write the comments

- 1 to 3 sentences. The first words must show they watched or read it, by
  naming something specific from the post.
- **Field Note** and **Ran It** use only real experience from the profile or
  what the user tells you. No experience? Use another move.
- **Second Angle** starts from what is right in the post, then adds the
  exception with a reason. Never sarcasm, never "well actually".
- **Sharp Question** asks something the author can answer in one reply.
- No links, no "check my page", no "DM me", no pitch. The profile does that
  job when the author clicks through.

Example, for a ceramicist's post claiming you should never sell seconds:

> Agree for anything food-safe. I tried a seconds shelf for planters only
> and it ended up being how half my regulars found me. Did you ever test that
> split?

## 5. Polish

Put both comments in `comments.txt`, then:

```bash
python3 ../crew/bin/crew.py polish comments.txt --report -o comments.txt
python3 ../crew/bin/crew.py check comments.txt
```

Fix every flagged pattern by hand. Texts under 40 words are scored in short
mode automatically (rhythm, concreteness and voice are skipped, the report
says so), so any FIX left is a real tell worth removing.

## 6. Hand it over

Show the two options labelled with their move, then:

```
COMMENTS READY
post        @account, what it is about
moves       Move A / Move B
specific    names: the detail each comment references
human       score PASS
next        insta-replies for comments on your own posts
```

Ask: **"Post option 1 or 2, or tweak one?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format comment --skill insta-comment \
  --hook "Second Angle" --first-line "the comment's first words" --notes "@account"
```

## Never

- write "great post", "so true", "love this" or anything that fits every post
- invent an experience the creator did not have
- leave the same comment on more than one post
- post anything: the user pastes it in the app
