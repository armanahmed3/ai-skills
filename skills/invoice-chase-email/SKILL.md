---
name: invoice-chase-email
description: "Write a polite escalating sequence of late-payment chase emails for freelancers and agencies: friendly day-3 nudge, day-7 reminder, day-14 firmer follow-up, day-30 final notice before pausing work — firm without burning the relationship, and never threatening anything the user cannot or will not actually do. Use when the user says \"client hasn't paid\", \"chase this invoice\", \"late payment email\", \"payment reminder\", or wants to get paid without sounding desperate or aggressive."
---

# Invoice Chase Email

Freelancers do not lose money on bad work nearly as often as on late, vague,
embarrassed chasing. "Just checking in…" three weeks after the due date tells
the client the invoice is optional. This skill writes a calm escalating
sequence: each email shorter, clearer and firmer than the last, with the
amount, invoice number and due date impossible to miss — and no threat the
user cannot back.

## When to use

- An invoice is past due and the first nudge feels awkward
- Reminders have been ignored and the tone needs to step up, professionally
- Work is continuing for a client who has stopped paying
- The user wants a reusable chase sequence for every late invoice

Do not use for: debt-collection harassment, threats of legal action the user
has not decided to take, public shaming, or contacting a client's customers/
family. Firm and factual beats loud, every time — and it keeps the door open
for the next project.

## Inputs

Ask only for what is missing; never block on all of them. Placeholders in the
output may ONLY come from these user-supplied facts.

1. **Invoice facts** — invoice number, amount + currency, issue date, due
   date, what it was for [required]
2. **Client** — name, company, relationship (new / regular / friend-of-friend)
3. **History** — reminders already sent, any reply or promise made
4. **Payment details** — how they can pay (bank / link / method on invoice)
5. **Leverage the user will actually use** — pause work, late fee in contract,
   withhold final files [only what is real and contractual]
6. **Tone** — friendly / professional / firm [professional]

## Workflow

Write the full sequence in one pass so the user never has to draft under
frustration. Each email: subject line with invoice number + amount, one-line
context, the facts, one clear ask with a date, easy payment path, polite
sign-off. Attach/re-state the invoice every time — "I never received it" dies
here.

1. **Day 3 — friendly nudge (assume an oversight):** short, warm, "in case it
   slipped through". Restate amount + due date, attach invoice, ask them to
   confirm it is in their payment run. Most invoices die of inbox, not intent.
2. **Day 7 — clear reminder:** reference the first email, ask directly if
   anything is blocking payment (wrong details? approval needed?), offer to
   fix whatever is in the way. Give a specific date: "Could you confirm
   payment by [date]?"
3. **Day 14 — firmer follow-up:** state plainly that the invoice is now
   [X] days overdue, name the real consequence the user chose (work pauses,
   next milestone held, contractual late fee applies from [date]), and ask
   for payment or a committed date in reply. Still courteous. No new threats.
4. **Day 30 — final notice:** shortest email of the four. Invoice, amount,
   days overdue, what happens next and when (work paused / account handed to
   [the user's real next step]), and the exact action that stops it: pay
   [amount] by [date]. Leave the relationship door open in one line.
5. **If they reply with a promise:** one-line confirmation template —
   "Thank you, confirming [amount] by [date]; I will check then." A written
   date converts a promise into a commitment.
6. **Do-not-say list:** threats not backed (legal, public posts), guilt trips,
   apologising for asking, discounting the invoice unprompted, "just checking
   in" with no amount/date/ask.

## Output format

```
## Day 3 — friendly nudge
Subject: Invoice [number] — [amount] due [date]
<email>

## Day 7 — clear reminder
Subject: ...
<email>

## Day 14 — firmer follow-up
Subject: ...
<email>

## Day 30 — final notice
Subject: ...
<email>

## If they promise a date (confirmation reply)
<one-two lines>

## Do not say
- ...
```

## Quality checks

- [ ] Every email states invoice number, amount, due date and how to pay
- [ ] Each step is firmer and shorter; day 30 is the shortest
- [ ] Every consequence named is real, contractual and user-approved
- [ ] No invented amounts, dates, late fees or legal claims
- [ ] Each email has exactly one clear ask with a date
- [ ] Tone protects the relationship — firm on facts, warm on person

## Example

Input: invoice #1042, $850, website landing page, due 10 Dec, regular client,
no reminders sent yet, leverage: pause further work (user confirmed).

Day 3 subject: **"Invoice #1042 — $850 due 10 Dec"**
Day 3 email: **"Hi [Name], hope you are well. A quick nudge on invoice #1042
for the landing page — $850, due 10 Dec. I have attached it again in case it
slipped through. Could you confirm it is in this week's payment run? Payment
details are on the invoice. Thank you — [Your name]"**

Day 30 subject: **"Final notice — invoice #1042, $850, 30 days overdue"**
Day 30 email: **"Hi [Name], invoice #1042 ($850, due 10 Dec) is now 30 days
overdue. I will pause further work from [date] until it is settled. Payment
of $850 by [date] closes this out, and I am glad to restart as soon as it
lands. — [Your name]"**

## Guardrails

- Amounts, dates and invoice numbers only from the user — never invented
- Never threaten legal action, collections, or public exposure unless the
  user states they will actually do it
- No harassment: one email per step, spaced as scheduled, stop on payment
- No unprompted discounts or apologies for being owed money
- Keep every message factual enough to forward to an accountant or a court
