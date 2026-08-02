# OctoAcme Project Management Docs

This README centralizes OctoAcme's project management process documents. Use this index to find the canonical playbooks, templates, and role definitions that guide how OctoAcme initiates, plans, executes, releases, and learns from work.

Docs index
- [octoacme-project-management-overview.md](./octoacme-project-management-overview.md) — Overview: purpose, principles, roles, and lifecycle
- [octoacme-project-initiation.md](./octoacme-project-initiation.md) — Project Initiation Guide: one-pager, decision gate, and kickoff checklist
- [octoacme-project-planning.md](./octoacme-project-planning.md) — Project Planning: backlog template, planning activities, and risk management
- [octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md) — Execution & Tracking: team rhythm, workflows, QA, and reporting
- [octoacme-release-and-deployment.md](./octoacme-release-and-deployment.md) — Release & Deployment: release types, pre-release checklist, and rollback playbook
- [octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md) — Retrospectives: running retros, action items, and tracking
- [octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md) — Risks & Communication: risk register, stakeholder updates, and escalation paths
- [octoacme-roles-and-personas.md](./octoacme-roles-and-personas.md) — Roles & Personas: responsibilities for PM, PdM, developers, QA

Overview of OctoAcme project management processes
OctoAcme follows a lightweight stage-based process that moves work from initiation to close with clear artifacts and decision gates. Initiation focuses on a one-pager that documents the problem, objectives, success metrics, stakeholders, and a go/no‑go decision. Once approved, initiatives enter planning where teams break work into prioritized, shippable backlog items, estimate effort, define a Definition of Done (DoD), map milestones and dependencies, and capture risks in a simple Risk Register.

Execution emphasizes iterative delivery, small, reviewable pull requests, and an automated-first quality gate. Teams use a project board with standard columns (Backlog → Ready → In Progress → In Review → QA → Done) and follow a PR workflow that links PRs to issues and acceptance criteria. CI runs tests, linting, and security scans before reviews; daily standups, weekly delivery syncs, and regular demos keep progress visible and surface blockers early. Cross-team dependencies and blockers are escalated through a defined three-level path so business-impacting issues are addressed quickly.

Roles, communication, and quality assurance
Roles and responsibilities are explicitly defined so ownership is clear: Product Managers (PdM) define outcomes and prioritize work; Project Managers (PM) coordinate schedules, risks, and communications; Developers implement features and maintain tests and docs; QA validates acceptance criteria through test plans, smoke tests, and manual verification when needed; Stakeholders provide input and approvals. Communication cadence includes daily standups, weekly PM/PdM syncs, monthly stakeholder updates, and ad-hoc escalations for incidents.

Quality assurance is built into the workflow: unit and integration tests are required for new logic, CI runs automated checks and security scans, and teams perform smoke tests for critical flows before and after deployment. Releases follow a pre-release checklist (staging verification, rollback plan, release notes) and include a documented incident/rollback playbook. Retrospectives capture actionable improvements, which are tracked in the backlog and reviewed in regular PM syncs to drive continuous improvement.

Usage and contribution
- Copy templates from docs/ when creating new projects.
- Keep this README updated when adding or renaming process documents.
- To propose changes to a process doc, open an issue using the "Add Content to Project Management Process Docs" template and submit a PR referencing that issue.
