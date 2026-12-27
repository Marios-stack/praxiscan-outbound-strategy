---
name: "instantly-upload"
description: "Sub-skill of campaign-builder: create a campaign in Instantly with the standard settings, add the 3-email spintax sequence and upload leads with mapped variables."
---

# Instantly Upload

Creates a campaign in Instantly and uploads leads. Called by campaign-builder once the copy is final. Reply in the user's language (usually Greek).

## Tools

- First use the **Cold IQ MCP** Instantly endpoints (`search_endpoints` "instantly", `get_endpoint_details`, `call_endpoint`): list campaigns `GET /instantly/campaigns`, get `GET /instantly/campaigns/{id}`, create `POST /instantly/campaigns`, patch `PATCH /instantly/campaigns/{id}`, delete, leads `POST /instantly/leads/add`, check a lead `GET /instantly/leads/{id}`.
- If something fails or is not possible through Cold IQ, retry the same task with the **Instantly MCP** connected to the account.
- Known Cold IQ limits:
  - Empty strings are stripped, so a follow-up with subject "" is rejected ("must have required property 'subject'"). Send a single space `" "` as the subject instead: it threads as a reply.
  - Create/patch drop fields outside their schema: email_gap, random_wait_max and similar timing fields.
  - PATCH changes sequences (checked Dec 2026): call path `/instantly/campaigns/{id}` with `id` in params and send the full `sequences`, all steps and variants, because it replaces them.
  - Several A/B variants in one step are picked at random per step. Offers that must stay consistent across emails go in separate campaigns.
  - Use the Instantly MCP for these. If neither tool can do it, tell the user exactly what to set manually in Instantly.

## 1. Standard settings (every campaign)

- **Sending accounts**: open the most recent campaign (`GET /instantly/campaigns`, newest `timestamp_created`) and copy its `email_list` and/or `email_tag_list` exactly.
- **Schedule**: Monday to Friday, never Saturday or Sunday, 10:00 to 18:00.
  - Leads from Greek companies: the Athens/Bucharest time zone. Check which value Instantly accepts for it; recent campaigns stored it as `Asia/Nicosia`.
  - Leads from other countries: ask the user which time zone to use.
- **Daily limit**: 10000.
- **Send emails as text only (no HTML)**: on (`text_only: true`).
- **Time gap between emails**: 7 minutes minimum (`email_gap: 7`), random additional time 3 minutes (`random_wait_max: 3`).
- **Everything else**: leave at Instantly's defaults. Do not copy other options from older campaigns.
- **Sequence**: 3 email steps, written in the campaign-builder spintax format.
  - Step 1: `delay: 3`, so email 2 goes 3 days after email 1.
  - Step 2: `delay: 4`, so email 3 goes 4 days after email 2.
  - Step 3: delay 1 (not used).
  - Every step: `delay_unit: "days"`, `pre_delay_unit: "days"`.
  - Steps 2 and 3 have an empty subject.
- **Status**: create as draft. Never activate or launch unless the user asks.

## 2. Create and verify the campaign

0. **Spintax gate:** do not create or update a campaign whose emails are below the spintax minimum in `campaign-builder` section 3 (8 / 6 / 4 blocks, 3 to 5 options). Add the blocks first.

1. Create the campaign with name, schedule, sending accounts, daily limit, text_only and the 3-step sequence.
2. Read it back (`GET`) and compare every standard setting and every email body/subject with what was intended.
3. Fix what is missing with PATCH or the Instantly MCP.
4. If a creation attempt leaves a broken draft, delete that draft before recreating, so no duplicates remain.

## 3. Leads

### Final gate (mandatory, right before upload)

Run both gates of `people-list-from-companies/references/contact-gates.md` on every lead, even if they passed earlier:
1. **Instantly, by email:** no contact in the last 3 months and not queued in another campaign. `skip_if_in_campaign` does not cover this: it only looks at the campaign being filled. Blocked leads are dropped (signal campaign) or go to the shared waiting list with this campaign as target (non-timing campaign).
2. **Employment:** three agreeing confirmations, with the live LinkedIn check from today (at most 7 days old if the upload slipped).

A lead that fails either gate is not uploaded. If a gate cannot run, stop and tell the user.

### Upload

- Upload **only contacts with a verified email**. Contacts without an email, or noted as left the company or wrong company, stay out; report how many.
- Use `POST /instantly/leads/add` with `campaign_id`, `skip_if_in_campaign: true`, `verify_leads_on_import: false` (emails are already verified with Findymail). Up to 1000 per call.

### Variable mapping

Map two kinds of fields: everything the copy uses, and the information useful to have at hand in Instantly. Nothing else.

| Instantly field | Source column | Why |
|---|---|---|
| email | Email | required |
| first_name -> {{firstName}} | First name (vocative) when the copy greets by name; otherwise the plain first name | used in copy |
| last_name | surname from Full Name | reference |
| company_name -> {{companyName}} | Company (normalized) | copy / reference |
| website | Company Domain | reference |
| custom `companyArticle` | Company (with article) | used in copy ("για {{companyArticle}}") |
| custom `linkedIn` | LinkedIn URL | reference |
| custom `jobTitle` | Job Title | reference |
| custom `fullName` | Full Name (original) | reference |
| custom `companyLegalName` | original company name | reference |

- Add a custom variable for any other field the copy uses, with a camelCase name that matches the merge field exactly.
- Do NOT upload: email status, email source, email type, contact notes, contact rank, scores, explanations.
- Every merge field in the copy must have a value for every uploaded lead. If one is missing, tell the user before uploading.

### Verify

- Check the response counts: uploaded, duplicates, blocklist, invalid, skipped. If `remaining_in_plan` is under 50, tell the user.
- Read back at least one lead (`GET /instantly/leads/{id}`) and confirm that first_name, company_name and the custom variables are stored correctly, including Greek characters.

## 4. Report

Report:
- the campaign name, id and status (draft);
- the sending accounts used and which campaign they came from;
- the settings applied and any that need a manual fix in Instantly, with exact instructions;
- leads uploaded vs not uploaded, with the reasons;
- the variables mapped.