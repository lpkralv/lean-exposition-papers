# Which problems does Lean Exposition address?

> **Exposition only.** Credit for the results, proofs and Lean formalizations belongs to the authors and projects cited in each paper. An error in an explanation need not be present in the source. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

This comparison uses the [Lean Exposition 1.0.0 snapshot, c3160ab](https://github.com/lpkralv/lean-exposition/tree/c3160ab88f211a71f275547e837fd05316e53b9e). All examples here predate that snapshot, including the six VP ≠ VNP companions and the retired draft. The numbers 2 and 4 through 7 identify manuscripts. None identifies a plugin release.

A repair in a manuscript tells you what to read today. A change to the software tells you what it will try on a new proof. We did not rerun these manuscripts with 1.0.0. **No specific historical finding should be assumed fixed by the software.** Each register gives the limits of the relevant check. Where a record gives no evidence of a fix, its status is unconfirmed.

| Problem | What 1.0.0 does | What still requires judgment |
| --- | --- | --- |
| An outline skips the decisive calculation or changes notation | The [writing brief](https://github.com/lpkralv/lean-exposition/blob/c3160ab/prompts/tasks/writing-brief.md) asks the writer to work a hard step and keep its notation. This is writing guidance. | A reader must decide whether the calculation explains the proof. |
| An explanation adds a false claim, drops a hypothesis or overstates a bound | The [claim check](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/claimcheck.py) asks readers to test claims against evidence. The [rewrite guard](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/rewrite_guard.py) checks protected material. | The guard can reject a damaged display. It cannot prove that the prose beside it is true. |
| An attribution, citation or source is incomplete | The [citation checks](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/review_citations.py) and [source records](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/citation_sources.py) flag missing support and distinguish retrieved material. | Coverage, historical priority, edition, identity and support for the exact claim still need checking. An access failure can remain a disclosed limitation. |
| A proof reference is stale or a paragraph is too long | [Lean references](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/review_lean_refs.py) and [layout](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/manuscript_layout.py) have explicit checks. | Passing a format check says nothing about the validity of the inference or the quality of the explanation. |
| Readers keep proposing new changes | The [reader procedure](https://github.com/lpkralv/lean-exposition/blob/c3160ab/skills/review/READER-CHECK.md) and [review decisions](https://github.com/lpkralv/lean-exposition/blob/c3160ab/src/engine/review_settling.py) let a stalled comparison stop with a written record. | A paused comparison gives no verdict on equal quality. It cannot clear a mathematical objection. |
| Missing credits, review of a different draft or incomplete independent review | No retrospective fix. | The editor must confirm attribution, the exact text checked and the scope of each review. |

## How to read the records

The registers preserve historical finding numbers where available. Line numbers belong to the draft under review. Several readers can flag the same sentence. A flagged claim can turn out to be right. Counts of findings therefore cannot rank papers by accuracy. The records include the reasons for declining suggestions where a decision survives.

The VP series records distinguish repairs from missing evidence and separate the retired rewrite from the series. The earlier papers have consolidated findings and revision decisions. The automatic tensor runs have additional diagnostic inventories. Those inventories summarize recorded objections, including repeated ones. They omit raw conversations and machine-specific paths. A final pass applies only to its own stage and draft. No issue list can establish the absence of undiscovered errors.

[Return to the papers](README.md)
