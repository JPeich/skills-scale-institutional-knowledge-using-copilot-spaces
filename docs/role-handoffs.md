# Role Handoffs & Interaction Template

Purpose: make handoffs explicit and reduce ambiguity.

Template (one section per handoff)
- From role: (e.g., Developer)
- To role: (e.g., QA)
- Trigger: (what event starts the handoff: e.g., PR merged into feature branch; feature flagged to QA)
- Expected artifact(s): (PR, test plan, checklist, release notes)
- Acceptance criteria: (what must be true for the receiving role to start work)
- Escalation path: (who to contact if acceptance criteria not met)

Examples:
- Developer → QA
  - Trigger: PR merged to integration branch
  - Artifacts: automated tests, test plan, feature doc, deployment instructions
  - Acceptance criteria: tests pass locally & CI, feature demo ready
  - Escalation: notify engineering lead → TPM

- Release Manager → Customer Success
  - Trigger: Release scheduled for production
  - Artifacts: release notes, communication plan
  - Acceptance criteria: message approved, stakeholder list confirmed
  - Escalation: notify Product Lead
