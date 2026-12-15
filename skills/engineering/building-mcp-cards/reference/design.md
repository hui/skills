# Card design

The goal is a card that feels like the chat host's own feature. A common first attempt puts a logo, a wordmark, an inner border, and large tinted avatars inside the host's already branded frame. It looks cluttered and foreign. The rules below avoid that.

## Match the host

- Let the host show the app name, icon, and outer border. Keep the background transparent. Don't repeat the logo, add an inner frame, or carry over the web app's shadows.
- Use the host's colors, fonts, and radii through its CSS variables, with project tokens as fallbacks. Follow the host's light or dark theme. Never hard-code a fill color: a hard-coded green logo disappeared in dark mode.
- Pair status colors with an outline icon and text, so color is never the only cue.
- Fit the card to its content with no nested scrolling. Reflow rows in narrow containers, honor `safeAreaInsets`, and give touch targets at least 44 × 44 CSS px. Support widths from 320px up.

## Summary before details

- Use a small heading and a count chip: `12` or `5+` when the server has more.
- Show **at most 5 rows per page**. Add pagination only when more than 5 rows are loaded: "1–5 of 12" plus icon-only previous and next buttons with `aria-label`s.
- When the server has more, say "More available. Ask for the next results in chat." Never imply the loaded count is the total.
- Lead each row with what the user scans for. Contacts get name, role, company, and email. Tasks get next action, deal, due date, and status. Claude's guideline is 4–5 data points.
- Reveal evidence, sources, and record IDs only when a row expands, unless an ID is needed to tell two records apart.
- Load heavy detail on demand, with a button that calls an app-only tool, and cap it (3 items per section). Opening a company overview grew a 320px card from 438px to 1,011px, so keep one row open at a time.
- Use sentence case for status tags. Use `::first-letter` uppercase rather than `text-transform: capitalize`, which gives "Waiting On Customer".

## Actions

- Put direct actions at the bottom of the expanded row, **up to three**, with one primary. Keep them visible. No menus, popovers, or nested navigation.
- **Make reversible choices one click.** A choice like Keep / Defer / Exclude gets one button per option, each sending its value directly, not a radio group plus Confirm. Users read a two-step choice as a broken button.
- Keep a confirmation step only when one click could do real damage: bulk writes (for example importing 20 rows), changes that can't be undone (cancelling the rest of an import), and actions that force someone to redo a review (pausing a batch that's awaiting approval). If the card already shows the full preview of what will be saved, saving it needs no extra confirmation.
- Actions that need input, such as a new date with a reason or a draft edit, stay as an inline form.
- Make the primary action the last button, and order choices so the most likely one is last (Exclude, Defer, Keep). If the current value hides one choice, the next one becomes primary. That's fine.
- Handle direct edits in the card, such as mark done or a new date. Leave anything that needs interpretation to chat.
- Make edits safe: require a reason where it matters, offer shortcuts (Tomorrow, In 3 days, Next Monday) counted from today, disable shortcuts that aren't later than the current value, and keep the time of day on timed records.
- Use a `<textarea>` for multi-line text such as email drafts, so line breaks survive.
- Mark agent-unsafe buttons with a confirm label if you expose the card to an automation layer.

## States every card needs

| State             | Example copy                                               |
| ----------------- | ---------------------------------------------------------- |
| Loading           | Skeleton rows that match the real row height               |
| Empty             | "No follow-ups are due." (title depends on what was asked) |
| Invalid data      | "Couldn’t load follow-ups. Ask again in chat."             |
| Cancelled         | "Request cancelled."                                       |
| Not connected     | "Couldn’t connect. Reopen this card in chat."              |
| Read-only host    | Same rows, no action buttons                               |
| Saving            | Buttons disabled, no success shown yet                     |
| Conflict          | "This task changed. Ask for the latest list in chat."      |
| Link not openable | Show the URL as text                                       |

Return focus to the row after save, cancel, and conflict.

## References

- [Claude MCP Apps design guidelines](https://claude.com/docs/connectors/building/mcp-apps/design-guidelines)
- [OpenAI Apps SDK UI guidelines](https://developers.openai.com/apps-sdk/concepts/ui-guidelines/)
- [Taskaid's MCP card write-up](https://taskaid.ai/blog/taskaid-mcp-app)
- [Anthropic's build-mcp-app skill](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/mcp-server-dev/skills/build-mcp-app/SKILL.md)
