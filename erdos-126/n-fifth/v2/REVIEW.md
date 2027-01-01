# Erdős 126 · fifth-root bound · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 29 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 1–21, 554–562, 596–626 | The draft omits credit for the proof, the benchmark and the formal statement. | See decisions |
| D02 | DEFECT | 560, 587 | “The recorded route ends at the proof placeholder” conflates the challenge statement with a complete proof. | See decisions |
| D03 | DEFECT | 560, 566–594 | The draft lacks a reproducible verification record for the fifth-power artifact. | See decisions |
| D04 | DEFECT | Front matter absent, 116–512, 560, 598 | The exposition omits its own production and accountability disclosure. | See decisions |
| D05 | DEFECT | 554–562, 596–626 | The draft omits Bloom's existing informal account and the benchmark summary. | See decisions |
| D06 | DEFECT | 28, 588, 613–614 | The Mathlib permalinks use a different revision from the proof's dependency. | See decisions |
| D07 | DEFECT | 598, 600–626 | The automated citation-check statement has no auditable scope. | See decisions |
| I01 | IMPRECISION | 11–34, 103–128, 155–160 | The paper buries the strongest bound it proves and omits its consequence for the extremal function. | See decisions |
| I02 | IMPRECISION | 38–101, 162–190, 358–431, 539–552 | The reader encounters the cancellation before learning why the same subset has both height bounds. | See decisions |
| I03 | IMPRECISION | 219–280, 300–356, 572–574 | The signs, positivity and diagonal bound arrive separately, obscuring how the energy estimate uses all pairs. | See decisions |
| I04 | IMPRECISION | 433–477, 479–497, 518–535 | The box and the choice of anchors are introduced before their purpose is clear. | See decisions |
| I05 | IMPRECISION | 5–34, 556 | The attained-minimum meaning of $f$ arrives after the more technical greatestness proof. | See decisions |
| I06 | IMPRECISION | 28, 30, 103–122, 586 | The cutoff convention and the claim of literal correspondence need a qualification. | See decisions |
| I07 | IMPRECISION | 198–215 | “$e$ permutes the fibers” suggests a permutation of the elements in those fibers. | See decisions |
| I08 | IMPRECISION | 245, 272–274 | Repeated halving is placed beside the sharper binary bound without its injectivity step. | See decisions |
| I09 | IMPRECISION | 162–166, 320–323, 491 | The limits of the comparisons with the larger sieve, Cauchy determinant and two fixed shifts are easy to overread. | See decisions |
| I10 | IMPRECISION | 170–190, 376–395, 414–431 | Two constants and the upper end of the selection range are artifacts of the stated proofs. | See decisions |
| I11 | IMPRECISION | 397–431 | The metric viewpoint is less visible than the gcd-matrix analogy. | See decisions |
| I12 | IMPRECISION | 467–475, 491 | The source lineage of the affine count and the two-shift comparison needs sharper pinpoints. | See decisions |
| I13 | IMPRECISION | 479–499, 518–535 | The one-fewer-anchor strengthening concerns the height bound but appears under the stronger quotient-sum statement. | See decisions |
| I14 | IMPRECISION | 550–562 | An ambiguous reference to “the two sets” and the archive tour obscure mathematical differences between routes. | See decisions |
| I15 | IMPRECISION | 1–21, 272–274, 467, 491, 596–626 | The draft cites antecedents piecemeal without giving the history of the problem or the scale of the improvement. | See decisions |
| I16 | IMPRECISION | 556–562, 596–626 | Priority for a detailed exposition of this route is unresolved. | See decisions |
| S01 | STYLE | 1–38, 103–192, 564–594 | The bare title, missing abstract and reverse numbering delay orientation. | See decisions |
| S02 | STYLE | 36–101, 170–174, 219–230, 416, 451, 463 | The notation inventory precedes the need for the notation. | See decisions |
| S03 | STYLE | 140, 162–166, 176, 245–274, 318–329, 406–408, 465–469, 491, 512, 516 | Literature comparisons and counterexamples interrupt derivations. | See decisions |
| S04 | STYLE | 22–34, 112–122, 130–153, 168–190, 204–215, 232–280, 294–356, 368–431, 445–552 | Repeated previews, edge cases and recaps obscure the steps that make the proof work. | See decisions |
| S05 | STYLE | 116–512, 554–598 | Repeated formalization tags and archive vocabulary make the draft read like a production report. | See decisions |
| S06 | STYLE | 13–21, 47, 105–110, 130–134, 144, 251, 410, 495, 564–594, 600–626 | Formula prose, uneven Lean pointers and bibliography links need copyediting. | See decisions |

## Revision decisions

### Revision log

### Round 2

Round 2 puts the $65(r+1)^5$ result and the stronger sibling bound up front. It expands the signed energy and affine arguments, fixes the written $K\le0$ case, and gives a standalone Lean replay in §8. ROUND2.md maps the rulings and all seven reviews to the edits and records the statement identity check. FACTCHECK.md records the source checks and the Lean output.

### First revision of version 2

The following entries describe the first revision. The round-2 record gives the current disposition where a later edit superseded an entry.

Version 2 turns the draft into a forward proof. The introduction states the fifth-root bound and explains why the row estimate and affine estimate have to use the same subset. The proposition statements retain their numbers and wording. Their proofs now follow in dependency order, with the limit at the end. The verification record and the Lean concordance follow the mathematics.

### Consolidated findings

Original line numbers and finding IDs refer to the first-round draft and consolidation.

| ID | Change or decision |
|---|---|
| D01 | Added proof, benchmark and formal-statement credits in §1. Named the fifth-power file, pinned revision and toolchain. |
| D02 | Rewrote §8 to identify the challenge fixture, the primary import and the independent fifth-power proof. |
| D03 | §8 gives the reviewers' results and the scope of Comparator. The fact-check gives the SHA-256, replay command and output for the fifth-power file. |
| D04 | Added the initiator line and a front-matter note on automated drafting, AI review, Codex's revision and the deliberate reading condition. Added the reporting contacts. The original generator's model and version remain unverified. |
| D05 | §1 credits Bloom's problem-page account and the benchmark paper. Their existence is supported by pinned repository metadata. |
| D06 | Changed both Mathlib links to revision 8f9d9cff with the corresponding line anchors. |
| D07 | Removed the blanket automated-check claim. The fact-check lists evidence by claim and distinguishes live retrieval, local source review and reported checks. |
| I01 | Added $\lvert A\rvert\le65(r+1)^5$ and $f(n)\ge(n/65)^{1/5}-1$ to the abstract and introduction. §5 proves the cardinality bounds and derives the limit. |
| I02 | Put the two height estimates and the cancellation together in §1. Proposition 17 details the $m/n$ selection and insertion of the center at zero cost. |
| I03 | Proposition 6 places the signed pair inequality next to the untwisted form bound, with $(1,5)$ as a worked example. Named sign_unwinding_bound at the point of use. |
| I04 | §4 starts with a fixed $x$ and its reduced affine sums. Proposition 12 introduces the prime box after the gap bound and shows why one small value suffices. Proposition 13 explains actual collision deletion before the Lean floor erasure. |
| I05 | Defined $f$ as an attained minimum in §1 and stated the ordered-product and zero conventions there. Moved the ceiling argument to §8. |
| I06 | Proposition 19 keeps its explicit $N\ge2$. §8 explains how it follows from the Lean version and distinguishes $\log 1=0$ from Lean's extension to zero. The limit proof uses the cutoff directly. |
| I07 | Proposition 1 reindexes the labels and groups the two labels of each opposite-residue pair under negation. |
| I08 | §7 gives the sign-vector injectivity argument and identifies the eighth-power Lean file. The common-sign example sits beside the energy comparison. |
| I09 | §7 qualifies the larger-sieve example by its fixed cutoff, the determinant example by its single scalar deficit and the two-shift comparison by the use of a uniform count. |
| I10 | The main proof follows the Lean selection and row estimates. §7 gives the sharper constants and the full range of the smallest-weight selection. |
| I11 | Defined $d$ in valuation coordinates in §1 and used those coordinates in Proposition 9. |
| I12 | §7 names Theorem III and gives the two-shift equation and Evertse credit. Proposition 12 separates divisibility by the gap from the resulting size bound. |
| I13 | §7 states and proves the $r+1$-anchor height variant and gives the counterexample to the stronger quotient sum. The constants 32 and 33 appear only in the remark. |
| I14 | Proposition 16 names $C$ and $C^\ast$. §6 gives the three sibling bounds and explains what the fifth-power proof does with the energy estimate. |
| I15 | §1 adds Grünwald and Lázár, the 1934 logarithmic estimate and conjecture, Erdős's question and the interval example. §7 adds the fixed-shift precedents and explains where the energy proof needs the same row and column set. |
| I16 | declined: the priority finding was unconfirmed. The original text makes no priority claim. Establishing the route or overlap of the credited accounts would require reading them. |
| S01 | Added the title, abstract and quantitative introduction. Moved the proofs into the order 1–19 and put the proof of Theorem 20 after Proposition 19. |
| S02 | Introduced notation where it enters the argument and moved a short reference table to Appendix B. |
| S03 | Moved larger-sieve, determinant, residue-halving and two-shift comparisons after the proofs. Cut other literature asides and kept examples that explain the sign hypotheses. |
| S04 | Cut repeated previews, endpoint commentary and recaps. Kept the $m/n$ saving, diagonal truncation and the reason for dropping a collision. |
| S05 | Explained “(not formalized)” once. Put the informal sharpenings in one marked remark and moved toolchain and declaration details to §8 and Appendix A. |
| S06 | Used dollar delimiters consistently and direct prose around the unchanged statements. Added Lean locators 96, 783, 1158 and 1435. Cited the issue number and accessible publication sources. |

### Adjudication rulings

| Ruling | Change or decision |
|---|---|
| General | Implemented D01–D07, I01–I15 and S01–S06. Declined I16 as an error for the reason above. The identity check below covers every proposition and the theorem. |
| 1 | The abstract and §1 state the problem and fifth-root bound. The history includes the conjecture on p. 609. The plan introduces signed prime-power forms and cancellation using the same subset. |
| 2 | §1 uses the released authorship pattern and deliberate-reading disclosure, adds the pinned Lean provenance and credits both existing accounts without a claim of priority or overlap. It explains the informal-remark label and gives the results repository and email. |
| 3 | §6 gives the comparison as a reading of the Lean files. It identifies the closest sibling, the shared energy argument, the distinct height estimate, the determinant route, the stronger quadratic bound and the paper's preliminary grouping. |
| 4 | The proofs begin with their arguments. Old lines 162–166, 272–274, 318–325, 465–469 and 491 are cut or moved to §7 as appropriate. The material at 406–408 and 512 is cut or replaced by the valuation and prime-by-prime arguments. The one-sentence sign mechanism, $(1,5)$ and same-subset cancellation appear in the main proof. §4 starts with a fixed $x$. |
| 5 | §8 identifies the deliberate sorry in the challenge, reports the reviewers' compilation and axiom checks, records the direct replay and identifies Comparator's primary-module target. |
| 6 | The statement of Proposition 19 is identical and §8 explains the cutoff conjunct. Proposition 13's failure with $r+1$ anchors and the informal height and constant sharpenings appear in §7. |
| 7 | Both Mathlib citations use the pin. Old lines 9 and 272 cite the different resolution Erdos126_132usd_25h.lean. The product definition now has its fifth-power source in the fact-check, and the binary bound is explicitly credited to the eighth-power file. Cut peripheral literature claims from the proof and logged the retained citations. |
| Release note | The revision is a repository companion. The adjudication specifies GitHub as the release venue. |

### Other suggestions declined

- declined: reading Bloom's account to determine overlap or priority conflicts with the deliberate source condition.

- declined: promoting the sharper constants or changing the cutoff would change the stated propositions. The constants belong in a marked remark and the cutoff qualification belongs in §8.

- declined: a dependency diagram would duplicate the two-height roadmap and forward proof order.

- declined: the extra bibliography on gcd matrices, common-factor removal and historical antecedents to the excess-prime count would restore digressions cut under rulings 4 and 7. The retained comparisons have specific claims and locators in the fact-check.

- declined: journal and submission recommendations were outside this repository revision. The adjudication specifies GitHub.

### Statement identity check

The round-2 statement identity check compares the revised exposition against the incoming version 2, with negative controls.

## Second review and decisions

### Round 2

28 November 2026. Line numbers refer to the incoming version 2. Section and proposition numbers locate changes in the revised exposition. The fact-check records the sources and Lean replay.

### Rulings

| Ruling | Change |
|---|---|
| 1 | The abstract and introduction give the stronger sibling bound $3r^2+2$ and explain the fifth-power method's interest. The introduction states $65(r+1)^5$ as the main theorem and identifies the limit as its corollary. |
| 2 | The generation note states that no human wrote or checked the text and identifies both existing accounts. The paper appears by bibliographic identity only. §6 compares the Lean files and cuts the paper's classification. |
| 3 | §8 gives the commit, SHA-256, Lean and Mathlib pins, standalone command, exit status, absence of placeholders and exact axioms. Comparator targets the primary limit theorem. |
| 4 | §2 opens with a plan for the prime-specific signs and the total matrix. §1 explains the $2+1+2$ factors and credits Erdős and Turán. The credit recurs at the sign definition and the lead-in to Propositions 11–12. |
| 5 | §7 gives each comparison a conclusion. The sieve example has one sum prime. The determinant example computes the whole scalar for a two-point set. The two-shift comparison gives the exponential estimate and the limitation of two shifts. |
| 6 | §1, the worked examples, the Theorem III comparison and §7 mark the out-of-Lean claims. Appendix A locates the erasure lemma's two uses and distinguishes the two inequalities in Proposition 6. |
| 7 | Live checks supplied the exact binary bound, Pólya, Erdős's conference paper and the two-set references. The 1997 paper's journal entry establishes metadata only. The pinned formal statement and repository notes support the exact question. |
| 8 | §§1–5 expand the difficult transitions and add worked examples. Proposition 19 handles $K\le0$. The remaining prose edits and declined suggestions are listed below. |
| Statement identity | All 20 statements match after whitespace normalization and byte for byte. Three negative controls reject mathematical mutations. The script is below. |

### Verifier-fable

| Finding | Change or decision |
|---|---|
| 1–20 | All 20 displays retained. §2 expands the fixed-vector comparison, §4 the normalized gap and scale recovery, and Proposition 19 the cutoff proof. |
| 21 | §1 marks the fifth-root and interval calculations. The $(1,3)$ and $(1,5)$ examples remain and are marked. Proposition 17 displays its intermediate constant. §7 replaces the sieve example and derives 32 and 33 with the original $m$. |
| 22 | §7 marks the binary bound, two-shift deduction, sieve, determinant and refinements. The slope-one comparison is marked before Proposition 11. The collision counterexample and $r+1$ height variant remain. |
| 23 | FACTCHECK.md records the checked citations. The Epoch paper appears by bibliographic identity only. |
| 24–25 | Appendix A moves the erasure-size lemma. §8 gives the independent source replay and distinguishes it from Comparator. |
| E1 | The generation note names the excluded accounts. The specific claims about the benchmark paper's sections are cut. |
| E2 | The introductory estimates, examples, Theorem III comparison and §7 carry the labels. |
| E3 | Appendix A puts the erasure bound at 1158 with the uses in Propositions 13 and 18 at 1183 and 1446. |
| E4 | The pointwise lower comparison is at 678. The upper-budget declaration starts at 96, is called at 713, and the distance proof combines the estimates at 715. |
| E5 | §8 gives a standalone replay free of reviewer handles and links to unreleased material. |
| E6 | §7 separates the $r+1$ height variant, the two constant-$1$ estimates and the algebraic deduction of 32 and 33. declined: the combined constant 8 would add a further informal bound. |
| E7(a) | §7 identifies the occupied-class restriction and a fixed-cutoff failure with $S(A)=\{2\}$. |
| E7(b) | The abstract gives the stronger square-root sibling. declined: changing the title or listing every sibling in the abstract would blur the focus. §6 gives the complete comparison. |
| Solution link and stress tests | The source link includes line 11. The earlier successful stress tests required no changes to the statements. |

### Adversarial-astra

| Finding | Change or decision |
|---|---|
| 1–5 | Kept definitions and statements. Added odd-prime credit and an unequal-valuation example, and clarified Proposition 5's title. |
| 6–7 | Proposition 6 shows the full-sum logarithm, partial subtractions, AM–GM, the diagonal case and the fixed-vector comparison. The $(1,5)$ example precedes the signed inequality. |
| 8 | The corrected attribution is in Appendix A. The distance comparison begins at 678 and the upper-budget call is at 713. |
| 9–10 | §3 explains the $m/n$ factor and the maximum of the prime exponents in the center quotient. It gives an example with the joint gcd. |
| 11–13 | §4 explains the strict count after collision removal, capped prime powers and the choices of witnesses for each scale prime. Appendix A explains floor erasure. |
| 14–15 | The same $C$ supplies both estimates. Proposition 17 states $32(r+2)r^3(r+1)$ before simplifying. Proposition 18 preserves the normalization argument. |
| 16 | Proposition 19 proves $K\le0$ at $N=3$. §8 explains the weak eventual inequality from the ceiling argument. |
| 17–18 | The 1934 methods receive credit in §1 and at their uses. §6 compares the Lean files. §7 credits the exact binary bound and links to the eighth-power sign-vector proof. |
| 19 | §7 states the two-set theorem, gives the primitive-triple specialization and draws the limitation of two shifts. |
| 20–22 | §7 gives the sieve's residue input and one-prime example, computes the determinant for the entire two-point set, and derives 32 and 33 independently of the anchor refinement. |
| 23 | Proposition 12 has the example $B=\{1,2,3\}$, $t=u=1$. Proposition 11 counts indices, allowing noninjective $F$. |
| 24–25 | §8 admits equality in the ceiling comparison and gives a standalone replay. |
| 26–28 | The pinned file was replayed. The concordance and source comparison remain. The finite tests in the review are prior evidence. |

### Referee-fable

The report's positive findings support keeping the two height estimates, the proof order and the Lean correspondence. These entries cover its numbered comments, presentation requests and missing references.

| Comment | Change or decision |
|---|---|
| 1 | The generation note states human involvement and identifies both accounts. §1 distinguishes the source declarations from the prose. declined: an exact drafting-model roster was not supplied. |
| 2–3 | The abstract and introduction give the stronger bound and the method's interest. The abstract credits the model that found the proof. The introduction defines the attained minimum once. |
| 4 | The abstract defines sum primes. §1 cites the repository for the exact question and the conference paper for the related diagonal formulation. |
| 5 | The main theorem is Proposition 18's bound. Theorem 20 states its corollary. declined: renumbering or moving the displays would make the Lean correspondence harder to follow. |
| 6–7 | §1 defines the center and $C$ and states the branch condition $n\ge2(r+2)$. Proposition 17 gives the intermediate bound. |
| 8 | §1, the worked examples, the Theorem III comparison and §7 mark the out-of-Lean claims. |
| 9–10 | §2 opens with a plan. declined: the optional Gram-matrix observation would interrupt the proof for general permutations. |
| 11–12 | Proposition 2 credits the halving lemma. Proposition 5 has a diagonal-bound title and explains the absolute-value argument. declined: a largest-eigenvalue formulation would introduce symmetry into the explanation of a lemma for arbitrary arrays. |
| 13–16 | Proposition 4 names the counted powers and writes $T_{p,k}(a,b)=0$. Proposition 6 states the diagonal count, both uses of support and the logarithmic chain. |
| 17–18 | The $(1,5)$ example precedes the signed comparison. Appendix A corrects the attribution and §2 interprets the mean distance. |
| 19–20 | Proposition 12 specifies $I,F,M$. Proposition 10 uses $c=\max C$ and reserves $b$ for summation. |
| 21–24 | §4 defines anchors and credits Theorem III. Proposition 16 drops the final restatement. Proposition 17 justifies $H\ge2$ in the large branch and records the intermediate bound. |
| 25 | §6 compares the Lean files. declined: interpreting the benchmark paper's grouping conflicts with ruling 2. |
| 26 | §7 gives $\{1,5,7,11\}$ and the six sums. declined: another bound comparison and a table of bounded searches would lengthen the sign-count aside. |
| 27 | §7 states the two-set theorem, the two-shift obstruction and the role of all pairs. |
| 28–29 | The sieve and determinant have specific examples and conclusions. declined: the larger-sieve asymptotic was a sketch and is unnecessary for the fixed-cutoff claim. |
| 30 | §7 gives the independent algebraic source of 32 and 33. declined: the combined constant 8 would add a further informal bound. |
| 31–32 | §8 describes Comparator's scope and gives the pinned replay. |
| 33–35 | Appendix A fixes the use sites and removes the singleton aside. Appendix B adds the omitted quantities. |
| 36 and missing references | Added Pólya, Erdős–Surányi, the Manitoba paper, Stewart–Tijdeman II, Győry–Stewart–Tijdeman III, Balog–Sárközy II, Sárközy–Stewart I and II, and the Stewart survey. The 1934 entry links to JSTOR. The pinned repository, Formal Conjectures and Mathlib links sit in §§1 and 8. declined: the 1997 journal index verifies the entry only, so it appears in FACTCHECK.md. |
| Novelty and venue | declined: priority and overlap fall outside the reading condition, and the requested edit is a repository companion. |

### Referee-astra

| Finding | Change or decision |
|---|---|
| §2, framing and scope | Both opening sections give the stronger bound. Front matter identifies the existing accounts. declined: specifying which proof each account explains would violate the reading condition. |
| §2, exact exponential bound | §7 and the bibliography cite Erdős–Surányi, Chapter 6, Theorem 7, p. 191. |
| §2, primary and two-set sources | §1 gives the formal source for the exact question and Erdős's related conference formulation. §7 cites Stewart–Tijdeman II. FACTCHECK.md records the limits of the 1997 citation. |
| §3, correctness | All numbered statements retained. Appendix A distinguishes the pointwise distance comparison from the upper budget for the signed forms. |
| §4, presentation | The plan and the $(1,5)$ example precede the signed comparison. The mean-distance bound motivates selection. Greatestness is explained in §8. declined: absorbing the numbered selection and limit statements would obscure their correspondence. |
| §4, disclosure and replay | Front matter describes generation and the excluded accounts. §8 gives the command without process handles. Reporting contacts remain in §1. |
| §5.1–3 | §1 defines $C$ with its center. Proposition 6 names $a-a=0$ explicitly. §4 gives the classical specialization at $u=1$. |
| §5.4–6 | §7 gives the opposite-residue restriction, specifies the determinant set and separates the constant saving from the anchor refinement. §8 uses “at most” for the ceiling. |
| §6, venue | declined: venue choice is outside this revision. |

### Cold reads

| Finding | Change or decision |
|---|---|
| Sol, fix 1 | §§1–2 distinguish the prime-specific signs from the sum without signs. The example precedes the signed inequality. |
| Sol, fix 2 | §§1 and 3 define $C$, explain why $r+2$ is needed and link distance selection to primitive height. |
| Sol, fix 3 | Proposition 6 has separate AM–GM and fixed-vector displays. Every form in the latter uses $\sigma_p$. |
| Sol, fix 4 | §4 names the normalized gap, the cap $p^j\le h$ and the potentially different witnesses for scale recovery. |
| Sol, constants | Propositions 17–18 retain 64 and 65. Proposition 17 also records the unsimplified bound. |
| Terra, opening and ranked changes 1–2 | The introduction explains the two heights and anchor count in ordinary language. §2 describes the two roles of the matrix and expands both inequalities. declined: an arrow diagram would duplicate the dependency explanation. |
| Terra, line 130 | Proposition 4 illustrates unequal valuations with $3,9$ at $p=3$. |
| Terra, lines 204–226 | §3 states the $m/n$ saving and collision allowance. Proposition 9 illustrates different prime losses with $12,4,6$. |
| Terra, lines 230 and 293–308 and ranked change 3 | §4 defines the allowed powers and explains scale recovery. Propositions 12 and 14 have examples of the prime cap and the different witnesses. |
| Terra, line 360 and ranked change 4 | Proposition 19 proves the nonpositive case at $N=3$. The strict inequality for $K=0$ requires $r\ge1$. |
| Terra, ranked change 5 | The erasure detail moves to Appendix A and the prose handoffs are shorter. |

### AI-text audit

| Incoming lines | Change or decision |
|---|---|
| 5, 9, 17, 22 | The generation note drops process narration. The abstract names both heights and the stronger sibling. The introduction defines the minimum and states Erdős's question directly. |
| 45, 45–50 | The proof map defines the center and selected set, gives the two inequalities once and leaves the detailed cancellation to §5. |
| 54, 58, 64 | Build pins move to §8. The labels appear with their claims. §2 describes the matrix construction and positivity. |
| 158, 164, 173, 177 | Proposition 6 explains the diagonal count, splits the estimates, gives the final sum directly and moves the corrected Lean detail to Appendix A. |
| 181, 191, 193, 204 | The headings and proof name the center and distance totals. Proposition 8 sums the selected inequalities explicitly. |
| 215, 226 | The proofs name the exponents in $a/g$ and the two log quotients. |
| 230, 244, 258, 262, 266 | §4 uses the normalized gap and cap by $h$. Propositions 11–12 count indices and use $M(S,h)$ throughout. |
| 280, 282, 295, 310, 321 | Floor erasure moves to the concordance. Propositions 14–16 share a heading and Proposition 16 ends at the substitution. declined: combining the statements into prose would obscure their exact correspondence. |
| 332, 334, 351, 362 | Proposition 17 gives the distance total after including the center. Proposition 19 and the corollary use plain cutoff language. |
| 366, 368–372 | §6 names the shared counts and what each proof does with them. The benchmark classification and repeated derivation are cut. |
| 382, 386, 393 | §7 names the work done by the two-shift comparison and gives a one-prime sieve example and an unbounded determinant deficit at fixed $r$. |
| 397 | The two log-quotient sums are named directly. |
| 407, 409, 438 | §8 reports the replay, log convention and ceiling accurately. Appendix A gives the supporting declarations under a short heading. |
| Five highest-impact changes | The opening stays with the problem and the two heights. The statements retain their places within the three main parts of the argument. Named quantities replace procedural shorthand. Compile details sit in §8. The three original worked examples remain. |

### Statement identity check

The incoming version 2 is the review copy at [archived source] Its SHA-256 is 0b96a60d9ee54c377b2afae8e13ea8c41f400a910ac3c5b870bd6d6d598e4b11. Its bytes matched the working copy before editing. The archived script compares every numbered display, the defining display in Proposition 4 and the inline sign definitions at Propositions 2 and 4. Run from v2/ with Python 3.

The controls change the cardinality constant, the cutoff and the direction of the limit in memory. The manuscript contains none of those changes.

### Astra delta fixes

- Corrected the determinant conclusion: at $r=1$ the normalized determinant has no positive uniform lower bound.

- Credited the halving lemma at $\sigma_p$ and corrected the 1934 scan links for its statement, residue split and Theorem III.

- Marked the weighted valuation formula and common-scaling observation as not formalized; corrected the Lean distance locators in FACTCHECK.md.

- Corrected the Győry–Stewart–Tijdeman Theorem 1 locator to PDF page 2 and retained page 3 for the discussion.

- Rechecked all 20 numbered statements and sign definitions byte for byte against the immediate pre-fix copy; in-memory mutations of statements 18, 19 and 20 were each rejected at the corresponding statement.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 100 | - The original drafting model and version were not supplied. The model credited in the exposition found the Lean proof. |
| 101 | - The exact primary printed source for the modern superlogarithmic formulation remains unverified. The 1997 journal record establishes bibliographic details only. |
| 102 | - The deliberate reading condition excluded Bloom’s informal account, the Epoch paper’s proof sketches, and other expositions of this solution. The route comparison uses the Lean files. |
| 103 | - The reporting contacts come from the incoming manuscript. Email delivery and the results folder were outside this check. |
