# Erdős 126 · four proofs · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 24 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 155, 193–204, 999 | Part V drops a factor of $r$ in each square-root budget comparison. H:739 and 844–865 give $S_O\le rT_{\mathrm{tr}}$ and $n\operatorname{tr}U_p\le3S_O$ for each $p$, hence $nT_{\mathrm{tr}}\le3rS_O$. For $A=\{1,2,4\}$, the only mixed blocks have side sizes $2,1$ modulo 3 and $1,1$ modulo 5. Thus $S_O=4\log3+2\log5&gt;T_{\mathrm{tr}}=3\log3+2\log5$, and $T_{\mathrm{tr}}&gt;S_O/3$. The proof at 204 uses both factors. | CONFIRMED |
| D02 | DEFECT | 72–146, especially 81, 93–103, 115–128 | The lead propositions rely on definitions the assembly omits. Line 72 supplies aliases and lines 108–110 and 128–146 describe properties. H:897–908, 1528 and 1972–1992 specify the residue, mixed orbits and baseline. The baseline requires a **common** self-opposite class, as residues 0 and 2 modulo 4 show. | CONFIRMED |
| D03 | DEFECT | 925, 961–973 | C2 writes $e\ge0$ in an integer divisibility test, and C7 gives $r&gt;0$ without specifying the integer domain needed for rounding. Read as a real parameter, $r=0.49$ with $T=4,Q=1,a=2,b=(1),p=3$ gives a singleton ball and $4r^2&lt;1$. C8–C10 use $r=\lvert S\rvert$. C:275, 307–309 and 366–379 use natural parameters. | CONFIRMED |
| D04 | DEFECT | 1151 | The cited Alon–Solymosi Corollary 10 uses the full sumset. Its proof applies Theorem 9, which only requires off-diagonal group membership and the rectangle condition. For the rank-at-most-two sum matrix the rectangle difference is $-(x-y)(x-z)$, nonzero because both $y$ and $z$ differ from $x$. Theorem 9 with $D=3$ therefore gives a bound depending only on the number of sum primes for the restricted-sum setting. The cubic proof supplies the polynomial estimate through a different matrix. Alon–Solymosi, Definition 8, Theorem 9 and Corollary 10 | CONFIRMED |
| I01 | IMPRECISION | 9, 199, 242–250, 264–298, 999 | Part V omits the exact overlap of H and E. On the same positive integer input, H's off-diagonal count of common self-opposite levels at $p$ is $\min(v_p(\lvert a-b\rvert),v_p(2a))$, which equals E's $\gamma_p(a,b)$. The H cutoff includes those levels because they divide the sum. Both opposition diagonals are zero. E1 also gives nonnegative laminar blocks with both signs, and E2 gives strict signed negativity off the diagonal and conditional negativity of opposition. These are H8's hypotheses for $n\ge2$, so the exposition can apply H8 to E's families for $n\le3r^2$. E's archived proof uses pruning. F shares signs and valuation accounting and uses positivity and height recovery. H:811–825, 1972–1992, 2122–2133. E:2337–2347, 2664–2674, 2832–2888 and 3021–3035. | CONFIRMED |
| I02 | IMPRECISION | 256–259, 290–298, 900–906, 965–969, 999 | E's opposition and C's denominator measure the same excess on positive integers. With $a=gx,b=gy$ and $\gcd(x,y)=1$, the reduced denominator of $2a/(a+b)$ is $(x+y)/\gcd(2,x+y)$. The gcd is 2 exactly when both reduced inputs are odd, equivalently $v_2(a)=v_2(b)$. Thus $v_p(d_{\mathrm{den}})=\lambda_p$ and $\log d_{\mathrm{den}}=\kappa=O$, including the diagonal. E:2337–2347, 2664–2674 and 2832–2844. C:74, 454–458 and 675–701. | CONFIRMED |
| I03 | IMPRECISION | 1010 | The figures 174 of 234 omit the name filter. The earlier round-2 record supplies the figures. Adversarial-astra reproduced them by traversing types and bodies from E:3053, including the root and traversing internal names, then counting thmInfo entries with Name.isInternal = false. Counting all thmInfo entries instead gave 251 of 323. The 3,058 lines measure local source size. | CONFIRMED |
| I04 | IMPRECISION | 943, 1117 | The C3 concordance lists integer_power_tax (C:291) alongside the actual proof. That lemma assumes $z&lt;Q^m$ and gives a strict conclusion. denominator_ball_tax proves the weak inequality directly at C:338–363. Equality can occur for $m=1,Q=1,a=2,b_1=1,p=3,e=1$. | CONFIRMED |
| I05 | IMPRECISION | 979–983 | C9's last sentence already says “Distinct inputs.” The transition from injectivity on values to counting an indexed family deserves an explicit hypothesis. C:579–581 requires Function.Injective b, and C10 already uses a distinct positive family. The bound 15 counts numerator-denominator slots. Exactly seven reduced fractions meet the conditions. | CONFIRMED |
| I06 | IMPRECISION | 295–312 | The difference valuation in the E2 proof requires $i\ne j$. “For $i=j$ both sides are 0” follows the signed inequality, although it refers to the opposition identity. E:2832 handles all pairs for opposition, and E:2848 requires $i\ne j$ for the signed comparison. | CONFIRMED |
| I07 | IMPRECISION | 440–461, 469–472, 1006, 1145 | The degree-eight label is accurate for E:1983, 2976 and 3021. The displayed count with $t=64(s+1)^4$ gives $st+4s(st+1)\le320(s+1)^6+4(s+1)$ in the large branch and $128(s+1)^4$ in the small branch. End note 1145 correctly derives $324(s+1)^6$. Readers encounter the degree-eight conclusion without a pointer to this sixth-power consequence. | CONFIRMED |
| I08 | IMPRECISION | 5–9, 43–45, 1133–1141 | The first page gives the asymptotic question before the known logarithmic scale. E:319–324 formalizes the positive-set bound $\lvert A\rvert\le2^r$ used at 1137. The interval $A=\{1,\ldots,n\}$ gives $f(n)\le\pi(2n-1)$ and illustrates the remaining gap. The bibliography has the related 1977 diagonal formulation, while the referee gives Er95c, Er97 and Er97e as leads for direct sources for the later question. Those leads still need problem-level pinpoints. | CONFIRMED |
| I09 | IMPRECISION | 11, 1001–1010, 1165–1175 | The introduction credits the initiator, writing pipeline, benchmark and Lean proofs, and states the reading restriction. The referee brief also states that the text received no human editing. The verification distinction is clearer at 1010 than at the introduction. The pinned comparator.json selects the root through Solution.lean's E import, and the reviews report separate resolution checks. | CONFIRMED |
| I10 | IMPRECISION | 11, 72, 1167–1175 | The bibliography points to a results index but does not identify each source exposition or map the reused parts to its released version. The supplied H, E and F records name version 2, and the reuse ledger identifies the 40 blocks. The referee reports the OpenWitness handle @remainder and asks for the title of post 13118. The date and same-proof identification come from the ruling and drafting record. | CONFIRMED |
| I11 | IMPRECISION | 1139–1141 | “Part III” can be read as the manuscript's Part III. The $4r+1$ estimate is GST III, §6, Lemma 2 and uses the displayed large prime-to-$S$ condition. The determinant imposes mutual-entry clearing in addition to conditions on the two translates. GST III, Lemma 2 | CONFIRMED |
| I12 | IMPRECISION | 925, 941, 1224 | Neukirch's Proposition (3.8) supports the unit argument by reduction modulo the maximal ideal. The prose uses the unequal-norm rule, which follows directly from the strong triangle inequality and appears in C:257 as padicNorm.add_eq_max_of_ne. Neukirch, Chapter II, §3 | CONFIRMED |
| S01 | STYLE | 5–11, 17–68, 1014–1046 | The abstract describes all four methods and gives their exponents. The numerical capacity bounds appear later. The union quantifier is clearer at 17–24 than at 5. The Lean signature arrives before the mathematical transfer, and the valuation and form rules arrive before readers know which comparisons they drive. | CONFIRMED |
| S02 | STYLE | 898–983, 1153–1155 | The cubic proof motivates its ingredients in reverse order. The maximum $T$, the two branches and the cover appear after readers encounter clearing and transport. C:307, 366–379, 492–537 and 635–672 confirm the count balances $p^{e(m-1)}\le Q\le T^r$ against the cutoff and multiplies the $4r^2$ ball bound by at most $2r$. The normalized matrix has unit diagonal and symmetric denominators, and need not itself be symmetric. | CONFIRMED |
| S03 | STYLE | 150–204, 314–461, 600–847 | The links between estimates come after the proofs that need motivation. H6–H8 use two-copy matching for the reverse trace comparison. E5 and E7 use the original diameter to set the Gram diagonal scale after pruning. F7–F16 select the same anchors whose height recovers $H$. The $r+2$ choice survives one collision and leaves more affine values than primes. H:272–352 and 844–865. E:1531, 1822 and 1934–1978. F:1121–1186 and 1339–1394. | CONFIRMED |
| S04 | STYLE | 43–51, 72–103, 248–254, 341, 368, 420, 494–498, 524, 925–983 | Local aliases and collisions slow reading. $V$ changes from a signed kernel to the index set in Part II's legend, $1_E$ arrives before an indicator gloss, and several aliases such as $M_{\mathrm{eng}}$, $t_{\mathrm{pr}}$ and $d_{\mathrm{\gcd}}$ do little work. $\epsilon_p$ is a valuation at 2, while $\varepsilon_p(x)$ is a sign in the F text. | CONFIRMED |
| S05 | STYLE | 72, 153, 199 | The old section headings are absent. Line 72 already maps Section 2 to H2 and Section 3 to H3. The references resolve through that legend and can still cost a lookup. | NOT CONFIRMED |
| S06 | STYLE | 26, 39, 62–68, 108–110, 174, 280–389, 514–895, 900–995 | Repeated proof labels, staged transitions and post-display recaps give routine calculations the same emphasis as the main steps. At 286, “by factoring” starts a sentence in lower case. C2's result follows by taking the multiplicative norm of C1's product with $n(n-1)$ factors counted with multiplicity. C:108 and 164 give the identity and the formal norm estimate. | CONFIRMED |
| S07 | STYLE | 39, 233–236, 463–484, 864–895, 991–995, 1001–1127 | The common transfer is already proved at 39. Repeated wrappers, signatures, statistics and module introductions compete with the requested comparison. H:2337, E:3053, F:1523 and C:832 still warrant route-specific locators. | CONFIRMED |
| S08 | STYLE | 1131, 1155–1161, 1177–1229 | The end notes mix comparisons that explain proof steps with catalogues and general analogies. The $(1,5,9)$ example explains why a prime may depend on the tested point, and E6 exhibits the polynomial behind the spherical-code comparison. The Haros and posting-catalogue detail serves a different purpose. | CONFIRMED |

## Revision decisions

### Revision log for v2

The finding IDs come from the round-one consolidation and adjudication. The line numbers in the round-one table refer to the pre-fix snapshot. See ROUND2.md for the round-two dispositions. The reuse ledger locates all preserved statements, and the fact-check records the source and arithmetic checks.

| ID | Disposition | Paper lines | Change |
|---|---|---:|---|
| D01 | Repaired | 159, 207, 949 | Restored the factor of $r$ in both comparisons in Part V. Summed the per-prime trace bound and cancelled the positive opposition mass. |
| D02 | Repaired | 74–87, 101–103 | Defined the direct residue, sign separation, full mixed-orbit preimages, level multiplicities and weighted common self-opposite baseline before H1. Gave the support and cutoff conditions and glossed the fixed-level family in H2. |
| D03 | Repaired | 877, 917–919 | Required a nonnegative integer exponent for integer divisibility in C2 and positive integers for the prime count and clearing multiple in C7. Identified the integer denominator scale. |
| D04 | Repaired | 1139–1141, 1197 | Applied Alon–Solymosi's Theorem 9 with rank threshold three, verified the rectangle difference and cited Corollary 10 for the full sumset. |
| I01 | Repaired | 953–957 | Proved that H's count of common self-opposite levels is E's base and that the opposition kernels agree. Checked each H8 hypothesis for E1–E2 and deduced the quadratic bound on the E families. Marked these as deductions of this exposition. |
| I02 | Repaired | 953, 959–966 | Reduced $2a/(a+b)$ after cancelling the gcd, proved the parity correction and identified its logarithmic denominator with opposition, including on the diagonal. Explained how the two proofs use that quantity and recorded exact script checks. |
| I03 | Repaired | 979 | Specified the non-internal name filter on theorem declarations, the traversal through internal names and the inclusion of the root. |
| I04 | Repaired | 1105 | Gave the weak bound's declaration, denominator_ball_tax, and removed the strict variant from the concordance. |
| I05 | Repaired | 927–929 | Required the positive rational family to be injective and identified the 15 as the rectangle of numerator-denominator slots counted in Lean. |
| I06 | Repaired | 293–300 | Restricted the signed valuation calculation to distinct indices and put the diagonal argument with the opposition identity. |
| I07 | Repaired | 437–439, 975, 1133 | Linked E8 and the archive table to one supplemental sixth-power bound derived from the two branch estimates. Retained the formal degree-eight bound. |
| I08 | Repaired | 5, 9, 1123, 1169–1172 | Put the logarithmic scale, the classical sign count and the interval upper bound before the question. Recorded the 1977 diagonal formulation and the three later bibliographic leads indexed under #126. Exact passages in the three later papers remain unverified. |
| I09 | Repaired | 13, 968–979 | Stated once that the exposition had no human editing. Distinguished the Comparator target, separate Lean replays and checks on the exposition. |
| I10 | Repaired | 13–15, 1157, 1161–1163, 1253–1255 | Pinned the three released version 2 expositions and mapped the preserved statements to them. Verified the OpenWitness post's listing metadata, including title and posting account. |
| I11 | Repaired | 1129, 1178 | Named GST III, §6, Lemma 2, stated its strict prime-to-support condition and identified the extra clearing hypothesis on mutual pairs that C3 uses. |
| I12 | Repaired | 875–893, 1198 | Derived the unequal-norm rule from the strong triangle inequality, applied it to the anchor reciprocals and cited Neukirch for the equivalent reduction in the valuation ring. |
| S01 | Repaired | 5, 19–53, 981–994 | Made the union over distinct pairs explicit, gave the square-root bound in the abstract, put all four bounds and their limit transfer in Part I, and previewed the sum and difference comparison before the forms. Moved the Lean signature to the reference section. |
| S02 | Repaired | 846–858, 1143 | Introduced the normalized matrix, maximum denominator and ball before C1. Explained the small branch, the maximizing pair, the pair-factor versus row-clearing count and the two-anchor cover. Linked to the worked minor. |
| S03 | Repaired | 159, 302, 606, 667–671 | Explained the use of two copies before the matching, the need for the original diameter before pruning, and the two height estimates for the same subset before choosing its anchors. Gave the reason for the $r+2$ choice and the cancellation of $\log H$. |
| S04 | Repaired | 45–53, 74–87, 101–103, 245–255, 328–339, 463–467, 667–671 | Defined the indicator and gave local translations for quoted notation. Used a single base correction symbol at two, removed extra aliases for pruning parameters and gcd distance, and used the same names for the selected subset and normalized anchors throughout the fifth route. |
| S05 | Declined | 87 | The adjudication found the existing legend sufficient. Section 2 still maps to H2 and Section 3 to H3 in the quoted statements. |
| S06 | Repaired | 64–70, 121–123, 181, 273–300, 304–415, 469–844, 875–881, 1104 | Removed repeated proof labels and recaps, started calculations with their operative step, corrected the capitalization in E1 and shortened C2 to the multiplicative product estimate. The concordance records Lean's induction. |
| S07 | Repaired | 39, 233, 453, 827, 844, 945–1115 | Used the common transfer in the route conclusions, opened Part V with the controlling estimates and moved the archive statistics after the mathematical comparison. Grouped the signature, wrappers and concordances in the Lean reference. |
| S08 | Repaired | 1117–1201 | Kept the packing calculation, minor and endpoint examples and the historical citations that explain individual steps. Cut the catalogue paragraphs and trimmed the bibliography while keeping the required attributions. |

### Fable round, 1 December 2026

Applied the adjudicated Fable revisions to the four-route paper. FABLE-FIXES.md records each ruling against the revised line numbers, and the fact-check records the live source checks and replay command. The reuse ledger was updated for the shifted ranges. All 40 statement payloads passed the byte and range checks, and all three arithmetic scripts passed. The read-only Lean 4.28.0 source replay reproduced the standard axiom lists for all four root and quantitative declarations.

## Second review and decisions

### Round-two revision

**Flag for the boss.** Referee §5.3 asks to retypeset the reused H statements and move their verbatim versions to the concordance. Declined under the byte-preservation ruling. Added local notation translations outside the statements. No report identifies a mathematical error in a Lean-backed proposition.

The references below use the pre-fix line numbers. The rulings govern the edits in paper.md. The fact-check records the evidence for the corrected claims. The post-fix Fable verifier and referee reviews are pending.

### Adversarial review

Adversarial report

| Finding | Disposition |
|---|---|
| 1. Cubic overview | Corrected Part IV to require pairwise distinct positive rational inputs for the size argument and to specify reduced matrix-entry denominators. Repetitions remain allowed in C1–C2. The repeated families explain the need for the hypothesis in both size branches. |
| 2. H8 and E8 hypotheses | Replaced the equivalence with the shared global inequalities and the application of H8 to the E1–E2 arithmetic families for at least two points. Explained that E3 uses the opposite-colour witness that H8 does not require. The two-prime counterexample is checked in FACTCHECK. |
| 3. Quadratic packing wording | Identified degree two as the degree of the test polynomial. The cardinality bound is $4s$. Updated the E6 heading and left its statement untouched. |
| 4. Height qualification | Specified the gcd-normalized positive set and at least $r+2$ anchors in the large-set branch of Part V. |
| 5. Extremal function and limit | Confirmed. Part I now introduces the attained minimum before Lean's greatest-lower-bound formulation. The ordered-product convention, erasure and limit transfer stand. |
| 6. Signs, valuations and forms | Confirmed. Moved the sign count after the sign rule and stated the entrywise forms and their uses. |
| 7. H1–H4 | Confirmed. Added the two levels of the pair $1,3$ at $p=2$ to illustrate baseline and mixed opposition. |
| 8. H5–H8 and final bounds | Confirmed. Clarified the matching equality and two-copy count and gave the centroid interpretation. The small-set exception and coefficient are retained. |
| 9. E1–E4 | Confirmed. Named the forbidden-pair graph and explained how the energy and diameter estimates enter pruning. |
| 10. E5–E9 and degree six | Confirmed. Kept the formal degree-eight bound and put the sixth-power consequence next to the first bound table as well as in the existing note. |
| 11. F1–F6 | Confirmed. The estimates and full-space sign test stand. |
| 12. F7–F10 | Confirmed. Clarified the purpose of including the center in the same subset used later. |
| 13. F11–F16 | Confirmed. Explained why more than $r$ translates yield a bounded value and how primitivity controls the scale. |
| 14. F17–F20 | Confirmed. Kept the same-subset cancellation, erasure and limit transfer. |
| 15. C1–C2 | Confirmed. Simplified the Schur-complement explanation and made the exponent count explicit. The determinant and norm hypotheses stand. |
| 16. C3 | Confirmed. Explained the reciprocal coordinates in the overview, stated that the anchor may be outside the selected minor and moved the exact clearing example beside C3. |
| 17. C4–C6 | Confirmed. Named the least common multiple and explained how the third-point estimate supplies an endpoint denominator for the prime-power cutoff. |
| 18. C7–C8 | Confirmed. Wrote the minimum valuation explicitly, kept the strict contradiction at $4$ and explained the three powers of $r$. |
| 19. C9–C13 | Confirmed. Specified the entry-denominator hypothesis and the column anchor in the C9 application and gave the exact reduced-fraction counts. The bounds and the Lean concordance are intact. |
| 20. Cross-route identities and H8 application | Confirmed. Announced the identity and implication in the introduction and led Part V with the denominator identity. Both proofs and the H8 checks stay in Part V. |
| 21. Archive and verification | Confirmed. Described the Comparator target and moved the eighth-root traversal count to the Lean reference. Preserved the account of separate replays and exposition checks. |
| 22. Cubic examples | Confirmed. Moved the $9/25$ minor to C3 and kept the row-subtraction argument in the notes. Declined: the report's extra $2$-adic example is independent corroboration and the C3 argument already covers $p=2$. |
| 23. Endpoint examples | Confirmed. Retained both examples and kept the distinction between the fourth-power test and actual ball membership explicit in the calculation. |
| 24. Finite checks | Recorded the review's checks as corroboration. Reran the existing exact scripts and checked the new examples and the two counterexamples separately. |
| 25. Historical comparisons | Confirmed. Kept the diagonal convention, fixed-shift comparisons and their qualifications. Verified the newly added historical statements live. |
| 26. S-divergence | Gave Sra's scalar squared distance and showed why its form equals the log-sum form on zero-sum vectors. Declined: the Cauchy retrieval limit is not a reported error. The earlier check of the original equation is retained, and Krattenthaler's formula and the printed recursion independently support C1. |

The report's verdict is **PROOF CORRECT**. Its two counterexamples concern summary wording.

### Referee

Referee report

| Finding | Disposition |
|---|---|
| §2. History and relative strength | Added the 1934 Theorem I bound and $O_\varepsilon(k^{1+\varepsilon})$ expectation to the introduction. Distinguished these from #126 and the quadratic result, included the interval upper estimate and retained the Grünwald–Lázár and 1977 diagonal history. |
| §2. Credit and novelty | Kept the credits, account citations, authorship disclosure and reading restriction. Added the benchmark authors' tentative count of three arguments among four resolution files and the bounds described in Appendix B.3. |
| §2. Fixed shifts and rank | Retained both comparisons and cited the finite-rank unit-equation theorem behind Alon–Solymosi. Declined: the optional subset-sums reference concerns a different family of sums. |
| §3. Essential cubic correction | Required distinctness and identified matrix-entry denominators in Part IV. C1 still applies to repeated inputs. |
| §3. Essential kernel correction | Stated the valid implication from E1–E2 to H8 and identified the extra hypothesis used by E3. Verified the counterexample to the converse. |
| §3. Remaining correctness checks | Confirmed the identities including the diagonal, the same-subset height cancellation, the sixth-power estimate, and the Cauchy determinant and cover inequalities. |
| §4. Comparison earlier | Put the identity in the abstract and introduction and the E-to-H8 implication in the introduction. Retained their proofs in Part V and explained the separate uses of the arithmetic. |
| §4. Road maps and worked minor | Clarified the H, E, F and C transitions, put the clearing example alongside C3, and kept the anchor-choice examples in the notes. |
| §4. Organization and verification | Grouped the F7–F10 and F11–F16 steps in their lead-ins, retaining the numbered headings as reuse locators. Moved the traversal count to the Lean reference and distinguished the compared limit theorem, internal inequalities, replays and exposition checks. |
| §5.1. Extremal function | Led with the minimum, included size zero and explained greatestness. |
| §5.2. Sra formula | Stated the exact formula and zero-sum comparison in the kernel note. |
| §5.3. Typeset or relocate the H statements | Declined: the replacement reading text would change the reused statements. Added local translations at H5–H7. |
| §5.4. Packing title | Identified the degree-two test and its linear bound in $s$. |
| §5.5. C7 minimum and C9 slots | Wrote the minimum and enumerated the counts $1,2,4$. Kept Lean's count of 15 slots and its general anchor hypothesis explicit. |
| §5.6. Fixed-shift equation | Displayed the primitive-triple equation with the anchor exclusions and explained the support. Split the paragraph before the conditional bound. |
| §6. Journal format | Declined: journal submission and a separate appendix file are outside this revision. Kept the archive concordances and the text-generation record. |

### Cold read by Sol

Sol report

| Finding | Disposition |
|---|---|
| Lines 9, 43–70 and fix 4 | Moved the sign-vector count after the unit-sign rule and described the shared baseline and the later uses of the two form inequalities. |
| Lines 87, 159, 193–198 and fix 4 | Supplied the notation locally, gave the matching equality and explained why the tests assign a charge to each endpoint. |
| Lines 302, 404–435 and fix 5 | Defined the forbidden-pair graph ahead of E3. Explained why the original witness pair bounds $L$ and how that yields $B\ge2s\eta$. Named Comparator at its first remaining use and moved traversal statistics to the Lean reference. |
| Lines 856–858, 888–895 and fix 1 | Defined the clearing lcm in the overview, supplied the reciprocal-to-mutual norm step and moved the worked minor to C3. |
| Lines 903–925 and fix 2 | Explained the product inequality before its proof, gave the fourth-power contradiction and accounted for the powers of $r$. |
| Lines 949–979 and fix 3 | Led Part V with the denominator identity, brought the H8 application forward and distinguished the archive's eighth power from the sixth-power estimate at the first table. |

### Cold read by Terra

Terra report

| Finding | Disposition |
|---|---|
| Lines 9, 45–53 and fix 4 | Placed the sign proof after the sign rule, gave $R$ and $O$ with indicators for a fixed sign map, and described nested residue blocks in the abstract. |
| Lines 76–85, 159, 193–207 and fix 4 | Added the $p=2$ residue example and the squared-distance interpretation of $h_i$. Put the relevant translations beside H5–H7. |
| Lines 302, 400–450 and fix 3 | Gave the threshold, summed error, maximum degree and count in one chain before E3. Stated explicitly that the pruning calculation is of degree six and that the resolution records degree eight. |
| Lines 793–799 and fix 3 | Explained before F11 why $r+2$ anchors leave enough translates and why primitivity exposes each full prime power of the common scale. |
| Lines 848–858, 883–895 and fix 2 | Explained the fourth-power cutoff and the pair-versus-row count. Identified the anchor's role, gave the reciprocal interpretation and moved the clearing example to C3. |
| Lines 923–929 | Defined the ball by a denominator threshold and chose the anchor from the family in the C9 application. |
| Lines 949–966 and fix 1 | Put the identity in the introduction and brought the H8 application forward. Declined: an additional full-page map would repeat the first table and local road maps. The ruling keeps the derivation in Part V. |
| Lines 968–979 and fix 5 | Moved the traversal bookkeeping into the Lean reference and kept the verification account together. Retained the early H notation legend because the first reused statements use it, with local reminders at the matching argument. |

### Prose audit

Prose audit

| Pre-fix lines | Disposition |
|---|---|
| 5, 11 | Shortened the abstract's pruning description and removed the repeated inventory in the introduction. |
| 9 | Removed the mannered lead-in to the problem and added the historical comparison. |
| 13, generation and reading | Simplified the disclosure while keeping the credits, the no-human-editing statement and the reading restriction. |
| 13, forward reference | Removed the vague verification pointer. Defined Comparator and explained its role in Part V. |
| 17, 43 | Renamed Part I and spelled out the valuation comparison and baseline. |
| 28 | Introduced the minimum first and gave its relation to greatestness. |
| 47 | Used consistent language for the truncated upper bound. |
| 159, 302, 606 | Shortened the H and F transitions. Declined: a one-sentence pruning transition would omit the quantitative and graph explanations requested by both cold readers. |
| 272, 391, 671 | Removed the stock transitions and replaced the collision metaphor with equality. |
| 848, 858, 933 | Put the distinct inputs and entry denominators first. Deferred the small-denominator branch to C9–C10 and moved the example to C3. Kept the reciprocal calculation and cutoff rationale requested by the cold readers. |
| 866, 871–873 | Reworded the matrix recursion and removed the duplicate factorization cue. |
| 881, 895 | Named the number of pairs and stated the inequality obtained after taking roots. |
| 897, 901, 903, 911 | Named the lcm before the display and gave C5–C6 concrete headings. |
| 917, 923, 925 | Reworded the threshold and support assumptions and stated exactly how strictness covers $T=4$. |
| 929, 937, 941 | Removed repeated injectivity wording, named the denominator support and explained the universal lower-bound contradiction. |
| 943–945 | Gave the actual limit in C13. Declined: folding C13 into C12 would remove a useful locator for the separate Lean wrapper. |
| 949 | Replaced the four recaps with the common identity and the uses of its kernel, qualified by the different H and E hypotheses. |
| 953, 955, 959 | Used ordinary prose for the two identities and attributed the deductions once. |
| 970, 979 | Named source lines and Comparator's role directly. |
| 983, 1034, 1038, 1056, 1072, 1099 | Cut repeated lookup instructions and kept index and namespace conventions. Declined: the concordance headings serve as source-check locators and the module links already appear in the adjacent table. |
| 1119, 1145 | Cut the generic note introduction and used consistent anchor terminology. |

The audit's five ranked changes are covered by the Part V reordering, the revised Part IV preview, removal of abstract labels, consolidation of verification and removal of stock transitions. The reuse and draft-source checks passed. The Lean archive was used read-only. The OpenWitness post was not opened.

## Final referee corrections

### Fable rulings applied to v2

Line numbers below refer to the revised paper unless a file is named. The baseline is the Fable review copy.

| Ruling | Revised lines | Disposition |
|---|---|---|
| 1. C8 example | 1202 | Used the maximizing anchors $(3,1024)$ for $(1,2,3,1024)$, with denominators $5,513$ from point $2$ and the full seven-prime denominator support. Checked the fourth-power test, ball membership at $p=3$ and coverage of the whole family by exact arithmetic. Script, lines 127–152 |
| 2. Comparator scope | 1036 | Identified the eighth-root module as the sole Comparator target at the pinned commit and the other three as the build-only alternates for that check. Attributed the original benchmark Comparator checks to the README. Recorded the separate Fable source replay under Lean 4.28.0 with the three standard axioms, and supplied a read-only source replay command. This round ran it successfully for all four root and quantitative declarations. Fact-check |
| 3. Reachability counts | 1040 | Gave the name-filter total of 174 reachable out of 234. The denominator includes 41 generated declarations and three structure proof fields. The numerator includes five generated declarations and all three proof fields. Gave the source-level count of 166 out of 190 public theorems and lemmas. |
| 4a. Least common multiple | 893, 937–941 | Distinguished the expository lcm identity from Lean’s assertion of a positive common multiple bounded by $T^r$. C4 identifies the product as the lcm by unique factorization. |
| 4b. F19 threshold | 850–862 | Explained that uniform_superlog quantifies over a natural threshold without explicitly requiring $N\ge2$, and that the root uses $\max(N,2)$. The clarification is in the proof prose because the reused statement is byte-locked. |
| 4c. Dependency cones | 63, 1095 | Identified the eighth-root sign count at E:319–324 and the square-root orbit disjointness result at H:1020 as proved outside their respective root dependency cones. Gave the laminarity path used by the square-root root proof. |
| 5. Separate square-root claim | 25 | Added JohnVictor36’s 4 September 2026 Lean proof claim of $&#124;A&#124;\le13r^2$ for $&#124;A&#124;&gt;2$, linked the claim record and marked the proof unverified here. The paper draws no mathematical or priority conclusion from the claim. |
| 6. Authorship and generation | 3–5, 25 | Named the automated pipeline, all drafting, review and coordination systems, the archive, the error-report address and the absence of human editing. Distinguished the benchmark developers from the proof-generating model. |
| 7a. Main-text insights | 15, 896, 1188 | Moved the two-anchor obstruction into the introduction and showed how fixed-shift solutions give admissible translates. Moved the $m(m-1)$ versus $m-1$ determinant comparison into Part IV. The end note retains the separate limitation on the Győry–Stewart–Tijdeman III hypothesis. |
| 7b. Part IV historical comparison | 954–974 | Cited Győry–Stewart–Tijdeman I, §4, equation (13), p. 86, for prime-power selection and grouping by prime. Compared their use of $p$-adic closeness with the use of Cauchy ball minors here. C8 now uses the prime power supplied by C6. |
| 7c. Part V cross-checks | 1015–1023 | Added the Cauchy Gram integral and the derivative at zero, then identified C1’s row-scaled determinant. Exponentiated E5 on integer inputs and used C5 to settle the strict cutoff for $T\ge4$. Exact checks cover the normalization, leading minors for entrywise powers 1 and 2, and the denominator inequalities. Script, lines 166–184 |
| 7d. Open range and notation | 13, 51, 110, 270–488, 498–502, 881–994 | Stated the gap between the square-root result and the scale of the 1934 expectation. Aligned $r,n$ across the editable text, distinguished the residue sign from the parity correction and the gcd distance from the reduced denominator, and shortened the cubic symbols. Existing local meanings within individual arguments remain defined where used. |
| 8. Secondary sources and OpenWitness | 63, 1190–1204, 1214, 1232–1261 | Checked all sources in the referee’s unconfirmed list and recorded the evidence. Clarified the basis for the Erdős–Surányi citation and marked Cauchy’s original equation locator as not reverified. Added the full OpenWitness title using indexed metadata only. Added the checked Stewart–Tijdeman II, Bhatia and Horn references, cited Gallagher in the text and removed the unused Füredi–Gyarmati entry. Source audit |
| Declined. Move III.A and III.B to appendices | 270, 490, 1011 | Retained both routes in the body under the owner’s 30 November decision. Part V states how H8 gives the capacity bound required by III.A. |
| Unchanged. Reused statements and reading restriction | 27, 1214 | Updated the ledger’s target ranges. All 40 payloads match both the released sources under the existing checker and the pre-fix snapshot byte for byte. The OpenWitness post itself was never opened. Reuse ledger · Citation audit |

The optional improvements to the cubic constant, a sharpness investigation for H8 and the proposed additional historical references were outside the accepted rulings. The original quantitative declarations and the four-route organization are preserved.

### Delta fixes

Corrected the verifier and referee attribution, the archive possessive, and the Horn DOI. Clarified Hong’s lemma and attributed the divisor-incidence expansion to this exposition, with the corrected PDF pinpoint.

## Editorial decisions

### Editorial notes

1. **Cubic assembly and release status.** The supplied cubic text matches the citation-checked assembled-v15.md byte for byte. The earlier round-3 gate assessed assembled-v14.md. Both flagged passages are identical across the two versions. The later citation pass was already complete, which updates the plan. This combined draft has no separate release gate or credits sign-off.

2. **Cauchy's original convention.** Equation (10) on p. 177 of the reprint uses differences in the denominator. I checked the indexed scan and recorded how negating the column parameters gives the sum convention. The paper proves the row-normalized recurrence directly, as Lean does.

3. **Two-shift hypotheses.** The indexed scan of Győry–Stewart–Tijdeman III, Lemma 2, bounds signed integer solutions and places a size condition on the prime-to-support part of the shift. The input described the application to positive translates. A negative sign on one translate puts that application in the form of the lemma. I stated the original signed form and did not add a pairwise coprimality requirement.

4. **Shared arithmetic, different capacity proofs.** The fifth-root proof uses the logarithmic comparison with differences and an absolute-value form bound. It does not invoke the zero-sum log-sum identity. I put that identity in the common setup and stated exactly which routes use it. The eighth-root pruning and fifth-root height argument each have their own sequence of propositions.

5. **Attribution and verification scope.** The OpenWitness date and same-proof identification come from the supplied ruling. I used the supplied Lean-derived texts and the pinned source and provenance for the combined draft. The separately published proof accounts remained unread. The four axiom lists came from archived checks on byte-matching files. I did not rerun Lean, Comparator or the declaration-dependency measurement.

### Other decisions and corrections

- The plan permits notation aliases outside preserved statements. I used aliases throughout the reused blocks and kept their bytes unchanged, including the original Unicode square-root statements. I retained the fifth-root source's local definitions and the historical citations between those definitions and their statements. The new proofs and the shared setup use LaTeX.

- The fifth-root limit proof retains the exposition's simple nonpositive-target branch, and the paper now gives the Lean root's natural-ceiling step. Lean's uniform estimate works without that branch. The square-root proof includes Lean's uniform log comparison. The cubic proof includes the direct greatestness contradiction as well as the attaining-set argument.

- The cube-root prose was rewritten as C1–C13. I kept the release record distinct from the completed resolution and its build and removed the input's discussion of the compared declaration's incomplete body. The version 2 release status applies to the other three input texts, independent of this draft.

- The denominator support and the sum support can differ. The cubic proof uses containment, and the diagonal contributes no denominator primes. The relative unit argument applies at two without a separate congruence convention.

- The two cubic anchor examples illustrate different points. The sufficient fourth-power test can fail even though membership holds. The common-prime example rules out one prime working across both anchors. The alternate pair in the large example need not maximize the denominator to yield the transport contradiction at the stated scale.

- I omitted the cubic input's secondary examples from the manuscript except where they make the normalization, clearing or cover concrete. The numerical examples omitted from the manuscript are covered in the cubic script and ledger. I kept the sixth-power consequence of the eighth-root counting proof in the end notes and left out the alternative thresholds.

- I used the printed 1988 date for Győry–Stewart–Tijdeman III. A digital bibliographic record gives 1987 for the same issue. I kept the 1997 Erdős title as a metadata lead in the ledger, since the supplied fact-check only establishes the bibliographic record.

- The results-index URL is carried over from the source records, which reported restricted access. I retained it as a locator and left out the corresponding personal reporting address because this task is a draft.

- The comparison table reports all four source-line closures. The separate theorem-dependency count is available for the eighth-root route only. Costs and durations embedded in module filenames are identifiers, and the paper makes no claims about the actual costs or durations.

- The fifth-root source gives the exact original statements of the height lemmas, including domains with zero. The positive inputs in the construction ensure a nonzero scale where needed. Lean's floor erasure can remove an anchor even when there is no exact collision, and the allowance covers that case.

- The earlier logarithmic theorem, the exact exponential sign count and the larger-sieve and interpolation analogies are in the end notes. The merged bibliography retains source references relevant to those comparisons as well as the works invoked in the proof.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 103 | 174 of 234 theorem declarations — in/eighth/ROUND2.md, line 10, reports the L6 count. The round-one review reproduced it for thmInfo entries with Name.isInternal = false, following references in local declaration types and bodies, including the root and traversing internal names. Comparable counts are unavailable for the other three resolutions. Adversarial review, finding 4 |
| 159 | I08, later Erdős sources — 1123, 1169–1172 — Erdős's 1977 conference paper, p. 36, has a logarithmic bound and proposed improvements for the product with diagonal terms. Bloom's #126 source index associates the later papers below with the restricted-sum problem. The publication records confirm their metadata. Exact problem-level passages in the three later papers remain unverified. 1977 source, p. 36 · Bloom's problem index |
| 221 | Introduction and end notes, 1934 and 1977 history — The original 1934 paper credits Grünwald and Lázár on p. 608 and gives the Theorem I threshold $3\cdot2^{k-1}$ and the $O_\varepsilon(k^{1+\varepsilon})$ expectation on p. 609. The 1977 scan, p. 36, includes $i=j$ in equations (1) and (2) and suggests a power bound between them. Bloom's indexed entry confirms the #126 wording and bibliographic leads. The exact passages in the three later papers remain unverified. 1934 paper · 1977 paper · Problem #126 |
| 243 | Cauchy, equation (10) — Cambridge confirms the memoir, reprint and page range. The linked scan exceeded the browser’s size limit and the alternate page view failed. Equation (10), p. 177, is marked as not reverified. C1 cites Krattenthaler’s explicit formula (2.7) and gives its own determinant proof. Cambridge chapter · Krattenthaler, (2.7) |
