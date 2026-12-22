# CNG claims

Every figure published for CNG on https://www.vlaander.com/products/cng/, copied from the product page as read on 2026-12-22.
Each one is labelled:

- **Measured by Vlaander**: produced by Vlaander from the source archive buyers receive, on the hardware recorded below. A buyer can rerun it after delivery.
- **Stated, not measured**: as given on the product page, not measured by Vlaander, and not a guarantee. It is not a promise, warranty, representation or guarantee of present or future performance.

> **Pre-production** reference implementation: not for moving real money. See [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).

## Performance

- **Clearing decision latency, per transfer**: 331 ns median, 541 ns p99 (*Measured by Vlaander*)
- **Clearing throughput, single core**: 2,480,000 transfers per second (*Measured by Vlaander*)
- **Hub end to end** (sealed pain.001 in, sender authenticated, compliance gate, ledger applied, WAL group commit): 80,000 messages per second (*Measured by Vlaander*)
- **Ledger apply latency inside the hub**: 480 ns median, 1,408 ns p99, 12,288 ns p99.9 (*Measured by Vlaander*)
- **Recovery**: Ledger rebuilt from the WAL has the same hash-chain head as the live ledger (5 of 5 runs) (*Measured by Vlaander*)

Measurement conditions: 2026-10-11; AMD EPYC 7763, GitHub Codespace (shared Azure VM), 4 vCPU (2 cores), 15 GiB; g++ 13.3.0 (Ubuntu 24.04), `-std=c++23 -O3`, CMake Release build of the archive. Method and caveats: [`BENCHMARKS.md`](BENCHMARKS.md).

**Speed versus TigerBeetle:** no figure is published and no speed claim is made. See https://www.vlaander.com/compare/cng-vs-tigerbeetle/ (feature comparison only).

## Value

- **Clearing decision latency**: Measured 331 ns median and 541 ns p99 per transfer, including two SHA-256 audit hashes. (*Measured by Vlaander*)
- **Throughput**: Measured 2,480,000 transfers per second on one core in memory; 80,000 authenticated ISO 20022 messages per second through the hub with WAL group commit. (*Measured by Vlaander*)
- **Recovery**: A ledger rebuilt from the WAL reached the same hash-chain head as the live ledger in all 5 runs (measured 11 October 2026). (*Measured by Vlaander*)
- **On-chain settlement volume**: Only net positions are settled, rather than every gross obligation. (*Stated, not measured*: a design property, no volume figure published)

## Assurance

- **Language**: C++23 with CMake; no third-party code in the archive; liburing optional for the io_uring TCP ingress. THIRD_PARTY_NOTICES.md lists the system libraries a build links (*Stated, not measured*)
- **Measured build**: g++ 13.3.0 -std=c++23 -O3 (Ubuntu 24.04), Release build of the archive (*Measured by Vlaander*)
- **Compilers**: Builds with -Werror and passes all tests with g++ 13.3 and clang 18.1 (measured 2026-10-11) (*Measured by Vlaander*)
- **Source archive SHA-256**: `9c38e1e6c3670b1ef13be5c1db9473dfcb48c7ae56cba6bf98494f55da247012` (published in catalog.json)
- **Formal specification**: TLA+ specs for the ledger (conservation, non-negativity) and netting (zero sum, gross bound), with bounded models that TLC v1.7.4 checked with no error found (measured 2026-10-11). The first check found a Redeem guard in the ledger spec that let issued supply go negative; it now mirrors the C++ code (*Measured by Vlaander*)
- **Sanitizers**: AddressSanitizer + UndefinedBehaviorSanitizer and ThreadSanitizer: all tests and smokes pass with no reports on both compilers (measured 2026-10-11); the included CI configuration runs both (*Measured by Vlaander*)
- **Test suite**: 211 test cases and 6 integration and smoke programs, 0 failures, with g++ 13.3 and clang 18.1, and under AddressSanitizer + UndefinedBehaviorSanitizer and ThreadSanitizer (*Measured by Vlaander*)
- **Fuzzing**: 2,000,000 generated inputs (two seeds of 1,000,000; the fuzzer produces the same inputs for a given seed), executed 6,000,000 times across Release and sanitizer builds on both compilers, 0 failures (measured 2026-10-11). The fuzzer is mutation-based, not coverage-guided; few inputs get past the XML and JSON layers (*Measured by Vlaander*)
- **Test coverage**: Lines 96.9%, functions 99.5%, branches 82.9% (excluding exception paths) of the library code in engine/src and engine/include, from the project's own test suite (ctest 7/7 passing). g++ 13.3 and gcovr 8.8, measured by Vlaander on the delivered archive, 16 November 2026 (*Measured by Vlaander*)
- **Developer's review**: docs/FORENSIC-REVIEW.md records the developer's own review and 17 findings it fixed before delivery; Vlaander has not verified who carried it out (*Stated, not measured*)
- **Internal review**: Vlaander quality gate, 7 October 2026: 1 critical and 5 high findings verified, all fixed in the delivered source (commit b39bd88) with regression tests that fail on the earlier code; of the 6 verified medium findings, 4 are fixed, 1 partly (audit chain keys) and 1 is open (signed approvals); 4 of the 5 low findings are fixed. The review is by Vlaander, not an external firm. (*Measured by Vlaander*: review by Vlaander, not an external audit)
- **Decision records**: Architecture decision records in docs/adr, one per design decision listed in the README (*Stated, not measured*)
- **Licence**: Proprietary; licensed under the Licence Agreement, and Vlaander keeps ownership. An exclusive full-IP buyout is also offered (see [`README.md`](README.md)).

Releases are not yet cryptographically signed, and no release manifests or external audit summaries are published. Check the source tarball you receive against its SHA-256 in Schedule 1 of your agreement, which you see before you sign.
