# CNG architecture overview

High-level description of `VLA-GEN-CNG-V1.0` (C++23), summarised from the public product page
https://www.vlaander.com/products/cng/ (read 22 December 2026). No source code is published here.

> **Pre-production** reference implementation: not for moving real money. No external security audit; not deployed in live regulated production. See [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).

## Purpose

A settlement core for a hub where member institutions clear cNGN obligations against one another internally, and only the net positions are settled on-chain and over Nigerian bank rails at the end of a cycle. A hub that settles every payment gross on-chain pays settlement cost and needs intraday liquidity in proportion to gross volume; a hub that nets internally also needs a way to absorb a member that fails to fund its position. CNG is designed to provide internal clearing, netting and default handling in one codebase.

## Flow

1. ISO 20022 pain.001 ingest (strict cNGN profile)
2. Authenticated ingress and compliance gate
3. Integer double-entry ledger, with write-ahead log and replay recovery
4. Multilateral netting
5. Settlement-cycle orchestration, settling net positions through the EVM (cNGN ERC-20) and NIBSS connectors

## Components

- **Internal clearing on a single-writer, event-sourced double-entry ledger**, with conservation and non-negativity checked on every transfer and integer money throughout. The sharded router rejects a reused command id before either leg posts.
- **Authenticated ingress:** every inbound frame is sealed with HMAC-SHA256 under the sending member's own key, the sender must own the debtor account, and each instruction's idempotency key is scoped to its sender, so one member cannot block or forge another's instructions. Frames are not encrypted; the listener is meant to run on a private network or behind TLS.
- **Compliance gate at ingress:** KYB member registry, sanctions and watchlist screening, AML monitoring (large value, velocity, structuring), FATF Travel Rule (IVMS101) completeness and per-transaction, daily and counterparty limits. Each decision, including its parties and amount, is appended to a SHA-256 hash-chained log, and a replayed instruction does not consume limits again.
- **Multilateral netting:** net positions always sum to zero, and the settlement plan has at most k−1 instructions for k members with a non-zero position (property-tested).
- **Settlement-cycle orchestration** with a cNGN ERC-20 connector (EVM JSON-RPC client, confirmation depth, reorg handling, and reverted transfers marked failed) and a NIBSS NIP client with NIP or RTGS chosen by amount. The HTTP/TLS transport and the transaction signer are interfaces: only test mocks are included.
- **Default management:** loss waterfall across prefunded tranches, settlement unwind that re-nets the surviving members, and a Cover-N adequacy test (Cover-2 is the usual setting).
- **ISO 20022 pain.001 ingest** with a strict cNGN profile. Other ISO 20022 messages (pacs, camt) are not implemented.
- **Write-ahead log** with CRC-checked records written in one system call per batch, fsync failures treated as fatal, torn tails trimmed on restart, and recovery by replay to the same hash-chain head. HMAC-keyed checkpoints of the ledger and compliance chains are available for publishing outside the hub, but the reference hub does not issue or publish them.

## Build and dependencies

C++23 with CMake; no third-party code in the archive; liburing optional for the io_uring TCP ingress. Builds with `-Werror` and passes all tests with g++ 13.3 and clang 18.1 (measured 2026-10-11). TLA+ specifications exist for the ledger (conservation, non-negativity) and netting (zero sum, gross bound).

## Intended buyers (site wording)

- Licensed Nigerian financial institutions or consortia planning to operate a regional cNGN settlement hub, with an engineering team able to finish and harden it.
- Industry-utility or central-bank-adjacent vehicles evaluating CCP-style default management for digital-asset settlement.
- Regional clearing houses extending into digital-asset settlement.
