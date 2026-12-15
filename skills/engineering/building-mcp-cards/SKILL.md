---
name: building-mcp-cards
description: "Builds, restyles, debugs, and tests MCP Apps cards: interactive ui:// HTML views that Claude, ChatGPT, Grok Bot, and Amp render inline for an MCP tool result. Use when adding a card to an MCP server, when a card looks wrong in a chat host, when the model repeats a card as a table, or when a host shows a stale card or tool list."
---

# Building MCP cards

An MCP card is a self-contained HTML page that a chat host renders in a sandboxed iframe when the model calls a tool whose definition points at it. The card talks to the host over JSON-RPC `postMessage`, and the model never sees it. Each rule below comes from a bug or a piece of user feedback seen while shipping production cards.

## Decide whether to build a card

- Build a card for **one task the user can finish in chat**, such as reviewing follow-ups, marking one done, or checking a lead. Use plain text for a simple confirmation and the web app for deep navigation.
- Skip generic success cards, dashboards, and a card for every entity. One card that shows contacts beats a separate contact card.
- Ship the card **read-only first**. Add writes once the read view works in a real host.

## Workflow

1. **Split display tools from lookups.** Every call to a tool with `_meta.ui.resourceUri` renders a card, and you can't turn that off per call. Keep `search_*` and `list_*` card-less for the model's background lookups. Add one `show_*` tool per card, described as "Call it once per answer". Put card-only actions in `card_*` tools with `_meta.ui.visibility: ["app"]`. See [reference/server.md](reference/server.md).
2. **Tell the model the card is on screen.** No host tells it, so the model repeats the rows as a Markdown table. Say so in the tool description, add a `display` hint to `structuredContent`, and add `openai/widgetDescription` to the resource. See [reference/server.md](reference/server.md#stop-the-model-repeating-the-card).
3. **Build the card as one inlined HTML file.** Bundle JS, CSS, fonts, and icons into a single file with no `<script src>` or `<link rel=stylesheet>`, so it needs no CSP domains. Use `@modelcontextprotocol/ext-apps` `App`, and validate `structuredContent` with zod before rendering. See [reference/card.md](reference/card.md).
4. **Design it like a built-in host feature.** Follow [reference/design.md](reference/design.md): no logo, no inner frame, a transparent background, host theme tokens, 5 rows per page, up to three one-click actions.
5. **Version the `ui://` URI** (`tasks-v4.html`) and bump it whenever the card HTML changes. Hosts cache resources by URI. When several cards share a stylesheet or shell, a change there changes every bundle, so bump every URI that includes it.
6. **Test in the stand-in host** with [scripts/host.html](scripts/host.html), covering every state in [reference/testing.md](reference/testing.md). Then check each real host with the release checklist. A local preview checks layout only.

When a card misbehaves, check [reference/bugs.md](reference/bugs.md) first. It lists known bugs with their root causes and fixes.

## Rules that are easy to miss

- Keep `content` a useful text result. Hosts without cards, and Claude's model, only see that text.
- Write controls appear only when `app.getHostCapabilities()?.serverTools` is set. Links open only when `openLinks` is set. Otherwise show the URL as text.
- Make reversible choices one click: one button per decision, with the value already in the tool arguments. Keep a confirmation step only for bulk writes, changes that can't be undone, and actions that force a new review.
- During a write, disable repeat submission, send a fresh `requestId` and the record's `version`, and show success only after the server confirms. On a version conflict, say "This changed. Ask for the latest list in chat."
- Compute dates, counts, and "N days overdue" in code. Let the model pick the priority order, and pass record IDs to the card, not free-text reasons. It invents facts in those.
- Every write is validated on the server. The card never holds OAuth tokens and only calls tools through the host.
- After changing tools, tell the user how to refresh: ChatGPT needs Plugins → app → **Refresh**, then a **new chat**. Amp needs **Refresh Tools**. A server built per request can't push `list_changed`.

## References

- [reference/server.md](reference/server.md): resource and tool registration, display hints, versions, and caching.
- [reference/card.md](reference/card.md): the bridge, the `App` shell, theming, sizing, and the build script.
- [reference/design.md](reference/design.md): layout, content, actions, and states.
- [reference/bugs.md](reference/bugs.md): known bugs with root causes and fixes.
- [reference/testing.md](reference/testing.md): the stand-in host, the state matrix, server tests, and the release checklist.
- [reference/hosts.md](reference/hosts.md): what Claude, ChatGPT, Grok, and Amp support, with doc links.
