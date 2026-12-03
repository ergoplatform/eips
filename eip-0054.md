# Opt-In Read-Only Node Transport for Ergo NiPoPoW V2 Certificates

- Author: A. Shannon
- Status: Proposed
- Created: 27-November-2026
- Last edited: 03-December-2026
- License: CC0
- Forking: not needed
- Client / Verifier Reference Implementation: `https://github.com/a-shannon/ergo-nipopow-v2` (`v0.4.6`; client & verifier reference only — Ergo reference-node server routes are not yet implemented in `ergoplatform/ergo`)
- Published Browser/Node WASM SDK: `https://www.npmjs.com/package/@ergo-nipopow-v2/light-wasm` (Sigstore provenance attested)
- Live Browser WASM Demo: `https://a-shannon.github.io/ergo-nipopow-v2/`

---

## 1. Abstract

This specification defines a minimal, opt-in, read-only HTTP REST transport interface allowing Ergo full nodes (and public static mirrors) to serve verified **Ergo NiPoPoW V2** (`V2Production128`) certificates, exact modern continuation tails, and immutable Level-1 prefix proof archives to browser, mobile, and desktop light clients.

The extension requires **zero hard fork, zero soft fork, zero miner change, zero consensus rule modification, and zero proving overhead on serving nodes**. A serving node only stores and serves static, content-addressed files (**`~17.5 MiB`** total when serving both `Dual` and `ZisK STIR` `.gz` certificates + `.gz` tail + L1 archive, or **`~12.6 MiB`** for `ZisK STIR` `.gz` + `.gz` tail + L1 archive) that every client verifies fail-closed from genesis against compile-time or governance-pinned verifying keys.

---

## 2. Motivation

Ergo NiPoPoW V2 certifies the entire canonical header chain from genesis (`1..=n`, `407+ MiB` raw headers) under profile `V2Production128` (**128-bit analytical protocol sampling/race error `<= 2^-128.35 < 2^-128`** under a `2^80 + 1` native PoW query budget and mining-clock resource model with an honest fresh candidate, reported separately from ZisK STARK soundness `~2^-128` JBR [combined `<= 2^-127.16`], 256-bit hash collision assumptions, and Ergo's common-prefix premise `ε_CP`) in **`5.99 MiB`** (`ZiskStirV14` `.gz` + exact tail `.gz`) or **`6.23 MiB`** (`DualZiskV14OpenVmV21` `.gz` + exact tail `.gz`), verifiable inside an `~859 KiB` gzip-9 pure-Rust WebAssembly module (`ergo_nipopow_v2_light.wasm`, bundled in `@ergo-nipopow-v2/light-wasm`, `~865 KiB` npm tarball) with zero prover SDK and zero trusted setup.

After one cold sync, a returning light client persists a `5.6 KiB` `LightCheckpoint` (or bounded-rollback `LightSyncState`) and extends indefinitely in bounded chunks (`<= 2,048` headers/chunk) using standard Ergo headers (`~160 KiB/day`, enforcing Ergo's `+20 min` future-timestamp drift rule by default) via existing node `/blocks/chainSlice` endpoints, verifying authenticated AVL+ `ADProofs` state transitions and Scorex transaction Merkle proofs locally without trusting any API server.

Standardizing how Ergo nodes advertise and serve NiPoPoW V2 bundles unlocks:
1. **Untrusted multi-peer cold sync** (`compare-certs` / `select_best`) directly across independent Ergo nodes instead of relying on a single release host.
2. **Permissionless incremental renewal** by distributing the `6.58 MiB` Level-1 proof archive (containing the 14 immutable frozen prefix L1 proofs covering `99.5%` of history) alongside the latest certificate.
3. **Drop-in wallet integration** (browser extensions, mobile wallets, serverless dApps) with predictable caching, strict fail-closed DoS bounds, and explicit finality-tier guarantees.

---

## 3. Security, Wire Encoding & Non-Trust Model

Serving nodes are **completely untrusted**. Every light client MUST enforce fail-closed verification locally before trusting any header, `stateRoot`, or `transactionsRoot`:

1. **Mandatory Profile Check & Wire Discriminants:**
   - Reject any certificate, persisted `LightCheckpoint`, or `LightSyncState` whose `statement.profile != ProfileId::V2Production128` or `sampled_eligible != true`.
   - **Normative serialization note (`bincode 1.3.3` fixed-int little-endian, `reject_trailing_bytes`):** Logical `ProfileId::V2Production128` has logical ID `3`, while `V2Certificate` bincode encoding uses 0-based enum ordinals (`u32` little-endian):
     - `StructuralBackend`: `OpenVmSwirlV21 = 0`, `ZiskStirV14 = 1`, `DualZiskV14OpenVmV21 = 2`.
     - `ProfileId`: `V2Production = 0`, `V2LegacyR15 = 1`, `V2Production128 = 2`.
   - Any HTTP metadata field (`profile: "V2Production128"`) is strictly informational; clients MUST verify the deserialized `statement.profile` field inside the STARK-committed `BootstrapStatement`.
2. **Pinned Verifying Keys, Stage Pinning & Dual vs Light Verification Scope:**
   - Verify the structural proof strictly against compile-time or governance-pinned path-independent verifying keys reproduced from source (`scripts/verify_reproducible_vks.sh`, reproducing all 3 ZisK ROM roots and the OpenVM `leaf-segment` `.vmexe`). Clients MUST NOT trust a `ziskRootVk` advertised by an untrusted `/nipopow/v2/info` endpoint; production verifier APIs MUST refuse non-pinned VKs unless an explicit unsafe testing opt-in is invoked.
   - ZisK proofs MUST be verified against the pinned STIR (`--minimal`) stage (`saved.proof.compressed == true`, `VADCOP_FINAL_COMPRESSED_VK_BLAKE3`); uncompressed FRI proofs MUST be rejected.
   - `ZiskStirV14`: 128-bit `ethereum/soundcalc` JBR (`BLAKE3-256`, STIR `--minimal`).
   - `DualZiskV14OpenVmV21` (**full verifier**, e.g. `ergo-nipopow-v2-aggregator --no-default-features`): verifies **BOTH** 128-bit ZisK STIR and OpenVM `v2.1.0` SWIRL/WHIR (100-bit proven RBR security, zkSecurity-audited & partially Lean-verified defense-in-depth) over the byte-identical `BootstrapStatement`.
   - `DualZiskV14OpenVmV21` (**lightweight / WASM verifier**, e.g. `ergo-nipopow-v2-light`): verifies ONLY the 128-bit ZisK STIR half and MUST explicitly report `openvm_half_verified = false` (`verified_proof = "ZiskStirV14_only (OpenVM half unverified in light verifier)"`), never claiming full dual verification.
   - Standalone `OpenVmSwirlV21` MUST NOT be accepted in strict 128-bit mode.
3. **Fiat-Shamir Audit Binding:** Recompute `audit_seed = SHA-512("Ergo-NiPoPoW-V2/audit/v2/1\0" || BE64(|x|) || x || BE64(|pi_s|) || pi_s)` and verify all `982 × S` geometric Autolykos v1/v2 PoW openings across all `S` work scales (`13,748` openings for the 14-scale `v0.4.0` snapshot) against `statement.mmr_root`.
4. **Strict Exact-Tail Tip Binding, Bounded Rollback & Finality Tiers:**
   - Verify every header in `(bootstrap_height, tip_height]` natively (canonical codec, `1..=514` B, parent link, strict timestamps, EIP-37 DAA anchored strictly to `statement.bootstrap_eip37_anchors`, Autolykos v2 PoW) AND confirm the tail ends at the exact `(tip_height, tip_id, total_work)` certified in `statement`.
   - On plain-header continuation beyond `snapshotTipHeight`, HTTP streaming clients syncing from untrusted nodes and live WASM continuation entrypoints (`now_ms > 0`) MUST fetch/verify/discard headers in bounded chunks (`<= 2,048` headers/call, enforced before header verification; offline/local `.u32le` extension decoders retain larger wire caps of `16 MiB` compressed / `32 MiB` raw), enforce Ergo's `+20 min` future-timestamp drift rule by default when a clock is available, maintain a bounded rollback window (e.g. `128` blocks) with heaviest-work fork choice to handle natural tip reorgs, and explicitly distinguish three finality tiers:
     - **Unconfirmed (`< 64` confirmations):** requires explicit opt-in (`allow_unconfirmed`) for inspection only.
     - **`k_0 = 64` Confirmed (`confirmed_k0 == true`):** Ergo's standard PoW common-prefix confirmation depth (`~2 hours`) under honest-majority / heaviest-chain fork choice.
     - **128-Bit Exact-Tail Mature (`mature_exact_tail == true`):** satisfies the stateless NiPoPoW V2 exact-tail cumulative work guard `Σ_{r=H+64}^{tip} D(r) >= 2,083 · modern_cap(...)` plus the old-origin guard (`~3,854` blocks on the `v0.4.0` snapshot) under the theorem premises (including an honest fresh peer candidate), without relying on `ε_CP`.
5. **Multi-Peer Fork Selection:** Query at least 2 independent peers when available, reject every failing, future-dated (`> now + 20 min`), or excessively stale peer fail-closed, and select the heaviest valid chain deterministically via `select_best`, breaking equal-work ties on the immutable 32-byte `query_header_id` chain commitment (never on malleable proof container bytes).

---

## 4. Opt-In REST API Specification (Normative)

A node enabling `ergo.node.nipopowV2.serve = true` exposes four read-only, cache-friendly HTTP endpoints under `/nipopow/v2/`. All endpoints MUST support standard CORS headers (`Access-Control-Allow-Origin: *` when public REST is enabled) so browser WASM wallets can connect directly.

### 4.1 `GET /nipopow/v2/info`

Returns lightweight JSON metadata describing the locally cached snapshot(s) and current node tip height.

**Normative JSON encoding note:** `ziskRootVk` MUST be encoded as an array of 4 decimal strings (NOT bare JSON numbers), because all four `u64` limbs exceed JavaScript `Number.MAX_SAFE_INTEGER` (`2^53 - 1`) and limbs 0 and 3 exceed JVM signed `Long.MaxValue` (`2^63 - 1`). Clients MUST treat `ziskRootVk` in `/info` strictly as informational discovery metadata to compare against their own compile-time or governance-pinned verifying key.

```json
{
  "specVersion": "v2.1",
  "profile": "V2Production128",
  "snapshotTipHeight": 1827840,
  "snapshotTipId": "20ed709e5e9ba0d40fa941b2de53a3cdbd5bf29950b4a40adad8d244209ff9b3",
  "bootstrapHeight": 1819644,
  "queryMatureHeight": 1823986,
  "statementSha256": "e7981fbc64af4abdd38292792584f1d9850ee6fb293f12c27f2dead07a55edbc",
  "ziskRootVk": [
    "11772000642296811191",
    "2917608110684279903",
    "7269122849900466967",
    "12697094355253129467"
  ],
  "availableBackends": ["DualZiskV14OpenVmV21", "ZiskStirV14"],
  "artifacts": {
    "dualCertGz": { "bytes": 5176961, "sha256": "0455f0be8e3d0526a9b0b5f4c86e6f8a824dc4e0934036d0b683b88de7801ba2" },
    "ziskStirCertGz": { "bytes": 4918630, "sha256": "22aa9e474bda16c32acdd8a0d5cde0c273d85892af078f01f63a88f047ecca2b" },
    "tailGz": { "bytes": 1360716, "sha256": "753ed8a27a9e4dfbcd262e2eb8c0f75b453e704fb745f31e2dbdeaed9edd40e2" },
    "ziskL1Archive": { "bytes": 6900514, "sha256": "9d938e4ccee202bba45a21c9295be96df842d1d87a3c1c31ce20d74e09b0c218" }
  },
  "nodeFullHeight": 1827976
}
```

### 4.2 `GET /nipopow/v2/certificate?backend=zisk-stir|dual&encoding=gzip|raw`

* Returns the binary `V2Certificate` (`bincode 1.3.3` fixed-int little-endian, optionally gzip-9 compressed).
* **Defaults:** `backend=zisk-stir`, `encoding=gzip`.
* **Headers:**
  * `Content-Type: application/octet-stream`
  * `ETag: "<sha256>"`
  * `Cache-Control: public, max-age=31536000, immutable` (when queried with `&tip=<height>`)
* **Hard Caps (DoS protection — MUST be enforced while streaming & decompressing):** Clients MUST reject compressed (`0x1f 0x8b`) payloads exceeding **`12 MiB`**, uncompressed/decompressed `V2Certificate` payloads exceeding **`16 MiB`**, multi-member gzip streams or any trailing bytes after the single gzip member trailer, and any trailing bytes after `V2Certificate`.

### 4.3 `GET /nipopow/v2/tail?encoding=gzip|raw`

* Returns the length-prefixed `.u32le` stream of canonical raw Ergo headers (`1..=514 B` each) for `(bootstrapHeight, snapshotTipHeight]` (`~1.30 MiB` gzip-9 / `1.75 MiB` raw).
* **Hard Caps:** Clients MUST reject compressed tail streams exceeding **`8 MiB`**, uncompressed/decompressed streams exceeding **`16 MiB`**, multi-member gzip streams or any trailing bytes after the single gzip member trailer, or any header frame outside `1..=514 B`.

### 4.4 `GET /nipopow/v2/l1-archive`

* Optional endpoint serving `zisk-l1-<tip>-prod128-archive.tar.gz` (`~6.58 MiB`, 17 L1 proofs containing the 14 immutable frozen Level-1 prefix proofs covering `99.5%` of history plus the 3 tail/bridge/suffix L1 proofs) so any community operator or CPU-only prover (`scripts/renew_zisk_cpu.sh`) can produce a fresh certificate without re-proving historical epochs.

### 4.5 Local Node Pre-Check Before Serving

A full node accepting an externally supplied certificate into its `/nipopow/v2/*` static cache MUST first run `ergo-nipopow-v2-aggregator verify-cert` (or `ergo-nipopow-v2-light verify-cert` for `zisk-stir`-only mirrors) locally against pinned VKs and confirm `statement.tip_id` matches the node's own canonical header at `statement.tip_height`.

### 4.6 Live Continuation & Block State Verification Beyond `snapshotTipHeight` (Existing Node Endpoints)

No new node endpoint is required to sync past `snapshotTipHeight`:
1. HTTP streaming clients fetch strictly contiguous JSON headers in `(fromHeight, toHeight]` in bounded verified chunks (`<= 2,048` headers/chunk, fetched in `256`-header slices via the existing Ergo node endpoint `GET /blocks/chainSlice?fromHeight=<h1>&toHeight=<h2>` using lossless 64-bit integer JSON parsing) and discard each raw chunk immediately after advancing their checkpoint / rollback ring (offline/local `.u32le` extension decoders retain the `16 MiB` compressed / `32 MiB` raw caps).
2. Client encodes each header into canonical Scorex binary form (`.u32le` stream) and passes it to `extend-tail` / `wasm_extend_tail_at_time` / `wasm_advance_or_reorg_at_time` (with live WASM calls enforcing the `<= 2,048`-header cap before header verification), verifying `BLAKE2b-256` header IDs, parent links, strict timestamps (`+20 min` future-drift guard enabled by default), EIP-37 DAA retargets, and native Autolykos v2 PoW.
3. For an authenticated AVL+ state-root transition and transaction inclusion check on any block `h` within the bounded descending header-chain window (**up to `8,192` blocks behind `checkpoint.tip_height`** in the reference light verifier, covering both `k_0 = 64` confirmations and the `~3,854`-block 128-bit exact-tail maturity lag; older historical blocks are verified via snapshot `query_height` or historical header proofs):
   - Fetch the descending raw header chain `[tipHeight, ..., h, h - 1]` (authenticated backwards via `BLAKE2b-256` parent hashes from `checkpoint.tip_id`, verifying `header[0].state_root == checkpoint.tip_state_root`),
   - Fetch `GET /blocks/<certifiedBlockId>` (using the exact `id` from the certified header chain, never `/blocks/at/<h>`) to obtain `adProofs.proofBytes` and `blockTransactions.transactions` (validating 64-hex `tx.id` on every transaction), extracting exact `StateChanges` (`toLookup ++ toRemove ++ toAppend` matching `ErgoState.stateChanges` / `boxChanges`, rejecting duplicate external spends, requiring `Some(_)` on external pre-block `dataInput` lookups, and permitting `None` strictly when the `dataInput` box ID is cryptographically authenticated in `created_boxes` and committed into `curr_header.state_root`; ephemeral same-block outputs that are created, read as `dataInput`, and spent all within one block require full `BlockTransactions` authentication against `transactions_root`), and
   - Fetch `GET /blocks/<certifiedBlockId>/proofFor/<txId>` and verify `merkle_tx_proof.leafData == expected_tx_id` against `curr_header.transactions_root` (rejecting empty or missing `expected_tx_id`).
   - Note: This proves the block's authenticated AVL+ UTXO state-root transition and transaction Merkle inclusion (not full ErgoScript validation of the block; current spendability/balance queries additionally require checking that an output remains unspent at the latest confirmed tip).

---

## 5. Future P2P Transport Extension (Non-Normative)

P2P advertisement (e.g., an optional Ergo `PeerFeature` carrying `(specVersion, snapshotTipHeight, snapshotTipId, backendsMask)` and new message codes) is **explicitly out of scope for this EIP**. A future follow-up EIP may standardize P2P discovery once the REST endpoints in Section 4 are deployed and measured on mainnet nodes.

---

## 6. Backwards Compatibility & Deployment Cost

- **Consensus impact:** None (`Forking: not needed`).
- **Existing clients/nodes:** Completely unaffected; endpoints are disabled by default unless `ergo.node.nipopowV2.serve = true`.
- **Disk & RAM overhead on serving node:** `~17.5 MiB` static disk (`~12.6 MiB` for `zisk-stir`-only), zero per-request CPU/GPU proving cost, fully cacheable behind standard HTTP CDNs and `ETag` headers.

---

## 7. Reference Measurements (`v0.4.0`–`v0.4.6`, `1,827,840` Mainnet Headers)

- **Cold browser/V8 WASM sync (`ZiskStirV14` `.gz` + exact tail `.gz`):** `5.99 MiB` download, `~4.4–4.7 s` verification inside `ergo_nipopow_v2_light.wasm` (`~859 KiB` gzip-9, zero JS imports, panic-free AVL+ verifier).
- **Cold native CPU Dual-Proof sync (`DualZiskV14OpenVmV21` `.gz` + exact tail `.gz`):** `6.23 MiB` download, `3.535 s` verifying both 128-bit ZisK STIR (`2 ms`) and 100-bit proven-RBR OpenVM SWIRL/WHIR (`222 ms`).
- **Returning-user live sync (`extend-tail` / chunked catch-up):** `~160 KiB/day`, `~28–50 ms` per 136–256 headers in V8 WASM (zero STARK).
- **Live multi-tx block `ADProofs` + Tx Merkle in V8 WASM:** `~2.8–38.7 KiB` `ADProofs` verified in `~0.05–2.0 ms` (e.g. mainnet `1,827,976` `2.8 KiB` in `0.05 ms` native, `1,828,096` 4-tx block with intra-block spends `10.5 KiB` in `1.9 ms` V8, `1,828,095` with `dataInputs` `38.7 KiB` in `1.4 ms` V8).
- **Permissionless CPU-only leaf renewal (`scripts/renew_zisk_cpu.sh`):** `10 min 09 s` on 16-core x86_64 CPU (0 GPU, `43.12 GiB` peak RSS).
