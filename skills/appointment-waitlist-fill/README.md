# appointment-waitlist-fill — AI Skill for Filling Cancelled Slots From a Waitlist, Fairly

A free `SKILL.md` for Claude Code, Cursor, Codex, Copilot and every AI coding platform: offer a real cancelled slot to your waitlist one person at a time, in order, with a clear reply window — first confirmed yes wins, everyone else released politely.

## The pain it solves

A cancelled slot is lost revenue if it stays empty — and a reputation problem if you blast the whole waitlist and three people accept one slot. This skill runs the fair sequence: match the service, offer to person #1 with a stated reply deadline, confirm the first yes, keep everyone else's place, and stop the moment it is filled.

## What you get

- A match check: only offer to people waiting for that service
- One live offer at a time, in waitlist order, with a reply window
- Instant written confirmation for the first yes
- A polite release message so nobody is left hanging
- A list of the exact real facts used, so you can verify every line

## Example

Input: fictional clinic, Saturday 11:00 AM PKT 30-minute slot freed by a cancellation, waitlist of three matching patients, 2-hour reply window, WhatsApp.
Output opens: **"Hi Ayesha, good news — a slot just opened: Saturday 11:00 AM PKT, 30 minutes. You are first on the waitlist, so it is yours if you reply YES by 1:00 PM PKT today."** (full workflow in `SKILL.md`, picture in `output.png`).

## Guardrails built in

No invented availability, scarcity or competing takers; one live offer at a time; timezone stated with every time; a no keeps their waitlist place; stops when filled or on opt-out.

## Install / use on your AI platform

This is a standard `SKILL.md` — it works across AI coding platforms:

| Platform | How to use |
|---|---|
| Claude Code | Copy the skill folder into `.claude/skills/` (project) or `~/.claude/skills/` (personal), then ask naturally |
| Cursor | Add `SKILL.md` to your rules, or paste it into the chat with your details |
| Codex | Add `SKILL.md` to your instructions, or paste it into the chat with your details |
| Copilot | Add `SKILL.md` to your instructions, or paste it into the chat with your details |
| Any chat AI | Paste the whole `SKILL.md`, then your details — it asks only for what is missing |

## Author

Built by **Arman Ahmed** (Karachi, Pakistan) — AI engineering: AI receptionists, chatbots, voice agents and automation for clinics and service businesses. Open to remote AI roles and client projects: https://github.com/armanahmed3

## License

MIT.
