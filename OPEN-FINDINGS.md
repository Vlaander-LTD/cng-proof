# CNG open findings

Maturity notice, known open findings and scoped-out work, mirroring the "Scope and maturity" and maturity notice of
https://www.vlaander.com/products/cng/ (product page as read on 2026-12-22).

## Maturity

**Pre-production.** Vlaander's internal review (7 October 2026) verified one critical and five high-severity defects in the earlier source. All six are fixed in the source you receive (commit b39bd88), each with a regression test that fails on the earlier code. Still open: settlement approvals count signer ids rather than verifying signatures, ingress frames are authenticated but not encrypted, and the keyed audit checkpoints are not published by the reference hub. Do not use this code to move real funds until those are addressed and an external security audit is done.

CNG has not been audited by an external security firm and has not been deployed in live regulated production.

## Included today

- The source archive: the ledger core, WAL and recovery, authenticated ingress, compliance gate, netting, settlement orchestration, default management, the EVM and NIBSS connector code, and the reference programs (hub, settle, comply, go-live, default demo, fuzz, clearing benchmark).
- Unit, property, differential, simulation and regression tests, TLA+ specs with TLC models, a CI configuration, architecture decision records, a runbook, a threat model, a go-live checklist and third-party notices.

## Explicitly scoped out

- A production HTTP/TLS transport and a transaction signer (RLP and secp256k1). These are interfaces only, so the buyer must supply them, for example backed by a custody HSM.
- Transport encryption for the ingress listener (terminate TLS or WireGuard in front of it) and provisioning of the per-member ingress keys.
- Outbound ISO 20022 messages (pacs.008, pacs.002, camt statements).
- A network replication protocol and failover. The included replica is an in-process follower fed the same ordered commands.

## Pending

- **Critical, fixed in the delivered source (commit b39bd88):** a cross-shard transfer that reused a command id could credit the payee with no debit, or debit the payer with no credit.
- **High, fixed in the delivered source (commit b39bd88):** the EVM connector counted confirmations for a reverted ERC-20 transfer. Only successful receipts count now, and a reverted settlement is marked failed for re-submission.
- **High, fixed in the delivered source (commit b39bd88):** a failed fdatasync was still counted as durable. The journal now stops and reports the failure, and a test injects the failing sync.
- **High, fixed in the delivered source (commit b39bd88):** replayed instructions used up a member's daily and counterparty limits again.
- **High, fixed in the delivered source (commit b39bd88):** the TCP ingress took the debtor from the message with no authentication and bound all interfaces. Frames must now be sealed with the sending member's key, the sender must own the debtor account, and the listener binds loopback unless configured. Frames are still not encrypted.
- **High, fixed in the delivered source (commit b39bd88):** command ids were chosen by the sender in one global namespace, so one member could block another's instructions, and colliding ids caused a 56-fold slowdown. Ids are now scoped per member and hashed with a secret key.
- **Medium, fixed in the delivered source (commit b39bd88):** a torn WAL write followed by more appends made the log unrecoverable; Shamir split and combine accepted bad parameters and short shares (an out-of-bounds read); the WAL wrote each record with two system calls.
- **Medium, partly fixed (commit b39bd88):** the audit hash chains have no key. HMAC-keyed checkpoints that expose a rewritten history are now included, but the reference hub does not issue or publish them.
- **Medium (open):** settlement approval counts bare signer ids; the Shamir key custody is used only in tests. Signed approvals or a threshold signature are needed before moving real funds.
- **Reported by the review but not reproduced (open):** NIBSS treats an ambiguous timeout as a final failure without a status query; the event log, idempotency set and limit histories grow without bound; the bridge trusts the RPC node's transaction hash.

## Before any live use (product-page guidance)

Budget for the open work before any live use: signed settlement approvals, transport encryption at the ingress, key provisioning for members, publishing the audit checkpoints, bounded memory with snapshots, and a production HTTP/TLS transport and transaction signer. Commission an external security audit before the system holds or moves real funds. Have counsel confirm the regulatory perimeter the hub would operate under, including CBN payment licensing and settlement-finality treatment; jurisdictional compliance risk sits with the buyer.

## Claims not measured by Vlaander

See the items labelled "Stated, not measured" in [`CLAIMS.md`](CLAIMS.md).

## Fuzzing per release

Fuzzing runs against the private source; only the summary is published here.

| Release | Date | Targets | Fuzz hours | Crashes | Notes |
|---|---|---|---|---|---|
| (none yet) | | | | | No release of this proof repository has been made. The 2026-10-11 fuzzing result is in `CLAIMS.md`. |

## How this list changes

A finding is removed only when the fix is in the archive buyers receive (new SHA-256 in `catalog.json`).
Report a new one as described in `SECURITY.md`.
