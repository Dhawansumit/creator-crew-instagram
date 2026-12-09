---
name: insta-replies
description: >-
  Sorts the comments under the creator's own Instagram post into buckets
  (likely buyers, real questions, keyword requests, praise, critics, spam) and
  drafts replies in the order that matters most, so leads and questions get
  answered first and nobody gets a copy-paste "thanks". Use when the user says
  "reply to my comments", "help me answer these comments", "how do I respond
  to this hate", "people are commenting the keyword", or pastes a comment
  thread from their own post.
---

# insta-replies

**You get:** every comment sorted and ranked, a reply drafted for each one
that deserves one, and a short list of who should get a DM after the public
reply.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `offer`, `cta_keyword`, `link`, `emoji`, `swearing`, **How I sound** and
  **Off limits**. Reply in the language each commenter wrote in.
- Check `python3 ../crew/bin/crew.py log list --platform instagram --last 10`
  for the post itself, so you know what it promised and any keyword it used.

## 2. Get the thread

Ask for the comments pasted in or a screenshot, plus a line on what the post
was. Keep each commenter's handle with their words.

## 3. Sort into six buckets

| Order | Bucket | Signs | Reply goal |
|---|---|---|---|
| 1 | **Likely buyer** | asks about price, availability, working together, "do you offer" | answer publicly, move to DM |
| 2 | **Real question** | asks how, why or what about the content | answer in the thread, others read it |
| 3 | **Keyword request** | comments the post's keyword (for example the `cta_keyword`) | confirm briefly, send the promised thing by DM |
| 4 | **Critic** | disagrees, points out a gap, or is plainly rude | engage the point, or leave it |
| 5 | **Praise** | thanks or compliments with some detail | a personal reply that adds a line |
| 6 | **Spam or bait** | scams, bots, "promote it on" offers, abuse | do not reply; hide, delete or report |

Count each bucket and show the totals first.

## 4. Draft the replies, top bucket first

- **Likely buyer**: answer what they asked in one line, then invite a DM. No
  price in public unless the user wants that.
- **Real question**: a useful answer in two or three sentences. If it needs
  more, say a full answer is coming as its own post and note the idea.
- **Keyword request**: a short, varied confirmation ("Sent, check your
  requests folder if it is not in your inbox"). Hand the delivery messages to
  `insta-dm`.
- **Critic**: if there is a fair point, thank them for it and answer it
  plainly. If it is only an insult, recommend no reply. Never argue twice.
- **Praise**: reference what they mentioned. Vary every reply; identical
  replies look automated.
- Never promise anything the profile's **Off limits** rules out.

## 5. Polish

Put all replies in `replies.txt`, one per line with the handle in front,
then:

```bash
python3 ../crew/bin/crew.py polish replies.txt --report -o replies.txt
python3 ../crew/bin/crew.py check replies.txt
```

Fix any flagged pattern by hand. Leave @handles as they are; `polish` does
not touch them.

## 6. Hand it over

Show replies grouped by bucket in priority order, then:

```
REPLIES READY
comments    N total: N buyers, N questions, N keyword, N critics, N praise, N spam
drafted     N replies, N skipped on purpose
dm next     @handle, @handle (buyers and keyword requests)
ideas       N questions worth their own post
human       score PASS
next        insta-dm for the DM list
```

Ask: **"Post these replies, or change any?"**

On yes, log the session:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format replies --skill insta-replies \
  --first-line "the post's hook" --notes "N buyers, N questions, N keyword"
```

## Never

- reply to spam or feed a troll a second time
- paste the same reply under several comments
- share prices, client details or anything in **Off limits** publicly
- post anything: the user replies in the app
