# Version 6 · Wire prices

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

**The [latest revision](paper.md) passed local checks only.** The formal review remains on hold. It examined an earlier manuscript with SHA-256 `05c88530901043d3a6c1d19217af53f6028cd3edff5f33fbfea83d73c772f6b6`. The copy before the attribution edit begins `ec146d64`. Finding numbers in the [formal register](REVIEW.md) refer to that earlier text.

## How the paper was made

On 25 December 2026 the pipeline at `bb4e496` ran with a wider claim check and instructions to work through the hardest steps. The first two proof checks asked for model calculations. The run took 61 calls and passed its own fifth round. The [run diagnostics](CHECKS.md) and [fidelity report index](ACCURACY.md) describe that stage. Subsequent editorial revisions through `937b719` produced this copy.

## What changed

The outline now works through the crossing and midpoint calculation. The crossing estimate already constrains four points before the ambient space is built. At minus one, reflection alone gives symmetry. The coincidence test uses the evaluation at one and the sign changes in the two off-diagonal blocks. The revision also restores the stronger hypothesis of Proposition 5a and expands the fan and determinant arguments. The latest changes explain why a new leg produces a scalar contraction and why the retractions use the same summands. Two long paragraphs were split. These are edits the next verifier can inspect.

## What remains open

- **Proof and references.** The [formal register](REVIEW.md) records grouped decisions, obligations, coverage limitations, operational corrections and editorial questions. Recheck the moved quadrangle, segment and signed four-point comparisons against the formal declarations. A local check found 133 citation occurrences and validated 66 internal references. The existence of a reference cannot verify the inference.
- **Sources.** Reconcile digests of source editions with extracted text and receipts. Check the bounded passages for Anand, Vrana–Zuiddam, Fill–Machida and Meixner separately. Confirm the full Bourgain–Milman–Wolfson credit, the description attributed to Naor or Mendel, Vrana’s Proposition 3.9 on page 13 and localization in Corollary 1.3 on page 16 of arXiv:2003.14176v1, the spelling of Zetong Zhu and the generated citation note. A checked neighbouring link cannot settle these points.
- **Exposition.** Readers of the first run found a compressed outline, changing notation, a missing block matrix and too little explanation of the payoff. On revision `980e3bc` Astra preferred Version 6 while Fable preferred Version 4 for strategy and tied the connections. Revision `6b0e334` moved the consequence and plan earlier. Astra preferred its strategy and narrowly preferred Version 4 for connections. Fable returned no verdict. Nobody independently ranked the exact text here. Parity remains unresolved.
- **Skill response.** The candidate asks for worked steps, stable notation and source evidence. It also allows an inconclusive preference comparison to stop. Those changes address the writing and review process. They cannot decide the held findings or certify a revised manuscript. A useful future test would ask a reader to derive the joint bound from the two cuts and use it in the midpoint argument.

[Compare the skill checks](../../SKILL-COMPARISON.md)

## Does the 1.0.0 candidate address these issues?

| Issue | Status in the candidate |
| --- | --- |
| Model calculations and notation | The rerun supplied the main calculation. The writing brief addresses notation and examples. Clarity remains a reader judgment. |
| Four-point restriction, reflection and Proposition 5a | Edited in this copy. The earlier formal review provides no clearance for these exact edits. |
| Formal obligations, sources and concordance | The candidate can record and check evidence. No automatic closure applies to any of the held items in the register. |
| Non-converging preferences | The procedure now records a stop when the comparison lacks a decisive test. The ranking remains open. |

## Copy identifier

SHA-256 of the reading copy is `276df01f92374e61ef4a8e764d0b84fa336498d5cb942537d98c5b10cd361c13`.
