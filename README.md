# Lean Exposition Papers

> **Exposition only.** Credit for the results, proofs and Lean formalizations belongs to the authors and projects cited in each paper. An error in an explanation need not be present in the source. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

This repository holds 19 expositions of theorems proved in Lean 4 and one retired draft. Each paper explains a formal proof to a reader who knows the mathematics and does not read Lean. AI models wrote and reviewed the papers during the development of [Lean Exposition](https://github.com/lpkralv/lean-exposition#readme), a plugin for Claude Code and Codex. **Every paper here predates Lean Exposition 1.0.0, and none has had human peer review.**

**[See the ranked list of 19 papers and one retired draft](#how-to-read-the-ranking).** The ranking weighs completeness and evidence of correctness. The most serious unresolved problems come last. The VP ≠ VNP companions are ranked with the rest. Tensor Version 5, which contains three known incorrect explanations, is at rank 19. The retired VP ≠ VNP rewrite is at rank 20.

[Passages worth reading first](#passages-worth-reading-first) · [Limits that apply to the whole collection](#limits-that-apply-to-the-whole-collection) · [How the papers were made](#how-the-papers-were-made) · [What the version labels mean](#what-the-version-labels-mean) · [One theorem, four drafts](#one-theorem-four-drafts) · [What 1.0.0 checks](SKILL-COMPARISON.md) · [Install the skill](https://github.com/lpkralv/lean-exposition#install)

## How to read the ranking

An unresolved mathematical error weighs most heavily. Next come gaps in the argument, checks that covered an earlier draft and missing source evidence. Among papers with similar review histories, a worked example that someone checked independently or a successful comparison of the revised statements puts a paper higher. A conditional theorem can rank highly if the paper explains its assumptions and proves what it promises.

The ranking is an editorial judgment based on the recorded reviews. Neighboring ranks are close. Select a title to open its reading guide and manuscript. Select the review notes to see what remains uncertain.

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
| 17 | [Tensor distances · Version 7](tensor-distances/v7/README.md) | Internal checks passed. Two steps need fuller explanations and no independent publication review is recorded. | [Benchmark limits](tensor-distances/v7/ISSUES.md) |
| 18 | [Tensor distances · Version 6](tensor-distances/v6/README.md) | Technical review stopped on an earlier draft. Only local checks cover the latest repairs. The remaining proof and source questions are listed alongside the paper. | [Open review](tensor-distances/v6/ISSUES.md) |

## 19–20 · Read the warnings first

| Rank | Paper and reading guide | Why it ranks here | Review notes |
| ---: | --- | --- | --- |
| 19 | [Tensor distances · Version 5](tensor-distances/v5/README.md) | **Three incorrect explanations remain in the text.** They concern equal sizes, finite bounds and translation invariance. | [Read the three corrections](tensor-distances/v5/ISSUES.md) |
| 20 | [VP ≠ VNP · retired flat lower-bound rewrite](vp-vnp/flat-lower-attempt/README.md) | **Unfinished draft.** A check raised 37 findings before reversions. Review stopped. Use the series edition at rank 10 for the argument. | [Why the rewrite stopped](vp-vnp/flat-lower-attempt/ISSUES.md) |

## Passages worth reading first

These four passages explain a difficult step well. Rank reflects the evidence for the whole paper, so a paper with a fine passage can still sit in the middle of the list.

| Paper | Passage | What it makes clear | Caution |
| --- | --- | --- | --- |
| [OEIS A386660](oeis/a386660/v2/README.md), rank 1 | The entropy crossing in Proposition 1 | Which of two bounds wins in each column of Pascal's triangle, and why the lower bound singles out one column near the crossing | A separate calculation reproduced the numerical example. That replay does not verify the limiting argument. |
| [Erdős 1](erdos-1/primary/v2/README.md), rank 7 | The three-cycle in §8 | The contrast between Q = 2 and Q = 16 makes a collision visible and motivates the determinant condition in §6 | Questions about priority and proof identity remain. |
| [Tensor distances, Version 4](tensor-distances/v4/README.md), rank 12 | The worked crossing and midpoint calculation | What two cuts have to share, shown before the general machinery | No complete technical review of the final copy is recorded. |
| [VP ≠ VNP, thin trees](vp-vnp/thin-trees/README.md), rank 15 | "Following one word" | The difference between the load at a node and the load of a level | Three mathematical repairs await a final check. The citation check verified 3 of 36 rows. |

Every paper’s reading guide names a passage worth studying.

### One column of Pascal’s triangle

In [OEIS A386660](oeis/a386660/v2/README.md), take row *n* of Pascal’s triangle. Divide the entry in each column $k=1,\ldots,n$ by $2^k$ and add the remainders. How fast does that sum grow?

Each remainder is at most the original entry and strictly less than its modulus. Near the right edge of the row the entries shrink while the moduli grow. Just beyond the point where their exponential growth rates cross, a binomial coefficient is small enough to survive division unchanged, yet large enough to give the lower bound the proof needs. That is why the paper spends time locating one column.

[Read the proof overview](oeis/a386660/v2/exposition.md#proof-overview), then [check the numerical example](oeis/a386660/v2/FACTCHECK.md). The paper also shows why scope matters. The Lean proof establishes a crossing and the limit. The exposition supplies a separate argument that the crossing is unique. A reader has to judge that extra argument on its merits.

## Limits that apply to the whole collection

- **No human peer review.** Lean checked the formal proofs. AI models reviewed the English. No list of issues can establish that a paper is free of undiscovered errors.
- **Final copies were not fully reviewed again.** The papers at ranks 1 to 9 received targeted checks after revision, with no recorded repeat of the full review panel. For several later papers the recorded review read an earlier draft than the copy here.
- **Known errors remain in the posted text.** [Tensor Version 5](tensor-distances/v5/ISSUES.md) keeps three incorrect explanations so that readers can see what passed the automatic check of the time. The [retired rewrite](vp-vnp/flat-lower-attempt/ISSUES.md) stopped with findings unresolved.
- **Some sources could not be retrieved or confirmed.** The notes mark attributions that rest on secondary sources or on a project record.
- **Attribution changed after generation.** Tensor Version 5 lacked a credit line and Version 7 left one pending. The reading copies now identify the source and scope of the exposition. The historical reviews predate these edits.
- **Provenance is incomplete for early runs.** Their software has no recoverable version number. Several guides identify a run or revision and name no writer model.
- **Nothing here was rerun with 1.0.0.** No test shows that the released skill would improve a particular paper.

Some historical notes call 1.0.0 a release candidate because they were written before publication. Each paper’s `ISSUES.md` records its corrections and the problems known to remain. The ranking tables link to every one.

## How the papers were made

Louis P. Slothouber initiated the exposition project and publishes this collection. The theorems and formal proofs belong to the authors and projects credited in each paper. The expositions are separate texts. Claude and OpenAI models drafted, revised and reviewed them.

For a typical single-proof run, scripts traced the theorem’s dependencies through the Lean project. A model writer used this material to explain the strategy, the role of each lemma and the steps of the proof. Some runs deliberately excluded earlier expositions from the writer’s materials. Model readers compared claims with Lean, assessed the exposition or tried to follow the argument without seeing the formal source. The checks varied by run.

| Ranks | Papers | Dates in 2026 | How they were produced |
| --- | --- | --- | --- |
| 1 to 8 | OEIS A386660, Erdős 1, 18 and 74, three bounds for Erdős 126, finite congruence lattices | 27 November to 1 December | Scripts configured separately for each proof. Claude Sonnet drafted the eighth-root and square-root papers. GPT-6.2 Sol drafted the other six. Each guide gives the writer, the date and the SHA-256 of the archived prompt set. |
| 9 | [Erdős 126, four proofs side by side](erdos-126/four-route/README.md) | 1 December | GPT-6.2 Sol assembled it from the three companion papers and a fourth argument. It reuses 40 statements verbatim, listed in the [statement ledger](erdos-126/four-route/REUSE.md). This was an editorial synthesis outside the single-proof workflow. |
| 10, 11, 13 to 16 | [Six VP ≠ VNP companions](vp-vnp/README.md) | 28 November to 10 December | The series grew from single-proof drafts. Later revisions combined material, added context and changed the front matter. The guides give the surviving run and revision identifiers. |
| 20 | [Retired rewrite of the flat lower bound](vp-vnp/flat-lower-attempt/README.md) | 19 to 22 December | An experimental repair run, separate from the series edition at rank 10. Review stopped and no final version was issued. |
| 12, 17 to 19 | [Four accounts of one tensor theorem](tensor-distances/README.md) | 23 to 26 December | Claude Fable 5.2 wrote Version 4 by applying a new strategy prompt to Version 3 by hand. Versions 5, 6 and 7 came from three automatic runs at different development revisions, using 47, 61 and 56 model calls. Version 6 also had later editorial changes. |

For one paper, open its `README.md` for the production record, the passage to read first and the main caution. Its `ISSUES.md` separates corrections from open problems and gives the SHA-256 of the reading copy. Review decisions, source checks and run diagnostics are in the neighboring files where they survive.

The [skill repository](https://github.com/lpkralv/lean-exposition#how-it-works) explains how the released plugin works. You can [try its planning example](https://github.com/lpkralv/lean-exposition#try-the-example) without model calls. An earlier exposition, of Levent Alpöge's tableau Casimir bound, is published with its review record in [a separate repository](https://github.com/lpkralv/alpoge-lean-expositions) and is outside this ranking.

## One theorem, four drafts

The tensor papers all ask whether certain prices assigned to wires can realize arbitrary finite Euclidean distance tables. If they cannot, the theorem gives an improvement in a rank bound. To compare the explanations, ask a specific question as you read. **Why can the proof use the same terms in two different cuts, and how does that constrain a midpoint?**

| Manuscript | Writing process | What the checks revealed |
| --- | --- | --- |
| [Version 4](tensor-distances/v4/README.md) | A Claude Fable 5.2 writer applied a new strategy prompt to Version 3 by hand. | The worked calculation is a good place to learn the idea. Matching the formulas to Version 3 left new connecting prose to check. After two rounds of corrections, the third accuracy pass found no new errors. |
| [Version 5](tensor-distances/v5/README.md) | First automatic run in the comparison, revision `05557ab`, 47 calls. | The draft check passed. Later readers found three errors. For example, equal energy alone does not ensure equal word sizes. [Read the corrections first.](tensor-distances/v5/ISSUES.md) |
| [Version 6](tensor-distances/v6/README.md) | Revision `bb4e496`, 61 calls in the generation run, followed by editorial changes through `937b719`. | The revised outline works through the crossing. The technical review concerned an earlier copy. The final edits have local checks only. |
| [Version 7](tensor-distances/v7/README.md) | A fresh benchmark with the checks from `d6d174a`, 56 calls over 4 hours 36 minutes. | A check rejected a proposed edit that changed a displayed identity. The benchmark passed, but two transitions still need explanation. |

Version 4 is a useful starting point for the mathematics even though it ranks below papers with more complete technical reviews. The [side-by-side guide](tensor-distances/README.md) explains why the reader comparisons did not establish an overall winner.

## What the version labels mean

- **Manuscript numbers.** "Version 2", "Version 4" to "Version 7", "revision 5" and "revision 12" refer to revisions of individual texts.
- **Software identifiers.** For early scripts and prompt templates the archive does not identify a numbered release. Short development IDs may refer to private project history. The guides identify a run by the SHA-256 of its prompt set, by a run identifier or by a short development revision such as `05557ab`.
- **Lean Exposition 1.0.0.** The [released plugin](https://github.com/lpkralv/lean-exposition/releases/tag/v1.0.0) is tagged at commit `c3160ab`. It came after every paper here.
- **Two texts called Version 2.** The flat lower bound exists as the series edition at rank 10 and as the retired rewrite at rank 20. They come from separate runs.
- **VP ≠ VNP title pages.** The version on a title page and the revision number in a review report can differ. Each guide identifies the actual manuscript.

[Which problems does Lean Exposition address?](SKILL-COMPARISON.md) sets each recurring problem beside the check that 1.0.0 provides and says what still requires judgment. A correction made in a manuscript is recorded in that paper's notes. No historical finding should be assumed fixed by the software.

## Reading by topic

Follow the [six VP ≠ VNP companions](vp-vnp/README.md) in proof order, compare [four accounts of the tensor theorem](tensor-distances/README.md) or trace [the four approaches to Erdős 126](erdos-126/README.md). For another worked example, see [the Casimir exposition, Version 2](https://doi.org/10.5281/zenodo.24619939).

The mathematical results belong to the authors and projects credited in the source material. To report an error, please open an issue with the paper title, section and claim.
