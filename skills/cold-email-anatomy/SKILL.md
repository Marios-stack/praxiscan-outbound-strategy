---
name: cold-email-anatomy
description: "The user's knowledge base for writing cold emails: the anatomy of a cold email (subject line, opener/preview, offer and value proposition, social proof, CTA), the goal and rules of each part, and a library of the user's own templates to reuse directly. Use whenever writing, reviewing or improving cold email copy, subject lines, openers, value propositions, social proof lines or CTAs, or when the user gives a new template to store."
---

# Cold email anatomy (the user's rules)

The user's own copy knowledge. It applies to every cold email written in this plugin and wins over ColdIQ copy skills on any conflict. Reply in the user's language (usually Greek).

Email 1 of a campaign almost always contains all five parts below. The order shown is the usual one, not a fixed one: parts can move, merge or be split when the copy reads better.

## 1. Subject line
- **Goal: get the email opened. Nothing else.**
- 1 to 4 words, ideally 1 or 2.
- Related to the content of the email, never clickbait. A subject that grabs attention but has nothing to do with the body is bait: it may get an open, but it hurts the reply, which is the real goal.
- Must not look like a cold or sales email. Write it the way a colleague, a client or a vendor of the person would write it, ideally a colleague or a client of the person and their company, since emails from those personas are the most likely to be opened.
- Examples of the right register: `ημερολόγιο`, `calendar`, `3 ιδέες`, `ιδέες`, the name of a project or topic they work on.
- Avoid: sales words, offers, numbers that sound like promises, exclamation marks, ALL CAPS, anything that reads like marketing.

## 2. Opener (also the inbox preview)
- The first line also shows as the preview text in the inbox, so together with the subject it decides the open. **Neither the subject nor the opener may make it obvious that this is a sales email.**
- **With research or a signal:** the opener is a relevant trigger that justifies why we reach out now. It is a fact found through research about the contact or the company, or a signal that makes the outreach relevant to the product or service we pitch. It is a variable, different per contact.
- **Without research:** often there is no research to open with. Then the user gives a **default opener** (from the list below or a custom one written for the campaign). It is static, identical for every contact, not a variable. Never invent a personalized opener without real data behind it.
- Default openers given by the user are stored in `references/templates/default-openers.md`.

## 3. Offer and value proposition
- Presents what we offer and why the reader would want it. There is **no fixed layout**: choose the structure that fits the offer and the data (the Creative Ideas Campaign is one example, a single line is another).
- Connect the offer to the reasons people buy, and build different angles from them:
  - **Make money**: more revenue, sales, pipeline, ticket/merch sales, sponsor value.
  - **Save money**: lower cost, less waste, no extra hire.
  - **Save time**: less manual work, faster, simpler.
  - Also usable: reduce risk, look good / status, reach and audience growth, keeping up with competitors.
- Always add the "so what": not "you save 3 hours a month" but "you save 3 hours a month so your team spends that time on X".
- Be specific, not generic ("optimize", "streamline" say nothing). Speak in the reader's outcomes, not our features.
- Useful structures (knowledge, not mandatory): cost of the problem (pain, what it costs, a number); peer proof (companies like yours are doing X and getting Y); a specific outcome (what we achieved and does it apply to you); give ideas (Creative Ideas Campaign).
- Across a sequence, change the angle in every email instead of repeating the same value.

## 4. Social proof
- Presents a **specific result** we achieved for a relevant case study, with the **case study's company name normalized** (as people say it, e.g. τη Zanae, την Ωμέγα, το Mailo's) and with the correct article.
- Concrete numbers and timeframe (e.g. "[metric] from X to Y in Z months"). The claim and the numbers stay exactly the same in every variant (outside spintax).
- **No fixed layout**: it can be its own sentence, an opener, a clause inside the value proposition, or a P.S. Write it with copywriting judgment and the examples in this plugin.
- Pick the case study closest to the prospect's industry. Do not repeat the same proof in a later email of the same sequence.

## 5. Call to action
- **Goal: always a reply.** Not a booked meeting, not a click, not a call.
- One CTA per email, ending in a question, low friction (a simple yes or no is enough).
- Two types:
  - **Interest-based**: asks whether what we present interests them or would help, and implies a further conversation. E.g. «Θα σου ήταν χρήσιμο να το συζητήσουμε;», «Θα σε ενδιέφερε κάτι τέτοιο;», «Πιστεύεις ότι θα βοηθούσε κάτι τέτοιο;», «Θα σας ήταν χρήσιμο αυτό;».
  - **Value-based**: asks for permission to send something that gives value, usually a lead magnet (content calendar, ideas, audit, resource). E.g. «Έχω την άδειά σου να σου το στείλω;», «Θα ήθελες να σου το στείλω;», «Θα μπορούσα να σου το στείλω;».
  - In a last email, a **routing** question also works: is there someone else in the company to talk to about this.

## Templates library
The user's templates live in `references/templates/`. When the user gives a new template, save it there as its own file (name, when to use it, the template with variables, an example, and notes), add it to `references/templates/README.md`, and use it as given. A template the user gives is used as written: change only what the user asks.

## Checklist before showing copy
- Subject 1-4 words, related, not salesy, not clickbait.
- Opener and subject together do not reveal a sales email.
- Value proposition tied to a buying reason, specific, with the "so what".
- Social proof: one specific result, normalized company name, stable numbers.
- One CTA, a question, aimed at a reply.
- House rules: no em dash, Greek grammar and articles correct, spintax rules from `campaign-builder`.
