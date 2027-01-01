# Every field is flat or contracting · review record

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Current status](ISSUES.md) · [Reading guide](README.md)

The excerpts below record AI reviews and editorial decisions. File and line references identify the drafts under review.

[Revision 9 inventory and decisions](HISTORY.md)

## Revision 10 findings

The following findings describe the earlier text, before revisions 11 and 12. The editors revised the mathematical dependencies and notation, the circuit application, disclosures, dates and build record. The spot-check below predates the four final edits.

- G1. The dependence on Theorem C.1 and VP26 Appendices A–B is not stated. (lines 53, 58, 73)

- G2. "Every field" is cited to a page where VP26 works over ℝ, and the bridge is missing. (lines 12, 42, 47)

- G3. The E.5 paragraph uses ℓ, and the polynomial it is about, without defining them. (line 24)

- G4. The front matter does not pass on VP26's own statement that no human has checked its proofs. (lines 1, 10, 304)

- M1. "Midpoint" is used before it is defined. (line 53)

- M2. The product bound is displayed without saying which pairs are the diagonals. (lines 68–71, used at 97)

- M3. "Here H = 16h₀" introduces a symbol that is never used and does not say what H is. (line 269)

- M4. The accelerator definition is abbreviated without saying so, and the K.7 paragraph does not name the field. (line 269)

- M5. The lower bound of Theorem M.3 is referred to four times and never stated. (lines 12, 49, 271, 289)

- M6. "The unit" in the abstract can be read as a unit tensor. (line 12)

- M7. Scope of "the general formula" is unclear. (line 28)

- M8. The date on the title block predates this revision. (lines 8, 327)

- M9. The VP26 reference has no date. (line 304)

- M10. One sentence of the build record is obscure and its evidence is not in the log. (line 331)

- M11. The Mathlib revision can be pinned from the repository itself. (lines 16, 329)

- M12. Lean's `IsPrice` also quantifies over the empty list. (line 32)

## Referee spot-check of the field-alternative paper



**Gap — abstract, p. 1, TeX lines 82–86.** The abstract chooses a price attaining equality in $D(\mu)^2\le\mu D(1)^2$ and then gives its squared distances as the ranks. Equality alone cannot set the scale. Even the zero price attains equality. Multiplying a normalized extremizer by two preserves equality and multiplies every squared distance by four. In v11 the abstract explicitly fixes $m_1=1$. Insert “with $D(1)=1$” immediately after “a price $w_\mu$”. This restores precisely the premise used in VP26, D.2, Steps 2 and 7 (pp. 30–31), and in §§1.2, 5.1 and Proposition 8 here.

**Minor — introduction, p. 1, TeX lines 102–104.** “Both of its hypotheses concern prices” can make Theorem 1 sound conditional on flatness and contraction. They are the two hypotheses *of Definition D.1* and their inclusive disjunction is the *conclusion of Theorem 1*. Write “Theorem 1 asserts that at least one of these two conditions on prices holds.”

**Minor — §1.2, pp. 2–3, final paragraph.** Two consecutive sentences introduce the diagonal cube vertices, and the pullback and rescaling are stated twice across the page turn. Keep the sentence that locates the vertices in the space realizing $w_\mu$. End with “Since $\mu\ge3$ was arbitrary, pullback and rescaling give every finite Euclidean distance array as a price.” This also makes the last quantifier of Step 8 visible.

**Minor — §4.3, p. 7, footnote 11.** “The paper fixes $\mu\ge3$” is ambiguous immediately below this paper’s Proposition 4, which says $\mu\ge2$. Use “VP26 fixes $\mu\ge3$ at the outset of its proof of D.2.” The compactness argument here really does include size two.
