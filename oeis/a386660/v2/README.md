# OEIS A386660 · Version 2

> **Exposition only.** Paul D. Hanna posed the question. Claude Opus 4.8 proved the limit in Lean in Epoch AI’s OEIS Open benchmark. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

**Before you read.** The raw source host failed during one comparison. The record distinguishes the web view, the verifier’s digest and the numerical replay. Replaying the example does not verify the limiting argument. The final revision received targeted checks. A full repeat of the review panel is undocumented.

[Read the paper](exposition.md) · [Known issues and corrections](ISSUES.md) · [Review decisions](REVIEW.md)

## Where the explanation works well

Start at the entropy crossing in Proposition 1. The graph tells you which of two bounds wins in each column of Pascal’s triangle. The lower bound then singles out a column near the crossing. That choice explains why the same exponential rate appears twice.

## Which pipeline produced this copy?

**Before Lean Exposition 1.0.0.** The early proof-specific pipeline recorded GPT-6.2 Sol as writer on 2026-11-28 UTC. It prepared material on the strategy and related work, drafted from the Lean argument and sent the draft through review and revision. The archive identifies this run by its prompt set (SHA-256 `20ca604fcd9f1b5b4a1e6efe30894930f39ca93ef882ecbe301325b1ec0a0d7a`). It does not establish a numbered plugin release.

Manuscript numbers and editorial snapshots identify texts. Where the archive lacks a numbered software release, we give the closest surviving run or revision identifier. [What 1.0.0 checks](../../../SKILL-COMPARISON.md) describes changes since then. We have no rerun demonstrating an improvement on this paper.

[All examples](../../../README.md)
