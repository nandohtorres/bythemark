# AI governance and the model broker

[Project overview](../../README.md) · [Evidence](../architecture/evidence.md) · [Validation](../validation/README.md)

**First candidate use:** help an operator explain why a worker claim conflicts with an independent observation. The deterministic view must remain sufficient to reach the decision. The proposed broker is ordinary policy-enforcement software. Model access starts disabled.

![Deterministic gates bound the question and check any advisory answer before display.](../../assets/diagrams/svg/06-ai-model-broker-and-guardrails.svg)

[Full-size diagram](../../assets/diagrams/svg/06-ai-model-broker-and-guardrails.svg) · [Editable view](../../assets/diagrams/source/06-ai-model-broker-and-guardrails.mmd)

## What crosses the boundary

| Step | Deterministic check | Failure behavior |
|---|---|---|
| 1. Admit a question | Approved purpose, accountable owner, current scope, qualified model revision and permitted audience | Refuse unsupported use |
| 2. Establish facts | Verify origin, exact versions, permitted fields, coverage, applicable rule and freshness | Preserve the lead and show missing evidence to a human |
| 3. Bound the work | Reserve resources and spend before an approved regional invocation | Keep the deterministic view available |
| 4. Minimize disclosure | Supply only the approved projection. Treat source text as untrusted data | No tools, arbitrary retrieval, raw audit access or secrets |
| 5. Check the answer | Check citations, field values and required uncertainty against the same authorized versions | Withhold unsafe or stale output. Label hypotheses separately |
| 6. Record the outcome | A trusted service records request identity, decision, versions, usage and output digest | No model authority to write, move, correct or expire logs |

Revalidate admission at the actual send and display, including cache hits and approved fallback. Keep a protected pre-send record of evidence versions, audience, expiry, policy and withdrawal generations, provider route and reservation. If submission is unknown, treat the disclosure and spend as outstanding. Workloads cannot call a provider directly.

The broker may explain a **contradicted** verdict (a claim that conflicts with an independent observation) when the evidence for that verdict is complete. An unresolved contradiction in the evidence required to answer the question blocks invocation. The original disagreement remains visible even when inference is denied. Deterministic intake can raise an incident before there is enough evidence to explain it.

## A constrained example

An approved report says that an independent observer attributed request R to B. The model may draft a sentence explaining why a separate health check does not establish which member served R. It must cite the approved record and respect its scope. A claim that the worker acted maliciously, that A served no other traffic, or that all records are complete would exceed that evidence.

A valid citation cannot guarantee that a sentence is true. A human evaluates interpretations and any consequential use. Instructions in logs, advisories and retrieved documents never gain executable authority. See OWASP guidance on [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) and [excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/).

## Bound the entire workflow

One immutable root identifies the authorized advisory task. Retries, duplicate triggers, delegated work and fallback share the root. A descendant receives only the intersection of the parent's scope and its own approved purpose. No model can create a new role or extend the deadline.

Bound concurrent work, task count, depth, tokens, repeated disclosure volume, elapsed time and spend. Reserve the maximum charge against workflow, engagement and daily balances together. If a call times out after possible submission, retain its reservation pending reconciliation. A duplicate must return existing status. A new day does not reset outstanding workflow liability.

For example, two requests each require four units with six units left in their shared workflow. Only one can reserve four. A fallback requiring three cannot use the remaining two, even if the daily pool refreshes. Protect incident notification, deterministic verification and emergency controls from competition with optional inference.

## What would earn enablement?

- Freeze an intended task, human owner, approved evidence, provider route, prompt, model version and measurable benefit before evaluation.
- Compare human decisions with and without assistance on equivalent independently labeled cases. Count missed incidents, unsupported claims, privacy failures, operator time, incorrect recovery decisions and total cost.
- Challenge misleading text, contradictory evidence, withdrawal after invocation, exhausted budgets and loss of the model provider. Any unauthorized effect disqualifies the revision.
- Require separate approval for any backup. A safety refusal cannot trigger fallback. Disable unqualified revisions, retain the deterministic workflow and review affected decisions after a failure.

No provider, model or autonomous remediation capability is approved by this document.
