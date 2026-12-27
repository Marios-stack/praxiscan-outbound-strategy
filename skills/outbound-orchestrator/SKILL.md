---
name: outbound-orchestrator
description: "Entry point and router of the outbound-strategy plugin: decides which skill runs each step of an outbound campaign (signals, ICP, company lists, qualification, contacts, copy, Instantly) and enforces that the user's own skills and house rules take precedence over the ColdIQ skills. Use when the user says outbound strategy, outbound campaign, or asks for an end-to-end or multi-step outbound task."
---

# Outbound orchestrator

Routes outbound work across the outbound-strategy plugin. Reply in the user's language (usually Greek).

Read `references/house-rules.md` at the start of every outbound task. It applies to every skill in this plugin.

## 1. Precedence (non-negotiable)

1. **The user's own skills define the process.** For any step one of them covers, run that skill exactly as written:
   - `lookalike-companies-list-building`: lookalike company lists from seed domains (DiscoLike via Cold IQ).
   - `company-qualification`: qualifying and scoring companies.
   - `people-list-from-companies`: contacts and verified emails for a list of companies.
   - `signal-playbooks`: campaigns that start from a signal, from sources to upload.
   - `cold-email-anatomy`: the user's rules for every part of a cold email (subject, opener, value proposition, social proof, CTA) and the user's templates library.
   - `creative-ideas-campaign`: the Creative Ideas copy framework (3 personalized ideas in bullets).
   - `campaign-builder`: the final 3-email campaign with spintax.
   - `instantly-upload`: creating the campaign in Instantly and uploading leads.
2. **House rules** apply everywhere, including inside ColdIQ skills.
3. **ColdIQ skills** (everything else in this plugin) supply knowledge, frameworks and templates. They may also run a process the user's skills do not cover, under the protocol in section 3.
4. **On any conflict, the user's rule wins.** Never merge two conflicting instructions into a compromise. Examples: 3 emails, never 4; Findymail, valid only, never catch-all; max 2 contacts per company, never a 5-6 person buying committee; Cold IQ Scoring at threshold 50, never a 100-point ABM matrix.

The user's skills carry `references/coldiq-context.md` files with curated ColdIQ knowledge. That context informs judgment inside a step (wording, criteria, title variants). It never adds, removes or reorders a step.

## 2. Routing

| The user wants… | Run | ColdIQ knowledge that may inform it |
|---|---|---|
| Who to target / ICP for a new segment | Ask the user; draft with `define-icp` (protocol 3) | `persona-mapping`, `account-selection` |
| Companies that look like seed companies | `lookalike-companies-list-building` | its `coldiq-context.md` |
| Companies or people from a signal (job listings, new hires, clients' former staff, engagement, market activity), or where to find job listings | `signal-playbooks`, with `company-qualification/references/signal-lead-scoring.md` (company gate, then lead score) before any contact or email spend | `signal-sourcer` and its sub-skills, `buying-signals-6`, `gtm-plays-11` |
| Other signals (funding, tech changes, events, competitors) | `signal-sourcer` and its sub-skills (protocol 3), then the same company gate and lead score | bridgebound and trigger skills |
| Run a signal on a schedule | `signal-playbooks/references/automation.md` | — |
| Agencies as partners, re-engaging positive replies | `signal-playbooks/references/partners-and-reengagement.md` | `re-engagement` |
| Companies or people from LinkedIn-type filters | Provider order in house rules ("LinkedIn-based sourcing"): Cold IQ data, then Clay, then paid providers | `list-building` |
| Qualify / score / filter companies | `company-qualification` | its `coldiq-context.md` |
| Contacts and emails at companies | `people-list-from-companies` | its `coldiq-context.md` |
| Draft or improve email copy | `cold-email-anatomy` first (user's rules and templates), then ColdIQ copy skills: `cold-email` and sub-skills, frameworks, templates (protocol 3; drafts only) | — |
| Creative Ideas Campaign (3 personalized ideas/angles in bullets) | `creative-ideas-campaign` (user's framework); when the offer is content creation the angles come from `content-angles` | `personalization`, `ai-personalization-prompts` |
| Final campaign copy + spintax | `campaign-builder` | its `coldiq-context.md` |
| People waiting for the 3-month rule to pass | `people-list-from-companies/references/contact-gates.md` (waiting list) | — |
| Upload to Instantly | `instantly-upload` (via `campaign-builder`) | — |
| Domains, DNS, warmup, deliverability | `email-infra` (protocol 3) | `email-metrics-benchmarks` |
| LinkedIn outreach, cold calls, SDR guidance | the matching ColdIQ skill (protocol 3) | — |

Full pipeline order: (signal or seeds) → company list → `company-qualification` (when the list did not already score fit) → `people-list-from-companies` (with the Instantly 3-month check per person) → copy (user's text, or ColdIQ drafts the user approves) → `campaign-builder` → final gate (Instantly check again, triple employment check) → `instantly-upload`. Run one stage at a time and report before the next; never chain paid stages without approval.

## 3. Protocol for ColdIQ skills (skills the user did not write)

Before a ColdIQ skill drives any tool call:
1. Load the skill and name it to the user.
2. Present the process in short form: the steps, the tools and providers (Cold IQ MCP endpoints), the expected output, and estimated credits and time.
3. Point out anything in it that differs from the user's skills or house rules, and say which rule will apply (the user's).
4. STOP and wait for explicit approval. Change the process only when the user asks.

Knowledge-only use (reading a framework, a template or a benchmark to answer a question) needs no approval.

## 4. Copy

- ColdIQ skills may write copy drafts whenever the user asks for copy. Show every draft in the reply.
- Nothing reaches Instantly or any sending tool until the user has seen and explicitly approved the final text.
- Approved copy goes through `campaign-builder` (3 emails, delays 3 and 4 days, spintax, stable claims, no em dash, one CTA ending in a question) before `instantly-upload`.
- If a ColdIQ framework suggests something campaign-builder forbids (a 4th email, open/click tracking, an em dash, a merge field inside spintax), drop it and tell the user.

## 5. Reporting

At the end of each stage, say which skill ran, what it produced, credits used vs the estimate, and the natural next stage.
