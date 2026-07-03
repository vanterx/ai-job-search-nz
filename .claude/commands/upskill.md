---
description: Gap analysis between your profile and tracked job postings -> prioritized learning plan. Triggers on /upskill.
---

# /upskill

Invoke the **`upskill`** skill to compare tracked job postings against the candidate
profile, identify skill gaps, and produce a prioritized learning plan.

Use the **Skill tool** to run the skill named `upskill`, forwarding the arguments below
verbatim:

```
$ARGUMENTS
```

Argument handling:

- **No argument** → aggregate mode: analyse all jobs in `job_search_tracker.csv`.
- **`<URL>`** → targeted mode: analyse the single job posting fetched from the URL.

Do not duplicate the analysis logic here — the full workflow lives in
`.claude/skills/upskill/SKILL.md`.
