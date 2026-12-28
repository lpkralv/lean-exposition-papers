# Reading Lean proofs

Thirteen papers explain mathematics from public Lean proofs. The first nine cover different problems or different proofs. The last four explain the **same theorem**. Read them side by side to see how the account changed as the writing process changed.

**Read the issue notes with each paper.** Version 5 contains three known errors in the explanations. Version 6 has an unresolved technical review. Version 7 still has a placeholder for credits. The papers are historical examples of AI writing and review. A Lean check of a theorem cannot certify its explanation in prose. None of these papers has undergone human peer review.

## Nine earlier expositions

Start with Pascal’s triangle. An entropy bound and a modulus compete to control each column. One well-chosen column gives the exponential growth rate of the row.

| Paper | What to look for | Production and known issues |
| --- | --- | --- |
| [OEIS A386660](oeis/a386660/v2/exposition.md) | The column that controls a limit | [Version 2](oeis/a386660/v2/ISSUES.md) |
| [Finite congruence lattices](universal-algebra/finite-congruence-lattices/v2/exposition.md) | How paths encode congruences | [Version 2](universal-algebra/finite-congruence-lattices/v2/ISSUES.md) |
| [Erdős 1](erdos-1/primary/v2/exposition.md) | Distinct subset sums with a small largest element | [Version 2](erdos-1/primary/v2/ISSUES.md) |
| [Erdős 18](erdos-18/primary/v2/exposition.md) | Sums of distinct divisors of a factorial | [Version 2](erdos-18/primary/v2/ISSUES.md) |
| [Erdős 74](erdos-74/primary/v2/exposition.md) | The four-colour argument | [Version 2](erdos-74/primary/v2/ISSUES.md) |
| [Erdős 126, four proofs](erdos-126/four-route/paper.md) | Four routes to bounds on the primes dividing pairwise sums | [Version 2](erdos-126/four-route/ISSUES.md) |
| [Square-root bound](erdos-126/n-half/v2/exposition.md) | First companion paper | [Version 2](erdos-126/n-half/v2/ISSUES.md) |
| [Eighth-root bound](erdos-126/n-eighth/v2/exposition.md) | Second companion paper | [Version 2](erdos-126/n-eighth/v2/ISSUES.md) |
| [Fifth-root bound](erdos-126/n-fifth/v2/exposition.md) | Third companion paper | [Version 2](erdos-126/n-fifth/v2/ISSUES.md) |

“Version 2” means the revised manuscript of each paper. Each issue page identifies the earlier process that produced it. The [Erdős 126 guide](erdos-126/README.md) links the shared statements.

## Four accounts of the tensor theorem

| Manuscript | How it was made | Start here |
| --- | --- | --- |
| [4. Flatness or contraction over an arbitrary field](tensor-distances/v4/paper.md) | A writer used the strategy prompt by hand | [Accuracy checks and remaining questions](tensor-distances/v4/ISSUES.md) |
| [5. A flatness alternative for tensor prices](tensor-distances/v5/paper.md) | First automatic run in this comparison | [Three corrections to read first](tensor-distances/v5/ISSUES.md) |
| [6. Wire prices](tensor-distances/v6/paper.md) | Automatic run followed by substantial revisions | [Open review and changes since then](tensor-distances/v6/ISSUES.md) |
| [7. A dichotomy for tensor spectral distances](tensor-distances/v7/paper.md) | A separate benchmark run | [Checks, credits and reader requests](tensor-distances/v7/ISSUES.md) |

[Compare the four explanations](tensor-distances/README.md) or [see which problems Lean Exposition addresses](SKILL-COMPARISON.md). Each paper appears in its latest saved form. Links into the old private archive point to copies here. The review notes sit alongside the manuscripts so that later corrections remain visible.

The mathematical results belong to the authors and projects credited in the source material. For another example, see [the Casimir exposition, Version 2](https://doi.org/10.5281/zenodo.24619939). To report a correction, open a GitHub issue with the paper title, section and claim.
