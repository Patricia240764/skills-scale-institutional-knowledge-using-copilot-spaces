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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators help the delivery team inspect progress, improve flow, and remove impediments. They facilitate team ceremonies without taking ownership of product decisions or delivery commitments.

### Responsibilities
- Facilitate planning, daily coordination, reviews, and retrospectives
- Identify and help remove delivery impediments
- Encourage team collaboration, psychological safety, and continuous improvement
- Support transparent flow and predictable delivery metrics
- Escalate cross-team dependencies and recurring blockers

### Goals
- Improve delivery flow and team effectiveness
- Reduce avoidable delays and recurring impediments
- Build sustainable team practices and shared ownership

### Typical Communication
- Daily standups and sprint or iteration ceremonies
- Impediment logs and retrospective follow-up
- Coordination with Project Managers on cross-team blockers

### Interactions with Existing Roles
- Partners with **Developers** and **QA/Testing** to improve collaboration and remove impediments.
- Works with **Project Managers** to escalate cross-team dependencies and keep plans realistic.
- Supports the **Product Manager** by ensuring prioritization and backlog discussions remain focused and actionable.
- Includes **Stakeholders** in reviews or decisions when facilitated engagement is needed.

---

## Business Analysts

### Role Summary
Business Analysts clarify stakeholder needs and translate business problems into detailed, testable requirements. They help teams maintain a shared understanding from discovery through acceptance.

### Responsibilities
- Gather and validate business and stakeholder requirements
- Document workflows, dependencies, and edge cases
- Refine requirements and acceptance criteria with delivery teams
- Trace requirements to planned outcomes and test coverage
- Identify conflicting needs and facilitate resolution

### Goals
- Improve requirement accuracy and shared understanding
- Reduce ambiguity, rework, and missed acceptance scenarios
- Connect proposed work to measurable business outcomes

### Typical Communication
- Discovery workshops and requirements reviews
- Backlog refinement and acceptance criteria reviews
- Traceability, process, and decision documentation

### Interactions with Existing Roles
- Works with **Product Managers** to clarify outcomes and refine backlog priorities.
- Partners with **Developers** to validate feasibility and resolve implementation questions.
- Collaborates with **QA/Testing** to ensure requirements are testable and acceptance criteria are complete.
- Engages **Project Managers** to surface requirement dependencies and schedule impacts.
- Uses **Stakeholder** input to validate scope and business expectations.

---

## UX and Design Leads

### Role Summary
UX and Design Leads advocate for customer usability, accessibility, and coherent product experiences. They turn user and market insights into interaction decisions that can be implemented and validated.

### Responsibilities
- Lead or coordinate user research and usability validation
- Define interaction patterns, prototypes, and design specifications
- Establish accessibility and inclusive design requirements
- Review implementation for design consistency
- Balance user needs with delivery constraints and technical trade-offs

### Goals
- Improve usability and customer adoption
- Deliver accessible, consistent experiences
- Reduce design rework and late usability findings

### Typical Communication
- Design reviews and usability sessions
- Prototypes, specifications, and accessibility guidance
- Product and technical discovery discussions

### Interactions with Existing Roles
- Partners with **Product Managers** to ground roadmap priorities in customer evidence.
- Works with **Developers** on feasibility, implementation details, and design consistency.
- Collaborates with **QA/Testing** on usability and accessibility acceptance checks.
- Coordinates with **Project Managers** on design dependencies and review timing.
- Validates findings and decisions with **Stakeholders** and representative users.

---

## Security Leads

### Role Summary
Security Leads define and guide the security posture of a project. They identify threats, ensure controls are appropriate, and support teams in addressing security issues without becoming the sole owner of all implementation.

### Responsibilities
- Define security, threat-modeling, and compliance requirements
- Review architectures and major design changes
- Guide remediation of vulnerabilities and security findings
- Coordinate security testing and release readiness checks
- Maintain awareness of regulatory and organizational obligations

### Goals
- Reduce security and compliance risk
- Ensure security is considered throughout delivery
- Improve timely detection and remediation of vulnerabilities

### Typical Communication
- Threat-modeling and architecture reviews
- Security findings, remediation plans, and risk records
- Release and incident escalation discussions

### Interactions with Existing Roles
- Advises **Developers** on secure design and remediation.
- Partners with **QA/Testing** to plan and assess security tests.
- Provides risk guidance to **Project Managers** and **Stakeholders** for delivery decisions.
- Aligns controls and priorities with **Product Managers** and release requirements.

---

## Release Managers

### Role Summary
Release Managers coordinate the activities that make a release safe, reviewable, and operationally ready. They maintain release plans and readiness evidence while deployment implementation remains with the delivery team.

### Responsibilities
- Plan release windows and coordinate release readiness
- Verify that quality, security, and documentation prerequisites are complete
- Coordinate rollback and mitigation plans
- Manage release communications and operational handoffs
- Track release outcomes and post-release verification

### Goals
- Increase release predictability and reliability
- Reduce deployment surprises and recovery time
- Provide clear readiness and ownership for each release

### Typical Communication
- Release readiness reviews and deployment coordination
- Release notes, rollback plans, and stakeholder announcements
- Post-deployment verification updates

### Interactions with Existing Roles
- Works with **Developers** on build, deployment, and rollback readiness.
- Confirms acceptance and quality evidence with **QA/Testing**.
- Coordinates schedule and stakeholder communications with **Project Managers**.
- Aligns release scope and impact messaging with **Product Managers** and **Stakeholders**.

---

## Support and Operations Representatives

### Role Summary
Support and Operations Representatives represent production operations and customer support needs. They help ensure that delivered changes are observable, supportable, and prepared for real-world use.

### Responsibilities
- Identify operational, support, and observability requirements
- Review runbooks, monitoring, escalation paths, and known limitations
- Validate support readiness and customer communication needs
- Capture recurring issues and operational feedback
- Participate in incident response and post-release learning

### Goals
- Improve service reliability and supportability
- Shorten detection and resolution time for operational issues
- Feed production experience back into product and delivery improvements

### Typical Communication
- Operational readiness reviews and runbook updates
- Incident triage and post-incident reviews
- Support trends and customer-impact reports

### Interactions with Existing Roles
- Partners with **Developers** and **QA/Testing** on observability, diagnostics, and production acceptance.
- Works with **Project Managers** to coordinate readiness and escalation.
- Shares customer-impact evidence with **Product Managers** for prioritization.
- Helps **Stakeholders** and customer-facing teams understand known issues and operational status.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

