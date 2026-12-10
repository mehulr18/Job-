---
name: analyze-job-posting
description: Break down a job posting into requirements, keywords, red flags and fit. Use when the user pastes or links a job description, asks "should I apply", "am I a fit", or wants the key requirements or ATS keywords pulled out of a posting.
---

# Analyze a job posting

## Inputs
- The posting text (pasted, a file, or a URL to fetch).
- The user's resume or profile if available: look for `profile/` or `resume/` in the repo, or ask.

## Steps
1. **Extract the basics**: title, company, location / remote policy, seniority, salary range (say "not stated" if absent), visa or language requirements.
2. **Split requirements** into:
   - Must-have (explicit "required", years of experience, degrees, certifications)
   - Nice-to-have ("preferred", "bonus", "plus")
   - Implied (things the responsibilities clearly need but the list does not name)
3. **ATS keywords**: list the 10–20 hard skills, tools and domain terms exactly as the posting spells them. These are what the resume should mirror.
4. **Fit check** (only if a profile is available): for each must-have, mark ✅ met, 🟡 partial/transferable, ❌ missing, with one line of evidence from the profile. Give an overall fit: Strong / Reasonable / Stretch / Poor.
5. **Red flags and questions**: vague scope, unrealistic requirement combos, "rockstar"/"family" language, missing salary where law requires it, signs of a reposted or ghost listing. Turn them into questions to ask the recruiter.

## Output
A compact markdown report with the sections above, ending with a one-line recommendation (apply / apply with tailoring / skip) and the next step (e.g. run `tailor-resume`).

Do not invent facts about the company; mark anything inferred as inferred.
