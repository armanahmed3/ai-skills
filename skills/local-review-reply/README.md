# local-review-reply — AI Skill to Reply to Google Reviews Without Sounding Defensive or Fake

A free `SKILL.md` for Claude Code, Cursor, Codex, Copilot and every AI coding platform: paste a Google/local review and get a ready-to-post reply — grateful and specific for positive reviews, calm and de-escalating for negative ones, with honest guidance for reviews that look fake.

## The pain it solves

Clinics, shops and salons live on reviews, but replies are written late, defensively, or not at all. Worse: a panicked reply admits facts nobody verified ("sorry we overcharged you") or pastes the same "Thanks for your feedback!" under every 5-star. Future customers read the replies more than the stars. This skill writes replies that protect the business honestly.

## What you get

- Review classified first: positive / mixed / negative / possibly fake
- Positive reply that names the specific thing praised — never generic template thanks
- Negative reply that apologises for the *experience* without admitting unverified facts, and moves the fix to a private channel
- Possibly-fake review handling: neutral public reply + platform flagging steps, no public accusations
- Private follow-up message for when they contact you
- A do-not-say list specific to your business

## Example

Input: dental clinic, 1★ "Waited 40 minutes past my appointment and nobody told me anything."
Output reply: **"Thank you for telling us — I'm sorry your visit felt disorganised, that is not the experience we want anyone to have. I would like to look into what happened on the day. Please message us on WhatsApp at [number] with your appointment date and we will check properly and make it right."** (full workflow in `SKILL.md`, picture in `output.png`).

## Guardrails built in

No fake reviews, no review-gating, no incentives for reviews; no admitting unverified facts or liability in public; no customer private details in a reply; no invented offers or discounts; fake reviews flagged through platform policy only.

## Install / use on your AI platform

This is a standard `SKILL.md` — it works across AI coding platforms:

- **Claude Code:** copy the folder to `.claude/skills/local-review-reply/` (project) or `~/.claude/skills/local-review-reply/` (personal), then ask naturally — the description triggers it.
- **Cursor:** add `SKILL.md` content as a project rule (`.cursor/rules/`) or paste it into chat and say "use this skill".
- **Codex / Copilot / Gemini CLI / Windsurf:** paste `SKILL.md` into the chat (or your instructions/`AGENTS.md` file) and invoke it by name.
- **Any chat AI:** paste the file, then give your inputs.

No API keys, no dependencies — it is a prompt skill, the output is the deliverable.

## Author

**Arman Ahmed** — AI Engineering, Karachi, Pakistan. AI agents, AI receptionists, automation and UGC systems.
GitHub: https://github.com/armanahmed3 · LinkedIn: https://www.linkedin.com/in/arman-ahmed-978b13300/

Part of the daily AI skills collection — a new trending skill every day. MIT licence: use it, fork it, ship with it.
