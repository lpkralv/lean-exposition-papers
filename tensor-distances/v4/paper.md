# Flatness or contraction over an arbitrary field

> **Exposition only.** The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Comparisons with earlier work concern the source argument and make no claim of priority. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Fix a field \(K\). A function on tensors over \(K\) that is normalized, multiplicative and subadditive over sums of local linear images assigns to each pair of parties a number in \([0,1]\): the base-two logarithm of its value on the two-level diagonal tensor joining them. These numbers form a pseudometric on the parties. A *price* is any pseudometric obtained from such ones by pulling back, scaling and passing to limits. Theorem D.2 of the source says that for every field one of two things holds. Either every finite configuration of points in a Euclidean space, with its Euclidean distances, is a price over \(K\). Or, at some size \(\mu\), every price over \(K\) on the binary matrices \(M_\mu(\mathbb F_2)\) satisfies a comparison between full-rank and rank-one steps that is better, by one uniform factor, than the comparison all prices satisfy.

Most of the paper is about the comparison all prices satisfy. It is a statement about curvature: every price is the pullback of the metric of a complete space of nonpositive curvature whose own metric is again a price (Proposition 7). The proof derives it from the tensor axioms alone, through an integral polynomial identity for two crossing wires (Proposition 3) and the inequality that the identity imposes on any eight points of a price space (Proposition 5). None of this needs a hypothesis on the field.

## 1. Introduction

### 1.1 Tensors, spectral functionals and prices

Fix a field \(K\). A tensor over a finite label set \(I\) has one finite-dimensional vector-space factor over \(K\) for each party \(i\in I\). A **restriction** \(S\preceq T\) is the application of a linear map on each party. A **cover** allows a sum of restrictions into the same output factors.
\[
 S=\left(\bigotimes_{i\in I} L_i\right)T,
 \qquad
 S=\sum_r\left(\bigotimes_{i\in I}L_{r,i}\right)T_r
 \quad\text{for a cover by }(T_r)_r .
\]
The tensor \(1\) has a one-dimensional factor at each label and scalar entry one. For tensors on the same party set, \(S\otimes T\) takes the Kronecker product party by party. Its factor at \(i\) is the tensor product of the two factors at \(i\).
A **spectral functional** is a nonnegative real function on tensors with
\[
 F(1)=1,\qquad F(S\otimes T)=F(S)F(T),\qquad
 F(S)\le\sum_r F(T_r)\quad\text{for every cover of }S .
\]

The name follows Strassen's theory of the asymptotic spectrum, but the axioms are not the standard ones, and the difference should be kept in mind when comparing with that literature.
Strassen's spectral points satisfy direct-sum additivity and normalization on diagonal tensors [1].
The axioms here use normalization at the tensor unit and the cover inequality. Singleton covers give monotonicity under restriction. No other property of a spectral functional is used below.
Strassen's spectral theorem detects the asymptotic restriction preorder by comparing values over the compact spectrum [1]. The proofs in this paper do not use that theorem.

A **wire** \(W_b(x,y)\) is the size-\(b\) diagonal tensor with unit factors away from its endpoints.
\[
 W_b(x,y)=\sum_{j=1}^b e_j\otimes e_j\quad\text{at its endpoints}.
\]
For coincident endpoints group both factors at that party. For a spectral functional \(F\) on a finite party set, its **wire logarithm** on that set is
\[
 e_F(x,y)=\log_2 F(W_2(x,y)).
\]
A pairwise function \(w\) on \(Y\) is a **price over \(K\)** if every finite pullback is a coordinatewise limit of nonnegative multiples of wire logarithms.
\[
 (u,v)\longmapsto w(g(u),g(v))\in
 \overline{\{c e_F:c\ge0,\ F\text{ spectral over }K\text{ on }I\}}
 \quad(g:I\to Y,\ I\text{ finite}).
\]
The map \(g\) may repeat labels. To see that \(e_F\) is itself a price, take any map \(g:I\to Y\) into the party set of \(F\). Regroup each tensor on \(I\) by collecting its factors in the fibers of \(g\), with unit factors at unused parties. Evaluating the regrouped tensor by \(F\) defines a spectral functional on \(I\), since regrouping preserves the unit, products and covers. A grouped wire on \(u,v\) is the wire on \(g(u),g(v)\). Thus the pullback already occurs in the approximating cone at scale one.

A **price space** over \(K\) is a set carrying a price over \(K\). Positive-size self-wires are equivalent to the unit, and exchanging endpoints preserves wire value. Two wires can be contracted at a shared middle party to give a wire between the outer parties. These properties give symmetry, zero self-distance, and the triangle inequality for the wire logarithms. The size-two wire restricts to the tensor unit and is covered by two copies of it, so the logarithms lie in \([0,1]\). Every price is therefore a pseudometric. These axioms pass to finite pullbacks, scaling and limits. Prices are also preserved by these three operations.

For \(c\ge0\) a **two-point cut price** of length \(c\) assigns distance \(c\) to the two distinct points and zero on the diagonal. Its pullback along a two-valued map is a cut price.
Matrix rank is a two-party spectral functional over every field by multiplicativity under Kronecker product and subadditivity under sums and restrictions.
It gives the unit cut, which can then be scaled and pulled back.
The cut prices are the explicit examples from which the paper starts. Every other price it uses is produced from given ones, by the three operations just named or by the extension of Section 4. Nothing in the definition says that the sum of two prices is a price, and Section 15.1 shows why the direct attempt to prove it, by averaging the functionals, fails.

The wire costs bound what tensor networks can do with local linear maps. This paper derives a geometric constraint on those costs from the tensor operations themselves.

### 1.2 Rank energies and the theorem

Put \(\mathcal M_\mu=M_\mu(\mathbb F_2)\), the square matrices of size \(\mu\) over the two-element field. The size \(\mu\) and the increment rank \(r\) are nonnegative integers. Write \(\mathcal E_r(w)\) for the average of squared distances over a uniform base matrix and an independent uniform rank-\(r\) increment.
\[
 \mathcal E_r(w)=\operatorname{avg}_{A\in\mathcal M_\mu,\,\operatorname{rank}U=r} w(A,A+U)^2 .
\]
An empty average is defined to be zero.

**Theorem.** Let \(K\) be any field. At least one of the following holds.

1. For every integer \(k\ge0\), every finite set \(V_0\), and every map \(E:V_0\to\mathbb R^k\), the function \((a,b)\mapsto\|E(a)-E(b)\|_2\) is a price over \(K\).
2. There exist an integer \(\mu\ge2\) and a real \(s\ge1\) with \(s^2<\mu\) such that every price \(w\) over \(K\) on \(M_\mu(\mathbb F_2)\) satisfies
   \[
      \sqrt{\mathcal E_\mu(w)}\le s\sqrt{\mathcal E_1(w)}.
   \]

Call the second alternative **strict contraction over \(K\)**. The first alternative is called **flatness over \(K\)**.

Three remarks help in reading the statement.

*Where the field enters.* The field \(K\) supplies the scalar entries and local linear maps for the tensor covers. The crossing certificate has integral coefficients, so its two decompositions apply over this same field. The matrices in the rank comparison use \(\mathbb F_2\) for every \(K\).

*Why binary matrices and rank.* Over \(\mathbb F_2\) the two diagonals of a square \(A,A+U,A+U+V,A+V\) have the same increment \(U+V=U-V\), so on averaging over uniform translated flags with disjoint diagonal supports the quadrangle inequality involves only rank energies, and the diagonal 0/1 matrices form a cube on which the rank of a difference is the Hamming distance. Full-rank increments supply diagonals of maximal rank and rank-one increments supply the edges of the resulting cubes. The averaged quadrangle inequality compares their mean squares, and the square roots in the statement restore distance units. The averaging is over the translated matrix flags defined in Section 11, and the quadrangle inequality is recalled in Section 10.

*Why the inequality is strict.* The universal bound is \(\mathcal E_\mu\le\mu\mathcal E_1\), so \(s^2<\mu\) requires a strict improvement. The same \(s\) must work for all prices at the chosen size. If strict contraction fails, then for every matrix size \(\mu\ge2\) and every squared threshold \(t_0\in[1,\mu)\), a price on \(M_\mu(\mathbb F_2)\) has \(\mathcal E_\mu>t_0\mathcal E_1\), supplying prices that approach the universal rank bound at that size. Any factor below one can be increased to one, and \(\mu=1\) would leave no admissible threshold.

The theorem is a disjunction and nothing more. The proof does not show that the two alternatives exclude one another, and it leaves open which of them is available for a given field (Section 16.4).

### 1.3 Nonpositive curvature in the midpoint form

One more definition is needed to state the intermediate results.

For a metric \(d\), the **Bruhat–Tits CN midpoint inequality** compares the distance to a midpoint \(m\) of \(x,v\) with the distances to its endpoints.
\[
 d(z,m)^2\le\tfrac12[d(z,x)^2+d(z,v)^2]-\tfrac14d(x,v)^2
 \quad\text{for all }z.
\]
A complete CN space is a complete metric space in which every pair admits a point satisfying the displayed inequality. Testing at the endpoints gives the half-length upper bounds, and the triangle inequality gives equality.
With geodesics available, the Bruhat–Tits CN inequality characterizes CAT(0) spaces [2].
It is the midpoint case of squared-distance convexity along a geodesic [3].
Section 10 collects what is used about such spaces. The reader who knows CAT(0) geometry can take "complete CN space" to mean "complete CAT(0) space"; the midpoint form is the one that can be verified for prices, because a price comes with distances and no geodesics.

### 1.4 What was known

Two bodies of work meet in the statement.

On the tensor side, the starting point is Strassen's spectral theorem quoted in Section 1.1. Polynomial degeneration, which singles out one coefficient of a polynomial family of tensors, belongs to the same theory [1]. The quantum functionals of Christandl–Vrana–Zuiddam use complex scalars [1]. Vrana's extension of spectral points and localization of the spectrum [8] are the closest antecedents of Sections 3 and 4. Asymptotic rank estimates for graph tensors, which are built from wires on the edges of a graph, concern the evaluated tensor [9]. Over an arbitrary field the one explicit spectral functional used in this paper is matrix rank, which gives the cut prices.

The metric side starts from a cube. Enflo's cube inequality compares the diagonals of a cube with its edges [5]. Its constant-one form follows from CAT(0) curvature [3, 6]. The Berg–Nikolaev four-point characterization derives CAT(0) curvature from the squared quadrangle inequality in geodesic spaces [3, 6]. Mendel's Hamming-cube dichotomy draws on the Bourgain–Milman–Wolfson metric-type argument [7]. In that argument a family of metric spaces either has nontrivial metric type or contains Hamming cubes almost isometrically [7].

The theorem has the logical form of the second kind of result and takes its inequality from the first kind. What the literature searched for this paper does not contain is the link between the two bodies of work: we found no source that derives a curvature inequality for wire logarithms from spectral axioms, none that studies prices as a class of metrics, and none that poses the alternative itself. Sections 15 and 16 give the comparisons result by result, and Sources and checking says how far the search went.

### 1.5 What stands without a hypothesis, and what the proof adds

Failure of strict contraction is the only hypothesis that ever appears, and it appears late. Four results before it hold over every field and may be of use on their own:

- the integral two-cut decomposition (Proposition 3), whose integer factors keep both cut bounds after reduction to any field;
- the crossing inequality (Proposition 5);
- complete price realization (Proposition 7), which represents every price as the pullback of the distance of a complete space obeying the squared midpoint inequality whose own distance is a price;
- the universal rank bound \(\mathcal E_r\le r\mathcal E_1\) (Proposition 8).

The tools behind them are unconditional as well: the selection of a multiplicative functional below a gauge (Proposition 1), the extension of a price to new points at averaged distances (Proposition 2), the matched count of states (Proposition 4) and the parallelogram law for averaged lattice lengths (Proposition 6). The cube-filling extension of Proposition 11 holds in every complete CN space.

The later steps are conditional. If strict contraction fails, Proposition 8 supplies a normalized price saturating the rank bound, that is, attaining equality in it. Rank rigidity identifies its squared distance with rank for \(\mu\ge3\) (Proposition 10, using the exchange lemma of Proposition 9), and the application of cube filling realizes every finite Euclidean configuration (Proposition 11).

Beyond the results it cites, the proof contributes three things. It obtains curvature from tensor restrictions: two complementary cuts of the same integral coefficient control a joint bridge budget, which leads to the squared midpoint inequality. It keeps the price class closed under the constructions that curvature needs, so that the complete CN space is itself a price space. And it replaces the near-isometric cubes of the classical dichotomy by exact ones: equality in the quadrangle inequality identifies the saturated price with the square root of rank, and the diagonal matrices then give cube vertices whose distances extend to the solid Euclidean cube.

## 2. The proof in outline

### 2.1 The template, and what it lacks

The classical dichotomy of Bourgain, Milman and Wolfson, cited here through Mendel's survey, has the logical form of the Theorem: a family of metric spaces either has nontrivial metric type or contains Hamming cubes almost isometrically [7]. The model inequality on a cube is Enflo's, which compares the diagonals of a cube with its edges [5].

Here the cube is replaced by the binary matrices \(\mathcal M_\mu\), an edge by a rank-one increment and a diagonal by a full-rank increment. A path of \(r\) rank-one steps and the Cauchy–Schwarz inequality give every pseudometric on \(\mathcal M_\mu\) the bound \(\mathcal E_r\le r^2\mathcal E_1\), and the ordinary rank distance attains it: on \(M_2(\mathbb F_2)\) its rank-one mean square is one and its full-rank mean square is four. The theorem is about the linear bound \(\mathcal E_\mu\le\mu\mathcal E_1\). On the diagonal matrices it is the relation between the diagonals and the edges of a cube, which a Euclidean cube satisfies with equality. It is the constant-one form of Enflo's cube inequality, which holds in CAT(0) spaces [3, 5, 6]. So the template can start only after prices are known to be nonpositively curved, and three things are missing.

1. *Curvature.* A price is defined by closure. Nothing in the definition provides a midpoint between two points, let alone the CN inequality for one.
2. *Staying in the class.* The first alternative asks for Euclidean configurations that are prices. At the end of the argument these are found inside a solid cube that lies in an ambient space, so the metric of the ambient space must itself be a price. The class of prices is closed under pullback, scaling and limits; the explicit prices one starts from are cuts.
3. *Exactness.* The classical conclusion is a family of almost isometric cubes [7]. The first alternative needs every distance exactly, between arbitrary points of the solid cube, so the equality case of the inequality has to be rigid.

The spectral axioms are the only input. Everything has to come from multiplicativity and the cover inequality.

### 2.2 The central identity: two cuts of one coefficient

Take two wires that cross: one from \(x\) to \(v\) and one from \(y\) to \(u\). Write \(a,b,c,d\) for the indices at \(x,y,v,u\). The tensor of the two wires is \(\mathbf1_{a=c}\mathbf1_{b=d}\). Group the four parties as \(\{x,y\}\) against \(\{v,u\}\), the cut \(AB\), or as \(\{x,u\}\) against \(\{y,v\}\), the cut \(AD\). In both groupings the flattened matrix is an identity or a permutation matrix of full rank, so a single bridge across either cut must carry both wires at full size. If the wires have logarithmic sizes \(p\) and \(q\) on some common scale, each bridge is charged \(p+q\).

Proposition 3 writes the same tensor as a sum of integer tensors. The indices are taken from two classes \(\alpha,\beta\) of *states*, pairs of finite sets of nonnegative integers of equal size with a prescribed energy; \(C(E_0)\) is the number of states of energy at most \(E_0\), and \(H\) is twice the sum of the two prescribed energies. Then
\[
 \sum_{\nu_0=0}^{H}\Psi_{\nu_0}(a,b,c,d)=\mathbf1_{a=c}\mathbf1_{b=d},
 \tag{2.1}
\]
where \(\Psi_{\nu_0}\) is a sum of at most \((\nu_0+1)C(\nu_0)\) products of a function of \((a,d)\) and a function of \((b,c)\), which are the two sides of \(AD\), and also a sum of at most \((H-\nu_0+1)C(H-\nu_0)\) products of a function of \((a,b)\) and a function of \((c,d)\), the two sides of \(AB\). The pieces \(\Psi_{\nu_0}\) are the coefficients of a polynomial determinant whose value at \(X=1\) is the crossing; the bound in one cut comes from a truncated orthogonality relation at low degree, and the bound in the other cut from a reciprocity \(X\mapsto1/X\) that exchanges the two cuts and the degrees \(\nu_0\) and \(H-\nu_0\).

The matrix is built so that the two coincidence tests in the crossing pass through one set of weighted channels; Section 5 begins with that derivation and with the smallest case, in which the ranks across the two cuts trade places as the degree runs from \(0\) to \(16\).

These are upper bounds, and nothing is claimed from below. A piece of low degree has a short decomposition across one cut and a piece of high degree across the other, and for every piece the two bounds are tied. Proposition 4 shows that \(\log C(E_0)\) grows like \(c_*\sqrt{E_0}\) with one constant \(c_*\) serving as upper bound and as limit. Choose the classes at scale \(m\) with logarithmic sizes about \(pc_*\sqrt m\) and \(qc_*\sqrt m\); this takes energies about \(p^2m\) and \(q^2m\), so \(H\le2(p^2+q^2)m\). In units of \(c_*\sqrt m\) the two leading normalized bridge charges of \(\Psi_{\nu_0}\) are \(\sqrt{(H-\nu_0)/m}\) and \(\sqrt{\nu_0/m}\), and
\[
 \frac{H-\nu_0}{m}+\frac{\nu_0}{m}=\frac Hm\le2(p^2+q^2).
 \tag{2.2}
\]
A spectral functional is subadditive over the \(H+1\) pieces of (2.1). One piece therefore carries the value of the crossing up to the factor \(H+1\), whose logarithm is negligible against \(\sqrt m\). Routing that one piece across each cut in turn, and passing from spectral functionals to prices, gives the crossing inequality (Proposition 5). For eight points of a price space, with input rates \(p,q\ge0\), put
\[
 I=p\,w(x,v)+q\,w(y,u)
\]
for the cost of the two wires, and let \(C_{AB}\) and \(C_{AD}\) be the costs of the arms that join the four endpoints to a pair of hubs \(o,o'\) on the two sides of \(AB\), respectively \(z,z'\) on the two sides of \(AD\) (the formulas are in Section 7). Then there are \(r_{AB},r_{AD}\ge0\) with
\[
 r_{AB}^2+r_{AD}^2\le2(p^2+q^2),\qquad
 I\le C_{AB}+r_{AB}\,w(o,o'),\qquad I\le C_{AD}+r_{AD}\,w(z,z').
 \tag{2.3}
\]
Evaluating the crossing before cutting it would give \(r_{AB}=r_{AD}=p+q\) and the budget \(2(p+q)^2\). The identity saves \(4pq\).

### 2.3 What the identity buys

Inequality (2.3) no longer mentions tensors. A model calculation shows why its budget is the Euclidean one. Suppose for a moment that distances came from a smooth norm \(N\) on the plane. Take vectors \(a,b_0\) with \(a\ne\pm b_0\) (from here to the end of this section \(a\) and \(b_0\) are vectors, as in Section 8, and the tensor indices of Section 2.2 do not return), put \(c_\pm=a\pm b_0\), \(f_\pm=N(c_\pm)\) and \(\sigma_0=N(a)^2+N(b_0)^2\), and for a large \(M\) run one wire from \(P=Mc_+\) to \(-P\) at rate \(p\) and another from \(P'=Mc_-\) to \(-P'\) at rate \(q\). Put the hubs of \(AB\) at \(\pm a\) and those of \(AD\) at \(\pm b_0\). Adding the two inequalities of (2.3) and halving gives
\[
 p\,\mathcal D+q\,\mathcal D'\le r_{AB}N(a)+r_{AD}N(b_0),\qquad
 \mathcal D=2N(P)-N(P-a)-N(P-b_0),\quad \mathcal D'=2N(P')-N(P'-a)-N(P'+b_0).
\]
Here \(\mathcal D\) is the average, over the two routes, of the length the first wire saves when its ends are moved to the hubs. As \(M\) grows it tends to the derivative of \(N\) at \(c_+\) in the direction \(a+b_0=c_+\), which is \(f_+\) by homogeneity, and \(\mathcal D'\) tends to \(f_-\). The Cauchy–Schwarz inequality and the budget then give
\[
 pf_++qf_-\le\sqrt{2(p^2+q^2)\,\sigma_0}.
\]
Choose \(p=f_+\) and \(q=f_-\). Then \(f_+^2+f_-^2\le2\sigma_0\). The inequality extends to \(a=\pm b_0\) by continuity, and applied to the pair \(c_+,c_-\) it is the reverse one. That is the parallelogram law. With \(r_{AB}=r_{AD}=p+q\), the charges of the budget \(2(p+q)^2\), the same steps give only \(pf_++qf_-\le(p+q)(N(a)+N(b_0))\), which follows from the triangle inequality without any crossing. The saving of \(4pq\) is the difference between bounding two lengths jointly, in the Euclidean way, and bounding each alone.

There is no norm to begin with. Proposition 6 proves the same law for the stable root-mean-square lengths \(N\) of a lattice of points in price spaces with a uniform Lipschitz bound:
\[
 N(a+b_0)^2+N(a-b_0)^2=2N(a)^2+2N(b_0)^2 .
\]
Its proof takes the weights \(p,q\) proportional to the lengths of the inputs, as in the model, and replaces the derivative by an average along a long thin strip of the lattice.

To use this one needs lattices inside price spaces, and this is where the second missing item is met. Proposition 2 adds new points to any price so that each new distance is at most an average of old distances over a random placement of the new points on old ones, and no old distance changes. The old distances survive because the construction keeps the value of one tensor, the product of all old size-two wires, formed at each finite approximation: no old size-two wire can gain, so none can lose. Two equally likely placements produce an exact midpoint. A shared random threshold produces simultaneous subdivisions of many segments. Subdividing the two halves of a segment \(x,v\) with a candidate midpoint \(m\), and then the segments from all subdivision points to a test point \(z\), gives a fan, and a diagonal band in the fan is a pair of lattice sheets to which the parallelogram law applies. Write \(\mathbf h\) for a step along the base at a fixed height, \(\mathbf r\) for a step toward \(z\), and \(Q=N^2\). For every integer \(\mathfrak a\ge0\) the law gives
\[
 Q(\mathbf h-\mathfrak a\mathbf r)=Q(\mathbf h)+\mathfrak a\,[Q(\mathbf h)+Q(\mathbf r)-Q(\mathbf h+\mathbf r)]+\mathfrak a^2Q(\mathbf r).
\]
Three terms on the right can be bounded directly. The radial mesh is \(T\) times finer than the horizontal one; put \(\theta=1/T\), and let \(\varrho_2\) be the mean square distance from the base to \(z\). Then \(Q(\mathbf r)\le\theta^2\varrho_2\). The shared threshold contracts horizontal steps toward \(z\), which gives \(Q(\mathbf h)\le D^2(1-\theta+\theta^2)\). And \(Q(\mathbf h+\mathbf r)\ge D^2\), because paths of such steps start arbitrarily close to \(x\) and to \(v\) as the mesh is refined and end at a common point, while \(w(x,v)=2D\). Together these are an upper bound for \(Q(\mathbf h-\mathfrak a\mathbf r)\) whose term linear in \(\mathfrak a\) is \(\mathfrak a[-\theta D^2+O(\theta^2)]\). A lower bound comes from the test point: no step is shorter than the change it makes in the distance to \(z\). Squared and averaged for the steep step \(\mathbf h-\mathfrak a\mathbf r\), this gives
\[
 Q(\mathbf h-\mathfrak a\mathbf r)\ge\mathfrak a^2\theta^2\varrho_2+\mathfrak a\,[\theta\Gamma-O(\theta^2)],\qquad
 \Gamma=w(z,m)^2-\tfrac12[w(z,x)^2+w(z,v)^2],
\]
because the cross term kept in the square is the change of the squared distance to \(z\) along the base, and that telescopes to the values at the ends. The quadratic terms of the two bounds are the same. Divide by \(\mathfrak a\) and let \(\mathfrak a\) grow, then divide by \(\theta\) and let \(\theta\) tend to zero: what remains is \(\Gamma\le-D^2\), the midpoint inequality of Proposition 7:
\[
 w(z,m)^2\le\tfrac12[w(z,x)^2+w(z,v)^2]-D^2
 \qquad\text{whenever } w(x,m),w(v,m)\le D \text{ and } w(x,v)=2D .
 \tag{2.4}
\]
Adjoining midpoints by Proposition 2 and completing, with (2.4) guaranteeing that midpoints of convergent endpoints converge, gives the statement that the rest of the proof uses: every price is the pullback of the distance of a complete CN space whose own distance is a price.

Now the template runs. In a CN space the squared diagonals of a quadrangle sum to at most the squared sides. Apply this to the square \(A,A+U,A+U+V,A+V\) in \(\mathcal M_\mu\), where \(U\) and \(V\) have ranks \(i\) and \(j\) and occupy disjoint diagonal slots in common coordinates. Over \(\mathbb F_2\) both diagonals have the increment \(U+V\), of rank \(i+j\). Averaging over the basepoint and the coordinates,
\[
 2\bigl[\mathcal E_i+\mathcal E_j-\mathcal E_{i+j}\bigr]
 =\text{the average of the defects (four squared sides minus two squared diagonals)}\ \ge0,
 \tag{2.5}
\]
and induction gives \(\mathcal E_r\le r\mathcal E_1\) (Proposition 8). If strict contraction fails, prices normalized to \(\mathcal E_1=1\) with \(\mathcal E_\mu\) approaching \(\mu\) lie in a compact set, and a limit has \(\mathcal E_\mu=\mu\). Then (2.5) is an equality whenever \(i+j\le\mu\). Because it is an average of nonnegative terms, every square of this kind is an equality case on its own.

Equality in one square does not make its sides orthogonal: a Euclidean parallelogram is an equality case at any angle. Squares that share sides have to be compared. Propositions 9 and 10 do this with exchange moves among rank-one matrices and a third independent direction, which needs \(\mu\ge3\), and conclude that \(w(A,A')^2=\operatorname{rank}(A-A')\) for all pairs. The quantity that has to vanish is the mixed term \(\tfrac12[w(A,A+U+V)^2-w(A,A+U)^2-w(A,A+V)^2]\): equality makes it additive on transversal triples and makes it change sign when the basepoint is translated by \(U\), the exchange moves give it one value \(\lambda\) on all transversal rank-one pairs at a basepoint, and two translations followed by a reflection against a third direction give \(2\lambda=-2\lambda\). This is where matrices are used and the cube of diagonal matrices would not be enough: an exchange move rewrites a sum of two rank-one matrices as a sum of two others, and that is what lets the mixed terms of different rank-one pairs be compared. The diagonal 0/1 matrices are then at mutual distances equal to the square root of the Hamming distance: they are the vertices of a Euclidean cube. In a complete CN space such a vertex set extends to an isometric copy of the solid cube (Proposition 11), again by an equality case, and because the distance of the ambient space is a price, so is the Euclidean distance on every finite subset of the cube.

### 2.4 How the parts fit

The body of the paper proves this forwards.

1. *Sections 3 and 4: staying in the class.* New prices are made here by making new spectral functionals. Proposition 1 selects a multiplicative functional below any gauge in the sense of Section 3 (a ceiling that is normalized, submultiplicative and subadditive over covers), and keeps every inequality of the form \(g(tx)\le c\,g(ty)\) for all \(t\) that the ceiling satisfies. Proposition 2 applies it to a ceiling built from the random placements, and the kept inequalities, applied to the product of all old size-two wires, formed at each finite approximation, are what preserve the old distances. This supplies the midpoints and subdivisions of Section 9.
2. *Sections 5 to 7: the crossing inequality.* Proposition 3 supplies the pieces of (2.1) with their two bounds. Proposition 4 makes the same constant govern the sizes of the input classes and the bounds for the cuts; with two different constants \(0<c_-<c_+\) the budget in (2.3) would be multiplied by \((c_+/c_-)^2\). Proposition 5 selects one piece by the cover inequality and obtains (2.3).
3. *Sections 8 and 9: from crossing to curvature.* Proposition 6 turns (2.3) into the parallelogram law for stable lattice lengths. Proposition 7 applies that law to the fan built with Proposition 2, obtains (2.4), and constructs the complete CN space whose metric is a price.
4. *Sections 10 and 11: the linear bound and its saturation.* Section 10 derives from CN the two four-point inequalities and the opposite-side consequence of equality in the quadrangle inequality. Proposition 8 averages the quadrangle inequality to get (2.5), and under failure of strict contraction produces a normalized price for which every transversal square is an equality case.
5. *Sections 12 and 13: rigidity.* Proposition 9 is the linear algebra over \(\mathbb F_2\) that connects any two rank-one directions by exchange moves. Proposition 10 uses it to show that the saturated price is the square root of rank.
6. *Section 14: the cube.* Proposition 11 fills the cube on the diagonal matrices inside the complete CN space of Proposition 7 and reads off the Euclidean configuration.

Sections 3 to 10, Section 12 and the first halves of Propositions 8 and 11 use no hypothesis. The failure of strict contraction enters in the second half of Proposition 8 and is carried through Propositions 10 and 11.

### 2.5 Adding up

For the first alternative the proof chooses \(\mu=k+3\), providing at least three directions for the cancellation and at least \(k\) coordinates for the configuration. The finite label set gives a common coordinate bound for translation and rescaling into the cube. The pullback is on the original label set, so two coincident points can retain their separate labels at distance zero.

**Proof of the theorem.**

If strict contraction holds, it supplies the second conclusion. Otherwise, for each \(\mu\ge2\), normalize prices whose squared ratios exceed thresholds tending to \(\mu\). The universal bound gives \(\mu\) as an upper bound on their ratios, and a limit of the normalized prices attains it (Proposition 8). For \(\mu\ge3\), exchange and cancellation identify the resulting distance with the square root of rank (Propositions 9–10). Proposition 7 realizes this price in a complete CN space, and Proposition 11 fills the cube spanned by diagonal binary matrices there.

For a configuration in \(\mathbb R^k\), use the cube in dimension \(k+3\). Proposition 11 fits the finite configuration inside that cube by a translation and common rescaling, then pulls back the cube metric and undoes the scale. These operations preserve prices, giving the first conclusion.

∎

## Notation

The table records notation used across sections.

| Symbol | Meaning |
| --- | --- |
| \(K,\mathbb F_2\) | The tensor field and the binary matrix field. |
| \(V_0,k,E\) | A finite label set, its Euclidean target dimension, and a configuration map into \(\mathbb R^k\). |
| \(F,e_F\) | A spectral functional and its pairwise wire logarithm. |
| \(w,d\) | A price and a distance used in a metric comparison. |
| \(X_{P_0,Q_0}(S_0)\) | The increment \(P_0\operatorname{diag}(\mathbf1_{S_0})Q_0\) in invertible coordinates. |
| \(\mu,\mathcal M_\mu,\mathcal E_r\) | Matrix size, binary square matrix space, and squared distance averaged at increment rank \(r\). |
| \(\operatorname{en},\mathcal S_{j,e},C(E_0)\) | Odd-label energy, states of fixed size and exact energy, and the number of states of energy at most \(E_0\). |
| \(H,\nu_0\) | Complementary degree bound and coefficient degree. |
| \(c_*\) | Leading state-count constant. |
| \(p,q,\tau\) | Input weights for crossing and its positive square-completion parameter. |
| \(\langle\cdot\rangle,W_n,N\) | Lattice window mean, lattice prices, and stable length. |

Three conventions hold throughout. A sentence that cites a source reports work from the literature; a dagger (†) marks such a statement from other work where no source is cited. Both are outside the formal check described in Sources and checking. Worked examples, illustrations and motivating remarks are informal, are also outside the checked argument, and carry no mark. Every proof ends with the symbol ∎ on a line of its own.

Logarithms are natural unless the base is written; the wire logarithm \(e_F\) uses base two.

## 3. A multiplicative functional under a prescribed ceiling

A price is a limit of scaled wire logarithms, and the construction used here produces a price with prescribed properties by producing spectral functionals with those properties. Upper bounds are the easy part. Section 4 writes down a function on tensors that satisfies the prescribed averaged upper bounds on the new wires and is normalized, submultiplicative and subadditive over covers. It need not be multiplicative. This section passes from such a function, here called a gauge, to a multiplicative one below it. It is stated for an abstract commutative monoid and uses nothing earlier. Both of its assertions are used in the proof of Proposition 2 and nowhere else: the first produces the spectral functional, and the second, applied before the first, is what lets a lower bound survive the selection, in the form of an inequality between the gauge at \(t\) and at \(tf\) that the selection is required to keep.

Identify two tensors when each is a restriction of the other. Work on the commutative monoid of their equivalence classes, or on any commutative monoid with a finite-cover relation compatible with composition and multiplication, with the singleton self-cover of each element. A **gauge** is a nonnegative function normalized at the unit, submultiplicative, and bounded on a covered element by the sum of its values on the cover. A **contextual comparison** for \(x,y\) with coefficient \(c\ge0\) is the family of inequalities
\[
 g(tx)\le c g(ty)\qquad\text{for every monoid element }t.
\]

> **Proposition 1.** For every gauge \(g_0\) on such a monoid there is a multiplicative gauge \(F\le g_0\) retaining every comparison of \(g_0\). If \(g\) is any gauge and \(f\) satisfies \(g(f)>0\) and \(g(f^j)=g(f)^j\) for every \(j\ge0\), there is a gauge \(h\le g\) retaining every comparison of \(g\) and satisfying \(h(t)\le h(tf)/g(f)\) for every \(t\).

Vrana's extension of spectral points and localization of the spectrum are antecedents [8].
Here the selection lies below a prescribed cover gauge and keeps its contextual comparisons.

**Proof.** Localization supplies the reverse product inequality once powers evaluate multiplicatively. To obtain that power law, we first choose a minimal gauge and then show that its growth under powers is itself a smaller gauge. The second assertion is proved first, in Step 1, because the first assertion uses it in Step 5.

*Step 1: the localization assertion.* With \(g\) and \(f\) as in the second assertion, let \(h(t)\) be the infimum of \(g(tf^j)/g(f)^j\) over \(j\ge0\); the claim is that this \(h\) is a gauge with the three stated properties. The power law for \(f\) makes each quotient one at the unit, and the term for \(j=0\) is \(g(t)\).

The quotients decrease with \(j\). For a product, the quotient at index \(i+j\) is at most the product of the two quotients at \(i,j\). Covers remain covers after multiplication by \(f^j\), so each quotient satisfies the finite-cover bound. Downward directedness allows a single index near the infima for every factor or cover entry. The maximum of finitely many separately chosen indices preserves each upper bound. Contextual comparisons pass to the infimum because the coefficient is nonnegative. Shifting the quotient index by one gives the asserted comparison.

*Step 2: a minimal gauge.* For the first assertion choose a minimal gauge below \(g_0\) retaining its comparisons. A descending chain has a lower bound there by the same directed-infimum argument, so Zorn's lemma applies. Minimality supplies the equality needed for transformations that lower this gauge. Different minimal gauges can serve the argument.

*Step 3: the radius is a gauge below \(g\) that retains its comparisons.* From here on \(g\) is the minimal gauge of Step 2. Define the radius of \(t\) to be the infimum of positive bases \(a\) for which \(g(t^j)\le C a^j\) for all \(j\ge0\), for some \(C\ge1\) depending on \(t\) and \(a\), fixed across all powers. The prefactor permits transients. If \(g(t)=0\), all positive powers vanish and every positive base works with \(C=1\). At the unit every power has value one, and any base below one eventually violates the bound.

The radius is at most \(g\), and is submultiplicative by using each of two envelopes on \((tz)^j=t^jz^j\). For a contextual comparison with positive \(c\), iteration gives \(g(vx^j)\le c^j g(vy^j)\) by replacing one factor at a time. Taking \(v=1\), any envelope \(Ca^j\) for the powers of \(y\) becomes the envelope \(C(ca)^j\) for those of \(x\). The same argument applies to \(tx,ty\) for each fixed \(t\), since their comparison also holds in every context. With \(c=0\), all positive powers on the \(x\) side vanish and the zero-power comparison before multiplying in \(c\) is one to one.

For a cover, expand its \(j\)-fold product and group equal factors into powers. If the cover entries have envelope bases \(a_i\), each distinct entry incurs its prefactor only once in any product, so the bound is a fixed prefactor times \((\sum_i a_i)^j\). Charging a prefactor at every occurrence instead would produce the base \(\sum_i C_i a_i\). An empty cover forces value zero, and then radius zero.

Radius commutes with positive integer powers. Indeed, from an envelope at \(t^m\) of base \(a\), decompose any exponent into a multiple of \(m\) and a remainder \(v<m\). With \(b=a^{1/m}\), choose \(J\ge\max(1,g(t)/b)\), so the remainder costs at most \(J^v b^v\). The fixed factor \(J^{m-1}\) suffices. Restricting an envelope for \(t\) to multiples of \(m\) gives the reverse comparison.

*Step 4: a minimal gauge is multiplicative on powers.* Direct localization of a submultiplicative gauge can destroy normalization.
For example, if \(g(f^j)=2\) for every \(j\ge1\), the unit infimum of the quotients is zero.
Regularize first: the radius is itself a gauge, and minimality identifies it with \(g\), making \(g\) power multiplicative.

*Step 5: localization gives the reverse product inequality.* Now localize at any \(f\) of positive value. Minimality identifies the localized gauge with \(g\), giving \(g(tf)\ge g(t)g(f)\). Submultiplicativity gives the other direction. At \(g(f)=0\), submultiplicativity and nonnegativity give \(g(tf)=0\).

∎

## 4. New points at averaged distances

This is the section that keeps the argument inside the price class. Curvature will need midpoints, and whole families of subdivision points, that are themselves points of a price space. Proposition 2 provides them in one statement: new points can be added to any price so that each new distance is at most an average of old distances, taken over finitely many placements of the new points onto old ones, while the old distances do not change. The proof takes Proposition 1 from Section 3. The result feeds Section 9 twice, through the two special cases worked out at the end of this section: an exact midpoint, from two placements of weight \(1/2\), and simultaneous subdivisions of a family of segments, from one shared random threshold.

> **Proposition 2.** Let \(w\) be a price over \(K\) on any set \(Y\), let \(Q\) be any set of new labels, and let \((\sigma_l:Q\to Y)_l\) be a finite family with weights \(\theta_l\ge0\) summing to one. Extend \(\sigma_l\) by the identity on \(Y\). There is a price \(w'\) on \(Y\sqcup Q\) agreeing with \(w\) on \(Y^2\) and satisfying
> \[
> w'(o,o')\le\sum_l\theta_l w(\sigma_l(o),\sigma_l(o'))\qquad(o,o'\in Y\sqcup Q).
> \]

**Proof.** First suppose the old and new sets are finite and the old price is \(e_F\) for a spectral functional \(F\). The argument has three stages: a ceiling for the wanted functional, a spectral functional below the ceiling that keeps the old values, and a passage to limits.

*Stage 1: the ceiling.* Arithmetic averaging is tempting because the cover inequality is linear, and geometric averaging gives the intended average of wire logarithms. Both lose a needed property. On a two-point example the arithmetic mean fails multiplicativity, \(2\) against \(9/4\), and the geometric mean fails the cover inequality, \(3\) against \(2\sqrt2\); Section 15.1 works the example. The geometric mean is therefore used only as a majorant.

Vrana's extension theorem preserves old spectral values [8].
The extension here must also satisfy prescribed upper bounds on all new wires.

Regroup the factors of \(T\) at the old labels according to each placement \(\sigma_l\), writing the resulting tensor as \(\sigma_l T\). Use the multiplicative majorant
\[
\prod_l F(\sigma_l T)^{\theta_l}.
\]
Regrouping acts by collecting indices in fibers and commutes with products, covers, and further regrouping. Each \(F\) is multiplicative. A zero weight omits its factor, and a zero evaluation with positive weight makes the product zero. On old tensors each retraction gives the same evaluation, and total mass one preserves that evaluation, including zero.

Take the infimum of the sums of majorant costs over all covers. The singleton cover gives domination, composing covers gives the finite-cover bound, and multiplying covers gives submultiplicativity. For a cover of an old tensor, take each piece in the old tensor's coordinate spaces using the cover's local restriction maps. All new-only parties of the old tensor have singleton coordinates, so the maps there are scalar contractions. Their outputs can be grouped into whichever old party a given retraction specifies. Thus one common list covers the old tensor, with each piece a restriction of the corresponding retracted resource under every retraction. Independent decompositions for different retractions would give no list on which to use the weighted product.

The cost of each common piece under \(F\) is bounded by each relevant evaluation and hence by their weighted product. The sum inequality for \(F\) now bounds the cost of every cover below by the old evaluation. Thus the gauge preserves old tensors, including the unit.

*Stage 2: a spectral functional below the ceiling.* Choose one old tensor to preserve, and call its image under inclusion \(f\). Apply Proposition 1 to the gauge. When the gauge value of \(f\) is zero, domination and nonnegativity force equality. When it is positive, first localize the gauge at \(f\). The old values on powers give its normalization. The spectral selection retains the inverse comparison at the unit, forcing its value on \(f\) to be at least the old value.

Take \(f\) to be the product of all old size-two wires. Each old wire's logarithm is already bounded above by its old value. Equality on the product therefore makes the sum of nonnegative deficits zero and preserves every old wire.
Preserving a single wire can also force other equalities when a triangle inequality is tight.
If the old distances satisfy \(w(x,z)=w(x,y)+w(y,z)\) and the wire \(xz\) is preserved, the new triangle inequality forces the sum of the new distances on \(xy\) and \(yz\) to be at least \(w(x,z)\), and their individual upper bounds force both to be preserved.
The new wire logarithms are bounded by the weighted averages.

*Stage 3: limits.* Scale and approximate a finite old price coordinatewise by scaled spectral evaluations, with errors at most \(1/(j+1)\). The extended prices stay in a common bounded box and have a convergent subsequence there. Subtracting each old target distance leaves an error bounded in absolute value by \(1/(j+1)\), so the limit agrees exactly on old pairs. The upper envelopes converge to the required envelope.

On an arbitrary finite test set, restrict to the finitely many old points and all images of the tested labels. The random atoms are joint assignments of that entire test set.
Two identical fair Bernoulli labels disagree with probability zero, while independent fair labels with the same marginals disagree with probability \(1/2\).
The joint envelope equals the old distance on old pairs, so imposing that value as a lower bound there gives exact agreement.

Use Tychonoff's theorem for the product of the bounded coordinate intervals. To obtain a single extension on the whole set, take an ultrafilter on finite test sets containing every tail of supersets. Extend unused coordinates into their bounded intervals and take the limit in the compact product. A fixed finite test set is eventually present, and the price constraints and pairwise bounds are closed. Independent choices of limits on different finite sets could disagree on overlaps.

The same proof handles probability spaces with measurable finite-range assignments by taking their finite joint law on each test set, replacing the integral by its weighted sum. The midpoint construction uses just two assignments with weights \(1/2\).

∎

### Two uses: midpoints and coupled subdivisions

Section 9 uses Proposition 2 in two special forms.

*Midpoints.* For a two-point cut price of length \(1\), take two equally likely assignments placing a new point at the two ends. Its two distances are at most \(1/2\). Their sum is at least \(1\), so both are exactly \(1/2\). The old pair remains at distance \(1\). This produces a midpoint in a space whose metric is again a price. The general case, in which midpoints are adjoined to all pairs of a price space at once, is carried out in Section 9.3.

*Coupled subdivisions.* Proposition 2 gives simultaneous subdivisions. For a family of ordered endpoint pairs, choose a uniform integer threshold among \(1,\ldots,M_0\), with \(M_0>0\). Place the label at index \(j_0\) at the terminal endpoint if the threshold is at most \(j_0\) and at the initial endpoint otherwise. At level \(j_0\), distance between two fibers is at most the corresponding convex combination of endpoint distances. Within a fiber, indices \(j_0\le j_0'\) disagree on exactly \(j_0'-j_0\) samples, giving the upper bound \((j_0'-j_0)/M_0\) times the endpoint distance. At \(j_0=0\) and \(j_0=M_0\) the respective old endpoint has distance zero.

Independent Bernoulli placements with level probabilities \(s_2,t_2\) give disagreement \(s_2+t_2-2s_2t_2\), which for \(s_2=1/2,t_2=1/2+\epsilon\) yields a distance bound of half the segment length even for vanishingly small \(\epsilon>0\). The shared threshold yields \(\epsilon\) times that length. The shared threshold is the quantile coupling of Bernoulli laws. The interval cuts are a nested-event instance of the cut-metric representation [12].

Here the shared threshold couples a whole family of interpolants in the price class, pairing like endpoints at each level to give contraction toward the apex. The apex is the test point of the fan in Section 9.1.

## 5. One polynomial, two cuts

This section is algebra over the integers and uses nothing earlier. Its result is the identity (2.1): the tensor of two crossing wires, with indices in two classes of states, is a sum of \(H+1\) integer tensors, and each summand has a short decomposition across each of the two cuts, with lengths governed by the complementary degrees \(\nu_0\) and \(H-\nu_0\). Proposition 5 takes the summands as tensors over \(K\) and turns each decomposition into a restriction through a bridge. Integrality is what allows this over every field, characteristic two included.

For a finite subset \(S\subset\mathbb N\) put \(\operatorname{en}(S)=\sum_{i\in S}(2i+1)\). A state is an ordered pair of subsets of equal cardinality, with energy the sum of their two energies. Write \(\mathcal S_{j,e}\) for states of cardinality \(j\) on each side and energy exactly \(e\), and \(C(E_0)\) for the number of all states of energy at most \(E_0\).

> **Proposition 3.** For all nonnegative integers \(j_1,j_2,e_1,e_2\), let \(\alpha=\mathcal S_{j_1,e_1}\), \(\beta=\mathcal S_{j_2,e_2}\) and \(H=2(e_1+e_2)\). There are integer-valued tensors \(\Psi_{\nu_0}\) on \(\alpha\times\beta\times\alpha\times\beta\), for \(0\le \nu_0\le H\), such that
> \[
> \sum_{\nu_0=0}^H\Psi_{\nu_0}(a,b,c,d)=\mathbf1_{a=c}\mathbf1_{b=d}.
> \]
> Each \(\Psi_{\nu_0}\) is a sum of at most \((\nu_0+1)C(\nu_0)\) products of a function of \((a,d)\) and one of \((b,c)\), and of at most \((H-\nu_0+1)C(H-\nu_0)\) products of a function of \((a,b)\) and one of \((c,d)\). All factors in both decompositions are integer-valued.

**How one can arrive at the determinant.** The proof takes \(\Psi_{\nu_0}\) from the coefficients of the determinant of a matrix of polynomials in an indeterminate \(X\). What follows is a way to reach that matrix from what it has to do. It is motivation and not part of the proof, and no account of how the construction was found is claimed. In the notation of Sections 2.2 and 7 the cut \((a,d)\mid(b,c)\) is \(AD\) and the cut \((a,b)\mid(c,d)\) is \(AB\); where this section speaks of the first cut it means \((a,d)\mid(b,c)\), the one listed first in Proposition 3.

*What is wanted.* A polynomial for each quadruple of states, whose value at \(X=1\) is the crossing, whose coefficients of low degree are short sums of products across the cut \((a,d)\mid(b,c)\), and whose coefficients of high degree are short across \((a,b)\mid(c,d)\).

*Coincidence as a determinant.* For two increasing words of the same length, the matrix of indicators \(\delta_{rs}\) of equal labels has determinant one if the words are equal and has a zero row otherwise. The crossing is a product of such tests, matching \(a\) with \(c\) and \(b\) with \(d\). Put them in the block of one matrix that couples rows belonging to \(a\) and \(d\) with columns belonging to \(c\) and \(b\); the cut \((a,d)\mid(b,c)\) then separates the rows of this block from its columns.

*One set of channels for both tests.* To make the coupling small in low degree, let it pass through intermediate labels \(r=0,1,2,\dots\), the channels, with channel \(r\) weighted by \(\lambda_r=X^{2r+1}\). With \(y=X^2\), write the block as
\[
 \begin{pmatrix}I\\ B^{\mathsf T}\end{pmatrix}\operatorname{diag}(\lambda_r)\begin{pmatrix}I&(y-1)B\end{pmatrix},
\]
so that the words of \(a\) and \(c\) are read off directly and those of \(d\) and \(b\) through coefficients \(B(r,i)\) still to be chosen. The entry coupling \(a\) with \(c\) is then the weighted test \(\delta\lambda\). The entry coupling \(d\) with \(b\) is \((y-1)\sum_r\lambda_rB(r,i)B(r,j)\), and it is the weighted test \(-\delta_{ij}\lambda_i\) exactly when
\[
 (1-y)\sum_{r\ge0}y^rB(r,i)B(r,j)=\delta_{ij}\,y^i .
\]
This asks for polynomials orthogonal for the geometric weight \((1-y)y^r\). The generating function \(\phi_r(\xi)=\sum_iB(r,i)\xi^i=(1+\xi)^r/(1+y\xi)^{r+1}\) provides them: summing the geometric series in \(r\) gives \((1-y)\sum_ry^r\phi_r(\xi)\phi_r(\xi')=1/(1-y\xi\xi')\). These are the Meixner polynomials of Step 1, whose recurrence is the relation \((1+y\xi)\phi_{r+1}=(1+\xi)\phi_r\). Cutting the sum off at \(r<J\) changes nothing modulo \(y^J\); that is Step 5.

*Why channels are counted by states.* A determinant is an alternating sum over matchings of rows with columns, and contributions that use a channel twice in the same direction cancel by alternation; in Step 7 the bordered determinant gives each channel a row and a column of its own, so that each is selected at most once in each direction. The channels used from the \((a,d)\) side to the \((c,b)\) side form a set \(S\), and those used in the other direction, through the opposite block, form a set \(T\) of the same size, since each side has as many rows as columns. The corresponding term is a function of \((a,d)\) times a function of \((c,b)\) times \(X^{\operatorname{en}(S)+\operatorname{en}(T)}\). So the coefficient of degree \(\nu_0\) is a sum over pairs \((S,T)\) of equal size and energy at most \(\nu_0\), that is, over states (Steps 6 and 7). This is why the indices of the tensor are taken to be states as well: inputs and channels are then counted by the same function \(C\), which Section 6 exploits. The odd exponents \(2r+1\) are what let energies scale exactly under the interleaving used there.

*The other cut by symmetry.* The remaining entries, which couple \(a\) with \(d\) and \(c\) with \(b\), are chosen so that replacing \(X\) by \(1/X\) and rescaling rows and columns exchanges \(b\) and \(d\). That calls for the reciprocal polynomials \(D_y(r,i)=y^iB_{1/y}(r,i)\) there, with a factor \(y-1\) in the block for \(c\) and \(b\). The result is \(X^HP_{abcd}(1/X)=P_{adcb}(X)\) for the determinant \(P_{abcd}\) (Step 4): the coefficient of degree \(\nu_0\) in one arrangement is the coefficient of degree \(H-\nu_0\) in the other, so the high coefficients are short across \((a,b)\mid(c,d)\). At \(X=1\) the factors \(y-1\) make the matrix block triangular after an exchange of column groups, leaving only coincidence determinants in its determinant (Step 3).

The starting point is not derived: alternating sums over matchings and geometric channel weights are a choice, and nothing here shows it is the only one.

*The smallest case.* Take both classes to be \(\mathcal S_{1,4}\), which has two states. Then \(H=16\) and each flattening of the crossing is a four-by-four matrix of rank four. The coefficients of odd degree vanish, and the ranks over \(\mathbb Q\) of the others are as follows.

| Degree | 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Rank across \((a,d)\mid(b,c)\) | 1 | 3 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| Rank across \((a,b)\mid(c,d)\) | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 1 |

The two cuts trade places as the degree rises. The bounds of Proposition 3 are upper bounds on such ranks and nothing more: reduced modulo \(3\), the coefficient of degree \(0\) has rank one across both cuts. The Example after the proof writes this coefficient out.

The proof establishes the following in order, for the determinant \(P_{abcd}(X)\) defined in Step 2.

1. *Coincidence.* \(P_{abcd}(1)=\varepsilon_0\mathbf1_{a=c^*}\mathbf1_{b=d^*}\) for a fixed sign \(\varepsilon_0\), where the star swaps the two sets of a state.
2. *Reciprocity.* \(X^HP_{abcd}(1/X)=P_{adcb}(X)\). So \(P_{abcd}\) has degree at most \(H\), and its coefficient of degree \(\nu_0\) is the coefficient of degree \(H-\nu_0\) of the determinant with \(b\) and \(d\) exchanged.
3. *Finite orthogonality* of the Meixner polynomials modulo \(y^J\), where \(y=X^2\) and \(J\) is a truncation cutoff.
4. *Factorization.* Modulo \(X^{2J}\) the off-diagonal blocks factor through the intermediate labels \(0\le r<J\).
5. *Expansion.* Modulo \(X^{2J}\) the determinant is a sum, over pairs of subsets \(S,T\) of the intermediate labels, of a product of a function of \((a,d)\) and a function of \((c,b)\) with the monomial weight \(X^{\operatorname{en}(S)+\operatorname{en}(T)}\). Only pairs with \(|S|=|T|\) and energy at most \(\nu_0\) reach degree \(\nu_0\); there are at most \(C(\nu_0)\) of them, and each contributes at most \(\nu_0+1\) products.

Items 1 and 5 give the sum and the bound in the cut \((a,d)\mid(b,c)\). Item 2 transfers item 5 to the cut \((a,b)\mid(c,d)\) with \(H-\nu_0\) in place of \(\nu_0\). The cutoff \(J\) plays no role in the result: any \(J\) with \(2J>\nu_0\) serves for the coefficient of degree \(\nu_0\).

**Proof.** For a cut, form a matrix with one pair of state indices as rows and the other pair as columns. Its rank over the coefficient field is the **separation rank** across that cut. Evaluating the crossing and then flattening gives rank \(|\alpha||\beta|\) in each cut, since the two matrices are identity and permutation matrices. So nothing is gained by cutting the evaluated crossing.
Polynomial degeneration likewise singles out a coefficient of a polynomial family [1].
Graph-tensor asymptotic rank estimates concern the evaluated tensor [9].
Here the degree supplies complementary cut bounds for the same coefficient.

*Step 1: words and Meixner polynomials.* An empty input class makes the coefficient assertions vacuous. Represent each state by two increasing words, indexed as \(a_+,a_-\) for the two words of \(a\), and likewise for the other states. For now allow arbitrary words of the same lengths. Write \(a^*\) for the swap of its words. Use the Meixner polynomials \(B_y(r,i)\) with boundary values \(B_y(0,i)=(-y)^i\), \(B_y(r,0)=1\), and recurrence
\[
 B_y(r+1,i+1)=B_y(r,i+1)+B_y(r,i)-yB_y(r+1,i).
\]
The recurrence shows by induction on \(r\), and then on \(i\) in the next row, that \(B_y(r,i)\) has degree at most \(i\). Use also the polynomial \(D_y(r,i)=y^iB_{1/y}(r,i)\), interpreted by its polynomial expression also at \(y=0\). In particular \(D_y(0,i)=(-1)^i\), \(D_y(r,0)=1\), and its recurrence has coefficients \(1,y,-1\) in place of \(1,1,-y\).

*Step 2: the matrix.* Put \(y=X^2\) for an indeterminate \(X\). The design asks for three properties. At \(X=1\) the determinant should test coincidence of the two state pairs. Inversion of \(X\) should exchange the cuts up to an overall monomial. At small degree the off-diagonal blocks should factor through a single truncated Meixner weight. The coincidence blocks are weighted by \(\lambda_r=X^{2r+1}\), a choice that supplies the geometric factor of the Meixner weight up to a common factor of \(X\). The factor \(y-1\) supplies the remaining Meixner weight and switches off entries at \(X=1\). The blocks exchanged by inversion pair an ordinary Meixner entry with its reciprocal polynomial.

Write \(\delta_{rs}=\mathbf1_{r=s}\). Use row groups \((a_+,d_+,c_+,b_+)\) and column groups \((a_-,d_-,c_-,b_-)\). Each word in a block supplies the label at the corresponding row or column.
\[
M_{abcd}(X)=\begin{pmatrix}
0&D_y(a_+,d_-)&\delta_{a_+,c_-}\lambda_{a_+}&(y-1)\lambda_{a_+}B_y(a_+,b_-)\\
-D_y(a_-,d_+)&0&\lambda_{c_-}B_y(c_-,d_+)&-\delta_{d_+,b_-}\lambda_{d_+}\\
-\delta_{a_-,c_+}\lambda_{a_-}&-\lambda_{c_+}B_y(c_+,d_-)&0&-(y-1)D_y(c_+,b_-)\\
-(y-1)\lambda_{a_-}B_y(a_-,b_+)&\delta_{d_-,b_+}\lambda_{d_-}&(y-1)D_y(c_-,b_+)&0
\end{pmatrix}.
\]
Write \(P_{abcd}=\det M_{abcd}\), and call the upper-right outer block \(U\). The row group sizes are \((j_1,j_2,j_1,j_2)\), as are the column group sizes. The negative transpose with the words swapped gives the opposite off-diagonal block.

*Step 3: coincidence at \(X=1\).* At \(X=1\), exchange the column halves \((a_-,d_-)\) and \((c_-,b_-)\). The new lower-left block vanishes, and the diagonal blocks are triangular in their inner groups because of the factor \(y-1\). Their determinants reduce to coincidence determinants. For increasing words of the same length the coincidence matrix is the identity on equal words and has a zero row on different words. Ordering removes permutation ambiguity. Hence \(P_{abcd}(1)=\varepsilon_0\mathbf1_{a=c^*}\mathbf1_{b=d^*}\) for a fixed sign \(\varepsilon_0\). This evaluation is valid at the parameter where reciprocal cancellation can degenerate.

*Step 4: reciprocity.* For reciprocity use the rational function field. The claim is that inverting \(X\) and multiplying each row and each column by a factor that depends only on its group and its label turns \(M_{abcd}\) into \(M_{adcb}\) with the second and fourth groups exchanged; the factors are listed first, and one block is checked below. Let \(\Pi\) exchange groups two and four, acting from the order for \(M_{adcb}\) to that for \(M_{abcd}\). Let \(R_+\) and \(R_-\) be diagonal with the multipliers in the ordered list below, taking the row groups \((a_+,d_+,c_+,b_+)\) for \(+\) and the column groups \((a_-,d_-,c_-,b_-)\) for \(-\), and let \(C_\Pi=\operatorname{diag}(1,1,1,1-y)\) in the permuted order.
\[
\begin{gathered}
 R_\pm:\quad \lambda_{a_\pm},\quad (y-1)y^{d_\pm},\quad \lambda_{c_\pm},\quad y^{b_\pm+1},\\
 R_+M_{abcd}(1/X)R_-
   =C_\Pi\Pi M_{adcb}(X)\Pi^{\mathsf T}C_\Pi .
\end{gathered}
\]
The matching labels make the coincidence scalings agree. The other entries use \(D_y(r,i)=y^iB_{1/y}(r,i)\) and \(X^{-2}-1=(1-y)/y\).

For example, in the first row group and second column group, with labels \(r=a_+\) and \(i=d_-\), the rescaled entry is
\[
 \lambda_r(y-1)y^i D_{1/y}(r,i)=(y-1)\lambda_r B_y(r,i).
\]
The group swap moves this to the first and fourth positions in the original order of \(M_{adcb}\).

The simultaneous permutation contributes no sign. Now return to the state classes \(\alpha,\beta\). The row and column products contribute \((y-1)^{2j_2}\) and an \(X\)-power whose exponent is the sum of the four state energies, hence \(H\). The missing odd offsets on the \(d\)-groups balance the extra offsets on the \(b\)-groups because both have length \(j_2\). On the other side the multiplier product is \((1-y)^{2j_2}\). Cancel these common factors to get \(X^HP_{abcd}(1/X)=P_{adcb}(X)\). Comparing powers in this Laurent identity gives integral coefficients in complementary degrees and degree at most \(H\) on both sides.

*Step 5: finite orthogonality.* To factor the coefficients in the first cut, for an integer cutoff \(J\ge0\) we use the following finite, formal version of Meixner orthogonality
\[
 (1-y)\sum_{r<J}y^rB_y(r,i)B_y(r,j)\equiv\mathbf1_{i=j}y^i\pmod{y^J}.
\]
The weight in this congruence is \((1-y)y^r\). The finite identity follows by telescoping. Put \(\mathcal H_r(i)=B_y(r,i)+yB_y(r,i-1)\) for \(i>0\), and \(\mathcal H_r(0)=1\). The recurrence gives \(\mathcal H_{r+1}(i)=B_y(r,i)+B_y(r,i-1)\) for \(i>0\). Thus
\[
 \mathcal H_r(i)\mathcal H_r(j)-y\mathcal H_{r+1}(i)\mathcal H_{r+1}(j)
 =(1-y)\bigl(B_y(r,i)B_y(r,j)-yB_y(r,i-1)B_y(r,j-1)\bigr)
\]
when both indices are positive. Multiply by \(y^r\) and sum. The lower endpoint vanishes since \(\mathcal H_0(i)=0\) for positive \(i\), and the upper endpoint has factor \(y^J\). The remaining sum steps down both word indices, multiplying the diagonal correction by \(y\). If exactly one index is zero, use \(\mathcal H_r\) for the positive index alone and the same telescope, and if both are zero use the geometric sum. This exact endpoint computation certifies the vanishing of low coefficients.

*Step 6: the off-diagonal blocks modulo \(X^{2J}\).* Put \(\mathcal W=\operatorname{diag}_{r<J}(\lambda_r)\). With intermediate labels \(0\le r<J\), the upper-right block \(U\) satisfies the following congruence modulo \(X^{2J}\).
\[
 U\equiv L_+\mathcal W Z_+=
 \begin{pmatrix}\delta_{a_+,r}\\ B_y(r,d_+)\end{pmatrix}
 \operatorname{diag}_{r<J}(\lambda_r)
 \begin{pmatrix}\delta_{r,c_-}&(y-1)B_y(r,b_-)\end{pmatrix}
\]
Modulo \(X^{2J}\), the opposite block is congruent to \(L_-\mathcal W Z_-=-(Z_+^*)^{\mathsf T}\mathcal W(L_+^*)^{\mathsf T}\), where the star on a factor swaps the two words of every state. The upper-left inner block has one term for a matching label below \(J\), and a match at or above the cutoff contributes only in degree at least \(2J+1\). The upper-right and lower-left inner blocks select the matching intermediate label of the row and column, respectively. The lower-right inner block is \((y-1)X\sum_{r<J} y^r B_y(r,d_+)B_y(r,b_-)\), which is congruent to \(-\delta_{d_+,b_-}\lambda_{d_+}\) by finite Meixner orthogonality.

Choose \(2J>\nu_0\) so the whole determinant has the same coefficient of degree \(\nu_0\) after this replacement. A single choice with \(2J>H\) covers all coefficients.

*Step 7: the bordered determinant and its expansion.* Write the truncated matrix with diagonal blocks \(A_0(a,d),G_0(c,b)\) and off-diagonal blocks \(L_+\mathcal W Z_+\) and \(L_-\mathcal W Z_-\), where \(\mathcal W=\operatorname{diag}(\lambda_r)_{r<J}\). Here \(L_+,Z_+\) are the two factors just given for \(U\), and \(L_-=-(Z_+^*)^{\mathsf T}\), \(Z_-=(L_+^*)^{\mathsf T}\). The Schur-complement determinant identity gives the same determinant for the bordered matrix
\[
 \begin{pmatrix}
 A_0&0&L_+&0\\
 0&G_0&0&L_-\\
 0&-\mathcal W Z_+&I&0\\
 -\mathcal W Z_-&0&0&I
 \end{pmatrix}.
\]
The border gives every channel \(r<J\) a row and a column of its own in each direction, so that expanding along it chooses which channels are used; this is the sum over sets of channels described before the proof. In a Cauchy–Binet-type expansion by the extra rows, choose the weighted part on subsets \(S,T\subseteq\{0,\dots,J-1\}\) in the two extra row groups. Expand out the unselected identity rows and use the selected columns in the displayed minors.
\[
\begin{aligned}
 f_{S,T}(a,d)&=\det\begin{pmatrix} A_0& L_+[:,S]\\ -Z_-[T,:]&0\end{pmatrix},&
 g_{S,T}(c,b)&=\det\begin{pmatrix} G_0& L_-[:,T]\\ -Z_+[S,:]&0\end{pmatrix},\\
 P_{abcd}(X)&\equiv\sum_{|S|=|T|}\epsilon_{S,T}
 X^{\operatorname{en}(S)+\operatorname{en}(T)}
 f_{S,T}(a,d)g_{S,T}(c,b)\pmod{X^{2J}} .
\end{aligned}
\]
The sign \(\epsilon_{S,T}\) is from regrouping rows and columns. After eliminating the identity rows and columns outside the selections, regroup the rows as the original \((a,d)\) rows followed by \(T\), then the original \((c,b)\) rows followed by \(S\). Regroup the columns as the original \((a,d)\) columns followed by \(S\), then the original \((c,b)\) columns followed by \(T\). All off-block entries vanish. Each diagonal block involves only its indicated pair of states. Unbalanced choices give rectangular blocks, forcing each determinant permutation to meet a zero.

Of the initial \(2^{2J}\) subsets, only equal-count selections with energy at most \(\nu_0\) contribute to the degree-\(\nu_0\) coefficient. They inject into the states counted by \(C(\nu_0)\), independently of \(J\). For each, convolution gives at most \(\nu_0+1\) separated integer products.

*Step 8: the coefficients.* Finally take \(\Psi_{\nu_0}\) to be \(\varepsilon_0\) times the degree-\(\nu_0\) coefficient on inputs \((a,b,c^*,d^*)\). At \(X=1\) the sign squares to one on matching inputs and the value is zero on mismatches. Swapping words changes neither cardinality nor energy. Reflection exchanges the two cuts and replaces \(\nu_0\) by \(H-\nu_0\). This proves both factor bounds for the same tensor.

The coefficients are integral, so the same factors give the stated bounds after reduction to any field, including characteristic two.

∎

**Example.** Work over \(\mathbb Q\) and take both input classes to be \(\mathcal S_{1,4}\). The states, labeled \(0,1\), are \((\{0\},\{1\})\) and \((\{1\},\{0\})\). Thus \(H=16\), and the original crossing has separation rank four in each cut. The correcting sign is \(+1\). In the first cut the constant coefficient comes from the empty selection. Substitution into the two diagonal blocks, with the prescribed swaps on \(c,d\), gives \(\Psi_0(a,b,c,d)=\upsilon(a,d)\upsilon(b,c)\), where \(\upsilon=(2,1,1,2)\) in pair order \(00,01,10,11\). In the other cut the same coefficient has the four separated terms obtained by multiplying each row below by the indicator of its row label \((a,b)\).
\[
 [\Psi_0]_{(a,b),(c,d)}=
 \begin{pmatrix}4&2&2&1\\2&1&4&2\\2&4&1&2\\1&2&2&4\end{pmatrix}.
\]
Here this second cut has full rank, with determinant \(-81\). Reflection gives \(\Psi_{16}(a,b,c,d)=\Psi_0(a,d^*,c,b^*)\), so the top coefficient has rank one in the second cut. Both extremal degrees occur, and each gives its one-term factorization on the side favored by its degree.

**Coefficient cancellation.** For \((a,b,c,d)=(0,0,0,1)\) the determinant after the prescribed word swaps is
\[
 2-5X^2+2X^4+5X^6-8X^8+5X^{10}+2X^{12}-5X^{14}+2X^{16}.
\]
The constant and top coefficients are both \(2\), but all coefficients sum to zero because the second pair of labels differs. In the whole \((a,b)\mid(c,d)\) flattening, summing the coefficient matrices gives the identity by the coincidence test at \(X=1\).

## 6. The same counting constant on both sides

Proposition 3 bounds the cost of a piece across a cut by a count of states of bounded energy, and Proposition 5 will choose its two input classes among states as well. This section shows that one constant governs both counts: \(\log C(E_0)\) is at most \(c_*\sqrt{E_0}\) for every \(E_0\) and is asymptotic to it. Nothing earlier is used. In Proposition 5 the upper bound prices the bridges and the asymptotic lower bound sizes the inputs, and the budget in (2.3) has the constant \(2\) only because the two bounds share their constant. Separate constants \(0<c_-<c_+\) would certify only a budget \(2(c_+/c_-)^2(p^2+q^2)\).

> **Proposition 4.** There is a constant \(c_*>0\) such that \(\log C(E_0)\le c_*\sqrt{E_0}\) for every integer \(E_0\ge0\), and \(\log C(E_0)/\sqrt{E_0}\to c_*\) as \(E_0\to\infty\).

**Proof.** The target is a global upper count and an asymptotic lower count with the same leading constant. First bound the count by a weighted product, then interleave blocks to obtain the matching lower estimate. The weight parameter \(t\) balances a penalty of order \(E_0(1-t)\) with one of order \(1/(1-t)\).

† We use Rankin's weighted-counting method.

For a single subset of energy at most \(E_0\), give index \(i\) weight \(t^{2i+1}\), with \(0<t<1\). Multiply the desired count by \(t^{E_0}\). Each admissible subset has actual weight at least this much. Summing over all subsets of the finite allowed index set factors into a product of \(1+t^{2i+1}\), bounded by \(\exp(1/(1-t))\) using \(\log(1+x)\le x\). Counting the powerset without weights would permit logarithmic order \(E_0\).

For \(E_0\ge1\), take \(1-t=1/(2\sqrt{E_0})\) and use \(-\log t\le2(1-t)\). Then \(t^{-E_0}\le e^{\sqrt{E_0}}\) and \(1/(1-t)=2\sqrt{E_0}\), so at most \(e^{3\sqrt{E_0}}\) subsets have energy at most \(E_0\). A state is a pair of such subsets, so \(\log C(E_0)\) is at most a fixed multiple of \(\sqrt{E_0}\). Squaring the subset count gives the explicit bound \(\log C(E_0)\le6\sqrt{E_0}\) for \(E_0\ge1\).

Let \(c_*\) be the supremum of \(\log C(E_0)/\sqrt{E_0}\) over positive energies. It is finite and positive since the empty state and \((\{0\},\{0\})\) occur at energy at most two. At zero energy there is just the empty state, so the unnormalized upper bound is equality.

Interleave \(m_0\) states by sending the first-side labels \(i\) of state \(r\) to \(m_0 i+r\), and its second-side labels to \(m_0 i+(m_0-1-r)\). The residue classes recover the inputs. The two offsets in the odd weights sum to \(2m_0\) for each matched pair of labels, giving total energy \(m_0\) times the sum of the input energies.
Using residue \(r\) on both sides would add \(2(2r+1-m_0)\) per matched pair.
Thus \(C(E_0)^{m_0}\le C(m_0^2 E_0)\).

For \(0<\epsilon<c_*\), choose a positive block energy \(E_*\) within \(\epsilon/2\) of the supremum in the normalized count. Use \(m_0=\lfloor\sqrt{E_0/E_*}\rfloor\). Rounding loses at most \(c_*\sqrt{E_*}\), absorbed once \(\sqrt{E_0}\ge2c_*\sqrt{E_*}/\epsilon\). This Fekete-type supermultiplicativity argument gives the same constant on both sides without evaluating it. A bound with only the order of growth would miss the constant needed for the cut budget.

∎

**Related estimate.**

Frobenius coordinates identify a state of energy \(2n\) with a partition of \(n\), since each paired arm and leg of lengths \(a,b\) contributes \(2(a+b+1)\) to the energy [10]. Thus \(C(E_0)=\sum_{0\le n\le\lfloor E_0/2\rfloor}p_{\rm part}(n)\), where \(p_{\rm part}(n)\) counts the partitions of \(n\). The Hardy–Ramanujan asymptotic gives \(\log C(E_0)\sim\pi\sqrt{E_0/3}\) [11]. This constant could supply both sides of the crossing estimate.

**Example.** At cutoff energy \(2\) there are exactly two states, the empty state and \((\{0\},\{0\})\). Interleave two states at this cutoff. The four choices give distinct outputs, and choosing the nonempty state in both residues gives \((\{0,1\},\{0,1\})\) of energy \(1+3+1+3=8\). The full count is \(C(8)=1+1+2+3+5=12\), by the partition sizes \(0\) through \(4\). The four interleaved choices guarantee only a subset of that count. They illustrate the quadratic energy cost of increasing the logarithmic count linearly.

## 7. The crossing inequality and its joint budget

This is where the tensors leave the argument. The section combines the two-cut decomposition of Proposition 3 with the matched count of Proposition 4 and the axioms of a spectral functional, and produces an inequality among the distances of eight points that holds in every price space. Its consequence with the parameter \(\tau\) is the only form in which crossing is used afterwards, in Proposition 6.

The eight points have the following roles. Two wires are given, one from \(x\) to \(v\) at rate \(p\) and one from \(y\) to \(u\) at rate \(q\), and \(I\) is their cost. Write \(a,b,c,d\) for the indices at \(x,y,v,u\), as in Proposition 3. There are two ways to split the four endpoints into two pairs so that both wires are cut. The cut \(AB\) separates \(\{x,y\}\) from \(\{v,u\}\); it is the cut \((a,b)\mid(c,d)\) of Proposition 3. A hub is placed on each side, \(o\) with \(x,y\) and \(o'\) with \(v,u\), and \(C_{AB}\) is the cost of the four arms from the endpoints to their hubs. The cut \(AD\) separates \(\{x,u\}\) from \(\{y,v\}\); it is the cut \((a,d)\mid(b,c)\), with hubs \(z\) for \(x,u\) and \(z'\) for \(y,v\) and arm cost \(C_{AD}\). The segment between the two hubs of a cut is its bridge.

For eight points \(x,v,y,u,o,o',z,z'\) of a price space with distance \(w\), take nonnegative input rates \(p,q\) and put
\[
\begin{aligned}
I&=p w(x,v)+q w(y,u),\\
C_{AB}&=p[w(x,o)+w(v,o')]+q[w(y,o)+w(u,o')],\\
C_{AD}&=p[w(x,z)+w(v,z')]+q[w(u,z)+w(y,z')].
\end{aligned}
\]

> **Proposition 5.** For every such price and eight points, and all real \(p,q\ge0\), there exist \(r_{AB},r_{AD}\ge0\) with \(r_{AB}^2+r_{AD}^2\le2(p^2+q^2)\) such that
> \[
> I\le C_{AB}+r_{AB}w(o,o'),\qquad I\le C_{AD}+r_{AD}w(z,z').
> \]
> Consequently for every real \(\tau>0\),
> \[
> 2I\le C_{AB}+C_{AD}+\tau(p^2+q^2)+\frac{w(o,o')^2+w(z,z')^2}{2\tau}.
> \]

**Proof.**

Routing the evaluated crossing by its two original wires charges the total input rate \(p+q\) on each bridge. Its squared budget is \(2(p+q)^2\). To save the excess \(4pq\), use both cut bounds on one coefficient before summing.

The target is one pair of bridge charges satisfying both routes and the squared budget. The estimates proceed in this order.

1. For a scale \(m\), select input classes at energy at most \(p^2m\) and \(q^2m\), with logarithmic sizes approaching \(pc_*\sqrt m\) and \(qc_*\sqrt m\).
2. Bound the two bridge sizes for each coefficient. Complementary degrees charge about \(c_*\sqrt{\nu_0}\) and \(c_*\sqrt{H-\nu_0}\), so their squared normalized charges sum to \(H/m\).
3. Use the cover inequality to choose one coefficient for both routes. Class selection and the number of summands have logarithmic costs, which vanish on the \(\sqrt m\) scale.
4. Pass through the finite price approximation, then use a square-completion parameter \(\tau\) to combine the two bounds.

The parameters have these roles. The scale \(m\) tends to infinity. The tolerances \(\eta,\epsilon,\epsilon_{\rm cov},\eta_{\rm app}\) are fixed before \(m\) and sent to zero afterwards. The degree \(\nu_0\) of the selected coefficient depends on the functional and on \(m\) and is not controlled; only the tie between its two charges is used. The parameter \(\tau\) enters in the last step.

*Step 1: the input classes.* For input rate \(p\), set the energy cutoff to \(\lfloor p^2m\rfloor\). The class labels (cardinality and exact energy) each belong to \([0,\lfloor p^2m\rfloor]\), including the class of the empty state. Thus the largest class loses at most \(2\log(1+\lfloor p^2m\rfloor)\) in logarithmic size. Use the same procedure for \(q\). At rate zero the chosen class is the single empty state and the target leading term and loss are zero.

For precision at positive rate \(p\), choose \(0<\epsilon\le c_*\) with \(\epsilon p\le\eta/4\) for a target absolute tolerance \(\eta>0\). Write \(E^{\rm tail}\) for the threshold in Proposition 4 at tolerance \(\epsilon\). Requiring \(m\ge E^{\rm tail}/p^2\) puts the rounded energy in the tail, and \(m\ge1/p^2\) permits the estimate \(\sqrt{\lfloor p^2m\rfloor}\ge p\sqrt m-1\). For an absolute tolerance \(\eta\sqrt m\), the constant loss is covered by \(m\ge(4c_*/\eta)^2\), and the logarithmic loss is covered when \(\log(1+p^2m)\le\eta\sqrt m/8\).

*Step 2: the pieces and their bridges.* Apply Proposition 3 to the two classes and view the resulting coefficients over \(K\). With \(H\le2(p^2+q^2)m\), the \(H+1\) summands and factors \((\nu_0+1)\), \((H-\nu_0+1)\) have uniformly negligible logarithms on the \(\sqrt m\) scale.
In fact, for any fixed \(A_1\ge2(p^2+q^2)\), and any \(\epsilon_{\rm cov}>0\), choose \(m\) large enough for \(\log(A_1m+1)\le\epsilon_{\rm cov} c_*\sqrt m\) as well as both input tails.

Use the tensor-network contraction rule to convert separated products into restrictions. Each wire gives a Kronecker delta along its edge, so exactly the equal endpoint indices contribute.
Counting two free endpoint indices would square that edge's label count.
For a spectral functional \(F\), the crossing tensor grouped at \(x,y,v,u\) evaluates as the product of two wire evaluations. A positive-size wire of size \(s_{\rm wire}\) between \(x,v\) has value \(s_{\rm wire}^{e_F(x,v)}\). The exponent is fixed at size two. The monotonicity bracket between successive powers of two gives a logarithmic error of at most \(\log F(W_2(x,v))\) on a positive-size argument. Applying it to the \(j\)-th tensor power and dividing by \(j\) makes the discrepancy arbitrarily small. The size-one value is one and the argument applies only to positive sizes. For the \(AB\) cut, connect \(x,y\) by the two input wires to hub \(o\), and \(v,u\) to hub \(o'\), with a bridge of size the number of separated products. Contract the factor of \((a,b)\) at the first hub and the factor of \((c,d)\) at the second. The \(AD\) cut uses \(x,u\) at \(z\) and \(y,v\) at \(z'\). A split with zero terms represents the zero tensor and contributes no positive evaluation.

Explicitly, if the split is \(\sum_{\iota=1}^{L}g_\iota(a,b)h_\iota(c,d)\), assign the hub functionals by their values on basis tensors.
\[
 e_a\otimes e_b\otimes e_\iota\longmapsto g_\iota(a,b),
 \qquad
 e_c\otimes e_d\otimes e_\iota\longmapsto h_\iota(c,d).
\]
The bridge forces the two occurrences of \(\iota\) to agree. The arm wires copy the four external indices to their hubs, so the contraction gives the indicated sum.

*Step 3: one coefficient for both routes.* The finite-cover inequality on the coefficient sum gives one summand evaluating at least the crossing value divided by \(H+1\). Apply both restriction bounds to this one summand and take logarithms.

For the degree \(\nu_0\) of this summand the bridge coefficients are \(\sqrt{(H-\nu_0)/m}\), \(\sqrt{\nu_0/m}\). One vanishes at each endpoint degree.

Selecting separate summands loses the guarantee of the budget. If their degrees are \(\nu_{AB}\) and \(\nu_{AD}\), the squared leading charges sum to \((H-\nu_{AB}+\nu_{AD})/m\), which is at most \(H/m\) whenever \(\nu_{AD}\le\nu_{AB}\).

In detail, write \(u_\alpha=\log|\alpha|\), \(u_\beta=\log|\beta|\), and let \(I_F,C_{AB,F},C_{AD,F}\) be the three expressions above evaluated with \(w=e_F\) and rates \(u_\alpha,u_\beta\). If \(R_{AB},R_{AD}\) are the two positive product bounds for the selected degree, the finite-scale inequalities are
\[
\begin{aligned}
 I_F&\le C_{AB,F}+e_F(o,o')\log R_{AB}+\log(H+1),\\
 I_F&\le C_{AD,F}+e_F(z,z')\log R_{AD}+\log(H+1).
\end{aligned}
\]
The logarithmic bridge bounds are \(c_*\sqrt{H-\nu_0}+\log(H+1)\) and \(c_*\sqrt{\nu_0}+\log(H+1)\), respectively.

Normalize by \(c_*\sqrt m\). For the selected coefficient the normalized leading bridge charges have squared sum \((H-\nu_0)/m+\nu_0/m=H/m\le2(p^2+q^2)\), uniformly as \(m\) grows. The bridge coefficients have a convergent subsequence in the closed quarter disk, and the errors vanish uniformly because every spectral wire logarithm lies in \([0,1]\).

*Step 4: from spectral functionals to prices, and square completion.* Scaling gives the same inequalities for rescaled generators. For a price use the finite matrix on the eight tested labels and approximate it by these generators.

An approximation of accuracy \(\eta_{\rm app}\) costs at most \(\eta_{\rm app}[3(p+q)+\sqrt{\rho}]\) per route, where \(\rho=2(p^2+q^2)\). The coefficient bound \(\rho+1\) can replace \(\sqrt\rho\). Choose the accuracy in proportion to the target error divided by a positive bound for these coefficients. A fixed error independent of the weights cannot certify arbitrarily small final error.

Pass to a convergent subsequence of bridge pairs.

Adding the two inequalities and using Young's inequality \(r\lambda\le\tau r^2/2+\lambda^2/(2\tau)\) on the bridge terms gives the last assertion. The lattice argument uses this latter inequality alone. The existence of a joint bridge pair is a stronger conclusion available from the same proof.

∎

When both \(p^2+q^2\) and \(w(o,o')^2+w(z,z')^2\) are positive, the best parameter is \(\tau=\sqrt{[w(o,o')^2+w(z,z')^2]/[2(p^2+q^2)]}\).

**Example.** In a two-point cut of length one let \(x=y=o=z\) be the first point and \(u=v=o'=z'\) the second, with \(p=q=1\). The first cut has arm cost zero and the second arm cost two. The bridge pair \((2,0)\) has squared budget \(4\) and gives both bounds as equalities, with \(I=2\). This shows why the two bridge costs need a joint budget rather than equal allocation.

## 8. Averaged lattice lengths obey the parallelogram law

The crossing inequality compares eight points. This section extracts from it a statement about two directions: averaged over a large window of a lattice and rescaled, the lengths of lattice displacements satisfy the parallelogram law. The input is Proposition 5 in its form with \(\tau\), applied to prices on lattices. No geometry of an ambient space is assumed, since none is available yet. The output is used once, in Section 9, where the lattice is a band in a subdivided triangle and the parallelogram law is the relation among its horizontal, radial and sloped steps.

Two devices make a lattice of points in a price space look like a normed lattice. A price on \(\mathbb Z^2\) need not be invariant under translation, so a displacement has no length of its own; averaging the squared distance over a window of basepoints gives it one, up to boundary terms. Dilating the displacement and dividing by the dilation then makes the length homogeneous. The window and the two sheets are shaped for the application.

For each positive integer \(n\), take a price \(W_n\) on two copies of \(\mathbb Z^2\), indexed by \(b\in\{0,1\}\). In the fan of Section 9 each copy samples the subdivisions of one half-segment ending at the common midpoint. Write \(\langle f\rangle\) for the limit along a fixed free ultrafilter of the uniform averages of bounded \(f(n,b,i,\ell)\) over \(b\in\{0,1\}\), \(0\le i<n^2\), \(0\le \ell<n\). Bounded averages have ultrafilter limits by compactness. Linearity, positivity and Cauchy–Schwarz for finite averages pass to the limit. For a lattice vector \(g\) define the window root-mean-square length by
\[
\mathcal A(g)=\big\langle W_n((b,(i,\ell)),(b,(i,\ell)+g))^2\big\rangle^{1/2}.
\]

> **Proposition 6.** Suppose one constant \(\Lambda\ge0\) satisfies \(W_n((b,P),(b,P+g))\le\Lambda\|g\|_1\) for every \(n\), \(b\), \(P\in\mathbb Z^2\) and \(g\in\mathbb Z^2\), where \(\|g\|_1\) is the sum of the absolute coordinates. Then for every \(g\) the limit
> \[
> N(g)=\lim_{S\to\infty}\frac{\mathcal A(Sg)}S=\inf_{S\ge1}\frac{\mathcal A(Sg)}S
> \]
> exists along positive integers, and for every pair of lattice vectors \(a,b_0\),
> \[
> N(a+b_0)^2+N(a-b_0)^2=2N(a)^2+2N(b_0)^2.
> \]

**Proof.** The target is the upper parallelogram bound. After averaging and stabilizing, we use the crossing inequality to bound a weighted length difference. We then bound the sum of those differences from below along paired strip rows, and replace the weights by their longitudinal approximations to compare the two bounds.

The intermediate results, in order, are these.

1. Shifts of the window change averages by boundary terms that vanish in the limit, so the averaged squared distance between offsets \(u,v\) is \(\mathcal A(u-v)^2\).
2. \(\mathcal A\) is subadditive and symmetric, so \(N\) exists and is a homogeneous seminorm.
3. The crossing inequality passes to \(N\): this is (8.1).
4. A choice of the eight points in (8.1) gives the weighted crossing bound (8.2) for \(\mathcal D_{a,b_0}(P)=2N(P)-N(P-a)-N(P-b_0)\), the saving of the model calculation in Section 2.3.
5. The last increment of \(N\) along a ray is at least \(N(c)-2N(s_0)/M\).
6. Along a row of a strip the sums \(\mathcal D_{a,b_0}(P_i)+\mathcal D_{a,b_0}(P_i-a)\) reduce to longitudinal increments and a telescoping remainder, which bounds their total from below.
7. Replacing the weights in (8.2) by their leading terms and summing over the strip gives \(f_+^2+f_-^2\le2\sigma_0+\kappa^2(32R/M+4/R)\).
8. Applying the result to \(a+b_0,a-b_0\) gives the reverse inequality.

The parameters are the dilation \(S\) of the stable limit, the longitudinal scale \(M\) and the width \(R\le M\) of the strip, and \(\tau\), which is set to \(1/(2M)\).

*Step 1: shift invariance.* Use shifts only after averaging. Pointwise a distance between translated lattice labels can still depend on its basepoint. Averaged squared distance for offsets \(u,v\) equals \(\mathcal A(u-v)^2\), by symmetry and a shift of the window. A unit change in \(\ell\) affects two faces of \(2n^2\) samples, for a bounded function of size \(B_f\) giving error at most \(2B_f/n\). A unit change in \(i\) affects two faces of \(2n\) samples, giving \(2B_f/n^2\). Iteration permits any fixed shift.

*Step 2: the stable seminorm.* The triangle inequality, Minkowski's inequality for root-mean-square lengths, and shift invariance give subadditivity and symmetry of \(\mathcal A\). Fekete's subadditive lemma gives the stated limit and infimum. Subadditivity passes to \(N\) and subsequences at multiples of a fixed integer give homogeneity. These properties give a stable seminorm on the lattice.
For \(\ell_1\) on the lattice the two coordinate directions have length one and both signed sums have length two, giving \(8\) on one side of the proposed parallelogram and \(4\) on the other.
The crossing information must be retained to prove the identity for the stable lengths \(N\).

*Step 3: crossing for stable lengths.* In Proposition 5 use the pointwise input distances themselves for the weights \(p,q\), apply it to eight shifted lattice positions on each sheet, average, and use Cauchy–Schwarz on each weight times arm distance. This gives the last inequality of Proposition 5 for the distances \(\mathcal A(u-v)\), with weights equal to the corresponding input lengths. Apply the inequality at positions dilated by \(S\), divide the entire inequality by \(S^2\), and take the stable limit. The same inequality holds for the displacement lengths of \(N\). Written out for eight lattice vectors named as the eight points of Proposition 5, it reads
\[
\begin{aligned}
 2\bigl[N(x-v)^2+N(y-u)^2\bigr]\le{}&N(x-v)\bigl[N(x-o)+N(v-o')+N(x-z)+N(v-z')\bigr]\\
 &+N(y-u)\bigl[N(y-o)+N(u-o')+N(u-z)+N(y-z')\bigr]\\
 &+\tau\bigl[N(x-v)^2+N(y-u)^2\bigr]+\frac{N(o-o')^2+N(z-z')^2}{2\tau}
\end{aligned}
\tag{8.1}
\]
for every \(\tau>0\).

*Step 4: the weighted crossing bound.* For lattice vectors \(a,b_0,P\) put \(\mathcal D_{a,b_0}(P)=2N(P)-N(P-a)-N(P-b_0)\). Take the input pairs to be \((P,-P),(P',-P')\) and the two hub pairs \((a,-a),(b_0,-b_0)\) in the stable crossing inequality, with weights \(2N(P),2N(P')\). That is, \((x,v)=(P,-P)\), \((y,u)=(P',-P')\), \((o,o')=(a,-a)\) and \((z,z')=(b_0,-b_0)\) in (8.1). Then \(N(x-v)=2N(P)\), the arms of the first input have lengths \(N(P-a)\) and \(N(P-b_0)\), each twice, and those of the second input have lengths \(N(P'-a)\) and \(N(P'+b_0)\). By symmetry and homogeneity, division by four gives
\[
 N(P)\mathcal D_{a,b_0}(P)+N(P')\mathcal D_{a,-b_0}(P')
 \le\tau(N(P)^2+N(P')^2)+\frac{N(a)^2+N(b_0)^2}{2\tau}.
 \tag{8.2}
\]
The differences cancel the shared large length, leaving \(|\mathcal D_{a,b_0}(P)|\le N(a)+N(b_0)\) by the reverse triangle inequality.

*Step 5: scales, and the increment estimate.* Use a lattice strip with longitudinal scale \(M\) and transverse width \(R\), sampling \(R\) consecutive points along each transverse row. The input squares are \(O(M^2)\) for \(R\le M\), and the hub squares are fixed. Choosing \(\tau=1/(2M)\) gives an \(O(M)\) upper bound, also when either penalty vanishes, since the input squares are multiplied by \(1/(2M)\) and the hub squares by \(M\). This choice balances the orders of magnitude of the two terms when both leading coefficients are positive; when \(R/M\to0\), their leading coefficients agree only when the parallelogram identity holds. The strip errors after normalization have sizes \(R/M\) and \(1/R\).

For the exact bounds let \(c_+=a+b_0\), \(c_-=a-b_0\), \(f_+=N(c_+)\), \(f_-=N(c_-)\), \(\sigma_0=N(a)^2+N(b_0)^2\), \(\kappa=N(a)+N(b_0)\). Convexity of the sequence \(N(jc+s_0)\) in \(j\) follows from the triangle inequality and homogeneity at multiplier two. Its final increment through step \(M\) is at least the mean increment, hence
\[
 N(Mc+s_0)-N((M-1)c+s_0)\ge N(c)-2N(s_0)/M.
\]
A single reverse-triangle comparison would leave a constant offset error. At \(s_0=0\) the increment is exactly \(N(c)\).

*Step 6: the telescope along a strip row.* Put \(P_i=Mc_++ic_-\), \(P'_i=Mc_-+ic_+\) for \(0\le i<R\). Pair the row \(P_i\) with its translate \(P_i-a\) to isolate the longitudinal difference in direction \(c_+\). That difference is what Step 5 bounds below by nearly \(f_+\), so it does the work of the derivative in the model calculation of Section 2.3. This leaves transverse differences whose indices differ by one because \(P_{i+1}=P_i+c_-\). Here \(P_i-b_0=P_{i+1}-a\), so the same edge difference reappears one sample later in the transverse direction.
For the strip starting at \(Mc_+\), the columns below show successive points in the transverse direction \(c_-\).
\[
\begin{array}{ccc}
 P_i &\xrightarrow{\ c_-\ }& P_{i+1}\\
 \downarrow\scriptstyle{-a} && \downarrow\scriptstyle{-a}\\
 P_i-a & & P_i-b_0=P_{i+1}-a\\
 \downarrow\scriptstyle{-a} && \downarrow\scriptstyle{-a}\\
 P_i-2a & & P_{i+1}-2a
\end{array}
\]

With \(\delta_i=N(P_i-a)-N(P_i-2a)\), the resulting identity is

\[
 \mathcal D_{a,b_0}(P_i)+\mathcal D_{a,b_0}(P_i-a)
 =2[N(P_i)-N(P_i-c_+)]+\delta_i-\delta_{i+1}.
\]
The two end values have absolute value at most \(N(a)\), giving the lower sum bound \(2R(f_+-2Rf_-/M)-2N(a)\). The same calculation on \(P'_i\) uses \(-b_0\) in place of \(b_0\).
To check the identity, expand its left side as \(2N(P_i)+N(P_i-a)-N(P_i-b_0)-N(P_i-2a)-N(P_i-c_+)\) and use \(P_i-b_0=P_{i+1}-a\) and \(P_i-c_+=P_{i+1}-2a\) on the right. The lower bound for the sum over \(0\le i<R\) uses Step 5 with \(s_0=ic_-\).

*Steps 7 and 8: replacing the weights, and the reverse inequality.* For \(1\le R\le M\), both \(P_i\) and \(P_i-a\) have lengths within \(2R\kappa\) of \(Mf_+\), and both \(P'_i\) and \(P'_i-a\) within \(2R\kappa\) of \(Mf_-\). Replacing actual lengths in the left-hand weights costs at most \(4R\kappa^2\). Replacing their squares on the right costs at most \(4R\kappa^2+4R^2\kappa^2/M\), using \(f_\pm\le\kappa\). Thus each inequality at a pair of strip points has right side at most \(M[(f_+^2+f_-^2)/2+\sigma_0]+12R\kappa^2\). Sum over the two rows and use the telescoping lower bounds to get
\[
 2MR(f_+^2+f_-^2)-8R^2f_+f_--2MN(a)(f_++f_-)
 \le MR(f_+^2+f_-^2+2\sigma_0)+24R^2\kappa^2.
\]
Rearrange and divide by \(MR\) to obtain
\[
 f_+^2+f_-^2\le2\sigma_0+24(R/M)\kappa^2+8(R/M)f_+f_-+2N(a)(f_++f_-)/R.
\]
The excess is at most \(\kappa^2(32R/M+4/R)\). Set \(M=R^2\) so that both errors decay as \(1/R\), and send \(R\to\infty\). For the reverse comparison apply this upper inequality to \(a+b_0,a-b_0\) and use \(N(2a)=2N(a)\) and \(N(2b_0)=2N(b_0)\).

∎

Rational homogeneity and continuity extend the stable seminorm and its parallelogram law to the real span. † The Jordan–von Neumann criterion then gives an inner product on the quotient by its kernel.

**Example: what the weighted crossing bound excludes.** This is the configuration of the model calculation in Section 2.3. Take \(a=(1,0)\), \(b_0=(0,1)\), and the points \(P=(M,M)=Mc_+\) and \(P'=(M,-M)=Mc_-\) with \(M\ge1\). Compare two length functions on \(\mathbb Z^2\) in (8.2).

For the \(\ell_1\) length, \(N(P)=N(P')=2M\), and each of \(N(P-a)\), \(N(P-b_0)\), \(N(P'-a)\), \(N(P'+b_0)\) equals \(2M-1\). So \(\mathcal D_{a,b_0}(P)=\mathcal D_{a,-b_0}(P')=2\) and the left side of (8.2) is \(8M\). The right side is \(8M^2\tau+1/\tau\), which is \(6M\) at the value \(\tau=1/(2M)\) used in the proof and is never less than \(4\sqrt2\,M\). The \(\ell_1\) length violates the bound at every scale, at a single pair of points.

For the Euclidean length, \(N(P)=N(P')=\sqrt2\,M\), and the right side of (8.2) at \(\tau=1/(2M)\) is \(2M+2M=4M\). Here \(\mathcal D_{a,b_0}(P)=\mathcal D_{a,-b_0}(P')=2\sqrt2\,M-2\sqrt{2M^2-2M+1}\), which is less than \(\sqrt2\) and tends to \(\sqrt2\) as \(M\) grows. The left side is \(2\sqrt2\,M\) times this, which is \(4M-1+O(1/M)\): it stays below \(4M\) and its ratio to \(4M\) tends to one.

So the bound is sharp in ratio for the Euclidean length, with a margin that tends to one, while the \(\ell_1\) length exceeds the right side by a third at the \(\tau\) of the proof and by a factor \(\sqrt2\) at the best \(\tau\). The strip argument of Steps 5 to 7 makes this comparison uniform over all stable lengths: it converts any excess of \(f_+^2+f_-^2\) over \(2\sigma_0\) into a violation of (8.2) summed along the strip.

**Degenerate illustration.** A cut across the boundary of the lattice window can give positive step lengths and still give zero stable length. Every fixed horizontal shift crosses only a bounded number of columns, so the contributing fraction tends to zero. Vertical shifts cost zero, so all fixed displacements have zero averaged length and the resulting \(N\) vanishes.

## 9. Curvature: the midpoint inequality and a complete space of prices

This section turns the parallelogram law into curvature and builds the space in which the rest of the proof works. It takes two things from earlier sections. From Section 4 it takes the coupled subdivisions, to draw a finely subdivided fan inside a price space, and the midpoints, to enlarge a price space. From Section 8 it takes the parallelogram law for the stable lengths of a band of that fan. Its first result is the midpoint inequality (2.4) for any four points of any price space. Its second is the complete CN space whose distance is a price. That space is the ambient space of Sections 11, 13 and 14: Proposition 8 uses its quadrangle inequality, Proposition 10 the equality of opposite sides, and Proposition 11 fills a cube in it.

> **Proposition 7.** For every price \(w\) over \(K\) on any set \(Y\), and every \(x,v,m,z\in Y\) and real \(D\) such that \(w(x,m),w(v,m)\le D\) and \(w(x,v)=2D\), one has
> \[
> w(z,m)^2\le\tfrac12[w(z,x)^2+w(z,v)^2]-D^2.
> \]
> Every price on any set is the pullback of the distance of a complete metric space satisfying the Bruhat–Tits CN midpoint inequality whose own distance is a price over \(K\).

### 9.1 The two-scale fan

The midpoint inequality compares three squared distances from a test point \(z\): to \(m\), and to the endpoints \(x\) and \(v\). To reach it from a statement about lattices, subdivide the segments from \(x\) to \(m\) and from \(v\) to \(m\), and join every subdivision point to \(z\) by a subdivided segment. This gives two triangular grids, one for each half of the base. Three facts about a grid are available. A step along the base, taken at a fraction \(t\) of the way to \(z\), has length at most \(1-t\) times the base step; this upper bound is the contraction toward the apex that the shared threshold of Section 4 provides. A step toward \(z\) has length at most the corresponding fraction of the distance \(L\) from the base point to \(z\). And the distance to \(z\) is known exactly along each segment toward \(z\), so it can serve as a lower test for the length of any step. The proof follows the plan of Section 2.3. The parallelogram law of Proposition 6 bounds the squared length of a steep step from above through the simple steps. The test against \(z\) bounds it from below, and the term kept in that lower bound is the change of \(L^2\) along the base, which sums to \(w(z,m)^2-w(z,x)^2\) on one half and \(w(z,m)^2-w(z,v)^2\) on the other: the signed quantity of the midpoint inequality.

The mesh has \(n^2\) steps along each half of the base and \(n^2T\) steps toward \(z\), and distances are multiplied by \(n^2\), so that a horizontal step has length at most \(D\) and a radial step has length proportional to \(1/T\). Lengths are averaged over a band of length \(n^2\) and height \(n\): both grow, and the height is small relative to the length, as the window of Section 8 requires. The parameter \(\theta=1/T\) is the one that survives to the end. The Euclidean example in Section 9.2 shows the four relevant steps explicitly.

**Proof of the midpoint inequality.** If \(D=0\), the endpoints have zero distance to \(m\), so their distances to any \(z\) agree and there is equality. Take \(D>0\). Put \(x_0=x,x_1=v\) and \(B=w(z,m)\).

For integers \(n\ge1,T\ge2\), apply the coupled subdivision of Section 4 first to both base segments. Apply it again to all pairs consisting of a base subdivision point and the apex. The second application preserves the distances already assigned on the base. The coordinate \(i\) runs along the segment from \(x_b\) to \(m\), with \(n^2\) steps. At each point \(\gamma_b(i)\) use \(n^2T\) radial steps toward \(z\), giving \(G_b(i,j)\) for \(0\le i\le n^2\) and \(0\le j\le n^2T\). Write \(d\) for the extended price and define \(L_b(i)=d(z,\gamma_b(i))\). After rescaling by \(n^2\), the radial step bound is \(L_b(i)/T\), which tends to zero as \(T\) grows for fixed \(D\) and \(B\). Moreover \(L_b(i)\le D+B\) and \(|L_b(i+S)-L_b(i)|\le SD/n^2\) for integers \(S\ge0\). The exact distance from the apex is \((1-j/(n^2T))L_b(i)\), from the two endpoint bounds and the triangle inequality. At fixed \(j\) successive columns are within \((1-j/(n^2T))D/n^2\). At fixed \(i\) successive radial points are within \(L_b(i)/(n^2T)\).

\[
\begin{array}{ccccc}
 & & z=G_b(i,n^2T) & & \\
 & \nearrow & \uparrow & \nwarrow & \\
 x_b=\gamma_b(0) & \longrightarrow & \gamma_b(i) & \longrightarrow & \gamma_b(n^2)=m
\end{array}
\qquad
 (i,\ell)\longmapsto(i,j)=(i,i+\ell+n),\quad
 0\le i<n^2,\quad 0\le \ell<n .
\]

Endpoint identifications are shown modulo zero distance.

The window follows a diagonal band in the \((i,j)\) grid. Its height \(n\) grows while remaining small relative to its length \(n^2\). The offset \(n\) allows fixed negative radial displacements. For the pullback to the entire lattice clamp \(i\) and \(j\) separately to their mesh intervals. The expression \(L_b(i+S)\) for a column displacement \(S\) uses the clamped column when a displacement leaves the mesh. Clamping is 1-Lipschitz, so the pullback scaled by \(n^2\) has a common Lipschitz bound, for example \(D+2(D+B)/T\). Apply Proposition 6 with \(T\) fixed. Write \(N\) for the stable seminorm, \(\theta=1/T\), \(\varrho_2=\langle L_b(i)^2\rangle\), and \(\Gamma=B^2-[w(z,x)^2+w(z,v)^2]/2\) for the signed radial energy difference.

### 9.2 Four estimates and their comparison

The target is \(\Gamma+D^2\le0\). The estimates below are in the lattice coordinates \((i,\ell)\), with \(\mathfrak a\ge0\) an integer slope parameter. Since the radial index is \(j=i+\ell+n\), the displacement \((1,-1)\) keeps \(j\) fixed and is the horizontal step \(\mathbf h\) of Section 2.3, \((0,1)\) is the radial step \(\mathbf r\), \((1,0)\) is \(\mathbf h+\mathbf r\), and \((1,-1-\mathfrak a)\) is \(\mathbf h-\mathfrak a\mathbf r\).

| Direction | Role | Bound |
| --- | --- | --- |
| \((1,0)\) | Endpoint potential | \(N(1,0)\ge D\) |
| \((1,-1)\) | Fixed radial index | \(N(1,-1)^2\le D^2(1-\theta+\theta^2)\) |
| \((0,1)\) | Radial step | \(N(0,1)^2\le\theta^2\varrho_2\) |
| \((1,-1-\mathfrak a)\) | Sloped step carrying the signed radial increment | \(N(1,-1-\mathfrak a)^2\ge\mathfrak a^2\theta^2\varrho_2+\mathfrak a[\theta \Gamma-4\theta^2D(D+B)]\) |

Take the mesh mean for fixed displacements, then the stable limit along integer multiples. Compare the quadratic slope terms before letting \(\mathfrak a\) grow. Finally let \(T\) grow to remove the residual in the midpoint bound.

**Example.** In the Euclidean plane take \(x=(-2,0)\), \(v=(2,0)\), \(m=(0,0)\), and \(z=(1,2)\). To see what the band samples, put \(t=i/n^2\), write \(X_b(t)=(1-t)x_b\) for a base point, and set \(h_b=X_b'(t)\). The fan at coordinates \((t,j/n^2)\) is \(X_b(t)+\theta(j/n^2)(z-X_b(t))\). In the band, \(j/n^2\) tends to \(t\). The scaled steps, for fixed lattice displacements as the mesh is refined, are
\[
\begin{array}{c|c}
 (1,0)& (1-\theta t)h_b+\theta(z-X_b(t))\\
 (1,-1)& (1-\theta t)h_b\\
 (0,1)& \theta(z-X_b(t))\\
 (1,-1-\mathfrak a)&(1-\theta t)h_b-\mathfrak a\theta(z-X_b(t)).
\end{array}
\]
Thus advancing along the band increases the radial index by one, while stepping along a horizontal row of the fan holds it fixed. The mean square of the horizontal step is \(4(1-\theta+\theta^2/3)\). Squaring the sloped step gives a mixed term \(\mathfrak a\theta(1-\theta t)\frac{d}{dt}\|z-X_b(t)\|^2\). The part with weight one integrates to the endpoint differences \(5-13\) and \(5-5\), averaging to \(\Gamma=-4\). The weight correction is of order \(\mathfrak a\theta^2\). The diagonal band therefore produces the first-order horizontal saving \(4\theta\) and exposes exactly the signed radial change that the CN comparison needs.

**The four estimates.**

First, \(N(1,0)\ge D\). Use the potential equal to the distance of the grid point to its own old endpoint \(x_b\), before the scaling by \(n^2\). Along a row of fixed \(\ell\), the last points for both sheets (those at column \(i=n^2\), one step past the last sampled column, where \(\gamma_b(n^2)=m\) on both sheets) have distance zero from each other by the shared subdivision with common endpoints. The sum of their two potentials is therefore at least \(2D\). At the initial column the sum of potentials is at most \(2[w(z,x)+w(z,v)]/(Tn)\), since the starting radial index is \(\ell+n<2n\). There is room since \(2n\le n^2T\). The average scaled signed potential increment telescopes, giving a mean at least \(D\), with the endpoint error tending to zero. For any fixed positive \(S\), shift invariance multiplies the mean signed increment by \(S\), and the corresponding averaged distance and its root-mean-square dominate this increment. Divide by \(S\) and take the stable limit. Local upper step bounds alone would leave this lower estimate undetermined.

Next \(N(1,-1)^2\le D^2(1-\theta+\theta^2)\). Take the length at unit scale as an upper bound for the stable length. At \((i,\ell)\), the horizontal squared bound is \(D^2[1-\theta(i+\ell+n)/n^2]^2\), at most \(D^2(1-\theta i/n^2)^2\) in the sampled strip when \(n\ge2\). The normalized column position ranges from zero to \(1-1/n^2\), averaging \((1-1/n^2)/2\), zero at \(n=1\).
The unscaled average index would diverge.
Using the first moment \(1/2\) in the limit and bounding the square of the position by one gives the claimed saving.
Dropping the position-dependent term would give only \(D^2\).

Also \(N(0,1)^2\le\theta^2\varrho_2\) from the radial unit step. For the unclamped calculation the extra endpoint lies in the mesh once \(n\ge2,T\ge2\). Clamping leaves the two radial indices adjacent or equal, so the same upper bound holds at the boundary.

The fourth estimate is the lower bound. Its limits are taken in this order: \(\mathfrak a\) and \(S\) are fixed first, then \(n\) grows so that the displaced radial index stays inside the mesh, then \(S\) grows, and \(\mathfrak a\) grows only in the comparison. For nonnegative integers \(\mathfrak a,S\) use displacement \(S(1,-1-\mathfrak a)\), which decreases radial index \(j=i+\ell+n\) by \(\mathfrak a S\). For fixed \(\mathfrak a,S\), eventually \(n\ge\max(2,\mathfrak a S)\), ensuring \(\mathfrak a S\le j\le n^2T\) and \(j\le2n^2\).
A cutoff independent of \(\mathfrak a S\) cannot guarantee the first inequality at \(i=\ell=0\).
Write \(r_0=1-j/(n^2T)\). Both signs of the reverse-triangle inequality with the apex give the absolute lower test for the scaled displacement distance
\[
 |r_0n^2(L_b(i+S)-L_b(i))+\mathfrak a S\theta L_b(i+S)|.
\]
The radial change in contraction factor is \(\mathfrak a S/(n^2T)\), which rescales exactly to \(\mathfrak a S\theta\). Both signed tests are needed to square this lower bound.

On squaring, discard the square of the horizontal difference, and use \(2L_b(i+S)[L_b(i+S)-L_b(i)]\ge L_b(i+S)^2-L_b(i)^2\). The signed squared increment multiplied by \(n^2\) has absolute value at most \(2(D+B)SD\), by factoring the difference of squares into a bounded sum and a difference of order \(S/n^2\).
Bounding the two squares separately would give order \(n^2\).
Since \(1-r_0\le2\theta\), the squared distance is at least
\[
 \mathfrak a^2S^2\theta^2 L_b(i+S)^2+
 \mathfrak a S\theta n^2[L_b(i+S)^2-L_b(i)^2]-4\mathfrak a S^2\theta^2D(D+B).
\]
Use the absolute bound only on the correction from \(r_0\) to one.
Using it on the entire mixed term could lose \(2\mathfrak a\theta S^2D(D+B)\), at the scale of the signal.

The signed increment telescopes to the difference of the \(S\) final and \(S\) initial squared radial lengths in each sheet. Their limiting values are \(B^2\) and \(w(z,x_b)^2\). Thus its mean is \(S \Gamma\). The average of \(L_b(i+S)^2\) is \(\varrho_2\) by shift invariance. Divide the mean squared displacement by \(S^2\) and let positive integers \(S\) grow after taking the mesh mean for each fixed \(\mathfrak a,S\). This yields
\[
 N(1,-1-\mathfrak a)^2\ge \mathfrak a^2\theta^2\varrho_2+\mathfrak a[\theta \Gamma-4\theta^2D(D+B)].
\]

**The comparison.**

The parallelogram law gives a constant second difference of \(2N(0,1)^2\) along the same sequence, starting with \(N(1,0)^2\) at \(\mathfrak a=-1\). Summing the second differences gives the upper bound
\[
 N(1,-1-\mathfrak a)^2\le N(1,-1)^2+
 \mathfrak a[N(1,-1)^2-N(1,0)^2+\theta^2\varrho_2]+\mathfrak a^2\theta^2\varrho_2.
\]
Both bounds have the same leading quadratic term. Cancel it and write \(\Delta\) for the lower linear coefficient minus the upper linear coefficient. If \(\Delta>0\), any integer \(\mathfrak a>N(1,-1)^2/\Delta\) contradicts the comparison.
An unmatched positive quadratic excess would grow after division by \(\mathfrak a\).

Substitute the horizontal bounds and \(\varrho_2\le(D+B)^2\) into \(\Delta\le0\), then divide by \(\theta\). The CN defect \(\Gamma+D^2\) is at most \([D^2+(D+B)^2+4D(D+B)]/T\). A fixed \(T\) leaves that residual.

For any target error choose \(T\ge2\) greater than the numerator divided by that error and let the error decrease to zero, so \(\Gamma+D^2\le0\).

∎

### 9.3 Adjoining midpoints and completing

**Proof of the realization.** Two separate steps are needed.
A two-point cut of length one is complete and lacks a midpoint.

Half-lengths by themselves also fail to give the squared inequality.

In geodesic \(\ell_1^2\) take \(x=(1,0)\), \(v=(0,1)\), \(m=(0,0)\), \(z=(1,1)\).
The midpoint lengths are one and the endpoint separation two, but the proposed comparison gives \(4\le0\).

First construct midpoint terms inside the price class and then use the squared inequality above. The resulting midpoint terms satisfy the squared inequality before completion.

The Berg–Nikolaev four-point characterization derives CAT(0) curvature from the squared quadrangle inequality in geodesic spaces [3, 6].

Here the price class is preserved during midpoint insertion, and the squared midpoint inequality holds before completion.

Take formal terms freely generated by the old points and a binary midpoint operation. An old label has depth zero, and a midpoint term has depth one plus the maximum depth of its two inputs. At stage \(\ell_0\) retain all prices between terms of depth at most \(\ell_0\), and assign the new midpoint terms with endpoint depth maximum \(\ell_0\), using two global placements to their respective endpoints. This is the stage where both inputs are old and their midpoint is still new.
Each weight must be at most \(1/2\) to certify both bounds for a positive-length pair, forcing the equal weights summing to one.
Other unused labels can be assigned arbitrary old values when needed. For an empty generating set the assertion follows from a one-point price space. Each pair stabilizes from its maximum depth onward, and every finite test eventually stabilizes, so the resulting distance is a price.

Pass to the metric quotient by zero distance, and take its completion. Applying the midpoint inequality at an endpoint gives the exact half-length, using the triangle inequality for the reverse estimate.
The subtraction of a quarter of the squared endpoint separation is essential: without it the endpoint test would allow a length up to the separation divided by \(\sqrt2\).
If the endpoints coincide the actual inequality forces the same midpoint.

For endpoint sequences \(x_{j_1},v_{j_1}\) tending to \(x,v\), let \(m_{j_1}\) be their chosen midpoints. Fix \(R_0>d(x,v)\) and take indices \(j_1,j_1'\) sufficiently large that \(d(x_{j_1},v_{j_1})<R_0\). Put \(e=d(x_{j_1},x_{j_1'})+d(v_{j_1},v_{j_1'})\). Each distance from \(m_{j_1'}\) to \(x_{j_1},v_{j_1}\) is at most \(d(x_{j_1},v_{j_1})/2+2e\), by the triangle inequality and the exact half-lengths. Testing the squared inequality for \(m_{j_1}\) at \(m_{j_1'}\) and subtracting the squared half-length gives the bound \(2R_0e+4e^2\).
Routing through an endpoint of each pair can leave the full limiting separation.
The midpoints converge and passage to the limit gives CN on the completion. Price constraints on finite pullbacks are closed, so the completed metric is a price.

∎

## 10. What a complete CN space provides

This short section collects what the remaining sections use about a complete CN space \((Y,d)\). Nothing in it involves prices or tensors, and a reader who knows CAT(0) geometry will recognize every statement. The derivations are included because the formal check covers them, and because the consequence of equality in the quadrangle inequality, on which Section 13 rests, is stated less often than the inequalities. The section takes only the CN inequality of Section 1.3. It feeds Proposition 8 (the quadrangle inequality), Proposition 10 (equal opposite sides at equality) and Proposition 11 (points along a segment, and the cosine bound).

**Points along a segment.** For endpoints \(x,u\) and parameter \(s\in[0,1]\), minimize the two-point squared-distance energy
\[
(1-s)d(a,x)^2+s d(a,u)^2.
\]
Completeness and CN give existence by strong midpoint convexity. A minimizing sequence is Cauchy because the midpoint of two terms saves one quarter of their squared separation. The triangle inequality and weighted square completion give the lower bound \(s(1-s)d(x,u)^2\). Write \(J_s\) for the displayed energy and \(m_s\) for its minimizer. Minimality gives \(J_s(z)\ge J_s(m_s)\). Applying the midpoint inequality to \(m_s,z\) and iterating this lower bound gives \(J_s(z)\ge J_s(m_s)+(1-2^{-j})d(z,m_s)^2\) for each integer \(j\ge0\). Letting \(j\) tend to infinity gives the growth bound \(J_s(z)\ge J_s(m_s)+d(z,m_s)^2\), and with \(J_s(m_s)\ge s(1-s)d(x,u)^2\) it gives squared-distance convexity at \(m_s\).
The growth bound is the CAT(0) barycenter variance inequality for the two-point measure with weights \(1-s,s\) [3].
Testing squared-distance convexity at \(x\) and \(u\) and using the triangle inequality gives \(d(x,m_s)=s d(x,u)\) and \(d(m_s,u)=(1-s)d(x,u)\). Applying the growth bound at any other point with these same distances gives uniqueness.
Written out, squared-distance convexity at \(m_s\) is
\[
 d(z,m_s)^2\le(1-s)\,d(z,x)^2+s\,d(z,u)^2-s(1-s)\,d(x,u)^2\qquad\text{for all }z,
\]
and the CN inequality is the case \(s=1/2\).

The same points can be described in the conventional way. In a complete CN space, repeatedly insert midpoints to construct a constant-speed path on dyadic parameters. On each dyadic grid the sum of successive distances equals the endpoint distance, so the triangle inequality forces every subchain to realize its own endpoint distance. Completeness extends the dyadic path to the full interval. The geodesic CN characterization therefore applies.

**Two four-point inequalities.** We use the Berg–Nikolaev quadrilateral cosine bound [4] in such spaces:
\[
d(x,v)^2+d(y,u)^2\le d(x,u)^2+d(y,v)^2+2d(x,y)d(u,v).
\]
For a quadrangle with cyclically ordered vertices \(A_0,A_1,A_2,A_3\), the CAT(0) quadrangle inequality bounds its diagonal square sum by its side square sum [3, 6]:
\[
d(A_0,A_2)^2+d(A_1,A_3)^2\le\sum_{j=0}^3d(A_j,A_{(j+1)\bmod 4})^2.
\]
The two rotations of the cosine bound show that equality forces opposite sides to have equal lengths, since the deficit is at least the square of each opposite-side difference.

Both displayed comparisons follow from CN. Apply squared-distance convexity on the two diagonals at the common interpolation parameter \(t\in(0,1)\) to bound the squared distance between the interpolated points from above. Its nonnegativity, after division by \(t(1-t)\), bounds the diagonal square sum by one opposite-side square sum plus \((1-t)/t\) times one remaining squared side and \(t/(1-t)\) times the other. Taking the infimum in \(t\) gives the cosine bound, including a vanishing side by a limit. The quadrangle bound then follows from \(2ab\le a^2+b^2\).

## 11. Rank energies: the linear bound and its saturation

With a complete CN space behind every price, the template of Section 2.1 can run. This section does three things. It averages the quadrangle inequality of Section 10 over squares in \(\mathcal M_\mu\) and obtains subadditivity of the rank energies and the linear bound \(\mathcal E_r\le r\mathcal E_1\); this part is unconditional. Under failure of strict contraction it produces, by normalization and compactness, a price with \(\mathcal E_1=1\) and \(\mathcal E_\mu=\mu\). And it shows that for such a price every transversal square is an equality case of the quadrangle inequality. That last statement is the input to Proposition 10.

A family of increments is **transversal** if its column spaces form a direct sum and its row spaces form a direct sum. The **transversal square** from a basepoint \(A\) and two transversal increments \(U,V\) has ordered vertices \(A,A+U,A+U+V,A+V\). Translations of the basepoint preserve the rank classes of the increments.

A translated matrix flag here consists of a basepoint \(A\) and increments \(X_{P_0,Q_0}(S_0)=P_0\operatorname{diag}(\mathbf1_{S_0})Q_0\) in common invertible left and right coordinates \(P_0,Q_0\), with supports \(S_0\subseteq\{1,\ldots,\mu\}\). The term refers to these simultaneous matrix coordinates. The usual linear-algebra term refers to a nested chain of subspaces. Here the flag records compatible increments and their translation.

*Common coordinates.* Transversal families are exactly the families admitting common coordinates with pairwise disjoint supports. Increments with pairwise disjoint supports in common coordinates are transversal. Conversely, the common coordinate rule for transversality holds for every finite transversal family. Assign one slot per tagged basis vector from the direct sum on each side, using the same assignment for paired row and column vectors in a rank factorization. There are at most \(\mu\) tagged slots, and any injection serves. Only pairs and triples are needed for the arguments here.

> **Proposition 8.** For every integer \(\mu\ge0\) and price \(w\) over \(K\) on \(\mathcal M_\mu\),
> \[
> \mathcal E_{i+j}(w)\le\mathcal E_i(w)+\mathcal E_j(w)\quad(i,j\ge0,\ i+j\le\mu),\qquad
> \mathcal E_r(w)\le r\mathcal E_1(w)\quad(0\le r\le\mu).
> \]
> If strict contraction fails over \(K\), then for every \(\mu\ge2\) there exists a price \(w\) over \(K\) on \(\mathcal M_\mu\) with \(\mathcal E_1(w)=1\) and \(\mathcal E_\mu(w)=\mu\). Each such price attains \(\mathcal E_r(w)=r\) for all \(0\le r\le\mu\), and every transversal square for it attains equality in the quadrangle inequality.

**Proof.** *Step 1: subadditivity and the linear bound.* At rank zero the only increment is zero, giving energy zero.

A path of \(r\) rank-one steps and Cauchy–Schwarz give a factor \(r\) times the sum of squared step lengths. After averaging flags each summand contributes \(\mathcal E_1(w)\), giving a factor \(r^2\) overall. The rank argument averages quadrangle defects over all translated matrix flags with disjoint supports. One fixed diagonal cube would control only its own samples.

The constant-one CAT(0) form of Enflo's cube inequality is the antecedent [5, 6].

Use Proposition 7 and the quadrangle inequality derived from CN for the vertices \(A,A+U,A+U+V,A+V\), where \(U,V\) are the images of disjoint diagonal supports of sizes \(i,j\) under invertible left and right multiplication. The defect is the sum of the four squared sides minus the sum of the two squared diagonals. Average over uniform independent \(A,P_0,Q_0\). By the usual matrix rank normal form, each increment of a specified rank is in one orbit of the left and right actions, so each side average is \(\mathcal E_i\) or \(\mathcal E_j\). Translations preserve the uniform basepoint. Both diagonal increments have rank \(i+j\) by disjointness of the supports. Characteristic two makes their increments equal, \(U-V=U+V\). The average defect is \(2[\mathcal E_i+\mathcal E_j-\mathcal E_{i+j}]\). Nonnegativity proves the first inequality, and induction gives the second.

*Step 2: a bounded box.* For compactness, let the number of ordered basepoint and rank-one increment pairs be \(c_\mu\).
It equals \(2^{\mu^2}(2^\mu-1)^2\).

Each nonzero rank-one matrix has a unique outer-product factorization over \(\mathbb F_2\) with two nonzero vectors.

A single squared sample is at most \(c_\mu\mathcal E_1\). This gives a rank-one bound after taking a square root. A rank-\(r\) decomposition into rank-one increments and the triangle inequality give the full box bound \(r\sqrt{c_\mu}\sqrt{\mathcal E_1}\le\mu\sqrt{c_\mu}\sqrt{\mathcal E_1}\).

*Step 3: normalization and compactness.* Failure of strict contraction at any threshold \(t_0\in[1,\mu)\) supplies a price with \(\mathcal E_\mu>t_0\mathcal E_1\). If \(\mathcal E_1=0\) the universal bound makes strictness impossible. Put \(b_1=\mathcal E_1>0\) and divide the price by \(\sqrt{b_1}\). Scaling leaves the energy ratio unchanged, so an unnormalized sequence could shrink to zero and lose the ratio. The zero price even satisfies the unnormalized equality. The normalization gives energy one and confines all coordinates to the common box \([0,\mu\sqrt{c_\mu}]\). Use \(t_0=\mu-1/(n+1)\) so the positive gap tends to zero while every threshold stays in \([1,\mu)\). Take a convergent subsequence of these prices. Finite-dimensional closure retains the price, and continuity gives \(\mathcal E_1=1\) and \(\mathcal E_\mu\ge\mu\). The universal rank bound gives the reverse inequality.
Strassen's spectral compactness concerns the functionals themselves [1].

*Step 4: saturation at every rank and in every square.* For a normalized price saturating at full rank, \(\mu\le\mathcal E_r+\mathcal E_{\mu-r}\le\mathcal E_r+\mu-r\) proves saturation at every rank. Thus every flag average of defects is zero. Each individual defect in the finite average is nonnegative, hence zero. Every transversal pair occurs because its independent row and column bases can be put in disjoint coordinate slots simultaneously. This is the reason to retain the individual defects through the averaging.

∎

**Example.** On \(M_2(\mathbb F_2)\), the ordinary rank distance has rank-one mean square one and full-rank mean square four. The triangle-path estimate produces four while the price estimate gives at most two. Thus the ordinary rank distance in this example cannot be a price. The count of rank-one samples is \(16\cdot 3^2=144\).

## 12. Exchange moves between rank-one directions

Proposition 10 will have functions on all of \(\mathcal M_\mu\) that are additive on sums \(V_1+V_2\) whenever \((U,V_1,V_2)\) is transversal for a fixed \(U\), and will need each to take one value on the rank-one matrices transversal to \(U\). The function has to live on all matrices because a sum of transversal rank-one matrices has rank two. Two rank-one matrices that share a row line or a column line are not transversal to each other, so additivity cannot compare them directly. This section supplies the linear algebra over \(\mathbb F_2\) that gets around the obstruction: an exchange move that changes one factor of a rank-one matrix at a time, and, when \(\mu\ge3\), a rank-one matrix transversal to each of two given ones. It uses the common coordinate rule of Section 11 and nothing about prices. Both assertions are used in the proof of Proposition 10, the first of them twice.

> **Proposition 9.** Let \(\mu\ge0\), \(U\in\mathcal M_\mu\) with \(\operatorname{rank}U+2\le\mu\), and \(\Phi:\mathcal M_\mu\to\mathbb R\) satisfy \(\Phi(V_1+V_2)=\Phi(V_1)+\Phi(V_2)\) whenever \((U,V_1,V_2)\) is transversal. Then \(\Phi(V)=\Phi(V')\) for every pair of rank-one matrices each transversal to \(U\).
>
> If \(\mu\ge3\), for every pair of rank-one matrices \(V,V'\) there exists a rank-one matrix \(Z\) transversal to each separately.

**Proof.** For the first assertion use outer products \(u_1x_1^{\mathsf T}\), \(u_2x_2^{\mathsf T}\) whose column classes modulo the column space of \(U\) and row classes modulo its row space are independent in pairs. The change of decomposition
\[
 u_1x_1^{\mathsf T}+u_2x_2^{\mathsf T}
 =u_1(x_1+x_2)^{\mathsf T}+(u_1+u_2)x_2^{\mathsf T}
\]
preserves both independences. Applying additivity twice equates the change in \(\Phi\) of the first term, taken as old minus new, with that of the second, taken as new minus old. This leaves a free common value. Replace \(x_1\) by \(x_1+x_2\) in this entire calculation. Over \(\mathbb F_2\) the replacement is an involution, so the first change reverses and the second stays fixed. Both changes are therefore zero.

A change of one factor to another in a different nonzero quotient class follows by using their sum as the added factor in this identity. Choose an independent partner on the opposite side. Both quotient dimensions are at least two, precisely what guarantees such a partner. In dimension one a given nonzero class exhausts the available line. If the two factors have the same quotient class, move via a factor outside that class in two steps. Two increments individually transversal to \(U\) may share a row or column line and thus fail the triple hypothesis together. Move their row factors with the column fixed, and then their column factors with the new row fixed. This proves constancy.

For the second assertion choose a column vector outside the sum of the two column lines, and a row vector outside the sum of the two row lines. Their outer product works. Both sums have dimension at most two, strictly below \(\mu\). Two distinct lines may fill the corresponding space in dimension two.

∎

**Example.** Write \(E_{ij}\) for the elementary matrix with entry one in slot \((i,j)\). In dimension three take \(U=E_{33}\) and \(V=E_{11},V'=E_{12}\). The pair \(V,V'\) shares a column line. A direct triple comparison fails. In the exchange use \(u_1=x_1=e_1\) and \(u_2=x_2=e_2\), the first and second coordinate vectors. The two decompositions of \(E_{11}+E_{22}\) are \(E_{11}+E_{22}\) and \((E_{11}+E_{12})+(E_{12}+E_{22})\), and both pairs are transversal with \(U\). Replacing \(x_1\) by \(e_1+e_2\) therefore forces equal values on \(E_{11}\) and \(E_{11}+E_{12}\). For the next exchange keep \(u_1=e_1,u_2=e_2\) and take \(x_1=e_1+e_2,x_2=e_1\). The first term moves from \(E_{11}+E_{12}\) to \(E_{12}\), and both decompositions are again transversal with \(U\). For the third-direction assertion take \(Z=(e_2+e_3)e_3^{\mathsf T}\), whose column line is distinct from that of \(V,V'\) and whose row line is distinct from both of theirs.

## 13. Saturation forces the rank metric

This is the rigidity step: for \(\mu\ge3\), a price with \(\mathcal E_1=1\) that saturates the linear bound at full rank, \(\mathcal E_\mu=\mu\), is the square root of rank. It takes from Proposition 8 that every transversal square is an equality case, from Section 10 that equality forces opposite sides to be equal, and from Proposition 9 the exchange moves and the third direction. It gives Proposition 11 the vertex distances of a Euclidean cube. The quantity to watch is the mixed term \(B_A(U,V)\) defined below, which in a Euclidean parallelogram would be the inner product of the two edge increments. Equality in the squares makes it additive and makes it change sign under translation by \(U\). The work is to show that it vanishes.

For a fixed price define \(\mathcal T_A(U)=w(A,A+U)^2\) and the mixed term
\[
 B_A(U,V)=\tfrac12[\mathcal T_A(U+V)-\mathcal T_A(U)-\mathcal T_A(V)].
\]

> **Proposition 10.** Let \(\mu\ge3\) and let \(w\) be a price over \(K\) on \(\mathcal M_\mu\) with \(\mathcal E_1(w)=1\) and \(\mathcal E_\mu(w)=\mu\). For every basepoint \(A\), every pair of invertible matrices \(P_0,Q_0\), and every support \(S_0\subseteq\{1,\ldots,\mu\}\),
> \[
> \mathcal T_A(X_{P_0,Q_0}(S_0))=\sum_{i\in S_0}\mathcal T_A(X_{P_0,Q_0}(\{i\})).
> \]
> In fact \(w(A,A')^2=\operatorname{rank}(A-A')\) for all \(A,A'\in\mathcal M_\mu\).

**Proof.** *Step 1: the second diagonal, and the sign change.* By Proposition 8, every transversal square saturates the quadrangle inequality. If its successive side lengths are \(\sigma_1,\rho_1,\sigma_2,\rho_2\), the Berg–Nikolaev quadrilateral cosine inequality [4] in the two rotations bounds the diagonal square sum by \(\sigma_1^2+\sigma_2^2+2\rho_1\rho_2\) and by \(\rho_1^2+\rho_2^2+2\sigma_1\sigma_2\). Saturation therefore forces both \((\rho_1-\rho_2)^2\) and \((\sigma_1-\sigma_2)^2\) to vanish. For transversal \(U,V\) the other diagonal thus has squared length
\[
 w(A+U,A+V)^2=2\mathcal T_A(U)+2\mathcal T_A(V)-\mathcal T_A(U+V).
\]
In particular \(B_{A+U}(U,V)=-B_A(U,V)\). The mixed term subtracts the individual squared increments and is zero if one increment is zero. The cancellation below forces it to vanish on every transversal pair under these hypotheses.

*Step 2: additivity on transversal triples.* For a transversal triple \(U,V,Z\), the diagonal identity gives
\[
 \mathcal T_A(U+V+Z)=\mathcal T_A(U+V)+\mathcal T_A(U+Z)+\mathcal T_A(V+Z)-\mathcal T_A(U)-\mathcal T_A(V)-\mathcal T_A(Z).
\]
Indeed, compute \(w(A+U+V,A+Z)^2\) in the square for \((U+V,Z)\) at \(A\), and then for \((U,V+Z)\) at \(A+V\). The two expressions are
\[
\begin{aligned}
 &2\mathcal T_A(U+V)+2\mathcal T_A(Z)-\mathcal T_A(U+V+Z),\\
 &2\mathcal T_A(U)+2[2\mathcal T_A(V)+2\mathcal T_A(Z)-\mathcal T_A(V+Z)]\\
 &\hspace{5em}-[2\mathcal T_A(V)+2\mathcal T_A(U+Z)-\mathcal T_A(U+V+Z)].
\end{aligned}
\]
The second expression uses opposite-side equality for the \(U\) step and the diagonal identities for \((V,Z)\) and \((V,U+Z)\) at \(A\). Here characteristic two cancels the repeated \(V\) in the endpoints. Equating the expressions yields the formula, so \(B_A(U,V+Z)=B_A(U,V)+B_A(U,Z)\).

*Step 3: one value at each basepoint.* A single quadrangle with equality can have a nonzero mixed term. Unit vectors with inner product \(1/2\) give a Euclidean parallelogram whose squared diagonals are \(3\) and \(1\), totaling the same \(4\) as the squared sides, yet its mixed term is \(1/2\) at one vertex and \(-1/2\) at the next.

Rank-one directions sharing a row or column line also prevent direct use of triple additivity. The exchange moves of Proposition 9 compare all rank-one partners of a fixed rank-one direction, applied to \(\Phi(V)=B_A(U,V)\). A common rank-one bridge for two fixed directions, and symmetry of \(B_A\), then show that \(B_A\) has one common value \(\lambda(A)\) on all transversal rank-one pairs.
Weston's hypercube criterion, motivated by a question of Enflo, gives a hypercube condition for a linear isometric copy of \(\ell_1^n\) in a real normed space [13].
Here exchange across binary matrix flags makes the mixed term independent of the transversal rank-one pair, and a third direction forces it to vanish.

*Step 4: the value is zero.* Choose three distinct diagonal singleton increments \(U,V,Z\). Translation by \(U\) reverses the common value and translation by \(V\) reverses it again, so \(\lambda(A+U+V)=\lambda(A)\). Additivity at that basepoint and reflection by \(U+V\) give two evaluations of the same mixed term.
\[
\begin{aligned}
 B_{A+U+V}(U+V,Z)&=2\lambda(A+U+V)=2\lambda(A),\\
 B_{A+U+V}(U+V,Z)&=-B_A(U+V,Z)=-2\lambda(A).
\end{aligned}
\]
Thus \(\lambda(A)=0\). The third direction supplies an increment transversal to the sum.

*Step 5: additivity on supports.* In disjoint diagonal supports, induction using triple additivity reduces the mixed term of one singleton and a disjoint set to the sum of its pair mixed terms, all zero. The empty set contributes the zero increment and zero squared length. Insert each singleton into the support and use the vanishing mixed term to obtain the displayed additivity.

*Step 6: rank-one lengths, and the rank formula.* For a transversal pair of arbitrary ranks, simultaneous coordinates now give additivity of \(\mathcal T_A\). Apply the first part of Proposition 9 with fixed matrix zero and \(\Phi=\mathcal T_A\). Every rank-one value is constant at a fixed basepoint. To shift by a rank-one matrix choose a rank-one direction transversal to it, compare that direction's length on opposite sides, and use constancy in the direction at both basepoints. Rank-one steps connect all basepoints by rank decomposition. The sampled rank-one set is nonempty and all its squared lengths are equal. Their normalized average is one, hence each squared length is one. Finally any increment has simultaneous diagonal form, so its squared length is the number of singleton slots, its rank.

∎

## 14. Filling the cube, and the end of the proof

The last step turns vertices into a solid. Proposition 10 gives \(2^\mu\) points at the mutual distances of the vertices of a unit cube, inside the complete CN space of Proposition 7. This section shows that in any complete CN space such a configuration extends to an isometric copy of the solid cube, one coordinate at a time. It takes the points along a segment and the cosine bound from Section 10, and its engine is once more an equality case. Because the ambient distance is a price, the Euclidean distance on any finite subset of the solid cube is a price, and a translation and a rescaling bring any finite Euclidean configuration into a cube with at least as many coordinates as the configuration has. That is the first alternative of the Theorem.

> **Proposition 11.** Let \(\mu\ge0\) be an integer and let \((Y,d)\) be a complete CN metric space. If \(f:\{0,1\}^\mu\to Y\) has \(d(f(x),f(y))^2=\sum_i(x_i-y_i)^2\) for all vertices, then \(f\) extends to an isometric map on \([0,1]^\mu\). Consequently, by Propositions 7, 8 and 10 together with the first part, if strict contraction fails over \(K\), then for every finite \(V_0\), every \(k\ge0\), and every \(E:V_0\to\mathbb R^k\), the distance pulled back by \(E\) is a price over \(K\).

**Proof of the extension.** By Section 10, any two points \(x,u\) of \(Y\) and any \(s\in[0,1]\) determine a unique point \(m_s\) at distances \(s\,d(x,u)\) from \(x\) and \((1-s)\,d(x,u)\) from \(u\), and squared-distance convexity holds at \(m_s\). The proof extends \(f\) along such segments and has to find the distance between points on two different segments.

The flat quadrilateral theorem is the classical antecedent [2]. Its angle-sum hypothesis yields a flat convex hull.

The rectangle calculation here uses the six endpoint distances to obtain exact distances between the interpolated fibers.

*The rectangle identity.* Let \(x,u\) and \(y,v\) be the endpoints of two unit fibers, with transverse squared lengths \(\delta^2\) and cross squared lengths \(\delta^2+1\). Let \(a,b\) be the points at parameters \(s_1,t_1\), respectively.

The Berg–Nikolaev quadrilateral cosine inequality [4] bounds the four-point form
\[
 \Xi(y_1,y_1';r,r')
 =d(y_1,r')^2+d(y_1',r)^2-d(y_1,r)^2-d(y_1',r')^2
 \le 2d(y_1,y_1')d(r,r').
\]
Splitting each fiber at its interpolation point writes \(\Xi(x,u;y,v)\) as the sum over the four pairs of subsegments. The intermediate squared distances cancel. The whole form is \(2\), and the four bounds sum to \(2\) because lengths add along each fiber. Hence every bound is an equality. For the initial subsegments this gives
\[
 d(x,b)^2+d(a,y)^2-\delta^2-d(a,b)^2=2s_1t_1.
\]
For \(s_1=t_1\), the quadrilateral cosine inequality applied in the other rotation bounds the sum on the left before subtraction by \(2s_1^2+2\delta\,d(a,b)\). Combining gives \((d(a,b)-\delta)^2\le0\). The two endpoint-to-interior squares then sum to \(2(\delta^2+s_1^2)\), and squared-distance convexity bounds each by \(\delta^2+s_1^2\). Each therefore attains its bound. Apply this equal-parameter calculation once at \(t_1\) for \(d(x,b)^2\) and once at \(s_1\) for \(d(a,y)^2\). Substitution for the original parameters yields
\[
 d(a,b)^2=\delta^2+(s_1-t_1)^2 .
\]

*Induction on the coordinates.* Starting at the vertices, allow coordinates to range over the unit interval one by one. At the next coordinate, take the segment joining the two points with that coordinate respectively zero and one and all other coordinates held fixed. In comparing two such segments, let \(\delta^2\) be the sum of squared coordinate differences in all other coordinates. The induction hypothesis gives the two transverse squares \(\delta^2\) and the cross squares \(\delta^2+1\). The rectangle identity gives precisely the desired square after interpolation. At zero and one the endpoint distances force the original assigned values, so this construction extends the previous one.

Completion of the finite vertex set adds no points. Choosing separate geodesics ensures distances on each fiber, while routing via their lower endpoints gives only \(s_1+t_1+\delta\) and via their upper endpoints only \(2-s_1-t_1+\delta\). At \(s_1=t_1=1/2\) both have an excess of one. The rectangle comparison gives \(\delta\).

The generalized Kirszbraun theorem gives a nonexpanding extension from a subset of Euclidean space into a complete CAT(0) space [14]. The cited version credits a slightly weaker theorem to Lang and Schroeder. The extension would give Euclidean upper bounds on distances between images on different fibers.

The rectangle identity supplies exact distances at each stage. In this way each filled direction supplies the four comparisons needed for the next.

∎

**Proof of the consequence.** The cube in dimension \(k+3\) has the three directions needed for rank rigidity and room for all \(k\) configuration coordinates. With \(\mu=k+3\), failure of strict contraction gives the price \(w\) over \(K\) on \(\mathcal M_\mu\) with \(w(A,A')^2=\operatorname{rank}(A-A')\) for all \(A,A'\) by Propositions 8 and 10.
Proposition 7 realizes \(w\) as the pullback of the distance of a complete CN space \(Y\) whose own distance is a price over \(K\). For \(x\in\{0,1\}^\mu\) let \(f(x)\) be the image in \(Y\) of the diagonal matrix \(\operatorname{diag}(x)\). Two such matrices differ by the diagonal matrix of their differing entries, whose rank is the number of those entries, so \(d(f(x),f(y))^2=\sum_i(x_i-y_i)^2\), and the first part extends \(f\) isometrically to \([0,1]^\mu\). Its metric is a price by pullback from the realization.

Finiteness supplies a positive common coordinate bound \(R_1\): take \(R_1=1+\sum_{v_0,i}|E(v_0)_i|\), which bounds every coordinate. For \(v_0\in V_0\), send each coordinate \(E(v_0)_i\) to \((E(v_0)_i+R_1)/(2R_1)\) and pad the unused cube coordinates by zero. When \(k=0\), every coordinate is padding, so the map is constant at the zero vertex and all pulled-back distances are zero. Translation by \(R_1\) moves the lower endpoint \(-R_1\) to zero, and division by \(2R_1\) moves the upper endpoint to one.
Scaling alone would send the negative extreme to \(-1/2\).
The shift cancels in each coordinate difference, so each such difference is divided by \(2R_1\). Multiplying the pulled-back cube metric by \(2R_1\) restores the original distances on the same finite label set. Pullback and nonnegative scaling preserve prices. The filled cube supplies the exact scaled distances, so the final pullback and multiplication by \(2R_1\) give the price on \(V_0\).

∎

With Proposition 11 every step of the proof of the Theorem in Section 2.5 has been supplied.

## 15. Shorter routes and where each stops

Each choice in Sections 3 to 14 replaces something simpler that a reader would try first. This section takes the simpler routes in the order of the proof and follows each to the point where it stops, with the number or the example that stops it. The comparisons are informal and outside the checked argument. A table at the end sets the costs side by side.

### 15.1 Making prices: sums, averages, extensions

*Adding cuts.* The cut prices exist over every field. † A Euclidean metric on a finite set is a nonnegative combination of cut metrics; this is a classical fact that we state from memory and did not check against a source for this paper. If prices were closed under addition, the first alternative would hold for every field and there would be nothing to prove. But a price is a limit of multiples of the wire logarithm of one spectral functional at a time, and the definition offers no way to add two of them. In fact prices are not closed under addition: the \(\ell_1\) distance on the four points of the example in Section 9.3 is a sum of two cut prices, and it violates the midpoint inequality of Proposition 7, so it is not a price.

*Averaging the functionals.* The direct way to realize an average of prices is to average the functionals. Arithmetic averaging is tempting because the cover inequality is linear, and geometric averaging gives the intended average of wire logarithms. Use the rank functional on two old labels \(x,y\) and place a new label \(z\) at either with equal probability. For \(T_1=W_2(x,z)\) and \(T_2=W_2(y,z)\), the evaluations in the two placements are \((1,2)\) and \((2,1)\). The arithmetic mean of the product evaluations is \(2\), against \(9/4\) for the product of the means. For the cover example, put the two tensors into disjoint blocks at every party and sum them. The two block inclusions give one cover of the sum. After either placement the two blocks still occupy disjoint rows and columns, so the covered tensor has rank three. The geometric product evaluates the sum at \(3\), whereas the sum of the two geometric cover costs is \(2\sqrt2\). So the arithmetic mean is not multiplicative and the geometric mean violates the cover inequality. Section 4 keeps the geometric mean as a ceiling, restores the cover inequality by an infimum over covers, and recovers multiplicativity with Proposition 1. The example rules out direct averaging of functionals.

*Preserving one wire.* After localization at one old wire, the selection argument directly guarantees equality on that wire. Further equalities can follow, for example when it is the long side of a tight triangle (Section 4, Stage 2), but the other old wires are not covered in general. Designating the product of all old wires turns the one equality into the vanishing of a sum of nonnegative deficits, so every old distance survives.

*Multiplicativity straight from the ceiling.* Submultiplicativity gives \(g(tf)\le g(t)g(f)\) and nothing in the other direction. The localization \(\inf_j g(tf^j)/g(f)^j\) would give the other direction, but it keeps the unit normalized only if \(g(f^j)=g(f)^j\). The sequence \(g(f^j)=2\) for all \(j\ge1\) is submultiplicative, and for it the infimum at the unit is \(\inf_j 2/2^j=0\). So powers have to be regularized first, by the radius of Section 3. In showing that the radius is subadditive over a cover, the expansion of the \(j\)-th power of the cover can be bounded one factor occurrence at a time, and then the prefactors \(C_i\) of the envelopes \(C_ia_i^j\) land inside the base, which becomes \(\sum_iC_ia_i\). Collecting equal factors into powers pays each prefactor once and gives the base \(\sum_ia_i\).

*Independent interpolation.* To subdivide a segment of length \(L\), one could place each interpolated point at the far endpoint independently with the prescribed probability. For positions \(s\le t\) the two placements then disagree with probability \(s+t-2st\). At \(s=1/2\) and \(t=1/2+\epsilon\) this bounds the distance between the two interpolated points by \(L/2\); the shared threshold of Section 4 gives \(\epsilon L\). The independent bound does not shrink with \(\epsilon\), so it certifies no Lipschitz control along the segment, and the mesh of Section 9 has steps of relative size \(1/n^2\). The shared threshold has a second effect: at equal times on different segments it pairs like endpoints only, so the contraction toward the apex of the fan holds in the same price as the radial estimates.

### 15.2 The crossing budget

*Evaluating first.* Set \(X=1\) and flatten the crossing tensor \(\mathbf1_{a=c}\mathbf1_{b=d}\). It is an identity matrix in the cut \(AB\) and a permutation matrix in the cut \(AD\), of rank \(|\alpha||\beta|\) over every field. With logarithmic sizes \(p\) and \(q\) per unit scale, both bridges are charged \(p+q\), and the squared budget is \(2(p+q)^2\) in place of \(2(p^2+q^2)\), an excess of \(4pq\); at \(p=q=1\) it is \(8\) in place of \(4\). Routing each wire separately through the hubs gives the same charges. By the model calculation of Section 2.3 this budget yields nothing beyond the triangle inequality. Polynomial degeneration also extracts one coefficient of a polynomial family [1]. The graph-tensor estimates of [9] concern the asymptotic rank of the evaluated tensor. What is used here is that the degree of a coefficient ties the bounds for two cuts of the same piece.

*Two summands.* The cut bound for a summand is of use only if that summand carries a share of the value of the crossing. The cover inequality guarantees one such summand, of a degree \(\nu_0\) that is not ours to choose. One would like to use the cheapest summand for each cut, of degree \(H\) for \(AB\) and of degree \(0\) for \(AD\), but nothing says that either carries any value. In general, bounds applied to two different summands of degrees \(\nu_{AB}\) and \(\nu_{AD}\) have squared leading charges that sum to \((H-\nu_{AB}+\nu_{AD})/m\), which is within \(H/m\) only when \(\nu_{AD}\le\nu_{AB}\). Applying both bounds to the one selected summand gives \(H/m\) exactly, at the cost of \(\log(H+1)\).

*Counting to the right order.* Suppose one knows only that \(\liminf\log C(E_0)/\sqrt{E_0}\ge c_-\) and \(\log C(E_0)\le c_+\sqrt{E_0}\), with \(0<c_-<c_+\). To reach logarithmic input sizes \(p\) and \(q\) times a common scale, the lower estimate asks for energies \((p/c_-)^2\) and \((q/c_-)^2\) times the square of the scale. The cuts are then charged by the upper estimate, and in units of the scale the squared charges sum to \(2(c_+/c_-)^2(p^2+q^2)\). Interleaving \(m_0\) states at energy \(E_0\) fits at energy \(m_0^2E_0\), and choosing a block near the supremum before letting \(m_0\) grow gives one constant for both sides without evaluating it. The exact asymptotic \(\log C(E_0)\sim\pi\sqrt{E_0/3}\), from Frobenius coordinates and Hardy–Ramanujan [10, 11], would serve as well.

### 15.3 From crossing to curvature

*Stable lengths without crossing.* The Lipschitz bound and the triangle inequality give the stable limit and make \(N\) a seminorm. They give no more: the \(\ell_1\) length on \(\mathbb Z^2\) is such a seminorm, and the example of Section 8 shows the crossing bound rejecting it at a single pair of points. The classical four-point inequalities of CAT(0) geometry cannot be used at this stage, since they hold once curvature is known and curvature is what is being proved.

*Square windows.* The strip estimate has excess at most \(\kappa^2(32R/M+4/R)\) for a strip of length \(M\) and width \(R\). A square window, \(M=R\), leaves \(32\kappa^2\) in the limit. The thin window \(M=R^2\) leaves at most \(36\kappa^2/R\), which tends to zero. The strip belongs to this proof and not to the result. Once (8.2) is available, one shifted pair of points \(P=Mc_++c_-\), \(P'=Mc_-+c_+\) with \(M\equiv2\pmod3\) leads to the same conclusion: for a seminorm the function \(s\mapsto N(sc_++c_-)-sN(c_+)\) is nonincreasing and bounded below, \(\mathcal D_{a,b_0}(P)\) differs from \(f_+\) by a combination of three of its values whose limits cancel, and (8.2) divided by \(M\) at \(\tau=1/(2M)\) tends to \(f_+^2+f_-^2\le(f_+^2+f_-^2)/2+\sigma_0\). This observation is not part of the formal check.

*Absolute values in the fan.* One could bound the horizontal and radial steps of the fan separately and estimate the mixed term of the squared sloped step by its absolute value. In the lower bound of Section 9.2, the term kept after squaring the test against the apex is \(\mathfrak aS\theta\) times the signed increment \(n^2[L_b(i+S)^2-L_b(i)^2]\). An absolute bound for it, from \(|n^2(L_b(i+S)-L_b(i))|\le SD\) and \(L_b\le D+B\), allows a loss of \(2\mathfrak a\theta S^2D(D+B)\). After division by \(\mathfrak aS^2\theta\) this is the constant \(2D(D+B)\), the same size as the defect that has to be shown nonpositive. Likewise the crude horizontal bound \(D^2\) discards the saving \(-\theta D^2\) that comes from averaging \((1-\theta\cdot\text{position})^2\) along the band. The proof keeps both signals: the signed increment telescopes to \(S\Gamma\), and the upper and lower bounds for \(N(1,-1-\mathfrak a)^2\) share their leading term \(\mathfrak a^2\theta^2\varrho_2\). An unmatched \(\varepsilon\mathfrak a^2\) would leave \(\varepsilon\mathfrak a\) after division by \(\mathfrak a\) and defeat the limit. What remains is a defect of at most \([D^2+(D+B)^2+4D(D+B)]/T\), removed by \(T\to\infty\). The Berg–Nikolaev and Ohta–Pichot characterizations of CAT(0) are stated for geodesic spaces and pointwise inequalities [3, 6]; here there are no geodesics at the start and the inequality is obtained for averaged lengths.

*Completing first.* One could take the metric quotient and completion of a price and look for midpoints there. A two-point cut of length one is already complete and has no point at distance \(1/2\) from both ends. Nor would exact half-lengths be enough. In the plane with the \(\ell_1\) metric take \(x=(1,0)\), \(v=(0,1)\), \(m=(0,0)\), \(z=(1,1)\): the two distances to \(m\) are one and the separation is two, but \(d(z,m)^2=4\) while the CN right side is \((1+1)/2-2^2/4=0\). So midpoints are adjoined inside the price class first, the squared inequality is proved for them, and only then is the space completed. The quarter term of the CN inequality does the work in the completion: testing the inequality for one midpoint at another cancels the common half-length and leaves \(2R_0e+4e^2\), which tends to zero with the endpoint error \(e\), whereas routing between two midpoints through endpoints can leave the full separation.

### 15.4 The dichotomy

*Paths, or one cube.* A rank-\(r\) increment is a sum of \(r\) rank-one steps, and the triangle and Cauchy–Schwarz inequalities give \(\mathcal E_r\le r^2\mathcal E_1\). The ordinary rank distance attains this: on \(M_2(\mathbb F_2)\) it has \(\mathcal E_1=1\) and \(\mathcal E_2=4\), where a price has \(\mathcal E_2\le2\mathcal E_1\). The quadrangle inequality applied to one diagonal cube gives the constant one for that cube's own edges and diagonals. Averaging over all translated flags gives the same numerical bound for the rank energies. Whether it is attained is a separate matter, settled by Proposition 8 only under failure of strict contraction. Because the average is of individually nonnegative defects, equality then holds at every basepoint and for every transversal pair, which one cube could not deliver.

*Fourier analysis.* For a price that is the distance of a map into a Hilbert space, Fourier analysis on the group \(\mathbb F_2^{\mu\times\mu}\) bounds \(\mathcal E_\mu\) by \(4(1-2^{-\mu})^2\mathcal E_1\); at \(\mu=4\) the factor is \(225/64<4\), which in the form of the Theorem is \(s=15/8\). This computation was made alongside this paper; it is not published and not part of the checked proof. It needs a Hilbert realization, and a general price is realized in a complete CN space, so it says nothing uniform about the price class. Its consequence for the Theorem is narrow: the Euclidean prices that flatness supplies cannot themselves witness a failure of contraction at size four. It does not show that the two alternatives are compatible for any field.

*Limits without normalization.* Failure of strict contraction gives, for each threshold, a price whose ratio \(\mathcal E_\mu/\mathcal E_1\) exceeds it. Scaling a price by \(\lambda\) scales both energies by \(\lambda^2\) and leaves the ratio alone, so such a sequence may shrink to the zero price, where the ratio reads \(0/0\). Dividing by \(\sqrt{\mathcal E_1}\) fixes \(\mathcal E_1=1\), and then every distance is at most \(\mu\sqrt{c_\mu}=\mu\,2^{\mu^2/2}(2^\mu-1)\), since \(c_\mu=2^{\mu^2}(2^\mu-1)^2\) samples enter the rank-one average. On this compact slice one could equally maximize the ratio outright: a maximum below \(\mu\) would furnish a contracting constant, the larger of one and its square root. Strassen's compactness theorem concerns the spectral functionals themselves [1]; the limit here is taken in a bounded closed slice of prices.

*Reading a right angle off one square.* Equality of the four squared sides with the two squared diagonals holds in every Euclidean parallelogram. With unit sides at inner product \(1/2\) the squared diagonals are \(3\) and \(1\), the sum is \(4\), and the mixed term is \(1/2\) at one vertex and \(-1/2\) at the next. Equality in one square, with equal opposite sides, therefore leaves the mixed term free. Nor can triple additivity compare two arbitrary rank-one directions: \(E_{11}\) and \(E_{12}\) share a column line, although each is transversal to \(E_{33}\). The exchange moves of Proposition 9 connect them, and translation by two directions followed by reflection in their sum against a third gives \(2\lambda=-2\lambda\). Weston's hypercube criterion is a rigidity statement of the same kind in a normed space, with a linear copy of \(\ell_1^n\) as conclusion [13]; it is an analogy and not a tool here.

*Filling by completion or by routing.* The vertex set of the cube is finite, hence complete, with smallest positive distance one; completing it adds nothing. Choosing a segment on each edge fixes distances along that segment only. For two unit fibers at parameters \(s_1,t_1\) with transverse distance \(\delta\), routing through the lower face gives \(s_1+t_1+\delta\) and through the upper face \(2-s_1-t_1+\delta\); at \(s_1=t_1=1/2\) both are \(\delta+1\) where \(\delta\) is required. The rectangle identity gives \(d(a,b)^2=\delta^2+(s_1-t_1)^2\) exactly, and its output is the input of the next coordinate. The generalized Kirszbraun theorem would supply a nonexpanding filling [14], which bounds the new distances from above only. The flat quadrilateral theorem is the classical statement closest to the rectangle identity [2].

### 15.5 The costs side by side

| Step | Shorter route | What it certifies | What the proof needs |
| --- | --- | --- | --- |
| Extension (Section 4) | arithmetic or geometric mean of functionals | \(2\) against \(9/4\); \(3\) against \(2\sqrt2\) | a multiplicative functional obeying the cover inequality |
| Selection (Section 3) | localize without regularizing powers | value \(0\) at the unit | value \(1\) at the unit |
| Selection (Section 3) | charge a prefactor at each occurrence | base \(\sum_iC_ia_i\) | base \(\sum_ia_i\) |
| Subdivision (Section 4) | independent placements | \(L/2\) | \(\epsilon L\) |
| Crossing (Sections 5, 7) | evaluate, then cut | \(2(p+q)^2\) | \(2(p^2+q^2)\) |
| Counting (Section 6) | two constants \(0<c_-<c_+\) | \(2(c_+/c_-)^2(p^2+q^2)\) | \(2(p^2+q^2)\) |
| Stable lengths (Section 8) | metric axioms and the Lipschitz bound only | a seminorm; \(\ell_1\) has \(8\) against \(4\) | the parallelogram law |
| Strip (Section 8) | square window \(M=R\) | excess \(32\kappa^2\) | excess \(36\kappa^2/R\) at \(M=R^2\) |
| Fan (Section 9) | absolute value of the mixed term | loss \(2D(D+B)\) | defect at most a constant over \(T\) |
| Realization (Section 9) | complete first | no midpoint; \(4\le0\) | midpoints satisfying CN before completion |
| Rank bound (Section 11) | paths | \(r^2\mathcal E_1\) | \(r\mathcal E_1\) |
| Extremizer (Section 11) | limit without normalizing | the zero price | \(\mathcal E_1=1\), \(\mathcal E_\mu=\mu\) |
| Rigidity (Section 13) | one square | mixed term \(\pm1/2\) | mixed term \(0\) |
| Cube (Section 14) | route through a face | \(\delta+1\) | \(\delta\) |

## 16. What the theorem is for

### 16.1 The use

The theorem was proved as one step of a larger argument, and what can be said here about that argument is limited to what has been checked.

An earlier short paper on this theorem states that either hypothesis suffices for the corresponding circuit lower bound [15]. The fact check that accompanies that paper confirms that the inclusive disjunction suffices for both circuit arguments, and that the Hamiltonian-cycle proof eliminates the disjunction directly, as does the permanent proof in characteristic different from two [15]. So the larger argument uses the theorem as a case distinction and never needs to know which case holds. That agrees with the shape of the statement: an inclusive disjunction, with no attempt to decide it.

We have not examined the circuit arguments. The material checked for this paper does not contain them, and within it nothing uses the Theorem. Nothing in this paper should be read as support for the conclusions of the larger argument. The earlier paper says of itself that no human has checked its English argument, and reports that no human mathematician has checked the source proof; its fact check likewise records that the prose has received no human review [15].

### 16.2 Where the hypotheses come from

The Theorem has one hypothesis, that \(K\) is a field, and no earlier result has to supply it: the field is a parameter. It enters in one way, through the tensors and local linear maps that define a price over \(K\). The test matrices have entries in \(\mathbb F_2\) whatever \(K\) is.

The conditions inside the second alternative are shaped by the proof, which uses them only when that alternative fails. The strict inequality \(s^2<\mu\) is essential: every price satisfies \(\mathcal E_\mu\le\mu\mathcal E_1\), so \(s=\sqrt\mu\) would make the second alternative automatic. Failure is applied at the thresholds \(s^2=\mu-1/(n+1)\), which satisfy \(s\ge1\) because \(\mu\ge2\); it yields prices with \(\mathcal E_\mu>s^2\mathcal E_1\), which are normalized to \(\mathcal E_1=1\) and passed to a limit with \(\mathcal E_\mu=\mu\).

In the first alternative the dimension \(k\), the finite label set and the map \(E\) enter through the choice \(\mu=k+3\). The inequality \(k\le\mu\) lets the configuration be padded by zero coordinates, \(\mu\ge3\) supplies the third diagonal direction that cancels the mixed term, and finiteness gives the coordinate bound \(R_1\). Any \(\mu\ge\max(3,k)\) would do. The price property comes from pulling back and rescaling the filled cube in a complete CN space whose distance is a price.

### 16.3 Beside the classical arguments

The second half of the proof has the logical form of the classical dichotomy of Bourgain, Milman and Wolfson: a nontrivial inequality, or containment of cubes [7]. Its own sequence is a comparison of two averages of squared distances, the failure of a uniform improvement, a normalization that exposes saturation, and rigidity at saturation that recovers a cube. On the diagonal matrices the pairs compared are the edges and antipodes of a cube. Three points of comparison follow.

- The comparison is linear in the rank and comes from the quadrangle inequality of a CN space, through the additive splitting of ranks \(i+j\). Its model is the constant-one form of Enflo's cube inequality in CAT(0) spaces [3, 5, 6]. We found no source for an inequality of this type indexed by matrix rank over \(\mathbb F_2\). The average is over the whole matrix space and all translated flags, which is what makes every transversal square an equality case at saturation.
- The classical works share the logical form but do not extract normalized extremizers [7]. Here the contracting alternative asks for one strict improvement at one size; its failure gives witnesses arbitrarily close to the bound at every size, and compactness of normalized prices on the finite set \(\mathcal M_\mu\) attains the bound. The thresholds \(\mu-1/(n+1)\) and the size \(k+3\) are conveniences.
- The classical conclusion is a family of almost isometric Hamming cubes [7]. Here equality in every transversal square, the exchange moves and the third direction give the square root of rank on all pairs exactly, and the cube is then filled exactly. The classical statement closest to the filling step is the flat quadrilateral theorem [2].

The first half has a different kind of neighbour. Gromov's question, as recorded in Bačák's survey, asks which finite metric spaces embed in Hadamard spaces, that is, complete CAT(0) spaces [3, Problem 2.8]. Proposition 7 shows that every price on a finite set does, once points at distance zero are identified, and adds a condition the question does not have: the distance of the ambient space must again be a price. That condition is what the cube filling of Section 14 needs, and it is why the midpoints are adjoined inside the price class before anything is completed. The Berg–Nikolaev and Ohta–Pichot characterizations of CAT(0) cited in this paper assume a geodesic space [3, 4, 6]; Section 9 has to produce the midpoints as well as the inequality.

On the tensor side the neighbours are Strassen's spectral theorem with its compactness statement [1] and Vrana's extension and localization results [8]. The proof uses neither as a tool. Its selection (Proposition 1) is carried out below a prescribed gauge, and its compactness (Proposition 8) is that of a bounded slice of prices on a finite set.

### 16.4 What is left open

The proof decides nothing about a particular field. It splits on whether strict contraction holds; if it does, it returns that case as it stands, with no value of \(\mu\) or \(s\); if it does not, it derives flatness. So for no field does the paper say which alternative holds.

Nor does it show that the alternatives exclude one another, or that they are compatible. The Fourier computation of Section 15.4 says only this much: Euclidean prices on \(M_4(\mathbb F_2)\) satisfy the contraction inequality with \(s=15/8\) (squared factor \(225/64\)), so the prices that flatness supplies cannot themselves witness a failure of contraction at that size.

The flat branch is not constructive. The saturated price is a limit point given by compactness, and the extension of Proposition 2 to infinite sets uses an ultrafilter. The proof names no explicit spectral functional over a general field other than matrix rank.

## Sources and checking

A proof assistant checked the field alternative and its supporting results, including the integral two-cut decomposition, the crossing inequality, the midpoint inequality, complete price realization, rank saturation, and cube filling. It also checked the four-point comparisons and the opposite-side equality consequence from CN. In the numbering of this paper, the checked statements include the Theorem, Propositions 1 to 11, and the two four-point inequalities of Section 10 with the opposite-side consequence of equality in the quadrangle inequality. In Proposition 4 the formal proof records the uniform upper bound with the constant ten; the constant six of Section 6 comes from the intermediate count of subsets, and the argument needs only some finite constant. A separate check of the assumptions on which the formal proof of the Theorem rests was completed and found only the standard ones. The checks recorded for this paper do not include an assumption check on any chain of results leading from the Theorem to a further statement, and the checked material contains no statement that uses the Theorem (Section 16.1).

The following are outside the formal check.

- As explained in Notation, attributions, comparisons and background results from other work either cite their source or carry †. None of these was checked formally.
- Worked examples, illustrations, and remarks explaining why an alternative construction or a cruder estimate would fail are informal. This includes all of Section 15, the comparison of the \(\ell_1\) and Euclidean lengths in Section 8, and the Fourier computation quoted in Sections 15.4 and 16.4, which is unpublished.
- The proof assistant checked formal statements and proofs, and not this text. Where the text describes an object differently from the formal proof it says so: the points along a segment are obtained by minimization, and the dyadic description in Section 10 is only a bridge to the usual terminology.
- The derivation of the determinant and the smallest case at the head of Section 5, the model calculation and the two-sided bound for the midpoint in Section 2.3, and the remark on a single shifted pair of points in Section 15.3 are motivation. They were verified for this paper by hand or by direct computation, and they are not part of the formal check.
- The use of the theorem described in Section 16.1 rests on [15] and its fact check, and on nothing checked for this paper.

The comparison with the literature was a search and not a survey. A statement that something was not found means that it was not found in that search. Several comparisons rest on secondary sources: the Berg–Nikolaev results are cited through [4] and [3], the extension theorem of Lang and Schroeder through [14], and the argument of Bourgain, Milman and Wolfson through [7]. The Jordan–von Neumann criterion and Rankin's method are named as standard results without a pinpoint. No historical source was found for the normalization of the finite Meixner orthogonality relation of Section 5, which is proved in full there. The statement in Section 15.1 that Euclidean metrics are combinations of cut metrics is from memory.

## References

1. M. Christandl, P. Vrana and J. Zuiddam, *Universal points in the asymptotic spectrum of tensors*, Journal of the American Mathematical Society 36 (2023), 31–79, doi:10.1090/jams/996; locations as numbered in arXiv:1709.07851v3 (2018): abstract, §1.1, p. 4, Theorem 1.1 and Remark 1.2
2. M. R. Bridson and A. Haefliger, *Metric Spaces of Non-Positive Curvature*, Grundlehren der mathematischen Wissenschaften 319, Springer-Verlag, Berlin Heidelberg (1999), ISBN 3-540-64324-9, Exercise II.1.9(1)(c), p. 163, and Theorem II.2.11, p. 181
3. M. Bačák, *Old and new challenges in Hadamard spaces*, arXiv preprint arXiv:1807.01355v2 (2018), inequality (1), p. 2; §2.2, inequality (6), p. 4; Corollary 2.5, p. 5; Definition 3.15 and inequality (15), p. 12
4. I. D. Berg and I. G. Nikolaev, *A K-quadrilateral cosine characterization of Aleksandrov spaces of curvature bounded above*, arXiv preprint arXiv:1512.01736v1 (2015), pp. 1–2 and 5–6
5. P. Enflo, *On the nonexistence of uniform homeomorphisms between Lₚ-spaces*, Arkiv för Matematik 8 (1970), 103–105, doi:10.1007/BF02589549, inequality (1), p. 103, and Theorem 2.1, p. 104
6. S. Ohta and M. Pichot, *A note on Markov type constants*, Archiv der Mathematik 92 (2009), 80–88, doi:10.1007/s00013-008-2672-2; Proposition 2.2 as numbered on p. 3 of the Kyoto University preprint version, https://www.math.kyoto-u.ac.jp/preprint/2007/16ohta.pdf
7. M. Mendel, *Metric dichotomies*, in G. Arzhantseva and A. Valette (eds.), *Limits of graphs in group theory and computer science*, EPFL Press (2009); locations as numbered in arXiv:0710.1994v3 (2008): §4.1, Theorem 3 and footnote 2
8. P. Vrana, *A generalization of Strassen's spectral theorem*, arXiv preprint arXiv:2003.14176v1 (2020), Lemma 3.5 and Proposition 3.9
9. M. Christandl, P. Vrana and J. Zuiddam, *Asymptotic tensor rank of graph tensors: beyond matrix multiplication*, Computational Complexity 28 (2019), 57–111, doi:10.1007/s00037-018-0172-8; abstract as given at arXiv:1609.07476
10. G. Frobenius, *Über die Charaktere der symmetrischen Gruppe*, Sitzungsberichte der Königlich Preussischen Akademie der Wissenschaften zu Berlin (1900), 516–534, §4, equations (5)–(7), pp. 523–524; digitized offprint doi:10.3931/e-rara-18862
11. G. H. Hardy and S. Ramanujan, *Asymptotic formulæ in combinatory analysis*, Proceedings of the London Mathematical Society (2) 17 (1918), 75–115, doi:10.1112/plms/s2-17.1.75, equations (1.36) and (1.41), p. 79
12. M. Deza and M. Laurent, *Geometry of Cuts and Metrics*, Algorithms and Combinatorics, Springer, Berlin Heidelberg (1997), doi:10.1007/978-3-642-04295-9; §4.2, Proposition 4.2.1 and proof of Proposition 4.2.2 as numbered on pp. 39–40 of the authors' manuscript dated 19 November 1996, https://convexoptimization.com/TOOLS/cutbook.pdf
13. A. Weston, *On locating isometric ℓ₁⁽ⁿ⁾*, Canadian Mathematical Bulletin 44 (2001), no. 3, 370–375, doi:10.4153/CMB-2001-037-5, abstract
14. S. Alexander, V. Kapovitch and A. Petrunin, *Alexandrov meets Kirszbraun*, Proceedings of the 17th Gökova Geometry-Topology Conference (2010), 88–109, arXiv:1012.5636; abstract and Theorem 5.1, p. 9, as numbered in the author-hosted version https://www.math.toronto.edu/vtk/kiszbraun-gokova.pdf
15. *Every field is flat or contracting*, the D.2 companion to *VP ≠ VNP over every field*, Version 1 (2026-12-01), abstract and Theorem 1; and its fact check, Version 1 (2026-12-01), entry "Abstract and Theorem 1"
