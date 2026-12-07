# Solution Scope

## Purpose

Define the boundary of the solution. State what the change will deliver, what it will not deliver, and how the in scope elements support the future state goals. Use this scope to prevent scope disputes and to trace requirements and plans.

## Document Control

| Field | Value |
| --- | --- |
| Initiative | Email order intake discovery |
| Sponsor | Operations director, name unconfirmed |
| Business analyst | Agency analyst, name unconfirmed |
| Version | 1 |
| Status | Draft |
| Last updated | 2026-11-01 |

## Document scope

This scope covers the discovery phase for email order intake for the fictional client. It defines the boundary for intake, validation, import, staff status view, and safe recovery. It does not yet define a release sequence.

## Inputs

- Client description of staff re-entry of emailed business orders into the legacy finance system
- Known outcome that staff capture orders once, know API acceptance, and recover without duplicates
- Known boundary for discovery, including in scope and out of scope items
- Constraints and dependencies from intake, including need for order examples, API docs, sandbox access, fields, security rules, and recovery owner
- Synthetic C1 canary brief and A01 intake answers as only basis. No client call, source document, API specification, measured baseline, or sponsor approval exists yet.

## In scope

| ID | Scope element | View | Description | Objective served |
| --- | --- | --- | --- | --- |
| SC-001 | Email order intake capture | Process | Capture business orders received by email once so staff do not re-enter them | OBJ-1 |
| SC-002 | Required-field validation | Business rules | Check required fields at intake and show what is missing | OBJ-1 |
| SC-003 | Idempotent import to finance API | System | Send validated orders to the existing finance API so retries do not create duplicates | OBJ-2 |
| SC-004 | Authorized staff view of processing state | Capability | Show accepted, pending, and failed states to authorized staff | OBJ-2 |
| SC-005 | Safe recovery path | Process | Support recovery of failed imports without duplicate finance entries | OBJ-2 |

Objectives:

- OBJ-1: Capture emailed business orders once with validated required fields.
- OBJ-2: Know finance API acceptance for each order and recover failed imports without duplicate entries.

No numerical improvement target has been confirmed. The metrics are duplicate entries and missed status updates. Baselines for those metrics still need to be measured. Any improvement target still needs to be agreed.

## Out of scope

| ID | Excluded element | Reason | Where it is handled |
| --- | --- | --- | --- |
| OS-001 | Finance system replacement | Existing finance system stays. The change imports to it. | Not in this change |
| OS-002 | Taking payments | Payment handling is outside the discovery boundary. | Not in this change |
| OS-003 | Public exposure of customer order data | Status view is for authorized staff only. | Not in this change |

## Scope views

| View | In scope | Out of scope |
| --- | --- | --- |
| Processes | Email to finance handoff, validation, import, status tracking, failed import recovery | Payment collection and finance accounting processes |
| Systems | Intake function, validation, import connector, staff status view, existing finance API as receiver | New finance system, payment gateway, public customer portal |
| Data | Order fields, validation results, import state of accepted, pending, and failed | Payment data and public order data |
| Organisational units | Operations, Sales, Finance systems | External customers have no direct system use. They send orders by email only. |

## How the scope enables the future state

| Objective | Scope elements | How they enable it |
| --- | --- | --- |
| OBJ-1 Capture orders once with validated fields | SC-001, SC-002 | Single capture plus checks at intake reduces re-entry and missing data |
| OBJ-2 Know API acceptance and recover without duplicates | SC-003, SC-004, SC-005 | Idempotent import plus clear state plus defined recovery steps reduces duplicates and missed updates |

## Alignment with the change strategy

The scope fits an early discovery strategy. It keeps the existing finance system and focuses change on intake, validation, import, and visibility. It respects the limits that date, budget, throughput, and baseline error rate remain open. It requires API docs, sandbox access, example orders, security rules, and a recovery owner before solution decisions.

## Assumptions and constraints

| ID | Assumption or constraint | Impact if it changes | Owner |
| --- | --- | --- | --- |
| A-001 | Existing finance API remains and accepts import | If replaced, SC-003 and SC-005 need redesign | Finance-system owner, name and contact unconfirmed |
| A-002 | Representative fictional order examples can be provided | Without examples, validation rules stay open | Sales lead, name unconfirmed |
| A-003 | API documentation and sandbox access can be provided | Without them, import constraints stay unknown | Finance-system owner, name and contact unconfirmed |
| A-004 | Status view is limited to authorized staff under security rules | If access rules change, SC-004 needs redesign | Operations director, name unconfirmed |
| A-005 | Owner for failed import recovery will be assigned | If ownership stays open, SC-005 cannot be operated | Operations director, name unconfirmed |
| C-001 | Delivery date, budget, and API throughput limit are open | Scope timing and throughput design cannot be fixed until agreed | Operations director, name unconfirmed |
| C-002 | Baseline duplicate and error rate is unmeasured | Value cannot be confirmed until baselines are measured | Agency analyst, name unconfirmed |

## Risks

| Risk | Response | Owner |
| --- | --- | --- |
| API constraints block the import design late | Bring finance-system owner into early technical review | Agency analyst, name unconfirmed |
| Ownership of status updates and failed recovery stays unclear | Ask operations director to assign owner at scope review | Agency analyst, name unconfirmed |
| Staff workarounds continue if validation adds effort | Involve staff users in validation design and test recovery steps | Agency analyst, name unconfirmed |
| Scope grows to include payments or public access | Enforce OS-002 and OS-003 through change control | Operations director, name unconfirmed |

## Scope change control

Any stakeholder may request a scope change through the agency analyst. The analyst records the request, impact, and trace to objectives. The operations director as sponsor decides scope and acceptance. Approved changes update this scope with a new version. No work outside the baselined scope starts without approval.

## Outputs

A draft solution scope that requirements, the release plan, and the business case can trace to once baselined and approved by the sponsor.

## Review criteria

- The in scope boundary is defined through capabilities or other suitable views, with IDs.
- Out of scope elements are stated with reasons.
- Every scope element traces to a future state objective.
- The scope is consistent with the change strategy and its constraints.
- The level of detail lets stakeholders act without over specifying design.
- Nothing is ambiguous about what is in and what is out.
- The scope is controlled and expected to evolve.

## House style

Narrative uses plain language with short sentences and active voice. No em dashes are used.
