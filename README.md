# AI Enablement Method

A developing method for applying different pathways to AI use cases by connecting governance, organizational readiness, and specific use-case requirements. It includes a seven-step pathway for clearly scoped tasks and early pilots and a proposed full-lifecycle pathway for broader AI system implementation.

## Copyright and reuse

Unless otherwise stated, original material in this repository—including documentation, templates, diagrams, and original methods—is © 2026 Balázs Bogda. All rights reserved. No additional permission is granted to reproduce, adapt, redistribute, or otherwise reuse this material beyond the rights GitHub’s Terms of Service grant for viewing and forking public repositories on GitHub. Third-party sources and materials retain their own rights and terms; consult the cited source and source records.

**Repository map:** [How repository roles, interfaces, information flow, and feedback work](REPOSITORY-MAP.md).

Portfolio-wide documentation lifecycle and cross-repository change control are maintained in the [AI Governance Documentation Lifecycle repository](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle). This repository remains authoritative for the AI Enablement Method and its repository interfaces; see the [local lifecycle guide](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/blob/main/repository-processes/ai-enablement-method.md).

![AI Enablement Documentation Model](repository-map.svg)

## Cross-repository change control

The [AI Governance Documentation Lifecycle](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle) governs cross-repository changes to methods, templates, framework interpretations, repository interfaces, and portfolio claims. It sets proportionate handling; for material changes, the process records the trigger, impact analysis, authorization, authoritative update, verification, release, and follow-up. AI assistants and agents require the portfolio owner's explicit prior approval before repository writes, unless an explicit, bounded waiver is recorded.

This is a documentation-governance process, separate from the use-case pathways and from an AI system's operational lifecycle. See the [portfolio lifecycle process](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/blob/main/process/documentation-lifecycle-and-change-management.md) and [AI Enablement Method-specific guide](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/blob/main/repository-processes/ai-enablement-method.md).

## Method inputs

- **AI governance** provides frameworks, obligations, responsibilities, and risk-management practices.
- **Organizational readiness** describes the capabilities an organization currently has and may need.
- **Use-case requirements** describe what the specific solution needs, considering its purpose, users, data, autonomy, operating context, and potential impact.

These are connected inputs, but they are assessed separately before their implications are compared.

## Pathway model

The method supports pathways proportionate to use-case scope and complexity. Use the [lifecycle-to-use-case mapping](pathways/lifecycle-connected-to-use-cases.md) to see how each pathway connects to the broader lifecycle steps. The mapping is a connection guide, not a complete set of pathway-selection rules.

### Clearly scoped tasks and early pilots

This seven-step pathway is for a defined task or use case that can be bounded for an early pilot. It runs from understanding the task through pilot evaluation and a recorded decision about what happens next.

1. **Understand the task.** Clarify the business objective and current state: the decision or process to improve, users, pain points, baseline performance, constraints, and accountable stakeholders.
2. **Check suitability and feasibility.** Assess readiness and boundaries, including data availability and quality, technology and operating context, skills, risk, privacy, security, and governance. Consider whether AI is suitable at all.
3. **Choose tools and design the workflow.** Shape the target workflow with business and technical owners; define tools, data needs, integrations, human review points, and expected outputs.
4. **Agree ownership and safeguards.** Confirm accountable roles, human oversight, safeguards, controls, and the criteria that will be used to evaluate the pilot.
5. **Test and pilot.** Test the bounded solution within the agreed scope and operating conditions.
6. **Evaluate against agreed criteria.** Compare with the baseline and review quality, risks, user feedback, adoption, and outcomes against the criteria agreed in step 4.
7. **Record the decision and next step.** Document the rationale, owner, and actions. Possible next steps include stopping, revising, extending the pilot, or assessing production readiness. An assessment of production readiness is not approval to deploy.

The current pathway starts with a defined task or use case. Portfolio-wide discovery and prioritization across multiple use cases, and a broader strategy or multi-use-case roadmap, are outside this pathway.

### AI Implementation Lifecycle

The [AI Implementation Lifecycle](pathways/ai-implementation-lifecycle.md) is a proposed eight-step pathway for full-lifecycle AI system work, from defining intended uses through development, release, operation, monitoring, feedback, and retirement. It has not yet been validated through application. The document explains how Microsoft Responsible AI materials informed its framing; it is not a Microsoft-prescribed process or a claim of conformance.

## Related repositories

- [AI Governance Frameworks](https://github.com/fit2grow-DataNinja/ai-governance-frameworks) — reusable, source-grounded governance knowledge.
- [AI Organizational Readiness](https://github.com/fit2grow-DataNinja/ai-organizational-readiness) — organizational capability assessment.
- [AI Services Portfolio](https://github.com/fit2grow-DataNinja/ai-services-portfolio) — showcase and navigation for built solutions.
- Applied AI project repositories — solution-specific implementation, assessments, decisions, controls, validation evidence, limitations, and status.

## Status and limits

This is a developing learning and portfolio method. The seven-step scoped-task/early-pilot pathway is an initial approach to validate through use. The AI Implementation Lifecycle is a proposed extension and also requires validation. Detailed criteria, evidence expectations, pathway selection rules, and templates remain under development. The method is not legal advice, a compliance determination, an audit, certification, or proof that a solution is safe or production-ready. Framework versions, applicable law, and project facts must be checked for each real use case.
