---
name: abandoned-cart-recovery
description: "Write an abandoned-cart recovery sequence for an online store (WhatsApp, email or SMS): a gentle reminder, a real-facts reassurance message, and a help offer, using only real stock, price and shipping facts from the store. Use when the user says \"abandoned cart messages\", \"cart recovery\", \"customers leave without buying\", or wants checkout reminder wording. Never invents a discount, deadline, scarcity or stock claim, and stops on reply, purchase or opt-out."
---

# Abandoned Cart Recovery

Most abandoned carts are not a "no" — the shopper got distracted, hit a
delivery question, or meant to come back. Recovery messages that work
remind, reassure with real facts, and make replying easy. Messages that
fail invent a discount, a deadline or "only 2 left" scarcity — which
destroys margin and trust the moment the customer checks. Every fact in
this sequence comes from the store's real product, price, stock and
shipping information.

## When to use

- Shoppers add to cart or start checkout and leave without buying
- The user wants WhatsApp/email/SMS recovery wording with timing
- A help-first message that answers the delivery/payment question

Do not use for: inventing a discount, deadline, low-stock or "price goes
up tonight" pressure, messaging people who never gave contact consent, or
continuing after a reply, purchase or opt-out.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **The cart as left** — product(s), real price, any real stock/shipping
   facts the store actually publishes [required; messages may only repeat
   these facts]
2. **Customer + consent** — name if known, channel they consented to
   (WhatsApp/email/SMS) [as given; no consent, no message]
3. **Store facts** — delivery areas/times, payment options (e.g. cash on
   delivery), returns policy *only as actually published* [as given]
4. **Timing already used** — how long since abandonment, messages already
   sent [required to pick the step]
5. **Tone + language** — warm, helpful; customer's language if stated [English]

## Workflow

1. **~1 hour, gentle reminder.** "Hi [Name], you left [Product] in your
   cart. It is still saved for you — complete your order whenever you are
   ready, and reply here if you need help." One message, no new terms.
2. **Next day, real-facts reassurance.** Restate only published facts that
   answer the usual blockers: delivery time/areas, payment options,
   returns. Never add a discount, free shipping or stock claim the store
   has not actually offered.
3. **Day 3, help offer.** Ask what stopped them — delivery, payment, size,
   a question about the product — and offer a human reply. If the user
   wants to offer a real incentive, they set it and state it; the skill
   never picks a number.
4. **Stop conditions.** Stop the sequence immediately on any reply,
   purchase, or opt-out, and say so in the output so the sender does not
   keep sending. Maximum one message per step.

## Output format

- The sequence (or the single next message, if timing is known), labelled
  by timing and channel, ready to paste with `[Name]`, `[Product]`,
  `[Price]` placeholders filled from the real cart where given
- A one-line "send when" note per message
- A short list of the store facts used, so the sender can verify each one

## Guardrails

- **No invented incentives:** no discount, deadline, scarcity, free
  shipping or stock claim unless the store actually offers it and the user
  states it now.
- No guilt, no fake urgency, maximum one message per step, and only to
  customers who consented to that channel.
- Never change the price in a recovery message; a real price change is
  stated plainly as the store's current price.
- Stop on reply, purchase or opt-out — and state the stop rule in the output.
