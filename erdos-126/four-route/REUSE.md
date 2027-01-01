# Statements shared by the four proofs

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

Source lines refer to the three linked Version 2 papers. Target lines refer to the statement payload in [paper.md](paper.md). Both ranges are inclusive. Headings and new mathematical prose sit outside the preserved blocks. All 40 payloads retain their source bytes, including the notation and historical attribution in the fifth-root blocks. Part IV restates its results and has its own Lean concordance.

| Input file | Released source | Paper statements |
|---|---|---|
| half/exposition.md | [erdos-126/n-half, v2](../n-half/v2/exposition.md) | H1–H8, theorems 1–2, corollary 3 |
| eighth/exposition.md | [erdos-126/n-eighth, v2](../n-eighth/v2/exposition.md) | E1–E9 |
| fifth/exposition.md | [erdos-126/n-fifth, v2](../n-fifth/v2/exposition.md) | F1–F20 |

## Statement ledger

| Source file | Source heading | Source lines | Target heading | Renames applied | v2 statement lines |
|---|---|---:|---|---|---:|
| half/exposition.md | 1. One colour per prime | 139–143 | H1. One colour per prime | None | 115–119 |
| half/exposition.md | 2. Orbit blocks and the matrices M_p | 234–246 | H2. Mixed orbit blocks | None | 129–141 |
| half/exposition.md | 3. Summing over the primes: sums, differences and R < C | 340–348 | H3. Valuation comparison | None | 151–159 |
| half/exposition.md | 4. The cross matrix is conditionally negative definite | 427–435 | H4. Conditional negativity of opposition | None | 167–175 |
| half/exposition.md | 5. The first inequality: S_C ≤ r·T | 513–515 | H5. Signed mass and the trace | None | 189–191 |
| half/exposition.md | 6. A matching that uses each partner at most twice | 594–596 | H6. Two copies for the matching | None | 202–204 |
| half/exposition.md | 7. Matched entries of a conditionally negative definite matrix | 644–648 | H7. The centroid and the matched sum | None | 219–223 |
| half/exposition.md | 8. The abstract bound n ≤ 3r² | 708–708 | H8. Combining the bounds | None | 237–237 |
| half/exposition.md | The problem and the result (Theorem 1) | 48–52 | H theorem 1 | None | 245–249 |
| half/exposition.md | The problem and the result (Theorem 2) | 54–54 | H theorem 2 | None | 257–257 |
| half/exposition.md | The problem and the result (Corollary 3) | 56–56 | H corollary 3 | None | 263–263 |
| eighth/exposition.md | 4.2 Statement | 115–117 | E1. Oriented unit classes | None | 296–298 |
| eighth/exposition.md | 5.1 Statement | 170–173 | E2. The signed sum and opposition | None | 324–327 |
| eighth/exposition.md | 6. An energy bound independent of the number of points: Proposition 3 | 227–228 | E3. Energy on zero-sum vectors | None | 343–344 |
| eighth/exposition.md | 7. Pruning a laminar family of bounded energy: Proposition 4 | 256–258 | E4. Pruning one family | None | 367–369 |
| eighth/exposition.md | 8. A diameter bound: Proposition 5 | 289–290 | E5. The diameter of the original set | None | 391–392 |
| eighth/exposition.md | 9. Nearly obtuse sign vectors: Proposition 6 | 320–322 | E6. A degree-two packing test for weighted sign vectors | None | 419–421 |
| eighth/exposition.md | 10. Flat sets are small: Proposition 7 | 345–347 | E7. Independent sets after pruning | None | 439–441 |
| eighth/exposition.md | 11. The capacity of $s$ two-coloured families: Proposition 8 | 367–368 | E8. Counting points | None | 454–455 |
| eighth/exposition.md | 12. The polynomial bound and the theorem: Proposition 9 | 410–413 | E9. Erasure and the limit | None | 482–485 |
| fifth/exposition.md | Proposition 1. Positivity from permuting the residue classes | 78–84 | F1. Positivity from permuting the residue classes | None | 508–514 |
| fifth/exposition.md | Proposition 2. Opposite residues have opposite signs | 94–105 | F2. Opposite residues have opposite signs | None | 527–538 |
| fifth/exposition.md | Proposition 3. Signed valuation comparison for units | 111–118 | F3. Signed valuation comparison for units | None | 547–554 |
| fifth/exposition.md | Proposition 4. Signed valuation comparison after removing common powers | 126–140 | F4. Signed valuation comparison after removing common powers | None | 563–577 |
| fifth/exposition.md | Proposition 5. A diagonal bound for a quadratic form | 148–156 | F5. A diagonal bound for a quadratic form | None | 586–594 |
| fifth/exposition.md | Proposition 6. Total gcd-distance bound | 162–170 | F6. Total gcd-distance bound | None | 603–611 |
| fifth/exposition.md | Proposition 7. Choosing a center | 207–213 | F7. Choosing a center | None | 647–653 |
| fifth/exposition.md | Proposition 8. Choosing elements of small total weight | 219–226 | F8. Choosing elements of small total weight | None | 662–669 |
| fifth/exposition.md | Proposition 9. The quotient at the center | 232–237 | F9. The quotient at the center | None | 678–683 |
| fifth/exposition.md | Proposition 10. Primitive height from a row | 245–250 | F10. Primitive height from a row | None | 692–697 |
| fifth/exposition.md | Proposition 11. A value dividing the common bound | 264–272 | F11. A value dividing the common bound | None | 712–720 |
| fifth/exposition.md | Proposition 12. Bounding reduced affine parameters | 278–286 | F12. Bounding reduced affine parameters | None | 729–737 |
| fifth/exposition.md | Proposition 13. Reduced quotients from scaled anchors | 300–308 | F13. Reduced quotients from scaled anchors | None | 753–761 |
| fifth/exposition.md | Proposition 14. Bounding the common scale | 316–323 | F14. Bounding the common scale | None | 772–779 |
| fifth/exposition.md | Proposition 15. Bounding each $x\in A$ | 331–340 | F15. Bounding each $x\in A$ | None | 788–797 |
| fifth/exposition.md | Proposition 16. Applying the bound to $C^\ast$ | 346–353 | F16. Applying the bound to $C^\ast$ | None | 806–813 |
| fifth/exposition.md | Proposition 17. Polynomial cardinality bound for primitive positive sets | 361–364 | F17. Polynomial cardinality bound for primitive positive sets | None | 822–825 |
| fifth/exposition.md | Proposition 18. Polynomial cardinality bound with zero allowed | 376–378 | F18. Polynomial cardinality bound with zero allowed | None | 840–842 |
| fifth/exposition.md | Proposition 19. An eventual bound for each logarithmic coefficient | 387–392 | F19. An eventual bound for each logarithmic coefficient | None | 854–859 |
| fifth/exposition.md | Theorem 20 (Erdős problem 126). | 34–42 | F20. Erdős problem 126 | None | 868–876 |

## Verification output

```text
PASS 40/40 reused statements are byte-identical after listed renames.
PASS 40/40 v2 statement line ranges match the ledger.
PASS negative control rejected a constant change.
PASS negative control rejected a whitespace change.
PASS negative control rejected a stale line range.
```
