# How to get live LinkedIn job postings

You need current LinkedIn job postings — for a niche job board, a hiring newsletter, talent-market research, or recruiting lead generation — and you need them as they are *now*, not as an aggregator indexed them days ago, and not as a run that "succeeded" while delivering nothing. This guide shows the usual routes, where they grind, and the direct route.

## The usual ways, and their friction

- **Checking LinkedIn by hand** works for three searches, not thirty. Postings open and close daily, and every search has to be re-run to notice.
- **Indexed job APIs** serve a pre-built database: jobs are crawled, indexed, and served from a snapshot that can lag behind the real board, with values derived along the way — sometimes wrongly. You can get postings that closed yesterday and miss ones that opened this morning.
- **LinkedIn scrapers that fail silently** are the expensive trap. The most common failure of LinkedIn job scrapers is the silent empty result: a run "succeeds", charges you, and delivers nothing, with no way to tell a genuinely empty search from a broken pull. The leading scraper in this lane carries exactly that complaint cluster — runs returning zero results with no explanation.

## The Actor way

The [LinkedIn Jobs — Live API Actor](https://apify.com/apitory/linkedin-jobs-live-api) on Apify pulls live postings at run time from LinkedIn's **public guest jobs route** — no login, no cookies, no proxy. Every run fetches the search pages and the detail pages seconds before the data lands in your dataset. Requests are paced (3s base delay, tunable) with exponential backoff on rate limiting, so the run degrades openly instead of dying quietly.

The difference is honest failure signalling:

- A search that genuinely matches nothing returns a named **no_results** status item — zero always means zero.
- A search page that fails after retries returns a named **search_failed** status item with the HTTP status.
- A job whose detail page fails is still delivered from its search-card fields, marked `detailStatus: "fetch_failed"`.
- If LinkedIn rate-limits the run, fetching stops openly, a **rate_limited** status item is emitted, and the run finishes with the jobs already collected.

**Status items are always free.** You pay only for delivered job records.

Two fields are handled with unusual care, because LinkedIn's guest pages cannot be trusted blindly:

- **applyMethod** (`easy_apply` / `offsite`) is read from LinkedIn's own apply-link marker on each job's detail page. When a page carries no marker, the field is null — never guessed.
- **employmentType** is LinkedIn's guest criteria value, cross-checked against the posting's own description. Guest pages have served stale values — an ordinary salaried engineering role labelled "Volunteer". Uncorroborated Volunteer / Internship values are dropped to null and flagged with `employmentTypeDropped: true` rather than shipped untrusted. The sample record below is that exact case, live.

Workplace type is available as a *search filter* only. LinkedIn's guest detail pages do not publish a per-job workplace field, so this Actor does not emit one.

Quickstart input (Console or Apify API, same JSON):

```json
{
  "keywords": "software engineer",
  "location": "United States",
  "maxJobsPerSearch": 3,
  "includeDetails": true
}
```

That is the exact input of the verification run below: 3 jobs, all details ok, 13 seconds.

## Sample output

One real record from a live run (2026-11-28, "software engineer — United States") — the complete record is in [`sample-output.json`](sample-output.json) (`jobDescription` trimmed here, as in the listing):

```json
{
  "itemType": "job",
  "jobId": "4479305237",
  "jobTitle": "Software Engineer I, Fullstack (Search)",
  "company": "Affirm",
  "companyUrl": "https://www.linkedin.com/company/affirm",
  "location": "Salt Lake City, UT",
  "jobUrl": "https://www.linkedin.com/jobs/view/4479305237",
  "postedDate": "2026-11-06",
  "jobDescription": "At Affirm, we exist for the moments that matter—giving people a clear, predictable way to pay over time, with no hidden fees, no surprises, and no tradeoffs on what matters most. … [full description in the dataset]",
  "seniorityLevel": "Mid-Senior level",
  "employmentType": null,
  "employmentTypeDropped": true,
  "industries": "Financial Services",
  "applicantsText": "Over 200 applicants",
  "applyMethod": "offsite",
  "detailStatus": "ok",
  "searchKeywords": "software engineer",
  "searchLocation": "United States",
  "fetchedAt": "2026-11-28T23:26:25.467Z"
}
```

Note `employmentType: null` with `employmentTypeDropped: true`: LinkedIn's guest page claims this salaried Affirm engineering role is "Volunteer" — its own description says no such thing, so the value was dropped instead of shipped.

A status item (never charged) looks like this:

```json
{
  "itemType": "status",
  "status": "no_results",
  "message": "LinkedIn returned no job postings for this search. This is a genuine empty result, not a fetch failure.",
  "keywords": "…",
  "location": "…",
  "fetchedAt": "…"
}
```

## What people use it for

- **Niche job boards and newsletters** — schedule daily runs over your searches and diff against yesterday to surface new and closed roles.
- **Recruiting lead generation** — companies hiring aggressively are companies buying tools; a hiring spike is a buying signal.
- **Talent intelligence / market mapping** — track which companies are hiring, for which functions, and where, with full posting text.
- **Research on the labour market** — live postings with full text, on a time series you can trust because the timestamps come from the source at run time.

## Pricing

Pay per result: **$1.00 per 1,000 delivered jobs** ($0.001 per job record), plus a minimal Actor start fee ($0.00005). Status items are never charged. The run summary is not charged — it goes to the Key-Value store, not your dataset.

## Run it

**[LinkedIn Jobs — Live API (No Silent Empty Results) — Apify Store](https://apify.com/apitory/linkedin-jobs-live-api)**

Support: apitoryhq@gmail.com.

---

## More from Apitory

Same family, different cut:

- [Career Site Jobs — Live ATS API](https://github.com/Apitory/career-site-jobs-live) — run it on Apify: https://apify.com/apitory/career-site-jobs-live
- [Greenhouse Jobs — Live API](https://github.com/Apitory/greenhouse-jobs-live-api) — run it on Apify: https://apify.com/apitory/greenhouse-jobs-live-api
- [Ashby Jobs — Live API](https://github.com/Apitory/ashby-jobs-live-api) — run it on Apify: https://apify.com/apitory/ashby-jobs-live-api
- [AI Startup Jobs — Live Pack](https://github.com/Apitory/ai-startup-jobs-live) — run it on Apify: https://apify.com/apitory/ai-startup-jobs-live

- [Remote Tech Jobs — Live Pack](https://github.com/Apitory/remote-tech-jobs-live) — run it on Apify: https://apify.com/apitory/remote-tech-jobs-live
- [Healthcare Jobs — Live Pack](https://github.com/Apitory/healthcare-jobs-live) — run it on Apify: https://apify.com/apitory/healthcare-jobs-live

- [Fintech Jobs — Live Pack](https://github.com/Apitory/fintech-jobs-live) — run it on Apify: https://apify.com/apitory/fintech-jobs-live
- [Climate Jobs — Live Pack](https://github.com/Apitory/climate-jobs-live) — run it on Apify: https://apify.com/apitory/climate-jobs-live

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
