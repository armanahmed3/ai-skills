# ats-resume-tailor — AI Skill to Tailor Your CV to a Job Description (Without Inventing Experience)

A free `SKILL.md` for Claude Code, Cursor, Codex, Copilot and every AI coding platform: paste one job description and your current CV, get a keyword gap table, a rewritten summary, reordered bullets in the employer's language, and an ATS-safe format checklist — using only facts already in your CV.

## The pain it solves

One generic CV sent everywhere gets filtered out by keyword screening before a human reads it. Tailoring fixes that, but most "tailoring" advice quietly becomes fabrication. This skill translates your real experience into the employer's exact wording, puts the strongest matching proof first, and lists honest gaps as gaps — with a plan to close them — instead of faking them.

## What you get

- Keyword gap table: every screening keyword → already in your CV? → keep / reword / honest gap
- 3-line summary built from your strongest matching proof
- Bullets reordered and reworded with action verbs and your real numbers only
- Skills section grouped with the employer's exact tool names first
- ATS format checklist (single column, standard headings, file naming)
- Optional 4-line cover-note opener

## Example

Input: "AI Engineer — voice agents, MCP, evals" job description + a CV mentioning an AI receptionist and an MCP scanner.
Output: gap table showing voice agents = reword, MCP = keep and promote, Kubernetes = honest gap, do not claim — plus the tailored summary (full example in `SKILL.md`, picture in `output.png`).

## Guardrails built in

Never invents experience, employers, dates, tools, metrics or certifications — even if asked. No keyword stuffing, no hidden text. Every claim must survive the interview and a background check.

## Install / use on your AI platform

This is a standard `SKILL.md` — it works across AI coding platforms:

- **Claude Code:** copy the folder to `.claude/skills/ats-resume-tailor/` (project) or `~/.claude/skills/ats-resume-tailor/` (personal), then ask naturally — the description triggers it.
- **Cursor:** add `SKILL.md` content as a project rule (`.cursor/rules/`) or paste it into chat and say "use this skill".
- **Codex / Copilot / Gemini CLI / Windsurf:** paste `SKILL.md` into the chat (or your instructions/`AGENTS.md` file) and invoke it by name.
- **Any chat AI:** paste the file, then give your inputs.

No API keys, no dependencies — it is a prompt skill, the output is the deliverable.

## Author

**Arman Ahmed** — AI Engineering, Karachi, Pakistan. AI agents, AI receptionists, automation and UGC systems.
GitHub: https://github.com/armanahmed3 · LinkedIn: https://www.linkedin.com/in/arman-ahmed-978b13300/

Part of the daily AI skills collection — a new trending skill every day. MIT licence: use it, fork it, ship with it.
