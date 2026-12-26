# Signal campaigns: company gate, then lead priority score

For campaigns that start from a signal about a person or company (new hires, hiring, job change, funding, events). A signal says WHEN to write, not WHETHER the company fits.

## Step 1. Gate (the only thing that rejects on fit)
**Question: can this company benefit from the services being sold?**
- State the offer in one line first (what is sold, to whom). If it is not clear from the task, ask.
- Run it right after the signal list is built, BEFORE contact checks, email finding or any other per-person spend.
- Read the website first, then score with Cold IQ Scoring, threshold 50. Below 50: move to the rejection sheet with the score as reason.
- The company does not have to be 100% B2C. When the offer is consumer-facing, a tendency toward a consumer audience is wanted and is scored in step 2.
- Do not reject for the person's role, missing ads, no job ad or (content offers) good existing video. Those are bonuses.
- The campaign's own exclusions (competitors, internal promotions) still apply. Agencies follow the rule below.

### Agencies (the user's rule)
Agencies may be included in signal campaigns, on one condition: **we have never emailed that agency in any Instantly campaign.**
- This check is per company, unlike the person-level 3-month check, which also applies. Search Instantly (`POST /instantly/leads/list`, `search`) by agency name (Greek and Latin) and by domain. Any earlier send, or a colleague queued in a live campaign, means out. No 3-month expiry.
- Agencies the sender already works with stay out too.
- Skip the consumer-fit score for agencies: the fit question is whether the agency provides or needs the service for its own clients. Leave out one- or two-person agencies, freelancers and agencies outside the target country.
- Keep agencies in their own sheet and their own campaign with their own copy (external partner for some of the agency's clients). Never send them the brand copy.

## Step 2. Lead priority score (0-100, ranks, never rejects)
The weights are a starting proposal, written for content, social and marketing services; change them when the user says so or when replies show otherwise. For another offer, propose matching rows for role, video and hiring, and confirm them with the user.

| Bonus | Points |
|---|---|
| Consumer audience | mainly consumers 15, mixed 8, none 0 |
| Person's role | content, social, brand, marketing, creative 20; CEO, GM, country or brand head 12; commercial 5 |
| Active Meta ads | 15 |
| Video | weak or sparse 15 (under 4 reels in 60 days, or median under 1,000 views); regular 10 (they value video); no data 0 |
| Hiring for content, social or marketing, last 90 days | 15 |
| New product, opening or campaign, last 90 days | 10 |
| Time since the hire, on the planned send date | up to about 5 weeks 10, 5-10 weeks 7, over 10 weeks 4 |

**Tiers:** A 60+, B 45-59, C under 45.
- A: written first, 3 custom ideas, and first in line for paid personal-email search.
- B: next. C: last, or left out if the user wants a smaller campaign. Ask before dropping C.

## Where to look (cheapest first; re-check prices)
- Job ads: `find_signals` hiring by domain, `still_open: false`, up to 100 results a call, so use groups of about 20 domains. Free. An ad for the very role the person just filled does not count.
- Meta ads: Scrappa `/scrappa/facebook-ad-library/search` with `query`, `country: GR`, `active_status: ACTIVE`. About 0.06 per brand. Keyword search returns other advertisers too: count only the brand's own page.
- Instagram handle: Serper `site:instagram.com <brand>`, about 0.21. Check that it is the Greek brand's account.
- Reels: ScrapeCreators `/scrapecreators/instagram/user/reels` with `handle`, `trim: true`, about 0.4. Gives dates, views and captions (new products). Collaboration posts carry the partner's handle.
- Responses are large: save them to a table with `save_result_rows` and a small mapping.
- Total about 0.5 credits per company. Run it only for companies that passed step 1.

## Rules
- "Not found" is not "does not have". Unknown gives 0 points and is written as not found or not checked.
- Show the user every score with its breakdown and the evidence in words. Keep total and tier as formulas so the user can change points.
- Never mention in an email that we track hires, ads or views.
