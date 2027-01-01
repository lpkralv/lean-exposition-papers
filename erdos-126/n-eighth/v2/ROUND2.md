# Final checks of the eighth-root argument

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## Changes by review

| Review | Changes |
|---|---|
| Adversarial Astra | Completed the proof of R8 using the smaller terminal segment. Clarified the domain of the approximation and the small-set branch. Separated the threshold needed for the error from the choice needed for the count. Corrected the examples in §§13.1, 13.2 and 13.4, the quantifiers in §15, and the Stewart and two-set comparisons. Added the missing Lean locators. |
| Verifier Fable | E1 agrees with the R8 repair. E2 now attributes the count to the verifier's L6 Lean dependency-closure check starting from `Erdos126.erdos_126`. Of 234 theorem declarations of the primary module, 174 were in the closure and 60 were outside it. The 60 consist of 36 generated and 24 hand-written declarations. This pass used the reported count. E3 fixes the overview modulus at 2. E4 states the exact diagonal domain of the pruning proof. E5 limits the threshold claim to the quadratic bound and points to DGS77 Example 4.6. The two concordance nits were also fixed. |
| Referee Fable | Stated Louis's source restriction and qualified the wiki sourcing. Named Plasma AI and added reference entries for both wiki pages. Recast the dagger as a selective mark and marked the additional mathematical claims in §§2, 6 and 7. Distinguished the comparator, recompilation and reading checks in Appendix C. Fixed the broken sentence in §5.5, linked companion records by filename, proved R12 and removed the scratch-proof appeal in §11.3. Added the matching sketch and reported how the benchmark and repository count proof routes. |
| Referee Astra | Fixed the essential points on R8, the threshold and leading term in §11.3, and the positive excess at 2 in §13.1. Also specified distinct graph endpoints, retained the nonzero coefficient in the unit equation, and gave the preliminary two-copy account a reference entry. |
| Cold-read Sol and Terra | Reworked the abstract and §2.3 around a common allowed set, including the two pairwise bounds, positivity of the baseline, and the original maximizing pair. Explained orientation at its first use and in §4.3, and explained the chain test and the common intermediate point before their detailed proofs. |
| AI-text Sol | Consolidated the disclosure, shortened the credits, moved checking details to Appendix C and cut repeated proof previews and recaps. Used explicit inequalities to describe the error and the count. Ended with the question about the two kernel hypotheses. |

The wiki identifies Plasma AI as its operator and says it operates independently of Thomas F. Bloom's catalog. The wiki entries supply bibliographic context. Bloom's problem page and the existing human accounts were left unread by design. [Wiki About page](https://erdosproblems.ai/about) · [Dated claim entry](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_03_adamczewski) · [Source digest](https://erdosproblems.ai/wiki/library/arithmetic_functions/adamczewski_2026_erdos126)

## Checks

- A Python script captured the ten original statement blocks before editing. It extracted each complete Markdown blockquote headed “Theorem” or “Proposition 1” through “Proposition 9” from the raw UTF-8 bytes, including continuation lines and their line endings. The final file contains the same ten blocks in the same order, byte for byte. The SHA-256 of their concatenated bytes is `730114c26439c7ebd9ec5d5354a61db85d2d04541db09f5b98f50090be700113`.
- The script rejected 14 in-memory mutations. It rejected a one-space change in each of the ten blocks, a changed continuation line, a deleted block, a duplicate block and swapped blocks. It accepted an edit to the abstract heading as a control outside the protected blocks.
- For `{1,3,5}` at 2, the script recovered the nodes `{1,3,5}` and `{3,5}` and opposition depth counts 1 and 2 for the pairs `(1,3)` and `(3,5)`. The old modulus gave 2 and 3. The R8 check confirmed the smaller-segment claim in 729 weighted-chain cases and reproduced the larger-segment counterexample.
- Checked §14.1 against `Erdos126/Resolutions/Erdos126_104usd_15h.lean` in the sibling checkout. The matching is at lines 272 and 352, the scalar geometry and matching bound at 442 and 493, the signed estimate at 739, and the combination at 844–866. The exposition uses centered squared distances to express the scalar geometry step. This was a source check.
- Matched the cubic bound in §14.4 to the scanned DGS77 Example 4.6. Exact arithmetic checked the specialization at `theta = 1/s` for `2 <= s <= 1024` and the alternate pruning threshold for `1 <= s <= 1024`. [DGS77 scan](https://www.math.unipd.it/~alvise/PHD_2024/LEZIONI/SPHERE/PDF_SPHERE/DELSARTE%20Spherical%20codes%20and%20designs.pdf)

## Suggestions not applied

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
