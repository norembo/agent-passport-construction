# Agent Passport Construction — verified work for construction

Concept repository. No personal data. Integration targets named as
examples only; no affiliation claimed.

## Idea
Construction already runs on inspection and sign-off. Agent Passport
Construction turns that into a portable verified-work record for workers,
crews, subcontractors — and the AI agents assisting them.

- Worker/crew passport with trust score from verified jobs
- Foreman/inspector records `result.verify` with complexity and quality
- Append-only, hash-chained ledger: history cannot be rewritten
- Score travels with the worker between sites, companies and countries

## Integration targets
- **Dalux** — field tasks, checklists, BIM-linked issues: a closed Dalux
  task with inspector approval becomes a ledger entry.
- **BIM / IFC models** — verified work linked to model elements
  (wall, slab, MEP run), not just paper reports.
- **Other field systems** — generic webhook/API adapter: task closed +
  approved -> result.verify.

## Flow
task assigned (Dalux/BIM) -> work done -> inspector approves ->
result.verify in ledger -> score update -> passport badge for next site.

## Relation to Agent Passport
Not a duplicate. Agent Passport is the protocol
(https://github.com/norembo/agent-passport). This is the construction
vertical: worker passports, site verification, Dalux/BIM integration.

## Why now
AI agents are entering construction workflows (QA checks, documentation,
planning). The same verified-work ledger covers human crews and AI agents
in one trust record.

Contact: thinker-holdups-6n@icloud.com
Ecosystem: https://github.com/norembo/agent-passport/blob/main/docs/ECOSYSTEM.md

## Support layer
Verified support agents: only agents with a verified-work score above
threshold answer tickets, complex cases escalate to humans. See
https://github.com/norembo/agent-passport-support and the live network
https://passport.fixa.lt/network

LinkedIn: https://www.linkedin.com/company/agent-passport-fixa/
