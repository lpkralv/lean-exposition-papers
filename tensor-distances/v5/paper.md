# A flatness alternative for tensor prices

> **Exposition only.** The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Comparisons with earlier work concern the source argument and make no claim of priority. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Wire prices record the cost of sending a shared index between two tensor legs. The question is what geometry these costs can realize over an arbitrary field \(K\). Theorem D.2 of the source gives an alternative: either every finite Euclidean configuration is realized by prices over \(K\), or at some size \(m\ge2\) all prices over \(K\) obey a uniform strict improvement of an averaged inequality on binary matrices. One fact carries the proof and needs no hypothesis on \(K\). Every price extends to a complete nonpositively curved space whose entire metric is again a price. That space is used twice, first to bound rank averages and then to fill the cubes that appear when the bound is attained.

Strassen characterized asymptotic restriction by spectral points [S1]†. Flattening ranks satisfy the classical spectral-point axioms [S12]†. Christandl, Vrana and Zuiddam give a partial precedent for the price construction. Their graph tensors put a wire on each edge and use flattenings to obtain cut bounds [S2]†. Here each approximation to a price uses one scaled spectral evaluation across all pairs. The quantum functionals of Christandl, Vrana and Zuiddam are constructed over the complex numbers [S3]†. Alman, Li and Pratt prove that Strassen’s upper support functionals with parameters on the edges of the weight triangle are spectral points over arbitrary fields and describe them as the first explicit nontrivial examples over arbitrary fields [S4]†. The argument below requires no particular explicit spectral point. It uses only the axioms, which is why it runs over every field. The metric type theorem of Bourgain, Milman and Wolfson gives a partial precedent for the alternative. A space with no BMW type \(p>1\) contains Hamming cubes with distortion arbitrarily close to one [S5]†. Here failure of uniform rank contraction yields isometric solid Euclidean cubes. The dagger is explained under Notation.

A tensor on a finite set \(I\) has finite coordinate spaces over \(K\) at its legs. Write \(S\preceq T\) if a product of local linear maps sends \(T\) to \(S\). A finite family \((T_j)\) covers \(S\) if \(S=\sum_j S_j\) in its coordinate spaces with \(S_j\preceq T_j\). The spectral points used here are functions \(F\) on tensors on \(I\) satisfying
\[
 F\ge0,\quad F(1)=1,\quad F(T\otimes U)=F(T)F(U),\quad
 F(S)\le\sum_j F(T_j)\text{ for each cover}.
\]
Here \(1\) is the one-dimensional unit and the product is legwise. The cover axiom encodes restriction monotonicity and subadditivity under sums. Write \(W_\nu(x,y)\) for the \(\nu\)-dimensional equality tensor \(\sum_{i=1}^\nu e_i\otimes e_i\) on ends \(x,y\), with one-dimensional spaces elsewhere. Ends assigned to the same leg are grouped by tensor product. Set
\[
 e_F(x,y)=\log_2 F(W_2(x,y)),\qquad
 \mathcal P_K(I)=\overline{\{c e_F:c\ge0,\ F\text{ spectral on }I\}} .
\]
The closure uses the finite coordinate topology. Each generator uses a single spectral point. On any set \(Y\), a function \(w:Y^2\to\mathbb R\) is a **price** over \(K\) if \(\big(w(f(i),f(j))\big)_{i,j=1}^n\in\mathcal P_K(\{1,\ldots,n\})\) for every \(n\ge0\) and map \(f:\{1,\ldots,n\}\to Y\). Repetitions are allowed.

Put \(\mathcal M_m=\operatorname{Mat}_{m\times m}(\mathbb F_2)\). For \(0\le r\le m\) define
\[
 M_r(w)=\mathbb E_{a,\ \operatorname{rank}U=r} w(a,a+U)^2.
\]
The base \(a\) and increment \(U\) are independent and uniform on their indicated sets. Call \(K\) **flat** if
\[
 \forall k\ge0,\ \forall V\text{ finite},\ \forall \xi:V\to\mathbb R^k,\qquad
 (v,v')\longmapsto\|\xi(v)-\xi(v')\|_2\text{ is a price over }K.
\]
Finiteness bounds the coordinates for rescaling into a cube, and the price condition allows repeated points.

Call \(K\) **contracting** if
\[
 \exists m\ge2,\ \exists s\ge1,\ s^2<m,\qquad
 \forall w\text{ a price over }K\text{ on }\mathcal M_m,\quad
 \sqrt{M_m(w)}\le s\sqrt{M_1(w)}.
\]
The size and improvement are uniform over prices. The general rank bound gives \(s=\sqrt m\), so the strict inequality asks for a genuine improvement. The lower endpoint loses no improvement, since any smaller factor also gives the bound with \(s=1\). The condition \(m\ge2\) makes \(1<\sqrt m\) and admits the trial factors \(\sqrt{m-1/(n+1)}\).

Three usages differ from the standard ones. First, in Strassen's theory a spectral point is a monotone functional that is additive on direct sums, multiplicative, and normalized on diagonal tensors [S6]†. Here the term means any function with the four displayed properties. Subadditivity over covers takes the place of monotonicity and additivity, and only the one-dimensional unit is normalized. A sum of tensors is a restriction of their direct sum, so a monotone additive functional satisfies the cover axiom and the class used here is at least as large. That remark is not used below. Second, \(\mathcal P_K(I)\) is closed under nonnegative scaling and under limits, but its generators are never added. It should not be read as a convex cone: the section on simpler approaches shows that a sum of two cut functions fails an inequality that every price satisfies. Third, flat and contracting are properties of the field. Flat does not mean equality in the midpoint inequality for every triple, the usual sense for a Hadamard space [S7]†, and the test matrices have entries in \(\mathbb F_2\) whatever \(K\) is. A price is in general a pseudometric, and it may vanish between distinct labels.

Most of the paper does not depend on which branch holds. For every field and every price, random placement adds labels without moving old distances (Proposition 1), a crossed pair of wires can be routed across two cuts under one quadratic budget (Proposition 2), stable lattice lengths obey the parallelogram law (Proposition 3), midpoints satisfy the squared midpoint inequality (Proposition 4), and the completion is still priced (Proposition 5). The bound \(M_r\le rM_1\) of Proposition 6 holds for every price, so \(s=\sqrt m\) always works and contraction asks for a strict improvement. Proposition 7 is linear algebra over \(\mathbb F_2\), and Proposition 9 holds in every complete space with the midpoint inequality. Failure of contraction is used at one point only, to produce prices attaining \(M_m=mM_1\). Proposition 8 describes those prices in size \(m\ge3\).

Beyond the results cited above, the proof supplies four things. The first is a proof of Proposition 5 from the price axioms, which makes nonpositive curvature available without a Hilbert embedding. The second is the joint estimate of Proposition 2. Khoruzhii’s integral crossing lemma already splits the crossed identity into terms that each factor across one of the two cuts, using subset states graded by half-odd-integer energies whose cumulative log count grows like the square root of the energy cutoff [S8]†. Proposition 2 instead bounds both flattening ranks of every coefficient of one integer polynomial, at complementary degrees, and lets a spectral point select one coefficient for both cuts. Since the coefficients sum to the crossed identity at \(X=1\), subadditivity guarantees a coefficient with spectral value at least that of the crossed identity divided by the number of coefficients.

The third is the equality analysis of the rank bound, where exchange of row and column factors and a reflection force squared distance to equal rank. The fourth is the filling of the resulting cube inside a space whose metric is a price. With extremal configurations available in arbitrarily large sizes, this construction realizes every finite Euclidean configuration. The section on the role of the alternative compares each step with its nearest classical argument.

The same coefficient field determines the spectral evaluations and prices in both branches. The integral crossing identities specialize to that field, while the separate binary matrix test supplies characteristic-two cancellation.
> **Theorem.** For every field \(K\), \(K\) is flat or \(K\) is contracting.



## Proof in outline

**The obstacle.** Two natural direct approaches run into difficulties. Flatness would be immediate if prices could be added, because Euclidean distances are nonnegative combinations of cut functions and cut functions are prices. But a price is a limit of single scaled spectral evaluations, and the sum of the two coordinate cuts of a square already violates an inequality that every price satisfies: it would need \(8\le4\). Contraction would be immediate if prices were Hilbert distances, because Fourier analysis on \(\mathcal M_m\) then gives strict rank contraction, with ratio \(3/2<2\) at \(m=2\). The Fourier proof needs nonnegative weights from a Hilbert space embedding, which we cannot assume for prices. Estimates of this kind can fail for curved targets. The nonlinear spectral gap of a graph equals the linear one when the target is a Hilbert space, whereas Kondo constructed one complete CAT(0) target in which the gaps of a sequence of expanders tend to zero, as reported by Kondo and Toyoda [S9]†.

**The idea.** Curvature replaces the missing linear structure. We extend each price, after identifying labels at zero distance, to the full metric of a complete space satisfying the Bruhat–Tits squared midpoint inequality (CN) [S10]†. This says each pair \(x,y\) has a midpoint \(b_0\) such that, for every \(z\),
\[
 d(z,b_0)^2\le\tfrac12[d(z,x)^2+d(z,y)^2]-\tfrac14 d(x,y)^2.
\]
The distance of the whole space is still a price (Proposition 5). This one space is used twice. As a source of inequalities it gives the bound \(M_r\le rM_1\), and contraction is a uniform strict improvement of that bound at top rank for some size \(m\ge2\). As a source of points it provides the segments that fill the cubes obtained from equality in the bound. If no such improvement holds, the proof obtains equality with \(M_1=1\) at every size \(m\ge2\) and deduces flatness.

1. **A sharp inequality (Proposition 6, Section 3).** The rank averages need a four-point inequality with a tractable equality case. In a CN space the squared diagonals of a quadrangle sum to at most the squared sides. In binary matrix space put disjoint increments \(U,V\) in the same frame, obtained by independent changes of row and column basis, and average the quadrangle defect of \(a,a+U,a+U+V,a+V\). In characteristic two both diagonals have increment \(U+V\). If the ranks are \(i,j\), the expectation of the defect is \(2(M_i+M_j-M_{i+j})\ge0\). Thus \(M_r\le rM_1\). This supplies what the next step needs, namely a bound whose constant \(\sqrt m\) is exactly the one contraction must beat and whose slack is an average of terms of one sign. Without contraction, normalize \(M_1=1\) and take a compact limit in each fixed size to get \(M_m=m\). The rank bound forces \(M_r=r\) and every individual framed defect vanishes, for the price itself and not for an average of it. Bourgain, Milman and Wolfson normalize squared edge sums and extract subcubes with quantitative distortion bounds in their metric type theorem [S11]†. Here compactness at each fixed size gives exact equality.
2. **Rigidity (Propositions 7 and 8, Section 4).** Equality gives equal opposite edges but allows skew squares. Matrix space has what a Hamming cube lacks. A rank-two step has several decompositions, for example
   \[
    E_{11}+E_{22}=e_1(e_1+e_2)^{\mathsf T}+(e_1+e_2)e_2^{\mathsf T},
   \]
   so by changing the row and column bases we can compare different decompositions of a rank-two step. For three independent axes, additivity makes the mixed term (half the excess of the squared cost of the sum over the two squared step costs, all at the same base) of a two-axis sum against the third axis twice the common rank-one mixed value. Translating by the two axes in succession preserves that value, while reflecting across their sum negates the doubled value. It vanishes. The same exchange equalizes edge lengths, yielding \(w(a,a+U)^2=\operatorname{rank}U\). The next step receives an exact metric on vertices.
3. **Filling (Proposition 9, Section 5).** Diagonal matrices give all vertices of a Euclidean cube. Vertices cannot give every Euclidean configuration, since their squared distances satisfy the triangle inequality, so interior points are needed and they must be priced. The space of Proposition 5 has both properties. The squared midpoint inequality and equality for endpoint rectangles give exact cross-distances \(d(a_s,b_t)^2=\sigma+(s-t)^2\) on parallel segments whose corresponding endpoints are at squared distance \(\sigma\). Fill one coordinate at a time in the priced space, then translate and scale any prescribed finite configuration into the cube. The Euclidean realization is the bridge from failure of contraction to flatness, and the dimension can be chosen afresh for each finite configuration.
4. **Why the curved space exists (Propositions 1 to 5, Sections 6 to 10).** Random placement adds midpoint terms and preserves all old distances. It gives \(d(z,b_0)\le\frac12[d(z,x)+d(z,y)]\) and no negative term. The negative term comes from the crossed equality tensor \([a=c][b=d]\). Write \(\Psi\) for the raw block determinant and let a bar swap the two lists of a word. Each word lists two equally large finite subsets of nonnegative integers, in increasing order. Its energy adds the weights \(2i+1\) of the indices \(i\) in both lists. For a common sign \(\varepsilon\), the integer polynomial tensor \(T(X;a,b,c,d)=\varepsilon\Psi(X;a,b,\bar c,\bar d)\) equals the crossed equality tensor at \(X=1\). When \(a,c\) have energy \(e_1\) and \(b,d\) have energy \(e_2\), put \(H=2(e_1+e_2)\). The reflection identity for \(T\) is
   \[
    X^H T(X^{-1};a,b,c,d)=T(X;a,\bar d,c,\bar b).
   \]
   This exchange of legs and swaps of lists interchange the two cuts of \(T\) and pair degrees \(N\) and \(H-N\) about \(H/2\). For the first cut, expand the off-diagonal blocks into modes weighted by \(X^{2i+1}\). The determinant has a term only when the selections in the two directions have equal cardinality, because otherwise supported columns cannot match all the rows. Each surviving selection factors across that cut. A product contributes to degree \(N\) in at most \(N+1\) splits of the degree between its two factors. The coefficient of degree \(N\) therefore has flattening rank at most \((N+1)\mathcal C(N)\) on one cut and \((H-N+1)\mathcal C(H-N)\) on the other, where \(\mathcal C(N)\) counts balanced selections through degree \(N\) and \(\log\mathcal C(N)\) grows like \(\sqrt N\).

   For wire weights \(p,q\ge0\), choose the two alphabets from classes of fixed size and energy at most \(\lfloor p^2n\rfloor,\lfloor q^2n\rfloor\), respectively. Taking the largest class at each cutoff loses only a polynomial factor in the count, so the normalized log alphabet sizes approach \(p,q\). After dividing log ranks by \(\kappa\sqrt n\), where \(\kappa\) is the square-root growth constant, the logarithmic rank bounds on the two central wires are at most \(\sqrt{(H-N)/n}\) and \(\sqrt{N/n}\) up to errors tending to zero. At each scale the sum of the squares of the two leading bounds is \(H/n\le2(p^2+q^2)\), so any joint subsequential limit of the normalized costs satisfies the same uniform upper bound \(2(p^2+q^2)\). At \(X=1\) the polynomial evaluates to the product of the two alphabet wires. The spectral cover bound gives a coefficient with value at least the product value divided by \(H+1\). This selection works for both cuts, so a single pair of limiting central costs \(r,l\) obeys \(r^2+l^2\le2(p^2+q^2)\).

   Averaging the resulting eight-point inequality and taking stable lengths (limits of averaged displacement per step along large integer multiples) gives a parallelogram law on lattice increments. On a tilted fan of subdivided segments, this converts first-order shortening into the negative midpoint term. Formal midpoints and completion finish Proposition 5.

**Model calculation.** Assume Proposition 5 and that \(K\) is not contracting. In size three, absence of contraction gives normalized prices with \(M_3>3-1/(n+1)\). In the limit \(3=M_3\le1+M_2\le3\). Both the \(1+1\) and \(1+2\) defects average to zero and have one sign, so every transverse square of those shapes, with independent column spaces and independent row spaces for its two increments, is an equality square and its opposite sides agree. Exchange gives one mixed value \(\lambda(a)\) for all transverse rank-one pairs at a base \(a\). Translating by \(E_{11}+E_{22}\) preserves \(\lambda(a)\) and negates \(2\lambda(a)\), so \(\lambda(a)=0\). A second exchange and symmetry make every edge square one. The three coordinate edge squares are one and the mixed terms between disjoint coordinate blocks vanish, so the eight diagonal matrices are the vertices of a unit cube, and the segment identity gives squared distance \(\sum_i(s_i-t_i)^2\) between filled points. Filling gives the midpoint of the first edge at squared distances \(1/4,1/4,5/4\) from \(0,e_1,e_2\). Scaling by two realizes distances \(1,1,\sqrt5\) from \((1,0)\) to \((0,0),(2,0),(0,2)\). In general the same identities hold at every size \(m\ge\max(3,k)\), and one pulls back from the cube and scales by \(2R\), where \(R\) bounds the coordinates.

**How the parts yield the Theorem.** If contraction holds, the second branch applies directly. Otherwise part 1 gives a normalized saturating price at every size \(m\ge2\), part 2 gives its rank metric for every \(m\ge3\), and part 3 turns that metric into every finite Euclidean configuration, each time inside the space of part 4. The proof closes Section 5. The propositions are numbered in order of logical dependence, with 1 to 5 building the space and 6 to 9 supplying the rank bound, rigidity and cube filling used to prove the alternative. The sections take the use first, and Proposition 5 is their only input from the second half.

∎



## Notation

| Symbol | Meaning |
| --- | --- |
| \(K\) | Field of the tensors |
| \(W_\nu(x,y)\), \(e_F\) | Equality wire of dimension \(\nu\), binary logarithmic wire price |
| \(w,d\) | Prices, or distances where the space is specified |
| \(\mathcal M_m,M_r\) | Binary matrix test space, squared rank average |
| \(E_{ij},e_i\) | Matrix units and standard basis vectors (outline and Sections 3 to 5) |
| \(X(P,Q,S)\) | The matrix \(P\operatorname{diag}(1_S)Q\) in the frame \(P,Q\) (Sections 3 and 4) |

A dagger (†) marks an individual claim from or compared with other work outside the formal check. Worked examples, illustrative calculations, failed shortcuts and informal motivation are unmarked. A square (∎) on its own line ends a proof. The closing section specifies the scope of checking.

## 1. What every price satisfies



Before either half of the argument, we record what follows from the definition of a price alone. The third fact below makes every price a pseudometric and lets prices be pulled back and rescaled. The first two facts and the fourth are the tensor calculus of wires on repeated and regrouped labels, needed when spectral points are built and evaluated in Sections 6 and 7. The fifth supplies the compactness used in Sections 3 and 6 and the averaging tools of Section 8. Nothing here depends on the case split of the Theorem.



- **Regrouping.** Proof sketch. A regrouped equality tensor depends up to mutual restriction only on the image of the leg map. Factor through the common image by a surjection followed by inclusion. This handles repeated labels, with mismatches inside a fiber killed by the local diagonal test and mismatches across fibers killed by the original equality tensor.
- **Trees and wires.** Proof sketch. A connected tree of wire factors restricts to the equality tensor on its terminal labels. In the coordinate formula constant labels survive with coefficient one, and any nonconstant labeling has a disagreeing edge by connectivity. The three-vertex path supplies the triangle inequality for wire exponents.
- **Pseudometrics and closure.** Proof sketch. On lists of sizes one, two and three, the diagonal, sign, symmetry and triangle tests hold for a scaled spectral price and hence for its closure by closedness of each finite inequality. Pullback and nonnegative scaling preserve the price condition. Thus every price is a pseudometric.
- **Positive dimensions.** Proof sketch. For a leg map \(\pi\) into a nonempty set of legs, write \(U_d^\pi\) for the regrouped dimension-\(d\) equality tensor, and then \(F(U_d^\pi)=d^{\log_2 F(U_2^\pi)}\) for \(d\ge1\). For wires the exponent lies in \([0,1]\), by restriction bounds between the unit and the rank bound. The tensor tree argument works in any positive dimension, although binary wires suffice to test its exponent consequences.
- **Compactness and stable averages.** Proof sketch. Closed bounded coordinate boxes are compact by Tychonoff’s theorem. Bounded real averages admit a common ultrafilter limit. Cauchy–Schwarz gives the RMS product bound, and Fekete's subadditive lemma gives the stable-length formula.

**Example.** Split \(I\) into two nonempty parts and let \(F(T)\) be the rank of the matrix obtained from \(T\) by grouping the legs in each part. Rank is nonnegative, equals one on the unit, is multiplicative under Kronecker products, does not increase under linear maps on either side, and is subadditive under sums. So \(F\) has the four properties. On \(W_2(x,y)\) the rank is \(2\) if the split separates \(x\) from \(y\) and \(1\) otherwise, so \(e_F\) is the cut function of the split. Prices are therefore not all zero, and cut functions are the simplest ones. On three labels with \(x\) alone on one side, \(e_F(x,y)=e_F(x,z)=1\) and \(e_F(y,z)=0\). A price can vanish between distinct labels, which is why Proposition 5 has to identify labels at zero distance. For a bipartition into two nonempty parts, flattening a tensor direct sum gives a block-diagonal matrix, so the ranks add as required by Strassen’s spectral-point axioms [S12]†.

## 2. One curved space, used twice



This section states the hinge of the paper. It needs only the definition of a price. Sections 3 to 5 use it as a black box, Section 3 for an inequality valid in the space and Section 5 for the points of the space. Its proof occupies Sections 6 to 10 and uses nothing from Sections 3 to 5, so the order of reading is free.



> **Proposition 5.** Every price \(w\) on a set \(Y\) has a distance-preserving map into a complete metric space whose distance is a price and which satisfies the CN midpoint condition. This condition says that for every \(x,y\) there is \(b\) such that, for every \(z\),
> \[
> d(z,b)^2\le [d(z,x)^2+d(z,y)^2]/2-d(x,y)^2/4.
> \]
> The map can identify labels at zero distance.

The proof is in Section 10. The clause that the distance of the space is itself a price is what Section 5 uses. An embedding into some nonpositively curved space would not serve, because both the vertices and the interior points must inherit a price.

**Remark.** The unique midpoint follows by testing the inequality at any other midpoint. Dyadic iteration gives a segment, with the same squared interpolation inequality at all parameters by continuity. A complete space with this condition is the midpoint formulation used here for CAT(0) geometry.

**Example.** Take four points with \(d(x,y)=2\) and \(b\) at distance one from \(x\) and from \(y\). In the Euclidean plane with \(x,y=(\mp1,0)\), \(b=(0,0)\) and \(z=(0,1)\), both sides of the inequality equal one, so CN is sharp there. If \(x,y,z\) are the leaves and \(b\) the centre of a tripod with unit legs, the left side is \(1\) and the right side is \((4+4)/2-1=3\). With the coordinates of the Euclidean case and the sup norm, the left side is \(1\) and the right side is \((1+1)/2-1=0\). By Proposition 4 this last four-point metric is not a price over any field, although it is a metric. The proposition therefore constrains four labels already, and the constraint is the negative quarter term: without it the sup-norm configuration would pass.

## 3. Averaging defects: the sharp rank inequality



The space of Proposition 5 gives a nonnegative quadrangle defect for each matrix frame. Here we average defects, not distances. The result is a bound for all prices and, when the bound saturates, an exact equality on each frame for the original price. From earlier sections we take Proposition 5 and the compactness of Section 1. Section 4 receives the extremal prices and their equality quadrangles. Failure of contraction enters the paper only through the last paragraph of the proof.



For invertible binary matrices \(P,Q\) and \(S\subseteq\{1,\ldots,m\}\), put \(X(P,Q,S)=P\operatorname{diag}(1_S)Q\). Call a family of increments transverse when its column spaces form a direct sum and its row spaces separately form a direct sum.

> **Proposition 6.** For every finite family \((U_j)\) in \(\mathcal M_m\), transversality is equivalent to a representation \(U_j=X(P,Q,S_j)\) with common invertible \(P,Q\) and pairwise disjoint subsets \(S_j\). For every price \(w\) on \(\mathcal M_m\), \(M_{i+j}\le M_i+M_j\) for \(i+j\le m\), and \(M_r\le rM_1\) for \(0\le r\le m\).
>
> Call a price extremal if \(M_1=1\) and \(M_m=m\). Every extremal price has \(M_r=r\) for all \(0\le r\le m\), and every transverse pair has zero squared quadrangle defect at every base. If \(K\) is noncontracting, an extremal price exists in each size \(m\ge2\).

**Proof.** Take rank factorizations of the increments and concatenate their independent columns and independent rows separately. Complete each concatenation to a basis, assigning the same index block to a given increment on both sides. This is possible since the sum of their ranks is at most \(m\). Conversely disjoint coordinate blocks and two basis changes give direct sums on both sides. The proof handles finite families of any size, including the pairs and triples used below. The outer products matter: a single vector factor, or two steps sharing a column, cannot give the required rank-two sum. In two independent row and column directions one can replace the axes, for example
\[
 E_{11}+E_{22}=e_1(e_1+e_2)^{\mathsf T}+(e_1+e_2)e_2^{\mathsf T},
\]
where the two copies of \(E_{12}\) cancel. Both pairs of factors are still independent.

Map the price isometrically into the space of Proposition 5. For the cyclic vertices \(x,y,v,u\) of a quadrangle in that priced CN space, let \(c\) bisect \(xv\). For the Berg–Nikolaev squared quadrangle inequality, as presented by Sato [S13]†, first bound \(d(y,u)^2\) by \((d(y,c)+d(u,c))^2\le2d(y,c)^2+2d(u,c)^2\). The two CN bounds on the right, one for \(y\) and one for \(u\), supply the four squared sides less \(d(x,v)^2\), so \(d(x,v)^2+d(y,u)^2\) is at most the sum of the four squared sides and the quadrangle defect, the sum of squared sides minus the sum of squared diagonals, is nonnegative. At equality the distances from \(c\) to \(y,u\) are equal and sum to \(d(y,u)\), so \(c\) is the other midpoint as well. Reversing the argument makes the CN bounds equalities at every vertex. At each vertex its two adjacent edge squares thus sum to half the sum of both diagonal squares. Subtract adjacent sums to get equality of opposite edges.

The averaging is an Enflo-type diagonal-versus-edge comparison [S22]†. Here the row and column frames let it sample every transverse pair. Choose fixed disjoint \(S,T\) of sizes \(i,j\). The uniform independent frame \(P,Q\) makes \(X(P,Q,S)\), \(X(P,Q,T)\), and their sum uniform in their respective rank orbits, by transitivity and equal fiber sizes. Translations of the uniform base \(a\) preserve that distribution conditional on the frame. The two diagonals of \(a,a+U,a+U+V,a+V\) have the same increment because the characteristic is two. The average of its defect is \(2(M_i+M_j-M_{i+j})\). It is nonnegative, giving the bound. At rank zero the distance is to the base itself; iterating the rank-one step proves \(M_r\le rM_1\).

The normalization \(M_1=1\) fixes scale, and \(M_m=m\) imposes saturation. Zero and arbitrary rescalings would otherwise satisfy the scale-free saturation equation. For an extremal price subadditivity gives \(m\le M_r+M_{m-r}\le m\), so both rank bounds are sharp. The mean defect vanishes and each frame and base has strictly positive mass; thus each defect vanishes.

If there is no contraction, take \(s_n=\sqrt{m-1/(n+1)}\) for \(n\ge0\). Each \(s_n\ge1\) and \(s_n^2<m\). A violating price has \(M_1>0\) since otherwise the rank bound would give \(M_m=0\). Scale its distances by \(M_1^{-1/2}\), obtaining \(M_m>m-1/(n+1)\) at \(M_1=1\). There are \(c_m=2^{m^2}(2^m-1)^2\) directed rank-one steps. Each square is bounded by their total \(c_m\), and any displacement has a decomposition into at most \(m\) such steps. Hence all coordinates lie in \([0,m\sqrt{c_m}]\). This controls individual edges by the sum, not by an individual RMS. Take a compact limit at fixed \(m\); the rank averages are continuous finite sums and the limit has \(M_1=1,M_m=m\).

∎

**Optional remarks.** Any positive deficits tending to zero for which \(s_n^2=m-\text{deficit}\ge1\) suffice.

**Example.** At \(m=3\), take \(S=\{1\}\) and \(T=\{2,3\}\). In the identity frame the increments have ranks one and two and the sum has rank three. The expected defect of this shape is \(2(1+M_2-3)\) for an extremal price. Nonnegativity and \(M_2\le2\) force it to vanish, so the defect is zero also at the identity frame and every base, even though the price has not been averaged.

## 4. Rigidity at saturation: exchange and reflection



The equality quadrangles of Proposition 6 permit a nonzero skew term at first. To make a cube rigid, each pair of binary steps should have several decompositions. On a Hamming cube it has one. Replacing the coordinate vector \(e_i\) by the matrix unit \(E_{ii}\) and allowing independent row and column changes gives more: \(E_{22}+E_{33}=e_2(e_2+e_3)^{\mathsf T}+(e_2+e_3)e_3^{\mathsf T}\) is a second decomposition of the same step, with \(E_{11}\) held fixed. A transverse triple compares decompositions of the same displacement, and basis exchange connects increments that cannot themselves be used together in a triple (Proposition 7). Axis exchange then identifies the mixed term for all transverse rank-one pairs at a base, and cubical diagonal identities compare its behaviour under translation in one direction and in the sum of two directions (Proposition 8). The input is Proposition 6. The output, squared distance equal to rank for every extremal price, is the vertex metric that Section 5 fills.



> **Proposition 7.** Let \(W\in\mathcal M_m\) have rank at most \(m-2\). Suppose \(\Phi:\mathcal M_m\to\mathbb R\) satisfies \(\Phi(V_1+V_2)=\Phi(V_1)+\Phi(V_2)\) whenever \(W,V_1,V_2\) are transverse. Then \(\Phi\) is constant on rank-one increments transverse to \(W\). For any two rank-one increments in size \(m\ge3\), there is a rank-one increment transverse to each separately.

**Proof.** Work in the column and row quotients by the corresponding spaces of \(W\). For \(u,v\) independent in the column quotient and \(x,y\) independent in the row quotient, compare \(ux^{\mathsf T}+vy^{\mathsf T}\) with \(u(x+y)^{\mathsf T}+(u+v)y^{\mathsf T}\). Each pair is transverse with \(W\). By additivity,
\[
 \Phi(ux^{\mathsf T})-\Phi(u(x+y)^{\mathsf T})
 =\Phi((u+v)y^{\mathsf T})-\Phi(vy^{\mathsf T}).
\]
Replacing \(x\) by \(x+y\) reverses the left side and leaves the right side fixed. Both vanish over \(\mathbb R\). This compares two row factors with distinct nonzero quotient classes, by taking their sum as \(y\). If their quotient classes coincide, use a third direction outside that line. The quotient dimension at least two supplies both the intermediate direction and the independent companion at each exchange. Transpose to change columns and hence connect arbitrary admissible pairs. With quotient dimension one no transverse triple of this form exists.

For the common partner, choose its column outside the sum of the two one-dimensional column spaces and its row outside the corresponding row sum. Both sums have dimension at most two. Their outer product has the desired transversality.

∎

**Optional remarks.** For the common-partner assertion alone, size two suffices: two lines in \(\mathbb F_2^2\) cover at most three vectors, so one can avoid their union on each side.

**Example.** Fix \(W=E_{11}\) in size three. The steps \(E_{22}\) and \(E_{22}+E_{21}\) both have column factor \(e_2\), and their row factors \(e_2\) and \(e_2+e_1\) have the same class modulo the row of \(W\). Use \(E_{23}\) as the intermediate step. Its row factor \(e_3\) has a distinct nonzero quotient class from each of the other two factors, so the two exchanges identify all three \(\Phi\)-values. The intermediate direction lets the argument change a row factor by a vector in the row of \(W\).

Proposition 7 is applied twice in what follows, first to a mixed term with one argument frozen and then to the squared length itself.

> **Proposition 8.** For an extremal price in size \(m\ge3\), every base \(a\) and frame \(P,Q\) satisfy
> \[
> w(a,a+X(P,Q,S))^2=\sum_{i\in S} w(a,a+X(P,Q,\{i\}))^2
> \quad(S\subseteq\{1,\ldots,m\}).
> \]
> In fact \(w(a,a+U)^2=\operatorname{rank}U\) for every \(a,U\).

**Proof.** Define \(q_a(U)=w(a,a+U)^2\) and \(2B_a(U,V)=q_a(U+V)-q_a(U)-q_a(V)\). For transverse pairs, opposite-side equality transports \(q_a(U)\) across \(V\); zero defect then gives \(B_{a+U}(U,V)=-B_a(U,V)\). To see additivity on a transverse triple \(U,V,W\), write \(D_0,D_U,D_V,D_W\) for the four long diagonal squares of its binary cube, indexed by starting offsets. Put \(Q_0=q_a(U)+q_a(V)+q_a(W)\). Applying the equality square for \(U,V+W\) gives \(D_0+D_U=2Q_0+4B_a(V,W)\); using the parallel square at offset \(V\) gives \(D_V+D_W=2Q_0-4B_a(V,W)\). Thus the total is \(4Q_0\). Sum the three pair equations containing \(D_0\) and subtract the total to get \(D_0=Q_0+2\sum B_a\), where the sum runs over the three pairs. Hence \(B_a(U,V+W)=B_a(U,V)+B_a(U,W)\).

For fixed rank-one \(U\), apply Proposition 7 with \(\Phi=B_a(U,\cdot)\), then use symmetry and the common partner to connect any two transverse rank-one pairs. Write their common value \(\lambda(a)\). Translation by each of two independent coordinate steps \(U,V\) reverses this value, so translation by \(U+V\) preserves it. With a third transverse direction \(W\), additivity gives \(B_a(U+V,W)=2\lambda(a)\). Reflection across \(U+V\) negates this doubled value, forcing \(4\lambda(a)=0\). The same additivity gives vanishing for a singleton against any complementary sum in its frame by induction. The mixed difference then gives precisely the desired addition of squared lengths. With a zero increment the two remaining square terms cancel and the empty sum starts at \(q_a(0)=0\).

Apply Proposition 7 with \(W=0\) and \(\Phi=q_a\), whose required additivity on transverse pairs of arbitrary ranks now follows by the frame formula. All rank-one steps at a given base have one value. Along any rank-one edge, symmetry shows the bases at its endpoints have the same value, and such steps generate the space. Normalization makes this value one. Choose a frame for \(U\) to conclude.

∎

**Remark.** The use of a third independent axis gives the uniform dimension assumption \(m\ge3\).

**Example.** In size three, keep \(E_{11}\) fixed. On axes 2 and 3 the exchange takes \(E_{22}\) to \(E_{22}+E_{23}\) and equates its difference of \(\Phi\)-values to that of \(E_{33}+E_{23}\) and \(E_{33}\). The second exchange returns the row factor to its original value and reverses just the first difference. All pairs used are independent modulo the first axis, so the equality really forces this difference to vanish.

## 5. Filling the cube inside the price



Rank rigidity gives the vertex distances on a diagonal binary cube. Proposition 5 gives an ambient price with room for segments. Strong convexity constructs the interpolation points as two-point barycenters. We then need exact distances between two interpolating segments, since the next coordinate requires the four endpoint distances supplied by the preceding stage. With the solid cube in hand the Theorem follows, and its proof closes the section. This is the second use of the curved space and the place where its being priced matters.



> **Strong convexity.** In a complete CN space, if \(C\) is nonempty, closed and midpoint convex, and \(\Theta\ge0\) is continuous with midpoint deficit at least \(c\,d(x,y)^2/4\) on \(C\), \(c>0\), it attains a minimum at \(b\in C\),
>
> \[
> \Theta(y)\ge\Theta(b)+c d(y,b)^2\qquad(y\in C).
> \]

**Proof.** The midpoint loss forces near minimizers with error \(1/(N+1)<c\varepsilon^2/4\) to lie within \(\varepsilon\), giving a convergent minimizing sequence. Substituting the bound with coefficient \(c(1-2^{-j})\) at the midpoint of \(b,y\) raises the coefficient to \(c(1-2^{-j-1})\), starting at zero by minimality. A single midpoint comparison gives only \(c/2\).

∎

> **Proposition 9.** In a complete CN space, let two segments of length one have endpoints \(x,u\) and \(y,v\), with \(d(x,y)^2=d(u,v)^2=\sigma\) and \(d(x,v)^2=d(u,y)^2=\sigma+1\). At parameters \(s,t\in[0,1]\), the segment points \(a_s,b_t\) satisfy \(d(a_s,b_t)^2=\sigma+(s-t)^2\). Consequently an isometric copy of the vertices of a Euclidean unit cube in such a space extends to an isometric copy of the solid cube.

**Proof.** First construct the interpolation point by minimizing a weighted sum of two squared distances. Then derive the four-term bound and split its equality on the full rectangle to obtain the interior distances.

For \(s\in[0,1]\), put \(\Theta(z)=(1-s)d(z,x)^2+s d(z,u)^2\). Applying CN to each summand shows that \(\Theta\) has midpoint deficit at least a quarter of the squared separation, since its weights sum to one. The strong-convexity principle above gives a minimizer \(a_s\) with \(\Theta(z)\ge\Theta(a_s)+d(z,a_s)^2\). To see its endpoint distances, put \(\rho=d(a_s,x)\) and \(\rho'=d(a_s,u)\). The identity
\[
 (1-s)\rho^2+s\rho'^2=s(1-s)(\rho+\rho')^2+[(1-s)\rho-s\rho']^2
\]
and the triangle inequality give \(\Theta(a_s)\ge s(1-s)d(x,u)^2\). Evaluating the minimizing inequality at \(x,u\) gives \(\rho\le s\,d(x,u)\) and \(\rho'\le(1-s)d(x,u)\). Their sum is at least \(d(x,u)\), so both endpoint bounds are equalities. Any point with these distances attains the same minimum and thus coincides with \(a_s\). In particular it is the point at fraction \(s\) of the segment. Substituting its minimum value gives
\[
 d(z,a_s)^2\le(1-s)d(z,x)^2+s d(z,u)^2-s(1-s)d(x,u)^2.
\]

Apply interpolation twice to opposite vertex pairs \(x_1,x_3\) and \(x_4,x_2\) at common fraction \(t=\tau/(1+\tau)\). Nonnegativity of the resulting squared distance, followed by division by \(t(1-t)\), gives
\[
 d(x_1,x_3)^2+d(x_2,x_4)^2
 \le d(x_1,x_2)^2+d(x_3,x_4)^2+d(x_1,x_4)^2/\tau+\tau d(x_2,x_3)^2 .
\]
The infimum of the final two terms over \(\tau>0\) is twice the product of those side lengths. The bound holds for every positive parameter, so we can take the infimum even when exactly one side length vanishes and the infimum is unattained. In particular the four-term expression
\[
 \mathcal B(p,p';r,r')=d(p,r')^2+d(p',r)^2-d(p,r)^2-d(p',r')^2
\]
satisfies the Cauchy–Schwarz bound for Berg–Nikolaev quasilinearization. It is at most \(2d(p,p')d(r,r')\).

The four-term expression is additive under splitting either ordered pair. For the full rectangle \(\mathcal B(x,u;y,v)=2\). Splitting each segment at its chosen parameter gives four inequalities whose upper bounds sum to \(2\); every one is an equality. In particular
\[
 d(x,b_t)^2+d(a_s,y)^2-\sigma-d(a_s,b_t)^2=2st.
\]
At \(s=t\), the optimized quadrangle inequality with cyclic order \(x,a_s,b_s,y\) gives the upper bound \(d(x,b_s)^2+d(a_s,y)^2\le 2s^2+2\sqrt \sigma\,d(a_s,b_s)\). Combining with the equality forces \(d(a_s,b_s)=\sqrt \sigma\). The two one-sided interpolation inequalities on \(d(x,b_s)^2,d(a_s,y)^2\) now sum to their exact sum \(2\sigma+2s^2\), so each equals \(\sigma+s^2\). This proves the rectangle law for arbitrary \(s,t\) by the displayed four-term equality. A broken path through either face only yields an upper bound \(\sqrt \sigma+\min(s+t,2-s-t)\), which loses a unit at \(s=t=1/2\). Both cross-level endpoints are essential in the tight four-term expression.

Fill one coordinate at a time, leaving later coordinates binary. The preceding stage supplies the four endpoint distances for any two segments in the next coordinate, with \(\sigma\) the square of the Euclidean separation in all other coordinates. The rectangle law supplies all the cross-distances on the new stage, including inside each segment. This proves the cube assertion by induction.

∎

**Example.** Parallel vertical sides of a unit square meet the hypotheses with \(\sigma=1\). Formula (rather than a route through the boundary) gives squared distance \(5/4\) between parameters \(s=1/4,t=3/4\). These interior cross-distances are the data needed when the square becomes a face at the next stage.

**Proof of the Theorem.** If \(K\) is contracting, the second branch holds. Suppose it is not. Fix \(k\ge0\), a finite set \(V\) and points \(\xi_v\in\mathbb R^k\) for \(v\in V\). These are the values \(\xi(v)\) of the map in the definition of flatness. Put \(m=k+3\). Proposition 6 gives an extremal price \(w\) on \(\mathcal M_m\). Since \(m\ge3\), Proposition 8 gives \(w(a,a')^2=\operatorname{rank}(a+a')\) for all \(a,a'\); in characteristic two the difference is a sum. For diagonal matrices \(\operatorname{diag}(1_S)\) and \(\operatorname{diag}(1_T)\) this is the number of coordinates in which \(1_S\) and \(1_T\) differ, the squared Euclidean distance between the corresponding vertices of \([0,1]^m\). Proposition 5 maps \((\mathcal M_m,w)\) by a distance-preserving map into a complete CN space \(\mathcal X\) whose distance \(d\) is a price. The images of the diagonal matrices are an isometric copy of the cube vertices, and Proposition 9 extends it to an isometric map \(\Gamma:[0,1]^m\to\mathcal X\).

Since \(V\) is finite, there is \(R>0\) at least as large as all absolute coordinates of the points \(\xi_v\). Map \(v\) to \(g(v)\in[0,1]^m\) whose first \(k\) coordinates are those of \((\xi_v+R\mathbf1)/(2R)\) and whose remaining coordinates are zero. Then \(\|\xi_u-\xi_v\|_2=2R\,\|g(u)-g(v)\|_2=2R\,d(\Gamma(g(u)),\Gamma(g(v)))\). The right side is the pullback of the price \(d\) along \(v\mapsto\Gamma(g(v))\), scaled by \(2R\), so it is a price by Section 1. The labels may repeat, since pullback needs no injectivity. Hence \(K\) is flat.

∎

**Remark.** For a configuration in \(\mathbb R^k\), \(m=k+3\) is convenient. Every \(m\ge\max(k,3)\) works, including when \(k=0\). Any \(R>0\) at least as large as all absolute coordinates serves.

## 6. New points that do not move the old ones



The second half of the paper proves Proposition 5, and it begins with the points. A midpoint, or a point of a subdivided segment, enters as a new label placed at random on old labels. This section shows that a price can always realize such a placement without changing an old distance, with each new distance below its expected value. Only an upper bound is asked of the new distances. It is sufficient because the old distances are retained exactly and force equality along each subdivided segment by the triangle inequality. The section relies on the tensor facts and the compactness of Section 1. It supplies the subdivisions used in the curvature argument of Section 9 and the midpoints of Section 10. A spectral point is extracted from a subadditive gauge by Zorn's lemma, as in Strassen's theory, where a maximal closed preorder extension is total and is used to obtain spectral points [S14]†. There a preorder on tensors is extended. Here labels are added and every old wire value must survive, which is arranged by protecting one product of all old wires.



> **Proposition 1.** Let \(w\) be a price on \(Y\), let \(Q\) be a set of new points, and let \((\theta_l)\) be a finite probability distribution on maps \(\sigma_l:Q\to Y\). Extend each map by the identity on \(Y\). There is a price \(w'\) on \(Y\sqcup Q\) equal to \(w\) on \(Y^2\) and satisfying \(w'(a,b)\le \sum_l\theta_l w(\sigma_l a,\sigma_l b)\) for all \(a,b\).

The proof has three layers. The algebraic layer is the gauge assertion below, which turns a subadditive gauge into a multiplicative one without losing prescribed comparisons. The tensor layer builds the gauge for one spectral point on finitely many labels and shows that it is exact on old tensors. The limiting layer passes to arbitrary prices and arbitrary label sets.

> **Gauge assertion.** On a commutative monoid with finite covers admitting singletons, substitution and multiplication, a gauge \(g_0\ge0\) satisfying \(g_0(1)=1\), \(g_0(xy)\le g_0(x)g_0(y)\), and \(g_0(x)\le\sum_jg_0(x_j)\) whenever \((x_j)\) covers \(x\), has a multiplicative minorant retaining every prescribed comparison \(g_0(tx)\le c g_0(ty)\) for all \(t\), with \(c\ge0\).

**Proof of the gauge assertion.** Choose a minimal gauge below \(g_0\) retaining those translated inequalities. Pointwise infima of nonempty downward chains preserve gauge inequalities, since a common chain index approximates the infimum at finitely many factors or cover summands. A fixed translated comparison passes directly to the infimum. This is the comparison class to which Zorn's lemma applies.

Replace the minimal gauge \(h\) by its power radius \(\rho(t)=\inf_{n>0}h(t^n)^{1/n}\). Submultiplicativity gives the limit, by Fekete's lemma, and the equivalent infimum of positive \(\lambda\) admitting \(h(t^i)\le C \lambda^i\) for all \(i\). For \(\lambda>\rho(t)\), choose \(k\ge1\) with \(h(t^k)\le\lambda^k\), write \(i=qk+r\) with \(0\le r<k\), and use \(h(t^i)\le\lambda^{qk}h(t^r)\), so that \(C=\max_{0\le r<k}h(t^r)/\lambda^r\) suffices. In the latter characterization, if a fixed power \(t^k\) satisfies \(h(t^{kj})\le C\lambda^{kj}\) for all \(j\), write \(i=kj+r\) with \(0\le r<k\) and absorb the remainder, using \(h(t^r)\le h(t)^r\), in the new constant \(C\max(1,h(t)/\lambda)^k\). The unit has radius one since its powers have value one. The radius is submultiplicative and power multiplicative.

For a cover of \(t\) by \(b_1,\ldots,b_r\), apply the cover to \(t^n\) as a product cover. If \(\rho(b_j)<\lambda_j\), the contribution with multiplicities \(n_j\) is bounded by \(\prod_j C_j \lambda_j^{n_j}\) by grouping equal factors before applying the power estimates. The total is at most \((\prod C_j)(\sum \lambda_j)^n\), with one prefactor independent of \(n\). A prefactor per copy could change the radius. The empty cover gives radius zero. For the translated comparisons iterate replacing \(x\) by \(y\) to get \(h((tx)^n)\le c^n h((ty)^n)\). For \(c=0\) vanishing is immediate, and for \(c>0\) taking roots gives the retained comparison. Minimality implies \(h=\rho\).

For each \(f\) with \(h(f)>0\) localize by
\[
 q(t)=\inf_{n\ge0}h(tf^n)/h(f)^n.
\]
The denominator makes the approximants decreasing and keeps their values at \(1,f\) equal to \(1,h(f)\). Cover inequalities and all translated comparisons pass down by using the same index for finitely many terms. For products use index \(2n\) on the left against two factors at \(n\), because each contributes \(f^n\). Minimality makes \(q=h\), and shifting the index yields \(h(tf)=h(t)h(f)\). When \(h(f)=0\), submultiplicativity already gives zero.

∎

**Optional remarks.** For any finite cover with \(r\) terms, errors of size \(\varepsilon\) cost at most \(r\varepsilon\), or \((r+1)\varepsilon\) when moving the bound to a strictly positive radius. For products, approximating two values \(A,B\) gives excess \(\varepsilon(A+B)+\varepsilon^2\), so \(\varepsilon\le \min(1,\delta/(A+B+1))\) is enough for accuracy \(\delta\). The chain or directed infimum uses an index below all the finitely many approximation indices.

**Proof of Proposition 1.** First use finite sets and a single spectral point \(F\) on the old legs. Work on mutual-restriction equivalence classes so the legwise product defines a commutative monoid. Include an old tensor by giving all new legs dimension one. Each placement gives a retraction by grouping legs. On a tensor \(T\) take the geometric product \(g(T)=\prod_{\theta_l>0}F(\sigma_l T)^{\theta_l}\). This is multiplicative and monotone. Impose cover subadditivity by taking the infimum \(g_0(T)\) of \(\sum_j g(T_j)\) over covers of \(T\). This is bounded by \(g\) by the singleton cover. Products and substitutions of covers give the gauge axioms, with the unit normalization following from the argument on old tensors.

For every cover of an included old tensor, evaluate each local coefficient at the unique new input coordinate of the included tensor. This first produces one common cover of the old tensor, with a summand restricted from every regrouping of the corresponding covering tensor: in each regrouping use the product of the old local maps and the just-fixed new coordinate functionals. Hence \(F\) of the old summand is bounded by every regrouped cost and by their weighted geometric product. The infimum is therefore exactly \(F\) on old tensors.

Let \(\Pi\) be the product of the included binary wires over all ordered pairs of old legs. Every \(\Pi^n\) is included, so \(g_0(\Pi^n)=g_0(\Pi)^n\). If \(g_0(\Pi)>0\), localize \(g_0\) at \(\Pi\) by the same formula as above. This gauge is below \(g_0\) and has value at \(t\Pi\) equal to \(g_0(\Pi)\) times its value at \(t\). Apply the gauge assertion retaining the inverse comparison at \(\Pi\). At \(t=1\) it gives the lower bound \(g_0(\Pi)\) for the minorant at \(\Pi\). Domination gives equality. If \(g_0(\Pi)=0\), domination and nonnegativity suffice.

The resulting spectral point has each binary-wire exponent bounded by the placement average. The weights sum to one, so an old exponent can only decrease. The product \(\Pi\) gives equality of the sum of the old exponents. Each nonnegative decrease is therefore zero. Protecting a single wire would not give this for the others.

For a finite old price, approximate by single scaled spectral prices and extend each approximant. All resulting distances are nonnegative and have common coordinate bounds. The feasible set of prices dominated by a coordinate bound \(\bar w(a,b)\) is compact: price is a closed condition in the product topology and each coordinate lies in \([0,\bar w(a,b)]\). A negative upper endpoint simply makes the set empty. Passing to the limit retains both the old distances and the upper bounds.

For arbitrary labels impose the old distances as lower and upper bounds and the expected distances as upper bounds on the remaining pairs. Each finite set of labels uses just its old labels and the finitely many image points of its new labels. The joint finite law, grouped by atoms, determines the expected pair distances; separate marginals would lose the coupling. Take one limit along an ultrafilter containing every tail of the directed family of finite label sets. Every finite restriction then sees the very same coordinate limits, regardless of whether finite witnesses agree before the limit.

∎

**Optional remarks.** Any positive approximation errors bounded by one and tending to zero give the same compact box and yield an extension with the same old coordinates and upper bounds.

**Example.** For old endpoints at distance \(4\), introduce two labels at levels \(1,3\) out of four by mapping a label at level \(j\) to the second endpoint precisely when a shared uniform integer in \(\{0,1,2,3\}\) is below \(j\). The new distances to the first endpoint are at most \(1,3\) and to the other endpoint at most \(3,1\). Each sum equals \(4\), so all bounds are sharp. The two new labels disagree in exactly two outcomes and hence are at distance at most \(2\). Their distances from the first endpoint force the reverse bound.

## 7. Two cuts, one coefficient



Random placement supplies subdivisions, and the next step needs quantitative information on their prices. The chain of needs runs backwards from Proposition 5. A rigid cube needs the squared quadrangle inequality. That needs CN, which will come from shared segments and a fan (Section 9). The fan needs a parallelogram law for stable lengths (Section 8). To prove the parallelogram law, Section 8 averages an estimate that controls two wires simultaneously. The simplest interaction is a crossing: wires from \(x\) to \(v\) and from \(y\) to \(u\), routed either through hubs that group \(x\) with \(y\) or through hubs that group \(x\) with \(u\). This section proves that estimate, taking the wire calculus and the power law of Section 1 and returning inequality (1) to Section 8.

Work backwards from two hub costs whose squared sum must stay bounded. Seek an integer polynomial tensor with value \([a=c][b=d]\) at \(X=1\), and arrange for exchanging two sites to reflect degrees about \(H/2\). A coefficient of degree \(N\) can then use one cut at cost \(N\) in the degree budget and the other at cost \(H-N\). To get a constant sum of squared logarithmic ranks, the rank count should grow like \(\exp(\kappa\sqrt N)\). A block determinant enforces equally many crossings in each direction, and assigning odd powers to distinct modes charges energy for each crossing.

**Example.** The first nonempty balanced choice is \((\{0\},\{0\})\) of energy \(2\). At energy \(4\) the two additional choices are \((\{0\},\{1\})\) and its swap. Including the empty state gives four choices through degree four. Here \(\kappa\) denotes the square-root growth constant of the state count, introduced in the proof. At scale \(s=\kappa\sqrt n\), a balanced split of degree budget \(4n\) pays \((\sqrt2,\sqrt2)\); an endpoint pays \((2,0)\). Both spend four in squared cost. The two energy-four states already give a \(4\times4\) determinant. In the worked calculation below, one mismatched entry has nonzero constant coefficient \(2\), yet the coefficients sum to zero at \(X=1\). A coefficient can therefore carry a mismatch that cancels in the full sum.

The counting argument motivates the determinant, the degree reversal and the growth rate. It does not force the block form of the determinant or its signs. The exact blocks, signs and kernel identity are verified below, not derived, and what led to this particular determinant remains unexplained. The proof does indicate where the kernel comes from.



> **Proposition 2.** For a price \(w\), choose any terminals \(x,y,v,u\) and hubs \(o,o',\omega,\omega'\) in its domain, and any \(p,q\ge0\). Put
> \[
> P=p\,w(x,v)+q\,w(y,u),\quad
> A_o=p[w(x,o)+w(v,o')]+q[w(y,o)+w(u,o')],\quad
> A_\omega=p[w(x,\omega)+w(v,\omega')]+q[w(u,\omega)+w(y,\omega')].
> \]
> There are \(r,l\ge0\) with \(r^2+l^2\le 2(p^2+q^2)\) such that \(P\le A_o+r w(o,o')\) and \(P\le A_\omega+l w(\omega,\omega')\).
>
> Consequently for each \(\tau>0\),
> \[
> 2P\le A_o+A_\omega+\tau(p^2+q^2)+[w(o,o')^2+w(\omega,\omega')^2]/(2\tau).
> \tag{1}
> \]

### Counting states and building the determinant

**Proof.** We need, in order, the state-count asymptotic, the two flattening bounds for each coefficient, and a single simultaneous spectral witness. The parameters have fixed roles. The weights \(p,q\) belong to the two wires. The scale \(n\) tends to infinity, with energy cutoffs \(\lfloor p^2n\rfloor,\lfloor q^2n\rfloor\) and normalization \(s=\kappa\sqrt n\), where \(\kappa\) is the growth constant of the state count, defined below once the count is bounded. The degree budget is \(H\), a coefficient has degree \(N\), and \(J_0\) truncates the kernel. In the counting paragraphs \(E\) is an energy and \(E_0\) a seed energy. Once the classes are chosen their energies are written \(e_1,e_2\).

A state is a pair of finite subsets \(I,J\subset\mathbb N\) of equal size, with energy \(E(I,J)=\sum_{i\in I}(2i+1)+\sum_{j\in J}(2j+1)\). Write \(\mathcal C(E)\) for the number through energy \(E\). Then \(\mathcal C(0)=1\) and \(\mathcal C(2)=2\). For \(E\ge1\), the log count for one set is bounded by \(E(-\log t)+1/(1-t)\) for \(0<t<1\), by expanding \(\prod_i(1+t^{2i+1})\), bounding \(\log(1+z)\le z\), and summing the geometric series. Writing \(t=1-\varepsilon\) and choosing \(\varepsilon\) of order \(E^{-1/2}\) makes both \(E\varepsilon\) and \(1/\varepsilon\) of order \(\sqrt E\). In particular \(t=1-1/(2\sqrt E)\) gives \(\log \mathcal C(E)\le 10\sqrt E\).

Interleave \(k\) states by mapping the first set in copy \(r\) to residues \(r\), and the second to residues \(k-1-r\), modulo \(k\). The complementary residues cancel the extra odd-weight contribution in each pair because its cardinalities coincide. With the same residue on both sides the extra for a pair of cardinality \(h\) would be \(2h(2r+1-k)\). Residues recover the inputs, and total energy is multiplied by \(k\) before summing the \(k\) copies. Thus \(\mathcal C(k^2E)\ge \mathcal C(E)^k\). For example, two copies of the state of energy \(2\) give both sets \(\{0,1\}\) and energy \(8\), while the same residue \(1\) in the two components would give energy \(6\) for that copy instead of \(4\).

Set \(\kappa=\sup_{E\ge1}\log \mathcal C(E)/\sqrt E\), positive and finite by the bounds. For a near-optimal seed \(E_0\ge1\) use \(k=\lfloor\sqrt{E/E_0}\rfloor\). The lower ratio at \(E\) is at least \((1-\sqrt{E_0/E})\log \mathcal C(E_0)/\sqrt{E_0}\), giving convergence to \(\kappa\); the floor loses at most \(\kappa\sqrt{E_0}\) in the log lower bound.

At cutoffs \(\lfloor p^2 n\rfloor,\lfloor q^2 n\rfloor\), take largest classes \(\alpha,\beta\) of fixed size and fixed energy. At cutoff \(E\) there are at most \((E+1)^2\) classes because both coordinates range from zero to \(E\). Thus the log loss is at most \(2\log(E+1)\). Both class parameters must be fixed for the determinant size and the reflection degree. For each fixed positive \(p\), \(\sqrt{\lfloor p^2n\rfloor}\ge p\sqrt n-1\) eventually, and the chosen cutoff eventually reaches the lower-bound threshold. More explicitly, for \(\eta>0\) choose \(0<\varepsilon\le\kappa\) with \(\varepsilon p\le\eta/4\), choose \(E_*\) so that \(\log\mathcal C(E)\ge(\kappa-\varepsilon)\sqrt E\) for all \(E\ge E_*\), and then take \(n\ge E_*/p^2\), \(\sqrt n\ge\max(1/p,4\kappa/\eta)\), and \(2\log(\lfloor p^2n\rfloor+1)\le\eta\sqrt n/4\). For zero weight the class is the singleton empty state throughout. With \(s=\kappa\sqrt n\) the log class sizes divided by \(s\) tend to \(p,q\). The squared cutoffs are essential because the logarithmic count grows as the square root.

Let the chosen energies be \(e_1,e_2\), the common sizes be \(h_1,h_2\), and \(H=2(e_1+e_2)\). The tensor polynomial can be specified as follows. A word \(a=(a^+,a^-)\) lists the two sets of a state in increasing order. Let \(\bar a\) swap the two lists. For \(y=X^2\), define the integer polynomials of the Meixner kernel
\[
 B_{ri}(y)=[z^i]\frac{(1+z)^r}{(1+yz)^{r+1}},\qquad
 C_{ri}(y)=[z^i]\frac{(1+yz)^r}{(1+z)^{r+1}},\qquad
 G_{ij}=[i=j]X^{2i+1}.
\]
For raw words \(a,b,c,d\) the determinant \(\Psi\) has row and column groups \(a,d\mid c,b\). Block subscripts below specify the lists indexing rows and columns:
\[
 D_1=\begin{pmatrix}0&C_{a^+,d^-}\\-C_{a^-,d^+}^{\mathsf T}&0\end{pmatrix},\quad
 D_2=(y-1)\begin{pmatrix}0&-C_{c^+,b^-}\\ C_{c^-,b^+}^{\mathsf T}&0\end{pmatrix},
\quad U=\begin{pmatrix}
 G_{a^+,c^-}&(y-1)(X^{2i+1}B_{ij})_{a^+,b^-}\\
 (X^{2i+1}B_{ij})_{c^-,d^+}^{\mathsf T}&-G_{d^+,b^-}
 \end{pmatrix}.
\]
Take \(\Psi=\det\left(\begin{smallmatrix}D_1&U\\-U(\bar a,\bar b,\bar c,\bar d)^{\mathsf T}&D_2\end{smallmatrix}\right)\), where the arguments of \(U\) are in raw word order. The polynomial tensor at labels \(a,b,c,d\) is a common unit sign times \(\Psi(X;a,b,\bar c,\bar d)\). At \(X=1\), \(D_2=0\), and after swapping column blocks the determinant is a product of the determinants of \(U\) and its opposite block, both triangular up to the transpose. Each coincidence matrix on increasing tuples is the identity for matching tuples and has an all-zero row if their ranges differ. The product with its common sign gives exactly \([a=c][b=d]\).

For reflection, \(y^i B_{ri}(y^{-1})=C_{ri}(y)\) and the reverse relation follow from the two generating functions. Substitute \(X^{-1}\) in the raw determinant. Multiply the row and column factors at \(a,c\) with index \(i\) by \(X^{2i+1}\), at \(d\) by \((y-1)y^i\), and at \(b\) by \(y^{i+1}\). The result is the matrix with \(b,d\) exchanged and its rows and columns permuted back to the original order, with an additional factor \(1-y\) on each row and column in the original \(b\) position, which corresponds to the new \(d\) position. This follows entrywise from reciprocity and \(y^{-1}-1=(1-y)/y\): for instance \(C_{a^+,d^-}\) becomes the weighted mixed entry \((y-1)X^{2i+1}B_{ij}\), and a coincidence entry keeps its indicator and uses equality of its two indices. The transpose block uses the interchanged lists on both indices and the same rules. Simultaneous row and column permutation contributes no sign.

The total monomial power is \(H\). Cancel the common \((1-y)^{2h_2}\) in the Laurent polynomial ring to obtain \(X^H\Psi(X^{-1};a,b,c,d)=\Psi(X;a,d,c,b)\). The cancellation uses only a nonzero factor in an integral domain. It also works at an invertible specialized value whose square differs from one, for example \(X=2\) over \(\mathbb Q\). The formal variable allows us to compare coefficients. Since the right side is polynomial, the original degree is at most \(H\), and absent coefficients are zero on both sides of the reflected correspondence.

### Factoring the coefficients across the cuts

For the direct cut, a single mode \(r\) pairs coordinate columns \([i=r]\) on the first label with kernel columns \(B_{ri}\) on the second, with a factor \(y-1\) on the column side of the second label. The generating identity
\[
 (1-y)\sum_{r\ge0}y^r
 \frac{(1+z)^r(1+z')^r}{(1+yz)^{r+1}(1+yz')^{r+1}}
 =\frac1{1-yzz'}
\]
shows why this reproduces the negative coincidence entry. Indeed the cleared denominator is \((1+yz)(1+yz')-y(1+z)(1+z')=(1-y)(1-yzz')\). One can derive the kernel by seeking generating functions \(A(z)L(z)^r\). With the normalization \(A(0)=L(0)=1\), setting \(z'=0\) gives \(1-yL=(1-y)A\), and writing \(A^{-1}=1+yZ\) reduces the two-variable identity to \(Z(z)Z(z')=zz'\). The positive choice \(Z(z)=z\) gives the displayed kernel. Truncating at \(r=J_0\) leaves a remainder divisible by \(y^{J_0}\) after subtracting the diagonal target \([i=j]y^i\). Thus modulo \(X^{2J_0}\) the off-diagonal blocks factor through modes \(r<J_0\) weighted by \(X^{2r+1}\). The other three entries in each off-diagonal block follow by coordinate selection; omitted indices carry weight at least \(2J_0+1\).

To expand the determinant, represent each off-diagonal product by adjoining mode rows and columns with an identity block on the mode indices. The Schur complement determinant identity applies to the identity block. Eliminating those rows and columns by block triangular operations recovers the determinant, choosing the signs of the added couplings to give the original blocks. Multilinearity in the mode rows selects either the identity row or the weighted row and exposes the product of the selected weights.

Remove identity rows and their matching columns. The remaining rows and columns can be grouped by the two cuts: on one side the original \(a,d\) rows are augmented by one set of modes and its columns by the other, and on the other side these assignments reverse. Thus unequal numbers selected in the two reservoirs give zero since a permutation cannot match rows to supported columns; equal numbers give a product of determinants, one depending on \(a,d\) and the other on \(c,b\), with the permutation sign absorbed in one factor.

Only balanced choices of total weight at most \(N\) survive through degree \(N\); these are precisely counted by their two sets of mode indices. Counting every pair of subsets of the two reservoirs would instead give \(4^{J_0}\) candidates. At degree zero only the empty selection survives. Taking the coefficient of a product needs at most \(N+1\) splits, and any \(2J_0>N\) makes the approximation exact through degree \(N\). Hence the \(ad\mid bc\) flattening of the coefficient has rank at most \((N+1)\mathcal C(N)\), and reflection gives the \(ab\mid cd\) bound \((H-N+1)\mathcal C(H-N)\). The integer identities retain their validity in every field.

### Routing the same coefficient in both layouts

To get the estimate for a spectral point, put the four legs at \(x,y,v,u\). The dimension power law follows from comparisons of powers of positive integers, so there is no independent axiom for it. For a wire of dimension \(\nu\), compare \(\nu^k\) with its two neighboring powers of two. The logarithmic comparison costs at most one binary-wire logarithm before division by \(k\), giving the exact slope in the limit. The unit dimension has value one. The value at \(X=1\) is a product of two wires, hence costs \(|\alpha|^{e_F(x,v)}|\beta|^{e_F(y,u)}\). The sum axiom selects a single coefficient costing at least this value divided by \(H+1\).

Route that very coefficient in both layouts. A rank decomposition on \(ab\mid cd\) uses two local contraction hubs \(o,o'\), external wires of alphabet dimensions, and a central wire of the flattening rank (or its upper bound). The \(ad\mid bc\) layout uses the hubs \(\omega,\omega'\) with the other rank bound. Each hub calculation initially has two label slots for each edge. The disjoint equality factors kill precisely the terms with different labels at opposite ends of an edge. The product imposes no equality between labels on different edges at a hub, so each shared summation variable is exactly the label of its own wire. The selected coefficient is nonzero, since the initial wire product has positive value.

Take logs and divide by \(s\). The central costs can be bounded by \(\sqrt{(H-N)/n}+o(1)\) and \(\sqrt{N/n}+o(1)\), uniformly in \(N\), since \(\log(H+1)=O(\log(n+1))\) pays for both the coefficient count and the convolution factors. The square budget is \(H/n\le2(p^2+q^2)\). Compactness supplies a limiting pair. The powers apply to positive dimensions, with zero coefficients discarded before logarithms. Scaling preserves the inequalities with the same costs. To pass to prices, approximate on the eight positions. The error is at most \( [3(p+q)+2(p^2+q^2)+1]\) times the coordinate error for either bound, so approximation to arbitrary accuracy followed by compactness gives the two exact inequalities. Finally sum and apply Young’s inequality in the form \(rd\le \tau r^2/2+d^2/(2\tau)\) and its counterpart. This removes the existential weights and gives the tunable form needed for averaging.

∎

**Optional remarks.** The cutoff \(J_0=N+1\) is convenient. In the normalized spectral bounds \(0\le e_F\le1\), using errors at most \(\delta/8\) for the two left weights, five right weights and term count gives slack at most \(\delta\). The quadratic bound permits every \(\tau>0\). For positive \(p^2+q^2\) and hub square sum \(H_0>0\), the optimizing value is \(\sqrt{H_0/(2(p^2+q^2))}\), with an endpoint limit when one vanishes.

**Example.** Use the two singleton states of energy four, labeled \(i=(\{i\},\{1-i\})\), \(i=0,1\), on both alphabets. Then \(H=16\). The leading \(2\times2\) kernel blocks are
\[
 B=\begin{pmatrix}1&-y\\1&1-2y\end{pmatrix},\qquad
 C=\begin{pmatrix}1&-1\\1&y-2\end{pmatrix}.
\]
In the mixed inner product at indices \(0,1\), the first two modes contribute \((1-y)(-y+y(1-2y))=-2y^2(1-y)\), which vanishes modulo \(y^2\). For labels \(0001\) the four nonzero permutation contributions give
\[
 (1-y)^2[(2-y)-y^2(2-y)+y^3(1-2y)-y^5(1-2y)].
\]
Its coefficients are \(2,-5,2,5,-8,5,2,-5,2\). Evaluation at one vanishes even though the coefficient tensors carry nonzero mismatch entries. This cancellation is why coefficient bounds and the exact sum identity are both needed.

## 8. From eight points to a parallelogram law



The crossed-wire estimate (1) controls eight points at once and depends on where they sit. The fan of Section 9 needs a statement about directions only. Averaging at a common base and then passing to stable lengths gives a translation-invariant inequality, which the fan will use to compare its tilted directions. Averaging squares preserves the quadratic terms, while Cauchy–Schwarz controls the mixed terms. The stable length is modelled on the stable norm of an isometry, the limit of displacement per step along its powers for discrete free abelian isometry groups, as in the definition of Cerocchi and Sambusetti [S15]†. The arrays here are not invariant, so averaging over growing boxes comes before homogenization, and a signed telescoping sum does the work that invariance would do. A fixed change of base affects only boundary terms in the box average. The resulting translation-invariant RMS increment then plays the role of the displacement in the classical stable-norm limit [S15]†. The last step uses the sum-and-difference substitution familiar from the Jordan–von Neumann parallelogram characterization of inner product norms [S16]†.



> **Proposition 3.** Suppose \(d_n\) are prices on \(\{+,-\}\times\mathbb Z^2\) with \(d_n((\sigma,P),(\sigma,P+g))\le\Lambda\|g\|_1\) for a common finite \(\Lambda\). Take a common free ultrafilter limit of averages over \(\sigma\) and \(P\in[0,n^2)\times[0,n)\), and let \(L(g)\) be the square root of the mean squared increment. Then \(\mathsf N(g)=\inf_{S\ge1} L(Sg)/S\), with the infimum over positive integers \(S\), is a symmetric subadditive length homogeneous under integer scaling in absolute value. For every \(a,b\in\mathbb Z^2\),
> \[
> \mathsf N(a+b)^2+\mathsf N(a-b)^2=2\mathsf N(a)^2+2\mathsf N(b)^2.
> \]

**Proof.** The argument establishes shift invariance, retains (1) in the stable limit, and sums a strip of difference inequalities. The strip has width \(R\) and sits at distance \(M\ge R\); eventually \(M=R^2\) and \(\tau=1/(2M)\). The increment bound controls a pair on a common sheet by taking \(g=P'-P\). All the averages below use pairs of this kind. With a horizontal unit shift, telescoping leaves two boundary values per fiber and an error at most \(2c_0/n^2\) for a bounded observable of absolute size \(c_0\); the vertical error is at most \(2c_0/n\). Fixed shifts follow by repetition. Thus the RMS of the array for \(P+u,P+v\) is \(L(u-v)\), using symmetry and the shifted origin. The unaveraged distance depends on that origin.

Minkowski's inequality and the triangle inequality give symmetry and subadditivity of \(L\). In (1) choose the weights at each base to be the two terminal distance values. The diagonal squares and the hub squares average exactly; the side products are bounded by products of RMS values. The result is the same inequality with distance from \(u\) to \(v\) replaced by \(L(u-v)\) and weights the corresponding diagonal lengths. Indeed the chosen weights make both left products squares. Fekete's lemma gives the limit \(L(Sg)/S\to \mathsf N(g)\); comparison with every positive multiple and the infimum characterize the stable length. Division by \(S\) measures distance per step. Subadditivity passes to the limit, and taking subsequences of multiples gives homogeneity. Apply the averaged inequality to all vectors scaled by \(S\), divide by \(S^2\), and pass to the stable limit.

Take terminal pairs \(\pm u,\pm v\), and the two hub pairs \(\pm a,\pm b\), choosing the hub signs to match the pairings in (1). With \(\Theta_{a,b}(u)=2\mathsf N(u)-\mathsf N(u-a)-\mathsf N(u-b)\), evenness and homogeneity now give
\[
 \mathsf N(u)\Theta_{a,b}(u)+\mathsf N(v)\Theta_{a,-b}(v)
 \le \tau[\mathsf N(u)^2+\mathsf N(v)^2]+[\mathsf N(a)^2+\mathsf N(b)^2]/(2\tau).
 \tag{2}
\]
The antipodal pairs give the factors \(\mathsf N(2u)=2\mathsf N(u)\) and \(\mathsf N(2v)=2\mathsf N(v)\) and leave the two reciprocal powers of the free parameter.

Put \(f=\mathsf N(a+b),g=\mathsf N(a-b),Q=\mathsf N(a)^2+\mathsf N(b)^2,C_{a,b}=\mathsf N(a)+\mathsf N(b)\). Use a strip of width \(R\) at distance \(M\ge R\), with \(u_i=M(a+b)+i(a-b)\) for \(0\le i<R\). The reflected strip exchanges \(b\) with \(-b\). The identity
\[
 \Theta_{a,b}(u_i)+\Theta_{a,b}(u_i-a)
 =2[\mathsf N(u_i)-\mathsf N(u_i-a-b)]+\Delta_i-\Delta_{i+1},
 \quad \Delta_i=\mathsf N(u_i-a)-\mathsf N(u_i-2a)
\]
keeps the last terms signed. They telescope with loss at most \(2\mathsf N(a)\), instead of a loss proportional to \(R\). On the ray \(s+tc\) the seminorm has convex differences (extend to rational vectors by homogeneity and use the triangle inequality). The last forward difference at \(M\) dominates the mean of the earlier differences and is at least \(\mathsf N(c)-2\mathsf N(s)/M\), by comparing \(\mathsf N(s+Mc)\) and \(\mathsf N(s)\). Here \(s=i(a-b)\). Consequently the strip sum is at least \(2R(f-2Rg/M)-2\mathsf N(a)\).

Use (2) at both strip points and the reflected choices, with \(\tau=1/(2M)\). The differences have magnitude at most \(C_{a,b}\), and each length is within \(2RC_{a,b}\) of \(Mf\) or \(Mg\). Replacing the two left lengths costs at most \(4RC_{a,b}^2\) per application. On the right, expanding each square costs at most \(4RC_{a,b}^2\) after division by \(2M\), using \(R^2\le MR\). Summing the two estimates for each index, inserting the strip lower bounds and dividing by \(MR\) gives
\[
 f^2+g^2\le 2Q+24(R/M)C_{a,b}^2+8(R/M)fg+2\mathsf N(a)(f+g)/R .
\]
Take \(M=R^2\) and let \(R\to\infty\); the drift error \(R/M\) and the endpoint error \(1/R\) both vanish, with total at most \(36C_{a,b}^2/R\). For the Jordan–von Neumann sum-and-difference substitution, apply the one-sided result also to \(a+b,a-b\) and use the homogeneity on \(2a,2b\) to get equality.

∎

**Optional remarks.** Any integer scales with \(R\to\infty\) and \(M/R\to\infty\) eventually satisfy the estimate with vanishing error.

**Example.** A two-point price at distance one, pulled back by \(P\mapsto P_1\bmod 2\) for both legs, obeys the common displacement bound. The average lengths \(L((1,0))=1\) and \(L((2,0))=0\) exhibit the periodic fluctuation removed by stable scaling. This array is a pullback of the two-point wire flattening and has stable length zero in the horizontal direction despite its nonzero one-step cost.

## 9. A tilted fan and the negative square



A midpoint obtained from random placement satisfies only a convexity bound. The negative square has to be extracted from the parallelogram law, which controls the second differences of the squared lengths of a discrete fan. We tilt the samples so that one direction moves at a fixed ray level while another records the signed radial change. The first gives a small saving and the second lets that saving bound the squared midpoint defect. The fan is built with Proposition 1 and measured with Proposition 3, and its conclusion is the inequality that Section 10 completes. In a geodesic space the squared quadrangle inequality is known to imply the midpoint inequality, by comparing a triangle with its subdivisions in Sato’s proof of the Berg–Nikolaev criterion [S17]†. Neither a geodesic space nor the quadrangle inequality is available at this stage, so the argument works on priced grids instead. Random placement supplies the common subdivisions in those grids, and the stable parallelogram law supplies the estimate that produces the negative square in the midpoint bound.



> **Proposition 4.** For any price \(w\) on \(Y\), any \(x_+,x_-,b,z\in Y\) and \(D\ge0\) with \(w(x_+,b),w(x_-,b)\le D\) and \(w(x_+,x_-)=2D\),
> \[
> w(z,b)^2-\tfrac12[w(z,x_+)^2+w(z,x_-)^2]\le-D^2.
> \]

**Proof.** Write \(h=w(z,b)\), and denote the left side by \(G\). The target is \(G+D^2\le0\). We first form priced grids, then estimate the horizontal, equal-level, vertical, and backward-tilted increments in that order, and finally extrapolate using Proposition 3. At tilt parameter \(\theta\) the sought gain is of order \(\theta D^2\); errors of second order can disappear after dividing by \(\theta\). Four parameters appear. The mesh \(n\) tends to infinity first. The integer \(T\ge2\) is the ratio of ray steps to base steps, and \(\theta=1/T\). The multiple \(S\) homogenizes, and \(A\) is a nonnegative integer extrapolation length. Limits are taken in the order \(n\), \(S\), \(A\), \(T\).

Use Proposition 1 twice. First subdivide each segment from \(x_\pm\) to \(b\) into \(n^2\) equal steps \(\gamma_i\), then subdivide each ray from \(\gamma_i\) to \(z\) into \(n^2T\) intervals for an integer \(T\ge2\). At level \(j\) use the second endpoint exactly when a shared uniform threshold is below \(j\). Equal levels couple like endpoints and between levels \(j,j'\) exactly \(|j-j'|\) thresholds disagree. Write \(L_i=w(z,\gamma_i)\) for the ray length. At the same interior fraction \(t\), two independent placements on one ray disagree with probability \(2t(1-t)\), giving expected distance \(2t(1-t)L_i\). The shared threshold makes this distance zero even for a ray of positive length. Endpoint bounds sum to the full ray length \(L_i\); hence the point at level \(j\) is exactly \((1-j/(n^2T))L_i\) from \(z\). The two legs agree in distance at the common ending base point, including at each shared level. The step costs are \(D/n^2\) on the base and \(L_i/(n^2T)\) on the rays, so after multiplying distances by \(n^2\) a base step costs \(D\) and a ray step costs \(L_i/T\), which is \(1/T\) times the ray length and need not be smaller than \(D\).

Sample at \(0\le i<n^2,0\le k<n\) and ray level \(j=i+k+n\). Extend this to integer indices by clamping the base and ray separately to their admissible intervals. Base differences control ray-length differences by \(D|\Delta i|/n^2\), and \(L_i\le D+h\). Changing either lattice coordinate by one therefore has a uniform cost after normalization. Proposition 3 applies to the pullbacks on both legs. Put \(\theta=1/T\), \(\overline B=\operatorname{mean} L_i^2\) and \(F_A=\mathsf N(1,-1-A)^2\). The next step is to show
\[
 F_{-1}\ge D^2,\quad F_0\le D^2(1-\theta+\theta^2),\quad
 \mathsf N(0,1)^2\le\theta^2 \overline B,\quad
 F_A\ge A^2\theta^2\overline B+A[\theta G-4\theta^2D(D+h)]\ (A\ge0).
 \tag{3}
\]

For \(F_{-1}\) use the distance potential from the initial endpoint of each leg. A horizontal move of \(S\) is at least the signed increase of this potential. Averaging telescopes to the two ends: for fixed \(S\), only \(S\) boundary terms survive on each side, and their errors from replacing by the end values go to zero since the original step bound is \(O(n^{-2})\) and the factor \(n^2\) cancels the number of base sample columns. At the initial end the displacement from \(x_\pm\) is at most \(2\theta w(x_\pm,z)/n\). The two terminal points at equal \(k\) coincide in distance, so their potentials sum to at least \(2D\) by the distance between the initial endpoints. Averaging both legs and taking RMS gives \(L(S,0)\ge SD\) and hence the first bound.

The move \((1,-1)\) keeps \(j\) fixed, and shared placement gives rescaled cost at most \(D(1-j/(n^2 T))\). The same bound times \(S\) applies to a fixed \(S\)-fold move, up to negligible boundary samples. The normalized base position \(i/n^2\) has mean \((n^2-1)/(2n^2)\), tending to \(1/2\); \(k+n=O(n)\) has no effect on this limit. The square has a first-order gain \(-\theta D^2\), and the second-order term is at most \(\theta^2D^2\). Without the shortening, the first-order gain would vanish. A vertical move changes only the ray level, giving rescaled cost at most \(S\theta L_i\) for \(S\) steps, within the ray after shifting when \(n\) is large. This proves the second and third bounds.

For the last bound fix \(S,A\) before \(n\to\infty\), so eventually \(n\ge AS\) and \(AS\le j\le2n^2\le Tn^2\) in the sample. After shifting by \(S(1,-1-A)\), the ray level decreases by \(AS\). The reverse triangle inequality from \(z\) gives the absolute value of the rescaled signed difference
\[
 n^2(1-j/(n^2T))(L_{i+S}-L_i)+AS\theta L_{i+S}.
\]
The clamped ray-length increment is at most \(SD/n^2\), so the rescaled difference of squares has magnitude at most \(2SD(D+h)\). Squaring the signed difference and using \(2v(v-u)=v^2-u^2+(v-u)^2\), discard nonnegative terms to keep \(A^2S^2\theta^2L_{i+S}^2\) and the cross term \(AS\theta n^2(1-j/(n^2T))(L_{i+S}^2-L_i^2)\). Replacing the radial factor by one loses at most \(AS\theta\,4\theta SD(D+h)\). At fixed \(S\), the signed square difference telescopes to \(S G\) in the rescaled mean, by the endpoint values on the two legs and the same fixed-boundary estimate. Shift invariance gives \(\overline B\) for the other term. Divide by \(S^2\) and homogenize, proving (3). Taking absolute sizes of the individual radial distances would lose both the cancellation at scale \(n^2\) and the sign of the endpoint change.

The parallelogram law bounds the second difference of \(F_A\) by \(2\theta^2\overline B\). Summation gives \(F_A\le F_0+A(F_0-F_{-1}+\theta^2 \overline B)+A^2\theta^2\overline B\). The quadratic terms cancel against (3). Let \(A\to\infty\) at fixed \(T\) to remove \(F_0/A\), then divide by \(\theta\). Since \(\overline B\le(D+h)^2\), this yields \(G+D^2\le[D^2+(D+h)^2+4D(D+h)]/T\). Sending \(T\) to infinity proves the assertion. A fixed extrapolation length or fixed subdivision ratio leaves slack.

∎

**Optional remarks.** The exact mean square of \(i/n^2\) tends to \(1/3\); replacing the upper bound one by this value changes only the second-order term.

The mesh scales work because the level offset \(k+n=O(n)\) is negligible against the \(n^2\) base steps and, for fixed \(A,S\) and sufficiently large \(n\), every sampled level satisfies \(AS\le j\le 2n^2\le Tn^2\).

**Example.** For \(n=T=2,k=0\), the first three levels are \(2,3,4\) out of eight. At \((i,k)=(1,0)\), a move \((1,-1)\) holds level three and the rescaled base bound is \(5D/8\). The move \((1,-2)\) reaches level two and compares \(6L_2/8\) with \(5L_1/8\). Rescaling gives the signed difference \((5/2)(L_2-L_1)+L_2/2\), the radial term that produces the square difference in the cross term.

## 10. Completing the space without losing prices



It remains to assemble Proposition 5, stated in Section 2. The fan inequality holds for any midpoint already present. Random placement lets us add formal midpoints first, then use the fan to take the metric completion. Proposition 1 provides the midpoints and Proposition 4 their inequality, and the closure properties of Section 1 keep the distance a price through the quotient and the completion. The resulting space provides both the quadrangle bound on the original labels and the additional points required for solid cubes, which is how Sections 3 and 5 used it.



**Proof of Proposition 5.** At \(z=x,y\) the negative quarter term gives the upper bound \(d(x,y)^2/4\), so the triangle inequality forces both midpoint half-distances. To construct the points, use formal binary terms over \(Y\). At stage \(n+1\) add midpoint terms for pairs whose maximum depth is \(n\), using two equally weighted placements at their ends. Extend prices to the full term set at each step by mapping other as yet untreated terms arbitrarily into a nonempty old set. The case \(Y=\varnothing\) can use a one-point space. All pairs of depth at most \(n\) retain their distances. In particular a fixed pair stabilizes as soon as the stage covers both depths; each finite test stabilizes at a common stage. The fair assignment gives the two half-bounds exactly by the triangle inequality. Apply Proposition 4 to the stabilized distance.

Identify zero-distance terms, whose distances to every term coincide by the triangle inequality, and complete. The distance is a price on the quotient by choosing representatives of finite lists, and on the completion by approximating every point of the finite list. For any fixed pair of dense endpoints, first extend the CN inequality to every test point by continuity. Now move the endpoints: for two approximating pairs let \(e\) be the sum of their endpoint errors and \(R\) bound their separations. Each midpoint of one pair is within half the separation of the other pair plus \(2e\) of both other endpoints. Applying CN at the midpoint of the other pair gives squared distance at most \(2Re+4e^2\). Thus \(e<\delta\le\min(1,\varepsilon^2/(2R+4))\) suffices for distance less than \(\varepsilon\). The midpoints converge to one point satisfying the inequality for every \(z\).

∎

**Example.** With distinct old labels \(x,y\) at distance \(d>0\), the first stage adds \(b\) at distances \(d/2,d/2\), and the next adds the midpoint \(c\) of \(x,b\). Its distance from \(y\) is at most \(d/4+d/2=3d/4\), and the lower bound from \(x\) is the same. The same stage adds the midpoint of \(b,y\), at distance \(3d/4\) from \(x\) by the same triangle bounds. The five points give the quarter subdivision isometrically. For any pair, summing the intervening quarter gaps gives the upper bound and subtracting their distances from \(x\) gives the matching lower bound. The completion supplies all parameters, with their distances still priced.



## Where simpler approaches stop

Several shorter approaches illustrate why the proof takes these steps. The tests below follow the order of the proof, first the use of the curved space and then its construction, and carry each shorter argument to the number at which it stops.

**Adding cuts.** Finite Euclidean metrics are nonnegative combinations of cut functions. Averaging absolute differences of scalar projections over the sphere gives an isometric embedding of Euclidean space into \(L_1\) after normalization [S18]†. The finite cut-cone characterization says that a metric embeds in \(\ell_1\) exactly when it is a nonnegative combination of cuts [S19]†. Each cut in such a combination gives a coordinate by taking the indicator of one side multiplied by its weight. On a finite family, scalar thresholds produce only finitely many distinct cuts. Integrating their nonnegative weights gives a finite cut combination. Cut functions are prices by the example of Section 1. Flatness would follow at once if prices could be added.

**Example.** On a unit square of bits, the two coordinate cuts have prices given by flattening ranks. The sum has four edges of length one and two diagonals of length two. It would require \(8\le4\) in the squared quadrangle inequality, and dividing the sum by two leaves a violation. Thus the conic hull of cuts cannot be used as the price closure. A price stays a limit of single scaled spectral evaluations.

**Fourier analysis on the rank scheme.** The bilinear forms graphs give a partial precedent for the matrix test. In these graphs, matrices are adjacent when their difference has rank one [S20]†. Here we vary both bases to study equality in individual quadrangles. For Hilbert distances, Fourier analysis of the rank relations gives a strict contraction directly. For a nontrivial character indexed by a rank \(j\) matrix, write \(t=2^m\). A uniform rank-one matrix is \(uv^{\mathsf T}\) with independent nonzero factors, so its sign-flip probability is \((t-2^{m-j})t/[2(t-1)^2]\). Parseval gives \(M_r=4\sum_B\|\widehat f(B)\|^2 P_r(B)\) for \(w(a,b)=\|f(a)-f(b)\|\), with \(P_r\) the flip probability. Since \(P_1\ge t^2/[4(t-1)^2]\) and \(P_m\le1\), the ratio is at most \(4(t-1)^2/t^2<4\) for every \(m\), giving contraction at \(m=4\). At size two the probabilities \((P_1,P_2)\) are \((4/9,2/3)\) for rank-one characters because invertible matrices act uniformly on nonzero vectors, and \((2/3,1/3)\) for full rank characters because two of the six invertibles have trace one. The sharp ratio \(3/2<2\) is achieved by a rank-one character. But CN alone supplies no Hilbert expansion. On a unit tripod the coefficients \(1,1,1,-3\) on leaves and center sum to zero and give \(\sum c_i c_jd_{ij}^2=6\cdot4-18=6\), whereas squared Hilbert distances give \(-2\|\sum c_i f_i\|^2\). Indeed the proposed extremal \(\sqrt{\operatorname{rank}}\) would itself violate the size-two Hilbert bound. Continuity passes a fixed weak inequality between continuous quantities to the price closure. Strict positivity can disappear when taking limits. Scaling a unit two-point cut by \(1/n\) gives positive off-diagonal distances tending to zero. The obstruction to this calculation is the Hilbert hypothesis.

**The Hamming cube as test space.** On the usual binary cube, \(x\mapsto\sqrt m\,x_1\) has mean edge square one and antipodal square \(m\), despite collapsing \(m-1\) directions. An injective rectangular embedding with unequal orthogonal sides also saturates when their squared lengths sum to \(m\). Replaceable axes in matrix space eliminate that ambiguity. A path estimate alone gives \(M_r\le r^2 M_1\) by Cauchy–Schwarz applied to \(r\) edges.

**Negating contraction at the endpoint, or taking an unscaled limit.** At size \(m\), test values of the squared contraction factor strictly below \(m\), here \(m-1/(n+1)\). After normalization a violating price has \(M_m\) strictly above the trial threshold and at most \(m\), with equality at the endpoint allowed. An unnormalized violating sequence can always be rescaled to converge to zero. The compactness bound \(m\sqrt{c_m}\) depends on \(m\), so the limit is taken separately at each size, and one fixed size would not serve configurations of every dimension.

**Symmetrizing the price first.** Averaging the price over symmetries is also problematic: a length taking values zero and two equally has mean square two and square of its mean one. Using RMS would preserve the square but requires closure under that operation. Averaging signed errors of the diagonals would allow cancellation. The full defect has one sign, and averaging nonnegative defects avoids these premises.

**Reading a rectangle off each equality quadrangle.** Even an equality quadrangle can be skew: the Euclidean parallelogram with vectors \((1,0),(1/2,\sqrt3/2)\) has sides of square one, diagonals of squares three and one, and mixed term \(1/2\). Averaging the signed mixed term would hide it. Triples and reflection force pointwise vanishing in the proof. In size two the fixed-axis exchange lacks quotient directions. A separate argument can use nonadditive quadrangles.



**Optional argument (outside the formal check).** For this calculation only, \(R,S,C,J,W\) are binary \(2\times2\) matrices and \(q_a\) is the squared length of Proposition 8. Put \(R=ux^{\mathsf T},S=vy^{\mathsf T},C=uy^{\mathsf T},J=vx^{\mathsf T},W=R+S\) in independent row and column bases. The quadrangle \(0,R,W,S+C\) has rank-one sides and rank-two diagonals \(W,W+C\); its translated frame average vanishes at extremality. Opposite equality gives \(q_a(R)=q_{a+W}(R+C)=q_a(R+C)\), using the additive square for \(W=(R+C)+(S+C)\) in the last step. Transpose to change columns and use edge symmetry to get unit edges. Compare this quadrangle with \(0,R,W,S\) to get \(q_a(W+C)=q_a(W)\) at every base, and transpose to get \(q_a(W+J)=q_a(W)\). The difference \(q_a(W)-2\) flips under \(R\), also under \(R+C\) using \(W+C=(R+C)+S\), and under \(C\) using \(W+J=C+(u+v)(x+y)^{\mathsf T}\). The first two flips preserve it under their sum \(C\), so it is zero. This calculation uses extra quadrangles and does not enter the size-three argument.

∎



**Approximating by vertices.** All scaled subsets of the square root of rank satisfy triangle for the **squared** distance by rank subadditivity, even in limits. The three collinear Euclidean points \(0,1,2\) violate that condition since \(4>1+1\). Approximating by more binary vertices cannot give the solid cube. Interior points must be added in the priced space.

**Exact expected distances.** Exact expectations in random placement already fail for four random bits \(U,1-U,V,1-V\) with independent fair \(U,V\) and old endpoints at distance one. The complementary diagonals have length one and the sides length \(1/2\), requiring \(2\le1\). At the tensor level consider two retractions of a third leg onto either old leg. The geometric product of the two flattening ranks has value \(\sqrt2\) on each of
\[
 a_0b_0c_0+a_1b_0c_1,\qquad a_2b_1c_2+a_2b_2c_3.
\]
Their rank pairs are \((2,1),(1,2)\), but disjoint supports in the three legs give \((3,3)\) on their sum, so the geometric product is \(3>2\sqrt2\). The cover envelope repairs precisely this inequality, and its witness equality is what makes it usable on an old configuration.

**Routing the whole crossed tensor, or its entries.** Routing the whole crossed tensor over either cut requires rank \(|\alpha||\beta|\), since both flattenings are permutation matrices. The two normalized hub costs would both be \(p+q\); their squared sum exceeds the budget by \(4pq\) when both weights are positive and meets it when either weight is zero. At \(p=q=1\) the squared sum is eight and the budget is four. Expanding instead into individual entries makes both ranks one but has log term count asymptotic to \((p+q)s\). Selecting independent worst coefficients across the two cuts also loses the budget: complementary pairs \((2,0),(0,2)\) could be combined into \((2,2)\). The exact coefficient sum and its common spectral witness address both failures together.

**Raw lattice lengths, or substitution on the rays.** A raw lattice increment length can oscillate under scaling, as in the two-point pullback. Even after homogenization an on-ray substitution in (2) need not bound the difference: in the sup norm with coordinate vectors \(a,b\), the three norms in \(\Theta_{a,b}(M(a+b))\) are all \(M\) for integer \(M\ge1\), and the reflected ray has the same defect zero. This tests the inference from homogeneity alone. Summing signed differences on a strip is what recovers the direction, with residual at most \(36(\mathsf N(a)+\mathsf N(b))^2\) divided by the width of the strip.

**Midpoint placement alone, or one fixed scale.** The midpoint bound from random placement alone is also insufficient: in the sup plane, the midpoint of \((-1,0),(1,0)\) is at distance one from \((0,1)\), exactly the distance from either endpoint. The midpoint square defect is zero, whereas the required bound is \(-1\). The tilted fan introduces the missing first-order term. Within the fan, a fixed extrapolation length \(A\) leaves the term \(F_0/A\) before division by \(\theta\), and a fixed \(T\) leaves the slack \([D^2+(D+h)^2+4D(D+h)]/T\). Matching the \(A^2\) terms and then sending \(T\) to infinity restores \(D^2\).





## Role of the alternative

### What the alternative is used for

The alternative establishes an inclusive disjunction for each coefficient field. The priced extension supplies the four-point inequality for rank averages and the segments for exact interpolation. The crossing estimate enters the extension through the stable-length parallelogram law and the fan midpoint estimate. The Euclidean realization supplies the flat branch. The verified uses end with the disjunction.

### How the branches arise

The contracting branch would give a single natural size \(m\ge2\) and real factor \(1\le s<\sqrt m\) that bound \(\sqrt{M_m(w)}\) by \(s\sqrt{M_1(w)}\) for every price on binary \(m\times m\) matrices, where \(M_r\) averages the squared cost from a uniform base along an independent uniform rank-\(r\) increment. The proof takes contraction directly when it holds, and otherwise tests \(s=\sqrt{m-1/(n+1)}\) for \(n\ge0\) to obtain violating prices. The rank bound makes their rank-one means positive, and normalization and compactness yield a price with rank-one mean one and full-rank mean \(m\). In size \(m\ge3\), rank rigidity turns this saturation into squared distances equal to ranks of differences, so diagonal binary matrices have squared distances equal to the number of differing coordinates. The priced completion preserves those distances and supplies the segments for filling the solid cube, and for any map from a finite label set into \(\mathbb R^k\) the proof chooses \(m=k+3\), uses the first \(k\) coordinates, and pulls back and rescales the cube metric to obtain the required Euclidean price.

### Where the hypotheses come from

The field is the only hypothesis on the alternative. The alternative takes an arbitrary coefficient field \(K\) as input. Both branches use tensor prices over this same field. The rank tests use matrices over the two-element field for every choice of \(K\). The proof obtains its local contraction and noncontraction premises by splitting on whether the uniform contraction bound holds. The proof keeps \(K\) arbitrary throughout. Noncontraction enters only to choose extremizers in dimensions large enough for the configuration.

Each clause of the two definitions answers to one step of the proof.

- The bound \(s^2<m\) is strict because \(s=\sqrt m\) holds for every price by Proposition 6. The condition \(m\ge2\) makes every trial factor \(s_n=\sqrt{m-1/(n+1)}\) satisfy \(1\le s_n<\sqrt m\), so each is admissible, and the restriction \(s\ge1\) costs no generality, since a bound with \(s<1\) implies the bound with \(s=1\), which is admissible because \(1<m\).
- Contraction is uniform over all prices at one size. Its negation yields a violating price for each trial factor at every size, which the compactness argument consumes.
- \(M_r\) uses a uniform base and an independent uniform increment of rank \(r\). With these weights the frame average of the quadrangle defect is exactly \(2(M_i+M_j-M_{i+j})\).
- Flatness quantifies over every \(k\ge0\), every finite \(V\) and every map \(\xi\), repetitions included. It is equivalent to pricing the induced metric on every finite subset of every Euclidean space. Finiteness gives the bound on the coordinates used for rescaling, and no injectivity is needed because the final price is a pullback along the original labels.
- Proposition 8 applies for \(m\ge3\), and \(m\ge k\) leaves enough cube coordinates for the construction. Any \(m\ge\max(3,k)\) works, and the proof takes \(m=k+3\).

### Beside classical arguments

*The dichotomy.* By the metric type theorem of Bourgain, Milman and Wolfson, a metric space with no BMW type \(p>1\) contains Hamming cubes of every dimension with distortion arbitrarily close to one [S21]†. Here, under noncontraction, compactness of the closed bounded distance tables gives an exact normalized extremizer at each size \(m\ge2\). After normalizing to \(M_1=1\), the near-extremizing prices at the chosen size have \(M_m\) tending to \(m\), and continuity of the two rank averages gives \(M_1=1\) and \(M_m=m\) at the limit. For \(m\ge3\), its diagonal matrices yield the vertices of a Euclidean cube, which extend to an isometric solid cube in the priced completion.

*The sharp bound.* Enflo sums four-point inequalities on quadrangles formed by antipodal vertices and their first-coordinate flips, then inducts on opposite faces [S22]†. For CAT(0) targets, Bačák iterates the four-point inequality to obtain the sharp quadratic cube bound with constant one [S23]†. For a map from an \(m\)-dimensional Hamming cube into a CAT(0) space, this bound says that the mean squared distance between images of antipodal vertices is at most \(m\) times the mean squared distance between images of adjacent vertices [S23]†. Here averaging over row and column bases forces equality on every pair of disjoint blocks at saturation. On the Hamming cube equality is not rigid, as the single-coordinate map of the preceding section shows.

*Rigidity.* Exchange makes the mixed term constant over transverse rank-one pairs at each base, and reflection forces that constant to vanish. Šemrl classifies adjacency-preserving maps between matrix spaces under hypotheses on the division ring, matrix sizes and ranks [S24]†. The adjacency classification concerns maps. The calculation here constrains a mixed term of the squared distance. Berg and Nikolaev characterize CAT(0) geodesic metric spaces by requiring the squared quadrangle inequality for every quadruple, and Sato gives a shorter proof of the criterion [S25]†. The Euclidean case of the criterion allows skew parallelograms at equality.

*The midpoint inequality.* Sato's argument derives the midpoint inequality from the quadrangle inequality in a geodesic space [S26]†. Proposition 4 works in the opposite order, since in this paper the quadrangle inequality for prices is a consequence of CN. If the quadrangle inequality were known for all quadruples of a priced space with exact midpoints before CN, the subdivision argument might replace part of Sections 8 and 9. That route is not examined here.

*Filling.* The flat quadrilateral and flat strip theorems of Bridson and Haefliger give precedents for interpolation [S27]†. Here we fill one coordinate at a time inside a space whose metric remains a price. In particular, the Euclidean realization uses the fact that the completion’s entire metric is a price. A nonpositively curved ambient space alone would not do. A Hexagon preprint contributed by Oliver Korten reports a compact, finite-dimensional CAT(0) space with a finite subset whose distances cannot be realized over any field by a single scaled, direct-sum-additive Strassen spectral point [S28]†. The theorem leaves open whether the same distances belong to the closure defining prices here.

*Extension.* Zorn’s lemma gives maximal closed Strassen preorders, and the proof of Strassen duality uses such extensions to obtain spectral points [S29]†. Proposition 1 extends to new labels and keeps every old wire value, which those extensions do not address. For finitely many old labels, preserving the value of their binary-wire product fixes the sum of their old prices. The upper bound on each old price then forces every one of them to be retained.

*The crossing.* The graph-tensor flattenings discussed in the introduction give individual cut bounds [S30]†. Khoruzhii’s integral crossing lemma writes the crossed identity over the integers as a sum of terms, each factoring across one of the two cuts. Its subset states are graded by half-odd-integer weights, and the logarithm of the cumulative number of states of energy at most \(T\) is of order \(\sqrt T\) [S31]†. Pokutta chooses the label alphabets on exact energy levels while retaining a cumulative bound for intermediate states [S32]†. Khoruzhii credits Anthropic’s earlier crossing construction, whose pieces sum to a factorial multiple of the crossed identity [S33]†. In the integral decompositions of Khoruzhii and Pokutta, each summand factors across one of the two cuts. Proposition 2 uses the determinant to bound both flattening ranks of each coefficient at complementary degrees \(N,H-N\). The spectral sum bound then selects one coefficient for both cuts.



## Sources and checking

A proof assistant checked the alternative over an arbitrary field, including the results stated as Propositions 1 to 9. The check of the alternative’s foundational assumptions reported only standard assumptions.

As described under Notation, † marks individual literature claims and comparisons outside the formal check. The source evidence for the metric-type theorem and the squared quadrangle criterion includes secondary accounts. The formal check also excludes the manuscript’s reconstruction of the proofs, its worked examples, illustrations, failed shortcuts, informal derivations and the optional size-two argument. No downstream use is verified. An assumption check for a downstream route has not been run.

## Bibliography

- [S1] V. Strassen. *The asymptotic spectrum of tensors*. Journal für die reine und angewandte Mathematik 384 (1988), 102–152. <https://www.degruyterbrill.com/document/doi/10.1515/crll.1988.384.102/html>

- [S1], [S12] Matthias Christandl, Koen Hoeberechts, Harold Nieuwboer, Péter Vrana and Jeroen Zuiddam. *Asymptotic tensor rank is characterized by polynomials*. arXiv:2411.15789v1 (2024). §3. <https://arxiv.org/html/2411.15789v1>

- [S2], [S30] Matthias Christandl, Péter Vrana and Jeroen Zuiddam. *Asymptotic tensor rank of graph tensors: beyond matrix multiplication*. Computational Complexity 28 (2019), 57–111. Linked arXiv v2, §1.1, Definition 1.1.1 and Example 1.1.21. <https://arxiv.org/pdf/1609.07476v2>

- [S3], [S6] Matthias Christandl, Péter Vrana and Jeroen Zuiddam. *Universal points in the asymptotic spectrum of tensors*. Journal of the American Mathematical Society 36 (2023), 31–79. Linked arXiv v3, §§1.1–1.2 and 3. <https://arxiv.org/pdf/1709.07851v3>

- [S4] Josh Alman, Baitian Li and Kevin Pratt. *The edge of the asymptotic spectrum of tensors*. arXiv:2604.01386v2 (2026), abstract and Theorem 1.1. <https://arxiv.org/html/2604.01386v2>

- [S5], [S11], [S21] J. Bourgain, V. Milman and H. Wolfson. *On type of metric spaces*. Transactions of the American Mathematical Society 294 (1986), 295–317. Theorem 2.6. DOI 10.1090/S0002-9947-1986-0819949-8. <https://paperzz.com/doc/9085303/mlnpii%5Eiilnp.---american-mathematical-society>

- [S5], [S21] Assaf Naor. *An introduction to the Ribe program*. Japanese Journal of Mathematics 7 (2012), 167–233. Linked arXiv edition, §2.4. <https://arxiv.org/pdf/1205.5993>

- [S7] Mostafa Bachar and Mohamed Amine Khamsi. *Approximations of Fixed Points in the Hadamard Metric Space CATₚ(0)*. Mathematics 7 (2019), 1088. §1, after inequality (1). <https://www.mdpi.com/2227-7390/7/11/1088>

- [S8], [S31], [S33] Kirill Khoruzhii. *Crossing Decomposition for Subquadratic Noncommutative Circuits*. Lemmata, v1 (2026), §§3–5, Lemma 1 and the discussion after (8). <https://lemmata.iol.berlin/crossing-decomposition>

- [S9] Takefumi Kondo and Tetsu Toyoda. *Uniform estimates of nonlinear spectral gaps*. Graphs and Combinatorics 31 (2015), 1517–1530. Linked arXiv v2, §1, including (1.5). <https://arxiv.org/pdf/1308.4493v2>

- [S10], [S27] Martin R. Bridson and André Haefliger. *Metric Spaces of Non-Positive Curvature*. Springer, 1999. II.1.9(1)(c), p. 163, and II.2.11 and II.2.13, pp. 181–182. <https://webhomes.maths.ed.ac.uk/~v1ranick/papers/bridsonhaefligerx.pdf>

- [S13], [S25] I. D. Berg and I. G. Nikolaev. *Quasilinearization and curvature of Aleksandrov spaces*. Geometriae Dedicata 133 (2008), 195–218. See the publisher’s abstract and the statement reproduced in Sato’s Theorem 1.1. <https://link.springer.com/article/10.1007/s10711-008-9243-3>

- [S13], [S17], [S25], [S26] Takashi Sato. *An alternative proof of Berg and Nikolaev’s characterization of CAT(0)-spaces via quadrilateral inequality*. Archiv der Mathematik 93 (2009), 487–490. Linked Kyoto preprint (2008), Theorem 1.1, Lemma 2.2(ii) and (2.1), (2.4)–(2.6). <https://www.math.kyoto-u.ac.jp/preprint/2008/08sato.pdf>

- [S14], [S29] Avi Wigderson and Jeroen Zuiddam. *Asymptotic spectra: Theory, applications, and extensions*. Bulletin of the American Mathematical Society 63 (2026), 199–331. Linked author version, Theorem 3.11, Lemmas 3.12–3.13 and §3.4. DOI 10.1090/bull/1880. <https://www.math.ias.edu/~avi/PUBLICATIONS/Wigderson_Zuiddam_Final_2025.pdf>

- [S15] Filippo Cerocchi and Andrea Sambusetti. *A quantitative bounded distance theorem and a Margulis’ lemma for Zⁿ-actions, with applications to homology*. Groups, Geometry, and Dynamics 10 (2016), 1227–1247. Linked arXiv v2, pp. 1–2. <https://arxiv.org/pdf/1412.6516v2>

- [S16] Iosif Petrakis. *Mathematics for Physicists II*. Fakultät für Physik, Ludwig-Maximilians-Universität München, 2019. Theorem 4.2.2. <https://www.math.lmu.de/~petrakis/Script.pdf>

- [S18] Michel X. Goemans (lecturer) and Punyashloka Biswal (scribe). *18.409: Topics in TCS: Embeddings of Finite Metric Spaces, Lecture 1*. Massachusetts Institute of Technology, 2006. Proof of Theorem 5, p. 3. <https://math.mit.edu/~goemans/18409-2006/lec1.pdf>

- [S19] Stanislav Jabuka and Ehsan Mirbagheri. *On ℓ₁ embeddings of finite metric spaces, and sphere-of-influence graphs*. arXiv:2512.18975v1 (2025), Theorem 2.3. <https://arxiv.org/html/2512.18975v1>

- [S20] Andries E. Brouwer, Sebastian M. Cioabă, Ferdinand Ihringer and Matt McGinnis. *The smallest eigenvalues of Hamming graphs, Johnson graphs and other distance-regular graphs with classical parameters*. Journal of Combinatorial Theory, Series B 133 (2018), 88–121. Linked author manuscript, §7. <https://backoffice.biblio.ugent.be/download/8591054/8612223>

- [S22] Per Enflo. *On the nonexistence of uniform homeomorphisms between Lₚ-spaces*. Arkiv för Matematik 8 (1970), 103–105. §2, p. 104, (2) and the following induction. <https://projecteuclid.org/journals/arkiv-for-matematik/volume-8/issue-2/On-the-nonexistence-of-uniform-homeomorphisms-between-Lp-spaces/10.1007/BF02589549.pdf#page=2>

- [S23] Miroslav Bačák. *Old and new challenges in Hadamard spaces*. Japanese Journal of Mathematics 18 (2023), 115–168. Linked arXiv v2 (2018), Definition 2.4 and Corollary 2.5, p. 5. <https://arxiv.org/pdf/1807.01355v2>

- [S24] Peter Šemrl. *The optimal version of Hua’s fundamental theorem of geometry of rectangular matrices*. Memoirs of the American Mathematical Society 232, no. 1089 (2014). DOI 10.1090/memo/1089. <https://www.zanotowane.pl/1150/1205/>

- [S28] GPT 6.3 Astra (mathematics and text), contributed by Oliver Korten. *A CAT(0) space with a non-Strassen finite subset*. Hexagon, v1 (2026). Definition of a Strassen metric and Theorem 1, p. 1. <https://hexagonmath.org/pdf/2612.01475v1>

- [S32] Sebastian Pokutta. *Exact-energy crossing decompositions and balanced fusion*. Lemmata, v1 (2026). Theorem 1 and its proof. <https://lemmata.iol.berlin/energy-shell-crossings>

- [S33] Claude and Anthropic. *A 2^{o(n)} Time Algorithm for 3-SAT*. Hexagon, v1 (2026). Appendix B, Lemma 10 and (53)–(56). <https://hexagonmath.org/pdf/2610.00577v1>
