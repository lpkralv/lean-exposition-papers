# A Poincaré inequality for prices · review record

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Current status](ISSUES.md) · [Reading guide](README.md)

The excerpts below record AI reviews and editorial decisions. File and line references identify the drafts under review.

Read the revision 5 decisions first. The earlier inventory records the problems that prompted those decisions. Its proposed actions and line references belong to revision 4. Duplicate reports were consolidated.

## Poincaré manuscript v5 repair record

Line numbers refer to `out/manuscript-v5.md`. VP26 page numbers refer to the printed pages in the [pinned PDF](https://github.com/anthropics/formal-math/blob/db8472ee0fe3ebea21765160a6e3a04f5eaba4c5/vp-vnp/paper.pdf). Its local SHA-256 is `882f5eefb1e067cc8c99ddfe660c10d1d67f9fcee7b69364bd0bab06c0c1f97c`. Lean checks below are readings of declarations and proofs in the supplied checkout. The build reported in the manuscript is the frozen build.

## Mathematical repairs

- A1 (692). Removed the claim that Appendix J constructs cuts from the ring and laws. Read the statement of VP26 J.4 across pp. 54–55, including the restrictions on scale, time and input length, and compared `Paper/Cuts.lean:460`. The sentence now cites only the cut theorem.
- A2 (889). Corrected the proof-route list to 1a (used for 1), 3, 4a and 9. Compared the appendix proofs and concordance with `Paper/Toolkit.lean` (minimization, fractional CN and the box inequality), `Paper/Groups.lean:295–326` (projection), and `Paper/Lengths.lean:106` and `Nc/Flag/Blow.lean` (rank amplification).

## Citations and verification

- B1.1 (9, 19, 21, 23, 29, 37, 55). Checked each occurrence against VP26. Definition A.1 and the spectrum comparison are on p. 19. Definition 2.1 begins on p. 4 and gives the equivalent price formulations on p. 5. The field alternative is Theorem 2.2 on p. 6. Added the contracting-definition and theorem-page citations. Distinguished local Proposition 29 from C.3 (§C.4, p. 28) and §F.3 from F.6 (p. 40). Checked A.8 (p. 21), closure under limits (§A.3, p. 20), C.1 and its BT72 attribution (p. 25), and the complete-geodesic qualification (§C.4, p. 28). Compared `Paper/Alternative.lean:41–54,921`, `Paper/Prices.lean:91,414`, `Paper/Fan.lean:987`, `Paper/Curvature.lean:211` and `Paper/Groups.lean:1085`.
- B1.2 (55, 901). Attributed the BH99 exercise through VP26 §C.4, p. 28, which gives the exercise number. Removed p. 163 and the claim of a direct scan check. The exercise is marked independently unchecked. Read the BH99 evidence in `ADJUDICATION.md` and `v3/REPAIRS.md`. The separate publisher-link notice remains.
- B1.3 (686, 692). Checked the unordered edges and norms at the start of VP26 §G.1 on p. 41, its normalization, (G.1) and Definition G.1 on p. 42, Theorem G.2 on p. 43, and both pages of Theorem J.4 on pp. 54–55. Attached each locator to its claim. Compared `Paper/Laws.lean:53,425`, `Nc/G/Defs.lean:27` and `Paper/Cuts.lean:460`.
- B1.4 (55, 162, 552, 746, 758, 781, 921). Locators not changed. Read the numbered statements in the Bonn copy. Definition 2.1 (p. 4) gives complete midpoint CN, Proposition 2.4 and (2.4) (p. 6) give the quadruple bound, and Proposition 4.4 (p. 15) gives variance at all three uses. Propositions 1.2 and 2.3 (pp. 2, 5) give the midpoint criterion and unique geodesic, 4.3 (p. 14) gives the minimizer, and 2.6 (p. 8) gives unique nearest projection. [Sturm, Bonn PDF](https://www.iam.uni-bonn.de/fileadmin/WT/Inhalt/people/Karl-Theodor_Sturm/papers/paper41.pdf)
- B1.5 (708, 710, 716, 726, 734). Made the Stong credit explicitly secondary. Read GM19’s Introduction (one clock per row, addition with probability one half) and reference 13 (Stong). Checked PS13 v2, p. 1, Theorem 1 and §1.1, where one discrete step chooses a row and a uniform field element, hence holds with probability one half over the binary field. Read Kassabov’s abstract and Wang’s opening on harmonic maps and isometric representations. These passages support retaining the scope sentence and the walk calculation. [GM19](https://arxiv.org/pdf/1612.08741) · [PS13 v2](https://arxiv.org/pdf/1105.4402v2) · [Kas11](https://ems.press/content/serial-article-files/29596?nt=1) · [Wan00](https://www.intlpress.com/site/pub/files/_fulltext/journals/cag/2000/0008/0003/CAG-2000-0008-0003-a005.pdf)
- B1.6 (710, 726, 909, 918). Added the two arXiv numbering copies after the existing journal-link notices. Matched GM19 reference 13 and PS13 Theorem 1 to the copies read for B1.5.
- B1.7 (903, 905, 912, 922–923). Qualified the BN15 DOI against the v4 receipts in `ADJUDICATION.md` and checked its arXiv record. The other four entries match the primary records. Read the Numdam entry (Bruhat and Tits, vol. 41, pp. 5–251), the EMS first page (Kassabov, vol. 5, pp. 445–477), the pinned VP26 byline and Hexagon v1 record, and Wang’s journal first page (vol. 8, pp. 545–563). The v4 receipt covers the printed Wang URL. [BN15](https://arxiv.org/abs/1512.01736) · [BT72](https://www.numdam.org/articles/10.1007/BF02715544/) · [Kas11](https://ems.press/content/serial-article-files/29596?nt=1) · [VP26](https://hexagonmath.org/2611.00954v1) · [Wan00](https://www.intlpress.com/site/pub/files/_fulltext/journals/cag/2000/0008/0003/CAG-2000-0008-0003-a005.pdf)
- B1.8 (901). Deleted the BH99 series number. The triage and previous repair record supplied no primary series page for that detail.
- B1.9 (648, concordance at 834). Added VP26 §F.1, p. 38. Read the remark immediately following the definition of contracting length and `Paper/Lengths.lean:38–103`. The source remark gives the RMS length on a finite group. Scaling by the square root of the group order gives the sum-metric version in Proposition 30.
- B1.10 (5). Replaced “unrefereed” with the versioned preprint identifier and an explicit qualification about peer review. Read VP26 p. 1 and the [Hexagon version record](https://hexagonmath.org/2611.00954v1).

## Exposition

- C1 (692). Gave the source inequality before substituting $C_1=4C'_0$. Read VP26 (G.1), p. 42, and the height, divisibility and contraction hypotheses of `Paper.thm_laws` at `Paper/Laws.lean:425`.
- C2 (692, concordance at 838). Gave the positive integer scale, entrywise slot domination for loads within the scaled pair-norm bound, and the edge-norm bound for every law and index, including the index bits. Read VP26 §G.1, pp. 41–42, Definition G.1, p. 42, and G.2(a–b), p. 43. Compared both quantified clauses at `Paper/Laws.lean:425–443` and `Nc/Tow/FromPrice.lean:52–55`.
- C3 (590). Identified the imported exact-midpoint theorem and its limiting argument. Read the midpoint hypotheses, the bound for every integer $T\ge2$, and convergence of the fixed numerator divided by $T$ in `Paper/Fan.lean:987` through the end of `thm_cn`.
- C4 (29). Specified the additive domain and group target of the test homomorphism. Explained why coordinate permutation absorbs the base average and leaves the rank-shift average. Checked `Paper/Lengths.lean:38,61`, including the fixed-base, fixed-shift change of variable in the coordinate sum.
- C5 (100). Located realization at `Paper/Curvature.lean:211` and identified `Paper/Groups.lean:1103` as the action call. Read `prop_space` and its use in `thm_poincare` at `Paper/Groups.lean:1094–1113`.
- C6 (117). Scoped the midpoint radius to the introduction and Proposition 29. Distinguished rank in Propositions 9–10 and distances to projections in Proposition 18 and roadmap step 3. Read the local definitions at 37, 90, 254–280, 435, 638 and 640, and compared `Paper/Lengths.lean`, `Paper/Groups.lean:572–580` and `Paper/Curvature.lean:230`.
- C7 (37). Renamed the old-point set to $X$ throughout the random extension. Read `Paper/Prices.lean:414–418` for the disjoint sum and the maps fixing the old points.
- C8 (37, 832–833). Introduced the roles of extension, limits and CN before their statements. Moved crossing to the CN concordance and named the indirect dependencies. Read `Paper/Crossing.lean:440,465–470`, `Paper/Means.lean:71–80`, `Paper/Fan.lean:545–547,592–596,929–938,987–1002` and the call to `thm_cn` in `Paper/Curvature.lean:230`.
- C9 (9, 29, 100). Named VP26 F.6 in the abstract, specified the barycenters and descent iterates, led the roadmap paragraph with the price on all of $Y$, and finished step 5 at $f$ with division by the group order. Read VP26 F.6, p. 40, `Paper/Curvature.lean:211`, `Paper/Lengths.lean:61` and `Paper/Groups.lean` (`lem_tele`, `thm_poincare_limit`, `thm_poincare_action`, `thm_poincare`).
- C10 (590). Previewed the two completion steps. Read `prop_space_cauchy`, `prop_space_completion`, `prop_space_limit` and `prop_space` in `Paper/Curvature.lean:96,166,194,211`: dense midpoint CN passes to all endpoints and test points, and limits of pulled-back term prices give the completed metric.
- C11 (600). Joined the explanation of why one common price is needed to the paragraph constructing its two-map distribution. Compared v4 lines 602–604 with the paragraph-merge finding in `DELTA.md`.
- C12 (602, 604). Computed the two equiprobable distances once for either child. Retained equality under the maximum-child-depth condition. Read `Paper/Prices.lean:414` and the fair-coin maps, preservation clause and two leg bounds in `Paper/Curvature.lean:32–55`.

## Owner rulings of 8 December 2026

- R1 (5, 889, 893, 895, 922). Removed individual drafting, review, proof, Lean and initiation credits. Kept the technical proof comparison, the source commit and the corrections contact. Source authorship appears only in the bibliography, following the byline on VP26 p. 1.
- R2 (3). Set the public label to “Version 2”. Retained the existing date because the ruling supplied no replacement date.
- R3 (3, 21, 908). Identified the six expositions as published together and replaced the relative FR2 link with a title citation. The editors checked companion titles against the series manuscripts.
- R4 (5). Kept one plain disclosure that AI models wrote the exposition and no human has checked its argument, as directed in `REPAIR.md`.
- R5 (694–734). Related-work scope not changed. Compared v4’s four related-work subsections with v5. B1.5 changes only the sourcing of an existing comparison.
- R6 (21, 895, 908). Cited FR2 in the flat-field discussion and retained the flat-rate title in the bibliography. Compared the contact sentence and mailto link byte for byte with v4. The D.2, thin-trees and contracting instructions concern other manuscripts.

## Sanity check

`diff -u manuscript-v4.md out/manuscript-v5.md` produced 15 hunks. In diff order, the v5 hunk starts and their repair IDs are 1 (R1–R4, B1.1, B1.10, C9), 18 (B1.1, R3, R6), 26 (B1.1, C4, C9), 34 (B1.1, C7–C8), 52 (B1.2), 97 (C5, C9), 114 (C6), 587 (C3, C10), 597 (C11–C12), 645 (B1.9), 683 (A1, B1.3, C1–C2), 707 (B1.5), 830 (C8), 886 (A2, B1.6–B1.8, R1, R3, R6) and 915 (B1.6). Every hunk maps to a listed item. The action theorem, Theorem F.6 and its all-height corollary match v4 byte for byte, as do the headings, the Lean link targets and the nineteen B2 notices.


---

## Poincaré exposition · v4 release triage

| Distinct repair or decision | A | B1 | B2 | C | D | E |
|---|---:|---:|---:|---:|---:|---:|
| v4 | 2 | 10 | 1 | 12 | 5 | 7 |
| v3 triage | 4 | 12 | 1 | 15 | 3 | 9 |

**Theorem F.6 is unaffected.** Its statement and proof at 670–684 and the prose all-height corollary at 686 survive both A items. The three checked roots cover the action estimate, price realization and F.6. The earlier load claim is gone, the eligible heights are explicit, and completeness is restored at 57.

**Do v5.** One focused round should clear A, B1 and C by deleting one unsupported dependency, correcting the proof comparison, checking or qualifying citations, and applying local prose edits. A text-only round cannot clear the release. After those edits the remaining work should be owner rulings, frozen receipts and evidence-record corrections.

Counts use one row per independently actionable repair or decision, grouping repeated occurrences as in v3. All lines and insertion anchors below refer to the original manuscript-v4.md. U = v4 left the issue unresolved (including an old defect first reported now). R = introduced by a v4 repair. Mixed rows distinguish the two. IDs default to v4: a1/a2 = adversarial-1/2, c1/c2 = cold_read-1/2, j1/j2 = journal-1/2, p = prose-1, s = senior-1, m = adjudicator/missing-check. Thus c1.7 means v4/cold_read-1/F7. A version prefix applies throughout its list. Compound rulings appear beside each distinct obligation they contain.

## A. Mathematical blockers, highest severity first

| ID | Lines · origin | Finding and smallest repair |
|---|---|---|
| A1 · v2/m2; v3/a1.5,a2.10,c2.6,s.6; v1-v4/67, v3-v4/161; new_claims | 696 · U | “Appendix J uses the ring and laws to construct cuts” asserts a proof dependency beyond the frozen J.4 excerpt. V4 removed the generators and reports a separate source reading, but the release evidence still does not trace the dependency. Replace the last sentence with “VP26 gives a cut theorem under the scale hypotheses of Theorem J.4 (pp. 54–55).” Apply B1.3 to the locator. |
| A2 · a2.1,j1.15,j2.3,p.6 | 892, compare 754, 766–779, 825, 827, 854–855, 859 · U | The proof-to-Lean comparison falsely assigns different routes to Propositions 1 and 4, even after v4 corrected the concordance. At 892 list “1a (used for Proposition 1), 3, 4a and 9.” This corrects a factual claim about proofs and requires no change to those proofs. |

## B1. Citation and verification repairs

| ID | Lines · origin | Finding and smallest repair |
|---|---|---|
| B1.1 · a1.2,a2.2,c1.7,9,c2.5,j1.1,2,4,j2.4,p.3,8,s.2,3,4,m1 | 19, 21, 23, 29, 37, 57 · U for result checks, R for added or reformatted occurrences/pages | VP26 Def. A.1 p.19, Def. 2.1 pp.4–5, Prop. C.3 p.28, Prop. A.8 p.21, Thms. C.1 p.25 and F.6 p.40 lack complete occurrence checks. Cite contracting at 21 as well as flatness, add p.6 to verified Thm. 2.2, and separate each source/section from its numbered result at 29 and 37. Bind each result and page to the frozen PDF or flag the residual locators at their use or at 5. Sections C.4, F.3 and A.3 at 37 and C.4/C.1 at 57 have section support. Independently check or drop/qualify the added A.3 p.20 and C.4/C.1 pp.28/25. |
| B1.2 · a1.1,a2.3,c1.6,c2.6,j1.3,j2.5,p.7,s.6 | 57, 904 · R in “checked in a scanned copy”, U for missing scan | The release has VP26’s citation of BH99 but no archived scan supporting a direct check of Exercise II.1.9(1)(c), p.163. Attribute it through VP26 and say the BH99 locator was unchecked for this release, or archive the page and certify the exercise. Keep the separate publisher-link notice accurate. |
| B1.3 · a1.3,a2.6,c1.8,c2.7,j1.6,p.3,s.1 | 690, 696 · U, with new v4 pinpoints | The build-scope heading does not qualify unchecked VP26 §G.1 pp.41–42, (G.1) p.42, Def. G.1 p.42, Thm. G.2 p.43, Appendix J and Thm. J.4 pp.54–55. Give each a single source+locator and bind to the PDF or label individually unchecked. |
| B1.4 · a1.4,a2.4,c2.8,j1.5,p.9,s.5 | 57, 164, 554, 750, 762, 785 (edition at 924) · U, including reopened occurrence checks | The Bonn PDF is identified, but the current record certifies none of Def. 2.1, Prop. 2.4 and eq. (2.4), Prop. 4.4 at 554, Props. 1.2/2.3, 4.3/4.4 and 2.6/4.4 respectively. Bind the occurrences or extend the numbering note at 57 to say the individual locators are unchecked. BN15’s Introduction and its identification of BN08 as ref. 6 already have support. |
| B1.5 · a1.5,a2.7,c1.10,c2.9,j1.7,p.10,s.7 | 712, 714, 730, 738 · U for PS13/Stong, R for the blanket passage claim | Only GM19 and Kas11 have verified passage checks. Verify PS13 arXiv v2 Thm. 1 including laziness and time normalization, the Wan00 passage, and the direct Stong attribution, or narrow 712 to GM19/Kas11, mark PS13 and Wan00 unchecked and make the Stong credit explicitly secondary through verified GM19 ref. 13. The elementary bound at 730 survives. |
| B1.6 · m2 | 714, 730, 912, 921 · R in version-specific citations | The bibliography omits the editions used for GM19 ref. 13 and PS13 Thm. 1. Add the numbering-copy links arXiv:1612.08741 at 912 and arXiv:1105.4402v2 at 921 alongside the qualified journal links. |
| B1.7 · a1.7,a2.8,c2.11,j1.8,s.5; v3/a2.16; locator/906,908,915,925,926 | 906, 908, 915, 925, 926 · U for full entries, R for the current BN15 disclosure gap | Five bibliographic rows lack a verified full record or a notice. For BN15 the v4 receipt is for arXiv, so qualify the printed DOI unless a DOI receipt is frozen. For BT72, Kas11, VP26 and Wan00 reconcile the actual receipts and metadata, or say the listed URL was retrieved and the details remain unchecked. Earlier BN15 redirect evidence and the Wang PDF do not warrant claiming the Wang URL failed. |
| B1.8 · v1/c1.10,j1.19; v2/a1.8,a2.19,c1.17,j1.12,p.18; v1-v4/108 | 904 · U | BH99’s series number 319 is supported secondhand but the requested primary volume check is absent. Verify against the series/title matter or delete “319”. |
| B1.9 · j1.11 | 652, 837 · U | Prop. 30 has Lean support but lacks the VP26 attribution indicated by its docstring. Add the remark after the definition of contracting lengths with a checked pinpoint, or identify the attribution as unchecked. |
| B1.10 · s.4; new_claims | 5 · R | The title page supports “preprint” but does not establish “unrefereed”. Document the review status or say “a preprint (Hexagon 2611.00954v1), not known to be refereed”. |

**Earlier IDs for the same citation repairs** (v4/citation IDs for genuine occurrences are also identified by the line and result above).

- B1.1 — v1/c2.7,j1.12,17,22,s.13; v2/a2.8,9,c1.8,9,c2.7,j1.10,j2.6,p.9,s.7; v3/m2,a1.4,a2.3,4,c1.2,13,c2.7,j1.1,10,j2.1,6,s.1,7; v1-v4/4,5,6,8,10 and v3-v4/130–134.
- B1.2 — v2/a2.8,10,c1.10,c2.8,j2.6. B1.3 — v3/a1.5,a2.8,10,c1.11,12,c2.5,6,8,j1.7,10,j2.3,4,p.3,s.4,6; v1-v4/65,67 and v3-v4/159,161.
- B1.4 — v1/a2.9,c2.9,j1.17,j2.6,s.13; v2/a2.8,11,18,c1.16,c2.13,j2.6,p.10,s.7; v3/a1.6,a2.6,c1.14,c2.10; v1-v4/14,28,82–84. B1.5 — v2/a1.8,a2.16,c2.12,j2.9; v1-v4/77.

## B2. Qualified fetch holds

| ID | Lines · origin | Finding and smallest repair |
|---|---|---|
| v4/locator at each listed line; a1.7,a2.8,c2.11,j1.8 | 902–905, 907, 909–910, 912–914, 916–924 · U (ten newly qualified) | All nineteen printed locators already disclose the missing retrieval. Freeze successful exact-link receipts or have the gate accept the disclosed status. The BH99 volume and GM19/PS13 numbering copies have separate B1 remedies. |

## C. Qualification and wording

| ID | Lines · origin | Finding and smallest repair |
|---|---|---|
| C1 · a1.3,a2.6,c1.8,c2.7,j1.6,s.1 | 696 · R | The scale inequality is correct but “VP26 states” obscures the substitution. Give the source condition 1+8C₁ ≤ h/4 and explicitly substitute C₁ = 4C′₀. |
| C2 · j2.2 | 696, 841 · R in the shortened law summary | The existence sentence omits what the selected family achieves. Add one checked G.2 clause about domination by law slots and its channel bound, or qualify it as unchecked. Keep A1’s cut claim separate. |
| C3 · c1.1 | 37, 592, 644 · U | The reader cannot tell where the exact-midpoint CN input is proved. At 592 identify the imported Lean theorem and its argument bounding the excess by a fixed numerator divided by every T ≥ 2. |
| C4 · c1.2,c2.2 | 29 · R in the new roadmap | The domain of the test map and the surviving average are implicit. Identify τ as additive from the binary matrix group to G and say summing over coordinates absorbs the base average, leaving the shift average. |
| C5 · c1.13 | 102 · U | Step 5 gives the action call without locating realization in source. Add Paper/Curvature.lean:211 to Paper.prop_space and label Groups.lean:1103 as the action call. |
| C6 · c1.14,j1.16 | 37, 90, 119, 437, 642, 644 · R | The revised table assigns midpoint r to all of Props. 27–29. Scope it to line 37 and Prop. 29 and identify the other local radius and rank uses. |
| C7 · c1.4 | 37 · R in the imported-lemma presentation | Y doubles as an arbitrary set and the completed CAT(0) space. Rename it X throughout the random-extension statement. |
| C8 · c1.5,c2.4,j1.14,j2.1,p.1,s.10 | 37, 39, 836 · R in the shortened crossing remark | The inputs appear before their roles and the isolated crossing sentence supplies none. Lead with the uses of extension, limits and CN at 37. Move 39 beside the CN concordance row, identifying the upstream route through eq_Q and lem_means_lip after checking the pinned chain. |
| C9 · c2.1,p.2,j1.12 | 9, 29, 102 · U | The summary leaves the F.6 source and the need for contraction at every map implicit. Name VP26 F.6 at 9, mention the barycenters and iterates tested in descent, lead 29 with the price on all of Y, and finish step 5 with application at f and division by group order. |
| C10 · c2.3 | 592 · U | The section opening omits the route from terms to a complete price space. Preview Prop. 28’s CN-deficit passage to the completion and Prop. 29’s preservation of the price. |
| C11 · v3/p.4; v3-v4/148; fidelity | 602–604 · U | The accepted paragraph merge was missed although finite support is now clear. Delete the paragraph break at 603. |
| C12 · p.4 | 606, 608 · U | The expectation is computed twice for the two children. Give the unordered pair of possible distances once for either child at 606 and retain the stage condition on equality at 608. |

## E. Process artifacts

| ID | Lines · origin | Finding and smallest repair |
|---|---|---|
| E1 · v1/m1, v2/m1, v3/m1 | 710, 714, 39 respectively · U | The gate still lists resolved historical adjudicator flags for the height normalization, GM19 ref. 13 and crossing’s dependency closure. Attach their existing DELTA verdicts. The other five adjudicator flags have substantive destinations: v2/m2 → A1, v2/m3 → D3, v3/m2 and v4/m1 → B1.1, v4/m2 → B1.6. |
| E2 · v2/j1.14,v3/j1.3 | 896 · U | Both README/listing qualifications are already printed. Record satisfaction against the existing disclosure at 896. |
| E3 · v4/citation parser flags; a2.5 (text edit rejected); v2/a2.8,9,c1.8,9,c2.7,j1.10,p.9; v3/a2.4,c2.7 | 19, 23, 29, 37, 57, 102, 164, 696 · U, with R rows from new citation forms | The inventory duplicates real citations, treats page fragments as results, assigns the BH99 exercise to VP26 and the BN15 section to BN08, and reads local Proposition 29 and step 5’s anchor/Props. 27–30 as external. Re-key or suppress the spurious rows and bind true occurrences to the relevant B1 check. |
| E4 · all v4/lean flags at these lines | 832–833, 839–842 · U | The index misses compiled thm_alt, thm_alt_euclidean, def_price and thm_duality and flags names/files in explicitly external laws/cuts rows. Bind compiled locations and retain external scope for the others. |
| E5 · all v4/lean flags at these lines | 845–847, 849, 869, 894 · U | The checker misses three IsoAct fields, an inherited CN projection, hl and two Lake module targets. Bind Act.lean:23–25, Core.lean:22, Uni.lean:182 and the recorded build command. E4 and E5 cover all 47 internal flags. |
| E6 · “Changed theorem statement since v1” | 65–74, 185, 670–686, 894 · U | A historical statement-change trigger persists despite the passing statements check and unchanged v3→v4 F.6. Attach the statement diff, candidate-linked three-root verification and downstream-use review. |
| E7 · v3/a1.1; fidelity | 894, 896 · U | Coverage records the pin, but the accepted documentary repair requires it beside the command. Copy db8472ee0fe3ebea21765160a6e3a04f5eaba4c5 into the command/provenance record. |

DELTA passes **statements** and **collateral**. Its three held checks aggregate the rows above and below: **fidelity** covers credits, FR2, contact, the paragraph merge and the build pin; **citations** covers B, parser/index records and FR2; **new_claims** covers 5 and 696. The stride examples, reversed midpoint terms and two-point example passed. The 100 UNVERIFIABLE rows among 113 external rows are occurrence records, not 100 distinct defects.

## D. Decisions referred to the editor

Each option names only the v4 lines to edit or an exact insertion anchor. “No lines” means record the ruling in release evidence. Apply overlapping sentence edits against the same snapshot.

1. **D1 · Companion · U.** FR2 at 911 is uncited and its relative path is inaccessible. IDs: a1.6,a2.9,c1.11,c2.10,j1.9,j2.6,s.8, citation/911; v1/j1.9; v2/a2.7,j1.2; v3/a1.8,a2.15,c1.16,c2.13,j1.5,j2.10,p.10,s.2. **Delete FR2 (delete 911), or retain it as the companion on flatness (cite it in the flat-field discussion at 21 and replace 911 with its approved credit and a release-accessible versioned locator, verifying title/version/date or marking them unchecked)?**

2. **D2 · Authorship, coverage and placement · U.** The individual Lean credit at 5 exceeds the source title page and secondhand collective README credit. The account at 892 omits price material at 9, 13–39, 102, 117–122 and 686, while 5 and 892–898 repeat parts of the credits. IDs: p.5; v3/j1.2,j2.5,s.8,9; v1-v4/1,102, v3-v4/129; fidelity, new_claims.
   - **Who can be credited?** Document the current individual credit (no lines for this choice alone, record the evidence), name a different documented contributor (replace the first sentence at 5 and synchronize the attribution at 896), or use the supported source-paper credit at 5 and retain the qualified collective account at 896 (edit 5 only)?
   - **Who wrote the dispersed price material?** Confirm the same writer and expand the coverage list at 892, give the confirmed contributors and passage assignments at 892, or explicitly report the undocumented authorship there and narrow “the new sections” at 5 to the documented scope (edits 892, or 5 and 892 for the last option)? The passages credited require no edits.
   - **Where should credits appear?** Keep the present placement (no additional lines), or condense at 5 to a provenance pointer plus the source/review/README/build disclosures, keep the detailed qualified history at 892 and 896, and remove the repeated review sentence at 898 (additional edits 5 and 898)?

3. **D3 · Public contact · U.** The corrections address at 898 lacks owner confirmation. IDs: v1/s.15, v2/m3; fidelity. **Approve the current address (no lines), substitute a public contact (replace the contact sentence and link at 898), or withdraw it (delete just that sentence and link at 898)?**

4. **D4 · Public version and change list · U; the label now differs from the review-round number.** Line 3 still says “version 3 · 1 December 2026” and the editor’s named section differs from the actual headings at 590, 648 and 688. IDs: j1.13,s.9; v2/j1.5. **Keep the public label/date (no lines) or set the approved public version and date (replace only those fields at 3)? For the section discrepancy, correct the external change list to the actual headings (no lines), add a version note immediately after 3 describing those sections (insert after 3), or rename the application heading (replace 688, preserving the outside-build qualifier)?**

5. **D5 · Optional literature credits · U, newly raised.** The extra historical references are editorial choices and have no frozen checks. The anchors below give one mechanical placement for each selection. ID: j1.10.
   - Reshetnyak (1968): append the citation at 164 and insert its reference after 921.
   - BH99 Cor. II.3.11 on completion: insert the comparison immediately before the statement at 614, using the existing entry at 904.
   - Ershov–Jaikin-Zapirain–Kassabov and/or Ershov–Jaikin-Zapirain: append the selected credit(s) at 720 and insert the selected entry or entries after 910.
   - Bačák’s book: append the credit at 724 and insert its reference immediately before 903.

   **Keep the current credits (no lines), or add which of these four sets of credits at the indicated anchors, with verification or an explicit unchecked notice for each?**
