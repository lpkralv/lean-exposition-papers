# OEIS A386660 · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. Paul D. Hanna posed the question. Claude Opus 4.8 proved the limit in Lean in Epoch AI’s OEIS Open benchmark. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 25 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 9–15, 304–328 | The draft calls an earlier model-written summary a human account and omits the repository's full prose proof. | CONFIRMED |
| D02 | DEFECT | 266, 270, 274–275 · Lean 499–522 | The two statements on axiom checking leave the scope of verification unclear. | CONFIRMED |
| D03 | DEFECT | 10–12, 268–302 | The Lean source and benchmark target lack direct, versioned links, and the Mathlib locators lack a revision. | CONFIRMED |
| D04 | DEFECT | 19–21, 36, 74–78, 102, 107, 117, 260, 274–276 · Lean 195–241, 499–522 | The dagger convention leaves theorem-level claims about uniqueness and the base-two expression unmarked. | CONFIRMED |
| D05 | DEFECT | 164, 207–209, 217, 304–328 | Historical asides rely on named sources without direct reference entries. | CONFIRMED |
| D06 | DEFECT | 270–302 · Lean 195, 271, 356, 499, 518 | The concordance gives wrong declaration line numbers in the full public edition. | NOT CONFIRMED |
| I01 | IMPRECISION | 27–34, 88–92, 141–145, 223–229, 244–252 | The overview leaves readers to connect the optimal split with the strict inequality for the selected term. | CONFIRMED |
| I02 | IMPRECISION | 32–33, 88–145, 223–229 · Lean 14–189 | A reusable coefficient estimate is embedded in Proposition 2 and lacks a named internal reference from Proposition 5. | CONFIRMED |
| I03 | IMPRECISION | 17, 32, 92, 98–102, 117, 223 | The closest sources for the exact $1/(n+1)$ bound are harder to identify than the source of the generic bound. | CONFIRMED |
| I04 | IMPRECISION | 3–5, 15, 266–270 | The generation disclosure lists configured models without their roles. | CONFIRMED |
| I05 | IMPRECISION | 9–23, 78, 266–275 · Lean 499–522 | The introduction leaves implicit the difference between Hanna's question, the benchmark target, and the explicit limit. | CONFIRMED |
| I06 | IMPRECISION | 282, 287, 298, 301 · Lean 63–74, 195–213, 473–492, 505–508 | The concordance blurs actual proof dependencies, supporting facts, and unused local hypotheses. | CONFIRMED |
| I07 | IMPRECISION | 203–207 | “Valuation minima” refers ambiguously to valuations and to lower bounds for residues. | CONFIRMED |
| I08 | IMPRECISION | 160–170, 244–252 · Lean 322–336, 458–496 | The subtraction aside invokes the final rate before the text proves it. | CONFIRMED |
| I09 | IMPRECISION | 90–92, 135–137, 145, 182, 217 | Several optional comparisons leave their purpose or supporting inequality implicit. | CONFIRMED |
| I10 | IMPRECISION | 78, 145, 174, 219 · Lean 339–354 | The exposition repeatedly discusses an equality column that cannot occur. | CONFIRMED |
| I11 | IMPRECISION | 104–149, 188, 211, 223–229 | The worked example illustrates the tilt without illustrating the selected residue. | CONFIRMED |
| I12 | IMPRECISION | 176–188, 246–256 · Lean 421–456, 458–496 | The finite bounds yield an explicit rate of convergence that the draft leaves unstated. | CONFIRMED |
| S01 | STYLE | 1–25, 78 | The draft opens with process and credit headings and has no mathematical title, abstract or introduction. | CONFIRMED |
| S02 | STYLE | 90–94, 158–170, 180–190, 201–231, 254 | Citation asides and alternative approaches interrupt short proofs. | CONFIRMED |
| S03 | STYLE | 17, 32, 38–62, 92–107, 160, 168, 174 | Terminology and routine symbols appear before readers need them. | CONFIRMED |
| S04 | STYLE | 17–23, 31–36, 72–86, 106–145, 174–199, 215–231, 240–260 | Previews, recaps and routine algebra checks recur throughout the proof. | CONFIRMED |
| S05 | STYLE | 52–54, 106–117, 264–302 | Lean implementation detail and verification vocabulary interrupt the reader-facing proof. | CONFIRMED |
| S06 | STYLE | 304–328 | The bibliography omits some publication details and uses several third-party copies. | CONFIRMED |
| S07 | STYLE | 20–22, 106, 119, 137, 162, 168, 211 | The Markdown mixes math delimiter styles. | CONFIRMED |

## Revision decisions

### Revision log for A386660, version 2

Finding IDs refer to the consolidated review. The adjudication governs the changes. Section names refer to the revised exposition.

### Round two

The round-two rulings govern this pass. The finding log and reproducible statement check cover all five reports. The revised proof explains why the first column strictly to the right of the crossing works and where the factor $n+1$ comes from. It groups the proofs of Propositions 3–4 and 5–6, keeps all eight statements verbatim, and collects the Lean scope notes in one place. The public Lean citations now reach the ends of the crossing and coefficient proofs.

### First revision findings

| ID | Disposition |
|---|---|
| D01 | Corrected the provenance notice, introduction and references. They credit Hanna for the sequence, Opus 4.8 for the Lean submission, Adamczewski for the benchmark paper and GPT-5.6 Sol for both existing prose accounts. |
| D02 | Replaced the two verification statements with the public-file rebuild, the named declarations and their axiom lists. The appendix also records the version 2 replay and cites Epoch's separate SafeVerify result. |
| D03 | Linked the submission and the benchmark target at full GitHub commit hashes. The target is under apn/data/oeis/Sources/ in the benchmark repository. Pinned Lean and Mathlib. |
| D04 | Marked the uniqueness and base-two identity at the theorem and their derivations. Replaced the dagger convention with explicit scope notes. |
| D05 | Kept direct references for Kummer, Lucas and Granville. Cut the historical claims about Fine, Davis–Webb, Littlewood and Fleck along with the passages that relied on them. |
| D06 | declined: the declaration lines in the 522-line public edition were correct. Kept that edition's locators and pinned the source. The proof text agrees with the 493-line review copy after dropping blank lines. |
| I01 | Put $\min(q\log 2,H(q))$, its maximum, the strict coefficient-versus-modulus inequality and the two finite bounds together in the introduction. |
| I02 | Promoted the estimate to Lemma 2. The proof starts with a binomial probability, and Propositions 3 and 6 cite both applications by number. |
| I03 | Added the exact $1/(n+1)$ references beside Lemma 2. The binary count explains the specialization once. |
| I04 | Named the proof model, version 2 editor and recorded review roles. The original draft lists configured models, and the supplied production record does not assign them drafting or source-inspection roles. Evidence and limits |
| I05 | Distinguished Hanna's question, the finite-row decimals, the benchmark's existence target and the submission's explicit witness. Credited Tsoukalas et al. and Formal Conjectures. |
| I06 | Identified the inputs to each logarithmic comparison and the endpoint values used by the intermediate value argument. Marked the derivative and $H(0)$ as background, and recorded the two unused hypotheses without altering the corresponding statements. |
| I07 | Replaced “valuation minima” with the bound of $1$ per positive column on all-odd rows. |
| I08 | Moved the subtraction comparison to Remarks and derived it from the finite upper bound alone. Proposition 4 directly sums the termwise cap. |
| I09 | Kept the pointwise cap in the introduction and the middle-window comparison in Remarks, with the inequalities that explain them. Explained what the weak estimate permits at the ordinary floor. Dropped the endpoint-mass, coding, tail and Stirling comparisons. |
| I10 | Removed the equality-column detours. The floor successor supplies strictness in Proposition 5, and Remarks proves irrationality once. |
| I11 | Used row $8$ in both examples. Lemma 2 shows the change of mode, and Proposition 6 shows the zero residue at column $2$ and the intact coefficient at column $7$. |
| I12 | Derived $\log a(n)=cn+O(\log n)$ and the induced root error in Remarks. The displayed asymptotic bound controls the size of the error, and the two quoted finite rows are below the limit. |
| S01 | Added a mathematical title, abstract and introduction. Kept the disclosure above the abstract. |
| S02 | Put the proofs immediately after their statements. Moved congruence context and the middle-window observation to Remarks and kept the crossing rationale in the introduction. |
| S03 | Named Pascal's triangle at the start, defined type at first technical use, introduced $k_n$ before the lower bound and defined $o(n)$ where it first appears. Removed the glossary. |
| S04 | Replaced the checklist with a single introduction paragraph and display. The endpoint cap and positivity share one argument, and the two counting factors each have a mathematical source. |
| S05 | Moved natural subtraction, the endpoint convention and the integer recurrence to the Lean appendix. Removed the pipeline's “route” language. |
| S06 | Gave full bibliographic entries and DOI, publisher or author-hosted links for the retained sources. The full-chapter scan remains a secondary link for the precise Cover–Thomas equations. |
| S07 | Converted the manuscript to dollar-delimited inline and display math. Parsed the document as GitHub-flavored Markdown with math enabled. |

### First revision adjudication rulings

| Ruling | Disposition |
|---|---|
| Confirmed defects, imprecisions and style changes | Applied D01–D05, I01–I12 and S01–S07 as recorded above. D06 was declined as directed. |
| 1. Credits and reading condition | Applied D01. The references include the OEIS entry and both earlier machine-written accounts. The prior accounts were cited for provenance. |
| 2. Front matter and disclosure | Applied I04, I05 and S01. Reused the Erdős exposition's authorship and contact wording where applicable. Used $\approx1.7087103$ because the displayed last digit is rounded. |
| 3. Verification and source pins | Applied D02 and D03. Version 2 independently replayed the archived public edition. Verification evidence |
| 4. Structure and asides | Applied I02 and S02–S05. Lemma 2 precedes the cap, summation, rounding and intact-column proofs. |
| 5. Claims outside Lean | Applied D04. The theorem's base-two identification and the uniqueness statement carry the requested scope labels. |
| 6. Optional remarks | Included the short irrationality proof and the logarithmic error estimate, both marked “not formalized.” The note covers A386660. |
| GitHub-only venue | Retained the method-example label and the template's error-reporting contact. No publication step was part of this revision. |

### Version 1 to version 2 statement comparison

| Version 1 | Version 2 |
|---|---|
| Theorem | Theorem |
| Proposition 1 | Proposition 1 |
| Embedded binary coefficient estimate | Lemma 2 |
| Proposition 2 | Proposition 3 |
| Proposition 3 | Proposition 4 |
| Proposition 4 | Proposition 5 |
| Proposition 5 | Proposition 6 |
| Proposition 6 | Proposition 7 |

The historical script compares the version 1 draft with the frozen version 2 text supplied to round two. It checks all eight statement blocks, including their domains and the theorem's definitions. The only normalization is Markdown, whitespace and four identified prose edits in the original. The negative controls change the lower-bound denominator and the theorem's limit expression independently. Run the Python block from v2/.

The comparison passed for all eight blocks. It rejected the altered denominator and the altered limit in the expected statements.

## Second review and decisions

### Round two for OEIS A386660, version 2

Round-two rulings. The five reviews ran in Codex. The Fable verifier and Fable referee reviewed the pre-fix text; see Fable round. The OEIS Open appendix summary and the run metadata's full_proof field were cited for provenance only. The exposition keeps the authorship line, disclosure, credits and verification statement.

Line numbers in the finding log refer to the version 2 text supplied to the reviewers. Public Lean line numbers refer to the pinned 522-line GitHub edition.

### Delta review

Delta report by Astra

The GitHub reporting route now states that repository access is required, with email retained. Corrected the original exposition pointer and replaced workstation-path template links with the template name and line numbers in plain text. The exposition differs only in the GitHub link label; all mathematical statements remain byte-identical.

### Adversarial review

Adversarial report by Astra

| Finding | Disposition |
|---|---|
| 1. Sum and benchmark target | Confirmed the positive-column sum, empty row, positive-index limit and explicit Lean witness. Kept the statements and the distinction between Hanna's value question and the benchmark's existence question. |
| 2. Crossing and decimal values | Kept the values and hypotheses. Named the mean value theorem and endpoint continuity in the monotonicity argument. |
| 3. Binomial bounds and integer weights | Added the probability sum, the adjacent-ratio factors and the averaging step. Put $T_j/n^n=p_j$ before the declaration table in the concordance. |
| 4. Termwise and row bounds | Paired Propositions 3 and 4. The shared proof keeps both column ranges, the endpoint case, positivity and the sum over exactly $n$ columns. |
| 5. Successor, strict comparison and row 8 | Paired Propositions 5 and 6. Kept the floor inequalities, the threshold for an interior column and the strict comparison. The example now shows the contributions from both columns 6 and 7. |
| 6. Logarithmic squeeze and limit | Kept the eventual comparison on the full tail and spelled out the positivity of both arguments to the lower log comparison. Kept continuity and the real-power identity. |
| 7. Ordinary floor, cancellation, rate and middle window | Moved the floor explanation before Proposition 5. Supplied the bound on $a(n)/2^n$, a fixed interval for the derivative estimate, the step from log error to root error and the explicit upper root limit for the window. |
| 8. Congruences and irrationality | Kept Kummer, Lucas, Granville and the irrationality proof. Added the binary-digit reason for the all-odd rows and named exponentiation in the integer identity. |
| 9. Exact-arithmetic checks and challenges | Recorded the report's checks through row 200 and reproduced the two large-row values. The review's attempted counterexamples clarify why the proof fixes $q=k/n$ and takes the floor successor. |
| 10. Lean citation ranges | Extended the crossing link and label to 195–267 and the entropy link and label to 130–192 throughout. Moved the unused positivity proof out of the exposition table and recorded it at the corrected 473–475 in the fact-check. |
| 11. Meaning of the exponent | Replaced “give the exponent” with an explicit upper inequality for interior residues. The maximum is explicitly over real $q\in[0,1]$. |
| 12. Range of the integer-weight formula | Limited the formula to $0\le j\le n$ in the concordance. The fact-check records both natural subtractions in the full Lean definition. |
| 13. Type and congruence references | Kept the exact binary factor and the historical pinpoints. Moved the type references after the probability argument. |
| 14. Provenance and independent Lean check | Preserved the credits and verification statement. Recorded the local replay and moved unused-code details to the fact-check. The two earlier accounts remain citation-only. |
| Verdict | Recorded “PROOF CORRECT” as the report's verdict. The post-fix Fable reviews are recorded below. |

### Referee review

Referee report by Astra

| Finding | Disposition |
|---|---|
| §§1–2. Proof summary, venue and contribution | Kept the GitHub method example and the credit for the existing Lean proof and both earlier accounts. The roadmap now separates the bound on all residues from the lower bound using one coefficient. |
| §2. Optional Robbins citation and Stirling comparison | declined: Lemma 2 gives both bounds needed for the proof, and the finite-row remark already explains the effect of the polynomial factors. |
| §3. Correctness, computations and formal scope | Kept the hypotheses, remainder identity and eventual squeeze. Corrected the weight formula's range and kept the verified Lean theorem distinct from the prose consequences. |
| §4. Disclosure, contact, scope and unused code | Kept the early disclosure and prover credit, moved error-reporting contact to the end, and consolidated scope in the Lean section. Moved unused hypotheses and the local proof to the fact-check. Reading-protocol move declined: the original disclosure carries the required credits, and its wording was preserved. |
| §5.1. Abstract range and fraction | Stated $1\le k\le n$. Defined $H$ and used the explicit fraction $k/n$ in the abstract. Introduced $q=k/n$ as the column fraction in the overview. |
| §5.2. Upper exponent | Wrote the residue inequality and identified the continuous maximum. |
| §5.3. Type paragraph and mode | Explained why $q=k/n$ is chosen and moved the type paragraph after the proof. |
| §5.4. Proof grouping and floor | Gave Propositions 3–4 and 5–6 shared proofs. Moved the ordinary-floor argument to the choice of column and retained both formal statements in each pair. |
| §5.5. Row 8 and optional remarks | Added the comparison of columns 6 and 7. Put the error bound first in Remarks and kept the shorter optional deductions. |
| §5.6. Integer-weight bridge and unused proof | Put $T_j/n^n=p_j$ before the table. Kept the pinned sources and declaration names and moved the unused proof to the fact-check with its full locator. |
| §5.7. Range of tt | Specified $0\le j\le n$ for the formula and $j+1\le n$ for the adjacent identity. |
| §6. Recommendation | Applied the minor revision. Print adaptation declined: the ruling retains the GitHub method example. |

### Cold read by Sol

Cold-read report by Sol

| Finding | Disposition |
|---|---|
| Lines 11, 17. Abstract notation and ranked fix 4 | Defined binary entropy and its interior domain in the abstract. Used $k/n$ directly and named $q$ as the column fraction in the overview. |
| Lines 27–31. The lower half of the display and ranked fix 1 | The overview now names both estimates in Lemma 2, separates their jobs and explains the source of $n+1$. |
| Lines 52–58. Probability proof and ranked fix 2 | Explained the choice of the success probability, defined mode, wrote the sum of the probabilities and used their average. Removed the unused observation about the mean. The type discussion follows the proof and identifies the $n+1$ counts. |
| Lines 82–101, 131. Two jobs of rounding and ranked fix 3 | Put the ordinary-floor comparison beside the successor choice. Explained how strictness secures the residue and how the distance bound retains the exponent. Added the comparison with column 6 in the row-8 example. |
| Lines 156–163. Weight notation and remaining part of ranked fix 4 | Defined tt before the table, connected it to $p_j$ and referred to the estimates by lemma number. |
| Main teaching point | The lower bound now follows the chain from size of the coefficient to equality with the residue to size of the contribution. |

### Cold read by Terra

Cold-read report by Terra

| Finding | Disposition |
|---|---|
| Lines 11, 15. Abstract and ranked fix 5 | Gave the entropy formula, used the column fraction $k/n$ and explained why the full coefficient is the remainder. The roadmap spells out that $k_n$ is interior for all sufficiently large $n$. |
| Lines 27–31. Density and ranked fix 1 | Split the overview into one paragraph for the bound on each residue and one for the contribution from the selected column. Tied both to $c$. Sketch declined: the inequalities in the overview give the comparison on both sides and the reason for choosing the right. |
| Line 37. Meaning of $c$ | Preserved the statement's equation $H(x_*)=x_*\log 2=c$. Made the relationship explicit in the proof immediately below it. |
| Line 52. Type history | Moved the references and type-count discussion after the probability proof and example. |
| Lines 54–58. Probability terminology and ranked fix 3 | Defined $p_j$ using independent trials, defined mode and explained the averaging step. |
| Line 60. Example weights and remaining part of ranked fix 3 | Calculated both weights, their ratio and $p_3/p_2$. Tied the mode at column 2 to the $1/9$ lower bound. |
| Lines 80–103. Payoff and ranked fix 2 | Put the ordinary-floor explanation before the successor, with the strict comparison and its effect on the remainder in the shared proof. |
| Lines 129–141. Remarks | Put the quantitative error first and grouped the remaining remarks by topic after the theorem proof. |
| Lines 143–167. Concordance and ranked fix 4 | Grouped the two pairs of proofs, retained separate statements, and kept verification after the mathematical exposition. Detailed notes on unused code are in the fact-check. |

### Prose audit

Prose report by Sol

| Finding | Disposition |
|---|---|
| Line 1. Title | Used “The limit of $a(n)^{1/n}$ for OEIS A386660.” |
| Line 5. Credit and protocol wording | declined: kept the full disclosure verbatim to preserve the credits and reading condition. |
| Lines 11, 25. Repeated scope | Moved the scope distinction to the Lean section and kept the formal claim and its prose consequences there. |
| Line 15. Introduction and attribution | Removed the redundant finite-row sentence and the repeated decimal and scope tag. Kept the benchmark and model credits. |
| Lines 17, 19, 23, 39. Statement wording | declined: these edits would change statement blocks that must stay verbatim. The theorem's definitions and Proposition 1's full comparative statement are verbatim. |
| Lines 27, 31. Overview | Specified the upper inequality, simplified the maximum argument and named the two vanishing logarithmic terms. |
| Line 43. Scope tags | Removed the repeated tags and grouped the scope in the Lean section. |
| Line 52. Type paragraph | Split the proof from the type references and tied the count to $n+1$. |
| Line 54. Hand-off to the ratio | Defined mode before giving the calculation. Dropped the observation about the mean because the ratio locates the maximum. |
| Lines 60, 106. Row-8 examples | Removed repeated scope tags and used the probabilities and residues directly. The Lean scope paragraph identifies the examples. |
| Lines 62, 69, 90. Proof headings and register | Changed “cap” to “bound,” shortened the endpoint wording and grouped by upper and lower bound. Kept “one intact coefficient” in the Proposition 6 heading because it identifies the proof's actual construction. |
| Lines 69, 78, 88, 97, 115. Repeated proof rhythm | Used a common proof for the termwise and row bounds and a common proof for rounding and the intact coefficient. The limit follows from the two row bounds. |
| Line 88. Floor calculation | Stated the division and convergence directly in the shared proof. |
| Lines 121, 127. Squeeze and base-two identity | Stated why both bounds tend to $c$ and wrote the exponential identity in the theorem proof without a repeated scope tag. |
| Line 131. Delayed explanation | Moved the ordinary-floor calculation to the beginning of the lower-bound section and retained the distinction between coefficient and upper estimate. |
| Lines 133, 135. Cancellation and error | Stated the needed accuracy for estimating $Q_n$ and compared the two OEIS values directly to $e^c$. |
| Lines 137, 139, 141. Remarks and scope tags | Gave the upper root limit for the middle columns, removed the repeated explanation of survival, and stated irrationality directly. One scope paragraph covers all these remarks. |
| Lines 145, 147. Verification and reviewer chronology | Moved the chronology to the fact-check. Rewording the verification statement declined: the ruling preserves the version 2 verification statement verbatim. |
| Lines 153, 159, 160. Concordance wording | Stated positivity and the floor inequality explicitly, and described the remainder identity at line 387. |
| Referee impression and five priorities | Consolidated scope, paired proofs, clarified the abstract and rounding, and moved review roles to the fact-check. The original authorship disclosure remains at the top. |

### Statement check

The frozen input [archived source] matched the working copy byte for byte before editing. The archived script compares the whole theorem, Lemma 2 and all six proposition statements, with the original domains and conclusions. It compares statement text as written, ignoring only blank lines at the boundaries of each block. It also checks the authorship line, disclosure and verification paragraph verbatim. Run from v2/ against the frozen pre-Fable revision.

The comparison passed for all eight statements and the three preserved lines. The checker rejected each changed statement for the expected reason. The historical comparison in the revision log also passed with both of its negative controls.

The review reports and the revised proof account for the steps needed after the earlier shortening. The binomial probabilities sum to one, the chosen probability is largest, and averaging gives the lower factor. The endpoint handles positivity and the row cap. Strict rounding and eventual interiority let the coefficient survive, and the distance bound gives convergence of its entropy. Positivity permits logarithms, and the squeeze and exponential continuity finish the limit. The read-only Lean replay returned exit status 0 and the two recorded axiom lists. Verification and numerical checks

### Fable round

The delta review clarified that Lemma 2 applies to interior columns, replaced the local Lean link with the pinned submission, and updated the review status above.

The rulings govern the edits below. The verifier found the proof correct, and the referee recommended minor revision for the GitHub archive.

### Verifier findings

| Finding | Disposition |
|---|---|
| 1. Theorem, benchmark and explicit witness | Shortened the theorem under ruling 9. Kept the limit formula verbatim and linked the separate uniqueness proof that identifies the Lean witness. Checked the pinned benchmark target. The report's Lean evaluation and OEIS comparison support the sequence definition. |
| 2. Proposition 1 and crossing values | Kept existence and the comparisons verbatim. Recomputed the crossing and both constants. Added the left-half concavity argument outside the formal proof. |
| 3. Lemma 2, its checks and the integer weights | Kept the bounds, recurrence, mode proof, weight normalization and row-8 probability example. The verifier's exact sweep and controls support them. Credited Cover and Thomas and Csiszár–Shields explicitly. |
| 4. Uniform residue bound and row bound | Kept Propositions 3 and 4 and their three-case proof. The exact source ranges cover the term bound, positivity and the sum. The verifier's numerical checks and lower-rate control are supporting evidence. |
| 5. Floor and strict successor | Kept both statements and their proof. Clarified the guarantee at the successor, logged the exact floor exceptions and checked the corresponding declarations. Retained the verifier's floor-removal control as report evidence. |
| 6. Log squeeze and exponential limit | Kept the limit and proof. Added the three convergence lemmas to the concordance. The verifier's numerical check covers the eventual sandwich. |
| 7. Row 8 and two OEIS values | Kept row 8 in the probability proof. Replaced it as the lower-bound example with row 100. Recomputed the two large-row values and their differences from the limit. |
| 8. Error, cancellation, all-odd rows and irrationality | Kept the error estimate, cancellation identity, congruence remark and irrationality proof. Used the referee's limsup wording and recorded the two finite differences as computations. Adding the verifier's wider empirical series is declined: the two OEIS rows suffice for the comparison. |
| 9. Overall proof and scope | Kept the distinction between the OEIS value question and the formal existence target. The introduction reports the published accounts without a priority claim. |
| 10. Lean replay, axioms, controls and run records | Preserved the verification paragraph verbatim. The report records both cached-build replays, the three controls, the toolchain, SafeVerify record and model annotations. This pass checked the public bytes and concordance. |
| 11. Exact line numbers, anchors and labels | Rechecked all submission ranges and pinpointed calls against the SHA-256-matched local file. Checked the pinned target and its locators. |
| 12. Blank lines in the review copy | Dropped the review-copy description from the exposition. Recorded the 29 deleted blank lines and the 44/15 counts in the fact-check. |
| 13. Three omitted limit lemmas | Named the two log limits at public lines 401–418 and the entropy limit at 440–444. |
| 14. Loose ranges | Used 339–353, 421–437, 447–455, 356–397, 369–386 and 137–192 for the respective citations. |
| 15. Floor estimate | Wrote that the upper estimate is always at least the modulus there. Recomputed the three coefficient exceptions in rows 4–1500. |
| 16. Existence and uniqueness | Adding uniqueness to Proposition 1 is declined: ruling 7 keeps the formal existence statement. The abstract and theorem lead to the separate uniqueness argument. |
| 17. Citations | Used the confirmed OEIS, arXiv, type-class and Granville references. Replaced links to third-party copies with publisher DOIs. Kummer and Lucas page-level checks are declined under the ruling that leaves those pinpoints as supplied. |
| Reproduction and unchecked scope | Retained the report's provenance for the Lean replay and its controls. A fresh-clone build, a new SafeVerify run, the historical reading condition and the private repository are outside this pass. The updated fact-check records the checks run here. |

### Referee findings by section

| Finding | Disposition |
|---|---|
| §1. Proof summary and additions | Kept the proof and its prose consequences. The introduction now identifies the motivation, numerical example and Lean concordance as the note's contributions. |
| §2. Significance, audience and venue | Kept the GitHub method example and cited the existing OEIS and metadata accounts. A journal adaptation is declined: it would require a different manuscript. |
| §2. Credit and priority | Named the textbook proof and the binary case of the integer proof. The introduction describes the public accounts and the run credit. A priority claim is declined: the referee could not exclude earlier unreleased proofs. |
| §2.1 missing references | Added OEIS A386661–A386663, confirmed against the OEIS source records. A076541 is declined: its modulus is outside the companion family covered by ruling 10. |
| §2.2 sharper binomial references | Declined: the note uses the elementary type-class bounds. References for the sharper Stirling factor are unnecessary for them. |
| §2.3–4 original type-class reference and largest-term principle | Declined: the existing checked sources give the needed bound and the proof spells out the largest-term comparison. The additional pinpoints were suggested from memory. |
| §2.5 Comparator cross-check | Declined: the report did not establish the status of this submission, and the verification paragraph is preserved. |
| §2.6 Davis and Webb | Declined: Granville already supplies the congruence background and the proof needs only sizes. |
| §3. Checks and limits of review | Used the referee's independent calculations and source inspection as corroboration. The verifier checked the Csiszár formulas and Granville, and replayed the pinned public Lean file. The revised fact-check documents those checks. Kummer and Lucas pinpoints stay as supplied. |
| §4. Figure, worked row and method | Added a curve table with the crossing, the row-100 comparison and the sentence describing the elementary residue facts used in the proof. |
| §4. Road map, heading levels, prose and disclosures | Simplified the theorem and defined an interior column. Changed prose where the rulings called for it. Combining or renumbering statements is declined to preserve the statement-by-statement map. Disclosure and verification rewrites are declined under the preservation instruction. |
| §6. Recommendation | Applied minor revision for the GitHub archive. A journal or arXiv adaptation is declined: it is a separate publication project. |
| Appendix A | Declined: the sharper prefactor, second-order correction and threshold asymptotics are beyond the verified proof. The finite-row differences are reported as computations. |
| Appendix B | Declined: the proposed companion and other modulus limits go beyond the scope of the Lean proof. Added the three companion links only. |

### Referee specific comments

| Comment | Disposition |
|---|---|
| 1. Byline | Declined: the user required the initiator line to stay verbatim. |
| 2. Abstract | Added the row upper bound and used explicit column inequalities. A second model disclosure is declined: the opening disclosure already identifies the automated exposition. |
| 3. Earlier accounts and priority | Added both complete accounts, the link from OEIS and what the note adds. A priority claim is declined because the record is incomplete. |
| 4. Companions | Linked the three OEIS entries without assigning limits. |
| 5. Theorem | Moved the definitions above a shorter theorem, dropped the unused column-zero residue and kept the limit formula. |
| 6. Uniqueness | Ruled out the left half by concavity and linked the proof from the theorem and abstract. Changing Proposition 1 is declined under ruling 7. |
| 7. Residue bounds | Wrote “every residue” and defined the interior range where Lemma 2 applies. |
| 8. Punctuation | Added the full stop to the overview display. |
| 9. Endpoint continuity | Added the endpoint limit and finished the comparison in Proposition 1's proof. |
| 10. Textbook proof | Credited Cover and Thomas, (11.41)–(11.52), including the adjacent ratio, and Csiszár and Shields, Lemma 2.2. |
| 11. Probability example | Declined: the small example still shows the mode calculation. The later example now uses row 100. |
| 12. Types and integer weights | Defined a type class, tied the factor to the binary count, and summarized the integer-weight argument where it is credited. |
| 13. Third-party copies | Replaced the Cover–Thomas and Csiszár links with publisher DOIs. The Csiszár–Shields citation now goes to its publisher DOI as well. |
| 14. Positivity | Declined: the endpoint case establishes positivity where the residue is evaluated, and Proposition 7 already cites that fact. |
| 15. Floor motivation | Distinguished the estimate from the exact coefficient and specified the computed exceptions. |
| 16. Domain of the floor index | Declined: narrowing the domain would change Proposition 5 and its match to Lean. |
| 17. Worked row | Used row 100 and checked both caps, the intact chosen column, the largest residue and the share of the nearby columns. |
| 18. Lower logarithm | Declined: the current sentence places positivity immediately before taking logarithms, and the concordance names its use. |
| 19. Sharper finite error | Added the recomputed OEIS differences. The sharper prefactor and second-order asymptotic are declined under the rulings. |
| 20. Cancellation | Declined: the existing final sentence already states the accuracy required to recover the residue sum by subtraction. |
| 21. Middle-column bound | Used “limsup.” Kept the explicit comparison with the limiting exponential scale. |
| 22. Congruences | Added the size-only sentence in the overview. Removing the historical example is declined: the ruling leaves the congruence pinpoints in place, and the example gives their context. |
| 23. Irrationality | Declined: the existing deduction suffices for the crossing discussion. The comparison with other moduli and the unchecked transcendence sketch lie outside the rulings. |
| 24. Scope after the theorem | Explained existence in Lean and linked the separate uniqueness proof immediately below the theorem. |
| 25. Reviewer roles and Comparator | Declined: the verification statement stays verbatim and the Comparator outcome for this submission is unconfirmed. |
| 26. Public and review copies | Linked the public copy directly and gave the review roles their own link. The blank-line accounting appears in the fact-check. |
| 27. Entropy lemma range | Started the range at the declaration of the named entropy identity. |
| 28. Lower bound range | Corrected the endpoint to 397 and widened the subrange to include both comparisons used. |
| 29. Reporting errors | Declined: the existing email already provides a public reporting route. |
| 30. Lucas publication history | Declined: the report's additional issue ranges were given from memory, and the ruling preserves the existing pinpoint. |

### Fable round statement check

The frozen Fable input has the SHA-256 named in the rulings. Run the script from the review directory. It compares the headings and statement blocks as bytes. Rulings 7 and 9 authorize the theorem's wording change, so the script checks the theorem's displayed conclusion verbatim and checks all seven numbered statements in full.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 9 | Paul D. Hanna's sequence, 27 July 2025. It sums the positive-column least residues of the binomial coefficients, and the entry asks for the root limit. — OEIS A386660, definition, Comments and Author. The live search index also exposed the corresponding internal fields, %N, %C and %A. The direct fetch in the first revision returned HTTP 403. The OEIS source record gives the definition, comment, offset and author in fields %N, %C, %O and %A. The entry begins at $n=1$. The value $a(0)=0$ in the theorem extends the same formula by an empty sum. Lean sum |
| 25 | Drafting, review and source-inspection roles. — Original exposition lists gpt-6.1-terra, gpt-6.2-astra and gpt-6.2-sol as configured. It does not name the drafting or source-inspection model, so individual version 1 assignments are unverified. Codex revised and fact-checked version 2. Fable verifier rebuilt and inspected the public file, and Astra adversarial reviewer checked and replayed the shorter input. Fable referee and Astra referee reviewed the mathematics, sources and presentation. Sol and Terra cold-read the exposition, and Sol audited the prose. See each report's opening and verdict, and the first-round reviewer verdicts. |
| 194 | The shell fetch could not resolve the raw GitHub host. GitHub's web view confirmed the source and line count, and the verifier's digest identified the byte-exact file. Restoring the 29 omitted blank lines in the supplied copy reproduced the full digest. The script checks that digest, the two blank-line counts and all submission links and pinpoints in the exposition. The benchmark target's lines 24–25 and 45–48 were checked against the pinned target and the Fable verifier's line comparison. The Fable verifier's Lean replay is recorded in finding 10 of the report. |
