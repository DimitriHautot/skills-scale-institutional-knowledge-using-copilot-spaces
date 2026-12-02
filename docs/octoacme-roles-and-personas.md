# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with Product Managers and Project Managers to implement features that meet acceptance criteria and quality standards.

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
- Weekly alignment with Project Managers and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

### Interactions
- Partner with the **Executive Sponsor / Business Owner** on strategic outcomes and major scope or funding decisions.
- Work with the **Product Owner / Business Representative** to translate business priorities and user needs into acceptance criteria.
- Coordinate with the **Technical Lead** and Developers on feasibility and delivery trade-offs.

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

### Interactions
- Facilitate governance and escalation with the **Executive Sponsor / Business Owner**.
- Translate priorities and outcomes with Product Managers and the **Product Owner / Business Representative** into plans and schedules.
- Coordinate technical dependencies with the **Technical Lead**, operational readiness with the **Service / Operations Owner**, and stakeholder adoption with the **Change Management / Communications Lead**.
- Record specialist risks and required approvals involving **Security, Privacy, and Compliance Leads** and **Data Owners / Stewards**.

---

## Executive Sponsor / Business Owner

### Role Summary
The Executive Sponsor / Business Owner owns the project's business outcome, provides organizational support, and makes or delegates decisions that are beyond the project team's authority.

### Responsibilities
- Secure funding, executive support, and organizational commitment
- Define or approve strategic outcomes and success measures
- Resolve escalations involving major scope, budget, or risk
- Delegate decision-making where appropriate while retaining accountability

### Goals
- Realize intended business value and benefits
- Remove organizational barriers and resolve material conflicts
- Ensure delivery decisions remain aligned with strategic commitments

### Typical Communication
- Governance reviews and executive briefings
- Strategic outcome and funding decisions
- Escalations routed by the Project Manager

### Interactions
- Align with the **Product Manager** on outcomes and success metrics, and with the **Product Owner / Business Representative** on priority trade-offs.
- Work with the Project Manager on governance, major risks, and escalation paths.
- Use specialist recommendations from Security, Compliance, Technical, and Operations roles to make informed funding or risk decisions.

---

## Product Owner / Business Representative

### Role Summary
The Product Owner / Business Representative represents user and business needs and makes day-to-day value and requirement trade-offs.

### Responsibilities
- Clarify business requirements and user needs
- Prioritize requirements and acceptance criteria
- Make or recommend scope and value trade-offs
- Confirm that delivered solutions meet agreed business expectations

### Goals
- Keep the solution aligned with customer and business value
- Provide timely, well-informed requirement decisions
- Reduce ambiguity about intended outcomes and acceptance

### Typical Communication
- Backlog and acceptance-criteria reviews
- Discovery sessions with users and stakeholders
- Delivery alignment with Product Managers and engineering leads

### Interactions
- Partner with the Product Manager on the product vision and outcomes.
- Work with Developers and the Technical Lead to clarify requirements and assess feasible trade-offs.
- Coordinate with the Project Manager on scope impacts and with the Executive Sponsor on changes affecting strategic commitments.
- Collaborate with the Change Management / Communications Lead and Service / Operations Owner to prepare users and operators for adoption.

---

## Technical Lead / Solution Architect

### Role Summary
The Technical Lead / Solution Architect guides technical direction, architecture, integrations, and technical risk decisions.

### Responsibilities
- Set or advise on architecture and implementation direction
- Identify and mitigate technical risks and dependencies
- Guide technical estimates and sequencing
- Ensure designs meet quality, scalability, reliability, and maintainability expectations

### Goals
- Produce a coherent, maintainable technical solution
- Resolve technical blockers and prevent avoidable rework
- Balance delivery constraints with long-term quality

### Typical Communication
- Design and architecture reviews
- Technical planning and dependency discussions
- Risk reviews with the Project Manager

### Interactions
- Collaborate with the Project Manager on sequencing, estimates, and dependencies.
- Work with Developers and delivery contributors on implementation and code reviews.
- Coordinate with Security, Privacy, Compliance, and Operations roles on controls and readiness.
- Partner with Product Managers and the Product Owner on feasible delivery choices.

---

## Security / Privacy / Compliance Lead

### Role Summary
The Security / Privacy / Compliance Lead identifies applicable controls and risks and confirms that required reviews and evidence are complete.

### Responsibilities
- Identify security, privacy, and compliance requirements
- Advise on mitigations, controls, and acceptable residual risk
- Confirm required assessments, approvals, or evidence
- Raise unresolved material risks through the project governance process

### Goals
- Prevent avoidable security and compliance exposure
- Make required controls clear and actionable
- Ensure evidence and approvals are available before release

### Typical Communication
- Threat, privacy, and compliance reviews
- Control and remediation planning
- Risk escalations and release-readiness checks

### Interactions
- Advise Developers and the Technical Lead during design and implementation.
- Coordinate with the Data Owner / Steward on data protections and governance.
- Work with the Service / Operations Owner on operational controls and monitoring.
- Provide risk findings to the Project Manager for the risk register and escalate material decisions to the Executive Sponsor or governance forum.

---

## Change Management / Communications Lead

### Role Summary
The Change Management / Communications Lead prepares affected users and organizations to adopt and sustain the change.

### Responsibilities
- Assess stakeholder and organizational impacts
- Plan stakeholder engagement and communications
- Coordinate training and adoption activities
- Track adoption readiness and unresolved change risks

### Goals
- Increase adoption and reduce resistance
- Ensure users understand what changes and when
- Surface change impacts early enough to address them

### Typical Communication
- Stakeholder maps and communications plans
- Training and adoption-readiness updates
- Change-risk discussions in project status reviews

### Interactions
- Coordinate with the Project Manager on milestones, dependencies, and change risks.
- Work with the Product Manager and Product Owner on user outcomes and release messaging.
- Partner with the Service / Operations Owner on handoff and support readiness.
- Feed stakeholder concerns and adoption risks to the Executive Sponsor when broader organizational decisions are needed.

---

## Service / Operations Owner

### Role Summary
The Service / Operations Owner defines operational requirements and owns support, monitoring, and service readiness before and after launch.

### Responsibilities
- Define support, monitoring, maintenance, and operating requirements
- Review operational readiness and acceptance criteria
- Own or coordinate post-launch operational support and incident follow-up
- Participate in release and transition decisions

### Goals
- Deliver a supportable and observable service
- Reduce operational surprises and release instability
- Establish clear ownership after delivery

### Typical Communication
- Operational readiness and release reviews
- Support and monitoring handoffs
- Incident, maintenance, and service improvement updates

### Interactions
- Work with the Technical Lead and Developers on reliability, monitoring, support, and deployment requirements.
- Coordinate with Security / Privacy / Compliance Leads on operational controls.
- Partner with the Change Management / Communications Lead on support communications and user readiness.
- Raise unresolved readiness risks to the Project Manager and Executive Sponsor.

---

## Data Owner / Steward

### Role Summary
The Data Owner / Steward clarifies data meaning, quality, access, retention, and governance requirements for project data.

### Responsibilities
- Define data definitions and accountable data ownership
- Identify quality, access, retention, and lineage requirements
- Approve or advise on data-use decisions within the role's authority
- Coordinate issue resolution for data quality and governance risks

### Goals
- Improve data quality and consistency
- Maintain appropriate access and regulatory controls
- Prevent ambiguity or misuse of project data

### Typical Communication
- Data design and governance reviews
- Data-quality and access-risk updates
- Stewardship decisions and escalation documentation

### Interactions
- Coordinate with Product Owners and stakeholders on data meaning and business use.
- Work with Developers and the Technical Lead on implementation and data quality controls.
- Partner with Security / Privacy / Compliance Leads on access, retention, and regulatory requirements.
- Provide unresolved data decisions or risks to the Project Manager and applicable sponsor or governance forum.

---

## Role Boundaries and Combined Responsibilities

One person may hold multiple roles on a smaller project, but accountability must remain explicit for each responsibility. Teams should assign a named owner for each decision, risk, approval, and handoff, even when the same person serves in multiple roles. Where roles overlap, document the decision boundary, escalation route, and expected handoff in the project plan or decision log.

Adding these personas improves project outcomes by making ownership more visible, reducing duplicated effort, clarifying who resolves escalations, and ensuring technical, operational, security, data, and change concerns are represented throughout the project lifecycle.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- When adapting the definitions to a real project, name accountable individuals and confirm decision, escalation, and handoff boundaries with stakeholders.
