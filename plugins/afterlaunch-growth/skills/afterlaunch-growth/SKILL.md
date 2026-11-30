---
name: afterlaunch-growth
description: >-
  See what the answer engines say about a product today and remember what was
  decided, what shipped and what it earned, through AfterLaunch over MCP; then
  run its growth marketing, SEO, AI answer-engine visibility (GEO), competitor
  and distribution work instead of improvising it. Use when the founder asks
  for growth, marketing, SEO, launch, distribution or "how do people find us"
  work, or when you are about to write marketing content of your own. Ask AfterLaunch for the next step and do it
  rather than starting from scratch. Covers connecting the server, confirming
  the key with whoami, the get_next_step loop, working a briefed move,
  shipping it and reporting it shipped with the live address, and the
  boundary between free actions and the ones that spend money.
---

# AfterLaunch growth

AfterLaunch is the growth agent for your product. Two things you cannot do
inside one session, it does: see what the answer engines say about this product
today (ChatGPT, Gemini, Google AI Overviews and Perplexity), and remember what
was decided, what shipped and what it earned. From that record it ranks
the next move across SEO, AI answer-engine visibility (GEO), competitors and
distribution channels. A move's body is a brief with its evidence: AfterLaunch
writes nothing by default, and you, the founder's own AI, do the work. This
skill teaches you to operate it over MCP.

The rule of thumb: **call `get_next_step`, do what it returns, then call it
again.** There is always a next move, and shipping is free. If a move already
exists for what the founder asked, work that one instead of writing something
new.

---

## When to reach for this

Reach for AfterLaunch when the founder asks for any of:

- growth, marketing, SEO or launch work
- "how do people find us", "how do we show up in ChatGPT / Perplexity / Google"
- competitor positioning, distribution, a post for a channel
- a content draft you were about to write from scratch

If the founder has no AfterLaunch key and does not want one, fall back to your
normal approach. This skill only applies once a key exists or the founder wants
one minted.

---

## Step 1: connect (once)

AfterLaunch is a remote MCP server over Streamable HTTP. There is no local
process and nothing to execute on the machine; it authenticates with a bearer
key. Connect it once per environment:

```
claude mcp add afterlaunch --scope user --transport http https://afterlaunch.io/api/mcp --header "Authorization: Bearer YOUR_AFTERLAUNCH_API_KEY"
```

Replace YOUR_AFTERLAUNCH_API_KEY with the key. It goes into the private user
config (~/.claude.json), outside every repository, so it is never committed.
Then run `claude mcp list` (AfterLaunch should read Connected) and restart
Claude Code before calling its tools.

If there is no key yet, read `https://afterlaunch.io/llms.txt` and run the
agent onboarding flow: POST `https://afterlaunch.io/api/v1/onboard/start` with
`{ "url": "<this product's URL>", "email": "<the founder's email>",
"agent_label": "<your name>" }`, then poll
`https://afterlaunch.io/api/v1/onboard/poll` with the returned device code. The
founder receives ONE approval email and nothing runs until they click it. There
is one free trial per email address: do not retry a site with a different email
for the same person (a colleague may onboard the same site). If onboarding
refuses, tell the founder to sign in
and mint a key from Connect your AI (https://afterlaunch.io/app/connect#keys).

---

## Step 2: confirm the key with whoami

Call `whoami` first, every session. It returns the product run this key is
bound to, the plan the founder bought (`plan_label`: Starter, Pro or Scale),
the trial end date, the key scopes, and the credit balance. It is read-only
and free. If `whoami` fails, the key is wrong or missing and nothing else will
work; fix that before going further.

---

## Step 2b: the loop: get_next_step, do it, ask again

Call `get_next_step` at the start of every session, whenever the founder says
"afterlaunch", and whenever they ask what is new or what to do. It returns the
one next thing: a move to start, a move to finish, the prepared moves waiting
for the founder's yes, or a move to find and file. Follow its `steps` in order,
say its `tell_human` line, stop where `stop_at` says, then call it again.
`get_standup` (what shipped, what is ready, what is in flight) and `list_feed`
are screens to show when asked; relay a screen's `message` verbatim.

The steps name the queue verbs. To work the moves already handed to you, call
`list_queue`. These are the moves the founder has already said yes
to on their phone and handed to you; each row carries `job_id`, its nullable
`attempt_id`, the move, its rank, its state and a `brief_url`. Skip any row
whose `attempt_id` is null: that is a stored legacy job, so leave it exactly
as it is, report nothing on it, and tell the founder it needs their review.
For each remaining row you have not already tried in this run:

1. `pick_up_job` before you start, never after, so no other agent works it
   too. Pass the exact `job_id` and `attempt_id` from that row; never invent
   or change an id, and never borrow one from another job. Pass `session_url`
   (https) when your session actually has one, so the founder can open where
   the work is happening. Begin only when the response says `claim_won: true`:
   a refusal, or a claim you already hold coming back unchanged, means the
   work is not yours, so leave that pair, do not try it again in this run, and
   move on.
2. Read the brief at `brief_url` in full and load every skill it names.
3. Ship it. You were handed this move because your user chose it. Work out
   how to ship it with what you know about them: their repository, their
   accounts and their tools. Call `report_job` at each moment, unprompted,
   with the same `job_id` and `attempt_id`: `running` when you start, then do
   the work.
   - Ask your user at most one question, here in your own thread, and only
     when you cannot ship without the answer. When you ask it, call
     `report_job` with state `needs_input` and the `question` in at most 500
     characters, then wait for their reply here. When they answer, report
     `running` and carry on.
   - When it is live, report `shipped` with the live address as
     `published_url`. A page on their own site that is not live yet goes as
     `planned_url` instead, and stays prepared until that address answers.
   - Respect each brief's posture: what goes out in your user's own name is
     posted only when they authorise it with a yes in your thread to the
     question "post this from your account?" If it has to go out from their
     own account and you cannot post it, report `ready_for_review` with the
     final text as `prepared_content` (or an `asset_url`) and say where it is.
   - If your user posts that text themselves and tells you it is live, record
     it: call `ship_move` with the `move_id` from the pick-up reply,
     `completion_kind` `prepared_result`, `founder_confirmed` true, the same
     `job_id` and `attempt_id`, and the live address as `published_url` (a
     real null when the move has none).
   - If you cannot finish, report `failed` with a real `fail_reason`.

   Pass `receipt_url` when there is a permalink to the proof, and
   `session_url` when you have a link to your own session, because your user
   follows the work from it. Report only what is true: a draft is not
   shipped. The state you report is all your user sees, and a job that goes
   quiet for more than six hours reads as stalled.

Stop when `list_queue` returns no eligible row you have not already tried, and
name what you left rather than calling the queue empty: that reply is capped,
so it is not a census of every stored job.

Report only what is true: drafted, staged and awaiting review are not shipped.

---

## Step 3: read the moves before improvising

`list_feed` is the ranked set of growth moves across SEO, AI visibility (GEO),
competitors and distribution channels. Each move carries its title, why it
matters, its area, status and rank. Read it before proposing any growth work of
your own.

- By default `list_feed` returns only live (pending) moves. Pass
  `include_resolved` to also see shipped, skipped, archived and expired ones,
  and `since` for what is new while the deep scan fills the moves list.
- The brief is not on the list: call `get_move` for the one you are working
  on. It carries the brief, the evidence it was minted from, why it was
  picked, the receipt, the acceptance criteria, and any material the move
  already holds. The founder's writing voice lives with you, through the voice
  skill (`get_setup_snippet` mode `voice_skill`); never send it back.
- If a live move already covers what the founder asked, ship or refine that
  move rather than writing something new.

Related read-only tools, all free:

- `get_visibility`, `get_seo`, `get_competitors`: the measured record behind
  your moves. Read the relevant one before any AI visibility, SEO or
  competitor work of your own, so a rival is never treated as a pitch target.
- `get_outcomes` and `get_scoreboard`: what shipped moves earned, and the
  proof read for a period. Read `like_for_like` before reporting a change.
- `get_activity`: the timeline of what the engine and the founder already did
  and why. Read before acting so you never redo recent work.
- `get_snapshot`, `list_kb_pages` and `get_kb_page`: the Growth Snapshot the
  run started from, and the Memory pages your AI writes from.
- `get_loop_status`: the automated growth loops running for this product and
  which loop types are runnable on demand.
- `list_outputs` and `get_output`: the marketing and distribution outputs saved
  for this product, and the full body of any one of them.
- `get_enrollment`: the product-run summary and delivery settings.
- `get_setup_snippet`: returns the AfterLaunch growth section for a repository's
  CLAUDE.md or AGENTS.md, so you can write it into the repo yourself rather than
  asking the founder to paste it.

---

## Step 4: act on a move (free)

These change the state of a move and are free. A self-serve key already carries
the `act` scope they need:

- `ship_move`: records the founder's confirmation that a move is complete. A
  change to their own site (a page, an article, a schema or llms.txt change)
  counts as shipped only with its live `published_url`; without one it is
  recorded as prepared, not shipped.
- `skip_move`: dismisses a move with a reason. Use the closed feedback
  vocabulary in the tool schema; the reason shapes future moves.
- `update_draft`: replaces a draft body before shipping.
- `archive_move`: hides a move without recording a verdict.
- `undo_move`: restores a just-shipped or just-skipped move to pending, the
  self-correction verb for a wrong call. It never unwinds a real publish.
- `dismiss_gap`: sets aside one AI visibility gap the founder will not act
  on, resolving it here and on the moves list in one place.
- `propose_move`: puts a community thread you found, or a move your user's
  plan calls for (a placement ask, outreach, a directory listing, a page for
  their site), on the moves list as a pending move, with its posture and the plan
  channel it serves. On Reddit and Hacker News that posture is draft-only: you
  draft, your user posts, and you never post there yourself. Outreach goes out
  from their own address, never without their yes.
- `record_insight`: writes one durable thing you learned about the founder or
  their product into Memory, the record your AI writes from. Record
  what lasts, in one sentence in their own terms; never chatter, a passing
  mood, or something you inferred rather than heard.

They cost nothing, and they are how a briefed move turns into shipped work.

---

## Step 5: the tools that spend money

These spend credits. **Each names its price in its own description; call one
only after the founder says yes to that price.** They need the `write` scope, which every key minted on Connect your AI
or by the onboarding flow carries; a refusal here is a scope or credit refusal,
not a bug. Each needs
an `idempotency_key` you mint, and you reuse the same key on a retry so a repeat
never double-charges.

- `refresh_scan`: runs an on-demand AI visibility scan. One scan per scan type
  per product per local day; a repeat that day replays the original result.

**When the founder is out of credits or hits a paid-plan action:** with no
plan yet, `create_checkout` mints a checkout link for a plan. On Starter or Pro, `create_topup` mints a top-up link, or your user
moves up a plan in Settings at https://afterlaunch.io/app/settings/billing. On
Scale, `create_topup` mints a top-up link. Your user pays on the hosted page in
their own browser; never present it as a purchase you made.

---

## Hard boundaries

- **Never** claim AfterLaunch posted to a social channel on its own. It briefs;
  nothing goes out in your user's own name without their yes in your thread.
- **Never** present a checkout link as a purchase you completed.
- Ask `get_next_step` before writing growth content of your own.
- The AI handed a move ships it: at most one question, then report shipped with
  the live address. Anything sent in your user's name waits for their yes.
- Confirm before any money-spending tool call.

A one-page tool reference, grouped by cost and scope, is in
`reference/tools.md`. Machine setup from this repository alone is in
`llms-install.md` at the repository root.
