# Erdős 74 · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős project credits OpenAI’s GPT-6 Astra with the disproof in Lean. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 34 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 7–21, 511–523 | Missing credit for the proof, benchmark, and formal statement. | See decisions |
| D02 | DEFECT | Front matter absent, 15, 499, 511–551 | Missing provenance for the checked artifact and the scope of verification. | See decisions |
| D03 | DEFECT | Front matter absent, 511–555 | Missing disclosure of how the exposition was produced and who takes responsibility for it. | See decisions |
| D04 | DEFECT | 503–515, 553–580 | Missing citation to Bloom's existing human account. | See decisions |
| D05 | DEFECT | 505, 557, 577–578 | The historical summary understates the joint paper's question and drops the joint credit in the later formulation. | See decisions |
| D06 | DEFECT | 220, 416–420, 505, 553–580 | Missing credit to Rödl for the closest linear-budget construction. | See decisions |
| D07 | DEFECT | 220, 557 | Wrong pinpoint for the fixed-length vertex-disjoint odd cycles. | See decisions |
| D08 | DEFECT | 555 | The citation-ledger link has no target in the supplied manuscript bundle. | See decisions |
| D09 | DEFECT | 73, 321–324, 392, 396 | The palette summaries give the wrong scope for the exterior assignment. | See decisions |
| D10 | DEFECT | 5 (correct), Lean 33–39 | The companion Lean docstring describes an induced-only definition. | See decisions |
| I01 | IMPRECISION | 1, 7–21, 473–501, 505–511 | The draft buries the four-colour theorem and omits its position among the repository proofs. | See decisions |
| I02 | IMPRECISION | 15, 202–205, 453–465, 482, 505 | The statement leaves the rate open while the proof specifies a staircase. Two proposed rate claims need independent verification. | See decisions |
| I03 | IMPRECISION | 5, 93–95, 497–501 | The relationship between the exact-size and at-most-size profiles is implicit. | See decisions |
| I04 | IMPRECISION | 15, 21, 449–469, 507 | The roadmap elides the budget hypothesis and obscures strict descent. | See decisions |
| I05 | IMPRECISION | 53, 99–160, 202–226 | The witnesses are introduced before their job is clear. | See decisions |
| I06 | IMPRECISION | 21, 230–234, 299–329, 388–402 | The roadmap hides the retained interior, two optimizers, and reason the distant endpoints can reuse two colours. | See decisions |
| I07 | IMPRECISION | 162–198, 222–224 | The diameter comparison leaves the scope of the cover implicit. | See decisions |
| I08 | IMPRECISION | 108–118, 220, 388 | The shared-edge example illustrates many odd lengths at cost one but leaves the packing-gap claim without a local example. | See decisions |
| I09 | IMPRECISION | 205–226, 396 | The two size tests are real, but the two terms in \(M\) look numerically independent. | See decisions |
| I10 | IMPRECISION | 278–295, 374 | The arm example can be read as a sharpness example for profile domination. | See decisions |
| I11 | IMPRECISION | 303–307, 327–329, 354, 360–374, 386–404 | The text leaves the reason for four clean layers and the role of the radius constraint unclear. | See decisions |
| I12 | IMPRECISION | 358–361, 392–400 | The neighborhood optimizer is used where the cap lemma expects a whole-graph assignment. | See decisions |
| I13 | IMPRECISION | 408–422, 497 | The \(B+2\) comparison is introduced mid-proof and may suggest that \(2B\) is required for detecting positivity. | See decisions |
| I14 | IMPRECISION | 497–501 | Pointwise divergence and the scope of the auxiliary citations need one explicit step. | See decisions |
| I15 | IMPRECISION | 499, 511, 515 | “Archive” blurs attribution for compactness and “extending” can suggest arbitrary finite colourings extend. | See decisions |
| I16 | IMPRECISION | 3–5, 89, 99–118, 220, 416–420, 505–509 | The introduction lacks context for the parameter and what budget sizes were already known. | See decisions |
| S01 | STYLE | 1–27, 503–509 | The title and front matter do little to orient a reader. | See decisions |
| S02 | STYLE | 15–85, 164–171, 220–222, 451–459 | Terms precede definitions and the notation list delays the proof. | See decisions |
| S03 | STYLE | 17–21, 97–499 | Twenty uniformly numbered propositions flatten the hierarchy, and some proof boundaries are hard to find. | See decisions |
| S04 | STYLE | 108–110, 118, 220–222, 232, 285–287, 388–390, 398, 414–420, 451, 467, 497, 509 | Historical analogies and examples repeatedly interrupt proofs. | See decisions |
| S05 | STYLE | 89–95, 114–140, 188–198, 224, 243–247, 264–274, 289, 327, 352, 422–433, 501 | Ambient types, sentinels, and degenerate cases dominate the mathematical narrative. | See decisions |
| S06 | STYLE | 15–25, 89–160, 171–198, 214–226, 241–329, 338–404, 414–433, 449–507 | Repeated previews, recaps, and abstract verbs obscure the decisions in the proof. | See decisions |
| S07 | STYLE | 15, 499–501, 511–555 | Internal pipeline language and repeated paths interrupt the exposition. | See decisions |
| S08 | STYLE | 102, 523–551, 557–569 | Display spacing, private declaration labels, and reference links need copyediting. | See decisions |

## Revision decisions

### Revision log

Version 2 follows ADJUDICATION.md. The IDs below are from CONSOLIDATED.md. The designated release location is [archived source] This revision was prepared locally.

| ID | Change |
|---|---|
| D01 | Scope and credits names OpenAI's GPT-6 Astra, Adamczewski and Bloom's FrontierMath Erdős benchmark, and Google DeepMind's Formal Conjectures. |
| D02 | The concordance records the pinned source and toolchain, the compared declaration and axioms, and the different scopes of Comparator, the reviewer's replay and the exposition checks. It also records this revision's direct check. |
| D03 | The author line and scope identify Louis P. Slothouber as initiator and contact, the mechanical and AI stages, the AI review and the absence of a human check of the exposition. Codex is identified for this revision. Original generation model and tool names are absent from the supplied evidence. |
| D04 | Scope and conclusion direct readers to Bloom's sketch and claim, the GPT exposition of the alternate module and Appendix B.2. They state the deliberate independence condition. |
| D05 | The introduction gives both parts of Problem 3 and uses Erdős's 1990 statement to credit all three authors for the arbitrary-divergence question. |
| D06 | The introduction gives Rödl's linear allowance, the disjoint-union argument and Lovász's independent construction. It also reports Erdős's account of the triple-system result. The growth section compares the linear and staircase scales. The publisher gives abstract access only. |
| D07 | The introduction and references cite the proof of Lemma 2.1, p. 120, for the fixed-length disjoint odd cycles. |
| D08 | Replaced the missing ledger and broad verification claim with FACTCHECK.md, which records the checks and their limits. |
| D09 | The overview, layer diagram and edge checks assign the cap pair through \(\beta\) on layer \(a\), the cap pair through \(\tau\) on \(O\), and the complementary pair through \(\sigma\) strictly above \(a\) outside \(O\). |
| D10 | The concordance states the corrected docstring wording and the introduction proves induced-subgraph equivalence. Declined: changing the Lean docstring in place would edit the read-only checkout outside the three allowed files. |
| I01 | Stated the global four-colour theorem up front. Scoped the README's three-colour report to the alternate modules and gave the odd-cycle optimality argument. The primary file is the one wired to the repository's statement comparison. Declined: contacting the maintainer about the README would be an external action outside the request. |
| I02 | Added the exact recurrence, two threshold calculations, the asymptotic and all-size floor bound, and the consequences for Problem 3, all marked †. The distinct informal estimate is attributed to the benchmark authors. |
| I03 | Stated \(p_G(n)=\max_{0\le m\le n}B_G(m)\) and kept the actual-order inequality in Proposition 20. |
| I04 | The overview starts with least defect, states all three cap conclusions, and works through the samples at \(B=3\). Proposition 18 keeps every sample in the stated threshold interval and uses Proposition 17 uniformly in the induction. |
| I05 | Introduced both size tests before the witness proof. Specified what “fresh” means and why the induced witness survives a new optimum. Proposition 6 uses the component diameter and witness size before comparing with the original profile. |
| I06 | Put a layer diagram and the \(S\cup O\) test before the cap definition. Introduced the two optima and \(T\) before \(O\), and described the retained edges and palettes. |
| I07 | Scoped the root cover to the induced neighbourhood and identified the extra ambient isolates. Declined: an extra geodesic proof would duplicate the retained root-contact proof. |
| I08 | After the main proof, separated the packing gap on \(K_4\), the shared-edge example and the sharpness of the \(2D+1\) candidate count. |
| I09 | Kept the exact definition of \(M\), explained its two tests and proved the numerical simplification. |
| I10 | Kept \(n&lt;a\) and charged each remaining error to an original edge in Proposition 10. The arm example tests the designated bits. A separate example shows failure without error confinement. Declined: strengthening the stated size range would go beyond the proposition being expounded. |
| I11 | Explained how the four clean levels fit within the chosen radius and why \(2B+1\) bands suffice. Identified the checks that only use \(a\le R\). Declined: the proposed narrower band changes the construction. |
| I12 | Explicitly extended the neighbourhood optimum beyond the neighbourhood before applying the cap result. |
| I13 | Kept the two-endpoint detector in its proof and moved the one-endpoint colour bound to the introduction. Declined: the smaller size-\(B\) detector is unnecessary for the primary construction. |
| I14 | Added the padding argument for per-graph divergence and pointed ahead to the high-girth example. The concordance locates each auxiliary Lean result. |
| I15 | Gave one account of simultaneous compatibility using singletons and edges. The concordance credits Mathlib, and the text credits de Bruijn, Erdős and Rado. |
| I16 | Added the vertex-deletion comparison, the uncountable lower bound, and the finite and countably infinite constructions. |
| S01 | Named Erdős #74 in the title, added an author line and abstract, and moved the history before the theorem. |
| S02 | Removed the front-loaded notation table. Defined symbols where used, including the root-contact cutoff, and distinguished \(B\) from \(B_G\). |
| S03 | Grouped the twenty statements around witness, cap and budget arguments. Marked proof boundaries and stated the four-colour guarantee as a theorem. |
| S04 | Cut analogies and historical digressions from proofs. Put the examples after the proof and the necessary historical context in the introduction. |
| S05 | Used induced subgraphs and ordinary distance in the explanation. Kept the ambient encoding where a statement needs it and collected its conventions in the concordance. |
| S06 | Removed repeated previews and recaps. Explained the estimates where they are used. |
| S07 | Removed the import trace and duplicate formal notes. Placed declaration links and verification details in the concordance. |
| S08 | Normalised statement spacing, marked the two private declarations, and used primary or publisher links for the retained references. Added the book title for EHS. |

The reports also proposed publication venues and optional analogies. Declined: the adjudication sets the release venue, and the analogies interrupted the proof. The draft already had Cygan's initial right. The citation was cut with the bounded-search-tree comparison. The shared-edge example now says precisely that removing the shared edge makes the graph bipartite.

### Numbered comments in the reports

The references below map numbered report comments to the changes above. Where a report confirms an existing result, the disposition is to retain it.

| Report | Comment numbers and disposition |
|---|---|
| Adversarial-astra | 1–22 retained the checked statements and proof steps. 23 is recorded under D02. 24–25 inform the palette check and worked examples (D09, I08, I10). 26 maps to I04 and S02, 27 to D09 and I06–I07, 28 to I08 and S04, 29 to I13–I15, 30 to D05 and D07, and 31 to D08, I14–I15 and S08. 32–33 declined: the analogies were cut under S04. |
| Verifier-fable | 1 and 3–4 retained the checked statements, definitions and calculations. 2 and 12 map to D02. 5 informs the examples, and 6 maps to S07–S08. 7–9 map to I02, I10 and I04 respectively. 10–11 map to S02 and S05. 13–14 map to D05 and D07. 15 retains the relevant historical sources. 16 maps to D08 and S04. |
| Referee-astra, specific comments | 1 maps to I03, 2 to I02 and S07, 3 to I08, 4 to I07, 5 to I06 and I10, 6 to I12, 7 to I13, 8 to I04, and 9 to I14. |
| Referee-fable, specific comments | 1–7 map to S01–S03 and S05–S08. 8–12 map to S04–S06 and I05/I08. 13–16 map to I07/I09, D07 and S04. 17–22 map to I06/I10/I11 and S04–S06. 23–26 map to I08/I11/I13 and S04. 27 maps to I04. 28 and 32 declined: the analogies were cut under S04. 29–31 map to I14–I15 and S05. 33–36 map to D02, D08 and S07–S08. The incidental glosses already inside Proposition 11 were retained with its statement for the text identity check. |
| Coldread-sol, ranked fixes | 1 maps to I04/I14, 2 to D09/I06, 3 to I05/I09, and 4 to S02/S04/S07. |
| Coldread-terra, ranked fixes | 1 maps to I04 and S01, with the overview tracing the dependencies in prose. 2 maps to D09 and I06. 3 maps to I05/I09, 4 to I04, and 5 to S02 and S04–S08. |
| Aitext-sol, five changes | 1 maps to I04/S01, 2 to S03/S06, 3 to I05/I09, 4 to S03/S06, and 5 to S04/S07 and D08. |

### Statement identity

The script below extracted Propositions 1–20 and the main disproof theorem, including its universe scope, from the original and saved revision. They matched after whitespace normalisation. The script detected changes to the bound in Proposition 1 and to the strict inequality in the main theorem. It accepted a whitespace-only edit inside Proposition 1. The added four-colour theorem is the combination of the unchanged Propositions 19 and 20.

Run with the paths of the pre-revision and revised manuscripts as the two arguments. Use - as the first argument to read the original from standard input.

### Round 2

Round 2 uses the seven reviews of version 2 in [archived source] The entries above record the first revision. ROUND2.md records suggestions left out of this round.

| Review | Changes |
|---|---|
| Verifier Fable and adversarial Astra | Repaired the threshold symbol and checked the entire file for controls. Identified the three-colour discrepancy at the cited source lines. Limited the Rödl discussion to reachable evidence and removed the unlocated GPT-account reference. Specified that a cap colouring preserves the retained interior, explained the bound on small subgraphs and marked the \(B=3\) example as a sampling illustration. Qualified \(a\ge1\) in the rising-path example and corrected the concordance's exact-size declaration name and description. |
| Referee Fable | Addressed the four blockers for release as a method example. Rewrote the abstract, defined the staircase before the descent, repaired \(\theta_j\) and removed the unlocated reference. Explained why \(\beta\) and \(\sigma\) can be joined along the boundary. Added a concordance row for the four-colourability theorem and brought the scope of Lean verification forward. |
| Referee Astra | Addressed the essential notation repair. Added the primary Lean locations and a named three-colour alternate, connected the historical \(\aleph_0\) formulation to infinite chromatic number, and kept the qualification on the first two logarithms. Standardised British spelling outside the protected statement blocks. |
| Cold-read Sol and Terra | Put Proposition 15's three guarantees into the overview, gave the two uses of the plateau and both size ranges for the profile bound, and explained why a witness must work under reoptimisation. Defined the terms earlier, identified the two bit assignments, and moved the existing example of strict descent next to Proposition 15. |
| AI-text Sol | Consolidated the credits and drafting history, removed the duplicate conclusion and reading list, gave the two assignments stable names and stated what the examples demonstrate. Placed the layer-and-colour table beside the extension formula, after its symbols have been introduced. |

### Round 2 byte identity

The pre-edit exposition and the reviewers' input were identical, with SHA-256 df2a65b81b806e05046bdba3b87d4fdae0a51b0b0c682101e3da21eca8b6d939. From the workspace root, run the following against the reviewed input and the revised file. The comparison uses bytes without normalising whitespace. The script detects both a changed bound and a whitespace-only edit to a proposition. It also scans both complete files for Unicode control and format characters, excluding line feeds.

### Delta 2 corrections

Clarified that the graph may depend on the prescribed divergent budget; attributed the blanket three-colour claim to README line 21 while distinguishing Appendix B.2 from the primary Lean conclusions; and retained the one-step height hypothesis in the cap discussion. Propositions 1–20 and both theorem statements were checked byte-for-byte against the pre-edit exposition.

## Second review and decisions

### Round 2 suggestions left out

The seven reports refer to the reviewed copy of version 2. REVISION-LOG.md records the changes and the byte comparison.

| Source | Suggestion and disposition |
|---|---|
| Verifier Fable, findings 6–7 | The statement blocks retain their original spelling and the explanatory bullets embedded in Proposition 11, as required by byte identity. The dagger identifies supplementary results and examples. The text does not mark each elementary deduction separately. The two-path counterexample beyond the range of Proposition 10 was omitted. The staged example is labelled as an illustration without claiming that the first possible counterexample occurs at stage three. |
| Adversarial Astra, findings 2–3 and 6 | The text does not add a new bound excluding defect three. The Lovász–Gallai estimate is presented as the 1982 paper's report. The paper's short description does not specify the uniformity parameters needed for a stronger standalone formulation. Rödl's accessible abstract supports the negative answer to the three-colour question and the Lovász credit. The stronger assertion about arbitrarily high finite chromatic numbers at each fixed linear allowance, and the countable-union deduction based on it, were dropped. Rödl's abstract |
| Referee Fable, journal recommendations and optional comments | The title and publication format were retained. The round did not add a human author, assign a drafting model or date without a source, compare the alternate proofs in depth, or add a new literature survey. The numbered proofs keep their order, including the universe clause in the main theorem. Proposition 15 is stated in words in the overview, and the body keeps the full quantitative calculation. The appendix links to the compared statement and the verification record. The budget still uses the primary proof's four-layer bands and \(B+1\) samples. The alternative narrow band and shorter sampling rule would change that construction. The conditional logarithm consequence is included, with no claim about the full range of unknown budgets. |
| Referee Astra | The proposed connected triangle–path–cycle example and the extended discussion of shift graphs, stable Kneser graphs and their references were omitted. The existing clique-and-cycle example now appears by Proposition 15 and identifies its empty boundary. The optional \(F=\varnothing\) warm-up was omitted. The scope and credits stay on the first page for the labelled method example. |
| Cold-read Sol and Terra | The layer table is beside the colouring formula after the cap and assignments are defined. The overview gives the construction in prose. A second drawing, a diagram of the proposition dependencies and a standalone translation table were omitted. The paragraph before Proposition 18 gives the translation in words. The other examples stay together. |
| AI-text Sol | The repeated boilerplate and overlapping examples were trimmed. Some local wording suggestions were left out to keep the edit focused. Suggestions that would change a numbered statement, such as rewriting the glosses in Proposition 11 and replacing the root-graph cutoff phrase in Proposition 4, were left out. |

The seven-page GPT exposition was removed because the permitted sources did not provide a locator for it. Bloom's fuller sketch is mentioned via the pinned README. The benchmark paper supplies the stated three-colour theorem and the informal rate estimate. The problem page and the GPT exposition themselves were not consulted. Pinned README, Proof account · *FrontierMath Erdős*, Appendix B.2

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 38 | The supplied record establishes the disclosure and release intent. It does not name the original exposition's generation model or mechanical tools, or give a verified URL for the GPT exposition. The prior proof accounts are credited through the adjudication and README. The exact quantitative statement of Rödl's graph theorem has the corroboration noted above, while the publisher exposed only the abstract. The old citation ledger was unavailable, so the exposition drops the previous claim about its verification. |
