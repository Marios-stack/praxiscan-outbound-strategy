---
name: "company-qualification"
description: "Qualify and score a list of companies with the Cold IQ MCP: segment scan, website-first research, Scoring rubric, user overrides. Includes E-commerce/Retail brands and retailers criteria and a Food & Beverage section."
---

# Company qualification

Use this skill whenever the user gives company data (an uploaded CSV, an existing Cold IQ table, or records pulled from Cold IQ APIs) and asks to qualify, score, or filter the companies.

The user usually writes in Greek. Reply in the user's language. Write the research notes and the Scoring rubric in English, because the scorer reads English best.

**Signal campaigns** (new hires, hiring, job change, funding, events): also read `references/signal-lead-scoring.md`. This skill is the gate there, and a lead priority score follows it.

---

## 1. Take stock of the data

The data may come as a table, a CSV, or raw API records, so the field names will vary. Find which of these fields exist before planning anything:

- **Identity:** company name, domain or website, country, HQ city or address.
- **Description data:** company description, keywords, industry.
- **Social profile URLs:** LinkedIn, Instagram, Facebook, YouTube, TikTok, X.
- **Technologies:** the tech stack, if provided.
- **Size and footprint:** number of locations, employee count, web traffic.

Work only with the fields that are actually there. Do not assume a column exists. When the data has no table yet, map each record's fields to these roles yourself.

## 2. Quick segment scan, before any research

Scan the whole list quickly. Read the company names, descriptions, keywords and industries, and decide which company segment each company belongs to. The segment decides which qualification criteria you use.

- **Segments defined so far:**
  - **E-commerce/Retail brands and retailers** (section 5).
  - **Food & Beverage**, which is a sub-section of that segment (section 6).
- **Company fits a defined segment:** use that segment's criteria.
- **Company fits no defined segment:** tell the user. Ask for that segment's criteria, or ask whether the closest segment should apply. Do not invent criteria.
- **List contains several segments:** say so in the plan and score each group with its own criteria.


Context (does not change these steps): `references/coldiq-context.md` has ColdIQ guidance for drafting criteria the user asked for, and optional extra signals to propose.

## 3. Research each company (website first)

Write one research note per company, in its own column (for example "Website research"). The note says:

- what the company sells;
- to whom: the end consumer, businesses, or both;
- whether there is a brand behind the product;
- what the main activity is and how significant the branded or retail part is;
- locations or chain size, when that is relevant.

Keep it to 1–3 factual sentences.

**Order of sources:**

1. **The company website (always first).** It usually gives everything needed.
   - `fetch_page_content` is often unavailable. Use `call_endpoint` with Exa `/exa/contents` and a summary query (no `livecrawl` parameter), or Jina `/jina/reader` with exactly one URL.
   - Retry once on 502 or 504 errors.
2. **One social profile, only if the website fails.** This covers a site that is blocked (e.g. Cloudflare), parked, empty, or shows only a cookie or privacy page.
   - Use the first available social URL. If a LinkedIn URL exists, take it first. Otherwise take whichever is present (Instagram, Facebook, YouTube, TikTok…).
   - If that profile gives the needed information, stop there. Do not check the other social URLs.
   - Company enrichment tools (e.g. `enrich_company_bulk`) can return profile data cheaply.
3. **The provided description, keywords and industry.** Always weigh these as well, not only when the website and social profile fail.

**Checks on every note:**

- Make sure the data is about the right company. Ignore results that clearly describe an unrelated entity, e.g. a foreign company with the same name.
- Record in the note when the site could not be read and which source was used instead.

**Technologies:** if the data includes the company's technologies, look for e-shop platforms. Examples: Shopify, WooCommerce, Magento/Adobe Commerce, OpenCart, PrestaShop, BigCommerce, Shopware, Salesforce Commerce Cloud, Wix Stores, Squarespace Commerce, Ecwid, CS-Cart. An e-shop platform is a **supporting signal only**. It never qualifies a company on its own. Combine it with everything else.

## 4. Cold IQ MCP workflow and rules

1. **Search first.** Call `search_knowledge` with the full request. Load the Cold IQ **qualify-and-score** skill (`load_skill`) and follow it.
2. **Plan, then wait.** For more than 10 rows, present:
   - the criteria (as a detailed prompt);
   - the sources;
   - the row count;
   - the estimated credits and time.

   Then **STOP and wait for explicit approval**. The original request and clarification answers do not count as approval.
3. **Build the table.**
   - Create one Cold IQ table and save **every** row. Never delete or hide a row, including clear disqualifications.
   - Put the Domain column right next to Company.
   - Add the research columns: website research, social or fallback research, and social channels.
4. **Add the Scoring column** (`add_ai_match_column`).
   - Place it **first** (position 0) and keep the threshold at 50 unless the user says otherwise.
   - Write the rubric in three parts: **ideal**, **strong signals**, **not a match** (exclusions).
   - Every business model the user explicitly accepts goes in **ideal**, not only in the signals. Otherwise the scorer keeps scoring it low.
   - Map the evidence columns: research notes, description, keywords, industry, the fallback research, social channels, locations, country, HQ.
5. **Run Scoring yourself** with `start_table_run` (it is free).
   - Wait until the run status is `completed` before reading scores. Reads taken mid-run show stale values.
   - Use `explain_table_cell` to understand a surprising score.
6. **Never hand-edit scores.** When the user decides a company's status, record it in a **Final status** column (Qualified or Unqualified) plus a **Status note** column. The note says it was the user's decision and gives the score.
   - Final status = Scoring ≥ threshold, except where the user overrode it.
7. **Rules for changes.**
   - **Specific companies:** when the user asks to change only certain companies, change only those rows. Do not re-run Scoring and do not touch other rows.
   - **Rubric:** change it and re-score the list only when the user asks, or after proposing it and getting approval. A rubric change re-scores every row, and some may flip. Report which rows changed status.
8. **When finished:**
   - Report the counts at or above the threshold and below it.
   - Offer, but do not apply, a view filtered to qualified rows. Apply it only if the user asks.
9. **Deliver.** Give the user:
   - the table link;
   - a CSV with Scoring, Company, Domain, Final status and Status note first, followed by all original columns;
   - the results **as a table** in the reply, grouped by category, with each company's score;
   - a short list of borderline or uncertain companies for the user to decide, with the reason for each;
   - the credits used.

## 5. Segment: E-commerce/Retail brands and retailers

**Goal:** companies that sell a physical product that can be advertised to the mass public on social media, especially YouTube, Instagram and TikTok.

**Qualified:** a **significant part** of the company's business is one of these:

- selling its **own branded** physical products;
- selling **other brands' products as a retailer** (online or physical stores);
- running a **chain of stores or locations under one brand name**, known nationwide or with many locations. Franchises of international brands run by a local operator also count.

The company does not need to have an e-shop.

**The deciding factor is not B2B vs B2C.** What decides is **who the end product is made for** (end consumers) and **whether there is a brand behind it**. A producer that sells mainly through supermarkets, retailers, distributors or food service still qualifies when its product reaches consumers under its own brand.

**Unqualified:**

- **Outside the target market.** When the user names a target country, companies based elsewhere are out. Local subsidiaries of multinationals headquartered in that country count as local. Flag them.
- **Branded product too small.** Branding or retail is tiny or insignificant compared with the main activity: processing, manufacturing for others, service (e.g. restaurants), catering, distribution, and similar.
- **Private label or contract work only:** manufacturers that produce for other brands and have no meaningful brand of their own.
- **Ingredients for industry:** raw materials or ingredients that other manufacturers use and end consumers do not buy as such.
- **Products with no brand:** consumer products sold with no brand name, which are hard to promote with content.
- **Service providers to the segment:** agencies, consultants and other service providers.
- **Local businesses:** one or a few venues and no branded product, e.g. a single restaurant, bar, event venue or caterer.

**When unsure:** score it, then list it for the user as borderline instead of deciding silently.

**Rubric template** (adapt the country and the product category):

- **ideal:** "A [country] company for which selling physical products made for end consumers under its own recognizable brand name, or retailing other brands' products, is a significant part of its business, whether it sells directly to consumers or mainly through B2B channels such as retailers, distributors or food service; or a store, restaurant or café chain with many locations under one brand name. Suitable for mass advertising on YouTube, Instagram and TikTok. B2B vs B2C is NOT decisive: what decides is who consumes the final product, whether there is a brand behind it, and whether branded or retail sales are significant next to the main activity."
- **signals:**
  - own brand on consumer products;
  - branded products in supermarkets or stores;
  - known consumer brand in the country;
  - multi-location or nationwide chain, including franchises;
  - retailer of other brands;
  - e-shop or physical stores;
  - e-shop platform in technologies;
  - active Instagram, TikTok or YouTube presence.
- **exclusions:**
  - outside [country];
  - branded or retail sales insignificant next to the main activity (processing, service, catering, distribution);
  - private label or contract manufacturing only;
  - industrial ingredients or raw materials;
  - unbranded products;
  - agencies, consultants or service providers;
  - local venues with one or a few locations and no branded product.

## 6. Food & Beverage section (within the E-commerce/Retail segment)

Use this section when the companies are in food and beverage. Typical industries are Food and Beverage Manufacturing, Restaurants, Food & Beverage Services, Beverage Manufacturing, Wineries and Retail Groceries.

**Qualified:**

- **Branded packaged food and drinks:** snacks, pasta, flour, cereals, rice and legumes, honey, olive oil, wine, beer, spirits, bottled water, dairy, baby food, coffee.
- **Food and drink retailers and e-shops:** delicatessen chains, online grocery and gourmet stores, nut and dried-fruit chains.
- **Restaurant, café, bakery or food-store chains** with many locations under one brand, including franchises: fast food, coffee chains, pizza delivery, bakery chains, koulouri chains.
- **Producers that sell mainly B2B but whose product goes to consumers under their own brand.** Examples:
  - frozen bread, buns, bougatsa, pies or pizza for food service or bake-off;
  - doughs and sweets;
  - an industrial producer with a well-known consumer brand on the shelf (e.g. branded flour).

**Unqualified:**

- **Producers mostly doing HoReCa supply and supermarket private label**, whose own retail brand is minor. Example: a frozen-pastry maker whose retail brand is sold only in selected stores.
- **Fruit and vegetable processors** making juices, concentrates, purees or canned fruit for other manufacturers. A small consumer juice line does not change this.
- **Export-focused antipasti, olive or pepper processors and packers** with private-label work and no clear brand.
- **Fresh produce:** cooperatives and packers or exporters of fresh fruit and vegetables.
- **Meat processors** mainly supplying food service or private label. Also unbranded meat or fish.
- **Mass catering companies:** hospitals, schools, companies, events. This holds even if they run a few bakery shops.
- **Ingredient suppliers:** yeast, improvers and similar for professional bakers or industry. A small home-baking line does not change this.
- **Single restaurants, fine-dining venues, cocktail bars, beach clubs, event venues and caterers.**
- **Restaurant or beach-club groups that are hospitality experiences.** A few luxury venues, even in several cities or countries, are still restaurants and not a consumer brand chain.
- **Agencies, consultants and tasting or branding services** working for F&B producers.

**Borderline cases to flag to the user:**

- luxury restaurant groups inside hotels;
- producers whose brand share is unclear;
- local subsidiaries of multinationals;
- franchises of foreign brands.

**Data pitfall:** a provided "number of locations" value often counts offices, not stores. A national chain may show a small number. Trust the website or the brand's known footprint over that field, and say so in the research note.