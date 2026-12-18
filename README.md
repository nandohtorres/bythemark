# ByTheMark — Cloud Security & AI Governance Architecture

![ByTheMark: cloud security and AI governance architecture, v0.7.1 design specification. Banner art: Heaving a Lead, 1807.](assets/diagrams/svg/00-readme-header.svg)

**v0.7.1 · Architecture and design specification · Proposed AWS design**

A defensive security architecture designed to independently verify whether its controls actually worked within explicitly authorized environments, with authorized offensive testing planned for a later milestone. The first proposed check is a benign request to an owned service.

How would you detect a compromised security worker that reports a successful check against the wrong server?

ByTheMark separates permission to run a check, execution of the check and verification of the result. An independent observer can challenge the worker's claim. If the evidence is incomplete, the operator sees **unknown** and dependent automation waits. The design keeps that entire path usable with AI switched off.

The name comes from the leadsman's call. Sailors checked depth with a lead line instead of trusting the chart, and called "by the mark" only when the water met a marked point on the line. This design holds claims to the same standard: measured evidence, or unknown.

This repository contains a specification and proposed tests. There is no software, deployment, measured performance, certification or independent audit.

[System design](docs/architecture/README.md) · [Eight decisions](docs/decisions/README.md) · [Threat model](docs/security/README.md) · [Validation plan](docs/validation/README.md)

## What would convince you that a service was isolated?

A network change to isolate member A succeeds. The service behind the load balancer still answers. A worker then claims that member A answered request R.

| Independent evidence for R | Verdict on the worker's claim |
|---|---|
| Verified binding to A | **Supported** · Investigate the apparently failed restriction |
| Verified binding to B | **Contradicted** · B answered, but another route to A could remain open |
| Only a generic success response | **Unknown** · Service availability cannot identify the responder |

## How it works

An operator approves a bounded operation in an owned lab. A policy service checks the exact subject again at dispatch. An evaluator reaches the service through a controlled gateway. Separate credentials protect the evidence intake and verifier. Any change to the service requires its own authority.

![An operator scopes a lab check. A separate observer supplies evidence for a verifier. AI advice is optional.](assets/diagrams/svg/01-system-overview.svg)

[Open the overview at full size](assets/diagrams/svg/01-system-overview.svg) · [All diagrams and editable sources](assets/diagrams/README.md)

| Subsystem | Responsibility | Limit on authority |
|---|---|---|
| 01 · [Safety](docs/architecture/authorization.md) | Evaluate scope, expiry, restrictions and action budgets | A past approval cannot override a current stop |
| 02 · [Evaluation](docs/architecture/README.md) | Perform an authorized check and submit a claim | Cannot verify its own work |
| 03 · [Defense](docs/security/response.md) | Apply a bounded restriction and reconcile the observed result | Cannot release a resource on its own |
| 04 · [Knowledge](docs/ai-governance/README.md) | Supply scoped, attributable context | Retrieved text cannot grant permission |
| 05 · [Orchestration](docs/architecture/authorization.md) | Coordinate human approvals, workflow state and optional assistance | A retry cannot create fresh consent |
| 06 · [Infrastructure and evidence](docs/architecture/evidence.md) | Separate collection, custody, observation and verification | A signed receipt establishes what arrived, with no guarantee the claim is true |

## Authorized testing capability (planned)

The defensive design leads. Subsystem 02, Evaluation, is the testing half that exists to prove the defenses work. It would run pinned, well-known open-source security tools in isolated, short-lived tasks, and only against targets with a signed, in-date authorization and an exact scope. A target without that record is refused and the refusal is logged.

The planned targets are deliberately vulnerable open-source labs that the author would deploy and operate in separate lab accounts:

1. **OWASP Juice Shop.** A web application target. The first defensive drill also uses it as the two-member service.
2. **IAM Vulnerable.** Read-only cloud-posture review and IAM privilege-path analysis in a dedicated lab account.
3. **CloudGoat.** Further AWS misconfiguration scenarios after that.

Cloud targets are limited to lab AWS roles and private address ranges inside lab accounts.

Fixed limits:

- No exploit payloads or working attack code in this repository. Technique references are descriptive.
- No hack-back. Nothing reaches past the owned or explicitly authorized environment, including in response to an attacker.
- Deception, such as decoy credentials, stays inside the lab.
- The evaluator cannot verify its own results. Its claims go to the independent verifier like any other.

The first milestone is defensive only: a benign availability check, live containment and supervised recovery in the owned lab. The cloud-posture testing demonstration is planned second and is not specified in detail in this release.

## Walkthrough · The wrong server answered

Consider the isolation scenario from [What would convince you that a service was isolated?](#what-would-convince-you-that-a-service-was-isolated) After an authorized network change, traffic should reach B alone. The dashboard stays green.

1. **The worker's claim conflicts with the gateway.** After A is isolated, the worker reports that A served request R, which would mean the restriction failed. The gateway records B's credential for the same request. B's answer alone cannot show that every path to A is closed, so the restriction on A still needs its own test.
2. **The verifier checks the disagreement.** With independent member identity and matching request evidence, it records **contradicted**. Without a reliable responder identity, it records **unknown**. Neither result proves compromise.
3. **The operator gets a case.** Correlation joins the deployment revision, routing observation and collection health. Delivery of a page and human acknowledgment are tracked separately. A missed deadline escalates.
4. **A human investigates.** AI may summarize the discrepancy with evidence references. It cannot dismiss the finding, repeat the change or restore A. Any further change needs current authority.
5. **Recovery requires evidence.** If a network change times out, the operator reconciles actual connectivity before retrying or restoring access. After scope expiry, full renewal and a fresh human release decision are required.

[Follow the evidence](docs/architecture/evidence.md) · [Inspect recovery rules](docs/security/response.md) · [Review the change path](docs/security/delivery.md)

## Trust boundaries and trade-offs

The [AWS layout](docs/architecture/README.md) proposes failover between two members in one Region. Failover here means response availability, not session or transaction continuity. The observer has its own credentials and decision rights but shares the AWS control plane and the lab load balancer. A compromised management account falls outside the independence claim.

- **Availability.** An approved policy may isolate the final serving member after independent confirmation of compromise, accepting an outage. Loss of authority blocks new consequential work. An emergency stop can still be requested during an audit outage. Proving when remote effects cease remains an open engineering problem.
- **Independence.** Separate AWS accounts and credentials add cost. A shared administrator or compromised deployment path could still undermine several controls at once.
- **Accountability.** Deterministic services own log creation, movement, retention and corrections. Corrections preserve earlier records. A total observation outage may leave an interval that nobody can reconstruct.
- **AI governance.** A [model broker](docs/ai-governance/README.md) limits inputs, tools and resource use. Advice stays separate from evidence. A named human owns consequential decisions, including tightly bounded policies approved in advance.

## Open engineering questions

Can the gateway prove which member answered if a key is copied? How quickly can each execution path stop? Can an operator recover readable evidence after losing a logging key? The [open decisions](docs/roadmap/README.md) also cover approval lifetime, retention, cost and the first incident in a quiet lab. Restricted changes stay blocked until a second trusted human can author them for final owner review.

## What would count as proof?

The [validation plan](docs/validation/README.md) defines expected outcomes for synthetic cases including duplicate dispatch, stale approval, missing observations and model failure. The [roadmap](docs/roadmap/README.md) starts with authority and evidence custody, then moves from passive observation to one supervised reversible change. Each stage needs evidence before expansion.

The [framework crosswalk](docs/compliance/README.md) connects selected NIST CSF 2.0 and AI RMF outcomes to design choices and missing evidence. It also describes the limits of ISO 27001 and SOC 2 comparisons. No compliance conclusion follows from a diagram.

## Responsible use

**Obtain explicit authorization before any testing.** There is nothing to run in this release. The initial target is an isolated, owned lab with synthetic data. No retaliation, unsolicited testing or access beyond written scope.

## Authorship

Fernando Torres set the security goals, directed the architecture and made the policy trade-offs. OpenAI Codex and Anthropic Claude assisted with research, design analysis, drafting, technical critique, diagrams and documentation checks. AI-assisted review provides no independent assurance. [Release notes](CHANGELOG.md)

## License

Copyright © 2026 Fernando Torres. The documentation and diagrams are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt them with attribution. The banner illustration, *Heaving a Lead* (1807, [Royal Museums Greenwich](https://commons.wikimedia.org/wiki/File:Heaving_a_Lead_RMG_PU7765.tiff)), is in the public domain.
