# Job listings signal

A company advertising a role close to the client's offer has the need and the budget now. We write to the manager who owns that work, never to the applicant or to HR.

## 1. Source waterfall

Work in tiers. Finish a tier before opening the next, and keep each tier in its own sheets and its own campaign, so results can be compared by source.

| Tier | Source | How (Cold IQ `call_endpoint` unless noted) | Status |
|---|---|---|---|
| 1 | **LinkedIn Jobs** | `harvestapi` GET `/harvestapi/linkedin/job-search`, then `/harvestapi/linkedin/job` with `jobId` for the full description | In regular use |
| 2 | **The country's own job boards** | `fetch_page_content` on category and search pages; `search_web` to find a listing's URL | In regular use for Greece: kariera.gr, skywalker.gr |
| 3 | **Indeed** | `scrappa` GET `/scrappa/indeed/jobs`, or `search_jobs` with `use_providers: ["scrappa-indeed-jobs"]` | Endpoint available, not yet run in a campaign: test a small sample first |
| 4 | **Google Jobs, Glassdoor** and regional boards | `scrappa` GET `/scrappa/google/jobs` (`q`, `gl`, `hl`, `date_posted`), `/scrappa/glassdoor/jobs/search`; Stepstone (DE, AT, NL, BE), Reed, SEEK, InfoJobs and others through `search_jobs` | Same: sample first |

- Also free under Cold IQ Unlimited: `search_jobs` with `coldiq_data_only: true`. Run it before Tier 1 where it covers the country.
- Prices seen on 27 Dec 2026: LinkedIn search 0.17 credits per page of 25; each Scrappa call 0.064. Re-check before running.
- In countries where Indeed is a main board (US, UK), it can move up to Tier 2.
- Open a new tier only if its listings are accurate: named employer, real date, full description. An unreliable source is not worth the volume.
- If one tier already covers the need, one provider is enough. Start with a small sample, show it, then widen.

### Tier 1, LinkedIn
- `location` (required) = the country, `sortBy: "date"`, `postedLimit: "week"` or `"month"`. Run **one call per keyword**, page 2 only if page 1 is full of relevant hits.
- Use 15 to 25 keywords: titles and duties, senior and junior forms, English and the local language.
- HTTP 429 means the provider is at capacity: retry that call once.
- Drop results outside the date window before opening them.

### Tier 2, national boards
- Read the matching category page plus a title search per keyword. Encode non-Latin keywords in the URL.
- Search pages often show title and company with no link. Find the listing with `search_web`: `site:<board> "<title>" "<company>"`, then read it.
- If the employer cannot be identified yet, do not guess. Mark the listing pending and try again on the next run.
- A republished listing keeps its original date.

## 2. Window
- First run: last 30 days. Recurring runs: only the days since the previous run (3 days for a Mon/Wed/Fri schedule).
- A listing that has closed still counts: the offer helps whoever gets hired.

## 3. Role filter

One question: **does this role do, or own, work the client's offer supports?** Write the list of accepted and rejected roles with the user before searching.
- Judge by title and main duties, not by title alone. For broad roles (marketing, communications, brand), require that the description mentions the client's area at least once.
- Decide with the user whether seniority matters. Often it should not: a junior hire shows the same need.
- Reject look-alikes: titles that share a word but not the work (a text "editor" when looking for video editors).

## 4. Company and listing filter
- The job is in the target market and the company has real presence there. Reject relocation roles and remote roles for foreign companies.
- Reject job aggregators, staffing firms with unnamed clients and anonymous listings. A recruiter naming the client is fine: the client is the company.
- Exclude the client's competitors, or set them aside as a separate partner segment (`partners-and-reengagement.md`).
- Several ads for the same role at one company = one row with a count. A different qualified role gets its own row.

## 5. Dedupe
By job id or URL, and by company plus role, across all tiers and all rejected sheets. A role found on LinkedIn is not added again from another board.

## 6. Contacts: the hiring manager's logic
1. Read the description first: "reports to", team named, interview panel.
2. Otherwise the role's likely direct manager in that country. For a junior hire this is often a manager, not a director.
3. Then the seniority rule for the company's size.
- Never HR, talent acquisition or recruiters, even if they posted the job. Never unrelated departments.
- If the first choice has no valid email, try the next suitable person before giving up.

**When no personal work email exists** (work-email campaigns):
- *Local business* (one location or a small chain, usually under 50 staff, owner reads the inbox): its generic address may be used, once verified, addressed to the owner or manager by name. No name, no email.
- *Corporate* (departments, several locations, a front desk): reject. A generic inbox ends at a gatekeeper.

## 7. Data to keep per listing
Company, role, number of ads, listing link, date, location, proof of presence in the market, company LinkedIn, website, size segment, employees, industry, role level, why it passed, source, summary of the description (it feeds the copy).

## 8. Copy
- Variables: `jobTitle` (natural form, without codes, locations or gender tags), `keyResponsibility` (1 to 3 words from the listing) and, if the offer suits it, 3 ideas for the new hire (`creative-ideas-campaign`).
- Two contacts at the same company get the same title, responsibility and ideas.
- Two emails can be enough: the offer, then a short reminder.
- The listing is public, so the role may be mentioned. Never say we monitor job ads.

## Follow-on
Two weeks to four months after a listing, look for the person who got the job: `new-hires.md`.
