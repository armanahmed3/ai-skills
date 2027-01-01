---
name: webinar-registration-reminder
description: "Write a webinar reminder sequence that gets registrants to actually attend: confirmation, day-before value teaser, 1-hour join-link message, 10-minute nudge, and a replay follow-up for no-shows, using only the real session facts the user supplies. Use when the user says \"webinar reminders\", \"people register but don't show up\", \"reminder emails for my session\", or wants show-up-rate wording. Never invents speakers, bonuses, deadlines, seats or results, and stops on opt-out."
---

# Webinar Registration Reminder

Registrations are not attendance. People register with good intentions,
then the session loses to a meeting, a timezone mix-up or a buried join
link. A reminder sequence fixes that with timing and clarity — not with
invented bonuses, fake seat scarcity or a countdown that does not exist.
Every fact in this sequence (topic, speaker, time, join link, replay) comes
from the real session the user is actually running.

## When to use

- A webinar, live class, demo or workshop with registered attendees
- Show-up rate is low and the user wants reminder wording with timing
- A replay follow-up for people who registered but did not attend

Do not use for: inventing speakers, bonuses, certificates, deadlines or
"only X seats left" pressure, messaging people who never registered or
consented, or continuing after an opt-out.

## Inputs

Ask only for what is missing; never block on all of them. Defaults in brackets.

1. **The real session** — title/topic, date, start time *with timezone*,
   duration, speaker name(s) as they will actually appear [required]
2. **Join details** — the real join link or where it will be sent, any
   preparation attendees genuinely need [required for the 1-hour message]
3. **What attendees will get** — the actual agenda/takeaways, in the user's
   own words [required; the teaser may only repeat these]
4. **Replay reality** — will there be a replay, for how long, sent how
   [only if true; no replay, no replay promise]
5. **Channel + consent** — email/WhatsApp/SMS the registrants consented to,
   tone and language [English]

## Workflow

1. **Confirmation (immediately after registering).** Restate the session,
   date/time with timezone, duration, and that the join link follows.
   One line on how to add it to a calendar. No new promises.
2. **Day-before value teaser.** One concrete thing attendees will be able
   to do afterwards, taken from the real agenda — plus time/timezone
   restated plainly (timezone confusion is a top no-show cause).
3. **1-hour join-link message.** The real join link, start time, and any
   genuine preparation. Short enough to act on from a phone lock screen.
4. **10-minute nudge.** "We start in 10 minutes" + join link again. One
   message, no guilt, no fake urgency beyond the real start time.
5. **Replay follow-up (no-shows, only if a replay truly exists).** Send the
   replay link and its real availability window. If there is no replay,
   send a short recap/next-session note instead — never promise a recording
   that will not exist.
6. **Stop conditions.** Stop immediately on opt-out or unsubscribe, and
   state the stop rule in the output. Maximum one message per step.

## Output format

- The sequence labelled by timing and channel, ready to paste with
  `[Name]`, `[Session]`, `[Time + timezone]`, `[Join link]` placeholders
  filled from the real session where given
- A one-line "send when" note per message
- A short list of the session facts used, so the sender can verify each one

## Guardrails

- **No invented facts:** no speakers, bonuses, certificates, deadlines,
  seat counts, attendee numbers or results unless the user states them now
  and they are real.
- Always state the timezone next to every time; never assume the reader
  shares the host's timezone.
- Only message people who registered and consented to that channel.
- Stop on opt-out — and state the stop rule in the output.
