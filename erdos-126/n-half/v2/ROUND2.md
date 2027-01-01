# Final checks of the square-root argument

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## Changes by review

- **Fable referee.** Stated Louis P. Slothouber’s decision to leave the human accounts unread as a deliberate condition of automatic exposition and directed interested readers to the human papers. Restored the benchmark quotation about a paper prepared by human experts. Named the earlier three-page AI exposition, quoted Bloom’s expectation of a simpler proof, and added the separate JohnVictor36 claim in two sentences, with the registration date, written proof, Lean sources, reported bound and priority assertion. Added the date of the Astra attempt and identified the transcription as third-party. Moved review bookkeeping out of the mathematics, linked the revision records, proved the closed forms, connected them to Euclidean distances, and clarified the alternate proof descriptions and numerical slack.
- **Fable verifier.** Corrected §11.6 to derive n·T ≤ 6·S_C and n ≤ 6r from a hypothetical common matching. Added the n = 9 calculation, the asymptotic interval argument and the verifier’s two-vertex counterexample with weights 1 and 0.9. Removed the blanket claim about Lean names, described four Mathlib inputs without implying an exhaustive count, fixed the title and removed the J, D and L collisions. The prose now uses P for centring, Δ for the diagonal correction, and β for the arbitrary real threshold. Removed the unreconciled review tallies from the exposition.
- **Astra referee and adversarial Astra.** Both identified the §11.6 issue and a second one in §11.3. The prefix system attains the sharp exponential bound n ≤ 2^r when conditional negative definiteness is dropped. The text now shows why the signs still give that bound. Retained the arithmetic examples against the smaller constants, specified the title’s domain and the larger sieve’s interval convention, qualified the sign lemma and the cross-prime claims, and removed the failed coefficient-2 proof-script anecdote. Stated the finite Hall hypothesis immediately below Proposition 6. Clarified which arithmetic parameters can depend on the sizes of the integers.
- **Sol and Terra cold reads and Sol prose audit.** Simplified the abstract and identified the two uses of C in the overview. Named the baseline and explained why the two corrections are subtracted. Brought a two-residue example forward, showed the self-negative, same-colour and cross-colour contributions in the running example, and moved the two-copy example ahead of Hall’s theorem. Explained Z and uncovered indices, kept the centroid calculation beside the trace estimate, and moved the detailed product/lcm calculations after the proof. Added descriptive example headings, set the running matrices and selected sums in display math, consolidated the references, and cut repeated previews and disclosure.

## Source checks

- Appendix B of the benchmark paper contains the exact wording about a paper “prepared by human experts”. Appendix B.3 gives the square-root order with an unspecified constant. [Adamczewski and Bloom](https://arxiv.org/html/2609.25050v1#A2)
- The transcribed 3 September note contains Bloom’s statement about his own exposition and his words “convinced the proof can be made simpler”. The catalogue confirms the title and length of the earlier AI exposition. The original problem page and PDF could not be retrieved through the web tool. [Bloom note transcription](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_03_adamczewski) · [Short exposition catalogue](https://erdosproblems.ai/wiki/library/arithmetic_functions/adamczewski_2026_erdos126)
- The separate claim’s transcription records registration on 4 September, a written draft and Lean sources, and the claimant’s assertion of priority. It distinguishes the claim summary from the Lean README’s reported bound |A| ≤ 13r² for |A| > 2. The exposition reports the latter and leaves priority undetermined. [JohnVictor36 transcription](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_04_johnvictor36)
- The pinned README dates the square-root attempt to 2 September and describes the four routes. [Pinned README](https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/README.md)

## Verification

Before editing, a Python script read the original file as bytes and captured each complete blockquote beginning with a numbered Proposition, Theorem or Corollary, including its continuation lines and line endings. It found 11 distinct blocks. The original file SHA-256 was `d28dad036197ac26b06f92b7604674c7b35850ee768328f35cb2684e55d11965`.

After editing, the script extracted the same 11 blocks and compared each directly with its captured bytes. Propositions 1–8, Theorems 1–2 and Corollary 3 all matched. The SHA-256 of the concatenated blocks in label order was `006d28bdeba74188b8fa9394ba01d3dd96ee4dbf050956c64849136ff5b19367` before and after. The script inserted a single space into each statement in memory, one at a time. Each of the 11 negative controls flagged exactly the mutated statement.

A separate Python check recomputed the row products, row least common multiples, prime counts and logarithmic totals for the intervals in §11.6 and the five reported ratios in §12. It reproduced 843.900319 and 775.575303 for n·T and 6·S_C at n = 9 and verified the two-vertex comparison using exact rational arithmetic. Section 13 reports the reviewers’ Lean checks. This pass checked the prose and statement bytes.

## Suggestions left out

Each line records the reason for leaving a suggestion out. Requests that the reviews repeated are grouped on the same line.

- **Fable referee §§2.1, 2.4 and 6; Sol audit L28** — Reading and comparing the human accounts, or describing access failure as the reason they were skipped, would change Louis’s stated method. The short AI PDF was also unavailable through the web tool.
- **Fable referee §2.2** — The abstract omits the rival claim and the credits omit technical comparisons with its outline. The requested two-sentence credit is in the credits section, and the separate proof was left unexamined.
- **Fable referee §2.5** — The wiki is identified as third-party. Its apparent automatic compilation was omitted because the authorship of the individual entries was not established.
- **Fable referee §2.7(2), comment 6; Astra referee §2** — The exact versions of the question in the 1995 Octogon and the two 1997 papers could not be verified from primary text. The exposition cites Appendix B.3 for the formulation it uses.
- **Fable referee §2.7(3), comment 16** — The additional Bhatia, Bhatia–Jain and Berg–Christensen–Ressel references were left out. The existing citations and two derivations cover the precise kernel used here.
- **Fable referee §2.7(4)** — The multiplicative analogue ab + 1 would require a separate comparison beyond the requested revision.
- **Fable referee §2.7(5); Astra referee §2** — The proposed primary dense-set bibliography was left for a literature pass. The existing cited survey supports the brief distinction between the statistics.
- **Fable referee §2.7(6)** — The graph variant would open a separate problem. The exposition deals with every distinct pair.
- **Fable referee §2.7(7)** — General Lean, Mathlib and Comparator bibliography entries were omitted. Section 13 and Appendix B supply the versions, configuration and call sites relevant here.
- **Fable referee §2.7(8)** — The Sra entry retains the cited arXiv version so the checked pinpoint still identifies the intended text.
- **Fable referee §3.2, L948** — The extra qualifications on the S-unit equation were optional. Section 12 already excludes the two anchors and displays the fixed difference.
- **Fable referee §4, scope placement** — The shortened credits remain before the Introduction and after the bound in the abstract, where readers can find the provenance at first use.
- **Fable referee §4, notation** — Complete vocabulary normalisation of colour and sign language would touch the protected statements and is unnecessary for following the proof.
- **Fable referee §4, abstract** — The extremal reformulation in terms of n(k), its prime-number-theorem lower bound and the open little-o variant were left out to keep the opening on the problem it proves.
- **Fable referee comment 9** — The equivalence of the 1934 and 1977 growth guesses was left unstated because those passages use different diagonal conventions.
- **Fable referee comment 13** — Removing positivity from Proposition 2(c) would change a protected statement. The observation about the proof remains in the prose.
- **Fable referee comment 17** — The n ≥ 3 strengthening was left in the proof’s case analysis. The published corollary remains as given.
- **Fable referee comment 20; adversarial Astra finding 25** — The Brady and ST86 pinpoint checks remained incomplete. They are outside the two mathematical repairs and carry no part of the proof.
- **Fable referee comment 31; Astra referee comment 10; Sol audit L1141–1142** — The bibliography now has one ordered list. Citation keys were retained and detailed provenance stays in the linked verification and fact-check records.
- **Fable referee §6; Astra referee §6** — Human review, venue selection, circulation and a journal rewrite are separate from this final pass on the automatic exposition.
- **Fable verifier finding 1** — The explicit n = 240433 example was left out. The verifier’s proposed asymptotic interval argument already covers every fixed linear coefficient.
- **Astra referee §2** — An Eulerian-norm digression was omitted. The Füredi–Gyarmati citation remains a locator for the sharper exponential threshold.
- **Astra referee §4** — The exponential warm-up stays in §1, where the colour separation proposition supplies its proof.
- **Astra referee §4; Terra cold read fix 5** — The remaining stress tests and trace examples stay near the relevant claims or in §11 so the existing cross-references still work.
- **Astra referee §4; Fable referee §4** — The main running-example matrices and selected sums were typeset. A global LaTeX conversion would alter protected statements and extend the revision into unaffected displays.
- **Astra referee comment 3** — The Grünwald–Lázár qualitative theorem and its use of Pólya’s gap theorem were optional historical detail.
- **Astra referee comment 5; adversarial Astra finding 6** — Adding finite V inside Proposition 6 would change protected bytes. The adjacent prose now states the assumption explicitly.
- **Astra referee and adversarial Astra §11.6** — Their weights 2 and 3 give the same control as Fable’s weights 0.9 and 1. The exposition uses the verifier’s numbers.
- **Adversarial Astra finding 1** — The extra log 15 versus log 5 running-example comparison was omitted because the two-vertex example tests the full implication directly.
- **Sol cold read fix 2** — A separate worked example with nonzero diagonal correction was omitted. Section 4 already explains its value and sign.
- **Sol cold read fix 4** — Frullani’s integral remains alongside the log-sum argument. The numbered proof keeps the series method used in Lean.
- **Sol cold read notation notes** — The cut-off K remains defined locally and bounded where the exact identities require it.
- **Terra cold read setup and fix 2** — The residue example uses a small matrix and prose. No separate diagram was needed to show the two residue sides.
- **Terra cold read diagonal-correction note** — The overview now states the subtraction and the signs. The explicit quadratic-form calculation remains in Proposition 4’s proof.
- **Sol audit L1** — The short proposed title would leave out the domain. The adopted title keeps the quantitative bound and domain while moving generation details to the opening note.
- **Sol audit L192–199, L276 and L386–443** — The heuristic and technical cut-off reminders stay where they qualify the argument.
- **Sol audit L333, L337, L548 and L563** — The standalone observations on hypotheses and linear algebra remain where they help check the scope of the numbered statements.
- **Sol audit L367, L472 and L555** — A few repeated labels about summing over primes remain so each worked computation identifies the failure it illustrates.
- **Sol audit L418, L420 and L425** — The residue-case labels remain in the detailed proof, where they separate the sum and difference bookkeeping.
- **Sol audit L571–587** — The existing mass-identity and Gram-representation prose remains in §5. The shared clarity issues were addressed in the overview and the finished conclusion.
- **Sol audit L729 and L734–735** — The local explanation of the factor 3 and the reason for using C remain by the inequalities they justify.
- **Sol audit L829** — The short setup in §10 remains because it identifies the extremal property and the small-n cases before the limit argument.
- **Sol audit L950 and L952** — The comparison of halving, unit equations and the larger sieve retains its original accounting where the wording was raised by the audit alone.
- **Sol audit L1017** — The suggestion to keep both failed compilations was superseded by the referees’ mathematical objection. The explicit {0, 1} example settles the additive change.
- **Sol audit L1114 and L1117** — The untouched Lean concordance retains its notation introduction and wording.
