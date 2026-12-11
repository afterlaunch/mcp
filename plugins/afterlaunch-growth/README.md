# AfterLaunch

AfterLaunch is your always on Growth Agent and Growth Harness over MCP. It connects your codebase (GitHub), product analytics (PostHog and GA4), Google Search Console, Bing, Stripe, AI visibility (ChatGPT, Perplexity, Gemini, and Google AI Overviews), socials, communities, and competitors into one shared memory, prepares ranked Growth Moves your own AI ships, and verifies real Day 7 and Day 14 lift.

Two things an agent cannot do inside a single session, AfterLaunch does continuously: track how AI answer engines and search talk about your product today, and remember what was decided, what shipped, and what actually moved rankings and citations.

- **Server URL:** `https://afterlaunch.io/api/mcp` (Streamable HTTP, nothing to install or run locally)
- **Sign-in:** OAuth 2.0 (sign in with your AfterLaunch account; no manual credentials to create or paste)
- **Pricing:** Free growth scan at [afterlaunch.io/scan](https://afterlaunch.io/scan) and a 7-day free trial (no card required); then Starter $20/mo, Pro $99/mo, or Scale $149/mo
- **Licence:** MIT

## What your AI can do with it

- **Ask for the next move (`get_next_step`).** Returns the highest-leverage next move with live evidence, where to stop, and what done looks like. Execute it, report it shipped, and ask again.
- **Read AI visibility and search (`get_visibility`, `get_seo`, `get_competitors`, `get_search_console`, `get_bing_search`).** See how ChatGPT, Perplexity, Gemini, and Google AI Overviews answer the questions your customers ask, which pages they cite, where rivals outrank you, and what needs fixing on your site.
- **Connect your product stack (`get_github`, `get_product_analytics`, `get_analytics`, `get_revenue`).** Ground every move and social post in real PRs shipped, PostHog/GA4 metrics, and revenue milestones.
- **Work the ranked Growth Moves queue (`list_feed`, `get_move`, `list_queue`, `pick_up_job`, `report_job`).** Every move arrives as a complete brief with evidence and acceptance criteria. Anything sent in your name waits for your explicit approval. Any tool that spends credits states its price first.
- **Verify real outcomes (`ship_move`, `get_outcomes`, `get_scoreboard`).** Records what went live and measures Day 7 and Day 14 movement against your frozen baseline.

This plugin bundles the remote MCP connector and two skills:
- `afterlaunch-growth`: teaches Claude the `get_next_step` growth loop over MCP.
- `findable`: audits your local repository for crawlability, sitemap, metadata, and structured data issues, and opens fixes only on your approval.

## Install

### Claude Code

```
/plugin marketplace add afterlaunch/mcp
/plugin install afterlaunch-growth@afterlaunch
```

Sign in via OAuth when prompted.

### Claude (Web and Desktop)

1. Open AfterLaunch under Connectors or Plugins and click **Connect**.
2. Sign in with your AfterLaunch account and approve the scopes.

## Authentication and Scopes

- **OAuth 2.0** discovery starts at `https://afterlaunch.io/.well-known/oauth-protected-resource/api/mcp`.
- No local credentials or environment variables are read from your machine.

| Scope | What it covers |
|---|---|
| `read` | Next step, Growth Moves, AI visibility, SEO, competitors, connected analytics, Product Memory, loops, and saved outputs. |
| `act` | Accepting, shipping, skipping, archiving, and restoring moves, the job queue, and writing to Product Memory. Free. |
| `write` | On-demand scans (`refresh_scan`) and starting a data-source connection. Bounded by plan credits and daily/monthly spend caps. |
| `egress` | Direct publishing to external channels. Never granted to self-serve connections and not exposed as an MCP tool, so Claude never posts publicly without you. |

## Data Handling

- AfterLaunch stores your account profile, connected source readings, Product Memory rules, Growth Moves, and verification receipts while your account is active.
- Neither bundled skill sends data to any service other than `https://afterlaunch.io/api/mcp`.
- Full privacy policy: [afterlaunch.io/privacy](https://afterlaunch.io/privacy).

## Links

- [Website](https://afterlaunch.io)
- [Free Growth Scan](https://afterlaunch.io/scan)
- [Connect Your AI & Docs](https://afterlaunch.io/agents)
- [Pricing](https://afterlaunch.io/pricing)
- [Support](https://afterlaunch.io/contact) (`hello@afterlaunch.io`)

Maintained by Team AfterLaunch. Licence: MIT.
