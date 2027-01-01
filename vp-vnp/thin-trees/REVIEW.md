# Networks are sums of thin trees · review record

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Current status](ISSUES.md) · [Reading guide](README.md)

The excerpts below record AI reviews and editorial decisions. File and line references identify the drafts under review.

Read the revision 5 decisions first. The earlier inventory records the problems that prompted those decisions. Its proposed actions and line references belong to revision 4. Duplicate reports were consolidated.

## Thin trees · v5 repairs

Line numbers refer to manuscript-v5.md. Item numbers follow the rows of TRIAGE.md in order. Lean paths refer to the supplied vp-vnp checkout. The v4 record cited below is the tree run ccc7a11b1d35475d9dbe280133b576a3, release-review/v4/inputs/evidence/citation-verification.json. Its manuscript hash matches the held v4 file. Historical fetch results below come from that record.

## A. Mathematical blockers

- A1 (232) Corrected the domain of the injection to role copies at the party. Read Paper/Tree.lean, layers_le_seen and ThinTrees.layers_le. Global goodness supplies the incident channel with at least the role multiplicity. Multiplication by the word width comes after counting identifiers.
- A2 (415, using 268) Required $b\le c$ when passing from the rounded multiplicity bound to the integer cap. Read TCst.b_le, kapB and capB in Nc/Tow/Cst.lean:47–69. Since $3cK_*$ is integral it also bounds the ceiling of $3b\bar\kappa$.
- A3 (415, using 270) Chose the same $c$ as the header and payload bound before setting $U_1$. Read TCst.mem and TCst.len in Nc/Tow/Cst.lean:62–63, Law.Le.len_le in Nc/G/Move.lean:157–158 and the program bound using capB times $(c+c)$ in Paper/Tree.lean:819.

## B1. Source and citation repairs

- B1.1 (19) Removed the historical p. 69 claim. Read the title page and printed pp. 45–46 of the pinned VP26 PDF (SHA-256 882f5eefb1e067cc8c99ddfe660c10d1d67f9fcee7b69364bd0bab06c0c1f97c). Section H.3 and Theorem H.2(a) begin on 45 and (b)–(e) continue on 46. Read both v4 Hexagon PDF rows for the separate v1 stamp, metadata date, unchecked venue label and UNVERIFIABLE verdicts.
- B1.2 (19) Distinguished the About page’s repository description from its UNVERIFIABLE verdict. Read the v4 About row and the corresponding ruling in ADJUDICATION.md.
- B1.3 (21) Replaced the obsolete listings with series titles under ruling 3. Read the three v4 listing rows and adjudication. Each listing returned 404, and the repository root had no v4 fetch. The historical access account no longer accompanies the title citations.
- B1.4 (306) Identified Kschischang–Frey–Loeliger §II as verified and p. 499 as its opening, with the page row unresolved. Read the v4 KFL evidence for printed pp. 498–502 and the adjudication distinguishing the opening from the update box on 502.
- B1.5 (306) Marked Gray–Kourtis arXiv v4 §4.7.1 verified and the Quantum DOI row unverified. Read the separate v4 HTML and journal rows, including the journal landing-page metadata for volume 5, article 410.
- B1.6 (308) Qualified Robertson–Seymour’s publication details and stated that no definition locator is given. Read the v4 DOI redirect record and adjudication. The redirect supplied no definition passage.
- B1.7 (308) Qualified the journal details separately from the preprint’s Definition 2.1 on printed p. 5. Read the v4 journal redirect and preprint rows. The latter record a reading of the definition while retaining UNVERIFIABLE numbered rows.
- B1.8 (310) Marked Valiant–Brebner’s publication details, p. 269 and intermediate-vertex attribution unchecked. Read the v4 ACM 403 and attribution rows.
- B1.9 (312) Qualified Valiant’s publication details along with §3, pp. 251–252 and the class attribution. Read the v4 ACM 403 record and its adjudication.
- B1.10 (312) Marked the VSBR paraphrase unchecked at point of use, specified the parameters for time and processors, and qualified the publication details, page range and bounds. Read the two v4 VSBR rows and adjudication. The v4 check obtained neither the primary text nor the abstract.
- B1.11 (314) Qualified Strassen’s publication details, byline and comparison. Read the v4 publisher 405 row and adjudication. The separately sourced Lean wire identity is unchanged.

## C. Qualification and wording

- C1 (678, 683) Recounted the frozen v4 ledger, including duplicates. Its 36 rows comprise 3 VERIFIED (Markov–Shi abstract, KFL §II, Gray–Kourtis v4 §4.7.1) and 33 UNVERIFIABLE. The closing pointer now refers to that single tally. Ruling 1 supersedes the named verifier credit. Against final v5 SHA-256 10895b0e14fe1dd50c4768301c82159225f7e61cbdea9ac67d6e6070cf6dda44, regenerated the external citation ledger in memory with the release pipeline’s external_manuscript and validate_citations, rebinding the 24 surviving v4 source-evidence rows and adding the checked Goddyn source. All 14 physical external URLs were accounted for (13 retained, three companion URLs removed, one title-note URL added). Five companion titles were checked separately against the local manuscripts. The validator emitted 37 rows including locator diagnostics, all UNVERIFIABLE, with zero successful fresh fetches. The published tally is explicitly historical.
- C2 (678) Linked coverage.json and explained the three internal warning classes. Read its revision field, the v4 internal findings, ADJUDICATION.md missing-check-1 and -2, Nc/Tow/Cst.lean:31–63, Paper/Groups.lean:870 and the concordance. The six omitted downstream modules, fields without individual locations and existing in-build declarations flagged as unknown have different explanations.
- C3 (17, 684) Put the build-to-commit limitation beside the first build claim and acknowledged Mathlib at the end. Read the frozen commands.json, build.log, coverage.json and the import in the frozen Nc/Tow/Defs.lean:6. The checkout revision and successful target are recorded separately.
- C4 (284) Identified Paper.Tree and Paper.Laws as modules. Read the imports in Paper/Tree.lean:6–7 and the successful target in build.log.
- C5 (477, 479–486, 488–489) Linked all 33 previously bare occurrences of proof ranges in the surrounding-proof table, including the adjoining tower and law-construction entries. Compared every visible range with its file and both endpoints in the supplied Lean checkout, including Groups.lean:870–875 and 1035–1065. Existing anchors and build-scope labels are preserved.
- C6 (7, 15) Opened with the network value and stated the conditional decomposition, full-cut sum, exceptional and incident bounds, fixed-data exponent and uniform program. The construction introduces the move vocabulary. Read Paper/Tree.lean, netValue, ThinTrees.value, edge, node_le, dead_le, computed and thm_tree:1628–1656, and VP26 printed pp. 45–46.
- C7 (19) Stated that the source paper’s peer-review status is unverified. Read the v4 Hexagon PDF and About rows. The repository description supplies no peer-review determination.
- C8 (9) Named “Routes and batches” and connected the incident bound to the number of ordinary word indices of a party’s table in each tree term. Read the matched-leaf example, the holder-table recursion at 306, and ThinTrees.node_le and value in Paper/Tree.lean under valid demand and good reports.
- C9 (15) Introduced the channel report as $o_\nu$, explained live traffic, a finished channel and the parent edge, and pointed to “Following one word” and Appendix D. Read Nc/Tow/Flow.lean, alvN and GoodMv, Nc/Tow/EndC.lean, alv_good, and Paper/Tree.lean, ThinTrees.edge.
- C10 (35) Gave the number of fine blocks and identified one per flag in the host matching. Read Nc/Tower/Chain.lean, ee, and Nc/Tower/Inst.lean, prop_tower_cosets_over and prop_tower_representatives, for a fixed type below the terminal level.
- C11 (58) Made $f$ a free final payload bit and named the stream only after fixing labels and choosing the free bits. Read Nc/G/Defs.lean, Law.lab, Law.len, chString, ChOk and role, and VP26 printed p. 45 on terminal padding.
- C12 (64, 77, 79) Indexed the header length and the quadratic budget by the law $d$. Read Nc/G/Defs.lean, Law.lam, and Nc/Tow/FromPrice.lean:27–55, especially VLaws.lam_pos and L2, specialized to incidence one.
- C13 (87, 272, 276) Pointed to the construction of the finite report range, gave both program bounds locally, distinguished one program evaluation from the report sum and removed repeated instance quantifiers from the schedule. Read Paper/Tree.lean, ThinTrees.U1, value and computed, Nc/Tow/Cst.lean, capB, and Nc/Tow/Slp3.lean, num_stage and after_stage.
- C14 (113) Identified the original word on a direct route and the final shared continuation on a longer route. Read the start-relay outputs and initial-unit target in Nc/Tow/Net.lean:183–199, 213–223 for distinct endpoints.
- C15 (169) Explained that distinct fine edges contribute their own position-2 channels to the common coarse load and pointed to Appendix B. Read mid_load_le in Nc/Tow/Load3.lean:157ff. and sum_mid2 in Nc/Tow/Ever2.lean:101ff. The projection bound applies even to arbitrary reports.
- C16 (180–182) Justified summing distinct law-edge squares and gave the intermediate two-norm bound with one rounding unit per block. Read the block and near-pair identification at 27 and 373, Nc/Tow/Load.lean, end_norm, other_le and load_step, and Nc/Tow/Load3.lean:279–323. The count of blocks is $x_{j+1}/b$, which gives the displayed rounding term after taking the square root.
- C17 (286) Named the fixed-point limit estimate and distinguished its window-sum bound from the estimate by generator displacements. Read Paper/Groups.lean:870–875, 985–997 and 1035–1065 for the contraction and parameter hypotheses and their use in the action theorem.
- C18 (322) Defined the transvection, scalar, matrix unit and cyclic indices before the generator list. Read Nc/Tower/Grp.lean, tt, gen and gen_val, and Nc/Tower/Words.lean, El_val, with distinct indices.
- C19 (334, 336, 357, 471) Renamed the binary coefficient matrix throughout and added a glossary row for the eight overloaded letters. Read Nc/Tower/Layer.lean, exists_lay and card_G, Nc/Tower/Diam.lean, sum_layer, and the manuscript definitions of the symbols, including $P_k$ and $T_p$.
- C20 (385) Placed the flag-column estimate in the upstream law construction and made its scope relative to H.2 explicit. Read Nc/Flag/Words.lean, exists_col and exists_row, their rank-one use in Paper/Groups.lean:25ff., Paper/Laws.lean, thm_laws_poincare, and the VLaws input of Paper.thm_tree.
- C21 (397, 399, 403) Fixed valid demand and a globally good report once, then stated the relay and law consequences directly. Read Nc/Tow/Flow.lean:112–129, Nc/Tow/EndC.lean, alv_good, and Nc/Tow/Ever2.lean, sum_mid2.
- C22 (447) Included the eleven output stages in the total of at most $4+8Y+7+11=22+8Y$. Read Nc/Tow/Slp2.lean, stat_stage, Slp3.lean, num_stage and after_stage, Slp4.lean, units_stage, and Slp5.lean, host_stage and fb_stage.

## Owner rulings of 2026-12-08

- R1 (17, 19, 681–684) Removed discovery, formalization, initiation, drafting and panel credits and the named verification credit. Kept one disclosure and the source PDF’s byline citation. Compared the pinned PDF title page, v4 opening and closing credits, and ruling 1.
- R2 (5) Replaced the draft label with “Version 2” as directed in ruling 2.
- R3 (21) Cited the other five parts by title as co-published parts of the six-part series. The editors checked companion titles against the series manuscripts.
- R4 (17) Kept the owner’s no-human-check disclosure once, alongside the AI authorship disclosure. Read rulings 1 and 4 and checked both credit locations in v4.
- R5 (3, 306–314) Kept the existing related-work scope under ruling 5. Compared the related-work paragraphs with v4. The only additional literature citation supports the title note.
- R6 (1, 3, 452–678) Kept the H.2 title and Appendix D inline and inserted one terminology sentence after the title. Read VP26 printed pp. 45–46 and the definition and Goddyn attribution in the introduction to [Thin Trees for near Minimum Cuts](https://doi.org/10.4230/LIPIcs.ICALP.2026.129). The FR2, D.2 and contracting-paper instructions apply to other manuscripts.

## Sanity check

Ran `diff -U0 manuscript-v4.md out/manuscript-v5.md`. All 42 hunks map to the listed items, by v5 line: 3 (R6), 5 (R2), 7–9 (C6/C8), 15 (C6/C9), 17 (R1/R4/C3), 19 (B1.1/B1.2/C7/R1), 21 (B1.3/R3), 35 (C10), 58 (C11), 64 (C12), 77 (C12), 79 (C12), 87 (C13), 113 (C14), 169 (C15), 180 (C16), 232 (A1), 272 (C13), 276 (C13), 284 (C4), 286 (C17), 306 (B1.4/B1.5), 308 (B1.6/B1.7), 310 (B1.8), 312 (B1.9/B1.10), 314 (B1.11), 322 (C18), 334 (C19), 336 (C19), 357 (C19), 385 (C20), 397 (C21), 399 (C21), 403 (C21), 415 (A2/A3), 447 (C22), 471 (C19), 477 (C5), 479–486 (C5), 488–489 (C5), 678 (C1/C2), 683–684 (C1/C3/R1/R4). All original headings and pinned Lean links are present. The v4 SHA-256 still matches BLOCKERS.txt. No B2 or E repair was made.


---

## Tree exposition · v4 release triage

| Freeze | A | B1 | B2 | B total | C | D | E |
|---|---:|---:|---:|---:|---:|---:|---:|
| v4 | 3 | 11 | 6 | 17 | 22 | 8 | 7 |
| v3 triage | 6 | 10 | 2 | 12 | 17 | 7 | 5 |

**H.2’s statement and Lean proof stand.** DELTA passes the quantifiers, hypotheses and full-cut identity at 60–101 against Paper.thm_tree (Tree.lean:1628–1656). All six previous A repairs hold at 25/456, 246, 401, 228, 459 and 298. The English proof has one false description of an injection at 230 and two unstated comparisons in the program-size argument at 413. Their corrections preserve the bounds, including the layer bound at 99.

**Run v5.** A focused round should clear A, the textual obligations in B1, and C. The current hold still needs substantive edits. After v5 the remaining work should chiefly be owner dispositions, successful frozen checks and pipeline corrections. Rerun the ledger against the edited file before publishing its tally. Counts distinguish a needed wording edit from a separate historical requirement to produce a successful read of the same source.

One row counts one repair or decision. R means a regression in a v4 replacement, U an unresolved condition (including one newly reported), and U/R an older issue partly repaired. A historical reading can be accurately dated and still fail to describe the current freeze. All locations are in manuscript-v4.md. IDs below abbreviate adversarial, cold_read, journal, prose and senior as a, c, j, p and s with their reader number. For example, 4:a2.1 means v4/adversarial-2/F1 and 4:m3 means v4/adjudicator/missing-check-3. A version applies to all IDs through the next version prefix. Location-series IDs are grouped by family and manuscript line.

## A. Mathematical blockers, highest severity first

| Lines · origin | What holds | Smallest repair | IDs |
|---|---|---|---|
| 230 · U | For ℓ≥2 the ℓ bit layers of one copy share one word identifier, so the claimed layer-to-word injection is false. | Change “layer-to-word” to “copy-to-word” for Φₚ. Tree.lean:557–562 bounds the sum of multiplicities, then multiplication by ℓ gives the layer bound at 99. | 4:a2.1 |
| 266, 413 · U | Replacing 3bκ̄ by 3cK∗ in the multiplicity cap needs b≤c in addition to κ̄≤K∗. | Choose c≥b explicitly (TCst.b_le, concordance 562). | 4:j1.23 |
| 268, 413 · U | Using U₁=2cT∗+1 substitutes c for the header and payload bound without stating the required domination. | Choose c to bound every law’s header and individual payload lengths (TCst.len). The two choices at 413 can share one sentence. | 4:m3 |

## B1. Source and citation repairs

| Lines · origin | What holds | Smallest repair | IDs |
|---|---|---|---|
| 17 · R | The cited Hexagon edition is now correct, but the line describes a historical p. 69 reading beside a live v4 record that only corroborates the theorem on pp. 45–46. | Report the matched title, author, v1 stamp and §H.3 Theorem H.2 on printed pp. 45–46, metadata-only date and unchecked venue label. Drop p. 69 or freeze its standing-law comparison. Keep PDF rows UNVERIFIABLE. | 2:m11 · v1-v4/6, v3-v4/107 · 4:locator/17:219:257, a1.2, a2.3, c1.2, c2.9, j1.2, j2.5, p1.3, s1.3 |
| 17 · R | The About page was read but “was verified” misstates its current row. | Report the repository description and the UNVERIFIABLE status separately. | 4:locator/17:314:343, a1.3, a2.4, c1.3, c2.10, j1.3, j2.6, s1.2 |
| 19 · R | The repair gives the historical root and listing failures together, obscuring which targets were tested in v4. | Report three listing 404s, root untested in v4 and contents unchecked, subject to Louis’s listing decision. | 4:locator/19, a2.5, c2.19, j2.7, p1.7, s1.10 |
| 304 · U | KFL’s verified §II is conflated with the unresolved p. 499 locator. | Identify §II as verified and beginning on p. 499, with the page row unresolved. The read covers pp. 498–502 and the update box is on p. 502. See E for the article end page. | 4:a1.5, a2.6, c1.5, c2.15, j1.13, j2.8, p1.8 |
| 304 · R | The Gray–Kourtis arXiv marker reports a stale failure while the separate journal DOI lacks its status. | Mark arXiv v4 §4.7.1 verified and the Quantum DOI row unverified. The landing page supports volume 5, article 410. | 4:locator/304, a2.8, a1.6, a2.7, c1.6, c2.16, j1.11, j2.9, p1.9, s1.4 |
| 306 · U | Robertson–Seymour’s redirect supplied neither publication details nor a definition passage, and “locator unverified” suggests a pinpoint is given. | Say “publication details unchecked, no definition locator given”, or read and cite the page. The historical positive-check requirement still needs the passage. | 4:locator/306:597:641, a2.9, c1.7, c2.17, j1.9, j2.10, p1.10, s1.5 |
| 306 · R | “Journal metadata only” implies successful Nešetřil–Ossona de Mendez journal access, and the preprint qualifier misses the actual p. 5 read. | Mark journal details unchecked and give the preprint its own Definition 2.1, printed p. 5 locator. Record that the passage was found and its numbered rows remain UNVERIFIABLE. | 3:a1.7, a2.10, c1.8, c2.16, s1.10, j2.11, p1.12 · v1-v4/51, v3-v4/131 · 4:locator/306:781:822, locator/306:914:964, a1.7, a2.10, c1.8, c2.18, j1.10, j2.11, p1.11, s1.6, a2.11, j1.12 |
| 308 · R | The p. 269 and intermediate-vertex qualifications stand, but “publication details checked” has no current support after ACM 403. | Mark details, page and attribution unchecked or supply a frozen reading of the page. | v1-v4/52, v3-v4/132 · 4:locator/308, a1.8, a2.12, c1.9, c2.11, j1.5, j2.12, p1.12, s1.7 |
| 310 · R | Valiant’s qualified §3, pp. 251–252 and class attribution sit beside an unsupported publication check (ACM 403). | Qualify the details too or freeze the definition passage and metadata. | 4:locator/310:627:664, a2.13, c2.12, j1.6, j2.13 |
| 310 · U/R | The repair calls VSBR a paraphrase but asserts the bounds without the primary text or abstract, and SIAM 403 supports no publication check. | Mark details, pp. 641–644 and bounds unchecked and say the abstract was unavailable, or verify the source. Specify that time is polylogarithmic and processor count polynomial in degree and sequential cost. | 1:a2.11, c1.8, c2.13, j2.9 · 2:a1.6, s1.8, a2.16, c1.8, c2.12, j1.19, j2.14, p1.15, m8 · 3:a1.9, c1.10, j1.11, a2.13, c2.14, j2.14, p1.15, s1.13 · v1-v4/53, v3-v4/133 · 4:locator/310:876:907, a1.9, a2.14, c1.10, c2.13, j1.7, j2.14, p1.4, s1.8 |
| 312 · R | The wire identity now has a Lean source, but the undated claim of checked Strassen publication data exceeds the v4 HTTP 405. | Mark details, byline and comparison unchecked or freeze the byline and relevant comparison passage. | v1-v4/54, v3-v4/134 · 4:locator/312, a1.10, a2.15, c1.11, c2.14, j1.8, j2.15, p1.13, s1.9 |

## B2. Positive evidence still required for qualified claims

| Lines · origin | What holds | Smallest repair | IDs |
|---|---|---|---|
| 15, 470 · U | The pinned public Lean links lack a confirmed public fetch although the text discloses that and gives the frozen fallback. | Keep the disclosure and supply a recorded successful pinned fetch to clear the access gate. | 2:j1.8, 4:j1.15 |
| 13, 296–300, 470, 478–481, 484–485 · U | Heavy, Pieces, Cuts, OneCut, Last and Universal are explicitly outside the build and their external source targets lack frozen coverage. | Supply pinned files and check these modules if positive downstream evidence is required. Preserve the H.2 build boundary. | 4:lean/296, lean/300, lean/478, lean/479, lean/480, lean/481, lean/484, lean/485 · 4:c1.18 |
| 306 · U | The missing Robertson–Seymour definition page is already disclosed, but an older ruling requires a successful reading. | Freeze the primary definition and its page. The separate v4 wording about journal details belongs to B1. | 1:a1.5, a2.12, c2.14 · 2:m4 · 3:a2.9 |
| 308 · U | The text marks p. 269 and the intermediate-vertex attribution unverified, but the required primary-page check has no success record. | Freeze and read p. 269 of Valiant–Brebner. | 2:m6 |
| 310 · U | Valiant’s class-definition attribution and pinpoint are already qualified, but the historical ruling requires positive evidence. | Freeze and compare §3 on pp. 251–252. | 1:a2.15, c2.16, p1.10 · 2:m7 |
| 312 · U | The Strassen byline and comparison are already qualified, but the historical ruling asks for primary evidence. | Freeze the byline and the section or page supporting the comparison. | 1:c1.6, j1.16, s1.10 · 2:m9 |

## C. Qualification and wording

| Lines · origin | What holds | Smallest repair | IDs |
|---|---|---|---|
| 675, 684 · R | The live v4 ledger is described with the v3 counts and positive sources. | Give 36 external rows, 3 VERIFIED (Markov–Shi abstract, KFL §II, Gray–Kourtis v4 §4.7.1) and 33 UNVERIFIABLE, including duplicates. Credit sonnet once and point 684 to 675. Regenerate and reconcile against the final hash. | 1:a1.6, a2.18, c1.9, c2.20, j1.11, j2.16, s1.7, s1.12 · 2:a1.2, a2.18, c1.2, c2.9, j1.2, j2.17, p1.5, s1.3 · 3:a1.2, a2.15, c1.2, c2.11, j1.12, j2.9, p1.17, s1.1, s1.2 · v1-v4/99, v1-v4/101, v3-v4/151, v3-v4/152 · 4:s1.12, a1.4, a2.16, c1.4, c2.8, j1.4, j2.17, p1.2, s1.1 |
| 675 · U | The evidence inventory omits both the source revision record and an explanation of internal Lean warnings. | Link evidence/coverage.json and distinguish absent downstream files, fields lacking standalone locations and falsely unknown in-build declarations. | 4:m1, m2 |
| 15, 685 · U/R | The opening juxtaposes a successful build and a checkout revision without the local caveat, and removing the unproved manifest pin erased the Mathlib acknowledgment. | At 15 say the log does not bind the build to db8472ee. At 685 acknowledge Mathlib imports in the frozen source while retaining the build/manifest limitation. | 2:j1.7 · v3-v4/153 · 4:c1.12 |
| 282 · R | The revised scope sentence makes Paper.Tree and Paper.Laws look like declarations. | Name them as modules and say the first imports the second in the same build. | 4:c1.13, j1.22 |
| 476–485 · U | Several proof ranges still sit outside clickable anchors, including 870–875 and 1035–1065 at 476. | Link each remaining bare range to its full existing pinned file range. | 1:c1.17, c2.19, j2.14, p1.12, s1.14 |
| 5 · U/R | The revised abstract introduces construction vocabulary before the value and omits the uniform program from the payoff. | Open with the sum of products, state the conditional decomposition, exceptional and incident bounds, fixed-data dependence of C and one program on (n,o). Move the glossary material to the construction. | 4:c1.14, c2.1, j1.17, j2.2, p1.1 |
| 5, 17 · U | The build-scope disclosure does not state whether peer review of the source paper has been established. | Say the source paper’s peer-review status is unverified here. The repository listing establishes no review status. | 4:j1.18 |
| 7 · U/R | The matched-leaf pointer is vague and the reason to control ordinary words is implicit. | Name “Routes and batches” and connect the sublinear incident bound to table sizes for each tree term. | 4:j1.19 |
| 13 · R | The new overview uses k before identifying the channel report and leaves three traffic terms unexplained. | Use oν, gloss live, finished channel and parent edge, and point to “Following one word” and the glossary. | 4:c1.15 |
| 33 · R | The matching explanation omits the number of fine blocks over each coarse block. | Give b=2^{h(h−1)/2}, one fine block per flag. | 4:c2.2 |
| 56 · U | The example sounds as if all six bits can be chosen although labels determine header bits. | Specify that f is a free payload bit and choose only the free payload bits to realize abcdef. | 4:j1.28 |
| 62, 77 · U | The per-law header length is locally quantified but the bare λ in the budget can be read as common to the family. | Write λ_d≥1 for law d and use λ_d in the budget. | 4:j2.3 |
| 85, 270, 274 · U/R | The fixed-instance explanation repeats the quantifier without distinguishing evaluation at one input from summation over reports or stating the program bounds locally. | At 85 identify the report range U₁, point to its construction, give the (MN)^C length and alphabet bounds and say one run takes one (n,o). At 270 start with the scheduled operations and at 274 remove the repeated quantifier. | 4:c1.16, c1.19, c2.7, p1.5 |
| 111 · U | The final edge’s load is implicit on both direct and longer routes. | Say the edge carries the original identifier on a one-edge route and the shared final continuation otherwise. | 4:c2.4 |
| 167 · U/R | The projection explanation leaves implicit how several fine edges are counted on one coarse edge. | Point to their distinct position-2 channels at 401. | 4:c2.6 |
| 174, 178–180 · U | The law-energy estimate skips the distinct-edge justification and the intermediate norm bound that exposes the rounding cost. | Cite the unique copy per near pair (371) and disjoint blocks (25), take the square root to get √(C₁xⱼ₊₁/b) times the 2-norm of (F(v′ω)+a₁)ω, then apply the triangle inequality and 174. | 4:c1.17, c2.3 |
| 284 · U | The upstream fixed-point explanation names only the window estimate. | Name the fixed-point limit estimate Paper.thm_poincare_limit as well. | 4:j2.4 |
| 320 · U | The generator list precedes a usable definition of its notation. | Define Tᵢⱼ(ζ)=I+ζEᵢⱼ, identify the matrix units and cyclic indexing, then list the generators. | 4:p1.14 |
| 332–334, 355, 463–468 · U | The coefficient matrix H collides with other notation and several overloaded letters have no guide. | Rename the matrix Δ throughout its uses and give the symbol table a row for C,H,D,P,T,U,b,p. | 4:j1.21 |
| 381 · U | The flag-column estimate lacks its upstream scope label. | State that the law construction uses it and the proof of H.2 does not. | 4:c2.5 |
| 395, 397, 401 · U/R | The good-report hypothesis is repeated after it is fixed for the argument. | Keep it at 395 and state the consequences directly at 397 and 401. | 4:p1.15 |
| 445 · R | The new stage tally gives a correct subtotal but leaves the eleven output stages out of its displayed total. | Give four initial, eight per tick, seven final recomputation and eleven output stages, at most 22+8Y overall. | 4:p1.16 |

## D. Owner decisions holding release

| Lines · origin | What holds | Smallest repair | IDs |
|---|---|---|---|
| 3 · U | The protected label still identifies the v4 freeze as Draft v1. | Authorize the release label. | 1:a1.7, c1.10, j1.1, j2.5, s1.5 · 2:a1.1, a2.6, c1.1, c2.20, j1.1, j2.1, p1.6, s1.9 · 3:a1.1, a2.1, c1.1, c2.20, j1.1, j2.1, p1.6, s1.3 · v1-v4/1 · 4:a1.1, a2.2, c1.1, c2.20, j1.1, j2.1, p1.6, s1.11 |
| 15, 17, 680, 682 · U | The byline and automated review records do not establish discovery, Lean authorship, no human intervention/review or the full production history, and the initiation credits differ. | Choose evidence-backed, attributed or omitted credits, align initiation and give the drafting history once. | 1:a1.8, c1.11, j1.2, j2.6, s1.13, a2.8, j1.3 · 2:a1.9, j1.6, s1.11, m14, a2.7, j2.7, p1.7 · 3:a1.12, a2.4, j1.5, a1.3, a1.4, a2.3, c1.3, j1.6, j2.7, p1.2, s1.4, a2.5 · v1-v4/5, v3-v4/106, v1-v4/100 · 4:a2.17, j1.14 |
| 15, 680, 682 · U | Astra drafted and reviewed, and no owner disposition settles panel independence. | Record the accepted review arrangement and disclose the overlap for the actual panel. | 3:j1.18 |
| 19 · U | The three mutable companion links remain unavailable without a publication disposition. | Choose an archived replacement, qualified listing or removal for each. | 1:a2.9, c1.3, c2.12, j1.9, j2.7, p1.7 · 2:p1.8 · 3:a2.6 · 4:j1.16 |
| 1 · U | The earlier title-disambiguation referral remains open. | Confirm, annotate or replace the title. | 2:j1.13 |
| 284, 304–312, 322 · U | Optional comparisons have no approved scope or verified sources. | Record the selections and verify only additions used. | 1:j1.17 · 2:j1.26 · 3:j1.19, j2.16 · 4:j1.25, j2.16 |
| 449–675 · U | Appendix D’s inline placement is still awaiting disposition. | Keep it or authorize a linked supplement. | 1:j1.21 |
| 17, 304–312, after 687 · U | Inline citations versus a collected bibliography has newly been referred to the owner. | Choose the publication format. | 4:j1.26 |

## E. Process artifacts

| Lines · origin | What holds | Smallest repair | IDs |
|---|---|---|---|
| 60–101 · U | The change-since-v1 gate survives the passing current statement comparison. | Record the required fresh Lean verification and downstream-use review for this candidate. | changed statement since v1 |
| 282, 470, 476–477, 482–483, 486, 495, 503, 516–665, 685 · U | The internal index flags existing imported declarations, module names and generated fields as missing. | Index the in-build source outside the root proof dependencies, recognize module names and resolve fields at their structure definitions. Correct internal_findings and rerun. | 1:c1.2, j1.22, j2.15, p1.13 · 2:a1.7 · 4:lean/* (all missing-location records and all unknown-name records outside the six downstream modules) |
| 17, 304, 306, 308, 310 · U | Duplicate, composite and spurious numbered-locator rows remain unmatched even when a focused reading succeeds. | Split and normalize locators, bind successful reads to exact spans and retire spurious parses such as “theorem and”. Keep genuinely failed source checks in B1. | 4:citation/304, citation/306, citation/308, citation/17, citation/310 |
| 304 · U | A historical ruling still asks for the declined full KFL article range although the tree-message check passed. | Close the declined end-page subrequest separately or verify p. 519 before citing it. | 2:j1.14, s1.5 |
| 15, 17, 19, 282, 304–306, 312, 470, 507–675 · U | The adjudicator-header list carries checks that DELTA already resolves. | Retire resolved headers against their recorded verdicts. Current m1–3 have substantive repairs above. No historical verdict is reported missing. | 1:m1–2 · 2:m1–3,m5,m10,m12 · 3:m1–2 |
| 296, 298 · U | The qualification matcher rejected a quote about the exponent even though the required downstream limitation is explicit nearby. | Bind the qualification to the actual scope sentences on 296 and 298. | 4:j1.24 |
| 15, 685 · U | A historical requirement for a manifest and build-to-commit link survives an accurate limitation on what the log proves. | Supply a build-bound manifest or retire the exact-pin requirement against the adopted qualified claim. | 2:m13 |

**Gate reconciliation.** The disposition lists 494 blocker entries, 21 adjudicator headers and four qualifications. The headers recur as substantive rows or resolved historical checks. Of the five DELTA checks, statements passes. Fidelity holds on the version, credits and Mathlib acknowledgment. Citations holds on B and the ledger summary. Collateral holds on Mathlib and discovery attribution. New claims holds on the citation and production claims. These four aggregate verdicts add no independent repair. The v3 operator-attestation objection is no longer a separate hold.

## Decisions referred to the editor

Line numbers below refer to the held v4 file, before any insertions. “None” means record the disposition without changing the manuscript for that choice.

1. **Version.** Should line **3** say “Draft v4” for this freeze, “Draft v5” for its repaired successor, or another specified public label? Each answer replaces line **3 only**. The dates and versions at 17, 19, 304, 306, 675 and 684 identify evidence and follow the checks actually performed.
2. **Production credits.** Which claims can be documented, which should be attributed to the project, and which should be omitted? For documented credits, cite the supporting record on **15** for proof discovery, Lean formalization and human mathematical review, on **680** for initiation, drafting and human intervention, and on **682** for review membership. For attributed credits, change those same claim-bearing lines to identify the speaker. For omission, delete the unsupported clauses from **15, 680** and any unsupported names from **682**. Put any retained drafting credit only at **680** and remove the duplicate and conflicting initiation clause at **15**. Use the PDF byline at **17** for source-paper authorship. Add a discovery locator there only if the self-account is actually located. If Louis initiated the exposition, say that at **680**. If he initiated the larger project, identify that scope there. If unknown, omit that clause there.
3. **Review panel.** Accept the disclosed panel (**none** for the decision itself), add an independent review (append the reviewer at **682** after completion), or commission a replacement panel (replace the release roster at **682** after completion)? For either changed panel, update review history at **15** and the Astra overlap sentence at **680** to distinguish the original and final reviews. Update the no-human-review sentence at **15** if a human reviewed the mathematics.
4. **Companions.** For each of flat-lower, flat-rate and poincare-action, replace its link with a checked immutable archive, keep a qualified unavailable listing (plain title or explicitly approved dead link), or remove the listing? All edits are to **19 only**. Revise the access sentence for the entries retained or delete **19** if all are removed. Keeping dead links requires an explicit disposition of the earlier working-link-or-plain-title ruling.
5. **Title.** Keep the title (**none**), disambiguate it (insert a sourced terminology note immediately after **1**), or retitle the exposition (replace **1**)? Preserve the source theorem’s number.
6. **Related work.** Retain the present scope (**none**), or which comparisons should be added once checked? Proposed insertion sites in v4 are **304** for Aji–McEliece or Dechter, **308** for Räcke, **310** for Bürgisser, **312** for Christandl–Vrana–Zuiddam, **284** for Bridson–Haefliger on the fixed-point comparison, and **322** for Steinberg/Milnor on the commutator. Edit only the lines for selected comparisons.
7. **Appendix D.** Keep it inline (**none**) or move it to a supplement? For the latter, move **449–675** together, replace that block with the supplement link and retarget **17, 29, 684** to its evidence inventory, glossary and citation summary respectively. Point the proposed new glossary reference at **13** there too. Keep the supplement beside the paper so its relative evidence links resolve.
8. **Bibliography.** Keep inline references (**none**) or collect them in a bibliography? For the latter, insert the entries after **687** and replace the external bibliographic links with reference pointers at **17, 304, 306, 308, 310, 312**, retaining each locator and status at point of use. Include any newly approved references at their insertion sites in decision 6.
