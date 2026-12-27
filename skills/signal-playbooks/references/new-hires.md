# New hires signal

People who recently joined a company in a role that decides on the client's area. New leaders review suppliers and want early results.

## Who counts
- Joined within the agreed window (used so far: 80 days). Read the start date; do not trust a "recently changed jobs" flag alone.
- **New to the company.** An internal promotion is a different signal.
- Decision makers by the seniority rule for the company's size. Above 200 employees, director or head and up first.
- Out: interns, assistants, HR, finance, IT, freelancers with parallel jobs, founders of their own new company.
- A chief commercial officer counts only when the company has no leader for the relevant department.

## Sources, free first
1. **Cold IQ data:** `find_people` by country and titles, `coldiq_data_only: true`. It cannot filter by tenure: filter start dates in code.
2. **Companies from the job listings signal** whose ad is 15 to 120 days old: who got the job?
3. **Clay** `search-contacts` on those companies: `experiences.any(is_current = true and start_date >= today() - interval 3 months and job_title is_similar_to (...))`.
4. **AI Ark** via `find_people` with `max_months_at_company`.
5. **Sales Navigator via HarvestAPI:** `/harvestapi/linkedin/lead-search` with `recentlyChangedJobs: "true"`, titles and exclusions. Keep the same `sessionId` across the pages of one search. Pages are charged even when empty: stop when a page adds nobody new.

## Fit and ranking
The company gate is the only fit filter. Responsibility for the relevant area, active ads, a related job ad, a new product and a fresher start date add points and never reject.

## Opener
- **Personalized** when there is something specific and verified (a launch, a campaign, a duty of the role): the concrete thing, then what it could become with the client's offer.
- **Default** otherwise: seeing that you are the new {title}, I assumed you are responsible for {area}, plus one very short congratulation. The area must be plausible for the title. In gendered languages check gender; if unclear, leave the person out.
- Never flatter, criticise their work, or say we track hires.

## Testing two offers
Run them as **two campaigns** with leads split equally and tiers balanced, not as variants inside one campaign: Instantly picks variants at random per step, so a lead could get offer A and then the follow-up of offer B. Two people at one company go to the same campaign.
