# Architecture decision records

[Project overview](../../README.md) · [System design](../architecture/README.md) · [Open decisions](../roadmap/README.md)

These records capture design choices for the proposal. The **Cost and review trigger** paragraph in each record identifies what could change the design. No decision here authorizes a deployment.

## ADR 01 · Keep the observer outside the worker

**Problem.** A worker that controls the only evidence of its behavior can conceal a failure.

**Decision.** Give the worker a claim-submission path. Keep infrastructure observations, verifier execution, signing authority and expected outcomes under separate control. Bind comparisons to the same operation and interval.

**Alternative.** A worker-side logging companion is simpler to deploy. It can share the task's credentials and failure modes, so its output stays in the worker's trust domain.

**Cost and review trigger.** More identities and joins create gaps when evidence arrives late. If evidence of actual process activity is required, qualify a separate source or revisit the host model. See [evidence limits](../architecture/evidence.md).

## ADR 02 · Bind consent to one versioned operation

**Problem.** A reusable approval can survive a scope change, altered target or retry.

**Decision.** Bind actor, workload, purpose, resource, profile, revision and validity to a single subject. Recheck restrictions at use. A human approves a frozen manifest for bulk review, while each resource retains an individual claim.

**Alternative.** An engagement-wide approval simplifies scheduling but permits unintended combinations. A fresh interactive prompt for every deterministic defensive step increases response latency.

**Cost and review trigger.** Narrow grants can expire while work waits. Measure reapproval burden alongside unsafe admissions. The [four-hour and one-hour approval limits](../architecture/authorization.md#example-of-the-proposed-timing-policy) remain open.

## ADR 03 · Separate stopping from restoration

**Problem.** A kill switch that undoes containment can reconnect a compromised member. A stop that waits for a remote audit service can leave unsafe work running.

**Decision.** A restrictive stop takes precedence over audit availability. Keep applied restrictions in place. Require separate human restoration, current authority and independent reconciliation. Ordinary scope expiry requires full renewal.

**Alternative.** Timer-based release or a recovery-only extension can shorten an outage. Both create paths around current authorization.

**Cost and review trigger.** A long outage is possible if the owner, evidence or authority service is unavailable. Resolve emergency release scope and test delayed provider effects before activation.

## ADR 04 · Accept bounded loss of availability only under explicit policy

**Problem.** A blanket last-member veto can leave a confirmed compromised member serving. Acting twice on a repeated signal can instead cause an avoidable outage.

**Decision.** Require distinct confirmation per member under an explicitly authorized policy, preserve protected assets and action limits, and separately observe service continuity. No model may supply the deciding confirmation.

**Alternative.** Keep the last member online regardless of evidence, or quarantine every correlated resource in a single action. Both erase an important decision boundary.

**Cost and review trigger.** The proposed policy can take the service offline. The first case is restricted to an owned disposable pair. The policy cannot be generalized to client environments without independent review of impact and recovery.

## ADR 05 · Preserve history without claiming complete knowledge

**Problem.** A retained object may be authentic while other expected records never arrived.

**Decision.** Separate commit, retention and witness receipts. Record source obligations and reconcile the observed population. Keep protected original history, case-scoped queries and a separately keyed recovery copy. Append amendments.

**Alternative.** A single searchable log store reduces operational work, but concentrates deletion, mutation, query and recovery authority.

**Cost and review trigger.** Replication creates cost and privacy obligations. A common administrator or regional outage remains a risk. Exclude data whose retention constraints cannot be honored across all copies.

## ADR 06 · Put deterministic checks around optional AI

**Problem.** A plausible explanation can change a human decision even when its source is incomplete or malicious.

**Decision.** Qualify narrow tasks separately. A software broker checks evidence, privacy, resource limits and authorization. Keep operational credentials and release authority outside the model. Preserve the original view and a human decision record.

**Alternative.** An agent with broad retrieval, messaging and remediation permissions would reduce handoffs while increasing the consequences of a mistaken or manipulated result.

**Cost and review trigger.** The system may withhold useful advice. Enable assistance only if [paired evaluation](../ai-governance/README.md) shows a meaningful gain without an unacceptable safety regression.

## ADR 07 · Preserve uncertainty across workflow retries

**Problem.** A process may fail between submitting a request and recording its result.

**Decision.** Record the attempt before dispatch. Treat a lost response as outstanding work until independently reconciled. Transfer ownership only through a reviewed state transition with fresh authorization.

**Alternative.** Automatically retrying on timeout improves apparent liveness but may repeat a consequential effect.

**Cost and review trigger.** Some operations require human investigation. A provider-specific retry policy needs evidence of idempotency, retention duration and behavior under ambiguous failure.

## ADR 08 · Keep evaluation authority outside the proposed change

**Problem.** A proposed change could redefine the tests that decide whether it is safe.

**Decision.** Use a separately controlled evaluator, frozen expected results and review bound to the exact revision. A second trusted human authors restricted changes and the accountable owner reviews them. A change in safeguards invalidates affected evaluation approvals.

**Alternative.** Self-approval with a separate automation identity separates credentials while leaving the same person responsible for both judgments.

**Cost and review trigger.** A solo operator may have to wait for a qualified author. Emergency restriction remains available independently of the normal change process. See [secure delivery](../security/delivery.md).
