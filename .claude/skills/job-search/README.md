# job-search

Finds new job openings that match your resume and `job-search/preferences.md`, scores them High / Medium / Low / Skip, logs every result in `job-search/job-history.md`, and saves postings for strong matches in `applications/`.

Adapted from [Proficiently's job-search skill](https://github.com/proficientlyjobs/proficiently-claude-skills/tree/main/skills/job-search) (MIT license, © Proficiently). Changes: data lives in this repo instead of `~/.proficiently/`; works with any browser tool or web search instead of requiring Claude in Chrome; next steps point to this repo's skills; cron and Proficiently-only commands removed.

Usage: `/job-search` or `/job-search IT project manager Frankfurt`.
