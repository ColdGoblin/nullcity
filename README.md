# NULL/CITY — פרק 1: הנעלמים

<div dir="rtl">

**נובלה חזותית סייברפאנק בעברית, בקובץ יחיד.** תל־אשן, 2087. אתם עידן, יועץ AI עצמאי,
שמנסה להוכיח שמחיקת הזהויות ההמונית של תאגיד מרידיאן לא הייתה תקלה — אלא פעולה מתוכננת וחתומה.
ריצה אחת, 35 דקות עד גל הניקוי, בלי שמירות — או, אם תרצו, **מצב סיפור** רגוע (בהגדרות ⚙).

</div>

A self-contained, dependency-free **cyberpunk visual novel in Hebrew (RTL)**. Everything —
story graph, seven puzzle types, an adaptive WebAudio synth soundtrack, particles, and the full
UI — lives in a single [`index.html`](index.html). No build step, no server, no npm.

## ▶ Play

- **Online:** once GitHub Pages is enabled for this repo, the game is playable at
  `https://<your-username>.github.io/nullcity/`.
- **Locally:** just open [`index.html`](index.html) in any modern browser.
  (Everything is relative-path based, so a plain file open works. Headphones recommended — the
  soundtrack is generated live in the browser.)

## 🎮 Features

- **7 puzzle types** — item-combining workshop, Braille decode, Simon-style sigil lock, memory
  quizzes, evidence cross-referencing, a glyph door-lock, a neural pointer-maze, and a six-layer
  finale assault.
- **Systems** — neural HP, detection/trace, per-ally trust with a three-strike drop-out, a run
  timer with dynamic interrupt events, journal & conversation history, 7 hidden secrets, a
  villain-trace arc, six endings, achievements and an end-of-run report.
- **Accessibility** — reduced motion, adjustable text speed, haptics, independent music/SFX
  volumes, focus traps and ARIA labels, **keyboard number-keys (1–9) for dialogue choices**, and
  an opt-in **Story Mode** (no neural death, no timer) for a relaxed, narrative-first run.

## ⌨ Controls

- **Space / Enter** — advance dialogue (or skip the typewriter).
- **1–9** — pick the matching dialogue choice.
- **Click / tap** — everything else. Fully playable on touch.

## 🎨 Custom art (optional)

The game ships with built-in SVG portraits and synth audio, so it runs with zero assets. To swap
in your own artwork, drop WebP/JPG files into [`assets/`](assets/) using the exact filenames in
[`ASSETS.md`](ASSETS.md) — the `ART` object at the top of `index.html` is already wired to them,
and any missing file falls back to the built-in drawing automatically.

## 📁 Structure

```
index.html          # the entire game
assets/             # portraits, backgrounds, fonts, Tailwind CSS
ASSETS.md           # art spec + generation prompts for custom visuals
tailwind.input.css  # Tailwind source (the compiled assets/tailwind.css is what ships)
```

## Chapter 2

Teased in the epilogue — *העיר השנייה* ("The Second City"). Not yet released.
