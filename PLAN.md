# Development plan — progress tracking from practice

## Practical core (what sites actually need)
1. **Work progress tracking**: each task/element has status
   (not started -> in progress -> done -> verified), percent complete,
   responsible crew, deadline, photo evidence.
2. **Verification gate**: "done" is a claim; "verified" is inspector sign-off.
   Progress reports count verified work only — no inflated percentages.
3. **Delay and quality signals**: late tasks, rejected verifications,
   rework count per crew — straight from the ledger.
4. **Portable record**: crew score and history move between sites/companies.

## Expansion assessment
- Market: construction QA/progress tools exist (Dalux, PlanRadar, Fieldwire),
  but none gives workers a portable verified record or covers AI agents.
- Wedge: start as a layer on top of Dalux tasks, not a replacement.
- Revenue: per-site SaaS for contractors; later per-verification API for
  platforms and insurers.
- Moat: ledger history + cross-company reputation network.
- Risk: adoption needs both contractor and inspector; start with one site pilot.

## Phases
### Phase 1 — Pilot MVP (4-6 weeks)
- Task model with progress %, evidence, verifier sign-off
- Dalux task import adapter (CSV/API) -> ledger entries
- Site dashboard: verified progress vs claimed progress
- One pilot site, one crew, one inspector

### Phase 2 — Product (2-3 months)
- BIM element linking (IFC GUID on each verified entry)
- Crew passport badges, hiring view
- Delay/rework analytics, weekly progress report export

### Phase 3 — Network (3-6 months)
- Cross-company reputation, subcontractor marketplace view
- AI agent QA checks as verifiers (photo analysis with human confirm)
- Insurance/warranty evidence export

## Success metrics
- Verified progress share (verified / claimed) per site
- Rework rate down, dispute time down
- Crews carrying passports to a second site
