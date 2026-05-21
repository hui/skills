# Tutoring skills

These are personal learning skills for turning an agent into a patient tutor instead of an answer machine. They work best when you want to build durable understanding, practice recall, or find the exact edge of what you already know.

- **tutor-me** — Socratic tutoring in one chat. Say “tutor me on …” and the agent will diagnose your current understanding, ask one question at a time, and only explain the missing piece when you get stuck.
- **tutor-with-notes** — Same tutoring loop, but with memory. It saves progress to `~/.tutor-notes/` (`NOTES.md` + misconceptions) so future sessions can skip what is already solid and revisit what is still shaky.

Use `tutor-me` for quick study sessions, interview prep, or reviewing a topic without leaving artifacts behind. Use `tutor-with-notes` for ongoing subjects where you want a lightweight learning record across sessions, books, classes, or projects.

Inspired by [Matt Pocock’s grill-me / grill-with-docs](https://github.com/mattpocock/skills).

## Install

```bash
npx skills add hui/skills
```

See the [skills CLI](https://www.skills.sh/docs/cli).