# building-mcp-cards

An agent skill for building, restyling, debugging, and testing MCP Apps cards: the interactive `ui://` views that Claude, ChatGPT, Grok Bot, and Amp render inline for an MCP tool result.

It covers when a card is worth building, how to split display tools from lookups, how to stop the model repeating the card as a table, host theming, one-click actions, versioned resources, known bugs with fixes, and a stand-in host page for local previews.

## Install

Install only this skill into the current project:

```bash
npx skills add hui/skills --skill building-mcp-cards
```

Add `-g` to install it for every project:

```bash
npx skills add hui/skills --skill building-mcp-cards -g
```

Your agent loads it when you work on MCP cards. See the [skills CLI](https://www.skills.sh/docs/cli) for other options.

## Contents

- [SKILL.md](SKILL.md): when to build a card, the workflow, and the rules people most often miss.
- [reference/server.md](reference/server.md): resources, tool kinds, display hints, versions, and caching.
- [reference/card.md](reference/card.md): the bridge, the `App` shell, theming, and the single-file build.
- [reference/design.md](reference/design.md): layout, actions, and the states every card needs.
- [reference/bugs.md](reference/bugs.md): known bugs with root causes and fixes.
- [reference/testing.md](reference/testing.md): the state matrix, server tests, and the release checklist.
- [reference/hosts.md](reference/hosts.md): what each host supports.
- [scripts/host.html](scripts/host.html): a stand-in host for previewing cards locally.
