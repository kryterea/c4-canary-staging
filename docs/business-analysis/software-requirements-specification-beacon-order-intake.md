# Software Requirements Specification - Beacon Order Intake

## Purpose

This specification defines what the Beacon order intake and status software must do, the qualities it must have, and the constraints it operates under. It provides the baseline for design, build, and test. Each requirement is uniquely identified, atomic, testable, and traced to the stakeholder requirement it satisfies.

## Document Control

| Field | Value |
| --- | --- |
| System | Beacon Order Intake and Status Workflow |
| Business analyst | Beacon Analysis Team |
| Technical lead | Finance Systems Team |
| Version | 1 |
| Status | Draft under configuration control, sponsor signoff pending |
| Last updated | 2026-11-01 |

## Scope

The product is the Beacon order intake and status workflow. It receives email and spreadsheet derived orders, validates required fields, checks for duplicates, enqueues valid orders for idempotent submission to the existing finance and order API, records import confirmation, sends acknowledgement only after confirmation, shows status and failure reasons, and supports authorized retry with audit logging.

It does not process payments, fulfil orders, provide public customer access to order data, replace the finance system, or provide a supplier portal.

It serves OBJ-001 reduce duplicate finance imports, OBJ-002 acknowledge orders after confirmed import, and OBJ-003 make failed imports visible and recoverable without a second finance entry.

## Inputs

| ID | Document | Version |
| --- | --- | --- |
| IN-001 | Solution Scope, accepted as current assumption | 2026-10-20 |
| IN-002 | Current State Assessment, provisional | 2026-10-22 |
| IN-003 | Business Requirements Document draft | 2026-11-01 |
| IN-004 | Functional Requirements Document draft, FR-001 to FR-007, BR-001 to BR-005 | 2026-11-01 |
| IN-005 | Use Case Specification UC-001 to UC-004, Proposed | 2026-11-01 |

## Definitions

| Term | Definition |
| --- | --- |
| Accepted order | An intake order for which the finance and order API has returned import confirmation |
| Duplicate order | A submitted intake order with the same Order ID and Sender reference as a prior intake order |
| Idempotency key | A unique value generated per intake order and sent with the API submission to prevent a second finance entry on retry |
| Intake order | An order record created from email or spreadsheet derived input for triage and processing |
| Required fields | Order ID, source type, sender reference, product identifier, quantity, and intake timestamp |
| Confirmation | A success response from the finance and order API for a given idempotency key |

## Product perspective

The workflow sits between manual email and spreadsheet handling and the existing finance and order API. It receives order input from coordinators, submits idempotent import requests to the finance API, receives confirmation or failure, and returns acknowledgement and status to authorized staff. Coordinators and support staff access it through the internal staff interface with single sign-on via the identity service. It does not alter finance system logic.

## User characteristics

| User class | Frequency | Expertise | Privileges |
| --- | --- | --- |
| Order coordinator | Daily | High, triage and recovery | Create intake, view status, retry failed import |
| Support staff | Daily | Medium, customer queries | View status and failure reason, no retry |
| Sales lead | Weekly | Low | Receive acknowledgement, no system access to order detail |

## Constraints

| ID | Constraint | Source |
| --- | --- | --- |
| CON-001 | The solution shall use the existing finance and order API for import, with no replacement of that system | IN-001 |
| CON-002 | Only authorized roles shall view order data and perform retry, with each action logged | Access control policy, pending final confirmation per A-004 |
| CON-003 | No public customer access to order data shall be provided | IN-001 |

## Stakeholder requirement coverage

| Stakeholder requirement | Solution requirements |
| --- | --- |
| SR-001 Single triage queue for intake orders | FR-001, FR-005, NFR-002 |
| SR-002 Visible failure reasons and status for queries | FR-005, NFR-002 |
| SR-003 Safe API use with no duplicate imports | FR-002, FR-003, FR-004, FR-006, NFR-001 |
| SR-004 Acknowledgement after confirmed import | FR-004, FR-007, NFR-001 |

## External interface requirements

| ID | Interface | Type | Requirement |
| --- | --- | --- |
| IF-001 | Finance and order API | Software | The system shall send order import requests with idempotency key and receive confirmation or failure with reason |
| IF-002 | Identity and access service | Software | The system shall enforce role based permission for view, submit, and retry and record denied attempts |

## Functional requirements

| ID | Requirement | Priority | Acceptance criteria | Satisfies | Test |
| --- | --- | --- | --- | --- | --- |
| FR-001 | The system shall reject an intake order that lacks any required field and identify each missing field | Must | Given an order missing product identifier, when submitted, then it is rejected with the missing field named and is not enqueued | SR-001 | TC-001 |
| FR-002 | The system shall flag an intake order as duplicate when its Order ID and Sender reference match a prior intake order | Must | Given a repeat submission with the same Order ID and Sender reference as a prior order, when checked, then it is flagged as duplicate and is not enqueued as a new import | SR-003 | TC-002 |
| FR-003 | The system shall enqueue each validated non-duplicate intake order once with a unique idempotency key | Must | Given a valid non-duplicate order, when validation and duplicate checks pass, then it is enqueued once with a unique idempotency key | SR-003 | TC-003 |
| FR-004 | The system shall send acknowledgement for an enqueued order only after receiving import confirmation from the finance API | Must | Given an enqueued order, when the finance API returns confirmation, then acknowledgement is sent and status shows as accepted, with no acknowledgement sent before confirmation | SR-004 | TC-004 |
| FR-005 | The system shall display order status and failure reason to authorized order coordinators and support staff | Must | Given a failed import, when the failure is recorded, then an authorized coordinator and support user sees order status and failure reason | SR-001, SR-002 | TC-005 |
| FR-006 | The system shall retry a failed import with the original idempotency key when initiated by an authorized order coordinator | Must | Given a failed import, when an authorized coordinator initiates retry, then the retry uses the original idempotency key and finance shows a single entry after success | SR-003 | TC-006 |
| FR-007 | The system shall log actor, role, action, timestamp, and idempotency key for each intake, enqueue, acknowledgement, and retry event | Must | Given any intake, enqueue, acknowledgement, or retry event, when the event occurs, then a linked audit entry holds actor, role, action, timestamp, and idempotency key | SR-004 | TC-007 |

## Non-functional requirements

| ID | Category | Requirement | Target | Verification |
| --- | --- | --- | --- | --- |
| NFR-001 | Reliability | The system shall prevent a second finance entry for the same idempotency key on retry after confirmation | Metric is share of submissions resulting in duplicate finance entry, baseline and target need to be measured and agreed | API log review and idempotency test LT-01 |
| NFR-002 | Availability and usability | The system shall present order status from intake to accepted or failed to authorized staff during agreed service hours | Metrics are availability of status view and time to locate an order, baseline and target need to be measured and agreed | Monitoring report and usability test UT-02 |
| NFR-003 | Security | The system shall block view and retry attempts by unauthorized roles and log each denied attempt | Metric is pass rate of permission tests, baseline and target need to be measured and agreed | Permission test TC-008 and audit review |

## Other requirements

| ID | Requirement | Source |
| --- | --- | --- |
| OR-001 | The system shall retain intake order, submission attempt, import result, and audit records for the retention period agreed with the operations and finance owners | Operations retention need |
| OR-002 | The system shall link each acknowledgement and retry to its original intake order and import result | SR-004 |

## Priorities and agreement

Priorities use MoSCoW. All FR-001 to FR-007 are Must for go-live because each prevents duplicates, false acknowledgement, or invisible failure. Priorities were reviewed on 2026-10-28 by the operations sponsor role, sales lead role, and finance system owner role. Agreement is pending sponsor signoff of this SRS version.

## Assumptions

| ID | Assumption | Effect if wrong |
| --- | --- | --- |
| A-001 | The existing finance and order API supports idempotent import for a given idempotency key | FR-003, FR-004, and FR-006 require added deduplication controls or re-scope |
| A-002 | The duplicate definition based on Order ID plus Sender reference matches business need pending history review | FR-002 requires rule revision and retest |
| A-003 | The required field list in Definitions matches sales and finance need pending review | FR-001 validation logic requires revision |
| A-004 | Role permissions in User characteristics reflect actual accountabilities pending interviews | FR-005, FR-006, and SEC-001 require revalidation |

## Risks

| ID | Risk | Response | Owner |
| --- | --- | --- |
| RSK-001 | Duplicate definition proves incomplete, so duplicates continue | Validate rule against order history before build | Operations sponsor role |
| RSK-002 | Staff continue email workarounds outside the workflow | Define single triage use and monitor compliance | Operations sponsor role |
| RSK-003 | API behaviour under peak load is unknown | Confirm throughput with finance owner and run load test | Finance system owner role |

## Dependencies

| ID | Dependency | Owner | Needed by |
| --- | --- | --- |
| DEP-001 | Finance and order API access, idempotency behaviour, and throughput confirmed | Finance system owner role | Before design approval |
| DEP-002 | Identity service roles for triage, support view, and recovery configured | Identity team lead role | Before system test |

## Feasibility and consistency check

| Check | By | Result |
| --- | --- | --- |
| Requirements conflict review across FR-001 to FR-007, NFR-001 to NFR-003, and CON-001 to CON-003 | Beacon Analysis Team and Finance Systems Team | No conflict found, acknowledgement only after confirmation reconciled with retry using same key |
| Technical feasibility of idempotent enqueue and audit logging with existing API | Finance Systems Team | Feasible subject to DEP-001 confirmation and load test |

## Security requirements

| ID | Requirement | Verification |
| --- | --- | --- |
| SEC-001 | The system shall restrict order view and retry to authorized roles and deny all other attempts | Permission test TC-008 |
| SEC-002 | The system shall record user, role, time, and idempotency key for each approval related retry and acknowledgement | Audit log test TC-009 |

## State and behaviour models

| State | Event | Next state |
| --- | --- | --- |
| Received | Validation passes | Validated |
| Received | Validation fails | Rejected for correction |
| Validated | Duplicate match found | Flagged as duplicate |
| Validated | No duplicate match | Enqueued |
| Enqueued | Confirmation received | Accepted |
| Enqueued | Failure or timeout returned | Failed |
| Failed | Authorized retry initiated | Enqueued with original key |
| Accepted | Acknowledgement sent | Acknowledged |

## Outputs

Baselined SRS with functional and non-functional requirements covering each stakeholder requirement, ready for design, build, and test.

## Quality gate

Each requirement is atomic, complete, consistent, feasible or flagged with dependency, unambiguous, testable, prioritized, and understandable, and is uniquely identified and traceable.

## Review criteria

- Functional and non-functional requirements are covered and distinguished.
- Each solution requirement traces to a stakeholder requirement.
- Each stakeholder requirement is satisfied.
- Each requirement is atomic and unambiguous.
- Functional items have acceptance criteria, and non-functional items name metrics with verification.
- The set is internally consistent.
- Requirements state capabilities and qualities, not premature design.
- Requirements are prioritized with agreement status stated.
- The set is achievable within stated constraints and dependencies.

## House style

Plain language, one action per requirement, gaps stated plainly where measurement or agreement is needed.
