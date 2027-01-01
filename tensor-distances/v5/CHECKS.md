# Version 5 · Checks during generation

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Return to the issue notes](ISSUES.md)

The claim check and the internal proof review examined successive drafts. The same concern can occur in both lists and in several rounds. Draft coordinates have not been moved to the reading copy. Descriptions identify the relevant sentence or objection. They do not endorse a reader’s verdict.

## Production and bibliography

Spacing entries record automatic changes. A bibliography warning records a possible omission. A later pass does not by itself establish the field was supplied. A stage called v7 inside a run is a pipeline step.

- Insertion whitespace. v7, edit 2. Normalized blank lines around the insertion at line 27.
- Insertion whitespace. scope, edit 1. Normalized blank lines around the insertion at line 458.
- Insertion whitespace. supply, edit 1. Normalized blank lines around the insertion at line 474.
- Insertion whitespace. skeleton, edit 1. Normalized blank lines around the insertion at line 29.
- Insertion whitespace. chase, edit 2. Normalized blank lines around the insertion at line 191.
- Final citation check. assembled-v18.md:627: bibliography entry may be missing venue/publisher
- Final citation check. assembled-v18.md:633: bibliography entry may be missing venue/publisher
- Final citation check. assembled-v18.md:659: bibliography entry may be missing venue/publisher

## Initial claim check

The check examined 301 items and flagged 20. The repair step recorded 20 repairs and no residual flags. The later fidelity check still found three errors.

| Claim | Lines | Flag | Text under review |
| --- | --- | --- | --- |
| C3 | 3–3 | unsupported | We prove an alternative: either every finite Euclidean configuration is realized by prices over \(K\), or all prices over \(K\) obey a strict improvement of a sharp averaged inequality on binary matrices. |
| C9 | 5–5 | unsupported | Explicit spectral points are scarce over general fields. |
| C10 | 5–5 | false | The quantum functionals of Christandl, Vrana and Zuiddam (2023) are constructed over the complex numbers, and Alman, Li and Pratt (2026) describe their upper support functionals as the first explicit nontrivial spectral points over arbitrary fields.† The argument below never selects a spectral point. |
| C25 | 12–12 | false | Everywhere else \(d\) is a price or a distance, and a wire dimension that has to be named there is written \(\nu\). |
| C60 | 29–29 | unsupported | The fourth is the filling of the resulting cube inside a space whose metric is a price, which turns one extremal configuration into every finite Euclidean configuration. |
| C63 | 37–37 | unsupported | **The obstacle.** Neither branch can be reached directly. |
| C75 | 43–43 | unsupported | As a source of inequalities it gives the sharp bound \(M_r\le rM_1\), and contraction is a strict improvement of that bound at top rank. |
| C77 | 43–43 | false | The Theorem is the dichotomy between strict improvement and equality. |
| C111 | 52–52 | false | An integer polynomial tensor \(\Psi\), a block determinant, equals it at \(X=1\) and satisfies the reflection identity |
| C112 | 53–55 | false | \[ X^H\Psi(X^{-1};a,b,c,d)=\Psi(X;a,d,c,b). \] |
| C113 | 56–56 | false | Exchanging two legs reverses degree about \(H\). |
| C133 | 60–60 | false | The propositions are numbered in order of logical dependence, with 1 to 5 building the space and 6 to 9 using it. |
| C147 | 81–81 | false | The third fact below makes every price a pseudometric and lets prices be pulled back and rescaled, and every later section uses it without comment. |
| C159 | 87–87 | false | This yields the pseudometric facts used in every later section. |
| C481 | 297–297 | unsupported | The parallelogram law needs an estimate in which two wires interact, because a negative square compares two pairs at once. |
| C790 | 487–487 | unsupported | Each construction above replaces a shorter argument that an expert would try first. |
| C899 | 541–541 | false | - Rank rigidity needs \(m\ge3\) and the configuration needs \(m\ge k\), so the proof takes \(m=k+3\). |
| C900 | 545–545 | unsupported | *The dichotomy.* Bourgain, Milman and Wolfson reach nearly saturating cubes by submultiplicativity and path estimates across dimensions, and obtain Hamming cubes of arbitrarily large dimension with distortion close to one (1986, §2).† Here compactness of the closed bounded distance tables at each fixed size gives an exact extremizer, and the extremal structure is Euclidean and isometric. |
| C919 | 563–563 | unsupported | The formal development has statements corresponding to each of Propositions 1 to 9, and a separate concordance records them together with the route by which the Theorem uses them. |
| C924 | 565–565 | unsupported | The prose reconstructs the formal argument, and its agreement with the formal statements rests on the concordance, which is not itself machine-checked. |

## Internal proof review

The lists below preserve the identifiers from each reader. A row gives the objection or, for a requested rewrite, the affected text. The labels describe the report at that stage. Later passing rounds do not amount to an item-by-item confirmation of the final copy.

### Round 1, reader 1

| Finding | Draft lines | Concern or affected text |
| --- | --- | --- |
| ManuscriptLayout-L358-paragraph-1: BLOCKING | 358 | paragraph has 253 words (limit 200) |
| ManuscriptLayout-L360-paragraph-1: BLOCKING | 360 | paragraph has 217 words (limit 200) |
| ManuscriptLayout-L293-section-1: BLOCKING | 293-377 | section '7. Two cuts, one coefficient' has 2117 words without a subsection (limit 1500) |
| ReaderObjection: UNCLASSIFIED | — | Reader introduction. The individual concerns follow in this report. |
| G1: BLOCKING | 107, 553 | The saved citation check establishes this narrower assertion. The manuscript permits weaker spectral axioms and takes a closure, as lines 7–25 expressly explain. Neither the cited counterexample nor the formal development establishes nonmembership in this larger class. Retain the mathematical reason at lines 107 and 553 that the filling argument needs an ambient price. Add that the cited counterexample leaves the corresponding question for the present price class open. This also corrects the overstatement associated with rewrite candidate R662. |
| G2: MATH-FIX | 261 | An arbitrary test power can leave the unbounded factor \((h(t^k)/\lambda^k)^q\). The required control of the chosen power is precisely what permits the remainder argument. The formal radius proof starts with an exponential bound on the selected subsequence. See concordance C6 below. The existing audit correctly identified this issue, and it remains in the current draft. |
| G3: MATH-FIX | 439 | There is no comparison \(L_i\le D\). For instance, on a priced line with endpoints \(-1,1\), midpoint \(0\), target \(10\) and \(T=2\), the normalized ray step at the midpoint costs \(5\), while the base step costs \(1\). The line metric here can be obtained by the shared subdivision construction. The formal vertical estimate divides the ray length by \(T\), as the manuscript subsequently does at line 451. See C9. This is the second unresolved local issue in the audit. |
| G4: MATH-FIX | 299 | The involution is \(N\mapsto H-N\), whose fixed point is \(H/2\). Lines 54–56 and 348 and the coefficient reflection theorem all give the correct formula. See C7. |
| G5: MATH-FIX | 348 | The extra multiplier in original index order acts on the fourth block of \(a,d\mid c,b\). The second block instead has multiplier one. This matters in the entrywise verification. For instance the original \(a,d\) entry becomes \((y-1)X^{2i+1}B_{ij}\) without a further \(1-y\). The determinants still have the same total extra power because both sites have the same cardinality. See C7, particularly the two scaling functions and the exchange identity. |
| G6: MATH-FIX | 356 | For the proposed ansatz, specializing at zero initially gives \(1-yL(z)L(0)=(1-y)A(z)A(0)\). The displayed kernel indeed has the stated normalization. The formal proof verifies the explicit generating functions and orthogonality, without asserting the unrestricted heuristic derivation. See C7. |
| G7: MATH-FIX | 329 | Line 321 defines \(E_0\) as a seed energy. Reaching that seed alone does not guarantee the asserted asymptotic slope with the chosen deficit. The interleaving proof has a floor loss, and its eventual threshold depends on the deficit as well as the seed. The formal argument distinguishes the two, using a threshold of the form \(\lceil(2\kappa\sqrt{E_{\rm seed}}/\varepsilon)^2\rceil\). See C7. |
| G8: MATH-FIX | 88 | The symbol \(W_2\) was defined at line 12 for a two-ended wire. The general power law uses the binary equality tensor with the same leg map, which can involve more than two legs. The wire case is a specialization. See C1. |
| G9: MATH-FIX | 60 | The construction of normalized extremizers assumes \(m\ge2\). The unrestricted wording includes size zero, where \(M_1=1\) is impossible. Lines 43, 125 and 139 have the correct range. See C3. |
| G10: MATH-FIX | 58 | The mixed difference of line 181 satisfies \(B_a(U,U)=-q_a(U)\) in characteristic two, hence is generally nonzero. The vanishing assertion needs transversality. The argument needs only disjoint blocks. See C4. |
| G11: BLOCKING | 5 | The saved source supports the restricted parameter family and attributes the underlying functionals to Strassen. The present wording broadens the assertion and obscures whose construction is being discussed. Keep the priority claim expressly attributed to the authors. |
| G12: BLOCKING | 45 | The saved check supports normalization and a choice of sizes in the classical argument. It does not support attributing fixed-size compact convergence to that argument. Preserve the following sentence explaining the fixed-size exact limit in this proof. |
| G13: BLOCKING | 549 | The linked arXiv article has different authorship from the claimed memoir. The memoir’s hypotheses also preclude an unrestricted rigidity attribution in this setting. Preserve the comparison with the present mixed-term calculation separately. |
| G14: BLOCKING | 547 | The saved source distinguishes the quadrangles being summed from the faces used for induction. Retain both attributions. Line 135 should also identify the corresponding Enflo-type comparison when explaining why this proof averages over matrix frames. |
| G15: BLOCKING | 383 | The saved check located the characterization but could not verify the specific substitution in Amir. Retain the classical method and the direct argument at line 416. Provide the relevant passage before restoring that pinpoint. |
| G16: BLOCKING | 489 | The first dagger currently identifies an unattributed classical fact despite the availability of supporting citation evidence. For completeness, a finite list of points gives finitely many cuts, and integrating the scalar threshold decompositions gives nonnegative weights on them. This explains the passage from the continuous \(L_1\) representation to the finite cut cone. |
| G17: BLOCKING | 89, 135, 216–225, 331–356, 358, 362 | The proof needs explicit names for several identifiable classical methods at their use. The determinant enlargement at line 358 is the Schur complement determinant identity. The kernel at lines 331–356 is a Meixner polynomial kernel, and the optimized four-point bound at lines 216–225 is the Cauchy–Schwarz inequality for Berg–Nikolaev quasilinearization. |
| G18: BLOCKING | 557 | The checked asymptotic concerns a cumulative count. It cannot be transferred to individual shells by this citation. The manuscript correctly uses cumulative counts for its own rank bounds. |
| G19: BLOCKING | 565 | The saved citation check now supplies direct evidence for Bridson–Haefliger, Delsarte, Enflo and the Euclidean embedding. It failed to verify the specific attribution to Amir. The account should reflect the available evidence and remove the obsolete status claims. |
| G20: BLOCKING | 557, 565 | The saved check accessed the appendix and supplies the normalization distinction. Remove the corresponding unread-source account at line 565. The manuscript should describe what the evidence supports without making a claim about who personally read a source. |
| G21: BLOCKING | 23, 31, 533, 537 | The mathematical effect of the field assumption is stated clearly in the role section but only indirectly beside the theorem. Add a sentence immediately before the theorem explaining that the same coefficient field determines the spectral evaluations and prices in both branches, while the integral crossing identities specialize to it and the independent binary test supplies characteristic-two cancellation. This is root material. Also correct the rationale for the lower endpoints. |
| RequiredExposition1: BLOCKING | 52–56 | The outline displays the reflection identity but leaves a mathematical connection implicit. Reflection transports a bound from one cut to the other. It does not by itself give the first rank bound. The symbols \(p,q,r,l\) also have no roles assigned in the outline. Ask the author to supply the missing explanation before the budget is asserted. |
| G22: MINOR | 5 | The saved record distinguishes the discussion of duality from the definition of admissible functionals. |
| G23: MINOR | 29 | The saved check found a working article address and the stated normalization. |
| G24: MINOR | 91 | The preceding calculation checks the manuscript’s weaker cover axiom. The extra calculation establishes the asserted classical comparison and identifies the relevant condition on the split. |
| G25: MINOR | 323 | The scale quoted in the draft belongs to the parameter. The resulting contributions have the reciprocal scale. |
| G26: MINOR | 549 | Lines 428 and 551 already supply the hypothesis. Restore it at the independent statement of the criterion. |
| G27: MINOR | 12, 45, 50–58, 69–73, 85–88, 121, 181, 257, 279, 299–337, 356, 387–404, 437–445 | The notation needs a final consistency pass. The main collisions and late introductions are listed below with both coordinates. Retain the mathematical explanations and change the local symbols, especially in adjacent Sections 7 and 8. |
| G28: MINOR | 23, 33–62, 295–305, 483–517, 501 | Display the definitions of flatness and contraction as separate quantified formulas beside the rank-average display. The model calculation and the small crossing example belong inside the required passages. The supplemental size-two proof in line 501 is optional material embedded in a required section. Separate it into an explicitly optional paragraph outside the required markers, retaining the preceding explanation of why the fixed-axis exchange fails in size two. Give that proof its own terminal square if retained as a proof. |
| G29: MINOR | 565 | Most of the formally supported mathematics is itself unmarked. Avoid implying that the absence of a dagger identifies material outside the formal development. |

### Round 1, reader 2

| Finding | Draft lines | Concern or affected text |
| --- | --- | --- |
| ManuscriptLayout-L358-paragraph-1: BLOCKING | 358 | paragraph has 253 words (limit 200) |
| ManuscriptLayout-L360-paragraph-1: BLOCKING | 360 | paragraph has 217 words (limit 200) |
| ManuscriptLayout-L293-section-1: BLOCKING | 293-377 | section '7. Two cuts, one coefficient' has 2117 words without a subsection (limit 1500) |
| ReaderObjection: UNCLASSIFIED | — | Reader introduction. The individual concerns follow in this report. |
| G1: MATH-FIX | 439 | Scope: proof of Proposition 4, step costs on the fan. The ray step after rescaling costs \(L_i/T\), not \(1/T\) of the base cost \(D\). On a priced line with \(x_\pm=\pm1\), \(b=0\), \(z=10\), \(T=2\), the ray step costs 5 and the base step costs 1. Paper.thm_cn_iii (Paper/Fan.lean) and the later estimate (443: "\(S\theta L_i\)") both use the ray length. The proof itself is unaffected. |
| G2: MATH-FIX | 261 | Scope: proof of the gauge assertion, power radius. Taking an arbitrary fixed power can leave an unbounded factor \((h(t^k)/\lambda^k)^q\). The remainder step needs a power that already has an exponential bound at rate \(\lambda\). Lean prop_gauge_radius_root (Paper/Gauges.lean:232–241) starts from \(a\in\operatorname{rad}(t^n)\) and uses the constant \(C\cdot\max(1,p(t)/b)^n\). |
| G3: BLOCKING | 553 | Scope: Role section, filling comparison. The fetch-check (row 553, "Partly") finds that Korten's preprint concerns realization by one scaled, direct-sum-additive Strassen spectral point. The draft's price class is a closure under weaker axioms and is at least as large (line 25). Not being realized in the smaller class does not imply not being a price, so the claim as written is unverified. |
| G4: BLOCKING | 45 | Scope: outline part 1, attribution. The fetch-check (row 45, "Partly") finds that BMW normalize the sum of squared edges and extract subcubes with quantitative distortion estimates, with no compact limit. It asks to remove the attribution of the limit step. |
| G5: BLOCKING | 37 | Scope: outline, the obstacle. The rewrite dropped Kondo's own priority. Rewrite-loss candidate R29 had "Kondo (2012) constructed a CAT(0) target … as reviewed by Kondo and Toyoda (2013, §1)". The fetch-check (row 37) confirms that equation (1.5) of Kondo–Toyoda reports Kondo's example. The audit's "PRESENT" disposition for R29 misses this lost attribution. |
| G6: MINOR | 549 | Scope: the Šemrl link. Fetch-check row 549 ("Wrong"): arXiv 1402.4790 is a different paper, by de Seguins Pazzis and Šemrl. The claim belongs to the 2014 memoir. |
| G7: MINOR | 29 | Scope: the Khoruzhii comparison in the introduction. Fetch-check row 29: the numeric URL is inaccessible, the subset energies are half-odd integers, and the square-root growth is for the cumulative count. |
| G8: MINOR | 5 | Scope: the claim about Alman, Li and Pratt. Fetch-check row 5 ("Partly"): their result covers only upper support functionals with parameters on the edges of the weight triangle. |
| G9: MINOR | 5 | Scope: the Strassen pinpoint. Fetch-check row 5: the duality is in §§1.2–1.3 and the opening of §3. §2.1 defines admissible functionals. |
| G10: MINOR | 547 | Scope: the description of Enflo's method. Fetch-check row 547 ("Partly"): Enflo sums the inequalities on quadrangles of antipodal vertices and their first-coordinate flips, then inducts on two opposite faces. |
| G11: MINOR | 557 | Scope: the precursor credit. "which we have not read" is an internal note. Fetch-check row 557 pins the precursor to Appendix B (Lemma 10), a construction with a factorial normalization that Khoruzhii distinguishes from his own. |
| G12: MINOR | 557 | Scope: Khoruzhii's growth statement in the Role section. Fetch-check row 557 ("Partly"): the displayed asymptotic is for the cumulative count \(Q(T)\). |
| G13: MINOR | 489 | Scope: the isometric embedding of Euclidean space in \(L_1\). Fetch-check row 489 confirms a source (MIT 18.409, *Metric Embedding*, Lecture 1, Thm 5). The claim is currently quoted without one. |
| G14: MINOR | 39-42 | Scope: the Bruhat–Tits inequality is named without a citation. Fetch-check row 39 supports Bridson–Haefliger II.1.9(1)(c), p. 163. |
| G15: MINOR | 151, 181, 203, 257, 307-313, 321-339, 369, 387-404, 432, 441 | Scope: symbols with two meanings in one section or neighbouring sections (§4 above). |
| G16: MINOR | 45, 52-58 | Scope: terms used before they are defined. "transverse" at 58 and "frame" at 45 are defined at 121. "stable lengths" at 56 is defined at 387. "energy" and "balanced selections" at 52–56 are defined at 323. |
| G17: MINOR | 85-89, 201 | Scope: proofs without the terminal square. The strong-convexity principle (201) and the Section 1 facts (85–89) are proved in bullets with no ∎. State the principle as a displayed lemma with a ∎ on its own line, or label these bullets as sketches. |
| G18: MINOR | 501 | Scope: the size-two calculation inside the required markers. The calculation from "In size two the fixed-axis exchange lacks quotient directions" to "does not enter the size-three argument" (about 230 words) is an alternative argument, not a failed shortcut. Label it optional, or close the marker before it and reopen after. |
| G19: MINOR | 537 | Scope: the rationale for \(s\ge1\). The current text only says the trial factors satisfy the constraint. Under the formal definition (Alternative.lean:45–47) a bound with \(s&lt;1\) implies the bound with \(s=1\), and \(1&lt;m\), so the restriction loses nothing. |
| G20: MINOR | 565 | Scope: concordance.md. Its line 5 anchors sections to assembled-v13.md and should anchor to v14. It lacks locations for Ov.Spec (Ov/Core/Tensor.lean:101), Nc.Price.specCone (Nc/Price/Basic.lean:27) and Nc.Flag.X (Nc/Flag/Para.lean:65). Add rows for thm_alt_subadditive (:219), thm_alt_ranks (:366), thm_alt_equality (:377), thm_alt_additive (:420), nn_X (:637), Paper.prop_crossing (:440) and prop_gauge_radius_root (Gauges.lean:232). Separately, the Sources sentence on secondary records (565) should match the fetch-check once G9–G13 are applied: Bridson–Haefliger, Delsarte and Enflo were confirmed from primary text, and the \(L_1\) source is now supplied. |

### Round 2, reader 1

| Finding | Draft lines | Concern or affected text |
| --- | --- | --- |
| ManuscriptLayout-L42-paragraph-1: BLOCKING | 42 | paragraph has 213 words (limit 200) |
| ReaderObjection: UNCLASSIFIED | — | Reader introduction. The individual concerns follow in this report. |
| G1: MATH-FIX | 259 | Scope: CHANGED |
| G2: MATH-FIX | 72 | Scope: CHANGED |
| G3: MATH-FIX | 72 | Scope: CHANGED |
| G4: BLOCKING | 42 | Scope: CHANGED |
| G5: MINOR | 231, 235–239, 257–261 | Scope: CHANGED |
| G6: MINOR | 249–253 | Scope: CHANGED |
| G7: MINOR | 509 | Scope: CHANGED |
| G8: MINOR | 7–16, 93, 141 | Scope: CHANGED |

### Round 2, reader 2

| Finding | Draft lines | Concern or affected text |
| --- | --- | --- |
| ManuscriptLayout-L42-paragraph-1: BLOCKING | 42 | paragraph has 213 words (limit 200) |
| ReaderObjection: UNCLASSIFIED | — | Reader introduction. The individual concerns follow in this report. |
| N1: MATH-FIX | 259 | Scope: CHANGED |
| N2: MATH-FIX | 235 | Scope: CHANGED |
| N3: MATH-FIX | 235-239 | Scope: CHANGED |
| N4: MATH-FIX | 239 | Scope: CHANGED |
| N5: MATH-FIX | 601 | Scope: CHANGED |
| N6: MINOR | 594 | Scope: CHANGED |
| N7: MINOR | 337-347, 353, 363, 367, 373-374, 382, 392, 398, 404, 410, 436, 440-460 | Scope: CHANGED |
| N8: MINOR | 249-253 | Scope: CHANGED |
| N9: MINOR | 427 | Scope: CHANGED |
| N10: MINOR | 509 | Scope: CHANGED |
| N11: MINOR | 153 | Scope: CHANGED |

### Round 3, reader 1

| Finding | Draft lines | Concern or affected text |
| --- | --- | --- |
| ReaderObjection: UNCLASSIFIED | — | Reader introduction. The individual concerns follow in this report. |
| G1: MATH-FIX | 438 | Scope: CHANGED |
| G2: MATH-FIX | 569 | Scope: CHANGED |

### Round 3, reader 2

| Finding | Draft lines | Concern or affected text |
| --- | --- | --- |
| ReaderObjection: UNCLASSIFIED | — | Reader introduction. The individual concerns follow in this report. |
| G1: MATH-FIX | 438 | Scope: CHANGED |
| G2: MATH-FIX | 569 | Scope: CHANGED |

### Round 4, reader 1

No numbered finding in this report.

### Round 4, reader 2

No numbered finding in this report.
