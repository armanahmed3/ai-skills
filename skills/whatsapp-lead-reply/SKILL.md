---
name: whatsapp-lead-reply
description: "Turn a WhatsApp enquiry into a booking: write a fast first reply, a booking reply with two concrete slots, a price-objection reply, and a polite 3-step follow-up sequence for clinics, shops and local services. Use when the user says \"reply to this WhatsApp lead\", \"customer asked price on WhatsApp\", \"follow up this enquiry\", \"missed call message\", or wants WhatsApp sales replies that convert without sounding pushy."
---

# WhatsApp Lead Reply

Most local businesses do not lose WhatsApp leads on price. They lose them on
speed and vagueness: a reply three hours later that says "please call us"
instead of answering the question and offering two bookable slots. This skill
turns one enquiry into ready-to-send replies that answer first, then book.

## When to use

- A customer asked price / timing / availability on WhatsApp and needs a reply now
- An enquiry went quiet and needs follow-up without sounding desperate
- A missed call needs a recovery message
- The owner wants a small reply playbook for staff

Do not use for: bulk/spam messaging, cold outreach to people who never
contacted the business, medical advice, or promising discounts the owner has
not approved.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **The enquiry** — paste the customer's exact message [required]
2. **Business** — type, name, area/city
3. **Facts** — price range, opening hours, what is included [only what the user states]
4. **Slots** — two real bookable times to offer [ask; never invent availability]
5. **Tone** — friendly / professional / premium [friendly]
6. **Language** — match the customer's language [English]

## Workflow

1. **Answer the actual question first.** Price asked → price (or honest range)
   in the first two lines. Timing asked → timings. Never open with a brochure.
2. **Write the fast first reply (under 60 words):** greeting with the business
   name, direct answer, one helpful detail (what is included / how long it
   takes), then the booking question with two concrete slots:
   "Would today 6pm or tomorrow 11am suit you?" Two options beat "let me know".
3. **Write the booking reply:** confirm service, day, time, area/address line,
   what to bring, and one easy reschedule line. Short enough to screenshot.
4. **Write the price-objection reply:** acknowledge without apologising for the
   price, restate what is included in one line, offer the smaller/standard
   option if one genuinely exists, keep the two slots. Never invent a discount.
5. **Write the follow-up sequence (3 messages, spaced):**
   - +4 hours: helpful nudge with one new useful detail, same two slots refreshed
   - Next day: short check-in, easy yes/no question
   - Day 3: polite close — "shall I close this for now? You can message anytime"
   Each under 40 words. Stop after the close; no fourth chase.
6. **Missed-call variant (if asked):** apologise once, say what you can help
   with, ask the one question that restarts the conversation.
7. **Do-not-say list:** 3–5 lines specific to this business (unapproved claims,
   medical promises, "best in city", prices not confirmed).

## Output format

```
## Fast first reply (send now)
<message>

## Booking reply (when they pick a slot)
<message>

## Price-objection reply
<message>

## Follow-up sequence
+4h: <message>
Next day: <message>
Day 3 close: <message>

## Do not say
- ...
```

## Quality checks

- [ ] First reply answers the customer's actual question in the first two lines
- [ ] Every price, time and slot came from the user — nothing invented
- [ ] Two concrete slots offered, not "let me know when"
- [ ] Each message readable in under 10 seconds on a phone
- [ ] Follow-ups add something new each time; sequence ends politely
- [ ] Tone matches the business; no corporate brochure language

## Guardrails

- **Never invent prices, discounts, availability, reviews or results.** If a
  fact was not supplied, write a bracketed placeholder like `[price]` and say
  what to fill in.
- No medical, legal or financial advice or outcome promises.
- Replies are for people who contacted the business — never write cold spam
  blasts or messages to bought number lists.
- Do not pressure: no fake urgency ("only 1 slot left") unless the user
  confirms it is true.
- Keep personal data out: never ask for CNIC, card details or OTPs over chat.

## Example invocation

> Use whatsapp-lead-reply: dental clinic in Gulshan, Karachi. Customer wrote:
> "Assalam o alaikum, teeth cleaning price?" Cleaning Rs 3,000, 45 minutes,
> open Mon–Sat 10am–8pm. Slots: today 6pm, tomorrow 11am. Friendly tone.

## Example output (abridged)

**Fast first reply:** "Wa alaikum assalam, and thank you for messaging us.
Teeth cleaning is Rs 3,000 and takes about 45 minutes, including a full
check-up. Would today at 6pm or tomorrow at 11am suit you?"

**Booking reply:** "Booked: teeth cleaning, tomorrow 11am. Please arrive
5 minutes early and bring any recent X-rays if you have them. Need to change
it? Just reply here and we will move it."

**Price-objection reply:** "Understood — Rs 3,000 includes the cleaning,
polish and check-up together, so there is nothing extra on the day. If it
helps, we can start with just the check-up and you decide after. Today 6pm
or tomorrow 11am?"

**Follow-ups:** +4h "Just checking — I can still hold today 6pm or tomorrow
11am for your cleaning. Which is easier?" · Next day "Assalam o alaikum,
shall I book your cleaning for this week?" · Day 3 "No problem if the timing
is not right — shall I close this for now? Message anytime and we will book
you in."
