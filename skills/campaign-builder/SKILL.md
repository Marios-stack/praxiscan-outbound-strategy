---
name: "campaign-builder"
description: "Master skill for building a cold email campaign from a verified contact list: settle the copy, write Instantly spintax, then hand off to instantly-upload."
---

# Campaign Builder

Master workflow for turning a verified contact list (usually the output of people-list-from-companies) into a sending campaign. Reply in the user's language (usually Greek).

Sub-skills:
- **instantly-upload**: creates the campaign in Instantly, applies the standard settings and uploads the leads. Load it for the upload step.

## 1. Inputs to confirm

- **Contact list**: a Cold IQ table or CSV with verified emails (one Email column), normalized company names and vocative first names when the copy addresses people by name.
- **Campaign name**: use the name the user gives. If none is given, ask.
- **Campaign type**: signal/timing or non-timing. It decides whether people blocked by the 3-month rule are dropped or stored in the waiting list. If unclear, ask.
- **Contact gates**: every contact must pass both gates in `people-list-from-companies/references/contact-gates.md` (Instantly 3-month check per person, triple employment check). A list from an earlier day is checked again.
- **Copy**: see section 2. Never start without it.

## 2. Copy: always confirmed, never default

- Never reuse copy from a previous campaign by default, and never invent the campaign's message on your own.
- If the user has not said clearly what each email should say, STOP and ask. That includes when they say "like the last campaign" without saying which campaign or which emails.
- When the user points to existing campaigns ("take emails 2 and 3 from campaign X"), read those campaigns and copy the named emails exactly, byte for byte, including their spintax. If their spintax is below the minimum in section 3, keep the message and add blocks, and say so.
- When the user gives new text, keep its meaning, claims and numbers exactly, and add spintax around it (section 3).
- Show the final copy of every email to the user in the reply, in readable form (spintax shown as {a | b}).


Context (does not change these rules): `references/coldiq-context.md` has ColdIQ copywriting guidance for drafts the user asks for and for judging spintax options.

### Structure (always)

- **3 emails** in every campaign. Two only when the user asks for two.
- Email 2 is sent **3 days** after email 1, and email 3 **4 days** after email 2.
- Email 1 has a subject. Emails 2 and 3 have an **empty subject** so they go as replies in the same thread.

## 3. Spintax rules (Instantly syntax)

Syntax: `{{RANDOM | option 1 | option 2 | option 3}}`, with a space around each pipe. Merge fields are `{{firstName}}`, `{{companyName}}`, custom ones like `{{companyArticle}}`, and the signature `{{accountSignature}}`.

Principles, taken from the campaigns built so far and the Cold IQ copy guidance:
- Spin the greeting: `{{RANDOM | Καλησπέρα | Γεια σου}} {{firstName}},` (follow-ups can add Καλημέρα).
- **Heavy spintax, always (the user's standing rule).** The user has had to ask for more spintax many times. Never deliver, upload or show as final a campaign with light spintax, and never wait to be asked.
  - Every sentence that is not a claim or a merge field has **at least 2 blocks**. Split a sentence into several small blocks (verb, object, connector, ending) instead of one block that swaps the whole sentence.
  - **3 to 5 options per block.** Two options only when Greek has no third natural wording (e.g. Μπορούμε | Θα μπορούσαμε).
  - Minimum blocks: **8 in email 1, 6 in email 2, 4 in email 3**, counting the greeting. Every A/B variant meets the minimum on its own.
  - What to spin: greeting, subject (2 to 3 options), intro verb, nouns with real synonyms (συνεργασία | σύμπραξη), connectors, benefit phrases, CTA, closing line, P.S.
  - Fixed text around `{{opener}}`, ideas and proof still needs its blocks: long variables do not count as spintax.
- **Check before upload:** count blocks and options per email, render at least 3 full versions of each email with different options and read them as whole sentences. Fix repeated words, doubled prepositions and wrong agreement. Report the block count per email to the user.
- Every option must fit the surrounding sentence grammatically (gender, number, case, article) and keep the same meaning. Read every combination as a full sentence.
- **Keep claims stable**: numbers, results, client names and proof sentences stay outside spintax and are identical in every variant (e.g. "30% περισσότερες κρατήσεις μέσα σε ένα εξάμηνο").
- **Lists of client or agency names:** the names stay the same in every version, but their order rotates. Make one block whose options are the full list in different orders (6 to 8 orders, each name first at least once), so the articles and the "και" are always right. Example: `{{RANDOM | η Άλφα, η Βήτα, η Γάμμα και η Δέλτα | η Δέλτα, η Άλφα, η Βήτα και η Γάμμα | ...}}`. Never one block per name: the same name could appear twice.
- **Never put a merge field inside a spintax block.**
- Never nest spintax.

Example of the expected density (one sentence, 6 blocks):
`{{RANDOM | Θα μπορούσαμε | Μπορούμε}} να {{RANDOM | σας βοηθήσουμε | σας υποστηρίξουμε}} να {{RANDOM | αναλάβετε | εξυπηρετήσετε}} {{RANDOM | περισσότερους και μεγαλύτερους πελάτες | περισσότερους αλλά και πιο ποιοτικούς πελάτες | μεγαλύτερο όγκο πελατών}}, {{RANDOM | παίρνοντας πάνω μας | αναλαμβάνοντας εμείς | καλύπτοντας εμείς}} {{RANDOM | την εξυπηρέτηση | την υποστήριξη | την καθημερινή υποστήριξη}} για ορισμένους πελάτες σας.`
- No spam-trigger words anywhere in the email, not only in the subject. Check every spintax option too.
- One CTA per email, ending in a question.
- Do not use the em dash (U+2014). Don't suggest open or click tracking.
- Keep the subject short, with a spin of 2 to 3 options (e.g. `{{RANDOM | ημερολόγιο | calendar}}`).
- Greek grammar: article before brand names follows the sound (τη Zanae, τη Βιολάντα, την Ωμέγα).

HTML format of the body (text-only campaigns still use this markup):
- Each paragraph in `<div>...</div>`, a blank line as `<div><br /></div>` between paragraphs.
- `&` written as `&amp;` (F&amp;B).
- End with `<div><br />{{accountSignature}} </div>`. If that signature is in a different language from the copy, write a plain-text signature with spintax in the copy's language instead.

## 4. Variables the copy needs

List every merge field the copy uses and make sure each has a column in the contact list (e.g. vocative first name -> firstName, company with article -> companyArticle). If a needed value is missing for some contacts, tell the user before uploading.

## 5. Upload

Load **instantly-upload** and follow it. It creates the campaign with the standard settings, uploads the leads and verifies the result.

## 6. Report

Report the campaign name and status (draft), the final copy of the 3 emails, number of leads uploaded vs skipped (and why, with the 3-month and employment rejections counted separately), the variables mapped, and any setting that needs a manual fix in Instantly.