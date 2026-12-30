---
name: quote-follow-up-sequence
description: "Write a follow-up sequence for a sent quote or proposal that has gone silent: a gentle nudge, a value recap, an objection-surfacing question, and a close-the-loop message, for WhatsApp, email or DM. Use when the user says \"follow up on a quote\", \"client went silent after the proposal\", \"no reply to my estimate\", or wants quote follow-up messages. Never invents discounts, deadlines, scarcity or terms that were not in the original quote."
---

# Quote Follow-Up Sequence

A sent quote that goes silent is rarely a "no" — it is usually busy,
undecided, or stuck on one unanswered question. Follow-ups that work make
replying easy and restate the real value. Follow-ups that fail nag, guilt,
or invent a discount or deadline to force a reply — which destroys margin
and trust the moment the client checks. Every fact in this sequence comes
from the original quote.

## When to use

- A quote, estimate or proposal was sent and the client has not replied
- The user wants WhatsApp/email/DM follow-up wording with timing
- A polite close-the-loop message that gets a yes or a clean no

Do not use for: inventing a discount, deadline or "last slot" pressure,
guilt-tripping, or re-quoting a different price than the one sent.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **The quote as sent** — scope, price, what is included, validity *only if
   the quote stated one* [required; follow-ups may only repeat these facts]
2. **Client + context** — name, how the quote was sent, any stated concern
   (price, timing, scope) [as given]
3. **Channel** — WhatsApp, email or DM [WhatsApp]
4. **Days since sent + follow-ups already sent** [required to pick the step]
5. **Tone + language** — warm professional; client's language if stated [English]

## Workflow

1. **Day 2–3, gentle nudge.** Confirm it arrived, one line, one easy
   question: "Hi [Name], just checking the quote reached you — [scope] at
   [price], as quoted on [day]. Any questions I can answer?" No new terms.
2. **Day 6–7, value recap.** Restate what is included from the real quote
   (deliverables, revisions, support) and offer a short walkthrough call.
   Recap value, never add free extras that were not quoted.
3. **Day 10–11, surface the objection.** Ask directly and kindly what is
   holding it: price, timing, scope, or someone else deciding. Offer to
   adjust scope *if the user actually offers that* — never invent a
   discount to answer a price objection that has not been raised.
4. **Day 14+, close the loop.** "Should I close this quote for now, or keep
   it open? Either is fine — just tell me which." A clean no beats silence,
   and a real deadline may be stated only if the original quote had one.
5. **If they reply with a real objection,** answer that objection only,
   using facts the user supplies (payment terms, start date, scope options).
   If the user wants to offer a discount, they set the number — the skill
   never picks one.

## Output format

- The sequence (or the single next message, if days-since-sent is known),
  labelled by timing and channel, ready to paste with `[Name]`, `[Price]`,
  `[Scope]` placeholders filled from the real quote where given
- A one-line "send when" note per message
- A short list of the quote facts used, so the sender can verify each one

## Guardrails

- **No invented terms:** no discount, deadline, scarcity, bonus or payment
  term unless it was in the original quote or the user states it now.
- No guilt, no "just circling back" spam, maximum one message per step.
- Never re-quote a different price in a follow-up; price changes are a new
  quote, labelled as such.
- Stop the sequence on any reply, opt-out or clear no — and say so in the
  output so the sender does not keep sending.
