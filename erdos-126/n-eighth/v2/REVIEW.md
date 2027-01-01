# Erdős 126 · eighth-root bound · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 67 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 24, 27, 317–324, 786, 836–853, 865–899 | The manuscript omits the proof's origin, the pinned archive and benchmark citations, and the source of the problem statement. | See decisions |
| D02 | DEFECT | 324, 852–853, 867–868, 898–899 | The manuscript leaves the exposition's production, responsibility, and verification scope undocumented. | See decisions |
| D03 | DEFECT | 624, 626, 861 | The manuscript recovers the positive-integer bound of two to the power of the support size without crediting Erdős and Surányi. | See decisions |
| D04 | DEFECT | 236, 238–239, 269, 343, 586, 862, 870–896 | Several named results used for historical or mathematical context lack direct bibliographic entries. | See decisions |
| D05 | DEFECT | 863 | The interval example is credited only through the later Erdős paper, omitting its appearance in the original Erdős–Turán paper. | See decisions |
| D06 | DEFECT | 862 | The history of the two-set problem starts with the 1986 result and omits the earlier two-set formulation. | See decisions |
| D07 | DEFECT | 255–262 | The valuation classes of the summands are said to represent the entire valuation of their sum. | See decisions |
| D08 | DEFECT | 209–216 | The agreement proof presents the depth cutoff as an independent cause of strictness in the constructed kernel. | See decisions |
| D09 | DEFECT | 266, 505–514 | The exposition says the quasi-triangle inequality requires zero diagonal. | See decisions |
| D10 | DEFECT | 289 | The text calls a valid logarithmic identity nonconvergent when the second argument exceeds the first. | See decisions |
| D11 | DEFECT | 395 | Positive semidefiniteness of the signed kernel is attributed to Proposition 2. | See decisions |
| D12 | DEFECT | 417–419 | The example offered to show why exceptional vertices are necessary leaves open whether forbidden pairs alone could suffice. | See decisions |
| D13 | DEFECT | 529, 538–546 | The text attributes nonnegativity of the sum of Gram entries to rank. | See decisions |
| D14 | DEFECT | 585 | Proposition 7 sends the reader to itself for a point made immediately above. | See decisions |
| D15 | DEFECT | 634, 782 | The trace estimate is cited as the statement of Alon's two-sided rank lemmas. | See decisions |
| D16 | DEFECT | 343, 586, 884 | The bibliography gives 2016 as the publication year of Bhatia and Jain's *Mean matrices and conditional negativity*. | See decisions |
| I01 | IMPRECISION | 7–14, 26–29, 834–850 | Describing the formal premise as an undischarged assumption suggests an open mathematical dependency. | See decisions |
| I02 | IMPRECISION | 17–19, 746 | The claimed simplification of the limit passage does not explain a role for the particular exponent or constant. | See decisions |
| I03 | IMPRECISION | 28 | The quotient convention omits the most direct Lean reference for the real coercions. | See decisions |
| I04 | IMPRECISION | 158–163 | The two-point adjacency example does not specify the depth of its displayed matrix. | See decisions |
| I05 | IMPRECISION | 160–164 | The matrix discussion blurs ordinary Gram squares, laminar indicator squares, and loopless clique adjacency. | See decisions |
| I06 | IMPRECISION | 198–203 | The wording of the opposite-colour biconditional can make the valuation tag sound dispensable. | See decisions |
| I07 | IMPRECISION | 207–210 | The agreement proof leaves the equal-colour, unequal-valuation case implicit. | See decisions |
| I08 | IMPRECISION | 232–233, 341 | The role of the archimedean comparison and the scope of scaling invariance are easy to overread. | See decisions |
| I09 | IMPRECISION | 235–236 | The formalization note omits that Lean already contains the normalized two-shift identity. | See decisions |
| I10 | IMPRECISION | 236–237 | The two-shift comparison can sound like an obstruction for an arbitrary fixed number of shifts. | See decisions |
| I11 | IMPRECISION | 238–240 | The size-dependent sieve comparison leaves unclear whether normalization could permit a sieve argument. | See decisions |
| I12 | IMPRECISION | 248 | The explanation that omitted difference primes “only help” leaves the inequality for the partial sum implicit. | See decisions |
| I13 | IMPRECISION | 258–262 | The diagonal-growth example moves between the hypothetical valuation-class kernel and the actual opposition construction without naming the change. | See decisions |
| I14 | IMPRECISION | 119–121, 320–322 | The comparison with the sibling theorem leaves the removal of vacuously two-coloured empty supports implicit. | See decisions |
| I15 | IMPRECISION | 333–337 | The comparison of pruning budgets cancels the global scale without stating that it is positive. | See decisions |
| I16 | IMPRECISION | 344 | The comparison with the sieve leaves the sign convention for the product of differences implicit. | See decisions |
| I17 | IMPRECISION | 375–382 | The row-sum discussion needs to say which bound the row sums fail to provide. | See decisions |
| I18 | IMPRECISION | 395–398 | The argument invokes the looser non-acute bound for a strictly obtuse family and omits the one-line proof of the rank observation. | See decisions |
| I19 | IMPRECISION | 407–409, 415 | The explanation of removing the baseline can be read as an estimate on all pairs. | See decisions |
| I20 | IMPRECISION | 429–438 | The pruning proof invokes a largest small node before handling the case where there are none through the point. | See decisions |
| I21 | IMPRECISION | 407, 425–461 | The pruning statement does not explain why it assumes the stronger lower bound on the integer threshold. | See decisions |
| I22 | IMPRECISION | 468–478, 575–600 | “Small cluster” can be read as a bound on cardinality and the role of its opposition diameter arrives late. | See decisions |
| I23 | IMPRECISION | 527–529 | “Pairwise products” leaves unclear which quantity the geometric step bounds. | See decisions |
| I24 | IMPRECISION | 571, 579–584, 657–661 | The explanation of Proposition 7 calls its attained positive opposition value a maximum. | See decisions |
| I25 | IMPRECISION | 644, 650, 669–676, 691–695, 828–832 | The counting summary blurs deleted points, forbidden partners per point, and the size of a set with no forbidden pair. | See decisions |
| I26 | IMPRECISION | 644, 860, 863 | The paraphrases of Erdős's later suggestion give different impressions of its precision. | See decisions |
| I27 | IMPRECISION | 700–701 | The optional pruning thresholds are given approximately even though the proof uses an integer threshold and explicit branch conditions. | See decisions |
| I28 | IMPRECISION | 712–713 | “Gives order” can be read as a two-sided asymptotic for the extremal function. | See decisions |
| I29 | IMPRECISION | 742 | The list of zero values omits the first case that illustrates the role of zero. | See decisions |
| I30 | IMPRECISION | 57, 120–123, 486–488, 765 | R8 uses an unsigned-kernel symbol that also denotes the total, although its ultrametric inequality holds for a single family. | See decisions |
| I31 | IMPRECISION | 41, 751, 778–779 | The ordinary valuation and logarithm facts do not give a positive domain for their integer argument. | See decisions |
| I32 | IMPRECISION | 803–805, 846–868 | The wording about the upstream formalization can suggest literal identity between the benchmark declaration and the upstream question. | See decisions |
| S01 | STYLE | 1, 5–29, 619–626, 826–832, 855–863 | **Structure and road map.** The title suggests individual sums and the opening lacks a mathematical introduction or abstract. | See decisions |
| S02 | STYLE | 102–112, 310–311, 333–337, 399–402, 624–625, 628–650, 826–832 | The proof outline comes before the reader has a reason to care about flattening the kernels. | See decisions |
| S03 | STYLE | 131–149, 156–180, 222–228 | The exposition gives no worked example tracing labels, retained nodes, their weights, and both kernels. | See decisions |
| S04 | STYLE | 177, 283–315, 348–359, 453–461, 505–515, 548, 575–600 | Several useful local motivations appear only after the definitions or calculations they explain. | See decisions |
| S05 | STYLE | 232–240, 253–269, 343–344, 403, 586, 634, 670, 782, 855–863 | Literature tours interrupt the proof and mix direct mathematical precedents with loose analogies. | See decisions |
| S06 | STYLE | 17, 27, 112, 617, 644, 648–650, 691–701, 712, 721, 832 | The sharper bound and the counting plan recur often enough to obscure where the estimate is actually proved. | See decisions |
| S07 | STYLE | 24–27, 317–324, 399–402, 644, 840–851, 865–868 | **Superseded-route framing.** Readers learn about the shorter square-root route mid-proof and are given little reason to keep reading the eighth-power one. | See decisions |
| S08 | STYLE | 33–99, 116–133, 169–170, 320, 330–337, 402–425, 468, 610, 675–676 | **Notation.** The front-loaded glossary names many ideas before the text defines or uses them. | See decisions |
| S09 | STYLE | 41, 81, 490, 621–624, 746 | Several reused symbols and log conventions make local arguments harder to scan. | See decisions |
| S10 | STYLE | 626, 861, 879, 885 | Date-bearing citation keys mix manuscript, preprint, and journal conventions. | See decisions |
| S11 | STYLE | 10–14, 24–29, 789–797, 834–853, 865–868, 898–899 | **Pipeline residue.** Repeated archive-oriented sections read like a lemma-audit template surrounding a complete theorem. | See decisions |
| S12 | STYLE | Throughout, especially 27, 784–822 | Inline Lean line references interrupt the mathematical prose. | See decisions |
| S13 | STYLE | Throughout, especially 17, 136–216, 438, 465, 560–565, 617, 663, 695–701, 742–747, 832, 863 | Repeated “not formalized” tags obscure the distinction between substantial additions and routine observations. | See decisions |
| S14 | STYLE | 749–782 | The routine-facts section interrupts the narrative and includes unused cross-reference labels and a literature note presented as a fact. | See decisions |
| S15 | STYLE | 10–29, 102, 104, 131–143, 179–180, 187–193, 230, 248–256 | **AI-sounding prose.** Opening labels, evaluative padding, and staged explanations repeat information already present in the mathematics. | See decisions |
| S16 | STYLE | 136, 158, 235, 255, 289, 396, 452, 581, 621, 630 | Repeated “obvious” or “naive” alternatives give unrelated arguments the same rhetorical setup. | See decisions |
| S17 | STYLE | 149–213, 288–306, 348–382, 411–421, 475–500, 525–565, 575–599, 652–690, 749–782 | Bold micro-labels, generic headings, and repeated proof-step titles make the prose feel templated. | See decisions |
| S18 | STYLE | 239, 27, 624, 634, 670, 782, 791–797 | Long sentences with stacked clauses, citations, and parentheticals slow down otherwise short arguments. | See decisions |
| S19 | STYLE | 335–336, 350–352, 376–379, 389, 399–414, 421, 447–453, 475–500, 548, 560–565, 590–599, 623, 635–642, 650–669, 699–701, 712–747, 813 | The prose often narrates the next calculation or repeats it in a stock heuristic or recap. | See decisions |

## Revision decisions

### Revision log: Erdős #126, n^(1/8) exposition, version 1 to version 2

Date: 2026-11-27. Reviser: Claude Fable 5.2 (session of agent mathematics).

File revised in place: [archived source]

Inputs: ADJUDICATION.md, CONSOLIDATED.md and the seven reports in [archived source] the Lean file Erdos126_132usd_25h.lean (3058 lines); [archived source] for credits.

### 1. Mathematical statements

The main theorem and Propositions 1 to 9 are unchanged. Checked by script: every blockquote line of version 1 (the theorem and the nine propositions) occurs verbatim in version 2, and version 2 has no other blockquote except the "About this document" notice. Proposition numbers are unchanged. Facts R1 to R18 keep their labels; R19 (a literature note) moved to Sections 9 and 14.4.

Every Lean line reference in version 2 is one that version 1 already had, except res:133 and res:140, which come from verifier-fable finding 16 and were checked against the Lean file. Two version 1 references are now inside ranges (res:92 in 90 to 96, res:3035 in 3033 to 3036).

Changes to side claims, numbers and examples (none inside a proposition):

| Where (v2) | Change | Source |
|---|---|---|
| §5.3 | v1 said the sets {i : p^ℓ divides a_i} represent all of v_p(a+b). Replaced by the three-layer splitting; they give only min(v_p a, v_p b). | D07 |
| §4.5 | v1 listed the cutoff H_p as a second cause of loss in part 2. Now: every class beyond H_p has one colour, so the cutoff loses nothing. | D08 |
| §8 | v1 said the quasi-triangle inequality requires zero diagonal. Now: stated with zero diagonal as in Lean cnd_triangle, with the remark that a non-negative diagonal also suffices. | D09 |
| §5.4 | "neither symmetric nor convergent" replaced by: the Taylor series in the ratio diverges when the ratio exceeds 1. Added one clause on absolute convergence of the ρ-series for a finite set. | D10; adversarial-astra item 4 |
| §13.8 | New example for the necessity of Z: one node I∖{x}, t ≥ 3, N ≥ 2t+2. | D12 |
| §11.3 | Optional thresholds made exact: integer t ≥ 32s⁴+16s³ (v1: "about 48s⁴"); t = ⌊N/(10s²)⌋ for s ≥ 1, N ≥ 640s⁶, conclusion N &lt; 640s⁶ (v1: "either N &lt; 640s⁶ or N ≤ 8s"). | I27; adversarial-astra item 11 |
| §11.3 | Intermediate step 320(s+1)⁶+4(s+1) ≤ 324(s+1)⁶ shown. | referee-astra §3 |
| §12 | f(2) = 0 added. | I29 |
| §2.2 | New numbers: 1024(s+1)⁸ &lt; 2^s from s = 57, 324(s+1)⁶ from s = 41, 3s²+2 from s = 8. Recomputed by script for this revision. | referee-fable 2(c); CONSOLIDATED |
| §2.3 | "at most s+1 pairwise obtuse vectors in R^s" (constant-weight picture). | referee-fable §1 |
| §4.4, §5.5 | New worked examples: A = {1,3,5} with S = {2,3}; 1, 8, 28 at p = 3. Computed by script for this revision (nodes, weights, colours, O, R, κ, V). | S03; referee-fable 4(h); referee-astra §4 |
| §13.3 | Example 1 and p^k − 1 for a fixed cutoff. | adversarial-astra item 2 |
| §13.7 | One-sentence Perron–Frobenius proof of rank ≥ N−1; example of a V_p of rank N/2 (disjoint two-point nodes). | I18; verifier-fable finding 22 |
| §13.9 | New example (weights 9, 1, 1 on three points) showing the quasi-triangle inequality fails without conditional negativity. Rechecked by hand. | adversarial-astra item 26 |
| App. A, R8 | Restricted to a single family; counterexample for sums of families added. | I30; adversarial-astra item 14 |
| App. A, R15, R16 | m ≥ 1 specified. | I31 |
| Removed | v1 remarks: "the order of the three steps in part 3 is a matter of choice"; "qualitative finiteness theorems for S-unit equations give no growth rate"; the comparisons with FP15, BR06, HV06, HV09 and GRS. | S05, S19 |

### 2. DEFECTs that claim a mathematical falsehood: confirmation

| ID | Confirmed? | Evidence |
|---|---|---|
| D07 | yes | adversarial-astra item 13 (p=3, a=1, b=8: no class, v_3(9)=2); referee-astra §3 (p=3, 1 and 2). Shared depths of {i : p^ℓ divides a_i} count min(v_p a, v_p b). Lean opposition_eq (res:2664) uses the base-plus-excess identity, not this. |
| D08 | yes | adversarial-astra item 16; referee-astra §3. A two-coloured class at depth ℓ &gt; H_p would contain an opposite pair with λ_p ≥ ℓ &gt; H_p (label criterion, Lean res:2582 and following). |
| D09 | yes | Expansion of the three-point test gives K(i,j) ≤ 2K(i,h)+2K(j,h) − (K(i,i)+K(j,j)+4K(h,h))/2 (adversarial-astra item 16, coldread-sol). Lean cnd_triangle (res:1010–1035) takes zero diagonal as a hypothesis; it is sufficient, not necessary. |
| D10 | yes | The identity log(a+b) = log a + log(1+b/a) holds for all positive a, b; only the Taylor series in b/a diverges for b &gt; a (adversarial-astra item 16). |
| D11 | yes | Lean totalSigned_psd (res:1060–1064) is fact R5; the declarations of Proposition 2 (res:2832–2888) do not state positive semidefiniteness (verifier-fable finding 17). |
| D12 | yes | adversarial-astra item 17 and referee-astra comment 5; the witness was rechecked. |
| D13 | yes | The entry sum is Σ_p β_p(Σ_i σ_p(i))², a squared norm in any dimension (Lean res:1604); the dimension enters at res:1670 (adversarial-astra item 18, referee-astra comment 6). |

No DEFECT was declined.

### 3. Findings

| ID | Change in version 2 |
|---|---|
| D01 | New §1 "Scope and credits": GPT-6 Astra, FrontierMath Erdős (AB26, arXiv:2609.25050), Epoch AI announcement, repository and commit, Formal Conjectures source, Lean 4.28.0. References AB26, Epoch26, Repo, EP126, FC126 added. |
| D02 | "About this document" notice, §1 (three kinds of check: Comparator per the repository, Lean replays by reviewers, none for this text) and Appendix C (process, review, version 2). Byline per ADJUDICATION: Louis P. Slothouber as initiator, no human check. Citation-check scope: see section 5 below. |
| D03 | Erdős–Surányi (ES03) credited in §2.1, §2.3 and the Observation of §5.5; the kernel argument is presented as a short proof of their bound. |
| D04 | Primary references added: Ev84, Ga71, Sch38, BL93 (BL93 details unchecked; see section 5). |
| D05 | Interval example now cites ET34 §4 (§2.1). |
| D06 | Two-set problem credited to ET34 Theorem III; GST86 kept for the estimate (§2.1). |
| D07 | §5.3 three-layer splitting; hypothetical kernels moved to §13.4. |
| D08 | §4.5, paragraph after the proof. |
| D09 | §8, quasi-triangle step. |
| D10 | §5.4. |
| D11 | §7 opening: R5 for positive semidefiniteness, Proposition 2 for the sign. |
| D12 | §13.8, "The exceptional points". |
| D13 | §9, paragraph before the proof. |
| D14 | Sentence and self-reference deleted (§10). |
| D15 | §14.4: the trace estimate is in the proofs of Alon09 Lemma 2.2 and Alon03 Lemma 9.1; their statements do not apply. DGS77 Example 4.5 kept for the bound. |
| D16 | Year 2015; key BJ15. |
| I01 | f defined once as a minimum (§2.1); one paragraph after the theorem (§2.2); R2. The sections on the "hypothesis" are gone. |
| I02 | §2.2: the constants belong to the rounding in the Lean count; the +1 is the removal of 0. |
| I03 | real_division_exact (res:140) in Table B.1. |
| I04 | §13.2: depth ℓ = 1 stated. |
| I05 | §13.2: obstruction is the ultrametric inequality for laminar kernels; oriented block is the all-ones matrix with its diagonal. |
| I06 | §4.5: both conditions in one display. |
| I07 | §4.5 part 2: equal colours, unequal valuations treated. |
| I08 | §5.5: the two properties named; scaling leaves the ratio and κ unchanged and shifts log(a+b) by a constant. |
| I09 | §14.2 and Appendix B: two_unit_equation (res:133) named as present and unused. |
| I10 | §14.2: EST88 examples with sizes 2 and k; "two shifts alone cannot force a power of k". |
| I11 | §14.2: only the estimate that keeps log X is excluded; a normalised sieve is not ruled out. |
| I12 | §5.2: the partial sum over S is at most log abs(a_i − a_j). |
| I13 | §13.4: the two hypothetical variants are named separately from the actual construction. |
| I14 | §14.1: empty nodes discarded before the sibling theorem is applied. |
| I15 | §13.5: L &gt; 0 stated. |
| I16 | §14.2: absolute differences. |
| I17 | §6: says which bound the row sums fail to give. No example added (see section 4). |
| I18 | §7 and §13.7: rank-plus-one bound for obtuse vectors, with the Perron–Frobenius argument. |
| I19 | §7: the 2M/t bound is attached to the pairs the statement allows; the diagonal is excluded explicitly. |
| I20 | §7 proof: empty case of Γ(i) first. |
| I21 | §7: t ≥ 2 is the Lean hypothesis; the proof uses t ≥ 1. |
| I22 | "Small cluster" dropped; §8 is "A diameter bound" with a preview of how it bounds B from below. |
| I23 | "off-diagonal inner products" (§9). |
| I24 | §10: L is the value at one pair; the maximum enters in §11.2. |
| I25 | §11.2: forbidden-pair graph, at most st neighbours, independent sets, maximal independent set; closing paragraph says Y is not one small code. |
| I26 | §2.1: one paraphrase with the i ≤ j convention and both suggestions, quoted. |
| I27 | §11.3: integer thresholds and branches stated. |
| I28 | §12: both written as lower bounds, with the remark that no matching upper bound is claimed. |
| I29 | §12: f(2) = 0 by {0,1}. |
| I30 | R8 stated for one family, with the terminal-segment explanation. |
| I31 | m ≥ 1 in R15 and R16. |
| I32 | §1: the benchmark proves the affirmative side of the Formal Conjectures equivalence. |
| S01 | New title naming problem #126 and the union of primes; abstract; introduction (§2). |
| S02 | §2.3 "The argument in one page": 2^s colour count, constant-weight picture, then backwards from the code threshold to the count. |
| S03 | §4.4 worked examples, continued in §5.5. |
| S04 | Diagonal witness previewed in §3; squared-distance reading in §5.5; chain test, polynomial choice and B = 0 kept beside their proofs. |
| S05 | Literature grouped in §14; direct credits kept at the point of use (ES03, DGS77, Sch38). Loose analogies cut (FP15, BR06, HV06, HV09, GRS). Extra references suggested by referee-fable not added (see section 4). |
| S06 | Sixth power stated in the abstract and §2.2, derived once in §11.3, used in §12. |
| S07 | §2.2 names the stronger sibling results and gives two reasons to read this route; §14.1 describes the shorter route. |
| S08 | Terms defined at first use (§3: energy; §4.1: oriented; §11.2: forbidden, independent; §11: capacity). Glossary cut from 65 rows to 21 and moved to Appendix D. |
| S09 | L explained at each proposition; second prime is p′; exponent in §12 is k; "log" throughout. |
| S10 | Keys FG26 (with both dates), BJ15, BJ14 (journal year, arXiv year noted). |
| S11 | Removed: "Hypotheses", "What the statement does not include", "How the proof uses the hypothesis", "Where the hypothesis comes from", "Role in the whole proof", "Status of the statement"; the words "archive" and "pipeline"; template material about f being a minimum. |
| S12 | No Lean line reference in the running text; all are in Appendix B (Tables B.1 to B.3). |
| S13 | One convention (†), stated in §1; list of daggered claims with content in B.4. |
| S14 | Routine facts moved to Appendix A; R7, R11, R15, R17 now cited where used; R19 moved to the literature. Appraisal tags removed. |
| S15 | Opening labels and evaluative lead-ins removed. |
| S16 | "Obvious" and "naive" alternatives removed as a device; the alternatives that explain a choice are in §13, each stated by its obstruction. |
| S17 | Bold run-in labels replaced by prose or by italic step names inside proofs; "Remarks." headings removed. |
| S18 | Long sentences split; citation clusters moved to §14. |
| S19 | "Heuristic", "spoils", recap sentences removed; the calculations and their motivation kept. |

Other reviewer points handled: verifier-fable finding 19 (axiom check now reported, §1 and Appendix C); finding 21 (the B = 0 and s = 0 remarks carry †); referee-fable comment 15 (the 2^s bound is a labelled Observation, §5.5).

### 4. Declined or done only in part

- S05, extra references suggested by referee-fable (Bhatia 2006; Berg–Christensen–Ressel; Beslin–Ligh; Schoenberg 1935; Gilbert; Varshamov; Welch; Stewart–Tijdeman II; Győry–Stewart–Tijdeman III): declined. The referee gave their details from memory and CONSOLIDATED did not verify them.

- S07, "describe its matching step briefly": done only as the repository's own one-line description (two-copy Hall matching, two quadratic-form estimates). The revision did not read the sibling proof or AB26 and adds nothing of its own.

- I17, "give a short example if useful": declined. An example would be new mathematics that no source contains.

- S03: the examples used are {1,3,5} (referee-fable) and 1, 8, 28 (referee-astra). The example 1, 6, 24 at p = 5 (coldread-sol) is not used; two examples already cover its points.

- Referee-fable question 4(k), the true order of the capacity: stated as unexamined in §15. No answer is given.

- Length: version 2 is longer than version 1 (about 95,000 characters against 80,000), because of the added front matter, examples, credits and concordance. The referees asked for a shorter narrative. The proof sections (3 to 12) are about 42,000 characters against about 52,000 for the proposition sections of version 1, and the examples and comparisons that left them fill Sections 13 and 14 (about 15,500). The whole is longer.

### 5. Fact-check pass

The first revision left ten items open. FACTCHECK.md records the evidence and disposition of each, with four additional checks.

- Removed the claim that Adamczewski and Bloom announced their own paper. The benchmark paper calls the informal expositions placeholders pending a traditional paper by human experts. Its Theorem 3 states the square-root bound.

- Distinguished Bloom's preliminary summary and claim posting from GPT's three-page PDF. Automated access to the live problem page and PDF returned HTTP 403. The exposition cites the dated claim transcription and source digest.

- Added the results repository's erdos-126 folder and the email address for corrections. The local checkout confirms the GitHub path. The public URL returned 404 during the check.

- Identified the version 1 models and the scope of the citation ledger from the run records. Corrected Appendix C to record the version 1 build and axiom check.

- Confirmed BL93 and the ES03 theorem and proof pages, added the Mathlib commit, and recorded source locators for older citations. The BJ15 reference now records the journal's 2015 article date and the PDF's March 2016 imprint.

- Independently recomputed both worked examples and the three strict crossovers with $2^s$. A byte-for-byte comparison of statement blocks confirmed that the theorem and Propositions 1–9 are unchanged.

### 6. Final review of version 2

The final pass completed the R8 proof, corrected the dyadic overview and the diagonal scope of pruning, and distinguished the precision needed for the quadratic code bound from the thresholds available to higher-degree bounds. It also corrected the threshold choice for the sixth-power count and the example of positive excess at 2. Section 14.1 now derives the sibling bound from the two inequalities behind its Hall matching argument, checked against the sibling Lean source.

The exposition now states Louis P. Slothouber's decision to leave the human accounts and Bloom's problem page unread as part of the method. The access attempts recorded above belong to the earlier fact-check. The revised references identify the independent Plasma AI wiki and attribute its two entries by name.

All ten protected statements were again compared byte for byte. The script rejected all fourteen deliberate mutations. See ROUND2.md for the changes by reviewer, the check results and the suggestions left out.

### 7. Weight clarification

- Section 4.3: added the missing $\log 5$ weight to the two-point class contribution to the unsigned kernel.

- Section 13.2: identified the corresponding all-ones and signed indicator blocks as unweighted.

## Second review and decisions

### Final review of version 2

27 November 2026. This pass updates exposition.md and adds a final entry to REVISION-LOG.md. Section and fact numbers were retained.

### Changes by review

| Review | Changes |
|---|---|
| Adversarial Astra | Completed the proof of R8 using the smaller terminal segment. Clarified the domain of the approximation and the small-set branch. Separated the threshold needed for the error from the choice needed for the count. Corrected the examples in §§13.1, 13.2 and 13.4, the quantifiers in §15, and the Stewart and two-set comparisons. Added the missing Lean locators. |
| Verifier Fable | E1 agrees with the R8 repair. E2 now attributes the count to the verifier's L6 Lean dependency-closure check starting from Erdos126.erdos_126. Of 234 theorem declarations of the primary module, 174 were in the closure and 60 were outside it. The 60 consist of 36 generated and 24 hand-written declarations. This pass used the reported count. E3 fixes the overview modulus at 2. E4 states the exact diagonal domain of the pruning proof. E5 limits the threshold claim to the quadratic bound and points to DGS77 Example 4.6. The two concordance nits were also fixed. |
| Referee Fable | Stated Louis's source restriction and qualified the wiki sourcing. Named Plasma AI and added reference entries for both wiki pages. Recast the dagger as a selective mark and marked the additional mathematical claims in §§2, 6 and 7. Distinguished the comparator, recompilation and reading checks in Appendix C. Fixed the broken sentence in §5.5, linked companion records by filename, proved R12 and removed the scratch-proof appeal in §11.3. Added the matching sketch and reported how the benchmark and repository count proof routes. |
| Referee Astra | Fixed the essential points on R8, the threshold and leading term in §11.3, and the positive excess at 2 in §13.1. Also specified distinct graph endpoints, retained the nonzero coefficient in the unit equation, and gave the preliminary two-copy account a reference entry. |
| Cold-read Sol and Terra | Reworked the abstract and §2.3 around a common allowed set, including the two pairwise bounds, positivity of the baseline, and the original maximizing pair. Explained orientation at its first use and in §4.3, and explained the chain test and the common intermediate point before their detailed proofs. |
| AI-text Sol | Consolidated the disclosure, shortened the credits, moved checking details to Appendix C and cut repeated proof previews and recaps. Used explicit inequalities to describe the error and the count. Ended with the question about the two kernel hypotheses. |

The wiki identifies Plasma AI as its operator and says it operates independently of Thomas F. Bloom's catalog. The wiki entries supply bibliographic context. Bloom's problem page and the existing human accounts were left unread by design. Wiki About page · Dated claim entry · Source digest

### Checks

- A Python script captured the ten original statement blocks before editing. It extracted each complete Markdown blockquote headed “Theorem” or “Proposition 1” through “Proposition 9” from the raw UTF-8 bytes, including continuation lines and their line endings. The final file contains the same ten blocks in the same order, byte for byte. The SHA-256 of their concatenated bytes is 730114c26439c7ebd9ec5d5354a61db85d2d04541db09f5b98f50090be700113.

- The script rejected 14 in-memory mutations. It rejected a one-space change in each of the ten blocks, a changed continuation line, a deleted block, a duplicate block and swapped blocks. It accepted an edit to the abstract heading as a control outside the protected blocks.

- For {1,3,5} at 2, the script recovered the nodes {1,3,5} and {3,5} and opposition depth counts 1 and 2 for the pairs (1,3) and (3,5). The old modulus gave 2 and 3. The R8 check confirmed the smaller-segment claim in 729 weighted-chain cases and reproduced the larger-segment counterexample.

- Checked §14.1 against Erdos126/Resolutions/Erdos126_104usd_15h.lean in the sibling checkout. The matching is at lines 272 and 352, the scalar geometry and matching bound at 442 and 493, the signed estimate at 739, and the combination at 844–866. The exposition uses centered squared distances to express the scalar geometry step. This was a source check.

- Matched the cubic bound in §14.4 to the scanned DGS77 Example 4.6. Exact arithmetic checked the specialization at theta = 1/s for 2 &lt;= s &lt;= 1024 and the alternate pruning threshold for 1 &lt;= s &lt;= 1024. DGS77 scan

### Suggestions not applied

- Fable referee §2.2(1), §2.3 and §6 asked for a live problem-page check and updates on the prize, historical locators and later developments. Louis's method explicitly excludes consulting that page and the human accounts.

- Fable referee §2.2(4) asked to add Erdős's two-set and graph conjectures from E76. They would extend the historical discussion beyond the results used here.

- Fable referee §2.3 and Astra referee §2 suggested additional literature on prime support, unit equations, conditionally negative definite kernels, ultrametric matrices and codes. The existing references support the comparisons made in the revision.

- Fable referee §3(3) floated a better exponent from substituting Balla's theorem. The text corrects the precision claim without making a new quantitative bound.

- Fable referee §3(7)–(9) suggested weakening some hypotheses, generalizing Proposition 6 and adding a capacity lower bound. The present account keeps its focus on the stated propositions and the two counting arguments.

- Fable referee §4 and Astra referee §4 suggested moving most of §13 into a supplement and rearranging the main sections. The repository edition retains its section numbering and in-document examples.

- Fable referee §4(5) and both cold reads suggested figures or diagrams for the orientation, pruning or dependencies. The revised overview and construction now give those mechanisms directly in the text.

- Fable referee §4(7) suggested renaming $O$, $L$ and $R$. The notation matches the statements and concordance, and Appendix D defines the local meanings.

- Fable referee §5(6), (8) and (9) suggested adding the parity remark, the sharper consecutive-set estimate and the explicit two-set constant. These refinements are peripheral to the argument.

- Fable referee §5(14)–(16) and (18) suggested additional integral formulas and historical or matrix terminology. The existing proof and source notes give the needed context.

- Fable referee §5(24), (28), (29) and (35) suggested replacing background citations, naming further code bounds and doing a full bibliography normalization. The citation updates target the claims and sources involved in this round.

- AI-text Sol proposed a whole-document pass on run-in labels, stock transitions and proof-paragraph rhythm. This pass changed the overlapping trouble spots and kept the remaining proof organization.

- The referees discussed possible journal publication and a full exposition centered on the quadratic proof. The requested deliverable is the repository's $1/8$ exposition.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 8 | 2. Bloom and the informal expositions — AB26 credits its second author, Bloom, with fuller informal expositions on the relevant problem pages. The proof repository credits Bloom with the preliminary summary. The 3 September claim transcription identifies Bloom as the poster and records that he asked GPT to generate the PDF. The source digest identifies it as the three-page two-copy account of the square-root route. Both the live problem page and its PDF returned HTTP 403. — AB26, first paragraph of Appendix B. Pinned proof README, "Informal summary." Claim transcription, "Submission note" and "Claimant and postings." Source digest, "Canonical source" and "Result and proof structure," pp. 1–3. Problem page and PDF, fetch attempts. — Separated the credits in §1 and §14.1. Stated that we have not read the live problem page and attributed the account of the posting and PDF to the dated sources. |
| 9 | 3. Version 1 citation check — The records cover external citations, including cited passages, pinpoints and bibliography fields. The final ledger reports 77 confirmations. The analysis and referee recheck reviewed the edits against that ledger and reverted no paragraphs. The pipeline log says it could not corroborate the URL hosts from the CLI log. — Under the run directory below, erdos126-eighth-citecheck/citation-check.md, erdos126-eighth-citefinal/TASK.md and citations-final.md (table and totals), and erdos126-eighth-citefinal-recheck/recheck-reverts.md. The sibling pipeline-erdos126-eighth.log, lines 158–164. — Replaced the missing-record account in Appendix C with what the ledger covered and the limit of the execution evidence. |
| 11 | 5. Error reports — The supplied GitHub root returned HTTP 404 and the folder could not be fetched publicly. The local clone's origin and main tree confirm the repository URL and erdos-126 folder. Its README says the repository is private until release. The requested email is also listed publicly by the same account for corrections. — Results repository, fetch attempt. Local Mathematics/lean-exposition-results, README and tree at b0425a1ee702237a980e2fa70f720f15719b655e. Slothouber's public corrections notice. — Added email and the GitHub folder for reporting errors in §1. Made no claim that the results are publicly accessible. |
