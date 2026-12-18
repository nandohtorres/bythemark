# Security framework alignment

[Project overview](../../README.md) · [Threat model](../security/README.md) · [Validation](../validation/README.md)

This is a **selected design crosswalk**. An outcome reference identifies a question the architecture should help answer. It does not establish that a control exists, operates effectively or applies to a particular organization. No certification, attestation, independent audit or regulatory determination is claimed.

## NIST Cybersecurity Framework 2.0

References use the [CSF 2.0 Core, Appendix A](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf). Each example names evidence a future operator would need.

| Function and outcomes | Design response | What a reviewer would inspect |
|---|---|---|
| Govern · GV.RR-02, GV.PO-02 | Named authority, separate approval of safeguards and versioned policy | Actual role assignments, policy revisions, exceptions and review history |
| Identify · ID.AM-03, ID.RA-07 | Map permitted flows, compare actual changes with approved intent | Asset and dependency inventories, change records and drift dispositions |
| Protect · PR.AA-05, PR.PS-04 | Scope permissions by job and purpose, keep an independently protected log path | Effective permissions, rejected requests and source-to-receipt coverage |
| Detect · DE.CM-09, DE.AE-03 | Join observations from different origins and preserve gaps | Independent runtime coverage, rule revision, deduplication and missed-event samples |
| Respond · RS.MA-04, RS.AN-06, RS.MI-01 | Escalate unanswered events, preserve investigation history and bound containment | Acknowledgment attempts, decision trail, per-member effects and unresolved actions |
| Recover · RC.RP-03, RC.RP-05 | Verify retained copies and restored service state before closure | Restore exercise, missing intervals, independent health observations and human acceptance |

For example, an inventory may specify 100 expected change decisions. A collector receives 99 distinct receipts and one duplicate. The record count is 100 while decision coverage is 99%. A reviewer should investigate the missing decision. Lack of a receipt alone cannot establish that the change was unauthorized.

## NIST AI Risk Management Framework

The [AI RMF 1.0 Core](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) provides a vocabulary for reviewing the optional model path. The [Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) informs proposed tests for unsupported claims, disclosure and misplaced trust.

| Function | Design commitment | Open evidence |
|---|---|---|
| Govern | Assign a human owner and prohibit models from granting authority | Role approvals, competence and provider obligations |
| Map | Document intended users, harms, alternatives and minimum necessary data | Affected-user review and business impact |
| Measure | Compare assisted and unassisted decisions under the same conditions | Independent evaluation, uncertainty and error impact by scenario |
| Manage | Disable unsafe routes, preserve the baseline and reassess affected decisions | Withdrawal, incident communication and requalification records |

## Where technical design stops

- [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) informs per-session verification, applied here per request. Network location alone grants no authority. The design still needs workload enrollment and revocation evidence.
- [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) informs [change protection](../security/delivery.md). A real delivery process would need artifacts, provenance, vulnerability handling and repeatable review.
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) concerns an organization's information security management system. A proposed service boundary cannot supply a risk treatment plan, a justified Statement of Applicability, management review or internal audit results.
- [AICPA Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022) provide a reference for reviewing access, operations and change controls. A SOC 2 examination would require a defined service and actual controls. A Type 2 examination also assesses operating effectiveness over a period.

Before making any service-specific claim, establish the assessed organization, systems, dates, users, suppliers, legal obligations and complementary responsibilities. Document what is excluded and why. Neither a cloud provider's report nor a reference in this table can establish the customer's control effectiveness.
