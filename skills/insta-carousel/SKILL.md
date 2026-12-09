---
name: insta-carousel
description: >-
  Builds an Instagram carousel (swipe post) from one idea: a cover slide that
  earns the first swipe, one idea per slide, a closing slide with a single ask,
  then real 1080x1350 PNG files (or square) rendered only after the user approves
  the copy. Use when the user wants a carousel, a swipe post, "slides for
  Instagram", "turn this into a carousel", "a save-worthy post", a step-by-step
  or list post, or asks to make images from text.
---

# insta-carousel

**You get:** approved slide copy and the finished slide images, sized for the
feed and branded from the profile, plus a pointer to the caption.

Toolkit: `python3 ../crew/bin/crew.py <command>` (the `crew` folder sits next to
this one; on Windows, use `py` instead of `python3` if `python3` is not found).

## 1. Load the creator

- Run `python3 ../crew/bin/crew.py profile --json`. No profile? Run the `crew`
  skill's setup first.
- Use `language`, `emoji`, `cta_keyword`, `handle_instagram`, `brand_color`,
  `brand_font` and the **How I sound** samples. Write in the profile language
  unless the request names another.
- If `~/.claude/creator/trends/instagram.md` exists, read it for cover formulas
  that are working in their niche.

## 2. Choose the promise

A carousel is a promise on slide 1 that the other slides keep. Decide which
kind it is, because the kind sets the slide plan:

| Kind | Slide plan | Good for |
|---|---|---|
| Steps | cover, why, one step per slide, recap, ask | how-tos people save |
| Ranked picks | cover, one pick per slide, best last, ask | tools, books, places |
| Before and after | cover, the old way, what changed, the new way, ask | case stories |
| Myth list | cover, one myth plus the truth per slide, ask | correcting the niche |

If the idea has no real substance yet, ask one batched question: what do you
know about this that a beginner does not, and what proof do you have? Missing
proof stays `{{your number}}`.

## 3. Three covers, scored

The cover is read, not heard. Write three cover headlines from different
formulas in `../crew/data/hooks.json`, each with a short supporting line, then
score the headlines (one per line):

```bash
python3 ../crew/bin/crew.py hook covers.txt --platform caption --detail
```

Pick the winner. A cover works when it names who it is for or a concrete
result, and leaves something only the next slides can answer.

## 4. Write the slide copy

Write `carousel.txt` in the format the slide tool reads: `# headline`, then
body lines, then a line with `---` between slides.

```
# 3 pricing mistakes that keep potters broke
(and the fix for each)
---
# Mistake 1: pricing by the hour
Buyers pay for the bowl, not your kiln time.
```

- 5 to 10 slides suits most ideas. One idea per slide, 30 words or fewer.
- Slide 2 gives the reason to keep going (the cost of not knowing).
- The last slide holds one ask: save, share, follow, or "Comment WORD" if the
  profile has a `cta_keyword` and they are offering something.

## 5. Polish, then get approval

```bash
python3 ../crew/bin/crew.py polish carousel.txt --report -o carousel.txt
python3 ../crew/bin/crew.py check carousel.txt
```

Rewrite anything flagged by hand. Show the copy slide by slide and ask whether
it is right. **Do not render until they approve the words.**

## 6. Render the files

```bash
python3 ../crew/bin/crew.py slides carousel.txt --png --out carousel-pottery
```

- Portrait 1080x1350 is the default: it fills the most feed space. Add
  `--size square` for 1080x1080, `--dark` for a dark background, `--color` or
  `--handle` to override the profile.
- PNGs need Google Chrome or Chromium. Without it the tool still writes SVG
  slides and `slides.html`; tell the user to open that file in a browser. If
  it reports a Chrome timeout, run the same command once more.
- Fix every warning (text past the safe area, too many words) by cutting
  words, then render again.

## 7. Hand it over

List the files, then:

```
CAROUSEL READY
cover       [formula] score / band
slides      N at 1080xNNNN, folder carousel-pottery
warnings    none
human       score PASS
next        insta-caption for the caption
```

Ask: **"Upload these, or change a slide?"**

On yes, log it:

```bash
python3 ../crew/bin/crew.py log add --platform instagram --format carousel --skill insta-carousel \
  --hook "Formula Name" --first-line "the cover headline"
```

## Never

- render before the copy is approved
- cram two ideas onto one slide (split it, or save it for another post)
- invent statistics to fill a slide
- post anything: the user uploads the images
