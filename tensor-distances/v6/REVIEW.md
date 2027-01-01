# Version 6 · Formal review of the earlier draft

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Latest revision and remaining work](ISSUES.md)

This register concerns the manuscript beginning `05c88530`. The later copy before the attribution edit begins `ec146d64`. Review decisions and draft lines below belong to the first of these. The later local check located changes for review. It could not decide whether they were sufficient.

## Grouped decisions

The formal review grouped related observations. All 237 original observation identifiers appear in these groups. Some groups include additional checks. The lists below overlap, so do not add their counts. An accepted objection calls for work. A rejected objection was declined. An accepted coverage limitation records a gap in the evidence. A held concern awaits a decision.

| Group | Observation IDs | Decision | Concern |
| --- | --- | --- | --- |
| 1 | v1/adversarial-1/F1, v1/journal-1/F1 | accept | Exact bridge bounds are asserted before taking limits. |
| 2 | v1/adversarial-1/F2, v1/journal-1/F2 | accept | The unweighted derivative limits fail in zero directions. |
| 3 | v1/adversarial-1/F3, v1/journal-1/F3 | accept | The near-supremum condition is imposed on the energy instead of its normalized count. |
| 4 | v1/adversarial-1/F4, v1/cold_read-1/F1, v1/cold_read-1/unlisted-prose | accept | The abstract reverses the realization map. |
| 5 | v1/adversarial-1/F5 | accept | Grouping repeated labels preserves a restriction class. |
| 6 | v1/adversarial-1/F6, v1/adversarial-1/unlisted-prose | accept | The second exchange needs additivity on arbitrary transversal blocks. |
| 7 | v1/adversarial-1/F7, v1/adversarial-2/F4, v1/cold_read-2/F1, v1/journal-1/F10, v1/prose-1/F4, v1/senior-1/F6 | accepted-limitation:coverage | The primary cube dichotomy and its §2 pinpoint lack accessible support. |
| 8 | v1/adversarial-1/F8, v1/adversarial-2/F5, v1/cold_read-1/F7, v1/cold_read-2/F3, v1/journal-1/F11, v1/journal-2/F7, v1/prose-1/F2, v1/senior-1/F4 | accepted-limitation:coverage | The Strassen introduction credit exceeds the cited catalogue record. |
| 9 | v1/adversarial-1/F9, v1/adversarial-2/F3, v1/cold_read-1/F8, v1/cold_read-2/F4, v1/journal-1/F12, v1/journal-2/F6, v1/prose-1/F1, v1/senior-1/F5 | accepted-limitation:coverage | Zhou’s cited abstract leaves the identification of P with an unscaled spectral wire table unverified. |
| 10 | v1/adversarial-1/F10, v1/adversarial-2/F2, v1/cold_read-1/F10, v1/cold_read-2/F5, v1/journal-1/F13, v1/journal-2/F3, v1/prose-1/F3, v1/senior-1/F1, v1/senior-1/unlisted-prose | accept | Vrana’s localization is assigned to the wrong argument. |
| 11 | v1/adversarial-1/F11, v1/adversarial-2/F6, v1/cold_read-1/F11, v1/cold_read-2/F6, v1/journal-1/F14, v1/journal-2/F4, v1/prose-1/F6, v1/senior-1/F8 | accept | The bare [7] is detached from Zhou’s bibliography. |
| 12 | v1/adversarial-1/F12, v1/adversarial-2/F8, v1/cold_read-2/F7, v1/journal-1/F17, v1/journal-2/F8, v1/prose-1/F5, v1/senior-1/F7 | accepted-limitation:coverage | The rank-class precedent and Delsarte entry lack usable evidence. |
| 13 | v1/adversarial-1/F13, v1/adversarial-2/F9, v1/cold_read-1/F15, v1/cold_read-2/F8, v1/journal-1/F34, v1/journal-2/F9, v1/prose-1/F8, v1/senior-1/F10 | accepted-limitation:coverage | The Berg–Nikolaev publication date needs reconciliation with the portal. |
| 14 | v1/adversarial-1/F14, v1/cold_read-1/F18 | accept | The Malejki bibliography check resolves to a publisher homepage. |
| 15 | v1/adversarial-1/F15 | accept | Coauthors are parsed as locators and associated with unrelated links. |
| 16 | v1/adversarial-1/F16, v1/adversarial-2/F1, v1/journal-1/F18, v1/journal-1/citation-33, v1/journal-2/F1, v1/journal-2/citation-20, v1/senior-1/F2, v1/adjudicator/missing-check-14 | accepted-limitation:coverage | The D.2 citation lacks verifiable support for the reported use of the alternative. |
| 17 | v1/adversarial-1/F17, v1/adversarial-2/F12, v1/cold_read-2/F9, v1/journal-2/F15, v1/prose-1/F11, v1/senior-1/F3 | accept | The verification disclosure lacks a precise evidence-backed scope. |
| 18 | v1/adversarial-1/F18, v1/adversarial-2/F11, v1/journal-2/F14, v1/journal-2/citation-22 | accept | The claimed independent readings and revision history lack provenance. |
| 19 | v1/adversarial-1/F19, v1/adversarial-2/F14, v1/cold_read-2/F10, v1/journal-1/F37, v1/journal-2/F19, v1/prose-1/F9, v1/senior-1/F15 | accept | All 22 concordance links point outside the frozen source tree. |
| 20 | v1/adversarial-2/F7, v1/journal-1/F16, v1/journal-2/F11, v1/senior-1/F11 | accept | Mendel’s exposition overstates proof and original credit. |
| 21 | v1/adversarial-2/F10 | accept | Coauthors are parsed as locators and associated with unrelated links. |
| 22 | v1/adversarial-2/F13, v1/journal-1/F5, v1/journal-2/F17 | accept | The spectral convention can include nonadditive functionals. |
| 23 | v1/adversarial-2/F15 | concordance-record | The concordance omits proposition conclusions and conflates extension stages. |
| 24 | v1/adversarial-2/unlisted-prose | held | — An unclassified reader finding requires independent adjudication |
| 25 | v1/cold_read-1/F2 | accept | Frames first appear without their geometry or role. |
| 26 | v1/cold_read-1/F3 | accept | The intermediate four-point calculation is implicit. |
| 27 | v1/cold_read-1/F4 | accept | Copositivity needs a first-use gloss. |
| 28 | v1/cold_read-1/F5, v1/adjudicator/missing-check-12 | accept | The verification disclosure lacks a precise evidence-backed scope. |
| 29 | v1/cold_read-1/F6, v1/adjudicator/missing-check-25 | accepted-limitation:coverage | The primary cube dichotomy and its §2 pinpoint lack accessible support. |
| 30 | v1/cold_read-1/F9, v1/journal-1/citation-3 | accept | Direct inspection of Zhou §6.1 is undocumented. |
| 31 | v1/cold_read-1/F12, v1/journal-1/F32 | accept | Coauthors are parsed as locators and associated with unrelated links. |
| 32 | v1/cold_read-1/F13 | accept | Four inline citation keys lack valid evidence records. |
| 33 | v1/cold_read-1/F14 | accepted-limitation:coverage | The rank-class precedent and Delsarte entry lack usable evidence. |
| 34 | v1/cold_read-1/F16 | accepted-limitation:coverage | The BMW journal record was inaccessible. |
| 35 | v1/cold_read-1/F17 | accepted-limitation:coverage | The Bridson–Haefliger DOI check was blocked. |
| 36 | v1/cold_read-1/F19 | accepted-limitation:coverage | The Matoušek title-page check failed. |
| 37 | v1/cold_read-1/F20 | accepted-limitation:coverage | The Strassen journal DOI check was blocked. |
| 38 | v1/cold_read-1/F21, v1/journal-1/F36 | accept | Several edition checks rely on text despite unreconciled digests. |
| 39 | v1/cold_read-2/F2, v1/journal-2/F5, v1/adjudicator/missing-check-23 | accepted-limitation:coverage | The primary cube dichotomy and its §2 pinpoint lack accessible support. |
| 40 | v1/cold_read-2/F11 | accept | The conditional result does not specify what fails or what is attained. |
| 41 | v1/cold_read-2/F12, v1/journal-2/F22, v1/prose-1/F10 | accept | BMW type is unexplained at first use. |
| 42 | v1/cold_read-2/F13 | accept | The growth constant first appears without a definition. |
| 43 | v1/cold_read-2/F14 | accept | The determinant variable and weighted modes are introduced late. |
| 44 | v1/cold_read-2/F15, v1/journal-1/F6 | accept | Transversality precedes its definition. |
| 45 | v1/cold_read-2/F16, v1/senior-1/F14 | accept | The counting scale reuses the contraction factor’s symbol. |
| 46 | v1/cold_read-2/unlisted-prose | held | — Source contradiction requires repair for v1/cold_read-2/unlisted-prose |
| 47 | v1/journal-1/F4 | accept | The example omits the admissible ranks in the rank-mean identity. |
| 48 | v1/journal-1/F7 | accept | The finite spectral extension setup is implicit. |
| 49 | v1/journal-1/F8 | accept | The comparison of the radius with the minimal gauge is implicit. |
| 50 | v1/journal-1/F9 | accept | The smooth fan estimate uses an undefined bound and speed. |
| 51 | v1/journal-1/F15 | accept | The eight-square comparison can identify the indirect credit. |
| 52 | v1/journal-1/F19 | accept | The verification disclosure lacks a precise evidence-backed scope. |
| 53 | v1/journal-1/F20, v1/journal-2/F2 | partly | The underlying theorem and project lack documented source credit. |
| 54 | v1/journal-1/F21, v1/journal-1/citation-5, v1/journal-2/citation-2 | accepted-limitation:coverage | The CN, CAT(0) and Hadamard identification lacks an external check. |
| 55 | v1/journal-1/F22, v1/journal-1/citation-7, v1/journal-2/citation-3 | accept | The uncited uses of Young’s inequality need a consistent convention. |
| 56 | v1/journal-1/F23, v1/journal-1/citation-9, v1/journal-2/F13, v1/journal-2/citation-5 | accept | Repeated Cauchy–Schwarz references have inconsistent dagger coverage. |
| 57 | v1/journal-1/F24, v1/journal-1/citation-10, v1/journal-2/citation-6 | accept | The checking note should explain the uncited use of Zorn’s lemma. |
| 58 | v1/journal-1/F25, v1/journal-1/citation-14, v1/journal-2/citation-8 | accept | The separate classical-family remark obscures its DLMF support. |
| 59 | v1/journal-1/F26, v1/journal-1/citation-17, v1/journal-2/citation-9 | accept | The checking note should explain the uncited block identity. |
| 60 | v1/journal-1/F27, v1/journal-1/citation-18, v1/journal-2/citation-10 | accepted-limitation:coverage | The partition correspondence lacks an external attribution check. |
| 61 | v1/journal-1/F28, v1/journal-1/citation-22, v1/journal-2/citation-13 | accept | The uncited standard length lemmas need a clear checking convention. |
| 62 | v1/journal-1/F29, v1/journal-1/citation-28, v1/journal-2/citation-16 | accepted-limitation:coverage | The Sturm attribution has no source check. |
| 63 | v1/journal-1/F30, v1/journal-1/citation-29, v1/journal-2/citation-17 | accepted-limitation:coverage | The quasilinearization comparison lacks a specific external check. |
| 64 | v1/journal-1/F31, v1/journal-1/citation-32, v1/journal-2/citation-19 | accept | The checking note should cover standard Fourier tools. |
| 65 | v1/journal-1/F33 | accept | Four inline citation keys lack valid evidence records. |
| 66 | v1/journal-1/F35 | accept | The verification record misspells Zhu’s given name. |
| 67 | v1/journal-1/unlisted-prose | partly | The journal recommends retaining the abstract’s result statement unchanged. |
| 68 | v1/journal-1/citation-1 | reject | The Enflo credit in the introduction allegedly lacks coverage. |
| 69 | v1/journal-1/citation-2 | reject | The edge-functional attribution allegedly lacks coverage. |
| 70 | v1/journal-1/citation-4, v1/journal-2/citation-1 | accepted-limitation:coverage | The Bruhat–Tits attribution has no checked source. |
| 71 | v1/journal-1/citation-6 | reject | The outline allegedly makes a new uncited dichotomy claim. |
| 72 | v1/journal-1/citation-8, v1/journal-2/citation-4 | reject | Repeated Cauchy–Schwarz references have inconsistent dagger coverage. |
| 73 | v1/journal-1/citation-11 | reject | The Strassen extension precedent allegedly lacks coverage. |
| 74 | v1/journal-1/citation-12, v1/journal-2/citation-7 | reject | The checking note should explain the uncited use of Zorn’s lemma. |
| 75 | v1/journal-1/citation-13 | reject | The rescaled orthogonality allegedly lacks coverage. |
| 76 | v1/journal-1/citation-15 | reject | The Appendix A attribution allegedly lacks coverage. |
| 77 | v1/journal-1/citation-16 | reject | Zhou’s citation of Khoruzhii allegedly lacks coverage. |
| 78 | v1/journal-1/citation-19, v1/journal-2/citation-11 | reject | The uncited uses of Young’s inequality need a consistent convention. |
| 79 | v1/journal-1/citation-20 | held | — Citation survey finding requires a repair or an evidence-backed dismissal: v1/journal-1/citation-20 |
| 80 | v1/journal-1/citation-21, v1/journal-2/citation-12 | reject | Repeated Cauchy–Schwarz references have inconsistent dagger coverage. |
| 81 | v1/journal-1/citation-23, v1/journal-2/citation-14 | reject | Repeated Cauchy–Schwarz references have inconsistent dagger coverage. |
| 82 | v1/journal-1/citation-24, v1/journal-2/citation-15 | reject | The uncited standard length lemmas need a clear checking convention. |
| 83 | v1/journal-1/citation-25 | reject | The uncited uses of Young’s inequality need a consistent convention. |
| 84 | v1/journal-1/citation-26 | reject | The Fréchet identity allegedly lacks coverage. |
| 85 | v1/journal-1/citation-27 | reject | The flat quadrilateral comparison allegedly lacks coverage. |
| 86 | v1/journal-1/citation-30 | reject | The square obstruction attribution allegedly lacks coverage. |
| 87 | v1/journal-1/citation-31, v1/journal-2/citation-18 | reject | Repeated Cauchy–Schwarz references have inconsistent dagger coverage. |
| 88 | v1/journal-1/citation-34, v1/journal-2/citation-21 | accepted-limitation:coverage | The relative companion link has no recoverable target or receipt. |
| 89 | v1/journal-1/citation-35 | reject | The averaging analogy with Enflo allegedly lacks coverage. |
| 90 | v1/journal-1/citation-36 | reject | The absence of extra host assumptions allegedly requires an external source. |
| 91 | v1/journal-1/citation-37 | reject | The Ptolemy and Busemann characterization allegedly lacks coverage. |
| 92 | v1/journal-2/F10 | accept | Coauthors are parsed as locators and associated with unrelated links. |
| 93 | v1/journal-2/F12 | accepted-limitation:coverage | Specialist comparisons and indirect credits need proportionate sourcing. |
| 94 | v1/journal-2/F16, v1/senior-1/F12 | accept | Formal equality coverage is limited to normalized prices. |
| 95 | v1/journal-2/F18 | accept | Several inline locators use mutable editions or mirrors. |
| 96 | v1/journal-2/F20 | accept | Overloaded local symbols obscure the determinant and fan calculations. |
| 97 | v1/journal-2/F21 | accept | The zero branch is vacuous for the protected wire product. |
| 98 | v1/journal-2/F23 | accept | The specialization needs an explicit block and sign calculation. |
| 99 | v1/journal-2/unlisted-prose | accept | The introduction gives little motivation for the alternative. |
| 100 | v1/prose-1/F7 | accept | Four inline citation keys lack valid evidence records. |
| 101 | v1/prose-1/F12 | partly | The literature opening is generic. |
| 102 | v1/prose-1/F13 | accept | The pronoun introducing cube filling has no clear antecedent. |
| 103 | v1/prose-1/F14, v1/prose-1/unlisted-prose | partly | The Section 4 opening relies on emphasis and a tangled dependency summary. |
| 104 | v1/prose-1/F15 | accept | The transition to paired differences is indirect. |
| 105 | v1/prose-1/F16 | partly | Repeated counterfactual asides interrupt the proofs. |
| 106 | v1/prose-1/F17 | partly | The precedent formula obscures what the comparisons share. |
| 107 | v1/prose-1/F18 | accept | Repeated previews duplicate the dependency table. |
| 108 | v1/prose-1/F19 | partly | The crossing comparison repeats an introductory signpost. |
| 109 | v1/prose-1/F20 | partly | The example repeats the proof’s sharpness observation. |
| 110 | v1/prose-1/F21 | partly | The comparison fails to identify the different hypotheses. |
| 111 | v1/prose-1/F22 | accept | Proposition 3 presupposes an unintroduced choice of ultrafilter. |
| 112 | v1/senior-1/F9 | accept | Four inline citation keys lack valid evidence records. |
| 113 | v1/senior-1/F13 | accept | The cut example’s informal status is unclear. |
| 114 | v1/senior-1/F16 | concordance-record | The concordance omits proposition conclusions and conflates extension stages. |
| 115 | v1/senior-1/F17 | accept | Coauthors are parsed as locators and associated with unrelated links. |
| 116 | v1/adjudicator/missing-check-1 | accept | The cover envelope first appears without its construction. |
| 117 | v1/adjudicator/missing-check-2 | accept | The two localizations need an earlier connection to the extension goal. |
| 118 | v1/adjudicator/missing-check-3 | accept | The kernel design needs a more explicit link to the minor count. |
| 119 | v1/adjudicator/missing-check-4 | accept | The radial shift needs its purpose at the definition. |
| 120 | v1/adjudicator/missing-check-5 | accept | The simultaneous approximation in the chain argument is compressed. |
| 121 | v1/adjudicator/missing-check-6 | accept | The exchange sign flip needs the binary cancellation spelled out. |
| 122 | v1/adjudicator/missing-check-7 | accept | CAT(0) first appears before its geometric meaning. |
| 123 | v1/adjudicator/missing-check-8 | accept | Repeated transitions from citations to “Here” obscure the comparison. |
| 124 | v1/adjudicator/missing-check-9 | owner-wording | The reports suggest different publication venues. |
| 125 | v1/adjudicator/missing-check-10 | owner-wording | The balance between complexity and metric geometry audiences is editorial. |
| 126 | v1/adjudicator/missing-check-11 | accept | The early dagger explanation can obscure formal coverage of the underlying step. |
| 127 | v1/adjudicator/missing-check-13 | accept | The closing verification disclosure omits the results and scope of citation checking. |
| 128 | v1/adjudicator/missing-check-15 | accept | The account of initial draft generation lacks production evidence. |
| 129 | v1/adjudicator/missing-check-16 | concordance-record | The concordance omits proposition conclusions and conflates extension stages. |
| 130 | v1/adjudicator/missing-check-17 | held | — Duplicate group must identify its representative finding |
| 131 | v1/adjudicator/missing-check-18 | concordance-record | The concordance heading does not identify this frozen draft. |
| 132 | v1/adjudicator/missing-check-19 | accept | The Anand evidence points to obsolete manuscript coordinates. |
| 133 | v1/adjudicator/missing-check-20 | accept | The fan assigns two meanings to radial denominator. |
| 134 | v1/adjudicator/missing-check-21 | accept | The bridge variables reuse the dimension and rank symbols. |
| 135 | v1/adjudicator/missing-check-22 | accept | Coauthors are parsed as locators and associated with unrelated links. |
| 136 | v1/adjudicator/missing-check-24 | accept | Coauthors are parsed as locators and associated with unrelated links. |

## Review obligations (119)

| Reference | Recorded scope or correction |
| --- | --- |
| v1/adversarial-1/F1 | accepted mathematical finding. Manuscript: Applying both restrictions to the selected coefficient gives Lean (Paper.prop_crossing_term): Real.log (Fintype.card J) + Discrepancy: Finite selection costs log J and the normalized rates incur approximation errors. In the example the leading coefficient clears the selection threshold despite having cut rank one against crossing rank four. |
| v1/adversarial-1/F2 | accepted mathematical finding. Manuscript: the first difference tends to the directional derivative of \(N\) at \(c\) along \(a_0+b_0=c\), namely \(N(c)\) Lean (Paper.lem_means_display): N p * meansDiff N a b p + N q * meansDiff N a (-b) q ≤ Discrepancy: For b₀=−a₀≠0 the first difference is constantly −2N(a₀), although N(c)=0. The analogous problem occurs for e=0. The formal comparison retains both multipliers. |
| v1/adversarial-1/F3 | accepted mathematical finding. Manuscript: Choose \(E_0\) within \(\varepsilon/2\) of the supremum Lean (Paper.lem_count): set S : Set ℝ := {z &#124; ∃ E : ℕ, 1 ≤ E ∧ z = lp E / Real.sqrt E} with hS Discrepancy: An integer cannot generally approximate κ arbitrarily closely. The supremum ranges over normalized logarithmic counts. |
| v1/adversarial-1/F4 | accepted mathematical finding. Manuscript: is pulled back by a distance-preserving map from a complete space of that kind whose own metric is a price Lean (Paper.prop_space): ∃ (X : Type) (_ : MetricSpace X) (_ : Cat.CN X) (f : V → X), Discrepancy: The pullback to the labels requires a map from the labels into the complete host. The cold reader correctly identifies the reversed domain as a mathematical error. |
| v1/adversarial-1/F5 | Specify equivalence under mutual restriction at first use. |
| v1/adversarial-1/F6 | requires repair. The quadrangle defect already vanished. The mixed term must vanish for arbitrary disjoint blocks to justify the exchange hypothesis with W=0. Edit: Use “mixed term” consistently and explicitly sum vanishing singleton mixed terms over two disjoint blocks before the second exchange. |
| v1/adversarial-1/F10 | requires repair. The recorded PDF inspection places extension in Proposition 3.9, used for Theorem 1.2, and localization in the proof of Corollary 1.3. The linked abstract supplies neither detail. Edit: Bind to https://arxiv.org/pdf/2003.14176v1 and separately cite Proposition 3.9 on p. 13 and localization for Corollary 1.3 on p. 16. Recheck both. |
| v1/adversarial-1/F11 | requires repair. The manuscript bibliography is unnumbered. Zhou’s §1.6 and bibliography identify the intended reference. Edit: Name the work as Zhou’s reference [7] and bind the indirect attribution to §1.6. |
| v1/adversarial-1/F14 | requires repair. The retrieved homepage contains no article metadata. The Matoušek title check also fails despite support for the inline proposition. Edit: Bind Malejki to the repository article and check the DOI there. Check Matoušek’s title page separately from PDF p. 8. |
| v1/adversarial-1/F15 | requires repair. Eight author fragments generated invalid qualifiers. The Milman and Wolfson fragment here points to Lafont and Prassidis. Four other keys failed evidence validation. Edit: Parse entire author labels, bind their own URLs and rerun the four key checks with bounded excerpts. Regenerate the citation note. |
| v1/adversarial-1/F17 | requires repair. The receipts substantiate the root and standard axioms. The prose lacks the citation accounting and overstates equality-case coverage. Edit: Generate Sources and checking from the receipts and ledger. Give the toolchain, outcome, axioms, normalized equality scope and exclusions. Refer to the concordance for formal identifiers and back to the early dagger key. |
| v1/adversarial-1/F18 | requires repair. The supplied reports do not establish the sequence or independence of the claimed revision process. Edit: Remove the statement unless production evidence establishes versions, sequence, scope and responsibility. |
| v1/adversarial-1/F19 | requires repair. The declaration names and theorem lines resolve locally. The distributed link targets do not. Edit: Retarget the concordance links to evidence/source/Paper/ and rerun internal checking. Bind the heading to the manuscript digest. |
| v1/adversarial-2/F7 | requires repair. The saturation conclusion is accurate, but the technical proof of Lemma 5 is omitted and Theorem 3 credits Bourgain, Milman and Wolfson. Edit: Say that Mendel presents the Bourgain–Milman–Wolfson dichotomy and states the saturation implication for the cube inequality. |
| v1/adversarial-2/F10 | requires repair. The fragment Ren and Liu is associated with Majdoddin’s URL. Four separately existing key rows failed validation. Row 23 also misspells Zhu. Edit: Repair author parsing, validate the four key records against bounded excerpts and correct the recorded spelling to Zetong. |
| v1/adversarial-2/F13 | Add one clause distinguishing direct-sum additivity from the cover convention, illustrated by powers with 0&lt;t&lt;1. |
| v1/adversarial-2/unlisted-prose | requires repair. An unclassified reader finding requires independent adjudication Edit: |
| v1/cold_read-1/F2 | Gloss frames as quadrangles generated by increments with independent row spaces and independent column spaces. Foreground the vanishing-defect argument in Section 5. |
| v1/cold_read-1/F3 | For t=τ/(1+τ) display 0≤d(aₜ,bₜ)²≤(1−t)²d(p,p′)²+t²d(r,r′)²−t(1−t)Φ before dividing. Preserve the limiting cases and ∎. |
| v1/cold_read-1/F4 | Gloss copositive as having nonnegative quadratic form on every entrywise nonnegative vector. |
| v1/cold_read-1/F5 | requires repair. The build and axiom receipts substantiate the core assertion despite broken distributed concordance links. Edit: Put the reproducible scope in the closing generated note, refer back to the early key, and repair the concordance links separately. |
| v1/cold_read-1/F9 | requires repair. Both existing checks quote the announcement in §1.6. It supports the attribution but does not document inspection of the later statement. Edit: Check the statement in §6.1 for simultaneous bounds and field scope, or explicitly report the announcement through §1.6. |
| v1/cold_read-1/F12 | requires repair. Row 10 retains the correct URL but loses the authorship structure. Other fragments even bind to unrelated sources. Edit: Regenerate all eight occurrences using complete author lists. |
| v1/cold_read-1/F13 | Repeat each key check with bounded evidence from the corresponding edition. Preserve supported mathematical wording. |
| v1/cold_read-1/F21 | Reconcile the digests against original bytes or disclose text-only edition verification in the generated note. |
| v1/cold_read-2/F11 | Restate the result as failure of any uniform improvement giving a price with M₁=1 and Mμ=μ at each matrix size μ≥2. Keep other introductory glosses outside the abstract. |
| v1/cold_read-2/F12 | Gloss Bourgain–Milman–Wolfson type as the exponent in the randomized cube inequality and cite Naor. |
| v1/cold_read-2/F13 | Introduce κ as the constant in log C(E)∼κ√E before giving the alphabet rates. |
| v1/cold_read-2/F14 | Gloss modes as indices i carrying weight X^{2i+1} in a formal variable X. |
| v1/cold_read-2/F15 | Gloss a transversal triple as one whose row spaces and whose column spaces each form a direct sum. |
| v1/cold_read-2/F16 | Use s_en consistently for the normalization scale throughout the crossing argument. |
| v1/cold_read-2/unlisted-prose | requires repair. Source contradiction requires repair for v1/cold_read-2/unlisted-prose Edit: |
| v1/journal-1/F4 | accepted mathematical finding. Manuscript: The table with \(d^2=\operatorname{rank}\) has \(M_r=r\) Lean (Paper.thm_alt_ranks): theorem thm_alt_ranks (hx : Extremal K w) {r : ℕ} (hr : r ≤ μ) : meanSq w r = r := by Discrepancy: At μ=2 and r=3 the manuscript’s definition gives M₃=0. The formal equality explicitly restricts r≤μ. |
| v1/journal-1/F7 | Fix finite Y and Q, F on Y and the weighted retractions Y⊔Q→Y before constructing the envelope. Return to arbitrary sets at the limiting step. |
| v1/journal-1/F8 | Before invoking minimality, note that P(T)+δ is admissible with prefactor one for every δ&gt;0 and take δ down to zero. |
| v1/journal-1/F9 | Define B=d(z,m), C=D+B and g as distance to z along the D-Lipschitz base before deriving the bound. |
| v1/journal-1/F15 | Give the credit through Majdoddin and preserve the distinction from a simultaneous two-cut estimate. |
| v1/journal-1/F19 | requires repair. The root audit supports the disjunction and its formal dependencies. It does not certify the prose, examples or applications. Edit: Generate the formal and citation disclosures in Sources and checking. Preserve the early key, its return reference and the local downstream exclusion. |
| v1/journal-1/F20 | Verify the source text, contributors and project edition for a bibliographic and provenance note. Omit unsupported production history. |
| v1/journal-1/F22 | requires repair. The invocation is marked and the proof supplies the square completion. Subsequent references describe the proved bound and its parameter. Edit: Retain daggers at invocations and explain the treatment of elementary tools and internal references in Sources and checking. |
| v1/journal-1/F23 | requires repair. The invocation at 148 lacks the mark carried by the other four. The RMS argument is independently established. Edit: Add the dagger at 148 and distinguish attribution scope from mathematical proof coverage in the early key and closing note. |
| v1/journal-1/F24 | Include standard foundational tools in the checking convention and normalize the apostrophes. |
| v1/journal-1/F25 | requires repair. The adjacent sources identify the Meixner family and normalization. The standalone historical adjective has no independent check. Edit: Fold the family identification into the cited Meixner sentence and remove the redundant standalone assertion. |
| v1/journal-1/F26 | Include elementary linear algebra in the closing account of uncited tools and retain the dagger. |
| v1/journal-1/F28 | Include Minkowski and the subadditive limit lemma among standard tools in the closing note. |
| v1/journal-1/F31 | Include Fourier expansion and Parseval among the standard uncited tools. |
| v1/journal-1/F33 | Rerun the four key validations with bounded passages and reconcile their statuses before regenerating the note. |
| v1/journal-1/F35 | requires repair. The title page supports Zetong. Zhetong appears in the checker’s description. Edit: Retain Zetong in the manuscript and correct the checker record for line 15. |
| v1/journal-1/unlisted-prose | Retain the structure and correct only the abstract’s result statements, including the direction Y→X. |
| v1/journal-1/citation-8 | requires repair. This particular invocation is marked and uses the elementary two-coordinate estimate. Edit: Retain this mark. Repair the missing dagger at 148. |
| v1/journal-1/citation-19 | requires repair. The marked inequality is established immediately in the text. Edit: Keep the proof and dagger. No separate verifier occurrence is needed. |
| v1/journal-1/citation-20 | requires repair. Citation survey finding requires a repair or an evidence-backed dismissal: v1/journal-1/citation-20 Edit: |
| v1/journal-1/citation-21 | requires repair. The RMS application is already marked and independently justified. Edit: Keep this invocation unchanged and repair 148. |
| v1/journal-1/citation-23 | requires repair. The mixed-product estimate is marked and has formal support. Edit: Retain the marked invocation. |
| v1/journal-1/citation-25 | requires repair. The phrase names the parameter in a previously proved estimate. Edit: Keep the internal reference without a separate external check. |
| v1/journal-1/citation-31 | requires repair. This marked elementary path bound incurs a factor r from squaring a sum and another r from the step-square sum. Edit: Keep this dagger and correct 148 separately. |
| v1/journal-2/F10 | requires repair. The Ren and Liu fragment at 332 points to Majdoddin. The four key validation failures are separate evidence defects. Edit: Regenerate author bindings and validate the four keys using bounded source passages. |
| v1/journal-2/F16 | Keep Proposition 5a general. Attach a footnote describing the normalized checked case used by Proposition 5c and repeat that limit in Sources and checking. |
| v1/journal-2/F18 | Pin versioned URLs where possible and preserve page fragments. Keep usable scans or identify review records explicitly. Recheck changed links. |
| v1/journal-2/F20 | Extend the notation table with scoped meanings for m, C and U while preserving locally consistent formulas. |
| v1/journal-2/F21 | State positivity when introducing C₀, make this localization unconditional and drop the unused zero branch. |
| v1/journal-2/F23 | Display the swapped block matrix [[U(1),L_AD(1)],[0,−U_swap(1)ᵀ]] and its coincidence diagonals. For j=j₁+j₂ explain that (−1)^{j²+j}=1. Retain ∎. |
| v1/journal-2/unlisted-prose | requires repair. The journal assessment identifies the late, externally dependent application as a motivation problem. The realizability question and contraction test supply a self-contained purpose. Edit: Explain before the literature comparison what a uniform bound would constrain and how its failure supplies Euclidean realizations. Keep the application independent of that motivation. |
| v1/prose-1/F7 | Revalidate the existing keys against bounded passages from the matching editions. |
| v1/prose-1/F12 | Open directly with the cube comparison without claiming three imported results. |
| v1/prose-1/F13 | Name the proof as the subject of the cube-filling sentence. |
| v1/prose-1/F14 | Lead with coupled placements and the parallelogram law. State that Part II uses the host, pseudometric laws and closure under pullback, scaling and limits. |
| v1/prose-1/F15 | Combine the closing sentences and link possible nondifferentiability to pairing neighboring differences. |
| v1/prose-1/F16 | Move the comparisons at 513, 546 and 608 to Remarks. State the first-order contribution, buffer and signed telescope directly at 610–621. Preserve ∎. |
| v1/prose-1/F17 | Specify the shared diagonal comparison at 684 and 872. Describe rank classes at 848 only after verification. Avoid the ambiguous directional description. |
| v1/prose-1/F18 | Compress the three previews, preserving unconditional scope and placing any retained first use of Zorn with its dagger. |
| v1/prose-1/F19 | Condense around the reciprocal-kernel comparison while retaining corrected attributions and Appendix A. |
| v1/prose-1/F20 | Refer to the endpoint equality in the proof and explain the effect of losing a fixed multiple of θD². |
| v1/prose-1/F21 | Name geodesicity with the quadrilateral inequality and Ptolemy with Busemann convexity. Explain which structure the price construction derives. |
| v1/prose-1/F22 | Fix a free ultrafilter on the positive integers in the statement of Proposition 3 before defining the means. Use it throughout the fan argument. |
| v1/senior-1/F9 | Rerun the four key checks using bounded evidence from the paired source editions. Preserve the supported wording. |
| v1/senior-1/F13 | Open with “As an illustration” and leave the scope explanation to the early convention and closing note. |
| v1/senior-1/F17 | requires repair. Eight coauthor fragments are treated as qualifiers, several against unrelated URLs. The Anand coordinate and Zhu spelling are separate record defects. Edit: Regenerate author bindings, correct row 30 to manuscript 226–229 and spell Zetong consistently in row 23. |
| v1/adjudicator/missing-check-1 | requires repair. Cold_read-2 identifies this first-use issue outside its numbered findings. Edit: Gloss the envelope as the infimum of total costs over finite covers. |
| v1/adjudicator/missing-check-2 | requires repair. The outline identifies the two roles, but the reason to preserve one product is distant from recovery of the individual distances. Edit: Recall at the first localization that all old logarithmic losses are nonnegative and sum to zero when the product is preserved. Keep the second tied to multiplicativity. |
| v1/adjudicator/missing-check-3 | requires repair. The reader’s reference to 276 is misplaced. The relevant balanced-minor expansion occurs at 398–400. Edit: Connect the shared weighted mode space to the two mode sets forming one balanced state in every surviving minor. |
| v1/adjudicator/missing-check-4 | requires repair. The report’s line 425 contains a determinant. The actual fan shift keeps (1,−1) at a common level, while the offset n absorbs a fixed AS shift. Edit: Explain at the radial-index definition how the fixed-level direction and lower buffer determine the shift. |
| v1/adjudicator/missing-check-5 | requires repair. Cold_read-2 supplied the finite directedness argument independently. A single chain member must approximate every term of a finite cover. Edit: Explain choosing an approximant per piece, taking the least of the finitely many chain members, and sending the error to zero. |
| v1/adjudicator/missing-check-6 | requires repair. The substitution interchanges the left terms because y+y=0. The right side is independent of x, while the function values are real. Edit: Insert (x+y)+y=x before concluding that the difference equals its negative over the reals. |
| v1/adjudicator/missing-check-7 | requires repair. Journal-2 comment 22 includes this first-use objection alongside the BMW and frame glosses. The abbreviated numbered finding omits it. Edit: Gloss CAT(0) as nonpositive curvature in the triangle-comparison sense and keep completeness separate. |
| v1/adjudicator/missing-check-8 | requires repair. The prose assessment identifies this recurring construction beyond its numbered precedent examples. The stable-norm comparison specifically turns on how shift invariance arises. Edit: Lead with the operative difference at these transitions. At 505 name averaging as the source of shift invariance and retain indirect Burago credit. |
| v1/adjudicator/missing-check-11 | requires repair. The phrase “also outside that check” can be read as excluding the mathematics using the named tool. The early explanation is needed even after the closing note is regenerated. Edit: Retain the early key and clarify that the mark concerns uncited attribution. Preserve the return reference in Sources and checking. |
| v1/adjudicator/missing-check-13 | requires repair. The section says “The audit covers the theorem stated here.” The build and axiom receipts support the formal root audit. The section supplies no generated citation report. The senior and journal assessments correctly identify this omission. The prose report’s count of 36 unverifiable occurrences and suggestion that the build lacks evidence are contradicted by the frozen records. Edit: Regenerate citation verification after repairs and insert its disclosure in Sources and checking, distinguishing source access limitations, failed checks and missing coverage. Keep the evidence-backed formal disclosure separate, delimit the normalized equality case, retain the early dagger explanation and the closing reference to Notation, and keep formal source names and locations in the concordance. |
| v1/adjudicator/missing-check-15 | requires repair. The supplied reports identify the frozen manuscript. The build records cannot establish how its initial draft was generated. Edit: Verify initial drafting provenance independently or remove the sentence. Keep documented bibliographic credit separate. |
| v1/adjudicator/missing-check-17 | Line 775: d(z,v)^2\le (1-s)d(z,x)^2+s\,d(z,y)^2-s(1-s)d(x,y)^2. Repair: Add both rows to the concordance with the segment and quadrangle passages as targets. |
| v1/adjudicator/missing-check-19 | requires repair. The dyadic comparison occurs at 226–229. Lines 79–82 belong to the notation table. Edit: Regenerate the evidence using 226–229 as the manuscript proof coordinates. Preserve the attribution. |
| v1/adjudicator/missing-check-20 | requires repair. The small example has denominator eight when n=T=2. The grid has n²T radial intervals, while T sets θ=1/T. Edit: Fix the integer T≥2 at the start of the proof and reserve radial denominator for n²T. |
| v1/adjudicator/missing-check-21 | requires repair. The letters k and r have unrelated meanings in the setting and the crossing proof beyond the separate normalization conflict. Edit: Use consistent routing subscripts for the bridge symbols in the outline, Proposition 2 and its proof. |
| v1/adjudicator/missing-check-22 | requires repair. The qualifier is bound to Mendel’s PDF while the author list belongs to the BMW §2 link. Edit: Bind the complete primary author list separately from the adjacent survey. |
| v1/adjudicator/missing-check-24 | requires repair. The primary author fragment points to the adjacent Naor survey. Edit: Rebind the complete primary author list separately from Naor’s survey. |
| v1/citation/340964d1bc5cd53aedffa51f3f53626cd1da1305d231d511b340740cc3ab53e7 | Unparsed citation qualifier: Milman and Wolfson |
| v1/citation/98b015f7500bbb5fb840c7ad8626bc5fde3d7aa445be297b6073d109bd7104a8 | Unparsed citation qualifier: Vrana and Zuiddam |
| v1/citation/92e174cd5e70db36c6552b24004b2f971b5bd1b46a4c8605b5a6a52ef49f65ea | Unparsed citation qualifier: Li and Pratt |
| v1/citation/760ca60ead0faf878d5e6e2a9162421946c50e8ceaa98df8afb54b43b8fe50e7 | Citation row 16, result '(unspecified)', line 13: Invalid or oversized citation evidence |
| v1/citation/0ab53a253e152d7e8cc71b886f49a0fe6530e2193e2e877f7e1da8ae1b5a4261 | Unparsed citation qualifier: Ren and Liu |
| v1/citation/827c7a53cf28f692c8a76a88859f97a25bf70d7906c12bf998608566a6a0cf0f | Citation row 27, result 'Proposition 2.15', line 218: Invalid or oversized citation evidence |
| v1/citation/6253f16a036e081396fc5e66186c86da42c36f0cbaa92a4e81a7ccb1c40ab165 | The staged source for this ID (6382cf9f...txt) is the arXiv abstract page for 2003.14176, not the paper. It confirms author, title and version v1, and says the paper generalizes Strassen's theorem by relaxing a boundedness condition. It does not mention subsemirings, extension of spectral points, a comparison hypothesis or localization, so it cannot establish the attribution. The earlier quote of Proposition 3.9 failed because that text is only in the PDF. The PDF v1 is staged separately (10cf9d51...txt) and does support the claim: Proposition 3.9 on PDF page 13 proves surjectivity of the restriction map on spectra under the hypothesis that each nonzero s has r, q in S0 with 1 &lt;= rs &lt;= q, and the proof of Theorem 1.2 uses it on page 15. Localization is used for Corollary 1.3, proved on page 16, and not in the proof of Theorem 1.2 itself. Rebinding the citation to https://arxiv.org/pdf/2003.14176v1 would allow verification. |
| v1/locator/e275eb9f07dfda984ba8d99c6dd1dbe43c4850a6a6c8c5746caf72a3e9a8be5a | UNVERIFIABLE locator https://arxiv.org/abs/2003.14176 |
| v1/citation/e275eb9f07dfda984ba8d99c6dd1dbe43c4850a6a6c8c5746caf72a3e9a8be5a | The cited URL resolves to the staged arXiv abstract page (6382cf9f...txt), which identifies the right paper: Péter Vrana, A generalization of Strassen's spectral theorem, v1, 31 Mar 2020. The page text contains only the abstract, which does not state the extension of spectral points from a subsemiring, the comparison hypothesis or the use of localization. The evidence at this URL is therefore insufficient for the claim. The separately staged PDF v1 (10cf9d51...txt) does contain the support, in Proposition 3.9 on PDF page 13 and in the localization proof of Corollary 1.3 on PDF page 16, but it is not the source bound to this ID. Rebinding to https://arxiv.org/pdf/2003.14176v1 would allow verification. |
| v1/citation/379f58e17b0dea0744b4908eff726f17a0356fcc50b5cf61addca33d20d849ae | Citation row 33, result '(unspecified)', line 282: Invalid or oversized citation evidence |
| v1/citation/448b206a6208d602e0e33f1adcf95c2349d9d957ef4b7c93cc1a24ed39998575 | Citation row 35, result '(unspecified)', line 330: Invalid or oversized citation evidence |
| v1/citation/971122b7ed78835a56930e7c9231b50e91613384b1135fd7931961319ae68a04 | missing or ambiguous source edition |
| v1/citation/f15138d89e0390b78e45841a43a74cf036a48c0a2937c3abc653853ceb5b8380 | Unparsed citation qualifier: Ren and Liu |
| v1/citation/8402cf9c81ca8554af288af69ef264fe4300945c90a951e4ddf7bce742ba0724 | Unparsed citation qualifier: Milman and Wolfson |
| v1/citation/8aa796c3d270fa440f5995ac43e83533128499543b926aabccf67c93b55491e5 | Unparsed citation qualifier: Milman and Wolfson |
| v1/citation/21e0e5c4a9949dd7f7a3d0bc5e3490b1744558a371b41446bf9512ab7330fb10 | Unparsed citation qualifier: Lytchak and Schroeder |
| v1/citation/0fcb246373d3b827113182b1803764182325b5373217d954eaf4b36cdeb93b34 | The staged source (73c9be9d…, all three parts) for DOI 10.1515/aupcsm-2015-0006 is not the article. It is De Gruyter Brill's generic homepage: navigation menus, subject lists, featured books and blog posts, ending 'Downloaded on 26.12.2026 from https://www.degruyterbrill.com/?lang=en'. It does not contain the author Renata Malejki, the title 'Stability of a generalization of the Fréchet functional equation', the journal Annales Universitatis Paedagogicae Cracoviensis Studia Mathematica, volume XIV, the year 2015 or the DOI. None of the entry's metadata can be checked against the staged evidence. |
| v1/citation/70d35e9dce28f640d42eecd07a2f4717d468ba49de4deb74d3ad97def8cff8e4 | 929eef31a20485c98c031aeff6cbaaf66257e3935033ae0e3ed33e7fb5e3887e: source quote for https://kam.mff.cuni.cz/~matousek/ba-2pp.pdf#page=8, page 1 'Lecture notes on metric embeddings' (0 matches). Nearest candidate span at line 1: '' |
| Line 89 | Move the citation checking disclosure into the generated citation note. |
| Line 862 | Move the citation checking disclosure into the generated citation note. |
| Line 884 | Move the citation checking disclosure into the generated citation note. |
| Limitations | Add the generated limitations to the manuscript. |
| abstract | The alternative, the two extremal equalities and the size thresholds agree with the frozen proof. The opening needs more precise definitions and explicit price hypotheses. In particular, lines 5 and 9 can be read as asserting subadditivity and rigidity for arbitrary distance tables on binary matrices. Both results require a price. The normalization itself is preserved. For the same extremal price d, D_d(1)=1 is equivalent to M_1(d)=1, and D_d(μ)²=M_μ(d)=μ. The root statement and proof agree with the body. No MATH-ERROR is warranted. |
| citation-attributions | The ledger matches the manuscript SHA-256 and all 118 occurrence coordinates. It records 83 VERIFIED and 35 UNVERIFIABLE occurrences. Several unsupported primary-source claims remain. Others have independent support in checked companion occurrences, so their failed author parsing or evidence extraction does not invalidate the underlying attribution. The following repairs distinguish those cases. Row numbers are zero-based. |

## Coverage limitations (38)

| Reference | Recorded scope or correction |
| --- | --- |
| v1/adversarial-1/F12 | Delsarte’s bilinear-forms scheme — not checked: The rank-class precedent and Delsarte entry |
| v1/adversarial-1/F13 | v1/adversarial-1/F13 — not checked: The Berg–Nikolaev publication date needs reconciliation with the portal |
| v1/adversarial-1/F16 | v1/adversarial-1/F16 — not checked: The D.2 citation |
| v1/adversarial-1/F7 | Bourgain — not checked: The primary cube dichotomy and its §2 pinpoint |
| v1/adversarial-1/F8 | Strassen — not checked: The Strassen introduction credit exceeds the cited catalogue record |
| v1/adversarial-1/F9 | Zhou — not checked: Zhou’s cited abstract leaves the identification of P with an unscaled spectral wire table unverified |
| v1/citation/0e5cd19c5f6cb50c39fbce0bdf804df6d118b2b67baae0f88eba72715980b985 | Zhou — not checked: Zhou, cited edition and support |
| v1/citation/1ab1b6705c9bdce89e8a649ccd91f1c16fc1c82a74b450a35c206e7b4846f18c | v1/citation/1ab1b6705c9bdce89e8a649ccd91f1c16fc1c82a74b450a35c206e7b4846f18c — not checked: cited source, https://www.sciencedirect.com/science/article/pii/0097316578900158 against the cited edition |
| v1/citation/30491f5794a63ac53cac709403768a090c2949f00c96390970c43729868778cb | v1/citation/30491f5794a63ac53cac709403768a090c2949f00c96390970c43729868778cb — DOI resolution blocked doi resolution blocked |
| v1/citation/3b79e9eff3f93e9f6c2433038c23252607c494f391ae4073c0c0d41542a6e5d6 | v1/citation/3b79e9eff3f93e9f6c2433038c23252607c494f391ae4073c0c0d41542a6e5d6 — DOI resolution blocked doi resolution blocked |
| v1/citation/3bca7f206ed28eba6ff4b9131abd63860cea46206cab3c56fbb520d97c56a1e2 | v1/citation/3bca7f206ed28eba6ff4b9131abd63860cea46206cab3c56fbb520d97c56a1e2 — not checked: cited source, https://paperzz.com/doc/9085303/mlnpii%5Eiilnp.---american-mathematical-society against the cited edition |
| v1/citation/5b34328f6d74105b52bfa1c4830e3ed9496952abc476b9cf76b788a9c34665ea | Bourgain — not checked: Bourgain, cited edition and support |
| v1/citation/6f67649e7e85c08486a1f8424f9d4a95d6f32bed312447152e9d84f9e56fc340 | v1/citation/6f67649e7e85c08486a1f8424f9d4a95d6f32bed312447152e9d84f9e56fc340 — not checked: cited source, https://paperzz.com/doc/9085303/mlnpii%5Eiilnp.---american-mathematical-society against the cited edition |
| v1/citation/7e57d240fc3fb37d4d87f1537769b168dcaea0fb387a4f6d59ea8b5c48604900 | v1/citation/7e57d240fc3fb37d4d87f1537769b168dcaea0fb387a4f6d59ea8b5c48604900 — not checked: cited source, cited edition and support |
| v1/citation/83a660af26e93c02259d18c913e06a74e9ac64c1fea1aee3ca3dfadb5a8d9b22 | Strassen — not checked: Strassen, cited edition and support |
| v1/citation/86a0782aa2f0cadb522e5e2b593397aa412257fef0be9b93ff2cdd8bc2aba2b5 | v1/citation/86a0782aa2f0cadb522e5e2b593397aa412257fef0be9b93ff2cdd8bc2aba2b5 — DOI resolution blocked doi resolution blocked |
| v1/citation/86d770ccf0e6c7f3526c5e0d95c052c667987ff78baa2a41fe3730e7bc5c5fc9 | Bourgain — not checked: Bourgain, cited edition and support |
| v1/citation/870e1d5753337e3e958d1278d41816eacca676c449d465545dc870fb7efd504d | Bourgain — not checked: Bourgain, cited edition and support |
| v1/citation/87e26976788b5362b35504ae850256ff91e129358ff72b152024cf95ded8205e | Delsarte’s bilinear-forms scheme — not checked: Delsarte’s bilinear-forms scheme, cited edition and support |
| v1/citation/9acaec5c86bb03ada1ac9540b4e5f875522a8539b470101744e78e0a5470e901 | v1/citation/9acaec5c86bb03ada1ac9540b4e5f875522a8539b470101744e78e0a5470e901 — not checked: cited source, https://eudml.org/doc/153001 against the cited edition |
| v1/citation/a0cd9d8dcc47eff73679f821b9078af95f86c2516503633838f489da9d7168a9 | v1/citation/a0cd9d8dcc47eff73679f821b9078af95f86c2516503633838f489da9d7168a9 — not checked: cited source, https://paperzz.com/doc/9085303/mlnpii%5Eiilnp.---american-mathematical-society against the cited edition |
| v1/citation/b0a9d4d245b5da5ee821d382008dfb58263535ab346dcec64383372938b261c0 | v1/citation/b0a9d4d245b5da5ee821d382008dfb58263535ab346dcec64383372938b261c0 — not checked: cited source, https://arxiv.org/abs/2610.34273 against the cited edition |
| v1/citation/c621e33da5a10f8657e97b045133e6e1a422eecb87eb6238e1001b607f756147 | Bourgain — not checked: Bourgain, §2 against the cited edition |
| v1/citation/f04daa21850558144d4b59e9fa06ffee3fd1d6abc0a21624683526520600386c | v1/citation/f04daa21850558144d4b59e9fa06ffee3fd1d6abc0a21624683526520600386c — DOI resolution blocked doi resolution blocked |
| v1/cold_read-1/F14 | v1/cold_read-1/F14 — not checked: The rank-class precedent and Delsarte entry |
| v1/cold_read-1/F16 | v1/cold_read-1/F16 — not checked: The BMW journal record was inaccessible |
| v1/cold_read-1/F17 | v1/cold_read-1/F17 — not checked: The Bridson–Haefliger DOI check was blocked |
| v1/cold_read-1/F19 | v1/cold_read-1/F19 — not checked: The Matoušek title-page check failed |
| v1/cold_read-1/F20 | v1/cold_read-1/F20 — not checked: The Strassen journal DOI check was blocked |
| v1/cold_read-1/F6 | Bourgain — not checked: The primary cube dichotomy and its §2 pinpoint |
| v1/cold_read-2/F2 | Bourgain — not checked: The primary cube dichotomy and its §2 pinpoint |
| v1/journal-1/F21 | v1/journal-1/F21 — not checked: The CN, CAT(0) and Hadamard identification |
| v1/journal-1/F27 | v1/journal-1/F27 — not checked: The partition correspondence |
| v1/journal-1/F29 | v1/journal-1/F29 — not checked: The Sturm attribution has no source check |
| v1/journal-1/F30 | v1/journal-1/F30 — not checked: The quasilinearization comparison |
| v1/journal-1/citation-34 | v1/journal-1/citation-34 — not checked: The relative companion link has no recoverable target or receipt |
| v1/journal-1/citation-4 | v1/journal-1/citation-4 — not checked: The Bruhat–Tits attribution has no checked source |
| v1/journal-2/F12 | v1/journal-2/F12 — not checked: Specialist comparisons and indirect credits need proportionate sourcing |

## Record and workflow corrections (26)

| Reference | Recorded scope or correction |
| --- | --- |
| v1/adversarial-2/F15 | requires repair. Rank subadditivity, the equality conclusions and the final rigidity statement require additional mappings. The report’s line 23 is a concordance coordinate. Edit: Add the subadditive, equality, opposite-side, rank and rank-price declarations, together with the final extension theorem, to the concordance. |
| v1/senior-1/F16 | Differentiate the envelope, localization and final extension. Add the proposition conclusions and retain 921 as the theorem command. |
| v1/adjudicator/missing-check-16 | requires repair. Concordance row 11 maps both envelope construction and protection to the envelope theorem. Adversarial-2 observation 15 also requests the final extension mapping. Edit: In the concordance distinguish prop_extend_gauge, prop_extend_localize and prop_extend by their respective roles. |
| v1/adjudicator/missing-check-18 | requires repair. The version 6 project description does not bind the accompanying manuscript. The report headers and ledger identify a common manuscript digest. Edit: Distinguish the project version from frozen draft v1 in the concordance and bind the table to the manuscript digest. |
| v1/concordance/7:21 | concordance.md:7:21: Lean citation outside frozen build closure: Paper/Alternative.lean |
| v1/concordance/8:36 | concordance.md:8:36: Lean citation outside frozen build closure: Paper/Prices.lean |
| v1/concordance/9:32 | concordance.md:9:32: Lean citation outside frozen build closure: Paper/Prices.lean |
| v1/concordance/10:33 | concordance.md:10:33: Lean citation outside frozen build closure: Paper/Tensors.lean |
| v1/concordance/11:31 | concordance.md:11:31: Lean citation outside frozen build closure: Paper/Extension.lean |
| v1/concordance/12:31 | concordance.md:12:31: Lean citation outside frozen build closure: Paper/Gauges.lean |
| v1/concordance/13:27 | concordance.md:13:27: Lean citation outside frozen build closure: Paper/Identity.lean |
| v1/concordance/14:38 | concordance.md:14:38: Lean citation outside frozen build closure: Paper/Identity.lean |
| v1/concordance/15:29 | concordance.md:15:29: Lean citation outside frozen build closure: Paper/States.lean |
| v1/concordance/16:23 | concordance.md:16:23: Lean citation outside frozen build closure: Paper/States.lean |
| v1/concordance/17:35 | concordance.md:17:35: Lean citation outside frozen build closure: Paper/Crossing.lean |
| v1/concordance/18:27 | concordance.md:18:27: Lean citation outside frozen build closure: Paper/Crossing.lean |
| v1/concordance/19:23 | concordance.md:19:23: Lean citation outside frozen build closure: Paper/Means.lean |
| v1/concordance/20:24 | concordance.md:20:24: Lean citation outside frozen build closure: Paper/Fan.lean |
| v1/concordance/21:20 | concordance.md:21:20: Lean citation outside frozen build closure: Paper/Fan.lean |
| v1/concordance/22:24 | concordance.md:22:24: Lean citation outside frozen build closure: Paper/Curvature.lean |
| v1/concordance/23:23 | concordance.md:23:23: Lean citation outside frozen build closure: Paper/Alternative.lean |
| v1/concordance/24:30 | concordance.md:24:30: Lean citation outside frozen build closure: Paper/Alternative.lean |
| v1/concordance/25:32 | concordance.md:25:32: Lean citation outside frozen build closure: Paper/Alternative.lean |
| v1/concordance/26:26 | concordance.md:26:26: Lean citation outside frozen build closure: Paper/Alternative.lean |
| v1/concordance/27:26 | concordance.md:27:26: Lean citation outside frozen build closure: Paper/Alternative.lean |
| v1/concordance/28:31 | concordance.md:28:31: Lean citation outside frozen build closure: Paper/Alternative.lean |

## Editorial decisions referred to the owner (3)

| Reference | Recorded scope or correction |
| --- | --- |
| v1/adjudicator/missing-check-9 | venue — requires repair (referred to owner). The journal readers propose a graduate survey series and specialist complexity journals. The venue depends on publication plans and cannot determine the factual repairs. Edit: Leave the manuscript unchanged pending the owner’s venue choice. Keep all evidence and mathematical repairs open. |
| v1/adjudicator/missing-check-10 | audience — requires repair (referred to owner). The journal readers identify complexity researchers as the main readership and metric geometers as another. A change in intended audience requires an editorial choice. Edit: Leave any change of target audience to the owner. Retain the first-use glosses and required repairs. |
| Owner decision pending | credits — credits |

## Where to inspect the revised text

These twenty targeted passages were located in the current manuscript. A matching phrase shows where to check a proposed repair. It does not close a finding.

| Earlier finding | Current line | Find this passage |
| --- | --- | --- |
| v1/adversarial-2/F13 | 20 | Under the cover convention |
| v1/journal-1/F4 | 832 | has \(M_r=r\) for \(0\le r\le\mu\) |
| v1/journal-1/F5 | 20 | Under the cover convention |
| v1/journal-1/F9 | 688 | let \(b_z=d(z,m)\) and \(C_z=h_0+b_z\) |
| v1/journal-1/F22 | 1036 | standard tools used without a separate source citation |
| v1/journal-1/F24 | 1036 | standard tools used without a separate source citation |
| v1/journal-1/F26 | 1036 | Elementary linear algebra, Fourier expansion and Parseval |
| v1/journal-1/F28 | 1036 | Minkowski’s inequality, and the subadditive limit lemma |
| v1/journal-2/F16 | 816 | the case used in Proposition 5c |
| v1/journal-2/F17 | 20 | Under the cover convention |
| v1/senior-1/F12 | 816 | the case used in Proposition 5c |
| v1/adjudicator/missing-check-2 | 318 | the unchanged product makes the sum of those logarithmic losses zero |
| v1/journal-1/F31 | 1036 | Elementary linear algebra, Fourier expansion and Parseval |
| v1/adjudicator/missing-check-4 | 707 | makes any fixed decrease |
| v1/cold_read-1/F21 | 290 | Vrana, Proposition 3.9 |
| v1/journal-1/F33 | 290 | Vrana and Zuiddam, Proposition 2.15] (https://arxiv.org/pdf/2611.34664v1#page=20) |
| v1/journal-1/F35 | 964 | Zhu et al. give an integral crossing polynomial |
| v1/journal-1/F36 | 290 | arxiv.org/pdf/2611.34664v1#page=20 |
| v1/senior-1/F9 | 400 | Meixner generating function, DLMF |
| v1/adjudicator/missing-check-13 | 1034 | the rank bound and its normalized equality case |
