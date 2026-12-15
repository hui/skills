# Server side: resources, tools, and hints

Examples use `@modelcontextprotocol/server` v2. The same `_meta` keys work with any MCP SDK.

## Register the card resource

```ts
const mimeType = "text/html;profile=mcp-app";
const tasksUri = "ui://example/tasks-v4.html"; // bump the version on every HTML change

server.registerResource("Follow-ups card", tasksUri, { mimeType }, () => ({
  contents: [
    {
      uri: tasksUri,
      mimeType,
      text: tasksHtml, // generated file imported with ?raw
      _meta: {
        ui: { prefersBorder: true },
        // ChatGPT reads this. It must sit inside the contents entry, next to uri and text.
        "openai/widgetDescription":
          "Shows open follow-ups. The user sees every row, so give the takeaway, gaps and next step instead of repeating the rows.",
      },
    },
  ],
}));
```

- `prefersBorder: true` lets the host draw the outer frame, so the card draws none.
- `_meta.ui.csp` (`connectDomains`, `resourceDomains`, `frameDomains`, `baseUriDomains`) is only needed if the card loads remote assets. Inline everything and skip it.

## Three kinds of tools

| Kind        | Name                                      | `_meta`                           | Model sees it | Renders a card     |
| ----------- | ----------------------------------------- | --------------------------------- | ------------- | ------------------ |
| Lookup      | `search_contacts`, `list_tasks`           | none                              | yes           | no                 |
| Display     | `show_customers`, `show_tasks`            | `{ ui: { resourceUri } }`         | yes           | yes, on every call |
| Card action | `card_mark_done`, `get_customer_overview` | `{ ui: { visibility: ["app"] } }` | no            | no                 |

Why the split: the model ran three parallel searches (lists, companies, contacts) and every call rendered its own card, including an empty "No records" card. Amp grouped them into one paged view and opened on the empty page.

Description wording that worked:

- Lookup: "Look up saved records … without showing a card: check duplicates, resolve IDs and versions, and count. To show records to the user, call show_customers instead."
- Display: "Show saved records to the user in a Customers card, with the same input as search_contacts. Call it once per answer, for the view the user asked about. Skip kinds whose count is 0. After the card, reply with the takeaway, gaps and next step, not a table of the same rows."

Keep the old lookup names when splitting. Existing skills and evals keep working, and old clients simply stop getting a card.

One-click card actions still need server-side safety: give each click its own `requestId`, send the record `version`, and return `version_conflict` when the data changed. For a preview built from external data, sign or encrypt a short-lived token tied to the user, and reject it for anyone else.

Leave app-only tools out of any tool list you show the model, such as a `get_context` catalog. Add a test that every `card_*` tool has `_meta.ui` equal to `{ visibility: ["app"] }`.

## Stop the model repeating the card

No host tells the model that a card is on screen:

- Claude gives the model only the `content` text ([anthropics/claude-ai-mcp#1360](https://github.com/anthropics/claude-ai-mcp/issues/1360)).
- ChatGPT gives it `content` and `structuredContent`, never `_meta`.
- Amp shows the model the tool description and `structuredContent`. Server `instructions` never reach it.

So say it in all three places the model can see:

1. The display tool description ends with "After the card, reply with the takeaway, gaps and next step, not a table of the same rows."
2. The result carries a `display` hint in `structuredContent`, and in the `content` text if you serialize it:

```ts
// Hosts don't tell the model that a card is on screen, so card results say so themselves.
const cardResult = (card: string, data: object) => {
  if ("error" in data) return toolResult(data);
  const capabilities = server.server.getClientCapabilities();
  const display = !capabilities
    ? `If this client shows a ${card} card for this result, the user already sees these rows. Then reply with the takeaway, gaps and next step, not a table of the rows.`
    : capabilities.extensions?.["io.modelcontextprotocol/ui"]
      ? `The user sees these rows in the ${card} card. Reply with the takeaway, gaps and next step, not a table of the rows.`
      : undefined;
  return toolResult(display ? { display, ...data } : data);
};

const toolResult = (data: object) => ({
  isError: "error" in data,
  content: [{ type: "text" as const, text: JSON.stringify(data) }],
  structuredContent: { ...data },
});
```

3. `openai/widgetDescription` on the resource, shown above.

This reduces duplication but can't guarantee it. No host offers a way to force the reply.

## Help the model skip empty cards

Return record counts (`counts: { companies, contacts, openTasks }`) from the context tool and from frequently called reads. Models often skip the context tool mid-chat. Describe the rule: "Skip kinds whose count is 0."

## Versions and caching

- Hosts cache `ui://` resources by URI. ChatGPT may keep a compatible update at the same URI for up to an hour. Bump `-vN` in the URI every time the card HTML changes, and change it everywhere it's referenced, including tests. A change to a shared stylesheet or shell changes every card that bundles it, so bump all of those URIs.
- Hosts cache the tool list too. ChatGPT reads it once when the user connects. A server that builds a new instance per request has no session to send `notifications/tools/list_changed`.
- Publish a `toolsVersion` constant, have clients send back the version they cached, and show host-specific refresh steps when it differs:
  - ChatGPT: Plugins → the app → **Refresh**, then start a **new chat**, because open chats keep the old list.
  - Amp: **Refresh Tools** in the MCP server settings.
  - Claude: start a new conversation.
- Pin both versions in a test so a missed bump fails CI.
