# AI Implementation Lifecycle

**Status:** Proposed; repository-created pathway, not yet validated through application  
**Purpose:** Provide a repeatable sequence for taking an AI use case from initial definition through assessment, development, release, operation, and retirement.  
**Scope:** Full-lifecycle use of an AI system. Select the level of work proportionate to the system, intended uses, operating context, and applicable requirements.  
**Authority:** The AI Enablement Method repository owns this pathway. Framework and legal sources define the requirements to apply; this pathway does not replace them.

## How to use this pathway

Use this pathway when work needs to cover the AI system beyond a bounded early pilot, including release and ongoing operation. The [pathway-to-use-case mapping](lifecycle-connected-to-use-cases.md) shows how the existing clearly scoped task / early pilot pathway relates to these lifecycle steps.

The sequence is a method proposal for organizing work. It is not a sequence prescribed by Microsoft or another framework. Apply the current requirements relevant to the specific system and use case, record the sources and versions used, and retain evidence and decisions in the project record.

The impact assessment starts early and is revisited when the system, its intended uses, or lifecycle stage changes. Applicable framework requirements may recur across several steps; they should not be treated as one-time checks.

## Steps

1. **Define the problem and intended uses.** Clarify the objective, users, affected people, current process and baseline, intended uses, operating context, constraints, and accountable stakeholders.

2. **Assess impacts and applicability.** Assess suitability, feasibility, impacts, risks, and applicable governance requirements. Identify which framework goals or controls apply and why. Obtain the required review before development; revisit the assessment when intended uses change, at lifecycle stage transitions, and on applicable review triggers.

3. **Design the system and workflow.** Define the proposed solution, data, tools, integrations, operating boundaries, human interactions, and how the design will address the assessed impacts and applicable requirements.

4. **Set ownership, safeguards, and release criteria.** Assign responsibilities across development and operation. Define safeguards, control ownership, evaluation plans, acceptance and release criteria, failure handling, documentation, and monitoring needs.

5. **Develop and test.** Build the system and its safeguards, then test components and the integrated system within relevant conditions and against the defined plans.

6. **Evaluate and address gaps.** Compare results with the agreed criteria, review risks and evidence, resolve issues or document an approved gap-management plan, and prepare evidence for review.

7. **Review, decide, and release.** Complete required reviews and approvals; decide whether to release, revise, defer, or stop. Communicate the supported uses, limitations, and guidance to relevant stakeholders.

8. **Operate, monitor, and feed back into the lifecycle.** Monitor performance, feedback, failures, and changes in use or context. Respond to issues, update relevant records and controls, and route material findings back to the affected earlier steps for reassessment, redesign, further evaluation, or a new release decision. When the system is withdrawn or retired, record the decision and manage retirement under applicable organizational requirements.

## Feedback and reassessment

Monitoring does not automatically change the method or authorize a new use. It creates evidence and possible triggers for review. Examples include:

- A new intended use or changed operating context: return to Steps 1–2 and assess whether the use is supported.
- A performance, fairness, safety, privacy, security, or oversight issue: return to the relevant assessment, design, development, or evaluation steps.
- A material change or new release stage: update the assessment and repeat the reviews and evaluations affected by that change.
- Evidence that release criteria are no longer met: manage the issue, consider restricting or withdrawing the affected use, and reassess before continuing.
- A decision to retire: record the decision and complete applicable transition, access, data, and communication activities.

## Relationship to Microsoft Responsible AI materials

The Microsoft Responsible AI Standard v2, Impact Assessment Template, and Impact Assessment Guide are source materials that informed the lifecycle framing. In those materials, requirements are organized by Responsible AI Goals, while their activities span assessment, design, evaluation, release, documentation, and ongoing monitoring. This pathway proposes a process sequence across that work; it does not claim Microsoft endorsement, conformance, or completeness.

- [Microsoft Responsible AI Standard v2 — General Requirements](https://msblogs.thesourcemediaassets.com/sites/5/2022/06/Microsoft-Responsible-AI-Standard-v2-General-Requirements-3.pdf)
- [Microsoft Responsible AI Impact Assessment Template](https://msblogs.thesourcemediaassets.com/sites/5/2022/06/Microsoft-RAI-Impact-Assessment-Template.pdf)
- [Microsoft Responsible AI Impact Assessment Guide](https://msblogs.thesourcemediaassets.com/sites/5/2022/06/Microsoft-RAI-Impact-Assessment-Guide.pdf)

## Status and limitations

This pathway is a proposed extension of the AI Enablement Method and requires review and validation through use. The mapping to Microsoft requirements, detailed evidence expectations, pathway selection rules, templates, and organization-specific release controls remain to be developed. Do not treat this document by itself as a compliance determination, legal advice, audit, certification, or approval to deploy.
