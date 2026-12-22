# CNG benchmark summary

All figures below are copied from the public product page https://www.vlaander.com/products/cng/ and the
benchmark write-up https://www.vlaander.com/benchmarks/cng/ (read 22 December 2026). Nothing here was
measured for this repository, and no figure has been added.

> **Pre-production** reference implementation: not for moving real money. See [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).

## Results

| Metric | Figure | Basis |
|---|---|---|
| Clearing decision latency, per transfer | 331 ns median, 541 ns p99 | Measured by Vlaander |
| Clearing throughput, single core | 2,480,000 transfers per second | Measured by Vlaander |
| Hub end to end (sealed pain.001 in, sender authenticated, compliance gate, ledger applied, WAL group commit) | 80,000 messages per second | Measured by Vlaander |
| Ledger apply latency inside the hub | 480 ns median, 1,408 ns p99, 12,288 ns p99.9 | Measured by Vlaander |
| Recovery | Ledger rebuilt from the WAL has the same hash-chain head as the live ledger (5 of 5 runs) | Measured by Vlaander |
| Test suite | 211 test cases and 6 integration and smoke programs, 0 failures, with g++ 13.3 and clang 18.1, and under AddressSanitizer + UndefinedBehaviorSanitizer and ThreadSanitizer | Measured by Vlaander |
| Fuzzing | 2,000,000 generated inputs (two seeds), executed 6,000,000 times across Release and AddressSanitizer + UndefinedBehaviorSanitizer builds on both compilers (4,000,000 under the sanitizers), 0 failures | Measured by Vlaander |

## Conditions

- **Date:** 2026-10-11
- **Hardware:** AMD EPYC 7763, GitHub Codespace (shared Azure VM), 4 vCPU (2 cores), 15 GiB
- **Toolchain:** g++ 13.3.0 (Ubuntu 24.04), `-std=c++23 -O3`, CMake Release build of the archive; tests, sanitizers and fuzzing also with clang 18.1.3
- **Measured on source archive (SHA-256):** `e394e54669424fe542d39f573fb9d930bc68bdfe0152d4feb5c34e9f725941f3`
- **Archive delivered today (SHA-256):** `9c38e1e6c3670b1ef13be5c1db9473dfcb48c7ae56cba6bf98494f55da247012`

**Method** (product-page wording): Built from the extracted archive. Clearing: cngn_clearing_bench pinned to one core, 1,000,000 in-memory transfers across 64 accounts, each timed, median of 5 runs. Hub: cngn_hub, 20,000 sealed ISO 20022 messages end to end, then a fresh ledger recovered from the WAL and its hash-chain head compared with the live ledger, median of 5 runs. Both interleaved with the same tools built from the previous archive. Tests: ctest (cngn_tests plus the hub, settlement, compliance, go-live, default-management and fuzz smokes) on both compilers, in Release and under the sanitizers. Fuzz: cngn_fuzz, 1,000,000 inputs per run, two seeds under the sanitizers on each compiler and one Release run on each.

## What the numbers do not show (product-page notes)

- Measured on the archive `e394e546…941f3` above. The archive delivered since 21 October 2026 (SHA-256 `9c38e1e6…47012`) was rebuilt from it with only its LICENSE file rewritten for licensing; the code, tests and benchmark tools are byte-identical.
- The machine is a shared cloud VM, not a dedicated benchmark host. The 1-minute load average was 2.7 to 3.2 during the runs, including the benchmarks' own threads.
- On the same machine, interleaved, the previous archive (SHA-256 `aa5832b7…21b3`) measured 1,223 ns median and 3,366 ns p99 per clearing decision, 670,000 transfers per second, and 100,000 hub messages per second with 1,792 ns median apply latency. The clearing gain comes from hardware SHA-256 instructions for the two audit hashes per decision and a pre-sized event log.
- The hub figure is lower than the previous archive's because every message is now sealed by the simulated member and its HMAC verified at the gateway. cngn_hub reports throughput to the nearest 10,000 messages per second.
- The two audit hashes per decision use the CPU's SHA instructions where present (x86 SHA-NI here); on CPUs without them a portable implementation is used and clearing is slower.
- The README in earlier archives quoted older, faster figures that Vlaander could not reproduce; they have been removed from this source.
- Measured figures were produced by Vlaander on the hardware above from the source archive you would receive. The benchmark tools ship with that source, so you can rerun them after delivery; nothing can be run before purchase. Any performance data is illustrative only and not a guarantee of your results.

## TigerBeetle

**No speed claim against TigerBeetle is made.** Vlaander's comparison page, https://www.vlaander.com/compare/cng-vs-tigerbeetle/, publishes no speed figure; it compares features. Its own guidance says to use TigerBeetle if you need a ledger in production now or need replication and failover. CNG has no network replication or failover.

## Checking the archive

```bash
sha256sum CNG.tar.gz   # or the file name of the archive you received
# must equal 9c38e1e6c3670b1ef13be5c1db9473dfcb48c7ae56cba6bf98494f55da247012
```
