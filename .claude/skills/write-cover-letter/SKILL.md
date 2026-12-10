---
name: write-cover-letter
description: Write a concise, specific cover letter (Anschreiben) for a job application from the user's resume and the posting. Use when the user asks for a cover letter, motivation letter, Anschreiben, or application email.
---

# Write a cover letter

## Inputs
- Resume / profile (`resume/`, `profile/`, or the tailored one in `applications/<company>-<role>/`).
- The job posting.
- Optional: why the user wants this company, a referral name, the hiring manager's name, language (English/German).

## Rules
- 250–400 words, 3–4 paragraphs, one page.
- No fabricated experience or claims about the company; only use company facts from the posting or sources the user gives or you can fetch.
- Avoid clichés ("I am writing to apply…", "team player", "passionate"). Open with a specific hook: a result, a connection to the product, or a referral.
- Paragraph plan:
  1. Role + hook (why this role, why now).
  2. Best 2 proofs matching the top must-haves, with numbers.
  3. Why this company specifically.
  4. Short close with availability / notice period and a call to action.
- German Anschreiben: formal "Sie", "Sehr geehrte Frau/Herr <Name>," (or "Sehr geehrte Damen und Herren,"), mention Eintrittstermin and Gehaltsvorstellung only if the posting asks, close with "Mit freundlichen Grüßen".

## Output
Save to `applications/<company>-<role>/cover-letter.md`, show it to the user, and offer a shorter email version (≤120 words) for direct outreach.
