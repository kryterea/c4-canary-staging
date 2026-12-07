# User Acceptance Test Plan - Beacon Staff Order Intake

## Purpose

Define how the business will prove that the delivered solution meets the agreed requirements for staff order intake, and the conditions under which it will be accepted. This plan states what will be tested, by whom, against which requirements, and what result earns acceptance. No testing has run and no acceptance is claimed.

## Document Control

| Field | Value |
| --- | --- |
| Initiative or release | Beacon Staff Order Intake, first release |
| Business acceptance owner | Operations Director acting as Sponsor, name TBD, no approval has occurred |
| Test lead | Agency Test Lead, name TBD, no testers recruited |
| Version | 1 |
| Status | Draft, not ready for execution |

## Scope

State what is tested and what is deliberately not, and why.

| In scope | Out of scope | Reason |
| --- | --- | --- |
| Required-field validation, duplicate detection, idempotent finance import, acknowledgement only after confirmation, authorized status view, failed-import retry, audit trail | Payment processing | Out of release boundary for first release |
| Synthetic order intake through staging plus controlled finance stub | Live finance system and replacement of finance system | Live system not in scope, stub used for safety |
| Authorized and unauthorized access checks for view and retry | Public customer data access | Excluded from boundary |
| All in-scope checks above | Partial fulfilment | Excluded until CR-001 sponsor decision is approved |

## Inputs

- Solution Scope and SRS, accepted with limitations as canary drafts, not a signed client baseline
- SRS functional FR-001 to FR-007, nonfunctional NFR-001 to NFR-003, interfaces IF-001 and IF-002
- Epic and User Stories STORY-001 to STORY-007
- Proposed process model for intake to acknowledgement
- Quality review notes: unverified API permissions for IF-001, retry-role conflict between FR-006 and STORY-006, no measured operational baseline
- Change request CR-001 pending sponsor decision

## Approach

Test through end-to-end business scenarios that mirror real coordinator and support work, supported by rule-level cases for boundaries and exceptions plus a time-boxed exploratory session on failure handling. Business testers run the scenarios in disposable staging against a controlled finance stub that supports idempotency, timeout and rejection. Test lead coordinates, reports and holds evidence. All results are recorded as NOT RUN until execution.

## Roles

| Role | Name | Responsibility |
| --- | --- | --- |
| Business acceptance owner | TBD, Operations Director and Sponsor | Signs acceptance after evidence review |
| Test lead | TBD, Agency Test Lead | Coordinates execution and reporting |
| Business testers | TBD, coordinator, support representative, sales lead and process owner, finance API owner | Execute scenarios and record evidence |
| Defect triage | TBD, test lead plus finance-system owner | Set severity and priority, assign owners |

No stakeholder consultations or approvals have occurred. All names are to be assigned.

## Environment and data

| Item | Detail |
| --- | --- |
| Environment | Disposable staging, isolated from production, not yet provisioned |
| Build or release version | Not yet available, no build deployed |
| Data source and volume | Synthetic orders only, volume to be agreed, plus controlled finance stub with idempotency and timeout and rejection cases |
| Masking or anonymisation applied | Not required, synthetic data only, no live personal or financial data |
| Refresh policy | To be agreed before Cycle 1, stub reset before each retry test |

## Entry criteria

Testing starts only when these hold.

| Criterion | Status | Evidence |
| --- | --- | --- |
| Baseline accepted for UAT | Not met | Scope and SRS are canary drafts with limitations, not signed |
| Retry role decided for FR-006 | Not met | FR-006 coordinator retry conflicts with STORY-006 support retry, owner question open |
| CR-001 disposition approved | Not met | Partial fulfilment pending sponsor decision |
| Stable staging build deployed and smoke-tested | Not met | No build available |
| Finance stub with idempotency and timeout and rejection ready | Not met | Stub proposed only |
| Synthetic data loaded | Not met | Data proposed only |
| Cases reviewed and approved | Not met | This plan is draft v0.1.0 |
| Testers named, trained and available | Not met | No testers recruited |
| Defect process agreed | Not met | To be agreed |

Overall entry: NOT READY.

## Exit criteria

Testing ends, and acceptance can be recommended, when:

- Every in-scope FR and NFR case executed with evidence linked
- Duplicate submission and timeout then same-key retry demonstrated with no second finance entry
- Rejection of incomplete orders and unauthorized view and retry denial demonstrated
- Audit trail verified for intake, validation, finance, acknowledgement and retry events
- Zero open critical defects, zero open high defects or a written accepted exception for each
- All medium defects triaged with owners and dates
- Nonfunctional checks verified, operational readiness checks met
- Named business owner sign-off recorded

Until then status is NOT RUN, no release acceptance is claimed.

## Coverage matrix

Every in-scope requirement maps to at least one scenario or case.

| Requirement ID | Requirement summary | Scenario IDs | Case IDs | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| FR-001 | Validate required fields before acceptance | SCN-01 | UAT-001 | NOT RUN | Pending |
| FR-002 | Detect duplicate submissions before finance processing | SCN-02 | UAT-002 | NOT RUN | Pending |
| FR-003 | Enqueue confirmed orders with idempotency key | SCN-03 | UAT-003 | NOT RUN | Pending |
| FR-004 | Acknowledge only after finance confirmation | SCN-03 | UAT-004 | NOT RUN | Pending |
| FR-005 | Show order and import status to authorized users | SCN-04 | UAT-005 | NOT RUN | Pending |
| FR-006 | Allow retry of failed imports by authorized role | SCN-05 | UAT-006 | NOT RUN | Pending, blocked by role conflict |
| FR-007 | Record auditable trail for intake to retry | SCN-06 | UAT-007 | NOT RUN | Pending |
| NFR-001 | Create no second finance entry on duplicate or retry | SCN-05 | UAT-N01 | NOT RUN | Pending |
| NFR-002 | Status remains available for agreed hours | SCN-04 | UAT-N02 | NOT RUN | Pending |
| NFR-003 | Deny access to unauthorized users | SCN-04, SCN-05 | UAT-N03 | NOT RUN | Pending |
| IF-001 | Exchange order data through finance API adapter | SCN-03, SCN-05 | UAT-I01 | NOT RUN | Pending, permissions unverified |
| IF-002 | Authenticate users through identity service | SCN-04, SCN-05 | UAT-I02 | NOT RUN | Pending |

Conditional partial-fulfilment tests remain on hold until CR-001 is approved.

## Test scenarios

| Scenario ID | Business task | Requirements covered | Tester | Preconditions | Expected outcome | Result |
| --- | --- | --- | --- | --- | --- | --- |
| SCN-01 | Validate required order fields at intake | FR-001 | Coordinator | Synthetic order form available | Incomplete order rejected with clear reason | NOT RUN |
| SCN-02 | Detect duplicate and show original status | FR-002 | Coordinator | One confirmed order exists | Duplicate flagged, original status shown, no new finance entry | NOT RUN |
| SCN-03 | Submit once and acknowledge after confirmation | FR-003, FR-004, IF-001 | Coordinator | Valid confirmed order, stub ready | Single enqueue with stable key, acknowledgement only after stub confirmation | NOT RUN |
| SCN-04 | View order and import status, including failures | FR-005, NFR-002, NFR-003, IF-002 | Coordinator, support rep | Orders in varied states | Authorized staff see status and failure reason, unauthorized denied | NOT RUN |
| SCN-05 | Investigate and retry failed import | FR-006, NFR-001, NFR-003 | Authorized operator, role TBD | Failed timeout or rejection in stub | Same-key retry succeeds with no second entry, unauthorized retry denied | NOT RUN |
| SCN-06 | Review audit trail for order lifecycle | FR-007 | Sales lead, process owner | Actions from SCN-01 to SCN-05 completed | Intake, validation, finance, acknowledgement and retry events recorded | NOT RUN |

SCN-05 cannot pass until retry-role authority is resolved.

## Test cases

| Case ID | Scenario | Type | Preconditions and data | Steps | Expected result | Actual | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UAT-001 | SCN-01 | Negative | Synthetic order missing required fields | Submit order | Rejected with field-level reason | TBD | NOT RUN |
| UAT-002 | SCN-02 | Exception | Duplicate of confirmed synthetic order | Resubmit same order | Flagged as duplicate, original status shown | TBD | NOT RUN |
| UAT-003 | SCN-03 | Positive | Valid confirmed order, stub ready | Submit once with stable key | Enqueued once, key logged | TBD | NOT RUN |
| UAT-004 | SCN-03 | Negative | Order submitted, stub delays confirmation | Observe acknowledgement | No acknowledgement until stub confirms, then acknowledged | TBD | NOT RUN |
| UAT-005 | SCN-04 | Positive | Orders in confirmed, failed and pending states | View status as authorized user | Correct status and failure reason shown | TBD | NOT RUN |
| UAT-006 | SCN-05 | Exception | Failed timeout in stub | Investigate and retry with same key | Retry succeeds, no second finance entry | TBD | NOT RUN |
| UAT-007 | SCN-06 | Positive | Completed lifecycle | Review audit log | All key events present and linked | TBD | NOT RUN |
| UAT-N01 | SCN-05 | Non-functional | Duplicate and retry attempts | Check finance stub ledger | No second finance entry | TBD | NOT RUN |
| UAT-N02 | SCN-04 | Non-functional | Status portal in operational hours | Access status during hours | Available, baseline and target to be measured and agreed | TBD | NOT RUN |
| UAT-N03 | SCN-04, SCN-05 | Negative | Unauthorized test account | Attempt view and retry | Access denied and logged | TBD | NOT RUN |
| UAT-I01 | SCN-03, SCN-05 | Exception | Stub timeout then rejection cases | Submit and retry | Correct handling and logging, permissions to be verified | TBD | NOT RUN |
| UAT-I02 | SCN-04, SCN-05 | Negative | Valid and invalid identity accounts | Sign in and attempt actions | Authenticated actions allowed, others denied | TBD | NOT RUN |

Type is positive, boundary, negative, exception, or non-functional.

## Defect log

No defects logged. Testing has not started.

| Defect ID | Case ID | Description | Business severity | Priority | Workaround | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |

Severity is business impact, priority is fix order. Keep them separate.

## Schedule

At least one retest cycle is planned so fixes can be confirmed before acceptance. Dates cannot be set until entry criteria are met.

| Phase | Start | End | Owner |
| --- | --- | --- | --- |
| Cycle 1 execution | TBD, after entry met | TBD | TBD Agency Test Lead |
| Cycle 2 retest | TBD | TBD | TBD Agency Test Lead |
| Acceptance review and sign-off | TBD | TBD | Operations Director |

## Assumptions

| ID | Assumption | Effect if wrong |
| --- | --- | --- |
| A-01 | Synthetic orders plus stub are close enough to prove business behaviour | Results do not transfer to live finance system, retest needed |
| A-02 | Testers are released from normal duties for the cycle | Cycle slips, coverage thins |
| A-03 | Retry role will be decided before Cycle 1 | SCN-05 and UAT-006 blocked, acceptance cannot proceed |
| A-04 | CR-001 disposition will be approved before Cycle 1 | Scope uncertain, partial-fulfilment tests stay on hold |
| A-05 | Finance API permissions will be verified before execution | IF-001 tests fail for access reasons, not business reasons |

## Risks

| Risk | Response | Owner |
| --- | --- | --- |
| Retry authority stays unresolved | Escalate to sponsor for decision before entry, hold SCN-05 | Operations Director |
| Stub too clean to show real exceptions | Seed timeout, rejection and duplicate cases from proposed set | Finance API owner |
| Status availability has no measured baseline | Measure baseline in staging and agree target before N02 sign-off | Agency Test Lead |
| Testers unavailable | Secure named commitment during entry, timebox cycles | Operations Director |

## Non-functional acceptance

| Requirement | Verification | Result | Evidence |
| --- | --- | --- | --- |
| NFR-001 no second finance entry | Ledger check after UAT-002, UAT-003 and UAT-006 | NOT RUN | Pending |
| NFR-002 status availability | Access during agreed hours, baseline and target to be measured and agreed | NOT RUN | Pending |
| NFR-003 access denial | Unauthorized view and retry attempts via UAT-N03 | NOT RUN | Pending |

## Operational readiness checks

| Check | Status | Owner |
| --- | --- | --- |
| Staging to live cutover and rollback understood | Not started | TBD |
| Support ownership for failed imports defined | Not started, depends on retry-role decision | Operations Director |
| Runbook for investigate and retry available | Not started | TBD support rep |
| Audit log retention and review agreed | Not started | Sales lead and process owner |
| Finance stub behaviour documented for handover | Not started | Finance API owner |

## Acceptance recommendation

| Field | Value |
| --- | --- | --- |
| Recommendation | Do not accept, not ready for execution |
| Coverage achieved | 0 percent executed, all cases NOT RUN |
| Outstanding defects and their consequence | None logged, no evidence yet |
| Conditions, each with an owner and a date | Resolve retry role, owner Operations Director, date TBD. Approve CR-001 disposition, owner Sponsor, date TBD. Verify API permissions, owner Finance API owner, date TBD. Provision staging and stub, owner TBD, date TBD |
| Residual risk | High, no business evidence yet |
| Signed | Not signed, Operations Director, date TBD |

## Outputs

Executed tests with evidence, a defect log with every defect triaged, and a signed acceptance recommendation. None exist yet. This draft provides the planned cases and traceability for review.

## Review criteria

- Scope states what is and is not tested, and why
- Entry and exit criteria are explicit and measurable
- Every in-scope requirement maps to at least one scenario or case
- Scenarios are real business tasks run by business testers, supported by boundary and negative cases
- Environment and data are realistic and safe with synthetic data only
- Defects separate severity from priority and each has an owner
- The recommendation follows from the evidence, and conditions have owners and dates
