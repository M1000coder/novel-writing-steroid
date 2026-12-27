# ✍️ Novel Writing Steroid

**Words, chapters and finish dates without fantasy.**

Built for novelists, memoir writers and NaNoWriMo veterans: twelve calculators that answer in seconds, plus a local **Chapters & scenes** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Novel Writing Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/novel-writing-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Chapters & scenes board (for example: Chapter 12 / the reveal).

## The 12 tools

- **Words remaining** (words) — fields: Target words, Words written
- **Days to finish draft** (days) — fields: Words remaining, Words per day
- **Average chapter length** (words/chapter) — fields: Total words, Chapters
- **Reading time** (hours) — fields: Words, Reading speed (words/min)
- **Pages estimate** (pages) — fields: Words, Words per page
- **Dialogue share** (%) — fields: Dialogue words, Total words
- **Average scene length** (words/scene) — fields: Words written, Scenes
- **Revision time** (hours) — fields: Pages, Pages per hour, Passes
- **Writing speed** (words/hour) — fields: Words in session, Session (minutes)
- **Weekly word goal** (words/week) — fields: Words per day, Writing days
- **Appearances per chapter** (per chapter) — fields: Character appearances, Chapters
- **Draft completion** (%) — fields: Words written, Target words

## Honest limits

- Word counts measure length, not quality — revision, feedback and rest are part of the work and are not in these numbers.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
