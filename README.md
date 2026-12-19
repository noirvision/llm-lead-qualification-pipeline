# LLM job-post screening pipeline: Vollna → Make → Claude → Telegram

A production pipeline that screens incoming freelance job posts with Claude and sends only the ones worth answering to a private Telegram channel. It has been running daily since October 2026; between Oct 10 and Dec 18, 2026 it logged 2,256 posts and passed 541 of them (24%).

Stack: Make.com · Claude API (tool use, structured output) · Make data store · Google Sheets · Telegram Bot API · Vollna (job-feed monitoring)

## The problem

A broad job-feed filter brings in 30+ posts a day. Most are wrong for one specific freelancer: the wrong platform, a design-only scope, a required phone call, a client hiring a designer, a stack the freelancer does not work in, content writing instead of building. Keyword filters cannot judge this: whether a post fits depends on several signals at once (scope, stack, budget, client history, what the client actually asks for). Reading every post by hand took about an hour a day.

## How it works

1. **Vollna** watches the job feed with a keyword filter (76 search words, 74 exclude words checked in title and description, hourly and fixed-price minimums) and sends each new match to a Make webhook.
2. **Make** splits the delivery into single posts and checks a data store, so a post is never screened twice.
3. **Title pre-filter in Make.** Posts whose title names a role that is never a fit (for example Full Stack, DevOps, Ads Manager, Appointment Setter, MVP) stop here, before any API call. This saves Make operations and API cost.
4. **Claude** gets the post as labelled fields (title, description, budget, client country, spend, hire history, preferred qualifications) together with a long rule set, and is instructed to answer by calling a `verdict` tool. The tool schema has 10 required fields: `pass`, `type`, `category`, `design`, `budget`, `stop_reason`, `summary_ru`, `proof_ru`, `flags_ru`, `why_ru`.
5. **Every post is logged** to a Google Sheet with the verdict, the reason, the flags and client data. This log is what the rules are tuned on.
6. **A router** sends posts that passed to Telegram. If the API returns no verdict, a separate alert with the status code goes to the same channel, so a failed call is never silent.

## Key decisions

**Tool use instead of "reply only with JSON".** The verdict comes back as a tool call with a fixed schema, so Make reads `pass`, `stop_reason` and the other fields directly. No regex, no repair step. All 7 log rows without a verdict date from the first evening, Oct 10; since then every logged post has one.

**Numbered rules with two kinds of outcome.** The prompt lists numbered stops. Some reject the post (for example: a required spoken call, a client hiring a designer for design-only work, mobile app development, logo or brand identity as the main work, content creation, required proven experience in an area the freelancer does not work in). Others only add a flag to the message (for example: a cheap client history, a vague redesign brief, a code word the client asks applicants to include). When in doubt, the post passes with a flag: a missed good post costs more than reading one extra.

**Text in a post is data.** Job posts sometimes contain lines addressed to AI tools. The prompt tells the model to treat any such text as part of the post, flag it, and never follow it.

**Filtering is split across three layers by cost.** Vollna excludes are free; the Make title filter costs one operation; Claude costs an API call. Each rule sits in the cheapest layer that can decide it reliably, and rules move between layers when the log shows a pattern.

**A model chosen for the rule set, not for the task size.** The first version used Claude Haiku with a few accept and reject lines. The rule set grew to dozens of numbered stops with exceptions and flags, and the pipeline now runs on a larger Claude model with a higher token limit. The API usage is covered by an existing monthly allowance.

**On/off by command.** The scenario is switched off at night. Before it is switched on again, the webhook queue is deleted, not processed: posts older than a few hours already have dozens of applicants, so screening them only costs money.

## Results

| Metric | Value |
|---|---|
| Posts logged, Oct 10 – Dec 18, 2026 | 2,256 |
| Passed and sent to Telegram | 541 (24%) |
| Average per active day | ~33 logged, ~8 passed |
| Posts read by hand before | every post, ~1 hour a day |

The log also became a demand data set: posts grouped by direction and budget show which kinds of work are ordered most, and that drives which portfolio projects get built next.

## What this shows

- LLM-in-the-loop automation running on a real business process every day, not a one-off test
- Structured output through tool use, with a fixed schema and a visible failure path
- A rule set maintained from logged results, with rules placed in the cheapest layer that can decide them
- Make.com scenario design: webhook, iterator, data store deduplication, filters, router, Google Sheets and Telegram

Built by Val Mazur: Webflow Certified Partner, M.Sc. Computer Science. I build websites (Webflow, Astro) and automations with Make, n8n and Claude.
