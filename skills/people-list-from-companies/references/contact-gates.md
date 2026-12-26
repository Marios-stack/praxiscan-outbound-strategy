# Contact gates: Instantly re-contact check and triple employment check

Two standing rules of the user. They apply to every campaign, and every skill that finds, prepares or uploads people runs them. A person who fails a gate is never uploaded.

## Gate 1. Instantly re-contact check (per person, never per company)

**Rule:** each time a person or an email is found, look that person up in Instantly. If they are already in a campaign and their last contact was less than 3 months ago, they are not added to any campaign.

- The check is about the person. Someone else at the same company who was contacted recently does not block this person.
- The same person at a new company still counts: match on the person, not on the domain.
- "3 months" means calendar months: blocked while last contact date + 3 months is later than today.
- Sitting in a campaign with no email sent yet also blocks: they are about to be contacted.

### When to run it
1. **Person found**, before any email credits: match by LinkedIn URL, then full name (Greek and Latin spelling) with company or role.
2. **Email found** (work or personal): match by email address.
3. **Right before upload**: match by email again, because another chat may have uploaded the person in the meantime.

### How (Cold IQ `call_endpoint`, api `instantly`, free)
- `POST /instantly/leads/list` with `contacts: ["email", ...]` for emails, or `search: "<surname>"` for names. For many people, page through each recent campaign (`campaign`, `limit: 100`, `starting_after`) once and match locally.
- Read `timestamp_last_contact`, `campaign`, `payload.linkedIn`, `payload.fullName`, `job_title`. A person can be in several campaigns: use the latest date of all.
- Leads can be deleted from a campaign after they were emailed. So for each found email also run `GET /instantly/emails` with `search: "<email>"` and take the newest sent email.
- Results are live data. Never reuse a saved copy from an earlier day.
- A surname match alone is not a match. Confirm with LinkedIn URL, or with first name plus company or role. If it stays unclear, treat the person as blocked and tell the user.
- If Instantly cannot be read, stop before upload and say so. Never assume a person is clear.

### What happens to a blocked person
First decide the campaign type; if it is not obvious, ask the user.

| Campaign type | Examples | Blocked person |
|---|---|---|
| **Timing (signal)**: the message depends on something recent | new hires, hiring signal, job change, funding, events, seasonal | Reject. Do not store. Stop work on them. |
| **Non-timing**: the message is still true in 3 months | lookalikes, agencies, industry lists | Do not upload. Finish the normal lead process and store them in the waiting list. |

### Waiting list (one shared table for all chats and projects)
Claude Sheet: `[WAITING LIST LINK]`, sheet "Σε αναμονή – Instantly". Not set up yet: on first use, ask the user for their link. If they have none, create the Sheet with one column per field below (person, company, email, Campaign προορισμού, τελευταία επαφή, Διαθέσιμο από, Μεταβλητές copy, Status, Σημείωση) and give them the link to save here. Read and write it with the Claude Docs connector (`guide` topic `topic.sheets` first).

- Run the full process before storing: valid email, normalized company name, company with article, vocative first name, and every custom copy variable of the target campaign. The row must be ready to upload.
- One row per person and target campaign. Read the sheet first; if that pair exists, update the row, do not add a second one.
- **Campaign προορισμού** is required: the exact campaign name, with its Instantly ID once it exists. Never store a row without it.
- **Διαθέσιμο από** = last contact + 3 months. For someone queued but not yet contacted, leave it empty and say why in Σημείωση.
- Custom copy variables go in **Μεταβλητές copy** as `variableName: value`, one per line.
- Status: `Σε αναμονή`, `Προστέθηκε`, `Απορρίφθηκε`.
- If the Sheet cannot be reached, deliver the rows in the chat and say they are not in the shared table.

### Releasing people from the waiting list
When the user asks, or a scheduled task the user approved runs: take rows with status `Σε αναμονή` and Διαθέσιμο από today or earlier, run Gate 1 and Gate 2 again from the start, add those that pass to their target campaign, and update the status. A person who changed company is set to `Απορρίφθηκε`.

## Gate 2. Triple employment check

**Rule:** at the moment a person is added to a campaign, three separate checks must agree that they work at the linked company now.

1. **Sourcing provider:** the role at this company is current (no end date).
2. **Second, independent source:** another provider (Clay, AI Ark, Cold IQ data, Sales Navigator), the company's team page, or a recent announcement or post by the person or company. The same provider asked twice is one source.
3. **Live LinkedIn profile:** open the profile through a live provider (e.g. HarvestAPI profile; check the price first and include it in the estimate) and confirm the current role, company and title.

- All three must match on person, company and current role. Different spellings of the same title are fine.
- **Any contradiction means out:** an end date, a newer job elsewhere, "ex-", "former", "open to work" with no current role, or another company in the headline.
- A valid email is NOT proof of employment. Mailboxes often stay open after someone leaves.
- Provider databases can be weeks or months old. Check their data date; a stale record cannot be the only recent evidence.
- **Timing:** checks 1 and 2 may be done during sourcing. Check 3 is done on the day of upload. If upload slips more than 7 days after it, repeat it.
- Fewer than three agreeing checks: not uploaded. List the person as unconfirmed with what is missing, and take the next alternate.
- Save per person: which sources confirmed, and the date of the last check.

## Report
Always give: people checked, blocked by the 3-month rule (with last contact date and campaign), stored in the waiting list or not and why, and people out for employment with the reason.
