# OctoAcme Project Management Docs

This folder contains OctoAcme's project management process documents. These artifacts provide a consistent, team-wide approach to initiating, planning, executing, releasing, and improving projects. Use this index as the single landing page to find process guidance, templates, checklists, and communication patterns used across OctoAcme.

## Overview

- OctoAcme runs projects through a clear lifecycle: Initiation → Planning → Execution → Release → Close & Retrospective. Initiatives begin with a short Project One-pager to confirm business need, stakeholders, and success metrics; planning converts that into a prioritized backlog, estimates, and a release plan.
- Execution emphasizes small, testable increments managed on a project board (Backlog, Ready, In Progress, In Review, QA, Done). Pull requests are kept small, include linked issues and acceptance criteria, and are gated by CI (tests, linting, and security scans) and at least one approval.
- Roles are explicit: Product Managers own outcomes and success metrics; Project Managers coordinate delivery, risk, and communications; Developers implement features and tests; QA validates acceptance criteria and runs manual or automated checks; Stakeholders provide inputs and approvals. The Roles & Personas doc describes responsibilities and typical communication patterns.
- Communication cadence includes daily standups, weekly delivery syncs, sprint demos, a regular PM+PdM sync, and monthly stakeholder updates. Risks are tracked in a Risk Register with a defined escalation path. Releases follow a checklist (staging smoke tests, release notes, rollback plan) and include post-deploy verifications and incident playbooks.

## Documents

- docs/octoacme-project-management-overview.md
- docs/octoacme-project-initiation.md
- docs/octoacme-project-planning.md
- docs/octoacme-execution-and-tracking.md
- docs/octoacme-release-and-deployment.md
- docs/octoacme-retrospective-and-continuous-improvement.md
- docs/octoacme-risks-and-communication.md
- docs/octoacme-roles-and-personas.md

## How to propose changes

- Use the process doc issue template to propose additions or updates:
  - .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml
- When proposing edits, include: target document, summary of change, rationale, suggested content, and acceptance criteria.

## Maintainers / Contacts

- Maintainers: Project Managers and Process Owners (refer to repository maintainers and project README for current contacts).
- For quick questions or escalation, open an issue using the template above and tag the appropriate PM or Product Lead.
