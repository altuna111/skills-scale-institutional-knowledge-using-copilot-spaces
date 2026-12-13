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

## Executive Sponsor

### Role Summary
Executive Sponsors champion strategic initiatives and provide authority for decisions that affect business priorities, major scope, funding, or organizational constraints.

### Responsibilities
- Sponsor the initiative and confirm that it supports business objectives
- Resolve strategic constraints and approve major scope or priority changes
- Support escalations that exceed the authority of the delivery team
- Review outcomes and reinforce accountability for results

### Goals
- Maintain alignment between the project and organizational priorities
- Enable timely decisions for high-impact constraints or changes
- Protect delivery momentum while balancing customer and business value

### Typical Communication
- Milestone reviews and sponsor-level status updates
- Decision escalations involving scope, funding, or priority
- Communications that require executive visibility or sponsorship

### Key Interactions
- Works with the Project Manager on status, risks, dependencies, and decisions requiring sponsorship
- Works with the Product Manager to validate business outcomes and prioritization
- Supports Product, Project, and technical leads when escalations reach the sponsor level

---

## Technical Lead / Engineering Lead

### Role Summary
Technical Leads set and communicate technical direction, guide design decisions, and help the delivery team balance scope, quality, maintainability, and risk.

### Responsibilities
- Lead architecture and technical design decisions
- Identify implementation, integration, security, and scalability risks
- Establish testability and maintainability expectations
- Help Developers estimate work and resolve technical blockers

### Goals
- Deliver reliable and maintainable solutions
- Reduce architectural and integration risk
- Improve engineering consistency and technical decision quality

### Typical Communication
- Technical design and architecture reviews
- Sprint planning and estimation discussions
- Cross-team dependency and delivery-risk reviews

### Key Interactions
- Guides Developers on implementation and technical trade-offs
- Works with the Product Manager on feasibility, sequencing, and scope
- Works with the Project Manager on dependencies, estimates, and escalation risks
- Collaborates with Security, QA, Release, and Data leads on quality and operational requirements

---

## UX / Design Lead

### Role Summary
UX and Design Leads represent customer usability and design consistency across workflows, interfaces, and acceptance expectations.

### Responsibilities
- Define and validate interaction, visual, and accessibility approaches
- Translate customer and research insights into design direction
- Clarify design dependencies and contribute usable acceptance criteria
- Review implemented experiences for alignment with the intended design

### Goals
- Improve usability and customer satisfaction
- Create consistent experiences across features and channels
- Reduce rework caused by unclear or late design decisions

### Typical Communication
- Design reviews and usability validation
- Product discovery and backlog refinement
- Acceptance review and implementation feedback

### Key Interactions
- Works with the Product Manager on customer outcomes, research, and prioritization
- Works with Developers to communicate designs and resolve implementation constraints
- Works with the QA / Test Lead on usability and acceptance expectations
- Helps stakeholders validate designs and trade-offs

---

## QA / Test Lead

### Role Summary
QA and Test Leads define the quality strategy and coordinate the test coverage needed to confirm readiness and acceptance.

### Responsibilities
- Define test scope, environments, and automation priorities
- Coordinate unit, integration, end-to-end, and manual acceptance testing
- Track defects, quality risks, and release-readiness criteria
- Improve testability and feedback loops with delivery teams

### Goals
- Detect defects early and reduce production escapes
- Make quality and release readiness measurable
- Maintain a balanced and automated test strategy

### Typical Communication
- Test planning and defect triage
- Readiness reviews and acceptance demonstrations
- Quality-risk updates in delivery and stakeholder syncs

### Key Interactions
- Works with Developers on testability, defect resolution, and automation
- Works with the Product Manager and UX / Design Lead on acceptance criteria
- Works with the Project Manager on quality risks, dependencies, and release timing
- Works with the Release / DevOps Lead on smoke testing and deployment verification

---

## Release / DevOps Lead

### Role Summary
Release and DevOps Leads coordinate reliable deployment practices, production readiness, and rollback preparation across the release lifecycle.

### Responsibilities
- Maintain deployment automation and release plans
- Coordinate release windows and required approvals
- Prepare rollback, mitigation, and recovery procedures
- Verify production deployment and post-release health

### Goals
- Reduce release risk and recovery time
- Make deployments repeatable and observable
- Improve handoff from delivery to operations and support

### Typical Communication
- Release planning and go/no-go reviews
- Deployment and post-deployment verification updates
- Incident and rollback coordination

### Key Interactions
- Works with Developers and Technical Leads on deployment requirements and readiness
- Works with QA on smoke tests and release acceptance
- Works with the Project Manager on schedules, communications, and escalation
- Works with Support / Operations, Security, and stakeholders on production handoff and impact

---

## Security / Compliance Lead

### Role Summary
Security and Compliance Leads define security and regulatory expectations and help teams reduce risk throughout design, delivery, and release.

### Responsibilities
- Define applicable security and compliance requirements
- Advise on threat, vulnerability, privacy, and risk mitigation
- Review sensitive designs, releases, incidents, and exceptions
- Coordinate required remediation and risk acceptance

### Goals
- Prevent avoidable security and compliance failures
- Integrate controls into routine delivery
- Provide clear, timely guidance on material risks

### Typical Communication
- Security reviews and threat assessments
- Vulnerability and remediation tracking
- Incident escalation and risk-acceptance discussions

### Key Interactions
- Works with Technical Leads and Developers on secure design and implementation
- Works with QA on security test coverage
- Works with the Project Manager on security risks, dependencies, and timelines
- Works with the Executive Sponsor or risk owners on exceptions and sponsor-level escalation

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads turn project outcomes into measurable signals and ensure teams can trust the evidence used for decisions.

### Responsibilities
- Define success metrics and measurement plans
- Specify telemetry and reporting requirements
- Validate data quality and analysis methods
- Interpret results and communicate learning to stakeholders

### Goals
- Establish measurable success criteria
- Increase confidence in delivery and outcome reporting
- Turn project evidence into timely decisions

### Typical Communication
- Metrics and dashboard reviews
- Instrumentation and data-quality planning
- Outcome updates and experiment analysis

### Key Interactions
- Works with the Product Manager to select metrics and validate outcomes
- Works with Developers and Technical Leads on event design and telemetry
- Works with the Project Manager on delivery metrics and reporting
- Works with stakeholders to explain evidence and its implications

---

## Support / Operations Lead

### Role Summary
Support and Operations Leads represent production stability and customer impact, helping teams plan for support, monitoring, incidents, and operational readiness.

### Responsibilities
- Identify operational dependencies and customer-support needs
- Maintain support documentation and escalation knowledge
- Define monitoring, alerting, and handoff expectations
- Coordinate incident response and recurring issue follow-up

### Goals
- Improve operational readiness and customer response
- Reduce recurring issues and support friction
- Shorten incident detection and resolution

### Typical Communication
- Operational readiness and support-readiness reviews
- Production monitoring and incident updates
- Customer-impact and recurring-issue reviews

### Key Interactions
- Works with Developers and Technical Leads on observability and troubleshooting
- Works with QA and Release leads on smoke testing and production handoff
- Works with the Project Manager on rollout risks and operational dependencies
- Works with the Product Manager to prioritize recurring customer issues and corrective work

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

