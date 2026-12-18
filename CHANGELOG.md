# Release notes

## v0.7.1 — Review corrections (December 2026)

Closes gaps found in an independent design review and adds guidance from the FBI's December 2026 advisory on automated attacks. Still a specification. Nothing is implemented or deployed.

- Corrected the [dispatch timing example](docs/architecture/authorization.md#example-of-the-proposed-timing-policy): the latest accepted dispatch is 13:39:58.
- Added [suspension of a suspect worker or signer](docs/security/response.md#suspending-a-suspect-worker-or-signer).
- Split isolation evidence into configuration, A reachability, attribution of R and continuity. Named the gateway as the capture point for R.
- Specified writer serialization, generation-bound clears, single-use confirmation, a record eligibility table, a precedence rule and the recovery inventory.
- Added [machine-speed attack guidance](docs/security/README.md#machine-speed-attacks), send-time checks for the model broker, failover topology and new validation cases.

## v0.7.0 — Architecture and design specification (December 2026)

Initial public specification of the proposed design. The version identifies a design milestone. No executable artifacts or deployment results accompany it.

- Defined [six subsystem contracts and AWS trust boundaries](docs/architecture/README.md).
- Documented [authorization and stop semantics](docs/architecture/authorization.md), [evidence custody](docs/architecture/evidence.md) and [human-controlled recovery](docs/security/response.md).
- Specified [optional model assistance](docs/ai-governance/README.md) and the [protected change path](docs/security/delivery.md).
- Recorded [design decisions](docs/decisions/README.md), [framework mappings](docs/compliance/README.md), [proposed acceptance cases](docs/validation/README.md) and [unresolved engineering questions](docs/roadmap/README.md).

[Return to the project](README.md)
