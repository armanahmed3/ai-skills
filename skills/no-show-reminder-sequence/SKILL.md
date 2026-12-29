---
name: no-show-reminder-sequence
description: "Write a complete appointment reminder sequence that cuts no-shows for a clinic, salon, dental practice or service business: booking confirmation, 48-hour and 24-hour reminders, a morning-of message, and a missed-appointment recovery message, for WhatsApp, SMS or email. Use when the user says \"appointment reminders\", \"reduce no-shows\", \"patients keep missing appointments\", \"reminder messages\", or wants a no-show policy message. Never invents cancellation fees, deposits or policies the business did not state."
---

# No-Show Reminder Sequence

One reminder the day before is too late to refill a slot, and five nagging
messages train people to ignore you. The sequence that works is timed to
when a person can still act: confirm at booking, remind while rescheduling
is still easy, make confirming one tap, and recover the missed slot kindly
instead of scolding. Every policy line comes from the business — this skill
never invents a fee, deposit or deadline.

## When to use

- A clinic/salon/service business loses slots to no-shows or late cancels
- The user wants WhatsApp/SMS/email reminder wording for appointments
- A missed-appointment follow-up that rebooks instead of blaming

Do not use for: inventing a cancellation fee or deposit policy, threatening
messages, medical advice, or marketing blasts disguised as reminders.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **Business + service** — name, what is booked, typical duration [required]
2. **Channel** — WhatsApp, SMS or email [WhatsApp]
3. **Real policy** — free reschedule window, any deposit/fee *only if the
   business actually charges one*, late-arrival rule [required before any
   policy line is written; if none, write no policy line]
4. **Booking details available** — name, date/time, practitioner, location,
   preparation instructions (fasting, bring reports, arrive early) [as given]
5. **Tone + language** — warm professional; patient's language if stated [English]

## Workflow

1. **Confirmation (at booking).** Service, date/time, location, prep
   instructions, and how to reschedule. End with one clear action:
   "Reply YES to confirm, or tell us a better time."
2. **48-hour reminder.** Short. Repeat date/time and the reschedule window
   from the real policy: "Need to move it? Reply here before [window] and
   we will rebook you free." (Only if that is the real policy.)
3. **24-hour reminder.** Confirm-or-release: "Please reply YES to keep your
   slot tomorrow at [time], or reply MOVE and we will find another time."
   One tap beats a paragraph.
4. **Morning-of message.** Time, location/parking or arrival note, prep
   reminder. No policy threats on the day.
5. **Missed-appointment recovery (same day).** Kind, zero blame: "We missed
   you today — hope everything is okay. Your [service] still matters; here
   are the next open times: [only times the user supplied, else ask]."
   Offer rebooking, state any real policy once, plainly, if it applies.
6. **Escalation note for repeat no-shows** (only if the business has a real
   rule): state the actual rule — deposit, shorter booking window — exactly
   as supplied. If there is no rule, suggest the owner decide one; do not
   write one into the message.

## Output format

- The full sequence, labelled by timing and channel, ready to paste into
  WhatsApp/SMS/email templates with `[Name]`, `[Date]`, `[Time]` placeholders
- A one-line "send when" note per message
- A short list of the policy facts used, so the owner can verify each one

## Guardrails

- **No invented policy:** no cancellation fee, deposit, blacklist or deadline
  unless the user stated it. If policy is missing, ask or omit — never fill in.
- No guilt, threats or medical claims. No diagnosis or treatment advice.
- No fake urgency ("last slot!") and no invented open times.
- Keep each message under ~60 words for WhatsApp/SMS; one action per message.
- Respect opt-outs: include "Reply STOP to stop reminders" where the channel
  requires it, and never argue with an opt-out.
