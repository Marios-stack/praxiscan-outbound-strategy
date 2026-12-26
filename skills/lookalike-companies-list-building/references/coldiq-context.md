# ColdIQ context for lookalike-companies-list-building

Curated from the ColdIQ GTM skills (define-icp, qualify-accounts lookalike building, list-building-tips).

**Status: context only.** It never changes this skill's steps or rules: DiscoLike via Cold IQ, Scoring with threshold 50, only qualified companies delivered, seeds never in the list, the user's segments. ColdIQ's Sales Navigator / Ocean.io / Apollo lookalike methods do not apply.

## Phrasing the "must share" checklist (step 2)

- Describe what the seeds share in three layers, so nothing important is missed: what they sell and to whom (business model), firmographics (country, size, revenue), and technographic or behavioral traits (e-shop platform, physical stores, active social or ads).
- Write `icp_text` as the buyer-facing description of the business ("Greek brands selling their own packaged snacks to consumers through supermarkets and an e-shop"), not as a list of keywords.
- Put what is excluded in negations, not in `icp_text`.

## Avoiding drift

- Over-filtering shrinks the market too much; under-filtering wastes Scoring credits on misfits. If the first page has many misfits, tighten `icp_text` or negations before raising volume; if it has very few results, loosen classic filters before loosening the must-share criteria.
- Common misfits in consumer-brand lists: agencies, distributors and wholesalers, private-label manufacturers, marketplaces, single local venues. Good candidates for `negate_icp_text`.

## Before delivery

- Flag existing clients and competitors if the user has a list of them.
- Check a do-not-contact list, if one exists.
