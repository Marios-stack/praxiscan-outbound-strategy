---
name: signal-playbooks
description: "Tested, end-to-end playbooks for signal-based outbound campaigns: job listings (source waterfall from LinkedIn to national job boards to Indeed), new hires, former champions (ex-employees of clients), engagement on clients' LinkedIn content, and evidence of activity in a market. Also covers running a signal as a scheduled task, partner/white-label outreach to agencies and re-engagement of positive replies. Use when the user wants to build, run or automate a campaign that starts from a signal, or asks where to find job listings."
---

# Signal playbooks

How to run each signal from discovery to upload, for any client. The ColdIQ signal skills (`signal-sourcer` and its sub-skills) explain why signals work; this skill says how the user runs them, and wins on any conflict.

## Settle per client first

Never carry these over from another client:
- **Offer:** what the client sells, in one sentence. It decides which roles, companies and evidence count.
- **Market:** country or region, language of the copy, and what counts as real presence there.
- **Buyer:** departments and titles that decide on this offer.
- **Exclusions:** competitors, current clients and partners, segments the client does not want.
- **Proof:** approved case-study sentences. Never invent or change a number or a client name.
- **Emails:** work only, or personal fallback allowed. For signals the default is work only.

## Pick the playbook

| Signal | Read |
|---|---|
| Companies advertising a relevant job | `references/job-listings.md` |
| Decision makers who recently joined a company | `references/new-hires.md` |
| People who used to work at a client and moved | `references/former-champions.md` |
| People engaging with clients' LinkedIn content | `references/client-engagement.md` |
| Companies proven to be active in a market | `references/market-evidence.md` |
| Any of the above on a schedule | `references/automation.md` |
| Agencies as partners; people who once replied positively | `references/partners-and-reengagement.md` |

## Common order

1. Find the signal, free sources first.
2. Dedupe against everything already evaluated, including rejected rows.
3. Company gate: can this company benefit from the client's offer? Nothing else rejects on fit. Bonuses only rank (`company-qualification/references/signal-lead-scoring.md`).
4. Contacts, by the seniority rule for the company's size, max 2 per company.
5. Person gates: recent-contact check and triple employment check (`people-list-from-companies/references/contact-gates.md`).
6. Email: full waterfall, then verification. Only "valid" counts.
7. Normalization and copy variables.
8. Upload to that signal's own campaign. Record every rejected row with its reason, so it is never evaluated twice.

Do the cheap checks before the expensive ones: nobody costs email credits before passing steps 3 to 5.

A signal is a timing campaign: people blocked by the 3-month rule are dropped, not stored.
