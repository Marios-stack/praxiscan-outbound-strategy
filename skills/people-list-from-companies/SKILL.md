---
name: "people-list-from-companies"
description: "Find contacts at a list of company domains with the Cold IQ MCP: choose sources, run the contact waterfall, find and verify emails, then normalize company names and Greek vocative first names."
---

# People list from companies

Master workflow for turning a list of companies (domains) into a list of verified contacts, using the Cold IQ MCP. It runs after company qualification. Uploading to a sending tool (Instantly etc.) is NOT part of this skill.

Reply to the user in the language they write in (usually Greek).

## 0. Before anything

- **Job titles are required.** The titles/departments to search come from a previous step or the prompt. If they are missing, STOP and ask. Never guess titles.
- **Priorities** (also from the prompt or previous step): the ranking of departments and seniorities to choose among candidates. If titles are given without a ranking, ask whether order matters.
- **Cap: max 2 contacts per company**, ideally with different titles/departments. A company is done once it has 2 contacts.
- **Cold IQ rules apply**: call `search_knowledge` with the full request first; for more than 10 rows, present criteria, sources, row count, estimated credits and time, then STOP for explicit approval before paid calls. Every provider row goes into the table; nothing is deleted or hidden. Problems are annotated in a note column, not removed.
- Inspect saved work first (`list_tables`, `inspect_table`): the companies may already be in a table.


Context (does not change these steps): `references/coldiq-context.md` has title variants for searches, a tie-break between candidates, and a data-quality checklist.

## 1. Input and tables

- Companies can be in a separate table or in the same table where contacts will go. Read the domain column, plus company name, LinkedIn URL and headcount columns if present.
- Contacts go in a **new contacts table** (not the companies table), one row per person, with at least: Company, Company Domain, Full Name, Job Title, LinkedIn URL, Contact rank, Email, Email type (work/personal), Email status, Email source, Contact note.
- Deliver the contacts in a Claude Sheets artifact the user can edit: a "Contacts – <source>" sheet, added to the same Sheet as the company list when there is one. Freeze the header, declare the range as a cell table, fit the columns.
- **Every URL is a clickable cell, not plain text:** the person's LinkedIn URL and the Company Domain as markdown link cells (`{"markdown": "[LinkedIn](<url>)"}`, `{"markdown": "[domain.gr](https://domain.gr)"}`). A Sheet accepts only http(s) and refuses `mailto:`, so the Email column stays plain text.
- Deliver a CSV or .xlsx file only when the user asks for a file; then contacts go in their own file, separate from the companies list, with real cell hyperlinks (emails as `mailto:`).

## 2. Route each row by its LinkedIn company page

Go straight to the waterfalls below. Do NOT start with a pass on the source that built the company list (e.g. DiscoLike for a DiscoLike-built list), even when the table name says which source it was.

Routing is per row, not per list. One question decides it: does this company have a LinkedIn company page?
- **Yes** → **Route A**: the LinkedIn Source Waterfall (section 3).
- **No** → run `enrich_company` on the domain first (free under Unlimited). If it returns a LinkedIn company page, write it into the row: the row now has a LinkedIn page and follows **Route A**. If no LinkedIn page can be found → **Route B**: the web route (section 3B).
- Neither a LinkedIn page nor a domain: there is nothing to search on. Note it and leave the company without contacts.

Record the route per contact in a **Route** column (A or B), so the report and any later re-run can tell them apart.

## 3. LinkedIn Source Waterfall (contacts)

Run the providers in this exact order. Each next provider runs only for companies that still have fewer than 2 suitable contacts (exception: Clay runs on all companies in scope).

1. **Cold IQ people data** (ColdIQ's own database, e.g. `find_people` / `plan_list` + `run_list`).
2. **Clay** (Clay MCP, `mcp__Clay__search-contacts`), free of credits. Run it on every company in scope, as many searches as possible, until its result limit is reached; then skip it and go on. Follow `references/clay-search.md`.
3. **Prospeo**.
4. **AI Ark** (slug `ai-ark`).
5. **HarvestAPI** (LinkedIn / Sales Navigator search).
   - **Leads Factory** is the backup for HarvestAPI ONLY: use it only if HarvestAPI fails (errors, timeouts, refuses). Never as an extra step after a working HarvestAPI.

Notes:
- Search by company domain and/or LinkedIn company URL plus the given titles. In `find_people`, never mix domains and LinkedIn URLs in one call.
- Find the provider through its dedicated tool or `search_endpoints` + `get_endpoint_details`, and check the price before running.
- If a provider needs the user's own API key or is not connected, report it and move to the next one. Don't stop the whole waterfall.
- From the candidates, select up to 2 per company using the given priorities. Keep the others as alternates in the table.

## 3B. Route B — no LinkedIn company page (web route, cheapest first)

Finding people without a LinkedIn company page costs credits AND context tokens. Run the steps in this order and stop for a company as soon as it has 2 suitable, confirmed contacts.

1. **Cold IQ people data by domain** — `find_people` with `company_domains` (max 50 domains per call). Free under Unlimited, so always run it first, for all Route B companies in one batch. For companies still under 2 contacts, try **Clay** by domain next (free of credits, see `references/clay-search.md`), before the paid steps below.
2. **Serper (Google SERP)** — `call_endpoint`, api `serper`, path `/serper/search`, POST. About 0.063 credits per call and a compact JSON response (title, link, snippet), so it is the cheapest in credits and in tokens. At most two queries per company:
   - `site:linkedin.com/in "<company>" ("<title 1>" OR "<title 2>" OR ...)` — a LinkedIn profile snippet normally reads "Name - Title - Company".
   - `"<company>" ("<title 1>" OR "<title 2>") -site:linkedin.com` — team pages, press, interviews.
   Add the city or country to the query for a local list, and set the geo parameter the endpoint offers (`gl`).
3. **Read ONE page with Jina** — for companies whose own site is likely to name people (mostly 1-10 and 11-50), fetch the team / about / contact page with `call_endpoint`, api `jina`, path `/jina/reader` (about 0.0000105 credits per token, well under a credit for a page). One page per company, the one most likely to hold names, never a crawl.
4. **Exa, last and capped** — only for a company still under 2 contacts with a promising but unconfirmed name. 1.05 credits per call and the heaviest in tokens, so: `type: "fast"`, `numResults: 5`, `category: "people"` when searching people, and `contents: { highlights: true }` or `text: { maxCharacters: 500, verbosity: "compact" }` — never full page text. Agree a cap with the user (e.g. at most N Exa calls) and stop at it.

Notes:
- Do NOT use the managed `/web/search` verb on "auto": its waterfall can land on Exa. Call the provider directly, or pass `provider: ["serper", "jina"]` together with `max_credits`.
- Re-check prices at run time (`get_endpoint_details`); they change, and the order above follows price, not habit.
- Steps 1-3 cost roughly 0.1-0.2 credits per company. Exa first would cost about 1 credit per company and many times the tokens, which is why it never runs first.

### 3B-confirm. 100% accuracy rule for web-found contacts

A contact found through steps 2-4 (Serper, Jina, Exa) goes into the selected contacts ONLY when it is certain that the person works at THIS company NOW with THIS title. All of these must hold:
- **Same source, all three facts:** one source shows the person's name, the title and the company together (a LinkedIn profile headline or current-experience snippet, the company's own team page, or an article). Never combine a name from one place with a title from another.
- **Current, not past:** on LinkedIn the title must be the current role (headline or the experience entry without an end date), not a past position. An article must be recent (as a rule, from the last 12 months) and must not be contradicted by a newer source.
- **Right company:** same brand and domain, not a namesake, a former parent, a distributor or a similarly named business.
- **Exact title:** the title must contain the required department keyword and seniority as given. A role that is close but not the same does not count.
- **When one source leaves any doubt**, check it against a second, independent source (e.g. the LinkedIn snippet against the company's team page, or the reverse). If the second source does not confirm it, or contradicts it, the person stays out.
- **Any remaining doubt means OUT.** Keep the person as an unselected alternate with Contact note = "unconfirmed" and the reason. Never run email finding for an unconfirmed person. A missing contact is better than a wrong one.
- Record in Contact note where each Route B contact was confirmed (e.g. "LinkedIn current headline + team page").

## 4. Instantly check and employment check (before any email spend)

Read `references/contact-gates.md` first; both gates there are mandatory.

**Instantly check:** look up every selected person in Instantly. Contacted less than 3 months ago, or already queued: do not add to the campaign. For a signal/timing campaign, drop them and take the next alternate. For a non-timing campaign, continue the full process for them (sections 5 and 6) and store them in the shared waiting list with the target campaign.

**Employment check:** collect the first two of the three required confirmations here; the third (live LinkedIn profile) is done on the day of upload.


For each selected contact, confirm they still work at the company and that it is the right company (same domain/brand, not a namesake). Use the current company/role data the sourcing provider returned; if unclear, check the LinkedIn profile with the cheapest suitable enrichment.
- Left the company, or wrong company: note it in Contact note, do NOT run email finding for them, and pick the next alternate for that company if one exists.
- Route B contacts from web search must already have passed the 100% accuracy rule (section 3B-confirm). Do not relax it here.
- If the user set a location or nationality requirement, check it too (profile location, the name itself, the language of the source) before spending on an email.

## 5. Email waterfall

For each confirmed contact:

1. **Work email:** the Cold IQ email waterfall (email/find, e.g. `find_email` or the Email preset column) with full name, company domain and LinkedIn URL. If it returns nothing valid, go on provider by provider, until one gives a valid email: Findymail (by name, then by LinkedIn profile), LeadMagic, Lima Data, Icypeas, AI Ark, Prospeo; FullEnrich last, only for the best leads. Re-check prices and run providers that charge only on success first.
2. **Verify every email found with Findymail**, work or personal.
   - Only **valid** counts. Catch-all, risky, unknown or invalid do NOT count: treat as not found and continue.
   - If Findymail times out, retry once later in the run. Still no answer means not valid; note it.
3. **Personal email fallback**, only if there is no valid work email:
   - Use ALL Cold IQ providers that find personal emails, one after another, **cheapest first**. Check the current price of each (`describe_provider_action` / endpoint details) at run time and sort by credits (e.g. Linkup, LeadMagic, Lima Data; re-check, prices change).
   - Verify each result with Findymail.
4. **Check the found email in Instantly** (`references/contact-gates.md`, Gate 1), including emails sent to leads that were later deleted. Same rule as section 4.
5. **Stop at the first valid email.** A valid work email means no personal provider runs for that contact. A valid personal email from one provider means no further providers.
6. An address at a previous employer is wrong, even if valid. Reject any email whose domain is unrelated to the contact's company (another company, an association, an external agency): it is not a valid email for this contact, even if Findymail says valid. Personal webmail from the personal fallback is allowed. Greek campaigns: foreign contacts (not certain to speak Greek) are not selected.
7. Write the final valid email to ONE **Email** column whether it is work or personal; record Email type, Email status and Email source alongside.
8. Estimate total cost in the plan, including Findymail (about 3.5 credits per check) and the personal providers, and report the real spend at the end.

## 6. Normalization (only contacts with a valid email)

Run this only after all emails are done, and only for contacts with a valid email.

### 6a. Company name: two columns

**Company (normalized)**: the short, natural name people use.
- Remove legal forms, acronyms and industry words that are not part of the brand (S.A., Α.Ε., Group, Greece, Food Service, Hellas...).
- Keep words that are part of the identity: if removing a word makes it sound like another company, keep it (Fresh Patisserie, not Fresh). Keep partial words and brand fragments in their original script without translating them (Κωνσταντόπουλος Olymp).
- Fix capitalization, spacing and special characters; keep brand apostrophes (Domino's, Mailo's, L'Artigiano) and brand capitals (KFC).
- Greek-based names in Greek (Γρηγόρης, Γιώτης, Ροδούλα). If the name contains a Greek word, consider translating the rest too (Loulis Mills -> Μύλοι Λούλη; Olympic Brewery -> Ολυμπιακή Ζυθοποιία). Foreign brands in Latin script (Starbucks, Humana). Use the popular name for brands (Domino's, not Anatron).

**Company (with article)**: the normalized name with the article in the accusative, ready for "για ...".
- Feminine: την, or τη before consonants other than κ, π, τ, ξ, ψ, γκ, μπ, ντ (τη Ροδούλα, τη Βιολάντα, τη Zanae, την Ωμέγα, την Humana).
- Neuter: το (το Mailo's). Masculine from surnames: τον + accusative (τον Γρηγόρη, τον Κωνσταντόπουλο Olymp, τον Μέγα Γύρο).
- Plural names and chains: τα / τους (τα Νερά Κρήτης, τα KFC, τα Starbucks, τους Μύλους Λούλη).
- Flag doubtful cases to the user rather than guess silently.

### 6b. First name: Greek vocative

Column **First name (vocative)**: the first name split from Full Name, in Greek, in the vocative, as you would address the person.
- **Everyday form, not formal or religious:** Γεώργιος -> Γιώργο, Βασίλειος -> Βασίλη, Αντώνιος -> Αντώνη, Ευάγγελος -> Βαγγέλη, Δημήτριος -> Δημήτρη.
- **No diminutives that the person did not use:** Κωνσταντίνος stays Κωνσταντίνε, not Κώστα. If they wrote it themselves (Kostas, Sissy, Peggy, Poppy), use it in Greek (Κώστα, Σίσσυ, Πέγκυ, Πόπη).
- **Correct vocative grammar:** -ος -> -ο for most names (Χρήστο, Νίκο, Παύλο); -ε for names stressed on the third-to-last syllable (Γεράσιμε, Βάιε); -ης -> -η (Βασίλη, Ορέστη); -ας -> -α (Κώστα, Θωμά); Βύρων stays Βύρων. Feminine names usually unchanged (Μαρία, Δήμητρα).
- **Correct spelling and accent always** (Αγγελική even if written Ageliki; Μαίρη, Εύη, Φαίη).
- Non-Greek names stay in Latin script (Tara).
- If the first name is ambiguous or the order looks reversed (Baliousi Maria), work out the real first name and flag uncertain ones.

## 7. Report

- Update the Cold IQ table and the Sheet (with clickable links), then point the user to the Sheet.
- Report: companies with 0, 1 and 2 contacts; how many went Route A vs Route B, and how many got a LinkedIn page from `enrich_company` and moved to Route A; providers that ran, failed or were skipped (and why), with the Exa calls used against the agreed cap; Route B contacts confirmed vs left out as unconfirmed; emails by type and status; contacts noted as left or wrong company; contacts blocked by the 3-month Instantly rule and whether they went to the waiting list; employment confirmations per contact; total credits spent vs the estimate.
- Offer next steps for the gaps (other providers, alternates), but don't spend without approval.