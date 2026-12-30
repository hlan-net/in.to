# in.to Architecture Review

Status: draft review framework. This is a lightweight, agent-oriented way to evaluate an existing project or a proposed implementation against the reference architecture. It is not a certification or safety assessment.

## Default review workflow

Give an agent working in the target project's context the following task:

> Review this project against the in.to reference architecture using review/AGENT_REVIEW.md. Determine its architectural role, assess applicable requirements, cite the available project evidence, and identify gaps and useful next validation steps. Return an assessment report without modifying the project.

Provide the agent with the link or contents of [AGENT_REVIEW.md](AGENT_REVIEW.md) and access to the relevant version of the in.to architecture. The agent may read the target project's documentation, diagrams, source and existing test evidence that the user authorizes it to inspect. A project can be assessed before implementation. Missing evidence is reported as unknown, not invented or automatically marked as a failure.

## Review sequence

1. **Identify the evaluated system.** Establish the version, boundaries, interfaces and intended use.
2. **Classify the role.** Determine whether the project implements IN, TO, both, an enabling component or neither. Do not assume the proposed role is correct.
3. **Map requirements.** Assess only the requirements applicable to the identified roles and declared transport profiles, noting partial alignment and gaps.
4. **Validate evidence.** Separate plans and documentation from code inspection, observed tests and independent reproduction. Suggest suitable validation scenarios.
5. **Report.** Produce a review that the project owner can use for design decisions. Sharing an assessment in the [ecosystem catalogue](../ecosystem/assessments/) is optional.

## Review resources

| Resource | Purpose |
| --- | --- |
| [Agent review task](AGENT_REVIEW.md) | Reusable instructions for an agent reviewing a project |
| [Review questions](questions.md) | Architecture-oriented questions, including embedded feasibility |
| [Validation scenarios](validation.md) | Reusable verification scenarios with expected evidence |
| [Review report template](REPORT_TEMPLATE.md) | Consistent, reviewable assessment output |
| [Validation contribution template](VALIDATION_TEMPLATE.md) | Propose additional reusable validation scenarios |

The architecture's [requirements](../docs/requirements.md) are the source of truth. This review framework is a guide, not an additional set of mandatory requirements. It deliberately does not produce a single compliance score: a critical unresolved trust or safety gap cannot be compensated for by unrelated positive findings.

## Contributing

Contributors may submit assessments using the [ecosystem entry template](../ecosystem/ENTRY_TEMPLATE.md), accompanied by a review report or a link to public evidence. They may also improve questions and contribute new validation scenarios using the template above. Product-specific tests and automation stay with their respective implementations. A generic review tool may be developed independently of this architecture repository.

Keep private project contents private. The agent's report is a draft for the owner, not an authorization to publish it.
