---
name: tailor-resume
description: Tailor the user's resume to a specific job posting, rewriting bullets and ordering to match its keywords without inventing experience. Use when the user asks to adapt, customize, optimize or ATS-proof a resume/CV for a role.
---

# Tailor a resume to a job

## Inputs
- Base resume: look in `resume/` or `profile/` (markdown, .docx or .pdf), or ask the user for it.
- Target posting. If it has not been analyzed yet, run the `analyze-job-posting` steps first to get the keyword list and must-haves.

## Rules
- **Never fabricate** employers, titles, dates, degrees, metrics or skills. You may reword, reorder, merge and drop; you may not add what the user has not done. If a gap matters, list it for the user instead of papering over it.
- Mirror the posting's exact wording for skills the user genuinely has (e.g. "PostgreSQL" vs "Postgres").
- Keep it to 1 page for <10 years of experience, max 2 pages otherwise.
- Bullets: strong verb + what + measurable result. Ask for numbers when a bullet has none rather than guessing.
- ATS-safe formatting: single column, standard headings (Summary, Experience, Skills, Education), no tables, text boxes, icons or images.
- Country conventions: ask or infer the target market. For Germany/DACH a Lebenslauf may include photo, date of birth and nationality, and is often reverse-chronological with exact months; for US/UK omit photo, age and marital status.

## Steps
1. Write a 2–3 line summary aimed at this role.
2. Reorder the skills section so posting keywords come first.
3. Rewrite the most relevant 3–5 bullets per recent role; trim or cut irrelevant ones.
4. Run a keyword coverage check: list each posting keyword and whether the tailored resume contains it.
5. Save as `applications/<company>-<role>/resume.md` (create folders as needed) and, if asked, export to .docx or .pdf using the matching skill.

## Output
The tailored resume, the keyword coverage table, and a short "gaps you may want to address" list.
