# Card side: bridge, shell, theme, and build

## The bridge

The card and host exchange JSON-RPC 2.0 messages over `postMessage`. `@modelcontextprotocol/ext-apps` handles this for you. Know the order when you debug or write a stand-in host:

1. Card → host: `ui/initialize` request.
2. Host → card: result `{ protocolVersion, hostInfo, hostCapabilities, hostContext: { theme, styles, safeAreaInsets, … } }`.
3. Card → host: `ui/notifications/initialized`.
4. Host → card: `ui/notifications/tool-input`, then `ui/notifications/tool-result` (`{ content, structuredContent }`).
5. Later, host → card: `ui/notifications/host-context-changed` (theme switch) or `ui/notifications/tool-cancelled`.
6. Card → host: `tools/call` for card actions, `ui/open-link`, `ui/message` for a follow-up chat message, and `ui/notifications/size-changed` for height.

ChatGPT also exposes legacy `window.openai.*` aliases (`toolOutput`, `callTool`, `sendFollowUpMessage`). Use the standard bridge and fall back to `window.openai` only for gaps.

## Shell

Put this in one shared module that every card imports:

```ts
import { App, applyHostFonts, applyHostStyleVariables } from "@modelcontextprotocol/ext-apps";

export const app = new App({ name: document.title, version: "1.0.0" }, {});

export function connect() {
  function theme() {
    const context = app.getHostContext();
    const style = document.documentElement.style;
    style.colorScheme = context?.theme ?? "light dark";
    if (context?.styles?.variables) applyHostStyleVariables(context.styles.variables);
    if (context?.styles?.css?.fonts) applyHostFonts(context.styles.css.fonts);
    const safe = context?.safeAreaInsets;
    if (safe) style.padding = `${safe.top}px ${safe.right}px ${safe.bottom}px ${safe.left}px`;
  }
  app.ontoolcancelled = () => message("Request cancelled.");
  app.onhostcontextchanged = theme;
  app.connect().then(theme, () => message("Couldn’t connect. Reopen this card in chat."));
}
```

Then in each card:

```ts
const result = z.object({ items: z.array(task), more: z.optional(z.boolean()) });
app.ontoolresult = ({ structuredContent }) => {
  const parsed = result.safeParse(structuredContent);
  if (!parsed.success) return message("Couldn’t load follow-ups. Ask again in chat.");
  if (!parsed.data.items.length) return message("No follow-ups are due.");
  render(parsed.data);
};
connect();
```

- `structuredContent` is untyped. Validate it with `zod/mini` `safeParse`. Bad data gets its own message, distinct from an empty result.
- Read `view.type` or another input field from `app.ontoolinput` when the empty title depends on what was asked. For example, "Customer lists · No customer lists yet." beats a generic "Customers".
- Call a card action with `await app.callServerTool({ name: "card_mark_done", arguments })`, and check `isError` and the `error` field on the result.
- Before showing an action, check `app.getHostCapabilities()?.serverTools`. Before opening a link with `app.openLink({ url })`, check `openLinks`, and only open `http:` or `https:` URLs without credentials.
- Claude lets a card declare `availableDisplayModes` and request `fullscreen`. Grok Bot is inline only. Design for inline.

## Theme with host tokens and project fallbacks

Hosts send CSS variables through `hostContext.styles.variables`. Use them first and fall back to your own tokens:

```css
:root {
  color-scheme: light dark;
  --ink: var(--color-text-primary, light-dark(#1a1a1a, #f5f5f5));
  --muted: var(--color-text-secondary, light-dark(#5c5c5c, #b5b5b5));
  --rule: var(--color-border-tertiary, color-mix(in srgb, var(--ink) 14%, transparent));
  --radius: var(--border-radius-md, 8px);
}
html,
body {
  background: transparent;
  margin: 0;
}
body {
  container-type: inline-size;
  color: var(--ink);
  overflow-wrap: anywhere;
}
:focus-visible {
  outline: 2px solid var(--color-ring-primary, var(--ink));
}
@container (max-width: 500px) {
  button,
  input {
    min-height: 44px;
  }
  input {
    font-size: 16px;
  }
}
@media (pointer: coarse) {
  button,
  input {
    min-height: 44px;
  }
}
@media (prefers-reduced-motion: no-preference) {
  button {
    transition: background-color 130ms ease-out;
  }
}
```

Use container queries, not media queries, for width. The iframe is narrower than the viewport.

## Build one self-contained file per card

Hosts render the HTML from the resource text, so everything must be inline. An esbuild script that runs before `dev` and `build`:

```js
import { readFile, writeFile } from "node:fs/promises";
import { build } from "esbuild";

const bundle = async (entry) =>
  (await build({ entryPoints: [entry], bundle: true, minify: true, write: false })).outputFiles[0]
    .text;
const css = await bundle("src/cards/card.css");
for (const [name, title] of Object.entries({ tasks: "Follow-ups" })) {
  await writeFile(
    `src/cards/${name}.generated.html`,
    `<!doctype html>
<html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark"><title>${title}</title><style>${css}</style>
<body><main><header><h1>${title}</h1><span></span></header>
<section aria-live="polite"><div role="status" aria-label="Loading" class="skeleton"><i></i><i></i><i></i></div></section>
</main><script>${await bundle(`src/cards/${name}.tsx`)}</script></body></html>`,
  );
}
```

- Add `"build:ui": "node src/cards/build.mjs"` and run it before `dev` and `build`. Gitignore `*.generated.html`, and never edit it by hand.
- Inline fonts as base64 `woff2` data URLs, and inline SVG icons. `lucide-react` tree-shakes well.
- Import the generated file in the server with `?raw`.
- React plus a component library makes a card about 900 KB. That's acceptable. Vanilla TS works too if size matters.
- Keep the skeleton the same height as real rows so the card doesn't jump when data arrives.
