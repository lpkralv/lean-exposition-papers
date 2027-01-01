# Source and verification checks

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## Fable round

| Referee query | Live source and disposition |
|---|---|
| Erdős–Surányi, Theorem 7 | The scan of Guiduli’s translation, pp. 191–192, states the threshold of $2^k+1$ inputs for at least $k+1$ primes. The proof uses halving at odd primes and three numbers at $2$. Part I now credits the book for the numerical bound and states its own unit-sign proof separately. [Book scan, p. 191](https://djvu.online/file/IoVlFNuBdeLxd) · [Publisher chapter](https://doi.org/10.1007/978-1-4613-0015-1_6) |
| Sra, Lemma 3.4 | The author’s v4 preprint gives the scalar distance as the square root of $\log((a+b)/(2\sqrt{ab}))$. Equation (3.3) gives the Gamma-integral proof of positive semidefiniteness of entrywise Cauchy powers. Both locators are retained. [Lemma 3.4 and equation (3.3)](https://arxiv.org/pdf/1110.1773v4#page=6) |
| Bhatia–Jain | The journal record gives 20 September 2015. Its PDF gives volume 29, pp. 206–222, March 2016, and discusses the squared-distance characterization on p. 207. Retained both dates and the contextual citation. [Journal record](https://journals.uwyo.edu/index.php/ela/article/view/1495) · [Journal PDF](https://journals.uwyo.edu/index.php/ela/article/download/1495/1495/) |
| Hong, Lemma 2.1 | The lemma states positive semidefiniteness for $(f(\gcd(a_i,a_j)))$ and proves it using a determinant bound. The explicit divisor-incidence expansion in E2 is the exposition’s: for $f=\log$, the coefficient is $\log p$ on prime powers and zero elsewhere. [Author preprint, Lemma 2.1](https://arxiv.org/pdf/0808.3550#page=2) |
| Croot–Elsholtz, Theorem 2 | The author preprint permits prime powers as moduli and bounds the set size when the sieve denominator is positive. The argument bounds the contribution of each nonzero difference by its logarithm. Added Gallagher's original article as historical context. [Theorem 2 and proof](https://ecroot.math.gatech.edu/gallagher.pdf#page=2) · [Gallagher](https://doi.org/10.4064/aa-18-1-77-81) |
| Delsarte–Goethals–Seidel | Theorem 4.3 gives the polynomial bound in terms of the Gegenbauer coefficients. Example 4.5 uses a quadratic with two roots bounding the permitted inner-product interval. It is the method cited in the end note. The paper calculates its own bound in E6. [Journal scan, pp. 368–369](https://www.math.unipd.it/~alvise/PHD_2024/LEZIONI/SPHERE/PDF_SPHERE/DELSARTE%20Spherical%20codes%20and%20designs.pdf#page=6) |
| Heath-Brown, Lemma 6 and (3.9) | Checked both in §3. Lemma 6 gives the local determinant valuation bound, and (3.9) compares that valuation with the real size bound to obtain vanishing. [Author preprint, p. 20](https://arxiv.org/pdf/math/0405392v1#page=20) |
| Salberger, Lemma 1.4 and proof of Theorem 1.2 | The indexed author PDF gives the local determinant divisibility at the lemma and combines divisibilities at multiple primes in the proof. The journal record confirms the publication details. [Lemma 1.4](https://research.chalmers.se/publication/535246/file/535246_Fulltext.pdf#page=8) · [Proof of Theorem 1.2](https://research.chalmers.se/publication/535246/file/535246_Fulltext.pdf#page=11) · [Journal](https://doi.org/10.1112/plms.12508) |
| Cauchy, equation (10) | Cambridge confirms the memoir, reprint and page range. The linked scan exceeded the browser’s size limit and the alternate page view failed. Equation (10), p. 177, is marked as not reverified. C1 cites Krattenthaler’s explicit formula (2.7) and gives its own determinant proof. [Cambridge chapter](https://www.cambridge.org/core/books/abs/oeuvres-completes/memoire-sur-les-fonctions-alternees-et-sur-les-sommes-alternees/31524DAEF99769C7EC05D6845E3B9B76) · [Krattenthaler, (2.7)](https://arxiv.org/pdf/math/9902004v3#page=6) |
| Demmel | The indexed Netlib original confirms §4’s Algorithm 3 for Cauchy-like elimination. Its update is the structured elimination comparison cited in C1. The live direct fetch redirects unsuccessfully, so the check used the index of the original PDF. [Working Note 130, Algorithm 3](https://www.netlib.org/lapack/lawnspdf/lawn130.pdf#page=6) |
| Demmel–Dumitriu–Holtz–Koev | The author PDF confirms §2.3.5, p. 101, and the rank-one displacement update with denominators $d_i-t_j$. With $d_i=b_i$ and $t_j=-b_j$, the denominator takes the sum form used in C1. [Author PDF, p. 101](https://people.eecs.berkeley.edu/~demmel/Demmel_pubs_07_11_final/B15_ActaNumerica08.pdf#page=15) |
| Neukirch, Proposition (3.8) | The scanned original, Ch. II, §3, gives the valuation ring, its units and its unique maximal ideal. The unit argument in C3 applies the proposition to an element congruent to $-1$. [Book scan](https://ru.djvu.online/file/K5bwk36WUzYnx) |
| Shoup, equation (1.10) | The publisher's first-edition excerpt gives the maximum-valuation identity for a finite least common multiple. C4 explains the identity of the product with the lcm in prose. Lean's specification only requires a positive clearing multiple with the stated bound. [Publisher excerpt, p. 9](https://assets.cambridge.org/97805218/51541/excerpt/9780521851541_excerpt.pdf#page=9) |
| Alon–Solymosi | Oxford gives volume year 2023, issue 14 and pp. 12383–12399. The authors’ preprint verifies the restricted off-diagonal theorem and the full sumset corollary cited in the end note. [Publisher](https://doi.org/10.1093/imrn/rnac183) · [Author preprint, §5.1](https://web.math.princeton.edu/~nalon/PDFS/subspacem8.pdf#page=7) |
| OpenWitness | The indexed title is *A paper written from a Lean proof of Erdős #126. Referees wanted.* The index identifies @remainder, post 13118, and 21 November 2026. The post URL was never opened. Only title and bibliographic metadata were used. The identification of the cubic proof comes from the supplied ruling and earlier provenance record. [OpenWitness listing](https://openwitness.net/archive?q=webaudio) |
| JohnVictor36 | The catalogue records the 4 September 2026 posting, the claimed Lean proof and $|A|\le13r^2$ for $|A|>2$. This checks what was claimed. The manuscript neither verifies the proof nor evaluates priority. [Claim record](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_04_johnvictor36) |
| Erdős–Turán and fixed shifts | Page 609 states the expectation $n(k)=O(k^{1+\varepsilon})$ for each $\varepsilon>0$. Inversion with a possibly smaller positive $\varepsilon$ gives the equivalent lower-bound scale in the introduction. Erdős–Stewart–Tijdeman, Theorem 3, p. 49, supplies a shift with at least $\exp((4-\varepsilon)\sqrt{r/\log r})$ positive solutions over the first $r$ primes for sufficiently large $r$. The proof only needs their superpolynomial growth. [Erdős–Turán, p. 609](https://www.renyi.hu/~p_erdos/1934-03.pdf#page=2) · [Erdős–Stewart–Tijdeman, p. 49](https://www.numdam.org/item/CM_1988__66_1_37_0.pdf#page=14) |
| Győry–Stewart–Tijdeman I and Stewart–Tijdeman II | Part I, §4, (13), p. 86, associates to each $a_i+b$ a prime whose full power in the sum is at least $(a_i+b)^{1/w}$, with $w$ the number of allowed primes. Two shifted sums share the prime. The proof then uses their valuations and a linear form in logarithms. C6 uses the prime-power pigeonhole, with reduced denominators and a strict cutoff. The Part II chapter is pp. 83–98 in LMS Lecture Note Series 109 (1986), as checked in the publisher record and author scan. [Part I, §4](https://www.numdam.org/item/CM_1986__59_1_81_0.pdf#page=7) · [Part II, publisher](https://doi.org/10.1017/CBO9780511721304.006) · [Part II, author scan](https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/diophan-anal-1986_0.pdf#page=1) |
| Bhatia and Horn | Bhatia's article is Monthly 113 (2006), 221–235. Horn's is Trans. AMS 136 (1969), 269–286. These are background on infinite divisibility. Sra's equation (3.3) is the pinpoint for the Cauchy Gram integral. [Bhatia](https://doi.org/10.1080/00029890.2006.11920300) · [Horn](https://doi.org/10.1090/S0002-9947-1969-0264736-5) |
| Benchmark paper | §4.2 calls its count of distinct arguments provisional. Appendix B.3 lists $1/8$, $1/3$ and $1/2$. The manuscript attributes the benchmark and the model separately. [§4.2](https://arxiv.org/html/2609.25050v1#S4.SS2) · [Appendix B.3](https://arxiv.org/html/2609.25050v1#A2.SS3) |

The optional new references by Schoenberg (1938), Bombieri–Pila and Győry–Sárközy–Stewart were not needed for the accepted comparisons. The revised text retains the existing Schoenberg citation for the Hilbert-distance fact, the Heath-Brown and Salberger citations for the determinant comparison, and limits its number-theoretic topic to sums.

At archive commit 158bfe26a3c13309613fe997f6f622f4ef3a5c17, the README reports the benchmark Comparator checks under Lean 4.27.0 and describes the later import and toolchain changes. The pinned Comparator configuration imports just the eighth-root proof. The other three modules form the alternate Lake library. The Fable verifier’s source replay used Lean 4.28.0 and reported the standard axioms for all four root and quantitative declarations. The referee also printed the axioms from the compiled modules. [README](https://github.com/tadamcz/erdos126/tree/158bfe26a3c13309613fe997f6f622f4ef3a5c17) · [Formalization metadata](https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/formalization.yaml#L74-L81)

The Fable source replay can be reproduced from this v2 directory with an already-built 4.28.0 Mathlib dependency tree. The command streams each module and its axiom queries to Lean on standard input and writes nothing to the Lean checkout.

~~~bash
set -eo pipefail
archive="${ERDOS126_CHECKOUT:?Set ERDOS126_CHECKOUT to the absolute path of the built archive at 158bfe26}"
lean="$HOME/.elan/toolchains/leanprover--lean4---v4.28.0/bin/lean"
paths=
for package in Cli batteries Qq aesop proofwidgets importGraph LeanSearchClient plausible mathlib; do
  paths="${paths:+$paths:}$archive/.lake/packages/$package/.lake/build/lib/lean"
done
while read -r module theorem; do
  {
    cat "$archive/Erdos126/Resolutions/$module.lean"
    printf '\n#print axioms Erdos126.erdos_126\n#print axioms %s\n' "$theorem"
  } | LEAN_PATH="$paths" "$lean" --stdin
done <<'MODULES'
Erdos126_104usd_15h Erdos126Arithmetic.quadraticBound
Erdos126_132usd_25h E126.positive_card_bound
Erdos126_133usd_17h Erdos126GlobalPolynomial.card_polynomial
Erdos126_81usd_13h Erdos126Adelic.restricted_product_cubic_bound
MODULES
~~~

This round ran the command against the pinned checkout. All four modules elaborated successfully and all eight printed declarations depended only on `propext`, `Classical.choice` and `Quot.sound`. The Lean checkout status was clean afterward.
