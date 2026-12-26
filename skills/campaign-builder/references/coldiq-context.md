# ColdIQ context for campaign-builder

Curated from the ColdIQ GTM skills (cold-email, first-touch, follow-up, subject-lines, atl/btl-messaging, personalization, copywriting principles, e-commerce playbook).

**Status: context only.** It never changes campaign-builder's steps or rules. campaign-builder's rules always win: 3 emails; delays 3 and 4 days; emails 2 and 3 with an empty subject in the same thread; the user's copy kept exactly (meaning, claims, numbers); stable claims outside spintax; no merge field inside spintax; one CTA ending in a question; no em dash; no tracking. Where ColdIQ says otherwise (a new subject or fresh thread for email 3, ~17 days to email 3, a 4th email, open tracking), ignore ColdIQ.

Use this file when the user asks for copy drafts or for feedback on their copy, and to judge spintax options. Drafts are shown to the user and need approval before campaign-builder treats them as the copy.

## Building blocks of an email

1. **Observation (opener):** something true and specific about the company that ties to the problem solved: a trigger (hiring, new product, new store, new C-level, more ad spend) or something recent (a post, a launch, a campaign).
2. **Value proposition:** an outcome, not a service. One of make money, save money, save time, stated specifically.
3. **Social proof:** one sentence with a number, a named recognizable client, a timeframe. Plausible beats grandiose.
4. **CTA:** soft usually beats hard ("Worth exploring?" over "Book a 30-min call"). Always a question. Avoid vague "let me know".
5. Optional P.S.: a second proof point or "is someone else the right person for this?".

Defaults: under 100 words (60-90 ideal), more about them than about the sender, benefits over features, no bullets, plain text, cut every word that does not earn its place, no generic compliments.

## Seniority calibration (fits the user's seniority rule)

- **C-Suite / Founder / Owner (ATL):** 2-3 sentences. Outcome and business impact (revenue, growth, brand position). No operational detail, or the email gets delegated down.
- **Head / Manager of Marketing, Brand, Social (BTL):** 3-4 sentences. Daily pain and concrete gains (time, output, results that make them look good to their boss). Abstract ROI talk does not land.
- When a campaign mixes both, consider separate copy per seniority (still 3 emails each).

## Across the 3 emails

- **Email 1:** observation + value + proof + soft question.
- **Email 2 (add context):** shorter than email 1, a different value angle, what was cut from email 1, a new CTA style.
- **Email 3 (lower the friction):** a smaller ask: a resource, a free piece of work, or "who should I be talking to about this?". No guilt trips or begging.
- Rotate the value angle; never repeat the same one. Add the "so what" to every benefit.

## Subject (email 1 only, per campaign-builder)

2-4 words, lowercase, reads like an internal email, relevant to the body, no spam words ("free", "guarantee"), no exclamation marks or caps. Good spintax pairs contrast styles (e.g. a specific topic vs a two-word formula).

## E-commerce / consumer brands

- Brand founders and marketing heads get many agency pitches and distrust hype ("2x ROAS", "free audit").
- What breaks through: a low-risk, high-value, easy-yes offer that does the work upfront. Examples for a content offer: a free TikTok or Reel concept storyboard, a UGC script, an ad creative example, a hook set for their next campaign.
- Messaging: short (15-30 words works for e-com founders), the offer over the agency, case studies only when the client brand is well known, casual and value-first tone, one-line paragraphs.
- Patterns: "{{firstName}}, interested in [free work] for {{companyName}}? We recently helped [client] with [project] achieve [result]. Thoughts?" and "created [lead magnet] showing how we got [result] for [client]. Want me to send it?" (adapt to Greek, campaign-builder's spintax and merge-field rules).

## Personalization

- Value of data, high to low: what they wrote or posted, what they engaged with, how they describe themselves (headline), personal details, career background, company-level news.
- Strong hook = a direct reference to their content; lite hook = the theme only. At scale, a lite company-level hook is the safe default.
- Use AI or data for one part of the email, not the whole email; keep the rest static so it can be tested.
- Without personal data, fall back to relevance by persona, segment, industry, market or tech stack.

## Tests and benchmarks

- Test two contrasting variants at a time, at least ~100 sends each, judged on reply rate, not only opens.
- Detailed benchmarks: `email-metrics-benchmarks` skill.

More depth (knowledge only): `cold-email` skill and its resources (copywriting-frameworks, copywriting-principles, copywriting-ecom-playbook, coldiq-playbook), `email-writing-frameworks`, `josh-braun-copywriting`, `cold-email-templates-34`.
