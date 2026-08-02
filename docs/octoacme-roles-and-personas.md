# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional personas and roles (proposed additions)

### Release Manager
- Responsibilities:
  - Own coordination of releases (scheduling windows, release checklist, stakeholder comms).
  - Maintain and run the release checklist; coordinate final go/no‑go decision with Product and QA.
  - Coordinate rollback or mitigation if post-release issues appear.
- Interactions:
  - Works closely with PM (scheduling & scope), DevOps/Platform (pipeline execution), QA (release verification), and Customer Success / Stakeholder Liaison (announcements).

### Technical Program Manager (TPM)
- Responsibilities:
  - Coordinate large, cross-team technical efforts and dependencies.
  - Track timeline and remove cross-team blockers; maintain dependency map.
  - Run escalations for cross-team resource conflicts.
- Interactions:
  - Partners with Project Manager and engineering leads; escalates to PM or Product Lead when decisions or trade-offs are required.

### DevOps / Platform Engineer
- Responsibilities:
  - Own CI/CD, deployment automation, infrastructure-as-code, observability, and runbooks.
  - Implement and maintain rollback processes and test environments.
- Interactions:
  - Collaborates with Developers (integration/ops), Release Manager (deploys), QA (test infra), and Security Lead (compliance checks).

### UX Researcher / Design Lead
- Responsibilities:
  - Run discovery and validation research; synthesize user insights.
  - Validate design hypotheses and acceptance criteria from a usability perspective.
- Interactions:
  - Works with Product Managers (requirements), Developers (implementation), and Customer Success (user feedback).

### Security / Privacy Lead
- Responsibilities:
  - Assess security and privacy risks; own security reviews and compliance actions.
  - Define required mitigations and acceptance criteria for security-related work.
- Interactions:
  - Engages with DevOps (scans), Developers (remediation), TPM/PM (risk trade-offs), and Incident Response when needed.

### Customer Success / Stakeholder Liaison
- Responsibilities:
  - Represent customer needs and coordinate stakeholder communications pre/post-release.
  - Gather adoption feedback and surface support trends.
- Interactions:
  - Partners with PM and Product to prioritize customer issues, and with Release Manager to coordinate communications.

For each new role, include:
- A short responsibilities paragraph
- Primary collaborators (one-line)
- Primary escalation path (one-line)
- Typical artifacts they own (checklists, runbooks, stakeholder notes)
