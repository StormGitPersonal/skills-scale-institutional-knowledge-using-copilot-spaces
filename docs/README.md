# OctoAcme Project Management Documentation

Welcome! This directory contains the complete set of project management process documentation for OctoAcme.

## Quick Start

New to OctoAcme projects? Start with our [Project Management Overview](./octoacme-project-management-overview.md) for a high-level introduction to our approach, principles, and key roles.

## Documentation Index

- [Project Management Overview](./octoacme-project-management-overview.md) — High-level introduction to our approach and principles
- [Project Initiation](./octoacme-project-initiation.md) — How we define problems and kick off projects
- [Project Planning](./octoacme-project-planning.md) — Scope, resources, and milestone planning
- [Execution and Tracking](./octoacme-execution-and-tracking.md) — Build, test, and iterate processes
- [Risks and Communication](./octoacme-risks-and-communication.md) — Risk management and team communication
- [Release and Deployment](./octoacme-release-and-deployment.md) — Deployment and verification procedures
- [Retrospective and Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Learning and improvement practices
- [Roles and Personas](./octoacme-roles-and-personas.md) — Detailed role descriptions and responsibilities

## Our Project Management Approach

OctoAcme operates a structured, lifecycle-based approach to project management that emphasizes clear ownership, iterative delivery, and data-driven decision-making. Our framework is designed to deliver customer value incrementally while maintaining quality and psychological safety across the organization.

### Core Principles

- **Customer-First**: Prioritize customer value and usability in all decisions
- **Iterative Delivery**: Deliver small, testable increments regularly
- **Clear Ownership**: Each project has designated Project Manager and Product Lead roles
- **Data-Informed**: Measure impact and iterate based on evidence
- **Psychological Safety**: Encourage feedback, learning, and continuous improvement

### Project Lifecycle

OctoAcme projects follow a five-phase lifecycle:

1. **Initiation** — Define the problem statement, identify key stakeholders, and establish a high-level timeline. Teams create a lightweight Project One-pager that validates business need and secures go/no-go approval before moving to planning.

2. **Planning** — Refine scope, allocate resources, establish milestones, and map dependencies. Work is broken into shippable increments with clear acceptance criteria, and a prioritized backlog is created.

3. **Execution** — Build features, test rigorously, review code, and iterate based on feedback. Teams follow a defined team rhythm (daily standups, weekly syncs, sprint cycles) and maintain visibility through project boards.

4. **Release** — Deploy to production, verify functionality, and communicate updates to stakeholders. Pre-release requirements include passing CI/security scans, drafted release notes, and a documented rollback plan.

5. **Close & Retrospective** — Capture learnings, document next steps, and celebrate wins. Teams conduct structured retrospectives to identify improvements and create action items for future iterations.

### Key Roles

- **Project Manager** — Coordinates delivery, manages schedules and risks, facilitates meetings, and ensures consistent communication
- **Product Manager** — Defines outcomes, prioritizes the backlog, and measures success metrics
- **Development Team** — Implements features, collaborates on design and quality, writes tests and documentation
- **QA/Testing** — Validates quality and acceptance criteria before release
- **Stakeholders** — Provide inputs, approvals, and feedback throughout the project lifecycle

### Communication Cadence

- **Weekly**: PM + Product Manager alignment sync
- **Twice-Weekly**: Delivery team standups (or as agreed)
- **Monthly**: Stakeholder updates
- **As-Needed**: Escalations and urgent communications

### Quality & Testing

Quality is built into every phase:
- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows
- Security scanning in CI
- Manual QA for feature acceptance when needed

### Risk Management

OctoAcme maintains a Risk Register throughout each project to capture:
- Risk ID, description, impact, and likelihood
- Mitigation plans and owners
- Status updates reviewed weekly

Risks are escalated through three levels as needed: team → PM/Product Lead → Sponsor

## How to Use These Docs

- **For New Team Members**: Start with the Project Management Overview, then explore other docs based on your role and current project phase
- **For Project Kick-offs**: Reference the Project Initiation and Planning guides
- **During Execution**: Use the Execution and Tracking, and Risks and Communication guides for day-to-day operations
- **For Releases**: Follow the Release and Deployment guide
- **Post-Project**: Use the Retrospective guide to capture learnings and improvements

Keep your project charter and status documentation updated in your project repository. Add process-specific docs to `.copilot/` if you want Copilot Spaces to use them as context for team assistance.
