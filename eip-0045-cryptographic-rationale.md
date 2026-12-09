# EIP-0045: Cryptographic Rationale & 128-Bit Profile Evaluation

* Author: A. Shannon
* Status: Draft (Core framework ready for review; Profile v1 awaiting post-M3 128-bit stable freeze)
* Updated: 09-Dec-2026
* Specification: [`eip-0045.md`](eip-0045.md) ([`ergoplatform/eips#103`](https://github.com/ergoplatform/eips/pull/103))
* Core Implementation: [`ergoplatform/sigmastate-interpreter#1116`](https://github.com/ergoplatform/sigmastate-interpreter/pull/1116)

---

## 1. Purpose

This companion note explains the cryptographic and engineering decisions behind
EIP-0045:

1. Why the core opcode framework (`0xB9`) is decoupled from any concrete
   verifier profile and from Ergo `BlockVersion`.
2. Why the earlier RISC Zero v3.0.5 / v3.1.0 candidate is retired to a
   non-mainnet proof-of-concept rather than proposed for mainnet activation.
3. How current 128-bit provably sound STARK zkVMs compare under
   [`ethereum/soundcalc`](https://github.com/ethereum/soundcalc) ahead of the
   Ethereum Foundation's Milestone M3 (December 2026) 128-bit security freeze.
4. How 128-bit proof sizes interact with Ergo's unchanged `96 KiB` P2P relay
   default and direct miner inclusion within `Parameters.maxBlockSize`.

This document is informative. Consensus requirements live exclusively in
[`eip-0045.md`](eip-0045.md).

---

## 2. Why Separate the Core Opcode from Profile v1

STARK proof systems are undergoing rapid consolidation in 2026: proximity-gap
conjectures used in 2023-2025 FRI deployments were falsified, polynomial
commitment schemes are migrating from FRI to STIR and WHIR, and major zkVMs
are finalizing 128-bit provably sound releases for the December 2026 M3
milestone.

Coupling Ergo's core interpreter review to a moving pre-release verifier froze
both layers unnecessarily. Separating them delivers two concrete advantages:

- **Immediate review of Ergo consensus invariants**: Ergo maintainers can
  review, test, and refine the `0xB9` wire/version gate, single-pass v4
  deserialization preservation, phased precharge, fail-closed quarantine, and
  non-`BlockVersion` lifecycle independently of any specific zkVM.
- **Zero wasted verifier churn**: Profile v1 is ported to pure Scala/JVM and
  metered only once a 128-bit provably sound upstream release freezes its
  constants, verification keys, and audit.

---

## 3. Why RISC Zero 3.0.5 / 3.1.0 Is Retired from Mainnet Candidacy

Earlier drafts of EIP-0045 targeted RISC Zero v3.0.5 succinct receipts
(`lift`/`join`/`resolve`, 222,668-byte raw seal). Three independent findings
disqualify RISC Zero 3.x for Ergo mainnet:

1. **Mathematical field-size ceiling below 128 bits**: RISC Zero operates over
   the quartic extension of BabyBear ($p = 15\cdot 2^{27} + 1 \approx 2^{30.907}$),
   whose extension field order is $p^4 \approx 2^{123.63} < 2^{128}$. Even with
   arbitrarily many FRI queries, a BabyBear⁴ STARK cannot achieve 128-bit
   provable soundness.
2. **Disproved toy-model conjecture & low provable soundness**: RISC Zero's
   ~95.24-bit estimate depended on up-to-capacity proximity-gap conjectures that
   were disproved by Crites & Stewart (ePrint 2025/2046) and Krachun, Kazanin &
   Haböck (ePrint 2026/782). Evaluated under `ethereum/soundcalc`
   (`aa654545`, Nov 16, 2026, `reports/risc0.md`), RISC Zero 3.x (50 FRI
   queries, $\rho = 1/4$, 0 grinding) achieves only **33 bits (UDR) / 48 bits
   (JBR)**, far below the 128-bit standard expected for L1 value custody.
3. **Upstream breaking churn without security-level upgrade**: RISC Zero v3.1.0
   (Nov 10, 2026, addressing `GHSA-g6qg-9j8p-7j87`) invalidated all v3.0.5
   control IDs, `inner_root`, and PolyExt operations (12,359 → 12,371) while
   retaining the exact same 33/48-bit parameters.

The RISC Zero v3.1.0 integration remains archived as a public, reproducible
non-mainnet proof-of-concept
([`a-shannon/eip0045@3a8f84c`](https://github.com/a-shannon/eip0045/commit/3a8f84cebe6c996bedbad50445453c4f67b137f6))
demonstrating single-transaction settlement (222,668-byte / 217.4 KiB raw seal,
~21.4 ms reference verification) across `lift`, `join`, and `resolve`. It will
not be proposed for Ergo mainnet activation.

---

## 4. 128-Bit Provable Profile Landscape (Nov 2026 Snapshot)

The table below summarizes current hash-based zkVMs evaluated in
`ethereum/soundcalc` (`aa654545cf8ce168d08a585a0e05876580e8bb21`, Nov 16, 2026)
against EIP-0045's mainnet admission gates:

| Candidate & Pin | `soundcalc` Soundness | Regime | Field ($\|\mathbb{F}_{ext}\|$) | PCS | L1 Hash | Proof Size (exp / hard `AtMost`) | Fits 96 KiB P2P | Fits 300 KiB Proof Budget (Direct Miner) | License | Mainnet Assessment |
|---|---|---|---|---|---|---|---|---|---|---|
| **ZisK `v1.4.0-alpha`** (`64a1f16641`) | **128 bits** | JBR | Goldilocks³ ($2^{192}$) | DEEP-ALI + **STIR** | **BLAKE3** or Poseidon2 | **~244 / 292.7 KiB** bare wire (`299,712 B`; fixture `243.4 KiB`) | No | **Yes** | Apache-2.0 / MIT | **Lead candidate** once stable post-M3 + audited |
| **Pico `v3.1.1 / v3.2.0`** (`fcfa504624`) | **128 bits** | Mixed (UDR core / JBR compress) | KoalaBear⁵ ($2^{155}$) | SWIRL + **WHIR** | Poseidon2 | **233 KiB** (`embed`) / **292 KiB** (`compress`) | No | **Yes** | Apache-2.0 / MIT | **Strong runner-up** (Sherlock audit published; larger verifier, needs raw canonical encoding without `zstd`/`bincode`) |
| **Venus `0.1.6`** | **128 bits** | JBR | Goldilocks³ ($2^{192}$) | DEEP-ALI + FRI | Poseidon2 | 268 / 274 KiB | No | **Yes** | Open-source | ZisK derivative; larger proofs than ZisK STIR |
| **zkDTVM `0.8.0`** | **128 bits** | Mixed | KoalaBear⁵ ($2^{155}$) | Jagged+FRI / SWIRL+WHIR | Poseidon2 | 200 KiB | No | Yes | `NOASSERTION` | **Disqualified**: unclear license / limited audit transparency |
| **SP1 `6.10.0`** | 100 bits | UDR | KoalaBear⁴ ($2^{124}$) | FRI | Poseidon2 | 524-555 KiB | No | No | Apache-2.0 / MIT | **Not yet eligible**: <128 bits and >300 KiB; revisit after M3 release |
| **OpenVM2 `2.0.0`** | 100 bits | Mixed | BabyBear⁴ ($2^{123.6}$) | FRI | Poseidon2 | 270 KiB | No | Yes | Apache-2.0 / MIT | **Disqualified**: BabyBear⁴ < $2^{128}$ |
| **RISC Zero `3.0.5 / 3.1.0`** | 33 / 48 bits | UDR / JBR | BabyBear⁴ ($2^{123.6}$) | DEEP-FRI | Poseidon2 | 217.4 KiB (222,668 B) | No | Yes | Apache-2.0 | **Retired**: non-mainnet PoC only |

### 4.1 Why ZisK BLAKE3-STIR Is the Current Lead Candidate

Inspecting `0xPolygonHermez/zisk` (`v1.4.0-alpha`, `verifier/src/`) and
`0xPolygonHermez/pil2-proofman` (`verifier/src/`) highlights five properties
that fit an L1 JVM consensus verifier unusually well:

1. **Zero algebraic-hash assumption on L1**: ZisK ships a first-class
   `blake3::vadcop_final_compressed` verifier (`Blake3_8` +
   `Blake3Transcript<Goldilocks>`). Every Merkle tree and Fiat-Shamir challenge
   checked by Ergo nodes relies solely on BLAKE3, insulating L1 consensus from
   potential cryptanalytic breakthroughs against Poseidon2.
2. **Compact, `#![no_std]` verifier core**: The shared STIR/DEEP-ALI verifier
   core in `pil2-proofman/verifier` is ~130 KB across six focused files
   (`stir.rs`, `verifier.rs`, `multiproof.rs`, `layout.rs`, `proof.rs`,
   `replay.rs`) plus one generated constraint/parameter module.
3. **Fits inside EF M3 300 KiB proof budget and Ergo `maxBlockSize`**: Expected
   `Final_Compressed` multiproofs are ~244 KiB
   (`layout.rs::expected_multiproof_words`; observed fixture
   `blake3_compressed.bin` = 249,328 B / 243.48 KiB saved, 249,280 B /
   243.44 KiB bare L1 wire, 4 chunks), while ZisK's structural
   `ProofSize::AtMost` hard bound is **299,160 B (292.15 KiB)** multiproof
   payload, or **299,712 B (292.69 KiB)** on the canonical L1 wire including
   the 552-byte `[n_publics][publics(68)]` header (up to 5 canonical
   65,535-byte chunks; 299,760 B / 292.73 KiB with ZisK's 48-byte saved-file
   wrapper). Stripping ZisK's unauthenticated 48-byte saved-file envelope
   (`minimal`, 4-word `claimed_vadcop_vk` trailer, and `hash_tag`) for the L1
   wire format eliminates 32 bytes of trailer malleability and fits comfortably
   inside Ergo's block consensus size limit (`Parameters.maxBlockSize`) for
   direct miner inclusion.
4. **Clean, fail-closed statement interface**: The compressed verifier enforces
   exact public count (`68 = 4 u64 program VK + 64 u32 outputs`), canonical
   Goldilocks range checks (`< 2^64 - 2^32 + 1`), and `OutputNotU32` checks
   before executing STARK verification. `BLAKE2b-256(ErgoStatementV1)` maps
   directly into the first 8 `u32` outputs with the remaining 56 outputs pinned
   to zero.
5. **Wait for stable freeze**: Because `v1.4.0-alpha` is a pre-release ahead of
   the December 2026 EF M3 milestone, EIP-0045 intentionally defers freezing
   Profile v1 constants and porting the verifier to JVM until a stable, audited
   128-bit release lands.

### 4.2 Why Pico WHIR Is the Primary Backup

`brevis-network/pico` (`v3.2.0`) already has a published Sherlock security
review, permissive Apache-2.0/MIT licensing, and 128-bit mixed soundness on
KoalaBear⁵ (whose 31-bit base field is straightforward in Java 8 `Int`/`Long`
arithmetic). Its tradeoffs relative to ZisK are a larger verifier surface
(~315 KB), Poseidon2 on the outermost layer, a `bincode`/`zstd` outer wrapper
that would need to be stripped to a canonical raw binary format for consensus,
and a 292 KiB `compress` proof size (233 KiB for `embed`), both fitting
comfortably within Ergo's `maxBlockSize` under direct miner inclusion.

---

## 5. Proof Size, P2P Relay Default (`96 KiB`), and Direct Miner Inclusion

Ergo's default `ergo.node.maxTransactionSize = 98,304 B` (`96 KiB`) is a local
P2P/API relay policy, not a block-consensus rule. No current 128-bit hash-based
STARK fits under `96 KiB`, yet raising the global P2P relay limit would require
re-auditing P2P bandwidth, memory, and peer-ban DoS vectors (including
`penalizeMisbehavingPeer` in `ErgoNodeViewSynchronizer`).

| Inclusion Path | Admissible 128-Bit Candidates | Scope & Tradeoff |
|---|---|---|
| **Default P2P relay (`96 KiB`, unchanged)** | None (`233-299.7 KiB` proofs exceed `96 KiB`) | Zero P2P DoS surface change; ordinary transaction gossip remains strictly bounded |
| **Direct miner/pool inclusion (`maxBlockSize`, initial Profile v1 path)** | Full ZisK STIR (`299,712 B` bare wire `AtMost`), Pico (`233 / 292 KiB`), Venus (`<= 274 KiB`), all EF M3 zkVMs | Works natively via `POST /mining/candidateWithTxs` / `/mining/candidateWithTxsAndPk`; blocks propagate normally via `BlockTransactions` |
| **Conditional P2P lane (`300-320 KiB`, deferred)** | Full ZisK STIR + EF M3 proofs with multi-input/output framing | Out of scope for EIP-0045; requires a separate proposal and full P2P DoS audit (`ContextExtension`-only, v4 `0xB9` static active `profileId`, fee/quota throttling, peer-version gated gossip) |

Because EIP-0045 leaves `maxTransactionSize` unchanged and decouples the core
opcode from Profile v1, Ergo maintainers can review PR #103 and PR #1116 without
reopening P2P relay DoS policy.

---

## 6. Security & Denial-of-Service Summary

- **No unvoted pre-activation fork**: `0xB9` is rejected by `ValueSerializer`
  for ErgoTree v0-v3, producing byte-for-byte identical rejection behavior to
  pre-EIP v6.0.x nodes.
- **No legacy anyone-can-spend bypass**: Even after rule `1002` adds `0xB9` for
  v4+, spending a v0-v3 `UnparsedErgoTree` or v0-v3 `DeserializeContext` /
  `DeserializeRegister` carrying `0xB9` fails deterministically with
  `StarkOpcodeErgoTreeVersionException`.
- **No unpaid verification DoS**: `dispatchJit` is charged immediately after
  `profileId` evaluation, and `fixedJit` is charged unconditionally before
  evaluating `programId`, `applicationPayload`, `proofChunks`, hashing
  `ErgoStatementV1`, or invoking the verifier runtime.
- **No negation bypass on quarantine**: Quarantined profiles throw
  `StarkProfileQuarantinedException` rather than returning `false`.
- **No stale-node mining or wallet signing on unknown generations**: Stale
  nodes (`G > Gmax`) soft-fork-accept unknown/dynamic profiles ONLY during
  `HistoricalBlockValidation`, and fail closed during `AdmissionValidation`,
  `CandidateConstruction`, and `ProverReduction`.
