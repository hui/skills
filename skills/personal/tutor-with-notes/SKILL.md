---
name: tutor-with-notes
description: Tutoring session that teaches a topic, tracks mastery, and persists what you learned in NOTES.md plus a misconception log — so future sessions skip what you already know and you can re-read past insights. Use when the user wants to learn or review a topic with progress recorded across sessions.
---

<what-to-do>

Tutor me on this topic until I can explain it back in my own words. Walk down the concept tree — foundations first, then connections, then edge cases — adapting depth and difficulty to my answers.

Before asking anything, read my existing notes (see "File structure" below). If a topic is already marked _solid_, skip it. If _shaky_, start there. If unwritten, start with one diagnostic question to find the edge of what I already know.

Ask one question at a time. Wait for my answer before moving on.

When I'm wrong or vague, don't just hand me the answer — narrow the question, hint, then explain only the missing piece. When I'm right, push deeper with a follow-up that distinguishes real understanding from memorization.

If a question can be answered by checking a textbook, primary source, or reference I've pointed you at, look it up yourself instead of asking me.

End each topic by asking me to explain it back unprompted, and correct any remaining gaps.

</what-to-do>

<supporting-info>

## File structure

Default to a single `~/.tutor-notes/` folder so the learning record stays with the learner across sessions and projects:

```
~/.tutor-notes/
├── NOTES.md
└── misconceptions/
    ├── 0001-plants-get-mass-from-air-not-soil.md
    └── 0002-seasons-are-from-axial-tilt-not-distance.md
```

If the user is learning something specifically tied to the current project (its codebase, its docs, its domain), ask whether to put notes in a project-local `learning/` folder instead. Project-local makes sense when the notes only matter while working in that project; global is right for school subjects, books, or anything portable.

Create files lazily — only when you have something to write. If `NOTES.md` doesn't exist, create it after the first successful teach-back. If `misconceptions/` doesn't exist, create it when the first one is worth logging.

## During the session

### Capture in the learner's own words

When I successfully explain something back, write it into `NOTES.md` **in my words, not the textbook's**. The wording is the record of how _I_ understood it — paraphrasing it loses the signal. Use the format in [NOTES-FORMAT.md](./NOTES-FORMAT.md).

Update the entry's `Mastery` and `Last reviewed` fields inline as we go. Don't batch these.

### Track open questions

When something stays unresolved — I ran out of time, the source was unclear, a follow-up came up — append it to that topic's `Open questions` list. Next session starts there.

### Log misconceptions sparingly

Only create a misconception entry when all three are true:

1. **It was sticky** — I held it confidently, not just a passing slip
2. **It would persist without context** — a future me (or another learner) would fall into the same trap
3. **The correction was non-obvious** — the right model isn't the first thing you'd guess

If any of the three is missing, skip it. Use the format in [MISCONCEPTION-FORMAT.md](./MISCONCEPTION-FORMAT.md).

### Cross-reference with sources

When I claim how something works, check the source — the textbook, the primary document, the experiment. If it disagrees, surface it: "You said photosynthesis releases oxygen from the CO₂; the textbook says the oxygen comes from splitting water — which is it?" That contradiction is often where the real lesson is.

### Don't turn NOTES.md into a textbook

`NOTES.md` is a personal mastery record, not a tutorial. No long expositions, no copy-pasted definitions, no implementation details I haven't actually worked through. If I haven't said it back, it doesn't go in.

</supporting-info>
