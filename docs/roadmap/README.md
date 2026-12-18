# Roadmap and open engineering decisions

[Project overview](../../README.md) · [Decisions](../decisions/README.md) · [Validation](../validation/README.md)

**Current stage:** architecture and design specification. No working system or cloud deployment is included. The order below is dependency-driven. It makes no delivery-date commitment.

## Proposed sequence

| Stage | Exit condition |
|---|---|
| 1. Establish authority | Define bounded scope, approvers, emergency limits, data classes, ownership and cost ceilings |
| 2. Protect the change path | Demonstrate human separation for restricted changes and trusted evaluation of inert proposals |
| 3. Establish evidence custody | Verify source inventory, key separation, independent observations, restriction delivery and recovery access |
| 4. Rehearse without external effects | Exercise workflow cancellation, ambiguous delivery, identity denial, incident escalation and corrections using synthetic fixtures |
| 5. Observe a passive lab | Establish a reproducible baseline for the service pair and its independent control path |
| 6. Supervise one reversible change | Demonstrate observed containment, continuity, dispute handling, human restoration and cleanup before considering automation |
| 7. Qualify bounded automation | Compare decisions in shadow mode, inspect failures, resolve stop guarantees and obtain an explicit human decision for the exact policy |
| 8. Evaluate optional assistance | Compare model-assisted decisions against the complete model-off baseline with an independent reviewer |

The read-only cloud-posture demonstration in the separate cloud lab follows the first service demonstration and is not yet sequenced. The first credible demonstration must work without a model provider. Each stage can stop without granting authority to proceed.

## Open before operational use

| Decision | Candidate direction | Evidence or choice still needed |
|---|---|---|
| Approval lifetime | Separate advance-consent cap from usable duration | Approve the exact clocks and validate delayed starts, cancellation and uncertainty |
| Stop boundary | Account separately for traffic, API calls and later effects | Resolve which completion guarantees are required and prove each enabled path under disconnection |
| Recovery during an outage | Require independently verified completion and a narrow human decision | Decide emergency freeze scope, authority-loss conditions and partial bulk behavior |
| Workload and member identity | Bind separate identities to a single assignment and observed request | Demonstrate key custody, enrollment, revocation and [suspension of a suspect worker](../security/response.md#suspending-a-suspect-worker-or-signer). Decide whether a separate producer signature is required |
| Process visibility | Keep worker claims separate from externally visible activity | Qualify an independent process source or narrow the assurance claim |
| Evidence deadlines | Track distinct missed checks and immediate tamper stops | Validate source latency, monitor independence and response to false pauses |
| Topology and cost | Begin with protected monitoring and recovery paths | Verify private service reachability, availability boundaries, operating expense and budget |
| Evidence keys | Separate key administration, alarms and destination-owned recovery | Prove logging administrators cannot disable recovery or suppress alerts. Rehearse loss of source decryption and validate replicas |
| Privacy | Minimize before collection and track copies through deletion | Confirm data classes, retention, legal obligations and actual disposal behavior |
| Delivery authority | Keep automated contributions disabled pending trusted review | Prove that contribution rights cannot silently grant approval or change the evaluator |
| Quiet environments | Retain restrictive storm behavior | Decide how to qualify an empty baseline without inventing activity or weakening protection |

## Evidence needed beyond the lab

A controlled demonstration cannot establish client readiness. Any expansion would require explicit contractual scope, a staffed escalation plan, service-specific risk treatment, applicable privacy review, justified availability commitments and independent testing. No unattended operation is assumed.
