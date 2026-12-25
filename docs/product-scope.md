# Product scope

## Product boundary

BuildSiteLedger is intended to support construction project controls by connecting schedule, cost, procurement, site progress, risk, and contractor-report context to identify delivery drift and coordinate corrective action.

The product focus is the cross-functional project-controls view. It is not a general ledger, accounting platform, or complete construction project-management system.

## Context areas in the product concept

| Context area | Intended purpose | Documentation status |
|---|---|---|
| Schedule | Relate planned activities, milestones, dependencies, and reported progress. | Part of the stated product concept; planning formats and reconciliation rules remain open. |
| Cost | Consider cost information alongside project status and delivery conditions. | Part of the stated product concept; categories and baseline rules remain open. |
| Procurement | Include procurement status and dependencies that may affect project delivery. | Part of the stated product concept; stages and data requirements remain open. |
| Site progress | Understand reported and observed work progress in project context. | Part of the stated product concept; measures and evidence requirements remain open. |
| Risk | Organize project risks in relation to current delivery conditions. | Part of the stated product concept; risk definitions and review rules remain open. |
| Contractor reports | Include contractor reporting as part of the project-controls picture. | Part of the stated product concept; formats and verification remain open. |
| Corrective action | Support coordination when project conditions depart from expectations. | Intended outcome; authority and approval boundaries remain human-owned. |

## Product-level expectations

Future outputs should be grounded in the project information actually available; clear about planned, reported, and verified values; explicit about missing, stale, conflicting, or unverified information; traceable to underlying project records and reporting context; understandable to project-controls and operational users; and presented as decision support rather than an automatic contractual decision.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human decision boundary

Responsible project personnel retain control over approving schedule baselines and changes; interpreting cost and commitment information; approving procurement commitments and changes; confirming reported progress; accepting risk assessments and mitigation plans; assigning and approving corrective actions; and making contractual, financial, and delivery decisions.

BuildSiteLedger is not documented as an autonomous project manager or approval authority.

## Existing record boundary

The product concept is intended to complement established project-management and project-record systems. It does not establish a replacement system for accounting, scheduling, procurement, document control, or project management.

The exact scope of any future data integration or enrichment remains open.

## Non-goals and boundaries

- **Not an accounting ledger.** The product focus is project controls across delivery dimensions, not general bookkeeping.
- **Not a complete project-management suite.** The concept focuses on connecting project-control information and surfacing delivery drift.
- **Not autonomous project control.** The product does not independently change baselines, approve costs, or commit procurement.
- **Not financial certification.** No cost certification, payment approval, or audit opinion is claimed.
- **Not a contractual authority.** Contract interpretation, claims, notices, and approvals remain with responsible parties.
- **Not a proven deployed product.** This documentation does not establish implementation, customer adoption, production operation, or measured project outcomes.

## Scope still to be resolved

Initial project types and user roles; supported schedule and cost contexts; procurement milestones; progress definitions and verification; risk categories and thresholds; contractor-report formats; delivery-drift definitions; corrective-action ownership and approval; data permissions and quality; integration scope; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe scheduling engines, cost-accounting systems, forecasting models, databases, data schemas, APIs, integrations, programming languages, or deployment topology.
