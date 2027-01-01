# Changes to the square-root argument

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## What changed in structure

- New front matter: title naming the bound, an "About this document" notice, abstract, "Scope and credits", an introduction (problem, Theorem 1, Theorem 2, Corollary 3, earlier work, conventions) and a one-page overview built on the two inequalities S_C ≤ r·T and n·T ≤ 3r·S_C.
- Sections 1 to 8 keep Propositions 1 to 8 with their numbers. Proposition 9 is now Theorem 1 and Proposition 10 (the main theorem) is Theorem 2, each stated once, in the Introduction; Sections 9 and 10 are their proofs.
- One running example, a = (1, 8, 2), runs through Sections 1 to 8.
- All counterexamples of version 1 are gathered in Section 11. Section 12 holds the comparisons with halving, unit equations and the larger sieve. Sections 13 to 15 are "Formal verification", "How this text was produced" and "Conclusion".
- The notation table (cut from 60 rows to 29) is Appendix A, the concordance is Appendix B, and the reference list is split into "read by the drafting process" and "added in revision, not consulted".
- Lean names and line numbers appear only in Appendix B. Non-Lean mathematical material is marked with † (convention stated once, in "Conventions"). The facts F1 to F10 are no longer numbered; each is stated where it is used.

## Final pass on version 2

The final pass addressed seven reviews of version 2. The credits now record the earlier three-page exposition, Bloom's statement about his planned exposition, and the separate square-root claim registered by JohnVictor36. The opening note states Louis P. Slothouber's decision to leave the human accounts unread as a condition of the automatic-exposition experiment.

Sections 11.3 and 11.6 correct two claims in the supplemental examples. Without conditional negative definiteness the prefix example attains the sharp bound n ≤ 2^r. A hypothetical common matching gives n·T ≤ 6·S_C and n ≤ 6r, and the revised examples illustrate the distinction. The pass also clarified the overview, the matching, the product/lcm formulas and the scope of formal verification.

A Python script compared the 11 statement blocks against the pre-edit version 2 file as raw bytes. All matched, and 11 one-byte mutations, one per statement, were detected. [ROUND2.md](ROUND2.md) records the review dispositions, source checks and verification details.

## Scope corrections

- Section 12: Added n ≥ 2 to the product and least common multiple discussion, so the row maxima, geometric means and 3r/n are defined.
- Section 15: Restricted the conclusion n ≤ 3r² to sets of at least two distinct positive integers; the singleton {1} has r = 0.
- Compared all 11 numbered proposition, theorem and corollary statement blocks byte for byte against the pre-edit file; all matched.
