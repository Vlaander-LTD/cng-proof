# CNG: cNGN Stablecoin Settlement Hub

A C++23 clearing-and-settlement engine for a cNGN regional settlement hub: double-entry internal clearing, multilateral netting and CCP-style default management.

> **Maturity: pre-production.** CNG is sold as a pre-production reference implementation: **not for moving real money**. It has not been audited by an external security firm and has not been deployed in live regulated production. Settlement approvals count signer ids rather than verifying signatures; ingress frames are authenticated but not encrypted; and the keyed audit checkpoints are not published by the reference hub. Do not use this code to move real funds until those are addressed and an external security audit is done. The open items are listed in [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).

**Engine ID / SKU:** `VLA-GEN-CNG-V1.0` · **Stack:** C++23
**Status:** Available
**Licence and price:** **3,500 USDC**, paid once. **[License the full CNG engine — 3,500 USDC →](https://www.vlaander.com/products/cng/)**

One-time payment in USDC on Polygon PoS. Perpetual, non-exclusive source-code licence for one company: source archive, tests and audit artefacts. Vlaander keeps ownership. No updates, support or hosted service. The invoice adds 1–99 cents to make its amount unique.

**Built for:** Institutions, consortia and clearing houses with an engineering team able to harden a settlement reference implementation.

| At a glance | Details |
|---|---|
| Design | Single-writer, integer double-entry ledger; multilateral netting; default management. |
| Performance | 80,000 messages/s through the full hub; 2,480,000 clearing transfers/s on one core (in memory). |
| Status | Pre-production. Not for moving real money. Settlement approvals are not yet cryptographically signed. |

Read the [measured claims](CLAIMS.md), [open findings](OPEN-FINDINGS.md) and [Licence Agreement](https://www.vlaander.com/checkout/licence/) before buying. The engine cannot be run before purchase. Prefer to buy through an agent? Use MCP `https://api.vlaander.com/mcp` or the [A2A agent card](https://www.vlaander.com/.well-known/agent-card.json).

**Source archive SHA-256 (what a buyer receives):** `9c38e1e6c3670b1ef13be5c1db9473dfcb48c7ae56cba6bf98494f55da247012`

## What this engine is

The engine's description on vlaander.com (product page, read 22 December 2026):

CNG is a C++23 settlement core for a hub where member institutions clear cNGN obligations against one another internally, and only the net positions are settled on-chain and over Nigerian bank rails at the end of a cycle.

At its centre is a single-writer, event-sourced double-entry ledger. It uses integer money and checked arithmetic, and checks conservation of value and non-negative balances on every command. Around it sit an authenticated ingress and compliance gate, a write-ahead log with replay recovery, a multilateral netting engine, a settlement-cycle orchestrator, connector code for an EVM chain and for NIBSS, and a default-management module (loss waterfall, settlement unwind and a Cover-N adequacy test).

A component-by-component overview is in [`ARCHITECTURE.md`](ARCHITECTURE.md).

## What your team must add before live use

- Cryptographically signed settlement approvals. Today the approval step counts signer ids.
- TLS or WireGuard in front of ingress, and provisioning of per-member ingress keys.
- A production HTTP/TLS transport and a transaction signer. Only interfaces and test mocks ship.
- Network replication and failover, if required. The included replica is an in-process follower.
- Published audit checkpoints, bounded memory with snapshots, and an external security audit.

If your team needs a ledger in production now, or needs replication and failover, see where Vlaander recommends [TigerBeetle instead](https://www.vlaander.com/compare/cng-vs-tigerbeetle/). Full list: [OPEN-FINDINGS.md](OPEN-FINDINGS.md).

## What is public here, and what is not

| Public in this repository (Apache-2.0, see `LICENSE`) | Not public |
|---|---|
| Architecture overview ([`ARCHITECTURE.md`](ARCHITECTURE.md)) | The engine's source code |
| Benchmark summary with date, hardware, toolchain and method ([`BENCHMARKS.md`](BENCHMARKS.md)) | Build logs from the sealed source |
| Every published figure, labelled measured or stated ([`CLAIMS.md`](CLAIMS.md)) | Debug symbols |
| Maturity notice, known open findings and scoped-out work ([`OPEN-FINDINGS.md`](OPEN-FINDINGS.md)) | Tests, specifications and audit artefacts (delivered with the source) |
| Instructions to check the archive's SHA-256 (below) | |

Unlike [`mob-proof`](https://github.com/Vlaander-LTD/mob-proof) and [`sov-proof`](https://github.com/Vlaander-LTD/sov-proof), this repository contains documentation only: no harness scripts and no GitHub Actions workflows.

The source code is delivered under a commercial agreement, after payment and business
verification, as an archive whose SHA-256 is pinned above, in [catalog.json](https://www.vlaander.com/catalog.json) and in
Schedule 1 of the agreement. The Apache-2.0 licence covers only the files in this repository.

## How to verify before you buy

What you can check today, before paying:

- **Measured figures.** Every figure Vlaander measured is on the product page, with the date, hardware and
  method, each labelled "Measured by Vlaander" or "Stated, not measured":
  https://www.vlaander.com/products/cng/. A write-up of how it was measured, what the numbers do not show, and the open findings:
  https://www.vlaander.com/benchmarks/cng/.
- **Claims, benchmarks and open findings** in this repository: [`CLAIMS.md`](CLAIMS.md), [`BENCHMARKS.md`](BENCHMARKS.md) and [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).
- **The archive you would receive** is pinned by the SHA-256 above, which is also published in
  [catalog.json](https://www.vlaander.com/catalog.json) and in Schedule 1 of the agreement.

Not available today: this repository has no releases, no evaluation image, no hosted sandbox and no
attested benchmark results. Nothing can be run against the engine before purchase.

After purchase, check the archive you receive. The benchmark tools named on the product page ship with
the source, so you can rerun the measurements on your own hardware.

```bash
# Replace CNG.tar.gz with the file name of the archive you downloaded.
echo "9c38e1e6c3670b1ef13be5c1db9473dfcb48c7ae56cba6bf98494f55da247012  CNG.tar.gz" | sha256sum -c -
```

The benchmark runs of 11 October 2026 were made on the archive with SHA-256
`e394e54669424fe542d39f573fb9d930bc68bdfe0152d4feb5c34e9f725941f3`. According to the product page, the archive
delivered since 21 October 2026 (`9c38e1e6…47012`) was rebuilt from it with only its LICENSE file rewritten for
licensing; the code, tests and benchmark tools are byte-identical.

## Benchmark summary

Measured 2026-10-11 by Vlaander on an AMD EPYC 7763, GitHub Codespace (shared Azure VM), 4 vCPU (2 cores), 15 GiB; g++ 13.3.0, `-std=c++23 -O3`:

| Metric | Figure |
|---|---|
| Clearing decision latency, per transfer | 331 ns median, 541 ns p99 |
| Clearing throughput, single core | 2,480,000 transfers per second |
| Hub end to end (sealed pain.001 in, sender authenticated, compliance gate, ledger applied, WAL group commit) | 80,000 messages per second |
| Ledger apply latency inside the hub | 480 ns median, 1,408 ns p99, 12,288 ns p99.9 |
| Recovery | Ledger rebuilt from the WAL has the same hash-chain head as the live ledger (5 of 5 runs) |

**No speed comparison with TigerBeetle is claimed.** Vlaander publishes a feature comparison only:
https://www.vlaander.com/compare/cng-vs-tigerbeetle/. Details and caveats: [`BENCHMARKS.md`](BENCHMARKS.md).

## Claims and findings

- [`CLAIMS.md`](CLAIMS.md): every published figure, labelled "Measured by Vlaander" or "Stated, not measured".
- [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md): maturity notice, known open findings and scoped-out work.
- The product page is the reference: https://www.vlaander.com/products/cng/. If this repository and the product page disagree, the product page is newer; please report the difference.

## Security

See [`SECURITY.md`](SECURITY.md). Do not report vulnerabilities in public issues.

## License the full CNG engine

**[CNG: review the engine and license the source — 3,500 USDC →](https://www.vlaander.com/products/cng/)**

1. Read the scope and open findings on the [CNG product page](https://www.vlaander.com/products/cng/).
2. Sign in, give the buying company's details and accept the Licence Agreement. An authorised agent can instead order through `https://api.vlaander.com/mcp`.
3. Pay the exact amount on the invoice in USDC on Polygon PoS, then verify the delivered archive against its SHA-256.

Separate engines for adjacent problems (not pre-integrated): [MOB — stablecoin payments router](https://www.vlaander.com/products/mob/) · [SOV — payment-data residency](https://www.vlaander.com/products/sov/) · [HSM — FROST threshold signing](https://www.vlaander.com/products/hsm/).

Questions before buying: [sales@vlaander.com](mailto:sales@vlaander.com).

---

Vlaander LTD, RC 8298878, Federal Republic of Nigeria.
