# LLM-Powered Lead Qualification Pipeline

Automated screening system that filters inbound freelance leads using Claude (LLM classification) — reducing daily lead triage from ~20 raw postings to 0–1 qualified notifications.

**Stack:** Claude API (Haiku) · Make.com · Webhooks · Telegram Bot API · JSON

---

## The Problem

Inbound lead flow from Upwork (via Vollna monitoring) was noisy:

- **~20 postings per day** matched broad keyword filters
- **~95% were irrelevant** — wrong stack (React/WordPress), unverified clients, budgets below viable thresholds, or design-only scopes
- Manual triage consumed **~1 hour every day** — reading, evaluating, and discarding postings one by one

Keyword filters alone couldn't solve this: relevance depends on *combinations* of signals (stack + budget + client history), not individual keywords.

## The Solution

An event-driven pipeline where an LLM acts as a qualification layer between the lead source and my attention:

```mermaid
flowchart LR
    A[Upwork posting] --> B[Vollna\nkeyword filters]
    B --> C[Make.com\nCustom Webhook]
    C --> D[Claude API\nLLM classification]
    D -->|decision: YES| E[Telegram Bot\nnotification]
    D -->|decision: NO| F[Discarded]
```

1. **Vollna** monitors Upwork and applies first-pass keyword filters (runs every 15 minutes)
2. Matching postings hit a **Make.com custom webhook**
3. Make sends structured posting data to the **Claude API** via HTTP
4. Claude classifies the lead against explicit business rules and returns a machine-readable verdict
5. Accepted leads arrive as **Telegram notifications**; everything else is silently discarded

## Key Engineering Decisions

### Structured input, not raw text

Instead of dumping the full posting into the prompt, the pipeline extracts and labels only decision-relevant fields — title, skills, budget, payment verification, client's average paid rate, and hire history:

```
TITLE: {title}
SKILLS: {skills}
BUDGET: {budget} {budget_type}
VERIFIED: {payment_method_verified}
AVG RATE: {avg_hourly_rate_paid}
HIRES: {total_hires}
```

This keeps token usage minimal (Haiku, max 300 tokens per call), makes classifications consistent, and lets the model focus on the decision instead of parsing marketing copy.

### Explicit accept/reject criteria in the prompt

Business rules are encoded directly, so the LLM applies policy instead of inventing it:

- **ACCEPT:** stack includes Webflow / SEO / CMS / GA4 / Wized / Xano, **and** budget ≥ $1,500 fixed or ≥ $50/hr, **and** client payment-verified
- **REJECT:** primary stack is React / Node.js / WordPress / PHP / Shopify, unverified payment, design-only scope, fixed budget under $800, or client's average paid rate under $30/hr

The avg-rate rule matters most: it catches clients whose *stated* budget looks fine but whose hiring history shows they actually pay commodity rates.

### Machine-readable output, enforced by prompt design

The model is constrained to reply **only** with JSON:

```json
{"decision": "YES", "reason": "one sentence"}
```

A single-purpose prompt ("Reply ONLY with JSON"), a strict output schema, and a low max-token ceiling together produce a stable, parseable verdict on every call — no post-processing regex, no retry loops for malformed output.

### Cost-efficient model choice

Classification is a narrow task with explicit rules — it doesn't need a frontier model. Claude Haiku handles it reliably at a fraction of the cost, which matters for a pipeline firing on every matching posting, every 15 minutes, indefinitely.

## Results

| Metric | Before | After |
|---|---|---|
| Postings to review daily | ~20 | 0–1 |
| Manual triage time | ~1 hr/day | ~0 |
| Time saved | — | **~4 hrs/week** |
| Missed relevant leads | — | none observed |

The pipeline has been running in production since May 2026 on a 15-minute polling interval.

## What This Demonstrates

- Designing **LLM-in-the-loop automation** for a real business process
- **Prompt engineering for reliability**: structured inputs, explicit policy, enforced JSON output
- **Cost-aware model selection** (small model for a narrow, high-frequency task)
- Event-driven integration across SaaS tools (webhooks, HTTP modules, bot APIs)

---

*Built by [Val Mazur](https://noirvision.com) — Webflow Certified Partner, M.Sc. Computer Science. I build AI-augmented web systems: Webflow front-ends, data/logic layers, and LLM integrations.*
