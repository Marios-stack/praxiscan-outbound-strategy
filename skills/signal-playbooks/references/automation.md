# Running a signal as a scheduled task

Automate only after one manual run the user has approved: criteria, sample, copy and campaign.

## Agree with the user
- Frequency: job listings 3 times a week, new hires weekly, former champions monthly, market evidence up to 3 times a week.
- Work without approval steps, or stop before upload. Full automation needs the user's explicit yes.
- Credit guard per run, or explicitly none.
- Campaigns stay as the user set them. The task never creates, edits, activates or pauses one; it only adds leads. Leads added to an active campaign are sent automatically: say so.

## What the task prompt must contain
A scheduled run remembers nothing. Write everything in:
1. Goal, client and offer in two lines.
2. Hard rules: what it must never do.
3. Fixed resources: sheet, table and campaign IDs, exact sheet names and column order.
4. Search window equal to the time since the last run.
5. Sources in order, with parameters and what to do on 429 or 500.
6. Qualification, contact, email and copy rules in full, with examples.
7. Upload mapping, and a read-back of one lead.
8. Report format.
Keep IDs and lead data out of this repository; they belong in the task only.

## Behaviour that keeps it safe
- **One task per signal**, each with its own sheet and campaigns. Never write to another task's.
- **Append only.** The user edits the sheet; never overwrite or delete rows.
- **Stay deduped:** check accepted and rejected sheets before evaluating anything.
- **Failed uploads:** write "not uploaded: <reason>" on the row and retry those first on the next run, after repeating the employment check.
- **Stale leads:** while a campaign is still a draft, repeat the live employment check on waiting leads older than 7 days, and list openers that mention a date now past.
- **Low balance:** run only free sources and report it. When the guard is reached, finish leads already complete and stop.
- If the sending tool cannot be read, upload nobody.
- Read the live copy before filling variables, and fill every merge field it uses. A new field with unclear meaning: do not upload, report it.
- No questions in an unattended run: take the most reasonable reading and mention it.

## Report
Blocking errors first. Then found, qualified, rejected (grouped reasons), uploaded per company, no valid email, pending, credits used and balance, campaign status. Nothing new = one line.
