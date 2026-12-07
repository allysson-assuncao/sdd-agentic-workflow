# Proposal: <Change Title>

> **Change ID:** `<change-id>` | **Status:** draft | **Created:** YYYY-MM-DD

## Context
Problem statement, goal, and motivation in one concise paragraph.

## Scope
- **In:** Deliverables explicitly included in this change.
- **Out:** Related items explicitly excluded to prevent scope creep.

## Invariants & Contracts
- API, schema, domain, or compatibility invariants that must hold.

| File | Action | Notes |
| :--- | :--- | :--- |
| `path/to/file` | Modify / Create / Delete | Brief impact note |

## Acceptance Criteria
- [ ] Verifiable criterion 1 (objective outcome or Given-When-Then)
- [ ] Verifiable criterion 2

## Security & Test Plan
- **Security:** Input validation, secret isolation (env vars only), and auth/access-control impact (or `N/A`).
- **Happy Path:** Core scenarios and test type (unit/integration/e2e).
- **Edge Cases:** Boundary, invalid input, and failure scenarios.
- **Verification Command:** `<test command>`

## Risks & Spec Deltas
- **Risks & Mitigations:** Main technical or rollout risk and mitigation.
- **Spec Updates:** `specs/<target>-delta.md` (existing spec) or `specs/<new-domain>.md` (new domain), or `None`.
