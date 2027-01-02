---
name: appointment-waitlist-fill
description: "Fill a cancelled appointment slot from a waitlist fairly: offer the real freed slot to one waitlisted person at a time with a clear reply window, confirm the first yes, release everyone else politely, and stop on reply. Use when the user says \"fill this cancellation\", \"waitlist message\", \"someone cancelled, who do I offer it to\", or wants backfill wording. Never invents availability, slots or urgency, never blasts the whole waitlist at once, and stops on any reply."
---

# Appointment Waitlist Fill

A cancellation is only lost revenue if the slot stays empty — and most
slots stay empty because offering them feels chaotic. The opposite
mistake is worse: blasting the whole waitlist at once, so three people
accept one slot and two leave angry. The fair way is one offer at a
time, in waitlist order, with a stated reply window, first confirmed
yes wins, and a polite release for everyone else. Every fact here —
the slot, the service, the waitlist order — is real and supplied by
the user; availability is never invented to create urgency.

## When to use

- A real appointment was cancelled and a real waitlist exists
- The user wants the offer message, reply window and confirmation wording
- Releasing the rest of the waitlist once the slot is filled

Do not use for: inventing slots, scarcity or "someone else is about to
take it" pressure that is not true, offering a slot that is not
actually free, messaging people who never joined the waitlist or
consented, or continuing after the slot is filled.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **The freed slot** — real date, start time with timezone, duration,
   service, location/provider [required]
2. **The waitlist, in order** — names in the order they joined, and
   what each person is waiting for (only offer a matching service)
   [required]
3. **Reply window** — how long each person gets to reply before the
   offer moves to the next person [2 hours; shorter same-day]
4. **Channel + consent** — WhatsApp/SMS/email they consented to, tone
   and language [English]

## Workflow

1. **Match check.** Only offer the slot to people waiting for that
   service (or a genuinely equivalent one). Skip non-matches silently;
   never re-describe the slot to make it fit.
2. **Offer to person #1 only.** State the real slot (date, time with
   timezone, service, duration), the reply window ("reply by 4:00 PM
   PKT and it is yours"), and a one-word yes path. No invented urgency
   beyond the real window.
3. **On a yes:** confirm immediately in writing (slot, service, what to
   bring/prepare if real), mark the slot filled, and stop all offers.
   First confirmed yes wins — a later yes gets the release message.
4. **On no or window expiry:** thank them, keep their waitlist place,
   and offer to the next matching person with a fresh window. Never
   punish a no; they stay in line for the next slot.
5. **Release message.** Once filled, one short note to anyone already
   offered: slot taken, you keep your place, we will offer the next
   match. Never leave people hanging.
6. **Stop conditions.** Stop the moment the slot is confirmed, on any
   opt-out, and state the stop rule in the output. One live offer at a
   time — never parallel offers for one slot.

## Output format

- The offer message for person #1, ready to paste, with `[Name]`,
  `[Slot]`, `[Reply by]` placeholders filled from the real facts
- The confirmation message for a yes, and the release message
- The order list: who is offered next if #1 declines or expires
- A short list of the real facts used, so the sender can verify each one

## Guardrails

- **No invented availability:** only offer a slot that is genuinely
  free; never invent scarcity, competing takers or deadlines.
- One live offer at a time, in waitlist order — fairness is the product.
- Always state the timezone next to every time and the reply deadline.
- A no keeps their waitlist place; never guilt or pressure a reply.
- Stop when filled or on opt-out — and state the stop rule in the output.
