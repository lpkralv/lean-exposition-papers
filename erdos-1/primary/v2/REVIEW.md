# Erdős 1 · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős project credits OpenAI’s GPT-6 Astra with the disproof in Lean. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 30 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 1–5, 46, 582, 626, 644–675 | The proof's origin and verification are missing from the release text. | See decisions |
| D02 | DEFECT | Before 1, 582, 626–632 | The provenance of the exposition and responsibility for it are undisclosed. | See decisions |
| D03 | DEFECT | 149, 243–245, 374–415, 535–557, 646–647, 669 | The transfer's relationship to Schinzel's theorem is left implicit. | See decisions |
| D04 | DEFECT | 256–282, 389–409 | Credit for the linked columns is buried in an aside after their introduction. | See decisions |
| D05 | DEFECT | 634–638, 644–675 | The lower-bound history omits Erdős–Moser and the earlier Elkies–Gleason result. | See decisions |
| D06 | DEFECT | 86, 198, 640, 644–675 | Credit for the Conway–Guy construction and Bohman's proof of its validity is incomplete. | See decisions |
| D07 | DEFECT | 638 | “Concentration” misidentifies the method of the first Dubroff–Fox–Xu proof. | See decisions |
| D08 | DEFECT | 568, 640 | The Lunnon citations conflate the generating sequence and the finite sets it generates. | See decisions |
| D09 | DEFECT | 274, 405, 671–672 | The linked 2010 PDF and the bibliography use different author orders. | See decisions |
| D10 | DEFECT | 626, 628, 630, 632 | Several Lean ranges truncate declarations or point into the next section. | See decisions |
| I01 | IMPRECISION | 40–48, 50–67, 106–254, 374–415 | The introduction leaves the decisive new construction and its geometric conclusion unnamed. | See decisions |
| I02 | IMPRECISION | 7–16, 38–46, 443–447, 489–493, 572–574 | The opening omits the large-cardinality conclusion and the calculation that explains the proof's objective. | See decisions |
| I03 | IMPRECISION | 42–44, 206–208, 235–254 | The relation between full cube packing, the projected section and Euclidean covolume comes too late. | See decisions |
| I04 | IMPRECISION | 86, 441 | Bohman's smooth-vector test omits the boundary condition and the vector it is tested against. | See decisions |
| I05 | IMPRECISION | 50–71, 104–165, 182–184, 247–251 | The motivation for the anchor and strip is delayed, and the singleton aside can be mistaken for a step in the iteration. | See decisions |
| I06 | IMPRECISION | 94–102 | The strip proof mixes parity cases and leaves the wraparound row implicit. | See decisions |
| I07 | IMPRECISION | 123–125, 147–151 | The failure examples need enough detail to reproduce them. | See decisions |
| I08 | IMPRECISION | 256–282, 284–415 | The transfer lacks a target formula before its auxiliary lemmas and leaves the dual action implicit. | See decisions |
| I09 | IMPRECISION | 71, 147, 247, 389–415, 489–493 | The examples stop short of an end-to-end computation, including the \(Q-1\) witness at exact scale. | See decisions |
| I10 | IMPRECISION | 200, 323, 327, 339–345, 413 | Several sentences blur the limit, rounding direction or scale factor. | See decisions |
| I11 | IMPRECISION | 40, 264, 489–493, 514, 535–557, 572–574, 597, 608–609 | Some prose statements differ from the exact exported Lean statements. | See decisions |
| I12 | IMPRECISION | 198–202, 489–493, 638–640 | The quantitative comparison and the scope of the guarantee are missing. | See decisions |
| I13 | IMPRECISION | 14–36, 40–46, 206–208, 258–272, 349, 533 | Terms and symbols arrive before their role is established. | See decisions |
| I14 | IMPRECISION | 94 and annotations throughout, especially 274, 395, 435, 485, 491, 626–642 | “Not formalized” can obscure which statements Lean actually checks. | See decisions |
| S01 | STYLE | Before 1, 1–46, 624–642 | The document opens like a formal audit and lacks article front matter. | See decisions |
| S02 | STYLE | 84–88, 121–129, 147–155, 198, 239–245, 393–405, 435–443, 566–568, 642 | Literature parallels and side cases interrupt proofs. | See decisions |
| S03 | STYLE | 63–67, 100–102, 108–129, 157–167, 206, 237–252, 276–282, 339–345, 366–372, 397–415, 445–447, 481–487, 514–574 | Previews, derivations and recaps often repeat the same inference. | See decisions |
| S04 | STYLE | 5, 20, 48–67, 165, 202, 252–254, 276–282, 288–372, 389, 397–413, 445, 548–574 | Lean granularity and repeated labels dominate the article structure. | See decisions |
| S05 | STYLE | 3, 14–16, 40–46, 67, 84, 96, 108, 145, 161, 184, 198–202, 247, 270, 302, 323, 349, 401–403, 462, 497, 546, 570, 624–632 | Procedural language and repeated metaphors obscure short deductions. | See decisions |
| S06 | STYLE | 44, 96, 147, 206, 251–252, 399, 491, 530–531, 576–675 | The back matter and formatting need a copy edit. | See decisions |

## Revision decisions

### Revision log: Erdős #1 exposition, version 1 to version 2

Date: 2026-11-28. Reviser: writer subagent of the mathematics project (Claude Fable).

Input: the pipeline's exposition.md (676 lines), edited in place; version 2 has 1,079 lines.

Rulings followed: [archived source] Finding ids are those of CONSOLIDATED.md in the same folder; "v1:N" is a line of version 1.

Reports read: verifier-fable, adversarial-astra, referee-fable, referee-astra, coldread-sol, coldread-terra, aitext-sol. The brief names coldread-opus.md; no such file exists in the folder, and coldread-terra.md was read in its place.

Lean file used for checking: Erdos1_219usd_38h.lean in the local clone at commit 4b1b079a. No Lean was compiled in this revision and no web source was opened. The repository README was not read (it may contain an account of the proof; the method's condition is that none is read).

### What changed in structure

- New front matter: title, version line, "About this document" notice, abstract, "Scope and credits".

- Section 1 (Introduction): the problem, earlier bounds with credits, Theorem 1, the statement U(C), Corollary 2 (arbitrarily large witnesses), conventions.

- Section 2 (Overview, about one page): the target ratio max A / 2^&#124;A&#124; = max a_i / (2Q^r); lattices of relations and the body K_r; the gadget, strip condition and composition; order of the choices; "What is known and what is new".

- Order of the body changed. v1 ran gadget (2–8), transfer (9–12), binary blocks (13), bound (14), contradiction (15). v2 runs binary blocks (Section 3), transfer (4), what a uniform bound forces (5), gadget (6), proof of Theorem 1 (7). Reason: both cold readers lost the thread at the transfer because its purpose (relation-free weights for the block sets) came later.

- Statements renumbered in reading order. Old to new: 13a→Lemma 4, 13b→Lemma 5, 13c→Prop 6, 14a→Prop 7, 9→Prop 9, 10a→Lemma 10, 10b→Prop 11, 11a→Lemma 12, 11b→Lemma 13, 12→Prop 14, 14b→Prop 16, 14c→Prop 17, 14d→Prop 18, 2→Definition 19, 3→Prop 20, 4→Prop 21, 5→Prop 22, 6→Prop 23, 7→Prop 24, 8→Prop 25, 15→Prop 26. New: Definition 3 (relation-free, from the preamble of v1 10a), Definition 8 (lift and admissibility, from v1:44 and v1:206), Corollary 2 †, Corollary 15 † (v1:489–493). Appendix B carries the old labels.

- Section 8: worked example (three-cycle, end to end). Section 9: all counterexamples and failed alternatives, gathered after the main proof. Section 10: limit ratios, sizes, parity extension, constructiveness. Section 11: literature parallels moved out of the proofs. Sections 12 to 14: formal verification, how the text was produced, conclusion.

- Appendix A: notation (35 rows, was 13) and the empty-case conventions. Appendix B: concordance, parts of the file with corrected ranges, and twelve notes on where text and Lean statements differ. References split into "the proof and its record", "cited in version 1", "added in revision".

- Lean names and line numbers appear only in Section 12 and Appendix B. Non-Lean mathematics is marked † (convention stated once in "Conventions"); all 49 "(not formalized ...)" tags are gone.

- The v1 "Context" section (role in the whole proof, three Lean-level paragraphs) is replaced by Section 12 and Appendix B.

### Changes to mathematical statements (flagged as the brief requires)

A script checked that each of the 22 displayed statement blocks of version 1 (Theorem 1, Definition 2, Propositions 3 to 15 with their parts) occurs exactly once in version 2, character for character, after two tag substitutions. The differences are:

1. Tags only: gadget conditions (2a)–(2e) are now (G1)–(G5); (8a)–(8c) are now (a)–(c) of Proposition 25.

2. Names only: (2e) "integer admissibility" is now "the gap condition", so that "admissible" refers to B alone (I13, RF P8). The shift matrix J_r is now Λ_r (J is also an index set). The seed determinant Δ_b is now γ_b (Δ is the critical determinant). "Minor" for a submatrix is now "submatrix".

3. Prose lead-in of Proposition 25 (v1 8): "initial r×r principal minor" now reads "leading principal r×r submatrix of H". Same object.

4. Proposition 23 (v1 6): the iterates G_0 (one-point gadget) and G_{k+1} = G∘G_k are now defined before the unchanged display (I05, RF #22).

5. New statements, none altering a v1 statement: Corollary 2 † (from CONSOLIDATED I02 and AA #1); Corollary 15 † (v1:489–493 made a corollary, I11); the bound Δ(K_{b^k−1}) ≤ ρ_{b,k} and inf Δ(K_r) = 0 † (I01); the sharp forms 2CQ^r &lt; V and 2C ≤ &#124;det B&#124; † (v1:493, 514; RF #45); f(n)/2^n → 0 † (CONSOLIDATED, "Examples and effectiveness").

6. Proof steps changed without changing a statement: Proposition 24 takes any odd b ≥ max(3, b_0) where v1 and Lean take b = 2(b_0+1)+1 (RF #24); Proposition 14 takes any positive D with DB integral where v1 and Lean take D = d_0² (RF #39); the strip proof of Proposition 20 is organised by the parity of the run length (I06); Lemma 5 keeps the signed-digit proof and gives the box argument as a remark. Appendix B records the first two.

Computed in this revision and seen by no reviewer: the row m = 5 of the table in Section 8 and the "least relation norm" column for m = 1 to 5; the binary form of the collision at Q = 16; the details of the B = (1) example (K = 1, t_m = 2^m + 1, weights (2^m + 2, 2^m + 1), limit 1/2); the claim that (9,3) has the fewest weights among odd b ≥ 3, k ≥ 1 with limit ratio below 0.22002 (enumerated for b^k ≤ 729); the inequality "b ≥ k for k ≥ 6" in Section 10 (checked for 6 ≤ k ≤ 80); the factor γ_b^{b^k} in the † remark after Proposition 24. Recomputed and in agreement with the reports: H_3, B_3, det 9/8 and 3/4, the 9×9 composite (6561/4096, column sums, 729/1024), the Smith data, a(t), M(t), E, EY^{-1}, K = 10/3, the weights for m = 1 to 4 and 6, 112064, 262144 distinct sums, the relation (Q/2, Q/2 − 1, 1 − Q), the table of ρ_{b,k}/2, T_3 X T_3^T = (3/4)X, and the strip counterexample. A verifier should recheck the new items.

### Findings: DEFECT

No DEFECT claims that a mathematical statement of the exposition is false. D07 and D08 claim misdescriptions of the literature; both were confirmed against verifier-fable (finding 3, section 5) and adversarial-astra (finding 18) before the change. None was declined.

| id | change |
|---|---|
| D01 | "Scope and credits", abstract and conclusion credit GPT-6 Astra, the FrontierMath Erdős benchmark and Adamczewski–Bloom arXiv:2609.25050, and name the repository, commit 4b1b079a, the primary module (2,427 lines) and the final theorem. Section 12 gives Lean v4.28.0, Mathlib v4.28.0 with its revision, the SHA-256, the Formal Conjectures statement, Challenge.lean and Solution.lean, and separates the repository's Comparator check (not rerun) from what the reviewers ran (three source replays with the three standard axioms, one failing mutant, a source scan, exact-arithmetic tests). erdosproblems.com/1 is cited as the public record. The sentence "the route axiom check was not run by this pipeline" survives as "the process that generated version 1 did not itself run an axiom check". |
| D02 | The "About this document" notice and Section 13 state: generated by an automated process; reviewed and revised by AI models; no human wrote, edited or checked it; Louis P. Slothouber as initiator, who ruled on credit, scope and release; written without reading the other accounts; error reports to the results repository or lpslot@me.com. Only what ADJUDICATION states is asserted; see "Unsupported" for what could not be said. |
| D03 | Section 2, "The transfer, in principle": Schinzel 2002 Theorem 2, Corollary 3 with the all-ones case as the closure of K_r, the bounded perturbation and coprime minors of his proof ((18)–(22)), Aliev 2008 §§4–5, Aliev–Gruber. Proposition 14 is described as a self-contained fixed-coordinate realisation (full kernel, every binary scale, positive weights with common leading term), with the reviewers' judgement that Schinzel's proof can supply these too. Repeated in the abstract, in "Scope and credits", before the proof of Proposition 14 and in the conclusion. |
| D04 | The lifting construction is credited in the abstract, "Scope and credits", Section 2 ("The chain": (9), (10), the 2011 §3.1 example, and the difference between their Gram error and Lemma 10) and again where the chain is introduced in Section 4. The plan of the transfer explains the Smith change of basis, the shear and the additive buffer before the lemmas. |
| D05 | Section 1, "Earlier bounds": counting bound, Erdős–Moser (1/4)·2^n/√n as reported by Dubroff–Fox–Xu, Guy, Elkies, Bae and Aliev as credited there, Elkies 1986 as a separate published paper, the unpublished Elkies–Gleason asymptotic, the binomial bound with √(2/π), Steinerberger. One normalisation (largest element V of n integers). The last paragraph of the subsection explains why a positive limit at fixed rank does not conflict with a lower bound of order 2^n/√n. |
| D06 | Section 1: Conway and Guy devised the family (Guy 1982 for the construction and their 1968 and 1969 announcements); Bohman 1996 Theorem 1 proves the sets sum-distinct and reports 0.23513; Bohman 1998 (0.22002) is a separate sentence. |
| D07 | Section 1: "The first proof uses the Berry–Esseen normal approximation and an inequality of Moser. The second uses Harper's vertex-isoperimetric inequality on the cube and gives the exact bound." "Concentration" is gone. |
| D08 | Section 1: "the finite sets derived from prefixes of the Conway–Guy sequence"; the index-67 result is kept as a statement about the recurrences Lunnon tabulates. Sections 10 and 11: the parity extension is cited to Bohman 1996 p. 3627; Lunnon's Lemma 8.1 is said to act on a generating sequence, not a finite set. |
| D09 | [SVC10] cites the proceedings by DOI 10.1109/ISIT.2010.5513374 with Sloane first and labels the linked PDF as the author version whose title page lists Vaishampayan, Sloane, Costa. The text says "Sloane, Vaishampayan and Costa" throughout. |
| D10 | The v1 paragraphs that carried the ranges are gone. Appendix B gives declaration start lines (28 rows, every name looked up in the Lean file by script, each found exactly once) and a table of parts whose endpoints were read off the file: 1728–1740, 1183–1209, 1914–1999, 214–325, 488–603, 1492–1518 among them. |

### Findings: IMPRECISION

| id | change |
|---|---|
| I01 | Section 2 defines the critical determinant, states Δ(K_{b^k−1}) ≤ (1+2^{-b})^{κ}(2/3)^k and inf Δ(K_r) = 0 (†), attributes gadget, strip and composition to the proof being explained, and credits the transfer and the rank-two value separately. Not added: the consequence that Schinzel's maximum-norm constant is unbounded in the number of variables (optional in referee-fable; CONSOLIDATED says it checked it, but the indexing in Schinzel's notation could not be confirmed here). |
| I02 | Section 2 opens with the box, the block set and the ratio; Corollary 2 gives the large-cardinality form with C = min(ε, 2^{-s-1}); Theorem 1 is stated in the formal form and in witness form. |
| I03 | After Definition 8: B_3 has a lattice point in the open square whose lift is on the boundary; the full-dimensional packing bound and why it does not apply; Euclidean covolume √(r+1)·&#124;det B&#124;; "submatrix" for B and "determinant" for its volume factor. Section 6 repeats that det H ≥ 1, so the gain must come from the height. |
| I04 | Section 11, "Smooth vectors": the boundary condition &#124;v_n&#124; ≤ 1 and the operand (successive differences of the ordered set) are stated. Section 2 separates Bohman's signed-relation reduction, Tao–Vu dissociation and binary expansion. |
| I05 | Section 2 and the paragraphs after Definition 19 say what the anchor and the strip are for before the seed is built; Section 6 displays the two-stage factorisation and the 3×3 two-level example; iterates start at G_0. The singleton-as-parent sentence (v1:165) is removed, not moved to a remark: it describes a case that never occurs in the iteration. |
| I06 | One alternating-run proof, organised by the parity of the run length, with the wraparound inequality &#124;v_0 + v_{b−1}/2&#124; &lt; 1 written out; the text notes that the strip does not use odd b. |
| I07 | Section 9 gives the witnesses: rows (2,−1), (−1,1) with input (4/3, 2); B_3 defined in Section 4 before its use; two copies of B_3 with opposite first columns; the tensor action X ↦ T_3 X T_3^T. Placement: Section 9, after the main proof, as ADJUDICATION directs, and not beside the strip condition as CONSOLIDATED proposes. |
| I08 | "The plan of the transfer" states the three properties, including M(t) = Dt·L(Y) − E, before any lemma; the identity a·c = w·(Φ_R c) is displayed beside the definition of Φ_R; the proof of Proposition 14 runs once through Smith form, relations, affine identity, cutoff and limit. |
| I09 | Section 8 carries the three-cycle through anchor deletion, Smith data (D = 2, W, P, s = (1,3), stated as one choice), a(t), M(t), E, K = 10/3, the unbuffered relation of norm Q − 1 with the collision at Q = 16, and buffered sets for m = 1 to 6 (18 elements, largest 112064, 262144 distinct sums). Section 4 has the B = (1) example. |
| I10 | "tends to one" (proof of Proposition 24); "least integer that is at least x" and the squeeze K ≤ Dt_m − Q &lt; K + D once (Lemma 12); (u − K)·‖L(Y)z‖ with its factor (Proposition 11); D^{-r}∏s_j (Proposition 14). |
| I11 | Section 7 has one contradiction, through Proposition 17. Appendix B notes 4, 7 and 8 record the unit determinant, the discarded factor of two and Lean's route through Proposition 18. Corollary 15 gives the ratio limit. |
| I12 | Section 10: table of ρ_{b,k}/2 (limits 1/3 and 2/9; 0.2309 at (7,3); 0.1769 at (9,3) with 729 weights), the statement that these are limits in the block length with no evaluated threshold, the comparison with the lower bound, and "Is the proof constructive?". Toledo's draft is credited separately, from the reports only. |
| I13 | Terms are defined before use ("split bound", "bundled", "largest binary place", "chain domain", "integral diagonalization", "surviving coordinates" are gone); Appendix A lists D, K, t_m, L, Φ_R, κ, ρ and the rest; gap condition versus admissibility; "for this m" in Proposition 16. |
| I14 | One † convention (Section 1) and the list in Section 12; exact qualifications in Appendix B (note 9 for the size estimate of v1:94). Every retained †-claim has a proof or a witness. |

### Findings: STYLE

| id | change |
|---|---|
| S01 | Title, notice, abstract, introduction built on f(n) and the ratio; history moved to the front. |
| S02 | Literature parallels are in Section 2 (those that carry credit) and Section 11 (the rest, one paragraph each); failed alternatives are in Section 9; the modular result is one sentence. Partly declined: no standard geometry-of-numbers reference was added for packing terminology, because the only candidates in the reports (Cassels; Gruber–Lekkerkerker) are given from a reviewer's memory. Lagarias–Zong is dropped, Aliev–Henk §2 (4) is kept for the density bound, and the one-line volume argument is given in the text. |
| S03 | Each deduction is given once (composition determinant, ceiling squeeze, transported kernel, signed zero, block argument). Proposition 16's proof ends at the contradiction. |
| S04 | v1 Proposition 2 is Definition 19 with no "proof". Lean granularity, empty cases and formal variants are in the appendices. Partly declined: v1 10a, 11a, 11b and 14d are kept as separately numbered statements (Lemmas 10, 12, 13, Proposition 18) and not folded into proofs, because ADJUDICATION requires every proposition to stay mathematically identical and the script check needs them identifiable. |
| S05 | "Bundled", "paying", "collapse", "recorded route" and the workflow recap are gone; statements say what varies and what is fixed. The boundary remark of v1:96 is "The open cube" in Section 9. |
| S06 | One inline delimiter ($…$), paragraph breaks repaired, concordance and notation in appendices with auxiliary lemmas labelled "uses", references with identifiers the reports supply. Partly declined: volumes, pages and DOIs were added only where a report gives them (see "Unsupported"). |

### Other reviewer requests declined

- Body length of 3,500 to 4,500 words (referee-fable P9): not met. The overview, the example and Section 9 were required, and the project rule is that a long exposition beats a cut one.

- Figures of the hexagon and the tree (referee-fable P6): none. The file is Markdown text; the tree and the hexagon are described in words.

- v1 sentences cut without replacement: v1:16; v1:161 last sentence; v1:247 last sentence (cancellation before the row operation); v1:272 (index of the column span, and its Mathlib pointer, unused in the proof); v1:278 last sentence; v1:282 and v1:370 (zero-scale specialisations); v1:397 (what fails if the subtraction is omitted); v1:462 third sentence; v1:485 last sentence; v1:572 (length-one cycle). All are remarks the referees marked obscure, unused or degenerate.

### Unsupported: claims and details the sources did not support

Left out of the text, or stated only with the limitation shown:

1. How version 1 was generated: which models, which sources it consulted, how its examples and citations entered. ADJUDICATION says only "an automated process"; the text says only that, and says the record does not show how the citations entered.

2. That the reviewers were "Anthropic Claude and OpenAI models" is inferred from the report file names (fable; astra, sol, terra) and the project's model lineup. One reviewer family shares a name with the prover (Astra); the text does not say so.

3. Date and circumstances of the GPT-6 Astra run ("pre-release", "Epoch release 2026-09-03", "mechanically adapted resolution"), and the meaning of the file name 219usd_38h: mentioned in CONSOLIDATED D01 and the sweep record without detail. Not in the text.

4. Alexeev's first name, the titles of his two PDFs and what his stronger bounds are; the title, origin and date of the ten-page AI explanation (the standing report gives a title and "OpenAI" as unverified). The text gives only what ADJUDICATION and the standing report state and says the descriptions are second-hand.

5. erdosproblems.com: the standing check could not open the site. The text cites it as the public record and does not quote a status from it. "Perhaps his first serious problem", 1931 and 500 dollars are attributed to the repository, as the standing report has them.

6. Toledo's draft: first name, title and date are not in the reports. Cited by URL with that caveat, and described only as the reports describe it.

7. References a reviewer gave from memory, not added: Conway–Guy 1968 and 1969 (cited through Guy 1982), Bae 1996 (named through Dubroff–Fox–Xu's account), Alon–Spencer, Cassels, Gruber–Lekkerkerker, Whitworth 1948, Bombieri–Vaaler. Vaaler's section bound is named in CONSOLIDATED without a citation and is not used.

8. Guy 1982 and Elkies 1986 were added on the agreement of two reports (titles, volumes, pages); neither was opened.

9. Locators the reviewers could not confirm, dropped: de Bruijn p. 15; Chaładus–Schinzel Theorems 1–2 and Lemmas 4, 7; Lagarias–Zong p. 1543 (reference removed).

10. Volumes, pages and DOIs for most v1 references, and the end page of Bohman 1996: not in the reports.

11. Whether the binary-block device is new, and any priority claim for the gadget against the other accounts: the text makes neither claim (CONSOLIDATED, "Items that need Louis").

12. The Formal Conjectures repository URL: not in the sources; cited by file path and commit.

13. NanoDa verification (standing report, from MathWorld) and "the construction is ineffective" (standing report): not in the text.

Sources used beyond those the brief lists, all inside the local clone of the repository at 4b1b079a: lake-manifest.json and lean-toolchain (Mathlib inputRev v4.28.0, revision 8f9d9cff…; Lean v4.28.0), the file listing (the alternate module is present), and Challenge.lean lines 37–56 and Solution.lean (statement, sorry, import), which the reports already describe.

### Checks run in this revision

- Statement comparison by script: 22 of 22 v1 display blocks occur exactly once in v2 after the two tag substitutions.

- Appendix B: every Lean declaration name is looked up in the file by script and found exactly once; ranges and the line numbers in the twelve notes (306, 452–461, 975–1000, 1052–1059, 1376, 2391, 2392) were read off the file.

- Residue scan: no "not formalized", "pipeline", "archive", "[read", "recorded route", "source trace", "bundled", "split bound"; no em dash, no curly quote, no \( \) delimiter; inline $ balanced on every line; none of the listed AI vocabulary.

- Cross-references: every internal "Theorem/Definition/Lemma/Proposition/Corollary N" and "Section N" resolves; every citation key is defined and every defined key is cited.

- Lean identifiers before Section 12: none except the file and theorem names in "Scope and credits".

- Worked example, tables and the Section 9 witnesses recomputed by script in exact arithmetic.

Not done: /unslop was applied by hand against its rule list, not run as a tool; no Lean build; no source of the literature opened; the document was not rendered.

### Fact-check pass

Codex checked all 13 entries in the Unsupported list above against live sources or local workflow records. The table in FACTCHECK.md gives the evidence and locators, including details that remain omitted. The original log records the writer's revision before this pass.

- The exposition identifies the models used in the version 1 run and review. It dates the Epoch announcement and primary Lean run, and credits the public accounts with the help of Plasma AI's third-party transcriptions. Direct automated access to erdosproblems.com returned HTTP 403.

- The reference edits include Toledo's title and version, Bohman's full page range, the pinned Formal Conjectures link and the lifting paper's proceedings record in place of the incorrect DOI. The exposition now describes the role of the odd-cycle construction without asserting priority and documents NanoDa as part of the repository's verification configuration.

- Exact arithmetic reproduced all seven new computations, including the Q = 16 collision and the determinant multiplier. Section 10 now gives the argument for every depth k ≥ 6, and states the family over which (9, 3) minimizes the number of weights. The rank-one example gives the exact finite-scale ratio.

- A script compared the original version 2 statement blocks with the edited text. All 22 inherited statements and the four additional numbered statements matched byte for byte. The negative control changed the last inequality in Theorem 1 from strict to weak and was rejected. This pass did not rerun Lean or Comparator.

### Final fix round on version 2

Date: 2026-11-28. This pass used the seven reviews of the fact-checked version 2. See ROUND2.md for changes by source, citation evidence, and dispositions of suggestions.

The Introduction now gives the maximum-norm Siegel constant, credits Schinzel for the sum-distinct application, and reports the Alexeev and Toledo bounds with their source-specific verification status. Section 2 derives \(c_{729}\ge(3/2)^3(512/513)^{91}&gt;2.82\) and unboundedness of \(c_n\). Section 7 leads with the construction through Corollary 15. The formal concordance distinguishes the fixed-constant hypothesis from Lean's existential declaration. Production history and references to the other accounts are grouped in Section 13, which records Louis P. Slothouber's source restriction and the absence of a novelty or priority claim.

The archived review input matches the SHA-256 of the file before editing. The statement comparison preserved all 26 numbered blocks byte for byte and rejected a strict-to-weak mutation in Theorem 1. Exact rational arithmetic verified the numerical lower bound for \(c_{729}\). This pass did not rerun Lean or Comparator.

### Exact-scale collision clarification

The transfer overview now specifies that the three-cycle gives a binary subset-sum collision at Q = 16. At Q = 2, its short relation identifies the two indexed copies of 3; the resulting set {3, 4} has the four distinct subset sums 0, 3, 4, 7. A script checked both cases, including the two distinct subsets summing to 2880 at Q = 16. All 26 numbered statement blocks were compared before and after the edit and remained byte-identical.

## Second review and decisions

### Erdős problem 1, final revision of version 2

### Changes by source

- **Fable referee, essentials 1 and 2.** The Introduction defines the maximum-norm Siegel constant, gives the known small values and the bounds recorded by Schinzel and Aliev, and credits Schinzel for the subset-sum application. Section 2 derives unboundedness both from critical determinants and from the transfer. The Introduction also gives the reported Alexeev and Toledo bounds and distinguishes Plasma AI's Lean checks, Toledo's exact-arithmetic certificate checks, and the asymptotic claim of Toledo's draft.

- **Fable referee, essential 3.** Section 13 records Louis P. Slothouber's source restriction and points readers to the accounts. The text makes no novelty or priority claim. The mathematical comparison with Schinzel uses his coprime minors and fixed progression spacing in place of an appeal to reviewers.

- **Fable verifier.** The packing citation now points to the proof of Theorem 1.2 of Aliev–Henk. Schinzel's Corollary 4 gives the constant 4/3 and its proof computes the critical determinant 3/4. The module and theorem identifiers belong to the formal verification section and concordance. The transfer discussion qualifies positivity by sufficiently large block length. The unindexed body in the critical-determinant definition now uses \(\mathcal B\), so plain \(K\) names the buffer and \(K_r\) still names the cube section.

- **Astra referee and adversarial Astra.** The abstract gives the full hypotheses and specifies which matrix has bounded error. The transfer chooses the rounded scale before multiplying the admissibility bound. The concordance identifies \( \mathcal U(C) \) with the fixed-constant hypothesis at Lean lines 1004–1005 and the existential closure with the declaration at 39–42. The signed determinant, block orders, fixed-cycle claim and strip-proof parity are also corrected.

- **Cold reads and prose audit.** Section 2 checks singleton injectivity before identifying subsets, introduces the determinant–height calculation before the gadget axioms, and presents the choices of depth, cycle length and block length in order. Section 4 gives the relative error estimate, motivates the shear, puts the rank-one example after its definition, and previews the unbuffered collision. Section 6 uses a marked array to show which entries change and traces shortness back through it. Section 7 leads with the direct construction. Repeated previews, weak literature analogies and process narration were cut or moved to Section 13.

### Source checks

- Schinzel's ESI preprint, Theorem 2, equations (14)–(22), and Corollaries 3–6 with proofs, supports the progression argument and the stated constants. Aliev's preprint, introduction and Sections 2 and 5, supplies the maximum-norm convention, the sinc estimate and the credit to Schinzel. The upper-bound attribution also cites Bombieri and Vaaler.

- Aliev–Henk, proof of Theorem 1.2, uses the packing argument. Equation (4) defines a packing density.

- The Plasma AI claim record reports Lean Comparator checks of both Alexeev declarations and says the PDFs were neither externally reviewed in a published examination nor refereed. The Bloom claim and library entry locate the other explanations.

- Notik's preprint independently reports Toledo's 1,701-element example. Toledo's draft index and status report supply the status of the finite checks. The rate comes through the Fable referee's summary, with the citation to the draft provided for readers. The problem page, Bloom's sketch, the unsigned exposition, Alexeev's two write-ups and Toledo's draft were not opened for this round.

### Suggestions not applied

- **Fable referee 2.3 and Astra referee §2, direct reading of the other accounts or supplying a human author responsible for their attribution.** Louis's release decision retains the deliberately restricted source method.

- **Fable referee 2.4, a novelty claim for binary blocks or any other ingredient.** This exposition makes no novelty or priority claim.

- **Fable referee 2.4–2.5 and comments 5, 29–32, and Astra referee §2, broader bibliography, historical constants, alternate real formulation and minor bibliographic changes.** The revision prioritizes the sources used for the stated bounds and verified credits. The original proceedings order is already documented alongside the author-version order.

- **Fable referee 2.6 and 4.1, merge the remaining related-work section into the overview and relocate the numbered contradiction statements to an appendix.** The overview already points to the direct construction. The formal statements keep their locations and labels for readers using the concordance.

- **Fable referee 2.1, 4.2 and comment 12, a new numbered corollary and prose rewrites of numbered statements.** The new bounds appear in a displayed consequence outside the numbered sequence, and all 26 existing statement blocks are preserved.

- **Fable referee 3.2–3.4 and comments 15, 18 and 22, finite-scale upper bounds, numerical asymptotic comparisons and an optimized depth–length schedule.** These would extend the quantitative analysis beyond the proof being explained. The text instead states why the rank must grow and gives the exact cutoff for the worked example.

- **Fable referee 3.5–3.6 and comments 2, 14 and 16, monotonicity of critical determinants, redundant nonsingularity or scale hypotheses and the one-cycle determinant extension.** The existing proof needs only the infimum statement and the stated cases.

- **Fable referee 4.3–4.4, comment 17 and both cold readers, standalone hexagon, composition tree and Smith-coordinate diagrams.** The determinant calculation, marked three-by-three array and explicit coordinate map convey the steps in the Markdown exposition.

- **Fable referee 4.7 and Astra referee §4, drop or move more of the failure examples.** The examples stay together for reference, with the missed relation and unbuffered collision previewed in Section 4.

- **Fable referee comments 3, 19, 21 and 25, cost and timing footnote, script link, repeat Toledo in Section 10, and summarize the referee's verification separately.** These would repeat or extend material now gathered in the Introduction or the production section. The statement check below uses the archived baseline.

- **Astra referee §4, reproduce the entire binary collision at the perturbation estimate.** Section 4 gives the relation's norm and points to the complete collision in its worked example.

- **Adversarial Astra finding 8, develop the alternative shift weight \(1/3\).** The text explains the effect of using weight one and narrows the claim without adding a second seed construction.

- **Cold-read and prose-audit residual line edits.** The shared teaching fixes were applied. Proof labels, standalone worked examples and existing exact statements were retained where they aid reference.

### Statement identity check

The archived copy of the input matches the pre-edit file's SHA-256 below. The archived script compares the complete labelled blocks, including Definition 19's display after its blank line and all three parts of Proposition 25. Its negative control changes the strict inequality in Theorem 1 to a weak one in memory.

Run from the directory containing this file.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 16 | 4c. Boris Alexeev's claim and PDFs — Plasma AI transcribes a 15 September 2026 claim submitted by Boris Alexeev and credited to GPT-6 Astra. It records a separate dyadic-graph bound and a companion cube-root saving and gives the two PDF filenames. — Plasma AI's Alexeev entry, “Claim,” “Submission note” and “Acceptance,” declarations Erdos1.erdos_1_quantitative» and Erdos1b.not_erdos_1b». — Replaced “Alexeev's independent construction with stronger bounds” with source-qualified credit, the reported bounds and the two filenames. Omitted unverified PDF titles. |
| 17 | 5. Public problem page and history — Automated access to erdosproblems.com returned HTTP 403. Plasma AI runs the separate erdosproblems.ai record. The benchmark authors relay the 1931 date and Erdős's characterization of the problem. Guy's 1982 survey reports a $500 prize. The pinned repository also reports that amount. — Bloom's problem page, HTTP 403; Plasma AI's announcement and Plasma Problem 1, “Source”; benchmark paper, Appendix B.1, opening; pinned README, “The result,” opening; Guy's survey, §5, p. 153. — Stated that the fact-check could not read Bloom's site. Identified the transcriptions as third-party. Attributed the date and characterization to the paper and the historical prize to Guy. |
| 20 | 8. Guy 1982 and Elkies 1986 — Guy's title page gives 12 (1982), 141–154. Elkies's own publication list gives the title and 41 (1986), 89–94. The Elkies publisher page blocked a direct fetch. — Guy title page, p. 141; Elkies publication list, item 2; publisher page, HTTP 403. — Kept both entries and linked Elkies's list. |
| 25 | 11. Priority — Prior work gives signed-relation tests, bounded dissociation and binary expansions. The fetched proof and benchmark sources establish what the odd-cycle construction does. They do not establish priority over every other account for the gadget or the binary-block application. — Bohman, Lemma 1; Tao–Vu, Definition 2.2; Nathanson, Example 2; primary module, oddCycleGadget» and exists_gadget_minor»; benchmark paper, Appendix B.1. — Replaced broad “new idea” language with a description of the odd-cycle construction's role. Kept the precedents for the binary-block ingredients. |
