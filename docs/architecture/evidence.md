# Independent evidence and custody

[Project overview](../../README.md) · [System design](README.md) · [Validation plan](../validation/README.md)

A signature can preserve a false claim perfectly. ByTheMark separates who submitted a statement, whether the record survived intact and whether an independent source supports the statement.

![Claims and independent records feed three possible signed verdicts. Human corrections retain the original.](../../assets/diagrams/svg/05-independent-evidence-verification.svg)

[Full-size diagram](../../assets/diagrams/svg/05-independent-evidence-verification.svg) · [Editable view](../../assets/diagrams/source/05-independent-evidence-verification.mmd)

## Evidence contract

| Record | Minimum information | Trust limit |
|---|---|---|
| Claim | Authenticated producer, assigned operation, assertion, interval, exact content digest | A compromised worker can lie |
| Receipt | Intake identity, origin proof, accepted version, receipt time and signature | Attests only to what arrived, not to whether the claim is true |
| Observation | Source identity, resource revision, event time, receipt time, coverage and lineage | One source can omit activity or share an upstream dependency |
| Verdict | Claim and observation references, comparison rule revision, result, reason and missing facts | The verifier must have sufficient evidence and cannot silently invent missing observations |
| Amendment | Prior assessment, changed evidence, actor, reason and new disposition | Corrections preserve the earlier record and uncertainty |

**Open trust decision.** A producer using a non-exportable signing key and a protected service signing an authenticated submission give different proofs. The latter reduces worker privileges but loses an independent producer signature. Either design needs separate observation. The authoritative log writer must remain deterministic and isolated from the worker and model.

## Proposed custody protocol

1. Authenticate the submitting workload at intake. Bind its assignment and exact content to a durable request identity. A duplicate with a different digest is a conflict.
2. Record the proposed stream head and signing attempt. Reconcile attempts, including failed writes and lost responses, with observed signer activity. A signing event alone cannot prove the bytes that were signed.
3. Append the immutable entry and advance a separate mutable head conditionally. A successful database transaction is a commit. It does not establish independent retention.
4. Preserve the exact object version and verify its retention receipt. [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) protects versions. Verify a specific version rather than assuming the latest object is the original.
5. Record independently witnessed checkpoints. Compare the latest contiguous checkpoint against the incoming sequence and protected source records. A valid historical prefix can still conceal a missing tail.

| Record state | May support | May not support |
|---|---|---|
| Committed transaction | Local ordering and conflict detection | Any dependent grant |
| Sealed and read back by a distinct sealer identity: exact version, digest, retention mode and end time | Dependent grants and verdicts | Completeness after the last witnessed checkpoint |
| Witnessed checkpoint | Completeness up to that checkpoint | Completeness after it |

Each signed head binds stream, sequence and predecessor. Conflicting heads or a late witness mark affected dependents for review. A restrictive stop never waits on these writes.

The proposed infrastructure history uses an organization trail, protected original storage, restricted case-specific queries and a separately keyed recovery copy. [CloudTrail file integrity validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html) helps detect changes to delivered files. It cannot establish that every relevant event type was selected or delivered. Track account, Region, selectors, expected intervals and digest coverage independently.

## Example of a disputed claim

A worker reports that A answered request R. The gateway captured a response bound to a different member credential. Before contradicting the worker, the verifier needs a unique request binding, trusted placement of the credential during that interval, and evidence that retries or multiplexing did not confuse the mapping. If the key was copied, the connection may establish a credential while the host remains unknown.

Sufficiency is judged per assertion. One authenticated counterexample, such as a witnessed reply from A, refutes a universal claim even when unrelated records are missing. Missing prerequisites for that counterexample, or two trusted bindings that disagree about R, yield unknown. Coverage gaps and protective actions are recorded separately from the verdict.

A lifecycle event can show that a task ran. A task-controlled journal cannot establish complete process history. [GuardDuty Runtime Monitoring](https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring-collected-events.html) does not expose the underlying event stream for independent reconstruction. Either qualify a separate source or limit the claim. Keep process-level acceptance blocked until that decision is resolved.

## Detecting silence

Derive expected observations independently of producers. An obligation identifies a scope, source, interval, due time and applicable integrity rule. Two copies of one receipt cannot cover two intervals. A quiet interval requires positive coverage evidence. A missed source creates a gap even when no worker submitted a claim.

| Observation | Claim state | Protective response |
|---|---|---|
| First overdue integrity check | Unknown | Alert and reconcile |
| Retry of that same check | Unchanged | Preserve the original deadline |
| Second consecutive distinct overdue check | Unknown | Pause affected automation and escalate |
| Confirmed tampering | Preserve what is independently known | Stop affected automation immediately |
| Late receipt | Append a new assessment | No automatic clearance |

Independently monitor the monitor. Under total observer loss, reconstruct the uncertain interval on recovery. Never infer that nothing happened because the normal detector was offline.

## Retention and key custody

These are reference policies for design review. No retention setting has been applied. Compliance mode is the intended default for protected records. The 365-day and 30-day periods below are proposals pending an owner decision. [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) governance mode allows a privileged bypass. Compliance mode prevents early shortening of a protected version's retention. A lab must resolve privacy, cost and deletion obligations before making an irreversible commitment.

| Class | Proposed treatment | Unresolved gate |
|---|---|---|
| Authorization proofs, audit records and witnessed checkpoints | Compliance mode with a 365-day reference floor | Confirm longer obligations and exclude prohibited fields first |
| Worker claims and observations | Scope-specific, 365 days as a reference for claims. Preserve observations through dependent reviews | Approve exact mode and expiry for each class before collection |
| Infrastructure history and recovery copies | Versioned and locked, proposed 365 days from original collection | Confirm mode, metadata limits, replica expiry and digest coverage |
| Optional model operations | Minimized metadata only, proposed 30 days | Exclude prompt bodies and separate mandatory audit records |

An intact object can still be unreadable. [AWS KMS keys pending deletion](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html) already reject cryptographic operations. The waiting period offers a chance to cancel deletion, with no assurance of continued decryption. Cached data keys can mask the loss.

Proposed safeguard under review: separate key administration from evidence writers. Constrain disabling keys, scheduling deletion, rewriting key policies and changing grants through controls outside the logging administrator's authority. Independently alert on changes and test the recovery path with fresh credentials and no cached keys. Review exceptions and management-account powers before relying on those controls. Preserve verification material through all dependent obligations.

## Deletion and recovery

Exclude raw identifiers before collection when retention and deletion requirements conflict. Enumerate originals, versions, exports, indexes, replicas and query results. A copy inherits the original retention clock. Reconcile actual disposition separately from scheduled deletion. The proposed five-minute ledger checkpoints cannot speed up CloudTrail's hourly digest cycle. [CloudTrail CLI validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-cli.html) expects the original delivery locations. A recovery copy needs separately verified links between original and replica versions, hashes, digest signatures and expected intervals. Treat replica validation as unproven. The recovery inventory names what must survive outside the source account's control: the original manifest, original and replica version IDs, digest metadata and signatures, witness roots, coverage and verification keys. A manifest the same actor can change proves nothing. Recovering history is distinct from recovering the full ledger.

Test recovery without source credentials or the source key. Quarantine restored data until expired records and stale grants have been excluded. Report the last verified checkpoint and any unrecovered interval.
