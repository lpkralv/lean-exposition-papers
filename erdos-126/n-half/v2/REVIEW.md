# Erdős 126 · square-root bound · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 53 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D1 | DEFECT (credit) | 1–27, 658–674, 704–720 | The text never says who found the proof or where it was announced: no GPT-6 Astra, no Adamczewski–Bloom arXiv:2609.25050 (App. B.3, Thm 3), no repository tadamcz/erdos126 at commit 158bfe26, no erdosproblems.com/126, no Formal Conjectures source, and the three sibling proofs (exponents 1/8, 1/3, 1/5) appear only as "a different resolution" (672). | See decisions |
| D2 | DEFECT (provenance) | 662, 672–673 | The only statements about verification undermine it ("without compiling it", "The route axiom check was not run by this pipeline"), and the text does not say that the repository's Comparator run is on the 1/8 proof imported by Solution.lean, not on this file. | See decisions |
| D3 | DEFECT (provenance) | 662, 673, 706–707 | That the prose was machine-generated can only be inferred ("an automated reading", "this pipeline", "consulted by the automated process", "verified by an automated check"), and nobody is named as responsible for the text or the citation check. | See decisions |
| D4 | DEFECT (provenance) | 22, 365, 367, 561–563 | The halving bound n ≤ 2^r is proved in this Lean file (source:141–218), but line 365 tags it "(not formalised)" and lines 22, 367, 561 treat it as literature only. | See decisions |
| D5 | DEFECT (false statement about literature) | 543 | The larger sieve is described as summing log(a_i + a_j) over all pairs, but it sums logarithms of differences. | See decisions |
| D6 | DEFECT (false statement) | 348 | "2a_i is not one of the sums of distinct elements" is false; it need not be one. | See decisions |
| D7 | DEFECT (false statement, minor) | 318 | "Every hypothesis of Proposition 8 holds except conditional negative definiteness" is false for r = 1 and r = 2, where the hypercube matrix C is conditionally negative definite. | See decisions |
| D8 | DEFECT (credit) | 104, 367, 469, 560, 616–625 (F9), 693, 716 | Several results are credited only through secondary sources: Evertse's bound 3·7^{2r+3} (via GST86), Gallagher's larger sieve (via Croot–Elsholtz), Schoenberg's embedding (via BJ16 and Sra), the Erdős–Surányi bound (via FG26), and Hall's theorem (uncited). | See decisions |
| I1 | IMPRECISION | 323–326 | The explanatory paragraph says subtracting the PSD baseline from log(a_i + a_j) keeps conditional negative definiteness, but C differs from log(a_i + a_j) − B on the diagonal too; the proof at 346–351 handles it correctly. | See decisions |
| I2 | IMPRECISION | 106, 130, 142, 241–242 | "Pairs which no colouring can split" is wrong as worded: distinct elements of one self-negative class can get opposite colours; what cannot be separated is a residue from its own negative. | See decisions |
| I3 | IMPRECISION | 547 (and 515) | "Some strict inequality R &lt; C is indispensable" overstates: R ≤ C off the diagonal together with S_C &gt; 0 suffices. | See decisions |
| I4 | IMPRECISION | 244, 574 | The cut-off K is required to cover i = j, but that case is never used. | See decisions |
| I5 | IMPRECISION | 189, 305 | Proposition 2(c) assumes positive integers and Proposition 4(d) distinctness; neither is needed. | See decisions |
| I6 | IMPRECISION | 25, 590, 592, 702 | Tagging the √n rate "(not formalised)" makes the main result read as unverified, although quadraticBound is a checked theorem and only the restatement f(n) ≥ √((n−2)/3) is not a declaration. | See decisions |
| I7 | IMPRECISION | 533, 535 | The one-matching shortcut to n ≤ 3r is described only as "not supplied by Proposition 6", when its conclusion is false; "forced" at 533 is stronger than shown for the inequality itself. | See decisions |
| I8 | IMPRECISION | 465–469 | A symmetric CND matrix with zero diagonal does not just "behave like" a squared-distance matrix; by Schoenberg's theorem it is one, yet the text labels the picture heuristic. | See decisions |
| I9 | IMPRECISION (citation) | 469, 718 | The embedding is cited to Sra Thm 3.3, whose formula (3.1) prints the wrong sign. | See decisions |
| I10 | IMPRECISION | 104, 134, 543 | Line 104 calls the proof "close in outline" to the larger sieve and line 543 says its accounting "is not used"; "heights" and "summed archimedean margin" are never defined, and the 543 heuristic cannot be checked. | See decisions |
| I11 | IMPRECISION | 131, 134 | The claims about what level-dependent signs would cost are assertions, not marked as heuristic. | See decisions |
| I12 | IMPRECISION | 358–372, 391 | The binary-code remark after Proposition 5 uses R ≥ 0, which holds for block matrices but not in Proposition 5's generality, and "positive semidefinite" at 391 assumes symmetry that 358 does not. | See decisions |
| I13 | IMPRECISION | 404 | "Discarded twice" undercounts: 1^⊤Q1 is dropped once per prime and once more in the mass split. | See decisions |
| I14 | IMPRECISION | 302, 331, 343 | ξ_i needs the explicit domain (−1, 1), the series terms have rank at most one (zero if all ξ_i = 0), and 343 should say the indicator matrix has quadratic form equal to a sum of squares. | See decisions |
| I15 | IMPRECISION | 138–140 | The example showing ρ_i ≠ −ρ_i cannot be dropped takes i = j, which is valid but uninformative. | See decisions |
| I16 | IMPRECISION | 478 | The zero diagonal is given as the reason to run the argument on C and not on log(a_i + a_j); the larger reason is that S_C ≤ rT is proved for C and nothing bounds the log kernel's total by the traces. | See decisions |
| I17 | IMPRECISION | 321, 689–697 | The remark that the proof must use the symmetry of A + A has no support, and Erdős–Stewart–Tijdeman 1988, which shows no polynomial bound holds for sums between a large and a small set, is missing. | See decisions |
| I18 | IMPRECISION | 692–702 | The Erdős77 product convention (including a = b) is not restated where his expectations are compared, √n is not called a lower bound, and the upper bound f(n) ≤ π(2n − 1) is not displayed. | See decisions |
| S1 | STYLE: structure | 1–27 | There is no abstract or introduction, and the title and "Main theorem" headline the weak corollary f(n)/log n → ∞ instead of card A ≤ 3·P(A)² + 2. | See decisions |
| S2 | STYLE: structure | 99–113, 374, 465–467, 530–535 | The road map does not show the architecture: the two budgets S_C ≤ rT and nT ≤ 3rS_C, Proposition 8 as the abstract core, the twist identity and the squared-distance picture are buried or come after the proofs. | See decisions |
| S3 | STYLE: structure | 102 | One sentence of about 110–120 words introduces Q, M_p, mixed classes, the colouring and S_C ≤ rT before any is defined. | See decisions |
| S4 | STYLE: structure | 166–235, 257–259, 419, 424–425 | No single example runs through the objects; (1, 8, 2) appears twice but M_3, colours, R and C are never shown together. | See decisions |
| S5 | STYLE: structure | 312–318, 372 | Counterexamples point forward to results not yet stated (Proposition 8, nT ≤ 3rS_C of §8). | See decisions |
| S6 | STYLE: structure | 146–155, 478, 512–515, 572, 582, 590, 612 | Remarks interrupt proofs (148 sits between the first and second lines of the proof of 1(a)), a 40-word Lean parenthesis sits inside the Prop 10 statement, and a remark follows ∎ at 612. | See decisions |
| S7 | STYLE: structure | 11–23, 25, 515, 540, 586–592, 660–687 | Material repeats: the √ bound four times, the three uses of R &lt; C twice, Proposition 10 restates the main theorem, and 660–687 restate §§9–10. | See decisions |
| S8 | STYLE: structure | 29–90, 627–656, 689–702 | "What was known" comes last and the concordance and notation table sit in the body. | See decisions |
| S9 | STYLE: structure | 245, 354–404, 448–495 | C, S_C and T are never given an arithmetic meaning. | See decisions |
| S10 | STYLE: structure | 330–341, 374–401, 405–446, 594–609 | Optional additions and reorderings were suggested: a Frullani-integral proof of Prop 4(b), the pairwise-obtuse Gram-vector picture for Prop 5, an interval-ordering view of the matching, showing 1^⊤Q1 = Σμ_p − 2S_C before the sign lemma, centroid argument before Hall, a "limits of the method" section, and Prop 10 proved in the Lean's order. | See decisions |
| S11 | STYLE: structure | 273 | The "Differences" step is one 60-word sentence where "Sums" gets a display. | See decisions |
| S12 | STYLE: notation | 29–90 | A 60-row notation table precedes any mathematics, with many single-use symbols (L, n_0, θ, ν, γ, X, Y, Z, Γ_i, h_i, D_i). | See decisions |
| S13 | STYLE: notation | 22, 102, 108, 110, 134, 142, 206 | Terms are used before definition: conditionally negative definite (defined 299), B (239), matching (407), Q (374, 390), orbit (170), self-negative (241), halving (363, 559), heights (never). | See decisions |
| S14 | STYLE: notation | 5, 27, 38, 63, 88, 561 | Near-identical symbols P(A), 𝒫(A), 𝒫 (and Lean's P); n is both card V and the argument of f; log₂ and log_2 both occur; Iverson brackets collide with citation brackets. | See decisions |
| S15 | STYLE: notation | 122, 172, 176–178, 239, 280, 295, 499, 619, 645–647 | The cut-off K is a Lean device that prose can drop; the shift from the text's p^k to Lean's p^(k+1) is unstated; blocks are (level, set) pairs that may repeat, which is not said. | See decisions |
| S16 | STYLE: notation | 614–625 | F1–F10 are numbered with bold labels and tags like "(Elementary.)", "(Calculus.)"; several (F1, F2, F8, F10) do not merit numbers. | See decisions |
| S17 | STYLE: residue | throughout | Pipeline tags fill the body: "(not formalised)" 30 times, "[read: …]" 16 times, "source N" about 82 times, an access column in the bibliography. | See decisions |
| S18 | STYLE: residue | 15, 23, 63, 662, 667, 669, 673–674 | Undefined house terms: "the archive", "No declaration of the archive uses the conclusion", "not a premise taken from the literature", "literature-style inputs", "five links", "route axiom check", "The trace stops at these Mathlib calls", "square brackets also enclose source keys". | See decisions |
| S19 | STYLE: residue | 8–19 | The theorem is framed the way the Lean states it ("the one hypothesis", "There is no other hypothesis", "the statement is not vacuous"). | See decisions |
| S20 | STYLE: residue | 627–656, 671 | Concordance gaps: no rows for F9 (source:319) and F10 (source:2294), none for source:141–218, no repository and commit at its head, and no note that 66 of 186 declarations are named. | See decisions |
| S21 | STYLE: residue | 235, 297, 405, 549, 586 | A blank line is missing before each of these headings. | See decisions |
| S22 | STYLE: AI prose | 128, 192, 204, 250, 307, 323, 361, 370, 410, 421, 454, 463, 530, 537, 555 | Formulaic "Why …" and "What … is for" headings. | See decisions |
| S23 | STYLE: AI prose | 133, 136, 255, 262, 310, 320, 363, 456, 557–559 | Repeated "Precedent:" openers and "The obvious plan/alternative/use" set-ups. | See decisions |
| S24 | STYLE: AI prose | 140, 154, 194, 207–208, 253, 292, 330–344, 348, 356, 427, 448, 532 | Cleft and evaluative phrasing: "is exactly what", "is what makes", "The price is", "This is harmless", "only help", "points the right way", "trivially", "This step is purely linear-algebraic", "spends the matching". | See decisions |
| S25 | STYLE: AI prose | 222–223, 234, 269, 273, 295, 404, 431, 437, 506–523, 585, 596–602 | Italic run-in labels (*Sums.*, *First inequality.*, *The function f.*) and repeated **Remarks.** blocks. | See decisions |
| S26 | STYLE: AI prose | 438 | "A greedy choice of partners is replaced by an appeal to Hall's theorem" refers to a greedy choice never described. | See decisions |
| S27 | STYLE: AI prose | 22, 25, 592, 685–687, 702 | Inventory and puffery phrasing: "The yardstick log n", "much stronger", "a tiny part", "The statement gives no explicit rate …", "far below those expectations". | See decisions |

## Revision decisions

### Revision log: Erdős #126 n^(1/2) exposition, version 1 to version 2

Date: 2026-11-27. Reviser: writer subagent of the mathematics project (Claude Fable).

Input: the pipeline's exposition.md (721 lines, identical to assembled-v15.md), edited in place.

Rulings followed: [archived source] Finding ids are those of CONSOLIDATED.md in the same folder; "v1:N" is a line of version 1.

Lean file used for checking: Erdos126_104usd_15h.lean (89,616 characters, 186 declarations). No Lean was compiled in this revision; no web source was opened.

### What changed in structure

- New front matter: title naming the bound, an "About this document" notice, abstract, "Scope and credits", an introduction (problem, Theorem 1, Theorem 2, Corollary 3, earlier work, conventions) and a one-page overview built on the two inequalities S_C ≤ r·T and n·T ≤ 3r·S_C.

- Sections 1 to 8 keep Propositions 1 to 8 with their numbers. Proposition 9 is now Theorem 1 and Proposition 10 (the main theorem) is Theorem 2, each stated once, in the Introduction; Sections 9 and 10 are their proofs.

- One running example, a = (1, 8, 2), runs through Sections 1 to 8.

- All counterexamples of version 1 are gathered in Section 11. Section 12 holds the comparisons with halving, unit equations and the larger sieve. Sections 13 to 15 are "Formal verification", "How this text was produced" and "Conclusion".

- The notation table (cut from 60 rows to 29) is Appendix A, the concordance is Appendix B, and the reference list is split into "read by the drafting process" and "added in revision, not consulted".

- Lean names and line numbers appear only in Appendix B. Non-Lean mathematical material is marked with † (convention stated once, in "Conventions"). The facts F1 to F10 are no longer numbered; each is stated where it is used.

### Changes to mathematical statements (flagged as the brief requires)

A script compared the statements of version 1 and version 2 after normalising whitespace and the two notation changes. Propositions 1, 2, 3, 5, 6, 7, 8, Theorem 1 (old Proposition 9) and Theorem 2 (old Proposition 10) are character-identical. The differences are:

1. Notation only: P(A) is now ω(A); the bracket [E] is now 1{E}; log_2 is log₂ (S14).

2. Proposition 4(a): "If &#124;ξ_i&#124; &lt; 1 for all i in V" now reads "If ξ_i is a real number in (−1, 1) for all i in V" (I14). Same content, domain made explicit.

3. Corollary 3 is new as a numbered item. Its content (n ≤ 3·f(n)² + 2, hence f(n) ≥ √((n − 2)/3) for n ≥ 2) was at v1:13, 25, 590, 600.

4. Statements added that version 1 did not have (none alters a proposition): the exponential baseline card A ≤ 2^{ω(A)} + 1 with its three-line proof (D4, in Lean); the upper bound f(n) ≤ π(2n − 1) (I18, †); C = L − B − D (I1); the closed forms for B, C, M_p(i,i), S_C, T (S9, †); the Frullani proof of 4(b) (S10, †); the Gram-vector picture (S10, †); 2S_C + (r + 1)·1^⊤Q1 ≤ 2rT (I13); the hypercube witness z and "for r ≥ 3" (D7); the two-vertex example with R = C (I3); the interval examples showing n ≤ 3r is false (I7); the example a = (1, 5), p = 2 (I15); the six-point matching matrix written out (it was a reviewer's control for v1:459).

5. One inequality in commentary sharpened on a reviewer's advice: v1:372 "S_C ≤ n·T ... 1 ≤ 3r" is now "2S_C ≤ n·T ... 2 ≤ 3r" (AA #14, VF #8).

6. Proof order: in Proposition 5 the mass identity Σμ_p = 2S_C + 1^⊤Q1 now comes before the sign-lemma step (S10). In Proposition 3 the "differences" step is a display (S11). In Proposition 4(d) the argument is unchanged. No other proof step was changed.

Computed in this revision and seen by no reviewer: every figure of the running example (colours, blocks, M_3, M_5, M_2 = 0, C, R, B, K = 4, Q, μ_p, 1^⊤Q1 = log 3, h_i, T ≈ 8.71, S_C ≈ 9.81 and the numerical checks of both inequalities), and Σ_p M_p(8,·) in Section 11.6. They were produced by a script built from the definitions of Sections 1 to 3; the values that reports already gave (s_3, the blocks of 3, M_3, C_3, R = log 3, C = log 5, B = log 2 at (8,2), z^⊤Cz = 2 log 3 − 12 log 5, the partner sets) agree. The same script reproduced RF's figures for {1, …, 5} (29.37, 24.28, 121.4, 88.1) and π(1999) = 303. A verifier should recheck the running example.

### Findings: DEFECT

Claimed mathematical falsehoods were confirmed before removal: D5 against the Croot–Elsholtz quotation in VF #15 and AA #16; D6 by the instance 2·2 = 1 + 3 in {1, 2, 3} and Lean lines 2181–2187 (diagonal treated by inequality only); D7 by VF #16 (zero-sum eigenvalues 0, 0, 8, 32, …), AA #10 (z^⊤Cz = (r − 2)·4^r) and a hand check for r = 2. None was declined.

| id | change |
|---|---|
| D1 | "Scope and credits" names GPT-6 Astra, the FrontierMath Erdős benchmark, Adamczewski–Bloom arXiv:2609.25050 (App. B.3, Thm 3), the announced human paper, Bloom's expositions on erdosproblems.com/126, the repository at commit 158bfe26, Epoch AI's announcement, the four routes (1/8 primary, 1/2, 1/5, 1/3), and the three-page AI exposition found by the standing check. Formal Conjectures is cited in Section 13. Repeated in the abstract and the conclusion. |
| D2 | Section 13 gives file, repository, commit, Lean 4.28.0, the Mathlib revision, the axiom output, the two rejected mutants, the SHA-256, and says the file is an alternate resolution and that the repository's Comparator run is on Solution.lean (the 1/8 proof). "without compiling it" survives only as a plain statement about the drafting process. |
| D3 | The "About this document" notice, Section 14 and Section 13 say how the prose was produced, that AI models reviewed and revised it, what the citation check consisted of, and that no human checked it; Louis P. Slothouber is named as initiator, per the adjudication. |
| D4 | New subsection "A warm-up: the exponential baseline" in Section 1 (a + b divides 2a; card A ≤ 2^{ω(A)} + 1), stated as proved in Lean and unused by the main theorem; concordance row with five declarations (lines 142, 153, 188, 202, 210). The "(not formalised)" tag is gone; the alternative derivation through R &lt; C is kept in Section 5 with †. |
| D5 | Section 12, "The larger sieve": the sieve sums logarithms of differences, with the displayed identity and the bound log N; the sum version is called an adaptation the proof does not make. |
| D6 | Section 3, proof of (c): "2a_i need not be a sum of two distinct elements, so its primes need not lie in 𝒫"; Section 4 repeats it correctly. |
| D7 | Section 11.3: hypotheses other than conditional negative definiteness hold for every r; that one fails for r ≥ 3, with the witness z_i = (−1)^{i[1]}, z^⊤Cz = (r − 2)·4^r; r = 1, 2 noted. |
| D8 | Added [Evertse84], [Gallagher71], [Schoenberg35], [ES03], [Hall35], [ESdT88] and cited them at the point of use; the Erdős–Surányi sentence now reads "is proved in the book of". The details could not be checked here: see "Unsupported". |

### Findings: IMPRECISION

| id | change |
|---|---|
| I1 | Section 4, "Subtracting the baseline": C = L − B − D with D = diag(log 2a_i − B(i,i)), both corrections positive semidefinite. |
| I2 | Sections 1 and 3 reworded: a self-negative class has no two sides; B counts the level whatever the colours; example 1 and 3 modulo 2. "Pairs which no colouring can split" removed. |
| I3 | Section 8 (remark after the proof) and Section 11.9: what is indispensable is S_C &gt; 0; two-vertex example with R = C. |
| I4 | After Proposition 3: the Lean lemmas carry the condition for i = j too; only i ≠ j is used. Statement unchanged. |
| I5 | Remarks after the proofs: 2(c) does not use positivity; 4(d) does not use distinctness (checked: Lean lines 1598 and 2162 have no such hypothesis). Statements unchanged. |
| I6 | Introduction and Section 13: Theorems 1 and 2 are Lean theorems; the inequality of Corollary 3 is their immediate consequence and a reviewer compiled the five-line deduction. The lemma itself is not reproduced (it is in the review folder, vf-lemma/lean/Final.lean). |
| I7 | Section 11.6: n ≤ 3r is false, with {1, …, 5} and {1, …, 1000}. |
| I8 | Section 7, "Squared distances": Schoenberg's theorem stated as a theorem, with −JCJ/2 and h_i/(2n²); the text says the proof avoids the embedding to stay close to the Lean. |
| I9 | The embedding is cited to [Schoenberg35] and [BJ16, p. 207]. Sra's Theorem 3.3 is no longer cited (Sra is kept for Lemma 3.4 only), so the misprint is not discussed. |
| I10 | The relation to the larger sieve is settled in one place (Section 12). "Heights" and "archimedean margin" are gone; the paragraph v1:543 is cut. |
| I11 | The remark on level-dependent signs (Section 1) is marked † and called a heuristic, not a proved statement. |
| I12 | Section 5: the binary-code remark is attributed to the non-negative matrices of Proposition 8 and says it uses R ≥ 0, which Proposition 5 does not assume; "non-negative quadratic form" replaces "positive semidefinite" in the proof of Proposition 5. |
| I13 | After the proof of Proposition 5: "dropped at two steps, r + 1 times in all", with the sharper inequality. |
| I14 | ξ_i in (−1, 1) in 4(a); "rank at most one"; "has quadratic form" in 4(c). |
| I15 | Section 1: example a_i = 1, a_j = 5, p = 2, k = 1. |
| I16 | After the proof of Proposition 7: the second reason is added. |
| I17 | [ESdT88] cited in "Earlier work" and in Section 4; the symmetry remark now rests on it. |
| I18 | Introduction: lower and upper bounds displayed together, √n called a lower bound; "Earlier work" restates Erdős's a = b convention at the point of comparison. Only VF's direct quotation of Erdős77 p. 36 is used; RF's different reading is not. |

### Findings: STYLE

| id | change |
|---|---|
| S1 | New title, abstract and introduction; the quadratic bound is Theorem 1 and the limit is Theorem 2. |
| S2 | "Overview of the argument" opens with the two inequalities, says where each comes from, and gives the twist identity and the squared-distance picture. |
| S3 | The 110-word sentence is gone; the overview replaces it. |
| S4 | Running example a = (1, 8, 2) in Sections 1 to 8. |
| S5 | Necessity examples gathered in Section 11, after Proposition 8, so none relies on a result not yet stated. The forward pointers left in Sections 1 to 8 only name the section where a construction is used or where its example sits. |
| S6 | Asides moved out of proofs (Sections 1, 7, 8, 9); the Lean parenthesis in old Proposition 10 is gone; the remark on n = 0, 1 precedes the proof. |
| S7 | The square-root bound is stated in Corollary 3 and derived once (Section 10); the three uses of R &lt; C appear once (Section 8); old lines 660–687 are compressed into Section 13. |
| S8 | "What was known" is "Earlier work" in the Introduction; concordance and notation are appendices. |
| S9 | Closed forms for B, C, M_p(i,i), S_C and T added in Section 3 (†, credited to a reviewer). |
| S10 | Adopted: Frullani remark, Gram-vector picture, mass identity before the sign lemma, a "Slack" subsection. Declined: see below. |
| S11 | "Differences" is a display. |
| S12 | Notation table cut to symbols used in more than one section; the rest defined at first use. |
| S13 | "Conditionally negative definite", "halving", "self-negative", "blocks", "laminar", Q and B are defined at or before first use (overview, Sections 1 to 3); "heights" removed. |
| S14 | ω(A) for the count; one form log₂; 1{E} for indicators; the convention for n is stated. 𝒫(A) and 𝒫 are kept as a pair. |
| S15 | Partly declined, see below. Adopted: blocks counted with their level (Sections 2 and 8), K described as a finiteness device, the k versus k + 1 indexing in Appendix B. |
| S16 | F1 to F10 removed as numbered facts; each is stated in a clause where used. |
| S17 | No "(not formalised)", "[read: …]" or "source N" remains; ordinary citations; no access column. |
| S18 | All listed house terms removed. |
| S19 | f is defined as a minimum in two sentences; the Lean form of the hypothesis is in Section 13. |
| S20 | Appendix B has the repository and commit at its head, a row for the baseline, the Mathlib call sites (319, 1329, 1450, 2294), and the count of named declarations. The count is now 87 of 186, not 66, because rows were added; all 87 name-and-line pairs were checked by script. |
| S21 | Every heading has a blank line before it (checked by script). |
| S22 | "Why …" and "What … is for" headings replaced by mathematical ones. |
| S23 | "Precedent:" and "The obvious …" openers removed. |
| S24 | The listed cleft and evaluative phrases removed. |
| S25 | Italic run-in labels and "Remarks." blocks removed; remarks folded in where used. |
| S26 | The "greedy choice" clause is cut. |
| S27 | Puffery removed; rates are given directly. |

### Declined, with reasons

- S15, dropping the cut-off K from the prose: declined. K is in the statement of Proposition 3 and in the definitions of M_p and B, and the brief requires every proposition to stay mathematically identical. The explanatory parts of S15 were adopted.

- S10, interval-ordering view of the matching: declined; it is a second proof of Proposition 6 with no source beyond a sketch in one report.

- S10, centroid argument before Hall (swap Sections 6 and 7): declined; the overview now gives the picture first, and the propositions stay in the Lean's order.

- S10, Proposition 10 in the Lean's order: no change; AA #11 and OV found the current order valid.

- I9, flagging the misprint in Sra (3.1): not done; the citation that needed it was removed instead.

- I6, including the five-line lemma in the text: not done; the text reports that a reviewer compiled it. CONSOLIDATED lists this under "Items that need Louis" (item 7) with no ruling.

Reviewer suggestions outside the finding ids that were not taken: a comparison with the exponent-1/8 route (no source for it beyond one sentence of the README as RF reports it; that sentence is quoted in Section 12); the $250 prize (item 8 for Louis, no ruling); references RF gave from memory or as optional (Schoenberg 1938, Berg–Christensen–Ressel, Bhatia 2006, Bhatia–Jain 2015, Rankin 1955); ET34 Theorem III.

### Unsupported or unverified claims

Left out because no listed source supports them:

- An address for error reports and the URL of the GitHub results repository where this is released. The casBound paper carries an email and a repository URL; none was given for this text, so none was written.

- "Pre-release" as a qualifier of GPT-6 Astra (only RF's report of the README).

- "The first improvement on the logarithmic bound since 1934" (RF's judgement; not checked).

- Whether Bloom's exposition on erdosproblems.com/126 covers this route. Nobody has read the page; the text says so.

- RF's reading of Erdős77 p. 36 ("no counterexample to (2 + o(1))·n/log n").

Included, but resting on reviewers' reports only and marked as such in the text:

- Bibliographic details of [Evertse84], [Gallagher71], [ES03], [ESdT88], [Schoenberg35] (title abbreviated as RA gave it) and [Hall35] (RF gave volume and pages from memory, no title). D8 asks that the from-memory details be checked; that was not possible here. The reference list says none of these was opened.

- The README statements in Sections 12 and 13 (Comparator runs; the primary proof's ingredients and its bound 1024(s + 1)^8, where the meaning of s is given as "presumably the number of primes").

- The quotations from the benchmark paper ("have not yet been properly 'digested'", "until a more traditional paper …") come from RF's report, not from the paper.

- The three-page AI exposition and Bloom's claim of 3 September 2026 come from the standing check, which worked from transcriptions.

- "AI models from Anthropic and from OpenAI" as the reviewers' provenance comes from the project's instruction file and the report file names, not from the review folder.

- The ESdT88 statement (card A = k, card B = 2, fewer than (1/8 + ε)(log k)² log log k primes) is as VF quotes FG26, p. 2; quantifiers on ε and k are not spelled out in the reports and are not spelled out in the text.

### Checks run in this revision

- Statement comparison v1 against v2 by script (result above).

- All 87 "declaration, line" pairs of Appendix B against the Lean file by script: 87 correct. Declaration count of the file: 186 (32 def, 27 lemma, 127 theorem).

- Residue scan: no "not formalised", "[read", "archive", "pipeline", "source:", em dash, or F-numbers; no Lean identifier or line number before Section 13.

- Every "Section N" cross-reference resolves; every citation key is defined and every defined key is cited.

- Running example and the figures listed above, by script.

### Fact-check pass, 27 November 2026

The unsupported list above records the state before this pass. FACTCHECK.md records 20 checks, with source locators and any remaining access limits.

- Confirmed all six bibliographic entries and retained them. Added the missing identifiers and pinpoints, and checked the quantifiers and scope of the two-set bound against the original paper.

- Confirmed the pre-release attribution. Kept the historical priority claim out and verified Erdős's report of no counterexample directly against his 1977 paper. Replaced the benchmark quotations with a paraphrase, removed the claim of a specific forthcoming paper and corrected what Appendix B.3 actually contains.

- Recorded the block on automated access to Bloom's exposition. Attributed the account of the separate AI write-up to the public transcription and catalogue and removed its exact posting date.

- Checked the README at 158bfe26 and the pinned Comparator configuration. Defined the exponent-1/8 count directly from the local Lean file. Added the supplied error-report contact and corrected the review-model attribution.

- Recomputed the running example independently. All values agree. A script compared the eight proposition statements, two theorem statements and Corollary 3 byte for byte with their pre-pass text. All 11 match.

### Final pass on version 2

The final pass addressed seven reviews of version 2. The credits now record the earlier three-page exposition, Bloom's statement about his planned exposition, and the separate square-root claim registered by JohnVictor36. The opening note states Louis P. Slothouber's decision to leave the human accounts unread as a condition of the automatic-exposition experiment.

Sections 11.3 and 11.6 correct two claims in the supplemental examples. Without conditional negative definiteness the prefix example attains the sharp bound n ≤ 2^r. A hypothetical common matching gives n·T ≤ 6·S_C and n ≤ 6r, and the revised examples illustrate the distinction. The pass also clarified the overview, the matching, the product/lcm formulas and the scope of formal verification.

A Python script compared the 11 statement blocks against the pre-edit version 2 file as raw bytes. All matched, and 11 one-byte mutations, one per statement, were detected. ROUND2.md records the review dispositions, source checks and verification details.

### Scope corrections

- Section 12: Added n ≥ 2 to the product and least common multiple discussion, so the row maxima, geometric means and 3r/n are defined.

- Section 15: Restricted the conclusion n ≤ 3r² to sets of at least two distinct positive integers; the singleton {1} has r = 0.

- Compared all 11 numbered proposition, theorem and corollary statement blocks byte for byte against the pre-edit file; all matched.

## Second review and decisions

### Final review pass on version 2

Reviewed on 27 November 2026. The review locators below refer to the pre-edit version 2 unless a section number is given. The edits are in exposition.md.

### Changes by review

- **Fable referee.** Stated Louis P. Slothouber’s decision to leave the human accounts unread as a deliberate condition of automatic exposition and directed interested readers to the human papers. Restored the benchmark quotation about a paper prepared by human experts. Named the earlier three-page AI exposition, quoted Bloom’s expectation of a simpler proof, and added the separate JohnVictor36 claim in two sentences, with the registration date, written proof, Lean sources, reported bound and priority assertion. Added the date of the Astra attempt and identified the transcription as third-party. Moved review bookkeeping out of the mathematics, linked the revision records, proved the closed forms, connected them to Euclidean distances, and clarified the alternate proof descriptions and numerical slack.

- **Fable verifier.** Corrected §11.6 to derive n·T ≤ 6·S_C and n ≤ 6r from a hypothetical common matching. Added the n = 9 calculation, the asymptotic interval argument and the verifier’s two-vertex counterexample with weights 1 and 0.9. Removed the blanket claim about Lean names, described four Mathlib inputs without implying an exhaustive count, fixed the title and removed the J, D and L collisions. The prose now uses P for centring, Δ for the diagonal correction, and β for the arbitrary real threshold. Removed the unreconciled review tallies from the exposition.

- **Astra referee and adversarial Astra.** Both identified the §11.6 issue and a second one in §11.3. The prefix system attains the sharp exponential bound n ≤ 2^r when conditional negative definiteness is dropped. The text now shows why the signs still give that bound. Retained the arithmetic examples against the smaller constants, specified the title’s domain and the larger sieve’s interval convention, qualified the sign lemma and the cross-prime claims, and removed the failed coefficient-2 proof-script anecdote. Stated the finite Hall hypothesis immediately below Proposition 6. Clarified which arithmetic parameters can depend on the sizes of the integers.

- **Sol and Terra cold reads and Sol prose audit.** Simplified the abstract and identified the two uses of C in the overview. Named the baseline and explained why the two corrections are subtracted. Brought a two-residue example forward, showed the self-negative, same-colour and cross-colour contributions in the running example, and moved the two-copy example ahead of Hall’s theorem. Explained Z and uncovered indices, kept the centroid calculation beside the trace estimate, and moved the detailed product/lcm calculations after the proof. Added descriptive example headings, set the running matrices and selected sums in display math, consolidated the references, and cut repeated previews and disclosure.

### Source checks

- Appendix B of the benchmark paper contains the exact wording about a paper “prepared by human experts”. Appendix B.3 gives the square-root order with an unspecified constant. Adamczewski and Bloom

- The transcribed 3 September note contains Bloom’s statement about his own exposition and his words “convinced the proof can be made simpler”. The catalogue confirms the title and length of the earlier AI exposition. The original problem page and PDF could not be retrieved through the web tool. Bloom note transcription · Short exposition catalogue

- The separate claim’s transcription records registration on 4 September, a written draft and Lean sources, and the claimant’s assertion of priority. It distinguishes the claim summary from the Lean README’s reported bound &#124;A&#124; ≤ 13r² for &#124;A&#124; &gt; 2. The exposition reports the latter and leaves priority undetermined. JohnVictor36 transcription

- The pinned README dates the square-root attempt to 2 September and describes the four routes. Pinned README

### Verification

Before editing, a Python script read the original file as bytes and captured each complete blockquote beginning with a numbered Proposition, Theorem or Corollary, including its continuation lines and line endings. It found 11 distinct blocks. The original file SHA-256 was d28dad036197ac26b06f92b7604674c7b35850ee768328f35cb2684e55d11965.

After editing, the script extracted the same 11 blocks and compared each directly with its captured bytes. Propositions 1–8, Theorems 1–2 and Corollary 3 all matched. The SHA-256 of the concatenated blocks in label order was 006d28bdeba74188b8fa9394ba01d3dd96ee4dbf050956c64849136ff5b19367 before and after. The script inserted a single space into each statement in memory, one at a time. Each of the 11 negative controls flagged exactly the mutated statement.

A separate Python check recomputed the row products, row least common multiples, prime counts and logarithmic totals for the intervals in §11.6 and the five reported ratios in §12. It reproduced 843.900319 and 775.575303 for n·T and 6·S_C at n = 9 and verified the two-vertex comparison using exact rational arithmetic. Section 13 reports the reviewers’ Lean checks. This pass checked the prose and statement bytes.

### Suggestions left out

Each line records the reason for leaving a suggestion out. Requests that the reviews repeated are grouped on the same line.

- **Fable referee §§2.1, 2.4 and 6; Sol audit L28** — Reading and comparing the human accounts, or describing access failure as the reason they were skipped, would change Louis’s stated method. The short AI PDF was also unavailable through the web tool.

- **Fable referee §2.2** — The abstract omits the rival claim and the credits omit technical comparisons with its outline. The requested two-sentence credit is in the credits section, and the separate proof was left unexamined.

- **Fable referee §2.5** — The wiki is identified as third-party. Its apparent automatic compilation was omitted because the authorship of the individual entries was not established.

- **Fable referee §2.7(2), comment 6; Astra referee §2** — The exact versions of the question in the 1995 Octogon and the two 1997 papers could not be verified from primary text. The exposition cites Appendix B.3 for the formulation it uses.

- **Fable referee §2.7(3), comment 16** — The additional Bhatia, Bhatia–Jain and Berg–Christensen–Ressel references were left out. The existing citations and two derivations cover the precise kernel used here.

- **Fable referee §2.7(4)** — The multiplicative analogue ab + 1 would require a separate comparison beyond the requested revision.

- **Fable referee §2.7(5); Astra referee §2** — The proposed primary dense-set bibliography was left for a literature pass. The existing cited survey supports the brief distinction between the statistics.

- **Fable referee §2.7(6)** — The graph variant would open a separate problem. The exposition deals with every distinct pair.

- **Fable referee §2.7(7)** — General Lean, Mathlib and Comparator bibliography entries were omitted. Section 13 and Appendix B supply the versions, configuration and call sites relevant here.

- **Fable referee §2.7(8)** — The Sra entry retains the cited arXiv version so the checked pinpoint still identifies the intended text.

- **Fable referee §3.2, L948** — The extra qualifications on the S-unit equation were optional. Section 12 already excludes the two anchors and displays the fixed difference.

- **Fable referee §4, scope placement** — The shortened credits remain before the Introduction and after the bound in the abstract, where readers can find the provenance at first use.

- **Fable referee §4, notation** — Complete vocabulary normalisation of colour and sign language would touch the protected statements and is unnecessary for following the proof.

- **Fable referee §4, abstract** — The extremal reformulation in terms of n(k), its prime-number-theorem lower bound and the open little-o variant were left out to keep the opening on the problem it proves.

- **Fable referee comment 9** — The equivalence of the 1934 and 1977 growth guesses was left unstated because those passages use different diagonal conventions.

- **Fable referee comment 13** — Removing positivity from Proposition 2(c) would change a protected statement. The observation about the proof remains in the prose.

- **Fable referee comment 17** — The n ≥ 3 strengthening was left in the proof’s case analysis. The published corollary remains as given.

- **Fable referee comment 20; adversarial Astra finding 25** — The Brady and ST86 pinpoint checks remained incomplete. They are outside the two mathematical repairs and carry no part of the proof.

- **Fable referee comment 31; Astra referee comment 10; Sol audit L1141–1142** — The bibliography now has one ordered list. Citation keys were retained and detailed provenance stays in the linked verification and fact-check records.

- **Fable referee §6; Astra referee §6** — Human review, venue selection, circulation and a journal rewrite are separate from this final pass on the automatic exposition.

- **Fable verifier finding 1** — The explicit n = 240433 example was left out. The verifier’s proposed asymptotic interval argument already covers every fixed linear coefficient.

- **Astra referee §2** — An Eulerian-norm digression was omitted. The Füredi–Gyarmati citation remains a locator for the sharper exponential threshold.

- **Astra referee §4** — The exponential warm-up stays in §1, where the colour separation proposition supplies its proof.

- **Astra referee §4; Terra cold read fix 5** — The remaining stress tests and trace examples stay near the relevant claims or in §11 so the existing cross-references still work.

- **Astra referee §4; Fable referee §4** — The main running-example matrices and selected sums were typeset. A global LaTeX conversion would alter protected statements and extend the revision into unaffected displays.

- **Astra referee comment 3** — The Grünwald–Lázár qualitative theorem and its use of Pólya’s gap theorem were optional historical detail.

- **Astra referee comment 5; adversarial Astra finding 6** — Adding finite V inside Proposition 6 would change protected bytes. The adjacent prose now states the assumption explicitly.

- **Astra referee and adversarial Astra §11.6** — Their weights 2 and 3 give the same control as Fable’s weights 0.9 and 1. The exposition uses the verifier’s numbers.

- **Adversarial Astra finding 1** — The extra log 15 versus log 5 running-example comparison was omitted because the two-vertex example tests the full implication directly.

- **Sol cold read fix 2** — A separate worked example with nonzero diagonal correction was omitted. Section 4 already explains its value and sign.

- **Sol cold read fix 4** — Frullani’s integral remains alongside the log-sum argument. The numbered proof keeps the series method used in Lean.

- **Sol cold read notation notes** — The cut-off K remains defined locally and bounded where the exact identities require it.

- **Terra cold read setup and fix 2** — The residue example uses a small matrix and prose. No separate diagram was needed to show the two residue sides.

- **Terra cold read diagonal-correction note** — The overview now states the subtraction and the signs. The explicit quadratic-form calculation remains in Proposition 4’s proof.

- **Sol audit L1** — The short proposed title would leave out the domain. The adopted title keeps the quantitative bound and domain while moving generation details to the opening note.

- **Sol audit L192–199, L276 and L386–443** — The heuristic and technical cut-off reminders stay where they qualify the argument.

- **Sol audit L333, L337, L548 and L563** — The standalone observations on hypotheses and linear algebra remain where they help check the scope of the numbered statements.

- **Sol audit L367, L472 and L555** — A few repeated labels about summing over primes remain so each worked computation identifies the failure it illustrates.

- **Sol audit L418, L420 and L425** — The residue-case labels remain in the detailed proof, where they separate the sum and difference bookkeeping.

- **Sol audit L571–587** — The existing mass-identity and Gram-representation prose remains in §5. The shared clarity issues were addressed in the overview and the finished conclusion.

- **Sol audit L729 and L734–735** — The local explanation of the factor 3 and the reason for using C remain by the inequalities they justify.

- **Sol audit L829** — The short setup in §10 remains because it identifies the extremal property and the small-n cases before the limit argument.

- **Sol audit L950 and L952** — The comparison of halving, unit equations and the larger sieve retains its original accounting where the wording was raised by the audit alone.

- **Sol audit L1017** — The suggestion to keep both failed compilations was superseded by the referees’ mathematical objection. The explicit {0, 1} example settles the additive change.

- **Sol audit L1114 and L1117** — The untouched Lean concordance retains its notation introduction and wording.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 10 | Bloom's informal exposition — The benchmark paper points readers to Bloom's informal expositions on the problem pages. Automated retrieval of problem 126 was blocked. — Benchmark paper, introductory paragraphs of Appendix B. Erdős problem 126, problem page, fetch blocked. — Said plainly that we have not read Bloom's exposition. Left its route unspecified. |
| 22 | Three-page AI write-up and 3 September note — The wiki transcribes the proof-claim note and catalogues a three-page AI-generated PDF for the square-root route. The note's date is recorded. The PDF's exact posting date and the original note could not be verified directly. — Proof-claim transcription, "Submission note." PDF catalogue entry, "Source account" and "Canonical source." — Attributed the information to the transcription and catalogue. Dropped the PDF's exact posting date. |
| 23 | Reviewers' provenance — The reviews were produced by Anthropic's Claude models and OpenAI's GPT-6.2 models via Codex. — Provenance supplied in the task. Revision log, "Unsupported or unverified claims," records the earlier attribution. — Named the models and Codex in §14. |
