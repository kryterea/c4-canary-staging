# Change Request and Impact Assessment - CR-002 Show Finance acknowledgement state to prevent unsafe retry of timed-out orders

## Document Control

| Field | Value |
|---|---|
| Change ID | CR-002 |
| Status | Draft |
| Proposal | Show Finance acknowledgement state to prevent unsafe retry of timed-out orders |
| Disposition sought | New request for future-release review, separate from CR-001 |
| Baseline effect in this draft | None - current baseline remains in force, implementation deferred |
| Authorisation for this draft | Permission to draft for review only, not permission to implement |

## 1. Purpose and authorisation

This draft assesses a new future-release change from the sent Finance acknowledgement proposal. It keeps the proposal evidence, impact and stakeholders. No implementation, feasibility claim, interview, permission or approval is claimed. Consultation and implementation approval are pending sponsor, Finance API owner and test lead review.

## 2. Request description

Allow the intake queue and order detail to show Finance acknowledgement state for timed-out orders, keyed to the original order ID and idempotency key, so a coordinator can check whether Finance already received the order before retrying. The work retains the existing Finance API and does not replace the finance system.

For design comparison only, this draft assumes the existing Finance API can be read for acknowledgement state using the original order ID and idempotency key. Assumption (ASM-001). Permission and state mapping remain to be confirmed before any implementation.

## 3. Evidence of need and retry harm

Sources are synthetic interview-style fixtures provided for problem evidence only. No live behaviour, measured duplicate rate or actual duplicate incident is claimed.

- beacon-c6-c8-intake-observations.txt [source-version-id 13fd431c-9bc4-4b5e-91dd-901c1449736c]: Sales coordinator states: reopened a timed-out order because they could not tell whether Finance had already received it; need to see whether Finance accepted the order before retry.
- beacon-c6-c8-drive-operations-observations.txt [source-version-id 1f6045d9-723b-41cd-8d20-532815b77913]: Operations director states: queue needs to display Finance acknowledgement state so sales does not silently resubmit timed-out orders. Sales lead states: discrepancy report needs original intake ID and retry outcome for reconciliation. Both note the existing Finance API is retained.
- beacon-c6-c8-reconciliation-observations.txt [source-version-id 3d74ca24-b997-4e95-a59b-f1df0cb17581]: Finance API owner states: on timeout needs original order ID and idempotency key to reconcile before retry; currently searches logs by hand because the queue hides the original order ID. Operations director states: workflow must retain auditable link between first attempt, retry and outcome.

Interpretation: hidden acknowledgement state creates unsafe-retry and reconciliation risk through duplicate entry and missed status updates. The canary has no measured duplicate rate and no actual duplicate incident. This risk is precautionary. Assumption (ASM-003).

## 4. Baseline and traced footprint

This is a new request. Change Request and Impact Assessment - CR-001 is separate and unchanged. Current baseline remains in force until a future decision.

| Baseline document | IDs touched | Nature of touch if approved |
|---|---|---|
| Software Requirements Specification - Beacon Order Intake | FR-004 | Direct: gate acknowledgement and retry display on Finance confirmation and timeout handling |
| Software Requirements Specification - Beacon Order Intake | FR-005 | Direct: extend authorised status view to include acknowledgement state, original order ID and idempotency key reference |
| Software Requirements Specification - Beacon Order Intake | FR-006 | Direct: gate retry of timed-out orders on known acknowledgement state, reuse original key |
| Software Requirements Specification - Beacon Order Intake | FR-007 | Direct: audit acknowledgement-state views, retry decisions and denials with actor, timestamp and key linkage |
| Software Requirements Specification - Beacon Order Intake | IF-001 | Direct, allocation uncertain: read of Finance acknowledgement state, permission and state mapping to be confirmed |
| Epic and User Stories - Beacon Order Intake | STORY-004 | Direct: acknowledgement control reflects confirmed versus timed-out versus unknown |
| Epic and User Stories - Beacon Order Intake | STORY-005 | Direct: status history shows acknowledgement state with guidance to check or escalate when unknown |
| Epic and User Stories - Beacon Order Intake | STORY-006 | Direct: safe-retry rule extended to timed-out orders, no blind retry when state unknown |
| Beacon Order Intake - Proposed Process Model Current vs Proposed | Timeout to Pending path | Affected if approved: show check-acknowledgement before assign follow-up |
| User Acceptance Test Plan | Timed-out order and retry cases | Affected if approved: add acknowledgement-state and gated-retry cases, excluded until approved |

No requirement, story, process model or test case is changed by this draft.

## 5. Options considered - qualitative

| Option | Relative effort | Benefit | Retry risk | What would change the choice |
|---|---|---|---|---|
| A. Do nothing, keep current status view | No change work | No benefit, unsafe-retry risk remains | Unchanged hidden-state risk | Evidence that timed-out retry is already safe |
| B. Show acknowledgement state and gate retry (proposal) | New design, build and test work to be estimated | Coordinators see accepted versus timed-out versus unknown before retry; reconciliation retains key linkage | Lower if permission and mapping confirmed and unknown blocks retry; higher if mapping wrong | Finance owner confirms read permission and state mapping, feasibility confirmed, sponsor funds and test lead accepts test scope |
| C. Show state without gating retry | Smaller display work to be estimated | Visibility only | Remains if retry still allowed when unknown | Evidence that guidance alone prevents blind retry |

Deferral of implementation pending review is recommended because permission, feasibility, cost and test scope are unverified. This reasoning assumes display plus gating is the effective pattern. Assumption (ASM-003).

## 6. Impact assessment

| Dimension | Impact in this draft |
|---|---|
| Scope | No change now. If approved, future-release addition to intake and status workflow only, finance system replacement excluded. |
| Functional and stories | As traced in Section 4. Detail design to be defined after Finance owner confirms IF-001 mapping. |
| Non-functional | Availability of status view and time to locate acknowledgement state to be measured; no baseline or target set. See Section 12. |
| Cost and schedule | Unknown. Provisional planning input only: five person-week RICE estimate from the sent proposal, not estimated or committed. Assumption (ASM-002). Substantive estimate to be produced by the estimator using an agreed method and settled by the sponsor. |
| Risk if implemented without gates | Duplicate finance entry from blind retry, wrong state mapping, unauthorised retry, audit gap. |
| Risk under this deferred draft | No implementation risk taken. Underlying unsafe-retry risk persists until decided. |
| Benefit | Earlier prevention of silent resubmission and faster reconciliation. Volume and value to be measured from workflow logs and agreed with sponsor. No benefit figure claimed. |
| Resources | Designer, builder and estimator to be assigned by role. No named individual claimed. |
| Operational readiness | Handoffs, queue operation and support guidance would need revision if approved. None revised now. |
| Compliance and control | Role-based view and retry with denial logging to be confirmed against access policy. Policy owner to confirm. |

## 7. Test criteria - to be run only if approved

No test execution claimed. Proposed observable criteria for test lead review:

- Given a timed-out order whose Finance acknowledgement is confirmed, when viewed by an authorised coordinator, then accepted state, original order ID and idempotency key linkage are shown and retry is not offered as needed.
- Given a timed-out order with no Finance confirmation, when viewed, then timed-out state is shown with guidance and retry remains gated.
- Given acknowledgement state unknown, when retry is attempted, then retry is blocked with guidance to check status or escalate and the attempt is audited.
- Given an unauthorised actor attempts to view acknowledgement state or trigger retry, when attempted, then access is denied and the denial is audited.
- Given a retry after confirmation of non-receipt, when retried, then the original idempotency key is reused and a single finance entry results.

Pass thresholds, data volumes and timing targets are open measurements. Baselines to be measured from intake and finance logs over an agreed period; targets to be agreed with the sponsor on test lead advice. See Section 12.

## 8. Rollback and recoverability

If approved and later withdrawn, rollback contains work to the intake presentation and audit linkage. Assumption (ASM-004). No finance data migration is assumed. Rollback would disable the acknowledgement-state display, restore the prior status view, keep the audit link between first attempt, retry and outcome, and bar further gated-retry use until re-approved. Rollback procedure and owner to be agreed with the Finance API owner and test lead before build.

## 9. Consultation plan - required, none done

No project stakeholder has been directly consulted in this staging certification. Source: user confirmation in this turn. The fixtures are synthetic evidence for the problem only, not consultation. Permission to read Finance acknowledgement state is not claimed.

| Role | Status | Question they must answer |
|---|---|---|
| Sponsor, operations director | Required, pending | Priority, budget, schedule, and defer versus proceed to future release |
| Process owner, sales lead | Required, pending | Operational need for acknowledgement display and discrepancy-report fields |
| Finance API owner | Required, pending | Read permission, acknowledgement contract and state mapping, idempotency-key reuse rule, throughput constraint |
| Coordinator and support staff | Required, pending | Queue usability for timeout handling and safe follow-up |
| Test lead | Required, pending | Test scope, data, environment and acceptance thresholds |

Consultation evidence to be kept: interview notes, sign-off record or permission record for each role. Feasibility, cost, dates, interviews and approvals remain pending with owners by role.

## 10. Recommendation and decision gate

Recommendation: Defer implementation. Keep the current baseline in force. Hold this request as a new future-release item separate from CR-001 for sponsor, Finance owner and test lead review.

Reason: unsafe-retry risk is credibly described in synthetic evidence but permission, state mapping, feasibility, cost, schedule and test scope are unverified. Proceeding now would risk duplicate entry on an unconfirmed contract.

Next evidence to reopen: Finance owner permission and mapping; feasibility note; estimator-produced cost and schedule; agreed throughput and error baselines and targets; consultation records; test lead test scope. Decision authority to be exercised by the change authority on sponsor recommendation. Decision log entry to be created on real decision. None claimed now.

## 11. Assumptions to confirm

| ID | Assumption | Basis | Impact if wrong | Who confirms |
|---|---|---|---|---|
| ASM-001 | Existing Finance API can be read for acknowledgement state by original order ID and idempotency key for design comparison; permission and mapping still pending | Reasoned scoping position authorised by user for comparison only; project retains existing Finance API | Design alternative invalid; revised integration or re-scope needed | Finance API owner |
| ASM-002 | Five person-week RICE figure from the sent proposal is usable as provisional planning input only, not as estimate or commitment | User-directed provisional input; no estimation method applied | Sequencing discussion misleads commitment; full estimate still required | Sponsor on estimator advice |
| ASM-003 | Showing acknowledgement state and gating unknown-state retry will reduce unsafe retry without changing finance import semantics | Reasoned analyst position from timeout-retry harm pattern in fixtures; unproven in this context | Benefit overstated or workflow needs stronger control | Sales lead and Finance API owner |
| ASM-004 | Build and rollback can be contained to queue views and audit linkage without finance data migration | Reasoned containment position; no finance replacement in scope | Wider impact, migration and stronger rollback needed | Finance API owner and test lead |

## 12. Open measurements and limitations

- Budget: metric is implementation plus retest cost. Baseline and target to be measured or agreed. Settled by sponsor on estimator advice. No amount claimed.
- Delivery date: metric is elapsed time to future-release readiness. Baseline and target to be agreed. Settled by sponsor. No date claimed.
- Throughput: metric is intake orders and Finance API reads per agreed period. Baseline and target to be measured from workflow logs. Settled by Finance API owner with sponsor. No figure claimed.
- Error baseline: metric is share of timed-out orders retried without known acknowledgement state and share resulting in duplicate finance entry. Baseline and target to be measured from logs and agreed. Settled by sponsor on Finance owner and test lead advice. No rate claimed and no duplicate incident claimed.
- Feasibility of IF-001 acknowledgement read remains unverified. Owner: Finance API owner.
- All consultations, interviews, permissions and approvals remain pending. Owners by role in Section 9.
- This draft changes no baseline and authorises no build or test execution.
