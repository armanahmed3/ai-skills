---
name: support-escalation-brief
description: "Turn a messy support thread into a one-page escalation brief for engineering or the owner: verified facts, a timeline, customer impact, what was already tried, open questions and the decision needed. Use when the user says \"escalate this ticket\", \"brief for engineering\", \"summarise this support thread for the owner\", or pastes a long customer conversation. Never invents a root cause, fix time or customer detail that is not in the thread."
---

# Support Escalation Brief

Escalations fail when they arrive as a forwarded thread: engineering
re-reads forty messages, re-asks what was tried, and guesses a root cause
to fill the silence. A good brief separates facts from guesses, puts the
timeline and impact first, and names the exact decision needed. This skill
writes that brief from the thread — and invents nothing that is not in it.

## When to use

- A support thread needs engineering, a vendor, or the owner to act
- The user pastes a long customer conversation and wants it summarised
- A status update where impact, timeline and next step must be exact

Do not use for: diagnosing a root cause the thread does not establish,
promising a fix time, or writing the customer reply itself (the brief can
name when the customer update is due, not invent what it will say).

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **The thread / ticket** — messages, timestamps, screenshots described,
   error text exactly as shown [required]
2. **Audience** — engineering, owner, or vendor [engineering]
3. **Impact facts** — how many customers, what is blocked, revenue/safety
   effect *only if stated* [as given; mark unknown as unknown]
4. **What was already tried** — steps and their results, from the thread
   or the user [required before claiming anything was ruled out]
5. **Decision / help needed** — investigate, approve a workaround, contact
   vendor, customer-update wording [ask if not stated]

## Workflow

1. **Extract facts only.** Who is affected, what exactly fails, error text
   verbatim, environment (browser/device/plan) if stated. Every claim in
   the brief must trace to a message; anything inferred is labelled
   "unverified".
2. **Build the timeline.** First report, reproduction, each action taken,
   each external status (e.g. a vendor status page) — with times as given.
   Gaps in the timeline are stated as gaps, not filled.
3. **State impact plainly.** Customers affected, what they cannot do, what
   still works. No invented counts, no invented revenue figures.
4. **List what was tried, with results.** "Cache cleared — no change" is
   useful; "we tried everything" is not. If nothing was tried, say so.
5. **Name open questions and the decision needed.** Root cause is an open
   question unless the thread proves it. End with: owner needed, next
   action, and when the customer update is due (only if a time was promised).
6. **Flag missing evidence.** Logs, reproduction steps, account IDs or
   screenshots engineering will ask for — listed as "needed", never faked.

## Output format

- One-page brief with headings: Summary (2 lines), Impact, Timeline,
  Facts (verified), What was tried, Open questions, Decision needed,
  Evidence attached / still needed
- Verbatim error text in quotes; customer details only as given
- A short "not established" list (root cause, fix time, scope) when those
  are unknown, so nobody downstream treats a guess as a fact

## Guardrails

- **No invented root cause:** hypotheses are labelled hypotheses, with what
  would confirm or rule them out.
- No invented fix times, customer counts, or "all customers affected".
- No blame language about the customer, support, or engineering.
- Keep private customer data to the minimum the audience needs; never add
  passwords or payment details even if they appear in the thread — flag
  that they were shared instead.
