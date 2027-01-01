# Reading Lean proofs

How does a formal proof become a paper someone can learn from? These **19 expositions and one retired draft** show what worked and what the checks missed. Each title opens a reading guide with the writing process, the most instructive passage and known problems.

**All these texts predate [Lean Exposition 1.0.0](https://github.com/lpkralv/lean-exposition).** The numbers on the papers identify manuscript revisions. Some were rewritten by hand. The [comparison with 1.0.0](SKILL-COMPARISON.md) distinguishes new checks from demonstrated corrections. We have no before-and-after trial of the released skill on these papers.

**Read the warnings first.** Version 5 contains three errors. Version 6 has an unresolved technical review. Version 7 has unfinished credits. The VP series has gaps in verification and the retired rewrite stopped during review. Lean checks formal statements. AI readers reviewed the prose. These are historical examples without human peer review.

## Three places to start

- [A column of Pascal’s triangle](oeis/a386660/v2/README.md) shows why solving a single crossing problem determines a growth rate.
- [The tensor alternative, Version 4](tensor-distances/v4/README.md) works through a pair of cuts before asking the reader to follow the general proof.
- [Networks are sums of thin trees](vp-vnp/thin-trees/README.md) follows one word through a complicated routing argument.

## VP ≠ VNP over every field

The [six-paper guide](vp-vnp/README.md) follows both branches of the proof and distinguishes a related bound from the one the argument uses. It includes a separate [retired rewrite and its 37 review findings](vp-vnp/flat-lower-attempt/README.md). The four tensor manuscripts below revisit the theorem at the fork.

## Nine earlier expositions

Start with Pascal’s triangle. An entropy bound and a modulus compete to control each column. One well-chosen column gives the exponential growth rate of the row.

| Paper | What to look for | Production and known issues |
| --- | --- | --- |
| [OEIS A386660](oeis/a386660/v2/README.md) | The column that controls a limit | [Version 2](oeis/a386660/v2/ISSUES.md) |
| [Finite congruence lattices](universal-algebra/finite-congruence-lattices/v2/README.md) | How paths encode congruences | [Version 2](universal-algebra/finite-congruence-lattices/v2/ISSUES.md) |
| [Erdős 1](erdos-1/primary/v2/README.md) | Distinct subset sums with a small largest element | [Version 2](erdos-1/primary/v2/ISSUES.md) |
| [Erdős 18](erdos-18/primary/v2/README.md) | Sums of distinct divisors of a factorial | [Version 2](erdos-18/primary/v2/ISSUES.md) |
| [Erdős 74](erdos-74/primary/v2/README.md) | The four-colour argument | [Version 2](erdos-74/primary/v2/ISSUES.md) |
| [Erdős 126, four proofs](erdos-126/four-route/README.md) | Four routes to bounds on the primes dividing pairwise sums | [Version 2](erdos-126/four-route/ISSUES.md) |
| [Square-root bound](erdos-126/n-half/v2/README.md) | First companion paper | [Version 2](erdos-126/n-half/v2/ISSUES.md) |
| [Eighth-root bound](erdos-126/n-eighth/v2/README.md) | Second companion paper | [Version 2](erdos-126/n-eighth/v2/ISSUES.md) |
| [Fifth-root bound](erdos-126/n-fifth/v2/README.md) | Third companion paper | [Version 2](erdos-126/n-fifth/v2/ISSUES.md) |

“Version 2” means the revised manuscript of each paper. Each issue page identifies the earlier process that produced it. The [Erdős 126 guide](erdos-126/README.md) links the shared statements.

## Four accounts of the tensor theorem

| Manuscript | How it was made | Start here |
| --- | --- | --- |
| [4. Flatness or contraction over an arbitrary field](tensor-distances/v4/README.md) | A writer used the strategy prompt by hand | [Accuracy checks and remaining questions](tensor-distances/v4/ISSUES.md) |
| [5. A flatness alternative for tensor prices](tensor-distances/v5/README.md) | First automatic run in this comparison | [Three corrections to read first](tensor-distances/v5/ISSUES.md) |
| [6. Wire prices](tensor-distances/v6/README.md) | Automatic run followed by substantial revisions | [Open review and changes since then](tensor-distances/v6/ISSUES.md) |
| [7. A dichotomy for tensor spectral distances](tensor-distances/v7/README.md) | A separate benchmark run | [Checks, credits and reader requests](tensor-distances/v7/ISSUES.md) |

[Compare the four explanations](tensor-distances/README.md) or [see which problems Lean Exposition addresses](SKILL-COMPARISON.md). Each paper appears in its latest saved form. Links into the old private archive point to copies here. The review notes sit alongside the manuscripts so that later corrections remain visible.

The mathematical results belong to the authors and projects credited in the source material. For another example, see [the Casimir exposition, Version 2](https://doi.org/10.5281/zenodo.24619939). To report a correction, open a GitHub issue with the paper title, section and claim.
