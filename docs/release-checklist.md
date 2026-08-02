# Release Checklist (OctoAcme)

Purpose: provide an actionable pre-release, deploy, and post-release checklist for small-to-medium releases.

Pre-release (must be completed before deployment)
- [ ] All PRs merged and linked to their issues.
- [ ] CI: all required status checks passed (unit, integration, lint, security scans).
- [ ] Release Manager confirmed release window and communicated to stakeholders.
- [ ] Migration steps identified (if any) and documented.
- [ ] Rollback plan documented and tested on staging.
- [ ] Smoke test plan prepared with owners and acceptance criteria.

Staging verification
- [ ] Deploy to staging (automated pipeline).
- [ ] Run smoke tests in staging; all checks pass.
- [ ] Performance and observability checks completed (basic health, error rate).
- [ ] Security scans or signoff complete.

Go/No‑Go decision
- Release Manager recommends go/no‑go based on staging results and risk register.
- Final approval by Product Lead or designated approver.

Production deploy
- [ ] Deployment executed by Release Manager / DevOps (or automated pipeline triggered).
- [ ] Run post-deploy smoke tests and sanity checks.
- [ ] Monitor metrics for 15–60 minutes (error rate, latency, key business signals).

Post-release
- [ ] Confirm no critical incidents; if incident, follow incident playbook and rollback if needed.
- [ ] Annotate release notes and publish to stakeholders.
- [ ] Capture any immediate action items and create issues (assign owners).
