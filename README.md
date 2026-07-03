<p align="center">
  <img src="claude_animation.gif" alt="AI Job Search NZ" width="200">
</p>

# AI Job Search — New Zealand 🇳🇿

An AI-powered job-application framework for the **New Zealand market**, built on
[Claude Code](https://claude.com/claude-code). Fork it, fill in your profile, and let
Claude search SEEK, evaluate fit, tailor your CV, write cover letters, and prep you for
interviews.

> This is a New Zealand adaptation of [RinaldoG/ai-job-search-au](https://github.com/RinaldoG/ai-job-search-au)
> (the Australian-market framework), which itself adapts
> [MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search) (Danish market).
> The core workflow is unchanged; the job-discovery layer targets **SEEK NZ** (seek.co.nz)
> via a zero-dependency CLI (`tools/seek-search`) that adapts the API approach from
> [qinscode/SeekSpider](https://github.com/qinscode/SeekSpider). See [Credits](#credits).

## What this is

A structured workflow that turns Claude Code into a full job-application assistant:

```
/setup            /scrape                 /apply <seek-url | text>
  |                  |                         |
  v                  v                         v
Fill in your     Search SEEK NZ           Fetch full posting
profile          (seek-search CLI)        Evaluate fit -> score
  |                  |                         |
  v                  v                         v
Profile files    Ranked shortlist         Draft CV + cover letter (LaTeX)
ready            by fit                    -> reviewer agent critiques
                     |                        -> revise -> compile PDFs
                     v                         |
                 Pick one -> /apply       Finished PDFs to review & submit
```

**It tailors and reviews; it does not auto-submit.** You get finished, layout-verified
PDFs — you click "apply" and upload them yourself (auto-submitting violates SEEK/LinkedIn
terms and produces worse applications anyway).

## Why a separate NZ version?

SEEK is the largest New Zealand job board, and seek.co.nz runs on the same platform as
seek.com.au: the HTML pages are Cloudflare-blocked (automated `WebFetch` returns HTTP 403),
but **SEEK's underlying JSON/GraphQL APIs are not blocked.** `tools/seek-search` uses them
directly, pointed at the NZ site (`siteKey=NZ-Main`, `locale=en-NZ`):

| Endpoint | Used for |
|----------|----------|
| `/api/jobsearch/v5/search` (JSON) | Searching — lists of jobs with company, salary, remote/hybrid, teaser, URL |
| `/graphql` `jobDetails(id:)` | The **full job description** for `/apply` (by job id or URL) |

Both work with nothing more than a browser `User-Agent`. No headless browser, no API key.
Beyond the discovery layer, the NZ version also localises locations (SEEK NZ uses regions
like `All Auckland`, not `All <City> <STATE>`), salary-tool company matching (NZ `Limited`
suffixes instead of `Pty Ltd`), and NZD examples.

## Quick start

```bash
# 1. Fork & clone (see INSTALL.md for prerequisites)
gh repo fork vanterx/ai-job-search-nz --clone
cd ai-job-search-nz
# no gh? Fork on GitHub, then: git clone https://github.com/<your-username>/ai-job-search-nz.git

# 2. Smoke-test the SEEK endpoints (they're unofficial — takes ~5 seconds)
./verify.sh

# 3. Start Claude Code and build your profile
claude
/setup

# 4. Search SEEK NZ for matching roles
/scrape

# 5. Apply to one — paste a SEEK URL directly (full description is auto-fetched)
/apply https://www.seek.co.nz/job/12345678
```

If `./verify.sh` fails, SEEK has changed its endpoint shape —
[`tools/seek-search/README.md`](tools/seek-search/README.md) documents exactly which
constants to update.

See **[INSTALL.md](INSTALL.md)** for everything to install (Claude Code, Python, LaTeX) —
including a **no-sudo LaTeX setup** that works on locked-down machines. LaTeX is only
needed once you reach `/apply`; `/setup`, `/scrape`, and `/upskill` run without it.

## The `seek-search` tool (works standalone too)

```bash
cd tools/seek-search

# Search Auckland AI roles
python3 seek_search.py --keywords "AI Engineer" --where "All Auckland" --table

# Remote/hybrid New Zealand-wide
python3 seek_search.py --keywords "Senior Full Stack Engineer" --where "All New Zealand" --remote

# Fetch one job's FULL description (id or URL) — what /apply uses
python3 seek_search.py --detail https://www.seek.co.nz/job/12345678
```

Zero dependencies (Python 3.10+ stdlib only). Full docs in
[`tools/seek-search/README.md`](tools/seek-search/README.md).

**Health check:** SEEK's endpoints are unofficial, so run `./verify.sh` any time to confirm
search + detail still work (it exits non-zero with a pointer to the fix if SEEK changes shape).

## Job boards

| Board | Status | Notes |
|-------|--------|-------|
| **SEEK NZ** | ✅ Primary | `tools/seek-search` — search + full descriptions, no key |
| **LinkedIn** | ⚠️ Optional, **off by default** | `tools/linkedin-search` — works with no key, but **automating LinkedIn is against its Terms of Service**; personal/low-volume use only, at your own risk |
| **Trade Me Jobs** | ❌ Not supported | Official API requires developer registration; no anonymous endpoint. Paste a Trade Me posting into `/apply` instead |
| **Indeed** | ❌ Not supported | Cloudflare/CAPTCHA-walled with no usable API. Paste an Indeed posting into `/apply` instead |

### Optional: LinkedIn ⚠️

`tools/linkedin-search` adds LinkedIn coverage via its guest endpoints (no login, no key).
**LinkedIn's User Agreement prohibits automated access**, so this is **disabled by default in
`/scrape`** and intended for personal, low-volume use only — it can get your IP rate-limited.
SEEK is the primary, supported source. To opt in, run `/scrape linkedin`, or use the tool
directly:

```bash
cd tools/linkedin-search
python3 linkedin_search.py --keywords "AI Engineer" --where "Auckland, New Zealand" --table
```

See [`tools/linkedin-search/README.md`](tools/linkedin-search/README.md) for the full warning
and options. If in doubt, don't use it — paste LinkedIn postings into `/apply` manually.

## Commands

| Command | What it does |
|---------|--------------|
| `/setup` | Build your profile — from your CV, a pasted resume, or an interview |
| `/scrape` | Search SEEK NZ (+ startup boards) and rank results by fit |
| `/apply <url-or-text>` | Evaluate fit -> draft tailored CV + cover letter -> reviewer agent -> compile PDFs |
| `/expand` | Enrich your profile from public sources you've linked (GitHub, portfolio, etc.) |
| `/upskill` | Gap analysis between your profile and tracked postings -> learning plan |
| `/reset` | Wipe profile data to start over (asks for confirmation) |

## How `/apply` works

A **drafter–reviewer** workflow with mandatory PDF verification:

1. **Parse** the posting — a SEEK URL is resolved to its full description via the GraphQL API; other URLs via WebFetch; or paste the text.
2. **Evaluate fit** against your profile (skills, experience, culture, location, salary).
3. **Draft** a tailored CV + cover letter in LaTeX.
4. **Reviewer agent** (fresh context) researches the company and critiques the drafts.
5. **Revise**, then **compile & visually inspect** both PDFs (lualatex for the CV, xelatex for the cover letter) until the CV is exactly 2 pages with no orphaned headings and the cover letter is exactly 1 page.
6. **Present** the finished files with a verification checklist.

All claims are checked against your real profile — the system never fabricates skills or experience.

> ⚠️ **Compile engines:** the CV needs **lualatex** and the cover letter needs **xelatex**.
> Plain `pdflatex` fails on both (fontawesome5 font-expansion errors on the CV, `fontspec`
> on the cover letter) — see [INSTALL.md](INSTALL.md#3-latex-needed-only-when-you-run-apply).

## Privacy ⚠️

Several files are **tracked by git** but get filled with your personal data by `/setup`
(name, contact details, employment history, search targets). On a public fork, **don't push
them.** The full list:

- `CLAUDE.md`
- `cv/main_example.tex`
- `.claude/skills/job-scraper/search-queries.md`
- `.claude/skills/job-application-assistant/{01-candidate-profile, 02-behavioral-profile,
  04-job-evaluation, 05-cv-templates, 07-interview-prep}.md`

**Enable the included safety hook once and it blocks committing these automatically:**

```bash
git config core.hooksPath .githooks
```

The `.gitignore` already protects your resume, search results, generated CVs/cover letters,
the tracker CSV, salary data, and the `documents/` folder. The files above are the exception
the hook covers. See [INSTALL.md → Keeping your data private](INSTALL.md#keeping-your-data-private).

## Customisation

- **Search queries:** edit `.claude/skills/job-scraper/search-queries.md` — role-title
  keywords and `--where` locations per priority.
- **LaTeX templates:** the CV uses [moderncv](https://ctan.org/pkg/moderncv); the cover
  letter uses a custom `cover.cls` with Lato/Raleway fonts. Swap in your own.
- **Salary benchmarking:** optional — supply `salary_data.json` (see `tools/README_SALARY_TOOL.md`).
  Its Excel converter is the repo's one optional pip dependency (`pip install openpyxl`);
  everything else is Python stdlib only.

## Credits

- **[RinaldoG/ai-job-search-au](https://github.com/RinaldoG/ai-job-search-au)** — the
  Australian adaptation this NZ version is ported from, including the SEEK CLI and the
  drafter–reviewer `/apply` workflow refinements.
- **[Mads Lorentzen](https://github.com/MadsLorentzen)** — the original
  [ai-job-search](https://github.com/MadsLorentzen/ai-job-search) framework it is all built on.
- **[Mikkel Krogsholm](https://github.com/mikkelkrogsholm)** — the original job-search skill pattern.
- **[qinscode/SeekSpider](https://github.com/qinscode/SeekSpider)** — the SEEK API approach
  that `tools/seek-search` adapts (reduced here to a single zero-dependency script).
- Built with [Claude Code](https://claude.com/claude-code) by [Anthropic](https://anthropic.com).

## License

MIT — see [LICENSE](LICENSE). Inherited from the upstream projects; please keep the attribution above.
