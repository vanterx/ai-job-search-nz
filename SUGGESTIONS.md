# Usability Review — Suggestions

A read-through of the repo from the perspective of a new user who forks it to run their
own NZ job search. Overall the project is unusually well documented (README, INSTALL.md,
SETUP.md, per-tool READMEs, an honest REVIEW_NOTES.md) — nothing in the core workflow is
outright broken. The items below are the concrete traps and rough edges that would stall,
confuse, or endanger a first-time user, in priority order.

| # | Priority | Issue | Where | Status |
|---|----------|-------|-------|--------|
| 1 | Critical | Quick-start fork command is malformed | `README.md:63`, `SETUP.md:9` | ✅ Fixed |
| 2 | Critical | Privacy pre-commit hook is opt-in → PII leak risk | `.githooks/pre-commit`, `SETUP.md:13` | ✅ Fixed — `/setup` now enables the hook itself; the untracking redesign is intentionally deferred |
| 3 | Critical | SEEK NZ endpoints never verified live | `REVIEW_NOTES.md:107-111`, `verify.sh` | ✅ Fixed — `./verify.sh` is Quick Start step 2 and runs at the end of `/setup` |
| 4 | Moderate | Two divergent copies of `cover.cls` | `cover_letters/` | ✅ Fixed — unused `OpenFonts/cover.cls` removed |
| 5 | Moderate | `/apply` references a cover-letter template that doesn't ship | `.claude/commands/apply.md:74` | ✅ Fixed — `cover_letters/cover_example.tex` now ships |
| 6 | Moderate | `/upskill` listed as a command but has no command file | `README.md:134`, `.claude/commands/` | ✅ Fixed — `.claude/commands/upskill.md` added |
| 7 | Minor | LaTeX engine requirements only surfaced in INSTALL.md | `README.md` | ✅ Fixed |
| 8 | Minor | `openpyxl` contradicts the zero-dependency framing | `SETUP.md:78` | ✅ Fixed |
| 9 | Minor | README doesn't say LaTeX is only needed at `/apply` time | `README.md` | ✅ Fixed |

---

## Critical

### 1. The first command in the Quick Start fails

`README.md:63` and `SETUP.md:9` both tell the user to run:

```bash
gh repo fork <your-username>/ai-job-search-nz --clone
```

`gh repo fork` takes the **upstream** `owner/repo` as its argument, not the user's own
username — forking `<your-username>/ai-job-search-nz` fails because that repo doesn't
exist yet (creating it is the point of the command). The upstream owner is also never
named anywhere in the docs, so the user can't even correct the placeholder themselves.

**Fix:** replace the placeholder with the real upstream slug, e.g.
`gh repo fork <upstream-owner>/ai-job-search-nz --clone`, and add the plain-git
alternative (`git clone` + create your own private repo) for users without `gh`.
Since forks of public repos are always public, consider recommending
**"Use this template" / private copy** instead of a fork — that also softens issue #2.

### 2. The privacy guard is opt-in, and `/setup` writes PII into tracked files

`/setup` fills real personal data (name, contact details, employment history) into files
that are **tracked by git**: `CLAUDE.md`, `cv/main_example.tex` (force-tracked via
`!cv/main_example.tex` in `.gitignore:46`), `search-queries.md`, and five
`job-application-assistant` skill files — the exact list in `.githooks/pre-commit:19-28`.
The only protection is a hook the user must remember to enable:

```bash
git config core.hooksPath .githooks
```

Skip that one line (SETUP.md step 1) and a later `git commit && git push` publishes PII
to a public fork. The docs are honest about this, but the failure mode is silent and the
mitigation is manual.

**Fix (pick one or more):**
- Make `/setup` itself run `git config core.hooksPath .githooks` as its first step (it's
  a local, reversible config change — an easy, high-value automation).
- Add a Claude Code `SessionStart` hook that warns when `core.hooksPath` isn't set.
- Longer term: move personal data out of tracked files entirely — keep the tracked files
  as pristine `.example` templates and have `/setup` generate gitignored working copies
  (REVIEW_NOTES.md:98 already sketches this as the "fuller redesign").

### 3. The SEEK NZ endpoints are ported, not proven

`REVIEW_NOTES.md:107-111` states the AU endpoints were probed live (2026-06) but the NZ
port only *assumes* `seek.co.nz` mirrors them. The entire discovery layer (`/scrape`,
`/apply` URL fetching) hinges on those unofficial endpoints. `./verify.sh` exists exactly
for this, but it's buried — the README Quick Start goes straight from clone to `/setup`
to `/scrape`.

**Fix:** make `./verify.sh` step 2 of the Quick Start in README.md ("run this before
anything else; it takes ~5 seconds"), and state what a failure means and where the fix
lives (`tools/seek-search/README.md` documents the constants to adjust). Optionally have
`/setup` run it at the end so the user finishes onboarding knowing whether `/scrape`
will work.

## Moderate

### 4. Two divergent `cover.cls` files

- `cover_letters/cover.cls` — fonts at `Path = OpenFonts/fonts/...`, 2.3 cm margins (the
  one actually used when compiling from `cover_letters/`)
- `cover_letters/OpenFonts/cover.cls` — fonts at `Path = fonts/...`, 2.54 cm margins
  (unused leftover from the upstream font bundle)

A user tweaking the wrong copy sees no effect and no error. Nothing documents which one
is live.

**Fix:** delete `cover_letters/OpenFonts/cover.cls` (or add a one-line comment in each
file saying which is canonical, if keeping the upstream bundle byte-identical matters).

### 5. `/apply` tells Claude to read a cover-letter template that a fresh clone doesn't have

`.claude/commands/apply.md:74`: *"Read any existing `cover_letters/cover_*.tex` or
`cover_letters/Cover_*.tex` file as a template reference"* — but no such file ships, and
`.gitignore:47-48` excludes those globs, so a fresh clone can never have one. The
workflow still works because `06-cover-letter-templates.md` carries the structure, but
the instruction references a phantom file, and the CV side *does* ship an equivalent
(`cv/main_example.tex`).

**Fix:** ship a placeholder `cover_letters/cover_example.tex` force-tracked the same way
as the CV (`!cover_letters/cover_example.tex` in `.gitignore`, added to the pre-commit
hook list since `/setup`-era data could end up in it), and update `apply.md` to name it.
Alternatively just reword `apply.md` step 2 to point at
`06-cover-letter-templates.md` as the primary reference.

### 6. `/upskill` is in the README command table but isn't a command

`README.md:134` lists `/upskill` alongside `/setup`, `/scrape`, `/apply`, `/expand`,
`/reset` — but `.claude/commands/` contains only the other five. `/upskill` exists solely
as a skill (`.claude/skills/upskill/SKILL.md`), so it works via skill triggering, but the
asymmetry is confusing to anyone exploring `.claude/commands/` to learn the system, and
skill triggering is less deterministic than an explicit command.

**Fix:** add a thin `.claude/commands/upskill.md` that invokes the skill, matching the
pattern `scrape.md` already uses for the `job-scraper` skill.

## Minor

### 7. Surface the LaTeX engine requirement in the README

The CV must compile with **lualatex** and the cover letter with **xelatex** — pdflatex
fails on fontawesome5/fontspec. This is well covered in INSTALL.md and the skill files,
but a user with a `pdflatex` habit hits confusing font errors before ever opening
INSTALL.md. One warning line in the README's `/apply` section would save that round-trip.

### 8. `openpyxl` vs. the zero-dependency story

The repo's tooling is stdlib-only except the optional salary Excel converter, which needs
`pip install openpyxl` (`SETUP.md:78`, `tools/README_SALARY_TOOL.md:71`). Worth one line
in the README ("no dependencies, except `openpyxl` if you use the optional salary tool")
so the framing stays accurate.

### 9. Say that LaTeX is only needed at the `/apply` stage

INSTALL.md front-loads a full LaTeX install, but `/setup`, `/scrape`, and `/upskill` need
none of it. Stating "you can defer the LaTeX setup until your first `/apply`" in
README/INSTALL lowers the perceived barrier to trying the tool.

---

*Review performed 2026-07-03 against commit `f77d226`.*
