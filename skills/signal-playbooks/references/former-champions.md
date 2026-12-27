# Former champions signal

People who worked at a client (or at a partner that brought the client) and now decide at another company. They know the work or the name.

## Prepare with the user
- The list of past and current clients, in two groups: **direct clients** and **partners** (agencies, resellers).
- Per client: collaboration start and end dates, and one approved proof sentence.
- For a partner, which end client we may mention.
- No approved proof for a client: collect those people, do not upload them, and tell the user.

## Find
- `/harvestapi/linkedin/lead-search` with `pastCompanies` = the client's LinkedIn URL and the country. First run without `recentlyChangedJobs`, to catch earlier departures; later runs with it.

## Keep only people who
- left the client within the last 5 years;
- had a role there close to the client's offer, ideally manager level or above;
- now work at a company that is not a client, a partner or a competitor of a partner;
- can decide in their **current** role, by the seniority rule. Remove everyone who cannot;
- pass the company gate and both person gates.

## Overlap
Compare their dates at the client with the collaboration dates: yes, no or unknown. It decides the opener:
- **Yes:** we have worked with {client} since {date}, while you were there too.
- **No or unknown:** I saw you have been at {client}, for whom we did {project}. Never imply they know us.
- **Former partner:** I saw you were at {partner}, with whom we did {work} for {end client}.

Do not mention the job change or congratulate. Close by offering what we did for the former client.

Monthly is enough: departures are few.
