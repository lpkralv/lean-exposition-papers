# Erdős 18 · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The Lean proof is by vinnor. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 25 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 142–146, 667 | The description of Vose’s sequence as having a squarefree odd part is wrong. | See decisions |
| D02 | DEFECT | 3–18 | The front matter groups unlike sources under “Human accounts” and puts release metadata on the problem-page link. | See decisions |
| D03 | DEFECT | 13, 20–32, 103, 536 | The journal-facing draft omits the closest 2026 comparisons. | See decisions |
| D04 | DEFECT | 16–18, 368–386, 402–406 | Reported exponential cutoff in the linked five-page account. | See decisions |
| I01 | IMPRECISION | 42, 322–342 | The central covering round blurs subset sampling, coordinate selection and what is injective. | See decisions |
| I02 | IMPRECISION | 20–32, 48–69, 103, 536 | The theorem’s relation to the original questions and to the remaining gap is implicit. | See decisions |
| I03 | IMPRECISION | 569–581 | The dyadic intermediate-width rate skips the calculation that makes the guarded family available. | See decisions |
| I04 | IMPRECISION | 212–264, 296–306 | The field-to-joint gain is difficult to reconstruct from the narrative. | See decisions |
| I05 | IMPRECISION | 362–398 | The substrip choice and the two bounds that turn congruence into an exact digit are scattered. | See decisions |
| I06 | IMPRECISION | 423–449 | The three tail ranges obscure the reason for the residual factor and the single recursive call. | See decisions |
| I07 | IMPRECISION | 125–156, 160–180, 337–340, 396, 435–441 | The reserve and band hypotheses appear before their arithmetic jobs are visible. | See decisions |
| I08 | IMPRECISION | 154, 346–358 | The slack comment blurs asymptotic and explicit round bounds, and the lift budget uses an avoidable cutoff calculation. | See decisions |
| I09 | IMPRECISION | 75, 410–412, 629, 641 | The Stewart–Sierpiński citation conflates the general characterization and the sufficient multiplication step used here. | See decisions |
| I10 | IMPRECISION | 453–455, 516–528, 534 | The extraction vocabulary obscures verification scope and the direction of the wrapper. | See decisions |
| I11 | IMPRECISION | 489–499, 521, 534 | The library attribution leaves the Mathlib input to the prime-count estimate implicit. | See decisions |
| I12 | IMPRECISION | 583–589 | The odd-tag transfer states the conclusion without showing how the input law changes. | See decisions |
| I13 | IMPRECISION | 38–46, 75–81, 332–358, 441–449 | The sources of the logarithms and the cost of reaching majority are spread across the draft. | See decisions |
| I14 | IMPRECISION | 75, 103, 142–146, 536, 647–687 | The historical account lacks several close references and leaves the scope of the Vose comparison implicit. | See decisions |
| S01 | STYLE | 1–46, 530–538 | The draft opens with generation metadata and reaches the mathematical context after the concordance. | See decisions |
| S02 | STYLE | 38–69, 75, 160–180, 212, 268 | The overview and notation table introduce too many construction terms before their first use. | See decisions |
| S03 | STYLE | 103–115, 142–146, 182–198, 228–230, 304, 330, 352–354, 382–394, 433–437 | Citation tours repeatedly interrupt active proofs. | See decisions |
| S04 | STYLE | 32, 73–81, 101–111, 154, 180–204, 286–306, 346–358, 374–449, 534, 557–639 | Repeated post-display glosses, recaps and accounting language slow the argument. | See decisions |
| S05 | STYLE | 160–180, 204–208, 238–264, 352–358, 416–421, 445–449 | Numerical cutoffs compete with the structural proof. | See decisions |
| S06 | STYLE | 75, 451–455, 530–645 | The full dyadic development makes the bounded-index step harder to follow. | See decisions |
| S07 | STYLE | 453–528, 647–687 | The concordance reads like a program trace and some bibliography entries are hard to navigate. | See decisions |

## Revision decisions

### Revision log

Version 2, 30 November 2026. The first-round decisions below use the finding IDs from that round's adjudication and consolidated review. Both records belong to the first-round archive. The preserved v2 draft is the starting point for round 2.

### Findings and rulings

| ID | Ruling | Revision and location |
| --- | --- | --- |
| D01 | Accepted | The introduction identifies the odd part of Vose's construction as a product of squares of distinct odd primes. It cites both Vose papers and Yokota's matching-order result with the restricted sequence made explicit. |
| D02 | Accepted | The byline and opening disclosure follow the supplied A386660 wording. The provenance note identifies vinnor, Louis P. Slothouber, the release, toolchain, commit, declaration, model roster and corrections address. The problem and release have separate links. “Author's accounts” points to the Hexagon manuscript and pinned PROOF.md. The fact-check states the evidence and limits for the AI credits. |
| D03 | Accepted | One introductory comparison paragraph gives JenW1N's formal subpower factorial bound, Price's infinitely-many-practical-integers result with the explicit coefficient in the van Doorn and GPT-6 Astra Pro manuscript, and the Howe–Huffman–Kohlmeyer–Kruer factorial preprint. The posted Price and van Doorn sources support the claim and credit. Journal refereeing could not be established, so the exposition calls it a posted manuscript. The counting lower bound is next. |
| D04 | Declined | The review brief's proposed discrepancy was rejected in the adjudication. Proposition 7 uses the cutoff $2m^6$ as in PrimeFieldCovering.lean:3061. The exposition makes no discrepancy claim about either author's account. |
| I01 | Accepted | “One covering round” labels each factor of the lift and works a three-coordinate CRT example. Proposition 6 samples one unordered subset, states the injection for the tuple and displays the deficit-weighted gain. Ranking chooses a subset in the fixed conditioning order. |
| I02 | Accepted | The introduction defines practicality and $h(N)$, derives the three problem consequences, and proves the counting lower bound with zero-padded words. Proposition 8 uses $m_0$ for the half index. |
| I03 | Accepted | Proposition 9 introduces the width regimes before the families and derives the floor bounds, feasibility, rank-distance rate and harmonic sum in order. |
| I04 | Accepted | Proposition 4 outlines the stationary mass, curvature and clipping steps. Proposition 5 shows the product of the two prefix weights, the conditioning inequality and the factorization of the gain. The shared-uniform example on $\mathbb F_5\times\mathbb F_7$ shows why uniform marginals are insufficient. |
| I05 | Accepted | Proposition 7 places $T+1\le mP'$, the two digit inequalities and the divisibility separation together. A small example shows maximal-cardinality selection under a product cap. |
| I06 | Accepted | Proposition 8 gives the three target ranges in a table. It proves both omitted-product bounds in the middle range and gives the target-dependent option. In the large range the product identity and quotient bound precede half-scale packing and one tail call. |
| I07 | Accepted | The labeled lift introduces the small pool, strip and tags. Proposition 2 matches the reserve layers to the lift and the later binary terms. It identifies both uses of the log-size bound. |
| I08 | Accepted | Proposition 6 keeps the explicit initial deficit $6m\log 2$ and the resulting $(\log 2)/2$ stopping estimate. The lift sum now follows from $2R_m\le\lvert\mathcal T\rvert\le m$. |
| I09 | Accepted | The main proof states and proves the sufficient multiplication step using $x=aq+r$ and disjoint term ranges. It cites the Stewart–Sierpiński characterization as background. Propositions 8 and 11 reuse the multiplication step. |
| I10 | Accepted | The Lean concordance names the root, describes its proof dependencies and identifies Verify.lean as a downstream restatement. It distinguishes release CI from the read-only local check against compiled dependencies and names the reported axioms. |
| I11 | Accepted | The concordance includes Mathlib's Chebyshev.pi_ge_of_four_le and preserves the CRT and primorial locators. |
| I12 | Accepted | Proposition 9 pulls the input law back by inverse odd multiplication and uses invariance of the input and output entropies. |
| I13 | Accepted | Proposition 6 brings together field normalization, the reciprocal rank sum, contraction to constant deficit, majority intersection, and the cost of the outer digits and half-scale tail. |
| I14 | Accepted | The introduction and references add the Vose papers, Stewart and Yokota's 1995 note. Hughes's Remark 2 is cited for the factorial lower bound and Remark 3 supports credit for Yokota's 1995 work. Practical-number distribution is outside the argument. |
| S01 | Accepted | Added a title, abstract, mathematical introduction and one roadmap. Moved detailed credits and model configuration to Provenance. |
| S02 | Accepted | Replaced the notation catalogue with global notation and introduced construction terms through the tagged lift and at their points of use. The cap is defined from the selected strip. |
| S03 | Accepted | The proofs begin with their mathematical steps. The factorial history moved to the introduction and the closest entropy comparisons to Related work. Removed more distant analogies. |
| S04 | Accepted | Cut repeated endpoint, bound and carry explanations. Kept the mixed-radix example and the inequalities needed to check each construction. |
| S05 | Accepted | Kept the printed thresholds and the estimates used for digit sizes, tag supply and induction. Used eventual dominance for the threshold existence proof and cited the quantitative prime count directly. |
| S06 | Accepted in part | The main proof uses practicality on the finite range. The section “Dyadic fallback in the Lean proof” retains Propositions 9–11 and explains how Lean uses them for $n&lt;m_*$. |
| S07 | No explicit ruling | The dependency summary and preserved declaration table implement I10. Reference ordering and the Knuth edition locator were handled as part of the citation edit. |

The first-round adversarial review checked correctness and the first-round referee recommended major revision for journal presentation. The two first-round cold reads motivated the covering round, exactness bounds and dyadic rate derivation. The first-round prose audit motivated the shorter front matter and concordance narrative. The five reports for the next round are linked in Round 2 review decisions.

The published-source audit and remaining source limits are in FACTCHECK.md.

### Statement preservation

The renumbering map is the identity. The main theorem maps to the main theorem, and Propositions 1–11 map respectively to 1–11. The check compares each proposition's definitions before its first display and the statement display itself. For the main theorem it compares the theorem display. Against the pre-fix v2 copy, all 12 blocks matched byte for byte. Changing $2420$ to $2421$ in the denominator of Proposition 4 in memory flagged exactly Proposition 4. A heading-only change from Proposition 4 to Proposition 104 passed with the corresponding map entry changed.

Run this script from v2/ to repeat the check.

### Round 2

- Put the quantitative term count and majority-support argument before the worked CRT round. Defined the conditional deficits and the rank score where the reader first needs them.

- Wrote out the relative-entropy subgoal, the weighted gain and its correction, the exact-lift conditions, and the bounded half-scale packing count. Only the final quotient at a given scale recurses.

- Put the dyadic fallback and Lean concordance in appendices. Added an offset example and verified both end conditions for the allowed starts.

- Corrected the historical attributions and source locators. Put the credits directly in the exposition and checked the sibling evidence links. The byline, project credits, verification statement and deliberate reading condition carry through to this draft.

- Checked the CRT example, the binary correction example, and the allowed offsets for every bit through width $k=256$. The Markdown link check resolved all local targets and all exposition reference labels.

- Rechecked the pinned Lean 4.36.0 wrapper from standard input against its existing compiled dependencies. The wrapper and the root both reported propext, Classical.choice and Quot.sound. The published CI run at 92de2ab5d5025fc5bb20edaa04705f958e517d11 separately reports Success. Pinned wrapper · CI run

The round-2 decision log accounts for the five reports. The fact-check records the checked sources and access limits.

## Second review and decisions

### Round 2 review decisions

**For the boss.** None of the five reports alleges a mathematical error in the existing proof or calls for a change to the main theorem or Propositions 1–11. The referee's suggested exponent $2$ in the historical attribution to Erdős was checked against problem 13 of the 1995 paper. The paper prints a general exponent $c_2$. The exposition reports a fixed power of $\log n$.

Line numbers below refer to the pre-fix v2 copy. The decisions follow the round-2 rulings. The fact-check records source access and the revision log records the statement check and Lean check.

### Adversarial review

Adversarial report

| Finding | Disposition |
| --- | --- |
| 1. Divisor-count paper | Corrected the coauthor to S. W. Graham in the text, references and fact-check. Ronald L. Graham retains credit for the separate book. |
| 2. Factorial induction | Explained Erdős's fixed-radix division and nonzero remainder. Restricted greedy divisor subtraction to Tenenbaum–Yokota, Yokota and Hughes. Stated that the present packing factors a part of the host before seeing the target. |
| 3. Entropy citations | Cited Green–Manners–Tao Proposition 1.4 and §4 for the quotient and fibers. Recorded Appendix A, p. 33 for the chain rule in the fact-check. Specified cyclic groups for the Jog–Anantharam §4 comparison and recorded §5 for general abelian groups. |
| 4. Definition and concordance | Defined $h(N)$ with “at most” and renamed the row “Strip-prime selection for a digit and the binary correction.” |
| 5. Credit links | Put the credits directly in Provenance, removed the broken original-credits pointer, and checked both sibling evidence links from the release directory. |
| 6. Main theorem and consequences | The report confirms the quantifiers, counting argument and consequences. Preserved the theorem and its argument. |
| 7. One covering round | Retained the checked example and expanded the score calculation, unit cancellation and support invariant. |
| 8. Mixed radix | The report confirms the packing and place-value separation. Retained the worked example, the radix-one case and the treatment of the zero tail. |
| 9. Reserve | The report confirms the prime powers and size estimate. Kept the bounds and identified where the multiplier and pool cutoffs come from. |
| 10. Prime bands | The report confirms the supply, floors and exponential radix. Explained how the common band serves the overlap argument. |
| 11. Field entropy | Kept the averaged kernel and the constants. Explained the relative-entropy subgoal and displayed the large-density inequality. |
| 12. Joint gain | The report confirms the two-factor overlap and separate conditioning on the two prefixes. Kept the argument and simplified the explanation of the factorization. |
| 13. Adaptive gain and covering | Displayed the positive term and the correction with its cancelled logarithm. Preserved the rank estimate, iteration, strict-majority threshold and exact tag count. |
| 14. Exact digits | Made the omitted-prime condition and application at $r\bmod P'$ explicit. Preserved the bounds on the lift and binary quotient. |
| 15. Prime-field tail | Preserved the fixed eleven-prime deletion. Displayed the half-scale block count and specified which quotient recurses and which terms the proof scales by $P$. |
| 16. Dyadic bit gain and placement | Kept the bit inequality and gave the full end-condition check for the $w$ starts. Added one example of a bit taking each offset. |
| 17. Dyadic rates and covering | Preserved the inverse-rate sum and tag count. Explained the averaging and the weight cancellation by bit. |
| 18. Dyadic digits | Split the estimate for the tagged sum from the divisibility and size conditions for the recursive quotient. |
| 19. Dyadic tail and factorial bound | Kept the top-product estimate, range separation and factorial packing argument. Clarified the drop in the term bound. |
| 20. Mechanical and counterexample checks | The report's tests confirm the examples and explain the roles of clipping, primality and strict majority. The exposition keeps these hypotheses. Its rare-atom paragraph now specifies the limit. |
| 21. Lean and CI | Repeated the read-only wrapper and root checks on the pinned build, with the three reported axioms. Retained the verification statement and pinned links. |
| 22. Proof sources | Added the pinned Mathlib primorial bound. Kept the existing proof citations for prime supply, entropy, majority, mixed radix and practicality. |
| 23. Comparison sources | Kept the comparisons as stated results and identified Yokota 1995's bound as reported by Hughes. Dropped the unconfirmed pinpoint for the Erdős–Graham scan and kept the verified induction citation to Erdős 1950. Recorded the access limits for Stewart, Vose and Yokota 1995. |

### Referee review

Referee report

| Finding | Disposition |
| --- | --- |
| §2. Divisor-count attribution | Corrected to S. W. Graham. |
| §2. Practical-number background | Credited Srinivasan at the definition through Weingartner, kept Stewart and Sierpiński at the criterion, and added the brief Saias, Weingartner and Melfi context. Added Tenenbaum's 1987 paper and the 2000 corrigendum. |
| §2. Erdős's 1995 account | Added the Vose attribution as Erdős's report and distinguished it from the separate sequence discussed by Yokota. For the suggested exponent $2$, declined: the primary source gives $c_2$. |
| §2. Comparative constructions | Named *Sparse Divisor Sums* with the author and prompter credit from the van Doorn manuscript. Compared its modular nonmultiples and scaled quotient, and Howe et al.'s majority support, carrying and radix. Added Tao's entropy sumset reference. |
| §3. Correctness observations | The five checks confirm the target ranges, field gain, adaptive gain, tail and dyadic branch. Kept their mathematical content and applied the explanations listed below. |
| §4. Logistics of covering before the CRT example | Put round contraction, the majority threshold, two-run covering, and the two packing counts ahead of the example. Kept both existing worked examples. |
| §4. Organization | Kept the averaged kernel in Proposition 4 and gave the scalar argument its own labeled paragraph there. Put the dyadic fallback and detailed concordance in appendices and kept the finite-range explanation in the main proof. |
| §4. Disclosure and evidence | Named the two excluded accounts up front. Kept the byline, disclosure, verification statement and pinned evidence. |
| Comment 1. Active set and independence | Defined the conditional deficit on first use, selected the active set from the law, and stated the independence of the sampled increment. Explained why the toy example gives an exact gain for a fixed multiplier pair. |
| Comment 2. Pool-product bound | Displayed the size comparison beside the cancellation and used it for the bound on a lift. |
| Comment 3. Rare atom and large density | Stated the $\varepsilon\downarrow0$ limit and wrote the lower bound for $F_\theta(u)$. |
| Comment 4. Active score and error | Displayed the weighted positive term and the separate $5\delta_i/(96800q_i)$ correction, then compared the weighted sum to the rank score. |
| Comment 5. Modulus selection | Stated why a prime is omitted and applied the covering proposition to the target residue. |
| Comment 6. Allowed starts | Checked both end conditions for $j-w+1,\ldots,j$ and illustrated all offsets for one bit. |
| Comment 7. Standalone credits | Replaced the broken link with credits in the text. The fact-check and revision log are present beside the exposition. |
| §6. Venue suggestion | declined: the requested deliverable is the revised private review package. |

### Sol cold read

Sol cold read

| Finding or proposed fix | Disposition |
| --- | --- |
| Lost thread, ll. 37–48 | Presented the choice of $r$ and all three scores before the example's computation. Explained how slope averaging helps when the input already varies on active fields. |
| Lost thread, ll. 56–62 | Introduced the reserve, exponential cap, digit construction and one-quotient recursion before the assembly. Contrasted the numerator sizes in the two packing estimates. |
| Lost thread, ll. 163–187 | Explained the fraction-of-deficit subgoal before centering the integrands and showed how clipping accounts for the tiny atoms. |
| Lost thread, ll. 337–345 | Displayed the half-scale block count, then gave separate bounds for digits and the final quotient. |
| Lost thread, ll. 374–389 | Added orientation about the width families and an offset diagram before the rate estimates. |
| Terms, ll. 37–48 | Defined entropy and support, introduced the ordered conditional deficit and score, and gave the multiplier family and uniform drawing rule. |
| Terms, ll. 56–62 and 103 | Introduced $m_*$ and $c$ in the term count and identified the cutoffs at their first divisibility use. |
| Terms, ll. 113–141 | Explained the common band, the need for more than half the units, and the polynomial slack in the radix cap. |
| Summary and ranked fixes 1–3 | Used the report's term-count explanation early, linked the rank sum with the iterated logarithm, and used the common congruence and subtraction inequality ahead of the tail table. Retained both modulus choices for the middle range and identified Lean's fixed deletion. |
| Ranked fix 4 | Put Lean's fallback in Appendix A, then introduced dyadic widths, offsets and inverse-gain sampling before their estimates. |

### Terra cold read

Terra cold read

| Finding or proposed fix | Disposition |
| --- | --- |
| Ll. 37–39 | Introduced $P'$ as a strip subproduct and defined conditional deficit on first use. |
| Ll. 39–48 | Stated the initial law, the one-divisor-per-tag invariant, the contraction rate and the round count. |
| Ll. 46 and 252 | Put the pool-product bound and unit conditions next to cancellation. |
| Ll. 58–62 | Put the term count before formal assembly. Specified the roles of two majority supports, tags and binary correction. |
| Ll. 157–187 | Explained the relative-entropy subgoal and the role of small-atom clipping. |
| Ll. 250–266 | Explained why one coordinate can use too little pool entropy. Linked the binomial count and reciprocal rank sum to the contraction rate. Displayed the weighted conditional-entropy gain. |
| Ll. 294–300 | Gave $T/m&lt;P'\le T$ before the selection and made the quotient and divisibility argument explicit. Added a subtraction and binary correction example using the same modulus. |
| Ll. 323–345 | Explained the three modulus choices in the table, displayed the $O(1)$ half-scale calculation and separated exact recombination from recursion. |
| Ll. 347–461 | Defined dyadic widths at the start of Appendix A, checked both end conditions and showed the offset example and inverse-weight cancellation. |
| Ten-line summary and ranked fixes 1–5 | Used the summary to check the proof order. Applied the roadmap, support invariant, rank explanation, modulus estimates and appendix changes in the preceding rows. |

### Prose audit

AI-text report

| Lines | Disposition |
| --- | --- |
| 5 | Named the two excluded accounts in the disclosure. |
| 13 | Deleted the redundant identification of $n$. |
| 27 | Started directly with JenW1N's submission. |
| 29 | Stated the lower bound in the opening sentence. |
| 46 | Used a direct account of unit cancellation and recovery of $I$. |
| 48 | Removed the self-caption and explained the band at first use. |
| 50 | Replaced the sequence of proposition summaries with the quantitative roadmap ahead of the example. |
| 62, 316, 321, 459 | Counted terms directly and used “binary correction.” |
| 86 | Removed the redundant sentence about successive divisions. |
| 103, 248 | Started the reserve proof with the prime factors and linked the round formula by heading. For numbering the formula, declined: the heading link supplies the reference. |
| 107 | Removed the preview and left the small-prime size estimate with the calculation. |
| 133 | Started with the purpose of the common band. |
| 137 | Used “subintervals” and stated where the lower endpoint lies. |
| 141 | Made the floor divisions the explicit step. |
| 157 | Replaced the procedural preview with the precise relative-entropy subgoal. |
| 187 | Named the remaining atoms as the contributors. |
| 207, 209, 264 | Named the density estimate, law of $a_1a_2$, and divisor formula. |
| 219, 232 | Explained independence before factoring and removed the repetition after the display. |
| 252 | Used one sentence for deficit rank and original coordinate order. |
| 274, 417 | Used “tagged sums.” |
| 276 | Kept the round count and moved the overall count to the roadmap and assembly. |
| 300 | Named the inequalities that give the integral, nonnegative, bounded quotient. |
| 323, 335 | Replaced the table announcement with the lifting criterion and stated Lean's deletion directly. |
| 337, 341 | Derived the reserve identity directly and began the next step with packing $U$. |
| 345 | Ended with the finite range. |
| 374 | Moved the rate discussion to the estimates and introduced the divisor families directly. |
| 387, 389 | Used “restrictions,” “starts,” and an explicit bound on the new deficit. |
| 391 | Grouped widths by the divisor family used to bound the rate. |
| 413, 417 | Referred to the law of $\tau^{-1}X$ and stated the support size explicitly. |
| 434, 459 | Named the tagged sum, split its bounds into separate steps, and specified the decrease of the cubic term. |
| 544, 546 | Stated the purpose directly and gave the author's accounts their own subheading. |
| Overall assessment and priorities 1–5 | Kept one explanatory roadmap, used recurring terms consistently, cut previews and recaps, and split the longer rank, contraction and dyadic digit paragraphs. Kept the standard proof openings, examples, AI disclosure and Lean concordance. |

### Delta review corrections

Delta review

- Credited Jensen Kohlmeyer and Liam Kruer for the earlier part (b) result and the positive lifting and factorial radix methods, retaining JenW1N as the linked Lean submission account.

- Corrected the order of repetition removal and size separation in the Howe et al. comparison and updated its fact-check entry.

The main theorem display and Propositions 1–11, including their defining preambles, were checked byte-for-byte against the pre-edit text and are unchanged.

### Fable round

- Corrected the Vose attribution to state that his proof of the factorial estimate could not be confirmed; retained Yokota’s matching bound on the special sequence.

- Replaced inaccessible Price and Kohlmeyer–Kruer manuscript links with pinned sources for their bibliographic credits, retaining both entries.

The Fable rulings govern this revision. Line numbers in the reports refer to the Fable review copy. The fact-check records the live sources, access limits and arithmetic. The author's manuscript and repository proof notes remain citation pointers.

### Verifier report

Verifier report

| Finding | Disposition |
| --- | --- |
| 1. Main theorem and implications | Kept the theorem display. Stated the three questions and the earlier answers, then derived the implications of vinnor's stronger factorial bound in prose. Checked the wrapper and root with the pinned Lean executable and existing compiled dependencies. |
| 2. Practicality and bounded indices | Kept the multiplication step and finite-range proof. Explained the dyadic route in Appendix A. |
| 3. Packing | Split Proposition 1 into packing and representation displays, preserving quantifiers, bounds and the worked example. |
| 4. Reserved divisor | Kept the valuation count, thresholds and size bound. |
| 5. Bands and radix | Split Proposition 3 into band, threshold and radix displays. Fixed the spacing macro and computed the threshold lower bound. |
| 6. Field entropy | Kept the gain inequality, clipping and rare-atom example. Added the field-size explanation to the roadmap. |
| 7. Smooth dilators and joint gain | Kept the inequality and the prefix argument. Renamed the uniform variable in the example. |
| 8. Strip covering | Explained the uniform pool draw and its role in the roadmap. Recorded the difference between the prose and Lean sum bounds. |
| 9. Exact digits | Kept the size and divisibility arguments. Computed the direct binary terms for the illustrative target and checked the separate subtraction example. |
| 10. Prime-field tail | Kept the eleven-prime route. Set off the alternate modulus as an observation of the exposition. |
| 11. Dyadic covering | Kept the bit estimates and support argument. Corrected the count of width ranges. |
| 12. Exact dyadic digits | Kept the statement, tag supply and carry recursion. |
| 13. Dyadic tail | Kept the statement and the dyadic factorial bound. Named that bound in the appendix introduction. |
| 14. Concordance | Kept the declaration map and corrected the CRT locator in finding 19. |
| 15. Typesetting | Restored the backslash in ,\qquad in Proposition 3. |
| 16. Moving links | Pinned Formal Conjectures at a64e959c32c270df4dd0d96d2027481f15750534 with lines 214–244, as checked in that revision. Used the accepted submission record for JenW1N and pinned the van Doorn source. |
| 17. Subtraction example | Chose the ruling's direct-binary option for 1082. The four illustrative divisors still demonstrate the modular arithmetic. |
| 18. Jog–Anantharam | Used the arXiv title and cited the preprint as such. |
| 19. CRT locator | Cited the first application in fstMarg at line 65. |
| 20. Notation | Renamed the uniform variable to $V$. Further symbol renaming was declined: the other symbols are local to their arguments. |
| 21. Size of constants | Added the approximately $2\cdot10^{28}$ lower bound on the cutoff and gave its exact calculation in the fact-check. |
| 22. Large-index thresholds | Stated the magnitude of the prime-field threshold. Adding explicit constants throughout was declined: the asymptotic claims are sufficient for this exposition, and the report identifies the Lean witnesses. |
| Prose and Lean differences | The finite-range proof and Legendre comparison were already disclosed. Added the distinct covering sum estimate and labeled the middle-range alternative. Declined: no separate note on the prefix argument, since it proves the same inequality by iterating the chain step and the concordance identifies the Lean proof. |
| Citation coverage | Rechecked the sources affected by the rulings. Restored direct historical references where available. The fact-check marks the inaccessible primary materials and the evidence used in their place. |

### Referee report

Referee report

| Finding | Disposition |
| --- | --- |
| §§1 and 3. Summary and correctness checks | Kept the mathematical statements and proof. Used the checks to verify the interpretation of the covering, lifting and tail. |
| §2. Significance, novelty and audience | Put the improved factorial exponent and the counting lower bound in the abstract. |
| 2.1–2.2. Priority and verification | Stated (a)–(c) before assigning credit, described the prior answers, linked the accepted part (b) Lean submission, and described Howe et al.'s verification as reported in §9. |
| 2.3. Bibliography | Added both vinnor entries, *Sparse Divisor Sums*, Kohlmeyer–Kruer, the Formal Conjectures file and the Mathlib primorial source. |
| 2.4. Credit at point of use | Added the harmonic-shift comparison in Appendix A. Moving the radix and lifting credits was declined: Related work already gives the source and identifies the propositions using those methods. |
| 2.5. Comparison table and prime-field method | Explained prime-field covering and the logarithmic loss before the proof. A step-by-step comparison table was declined: it exceeds the comparison requested in the rulings. |
| 2.6. Vose | Gave Erdős's actual factorial attribution separately from Yokota's account of Vose's special sequence. The full Vose text remained inaccessible. |
| 2.7. Other references | Added Erdős 1981, verified on p. 172, and Kohlmeyer–Kruer. The proposed background references on practical numbers, hashing, sum-products and information theory were declined: they are beyond the ruling and the proof cites its direct inputs. |
| 2.8. Entropy bibliography | Declined: Related work retains the existing connections, and the ruling calls for explaining the actual gain in the roadmap. |
| 3.1–3.3. Small errors | Fixed the TeX macro, arXiv title, width-range count and CRT locator. |
| 3.4. Departures from Lean | Retained the disclosed finite-range proof, marked the different covering sum estimate and labeled the middle-range observation as the exposition's own. |
| 3.5. Formal statement and status | Said what the pinned Lean release proves and where the prose gives the implications. Declined: the live problem page was blocked, so the exposition gives no current status for it. The fact-check identifies the pinned benchmark. |
| 3.6. Statements of Propositions 1 and 3 | Split the displays only at clause boundaries. Declined: rewriting the hypotheses would exceed the layout-only ruling. |
| 3.7–3.8. Band and reserve proof details | Declined: the existing proofs establish the band and reserve estimates, and these proof expansions are outside the rulings. |
| 3.9–3.10. Empty packing and rare-atom example | Declined: the packing convention belongs to the protected statement, and the rare-atom paragraph already explains the cutoff. |
| §4 opening. What works | Kept the examples, roadmap, mathematical organization and concordance. |
| 4.1–4.2. Random draw and field-size factor | Specified the uniform subset draw and the law of the running sum. Explained the gain bound $H(Y)$, the field capacity $\log q$ and the use of $\log q\le\log m$. |
| 4.3. Collision-probability warm-up | Declined: this would add a separate calculation beyond the Shannon-entropy explanation in the ruling. |
| 4.4. Remaining loss | Explained the field normalization, the rank-selection loss and the number of rounds. The additional counting commentary and proposed open question were declined: neither is required for the proof or named in the rulings. |
| 4.5. Abstract | Added the entropy argument, random draw, earlier exponent and lower bound. Described the radices in plain language. |
| 4.6. Other displays | Applied the layout changes to Propositions 1 and 3. Declined: the other numbered statements are protected. |
| 4.7. Order and repeated formula | Declined: the existing proof order builds the ingredients before covering, and Proposition 6 links directly to the displayed divisor formula. |
| 4.8. Appendix A and threshold | Stated the dyadic bound in Appendix A and gave the cutoff magnitude in the roadmap. |
| 4.9–4.10. Disclosure and theorem credit | Named vinnor in the title block and linked the verification account after the main theorem. Additional process and model detail was declined: the banner and provenance give the available project record. |
| 4.11–4.12. Notation and heading | Renamed the uniform variable and gave the priority survey a heading. A notation table and broader renaming were declined: the affected notation is defined in place. |
| §5 items 1–3, 5, 13, 17, 19, 21 and 24 | Explained the endpoint convention, revised the priority and Vose paragraphs, added the lower bound to the abstract, corrected the macro and worked example, marked the alternate modulus, linked verification and fixed the preprint title. An explicit restatement of the multiplicative gap was declined: the two orders already appear together. |
| §5 items 4, 6–12, 14–16, 18, 20 and 22 | Declined: the local terminology, roadmap notation and order, CRT toy, finite-range and term-count pointers, primorial definitions and citations, band pronoun, assembled estimate, unit terminology, intermediate inequality and lemma name are outside the changes called for by the rulings. The CRT toy already identifies its illustrative role. |
| §5 items 23 and 25 | Recorded the check date and source access in the fact-check, added the original Erdős reference, and confirmed the two relative evidence links. |
| §6. Venue and responsibility | Declined: venue selection and release are outside the private revision. The existing disclosure remains applicable. |

### Statement and arithmetic checks

The comparison used the report's baseline SHA-256. It compared the main theorem and all eleven propositions, including their headings and defining preambles. Ten statements were byte-identical. Reversing only the display splits in Propositions 1 and 3 and the macro repair in Proposition 3 reproduced their original bytes. The negative controls changed a comparison operator in a byte-checked statement and a power in a split statement. Both were rejected.

Lean 4.36.0 checked Verify.lean and printed the root theorem's type using the existing compiled files. All four wrappers and the root reported propext, Classical.choice and Quot.sound.

Run the Python block below from the review directory. It reads the baseline, revision and specified Lean checkout. It writes no files.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 11 | Jensen Kohlmeyer and Liam Kruer / JenW1N — Introduction and related work — Howe et al., Corollary 6, §8 and reference 1, their pinned bibliography, and contributor attribution. Accepted problem record and submitted Lean source, declaration exact_target_type. — Howe et al. give the manuscript title and date (16 September 2026), credit Kohlmeyer and Kruer with the subpower bound and identify Kohlmeyer as JenW1N. The author-hosted PDF was inaccessible. Conjectures.io records approval on 16 September 2026 and shows the exact Lean target for (b). It independently confirms the result and the submission record. The same part is formalized. Textual correspondence of the two proofs remains unconfirmed. |
| 12 | Liam Price, Wouter van Doorn and GPT-6 Astra Pro — Introduction and related work — Pinned Practical Numbers and Egyptian Fractions, abstract, Theorem 1.1, “AI usage,” Lemma 3.1 and bibliography entry liam. Price's Overleaf read link and forum proof-claims tab. — The authors say their proof makes Price's bound explicit and give the coefficient $14/\log 2$ with exponent $2$. They credit *Sparse Divisor Sums* to GPT-5.6 Sol Pro, prompted by Liam Price. They report an Aristotle formalization and describe modular nonmultiples and scaled quotient terms in the lifting lemma. The Overleaf link returned an error and the forum blocked direct access. Credit for Price rests on van Doorn's account and bibliography. |
| 17 | Erdős and Ronald L. Graham — Introduction — Old and New Problems and Results in Combinatorial Number Theory. — The scan is accessible. The page-level locator in the earlier draft could not be independently confirmed in round 2, so the exposition cites the book without a pinpoint. Erdős's 1950 paper supplies the verified locator for the induction. |
| 19 | Srinivasan — Introduction — Weingartner, §1 and reference 9. — Weingartner credits Srinivasan for the term and gives *Current Science* 17 (1948), 179–180. The original scan was inaccessible. |
| 23 | Yokota (1995) — Introduction — J-GLOBAL bibliographic record, author, journal, year and pp. 25–28. Hughes, Remark 3 and reference [6]. — The 1995 attribution is reported by Hughes. The catalogue confirms the paper's bibliographic record. Its full text was not available for an independent check. |
| 25 | Vose (1984) — Introduction — Publisher record90107-0), title and abstract indexed by the publisher. Yokota, §2 and reference [5]. — The paper concerns small consecutive-divisor ratios. The publisher's full text was blocked. Yokota gives the explicit sequence used in the comparison. |
| 26 | Vose (1985) — Introduction — Wiley journal record, title and citation. Yokota, introduction and Corollary 1. — The original text was unavailable. Yokota reports Vose's upper bound for the chosen sequence and proves its order is sharp there. |
| 28 | Stewart — Main proof — Stewart's article, pp. 779–785. Publisher issue contents, article 5. Weingartner, p. 1, equation (1) and reference [10]. — Publisher metadata confirms the article. The criterion and attribution to Stewart and Sierpiński are confirmed by Weingartner. Stewart's full text was unavailable. |

### The 48 flagged citation records

The numbers below are physical lines in the original pipeline citation ledger (citations-final.md). All 48 flagged rows are listed. The check recovered usable source evidence for 46. The two Cantor rows still lack the original scan and the exposition cites Knuth for mixed radix. A row can be verified even if its citation was dropped during editing.

| Ledger line | Citation | Outcome |
| --- | --- | --- |
| 9 | EGIP, §2 | Verified. The paragraph gives the Stirling estimate. The lower-bound paragraph now uses it. |
| 11 | Hughes, greedy bound | Verified. The upper bound and credit now appear in the introduction. |
| 12 | Tenenbaum and Yokota, greedy completion | Verified. The citation moved to the introduction. |
| 13 | Granville and Soundararajan, factor selection | Verified. The cited smooth-factor interval is present. The revised packing proof gives its own argument. |
| 14 | Erdős 1950, induction | Verified using the accessible Rényi mirror. The introduction retains the bound. |
| 15 | Cantor, mixed radix | Original pinpoint unconfirmed. The Göttingen scan was unavailable. Knuth §4.1 supplies the mixed-radix citation in v2. |
| 16 | Knuth, mixed radix | Verified. The citation now identifies the volume and edition. |
| 17 | Erdős 1950, separation in factorial induction | Verified. Positive remainders lie below scaled quotient terms by the displayed division. The revised packing proof shows the general interval separation directly. |
| 20 | Erdős 1932, prime count | Verified. Retained in Proposition 3. |
| 22 | Erdős 1932, binomial valuations | Verified. The proof now cites the resulting count directly. |
| 26 | Erdős 1932, history of Bertrand | Verified. The paper credits Chebyshev. The historical aside was cut. |
| 27 | Tenenbaum and Yokota, divisor windows | Verified. The citation in the introduction points to the resulting Lemma 4. |
| 31 | Booker and Pomerance, prime residue representatives | Verified. Omitted as a comparison with a single prime modulus. |
| 34 | Shannon, averaging | Verified. Retained in Proposition 4. |
| 38 | Chen, projection results | Verified. The Euclidean and finite-field statements occur separately. The analogy was cut. |
| 44 | Shannon, conditioning | Verified. Retained in Proposition 5. |
| 45 | Green, Manners and Tao, chain rule | The chain rule is on p. 33. The related-work comparison points to Proposition 1.4 and §4 for the quotient-and-fiber estimate. |
| 46 | Hochman, component entropies | Verified. The comparison to Lemma 3.5 moved to Related work. |
| 47 | Hochman, inverse theorem | Verified. The scale-classification comparison was cut. |
| 48 | Green, Manners and Tao, subgroup noise | Verified in the author preprint. The subgroup-noise aside was cut. |
| 49 | Hughes, greedy subtraction | Verified. The comparison moved to the introduction. |
| 50 | Shannon, support size | Verified. Retained in Proposition 6. |
| 55 | Granville and Soundararajan, smooth factor interval | Verified. The new digit proof gives the maximal-subset argument directly. |
| 56 | Erdős 1950, Euclidean remainder | Verified. The introduction cites the induction. |
| 58 | Tenenbaum and Yokota, adjusted remainder | Verified. Removed from the exact-digit derivation. |
| 61 | Tenenbaum and Yokota, target ranges | Verified. The note on their remainder split was cut. Lemma 4 remains in the introduction. |
| 63 | Erdős 1950, preceding factorial | Verified. The comparison was cut from Proposition 8. |
| 68 | Tenenbaum and Yokota, factorial bound | Verified. The upper-bound history now appears in the introduction. |
| 70 | EGIP, divisor count | Verified. The citation moved to the counting argument. |
| 73 | Shannon, dyadic chain rule | Verified. Retained in Proposition 9. |
| 74 | Erdős 1932, primorial bound | Verified. The short product bound yields the full bound by iteration. Retained in Proposition 9. |
| 75 | Shannon, shifted-block mixture | Verified. The concavity step also follows termwise. Retained in Proposition 9. |
| 77 | Shannon, dyadic support size | Verified. Retained in Proposition 9. |
| 79 | Erdős 1932, dyadic tags | Verified. Retained in Proposition 10. |
| 82 | Erdős 1950, factorial induction | Verified. The citation appears in the introduction. The finite range uses the multiplication step. |
| 85 | Granville and Soundararajan, bibliography | Verified author draft. Removed the unused bibliography entry. |
| 86 | Booker and Pomerance, bibliography | Verified. Removed the unused entry. |
| 87 | Green, Manners and Tao, bibliography | Verified using the author preprint and journal record. The journal version appears in vol. 66(1), e21252. |
| 88 | Chen, bibliography | Verified. Removed the unused entry. |
| 89 | Shannon, bibliography | Verified. Retained. |
| 94 | Knuth, bibliography | Verified. The author bibliography confirms 1997 and the third edition. |
| 97 | Cantor, bibliography | Original scan unconfirmed. The bibliographic details are corroborated by secondary references. V2 uses Knuth for the actual mathematics. |
| 101 | Tenenbaum and Yokota, bibliography | Verified. Retained. |
| 111 | Hochman, bibliography | Verified. Retained. |
| 115 | Erdős 1950, bibliography | Verified using the accessible Rényi mirror. Retained. |
| 116 | Erdős 1932, bibliography | Verified. Corrected the journal name to Acta Scientiarum Mathematicarum (Szeged). |
| 118 | EGIP, bibliography | Verified. Retained. |
| 120 | Hughes, bibliography | Verified. Retained. |
