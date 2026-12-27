# Praxis-Scan Outbound Strategy

Plugin id: `outbound-strategy`.

One plugin for the full outbound workflow. Entry point: `outbound-orchestrator`.

## Precedence
1. The user's skills define the process: lookalike-companies-list-building, company-qualification, people-list-from-companies, campaign-builder, instantly-upload, signal-playbooks. Their instructions are unchanged; each has one added line pointing to `references/coldiq-context.md` (context only).
2. House rules: `outbound-orchestrator/references/house-rules.md`.
3. ColdIQ skills: knowledge, and execution only after the user approves the process. Copy drafts allowed; nothing reaches Instantly without approval of the final text.

## Changes made to the ColdIQ skills (source: https://github.com/Cold-IQ/ColdIQ-s-GTM-Skills)
- Kept: master skills cold-email, list-building, signal-sourcer with sub-skills; 30 standalone outbound/GTM skills.
- Left out: design-*, drawing-analyzer, devils-advocate, linkedin-content, linkedin-ads, n8n, list-building-prospeo.
- Reference only (no longer triggerable, they conflict with the user's process): list-building/source-companies, qualify-accounts, find-contacts, clean-validate, deduplicate -> list-building/resources/reference-only/; cold-email-4-sequence -> cold-email/resources/reference-only/.
- list-building routing and cross-references now point to the user's skills; mentions of cold-email-4-sequence now point to campaign-builder.
- Every ColdIQ SKILL.md and reference-only file carries an "outbound-strategy precedence" line right after its frontmatter.
- list-building and cold-email descriptions extended with a precedence sentence.
- Tool names mcp__coldiq__* renamed to mcp__Cold_IQ__* to match the connected Cold IQ connector.

To update from the repo later: copy the new ColdIQ files and re-apply the changes listed above.

## Maintenance
- Source of truth: GitHub `Marios-stack/praxiscan-outbound-strategy`, branch `main`.
- Every change to the plugin: bump the version in `.claude-plugin/plugin.json`, add a changelog line, commit and push to GitHub first, then package the `.plugin` for the user to save in Claude.

## Changelog
- 0.1.14: new skill `signal-playbooks` (job listings source waterfall, new hires, former champions, client engagement, market activity, scheduled runs, partners and re-engagement); seniority rule for 201+ employees; English normalization and signature rules. Cross-references so job listings always route to `signal-playbooks` (house rules provider order, signal-sourcer routing, list-building job-boards table). Maintenance rule: push to GitHub on every update.
- 0.1.11: signal campaigns first pass a company gate (can the company benefit from the services being sold), then leads get a priority score and tier from bonus factors (`company-qualification/references/signal-lead-scoring.md`).
- 0.1.10: Instantly 3-month check per person, shared waiting list for non-timing campaigns, triple employment check when a person is added to a campaign (`people-list-from-companies/references/contact-gates.md`).
- 0.1.9: Clay is used to the maximum by default: as many searches as possible until its limit, then skipped.
- 0.1.8: Clay MCP search added as a zero-credit source, right after Cold IQ data, in every LinkedIn-based search.
