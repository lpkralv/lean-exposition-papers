# Retired rewrite of the flat lower bound · review record

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Quotations and line numbers refer to the drafts under review.

[Current status](ISSUES.md) · [Reading guide](README.md)

The excerpts below record AI reviews and editorial decisions. File and line references identify the drafts under review.

## All 37 findings before reversions

The line numbers identify the intermediate candidate. “Unknown” means that the evidence did not settle the question.

### 1. failed · `v1/-:candidate/11`

The rank-at-most-s summary is correct. Relative to v1, the candidate also deletes the scale sentence and rewrites the proof summary outside the result statement. The abstract ruling permits a change to the result statement only. The candidate does not itself claim that c cancels everywhere.

### 2. failed · `v1/155:candidate/160`

VP26 E.4 supports the disjoint block split, and the field qualifications distinguish the homogeneous and general bounds. The Limaye–Srinivasan–Tavenas citation labels the linked FOCS paper as ECCC revision 1.

### 3. failed · `v1/-:candidate/227`

The citation checks support virtual pairs, the local maps and equations (4)–(5). They identify Verstraete–Cirac as the source for the historical connection to AKLT. The candidate instead attaches a direct Affleck et al. citation while declaring that copy unchecked.

### 4. failed · `v1/245:candidate/260`

The geometric comparison and Lean's arbitrary threshold ≥100c are supported. The accepted cold_read-2/F36 footnote distinguishing VP26's printed ⌈100c⌉+1 was replaced by another description of Lean's choice.

### 5. failed · `v1/268:candidate/286`

The inequality ck ≤ ℓk/100 is correct. This is a proof for real ℓ assuming 100c ≤ ℓ directly. Proposition 6 has no ℓ₀, and an integer threshold between 100c and ℓ need not exist when ℓ is real.

### 6. failed · `v1/284:candidate/304`

The sorting argument concerns the bound obtainable from one cut functional, outside the formal proof. Splitting the v1 paragraph has left this calculation without the dagger required by the introduction and the internal gate.

### 7. unknown · `v1/-:candidate/306`

The laminar restriction is over ℂ, and perturbing four distances by less than δ cannot close the gap 2−√3. The direct Buneman attribution has conflicting check records. The parent ledger could not authenticate the cited copy.

### 8. failed · `v1/307:candidate/-`

The candidate deletes product compatibility and leaves Section 8 jumping from T1 to T3. Its concordance still promises facts T1–T8 and lists Restr.mul and Restr.prod specifically. The grouped sum in Proposition 3 can use T4 and T5, but those facts do not repair the broken concordance.

### 9. failed · `v1/-:candidate/366`

The opening 'same bound' immediately follows L.2 and L.3 over ℝ. Flat.lean:588–592 transfers only the conditional E.5 bound on f to its exact-variable version. The subsequent E.11 and Q.3 route distinction is supported, but the antecedent is ambiguous.

### 10. unknown · `v1/343:candidate/374`

The finite-list, field and laminar-extension qualifications agree with the cited evidence, and the paragraph makes no general nonexistence claim about Flat(K). The direct Buneman citation remains unresolved between the drafting report and the independent parent ledger.

### 11. unknown · `v1/345:candidate/376`

The Strassen claim is now limited to the publisher's Summary. The Baur–Strassen result retains its field and characteristic hypotheses, but the parent ledger did not authenticate the cited Corollary 1 edition. A drafting lead does not complete that check.

### 12. failed · `v1/346:candidate/377`

The LST link identifies its source as an ECCC preprint but opens the FOCS proceedings PDF. The Zhou quotation agrees numerically with Theorem 1.1, although its parent receipt records an unresolved source-hash mismatch.

### 13. unknown · `v1/351:candidate/383`

The parametrization and authors are supported. The drafting evidence identifies the work, but the packet lacks a version-specific verification of the date for arXiv:2101.03148v2 as cited.

### 14. unknown · `v1/357:candidate/388`

The parent verification reports a failed fetch, while citations-final records the printed header and pp. 48–49 of this same copy. The entry does not specify which checking run its negative disclosure describes.

### 15. failed · `v1/362:candidate/393`

The year correctly identifies the November 1996 copy required by the ruling, but the rebinding drops Michel Marie Deza's given names. The drafting record and v1 identify the author.

### 16. failed · `v1/363:candidate/394`

The reference corrupts the author's name as 'P ERDÖS'. The printed masthead is identified in the citation record as P. Erdős, matching the body citation.

### 17. failed · `v1/365:candidate/396`

The author name MICHALEK omits the ł in Michałek. The body and the cited bibliographic evidence both give the correct name. The paper itself is identifiable.

### 18. failed · `v1/366:candidate/397`

The first author's given names have disappeared. The cited paper is by Gary Reid Lawlor and Frank Morgan, as recorded in citations-final.

### 19. unknown · `v1/370:candidate/401`

The journal metadata are consistent. The independent check lacked a SISC receipt, while the drafting report records a journal copy and Theorem 2.1 on printed p. 2298. No current-run receipt resolves the access disclosure.

### 20. failed · `v1/371:candidate/402`

The JACM work and the distinct ECCC report are identifiable, but this entry calls the latter linked and supplies no link. The former direct body citation has also been removed.

### 21. failed · `v1/373:candidate/404`

The journal and report editions are distinguished by year, but no link to the claimed linked ECCC edition appears in the entry or the surviving comparison.

### 22. failed · `v1/378:candidate/409`

The entry drops the L. from L. G. Valiant. The earlier bibliography and citation record distinguish his 1980 negation paper from his 1979 completeness paper.

### 23. unknown · `v1/383:candidate/414`

The author, title and v3 metadata match. The independent ledger records a digest mismatch for the cited HTML, and the packet contains no fresh receipt resolving it.

### 24. failed · `v1/387:candidate/418`

Both logs exist as evidence. Removing the broken links and naming the logs does not fulfill the adjudicated requirement to ship the two accessible supplements. No supplement paths or release bundle are supplied.

### 25. failed · `v1/434:candidate/465`

The construction and application at 924 are correct. The location column gives only 736 for two declarations. That locates thm_alt_fill, while thm_alt_euclidean is at 857 in the same supplied file.

### 26. failed · `v1/-:candidate/467`

coverage.json records 21 intervals in Flat.lean:179–585, including 390–484 and 491–585. These contain the hub geometry and the root proof. The build also compiled Paper.Flat. The supplied Alternative.lean and Curvature.lean expose their namespaces. The candidate's new coverage and namespace disclaimers contradict the frozen files.

### 27. unknown · `v1/-:candidate/469`

The parent fetch failed, but citations-final reports reading Buneman's printed pp. 48–49. The disclosure does not identify the checking run, and there is no candidate-specific receipt.

### 28. unknown · `v1/-:candidate/470`

There is evidence for the publisher's abstract and title record, and for the historical account through Verstraete–Cirac. The packet does not establish a full-copy check of the 1988 article in the current review.

### 29. failed · `v1/-:candidate/472`

The drafting record explicitly says Definition 3.1 was checked in the Springer article, and the parent ledger verifies the Bugár–Vrana citation. The blanket negative disclosure contradicts those records.

### 30. unknown · `v1/-:candidate/473`

The parent verification lacked a journal-copy receipt, while citations-final reports an author-hosted SISC copy and gives printed p. 2298. The note does not distinguish those checks.

### 31. failed · `v1/-:candidate/475`

The note describes TR03-067 as linked, but provides no link. It also combines the journal and report under a single negative disclosure although the drafting record describes reading the report.

### 32. unknown · `v1/-:candidate/476`

The drafting record identifies the publisher's metadata and an author text for Claims 3.3 and 3.5. It does not establish whether that text was the journal edition meant by this disclosure.

### 33. failed · `v1/-:candidate/477`

The parent ledger verifies the direct STOC quotation and citations-final identifies a check in the proceedings scan. The candidate still cites that scan in Context.

### 34. unknown · `v1/-:candidate/478`

The drafting report describes checking equations in the author text, and the parent independent fetch failed. Neither establishes whether the exact JACM edition was checked for this candidate.

### 35. failed · `candidate/133`

The stated norm needs A balanced. Section 7 explicitly assigns the zero vector to unbalanced A, whose sites also belong to I_k.

### 36. failed · `candidate/230`

The entrywise identity is on the endpoint sites. For arbitrary π, Proposition 4(b) prices the grouped tensor π_*T with a functional on I. The pronoun assigns that price to the ungrouped tensor without identifying the sites or pulling back φ.

### 37. failed · `collateral`

The concordance footnote misstates verification coverage for the main proof. In evidence/coverage.json, 21 ranges cover 382 of the 407 lines in Paper/Flat.lean:179–585, including the complete root declaration and proof at lines 491–585. The build log also records a successful build of Paper.Flat.
