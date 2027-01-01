# Version 4 · Flatness or contraction over an arbitrary field

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Read the paper](paper.md) · [Accuracy findings by round](ACCURACY.md) · [Skill comparison](../../SKILL-COMPARISON.md)

## How the paper was made

On 23 December 2026, Claude Fable 5.2 used the strategy material and the new rewrite prompt by hand to rewrite Version 3. A script compared the propositions and displayed formulas with Version 3 word for word. The check covered those passages. New connecting prose needed its own review.

## What changed and what remains

- Astra identified eleven incorrect explanations in the first pass and six in the second. After revision the third pass identified no further wrong statements. The last three wording edits concerned the finite wire product, the asymptotic qualification and the extent of the downstream audit. The [register](ACCURACY.md) also records omissions and requests for clarification.
- The editor removed 48 redundant daggers from cited sentences and kept three on uncited claims. The editorial decision that the account read well enough did not constitute a technical release review. Version 3 had a separate review of earlier text.
- Readers valued the worked calculation. A later comparison asked for the conditional argument before the determinant discussion, a sentence about local demand weights and Cauchy–Schwarz in the averaging argument, and an explicit second application of exchange with the fixed matrix zero. Those requests remain suggestions for this copy.
- The candidate checks protected formulas and asks for the strategy behind a calculation. Its claim review may catch errors in new prose. None of those checks guarantees the scope of a quantifier, the correct asymptotic qualification or an explanation that works for a particular reader. No complete independent release review of this copy is recorded.

## Does the 1.0.0 candidate address these issues?

| Issue | Status in the candidate |
| --- | --- |
| Incorrect explanations and omissions | The three accuracy passes led to edits. Claim checking can flag similar mistakes. The individual edits have no verified automatic equivalent. |
| Redundant daggers | The candidate checks citation and notation conventions. The editor made the 48 deletions in this copy. |
| Ordering, averaging and exchange | Writing guidance asks for the reason behind each step. All three suggestions still apply to the saved copy. |

## Copy identifier

SHA-256 of the reading copy is `cc1b4a403ca5e3d569c842a890ef2813e4ca6bc7ded01a02e542fe135223758e`.
