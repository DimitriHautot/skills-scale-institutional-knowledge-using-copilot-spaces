# OctoAcme Project Management Docs

This README is the entry point to OctoAcme's project management guidance. The documents below describe the project lifecycle, the people and practices involved, and the artifacts used to keep work aligned and visible.

## Project lifecycle at a glance

OctoAcme moves work through initiation, planning, execution, release, and closeout/retrospective. Initiation validates the business need and desired outcomes, identifies stakeholders and a champion, and captures success measures, a high-level timeline, initial risks, and resource needs in a Project One-pager. Once stakeholders agree on priority and team availability is confirmed, planning turns the initiative into a prioritized, estimated backlog with acceptance criteria, a Definition of Done, identified dependencies, and a release and milestone plan.

During execution, teams track work on a project board from Backlog and Ready through In Progress, In Review, QA, and Done. Project Managers coordinate delivery, schedules, risks, dependencies, and communications; Product Managers define outcomes, prioritize the backlog, and measure results; developers build and test the work; and QA/testing validates quality and acceptance criteria. Stakeholders contribute input and approvals. Regular standups, PM–Product Manager syncs, weekly delivery updates, and milestone demos keep progress visible. Risks are recorded, assigned owners and mitigations, reviewed regularly, and escalated from the team through the PM and Product Lead to the sponsor when needed.

Quality assurance is continuous: new logic receives unit tests, integration and end-to-end smoke tests are used where appropriate, and CI runs automated tests, linting, and security scans. Pull requests should be small where possible, link the relevant issue and acceptance criteria, and receive at least one approval (or follow the team's defined policy) before merging. Before production deployment, teams confirm acceptance criteria, passing checks, release notes, smoke tests, and a rollback or mitigation plan; they verify staging and production after deployment and communicate the release to stakeholders and support.

After each sprint, release, or significant milestone—and after incidents when appropriate—the team reflects on what went well and what can improve. It prioritizes a small number of actionable improvements, assigns each an owner and due date, and follows up on progress so learning feeds into the backlog and future delivery.

## Documents

- [Project Management Overview](octoacme-project-management-overview.md) — principles, lifecycle, roles, key artifacts, and communication cadence.
- [Project Initiation Guide](octoacme-project-initiation.md) — validation, alignment, One-pager, and the decision gate for planning.
- [Project Planning](octoacme-project-planning.md) — kickoff, backlog, estimates, Definition of Done, release planning, risks, and dependencies.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — team rhythm, project board workflow, pull requests, testing, metrics, and blocker escalation.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — risk register, stakeholder updates, incident communication, and escalation paths.
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — release readiness, deployment checks, rollback, and release notes.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — retrospective structure and tracking improvement actions.
- [Personas and Roles](octoacme-roles-and-personas.md) — responsibilities, goals, and typical communication for developers, Product Managers, and Project Managers.
