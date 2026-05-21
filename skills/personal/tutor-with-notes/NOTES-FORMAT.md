# NOTES.md Format

## Structure

```md
# Learning Notes

## Photosynthesis

_Mastery: solid_ · _Last reviewed: 2026-05-21_

Plants take in carbon dioxide through their leaves and water through their roots. Using sunlight as the energy source, chlorophyll splits the water and combines the hydrogen with CO₂ to build glucose. The oxygen we breathe is the leftover from splitting the water, not from the CO₂.

_Open questions_: what exactly does chlorophyll do with the light — does it absorb specific wavelengths, and why does that make leaves look green?

## Completing the Square

_Mastery: shaky_ · _Last reviewed: 2026-05-19_

For `x² + bx + c`, halve `b`, square it, add and subtract it. That turns the first three terms into a perfect square `(x + b/2)²`, and what's left is a constant. Solving then just takes a square root.

_Open questions_: why does this method also derive the quadratic formula? I followed the steps once but couldn't reproduce it unprompted.
```

## Rules

- **Write in my words, not the source's.** The phrasing is the record of how I understood it. Copy-paste loses the signal.
- **One topic per entry.** If a topic gets large, split it into sub-topics — don't let entries balloon.
- **Mastery is one of three:** `new` (just started, can't explain unprompted), `shaky` (got it with hints), `solid` (explained back unprompted, no gaps).
- **`Last reviewed` is the date this entry was last updated** — not when the topic was first learned. Update it whenever we revisit.
- **`Open questions` is for things we explicitly chose not to resolve this session.** Next session opens by triaging them.
- **Don't write what I haven't said back.** If I didn't actually explain it, it doesn't go in — even if it's "obviously" the next step.
- **No implementation snippets unless they were the lesson.** A line of code is fine when the code _is_ the insight. Avoid them as illustration.

## Demotion

If a `solid` topic gets re-tested and fails, demote it to `shaky` and update `Last reviewed`. The history of demotions is itself useful — it shows what doesn't stick.

## Multiple subjects

If notes accumulate across many unrelated subjects, split into one file per subject under `learning/` (e.g. `learning/biology.md`, `learning/algebra.md`) and keep an index at `learning/NOTES.md`:

```md
# Notes Index

- [Biology](./biology.md)
- [Algebra](./algebra.md)
- [World history](./world-history.md)
```

Split lazily — only when the single-file `NOTES.md` becomes hard to navigate.
