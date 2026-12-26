---
name: content-angles
description: "Content-services version of the Creative Ideas Campaign, for any company that sells content creation: how to research each lead and write 3 original content ideas for the email (products, brand, Greek seasonality, current YouTube/TikTok/Instagram content, the sender's own techniques), plus the email template. Use for creative ideas / content angles emails when the offer is content creation."
---

# Content ideas per lead

The universal framework (3 ideas in bullets, principles, templates) lives in `creative-ideas-campaign`. This skill applies it when the sender sells content creation, so the 3 ideas are **content ideas** the lead could run on its social channels. Reply in the user's language (usually Greek).

## Working rules
- Run the steps one at a time, in order. Finish and note the result of each step before starting the next; never mix steps.
- Research through the Cold IQ MCP to save tokens and credits: `fetch_page_content` with all of a lead's URLs in one batched call (site, LinkedIn company page, Instagram, TikTok, YouTube /videos), `search_web` for e-shop, upcoming events and fixtures, social handles. Read saved table data (free) before paying for lookups: social URLs are often already in the company table, names and articles in the contacts table.
- Use the outbound-strategy copywriting knowledge (`creative-ideas-campaign`, Josh Braun principles: specific, every word earns its place) to word the ideas. The user's template and rules win over ColdIQ rules (e.g. bullets are allowed here).

## Step 1. The sender's techniques
Collect how the sender makes content: formats, recurring series, tone, platforms, posting cadence, and its proof (a named client, a number, a timeframe). Take it from the user or the sender's own material. If it is missing, ask; never invent techniques or proof. Use these techniques when building the ideas.

## Step 2. Products
List what the lead sells (tickets, season tickets, merch/jerseys, memberships, academy, sponsorship packages, subscriptions, ad inventory...). Pick the **3-5 hottest right now**: current launches, upcoming fixtures or events, seasonal items.

## Step 3. Brand and philosophy
From the website (About, history) and the LinkedIn company page (About, recent posts): what they stand for, history, slogans and hashtags, nicknames, causes, partners.

## Step 4. Seasonality
From the send date, look about one month ahead using `references/greek-seasonality-calendar.md` (Greek holidays, retail moments such as Black Friday, sports moments). Cross it with the lead's own calendar (fixtures, launches, registrations).

## Step 5. Current content strategy
Quick look at YouTube, TikTok and Instagram: followers, posting activity, formats and recurring series, what performs, gaps (e.g. a platform far behind the others, long-form never cut into short-form). Write a short summary of their current strategy.

## Step 6. Ideas
Write 3 ideas, each a different angle, built from the factors above plus one of the sender's techniques. Useful angle mix:
1. Channel or format: a gap or under-used platform, or a new spin on a format that already works for them.
2. Product or event: something they sell or an upcoming fixture/launch in the next weeks.
3. Brand or season: their history/identity combined with the upcoming season or holiday.

Each idea: one line (two at most), names a concrete format, makes the payoff obvious to the reader (reach, ticket or merch sales, registrations, sponsor value), uses only verified facts (numbers, dates, names from the research).

### Originality rule
- **Never copy an idea or a post the lead has already published** and that came up in the research (same concept, same execution). Rewording it does not make it new.
- **Similar ideas are fine**, and building on the lead's own formats is encouraged: take a format they have already made (a series, a video style, a recurring post) and propose a new idea on top of it (a new topic, a new hook, a new platform or a seasonal edition).
- Before writing, check each idea against the research notes (series names, highlights, playlists, YouTube titles, LinkedIn posts). When in doubt, run one focused `search_web` (lead name + the idea's core concept). If an idea turns out to be an exact copy, change it or replace it and tell the user.
- Limit: Google does not index every Instagram/TikTok post, so the check is best-effort.

## Step 7. Email
`[PROOF LINE]` is one real result of the sender, set once per campaign and identical for every lead. All other text is static except `{{firstName}}` (Greek vocative), `{{companyArticle}}` (normalized company name with article, e.g. την ΕΟΚ, τον Ολυμπιακό, τη Super League, το Sportal) and the 3 ideas. Take first names and company forms from the contacts table. Never change the rest of the text.

```
Καλησπέρα {{firstName}},

[PROOF LINE]

Έκανα μία ανάλυση για {{companyArticle}} και το content σας και σκέφτηκα 3 ιδέες που μπορείτε να εφαρμόσετε:

- {{idea1}}
- {{idea2}}
- {{idea3}}

Εάν μπορούσαμε να σας βοηθήσουμε να τις εφαρμόσετε, θα σας ήταν χρήσιμο αυτό;
```
Show the user the facts behind each idea with the draft. Final campaign, spintax and upload go through `campaign-builder` (ideas become merge fields outside spintax).

## Cost (measured Nov 2026)
Research ~1.0-1.3 credits per lead + idea checks ~0.25, so ~1.5 credits per lead, ~150-170 credits per 100 leads (about $2.1-2.4 at $0.0143 per credit). Excludes contact and email finding. If run as an AI column in a Cold IQ table, preview the cost first.
