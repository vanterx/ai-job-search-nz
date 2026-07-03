# Review & Design Notes

Context and rationale behind this repo — for reviewers, contributors, and future-me. This is
a design record, not user docs (see `README.md` / `INSTALL.md` / `SETUP.md` for those).

## Origin

This is a New Zealand port of [RinaldoG/ai-job-search-au](https://github.com/RinaldoG/ai-job-search-au)
(MIT), which is itself an Australian adaptation of
[MadsLorentzen/ai-job-search](https://github.com/MadsLorentzen/ai-job-search) (MIT). The
lineage:

- **Upstream (Danish):** Claude Code skills/commands (`/setup`, `/scrape`, `/apply`) that
  turn Claude into a job-application assistant: build a profile → evaluate fit → generate a
  tailored LaTeX CV + cover letter via a drafter/reviewer loop → compile and visually verify
  the PDFs.
- **AU adaptation:** replaced the Danish job-portal CLIs with a zero-dependency SEEK CLI
  (`tools/seek-search`, API approach from [qinscode/SeekSpider](https://github.com/qinscode/SeekSpider)),
  added the optional off-by-default LinkedIn CLI, the `pre-commit` privacy hook, `verify.sh`,
  and the `/scrape` wrapper command.
- **This repo (NZ):** repoints discovery at seek.co.nz and localises everything
  market-specific. The core workflow is country-agnostic and was kept as-is.

## What changed from the AU version

seek.co.nz and seek.com.au run on the same SEEK platform ("houston"), so the port is a
re-targeting, not a rebuild:

- **`tools/seek-search/`** — endpoints moved to `https://www.seek.co.nz` (`API`, `GRAPHQL`,
  `JOB_URL` constants), search params changed to `siteKey=NZ-Main` / `locale=en-NZ`, default
  `--where` is now `All Auckland`. The response shapes and the GraphQL `jobDetails` query are
  unchanged from AU.
- **Location strings** — SEEK NZ uses regions (`All Auckland`, `All Wellington`,
  `All Canterbury`, `All Waikato`, …, `All New Zealand`), not the AU `All <City> <STATE>`
  pattern. Updated in the CLI help, `search-queries.md`, and both READMEs.
- **`salary_lookup.py`** — company-name noise stripping retuned for NZ entity names:
  added `new zealand` / `nz` / `aotearoa` to `STRIP_PATTERNS` (kept `Pty` stripping for
  trans-Tasman subsidiaries, and `australasia` / `apac`). Examples in
  `tools/README_SALARY_TOOL.md` now use NZ companies, NZD, and KiwiSaver phrasing.
- **`tools/linkedin-search/`** — default `--where` is `New Zealand`; endpoints unchanged
  (LinkedIn's guest API is global).
- **Docs, skills, and commands** — README/INSTALL/SETUP, `job-scraper` skill,
  `search-queries.md`, and `/apply`/`/scrape` rewritten or retargeted for the NZ market
  (NZ-eligibility checks, NZ spelling note, seek.co.nz URLs).
- **Job boards table** — added Trade Me Jobs as explicitly not-supported: its official API
  requires developer registration and there is no anonymous endpoint, so Trade Me postings
  go through `/apply` by manual paste (same posture as Indeed in the AU version).
- **LICENSE** — added the NZ adaptation line; both upstream copyright lines preserved.

Everything below is inherited from the AU version and still applies.

## Key technical findings

These shaped the implementation and are the most important things for a reviewer to
re-verify:

1. **SEEK blocks HTML, not its APIs.** `https://www.seek.co.nz/job/<id>` and search HTML
   pages return HTTP 403 (Cloudflare) to automated clients. But two underlying endpoints
   respond to a plain browser `User-Agent` with no key/login:
   - `GET /api/jobsearch/v5/search` (JSON) → search results with company, salary, work
     arrangement, teaser, URL.
   - `POST /graphql` `jobDetails(id:)` → the full job description (+ salary, advertiser,
     status, recruiter phone). GraphQL introspection is disabled, so the queried field set
     in `tools/seek-search/seek_search.py` was discovered by probing (on the AU site) and is
     fixed by hand.
2. **LinkedIn guest endpoints work without auth** (`/jobs-guest/jobs/api/seeMoreJobPostings/search`
   and `/jobs-guest/jobs/api/jobPosting/<id>`) — search cards + full descriptions, no login,
   no key. **But automating LinkedIn violates its User Agreement** (see design decisions).
3. **Trade Me Jobs and Indeed are not viable** — Trade Me's API requires registered developer
   keys; Indeed is Cloudflare + CAPTCHA with no usable public API. Both documented as
   not-supported; users paste postings into `/apply` instead.
4. **LaTeX with no admin rights** — TinyTeX installs into `$HOME` with no sudo, which matters
   for users on managed/work machines. The exact `tlmgr` package list needed by `moderncv` +
   `cover.cls` is documented in `INSTALL.md` so others don't hit the "File `X.sty` not found"
   one-at-a-time loop.

## Design decisions & rationale

- **Zero-dependency tools.** Both CLIs use only the Python standard library — no `pip
  install`, no API keys. Lowers the barrier for non-developer job seekers and avoids a
  dependency-rot surface. Trade-off: HTML parsing is regex-based rather than using a parser
  library (acceptable for these small, well-structured responses; see fragility note).
- **LinkedIn is opt-in and loudly flagged.** LinkedIn's terms prohibit automated access.
  Because this repo is public and name-attached, LinkedIn support is: (a) disabled by default
  in `/scrape` (only runs on explicit `/scrape linkedin`), (b) warned about on every CLI run
  (stderr), and (c) documented as at-your-own-risk in the tool README, main README, and
  INSTALL. SEEK is positioned as the primary, supported source. A reviewer should sanity-check
  whether this posture is sufficient or whether LinkedIn should be removed entirely.
- **Privacy footgun mitigated by a pre-commit hook.** The profile files are git-**tracked**,
  inherited from upstream. After `/setup` fills them with real data they appear as normal
  modified files, so a user with a public fork could push their own PII. The full tracked-PII
  set is `CLAUDE.md`, `cv/main_example.tex`, `.claude/skills/job-scraper/search-queries.md`,
  and `.claude/skills/job-application-assistant/{01,02,04,05,07}.md` — note `cv/main_example.tex`
  is force-tracked (`!cv/main_example.tex`) and `/setup` writes real CV data into it, which is
  easy to miss. Mitigation: `.githooks/pre-commit` **blocks** committing any of these (enable
  with `git config core.hooksPath .githooks`), plus a corrected manual grep and the complete
  list in README/INSTALL/SETUP. `git update-index --skip-worktree` remains an alternative. A
  fuller redesign (personal data in a gitignored `profile.local` imported by `CLAUDE.md`) is
  still possible but was deferred to avoid disturbing skill/runtime loading.

## Known fragilities / maintenance

- **The SEEK and LinkedIn endpoints are unofficial.** If they change shape, the tools break.
  Each tool's README documents exactly what to update (`API`/`GRAPHQL`/`_DETAIL_QUERY` and the
  `normalize`/`fetch_detail` functions for SEEK; the regexes for LinkedIn). Run `./verify.sh`
  to smoke-test both SEEK endpoints.
- **The NZ endpoints were ported, not probed.** The AU endpoints were verified live
  (2026-06); the NZ port assumes seek.co.nz mirrors them (same platform, `NZ-Main` siteKey —
  the same pattern SeekSpider-style projects use). The first thing to do on a machine with
  open network access is run `./verify.sh`; if search works but detail doesn't (or vice
  versa), the tool README says which constants to adjust.
- **Regex HTML parsing** for LinkedIn cards/descriptions is inherently brittle to markup
  changes. Considered acceptable to keep the zero-dependency property; a contributor could
  swap in `selectolax`/`beautifulsoup4` behind an optional extra if desired.
- **Rate limiting.** LinkedIn rate-limits aggressively; the tool sleeps 1s/page and surfaces
  HTTP errors as likely rate-limit signals. SEEK GraphQL can return `RATE_LIMITED` as an
  HTTP-200 body error.

## Attribution

- Australian adaptation this repo is ported from: [RinaldoG/ai-job-search-au](https://github.com/RinaldoG/ai-job-search-au) (MIT).
- Upstream framework: [Mads Lorentzen](https://github.com/MadsLorentzen) (MIT — LICENSE preserved).
- Original job-search skill pattern: [Mikkel Krogsholm](https://github.com/mikkelkrogsholm).
- SEEK API approach: [qinscode/SeekSpider](https://github.com/qinscode/SeekSpider).
