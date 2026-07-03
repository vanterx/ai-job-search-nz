# seek-search — SEEK (New Zealand) job search CLI

The New Zealand discovery engine for this framework. `/scrape` uses it to find real postings;
`/apply` uses it to pull a posting's full description.

## Why this exists

SEEK's HTML pages are Cloudflare-blocked (every `WebFetch`/`WebSearch` attempt to open a
posting returns HTTP 403). But SEEK's underlying **JSON and GraphQL APIs** return full
structured data with nothing more than a browser `User-Agent`. This CLI queries them
directly — no headless browser, no API key.

Approach adapted from [qinscode/SeekSpider](https://github.com/qinscode/SeekSpider), reduced
to a single zero-dependency Python script (no Scrapy / Postgres / OpenAI / web UI).

## Requirements

- Python 3.10+. **No pip install needed** — standard library only.

## Usage

```bash
cd tools/seek-search

# Search Auckland AI Engineer roles (JSON output for the /scrape workflow)
python3 seek_search.py --keywords "AI Engineer" --where "All Auckland" --pages 2

# Remote/hybrid only, New Zealand-wide
python3 seek_search.py --keywords "Senior Full Stack Engineer" --where "All New Zealand" --remote --pages 3

# Human-readable table
python3 seek_search.py --keywords "Founding Engineer" --where "All New Zealand" --table

# Only roles posted in the last 7 days
python3 seek_search.py --keywords "Data Scientist" --where "All Wellington" --days 7

# Fetch ONE job's FULL description (by id or URL) — for /apply
python3 seek_search.py --detail "https://www.seek.co.nz/job/12345678"
python3 seek_search.py --detail 12345678 --table
```

## Two endpoints, two modes

| Mode | SEEK endpoint | Returns |
|------|---------------|---------|
| Search (`--keywords`) | `/api/jobsearch/v5/search` (JSON) | List of jobs with teaser + metadata |
| Detail (`--detail`) | `/graphql` `jobDetails(id:)` (GraphQL) | One job's **full description** + salary, advertiser, status, recruiter phone |

Both work with only a browser `User-Agent` — neither is Cloudflare-blocked (the HTML
`/job/<id>` pages are). `--detail` accepts a numeric id or any seek.co.nz job URL and
converts the description HTML to plain text, ready to feed straight into `/apply`.

### Arguments

| Flag | Default | Meaning |
|------|---------|---------|
| `--keywords` | — | Search terms, e.g. `"AI Engineer"`, `"Solutions Architect"` |
| `--where` | `All Auckland` | SEEK location string, e.g. `"All Wellington"`, `"All New Zealand"` (see note below) |
| `--pages` | `2` | Result pages to fetch (20 jobs/page) |
| `--days` | `0` | Only postings from the last N days (`0` = no date filter) |
| `--remote` | off | Keep only roles whose arrangement/teaser indicate remote or hybrid |
| `--detail` | — | Fetch one job's full description by id or URL (GraphQL) |
| `--table` | off | Print a human table instead of JSON |

### Finding the right `--where` string

SEEK NZ uses region-based location strings like `All Auckland`, `All Wellington`,
`All Canterbury`, `All Waikato`, or `All New Zealand` for nationwide. The pattern is
`All <Region>`. The quickest way to find an exact string: run a search on
[seek.co.nz](https://www.seek.co.nz) in your browser and copy the location label SEEK shows
in the URL/filter. Unknown locations fall back to a broad search rather than erroring.

### Search output fields (JSON)

`id`, `title`, `company`, `location`, `salary`, `work_type`, `work_arrangement`
(Remote/Hybrid/On-site), `listing_date`, `teaser`, `bullet_points`, `url`, `query`.

### Detail output fields (JSON)

`id`, `title`, `company`, `advertiser_verified`, `location`, `salary`, `work_type`,
`classification`, `status`, `is_expired`, `expires_at`, `recruiter_phone`, `abstract`,
`description` (full, plain text), `url`.

## Known limitations

- Both endpoints are **unofficial**. If SEEK changes them, update the constants/queries in
  `seek_search.py`: `API` + `normalize()` for search, `GRAPHQL` + `_DETAIL_QUERY` +
  `fetch_detail()` for detail. GraphQL introspection is disabled, so the detail field set is
  fixed by hand. The AU endpoints these were ported from were last verified 2026-06; run `../verify.sh` after cloning to confirm the seek.co.nz endpoints on your machine.
- Salary is only present when the advertiser published it (many NZ posts hide it).
- GraphQL may return `rate_limited` under heavy use — space out `--detail` calls if so.
- A quick health check that both endpoints still work: run `../verify.sh` from the repo root
  (or see the smoke test in the main README).
