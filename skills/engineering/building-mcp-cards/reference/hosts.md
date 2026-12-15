# Host support

Status as researched in December 2026. Recheck the docs before relying on a row.

|                          | Claude.ai and Desktop         | ChatGPT                                | Grok Bot and Grok Build                                                                               | Amp                                                                 |
| ------------------------ | ----------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Remote MCP               | Yes                           | Yes (custom connectors)                | Yes, HTTP only                                                                                        | Yes                                                                 |
| Inline cards             | Yes                           | Yes                                    | Yes                                                                                                   | Yes, and groups parallel results into pages                         |
| Card buttons call tools  | Yes                           | Yes                                    | Yes, scoped to the card's own server and `visibility: ["app"]` tools. Writes need a recent user click | Not verified                                                        |
| Fullscreen or side panel | Yes (`availableDisplayModes`) | Yes                                    | No, inline only                                                                                       | No                                                                  |
| Height                   | Auto-fits. No nested scroll   | Auto-fits                              | Full width, grows to `size-changed` height                                                            | —                                                                   |
| What the model sees      | `content` text only           | `content` and `structuredContent`      | Not verified                                                                                          | Tool description and `structuredContent`. Not server `instructions` |
| Refresh tools            | New conversation              | Plugins → app → Refresh, then new chat | Not verified                                                                                          | Refresh Tools                                                       |

Notes:

- Claude Code renders tool results as text and shows no card.
- Claude.ai connects from Anthropic's cloud, so `localhost` is unreachable. Use a staging URL or a tunnel.
- Claude serves cards from a hashed `*.claudemcpcontent.com` domain (`ui.domain`). Grok Bot uses `sandbox="allow-scripts"` and honors `_meta.ui.csp`.
- Plain grok.com chat supports custom MCP but has no documented card support. Test it separately.
- Published ChatGPT plugins update through OpenAI review, not Refresh.

## Docs

- MCP Apps overview: https://modelcontextprotocol.io/extensions/apps/overview
- ext-apps SDK API: https://modelcontextprotocol.github.io/ext-apps/api/index.html and https://github.com/modelcontextprotocol/ext-apps
- Claude: https://claude.com/docs/connectors/building/mcp-apps/getting-started, plus `display-modes` and `design-guidelines` under the same path
- ChatGPT: https://developers.openai.com/apps-sdk/build/chatgpt-ui
- Grok Bot: https://docs.grok.com/grok-bot/mcp
- Grok Build: https://grok.com/help/customization/mcp
