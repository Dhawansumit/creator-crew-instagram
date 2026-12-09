---
name: insta-dm
description: >-
  Drafts Instagram direct messages that people are glad to receive: the
  delivery message after someone comments a keyword, a first message to
  someone who engaged, a collaboration pitch, and at most two follow-ups, with
  every thread tracked in one file so nobody gets chased a third time. Use
  when the user says "write a DM", "send the freebie to people who commented",
  "pitch a collab", "reach out to this creator", "follow up on my DM", "who do
  I owe a reply", or "slide into DMs".
---

# insta-dm

**You get:** a ready-to-send message for each thread, written for that one
person, plus an up-to-date tracker at
`~/.claude/creator/instagram/dm-threads.md` that says who is waiting and who
is done.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator and the threads

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `offer`, `link`, `cta_keyword`, **How I sound**, **Proof I can use** and
  **Off limits**. Write in the language the other person uses.
- Read `~/.claude/creator/instagram/dm-threads.md`. If it does not exist,
  create the folder (`mkdir -p ~/.claude/creator/instagram`) and the file with
  this header:

```
| handle | type | first sent | last sent | follow-ups | status | next step |
|---|---|---|---|---|---|---|
```

Start by listing any open thread whose next step date has passed.

## 2. Work out which message this is

| Type | When | Shape |
|---|---|---|
| **Keyword delivery** | they commented the keyword or replied to a story | thanks by name, the thing promised, one easy question back |
| **First message** | they engaged in a real way (thoughtful comment, shared a post) | why you are writing, one specific reference, an open question |
| **Collab pitch** | a creator whose audience overlaps | what you noticed in their work, the idea, why it helps their audience, a small first step |
| **Follow-up 1** | no reply after roughly 4 to 7 days | short, adds something new (a detail, a sample) |
| **Follow-up 2** | no reply about a week after that | a clean, friendly close that leaves the door open |

After follow-up 2 the thread is closed. No third nudge, ever.

## 3. Draft it

- One person, one message. Name something they actually said or made.
- **Keyword delivery**: lead with what they asked for. Include the `link` or
  the file the user gives you. End with a question they can answer in a few
  words ("Which part are you starting with?"), so the conversation is real.
- **First message**: no pitch in the first message. Earn the second one.
- **Collab pitch**: under 90 words. One idea, already shaped (a joint Reel, a
  carousel swap, a live). Audience numbers or results only from **Proof I can
  use**, else `{{your number}}`.
- **Follow-ups**: never guilt ("just bumping this", "did you see my
  message?"). Bring something new or let it go.
- Messages from people who do not follow you may land in a requests folder.
  Mention that once in keyword deliveries so they know to look.

## 4. Polish

Save the draft as `dm.txt`, then:

```bash
python3 ../crew/bin/crew.py polish dm.txt --report -o dm.txt
python3 ../crew/bin/crew.py check dm.txt
```

Fix every flag by hand. A DM should read like a person typed it on a phone.

## 5. Hand it over

Show the message in a code block, then:

```
DM READY
to          @handle
type        keyword delivery / first / pitch / follow-up 1 / follow-up 2
reference   the specific thing it mentions
after this  follow-ups left: N, next check on DATE
human       score PASS
next        insta-replies for the public thread
```

Ask: **"Send this one, or change it?"**

On yes, update the row for this handle in `dm-threads.md` (dates, follow-up
count, status `open`, `replied` or `closed`, next step date), then log it:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format dm --skill insta-dm \
  --hook "collab pitch" --first-line "the message's first line" --notes "@handle"
```

When someone replies, set their status to `replied` and stop all follow-ups.

## Never

- send more than two follow-ups, or follow up after a "no"
- message strangers in bulk or with copy-pasted text (the only cold message is
  one specific collab pitch to one creator)
- suggest automation tools, giveaway loops or fake urgency
- send anything: the user sends every message from their own app
