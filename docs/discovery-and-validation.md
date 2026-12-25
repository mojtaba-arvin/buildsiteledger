# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the BuildSiteLedger product concept. It is not an approved execution plan, technical specification, architecture, project-controls standard, or release gate.

## Users and project context

- Who is the primary buyer and day-to-day user?
- Which construction project types and delivery contexts should be considered first?
- Which project-controls roles review schedule, cost, procurement, progress, and risk information?
- Which existing systems and reports are used to manage those areas?
- What current manual reconciliation work should the product reduce?

## Schedule and progress

- Which schedule structures, milestones, dependencies, and update cycles matter?
- How is reported progress verified?
- How should planned, reported, and actual dates or quantities be distinguished?
- What constitutes delivery drift for the intended use cases?
- How should incomplete or conflicting progress reports be represented?

## Cost and procurement

- Which cost categories and baseline concepts are relevant?
- How should commitments, actuals, forecasts, and changes be distinguished?
- Which procurement stages and dependencies can affect project delivery?
- How should procurement delays or changes be related to schedule and progress?
- Which figures require review or approval by cost-control or procurement personnel?

## Risk and contractor reporting

- Which project risk categories are useful to the intended users?
- How should risk likelihood, impact, ownership, and status be represented?
- Which contractor reports are available, and how consistent are their formats?
- How can report completeness, timeliness, and reliability be assessed?
- What evidence is needed before a reported condition is treated as verified?

## Delivery drift and corrective action

- How should schedule, cost, procurement, progress, and risk context be related?
- Which conditions should be surfaced as potential drift?
- How should uncertainty and conflicting indicators be communicated?
- Who reviews a potential delivery issue and decides what action is appropriate?
- How are corrective actions assigned, approved, and tracked?
- What evidence would show that the product helps teams coordinate a response?

## Existing systems, permissions, and trust

- Which project-management and project-record systems are in use?
- What information may be accessed, and under what contractual permissions?
- Who owns each project record and contractor report?
- What project, financial, or commercial information is sensitive?
- What access controls, retention, deletion, and audit expectations apply?
- How should project and contractor boundaries be protected?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative project inputs, the described product context should relate schedule, cost, procurement, progress, and risk information to the relevant project.
2. Outputs should distinguish planned, reported, actual, estimated, and unverified values where those concepts apply.
3. Missing, malformed, unauthorized, stale, or contradictory inputs should be surfaced rather than silently reconciled into a false certainty.
4. Potential delivery drift should be traceable to the project information and assumptions used to surface it.
5. Corrective actions and project-controls decisions should remain under the control of responsible authorized personnel.
6. Existing project records should not be silently changed; any proposed update should be reviewed and confirmed by an authorized user.
7. Project and contractor access boundaries, data rights, retention, and audit expectations should be testable.

## Evidence required before claims are made

Do not claim schedule-forecast accuracy, cost-prediction accuracy, procurement-risk prediction, delivery improvement, cost savings, reduced delays, contractual compliance, or production readiness without evidence appropriate to the exact claim and project context.

Useful evidence may eventually include representative schedules, cost and procurement snapshots, progress reports, risk registers, contractor reports, known delivery-drift cases, human-reviewed corrective-action examples, and feedback from intended project-controls users. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. It does not choose a technology stack, scheduling engine, cost-accounting system, project data model, forecasting method, risk formula, procurement integration, contractor-report parser, database, API, deployment platform, delivery form, or release process.

Those decisions should follow validated user needs, permitted project-data use, the human decision boundary, and measurable evidence requirements rather than being inferred from this discovery note.
