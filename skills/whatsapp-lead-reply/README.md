# whatsapp-lead-reply — AI Skill to Turn WhatsApp Enquiries into Bookings

A free `SKILL.md` for Claude Code, Cursor, Codex, Copilot and every AI coding platform: paste a customer's WhatsApp enquiry and get a fast first reply that answers the question, a booking reply with two concrete slots, a price-objection reply, and a polite 3-step follow-up sequence.

## The pain it solves

Clinics, salons, shops and service businesses lose WhatsApp leads to slow, vague replies — "please call us" three hours later. This skill answers the actual question in the first two lines, offers two bookable slots instead of "let me know", handles the price objection without inventing a discount, and follows up three times before closing politely.

## What you get

- Fast first reply (under 60 words) that answers first, then books
- Booking confirmation reply, short enough to screenshot
- Price-objection reply that restates value without fake discounts
- Follow-up sequence: +4 hours, next day, day-3 polite close
- Missed-call recovery variant
- A do-not-say list specific to your business

## Example

Input: dental clinic, customer asked "teeth cleaning price?", Rs 3,000 / 45 minutes, slots today 6pm or tomorrow 11am.
Output first reply: **"Wa alaikum assalam, and thank you for messaging us. Teeth cleaning is Rs 3,000 and takes about 45 minutes, including a full check-up. Would today at 6pm or tomorrow at 11am suit you?"** (full set in `SKILL.md`, picture in `output.png`).

## Guardrails built in

No invented prices, discounts, availability or reviews; no fake urgency; replies only for people who contacted you — never cold spam; no medical advice or outcome promises.

## Install / use on your AI platform

This is a standard `SKILL.md` — it works across AI coding platforms:

- **Claude Code:** copy the folder to `.claude/skills/whatsapp-lead-reply/` (project) or `~/.claude/skills/whatsapp-lead-reply/` (personal), then ask naturally — the description triggers it.
- **Cursor:** add `SKILL.md` content as a project rule (`.cursor/rules/`) or paste it into chat and say "use this skill".
- **Codex / Copilot / Gemini CLI / Windsurf:** paste `SKILL.md` into the chat (or your instructions/`AGENTS.md` file) and invoke it by name.
- **Any chat AI:** paste the file, then give your inputs.

No API keys, no dependencies — it is a prompt skill, the output is the deliverable.

## Author

**Arman Ahmed** — AI Engineering, Karachi, Pakistan. AI agents, AI receptionists, automation and UGC systems.
GitHub: https://github.com/armanahmed3 · LinkedIn: https://www.linkedin.com/in/arman-ahmed-978b13300/

Part of the daily AI skills collection — a new trending skill every day. MIT licence: use it, fork it, ship with it.
