# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Core Delivery Roles

### Developers

#### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

#### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

#### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

#### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

#### Interaction with Other Roles
- **Technical Lead/Architect**: Receive architectural guidance and mentorship
- **QA/Testing Lead**: Collaborate on test strategy and acceptance criteria
- **DevOps/Release Engineer**: Coordinate on deployment and operational concerns
- **Product Managers**: Clarify requirements and acceptance criteria
- **Project Managers**: Report progress and blockers

---

### Product Managers

#### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

#### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

#### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

#### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

#### Interaction with Other Roles
- **Project Managers**: Align on timeline and release planning
- **Developers**: Clarify requirements and validate solutions
- **UX/Design Lead**: Define user experience and validate usability
- **QA/Testing Lead**: Define acceptance criteria and success metrics
- **Technical Lead/Architect**: Discuss technical feasibility and trade-offs

---

### Project Managers

#### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

#### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

#### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

#### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

#### Interaction with Other Roles
- **Product Managers**: Align on priorities and roadmap
- **Technical Lead/Architect**: Track technical feasibility and blockers
- **QA/Testing Lead**: Monitor quality metrics and release readiness
- **Stakeholders/Sponsors**: Provide executive updates and escalations
- **All team members**: Facilitate standups and planning ceremonies

---

## Extended Support Roles

### QA/Testing Lead

#### Role Summary
QA/Testing Leads own the quality assurance strategy and ensure that features meet acceptance criteria and quality standards before release. They work closely with developers and product managers to define testability requirements and validate solutions.

#### Responsibilities
- Define and maintain QA strategy and test plans for projects
- Design and execute test cases (unit, integration, end-to-end)
- Advocate for testability in design and code reviews
- Collaborate on acceptance criteria and Definition of Done
- Identify quality risks and blockers
- Manage test automation and CI testing infrastructure

#### Goals
- Deliver high-quality features that meet user expectations
- Prevent regressions and critical bugs in production
- Reduce manual testing effort through automation
- Provide confidence in release readiness

#### Typical Communication
- Sprint planning and acceptance criteria refinement
- Test results and quality dashboards
- Bug reports and regression findings
- Release readiness sign-off

#### Interaction with Other Roles
- **Developers**: Partner on test coverage and testability concerns
- **Product Managers**: Validate that solutions meet user needs and acceptance criteria
- **Project Managers**: Provide quality metrics and release readiness input
- **DevOps/Release Engineer**: Coordinate test execution and CI/CD validation
- **Technical Lead/Architect**: Assess testability of architectural decisions

---

### Technical Lead/Architect

#### Role Summary
Technical Leads guide engineering teams on architectural decisions, manage technical debt, and ensure solutions are scalable, maintainable, and aligned with long-term technical vision.

#### Responsibilities
- Define and communicate technical architecture and design patterns
- Conduct architecture reviews and guide design discussions
- Identify and track technical debt
- Mentor developers and guide code quality standards
- Assess technical risks and propose mitigations
- Champion best practices (testing, documentation, observability)

#### Goals
- Build scalable, maintainable systems
- Balance feature velocity with code quality
- Reduce long-term maintenance burden
- Foster a high-performing engineering culture

#### Typical Communication
- Technical design reviews and architecture discussions
- Code review feedback and guidance
- Tech debt tracking and prioritization
- Engineering roadmap and capability planning

#### Interaction with Other Roles
- **Developers**: Guide technical decisions and mentor on best practices
- **Project Managers**: Provide technical feasibility assessments and effort estimates
- **Product Managers**: Influence trade-offs between features and technical health
- **DevOps/Release Engineer**: Collaborate on deployment patterns and operational concerns
- **QA/Testing Lead**: Assess testability and quality implications of architectural choices

---

### UX/Design Lead

#### Role Summary
UX/Design Leads own the user experience strategy and ensure that solutions are usable, accessible, and aligned with brand standards. They bridge customer needs with development teams and validate design decisions through research and testing.

#### Responsibilities
- Define user experience strategy and design principles
- Create wireframes, prototypes, and design specifications
- Conduct user research and usability testing
- Advocate for accessibility and inclusive design
- Collaborate on feature prioritization based on user value
- Design system and component library maintenance

#### Goals
- Deliver intuitive, accessible user experiences
- Reduce user friction and support burden
- Build consistent, scalable design systems
- Maximize user satisfaction and adoption

#### Typical Communication
- Design reviews and feedback sessions
- User research findings and insights
- Design specifications and component documentation
- Usability testing results

#### Interaction with Other Roles
- **Product Managers**: Validate user needs and feature prioritization
- **Developers**: Provide design specifications and guidance on implementation
- **QA/Testing Lead**: Define usability acceptance criteria
- **Project Managers**: Include design time in project planning
- **Stakeholders**: Present design rationale and user research findings

---

### Security Engineer

#### Role Summary
Security Engineers manage security requirements, threat assessments, and code reviews to ensure solutions protect customer data and maintain organizational security standards. They work proactively to reduce vulnerabilities and establish secure development practices.

#### Responsibilities
- Define security requirements and threat models for projects
- Conduct security code reviews and vulnerability assessments
- Establish secure development practices and guidelines
- Manage security scanning and penetration testing
- Identify and prioritize security risks and mitigations
- Provide security training and coaching to development teams

#### Goals
- Prevent security breaches and data exposure
- Build security into the development lifecycle
- Maintain compliance with regulatory requirements
- Foster a security-conscious engineering culture

#### Typical Communication
- Security requirements in acceptance criteria
- Vulnerability reports and remediation plans
- Security incident investigations and lessons learned
- Security training and best practices documentation

#### Interaction with Other Roles
- **Developers**: Provide guidance on secure coding practices
- **Product Managers**: Define security requirements and trade-offs
- **Project Managers**: Include security reviews in release checklist
- **QA/Testing Lead**: Coordinate security testing and vulnerability scanning
- **Technical Lead/Architect**: Review architectural security implications

---

### DevOps/Release Engineer

#### Role Summary
DevOps/Release Engineers manage infrastructure, CI/CD pipelines, and deployments to enable reliable, frequent releases. They ensure systems are observable, resilient, and optimized for performance.

#### Responsibilities
- Design and maintain CI/CD pipelines and automation
- Manage infrastructure and deployment environments
- Establish monitoring, alerting, and observability practices
- Coordinate deployments and rollback procedures
- Optimize system performance and reliability
- Manage infrastructure as code and configuration management

#### Goals
- Enable fast, safe, frequent releases
- Minimize deployment risk and downtime
- Maximize system reliability and performance
- Reduce manual, error-prone operational tasks

#### Typical Communication
- Deployment schedules and procedures
- Infrastructure and performance metrics
- Incident response and post-mortems
- CI/CD pipeline improvements and automation

#### Interaction with Other Roles
- **Developers**: Provide deployment infrastructure and CI/CD tooling
- **QA/Testing Lead**: Coordinate test environments and automation
- **Technical Lead/Architect**: Collaborate on deployment patterns and scalability
- **Project Managers**: Coordinate deployment windows and release timing
- **Product Managers**: Provide usage metrics and performance data

---

### Business Analyst

#### Role Summary
Business Analysts bridge the gap between business needs and technical solutions. They gather requirements, clarify user stories, and validate that solutions address business problems and deliver measurable value.

#### Responsibilities
- Gather and document business requirements
- Analyze and clarify user stories and acceptance criteria
- Conduct stakeholder interviews and document decisions
- Validate solutions against business objectives
- Identify process improvements and efficiency gains
- Document workflows and system behavior

#### Goals
- Ensure solutions address real business problems
- Reduce rework due to misunderstood requirements
- Maximize ROI and business value delivery
- Improve cross-functional understanding

#### Typical Communication
- Requirements documentation and specifications
- User story refinement sessions
- Stakeholder interviews and findings
- Solution validation reports

#### Interaction with Other Roles
- **Product Managers**: Refine requirements and acceptance criteria
- **Developers**: Clarify technical requirements and constraints
- **Project Managers**: Identify dependencies and sequencing
- **Stakeholders**: Validate business needs and success metrics
- **QA/Testing Lead**: Define business-aligned acceptance criteria

---

### Stakeholder/Sponsor

#### Role Summary
Stakeholders and Sponsors provide strategic direction, business context, and approval authority. They represent business interests, manage executive visibility, and ensure projects align with organizational strategy.

#### Responsibilities
- Define business objectives and success metrics
- Approve project scope, budget, and timeline
- Provide strategic direction and business context
- Escalate and resolve blockers impacting delivery
- Monitor project health and risk status
- Communicate progress to executive leadership

#### Goals
- Ensure projects deliver business value and ROI
- Maintain alignment with organizational strategy
- Manage risk and minimize business impact
- Support project team success

#### Typical Communication
- Monthly status reviews and dashboards
- Executive briefings and announcements
- Approval of major changes or escalations
- Decision on trade-offs and resource allocation

#### Interaction with Other Roles
- **Project Managers**: Receive status updates and escalations
- **Product Managers**: Provide business direction and success metrics
- **All team members**: Understand business context and objectives

---

### Scrum Master/Agile Coach

#### Role Summary
Scrum Masters/Agile Coaches facilitate agile ceremonies, remove blockers, and coach teams on agile practices and continuous improvement. They help teams self-organize and optimize their delivery process.

#### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Remove blockers and impediments to team progress
- Coach team on agile principles and practices
- Track and communicate team velocity and metrics
- Facilitate continuous improvement initiatives
- Protect team focus from external interruptions

#### Goals
- Enable team self-organization and accountability
- Optimize team velocity and delivery efficiency
- Foster continuous improvement mindset
- Reduce process friction and waste

#### Typical Communication
- Sprint ceremonies and facilitation
- Velocity reports and burndown charts
- Retrospective action items and follow-up
- Agile coaching and best practices

#### Interaction with Other Roles
- **Project Managers**: Support project planning and tracking
- **Developers**: Remove blockers and optimize workflow
- **Product Managers**: Facilitate backlog refinement and prioritization
- **All team members**: Coach on agile practices and ceremonies

---

## How These Personas Are Used

### In Project Initiation
- Identify which personas are needed for a specific project
- Assign team members to roles based on skills and availability
- Clarify role interactions and decision-making authority

### In Project Planning
- Ensure all critical roles are represented in planning activities
- Define responsibilities for each persona in the project context
- Establish communication channels and cadence for each role

### In Daily Execution
- Reference persona responsibilities for accountability
- Use interaction maps to facilitate cross-functional collaboration
- Clarify ownership when decisions need to be made

### In Copilot Spaces
- Use persona definitions as context for role-specific guidance
- Frame scenarios and sample interactions using persona perspectives
- Provide tailored recommendations based on persona responsibilities

---

## Cross-Functional Collaboration Framework

### Key Collaboration Points

| Phase | Primary Owner | Key Collaborators | Deliverable |
|-------|---------------|-------------------|-------------|
| Initiation | Stakeholder/Sponsor + Product Manager | Project Manager, Business Analyst | Project One-pager, Stakeholder Alignment |
| Planning | Product Manager + Technical Lead | Project Manager, Developers, QA Lead | Backlog, Release Plan, Risk Register |
| Design | UX/Design Lead + Technical Lead | Developers, Product Manager, Security Engineer | Design Specs, Architecture Review |
| Development | Developers | Technical Lead, QA Lead, DevOps Engineer | Code, Tests, PR Review |
| Quality | QA/Testing Lead | Developers, Product Manager, DevOps Engineer | Test Results, Release Readiness |
| Release | DevOps/Release Engineer | QA Lead, Technical Lead, Project Manager | Deployment, Release Notes, Verification |
| Retrospective | Scrum Master/Project Manager | All team members | Learnings, Action Items, Improvements |

### Communication Cadence

- **Daily**: Standup (all team members)
- **Bi-weekly**: Sprint Planning and Review (Developers, QA, Tech Lead, Product Manager, Scrum Master)
- **Weekly**: Technical Design Reviews (Developers, Technical Lead, QA Lead, Security Engineer)
- **Weekly**: Product Sync (Product Manager, Project Manager, Business Analyst, Stakeholder)
- **Weekly**: Risk/Status Update (Project Manager, all leads, Stakeholder)
- **Monthly**: Stakeholder Briefing (Project Manager, Product Manager, Stakeholder)
- **End of Sprint**: Retrospective (all team members, Scrum Master)

---

## Using These Definitions in Exercises

- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Reference persona responsibilities to clarify accountability in complex scenarios.
- Use the interaction maps to understand cross-functional dependencies and communication needs.
