---
name: "lookalike-companies-list-building"
description: "Build a lookalike company list from one or more seed domains plus the user's description of what the lookalikes must share, using DiscoLike via Cold IQ, segmented by employee count."
---

# Lookalike companies list building

Turns seed companies (domains) and a description of the shared traits into a list of lookalike companies, segmented by employee count. Reply in the user's language (usually Greek).

The shared trait is usually something classic B2B database filters cannot express: what the business sells and its business model. It can also include classic filters (country, size, industry) or something fully custom.

Cold IQ rules apply throughout:
- Call `search_knowledge` with the full request before choosing sources.
- For a list of more than 10 rows, present a plan (criteria, sources, row count, estimated credits, estimated time) and STOP for explicit approval before any paid call.
- Every provider row first goes into the Cold IQ staging table and is scored. The final result holds ONLY qualified companies: rows that fail the Scoring are deleted from the table and never reach the delivered Sheet (see step 4). Seed companies are never part of the result (see step 1). Other problems go in a note column.

## 1. Clarify the seeds

- List every seed domain the user gave. Normalize to the root domain (no https, www or paths).
- For each seed, get a short profile: name, what it sells, business model, country, size. Use `enrich_company` (free under Unlimited) and, if that is thin, a quick look at the website (`fetch_page_content`).
- Show the seeds back to the user in a short table: Domain, Name, What it sells, Business model, Country, Employees.
- If a domain is ambiguous (redirects, a parent group, a country subsite such as samsung.com/gr), ask which entity is meant.
- The seeds only define who to target. They are NEVER part of the delivered list: not in the Cold IQ table, not in any Sheet (master or segment). Keep them only as the search input (`domain` parameter) and in the seed table shown to the user.

## 2. Clarify what the lookalikes must share

Write the criteria as a short checklist and get the user's confirmation before searching. Split it into:
- **Must share (custom):** e.g. sells consumer electronics online, own brand vs reseller, D2C vs marketplace. Taken from the user's description; never invent criteria.
- **Classic filters:** country or region (e.g. operates in Greece), employee range, revenue range, business model (B2B, B2C, D2C...), website language, required socials.
- **Exclusions:** what must NOT be included (e.g. agencies, marketplaces, the seeds themselves, existing clients). Ask for an exclusion list if one exists.
- **Target count:** how many companies the user wants.

If the description leaves something open that changes the search (e.g. "resellers count or only brands?"), ask before spending. Ask at most a few focused questions at once.


Context (does not change these steps): `references/coldiq-context.md` has ColdIQ guidance on phrasing the checklist and `icp_text`, and on avoiding drift.

## 3. Search with DiscoLike

Endpoint: `call_endpoint` with api `discolike`, path `/discolike/discover`, method `GET`. Check the live price with `get_endpoint_details` before running (currently 37.8 credits per query + 0.74 per record, minimum 5 records).

Main parameters:
- `domain`: seed domains, comma-separated, up to 10 per query. With more than 10 seeds, group them by sub-type and run one query per group.
- `icp_text`: the custom shared trait in plain words (e.g. "online retailers of smartphones and consumer electronics in Greece"). Use it together with the seeds.
- `negate_icp_text` / `negate_domain`: concepts or domains whose lookalikes to push away (e.g. agencies, repair shops).
- `country`: ISO codes (e.g. GR). `negate_country` to exclude.
- `employee_range`: "min,max" if the user limited size. `revenue_range`, `business_model`, `language`, `social`, `category` as needed.
- `max_records`: 5 to 1000. Credits are reserved for this number and settled on the actual count, so set it close to the target.
- `offset`: for the next page.
- `min_similarity` (0-99) and `variance` (LOW to UNRESTRICTED): raise similarity or lower variance when results drift; loosen when results are too few.
- Do NOT use `exclude_domain` (needs DiscoLike Pro+, returns 403). Remove excluded domains afterwards and mark them in the note column instead.

Run a small first query (e.g. `max_records` 25), read the results, and check them against the criteria from step 2. Adjust `icp_text`, negations or similarity, then continue in pages until the target count is reached or results stop fitting. Report when results stop fitting rather than padding the list.

Save large results with `save_result_rows` into a Cold IQ staging table so the full response is not read into the conversation; read it back with `inspect_table`.

## 4. Fit check

DiscoLike similarity is a starting point, not proof. Qualify every company with a Cold IQ **Scoring** column (`add_ai_match_column`, placed first): its prompt is the must-share criteria, the strong signals and the exclusions from step 2, and its inputs are name, description, keywords, industry, sub-industry, domain and city. Run it yourself (`start_table_run`, free) after each batch.
- Threshold 50 unless the user gives another. Fit: **Yes** = 70-100, **Partial** = 50-69. Both count as qualified.
- Companies under the threshold (Fit = No) are deleted completely: remove them from the Cold IQ table (`remove_table_rows`) and leave them out of the Sheet. Before deleting, glance at the obvious misses (a well-known team or league scored low) and, if the evidence is thin, check the website (`fetch_page_content`) or `enrich_company` (free) and score again. Report the misses you saw.
- If the user limits the location (a region or city, e.g. Attica), DiscoLike's city and region fields are noisy: use them first, then check rows with no region or a region that contradicts the name or the website, and keep only companies confirmed in that area. Delete the rest the same way and note in the Fit note when the location was confirmed by hand.
- Add a **Fit** column (Yes / Partial) and a **Fit note** with the reason in one line.
- Remove duplicates, the seeds themselves (also www / subdomain variants) and companies on the user's exclusion list.

## 5. Output columns

One row per company:
- **Company name**
- **Domain** (root domain)
- **LinkedIn company page**, if one exists. If an international company has no Greek (local) page, use its global LinkedIn company page.
- **Employees**: exact number if available, otherwise the range.
- **Employee segment** (see step 6)
- **Fit**, **Fit note**
- **Found via** (DiscoLike query or seed group)
- Any other fields DiscoLike returns at no extra charge that are useful per row, for example: similarity score, description, industry, country/city, revenue, business model, founding year, digital footprint score, other socials, public phone or email. Include them as columns for the first version; the user decides which to keep.

Do not run paid enrichment to fill gaps without approval. Free sources (`enrich_company` under Unlimited) can fill missing LinkedIn or employee data; note the source.

## 6. Segment by employee count

Put each company in exactly one segment. Default segments:
- 1-10
- 11-50
- 51-200
- 201-500
- 501-1000

If the list goes higher, use the standard LinkedIn / Sales Navigator ranges: 1001-5000, 5001-10000, 10001+. The user may ask to drop companies above a size (e.g. more than 200); then remove them from the segment lists and say how many were removed.

Rules:
- Exact employee count wins over a range. If only a range is given and it straddles two segments, use the provider's own range bucket and note it.
- If there is no employee data at all, use revenue as a proxy (e.g. revenue under 1M goes to 1-10) and note "segment by revenue".
- If there is neither employee nor revenue data, try free enrichment first; if still nothing, put it in a "Size unknown" list and tell the user. Never leave a company out of every list.
- No company appears in more than one segment list. Check for duplicates by root domain before delivering.

## 7. Deliver

Before delivering, check that no seed domain is in the Cold IQ table or in any sheet. If one is there (DiscoLike sometimes returns the seed itself), delete its row from the table first.

- Deliver in a Claude Sheets artifact (not only in Cold IQ), which the user can edit directly: a master sheet with all companies, plus one sheet per employee segment, each with the same columns. Freeze the header row, declare the range as a cell table (so it filters and sorts) and fit the columns. Keep the source term in every sheet name (e.g. "Master – DiscoLike").
- **Every URL is a clickable cell, not plain text.** Write it as a markdown link cell: `{"markdown": "[domain.gr](https://domain.gr)"}` in the Domain column, `{"markdown": "[LinkedIn](<url>)"}` for the LinkedIn company page, and the same for any other URL column. A Sheet accepts only http(s) addresses and refuses `mailto:`, so emails stay plain text.
- If the user has an existing Sheet for this project, add the sheets there instead of making a new one. Deliver an .xlsx or CSV file only when the user asks for a file; then build it with the xlsx skill, with real cell hyperlinks (including `mailto:` for emails), and send it with SendUserFile.

## 8. Report

Report briefly:
- the seeds and the confirmed criteria;
- the DiscoLike queries run (seeds, icp_text, main filters) and how the results were tuned;
- the number of qualified companies per segment, how many are Fit = Yes / Partial, and how many were deleted (below the Scoring threshold, outside the requested location, duplicates); and that the seeds were left out of the list;
- companies placed by revenue or in "Size unknown";
- credits spent vs the estimate;
- the natural next step: finding contacts with the people-list-from-companies skill.