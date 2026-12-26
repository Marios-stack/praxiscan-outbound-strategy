# Clay MCP as a sourcing provider

Checked 2026-12-24 against Clay's docs and a live test. Re-check limits if the user's Clay plan changes.

## Cost
- People search and company search: 0 Clay credits.
- Cost Clay credits: enrichments, data points, and functions (`add-contact-data-points`, `add-company-data-points`, `run_subroutine`, `run_subroutine_direct`): work email, phone, research. Never run them without the user's approval.

## Result quota (separate from credits)
| Clay plan | Per search | Per period |
|---|---|---|
| Free | 50 | 100 per rolling 30 days |
| Trial | 50 | 10,000 for the trial |
| Flex | up to the period limit | 50,000 per 30 days |
| Launch / Growth | up to the period limit | 1,000,000 per 30 days |

- The quota is shared by the whole workspace (MCP, CLI, API). Clay's pages do not agree on every figure (the pricing page shows 2,000 for Free); plan with the lower one.
- MCP pages hold 20 results; one MCP search returns up to 100 at most.

## Default: use Clay to the maximum (user's rule)
- Treat Clay like every other source and run as many searches as possible, until the task is fully covered or Clay says the limit is reached. Do not hold back, ration, or ask first because of the quota.
- Run Clay on ALL the companies in scope, not only the ones still short of contacts, unless the user says otherwise for the task.
- When the limit is reached (now or from an earlier task), skip Clay without stopping the work and continue with the remaining sources. Mention it in one line of the report. Never upgrade the plan.
- To get more people out of the same quota: take the company domains from Cold IQ data (free) and spend Clay results on people, 10 domains per call, filtered to the titles and dates of the task.

## What works
- `search-contacts` needs company domains or LinkedIn company URLs, up to 10 per call. It cannot search people across a whole country without companies.
- It returns name, LinkedIn URL, current title and start month, so recent hires can be found and checked: `select from people where experiences.any(is_current = true and start_date >= today() - interval 3 months and job_title is_similar_to ("Marketing Director"))`.
- Add `limit 2 by clay_company_id` to save quota.
- `search-companies` filters by country, size, industry. Filters that combine companies with people or jobs (`people.exists`, `jobs.exists`, `company.*`) were refused on the Free plan: they need a paid plan. On a paid plan they allow "companies in Greece where someone started as Marketing Director in the last 3 months".

## Data handling
- Record `Clay` as the source of each row, and put `Clay` in the table or sheet name when it built the list.
- The usual checks still apply: employment check, right company, Greek company, deduplication by LinkedIn URL.
