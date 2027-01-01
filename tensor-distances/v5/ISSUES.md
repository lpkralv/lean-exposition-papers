# Version 5 · A flatness alternative for tensor prices

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

**Three corrections apply to the [saved paper](paper.md).** They concern the explanations outside the proofs. The paper preserves the original wording so a reader can see what passed the automatic checks.

1. **Outline, lines 68–72.** Reflection needs equal word sizes as well as equal energies within each pair. Require the size and energy of a to agree with those of c, and those of b with those of d. Equal energy alone permits different list lengths.
2. **Example, line 333.** The finite costs are leading bounds. They do not give exact finite logarithmic ranks. The finite calculation must retain the error terms.
3. **Arrays, lines 429 and 438.** Translation invariance is unnecessary. An admissible array can have it, as the parity example illustrates.

## How the paper was made

The automatic pipeline at revision `05557ab` ran on 24 December 2026. It made 47 model calls and passed its internal proof check in round four. The original draft omitted the credits line. The reading copy identifies the source and the role of the exposition project. The run stopped before release review. Astra found no lost proof or changed theorem in the subsequent comparison with the formal source.

## Other issues and later evidence

- [All 15 fidelity observations](ACCURACY.md) include missing witness types, the rank scheme, sharpness, citation support, check scope, root mean square averaging, the passage to prices and the size-zero convention. The first reader lacked the final citation notes. A second read with them found support for the Kondo, Bourgain–Milman–Wolfson, Enflo, Šemrl, Korten and factorial comparisons. That correction applies only to the named claims. Unqualified sharpness and the remaining audit questions have no general clearance.
- Both readers wanted to see how the crossing budget produces the parallelogram law and the midpoint term. Version 6 added the model calculation. Version 5 still compresses it.
- [Run diagnostics](CHECKS.md) include the initial claim flags, proof review and citation warnings. The candidate asks for a worked hard step and widens the claim check. These changes address the missed calculation and reduce the risk of false explanations. There is no test showing that it catches all three errors above. A missing venue or unchecked source still needs bibliographic work.

[Compare the skill checks](../../SKILL-COMPARISON.md)

## Does the 1.0.0 candidate address these issues?

| Issue | Status in the candidate |
| --- | --- |
| Reflection, finite costs and translation invariance | All three errors remain in this copy. The wider claim check targets mistakes in explanations. No specific prevention is established. |
| Skipped midpoint calculation | The writing brief explicitly asks for worked steps. The Version 6 rerun demonstrated this change. |
| Lost detail, unclear conditions and sharpness | Review can flag scope. The specific concerns in the accuracy register have no blanket clearance. |
| Missing source notes | The second read resolved the named comparisons by supplying missing evidence. The candidate can track sources but cannot verify a claim from an absent document. |

## Copy identifier

SHA-256 of the reading copy is `e2b5bb10354e6015691496602fad1b6f93e9a74fa061f1546450115f02b3c1c7`.
