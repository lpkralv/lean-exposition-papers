# Reading Lean proofs

These **19 expositions and one retired draft** are ranked by how complete the explanation is and how much evidence supports its correctness. Start with [the column of Pascal’s triangle that controls a limit](oeis/a386660/v2/README.md). Each title opens a short guide to the paper, the passage worth reading first and the process that produced it.

## How to read the ranking

An unresolved mathematical error weighs most heavily. Next come gaps in the argument, checks that covered an earlier draft and missing source evidence. Among papers with similar review histories, a worked example that someone checked independently or a successful comparison of the revised statements puts a paper higher. A conditional theorem can rank highly if the paper explains its assumptions and proves what it promises.

The order within each group is an editorial judgment. Neighboring ranks are close. Lean checked the formal arguments. AI readers reviewed the prose, and none of these expositions has had human peer review. Open the review notes before relying on a claim.

## 1–9 · Strongest evidence for the revised explanations

These nine Version 2 papers went through mathematical and editorial review followed by targeted checks. The records do not show a repeat of the entire panel on the final copies.

| Rank | Paper and reading guide | Why it ranks here | Review notes |
| ---: | --- | --- | --- |
| 1 | [OEIS A386660 · Pascal’s triangle](oeis/a386660/v2/README.md) | The revision fixes the entropy argument at the endpoints. A separate calculation reproduced all 19 lines of the example. | [Numerical check and source limits](oeis/a386660/v2/ISSUES.md) |
| 2 | [Erdős 126 · eighth-root bound](erdos-126/n-eighth/v2/README.md) | Reviewers checked ten statement blocks, the corrected prime weight and the arithmetic behind the pruning argument. Access to an informal account was incomplete. | [Corrections and checks](erdos-126/n-eighth/v2/ISSUES.md) |
| 3 | [Erdős 126 · square-root bound](erdos-126/n-half/v2/README.md) | All eleven statement blocks matched after editing. A separate calculation reproduced the numerical comparisons. Some related accounts were inaccessible. | [Scope and sources](erdos-126/n-half/v2/ISSUES.md) |
| 4 | [Erdős 74 · four colours](erdos-74/primary/v2/README.md) | The revision restores a height hypothesis and makes the quantifier order explicit. The comparison with an earlier sketch relies on a project record. | [Hypotheses and attribution](erdos-74/primary/v2/ISSUES.md) |
| 5 | [Erdős 18 · divisors of a factorial](erdos-18/primary/v2/README.md) | The revision separates the bound on the number of terms from the majority argument. The historical account still relies on a secondary source for one earlier bound. | [Proof and history](erdos-18/primary/v2/ISSUES.md) |
| 6 | [Finite congruence lattices](universal-algebra/finite-congruence-lattices/v2/README.md) | The finite-set hypothesis is explicit. The match between the published and formal statements rests on the earlier comparison. | [Formal correspondence](universal-algebra/finite-congruence-lattices/v2/ISSUES.md) |
| 7 | [Erdős 1 · distinct subset sums](erdos-1/primary/v2/README.md) | The corrected example explains why the collision occurs at 16 and why 2 behaves differently. Questions about priority and proof identity remain. | [Example and priority](erdos-1/primary/v2/ISSUES.md) |
| 8 | [Erdős 126 · fifth-root bound](erdos-126/n-fifth/v2/README.md) | The determinant example and theorem reference were corrected. The original printed source of a stronger formulation remains unverified. | [Example and sources](erdos-126/n-fifth/v2/ISSUES.md) |
| 9 | [Erdős 126 · four proofs side by side](erdos-126/four-route/README.md) | All 40 reused statements matched. The comparison adds connecting arguments beyond what those checks cover. | [Reuse and its limits](erdos-126/four-route/ISSUES.md) |

## 10–13 · Substantial checks with gaps in final review

| Rank | Paper and reading guide | Why it ranks here | Review notes |
| ---: | --- | --- | --- |
| 10 | [VP ≠ VNP · flat lower bound](vp-vnp/flat-lower/README.md) | Review addressed the empty-set case and the direction of the bound. Series edits came later. This is a side result with a useful account of the shared construction. | [Scope and edits](vp-vnp/flat-lower/ISSUES.md) |
| 11 | [VP ≠ VNP · flat rate bound](vp-vnp/flat-rate/README.md) | The estimate on the main proof path states the flatness assumption. It relies on the preceding companion for detail. The review predates the series edits. | [Dependencies](vp-vnp/flat-rate/ISSUES.md) |
| 12 | [Tensor distances · Version 4](tensor-distances/v4/README.md) | The worked crossing and midpoint calculation is especially clear. The third accuracy pass found no new errors after corrections. A full technical review of this version is missing. | [Accuracy rounds](tensor-distances/v4/ISSUES.md) |
| 13 | [VP ≠ VNP · every field is flat or contracting](vp-vnp/field-alternative/README.md) | The final spot-check caught the missing normalization in the abstract. The corrected short paper still takes several geometric inputs from the source. | [Corrections and qualifications](vp-vnp/field-alternative/ISSUES.md) |

## 14–18 · Further verification or explanation needed

| Rank | Paper and reading guide | Why it ranks here | Review notes |
| ---: | --- | --- | --- |
| 14 | [VP ≠ VNP · Poincaré inequality for prices](vp-vnp/poincare/README.md) | Revision 5 fixes the dependency and proof-route errors. The extension to all heights is argued in prose. Source verification remains incomplete. | [Coverage and repairs](vp-vnp/poincare/ISSUES.md) |
| 15 | [VP ≠ VNP · thin trees](vp-vnp/thin-trees/README.md) | Following one word makes the routing argument unusually accessible. Three mathematical repairs await a final check, and most external citation rows remain unverified. | [Conditions and sources](vp-vnp/thin-trees/ISSUES.md) |
| 16 | [VP ≠ VNP · contracting case](vp-vnp/contracting/README.md) | The revision addresses four mathematical problems, including the common threshold and the size bound. The combined argument still needs scrutiny. | [Repairs and scope](vp-vnp/contracting/ISSUES.md) |
| 17 | [Tensor distances · Version 7](tensor-distances/v7/README.md) | Internal checks passed. Two steps need fuller explanations, credits are unfinished and no independent publication review is recorded. | [Benchmark limits](tensor-distances/v7/ISSUES.md) |
| 18 | [Tensor distances · Version 6](tensor-distances/v6/README.md) | Technical review stopped on an earlier draft. Only local checks cover the latest repairs. The remaining proof and source questions are listed alongside the paper. | [Open review](tensor-distances/v6/ISSUES.md) |

## 19–20 · Read the warnings first

| Rank | Paper and reading guide | Why it ranks here | Review notes |
| ---: | --- | --- | --- |
| 19 | [Tensor distances · Version 5](tensor-distances/v5/README.md) | **Three incorrect explanations remain in the text.** They concern equal sizes, finite bounds and translation invariance. | [Read the three corrections](tensor-distances/v5/ISSUES.md) |
| 20 | [VP ≠ VNP · retired flat lower-bound rewrite](vp-vnp/flat-lower-attempt/README.md) | **Unfinished draft.** A check raised 37 findings before reversions. Review stopped. Use the series edition at rank 10 for the argument. | [Why the rewrite stopped](vp-vnp/flat-lower-attempt/ISSUES.md) |

## Compare the methods

All these manuscripts predate [Lean Exposition 1.0.0](https://github.com/lpkralv/lean-exposition). The version numbers identify manuscripts. [What the current skill checks](SKILL-COMPARISON.md) distinguishes software changes from corrections actually made to each paper. We have no rerun demonstrating that 1.0.0 would improve a particular paper.

Follow the [six VP ≠ VNP companions](vp-vnp/README.md) in proof order, compare [four accounts of the tensor theorem](tensor-distances/README.md) or trace [the four approaches to Erdős 126](erdos-126/README.md). For another worked example, see [the Casimir exposition, Version 2](https://doi.org/10.5281/zenodo.24619939).

The mathematical results belong to the authors and projects credited in the source material. To report an error, please open an issue with the paper title, section and claim.
