# Threat model

[Project overview](../../README.md) · [AWS boundaries](../architecture/README.md) · [Incident response](response.md) · [Delivery](delivery.md)

The first asset to protect is **authority to act**. The next is the evidence an operator needs to recognize a bad decision. An attacker who can change either the safeguards or the account of what happened can undermine the value of the entire exercise.

## Trust assumptions

Assume a faulty worker, a compromised service identity, malicious text in an advisory, an operator mistake, a bad change or loss of a monitoring channel. Evaluate whether another independently controlled path can detect the failure. Record common dependencies rather than counting different copies as independent sources.

The design depends on correct identity issuance, usable clocks, integrity of the control plane and adequate collection before a failure. An administrator able to replace both the source and verifier can invalidate their independence. No claim of resistance to collusion among all controlling authorities is made.

| Scenario | Preventive boundary | Independent challenge | Residual risk |
|---|---|---|---|
| Worker submits a false origin | Resolve identity from the authenticated route and server assignment | Compare assignment, receipt and separate connection record | Stolen credentials before enrollment |
| Approval reused after cancellation | Current revision and restriction checks at dispatch | Replay a stale job reference in an inert fixture | A provider call may have crossed the boundary already |
| Evidence silently disappears | Independently recorded obligations and witnessed heads | Compare expected records, versions and monitor heartbeats | Total observer loss leaves an uncertain interval |
| Valid operator session reads too broadly | Case-scoped fields, cumulative volume limits and step-up review | Reconcile allowed purpose against returned fields and aggregate reads | Authorized plaintext can still be copied |
| Incident is closed by an unanswered alert | Explicit ownership and independent closure evidence | Test failed delivery and absent responders | One operator cannot guarantee staffed coverage |
| Change weakens its own checks | Independently controlled policy and isolated proposed code | Change the reviewed revision and challenge the status source | Shared administrator or build dependency |
| Model repeats instructions embedded in evidence | No operational tools, minimum disclosure and independent output checks | Evaluate untrusted text with the model disabled and enabled | Human overreliance on a persuasive explanation |
| Security worker is compromised | Suspend the assignment, block reissue and enrollment, deny existing sessions | Confirm that an old session, a new enrollment and a held stream all fail | Effects accepted before suspension |
| Restored backup reintroduces authority | Reconcile current restrictions and expired data before reactivation | Compare recovery state against independent checkpoints | A regional loss may affect both copies |

## Machine-speed attacks

The FBI's December 2026 advisory, [I-120526-PSA](https://www.ic3.gov/PSA/2026/PSA261205), describes largely automated intrusions. It recommends automatic credential revocation and system isolation, followed by human review. ByTheMark takes the same shape: preapproved, bounded containment acts quickly, and a human owns investigation and restoration.

- Machine credentials are short-lived and task-scoped. No standing worker credential exists.
- Containment and other defensive API calls have their own rate and spend limits, separate from model budgets. Exhausting a limit holds new work and never releases containment.
- An IP address or User-Agent alone never triggers a consequential action. The advisory warns that both can be spoofed or stale. Corroborate against current telemetry.
- Workloads reach AI providers only through the broker. A direct provider connection is a finding.

Behavioral detection of automated attacks is outside this release.

## Minimum disclosure

Consider a reviewer asking whether a finding is still open. The presentation service needs a disposition and the limits of its coverage. It does not need a general query credential, an entire incident archive or private key access.

Resolve opaque references inside the approved partition. Authenticate the reviewer and service again at use. Enforce case membership, permitted operation, output fields, time window and cumulative data volume. A raw investigation requires a distinct reviewed path. Check object storage and cached query results as well as the front-end permission. An application-level filter cannot compensate for a direct read grant.

## Abuse of trusted identities

A credential identifies a principal. It does not establish who was using the device or why. Correlate session and enrollment records, independent observations, relevant changes and contradictory facts before assigning responsibility. Route suspected misuse of protected operator identities for human investigation. Never let a model label a person malicious or grant itself access to investigate.

## Out of scope

The reference exercise has no public target, client data, counterattack, general-purpose remote execution or unrestricted discovery. Its conclusions are bounded to specific members, requests, observations and time windows. They cannot establish enterprise-wide protection.
