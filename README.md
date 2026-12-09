<div align="center">

# Creator Crew for Instagram

**An AI content team for your Instagram, running inside Claude.**

Twelve skills that plan your week, write Reels you can film in one take, check captions against what the feed actually shows, render carousels to images, handle comments and DMs, and learn from your own numbers. In your voice, in your language.

![License: MIT](https://img.shields.io/badge/license-MIT-6d4aff)
![Claude skills](https://img.shields.io/badge/Claude-skills-0f9d8a)
![No API keys](https://img.shields.io/badge/API%20keys-none-2f6fe4)
![Any language](https://img.shields.io/badge/language-any-d93b62)

<img src="assets/crew-flow.svg" alt="How the Creator Crew Instagram agents work together" width="100%">

</div>

## Start here (2 minutes, no coding)

**1. Install.** Pick whichever matches how you use Claude:

| You use | Do this |
|---|---|
| **Claude Code** (terminal or desktop app) | Type `/plugin marketplace add Dhawansumit/creator-crew-instagram` then `/plugin install creator-crew-instagram@creator-crew-instagram` |
| **Claude Code, the lazy way** | Paste `https://github.com/Dhawansumit/creator-crew-instagram` into Claude and say *"install these skills"* |
| **Manual** | `git clone https://github.com/Dhawansumit/creator-crew-instagram.git` then copy everything in `skills/` into `~/.claude/skills/` |

**2. Set up once.** Type `/crew`. Claude asks two short rounds of questions (what you post about, who for,
which language, your timezone, how many hours a week) and asks for 2 or 3 of your own posts so it learns how
you sound. You only do this once: every skill reads the same profile.

**3. Just ask.** Commands are optional. Plain sentences work:

> *"write me a reel about how I cut my editing time in half"*

Nothing is ever posted for you. The crew drafts, checks and plans. You post.

## The 12 skills

| Skill | What it does |
|---|---|
| `/insta-reel` | One idea into a Reel: three scored hooks, the spoken script, separate screen text, a timed beat sheet. |
| `/insta-caption` | The caption, checked against the roughly 125 characters the feed shows before "more". |
| `/insta-carousel` | Carousels: a first slide that makes people swipe, the slide text, then real 1080x1350 PNG files. |
| `/insta-story` | A day of Stories: which sticker does which job, and how a Story opens a DM conversation. |
| `/insta-trends` | Top Reels in your niche, sorted by how much each one outperformed that account's usual numbers. |
| `/insta-plan` | The week, sized to your hours, exported as a calendar file with reminders. |
| `/insta-profile` | Grades your profile out of 100, then fixes the weakest parts first. |
| `/insta-comment` | Comments on other people's posts that add something. Never just a fire emoji. |
| `/insta-replies` | Sorts the comments under your post and drafts replies, leads and questions first. |
| `/insta-dm` | Keyword delivery, first messages, collab pitches and at most two follow-ups. |
| `/insta-repurpose` | One video, podcast or article into a week of standalone posts. |
| `/insta-review` | Reads your Instagram export and shows what beat your own median, and why. |
| `/crew` | Shared home base: your profile, the polish pass, and which skill to use next. |

## Checked by real tools, not vibes

Every pack ships `crew.py`, one toolkit with 17 commands. It runs on plain Python 3.8+ with no installs,
no network and no API keys. The skills call it for you, but you can run it yourself too.

Hooks are scored before you film, so you pick the strongest opening instead of guessing:

```
$ python3 skills/crew/bin/crew.py hook hooks.txt --platform reel
HOOKS  Instagram Reel / short video   ranked
->  73.6 OK      [Quiet Truth] Nobody warns you that your first 20 videos are practice.
       weakest: STAKES
    65.1 OK      [Clock Shrink] Editing one video took me 6 hours. Now it's 40 minutes.
       weakest: FRONT
    20.0 REWRITE [unclassified] Hey guys, today I want to talk about productivity tips.
       weakest: FRONT
```

Every draft also passes through the **polish** step before you see it. It removes AI filler phrases and
the hidden characters that keyboards never type. Unlike simple find-and-replace cleaners, it **keeps** the
joiners that emoji such as family and flag sequences need, and the ones that Hindi, Bengali, Arabic and
other scripts use inside words:

```
$ python3 skills/crew/bin/crew.py polish draft.txt --report
We use solid tools, it's a big shift.

------------------------------------------------------------
POLISH REPORT  (language: en)
  hidden characters removed: 0
  typography fixes: 3
       1 x em dash
       2 x curly single quote
  word swaps: 4
       1 x "in today's fast-paced world" -> '(cut)'
       1 x 'game-changer' -> 'big shift'
       1 x 'leverage' -> 'use'
       1 x 'robust' -> 'solid'
```

## What makes Creator Crew different

- **Set up once.** Your voice, language and timezone live in one profile that every skill reads.
- **Any language.** Set it in your profile, or override per request (*"write this one in Spanish"*). Checks that
  only make sense in English are skipped, and the report says so.
- **Your week lands in your calendar.** Plans export to a `.ics` file with reminders for Google, Apple or Outlook calendars.
- **Learns from your own numbers.** Import the analytics export from the app; the crew compares each post with
  *your* median, not someone else's follower count, and links results to the hook formulas you used.
- **Real files, not just text.** Carousels render to ready-to-upload 1080x1350 PNG slides. Plans render to a calendar file.
- **Honest by design.** No invented numbers, results or testimonials. Missing proof shows up as `{{your number}}`.
- **Tested.** `python3 -m unittest discover tests` runs the toolkit's test suite.

## Your data stays yours

Everything the crew remembers lives in `~/.claude/creator/` on your own machine: your profile, a log of what you
approved, your plan, trend notes and imported stats. Nothing is uploaded, and no social media login is ever needed.

## Tutorials

Video walkthroughs (installing, first setup, and each skill) are coming soon and will be linked here.

## FAQ

**Does it post for me?** No. It never asks for your passwords. You stay in control of what goes out.

**Do I need to know Python?** No. Claude runs the tools. You just talk to it.

**Windows?** Yes, anywhere Claude Code and Python 3.8+ run.

**Can I change the word lists or hook formulas?** Yes. They are plain JSON in `skills/crew/data/`, and you can add
your own words in `~/.claude/creator/lexicon-<language>.json` without touching the repo.

## License

MIT. See [LICENSE](LICENSE).
