---
name: creative-ideas-campaign
description: "Creative Ideas Campaign (Creative Ideas Template, after Eric Nowoslawski): a cold email that gives the prospect 3 personalized ideas or angles, in bullets, for how our product or service helps them. Universal across products and services. Use when the user says creative ideas campaign, creative ideas template, 3 ideas email, 3 angles, Eric Nowoslawski, or wants an email built around ideas tailored to the prospect."
---

# Creative Ideas Campaign

A universal cold email framework: show the prospect we already thought about their business by giving them **3 different, personalized ideas or angles** for how our product or service can help them, then ask if help implementing them would be useful. Reply in the user's language (usually Greek).

This skill defines the universal framework only. When the offer is content creation, the research steps, idea rules and email template are in `content-angles`.

How the ideas are found for a specific campaign (research sources, what to analyze, which kind of idea) is campaign-specific and comes from the user for each campaign. Never assume a previous campaign's idea strategy applies to a new one.

## 1. Core principles

1. **Three ideas, three different angles.** Each idea is a distinct angle, never a reworded version of another. An idea is either:
   - a **value proposition** of our product/service, personalized with facts true of the company and/or the person we contact, or
   - a **concrete idea** related to our product/service that this specific prospect could implement.
2. **Original, not copied.** Never hand the prospect back an idea or post they already published. Similar ideas, or new ideas built on their existing formats, are fine and often stronger.
3. **Personalized, not generic.** Every idea is built on something we found about the company or person (their products, offer, audience, market, content, signals). An idea that could be sent to any company unchanged fails.
4. **Bullets, one idea per bullet**, one under the other.
5. **Each bullet is concise and to the point**: one line, two at most.
6. **Each bullet is catchy**: the reader instantly understands why the idea is valuable to them and what they get from it. Lead with the specific action or angle, make the payoff obvious. No vague claims, no jargon the prospect would not use.
7. **The ideas carry the email.** Keep everything around them short. No long intro about us.
8. **Soft CTA about implementation**: ask whether help implementing the ideas would be useful. One CTA, ending in a question.

## 2. Structure

1. Greeting with first name.
2. **Relevance line** (why we reach out): a trigger or signal we spotted (e.g. engaged with our content, new hire, launch, funding) or a fact from research that shows a likely fit with what we do.
3. Bridge: we analyzed {{companyName}} and have 3 ideas for {{relevant element}}.
4. The 3 idea bullets.
5. Optional (Template 2): what we do + value proposition, and social proof.
6. CTA question about helping implement them.

**{{relevant element}}** = the core thing our product/service touches, which ties the ideas to our value proposition. Examples:
- content/production agency: "το content σας στα social media"
- Google Ads agency: "the ads you are currently running on Google"
- cold email agency: "campaigns you could run"

## 3. Templates

### Template 1 (Greek)

```
Καλησπέρα {{firstName}}

{{Σχετικός λόγος που κάνουμε outreach}}

Κάναμε μια ανάλυση στην {{companyName}} και είχαμε 3 ιδέες για {{relevant element}}.

{{Ιδέα 1}}
{{Ιδέα 2}}
{{Ιδέα 3}}

Εάν μπορούσαμε να σας βοηθήσουμε να τις εφαρμόσετε στο {{relevant element}} θα σας ήταν χρήσιμο αυτό;
```

### Template 2

```
{{Relevance Line}}

Have you ever thought about implementing any of these things?

{{Idea 1}}
{{Idea 2}}
{{Idea 3}}

The reason I ask is because we help companies {{offer + value proposition}}

{{Social Proof}}

Would it be useful to discuss executing any of these ideas?
```

Template 1 is leaner (ideas + CTA). Template 2 adds what we do and social proof after the ideas, for prospects who need more context on who we are.

Worked examples: `references/examples.md`.

## 4. Writing the ideas (checklist)

For each idea, check:
- Is it based on a real fact about this company/person? (state the fact to the user when presenting drafts)
- Is it original? Never copy an idea or post the prospect already published (rewording is not enough). Similar ideas are fine, and building a new idea on a format the prospect already uses is encouraged. Check against the research before writing.
- Is it different in angle from the other two?
- Does the reader see the payoff in one read?
- Is it something our product/service actually delivers or helps implement?
- One line, two at most?

Never invent facts about the prospect. If research gives too little to build 3 personalized ideas, say so and ask the user, rather than padding with generic ideas.

At scale, generate the ideas per company (e.g. as an AI column in a Cold IQ table from website/content research) using the campaign-specific instructions the user gives, and show a sample to the user for approval before running it on the full list.

## 5. Fit with the rest of the plugin

- This skill produces the copy framework and drafts. The final 3-email campaign, spintax and upload still go through `campaign-builder` and `instantly-upload`, under its rules (no em dash, one CTA ending in a question, stable claims, no merge field inside spintax).
- The 3 ideas are per-company values: they become merge fields (e.g. `{{idea1}}`, `{{idea2}}`, `{{idea3}}`, or one `{{ideas}}` field) and stay outside spintax.
- House rules from `outbound-orchestrator/references/house-rules.md` apply.
