# Client engagement signal

People who like, react to or comment on LinkedIn content of the client's customers. They already pay attention to work close to the client's.

This playbook was designed in December 2026 and has no campaign results yet. Start small.

## 1. Whom to track
- Customers' company pages in the target market and, above all, **their employees who post regularly**. Personal profiles bring more relevant engagement than company pages.
- A good profile posts often, has its own content and not only reposts, and gets some engagement. Seniority hardly matters.
- Include people at a distributor or group company who work on that brand.
- Leave out global accounts of international brands, and agencies.
- Show the user the list of pages and people before collecting anything.

## 2. Collect
- Posts of the last 3 months; `extract_post_engagement` per post. Every type of engagement counts.
- One row per person: whose post, which post, type, date.

## 3. Filter
1. Not an employee of the tracked company, a competitor of the client or an agency.
2. The company fits one of the client's ICPs.
3. The role is tied to company growth (marketing, sales and similar) with real responsibility. A full decision maker is not required here; this looser rule applies **only to this signal**, for volume.
4. Current company confirmed. If they moved since engaging, keep them under the new company if it fits, otherwise drop them.
5. Not already in the sending tool.

Search for contact details only after all five.
