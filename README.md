# Job-

Job search workspace with [Claude Code skills](https://code.claude.com/docs/en/skills) in `.claude/skills/`:

| Skill | What it does |
|---|---|
| `analyze-job-posting` | Requirements, ATS keywords, fit check and red flags for a posting |
| `tailor-resume` | Tailors your resume to a posting without inventing experience |
| `write-cover-letter` | Concise cover letter / German Anschreiben |
| `interview-prep` | Company brief, likely questions, STAR stories, mock interview |
| `track-applications` | Maintains `applications/tracker.csv` |
| `job-search` | Finds and scores new openings against your preferences (adapted from Proficiently, MIT) |

Suggested layout:

```
resume/            your base resume (markdown, .docx or .pdf)
applications/      one folder per application + tracker.csv
```

Invoke a skill with `/<skill-name>` or just describe the task (e.g. "tailor my resume to this posting").
