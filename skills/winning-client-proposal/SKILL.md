---
name: winning-client-proposal
description: Write a client proposal that wins work — pain-first hook, diagnosis, milestone plan, timeline, price framing, real-proof section, CTA and follow-up message. Use when the user says "write a proposal", "bid on this job", "Upwork/Fiverr proposal", "client pitch", "quote for this project", or pastes a job post and wants a reply that gets hired.
---

# Winning Client Proposal

Turn a job post (or a client's messy brief) into a short, pain-first proposal that
reads like a diagnosis, not a CV. Output: the proposal itself, a price-framing
block, and a follow-up message for if they go quiet.

## When to use

- "Write a proposal for this job post" (Upwork, Fiverr, LinkedIn, email, WhatsApp)
- A client described a problem and the user needs a quote/pitch reply
- The user's proposals get views but no replies and need restructuring
- A tender/RFP reply needs a pain-first opening and milestone plan

Do not use for: mass copy-paste spam bids, proposals for work the user cannot do,
or anything requiring fake credentials, fake reviews or fake past clients.

## Inputs

Ask only for what is missing; work with what exists.

1. **The job post / client message** — paste it whole; their exact words matter
2. **Your real proof** — 1–3 relevant things actually built/done, with links if live
3. **Price + timeline the user wants** — the user sets these; never invent a number
4. **Constraints** — platform character limit, tone, language, must-include items
5. **Your edge** — why you specifically (timezone overlap, niche, speed, demo ready)

If price is missing, write `[YOUR PRICE]` and give 2–3 framing options instead of
guessing a figure.

## Workflow

1. **Extract the pain, not the task list.** Read the post for the business problem
   behind the request ("missed calls after 9pm" not "need a chatbot"). Quote one
   short phrase of theirs back to prove you read it — never copy the post back.
2. **Hook line (first 2 lines decide everything).** Open with their pain + the
   outcome, e.g. "Your 12 branches are answering bookings by hand until 9pm — I can
   make that first reply instant, 24/7." No "Dear Sir", no "I am an expert with
   5 years experience", no name-dropping tools before the pain.
3. **Diagnosis (3–4 lines).** Show you understand their situation: what's happening
   now, what it costs them (missed bookings, slow replies, lost leads), and the one
   bottleneck. Specific beats generic — use their numbers/names from the post.
4. **Plan with milestones.** 3–5 steps, each a deliverable they can picture, in
   order, with the first milestone small and fast ("Day 1–2: sample version with
   your prices/hours so you can test it"). Name what you need from them (one line).
5. **Timeline.** Total duration + milestone dates relative to start. Honest buffer;
   never promise same-day for multi-day work.
6. **Price framing.** State the user's price once, tied to outcome/scope, with what
   is included and what is not. Offer a smaller first step if the full price may
   scare ("start with the sample; full build is X"). Never invent the number,
   never race to the bottom, never hide fees that appear later.
7. **Proof — real only.** 1–3 bullets: what was built, for what kind of business,
   live link/demo if it exists. If proof is a personal project, say so honestly
   ("live demo I built: link"). No invented clients, results, earnings or reviews.
8. **CTA — one small yes.** End with a question that's easy to answer: "Want me to
   send the sample version with your treatments and timings?" Not "hire me" and not
   three questions at once.
9. **Follow-up message.** Write the 3-day follow-up now: one line referencing the
   pain, one new useful thing (sample/screenshot/idea), same CTA, then stop —
   max two follow-ups, then let it go.
10. **Length pass.** Cut to the platform's sweet spot: Upwork/email 150–250 words,
    WhatsApp/DM 80–120 words, tender as specified. Delete every sentence that
    could be sent to a different client unchanged — if it fits everyone, it
    convinces no one.

## Output format

```
## Proposal (ready to send)
<hook>
<diagnosis>
<plan milestones>
<timeline + price framing>
<proof bullets>
<CTA question>

## Follow-up (send after 3 days if no reply)
<2–3 lines>

## Why this works / what to personalise before sending
- <2–3 bullets: pain used, proof used, anything the user must fill in>
```

## Quality checks

- [ ] First 2 lines name their pain + outcome; no generic greeting/expert claim
- [ ] At least one specific detail from their post (number, name, phrase)
- [ ] Plan milestones are deliverables, first one small and fast
- [ ] Price is the user's number (or clearly marked placeholder), scope explicit
- [ ] Every proof item is real and checkable; links actually work
- [ ] One CTA question; follow-up written; length fits the platform
- [ ] Nothing in it could be copy-pasted to a different client unchanged

## Guardrails

- **No invented clients, testimonials, results, earnings, ratings or credentials.**
  Personal/demo work is labelled as such.
- Never copy the job post back as the proposal; never keyword-stuff.
- The user sets price and timeline — placeholders, not guesses, when missing.
- Do not promise outcomes outside the user's control ("guaranteed #1 ranking",
  "10x sales"). Promise deliverables and process.
- No fake urgency, no "I have 20 clients waiting", no disparaging competitors.
- Respect platform rules (no off-platform contact/payment where the platform bans it).

## Example invocation

> Use winning-client-proposal. Job post: "We run 12 aesthetic clinics. Bookings come
> through WhatsApp, team replies within 15 minutes, open Mon–Sat 11:30–9. Looking
> for someone to automate appointment booking." My proof: live AI clinic receptionist
> demo (GitHub link), built WhatsApp booking flows. Price: I'll set it. WhatsApp message.

## Example output (abridged)

**Proposal (ready to send)**

Assalam-o-Alaikum — 12 clinics, and every free-consultation booking still starts as a
manual WhatsApp thread that stops at 9pm. The client who messages at 10pm gets her
answer next morning, after she's already asked another clinic.

I build WhatsApp booking systems for clinics. For you it would look like:
1. Day 1–2: sample bot on your number with your branches + treatments — test it yourself
2. Branch/doctor routing, slot confirmation, after-hours capture
3. Missed-call auto-reply so no enquiry waits overnight
4. Handover: your team sees only confirmed bookings

Timeline: sample in 2 days, full system in [YOUR TIMELINE]. Price: [YOUR PRICE],
sample first — pay for the full build only if the sample convinces you.

Proof: live clinic AI receptionist demo I built (prices, availability, booking):
<demo link>. Happy to rebuild it with your treatments so you judge the real thing.

Want me to send the sample version with your branches and timings?

**Follow-up (3 days):** "Quick follow-up — I mocked up how the 9pm-after-hours reply
would look for your DHA branch [screenshot]. Want me to send the working sample?"

**Why this works:** opens on their exact pain (manual threads, 9pm cutoff), first
milestone is a testable sample not a contract, proof is a live demo labelled as
built work, CTA is one easy yes, price left for the user to set.
