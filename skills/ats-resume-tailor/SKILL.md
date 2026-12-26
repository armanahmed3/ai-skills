---
name: ats-resume-tailor
description: "Tailor a CV/resume to one job description without inventing experience: keyword gap table, rewritten summary, reordered and reworded bullets using only facts from the original CV, and an ATS-safe format checklist. Use when the user says \"tailor my CV\", \"match my resume to this job\", \"ATS resume\", \"why am I not getting interviews\", or pastes a job description with their CV."
---

# ATS Resume Tailor

One generic CV sent to fifty jobs loses to a tailored CV sent to five. Most
applications are filtered by keyword matching before a human reads a line —
but keyword stuffing and invented experience get caught at interview. This
skill matches a real CV to one real job description, honestly: same facts,
the employer's language, strongest evidence first.

## When to use

- Applying to a specific role with a job description in hand
- "I apply everywhere and hear nothing back"
- Career switcher whose experience needs translating into the new field's words
- Final check before submitting through an ATS portal (Workday, Greenhouse, Lever)

Do not use for: writing a CV from nothing, inventing qualifications, fake
references, or mass-applying with the same text to unrelated roles.

## Inputs

1. **Job description** — full text [required]
2. **Current CV** — full text [required]
3. **Target title** — exactly as the posting names it
4. **Constraints** — page limit [2 pages], location/remote line, anything to keep
5. **Proof links** — GitHub, portfolio, LinkedIn [only real ones]

## Workflow

1. **Extract the employer's checklist.** From the job description list:
   must-have skills/tools, nice-to-haves, responsibilities, and the exact
   phrases repeated twice or more (those are the screening keywords).
2. **Build the keyword gap table.** Three columns: keyword → in CV already?
   (quote the line) → action (keep / reword to match / genuine gap — do not
   fake). Honest gaps stay gaps; the table says how to close them over time.
3. **Rewrite the summary (3 lines max):** target title + years/level as the
   CV supports + the 3 strongest matching proofs with numbers already in the
   CV. No adjectives without evidence ("passionate", "synergy" are banned).
4. **Reorder and reword bullets.** Most relevant role/project first within
   each section. Each bullet: action verb + what + tool/keyword in the
   employer's wording + result/number *only if the original CV states it*.
   Translate, never inflate: "made a chatbot" → "built a WhatsApp booking
   chatbot" only if that is what the CV actually describes.
5. **Skills section:** group by category, employer's exact tool names first,
   remove tools the user cannot discuss in an interview.
6. **ATS-safe format check:** single column, standard headings (Experience,
   Projects, Skills, Education), no tables/text boxes/icons in the submitted
   file, dates as "Mon YYYY", file name `Firstname-Lastname-Role.pdf`,
   contact line as plain text.
7. **Cover-note opener (optional, 4 lines):** their problem, your matching
   proof, one link, one question. Only from facts above.

## Output format

```
## Keyword gap table
| Keyword (from JD) | In your CV? | Action |
...

## Tailored summary
...

## Tailored bullets (by section)
...

## Skills section
...

## ATS format checklist
- [ ] ...

## Honest gaps (do not fake these)
- ...
```

## Quality checks

- [ ] Every claim traces to a line in the original CV — spot-check three
- [ ] Job title and top keywords appear naturally, not stuffed
- [ ] Numbers only where the original CV had numbers
- [ ] Summary under 3 lines; bullets start with action verbs
- [ ] Nothing added that the user could not explain in an interview
- [ ] Format checklist passes for ATS parsing

## Guardrails

- **Never invent experience, employers, dates, degrees, tools, metrics or
  certifications.** Rewording is allowed; fabrication is not, even if the user
  asks — offer the honest-gap plan instead.
- Do not keyword-stuff hidden text or white-on-white lists; ATS and recruiters
  flag it.
- Keep dates and titles truthful; a tailored CV must survive a background check.
- Personal data (CNIC, full home address, date of birth) stays off the CV
  unless the posting explicitly requires it.

## Example invocation

> Use ats-resume-tailor: [paste job description for "AI Engineer — voice
> agents, MCP, evals, remote"] and [paste current CV]. Target title: AI
> Engineer. Two pages. GitHub and portfolio links included.

## Example output (abridged)

**Keyword gap table (extract):**
| Keyword | In CV? | Action |
|---|---|---|
| Voice agents | Yes — "AI receptionist, phone + WhatsApp" | Reword to "voice AI receptionist agent" |
| MCP | Yes — MCP security scanner project | Keep, move above older projects |
| Evals | Partial — "tested before launch" | Reword to "eval-gated releases" only where tests exist |
| Kubernetes | No | Honest gap — do not claim; learn basics before applying to infra-heavy roles |

**Summary:** "AI Engineer building voice receptionists, chatbots and agent
tooling for clinics and service businesses. Shipped MCP security scanning,
voice-agent quality scoring and eval-gated releases as open-source projects
with live demos and passing test suites."
