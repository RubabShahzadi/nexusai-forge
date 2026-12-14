
# NexusAI Forge

### A Reusable, Evidence-Driven Multi-Agent Engineering Factory

NexusAI Forge is a multi-agent engineering environment designed to coordinate specialized AI coding agents through structured planning, implementation, independent review, and evidence-based delivery.

The factory emphasizes reliable software, clear ownership, reproducible verification, secure engineering, and accountable collaboration.

## Vision

Build a reusable engineering factory where specialized agents collaborate to transform verified requirements into working, tested, documented software with minimal coordination overhead.

## Agent Architecture

| Agent | Responsibility | Primary Output |
|---|---|---|
| Planner | Analyzes requirements, risks, dependencies, and task ownership | Actionable engineering plan |
| Developer | Implements assigned work and performs technical verification | Tested implementation and handoff |
| Reviewer | Independently examines changes, risks, and test evidence | Review findings and verdict |

## Engineering Workflow

```mermaid
flowchart TD
    A[Requirements Intake] --> B[Planner: Analyze and Decompose]
    B --> C[Developer: Implement and Test]
    C --> D[Reviewer: Independent Verification]
    D --> E{Review Passed?}
    E -->|No| F[Developer: Correct Findings]
    F --> D
    E -->|Yes| G[Integration and Delivery]
    G --> H[Documented, Verified Software]
```

## Core Principles

- Evidence over assumptions.
- Independent implementation and review.
- Explicit ownership and acceptance criteria.
- Reproducible tests and verification.
- Secure and maintainable engineering.
- Transparent handoffs and unresolved risks.
- Respect for execution and deployment constraints.

## Repository Structure

```text
nexusai-forge/
├── mandates/
│   ├── developer.md
│   ├── planner.md
│   └── reviewer.md
├── FACTORY.md
└── README.md
```

## Factory Documentation

- [Factory Architecture and Workflow](FACTORY.md)
- [Developer Mandate](mandates/developer.md)
- [Planner Mandate](mandates/planner.md)
- [Reviewer Mandate](mandates/reviewer.md)

## Collaboration Contract

Every task follows a structured handoff containing:

1. Objective and acceptance criteria.
2. Responsible owner and task status.
3. Files created or modified.
4. Implementation or review summary.
5. Commands executed and actual results.
6. Known limitations and unresolved issues.
7. Next required action.

No agent may claim successful verification without supporting evidence.

## Quality and Verification

The factory evaluates:

- Functional correctness.
- Test coverage and reproducibility.
- Security and input validation.
- Error handling and edge cases.
- Integration and compatibility.
- Build and deployment readiness.
- Documentation and handoff completeness.

A review verdict must reflect the actual evidence available. Tool failures and incomplete checks must never be represented as successful verification.

## Operational Readiness

The factory is designed to respect project-specific execution, environment, and network constraints.

A deliverable is not considered ready until its applicable acceptance criteria are satisfied, blocking findings are resolved, and the required build and execution path has been verified.

## Current Status

The initial three-agent architecture, generic mandates, and factory operating documentation have been established.

Further implementation, integration, execution testing, and delivery evidence will be documented as the factory evolves.

## License

License to be determined.
