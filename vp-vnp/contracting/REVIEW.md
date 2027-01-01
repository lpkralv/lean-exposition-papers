# From a permanent circuit to a program that contradicts itself · review record

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Current status](ISSUES.md) · [Reading guide](README.md)

The excerpts below record AI reviews and editorial decisions. File and line references identify the drafts under review.

Read the revision 5 decisions first. The earlier inventory records the problems that prompted those decisions. Its proposed actions and line references belong to revision 4. Duplicate reports were consolidated.

## Contracting paper · v5 repairs

Line references are to manuscript-v5.md unless marked v4. Lean paths are relative to the pinned `vp-vnp` tree. This revision checked the declarations against the prose. The build and axiom reports described in the manuscript are the existing two-root audit.

## A. Mathematics

- **A1** (v5 554, 763, 773–774). Raised the initial index before taking its integer root, so the same scale clears both thresholds and is at least two. Read Circuit.lean:294–298, NoAcc.lean:353–355 and the outside-build exists_scale and contracting_complete in Scales.lean:108–156. The separate enlargement for exponent zero still works.
- **A2** (v5 122). Separated the half entries of the nonempty construction from the empty grid. Surjectivity forces both endpoint sets to be empty, so there is one pair of assignments and the product is one. Read VP26, Proposition E.1, pp. 31–32, Nc/PermGrid.lean:122 and Paper/Grids.lean:23–59, including the padding step.
- **A3** (v5 393, 594). Replaced both relative-size claims by the absolute ceiling. Read CutProg.list in NS1/Accel.lean:37–38 and prop_next_round in Paper/Next.lean:23–33, 65–73. The old evaluator’s halting guarantee applies to an item of that size irrespective of its size relative to the incoming query.
- **A4** (v5 764, 775). Named the permanent corollary and traced its witness back to the positive exponent in the general lemma. Read Paper/Circuit.lean:294–298, 324–329, Paper/Grids.lean:59 and Paper/Scales.lean:141–156. The corollary drops the positivity conjunct when it packages the witness.

## B1. Citations and source checks

- **B1.1** (v5 588). Not changed. In the linked Hartmanis–Stearns scan, the JSTOR cover identifies Trans. AMS 117 (1965), 285–306. Physical PDF page 15 begins with printed 298 and contains Theorem 9 and the enumeration/complement argument. The Hennie–Stearns first page gives JACM 13(4) (1966), 533–546. PDF page 12, printed 544, states Theorem 7 for a real-time countable U and a separating recognizable set. PDF page 13, printed 545, complements the completed simulation, permits zero on timeout and pads the binary index on the left. Both existing anchors are correct. [Hartmanis–Stearns](https://www3.risc.jku.at/people/schreine/courses/compcomp/HartmanisStearns1965.pdf#page=15) · [Hennie–Stearns](https://www.cs.toronto.edu/tss/files/papers/HennieStearns66.pdf#page=12)
- **B1.2** (v5 600). Removed the unsupported polynomial-sign test. Kept the metadata-level BSS description and the K.6 tree test. Read the v4 citation delta, row 13, NS1/Machine.lean (evaluation rules), NS1/Main.lean (mapping an accelerator) and Paper/NoAcc.lean:23–47.
- **B1.3** (v5 596). Removed the VSBR title restatement and citation, retaining the internal §4 call count. Read adversarial-1/F4, the v4 citation delta and §4’s two-child run and termination measure. This uses the adjudicated deletion option.
- **B1.4** (v5 598). Restricted the historical attribution to the subject of Valiant’s paper and added its proceedings pages. Read VP26 p. 16, bibliography entry [Val79], and the DOI metadata reported in the v4 citation delta. The modern definitions remain the project’s.
- **B1.5** (v5 126). Named and versioned CVZ and supplied the direct-sum inference. Read the v3 PDF, §1.1, pp. 3–4, including axioms (a)–(d) and the block definition of direct sum. Combining the restricting maps on each tensor factor makes the sum a restriction of that direct sum. Compared Ov/Core/Tensor.lean:101–108, in particular Spec.le_sum. [CVZ](https://arxiv.org/pdf/1709.07851v3#page=3)
- **B1.6** (v5 519). Explained contraction to a maximal ideal of the integers and the finite residue extension there. Read parts (2)–(3) of Stacks Proposition 10.35.19 and the finite-type subalgebra and quotient construction in Paper/NoAcc.lean:23–47. [Stacks 00GB](https://stacks.math.columbia.edu/tag/00GB)
- **B1.7** (v5 7, 23, 116, 122, 572, 576, 582, 610, 662, 668, 783). Identified the pinned PDF, restored its printed K result names, distinguished the general grid-complete lemma from its printed permanent form, and separated printed hypotheses and constants from Lean choices in the applications. See the VP26 reading record below.

## C. Qualification and wording

- **C1** (v5 7). Put size-only halting, bounded accepting runs, admissible bills and plain-input value in the abstract. Explained the purpose of finite specialization and lifting while retaining the common-index, cut-data and separation qualifications. Read VP26 Definition K.1 and Theorem K.6, NS1/Accel.lean (Plain, IsAccT), Paper/Circuit.lean:294 and Paper/NoAcc.lean:353–375.
- **C2** (v5 9–11, 15–19). Added the Overview heading and three section pointers. Checked the described stages against §§4, 5 and 7, Paper/Circuit.lean:294, Paper/Next.lean:178 and Paper/NoAcc.lean:353–375.
- **C3** (v5 88). Identified the lower bound on h as an exclusion hypothesis and explained the source of the contracting choice. Read Paper/NoAcc.lean:353 and the choice and proof in Paper/Cuts.lean:467, alongside VP26 Theorem J.4, pp. 54–55.
- **C4** (v5 82, 84). Explained the binary payment for a multiplicity and traced the power-name bound to the finite field obtained from the witness. Read VP26 pp. 55, 58–59, NS1/Guess.lean:373 and Paper/NoAcc.lean:23–64, 353–375. Each set bit contributes one billed factor.
- **C5** (v5 126, 656). Described the closure using a limit of individually scaled spectral-point distances and identified the matrix sites. Read Nc/Price/Basic.lean:26–31, Paper/Alternative.lean:45–60 and VP26 Definition D.1, p. 30. The spectral point may vary along the sequence.
- **C6** (v5 136). Fixed the construction before the query. Read Paper/Universal.lean:29, Paper/CircuitPhi.lean:175 and the polynomial and substitution witnesses in Paper/Circuit.lean:68, 294–320. The evaluation input is quantified after the construction.
- **C7** (v5 142). Separated the trace choice, grouped weights and unique filling, with a pointer to the coefficient identity and the existing expository qualification. Read §3’s identity, Nc/Uni/Prog.lean:316, Paper/UniversalSteps.lean:84–107 and Paper/CircuitPhi.lean:28–45, 99–107, with matched emissions and fixed endpoint states.
- **C8** (v5 122). Named the grid identity and specialized its sum to one left vertex, two right vertices and two incidences. Read VP26 Proposition E.1 and Paper/Grids.lean:23–30, 59–66. Both endpoint maps are onto and the single left bit is summed once.
- **C9** (v5 171). Worked one dynamic call with operand weights a, b and callee weight c. Read NS1/Machine.lean:219, 242, Nc/Uni/EvThm3.lean:57 (EvOK.run) and Paper/UniversalSteps.lean:84. The nested lists select a callee evaluation for the actual pair of outputs and the two compositions multiply the three weights.
- **C10** (v5 285, 291, 295, 297). Renamed the gate polynomials throughout §4 and related coefficient b of the shifted series to original degree b+1. Read Paper/LowDeg.lean:20, Paper/LowDegChains.lean:22–29 and VP26 Lemma K.2, p. 56. The product term contributes at degree b−1 in the product of shifted series for b ≥ 1.
- **C11** (v5 399). Restored the pointer to the two-run example and the 010 group at first budget generation, then named the supplied cut program. Read §§1 and 6, Paper/Postpone.lean:30 and Paper/Next.lean:23, 65–73 for G at the specified time and size. The toy partition illustrates exhaustion alone.
- **C12** (v5 409, 413). Defined the power-slot expansion and moved the justification of each equality before the display. Read Paper/Postpone.lean:30–41 (halting, cost below the counter capacity and matching lookup), NS1/Accel.lean (IsPre) and Paper/Next.lean:23–33.
- **C13** (v5 543). Gave the interpreter cost and absorbed its two additive terms before invoking plainness. Read Paper/Postpone.lean:30–41 and Paper/NoAcc.lean:176–202, which applies the wrapper bound with the expanded tree and T equal to the self-run bound.
- **C14** (v5 572, 576). Stated the lower bound for every field satisfying §2’s common data and the finite-support and characteristic hypotheses, then identified the additional contracting-field premises. Read Paper/Circuit.lean:294, 324, Paper/NoAcc.lean:353, Paper/Scales.lean:126–162 and VP26 Theorems J.4 and K.7.
- **C15** (v5 598). Made the field quantifier explicit in the conditional separation. Read VP26 Corollary M.4, p. 62, and Paper/Fields.lean:83, 131–149. Hamiltonian membership and the all-fields bound remain outside the reported build.
- **C16** (v5 610, 612). Located the exact conversion with cutoff one and the subsequent size estimate. Distinguished the number of coefficient choices from the exponent-register width. Read NS1/ApproxOrd.lean:26, 179, Paper/ApproxRound.lean:473–495 and Paper/ApproxScales.lean:156–160, 200, 245–266. The latter substitution gives the exponent 4400h+6. VP26 Proposition N.4, pp. 63–64, gives a fixed-power size bound.
- **C17** (v5 765, 773). Gave the round’s run and value guarantees on their respective domains, and the exclusion for each nonzero commutative base algebra. Read Paper/Next.lean:23–33, NS1/Accel.lean (IsPre and IsAccT) and Paper/NoAcc.lean:353–355.

## Owner rulings of 2026-12-08

- **1 · Credits (D1)** (v5 5, 23, 783–787). Replaced the detailed production narrative at v4 777 with one early disclosure. The sole author attribution for VP26 follows the title-page byline, Claude, with affiliation Anthropic. Read v4’s production section, the owner ruling and VP26 p. 1.
- **2 · Version (D2)** (v5 3). Set the public label to “Version 2” as ruled. Kept the existing date.
- **3 · Series (D3)** (v5 785). Replaced the collection URL with the five sibling titles and identified the six parts as published together. The editors checked companion titles against the series manuscripts.
- **4 · Human check (D1)** (v5 5). The single disclosure states that no human has checked the exposition’s argument. Read the ruling alongside the removed credits at v4 777 and the source-check attestation at v5 783.
- **5 · Related work (D4)** (v5 586–600). Not changed in scope. Read the owner ruling and the adjudicated choices for v4 580–592. The edits there implement A3, B1.2–B1.4 and C15. No new comparison was added.
- **6 · Contracting source check (D5, B1.7)** (v5 23, 783, 787). Read and checked VP26 for this revision. Identified it by title and pinned URL, recorded the reading in the attestation, and identified the build as the previously reported build. The FR2, corrections-contact, D.2 and thin-trees instructions apply to the other series manuscripts.

## VP26 reading record

The local `paper.pdf` has SHA-256 `882f5eefb1e067cc8c99ddfe660c10d1d67f9fcee7b69364bd0bab06c0c1f97c`. Page numbers below are the printed pages. The source distinguishes the real-field argument in Appendices A–L from its extension in Appendix M (pp. 17, 59–60). [Pinned VP26](https://github.com/anthropics/formal-math/blob/db8472ee0fe3ebea21765160a6e3a04f5eaba4c5/vp-vnp/paper.pdf)

| Manuscript use | Passages read and comparison |
|---|---|
| Field alternative and contracting data | D.1–D.2, p. 30, and §D.3, p. 31, give the rank averages and the alternative. F.6, p. 40, equation (G.1), p. 42, and G.2, p. 43, give the Poincaré comparison, dimension/load condition and finitely generated coefficient ring. H.2, pp. 45–46, describes the decomposition. The exposition imports these inputs. |
| Cutting the tape | J.1–J.2, p. 52, J.3, pp. 53–54, and J.4, pp. 54–55. Restored J.2’s condition on the bit length of the block time. The Lean statement in Paper/Pieces.lean:653 dispenses with it. The integer divisions in the one-cut bounds follow Paper/Cuts.lean:101. The explicit choice of h at v5 668 is from Lean. |
| Circuit to evaluator | E.1–E.2, pp. 31–32, I.1, pp. 49–50, and K.1–K.3, pp. 55–57. Checked the endpoint-bit sum, matched traces and clause assignment, bounded-degree expansion and short-input/value domains. Printed K.3 takes a permanent circuit over a field with 2 nonzero. Paper/Circuit.lean:294 and :324 separate the general grid-complete lemma and the permanent instance. |
| Lifting and exclusion | K.4–K.6, pp. 57–59. The budget interpreter exhausts the specified multiplicities, the lift uses the old evaluator on the cut pieces, and finite specialization supplies bounded names before the scale for the diagonal is chosen. The cut data are assumptions in the checked exclusion. |
| Handoff and field scope | K.7, p. 59, takes the integer root of the circuit index and tests exclusion at the enlarged exponent. M.1–M.4, pp. 60–62, transfer constants, give the Hamiltonian factor forty and the per-characteristic threshold, and use Hamiltonian VNP membership for separation. Theorem 1.1 and Corollary 1.2 on p. 2 state the resulting scopes. Paper/Fields.lean:83–90 supplies the explicit constant in v5 582. |
| Laurent application | N.4, pp. 63–64, carries the error through the lifts and extracts the coefficient at zero with a modulus exceeding the exponent span. The PDF gives a fixed exponent. The numerical exponent in v5 610 comes from the Lean size calculation in C16. |

## Sanity check

Compared `manuscript-v4.md` with `out/manuscript-v5.md` using `diff -u`. The ranges below include diff context.

| v4 hunk | v5 hunk | Repair items or rulings |
|---|---|---|
| 1–18 | 1–26 | D2, D1, C1, B1.7, C2 |
| 71–83 | 79–91 | C4, C3 |
| 105–121 | 113–129 | B1.7, A2, C8, B1.5, C5 |
| 125–137 | 133–145 | C6, C7 |
| 160–166 | 168–174 | C9 |
| 274–292 | 282–300 | C10 |
| 382–394 | 390–402 | A3, C11 |
| 398–408 | 406–416 | C12 |
| 508–514 | 516–522 | B1.6 |
| 532–538 | 540–546 | C13 |
| 543–549 | 551–557 | A1 |
| 561–577 | 569–585 | C14, B1.7 |
| 583–595 | 591–603 | A3, B1.3, B1.4, C15, B1.2 |
| 599–607 | 607–615 | C16, B1.7 |
| 645–663 | 653–671 | C5, B1.7 |
| 752–760 | 760–768 | A1, A4, C17 |
| 762–770 | 770–778 | A1, C17, A4 |
| 772–781 | 780–787 | D5, B1.7, D1, D3 |

All 18 diff hunks map to listed items. The frozen verifier and process records were left alone.


---

## Contracting paper · v4 release triage

**Held at v4.** The headline bound needs the threshold step in A1. The circuit construction uses the finite-support oracle. Exclusion assumes cuts over the same base ring at the same exponent. The index handoff is a prose argument, and deriving cuts from contraction remains outside the reported build.

The 293 records after the hash in BLOCKERS.txt include repeated findings. The tables consolidate them into 4 mathematical items, 7 source checks, 1 citation-ledger item, 17 wording items, 5 owner decisions and 3 process items. The last column gives BLOCKERS.txt line numbers, including duplicate and cross-cutting records.

Lines in the second column refer to manuscript-v4.md. U marks a live issue and R a regression. Rows consolidate duplicate findings in BLOCKERS.txt, DELTA.md and ADJUDICATION.md. IDs give the primary findings. Louis’s rulings of 2026-12-08 settle D.

## A. Mathematics

| Item | v4 lines | Origin | Disposition | Findings | Blocker lines |
|---|---|---|---|---|---|
| A1 | 541–556, 755, 765–766 | U | Secure both scale thresholds and v ≥ 2 before taking powers of the integer root. Carry the thresholds into the concordance. | senior-1/F1, adjudicator/missing-check-2 | 9,285,293 |
| A2 | 114 | U | Separate the nonempty permanent gadget from the empty product and its identity padding. | adversarial-2/F1 | 196 |
| A3 | 385, 586 | R | Replace strict shrinkage with the absolute input ceiling supplied by the cut. | statements, new_claims, v1-v4/72, v3-v4/147 | 62,90,98,102,106,113 |
| A4 | 756, 767 | U | Identify the permanent corollary and take positivity from the general circuit lemma instantiated with the permanent grid. | adversarial-2/F2, journal-2/F4, cold_read-1/F2 | 197,213,265 |

## B1. Citation repairs and source checks

| Item | v4 lines | Origin | Disposition | Findings | Blocker lines |
|---|---|---|---|---|---|
| B1.1 | 580 | U | Check both hierarchy papers’ publication data and theorem pages, including the physical PDF pages and the clock/padding passage. | adversarial-1/F2, adversarial-2/F10–11, cold_read-1/F6–7, v3-v4/145 | 7,35,57,71–72,104,111,191,205–206,217–218,238,256,279,289 |
| B1.2 | 592 | R | Narrow BSS to the supported description of its subject and retain the tree test in K.6. | adversarial-1/F3, v1-v4/75,79, v3-v4/150,153 | 24–29,88–89,102,107–108,114–115,192,211,216,241,255,268,282,286 |
| B1.3 | 588 | U | Remove the unsupported juxtaposition of VSBR and the compiler, preserving the internal call-count statement. | adversarial-1/F4, senior-1/F3 | 193,209,219,240,253,268,281,287 |
| B1.4 | 590 | U | Limit Valiant attribution to the work’s subject and supply the confirmed proceedings pages. | adversarial-2/F15, cold_read-1/F9 | 210,220,240,254,268,281,288 |
| B1.5 | 118 | U | Identify CVZ by title and version and justify the sum inequality using restriction of the direct sum. | cold_read-1/F10, journal-1/F7 | 221,248 |
| B1.6 | 511 | U | Give the two residue-field steps supported by Stacks 00GB. | adversarial-2/F7, cold_read-2/F9, prose-1/F8 | 202,237,278 |
| B1.7 | 5, 15, §§2–8, appendices, 775 | U | Identify VP26 at the pinned revision. Read the source for the attributed arguments, check result locators and distinguish its statements from the Lean formulation. | journal-1/F2, journal-2/F8, owner 6 | 64–65,244,269 |

## B2. Verifier-only

| Item | v4 lines | Origin | Disposition | Findings | Blocker lines |
|---|---|---|---|---|---|
| B2.1 | 118, 275–277, 511–517, 576–592 | U | Leave the frozen citation ledger alone. Compound locators, truncated Stacks tags, unbound Hennie row, Fortnow fetch, duplicate theorem/section fragments and blanket UNVERIFIABLE statuses are verifier work. | citations, adversarial-1/F1, adversarial-2/F4–14, v1-v4/69,71, v3-v4/146 | 30–37,57–61,69–71,73–74,87,95–96,100,104–105,111–112,157–180,182–191,199–209,236–239,267,277–280,291 |

## C. Qualification and wording

| Item | v4 lines | Origin | Disposition | Findings | Blocker lines |
|---|---|---|---|---|---|
| C1 | 5 | R/U | Give both promises in the abstract and explain the two requirements for diagonalization. Preserve the common-index and outside-build qualifications. | cold_read-1/F11, cold_read-2/F3, journal-1/F3–4, journal-2/F1, v1-v4/2, v3-v4/122 | 11–12,91–92,99,103,109,222,231,245,262 |
| C2 | 7–11 | U | Add the Overview heading and point to compilation, lifting and the finite-field diagonal. | journal-1/F5 | 246 |
| C3 | 80 | U | Explain the source of h ≥ 17 and the value supplied by the external contraction construction. | cold_read-1/F12 | 223 |
| C4 | 74–76 | U | Explain the width-J binary payment and identify the witness on which the finite bound depends. | cold_read-1/F14–15 | 225–226 |
| C5 | 118, 648 | U | Explain a price as a limit of scaled distances and identify the sites in the matrix example. | cold_read-1/F16 | 227 |
| C6 | 128 | U | Fix the construction parameters before specializing the input. | cold_read-2/F1 | 229 |
| C7 | 134 | U | Distinguish unique fillings, duplicate contributions and grouping by channel projections, with the identity as a pointer. | cold_read-2/F4, prose-1/F1 | 232,271 |
| C8 | 114 | U | Name the grid identity and illustrate the shared bit in a two-incidence example. | cold_read-2/F5 | 233 |
| C9 | 163–171 | U | Trace a dynamic call, including the weight of its continuation. | journal-2/F2 | 263 |
| C10 | §4 | U | Distinguish the gate polynomial from the plain value and specify the shifted coefficient at a product. | journal-1/F8, F11, F20 | 249,252,259 |
| C11 | 391 | R/U | Restore the first-use pointer to budget 010 and identify the stored cut code and allowance. | cold_read-2/F2, journal-2/F3, collateral, v3-v4/134 | 38,63,101,110,230,264 |
| C12 | 401–405 | U | Introduce the expanded slots and explain the exact-exhaustion and preliminary-value steps before the display. | cold_read-1/F13, prose-1/F2 | 224,272 |
| C13 | 535 | U | Show why the interpreter cost makes the wrapper plain. | prose-1/F3 | 273 |
| C14 | 564 | U | Conclude first for every field satisfying the stated premises, then identify the external contracting application. | cold_read-2/F7, journal-1/F19, prose-1/F4 | 235,258,274 |
| C15 | 590 | U | Quantify the conditional VP/VNP separation over every field. | adjudicator/missing-check-3 | 10,294 |
| C16 | 602–604 | U | Locate the conversion exponent and distinguish support size from exponent span. | journal-1/F21, prose-1/F6 | 260,276 |
| C17 | 757, 765 | U | State the two domains in the round conclusion and quantify the nonzero coefficient algebra in the exclusion row. | cold_read-2/F6, prose-1/F5 | 234,275 |

## D. Owner decisions

| Item | v4 lines | Origin | Disposition | Findings | Blocker lines |
|---|---|---|---|---|---|
| D1 | 3, 775–777 | U | Use one early AI/no-human-check disclosure and delete specific production credits. | journal-1/F1, owner 1 and 4 | 41,93,243 |
| D2 | 3 | U | Print Version 2. | adversarial-1/F6, owner 2 | 42–48,83–86,195,198,214,261 |
| D3 | 779 | U | Cite the five other titles in the jointly published six-part series without a URL. | adversarial-1/F5, owner 3 | 15–21,49–56,75–82,181,194,212,215,242,257,270,284,290 |
| D4 | Related work | U | Keep the present scope. Add no further original-source, barrier, historical or border-complexity comparisons. | journal-1/F6, F9–10, journal-2/F5, owner 5 | 39–40,97,247,250–251,266 |
| D5 | 775–777 | U | Attest to this revision’s reading and check of VP26. The other paper-specific instructions concern other manuscripts. | owner 6 | 64–65,244,269 |

## E. Process artifacts

| Item | v4 lines | Origin | Disposition | Findings | Blocker lines |
|---|---|---|---|---|---|
| E1 | 15, 572, 741–781 | U | Leave directory-aware public-link checks, provenance, declaration/module indexing and external-closure diagnostics to the process record. | v1/adversarial-1/F11, v4/lean/*, cold_read-1/F1, F17, cold_read-2/F14 | 22–23,66–68,79,117–156,228,242,257,283 |
| E2 | 19, §§3, 5, 8, Appendix B | U | Independent review of the trace, cuts and handoff, reviewer overlap and fresh downstream verification remain process work. | v1/adjudicator/missing-check-2, v4/adjudicator/missing-check-1, changed theorem statement | 3,8,14,116,292 |
| E3 | 564, 572, 781 | U | Carry the scope and root-audit qualifications forward. Reconcile historical checks already resolved by the delta and stale verbatim-qualification matching in the review record. | fidelity, v1–v3/adjudicator/missing-check-*, v3/journal-1/F15, v4/journal-1/F18 | 2,4–6,11–13,94,99 |
