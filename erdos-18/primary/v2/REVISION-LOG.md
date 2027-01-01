# Changes to the factorial argument

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The Lean proof is by vinnor. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## Round 2

- Put the quantitative term count and majority-support argument before the worked CRT round. Defined the conditional deficits and the rank score where the reader first needs them.
- Wrote out the relative-entropy subgoal, the weighted gain and its correction, the exact-lift conditions, and the bounded half-scale packing count. Only the final quotient at a given scale recurses.
- Put the dyadic fallback and Lean concordance in appendices. Added an offset example and verified both end conditions for the allowed starts.
- Corrected the historical attributions and source locators. Put the credits directly in the exposition and checked the sibling evidence links. The byline, project credits, verification statement and deliberate reading condition carry through to this draft.
- Checked the CRT example, the binary correction example, and the allowed offsets for every bit through width $k=256$. The Markdown link check resolved all local targets and all exposition reference labels.
- Rechecked the pinned Lean 4.36.0 wrapper from standard input against its existing compiled dependencies. The wrapper and the root both reported `propext`, `Classical.choice` and `Quot.sound`. The published CI run at `92de2ab5d5025fc5bb20edaa04705f958e517d11` separately reports Success. [Pinned wrapper](https://github.com/vinnor/erdos-18/blob/92de2ab5d5025fc5bb20edaa04705f958e517d11/erdos18_lean/Verify.lean#L23-L34) · [CI run](https://github.com/vinnor/erdos-18/actions/runs/45966950025)
