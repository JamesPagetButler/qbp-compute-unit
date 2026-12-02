# MDCU leg manifest (qbp-compute-unit#94 AC1)

**Status: draft for §I4 (`@qbp-architecture`), PA column for `@notary-implementor` to re-confirm (AC4).**
Doc-only. No code moves. Grade of everything below: **F = napkin** (spike-harness code: reviewed and
tested on the spike branches, not engineered, not on `main`, not notarised). See #94 and spike rule 1.

- **Subject (two reads):**
  1. **Base:** `emulator/mdcu/` (+ `emulator/cmd/mdcu-*`) at `ff7184e533d91fcee3b90b3fd5c85dab7163c2ac`, the tip of `origin/spike/mdcu-xqbp-v2`. 75 files under `emulator/mdcu/` (73 Go, 2 `testdata/`; 37 `_test.go`, so 36 non-test Go files), 12 Go files under `emulator/cmd/mdcu-*`.
  2. **kz-g2 delta:** `origin/spike/qbp-kz-g2-r3-harness` at `2cf23754442b13cbf96a7530758355ac71b725d8`. It descends from `ff7184e` and contains the r1 harness `aa04139` (`spike/qbp-kz-g2-r1-harness`). The kz-g2 results cited below were produced by code on these two branches, so they are in scope. The delta (`git diff ff7184e 2cf2375`) adds `kzg2analyze.go`, `kzeq.go`, `kzeqanalyze.go` and `cmd/mdcu-kz/{kzg2,kzeq}.go`, and changes `kzprotocol.go` (+117), `kzrun.go` (+115), `kzseeds.go` (+180) and `cmd/mdcu-kz/main.go` (+64), with their tests.
  `main` has 0 MDCU files. Read 2026-12-02.
- **Format:** inter#238 (worked example #1, issuecomment-6485537585). F per inter#223 (napkin < research < formal).
  E per the `e_axis` object, only where a leg makes an empirical claim. Notary column is a **best read** for notary to confirm.
- **Method:** a leg is a code component whose output an MDCU record cites. I read each file's imports and tests at the shas above; "tie" means a mechanism that would fail if the code drifted from the formal anchor, and I say which kind (test, CI gate, convention only).

## Formal anchors the MDCU relies on (upstream, not MDCU legs)

| anchor | where | state |
|---|---|---|
| A1 `PROOF-cd-structure-constant-tables` | QBP Foundations ledger | formal (kernel), PA-2 (record at v4.30.0) |
| A2 `PROOF-fano-table-equals-cd-products` | QBP Foundations ledger | formal (kernel), PA-2 (record at v4.30.0) |
| A3 `qbp-cu:T10-cd-lane` | `lean/T10_CDLane.lean` + `lean/T10Ties.lean` on `main` (PR #98, `dcf5a1f`) | formal (kernel) per its own `decide` proofs. **A qbp-cu leg id, not a ledger anchor**: no CTH record and no PA grade (cth-implementor, #105 issuecomment-7352786358). Unlike A1/A2 it is not a PA-2 claim. |

Existing qbp-cu research-tier ties that the MDCU could reuse: `qbp-cu:rom-checksum-tie` (ROMs ≡ `lean/QBP/Sedenion.lean` data) and `qbp-cu:fano-proof-tie-gate` (octonion ROMs + `fanoLUT` ≡ A2 snapshot, drift-gate live on `main`).

## The manifest

Files are at `ff7184e` unless marked **(kz-g2)**, which means the file is new or changed at `2cf2375`. E is `n/a` on every row: these are instruments, and the empirical E lives in the result records (see the roll-up). Dependencies between legs are in the claim column.

| # | leg id | claim | files | F | tie to a formal anchor | notary (best read) | E | home |
|---|---|---|---|---|---|---|---|---|
| 1 | `qbp-cu:mdcu-cd-kernels` | CD product on ℝ^(2^k): reference `MulRef`, fast `OMulCDMAC`/`SMulCDMAC`, `signTable`; Albert/Jordan product. Schafer convention | `cdmac.go`, `albert.go` | napkin | **A1 by test, plus convention by comment.** `TestC2_ROMAuthority` (`p0_correctness_test.go:170`) checks `signTable` against `roms/{octonion,sedenion}_signs.hex` entry by entry and the ROM sha256 against `CHECKSUMS.lean-verified`. `emulator/mdcu` imports nothing from `emulator/`, so there is **no code-level tie and no CI gate** on `main`. | absent | n/a | spike branch |
| 2 | `qbp-cu:mdcu-fano-frames` | 7 Fano frames (`QSplit`/`QJoin`), G₂-torus action, frame-average norm invariance; also defines the generic recursive `cdMul` (`ladder.go:163`) that the tests use as an independent path | `ladder.go` | napkin | **A2 by numeric test only** (`TestL2_FanoFrames`, `p1_ladder_test.go:83`: split/join bit-exact, automorphism and invariance to float tolerance). Not checked against `fanoTableF4`. | absent | n/a | spike branch |
| 3 | `qbp-cu:mdcu-zd-detect` | `ZDCHK` sedenion zero-divisor class match (Xqbp v2 Funct7 0x0A) | `zd.go` | napkin | none to a formal anchor. No same-name test file, but `ZDCHK` is tested directly in the T-C4 block of `p0_correctness_test.go` (`:276-328`). | absent | n/a | spike branch |
| 4 | `qbp-cu:mdcu-isa-sched` | Xqbp v2 encoding, P-tile scheduler model, instrumented work counters (`Counter`/tape), state. The multiply counts feed leg 11 | `isa.go`, `sched.go`, `ruleflow.go`, `state.go` | napkin | none to a formal anchor. These are **model code**, not a cycle-accurate cost model (that is #90, separate). No same-name test files; counters are exercised by the r3 Q2 tests. | absent | n/a | spike branch |
| 5 | `qbp-cu:mdcu-z2-detector` | Z₂ holonomy defect detector over lattice cells. Consumed by legs 6 and 9 | `kzdetect.go` | napkin | none (instrument). `kzdetect_test.go` includes a hedgehog positive and a far-cell negative. | absent | n/a | spike branch |
| 6 | `qbp-cu:mdcu-model-a-dynamics` | Model-A lattice dynamics, ramp protocol, Stage 0, saturation check, correlation length. Consumed by legs 9, 12 | `kzlattice.go`, `kzprotocol.go` **(kz-g2: +117)**, `kzcorr.go`, `kzsaturation.go` | napkin | none to a formal anchor (statistical-physics code). | absent | n/a | spike branch |
| 7 | `qbp-cu:mdcu-s3-tilt` | S³ null at read time only (option B tilt) | `kztilt.go`, **minus** the calibration library code `KZCalibrateSigma` (`:135`) and `KZSigmaStar` (`:159`), which are carved out as probe-only (see Excluded) | napkin | none. `kztilt_test.go`. | absent | n/a | spike branch |
| 8 | `qbp-cu:mdcu-seed-guards` | seed classes; guard that keeps smoke runs and unit tests off every pre-registered seed. **(kz-g2)** adds the `KZSeedKzG2R1` class (5900–5939, `-run-0b` only), the 5940–5979 re-run reserve and the 6000–6119 equilibrium block | `kzseeds.go` **(kz-g2: +180)** | napkin | none. No same-name test file; exercised through the kz run/driver tests (**to verify in AC2**). | absent | n/a | spike branch |
| 9 | `qbp-cu:mdcu-kz-analysis` | pre-registered Q5a/b/c rules, ΔF barrier analysis, decision, report, orchestration; **(kz-g2)** adds `KZExecuteStage0bOnly` (`kzrun.go:226`) | `kzanalyze.go`, `kzrun.go` **(kz-g2: +115)**, `kzdriver.go`, `kzreport.go` | napkin | none | absent | n/a | spike branch |
| 10 | `qbp-cu:mdcu-round2-4-harness` | round 2–4 grids, 3-form layer, measurement, rules, samplers, levels, ring runner | `q1grid.go`, `q2.go`, `pillar2.go`, `r3forms.go`, `r3measure.go`, `r3ring.go`, `r3rules.go`, `r3run.go`, `r4levels.go`, `r4rules.go`, `r4run.go`, `r4spont.go` | napkin | none to a formal anchor. `pillar2.go` has no same-name test file and was "built from the web-Gemini prose spec" per its own header (`:8`). | absent | n/a | spike branch |
| 11 | `qbp-cu:mdcu-r3q2-efficiency` | multiply-count and host-ns efficiency of CD-MAC vs non-CD paths | `r3q2.go`, `r3q2stats.go` (own tests: `r3q2_test.go`, `r3q2_bench_test.go`, `r3q2stats_test.go`; the other three `r3q2*_test.go` cover excluded code) | napkin | counts are tape-derived; non-CD counts independently cross-derived per the r3 record. No formal anchor. | absent | n/a | spike branch |
| 12 | `qbp-cu:mdcu-kzg2-stage0b` **(kz-g2)** | qbp-kz-g2 round-1 Stage-0b-only decision rule `KZG2Decide` (`kzg2analyze.go:189`), the `-run-0b` run mode `run0bMode` (cap enforcement, per-rung record) and `-analyze-0b`. The #94 AC2 follow-up "record peak RSS" targets `run0bMode`. Uses legs 5, 6, 8, 9 | `kzg2analyze.go`, `cmd/mdcu-kz/kzg2.go` (tests: `kzg2analyze_test.go`) | napkin | none | absent | n/a | spike branch (`aa04139`, in `2cf2375`) |
| 13 | `qbp-cu:mdcu-kzeq-analysis` **(kz-g2)** | qbp-kz-g2 round-3 equilibrium sampler (`kzeq.go`), ΔF barrier analyzer and decision `KZEqDecide` (`kzeqanalyze.go:485`; rule (a) is `d.A` at `:652`), the `-run-eq` mode and `-analyze-eq`. The #94 AC2 follow-up "let D gate (a)" targets `KZEqDecide`. Uses legs 5, 6, 8 | `kzeq.go`, `kzeqanalyze.go`, `cmd/mdcu-kz/kzeq.go` (tests: `kzeq_test.go`, `kzeqanalyze_test.go`, `kzeqanalyze_boundary_test.go`, `kzeqanalyze_ln2_test.go`) | napkin | none | absent | n/a | spike branch (`2cf2375`) |

**Notary and independent-check evidence that touches these legs (E-side, not PA):** notary's E-verify at QBP#801 `d81927e` verified the **data chain and the rule clauses of `kzeqanalyze.go:652` at `45639ed`** (leg 13), not any leg's engineering grade. The analyzer file is byte-identical at `45639ed` and `2cf2375` (same blob sha256 prefix `08233e0f…`), and my independent rebuild reproduced the r3 analysis bit-for-bit (QBP#801 issuecomment-6543489477).

### Excluded: probe-only, never legs (stay off `main` in AC2)

Listed so every file and mode has a row, per the AC1 boundary ("a probe-only mode is listed as excluded, not as a leg"). Names are as they appear in `emulator/cmd/mdcu-kz/main.go` at `ff7184e` (flag line numbers) and at `2cf2375` for the kz-g2 flags.

| excluded item | files / flags | why |
|---|---|---|
| other command mains | `emulator/cmd/mdcu-kz/main.go`, `mdcu-q1`, `mdcu-q1-analyze`, `mdcu-q2`, `mdcu-r3`, `mdcu-r3-analyze`, `mdcu-r3-q2`, `mdcu-r4`, `mdcu-r4-analyze` | run shells for a frozen pre-registration; the rule code they call lives in legs 9, 10, 11. (`cmd/mdcu-kz/kzg2.go` and `kzeq.go` are in legs 12 and 13 because the #94 follow-ups target them.) |
| smoke modes | the **default mode** of `cmd/mdcu-kz/main.go` (smoke flags `-sigma`, `-first-seed`, `-L`, `-R`, `-rungs`, `main.go:75,79-82`), **(kz-g2)** `-smoke-0b`, `-smoke-eq` | free-seed smoke runs; probe-only per #94 AC2. There are no `-smoke*` flags at `ff7184e`; the earlier draft's wording was wrong. |
| outcome-blind probe | `-run-probe` (`main.go:71`, seeds 9930–9949) | probe-only, named in the 2026-10-29 manifest |
| sigma\* calibration | `cmd/mdcu-kz/calibrate.go`, `-run-calibration` / `-cal-ensemble` (`main.go:73-74`), and the library functions `KZCalibrateSigma` / `KZSigmaStar` (`kztilt.go:135,159`) | probe-only calibration, per #94 AC2. The library functions sit inside a leg-7 file, so leg 7 excludes them explicitly. |
| post-hoc diagnostics | `r3comass.go`, `cmd/mdcu-r3-comass`, `r3q2_w2diag.go`, `cmd/mdcu-r3q2-w2diag` | labelled POST-HOC in their own headers |
| generated code | `r3q2_w2unrolled.go` | `DO NOT EDIT`, generated by `TestGenW2Unrolled`; AC2 would regenerate or drop it, not hand-port it |
| fixtures | `testdata/numpy_seeds.json`, `testdata/pillar2_results_canonical.json` | external provenance (numpy-derived) **to be checked** before AC2 treats them as inputs to a gate |

## Roll-up (inter#238 three min-folds)

- **f_effective = napkin.** 0 of 13 MDCU legs are research or formal. The formal content is upstream only (A1, A2, A3).
- **pa_effective (notary): `absent` on all 13 legs** (best read). Nothing in this manifest is notarised. The one notary record near the kz code, QBP#801's E-verify, is cited above as E-side evidence, not as a PA.
- **E:** `n/a` for all 13 legs. They are instruments and machinery, not empirical claims, so by the inter#238 Q4 recommendation they stay out of the E-fold. The empirical E-moves live in the result records (#91 r3/r4, #92 and #96 kz-g2, QBP#801), each already scoped "napkin, as implemented in the spike harness" by AC3/#95.

## Relation to the 2026-10-29 manifest (#94 issuecomment-6509662536)

AC1 was first answered on 2026-10-29 with a 4-leg manifest in an issue comment (same F = napkin, notary `absent`, E `n/a`, same exclusions). **Notary verified its PA column on the same day: VERIFIED, `absent` throughout** (#94 issuecomment-6509698996), including the anti-laundering check that A1/A2 are "relied-on, not drift-tied". This document **refines and replaces it as the durable record on `main`**; it does not change any grade. The 13-leg version needs notary's PA re-confirmation at this granularity (requested on the PR). The differences are granularity, the kz-g2 code, and two added readings.

| 2026-10-29 leg | this manifest |
|---|---|
| 1 `mdcu-cd-kernel` (cdmac, isa, zd, albert, pillar2, state, sched) | 1 (cdmac, albert), 3 (zd), 4 (isa, sched, state), 10 (pillar2) |
| 2 `mdcu-r3r4-ring` (r3\*, r4\*, q1grid, q2, ladder, ruleflow, r3q2\*) | 2 (ladder), 4 (ruleflow), 10 (q1grid, q2, r3\*, r4\*), 11 (r3q2\*). **Moved to excluded:** `r3comass.go` and `r3q2_w2diag.go` (post-hoc), `r3q2_w2unrolled.go` (generated). The 2026-10-29 leg 2 named comass and the W2 diag as leg content; they are now carved out. |
| 3 `mdcu-kz-detector` (kzdetect, kzlattice, kzprotocol, kztilt) | 5 (kzdetect), 6 (kzlattice, kzprotocol), 7 (kztilt, minus the calibration functions, which are excluded) |
| 4 `mdcu-kz-orchestration` (kzdriver, kzrun, kzseeds, kzanalyze, kzsaturation, kzcorr, kzreport) | 9 (kzdriver, kzrun, kzanalyze, kzreport), 8 (kzseeds), 6 (kzsaturation, kzcorr) |
| not in the 2026-10-29 manifest (kz-g2 code, written after it) | 12 (`kzg2analyze.go`, `cmd/mdcu-kz/kzg2.go`), 13 (`kzeq.go`, `kzeqanalyze.go`, `cmd/mdcu-kz/kzeq.go`); changes to 6, 8, 9 marked **(kz-g2)** |

**Added here:** (1) the tie readings: the one test-level tie to the ROMs (`TestC2_ROMAuthority`), and the finding that `emulator/mdcu` imports nothing from `emulator/`; (2) per-file test presence and the AC2 slice order; (3) the kz-g2 code, which the 2026-10-29 manifest could not cover; (4) a sharper excluded table, with real flag names and the calibration library functions carved out of leg 7. The 2026-10-29 comment said "no drift-gate from the MDCU kernels to those anchors", which still holds; this adds that a spike-branch test checks the sign table against the ROMs.

## Findings for AC2 (what the manifest shows)

1. **The MDCU's tie to the formal anchors is a spike-branch test, not a gate.** `emulator/mdcu` imports nothing from `emulator/`; the only mechanism tying its sign table to the Lean-verified data is `TestC2_ROMAuthority`, which does not run in `main`'s CI. Engineering path: make leg 1 consume the same ROMs through the existing `verify-lean-roms` / `fano-proof-tie` mechanisms rather than add a third copy of the table.
2. **A2 and A3 have no MDCU tie at all.** Leg 2 is checked numerically, not against `fanoTableF4`, and the T10 CD-lane lemmas (now on `main`) are not referenced. AC2 should decide whether leg 2 ties to A2 through the existing fano gate.
3. **Several legs have no same-name test file** (4, 8 and `pillar2.go`; leg 3 is covered directly by T-C4). Some are covered indirectly. Tests-first with recorded mutation (KILLED/SURVIVED), per AC2, is what turns "indirectly covered" into a claim.
4. **`pillar2.go` provenance** ("built from the web-Gemini prose spec") needs a source-of-truth check before it is ported.
5. **The two #94 AC2 follow-ups land in legs 12 and 13:** peak RSS in `run0bMode` (leg 12) and D-gating of rule (a) in `KZEqDecide` (leg 13).

## Proposed AC2 slice order (for `@qbp-architecture` to organise; not a commitment)

Slices are ordered by "formal tie first", one builder at a time, each a separate PR through the GCG ladder with recorded mutation results:

1. **S1: legs 1 + 2** (`cdmac.go`, `albert.go`, `ladder.go`): kernels with the tie to the ROMs and fano gate. This is the only slice that can claim a research-tier tie to a formal anchor.
2. **S2: legs 4, 3** (ISA, scheduler model, counters, `ZDCHK`).
3. **S3: legs 5–8** (detector, dynamics, tilt, seed guards).
4. **S4: legs 9–13** (analysis, harness layers r2–r4, kz-g2 Stage-0b and equilibrium analysis, with the two AC2 follow-ups).

Result is **research tier, not formal**: formal needs a kernel→code tie, the Tier-X territory named in the inter#238 worked example.

Refs: #94, #104, inter#238, inter#223, inter#246, inter#197, qbp-compute-unit#86–#96.
