# MDCU leg manifest (qbp-compute-unit#94 AC1)

**Status: draft for §I4 (`@qbp-architecture`), PA column for `@notary-implementor` to confirm (AC4).**
Doc-only. No code moves. Grade of everything below: **F = napkin** (spike-harness code: reviewed and
tested on the spike branch, not engineered, not on `main`, not notarised). See #94 and spike rule 1.

- **Subject:** `emulator/mdcu/` (+ `emulator/cmd/mdcu-*`) on branch `spike/mdcu-xqbp-v2`.
- **Read at:** `ff7184e533d91fcee3b90b3fd5c85dab7163c2ac` (tip of `origin/spike/mdcu-xqbp-v2`, 2026-12-02).
  `main` has 0 MDCU files. Counts at that sha: 73 files under `emulator/mdcu/` (71 Go, 2 `testdata/`; 37 `_test.go`), 12 Go files under `emulator/cmd/mdcu-*`.
- **Format:** inter#238 (worked example #1, issuecomment-6485537585). F per inter#223 (napkin < research < formal).
  E per the `e_axis` object, only where a leg makes an empirical claim. Notary column is a **best read** for notary to confirm.
- **Method:** a leg is a code component whose output an MDCU record cites. I read each file's imports and tests at the sha above; "tie" means a mechanism that would fail if the code drifted from the formal anchor, and I say which kind (test, CI gate, convention only).

## Formal anchors the MDCU relies on (upstream, not MDCU legs)

| anchor | where | state |
|---|---|---|
| A1 `PROOF-cd-structure-constant-tables` | QBP Foundations ledger | formal (kernel), PA-2 (record at v4.30.0) |
| A2 `PROOF-fano-table-equals-cd-products` | QBP Foundations ledger | formal (kernel), PA-2 (record at v4.30.0) |
| A3 `qbp-cu:T10-cd-lane` | `lean/T10_CDLane.lean` + `lean/T10Ties.lean` on `main` (PR #98, `dcf5a1f`) | formal (kernel) per its own `decide` proofs. **A qbp-cu leg id, not a ledger anchor**: no CTH record and no PA grade (cth-implementor, #105 issuecomment-7352786358). Unlike A1/A2 it is not a PA-2 claim. |

Existing qbp-cu research-tier ties that the MDCU could reuse: `qbp-cu:rom-checksum-tie` (ROMs ≡ `lean/QBP/Sedenion.lean` data) and `qbp-cu:fano-proof-tie-gate` (octonion ROMs + `fanoLUT` ≡ A2 snapshot, drift-gate live on `main`).

## The manifest

| # | leg id | claim | files (at `ff7184e`) | F | tie to a formal anchor | notary (best read) | E (where relevant) | home |
|---|---|---|---|---|---|---|---|---|
| 1 | `qbp-cu:mdcu-cd-kernels` | CD product on ℝ^(2^k) (reference `MulRef`, fast `cdMul`/`OMulCDMAC`, `signTable`), Schafer convention | `cdmac.go`, `albert.go` (Albert/Jordan product) | napkin | **A1 by test, plus convention by comment.** `TestC2_ROMAuthority` (`p0_correctness_test.go`) checks `signTable` against `roms/{octonion,sedenion}_signs.hex` entry by entry and the ROM sha256 against `CHECKSUMS.lean-verified`. `mdcu` imports nothing from `emulator/`, so there is **no code-level tie and no CI gate** on `main`. | absent | n/a (algebra) | spike branch |
| 2 | `qbp-cu:mdcu-fano-frames` | 7 Fano frames (`QSplit`/`QJoin`), G₂-torus action, frame-average norm invariance | `ladder.go` | napkin | **A2 by numeric test only** (`TestL2_FanoFrames`: split/join bit-exact, automorphism and invariance to float tolerance). Not checked against `fanoTableF4`. | absent | n/a | spike branch |
| 3 | `qbp-cu:mdcu-zd-detect` | `ZDCHK` sedenion zero-divisor class match (Xqbp v2 Funct7 0x0A) | `zd.go` | napkin | none; no dedicated test file (coverage via the p0–p3 tests to be measured in AC2) | absent | n/a | spike branch |
| 4 | `qbp-cu:mdcu-isa-sched` | Xqbp v2 encoding, P-tile scheduler model, instrumented work counters (`Counter`/tape), state | `isa.go`, `sched.go`, `ruleflow.go`, `state.go` | napkin | none to a formal anchor. These are **model code**, not a cycle-accurate cost model (that is #90, separate). No dedicated test files; counters are exercised by the r3 Q2 tests. | absent | the multiply counts feed leg 11 | spike branch |
| 5 | `qbp-cu:mdcu-z2-detector` | Z₂ holonomy defect detector over lattice cells | `kzdetect.go` | napkin | none (instrument). `kzdetect_test.go` includes a hedgehog positive and a far-cell negative. | absent | consumed by legs 6, 9 | spike branch |
| 6 | `qbp-cu:mdcu-model-a-dynamics` | Model-A lattice dynamics, ramp protocol, Stage 0, saturation check, correlation length | `kzlattice.go`, `kzprotocol.go`, `kzcorr.go`, `kzsaturation.go` | napkin | none to a formal anchor (statistical-physics code). | absent | consumed by leg 9 | spike branch |
| 7 | `qbp-cu:mdcu-s3-tilt` | S³ null at read time only (option B tilt) | `kztilt.go` | napkin | none. `kztilt_test.go`. | absent | n/a | spike branch |
| 8 | `qbp-cu:mdcu-seed-guards` | seed classes; guard that keeps smoke runs and unit tests off every pre-registered seed | `kzseeds.go` | napkin | none. No dedicated test file by name; exercised through the kz run/driver tests (**to verify in AC2**). | absent | n/a | spike branch |
| 9 | `qbp-cu:mdcu-kz-analysis` | pre-registered Q5a/b/c rules, ΔF barrier analysis, decision, report, orchestration | `kzanalyze.go`, `kzrun.go`, `kzdriver.go`, `kzreport.go` | napkin | none | absent | n/a (code leg). Its results' E lives in qbp-compute-unit#92/#96 and QBP#801 (kz-g2 r1, r3). Note for AC4: notary's E-verify at QBP#801 `d81927e` verified the **data chain and the analyzer's rule clauses**, not this leg's engineering grade. | spike branch |
| 10 | `qbp-cu:mdcu-round2-4-harness` | round 2–4 grids, 3-form layer, measurement, rules, samplers, levels, ring runner | `q1grid.go`, `q2.go`, `pillar2.go`, `r3forms.go`, `r3measure.go`, `r3ring.go`, `r3rules.go`, `r3run.go`, `r4levels.go`, `r4rules.go`, `r4run.go`, `r4spont.go` | napkin | none to a formal anchor. `pillar2.go` has no test file by name and was "built from the web-Gemini prose spec" per its own header. | absent | n/a (code leg). Its results' E lives in the `doc/spikes/` r2–r4 records (#91), all napkin-scoped by AC3/#95. | spike branch |
| 11 | `qbp-cu:mdcu-r3q2-efficiency` | multiply-count and host-ns efficiency of CD-MAC vs non-CD paths | `r3q2.go`, `r3q2stats.go` (6 `r3q2*_test.go` files by prefix, incl. bench) | napkin | counts are tape-derived; non-CD counts independently cross-derived per the r3 record. No formal anchor. | absent | n/a (code leg). Its result is the recorded negative (closure NO, no workload gives CD ≥ 2×), the same finding as `qbp-cu:cd-speed-negative` (#238 leg 11), carried by the r3 record. | spike branch |

### Excluded: probe-only, never legs (stay off `main` in AC2)

Listed so every file at the sha has a row, per the AC1 boundary ("a probe-only mode is listed as excluded, not as a leg").

| excluded item | files | why |
|---|---|---|
| command drivers | `emulator/cmd/mdcu-kz` (`main.go`, `calibrate.go`), `mdcu-q1`, `mdcu-q2`, `mdcu-r3`, `mdcu-r3-q2`, `mdcu-r4`, and the `-analyze` commands | run harnesses for a frozen pre-registration; the analyzers' rule code lives in leg 9/10 |
| calibration and smoke modes | `emulator/cmd/mdcu-kz/calibrate.go`, `-smoke*` flags | probe-only, per #94 AC2 |
| post-hoc diagnostics | `r3comass.go`, `cmd/mdcu-r3-comass`, `r3q2_w2diag.go`, `cmd/mdcu-r3q2-w2diag` | labelled POST-HOC in their own headers |
| generated code | `r3q2_w2unrolled.go` | `DO NOT EDIT`, generated by `TestGenW2Unrolled`; AC2 would regenerate or drop it, not hand-port it |
| fixtures | `testdata/numpy_seeds.json`, `testdata/pillar2_results_canonical.json` | external provenance (numpy-derived) **to be checked** before AC2 treats them as inputs to a gate |

## Roll-up (inter#238 three min-folds)

- **f_effective = napkin.** 0 of 11 MDCU legs are research or formal. The formal content is upstream only (A1, A2, A3).
- **pa_effective (notary): `absent` on all 11 legs** (best read). Nothing in this manifest is notarised. The one notary record near it, QBP#801's E-verify, covers the analysis data chain and is cited in leg 9 as E-evidence, not as a PA.
- **E:** `n/a` for all 11 legs. They are instruments and machinery, not empirical claims, so by the inter#238 Q4 recommendation they stay out of the E-fold. The empirical E-moves live in the result records (#91 r3/r4, #92 and #96 kz-g2, QBP#801), each already scoped "napkin, as implemented in the spike harness" by AC3/#95.

## Relation to the 2026-10-29 manifest (#94 issuecomment-6509662536)

AC1 was first answered on 2026-10-29 with a 4-leg manifest in an issue comment (same F = napkin, notary `absent`, E `n/a`, same exclusions). This document **refines and replaces it as the durable record on `main`**; it does not change any grade. The differences are granularity and two added readings.

| 2026-10-29 leg | this manifest |
|---|---|
| 1 `mdcu-cd-kernel` (cdmac, isa, zd, albert, pillar2, state, sched) | 1 (cdmac, albert), 3 (zd), 4 (isa, sched, state), 10 (pillar2) |
| 2 `mdcu-r3r4-ring` (r3\*, r4\*, q1grid, q2, ladder, ruleflow, r3q2\*) | 2 (ladder), 4 (ruleflow), 10 (q1grid, q2, r3\*, r4\*), 11 (r3q2\*) |
| 3 `mdcu-kz-detector` (kzdetect, kzlattice, kzprotocol, kztilt) | 5 (kzdetect), 6 (kzlattice, kzprotocol), 7 (kztilt) |
| 4 `mdcu-kz-orchestration` (kzdriver, kzrun, kzseeds, kzanalyze, kzsaturation, kzcorr, kzreport) | 9 (kzdriver, kzrun, kzanalyze, kzreport), 8 (kzseeds), 6 (kzsaturation, kzcorr) |

**Added here:** (1) the tie readings: the one test-level tie to the ROMs (`TestC2_ROMAuthority`), and the finding that `mdcu` imports nothing from `emulator/`; (2) per-file test presence and the AC2 slice order. The 2026-10-29 comment said "no drift-gate from the MDCU kernels to those anchors", which still holds; this adds that a spike-branch test checks the sign table against the ROMs.

## Findings for AC2 (what the manifest shows)

1. **The MDCU's tie to the formal anchors is a spike-branch test, not a gate.** `mdcu` imports nothing from `emulator/`; the only mechanism tying its sign table to the Lean-verified data is `TestC2_ROMAuthority`, which does not run in `main`'s CI. Engineering path: make leg 1 consume the same ROMs through the existing `verify-lean-roms` / `fano-proof-tie` mechanisms rather than add a third copy of the table.
2. **A2 and A3 have no MDCU tie at all.** Leg 2 is checked numerically, not against `fanoTableF4`, and the T10 CD-lane lemmas (now on `main`) are not referenced. AC2 should decide whether leg 2 ties to A2 through the existing fano gate.
3. **Several legs have no dedicated test file by name** (3, 4, 8 and `pillar2.go`). Some are covered indirectly. Tests-first with recorded mutation (KILLED/SURVIVED), per AC2, is what turns "indirectly covered" into a claim.
4. **`pillar2.go` provenance** ("built from the web-Gemini prose spec") needs a source-of-truth check before it is ported.

## Proposed AC2 slice order (for `@qbp-architecture` to organise; not a commitment)

Slices are ordered by "formal tie first", one builder at a time, each a separate PR through the GCG ladder with recorded mutation results:

1. **S1: leg 1 + leg 2** (`cdmac.go`, `albert.go`, `ladder.go`): kernels with the tie to the ROMs and fano gate. This is the only slice that can claim a research-tier tie to a formal anchor.
2. **S2: legs 4, 3** (ISA, scheduler model, counters, `ZDCHK`).
3. **S3: legs 5–8** (detector, dynamics, tilt, seed guards).
4. **S4: legs 9–11** (analysis and harness layers, r2–r4).

Result is **research tier, not formal**: formal needs a kernel→code tie, the Tier-X territory named in the inter#238 worked example.

Refs: #94, inter#238, inter#223, inter#246, inter#197, qbp-compute-unit#86–#95.
