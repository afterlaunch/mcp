# AfterLaunch MCP server: your always on Growth Agent for Claude, ChatGPT, Claude Code, Cursor and Codex

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-afterlaunch-mcp-69703e61/badge.svg)](https://www.tensorblock.co/mcp/servers/github-afterlaunch-mcp-69703e61)

AfterLaunch is the always on Growth Agent and Growth Harness for your product. It connects your codebase, analytics, Google Search Console, Bing, AI visibility (ChatGPT, Perplexity, Gemini, Google AI Overviews), socials, communities, and competitors into one shared memory, prepares ranked Growth Moves your own AI ships over MCP, and verifies real Day 7 and Day 14 lift.

Two things an AI cannot do inside one session, this server does: continuously watch every surface where your product meets the internet (AI answers, Google Search, GitHub releases, PostHog, Stripe, Reddit, Hacker News, and rivals), and remember what was decided, what shipped, and what it earned. Connect Claude, ChatGPT, Claude Code, Codex, or Cursor and your own AI can read live visibility and search data, pull ranked Growth Moves, ship them, and report them live.

- **Server URL:** `https://afterlaunch.io/api/mcp` (Streamable HTTP, nothing to install or run locally)
- **Tools:** listed below; `tools/list` on connection is always current
- **Sign-in:** OAuth 2.0 for Claude and ChatGPT, or an API key for coding agents
- **Cost:** a free growth scan (`https://afterlaunch.io/scan`) and a 7-day free trial with no card required; then Starter $20, Pro $99, or Scale $149 a month
- **Licence:** MIT

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=afterlaunch&config=eyJ1cmwiOiJodHRwczovL2FmdGVybGF1bmNoLmlvL2FwaS9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgJHtlbnY6QUZURVJMQVVOQ0hfQVBJX0tFWX0ifX0=) [![afterlaunch/mcp MCP server](https://glama.ai/mcp/servers/afterlaunch/mcp/badges/score.svg)](https://glama.ai/mcp/servers/afterlaunch/mcp)

The Cursor button opens Cursor's own confirmation screen with the server filled in. It reads your key from the `AFTERLAUNCH_API_KEY` environment variable, so no key is ever written into a link or a file.

## What an agent can do with it

- **Ask for the next step.** `get_next_step` returns the one next thing to do: a move to start or finish, the work waiting for a yes, or a move to find and file, with its evidence, where to stop and what done is. Do it, then ask again; there is always a next move, and shipping is free.
- **Read AI visibility.** `get_visibility` shows how ChatGPT, Gemini, Perplexity, and Google AI Overviews answer the customer questions you track, with mention rates, the sources they cite, and the gaps where rivals are named and you are not. `get_seo`, `get_competitors`, and `get_scoreboard` cover Search Console, Bing, technical SEO, rivals, and verified Day 7 and Day 14 lift.
- **Read the ranked growth moves.** `list_feed` returns the backlog across SEO, AI visibility, competitors and distribution. `get_move` opens one with its evidence, source material, instructions and its brief.
- **Take a move and ship it.** A move's body is a brief: AfterLaunch writes nothing by default, and your own AI does the work. The AI handed a move ships it through `accept_move`, `pick_up_job` and `report_job`, asks at most one question, and reports it shipped with the live address; anything sent in your name waits for your yes. A tool that spends credits names its price first, and the agent is told to ask for your yes before it calls one.
- **Report it live.** `ship_move` records what is live and a receipt follows on the timeline. Later, `get_outcomes` and `get_scoreboard` show what it earned.

A good first session is two calls: `whoami` to confirm which product the key drives and the plan you bought, then `get_next_step` for the one next thing. `get_standup` (what shipped, what is ready, what is in flight) and `list_feed` are screens to show when asked.

## Get started

Run this in your own terminal:

```
npx afterlaunch connect
```

It finds your client, takes your key or creates your account, writes the config and tells you to restart. It covers Claude Code, Codex, Cursor, Windsurf, Gemini CLI and VS Code, and the key never passes through a chat. The steps below are the manual path.

## Install the plugin

The plugin bundles the server config and two skills: `afterlaunch-growth`, which teaches the agent the `get_next_step` loop: ask for the next step, do it and ask again, and `findable` from [afterlaunch/skills](https://github.com/afterlaunch/skills).

`findable` reads your site's code in the repository you are working in and shows you what stops search engines and AI assistants reading it; on your yes it makes a branch and commits fixes there, and it never pushes.

### Install in Claude Code

```
/plugin marketplace add afterlaunch/mcp
/plugin install afterlaunch-growth@afterlaunch
```

You sign in with your AfterLaunch account, so there is no key to create.

### Install in Cursor

This repository ships a Cursor plugin manifest (`.cursor-plugin/plugin.json`), the remote server config (`mcp.json`), the growth workflow rule (`rules/afterlaunch-growth.mdc`), and the bundled skills (`skills/`). Use the Install in Cursor button above, install from Cursor's plugin directory, or link the repository into `~/.cursor/plugins/local/afterlaunch-growth` and reload Cursor. Export `AFTERLAUNCH_API_KEY` in your shell before opening Cursor.

### Install in Gemini CLI

```sh
gemini extensions install https://github.com/afterlaunch/mcp
```

Gemini CLI reads `gemini-extension.json`, asks for your AfterLaunch API key, and stores it in the system keychain as the bearer header for `https://afterlaunch.io/api/mcp`.

For the manual configs below (Cursor and Codex), export the key in your shell before you open the client:

```sh
export AFTERLAUNCH_API_KEY=al_your_key_here
```

## Connect in one minute

You need a scanned product first. Paste your website URL into the free growth scan at [afterlaunch.io/scan](https://afterlaunch.io/scan) (no card required), because connecting needs a scanned product. The server URL is the same everywhere:

```
https://afterlaunch.io/api/mcp
```

Never put a key in that URL, and never paste a key into a chat.

### Claude (web and mobile)

1. Open Customize, then Connectors, and add a custom connector.
2. Paste `https://afterlaunch.io/api/mcp` as the server URL and press Add.
3. Open AfterLaunch under Connectors, press Connect, and approve.

You sign in with your AfterLaunch account, so there is no key to create. Add it once on claude.ai and it is available in the mobile app. Free Claude plans allow one custom connector. On a Team or Enterprise plan an owner adds it once in organisation settings.

### ChatGPT

1. Open Settings, then Security and login, and turn on Developer mode.
2. In Plugins, press the plus button to create a developer-mode app.
3. Paste `https://afterlaunch.io/api/mcp` as the app's endpoint.
4. Choose OAuth for authentication and create the app.
5. Sign in to AfterLaunch and approve.

### Claude Code

Create an API key at [afterlaunch.io/app/connect#keys](https://afterlaunch.io/app/connect#keys), then run:

```sh
claude mcp add afterlaunch --scope user --transport http https://afterlaunch.io/api/mcp --header "Authorization: Bearer YOUR_AFTERLAUNCH_API_KEY"
```

Replace YOUR_AFTERLAUNCH_API_KEY with the key. It goes into your private user config (`~/.claude.json`), outside every repository, so it is never committed. Or [install the plugin](#install-in-claude-code).

### Codex

```sh
codex mcp add afterlaunch --url https://afterlaunch.io/api/mcp --bearer-token-env-var AFTERLAUNCH_API_KEY
```

Codex reads the key from `AFTERLAUNCH_API_KEY` in your environment and sends it as a bearer header. The token never lands on disk.

### Cursor

Use the install button above, or add this to `.cursor/mcp.json` (per project) or `~/.cursor/mcp.json` (every project):

```json
{
  "mcpServers": {
    "afterlaunch": {
      "url": "https://afterlaunch.io/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:AFTERLAUNCH_API_KEY}"
      }
    }
  }
}
```

Cursor expands the placeholder from your shell, so set `AFTERLAUNCH_API_KEY` before you open the project.

### Always-on agents

An agent that runs on a schedule (OpenClaw, Hermes Agent, a Claude scheduled task, the Claude Agent SDK) uses the same server and the same key. When you name a move, it accepts it, wins the job with `pick_up_job`, asks at most one question through `report_job`, and reports the move shipped with its live address only after you have said yes to publishing it.

The standing orders for that agent are served raw, so one line prints them:

```sh
curl https://afterlaunch.io/agents/always-on.md
```

Paste them where your runtime keeps its standing instructions. The per-runtime connect lines, scheduler lines and where each one keeps its orders are at [afterlaunch.io/agents/always-on](https://afterlaunch.io/agents/always-on).

### Gemini CLI

```sh
gemini extensions install https://github.com/afterlaunch/mcp
```

Gemini CLI asks for your AfterLaunch API key and keeps it in the system keychain. It sends it only as the bearer header to `https://afterlaunch.io/api/mcp`.

### Other clients

The onboarding guide at [afterlaunch.io/agents/onboard.md](https://afterlaunch.io/agents/onboard.md) carries the exact command or config for VS Code, Windsurf, Gemini CLI and Cline too, and says which have been checked. It is written for an AI to read, so you can also just tell your agent to follow it. No account yet? An agent that can run commands can start one for you: it sends your site address and email, you approve one email, and the key is handed over once. The steps are in that same guide.

## Tools

The live catalogue with exact input schemas is `tools/list` on connection, and the one-page reference in this repository is [`skills/afterlaunch-growth/reference/tools.md`](skills/afterlaunch-growth/reference/tools.md).

### Start a session

| Tool | Scope | What it does |
|---|---|---|
| `whoami` | read | Confirms the key works: the plan you bought (Starter, Pro or Scale), which product it drives, its scopes and trial end. |
| `get_next_step` | read | The one next thing to do, with the move and its evidence, where to stop, what done is and the line to tell the person. Call it again after each step. |
| `get_standup` | read | A screen: what shipped and what it moved, the top moves ready now, and what the engine did on its own. |
| `get_enrollment` | read | The product run summary: product URL, plan, trial end, time zone and delivery settings. |
| `get_setup_snippet` | read | The paste-ready growth section for a repository CLAUDE.md or AGENTS.md. |

### Read the ranked growth moves

| Tool | Scope | What it does |
|---|---|---|
| `list_feed` | read | The ranked moves across SEO, AI visibility, competitors and distribution, each with its brief. |
| `get_move` | read | One move in full: evidence, source material, instructions and its brief. |

### Read AI visibility, SEO and the record

| Tool | Scope | What it does |
|---|---|---|
| `get_visibility` | read | How ChatGPT, Gemini, Perplexity and Google AI Overviews answer the tracked questions: share of voice, cited sources, gaps, trend. |
| `list_tracked_prompts` | read | The customer questions every AI visibility reading is taken against (15 on Starter, 50 on Pro and Scale). |
| `get_seo` | read | The site-wide SEO audit: issue groups by severity, weekly score trend, page performance, links and authority. |
| `get_competitors` | read | The competitor roster with measured stats for you and each rival. |
| `get_snapshot` | read | The Growth Snapshot the run started from: positioning, discoverability score, day-0 baselines. |
| `get_outcomes` | read | What shipped moves earned: tracked-link clicks, shipped counters, the weekly scoreboard. |
| `get_scoreboard` | read | Did the work move anything: AI visibility at the start and end of a period, with receipts. |
| `get_activity` | read | The timeline of what the agent and the owner already did and why, newest first. |
| `get_loop_status` | read | The automated growth loops and their schedule. |
| `get_experiments` | read | Growth content experiments already run, newest first, with their evidence. |
| `get_content_calendar` | read | The content calendar with source drafts and the current Board state. |

### Take a move and ship it

| Tool | Scope | What it does |
|---|---|---|
| `accept_move` | act | Accepts a move once the owner says yes and records one preparation attempt. |
| `update_draft` | act | Replaces a pending move's draft body before it ships. |
| `ship_move` | act | Records that the work is live, after the owner confirms. It records; it never publishes. |
| `revise_move` | act | Starts a new preparation attempt in place of the current one, once the owner asks for a revision. Never publishes. |
| `withdraw_move` | act | Cancels unfinished work and returns the move to pending, once the owner asks. Never publishes. |
| `adopt_move_result` | act | Adopts work prepared before attempt tracking as the move's prepared result, for the owner's review. Never publishes. |
| `correct_move_publication` | act | Archives a shipped move whose recorded publication the owner says is wrong, keeping its history. Never publishes. |
| `skip_move` | act | Dismisses a move with a reason from a closed list, which shapes later moves. |
| `archive_move` | act | Hides a move without recording a verdict. |
| `undo_move` | act | Restores a just-shipped or just-skipped move to pending. |
| `dismiss_gap` | act | Sets aside one AI visibility gap the owner will not act on. |
| `propose_move` | act | Puts a community thread you found on the board as a pending, draft-only move. |
| `list_queue` | act | Moves the owner has said yes to and handed to the agent, oldest first. |
| `pick_up_job` | act | Claims one queued job so no other agent works it too. |
| `report_job` | act | Reports a claimed job: running, needs input, ready for review, shipped or failed. |

### Saved outputs and content

| Tool | Scope | What it does |
|---|---|---|
| `list_outputs` | read | The marketing and distribution outputs saved for this product, newest first. |
| `get_output` | read | One saved output in full by id. |
| `set_output_status` | act | Marks one saved output shipped or skipped. It publishes nothing. |
| `redraft_output` | act | Replaces a saved output's body before it ships; the previous version is kept. |
| `record_content` | act | Files a content idea, an original X draft or a research outcome on the calendar. |

### Memory, voice and claims

| Tool | Scope | What it does |
|---|---|---|
| `list_kb_pages` | read | The Memory pages your AI writes from, with summaries. |
| `get_kb_page` | read | One Memory page by slug, in full. |
| `get_voice_profile` | read | A starting point for the voice: tone, phrases, vocabulary, what it avoids. The voice itself lives with your own AI, through the voice skill (`get_setup_snippet` mode `voice_skill`). |
| `get_business_context` | read | Positioning, audience, pricing, features, competitors and the saved growth strategy. |
| `get_claims` | read | The claim library: measured numbers the owner will stand behind, each with its caveat. |
| `record_claim` | act | Adds one measured number, with its caveat, to the claim library. |
| `record_insight` | act | Writes one durable fact about the owner or product into Memory. |
| `record_profile` | act | Files a public directory profile the person already has, so a weekly check confirms it is live. |
| `add_competitor` | act | Adds one company the person confirmed they compete with to the rival roster. |

### Run more work (these spend credits, so confirm first)

| Tool | Scope | What it does |
|---|---|---|
| `refresh_scan` | write | Runs an on-demand AI visibility scan. One per scan type per product per local day. |

### Questions and connections

| Tool | Scope | What it does |
|---|---|---|
| `track_prompt` | config | Adds one customer question to the AI visibility set. |
| `untrack_prompt` | config | Removes one question from the set. |
| `list_connections` | read | Which data sources and channels are connected: GA4, Search Console, Google Business Profile, LinkedIn, Reddit. |
| `start_connection` | write | Mints a one-time link the owner opens in their own browser to approve a connection. |
| `poll_connection` | read | Checks whether the owner finished connecting. |
| `disconnect_connection` | config | Disconnects a source or channel and deletes its stored credential. |

### Schedule (Pro and Scale)

| Tool | Scope | What it does |
|---|---|---|
| `set_loop_cadence` | config | Slows or pauses a lane on this product's schedule. |
| `set_scan_config` | config | Reads the AI visibility scan config and what a scheduled scan takes, or slows or pauses the scan. |

### Billing

| Tool | Scope | What it does |
|---|---|---|
| `create_checkout` | act | Only creates a hosted checkout link for a plan. It takes no payment details and charges nothing; the owner pays on the checkout page in their own browser. |
| `create_topup` | act | Only creates a hosted credit top-up checkout link (paid plan only). It takes no payment details and charges nothing; the owner pays on the checkout page in their own browser. |

Out of credits: With no plan yet, `create_checkout` mints a checkout link for a plan. On Starter or Pro, `create_topup` mints a top-up link, or your user moves up a plan in Settings at https://afterlaunch.io/app/settings/billing. On Scale, `create_topup` mints a top-up link. Your user pays on the hosted page in their own browser; never present it as a purchase you made.

## Authentication

- **OAuth 2.0** for Claude and ChatGPT custom connectors. You sign in with your AfterLaunch account and approve. Discovery starts at `https://afterlaunch.io/.well-known/oauth-protected-resource/api/mcp`. The scopes are `read`, `act` and `write`.
- **API key** for coding agents and plain HTTPS. Create one at [afterlaunch.io/app/connect#keys](https://afterlaunch.io/app/connect#keys) (Connect your AI, under API access). Send it as `Authorization: Bearer al_...`. A key carries `read`, `act` and `write`, and `config` as well on the paid plan. It is shown once, so store it securely, keep it in an environment variable rather than a config file you commit, and never paste it into a chat.

What the scopes allow:

| Scope | What it covers |
|---|---|
| `read` | The next step, the moves, the measured record, Memory, loops and saved outputs. |
| `act` | Accepting, shipping, skipping, redrafting, archiving and restoring moves, the job queue, writing to Memory, and checkout links. Free. |
| `write` | The metered run (`refresh_scan`) and starting a connection. Bounded by credits and per-account daily and monthly caps. |
| `config` | Tracked questions and disconnecting a source. |
| `egress` | Publishing to a channel. Self-serve keys never carry it and no MCP tool uses it, so an agent cannot post on your behalf without a human. |

## Questions

### What tools help a SaaS product get mentioned in ChatGPT answers?

No tool controls what ChatGPT says. What helps is the work that gives the engines something true to cite: clear pages that answer the questions your customers ask, accurate listings and mentions on the sites the engines already cite, and AI crawlers allowed to read your site. AfterLaunch is one tool for that work. It measures which questions your product is missing from, which sources the engines cite instead, and turns each gap into a ranked move briefed for your AI. There is a longer plain guide at [afterlaunch.io/learn/tools-to-get-mentioned-in-chatgpt](https://afterlaunch.io/learn/tools-to-get-mentioned-in-chatgpt).

### How do I know if ChatGPT recommends my product?

Ask it the questions your customers ask and read the answers, then repeat that across engines and over time, because one answer proves little. AfterLaunch does the repeating. The free AI visibility check at [afterlaunch.io](https://afterlaunch.io) asks ChatGPT and Perplexity, and every paid plan asks ChatGPT, Gemini, Perplexity and Google AI Overviews. Through this server, `get_visibility` returns the results and `track_prompt` sets the customer questions to watch. Every reading carries its own sample count, so treat a change as indicative unless the data says otherwise.

### What are the best GEO tools for SaaS startups?

It depends on what you need. Some GEO tools give you a reading of where you stand. Others also do the work that changes the reading. AfterLaunch is built for the second need: it reads AI visibility, SEO and competitors, ranks the moves, and hands over each one with its evidence. [afterlaunch.io/learn/geo-tools-for-saas-startups](https://afterlaunch.io/learn/geo-tools-for-saas-startups) goes through the options.

### Which agentic SEO tools do the growth work for you?

AfterLaunch does the research and the ranking; your own AI does the work and ships it, with your say-so at each step. The AI handed a move ships it and reports the live address; anything sent in your name waits for your yes, and `ship_move` records that the work is live, never publishes it.

### Do I need to install anything?

No. It is a remote server. There is no local process and nothing to run on your machine.

### What does it cost?

The free AI visibility check and a 7-day trial cost nothing and need no card. Then Starter $20, Pro $99 or Scale $149 a month; one balance of credits pays for the schedule and anything you run.

### Does it post to my social accounts?

No. It briefs the work, your own AI writes it, and anything sent in your name goes out only on your yes. A self-serve key has no permission to publish to a channel. On Reddit and Hacker News the posture is draft-only for the connected agent as well.

## Links

- [afterlaunch.io](https://afterlaunch.io)
- [Developers page and API reference](https://afterlaunch.io/developers)
- [Agent setup guide, per client](https://afterlaunch.io/agents/onboard.md)
- [Always-on agents](https://afterlaunch.io/agents/always-on)
- [llms.txt](https://afterlaunch.io/llms.txt)
- [OpenAPI description](https://afterlaunch.io/api/v1/openapi.json)
- [MCP discovery descriptor](https://afterlaunch.io/.well-known/mcp.json)
- [Pricing](https://afterlaunch.io/pricing)
- Official MCP registry name: `io.afterlaunch/agentic-growth-marketing`

## Teach your agent to reach for AfterLaunch

Add the Growth section to your repository's `CLAUDE.md` (read by Claude Code) or `AGENTS.md` (read natively by Codex, Cursor, Copilot, Gemini CLI, Windsurf, Aider and others). The canonical copy is served raw, so one line prints it:

```
curl https://afterlaunch.io/agents/snippet.md
```

Read it, then paste it into your file yourself. Nothing writes to your files on your behalf.

## What is in this repository

- `.claude-plugin/marketplace.json`: the Claude plugin marketplace manifest.
- `plugins/afterlaunch-growth/`: the Claude plugin: its manifest, its server config (the URL alone; you sign in with OAuth), its README and two skills, `afterlaunch-growth` and `findable` (not `roughen`, whose script the directory does not accept).
- `.cursor-plugin/plugin.json`, `mcp.json`, and `rules/afterlaunch-growth.mdc`: the Cursor plugin manifest, remote server config (URL plus bearer header filled from the `AFTERLAUNCH_API_KEY` variable), and Cursor workflow rule.
- `gemini-extension.json`: the Gemini CLI extension manifest (URL plus bearer header filled from the `AFTERLAUNCH_API_KEY` setting).
- `lhm.plugin.json`: the LobeHub market listing manifest.
- `skills/afterlaunch-growth/`: the skill and its one-page tool reference.
- `llms-install.md`: machine setup from that file alone.
- `server.json`: the manifest published to the official MCP registry.
- `glama.json`: the maintainer claim for the Glama listing.
- `assets/logo-400.png`: the 400x400 icon.
- `skills/roughen/` and `skills/findable/`: two skills copied from [afterlaunch/skills](https://github.com/afterlaunch/skills).
- `THIRD_PARTY.md`: the notices for the MIT work `roughen` adapts.

Maintained by Team AfterLaunch. Licence: MIT.
