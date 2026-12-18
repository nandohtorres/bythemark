# System design and AWS trust boundaries

[Project overview](../../README.md) · [Authorization](authorization.md) · [Evidence](evidence.md) · [Threat model](../security/README.md)

**Design question.** If a worker gives a plausible but false account of its own work, what else would the operator have to trust to challenge it?

The reference environment is an owned AWS lab with a disposable two-member service. The operator, policy service, worker, executor, evidence custodian and verifier have different responsibilities. Their independence depends on identities, permissions, deployment paths and sources. Simply placing them in different accounts cannot establish that independence.

![Safety decides eligibility, orchestration coordinates steps and the verifier evaluates claims.](../../assets/diagrams/svg/03-six-subsystem-architecture.svg)

[Full-size diagram](../../assets/diagrams/svg/03-six-subsystem-architecture.svg) · [Editable view](../../assets/diagrams/source/03-six-subsystem-architecture.mmd)

## Logical interfaces

| Producer | Consumer | Minimum contract | Reject when |
|---|---|---|---|
| Safety | Workflow and execution | Signed decision, authenticated actor and workload, exact subject, audience, revision, validity and limits | Wrong operation, stale state, expired proof or applicable restriction |
| Evaluation | Evidence intake | Assignment, attempt, claim, observation interval and supporting references | Submitted identity conflicts with authenticated origin |
| Defense | Workflow and verifier | Member revision, authorized action, prestate, outstanding steps, results and release history | A prior effect is ambiguous or the member changed |
| Knowledge | Authorized reviewer | Approved partition, fact revision, source, freshness, redaction and withdrawal status | Subject is outside the active engagement or a source was withdrawn |
| Orchestration | Safety and domain owners | Human decision, signed subject, gate revision, cancellation state and claim reference | Consent comes from a previous workflow round |
| Infrastructure and evidence | Operator and control owners | Protected observations, source coverage, verification rule, disposition and gaps | Missing evidence is presented as success |

Each owner writes its own state. Other components receive versioned projections. Durable records support reconstruction after a missed event. Consumers cannot treat a notification as a fresh authorization decision.

## Candidate AWS layout

![The evaluator reaches members through a TLS proxy and internal load balancer. Logging and recovery use different accounts.](../../assets/diagrams/svg/02-aws-trust-boundaries.svg)

[Full-size diagram](../../assets/diagrams/svg/02-aws-trust-boundaries.svg) · [Editable view](../../assets/diagrams/source/02-aws-trust-boundaries.mmd)

The design separates nine account roles. The separate cloud lab (last row) is outside the first demonstration. The split is a reviewable proposal. No accounts have been provisioned for this design.

| Account role | Owns | Boundary to test |
|---|---|---|
| Organization management | Federation, organization policy and trail setup | No routine workloads or automated deployment trust |
| Control plane | Approval gates, policy, workflow and restricted executor | Cannot replace the verifier or rewrite its evidence |
| Sandbox | Disposable service pair and bounded evaluator in separate networks | Evaluator cannot reach service members directly or read evidence back |
| Security tooling | Controlled gateway, observer, independent verifier and witness | Read-only source access, distinct verdict and witness signing permissions |
| Logging | Authenticated intake, ledger, retained objects and original trails | No service execution or ability to supply the verifier's conclusion |
| Recovery | Destination-owned copies, keys and recovery inventory | Distinct recovery credentials, no standing write-back to the source |
| Development | Isolated proposed changes with synthetic fixtures | No sensitive data, privileged planning or production identity |
| Staging | Reviewed artifacts and synthetic acceptance | No authority to redefine expected outcomes or promote itself |
| Separate cloud lab | Reserved for a later owned posture exercise | No dependency for the initial service demonstration |

The separate cloud lab is reserved for the planned second demonstration: read-only cloud-posture review and IAM privilege-path analysis against a deliberately vulnerable lab account. It has no dependency on, or access to, the service-pair lab used by the first milestone.

The same human may ultimately control several accounts. A recovery account can preserve access after losing a logging credential while still sharing an administrative failure domain. [AWS Organizations documents limitations of service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html), including the management account and service-linked roles. Review trust policies, resource policies, permissions boundaries, role-passing permissions, key grants and who can change each one.

## One request through the lab

1. An operator approves a bounded check against an owned service. The workflow creates a job reference. A dispatcher binds it to a pinned workload and a unique assignment.
2. The evaluator reaches a controlled gateway over a proposed AWS PrivateLink service path. A second private path connects the gateway to an internal Network Load Balancer and the service pair. Each one-way path has its own endpoint service, load balancer and endpoint policy. [By default](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/network-load-balancers.html) each Network Load Balancer node routes only to targets in its own Availability Zone. With one member per zone, enable cross-zone load balancing deliberately and exercise both zonal entry points. No general internet egress or alternate member listener belongs in this fixture.
3. The gateway checks current scope, workload identity and an expiring permission before forwarding. The gateway is the trusted capture point for R. It binds assignment, attempt, challenge, upstream connection, member proof, response digest and interval to an independently controlled inventory revision. The observer records that binding outside the worker's control. If the gateway itself is suspect, attribution of R is unknown. An independent client measures service continuity over its own path.
4. The worker submits a claim through authenticated intake. The verifier compares it with gateway evidence, independently observed configuration and coverage. It returns a bounded verdict to the human reviewer.

The account diagram groups development and staging visually. They have separate account roles. The observer arrow represents a separate service check through the load balancer. It shows availability, never which member served R. The containment arrow represents a request through a scoped executor. The independent continuity client and detailed verdict path are omitted.

The control plane can request an approved containment action through a separate, narrowly scoped execution identity. Neither the observer nor the evaluator can make that change. The gateway's access to lab plaintext is itself sensitive. Limit interception to the owned lab and avoid recording request bodies.

## The identity problem

Private routing establishes reachability. To attribute a request, the proposed gateway binds a one-time enrollment to a server-assigned role and a short-lived client key. Proof of possession, audience and assignment must agree at use. An attacker holding the role before enrollment may register the wrong key. Task-level credentials also do not identify a particular process inside that task. See [Amazon ECS task IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html).

For the upstream hop, the proposed fixture uses a single fresh connection, a unique challenge and distinct member keys mapped to a frozen inventory. Reuse, forwarding, retries or ambiguous key custody invalidate host attribution. A separate successful request proves availability for that request only. The [evidence specification](evidence.md) describes how to record uncertainty.

## Operational cost

Long-lived private endpoints, monitoring, retained evidence and recovery copies can dominate the cost of an idle lab. Before removing a control path, establish that no active or held resources depend on it, reconcile pending provider actions and demonstrate continued monitoring and safe reactivation. A lower estimated bill cannot justify a blind recovery path. No production cost or capacity target has been established.
