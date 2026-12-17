# Repository roles, interfaces, and feedback

This page is the authoritative guide to how the AI Enablement repositories and applied solution projects fit together. The AI Enablement Method connects governance, organizational readiness, and specific use-case requirements through pathways proportionate to scope; each repository remains authoritative for the material it owns. The portfolio-wide [AI Governance Documentation Lifecycle](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle) defines shared change control and cross-repository impact analysis.

![AI Enablement Documentation Model](repository-map.svg)

## Cross-repository change control

The [AI Governance Documentation Lifecycle](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle) governs cross-repository changes to methods, templates, framework interpretations, repository interfaces, and portfolio claims. It sets proportionate handling; for material changes, the process records the trigger, impact analysis, authorization, authoritative update, verification, release, and follow-up. AI assistants and agents require the portfolio owner's explicit prior approval before repository writes, unless an explicit, bounded waiver is recorded.

This is a documentation-governance process, separate from the use-case pathways and from an AI system's operational lifecycle. See the [portfolio lifecycle process](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/blob/main/process/documentation-lifecycle-and-change-management.md) and [AI Enablement Method-specific guide](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/blob/main/repository-processes/ai-enablement-method.md).

## Repository responsibilities

| Repository or input | Owns | Provides to the method or reader |
|---|---|---|
| [AI Governance Frameworks](https://github.com/fit2grow-DataNinja/ai-governance-frameworks) | Source-grounded framework notes, legal and regulatory source records, interpretations, and reusable governance materials | Applicable obligations, governance outcomes, risk-management concepts, and source references |
| [AI Organizational Readiness](https://github.com/fit2grow-DataNinja/ai-organizational-readiness) | Reusable readiness dimensions, criteria, evidence expectations, and assessment guidance | A way to assess whether organizational capabilities meet the needs of a specific use case |
| **Specific use-case requirements** | Defined in each applied project record; not a separate central repository | The system purpose, users, data, operating context, autonomy, impacts, technical needs, and relevant external expectations |
| **AI Enablement Method** (this repository) | The method pathways, their decision logic and interfaces, and the feedback rules; detailed criteria and templates are developed here as the method matures | The seven-step pathway for clearly scoped tasks and early pilots; the proposed AI Implementation Lifecycle for full-lifecycle AI system work |
| **Applied solution repositories** | Project implementation, project-specific assessment, decisions, controls, tests, evidence, limitations, and status | The authoritative record of what was built, evaluated, and evidenced for that solution |
| [AI Services Portfolio](https://github.com/fit2grow-DataNinja/ai-services-portfolio) | Cross-project presentation, business context, comparisons, and navigation | A concise showcase that links visitors to the detailed project records |

## How information moves

1. **Choose and record a pathway.** Use the [lifecycle-to-use-case mapping](pathways/lifecycle-connected-to-use-cases.md) to understand how the clearly scoped task / early pilot pathway and the proposed full-lifecycle pathway connect to shared lifecycle steps. The mapping does not establish formal selection criteria; record the chosen pathway and rationale.
2. **Ground the work.** Use current, source-checked governance material and readiness guidance. Define the task or use case in its own project context.
3. **Apply the appropriate documented pathway.** Record the pathway used, relevant governance sources and readiness criteria, why they apply, evidence reviewed, and remaining assumptions. Do not invent a pathway or requirements where these have not been defined.
4. **Keep project evidence with the project.** The applied solution repository records the method commit, pathway used, source versions or dates, assessment, decisions, controls, tests, gaps, owners, and implementation status.
5. **Summarize for discovery.** The AI Services Portfolio presents the problem, solution, contribution, status, key evidence, limitations, and links. It does not replace the project record.

## Feedback and change control

Applied work can generate evidence and candidate lessons; it does not automatically change the method.

- A project lesson that suggests changing a **method pathway** is submitted as a documented proposal in this repository, with the originating project and evidence linked.
- A lesson about **readiness dimensions or criteria** is proposed in the AI Organizational Readiness repository.
- A change to **framework interpretation or source-backed guidance** is reviewed and recorded in AI Governance Frameworks using its source-review process.
- The affected repository owner evaluates the proposal, records the rationale and disposition, and updates canonical material only when supported.
- AI assistants or agents may not change repository files without the portfolio owner's explicit prior approval, as defined in the [central lifecycle process](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/blob/main/process/documentation-lifecycle-and-change-management.md).
- When the method changes, preserve a traceable commit or revision. Existing project assessments retain the pathway, method commit, and source snapshot they actually used.
- Update the AI Services Portfolio when a project’s public summary, status, evidence links, limitations, or canonical diagram display changes.

## Minimum provenance in an applied assessment

Each assessment should identify:

- use case, pathway, scope, owner, review date, and open questions;
- AI Enablement Method commit or revision;
- relevant governance sources and versions/dates checked;
- readiness criteria version or revision used;
- evidence links, assumptions, gaps, decisions, controls, and status;
- follow-up owner and review trigger.

## Current application status

The repositories define the intended architecture; the method and readiness materials are still being developed. The seven-step pathway is an initial approach for clearly scoped tasks and early pilots. The AI Implementation Lifecycle is a proposed full-lifecycle pathway that requires review and validation; its formal pathway-selection criteria are not yet defined. Existing projects should not be described as having used either pathway unless a dated assessment says so. S02 predates this method; RAG is an in-progress learning project. Future use cases, including the A/B testing recreation, can apply a recorded pathway and method commit when the chosen pathway is ready for that scope.
