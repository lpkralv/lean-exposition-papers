# A conditional circuit lower bound from flatness · review record

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Current status](ISSUES.md) · [Reading guide](README.md)

The excerpts below record AI reviews and editorial decisions. File and line references identify the drafts under review.

These decisions refer to the November text. Mentions of other files describe the original review materials. The series edition replaced the old archive links and changed the credits.

## Round 2 review

The original line numbers and proposition numbers below identify locations in the review inputs. Numbers in the disposition column refer to the revised exposition. The old-to-new map and the statement check are in REVISION-LOG.md.

## Rulings

| Ruling | Disposition |
|---|---|
| 1 | The title, abstract and introduction state the flatness condition. The introduction quotes the source at §2.1 p. 6, reports that no flat field is known, explains the two branches, and gives the problem, the idea and the plan. |
| 2 | The introduction links piece 1 and the Lean call from `thm_flat_simple` to the fixed-$k$ result. It identifies the explicit rate as the contribution of piece 2. |
| 3 | “What the long part buys” uses the star through the origin and contracts its center leg. It records the common tolerance, the threshold $324(k-1)/7$, the $\ell=100k$ comparison and the projected powers $5/4$ and $4/3$. The tree argument is marked as reviewed and unformalized. |
| 4 | Appendix B opens with the state-count growth and complementary energy budgets, before both the midpoint and determinant propositions. Proposition 14 shows the normalized square roots explicitly. |
| 5 | Propositions are numbered in reading order. The fan guide supplies the stable length, scale, mean square, midpoint defect and obliquity before Proposition 11 uses them. Proof-local symbols are introduced at their operations. REVISION-LOG.md records the number map. |
| 6 | The exposition ends with bibliographic entries and absolute links. FACTCHECK.md uses absolute source links and names unpublished review evidence in plain text. |
| 7 | Verification and provenance credits Louis P. Slothouber as initiator, identifies the automated draft and AI review, records the absence of human mathematics checking, and supplies both error-report channels. |
| 8 | The cut overview compares $1/14$ to the theorem's $1/16$ over the full range. The diagram adds the extension-to-subdivision and network-to-crossing dependencies. Proposition 14 states Weyman's offset convention. The Raz label is fixed and model-name link labels are gone. The four supplementary claims have the requested tags. |
| 9 | Inline and display math use dollar delimiters, including in blockquoted statements. Checked the syntax against GitHub's documentation. The private repository prevented a rendered-page check. |
| 10 | The introduction credits Valiant and Bürgisser where it describes the reduction. The related-work section cites both surveys. Proposition 1 defines spectral pullback before its use at the site placement and the cube restriction. |
| 11 | The cold reads and audit are mapped below. REVISION-LOG.md gives the reasons for declined changes. |
| Statement identity | The script in REVISION-LOG.md matched all 21 propositions, Lemmas A–C and the theorem after number and format normalization. It rejected separate mutations of the theorem and Proposition 10. |

## Verifier Fable

| Finding | Disposition |
|---|---|
| 1–3 | The theorem and flatness definition are preserved. The cut overview and Proposition 10 spell out the order of placements, approximant and cut. The read-only import again reported the three axioms in FACTCHECK.md. |
| 4 | The verified constants and computations remain in Propositions 7–11 and 13–18, Lemma B and the projection. The regrouped proofs give the same hypothesis and conclusion at each statement. |
| 5 | The input threshold, competing-cut example and determinant sign remain tagged and documented. |
| 6–7 | Corrected the Raz section sign and replaced the model-labelled link with the Lean orthogonality citation beside the derivation. |
| 8 | Tagged Meixner normalization, the Frobenius interpretation, the constant six and the sharper first-coordinate shift. Added the state-count source. |
| 9 | Proposition 1 uses $r,r'$ for label counts and describes the regrouped object as a copy tensor. |
| 10 | The cut diagram includes both missing dependency chains. Propositions are numbered in order of appearance. |
| 11 | The cut overview distinguishes the limiting comparison from the finite-tolerance calculation and the theorem. Proposition 10 identifies the scalar inequality as already independent of the cut and spectral point. |
| 12–13 | Proposition 12 now says four bounds and cites Proposition 21 at the shared draw. Math uses dollar delimiters. |
| 14 | declined: the exact small-$k$ comparison sits beside the theorem and the active-variable count. The abstract stays focused on the result and its hypothesis. |
| 15 | The paper's quoted passage, E.10 and Q.1 and the local build metadata were checked directly. FACTCHECK.md records citation limits and the private link. |
| 16 | The flattening example exhibits a class of prices. declined: the Hilbert-space consistency calculations and failed counterexample search add no evidence of a flat field. |
| 17 | The introduction and projection explain the result's conditional significance. The related-work note gives model-specific comparisons and omits a current-best claim. |

The verifier's attacks on statement drift, mixed quantifiers, swapped rank budgets, reflection, sign, numerical constants, Euclidean counterexamples and triviality found no correction to the formal claims. The corresponding proof passages and the input-count calculation remain. This round used the existing build and did not run Comparator.

## Adversarial Astra

| Finding | Disposition |
|---|---|
| 1 | Proposition 14 defines the exact radii in the quarter disk, separates the log-count errors and takes a common subsequence of those radii. |
| 2 | Proposition 1 defines pushforward and spectral pullback with their wire and copy identities. The two later applications use these maps. |
| 3 | The target section specifies finite local index sets, and Proposition 5 names the active party set and handles the scalar and zero cases separately. |
| 4 | The overview and Proposition 10 distinguish $319/3600$, the finite-tolerance calculation, $1/14$ and $1/16$. |
| 5–6 | Proposition 14 explains the Weyman offset, tags the partition and sharper count calculations, and cites the Lean count and limit. |
| 7 | Proposition 13 states the nonzero Meixner parameter and continuation. The projection defines matrix size and calls the fit sufficient. |
| 8 | Provenance distinguishes draft and revisions. Appendix B supplies the fan quantities and four directions before the recurrence. The determinant proof uses local $y,t,\zeta,R$ and the Raz link has a section sign. |
| 9–14 | Preserved the formal statement, circuit model, input threshold, copy and network restrictions, balanced coefficient extraction, the type-count argument and the competing-cut check. The exact-sum explanation now precedes the polynomial proof in Appendix A. |
| 15–16 | Appendix C explains the cover axioms and extension. Proposition 12 names the common draw and the four subdivision bounds. |
| 17–18 | Kept the orthogonality, block elimination, reflection and evaluation; added the block layout and a two-state example. |
| 19 | The repaired proof uses the normalized degree radii for the same selected tensor. It explicitly maps the separated factors from the integers into the field. |
| 20–21 | Kept the shift and stable-length arguments and the parallelogram estimates. Added the midpoint inequality for the successive lattice increments and explained the two-row calculation. |
| 22–23 | The fan guide gives the sampled window, the reason for the shear and the order of limits. The four estimates and the quadratic cancellation remain. |
| 24 | declined: the sup-norm counterexample would add a side argument about which metrics can be prices. The proof identifies where it uses the stronger crossing property. |
| 25–26 | Introduced simultaneous configuration averaging and exact preservation of the old copy value. The cut and tolerance order, hub signs and finite rate computations are explicit. |
| 27 | The projection identifies the two families, their matrix size, the sufficient fit and factor-five transfer. |
| 28 | The remaining literature comparisons are in the references and FACTCHECK.md. The interpolation comparison is dropped as described below. |
| 29 | FACTCHECK.md states the scope of the import and the source-access limits. declined: the precise Bini–Lotti–Romani attribution could not be established in this round from primary text. |

## Referee Fable

| Location | Disposition |
|---|---|
| §1 | Kept the five mathematical stages. The main proof now ends with the rate and projection, followed by supporting proofs. |
| §2(a–d) | The title and opening identify the unresolved hypothesis, the active-variable interpretation and classical degree-based context, the role of piece 1, and the qualified tree comparison. The projected exponents apply to the family circuits, with the network exponent kept distinct. |
| §2(e) | The provenance note specifies what was read. declined: a comparison of the two expositions would require reading source sections outside the permitted set. |
| §2(f) | Added a cut pseudometric from a concrete flattening. declined: a price-classification or consistency detour would go beyond the conditional argument. |
| §2 credits and references | Kept the literature credits that contextualize the proof, added both surveys, Baur–Strassen and Forbes, and supplied a bibliography. declined: the optional wider bibliography on balancing, rank barriers, duality, graph tensors and curvature would need a separate literature discussion. |
| §3 checks | Preserved the checked statements and the worked input, determinant, hub, cube, fan and shift calculations. FACTCHECK.md gives the revised number locators. |
| 1–5 | Clarified the rate coefficients, completed the dependency diagram, explained Weyman's offset, corrected “wire” to “copy tensor,” and tagged the supplementary limit and other calculations. |
| 6–9 | Gave the explicit limit bound and positivity threshold, explained why integer factors survive in every field, spelled out the subsequence for a general price, and explained the three cover axioms. |
| 10–14 | Added state-count motivation, the two-state determinant example, pre-use fan definitions and strategy, and a problem–idea–plan introduction. |
| 15–16 | Moved verification detail to its own section. Added full references and absolute citations. The unpublished fact check is named in prose. |
| 17–19 | Reduced local determinants to ordinary variables, removed the early and late symbol tables, and moved technical proofs and conventions to appendices. The formal statements keep their notation and the text defines “spectrum” where it quotes the Lean terminology. |
| 20–25 | The title is conditional. The provenance credits the initiator, the target gives the $k=3$ trace example, the cut overview explains the uncontrolled scale, the input paragraph states the exact crossover, and the provenance records the occurring-variable variant and field universe. declined: the optional general comparison of the two spectra's full classes is outside the proof. |
| 26–30 | Removed stray emphasis, introduced both labels with a two-cut example, gave the cube estimate a plain-language entry, removed the early glossary, and defined the copy exponent at first use. The wording in Proposition 1's statement was preserved. |
| 31–36 | Gave the VSBR journal reference, led with the exact-sum construction in the proof, stated the nonzero scalar case, explained the competing-cut example, spelled out the scalar limit, and identified the synthetic point for each leg index. |
| 37–40 | Corrected the comma, parenthesized the linear coefficient in the cancellation, removed the model-labelled link and displayed the determinant's block layout. declined: naming every level map would add a symbol to a short induction. |
| 41–45 | Identified the exact squared norm in the crossing proof and gave the lattice average's purpose. declined: the parity refinement, the exact Hardy–Ramanujan constant and a replacement name for (*) are unnecessary for the estimates. The partition interpretation remains. |
| 46–50 | Simplified the empty-chain case, explained mutual restriction, moved the purpose of positive-factor preservation to its first use, and repaired the Raz reference. Added Forbes and Baur–Strassen. |
| §6 | The companion now has an accountable contact and a continuous main argument. declined: journal submission, combining both pieces and securing human mathematical review are outside this revision. |

## Referee Astra

| Location | Disposition |
|---|---|
| §1–2 | Kept the roles of the two labels and the source credits. Moved Valiant and Bürgisser to the reduction, named iterated matrix multiplication, and added both surveys. declined: the additional Raz tensor-rank reference and formula discussion would expand the related-work scope. |
| §3 | Corrected the compactness step, defined pullback before use, and mapped both integral factorizations into the field. The checks of the theorem, hub constants and cube recursion remain valid. |
| §4 | Introduced the random sign model before the cube proposition. Explained the synthetic midpoint and transport. The main proof ends before the polynomial, determinant, lattice and gauge appendices. The fan overview now explains the cancellation. |
| §5.1–2 | Distinguished declared and active variables and added the flattening spectral point, its pair prices and its copy exponent. |
| §5.3–5 | Compared the coefficients in their respective bounds, explained the shared restriction of the words $ab$ and $ba$, and introduced all four directions beside the recurrence. |
| §5.6–7 | Kept the Frobenius identification and simplified the determinant variables. declined: the exact partition asymptotic would add an external theorem to an elementary count already sufficient for the proof. |
| §5.8–9 | Defined matrix size and sufficient fit, displayed $k\ell=100r^3$ and $\ell k^{3/2}=100r^4$, and fixed the Raz section sign. The companion fact check ships with this revision. declined: there is no confirmed public companion URL to link. |
| §6 | Applied the requested changes to the main proof, crossing proof and appendices. Journal fit remains outside this revision. |

## Cold read Sol

| Location | Disposition |
|---|---|
| Lost thread, L64–77 | The cut overview gives the uncontrolled-scale obstruction, the $cH_\Phi\log_2 J$ correction, the scale comparison, and the simultaneous guarantee before the cut is chosen. |
| Lost thread, L244 and L273–275 | Defined pullback by evaluation on the regrouped tensor and explained positive-product preservation at the first midpoint application. |
| Lost thread, L308–317 | Appendix B defines the fan quantities, displays and labels the four directions, and explains the oblique cross term and the order of limits before the recurrence. |
| Lost thread, L347–385 and L466–483 | The determinant introduction explains the two bounds for one coefficient. Appendix B connects state counts to the squared budget, and Proposition 16 explains the signed increments and the two-row scale. |
| Terms and operations | Defined the wire price and closure in the target section. The cut overview defines endpoint legs and the copy exponent. Proposition 5 defines the type and distinguishes active parties from nonzero entries. The pullback note explains a shared site. The projection defines grid completeness and $m$. |
| Ten-line retelling and ranked fixes 1–4 | The cut and cube overviews follow this progression, the exact-sum proof comes before coefficient extraction, and the determinant proof starts with the two routes, an example, and the complementary budgets. The tree remark quantifies the extra cost and connects it to the threshold. |

## Cold read Terra

| Location | Disposition |
|---|---|
| Retelling and L64–71 | The cut overview distinguishes both labels with a two-cut example, gives the endpoint signs and states the same-approximant estimate. |
| L177–198 | Proposition 5 defines the type and leads with the exact sum, then sends the reader to the polynomial argument. |
| L259–293 | The cube overview explains the random antipodes and gives the simultaneous $k=2$ example before the general maps. |
| L308–317 and L522–578 | Appendix B defines the midpoint defect and stable length first, labels the sampled window and the four directions, and explains the successive limits. |
| L334–407 | The determinant proof starts with the route design and a two-state example, then shows the factorization and the complementary degrees. |
| L474–495 | Proposition 16 explains why the two rows are chosen and displays the discrete convexity inequality for increments. |
| L584–646 | The cube proof explains why both the old wires and prescribed copy tensor must be preserved. Appendix C introduces the role of spectral extension before its gauge proof. |
| Ranked fixes 1–6 | Implemented in the cut and cube overviews, exact-sum proof, fan window and roadmap, determinant and extension proofs. |
| Ranked fix 7 | Moved the provenance and verification details to the end. The introduction gives the projection context after describing the fixed-$k$ bound. declined: kept the input-count comparison beside the theorem, where it qualifies the stated bound. |

## AI-text audit Sol

The row labels are the audit's original line groups. Formal statement wording is covered by the identity check.

| Location | Disposition |
|---|---|
| L3, L7, L11, L13, L15, L36, L51, L686, L696 | Moved date to byline and drafting and checking details to provenance. Used a direct price definition. Explained the diagonal parameter choice once in the opening and used the grid condition in the application. |
| L38, L45, L47, L51 | Gave the theorem a heading. Put the dichotomy in the introduction and the supplementary calculation convention beside the theorem. |
| L49, L53, L55, L69, L71, L75, L201, L235, L244 | Used “cut inequality” and “bridge coefficient.” Removed emphasis in the overview and named the two label costs. The limit and the finite tolerance now have their own coefficient statements. |
| L77, L91, L112, L150, L217, L297, L582 | Removed redundant reading instructions, notation and setup. The cut, fan and extension transitions state which estimates do the work. |
| L135, L137, L154, L156 | Used explicit equality tests, the shared global balance thresholds and the original gate indices. |
| L177, L186, L188, L197, L199 | The exact proof defines the active parties and the common selector. Appendix A handles the polynomial count and root limit. Removed the duplicate application recap. |
| Source cards L110–661 | Used “Lean source” notes with declaration links, including the state-count and pullback anchors. |
| L211, L225, L229, L233, L253, L257, L273, L275, L277, L317 | Used concrete logarithmic, hub, transport and limit statements. Named the positive hub norm and uniform tolerance. The midpoint proof ends with the defect inequality. |
| L327, L329, L337, L339, L419 | Used one draw for all subdivision heights, stated the four bounds, and described the two rank cuts and routes directly. |
| L352, L365, L383, L385, L387, L392, L399 | Simplified the determinant notation and source labels. Broke the proof at coefficient truncation, inversion and evaluation. Described the formal unit factor directly. |
| L426, L428, L434, L436 | Kept the existence proof for the limiting count, stated what the two radii measure, and used “bridge coefficients” through the compactness step. |
| L143, L289, L347, L428, L466, L565, L675–682 | Simplified the local determinant variables and removed the delayed notation table. declined: wholesale renaming of the other proof variables would require synchronized edits to formulas already checked in the previous round. Their meanings are given at first use. |
| L452, L466, L477, L481, L487 | Used the homogeneity formula, explained the row length and stated the weight replacement estimate directly. |
| L504, L508, L550, L552, L559, L561, L563, L565, L578 | Explained the two mesh scales, offset and range of each direction. The oblique bound is named, and the lower bound at each displacement passes to the stable infimum. |
| L594, L602, L604, L621, L623 | Explained the growth radius, localization, the unit test and the role of positive factors in the extension. |
| L642–646 | The paragraph describes finite subsets and their joint retractions. Appendix C keeps the compactness argument and the same finite restrictions. |
| L667–675 | Removed the duplicate lemma summaries and the local-symbol glossary. Kept brief degenerate-case conventions in Appendix C. |
| L686, L690, L694 and five priorities | Defined the projection fit, used both branches where relevant, and gave the actual depth and characteristic assumptions in related work. The continuous main proof, uniform terminology and proof-local definitions implement the audit's five priorities subject to the notation choice above. |

## Delta review fixes

1. Added $k\ge2$ and $\ell\ge1$ to the sufficient grid condition. The condition is in prose, outside the numbered statements; both subsequent parameter choices satisfy it.
2. Scoped the flat-field wording in the abstract and introduction to the source and its reviewers.
3. Identified the abstract's vertex and bit counts, introduced the integer projection parameter $r$, and reset $N$ as an arbitrary positive integer with the Proposition 5 polynomial sum in Appendix A.
4. Removed the stray citation separator and restored the verb in the stable-length argument.
5. Linked the companion and disclosed access limitations for the original archive.

A direct byte comparison against the pre-fix exposition matched all 25 numbered statement blocks. An in-memory change of the theorem denominator from 16 to 15 was detected as a change to that block. The sorted concatenation of the original statement blocks has SHA-256 `680c24182654d1ef6d2c34943ed68e0157c92fdf197d9d30e7a24d703318cdc7`.
