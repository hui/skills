# Testing cards

A local preview checks layout and bridge behavior. Only a real host proves rendering, actions, and what the model writes. Do both.

## Stand-in host

[scripts/host.html](../scripts/host.html) embeds a generated card in a sandboxed iframe and plays the host side of the bridge. It answers `ui/initialize`, sends `tool-input` and `tool-result`, answers `tools/call` from a fixture after a delay, and records every call in `window.calls`.

Serve the skill's `scripts/` folder and the generated card from one origin. For example, copy the card next to `host.html`:

```sh
cp src/cards/tasks.generated.html .agents/skills/building-mcp-cards/scripts/card.html
python3 -m http.server 8000 -d .agents/skills/building-mcp-cards/scripts
# open http://localhost:8000/host.html?result=fixture.json
```

URL parameters:

| Parameter             | Effect                                                                                                                 |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `card=card.html`      | Card file to load (default `card.html`)                                                                                |
| `result=fixture.json` | JSON `{ input, result, calls }` to send. `result` is the full `tool-result` params. `calls` maps tool names to replies |
| `dark`                | Start with `theme: "dark"`                                                                                             |
| `readonly`            | Omit `serverTools` and `openLinks` from host capabilities                                                              |
| `width=320`           | Frame width in px                                                                                                      |
| `delay=400`           | `tools/call` reply delay in ms                                                                                         |

From the page or `agent-browser eval`:

- `send("tool-result", params)` sends another result.
- `send("tool-cancelled", {})` cancels the request.
- `theme("dark")` sends `host-context-changed`.
- `window.calls` lists every `tools/call` the card made.
- `window.size` holds the last height from `size-changed`.

Delete the copied `card.html` afterwards.

## State matrix

Capture each state at 320px and desktop width, in light and dark, with `agent-browser set viewport 1280 720 2`, and inspect each capture with `view_media`:

- Collapsed and expanded rows, 1 row, 5 rows, 6+ rows (pagination), and `more: true`.
- Loading (pause before sending the result), empty, invalid data (`{ items: [{ id: 123 }] }`), and cancelled.
- Read-only host: no action buttons, and Tab + Enter still expands rows.
- Each edit flow: saving disables buttons, success appears only after the reply, and a conflict reply shows the stale message and keeps focus.
- `document.documentElement.scrollWidth === 320` at 320px, meaning no horizontal scroll.
- Every control has an accessible name. Check the console for errors at the end.

Assert behavior through `window.calls`, for example that Mark done sent exactly one `card_mark_done` with `version: 3` and a new `requestId` on retry, and that one click on Keep sent one call with `decision: "selected"` and opened no form. Check hover colors with `getComputedStyle`, not by eye. Record a short clip of the main write flow at 15 fps.

## Server tests

Keep these in the project's test suite:

- `resources/list` and `resources/read` return `text/html;profile=mcp-app` at the versioned URI. Send the `Mcp-Name` header.
- The HTML contains an inline `<script>` with `ui/initialize`, and no `<script src=` or `<link rel="stylesheet"`.
- `tools/list` shows `resourceUri` only on `show_*` tools, and `{ visibility: ["app"] }` on every `card_*` tool.
- A display call from a client declaring the `io.modelcontextprotocol/ui` extension gets a `display` hint. A client with `{}` capabilities and a plain lookup get none.
- App-only tools are missing from any tool catalog the model reads.
- Tool and card versions are pinned, so a missed bump fails.
- Each action's contract: label, tool, `args`, and no `confirm` or `choices` on one-click actions. Find actions by label, not position, so reordering buttons doesn't break the test.
- Pure logic such as date shortcuts gets unit tests with boundary dates (Sunday, Monday, month end, leap day, time zones).

## Release checklist for every card

- [ ] Deploy to staging with fictional data. In Claude, ChatGPT, and Grok Bot, record separately whether the card renders, whether details load, and whether writes work. Test plain Grok chat and a text-only client separately.
- [ ] Ask a real question and check that the reply gives the takeaway and next step without repeating the rows.
- [ ] Narrow screens, dark mode, keyboard, empty results, and load failures behave as in the stand-in host.
- [ ] Workspace isolation, double clicks, and stale-version conflicts hold. After a write, query again and confirm only the chosen record changed.
- [ ] The `ui://` version was bumped if the HTML changed, and users know how to refresh if tools changed.
