# VP ≠ VNP over every field

> **Exposition only.** The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

These six companions explain selected arguments from Claude (Anthropic), [*VP ≠ VNP over every field*, formal-math at db8472ee](https://github.com/anthropics/formal-math/tree/db8472ee0fe3ebea21765160a6e3a04f5eaba4c5/vp-vnp). The subject is algebraic circuit complexity. The Boolean P versus NP problem is separate. The papers leave parts of the source proof to the reader.

**All six were written before Lean Exposition 1.0.0.** The front matter describes the intended series. “Published together” refers to the collection. Each guide identifies the actual manuscript and its review history. The original review files sometimes use different revision numbers from the title pages. No final mathematical clearance for this entire set is claimed.

## Where to begin

Start with [Every field is flat or contracting](field-alternative/README.md). Can tensor prices realize every finite Euclidean distance table? When that fails, the other branch supplies a rank improvement. For a longer account of why the two possibilities cover every field, read [tensor Version 4](../tensor-distances/v4/README.md). The [four-way comparison](../tensor-distances/README.md) uses its own numbering.

## If the field is flat

1. [The flat lower bound](flat-lower/README.md) develops the circuit-to-tensor construction. The particular bound proved here is a side result. This is the November Version 2 in its December series edition.
2. [The rate bound](flat-rate/README.md) uses the geometry of the cut to obtain the estimate needed in the main argument. Both papers assume flatness. The source reports that no example of a flat field was known.

## If the field is contracting

1. [The Poincaré inequality for prices](poincare/README.md) connects local window estimates to a global inequality. Pay attention to the heights in the formal statement and the extension proved in prose.
2. [Thin trees](thin-trees/README.md) explains the decomposition under stated laws. The account does not verify every step that supplies those laws.
3. [From a permanent circuit to a program that contradicts itself](contracting/README.md) brings the circuit compiler and the exclusion of an accelerator into one account. Some connections between the formal results are made in prose.

## A separate, unfinished experiment

The [December rewrite of the flat lower bound](flat-lower-attempt/README.md) also says Version 2. It was a new run. Its check raised 37 findings, including inherited problems and changes to the bibliography. Four edits were reversed. Review stopped on 22 December 2026. The draft is included to show the limits of automatic repair.

[All examples](../README.md) · [Changes in 1.0.0](../SKILL-COMPARISON.md)
