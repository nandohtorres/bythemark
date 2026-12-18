# Incident response, containment and restoration

[Project overview](../../README.md) · [Threat model](README.md) · [Stop semantics](../architecture/authorization.md) · [Validation](../validation/README.md)

The operator needs separate answers to three questions. What did ByTheMark observe? What is it currently allowed to do? What evidence supports returning the service to use?

![The restrictive ACL stays in place until a fresh human decision and the final traffic check.](../../assets/diagrams/svg/07-incident-response-and-recovery.svg)

[Full-size diagram](../../assets/diagrams/svg/07-incident-response-and-recovery.svg) · [Editable view](../../assets/diagrams/source/07-incident-response-and-recovery.mmd)

## From weak signals to one incident

Suppose an approved configuration change is followed by a different workload identity and a drop in audit receipts. A deterministic correlator joins the service, environment, revision, resource identity, source lineage and observation interval inside one engagement. It preserves contrary observations and records an explicit gap for the missing receipts.

A planned identity change could explain one signal. It cannot explain away the missing records. Review the actual change manifest, an unaffected comparison service and independent collection health. Three copies of the same provider event count as one origin. Cross-source correlation raises a lead. It cannot authorize containment.

## Who owns the response?

Record detection, notification attempts, delivery where known, authenticated human acknowledgment, investigation, mitigation, disposition and independent verification separately. These events may arrive out of order.

- Page immediately for reviewed urgent conditions. Lower urgency work needs an owner, due time and maximum age.
- Bind an acknowledgment to the current incident, escalation round and duty assignment. It grants no operational permission.
- A failed channel triggers an approved alternate route. A missed acknowledgment deadline escalates without restarting the clock on retries. If no responder is available, display the coverage gap.
- Track investigation progress after acknowledgment. Keep unanswered incidents in the response metrics. A messaging receipt cannot close an incident.

Stop and evidence collection must remain independent of the message provider and the optional model. Actual routes, staffing and response deadlines remain deployment decisions.

## Reference containment action

The proposed two-member lab uses dedicated member subnets and a separate observation path. Each authorized operation captures the member's complete interface set, original security groups, subnet association, approved restrictive state and expected revision. Protect unrelated interfaces, management, evidence and recovery systems.

A narrowly authorized executor requests the specified restrictive security group and dedicated subnet network ACL changes. It records each step independently and checks the resulting state. A partial application can leave a service exposed. Never infer complete isolation from the first successful change.

Apply the restrictive group first, then associate a prebuilt quarantine ACL. [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) are stateless, so rules can block packets crossing the subnet boundary even on an existing flow. This does not establish coverage of every traffic path or a propagation deadline. Separate the permission to apply containment from the permission to restore. [Replacing an ACL association](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ReplaceNetworkAclAssociation.html) returns a new association ID, so record each one. Restoring the original ACL is a new association, not a replay. Restore groups while the restrictive ACL remains attached. Read back the exact group sets, membership and rule revisions, then recheck authority before restoring the original ACL last. Reconcile an ambiguous response. Never retry blindly. If quarantine no longer holds, report exposure immediately.

Two provider behaviors make verification essential.

- [EC2 connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html) can preserve existing tracked connections after a security group rule changes.
- [Network Load Balancer health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/target-group-health-checks.html) can fail open when all targets are unhealthy. Routing health cannot serve as the security boundary.

Report four results separately: configuration, A reachability, attribution of R and continuity through B. Hold an A connection open before the change. Then challenge it and a fresh A-directed attempt from an authorized independent test point while a control succeeds. If the fixture cannot target A, the result for A is unknown. One verified A reply contradicts cessation even when other samples are missing. An outage with a failed observation path is ambiguous. This fixture cannot establish general host quarantine. The effective permissions for each network change, including denial of changes to a sibling, remain unproven.

## When both members are affected

Under a separately approved policy, two independently confirmed compromised members may both require containment, including the final serving member. That choice accepts a service outage to limit exposure. A confirmation comes from an approved source independent of the trigger. It matches the exact account, Region, member and revision within a declared interval, and it is consumed once. Stale, aggregated, synthetic or shared-origin confirmations are rejected. Each member still needs its own evidence, available scope and global capacity, current policy, audit and absence of an applicable stop. Duplicate alerts cannot consume the other member's authorization.

A quiet lab exposes a flaw in a relative storm threshold. If the baseline is zero, any positive incident count can exceed a multiple of that baseline. Missing history is also unsafe. Preserve the restrictive result until a cold-start policy is reviewed. Do not manufacture benign incidents to qualify automation.

## Suspending a suspect worker or signer

A contradicted claim challenges attribution. It does not by itself establish compromise. On credible suspicion, an authenticated responder can suspend the assignment without the worker's cooperation, even while audit is degraded.

1. Preserve the case and advance the restriction generation for that identity.
2. Block scheduling, role reissue and new enrollment. Invalidate the client binding.
3. Cut open streams, stop the task and deny existing role sessions. [Revoking role sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html) invalidates credentials issued before a cutoff, not sessions assumed after it, so reissue must already be blocked.
4. Quarantine late submissions with their original timestamps and origin evidence.
5. Reassess dependent verdicts since the last independently trusted point.
6. Independently verify that an old session, a new enrollment and a held stream all fail while unrelated work continues.

Restoration requires a reviewed replacement with a new identity. A suspect verifier, signing key or witness follows the same pattern. Each issuer can be suspended independently. Dependent automation holds, and linked reassessments are issued under a reviewed replacement. A suspect signer cannot certify its own recovery.

## What a stop changes

| Condition | New work | Existing containment |
|---|---|---|
| Test-specific stop | Deny covered checks | Remains in force |
| Pause on new defensive actions | Deny further applications within scope | A separate authorized restoration review can still be considered |
| Proposed emergency freeze | Deny covered operations including release | Preserve restrictions until separately cleared |
| Expired scope | Deny positive work | Require full renewal and a fresh release decision |
| Unknown authority or disputed prerequisite | Hold dependent decisions | Investigate actual state and preserve existing protection |

Apply all relevant restrictions. Clearing one cause cannot clear the others. The exact breadth of the proposed freeze and any emergency procedure during authority loss remain under review.

## Safe restoration

1. Reconcile every issued step, including ambiguous provider submissions. An expired lease or failed workflow cannot prove completion.
2. Establish current ownership, safe state and absence of drift. Reject a baseline that would restore a compromise.
3. A human authorizes one precise plan with fresh authentication, audited identity and the expected resource revision. A scope renewal alone changes no resource.
4. Recheck before each step that could restore traffic. If interrupted, reconcile actual exposure. Do not assume that a failed release left the member isolated.
5. Independently observe the intended access and service health. Preserve the decision history, close outstanding obligations and require a new decision for unresolved members.

A bulk request freezes its membership. It cannot cover future resources. The proposed policy stops on the first unresolved member and reports partial completion. No timer, alert acknowledgment or model output restores a resource.
