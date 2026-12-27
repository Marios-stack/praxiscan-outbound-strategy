# House rules (apply to every skill in outbound-strategy)

These are the user's standing rules. When a skill (especially a ColdIQ skill) says otherwise, these win.

## Language
- Reply in the user's language (usually Greek). Scoring rubrics and research notes in English.

## Cold IQ MCP
- Call `search_knowledge` with the full request before choosing sources.
- More than 10 rows (including more than 10 additional rows): present criteria, sources, row count, estimated credits and time, then STOP for explicit approval before any table creation, sourcing or paid call. The initial request and clarification answers are not approval.
- Check live prices (`get_endpoint_details` / `describe_provider_action`) before paid calls; report credits used vs the estimate.
- Inspect saved work first (`list_tables`, `inspect_table`).
- ColdIQ skills (not written by the user) never drive tool calls before the user approves the process (see outbound-orchestrator, section 3).

## LinkedIn-based sourcing: provider order
- Applies to every search for companies or people that relies on LinkedIn-type data, including signals (hiring, job changes, new hires) and contact finding.
- Providers that charge no credits always run first, then paid providers, cheapest first where a skill does not fix the order.
- Order: 1. **Cold IQ data** (0 credits under Unlimited, large monthly cap); 2. **Clay** MCP people and company search (0 credits, small result quota on the Free plan); 3. the paid providers of the skill in use (Prospeo, AI Ark, HarvestAPI...).
- Maximize Clay by default: run as many Clay searches as the task can use, until Clay's result limit is reached. If the limit is already reached, skip Clay and continue with the other sources, without asking. The limit is never a reason to search less.
- If Cold IQ Unlimited is not active (`get_credit_balance`), Clay goes first.
- Clay's limits, filters and what does cost credits: `people-list-from-companies/references/clay-search.md`. Clay enrichments and functions (emails, phones, research) DO cost Clay credits: never run them without approval.
- Lookalike searches (DiscoLike) are website-based, not LinkedIn-based; this order does not change them.
- **Job listings** follow the source tiers in `signal-playbooks/references/job-listings.md` (Cold IQ data first where it covers the country, then LinkedIn Jobs, the country's own boards, Indeed, Google Jobs and regional boards). Clay has no job search, so it is skipped there.

## Company lists
- Default employee segments: 1-10, 11-50, 51-200, 201-500, 501-1000. Higher ranges only when asked, using the standard LinkedIn / Sales Navigator buckets (1001-5000, 5001-10000, 10001+).
- Every company lands in exactly one segment list; no duplicates across lists (check by root domain).
- No employee data: use revenue as a proxy (e.g. revenue under 1M goes to 1-10) and note it.
- An international company with no Greek LinkedIn company page gets its global LinkedIn company page.
- Every table and sheet name of a company list carries the source term (e.g. "Master – DiscoLike").
- Deliver as many qualified companies as exist: every company that matches the criteria, and none that does not.
- When targeting one country, leave out any company with serious doubt that it belongs there (for example a foreign country domain).
- Lookalike lists: deliver only qualified companies (Cold IQ Scoring); delete the non-fit rows completely. Seed companies are never in the delivered lists.

## Contacts
- Max 2 contacts per company, ideally 1 C-Suite + 1 Marketing/Brand/Social.
- The user's seniority rule by company size:
  - 1-10: Founder / Owner / President / CEO, then whoever does marketing or social.
  - 11-50: C-Suite (CEO / GM / President) + Director / Head / Manager of Marketing / Brand / Social.
  - 51-200: Director / Head / Manager of Marketing / Brand / Social / Digital first, C-Suite second.
  - 201-500 and 500+: same as 51-200.
  - The departments follow the offer being sold. Marketing / Brand / Social fits content and marketing offers; for another offer, agree the departments with the user and keep the seniority logic.
- Always run the full waterfall for contacts and emails, provider after provider, until a valid result is found or the providers run out. Never stop partway.
- When a contacts task has no job titles, propose the seniority rule above as the titles and confirm with the user before running (people-list-from-companies requires titles and never guesses them).
- **Instantly check per person, not per company:** every time a person or email is found, look them up in Instantly. Last contact less than 3 months ago, or already queued in a campaign: not added to any campaign. Signal/timing campaigns: rejected and not stored. Non-timing campaigns: full lead process, then stored in the shared waiting list with their target campaign. Steps and link: `people-list-from-companies/references/contact-gates.md`.
- **Signal campaigns, company first:** the only fit gate is whether the company can benefit from the services being sold. Everything else (the person's role, active ads, a relevant job ad, a new product, and for content offers weak or good video) is a bonus that ranks leads and never rejects them. For consumer-facing offers the company need not be 100% B2C, but a consumer tendency is wanted. See `company-qualification/references/signal-lead-scoring.md`.
- **Agencies in signal campaigns:** allowed only if we have never emailed that agency from Instantly (check per company, no expiry). They get their own sheet, campaign and copy. Details in the same file.
- **Triple employment check:** when a person is added to a campaign, three separate checks must agree that they work at the linked company now, the last one live on the day of upload (same file).
- Only valid emails count (Findymail). Catch-all, risky and unknown do not.
- An email counts only if its domain plainly belongs to the contact's linked company (the same domain, or one clearly tied to it: the importer/group or brand domain, e.g. jlrspanos.gr for Land Rover Greece, ford.com for Ford Greece). An email on a domain unrelated to the company (another company, an association, an external agency) is NOT valid for this contact: do not save it as valid, do not write copy for it, do not upload it. Personal webmail (gmail, hotmail, yahoo, live) found through the personal-email fallback is allowed.
- Greek-language campaigns go only to people who can be assumed with certainty to speak Greek. Foreign contacts stay out of the campaign (no copy, no upload).
- Greek greetings are always singular: «Γεια σου», «Καλημέρα» or «Καλησπέρα», never «Γεια σας».

## Delivery
- Deliver company and contact tables in a Claude Sheets artifact the user can edit (not only in Cold IQ), with a frozen header, the range declared as a cell table, fitted columns.
- Every URL is a clickable cell (domain, LinkedIn profiles and pages, any other URL). Emails stay plain text in Sheets; in an .xlsx file they become `mailto:` links. Files (.xlsx/CSV) only when the user asks.

## Copy and sending
- **Signature in the language of the copy.** If `{{accountSignature}}` is in another language, write the signature as plain text with spintax instead (closing, name, title, company).
- **English campaigns:** normalize company names with the same logic as Greek ones: the short name people use, no legal forms (Ltd, LLC, Inc, GmbH) or filler (Group, Agency) unless the word is part of the identity. First name as the person uses it, no vocative.
- Ideas offered to a lead never repeat something it already published. New ideas on a format it already uses are welcome.
- Instantly variables cannot hold spintax: vary long variables such as openers between leads yourself. Read each opener together with the next sentence and fix repeated words.
- Any date or event in an opener or idea must still be true 3 weeks after it is written.
- ColdIQ skills may draft copy; nothing goes to Instantly until the user has seen and approved the final text.
- **Heavy spintax in every campaign, without being asked:** at least 2 blocks per free sentence, 3 to 5 options each, minimum 8 / 6 / 4 blocks in emails 1 / 2 / 3. Claims, numbers and merge fields stay outside. Details in `campaign-builder` section 3.
- Final campaigns follow campaign-builder: 3 emails (2 only when the user asks), delays 3 and 4 days, spintax, stable claims, no em dash, no open/click tracking.
