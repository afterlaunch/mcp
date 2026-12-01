# AfterLaunch

AfterLaunch is the growth agent for your product. It watches your AI visibility and SEO, decides your next move and puts your own AI to work on it.

Two things an agent cannot do inside one session, this server does: see what the answer engines say about a product today, and remember what was decided, what shipped and what it earned.

- **Server URL:** `https://afterlaunch.io/api/mcp` (Streamable HTTP, nothing to install or run locally)
- **Sign-in:** OAuth 2.0
- **Cost:** the free AI visibility check and a 7-day trial cost nothing and need no card; then Starter $20, Pro $99 or Scale $149 a month
- **Licence:** MIT

## What an agent can do with it

- **Ask for the next step.** `get_next_step` returns the one next thing to do: a move to start or finish, the work waiting for a yes, or a move to find and file, with its evidence, where to stop and what done is. Do it, then ask again; there is always a next move, and shipping is free.
- **Read AI visibility.** `get_visibility` shows how ChatGPT, Gemini, Perplexity and Google AI Overviews answer the customer questions you track, with share of voice, the sources they cite and the gaps where rivals are named and you are not. `get_seo`, `get_competitors` and `get_scoreboard` cover the rest of the record.
- **Read the ranked growth moves.** `list_feed` returns the backlog across SEO, AI visibility, competitors and distribution. `get_move` opens one with its evidence, source material, instructions and its brief.
- **Take a move and ship it.** A move's body is a brief: AfterLaunch writes nothing by default, and your own AI does the work. The AI handed a move ships it through `accept_move`, `pick_up_job` and `report_job`, asks at most one question, and reports it shipped with the live address; anything sent in your name waits for your yes. A tool that spends credits names its price first, and the agent is told to ask for your yes before it calls one.
- **Report it live.** `ship_move` records what is live and a receipt follows on the timeline. Later, `get_outcomes` and `get_scoreboard` show what it earned.

The plugin bundles the server config and two skills: `afterlaunch-growth`, which teaches the agent the `get_next_step` loop: ask for the next step, do it and ask again, and `findable` from [afterlaunch/skills](https://github.com/afterlaunch/skills).

`findable` reads your site's code in the repository you are working in and shows you what stops search engines and AI assistants reading it; on your yes it makes a branch and commits fixes there, and it never pushes.

## Install

### Claude Code

```
/plugin marketplace add afterlaunch/mcp
/plugin install afterlaunch-growth@afterlaunch
```

You sign in with your AfterLaunch account, so there is no key to create.

### Claude

1. Open AfterLaunch under Connectors and press Connect.
2. Approve AfterLaunch.

## Tools

The live catalogue with exact input schemas is `tools/list` on connection, and the one-page reference in this repository is [`skills/afterlaunch-growth/reference/tools.md`](skills/afterlaunch-growth/reference/tools.md).

## Authentication

- **OAuth 2.0** for Claude and ChatGPT custom connectors. You sign in with your AfterLaunch account and approve. Discovery starts at `https://afterlaunch.io/.well-known/oauth-protected-resource/api/mcp`. The scopes are `read`, `act` and `write`.

What the scopes allow:

| Scope | What it covers |
|---|---|
| `read` | The next step, the moves, the measured record, Memory, loops and saved outputs. |
| `act` | Accepting, shipping, skipping, redrafting, archiving and restoring moves, the job queue, writing to Memory, and checkout links. Free. |
| `write` | The metered run (`refresh_scan`) and starting a connection. Bounded by credits and per-account daily and monthly caps. |
| `egress` | Publishing to a channel. Self-serve keys never carry it and no MCP tool uses it, so an agent cannot post on your behalf without a human. |

## Questions

### Do I need to install anything?

No. It is a remote server. There is no local process and nothing to run on your machine.

### Does it post to my social accounts?

No. It briefs the work, your own AI writes it, and anything sent in your name goes out only on your yes. A self-serve key has no permission to publish to a channel. On Reddit and Hacker News the posture is draft-only for the connected agent as well.

## Links

- [afterlaunch.io](https://afterlaunch.io)
- [Developers page and API reference](https://afterlaunch.io/developers)
- [llms.txt](https://afterlaunch.io/llms.txt)
- [Pricing](https://afterlaunch.io/pricing)

Maintained by Team AfterLaunch. Licence: MIT.
