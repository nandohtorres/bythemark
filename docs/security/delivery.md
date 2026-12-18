# Securing the change process

[Project overview](../../README.md) · [Threat model](README.md) · [Decisions](../decisions/README.md)

A change that can rewrite its own evaluator could manufacture a passing result. The proposed delivery boundary covers source, workflow definitions, signing keys, deployment roles, policy inputs, infrastructure state and the people who can modify them.

![An unprivileged proposal passes trusted review before separate staging and deployment decisions.](../../assets/diagrams/svg/08-secure-development-and-deployment.svg)

[Full-size diagram](../../assets/diagrams/svg/08-secure-development-and-deployment.svg) · [Editable view](../../assets/diagrams/source/08-secure-development-and-deployment.mmd)

## Trust before privilege

| Stage | Acceptable input | Privilege boundary |
|---|---|---|
| Bootstrap | Human-reviewed minimal policy and inert checks | Establish the trusted evaluator and protection rules before issuing deployment authority |
| Proposal | Untrusted contribution and synthetic fixtures | No production secrets, privileged state, workflow administration or deployment credentials |
| Protected review | Immutable candidate revision with trusted check provenance | A proposed workflow cannot supply the deciding verdict on its own change |
| Planning | Independently selected artifact and reviewed execution context | Account-specific state, bounded access, no untrusted code in a privileged planner |
| Promotion | Exact reviewed revision, change record and appropriate human authorization | Changed inputs invalidate approval. Safety-critical changes require a separate trusted human author and final reviewer |
| Observation | Independent deployment inventory and health evidence | No automatic rollback of protected safeguards or replacement of incident evidence |

The absence of an eligible second person blocks restricted changes. Second authorship applies to the exact candidate under review, starting with the first restricted seed. Any edit or replacement returns to classification and trusted checks. A second service identity does not supply independent human judgment. Review both standard infrastructure checks and project-specific invariants. An example invariant is that an evaluator cannot deploy its own verifier, modify the expected result or read protected evidence back.

## Observe effects, including configuration drift

A reviewed change record binds the artifact or configuration digest, owner, affected assets, expected behavior, comparison baseline, required observations and observation period. Omit secret values. Cover permissions, configuration, infrastructure, monitoring routes and rollbacks as well as application releases.

Start at the first affected change. Observe through the complete reviewed period after the last affected update. Use an independent inventory to detect an unregistered change or lost trigger. Preserve separate revisions when deployments overlap.

**Example.** A release coincides with fewer failures and a sharp decrease in telemetry. A dashboard may look healthier because the monitor stopped reporting. Withhold promotion, open an evidence gap and compare the observed collection route with its intended state. Affected automation follows the [integrity policy](../architecture/evidence.md). A timestamp match alone cannot identify the responsible change.

## Recovery from a bad change

A previously approved artifact may reintroduce a known weakness. Preserve the failed revision, stop further promotion and reassess the restoration target. Ordinary routing reversals require an explicitly approved deployment policy. Protected safeguards require human review. A reversal is a new observed change. It cannot clear a stop, release a held resource or revive expired authority.
