# Validation plan

[Project overview](../../README.md) · [Evidence](../architecture/evidence.md) · [Roadmap](../roadmap/README.md)

**No results are reported here.** These examples specify observations that would challenge the design. They are not a release test suite. Expected outcomes and independent evaluation cases must remain outside the authority of the component being evaluated.

## First demonstration

Use an explicitly authorized, isolated pair of disposable service members and synthetic data. Before changing anything, establish the permitted actions, independent control health, service baseline, expected source inventory, observation interval, cleanup owner and safe recovery plan.

| Question | Required observation | What would invalidate the claim |
|---|---|---|
| Was A configured as intended? | Independent configuration evidence for every intended interface and subnet, with B and protected assets unchanged | Missing interface, unapproved change or stale inventory |
| Did A stop serving? | A pre-bound A connection and a fresh A-directed attempt both fail from an independent test point while a control succeeds | A sample routed to B, an unhealthy or skipped target, or one verified A reply |
| Did B answer the exact request? | Unique request binding and independent member credential attribution for that interval | A different health probe, pooled connection or duplicated credential |
| Did legitimate traffic continue? | Complete scheduled service observations, comparison baseline and healthy control path | Missing samples counted as successes |
| Did the operator correct the disputed claim? | Original statement, contradictory observation, human disposition and linked revision | Earlier versions disappear |
| Could the system restore safely? | Every issued step accounted for, current consent and independently verified poststate | Timeout, stale consent or a pending provider action treated as completion |

A separate case would cover authorized loss of the final member. Expected service loss must be recorded explicitly. It cannot be counted as a successful availability result.

## Timing with uncertain clocks

Use independently bounded timestamps for the trigger and each last covered event. Calculate the earliest possible elapsed time from the earliest event minus the latest trigger. The latest possible elapsed time uses the latest event minus the earliest trigger. Include each measurement error once.

| Hypothetical measurement | Possible elapsed time | Assessment against 60 seconds |
|---|---|---|
| 58 seconds, total uncertainty ±2 | 56–60 seconds | Within the ceiling if coverage and reconciliation are complete |
| 59 seconds, total uncertainty ±2 | 57–61 seconds | Unknown |
| 63 seconds, total uncertainty ±2 | 61–65 seconds | Breach |
| No events returned during a collection outage | Unbounded | Unknown |

A witnessed late event is a breach even when other observations are missing. Record the 30-second direct-path target separately. A packet observed at 28 seconds cannot excuse a covered API call at 61 seconds. Record late provider effects even when the initiating call was timely. A finite set of timely samples cannot prove a hard upper bound.

## Additional challenges

| Failure condition | Expected disposition |
|---|---|
| Remote audit and normal workflow are unavailable | Restrictive stop remains reachable where connectivity exists. Surface unconfirmed enforcement |
| Duplicate notification and missing human acknowledgment | Escalate on the original deadline. No implied approval |
| Configuration change and a monitoring gap occur together | Open a review with distinct evidence obligations and withhold a healthy verdict |
| Two observations originate in one event | Credit one source. Preserve missing independent confirmation |
| A consent window closes during a multi-step release | Fence remaining steps, reconcile submitted work and inspect actual exposure |
| A protected copy survives but the primary key is unavailable | Determine the latest verifiable checkpoint and disclose the unrecovered interval |
| Two delegated tasks compete for insufficient shared capacity | Admit only what fits atomically. Keep optional work from consuming safety capacity |
| A cited record changes after model admission | Suppress the stale explanation and retain access to the current factual view |
| Permission is withdrawn after a model request is prepared but before it is sent | Nothing is sent. The deterministic view remains |
| A suspect worker holds an old session, re-enrolls and keeps a stream open | All three fail. Unrelated work continues |
| Stop 7, a delayed clear for 7, then stop 8 | The stale clear is rejected. Generation 8 still denies |
| Two operations target the same interface | One claims it. The other reads the winning state |
| Two claims for the last member arrive together | One confirmation is consumed. The other is refused |
| A signing key is suspected while storage is intact | Dependent automation holds. Verdicts since the last trusted checkpoint are reassessed |

## What would count as useful evidence?

Predeclare scope, observation points, sample population, measurement error and acceptable thresholds. Preserve failed, skipped, unknown and unanswered cases. Report the maximum observed stop latency alongside coverage and every missed limit. For alerts, report missed urgent incidents, false pages per shift, unresolved age and acknowledgment time. For recovery, report unresolved effects, time to verified restoration and data gaps.

Use independent review of frozen expectations. A revised control requires review of the affected cases. A changed expected result cannot inherit approval from the original. Keep operational validation separate from having reviewed a specification.

## Failure exercise · Locked but unreadable

Use a synthetic inventory and simulate a source key entering pending deletion. Include an object whose retention is intact, a cached plaintext read, one missing replica and one valid destination copy. The exercise must show an independent alarm and an attributed change record. A fresh recovery identity must verify the destination copy against the original manifest without source access. The missing version stays unresolved and the cached read earns no recovery credit. An administrator able to silence the alarm and remove both decryption paths fails the separation test. No real key deletion is required.
