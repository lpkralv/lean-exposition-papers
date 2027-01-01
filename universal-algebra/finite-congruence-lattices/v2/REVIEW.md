# Finite congruence lattices · Review history

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The graph criterion restates a classical closure theorem. An OpenAI model produced the Lean proof released in `openai/math`. Quotations and line numbers refer to the drafts under review.

[Production and open issues](ISSUES.md)

## First review

These 22 entries concern the draft that preceded Version 2. A reader’s objection can be disputed. Use the decisions below to see what the revision changed. Line references and file names in these historical records belong to the review copies. Source links into the working archive, machine paths and executable checks have been removed. First-person comments in the record come from the original AI editors.

| ID | Class | Draft lines | Finding | Initial status |
| --- | --- | --- | --- | --- |
| D01 | DEFECT | 238, 244–255 | The discussion suggests that a further argument could recover \(\rho\) at a strictly larger cut bound. | CONFIRMED |
| D02 | DEFECT | 9–15, 287–291, 314 | The provenance link goes to the repository root, leaving the preprint and replay records unidentified. | CONFIRMED |
| D03 | DEFECT | 31, 45–49, 145–187, 251–255 | Possible proof gap or mismatch with the fixed-size claim, tested while adjudicating the presentation concerns. | NOT CONFIRMED |
| I01 | IMPRECISION | 147–151, 183–187, 242–255 | The Gillibert aside moves from a color inequality in \(L\) to a principal-congruence inequality in \(\operatorname{Con}(B_c)\) without saying when the two agree. | CONFIRMED |
| I02 | IMPRECISION | 84, 123–135, 171–175, 269, 324 | “Mal’cev's elementary-translation theorem” obscures the source's terminology. | CONFIRMED |
| I03 | IMPRECISION | 43–65, 153–159, 177–185, 251–255 | The two closures of the seed relation are explained separately, and their equality first appears in a daggered aside. | CONFIRMED |
| I04 | IMPRECISION | 19–31, 234, 257, 279, 304–310, references 5, 8, 11 | The historical question comes after the concordance, with key distinctions scattered across the draft. | CONFIRMED |
| I05 | IMPRECISION | 111–121, 161–165, 224–232, 257–269, 283, 310 | The closest graph and fixed-carrier antecedents are cited in fragments, leaving the contribution of the formulation unclear. | CONFIRMED |
| I06 | IMPRECISION | 43, 46, 125–141, 153–181 | The overview skips the coordinate-change and leastness steps, and the detailed proof specializes the composite inequality before explaining its global scope. | CONFIRMED |
| I07 | IMPRECISION | 63–65, 214–238, 251–255 | Proposition 5 assumes five conditions, which obscures the exact use of condition 5 in the reverse proof. | CONFIRMED |
| I08 | IMPRECISION | 125–137, 165, 283, 310 | Werner is cited through Snow, and the unary-reduction and algorithmic asides lack the corresponding Freese references. | CONFIRMED |
| I09 | IMPRECISION | 63–65, 113–119, 183–185, 234, 257 | The positive example sits far from the axiom, and the affine example stops just before demonstrating a failed path test. | CONFIRMED |
| I10 | IMPRECISION | 236, 257–269 | The two weaker tests at line 259 are described without examples that show their distinct failures. | CONFIRMED |
| I11 | IMPRECISION | 31, 49, 271–283 | The fixed-size consequences are substantially present, but the decision procedure and the status of searching over sizes remain implicit. | CONFIRMED |
| I12 | IMPRECISION | 3–13, 287–302, 304–314 | Source tracing, axiom inspection and third-party verification lack a clear statement of their respective scope. | CONFIRMED |
| S01 | STYLE | 1–21, 41–49, 304–308 | Credits and tool metadata precede the title and there is no abstract. | CONFIRMED |
| S02 | STYLE | 31–39, 43–88, 94–98, 159, 210, 261 | Terms precede definitions and early scope bookkeeping competes with the theorem. | CONFIRMED |
| S03 | STYLE | 111–121, 135–141, 161–175, 224–236, 257–269, 277–283 | Literature comparisons and variants interrupt the proofs. | CONFIRMED |
| S04 | STYLE | 31, 43–49, 65, 90, 94–109, 131–139, 153–181, 200–210, 222–226, 238–261, 273–275, 308–314 | Repeated previews, paraphrases and abstract verbs obscure individual inferences. | CONFIRMED |
| S05 | STYLE | 98–105, 125–131, 145–153, 191–198, 214–222, 242–251 | Repeated “Statement.” labels and setup paragraphs flatten the propositions. | CONFIRMED |
| S06 | STYLE | 37–39, 161, 200, 224, 230, 265 | The dagger marks some extra-formal passages, which makes it hard to infer formal coverage from the page. | CONFIRMED |
| S07 | STYLE | 9–17, 287–302, 308–314 | Template metadata and terms such as “inter-theorem route links” distract from an accurate declaration concordance. | CONFIRMED |

## Revision decisions

### Version 2 revision log

For the follow-up edits and the disposition of each review finding, see Round 2. The register below describes the first revision into version 2.

The adjudication accepts the proof and calls for a major revision of its presentation. The consolidated register records 21 confirmed findings and one declined defect. The Fable verifier and referee reviews remain pending. The adjudication marks Louis's release approval as inapplicable to this private results repository. Adjudication · Consolidated register

### Findings

| ID | Disposition and location in version 2 |
|---|---|
| D01 | Fixed in Proposition 6. The proof uses $\rho\subseteq R_{J_\rho}\subseteq P_\rho\subseteq\rho$ at the seed join. It drops the suggestion that some larger label could recover $\rho$. |
| D02 | Fixed in the provenance note. It links the pinned preprint, both Lean files and the three individual Comparator records. FACTCHECK gives the record keys and the different replay scopes. |
| D03 | Declined as a mathematical defect. The path-compatibility argument, recovery of every congruence and the same-size claim all hold. Propositions 3 and 6 and the concordance make the steps explicit. |
| I01 | Moved the Gillibert comparison to Related constructions, after Proposition 6. It identifies $R_{c(x,y)}$ with the pair's principal congruence in $B_c$ before translating the inequality in $L$. |
| I02 | Proposition 2 uses Mal'cev's term *principal translation* for a single section and *elementary translation* for finite composites. The heading retains the draft's title. |
| I03 | Notation gives the two leastness properties and both inclusions beside condition 5. Propositions 3 and 6 use the resulting seed-closure identity. |
| I04 | The finite representation problem now precedes the notation and proof. The introduction distinguishes a finite partition embedding, Grätzer–Schmidt's finitary-algebra result, Pálfy–Pudlák's universal theorem and Tůma's infinite-group result. |
| I05 | Related constructions groups selected-edge stable maps, yeast-graph label decrease and common endomorphisms. It explains the roles of all-pair colors, order separation and the finite-seed axiom. See the access limit on the yeast-graph scan in FACTCHECK. |
| I06 | Proposition 3 proves the composite inequality for every pair before transporting a marked edge. It displays the intermediate tuples, treats arity zero, and uses the principal-congruence inclusions to bound $J_S$. |
| I07 | Proposition 5 retains its original hypothesis to match the Lean interface and states that the proof uses conditions 1–4. The paragraph before Proposition 6 poses the extra-congruence question. |
| I08 | Related constructions cites Werner's original work by title and theorem number, with the institutional catalog for bibliographic evidence and Snow's own equivalent formulation. It also cites Freese's Lemma 1. The closure-round aside was cut, so the suggested algorithm reference is unnecessary. The missing Werner full text is flagged in FACTCHECK. |
| I09 | The three-point $M_3$ example follows condition 5 and shows a two-edge path with no direct marked image. The plane example follows the theorem and names the seed, the invariant fibers and an endpoint outside the marked component. |
| I10 | The plane preserves binary joins of cuts and fails a singleton test. The four-point Boolean square passes singleton tests and fails a two-seed test. The next paragraph proves that the two weaker tests together suffice. |
| I11 | Representations at a fixed size enumerates tables, maps and seed sets, explains what failure at $n$ shows and distinguishes a terminating test for one $n$ from the increasing-size search. |
| I12 | The introduction states the Lean theorem's scope. The provenance note gives the replay and axiom report. The concordance maps the prose to declarations, and FACTCHECK identifies the scope of the separate Comparator records. |
| S01 | Title, authorship line and abstract lead. The disclosure and proof provenance follow in one block. |
| S02 | The introduction defines congruence. Notation defines seeds, cuts and the join before the theorem. The nonempty restriction is explicit in condition 5 and in Proposition 6, and Proposition 3 explains the empty join when it uses it. |
| S03 | Both main proofs run through without counterexamples or historical detours. Mal'cev's terminology stays at first use. The positive example sits with the witness definition, and the failure examples and comparisons follow the proof. |
| S04 | The proof has one short roadmap. Repeated principal-cut tests, same-size recaps, seed-bound glosses and the second closing proof overview were cut. |
| S05 | The proposition texts sit directly under their headings. Shared notation precedes the forward direction and conventional proof markers remain. The hypotheses and conclusions are verbatim, including the original scope changes. |
| S06 | Dagger marks were replaced by explicit “(not formalized)” labels in the history, examples, comparisons and fixed-size discussion. The concordance gives the declaration coverage. |
| S07 | A compact provenance note replaces the template metadata. The concordance retains names and locators without the pipeline vocabulary. |

### Adjudication rulings

| Ruling | Where it was applied |
|---|---|
| 1. Open with the problem, history and scope | Abstract and The finite representation problem. The theorem concerns a graph witness for a given lattice. The proof preserves carrier size, and the decision procedure for one size is identified outside the declaration. The scope note also places undecidability and subgroup intervals outside it. |
| 2. Organize around the two seed closures | Notation places $P_S=R_{J_S}$ beside condition 5. Proposition 3 proves full compatibility by coordinate changes and uses the least-cut property. Proposition 6 uses the three inclusions at $J_\rho$. |
| 3. Move Gillibert | Related constructions after Proposition 6, with the principal-congruence identification in $\operatorname{Con}(B_c)$. |
| 4. Use the previous release's provenance format | Authorship line and disclosure follow the A386660 version 2 wording. The note names the internal-model proof, manuscript and release dates, pinned files and preprint, the excluded reading sources, Lean and Mathlib versions, replay and axioms. The private results repository and email are in the closing contact line. |
| 5. Edit for direct prose and mark scope | Repeated summaries and display echoes were cut. Inline math uses single dollar delimiters and displays use double dollar delimiters. Extra-formal examples and claims are marked “(not formalized).” |

### Review cross-references

- Adversarial findings 1–9 are covered by D01, D03, I03, I06, I07 and I11. Finding 10 records finite checks of the original proof. Findings 11–15 informed the worked examples and the decision to cut auxiliary examples. Findings 16–20 correspond to I02, I01, D01 and I06, S06 and S07, and D02, respectively. Findings 21–23 informed the credits that remain. Finding 24 supports I12 and the replay note. Adversarial report

- The referee's main requests correspond to I01, I03–I06, I08, I09, I12 and S01–S07. Specific comments 1–7 correspond to S06, S02, I06, I07, I09, I11 and S07/I12, in that order. Referee report

- Sol's four recommendations correspond to I03, S02/I06/I07, I09/I10, and S03/I11/S07. Terra's five correspond to I03, S02/S04, I06, S03/I09, and S02/I09. Sol cold read · Terra cold read

- The prose audit's metadata and tracing changes are S01/S07. Its roadmap, repeated explanations and proof wording are S02/S04/I06. Its shared setup and statement labels are S05. Its literature detours and closing asides are S03/I05/I11. D01 covers the misleading larger-bound sentence. Prose audit

### Declined or omitted suggestions

- D03 was the only declined defect. The proof and fixed-size claim were retained.

- The Boolean square was chosen over the six-point $M_3$ example for the singleton-versus-multiple-seed distinction. The plane already pairs with the three-point witness to show how two colorings of the same abstract $M_3$ can behave differently.

- The permutation-only, smaller-signature, infinite-arity, iteration and single-tail asides were cut to keep the examples focused. The convexity credit and other literature asides specific to the omitted material were also cut. The expository direction in I07 was taken without sharpening the statement of Proposition 5.

- The archive format follows the adjudication. The referee's alternative seminar format and the suggested inventory of configured models were left out.

- The preprint and Plectis Atlas appear as citation targets only. Locator and access limits are in FACTCHECK.

### Statement check

The theorem, including its same-size paragraph, the five witness conditions and all six proposition statements match both the supplied original and the round-two review copy. The comparison ignores the original draft's statement label and trims block edges. The proposition numbering is identical. Descriptive headings and proof text can change.

Run the script below from this directory. It checks both baselines and then reverses the inequality in Proposition 2 in memory. The negative control must report exactly Proposition 2.

## Second review and decisions

### Round 2 fixes for version 2

29 November 2026. The five Codex reports were the inputs for this fix round. All defects and clear imprecisions were accepted. The subsequent Fable verifier and referee reports and their dispositions appear under Fable round below. Round 2 rulings

### What changed

The abstract and roadmap distinguish the least cut from the relation obtained by following marked paths. Proposition 3 explains how compatibility turns the path relation into an original congruence whose label bounds the seed colors. The reverse construction explains why it uses every admissible map. The three-point example follows the forward proof. The failure examples now show the affine-map calculation and the join of the two atomic equivalences. The fixed-size test follows the examples. The related-work section adds the classical citation and bibliographic details, and the replay metadata sits next to the Lean concordance.

I read the 6,700-word original against the 3,386-word review copy and traced both proofs through the supplied Lean files. The forward proof needs the identity, global composition, path reversal and concatenation, the coordinate changes (including arity zero), and the passage from an original congruence to the bound on the join (including empty seeds). The reverse proof needs finite admissible maps, order separation, all ordered pairs of an arbitrary congruence, a diagonal seed, and all three inclusions at the seed join. Both constructions reuse the carrier. Those steps are explicit in the revised exposition. The edits restore context where readers flagged gaps and leave the optional translation iterations, alternate signatures and additional examples in the original draft.

The statement comparison passed against both baselines, and the negative control detected a reversed inequality in Proposition 2. Read-only Lean replay and fresh finite checks of the examples also passed. Statement check · Evidence and limits

### Adversarial report

The numbering is from the adversarial report.

| Finding | Disposition |
|---|---|
| 1. Abstract and the least relation | Fixed. The abstract describes the two relations and Notation identifies the least cut by varying the bound on the colors. |
| 2. Translation terminology | Fixed. Proposition 2's heading and proof use unary sections. The proof gives Mal'cev's terms for a section and a composite. |
| 3. Least partition and affine computation | Fixed. The plane example defines the least label from the assigned partitions, verifies that they are the cuts and derives the affine maps by substituting zeros. |
| 4. principalColor_reflect locator | Fixed. The concordance and fact-check end at line 100 and their URLs include that line. |
| 5. Theorem and size | Confirmed. Both constructions return the input size. The finite-list convention is explicit. The infinite-signature extension is unnecessary for the stated theorem. |
| 6. Conditions, path closure and cut equality | Confirmed. Notation gives global composition, the two inclusions with their hypotheses, and the empty-seed equality. |
| 7. Proposition 1 | Confirmed. The family intersected includes the universal relation. Membership is equivalent to inclusion of the principal congruence. |
| 8. Proposition 2 | Confirmed. The varying input uses the generating pair and the fixed inputs use reflexivity. |
| 9. Proposition 3 | Confirmed. Compatibility comes before taking the inverse label. Both inclusions and the empty join appear. |
| 10. Proposition 4 | Confirmed. The proof separates the five clauses on an arbitrary set from the carrier requirements for a witness. |
| 11. Proposition 5 | Confirmed. The concordance notes that conditions 1–4 suffice for the proof. Order reflection uses a separating pair. |
| 12. Proposition 6 | Confirmed. Finiteness and a diagonal pair make the seed set eligible, including on a singleton. The displayed chain gives surjectivity. |
| 13. Plane obstruction | Confirmed. Binary joins are preserved, the difference partition is invariant, and the specific top-colored seed fails. The calculation is now in the example. |
| 14. Four-point obstruction and sufficiency | Confirmed. The two-block equivalence join and the argument that binary join preservation plus singleton tests suffices are explicit. |
| 15. Finite calculations | Confirmed by fresh enumeration. All three map and path counts agree. See FACTCHECK. |
| 16. Generation and change of signature | Confirmed. Related constructions gives the principal-cut identification and unary term chain. The reverse construction gives the argument using all cut-preserving maps. |
| 17. Fixed-size search | Confirmed. The fixed-size test terminates and increasing-size search finds a witness if one exists. The criterion supplies no stopping size. |
| 18. Classical results | Confirmed. The introduction keeps both universal quantifiers, the finite enlargement, the scope of the infinite results and the bounded embedding. |
| 19. Historical comparisons | Confirmed. Pudlák's selected-edge construction, the weaker yeast labels, Werner via Snow and Kenney's abstract-lattice perspective are credited. |
| 20. Formal and provenance evidence | Confirmed within the access limits in FACTCHECK. This round replayed the local sources and checked all three Comparator records live. The manuscript and Atlas citations were carried over as references only. |
| Verdict | The report found the proof correct. The changes address exposition and evidence locators. |

### Referee report

The references are to the referee report.

| Finding | Disposition |
|---|---|
| §§1, 3 and 6. Summary, correctness and recommendation | Accepted as confirmation of the proof, examples and same-size claim. This remains a GitHub exposition accompanying the formalization. |
| §2. Classical credit and generation | Added Grätzer's Theorem 10.4 through Gillibert's attribution, the comparison with Definition 5.1 and Lemma 5.14, the short proof that condition 4 gives finite join generation, and Burris and Sankappanavar as background. |
| §4. Motivation, abstract and metadata | Adopted. The roadmap explains the least original congruence and the choice of maps. The cut and path relations appear in the abstract. The disclosure stays near the top and the replay details sit with the concordance. |
| §5.1. Human-check scope and preprint claims | Fixed. The human-check disclosure refers to this exposition. The pinned scope note supplies the attribution of the broader claims. |
| §5.2. Ultrametric terminology | Optional terminology left out. The three clauses and the admissibility inequality give the definitions the proof uses. |
| §5.3. Standing data, composition and coordinate changes | Composition moved to Notation, coordinate changes retained and the heading changed to unary sections. The common notation is introduced once. The hypotheses repeated in the original statements are kept verbatim. |
| §5.4. Plane example | Adopted. The least label is defined before the cuts are identified, and the affine formula follows from preservation of the three forms. |
| §5.5. Boolean example | Adopted. The strict inequality of the two joins is displayed with $01\mid23$ defined. |
| §5.6. Bibliography | Added a selected bibliography with publication details, including Werner's proceedings citation verified through Snow. |

### Sol cold read

The numbered fixes and the earlier observations are from the Sol report.

| Finding | Disposition |
|---|---|
| Abstract used terms too early | The abstract describes the relations in terms of pairs, colors and maps. Notation supplies the names. |
| 1. Roadmap and purpose of the tuple proof | The roadmap names the least original congruence. Proposition 3 announces the reason for proving compatibility, cites path invariance and spells out the bound. The report's ten-step account is covered by Notation and Propositions 1–3 and 6. |
| 2. Purpose of the conditions and all admissible maps | Notation states each group's role and marks the use of condition 5 explicitly. The reverse introduction explains the cut-preservation test and previews the inclusion chain. |
| 3. Three-point calculation | Moved after Proposition 4. The identity gives both marks, the join cut contains the target, and its color rules out a one-step mark. |
| 4. Two distinct failures | Both headings name what holds and what fails. The plane defines least labels and verifies the cuts. The Boolean square identifies the smaller equivalence join. |
| 5. Scope, terms and size | All five clauses can hold on an arbitrary set, and the witness in the theorem needs a finite nonempty carrier. Unary sections are defined when used and the abstract states the same-carrier claim. |
| Fixed-size observation | Retained. The fixed-size test and the lack of a stopping size are explicit. |

### Terra cold read

The numbered fixes and the earlier observations are from the Terra report.

| Finding | Disposition |
|---|---|
| 1. Orientation before definitions | The abstract states the equivalence first and the roadmap precedes Notation. The full theorem stays after Notation so its witness terms are defined. The forward proof establishes the seed inclusion that the reverse proof assumes. |
| 2. Why the inverse label bounds the seeds | Proposition 3 puts compatibility first, then uses surjectivity of $e$ and Proposition 1 to identify the path relation as a cut. It states the bound on every seed, their join and the resulting inclusion in separate sentences. The report's ten-step account matches this argument. |
| 3. Three-point example and diagram | The example follows the proof of Proposition 4, with no forward reference. The text lists all five lattice elements and walks the two-step path, so no diagram was added. |
| 4. Roles of the conditions and inclusions | Notation gives the roles of conditions 1–3, 4 and 5, and distinguishes the general path-to-cut inclusion from the converse for witnesses. |
| 5. Equivalence joins, affine formula and literature | Defined the join of equivalences, derived the affine maps, explained why the equivalence join is contained in $P_S$, and revised the translation terminology. The term-chain paragraph explains the comparison. The fixed-size discussion precedes Related constructions. |
| Size-bound observation | The color bound and the search over sizes are stated separately. |

### Prose audit

The line numbers and order of entries refer to the Sol prose audit.

| Item | Disposition |
|---|---|
| 1, L7. Rhetorical opening | The abstract starts with the equivalence. |
| 2, L7. Abstract closure language | Describes each relation and says when equality holds. |
| 3, L7 and L21. Repeated scope | The abstract states the remaining existence question once. The introduction gives formalization scope. |
| 4, L9. Credit and process wording | The authorship line supplies the initiator credit. The disclosure describes the GitHub-only example directly. |
| 5, L9. Proof account and sources | Attribute the identified account to the project and state the reading condition as citation-only. |
| 6, L11. Verification summary | Name the three records and their distinct scopes beside the concordance. |
| 7, L17–21 and L85. Scope tags in paragraphs | Consolidated in the introduction. |
| 8, L42 and L161–181. Scope tags in headings | Removed the parenthetical tags and kept the common scope sentence. |
| 9, L17. Pálfy–Pudlák restatement | State the equivalence directly while retaining both universal assertions. |
| 10, L19. Generic example pointer | Name the difference partition. |
| 11, L35 and L109. Compressed identity phrasing | State what applying the identity does in Notation and use seed inclusion in Proposition 3. |
| 12, L37. Figurative shorthand | State endpoint membership in the cut. |
| 13, L44. Forward references | Move the example after Proposition 4. |
| 14, L58. Repeated definition and size wording | Retain the complete theorem statement, including this paragraph, verbatim. |
| 15, L60. Roadmap prose | Use separate, concrete paragraphs for the two constructions. |
| 16, L64. Principal intersection prose | Name the universal relation and state what intersections preserve. |
| 17, L68, L79, L89 and L113. Repeated forward hypotheses | Retain them verbatim as part of the proposition statements. |
| 18, L128 and L144. Repeated reverse hypotheses | Retain them verbatim, including the different nonemptiness requirements. |
| 19, L75, L107 and L109. Compressed proof wording | Name the definition, compatibility with basic operations and the use of the original congruence lattice. |
| 20, L87 and L142. Abstract headings | The headings now name the seed cut and the recovery of every unary congruence. |
| 21, L136 and L140. Internal commentary and bridge | Move the hypothesis observation to the concordance and delete the bridge. |
| 22, L153. Seed wording | Use all ordered pairs and give a diagonal pair explicitly. |
| 23, L159. Carrier recap | Move the two references to the theorem. |
| 24, L167 and L169. Failure and sufficiency wording | Name the failures in the headings and state the sufficient conditions directly. |
| 25, L173–179. Purpose of the literature | Give the term-chain link, split the selected-edge comparison into shorter sentences, move the all-map argument earlier, and keep Kenney with an explicit link to Werner's operation. |
| 26, L183. Search wording | State the finiteness and give the exact test at $n$. |
| Overall judgment and five priorities | The disclosure remains prominent, the abstract and roadmap use concrete terms, redundant bridges are gone, and each related-work reference has a role. The freeze on statement bodies takes precedence over deduplicating the hypotheses. |

### Delta review correction

Snow’s Corollary 2.2 requires a finite underlying set. Replaced the sentence in Related constructions with the requested finite-set formulation, checked against Snow, p. 280. A byte comparison confirmed that all other exposition text, including the theorem, propositions and witness conditions, is unchanged.

### Fable round

Both reviewers found the mathematical proof correct. The referee recommended minor revision for the GitHub archive. The revision explains the classical closure theorem up front, credits Kenney's construction from his slides, sets out the scope of the Lean proof, and completes the references. Lemma 1 now states and proves the path closure result in its own section. The fixed-size explanation follows the theorem, and the examples section proves why its two tests together suffice. Rulings · Referee · Verifier · Fact-check

### Verifier findings

| Finding | Disposition |
|---|---|
| 1. Theorem and witness conditions | Confirmed. All five clauses and the theorem match the Lean definitions. The increasing-size search remains a semidecision procedure. |
| 2. Propositions and proof steps | Confirmed. The original six statements are preserved. Lemma 1 gives the least invariant equivalence, the path-to-cut inclusion and the equality for witnesses, including empty seeds. |
| 3. Expository consequences | Confirmed. The replay includes the verifier's auxiliary Lean statements for the fixed-size claim, empty seeds, the principal-color and witness path equalities, and join generation. The cut-preserving map test still tests each pair at its color. The two finite tests now form an equivalence with condition 5, with the join-generation argument in its converse. |
| 4. Three examples | Confirmed. The examples retain the three-point path, the plane's difference partition and the four-point join failure. The Fable enumerations recorded in the report support all three. |
| 5. Concordance and replay | Confirmed. Added the Lemma 1 cross-reference and explained the fixed-size proof term. Lean replayed both files with the same axioms. The cited acceptance records concern the challenge and the scope note limits the formalization to the graph characterization. |
| 6. Kenney and Werner | Added slide-based credit for the complete graph, least-congruence colors, maps, flexibility and unary reconstruction. Attributed the canonical graph reduction to Werner via Kenney. Declined to assign a numbered result in Werner or Kenney's article because their full texts were unavailable. The note identifies the preprint as a proof account of this formulation. |
| 7. Scope of the preprint | Named the preprint's claims and linked the MathVet and Toledo coverage judgments. The note takes no position on the broader claims. |
| 8. Singleton test | Defined it before the first heading that uses it. |
| 9. Fixed size and finiteness | The paragraph after the theorem and the concordance distinguish the existential statement from the carrier-generic proof. The unused [Fintype Lat] assumption is identified and was checked by replaying the verifier's variant. |
| 10. Bounded partition embedding | Changed “showed” to “stated” and distinguished the 1980 paper from the 1976 yeast-graphs paper. |
| 11. Replay commits | Identified fd4aeeb as the review input and 3344da5 as the exposition pin. The Fable reports compared the relevant Lean files byte-for-byte. |
| 12. Source checks | Source locators and access limits are recorded in FACTCHECK. Kept the Mal'cev terminology and the yeast-graphs locators supported by the verifier's page checks. The journal and proceedings full-text limits are marked in References. |

### Referee findings

| Finding | Disposition |
|---|---|
| §1. Summary | Confirmed the same-carrier equivalence, path/cut argument and scope of the examples. |
| §2. Novelty and significance | Added the classical closure statement and the cut/color dictionary in the introduction. Checked DeMeo's Theorem 3.2.1, Snow's Corollary 2.2 and the preprint's §1.2. Credited Werner without a theorem number because the paper was unavailable. |
| §2. Kenney | Added the slide-based comparison, including p. 19 and pp. 53–57, and marked the full-text limit. Declined a direct attribution of the singleton-plus-joins equivalence to Werner because the proceedings paper could not be checked. |
| §2. Preprint context | Named the headline claims and the two coverage judgments. Declined a broader claim about the current status of the published problem because the rulings call for attribution and scope. |
| §2. Audience, literature and missing works | Kept the GitHub note's purpose, completed entries for works cited, and retained the historical distinctions and Freese's unary reduction. Declined the suggested additional Whitman, Jónsson, Quackenbush–Wolk, Berman, Pöschel–Kalužnin and Pálfy references and the seven-element status survey because the rulings call for repairing the bibliography and explaining the criterion. |
| §3. Correctness and computations | Confirmed. The Fable checks support the examples, the forward and reverse proofs, and the singleton-plus-joins equivalence. |
| §3.1–2. Essentials and bibliography | Addressed in the introduction, related-work discussion and reference list. Used DOIs where confirmed and identified the two Pudlák–Tůma papers by year. |
| §3.3. Congruence generation credit | Removed the possessive attribution to Grätzer, retaining his book as a textbook source via Gillibert. The already cited Mal'cev terminology and pinpoint are retained. |
| §3.4–5. Replay and size | Identified the input commit. The fixed-size paragraph and concordance name the two carrier-generic declarations. |
| §3.6–8. Signature, seed test and finiteness | Explained the finite list of unary sections, proved both directions of the two-test criterion and noted the unused Lean assumption. |
| §3.9. Proposition 5 and Proposition 6 hypotheses | Declined changes to the statements. The concordance already notes which four conditions suffice for Proposition 5. Lemma 1 and Proposition 6's proof cover the empty-seed convention and the use of nonemptiness. |
| §4. Orientation and structure | Added the closure test early, numbered the path lemma, linked the failure examples after the condition list, and identified the complete graph with loops and the distance axioms. Declined repeated-hypothesis removal because the statement bytes are protected. Declined diagrams and wholesale restructuring because the targeted changes address the ruling. |
| §4. Abstract, verification, disclosure and prose | The abstract introduces the distance and size-by-size result. Identified the reviewers as Fable, explained the coverage labels, and connected the classical finite-carrier convention to Lean. Preserved the human-check disclosure and authorship line. Replaced “citation-only” with the sources' roles. Declined a general prose rewrite because the revisions are limited to the findings. |
| §5.1–4. Title, initiator, size, strong representation | Kept the title and authorship line. Made the fixed-size claim explicit. Declined a new discussion of strong representability because it falls outside the rulings. |
| §5.5–9. Roadmap, conditions and theorem | Named the maps in the roadmap and marked the theorem's proof. Declined reordering or abbreviating the witness clauses and relabeling the theorem's display because the statement bytes are protected. |
| §5.10–13. Translation terminology and proposition presentation | Kept the statement terminology and displays byte-for-byte. Declined moving the Mal'cev terminology or adding the generated-congruence claim to Proposition 3's statement. The existing proof and Lemma 1 supply that argument. Declined a further rewrite of the minimum-invariant-equivalences paragraph because its following sentences give the justification. |
| §5.14–16. Examples | Named the affine plane and the four-element Boolean lattice in context. Confirmed the Delhommé et al. comparison. |
| §5.17–19. Search, terms and join generation | Switched the search to singleton seeds and binary joins and noted the direct enumeration of unary signatures. Declined the additional computable-bound corollary because the rulings authorize the fixed-size clarification. Clarified the term wording and moved the join-generation argument into the converse proof. |
| §5.20–23. Werner, reviewers, extra locator and contact | Cited the proceedings details with a source-access note and identified the Fable reviewers. Declined to extend the concordance with the optional extra declaration or change the contact information. |
| §6. Recommendation | Revised the GitHub exposition for the four essential findings and kept the publication format. Declined suggestions about future journal or arXiv submission because publication is outside this edit. |

### Fable statement check

The before-copy in [archived source] has the SHA-256 named in the rulings. This script compares the raw bytes of the theorem, including its same-size paragraph, all six proposition headings and statements, and all five numbered witness conditions. Lemma 1 is new under ruling 6. The authorship and the two AI/human verification sentences are also checked. Run from the review directory.

## Source checks and access limits

The following evidence comes from the historical fact check. It records the limits of that pass. The production note also draws on the archived run log.

| Record line | Evidence or limitation |
| --- | --- |
| 7 | The review’s pinned-file comparison is recorded in the adversarial report, finding 24, and the consolidation. For version 2 I independently checked that the local graph file and the project copy are byte-identical. I compared the relevant declarations to the fetched pinned sources. The shell could not resolve the raw GitHub host for a fresh byte comparison against the remote files. |
| 15 | In the Fable round I compiled the project’s Congruence.lean and fable/GraphCriterion.lean as separate modules with Lean v4.34.1, using the existing Mathlib build at d13f23b. The review and project copies of GraphCriterion.lean were byte-identical. Lean again reported exactly propext, Classical.choice and Quot.sound. I also compiled the verifier’s Appendix A, including the same-size equivalence and the variant omitting [Fintype Lat]. The Fable reviewers compared both Lean files and the Comparator challenge byte-for-byte at fd4aeeb and 3344da5. The referee also confirmed the same toolchain and Mathlib pin. The shell could not resolve raw.githubusercontent.com for a fresh remote byte comparison in this pass. Fable verifier, findings 5 and 11 and Appendix A · Fable referee, §3.4 |
| 24 | OpenReferee version — The front page confirms OpenAI, the title and 24 September 2026. The abstract claims undecidability of representability, a negative answer to the finite lattice representation problem, and undecidability of recognizing full subgroup intervals. §1.2 calls the graph method established background and credits Kenney. The broader proofs were outside the check. |
| 35 | Tůma, “Intervals in subgroup lattices of infinite groups” — Publisher abstract, Journal of Algebra 125 (1989), 367–399, DOI 10.1016/0021-8693(89)90171-3. The indexed publisher abstract states the algebraic-lattice result. Direct opening returned HTTP 403, so the check is limited to the publisher’s indexed abstract. |
| 39 | Delhommé, Miyakawa, Pouzet, Rosenberg and Tatsumi, “Semirigid systems of three equivalence relations” — Theorem 3.2 on p. 14 of the author preprint uses one group endomorphism and separate translations. For the additive group of order three this gives the common affine maps. The publisher record confirms the journal citation. The failed path is a deduction in this exposition. |
| 41 | Grätzer, *Universal Algebra* — The edition record gives D. Van Nostrand, 1968. Theorem 10.4 is cited through Gillibert's explicit attribution immediately before Lemma 5.11 and his reference 9. The 1968 theorem text was not independently checked. Gillibert, attribution on pp. 12–13 · Gillibert, reference 9 |
| 47 | TU Darmstadt preprint catalog — The catalogue confirms the title, author and preprint date of 1 November 1973. Snow gives the publication details and identifies the equivalence with Werner’s criterion. The proceedings text was unavailable, so the exposition omits Werner’s theorem number. |
| 50 | Kenney, “Graphical algebras — a new approach to congruence lattices” — The Springer record confirms the abstract, volume 64 (2010), pp. 313–338, DOI and January 2011 online date. The full text was unavailable. |
| 75 | Three-point $M_3$ — Four admissible maps. All $512$ subsets of ordered pairs satisfy $P_S=R_{J_S}$, including the empty subset. The two stated seeds reach $(0,2)$ by a path and give no direct mark on that pair. |
