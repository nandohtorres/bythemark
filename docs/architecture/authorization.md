# Authorization, timing and distributed failure

[Project overview](../../README.md) · [System design](README.md) · [Incident recovery](../security/response.md)

The safety service owns the meaning of permission. The workflow records consent. The execution owner is responsible for checking that permission still applies when an external effect is possible.

![A scoped decision precedes a workflow claim and a fresh dispatch check. Provider acceptance and observation are distinct.](../../assets/diagrams/svg/04-authorization-and-execution.svg)

[Full-size diagram](../../assets/diagrams/svg/04-authorization-and-execution.svg) · [Editable view](../../assets/diagrams/source/04-authorization-and-execution.mmd)

## What is authorized?

A proposed scope names an owner, evidence of authority, exact assets, allowed operations, exclusions, limits and validity interval. Compile and sign a specific revision before activation. Approval refers to that signed revision, so a scope can be approved before it becomes active.

For an execution, bind one approval to one canonical subject. That subject includes the engagement, scope revision, resource, operation profile, job and limits. Separate lists of targets and actions would accidentally authorize combinations the human never saw. An approval covering a finite group includes an immutable membership list and a separate claim for each member.

| At this boundary | Required evidence | What changes the outcome |
|---|---|---|
| Human approval | Authenticated principal, fresh MFA, reason, exact subject and protected receipt | Edited subject or stale challenge requires new consent |
| Workflow resumption | Exact gate round, authenticated continuation and current cancellation state | A delivered callback alone cannot authorize work |
| Operation claim | Current scope, applicable restriction generations, unspent limits and unique operation identity | A concurrent claimant must read the winning state |
| Dispatch | Current fence, workload binding, clock margin and plan revision | Lost authority prevents a new send |
| Completion | Provider outcome linked to the attempt and independently observed state | A timeout leaves the effect unresolved |

For active testing in a personally owned scope, the proposed exception for a single operator requires recorded justification, fresh MFA, one test and a waiting period. Contracted work requires a distinct authorized approver. Neither arrangement authorizes testing without explicit scope.

## Example of the proposed timing policy

A ten-minute wait applies to active testing. The approval's end time is then the earliest of scope expiry, proof expiry, four hours after approval and one hour after the earliest permitted start. The schedule cannot restart a clock. The ten-minute wait is a design rule. The four-hour and one-hour limits are proposals pending an owner decision, and the example below uses them for illustration.

An approval at 10:00 UTC for a 13:30 start has an exclusive end of 14:00, if scope and proof remain valid. Dispatch plus worst-case remaining activity, including queuing and shutdown, must finish strictly before that end. A job with 20 minutes of remaining activity must start before 13:40:00 with a perfect clock and before 13:39:59 with one second of clock uncertainty. At whole-second precision the latest accepted dispatch is **13:39:58**. Dispatches at 13:39:59 and 13:40 are refused. Check the early side of uncertainty at start and the late side at expiry. Reject an unknown remaining bound. The stop budget never extends permission.

## One claim, uncertain delivery

Use conditional state changes in a single authoritative store for the claim, relevant revisions and reservations. A proposed DynamoDB transaction protects that local decision. It cannot commit a remote service operation in the same transaction. [DynamoDB transaction idempotency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) has a limited window. Keep an application-level operation record through the full retry and reconciliation horizon.

The claim also serializes writers. Reserve each member, interface and subnet by generation, so two valid operations cannot change the same resource. Bind the prestate and confirmation in the same transaction. A change made outside the workflow is drift: stop and reconcile, never overwrite it.

Consider a workflow that loses a response after the provider accepts a change.

1. Persist an attempt and mark it as sending before dispatch. A duplicate delivery returns the recorded attempt.
2. A timeout leaves an outstanding effect. Prevent a second sender from taking over solely because a lease expired.
3. Reconcile provider history and independent state against the intended subject and predecessor. A late response may update the observation, never the grant.
4. Withhold further conflicting changes while unresolved. Record partial exposure, alert the operator and keep a cleanup obligation even if the workflow aborts.

This is a design for detecting ambiguity. It cannot guarantee exactly-once external effects. [Step Functions redrive](https://docs.aws.amazon.com/step-functions/latest/dg/redrive-executions.html) can repeat work, so every resumed step needs the original operation identity.

## Emergency stop

A restrictive request must remain available during an audit outage. Record the request locally where possible and reconcile audit delivery later. Distinguish **requested**, **durably accepted**, **enforcement observed** and **audit recovered**. If no channel reaches the authority, show unconfirmed delivery and deny locally. Never imply remote enforcement from a button press.

Each clear names its domain, scope, cause and expected generation. A clear for an older generation is rejected, so a delayed clear cannot undo a newer stop. Outstanding restrictions combine. Clearing a stop invalidates grants issued before it, and resumption needs independent reconciliation.

Check current restrictions at claim, dispatch and continued use. The direct path targets 30 seconds. The proposed fallback budget allocates 15 seconds of residual permission, 5 seconds for uncertainty, 10 seconds for local restriction and 30 seconds for residual activity. Those allocations total 60 seconds. The ceiling is inclusive. They are requirements to challenge, not measured provider guarantees.

Measure operator-to-acceptance delay separately. For scheduled expiry, measure from the original effective instant. For accepted stops, record the last covered packet, API request and resulting provider effect separately. A lease cannot recall a provider operation already accepted. A path whose required bound cannot be demonstrated stays disabled. See the [validation plan](../validation/README.md) for examples.

If a path depends on shutting down an evaluator task, [Fargate's default stop timeout](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html) alone can consume the 30-second residual budget. Set a shorter bound with room for signaling and actual termination, then measure the entire path. Test network cutoff separately. Ending a process cannot undo an accepted provider request.
