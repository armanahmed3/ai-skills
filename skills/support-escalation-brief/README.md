# support-escalation-brief — AI Skill That Turns a Messy Support Thread Into an Engineering Escalation Brief

A free `SKILL.md` for Claude Code, Cursor, Codex, Copilot and every AI coding platform: paste a long support thread and get a one-page escalation brief for engineering or the owner — verified facts, timeline, impact, what was already tried, open questions and the decision needed — with no invented root cause.

## The pain it solves

Escalations arrive as forwarded threads. Engineering re-reads forty messages, re-asks what was tried, and guesses a root cause to fill the silence — then the customer gets a confident update that turns out wrong. This skill separates facts from guesses, puts impact and timeline first, and lists what is *not* established, so the person who can fix it starts from evidence.

## What you get

- Two-line summary plus plain impact: who is affected, what is blocked, what still works
- Timeline built from the thread's own timestamps, gaps stated as gaps
- Verified facts with error text verbatim; inferences labelled unverified
- What was already tried, with results — or an honest "nothing tried yet"
- Open questions, the exact decision needed, and evidence still missing

## Example

Input: fictional checkout-failure thread, card payments failing since 09:12, 14 customers affected.
Output brief opens: **"Impact: checkout failing for card payments since 09:12; 14 customers affected; bank transfer still works."** — and lists root cause under open questions, not as a diagnosis (full workflow in `SKILL.md`, picture in `output.png`).

## Guardrails built in

No invented root cause, fix time or customer count; hypotheses labelled as hypotheses; no blame language; private customer data kept to the minimum, passwords/payment details never copied into the brief.

## Install / use on your AI platform

This is a standard `SKILL.md` — it works across AI coding platforms:

- **Claude Code:** copy the skill folder into `.claude/skills/` (project) or `~/.claude/skills/` (personal), then ask naturally.
- **Cursor / Codex / Copilot / Windsurf:** add `SKILL.md` to your rules/instructions, or paste it into the chat and give it your details.
- **Any chat AI:** paste the whole `SKILL.md`, then your details — it will ask only for what is missing.

## Author

Built by **Arman Ahmed** (Karachi, Pakistan) — AI engineering: AI receptionists, chatbots, voice agents and automation for clinics and service businesses. Open to remote AI roles and client projects: https://github.com/armanahmed3

## License

MIT.
