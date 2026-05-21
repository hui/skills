# Misconception Format

Misconceptions live in `learning/misconceptions/` and use sequential numbering: `0001-slug.md`, `0002-slug.md`, etc.

Create the directory lazily — only when the first misconception is worth logging.

## Template

```md
# {Short title of the wrong intuition}

{1-3 sentences: what I believed, what's actually true, and the cleanest way to remember the difference.}
```

That's it. A misconception entry can be a single paragraph. The value is in capturing _that_ I held the wrong model and _what_ snapped it — not in filling out sections.

## Optional sections

Only include these when they add genuine value. Most entries won't need them.

- **Symptom** — the kind of mistake I'd make in practice when slipping back into the wrong model. Useful when the wrong model is sticky enough that I might relapse.
- **Source of correction** — the link, doc, or experiment that settled it. Useful when the correction needed external authority, not just reasoning.

## Numbering

Scan `learning/misconceptions/` for the highest existing number and increment by one.

## When to log a misconception

All three of these must be true:

1. **It was sticky** — I held it confidently, not just a passing slip
2. **It would persist without context** — future me (or another learner) would fall into the same trap
3. **The correction was non-obvious** — the right model isn't the first thing you'd guess

If I held it weakly, skip it — it wasn't a real misconception, just an unknown. If nobody would naturally fall into it, skip it — it's not worth warning future-me about. If the correction is obvious in hindsight after one sentence of explanation, skip it — re-reading won't help.

### What qualifies

- **Wrong mental model of a mechanism.** "I thought a plant builds its mass out of soil." It doesn't — almost all the dry mass comes from carbon pulled out of the air as CO₂. The mechanical model was wrong, not just a detail.
- **False equivalence between similar-looking concepts.** "I thought mitosis and meiosis were two words for the same thing." Mitosis makes two identical body cells; meiosis makes four genetically different sex cells with half the chromosomes. Different processes, different outputs.
- **Backwards causality.** "I thought we have seasons because Earth gets closer to the Sun in summer." It's the other way — Earth is actually slightly farther from the Sun during Northern Hemisphere summer. Seasons are caused by axial tilt changing the angle of sunlight, not distance.
- **Conflated layers.** "I thought mass and weight were the same thing." Mass is how much matter something has and doesn't change; weight is the force gravity pulls on that mass and changes on the Moon. Pounds and kilograms feel interchangeable until you leave Earth.
- **Silent assumptions baked into intuition.** "I assumed if you scale a shape so it's twice as wide, the area also doubles." It quadruples — area scales by the square of the length. The assumption was invisible until a problem about doubling a pizza's diameter broke it.

### What doesn't qualify

- A fact I didn't know. That's a gap, not a misconception. It goes in `NOTES.md` under the relevant topic.
- A typo or off-by-one I noticed immediately. That's a slip.
- A misreading of the question. That's a comprehension issue, not a model issue.
