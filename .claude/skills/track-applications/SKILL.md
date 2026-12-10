---
name: track-applications
description: Keep a job application tracker in the repo (applications/tracker.csv) - add, update, and summarize applications and follow-ups. Use when the user says they applied somewhere, got a reply/interview/offer/rejection, or asks for the status of their job search or what to follow up on.
---

# Track job applications

The tracker lives at `applications/tracker.csv`. Create it with this header if missing:

```
id,company,role,location,link,source,date_applied,status,next_action,next_action_date,contact,salary_range,notes
```

- `id`: `<company>-<role>` in lowercase kebab-case; it matches the folder `applications/<id>/`.
- `status`: one of `saved`, `applied`, `screening`, `interviewing`, `offer`, `accepted`, `rejected`, `withdrawn`, `ghosted`.
- Dates: ISO `YYYY-MM-DD`. Use today's date when the user says "today".

## Operations
- **Add**: append a row; ask only for what is missing and essential (company, role, status). Default `next_action` for `applied` is "follow up" 7–10 days later.
- **Update**: change status/next action, append to `notes` with a date prefix rather than overwriting.
- **Summary**: counts by status, response rate (anything past `applied` ÷ applied), and a table of overdue or upcoming `next_action_date`s.
- **Stale check**: mark `applied` rows with no update for 30+ days as candidates for `ghosted`, but ask before changing them.

Keep the CSV valid: quote fields containing commas, and do not reorder columns.
