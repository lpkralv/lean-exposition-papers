# Wire prices: a Euclidean or contracting alternative

> **Exposition only.** The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Comparisons with earlier work concern the source argument and make no claim of priority. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

A spectral point assigns a multiplicative cost to a tensor network. Applying it to a wire and taking a logarithm turns that cost into a pseudometric distance between two legs. Tables of such distances, their nonnegative multiples and their limits are called prices here, and the question is which geometries prices can realize. The answer is an alternative that holds over every tensor field. Either every finite Euclidean configuration is a price, or the prices on one binary rank graph, with adjacency defined by rank-one differences, satisfy a uniform strict improvement of a root-mean-square distance bound that all prices obey.

The first part puts each price table inside a complete metric space whose distance is still a price. The construction uses two ways to route the same crossing of tensor wires. An integral decomposition controls the two routings of one crossing coefficient by a shared quadratic budget. This gives the quadratic bound needed for the squared midpoint inequality.

The midpoint inequality bounds the mean squared distance between binary matrices that differ by a full-rank matrix by \(\mu\) times the rank-one mean at matrix size \(\mu\). A strict improvement at any one size would constrain every price on that graph. If no size admits a uniform improvement, compactness gives a price at each size \(\mu\ge2\) with rank-one mean square one and full-rank mean square \(\mu\). At sizes three and higher, equality determines every squared distance in such a table. On diagonal matrices the resulting distances give a Euclidean cube, and interpolation in the complete space fills the cube without leaving the class of prices.

## Setting and statement

The definitions below specify the class of distance tables tested by both branches. The tensor field \(K\) supplies the scalars for the tensors and the linear restrictions. The integral crossing identity specializes over \(K\) without division.



A tensor over \(K\) on a finite leg set \(I\) has a finite coordinate space on each leg. The unit tensor \(1\) has one coordinate on every leg and its single entry is \(1\). Restriction means application of a linear map on each leg. A finite family \(T_j\) covers \(T\) if its local restrictions sum entrywise to the target tensor. Products of tensors group the product coordinates at each leg. A spectral point in this presentation is a function \(F\) with
\[
F(T)\ge0,\qquad F(1)=1,\qquad F(TS)=F(T)F(S),\qquad
F(T)\le\sum_jF(T_j)\quad\text{for every cover of }T.
\]
The cover version combines restriction monotonicity with the sum bound. For nonempty leg sets, the cover can equivalently be expressed as a restriction from the block direct sum. Here the cover bound is the axiom for sums. A restriction-monotone functional additive on block direct sums satisfies the cover bound because restriction from the block direct sum bounds the target by the functional’s value on that sum. The additive convention is used by [Christandl et al.](https://arxiv.org/abs/1709.07851v3). Under the cover convention, \(F^\alpha\) is again a point for \(0<\alpha\le1\), by subadditivity of the power function.

The wire \(W_n(i,j)\) is the tensor with two \(n\)-valued indices required to agree, placed at \(i,j\), and with one-dimensional spaces elsewhere. Placing both ends at one leg groups the two indices there. Write
\[
e_F(i,j)=\log_2 F(W_2(i,j)),\qquad
\mathcal P_K(I)=\overline{\{c e_F:c\ge0,\ F\text{ spectral on }I\}}.
\]
A table \(d\) on any set is a **price** if every pullback along a map from a finite set \(I\) belongs to \(\mathcal P_K(I)\). Prices are pseudometrics, so two distinct labels may have distance zero. For finite \(I\) the closure is entrywise. This usage includes scaled and limiting tables, while an unscaled spectral wire table uses one \(F\) and has entries in \([0,1]\).

Reindexing by a map \(\pi\) of finite label sets pulls back these tables, including when labels are repeated. Grouping the legs with the same image gives
\[
e_{F\circ\mathrm{push}_\pi}(i,j)=e_F(\pi i,\pi j).
\]
Grouping preserves units and composes along successive maps. Pullback is continuous on finite tables and hence preserves their entrywise closures. On any fixed finite label set the prices with specified finite coordinate bounds form a closed subset of the product of those intervals and are compact.

For example, the rank of a matrix obtained by flattening a tensor across a partition of its labels into two parts is a spectral functional. Matrix rank is multiplicative on Kronecker products, monotone under restrictions, and subadditive under covers. Across a cut the size-two wire has rank two, and on the same side it has rank one. The wire logarithm therefore gives the unit cut price.

For natural numbers \(k,\mu,r\), with \(k\) the Euclidean dimension and \(\mu\) the matrix size, put \(\mathcal M_\mu=\operatorname{Mat}_{\mu\times\mu}(\mathbb F_2)\), irrespective of \(K\). For \(0\le r\le\mu\) let
\[
M_r(d)=\mathbb E_{a,U} d(a,a+U)^2,
\]
with independent uniform \(a\in\mathcal M_\mu\) and uniform rank-\(r\) increment \(U\), and set \(M_r(d)=0\) for \(r>\mu\). Rank-one adjacency gives the binary rank graph. Its graph distance counts steps in the graph, while a price is a distance table on the same labels.

Flatness means that every finite Euclidean distance table is a price. For the contraction branch, every price satisfies \(M_\mu\le\mu M_1\) by Proposition 5a. The factor \(\sqrt\mu\) therefore always works. The assertion asks for a smaller factor at one matrix size, with the same factor valid for every price at that size.

The two assertions are
\[
\begin{aligned}
\mathrm{Flat}(K)&:\quad
  \forall k\ge0,\ \forall V\text{ finite},\ \forall E:V\to\mathbb R^k,\quad
    (v,v')\mapsto\|E(v)-E(v')\|_2\text{ is a price},\\
\mathrm{Contracting}(K)&:\quad
  \exists \mu\ge2,\ \exists s\in\mathbb R,\quad
  1\le s,\quad s^2<\mu,\quad
  \forall d\text{ a price on }\mathcal M_\mu,\quad
       \sqrt{M_\mu(d)}\le s\sqrt{M_1(d)}.
\end{aligned}
\]

> **Theorem.** For every field \(K\), \(\mathrm{Flat}(K)\lor\mathrm{Contracting}(K)\).

The field \(K\) determines the scalars of the tensors on which spectral points are evaluated, and hence which tables are prices. The matrices in \(\mathrm{Contracting}(K)\) are binary for every \(K\), and the crossing identity of Proposition 2a has integer coefficients, so any field can be used.

The condition \(1\le s\) costs nothing, because a bound with a smaller factor also holds with \(s=1\), and \(\mu\ge2\) excludes only the sizes \(\mu\le1\), where no admissible \(s\) exists. When this improvement fails at every size, the extremal prices of Proposition 5b at size \(k+3\) give the Euclidean tables of dimension \(k\) required by \(\mathrm{Flat}(K)\). For \(\mu\ge2\), the trial factors \(\sqrt{\mu-1/(n+1)}\), \(n\ge0\), are admissible and approach the baseline from below.

The proof is organized around one further notion. A *complete CN space* is a complete metric space in which each \(x,v\) admits a midpoint \(m\) satisfying the Bruhat–Tits midpoint inequality†
\[
d(z,m)^2\le\tfrac12(d(z,x)^2+d(z,v)^2)-\tfrac14d(x,v)^2
\quad\text{for all }z.
\]
The inequality gives nonpositive curvature in the CAT(0) triangle-comparison sense, and a complete CAT(0) space is also called a Hadamard space†.

## Notation

| Symbol | Meaning |
| --- | --- |
| \(K\) | Tensor field |
| \(d\) | Price or the metric of its price host |
| \(F\) | Spectral point when evaluated on tensors |
| \(W_n(i,j)\), \(e_F\) | Size-\(n\) wire and its calibrated spectral exponent |
| \(\mathcal P_K(I)\) | Closed set of scaled spectral wire tables on finite \(I\) |
| \(\mathcal M_\mu\), \(M_r\) | Binary square matrices and the rank-\(r\) mean square |
| CN | The midpoint inequality displayed after the Theorem |
| \(m\) | A midpoint in metric comparisons |
| \(m_X\) | \(X^2-1\) in the crossing determinant |
| \(\mathsf C\) | An inserted word in the crossing determinant |
| \(U\) | A matrix increment in the rank argument. In the determinant it labels an off-diagonal block. |
| \(h_0\), \(b_z\) | Half the fan base length and the distance from its midpoint to the test point |
| \(a_{\rm sh}\), \(q_{\rm fan}\) | Shear slope and squared homogeneous length of the sheared step |
| \(L\), \(N\) | Root-mean-square length and its homogeneous limit in Proposition 3 |

A sentence citing a source reports that work and is outside the formal check. A dagger † marks an uncited attribution or comparison with other work. Examples, illustrations, failed shortcuts and motivation are informal and carry no mark. Sources and checking gives the full scope.



## Proof outline

The question is whether prices can realize every finite Euclidean configuration, or whether they all satisfy a strict contraction test. The classical cube dichotomy suggests comparing diagonals with edges and examining equality. For \(0\le r\le\mu\), a path of \(r\) rank-one steps gives \(M_r\le r^2M_1\) for every pseudometric on the rank graph. The ordinary rank distance attains this bound. It assigns length \(1\) to each rank-one step and length \(r\) to each rank-\(r\) difference. The linear bound \(M_r\le rM_1\) comes from curvature. In a CAT(0) space the squared midpoint inequality gives a four-point comparison. It bounds the sum of squared diagonals by the sum of squared sides. Averaging this bound over binary matrix frames yields subadditivity in rank.

On a square, each coordinate cut pulls back the two-point price given by a wire rank. Their sum assigns length one to each side and length two to each diagonal. The squared diagonals sum to eight and the squared sides to four, so the sum violates the four-point comparison (Comparison 1). Thus prices fail to be closed under addition. The proof constructs Euclidean configurations inside the price class from equality in the rank bound, using three ingredients.

1. **Curvature.** A price table is given on its existing labels, which may contain no midpoint of two chosen points. A midpoint inequality therefore needs both new labels and a bound on their distances.
2. **Realization inside the price class.** The completed space must carry a price on all its labels. That makes the interpolated Euclidean distances prices by pullback.
3. **Exactness.** Approximate cube vertices give no exact distances between interior points. Attainment, rigidity and interpolation recover those distances from equality in the linear bound.

Part I realizes each price by distances in a complete CN space, called its host. Section 2 gives a joint routing of two crossing wires whose squared cost improves on direct routing. Section 3 averages that estimate to obtain a parallelogram law. Section 4 uses the law on coupled subdivisions of two segments meeting at a midpoint, derives the squared midpoint inequality and completes the extended space. Its metric is still a price.

The coupled subdivisions come from Section 1. The geometric mean of the spectral values for the placements bounds new distances by averages after taking logs. The cover envelope restores the cover inequality by taking an infimum of total costs over finite covers. Localizing at the product of the old wires, by adjoining its powers and dividing out their known values, protects that product when Lemma 1b selects a multiplicative gauge below the envelope. Each old wire value can only decrease, so keeping the product fixes every old distance.

The start of Part II derives three comparisons from the host's midpoint inequality. Section 5 averages the first comparison over squares of binary matrices. Addition and subtraction agree in the binary field, so both diagonals sample the same rank class. Section 6 uses the segment and four-point comparisons to fill the cube.

Sections 1–4 and the rank bound in Proposition 5a hold over every tensor field \(K\) without a contraction hypothesis. If the uniform strict improvement holds at some size, that size and its contraction factor give \(\mathrm{Contracting}(K)\). Otherwise, for a finite configuration in \(\mathbb R^k\), take \(\mu=k+3\). Proposition 5b gives a price attaining the rank bound at that size, and Proposition 5c identifies its squared distances with rank by comparing different decompositions of the same increment. The diagonal matrices give the cube vertices. Proposition 4b preserves these distances in a complete price space, and Proposition 6 fills the cube there. Scaling and pulling the resulting price back in the proof of the theorem gives \(\mathrm{Flat}(K)\). The size-three calculation below follows this argument from the rank bound to a realized triangle.

### Deriving curvature from wire prices

**Obtain the quadratic budget.** Section 2 considers two crossing wires, from \(x\) to \(v\) and from \(y\) to \(u\). Write \(a,b,c,d\) for the wire labels at \(x,y,v,u\), respectively, as in Section 2. The cuts \(ab|cd\) and \(ad|bc\) give the bridges indexed by \(AB\) and \(AD\). In each cut, the two endpoints on one side route through a shared junction, called a hub. A bridge joins the two hubs. Direct routing sends both wires across each bridge, so logarithmic sizes \(p,q\) cost \(2(p+q)^2\) in the sum of squared bridge charges. Proposition 2 lowers the upper bound by \(4pq\). The squares enter when Young’s inequality† completes the bridge products and when Cauchy–Schwarz† passes the estimate to averaged lengths.

The proof writes the crossing as a sum of \(H+1\) integer tensors, the coefficients of a determinant in \(X\). A wire label is a pair of equal-size finite subsets, with an energy contribution \(2i+1\) for each entry \(i\) in either subset. Write \(C(E)\) for the number of labels of energy at most \(E\). Write \(e_1,e_2\) for the exact energy of each label in the first and second alphabets, respectively. Evaluating at \(X=1\) gives
\[
[a=c][b=d]=\sum_{\nu=0}^{H}\Psi_\nu(a,b,c,d),\qquad H=2(e_1+e_2).
\]
Proposition 2a bounds the number of separated products needed to express one coefficient across each cut. Across cut \(AB\), reciprocity gives the upper bound \((H-\nu+1)C(H-\nu)\). It replaces \(X\) by \(1/X\) and multiplies by \(X^H\), exchanging the two inserted words for \(b,d\) and sending degree \(\nu\) to \(H-\nu\). Across cut \(AD\), the coefficient's own degree gives \((\nu+1)C(\nu)\).

The two cuts share one degree budget because \((H-\nu)+\nu=H\) for every coefficient. Proposition 2b turns that identity into a budget for squared logarithmic cut sizes. The count has \(\log C(E)\sim\kappa\sqrt E\). The same \(\kappa\) sets the alphabet sizes and bounds the two split sizes, so it cancels in the normalization. In the energy units used in Proposition 2b, the two alphabet ceilings are \(p^2\) and \(q^2\), and the determinant degree has ceiling \(2(p^2+q^2)\). The sum of the two normalized squared cut bounds therefore has limiting upper bound \(2(p^2+q^2)\).

The normalized logarithms of the alphabet sizes approach \(p,q\) as the energy scale grows. For each spectral point the cover inequality selects one coefficient whose spectral value is at least that of the crossing divided by the number of coefficients. The logarithm of that number is negligible on the common scale. Both cut bounds apply to the selected coefficient. Let \(P_\times\) be the cost of the two original connections, \(C_{AB},C_{AD}\) the costs of the four arms in the \(AB\) and \(AD\) routings, and \(h_{AB},h_{AD}\) their bridge distances. The quantities \(r_{AB},r_{AD}\) are limiting upper bounds on the normalized logarithmic split sizes across those cuts. The selection penalty and size errors vanish in the limit, giving
\[
P_\times\le C_{AB}+r_{AB}h_{AB},\qquad P_\times\le C_{AD}+r_{AD}h_{AD},\qquad r_{AB}^2+r_{AD}^2\le2(p^2+q^2).
\]
After the vanishing errors are removed, Young’s inequality† puts the shared budget into the form
\[
2P_\times\le C_{AB}+C_{AD}+\tau(p^2+q^2)+\frac{h_{AB}^2+h_{AD}^2}{2\tau}\quad(\tau>0).\tag{1}
\]
Section 2 uses Lemma 1a, the wire power law \(F(W_L(i,j))=L^{e_F(i,j)}\) to turn a cut with \(L\) terms into the bridge charge \(e_F(i,j)\log L\). It derives both inequalities and works the determinant for two-letter alphabets.

**Why the budget gives a parallelogram.** From here through the lattice calculation, \(a_0,b_0\) are displacement vectors. Suppose the two bridge inequalities hold for the distance from a smooth norm \(N\). Put \(c=a_0+b_0\), \(e=a_0-b_0\), and \(U_{\rm norm}=N(a_0)^2+N(b_0)^2\). At a large scale \(M\), take the long wires from \(P=Mc\) to \(-P\) and from \(Q=Me\) to \(-Q\). Put the hubs at \(\pm a_0\) and \(\pm b_0\) in the two routings. The two signed differences are
\[
\Delta_{b_0}(P)=2N(P)-N(P-a_0)-N(P-b_0),\qquad
\Delta_{-b_0}(Q)=2N(Q)-N(Q-a_0)-N(Q+b_0).
\]
Add the two hub inequalities and divide by two, using the symmetry of the hub distances. For rates \(p,q\) this gives
\[
p\Delta_{b_0}(P)+q\Delta_{-b_0}(Q)\le r_{AB}N(a_0)+r_{AD}N(b_0)
\le\sqrt{2(p^2+q^2)\,U_{\rm norm}}.\tag{2}
\]
The second inequality is Cauchy–Schwarz† and the joint bridge budget. Choose \(p=N(c)\) and \(q=N(e)\). For \(c\ne0\), the first difference tends as \(M\) grows to the derivative of \(N\) at \(c\) in direction \(c\), namely \(N(c)\). For \(e\ne0\), the second tends to \(N(e)\) by the same argument. If a direction is zero, its weight vanishes. Squaring gives \(F_0\le2U_{\rm norm}\) for \(F_0=N(c)^2+N(e)^2\); the case \(F_0=0\) is immediate. Applying this to \(c,e\) gives the reverse \(F_0\ge2U_{\rm norm}\). With direct routing, \(r_{AB}=r_{AD}=p+q\) and the calculation gives only \(pN(c)+qN(e)\le(p+q)(N(a_0)+N(b_0))\), the triangle bound.

A price need not come from a norm. Instead, Section 3 averages squared lengths of the same displacement over a rectangular lattice of price labels. Section 4 will supply those labels by placing a lattice on the fan. To pass the crossing estimate to these averaged lengths, Section 3 takes the long distances as the weights. Cauchy–Schwarz† passes the square-completed comparison to root-mean-square lengths on the lattice and then to their homogeneous long-step limits. For a strip of points \(P_i=Mc+ie\), pair the increments at \(P_i\) and \(P_i-a_0\). With \(\delta_i=N(P_i-a_0)-N(P_i-2a_0)\), the identity is
\[
\Delta_{b_0}(P_i)+\Delta_{b_0}(P_i-a_0)
=2[N(P_i)-N(P_i-c)]+\delta_i-\delta_{i+1}.
\]
Convexity along rays bounds the first difference. In the sum over \(i\), only the two endpoint terms of the \(\delta_i\) sum remain. This replaces differentiation of the limiting length.

**Use the fan to measure curvature.** Let \(h_0\) be half the distance between the endpoints \(x_+,x_-\). For a test point \(z\), write \(G\) for the distance squared from the midpoint \(m\) to \(z\) minus the mean of the two endpoint squares. The target is \(G\le-h_0^2\). Subdivide the two halves of the base and draw rays from their subdivision points to \(z\). A common random threshold couples the placements at each radial level.

Three steps supply the comparison. A fixed-level step moves along the base and is shorter at levels nearer \(z\). A radial step moves along one ray, so its length is given by the distance of its base point from \(z\). The traverse advances along the base and one step up a ray. The two traverses start near opposite endpoints and meet on the midpoint ray. Their total length has limiting lower bound \(2h_0\) as the lattice mesh tends to zero.

Section 4 represents the fan by a band of width \(n\). A point \((i,k)\) has base index \(i\), transverse index \(k\) and radial index \(j=i+k+n\). The offset \(n\) leaves room to lower the radial index. The fixed-level, radial and traverse directions are \((1,-1)\), \((0,1)\) and \((1,0)\), respectively. Put \(q_{\rm fan}(a_{\rm sh})=N(1,-1-a_{\rm sh})^2\) for the squared limiting length of the step with integer shear slope \(a_{\rm sh}\). The parallelogram law gives
\[
q_{\rm fan}(a_{\rm sh})
=q_{\rm fan}(0)+a_{\rm sh}[q_{\rm fan}(0)+N(0,1)^2-q_{\rm fan}(-1)]
 +a_{\rm sh}^2N(0,1)^2.
\]
Let \(\theta\) be the ratio of the radial to the horizontal mesh and \(\Lambda\) the mean square of the base distances to \(z\). At radial fraction \(\theta t\), coupled placements contract the fixed-level base step by \(1-\theta t\). Averaging its square as \(t\) ranges uniformly over \([0,1]\) gives \(1-\theta+\theta^2/3\), and the proof uses the upper bound \(1-\theta+\theta^2\). Along a ray, one radial step has length \(\theta\) times its base distance to \(z\), in the rescaled lattice. For the traverse, root-mean-square length bounds signed mean change, so the limiting lower bound on the traverses gives the third inequality:
\[
q_{\rm fan}(0)\le h_0^2(1-\theta+\theta^2),\qquad
N(0,1)^2\le\theta^2\Lambda,\qquad
q_{\rm fan}(-1)\ge h_0^2.\tag{3}
\]
Thus the upper bound has slope \(a_{\rm sh}[-\theta h_0^2+O(\theta^2)]\) and quadratic term \(a_{\rm sh}^2\theta^2\Lambda\). The reverse triangle inequality makes the length of each sheared step at least the absolute change in its distance to \(z\). Squaring keeps a signed cross term, which telescopes along the base branches. This gives \(q_{\rm fan}(a_{\rm sh})\ge a_{\rm sh}^2\theta^2\Lambda+a_{\rm sh}[\theta G-O(\theta^2)]\). Cancel the quadratic terms, divide by \(a_{\rm sh}\) and let \(a_{\rm sh}\) tend to infinity. Then divide by \(\theta\) and refine the radial mesh to get \(G\le-h_0^2\). This is the midpoint inequality. Section 4 iterates midpoint extension and shows that midpoints of approximating pairs converge. Passing the inequality to their limits gives the same bound in the completion. Finite tables there are limits of old tables, so the host metric is a price and extends the starting distances.

### From the rank bound to the cube

The midpoint inequality bounds the sum of the squared diagonals of a quadrangle by the sum of its squared sides. Section 5 applies it to each frame \((a,a+U,a+U+V,a+V)\). The *defect* is the sum of squared sides minus the sum of squared diagonals. A frame is transversal when the row spaces and the column spaces of its two increments meet only at zero. Transversal increments of ranks \(i,j\) give diagonals of rank \(i+j\), since \(U+V=U-V\) over \(\mathbb F_2\). The nonnegative mean defect is
\[
2(M_i+M_j-M_{i+j}).
\]
This gives subadditivity and the linear rank bound over every field.

If uniform contraction fails, Proposition 5b normalizes the witnesses to \(M_1=1\) at each size \(\mu\ge2\) and takes a compact limit with \(M_\mu=\mu\). The rank bound and subadditivity give
\[
\mu=M_\mu\le M_r+M_{\mu-r}\le\mu
\qquad(0\le r\le\mu).
\]
Both rank bounds attain equality, so \(M_r=r\) for every rank up to \(\mu\). The mean defect vanishes for every feasible split. Each defect is nonnegative, so every transversal frame has zero defect.

Comparison 1 gives equal opposite sides in each frame with zero defect. This transports the side squares when translating the base. The diagonal comparison reverses the sign of the mixed term under translation across one side. An equality in one frame cannot force a right angle. A Euclidean parallelogram with unit sides meeting at \(60^\circ\) has diagonal squares \(3\) and \(1\), with their sum equal to the side-square sum. The full matrix space lets us change the rank-one decomposition of a fixed increment and compare mixed terms across different frames. The diagonal cube alone offers no such exchanges. Section 5 writes \(n_a(U)=d(a,a+U)^2\) and measures the mixed term by
\[
b_a(U,V)=\tfrac12[n_a(U+V)-n_a(U)-n_a(V)].
\]
For three increments whose row spaces and column spaces each form a direct sum, it is additive when two directions are combined. Translating across one side reverses its sign, and exchanges make it constant over independent rank-one directions at the same base point. In the exchange argument, replacing a row vector \(x\) by \(x+y\) reverses one difference of mixed terms and leaves the other fixed. The two differences were equal, so both vanish.

With a third direction at size \(\mu\ge3\), additivity doubles that common value \(\lambda\). Translating along the two directions separately reverses its sign twice, so the common value at the new base is still \(\lambda\). Translating across their sum reverses the sign of the combined mixed term, giving \(-2\lambda\) at the same base. Thus \(\lambda=0\).

Since the mixed term vanishes, squared length is additive on transversal pairs. The exchange argument now applies to squared length itself and makes the rank-one squares equal at each base. Equal opposite sides transport that value between bases along rank-one steps, and the unit rank-one mean square fixes it at one. Adding disjoint directions now makes the distance squared equal to the rank of the difference.

The diagonal matrices give the vertices of a Euclidean cube. Section 6 interpolates each coordinate inside the host. It compares two segments by a signed sum \(\Phi\) of their four squared cross-distances, bounded by twice the product of segment lengths. Splitting two segments at the new points splits \(\Phi\) into four terms whose upper bounds add to the already attained endpoint bound. Each smaller bound must therefore be attained. Applying the comparison at equal fractions fixes the transverse distance. Convexity of squared distance gives an upper bound on each distance squared from an endpoint to a point at that fraction on the other segment. Their sum attains the sum of those bounds, so each bound is attained. Substitution then fixes the cross-distances at unequal fractions. The interior inherits prices, and every finite Euclidean table follows by pullback and rescaling.

### Model calculation at size three

This calculation shows how the main estimate gives the conclusion. Assume the host and the estimate \(M_{i+j}\le M_i+M_j\) of Proposition 5a, and take \(\mu=3\). A price with \(M_1=0\) has \(M_3=0\). Normalize the others to \(M_1=1\). There are \(N_1=2^9\cdot7^2\) ordered rank-one samples, so each rank-one step is at most \(\sqrt{N_1}\) and each distance at most \(3\sqrt{N_1}\). The normalized prices form a compact set. Let \(M_{\max}\le3\) be the maximum of \(M_3\) on it. If \(M_{\max}<3\), then \(s=\sqrt{\max(1,M_{\max})}\) is a contraction factor at size three. If the set is empty, \(s=1\) serves.

If \(\mathrm{Contracting}(K)\) fails, then \(M_{\max}=3\), and an extremal price has
\[
3=M_3\le M_2+M_1\le3.
\]
The mean defects of the splits \(1+1\) and \(1+2\) are both zero. They are means of nonnegative numbers over all transversal frames, so both the \(1+1\) and \(1+2\) defects vanish on each such frame. Proposition 5c turns exactly these equalities into \(d(a,a')^2=\operatorname{rank}(a-a')\). The diagonal matrices are then a binary cube with Hamming squared distances, and Proposition 6 fills it to \([0,1]^3\) with the Euclidean distance, as a price. For example at size \(3\) a translated and halved copy of \((-1,-1),(0,-1),(1,1)\), with a zero third coordinate, has squares \(1/4,2,5/4\). Doubling the distances multiplies their squares by four, giving the target squares \(1,8,5\).

The size-three construction realizes every finite configuration of dimension at most three. For a target of dimension \(k\) the proof takes \(\mu=k+3\) and repeats the compactness argument at that size. This gives at least three directions for the rigidity argument and at least \(k\) coordinates for the configuration. The calculation neither chooses a branch for \(K\) nor asks one spectral point to realize the host.

### Where the proof uses each result

| Result | What the next step needs |
| --- | --- |
| Lemma 1b and Proposition 1 | Multiplicative selection preserves the old-wire product under the placement bound. Coupled placements use that extension to build the fan in one price. |
| Propositions 2a and 2b | One coefficient gives two cuts and one growth constant turns their degrees into charges. With an alphabet growth constant \(c_-\) and a larger cut-count upper constant \(c_+\), the resulting squared budget would be multiplied by \((c_+/c_-)^2\). |
| Proposition 2 | The joint quadratic budget makes the weighted crossing comparison strong enough for the lattice average in Proposition 3. |
| Propositions 3, 4a and 4b | The parallelogram law turns the fan estimates into the midpoint correction. Completion retains both that inequality and the price metric needed for interpolation. |
| Comparisons 1–3 in Part II | The quadrangle comparison gives the rank defects. The segment comparison and the bound on the signed four-point form determine the interior cube distances. |
| Proposition 5a | The quadrangle comparison in the host gives a uniform rank bound and nonnegative individual defects. |
| Propositions 5b and 5c | Failure of contraction first enters in Proposition 5b. It produces a price attaining equality, and Proposition 5c uses equality on every transversal frame to identify squared distance with rank. |
| Proposition 6 | Equality on the cube vertices propagates to the interpolated points. Pullback gives the Euclidean tables. |

## Part I. Nonpositive curvature inside the price class

Coupled placements and the quadratic crossing bound give a complete CN space for every price, over every field.





## 1. Adding labels without leaving the class

Every new label added to a price, at a midpoint or along a ray of the fan, comes from the placement argument of this section. It uses the definitions of the setting together with Zorn’s lemma†, compactness and an ultrafilter limit. The section supplies two basic properties of prices and two placement constructions. The pseudometric laws serve every later section, and the wire power law serves Section 2. Two equally weighted placements make the midpoints of Section 4. One threshold shared by a whole family of rays makes the fan there.

The statement can be found by asking what a midpoint needs. For an old pair \(x,v\) at distance \(2D\) we want a new label \(m\) with both distances at most \(D\). Send \(m\) to \(x\) or to \(v\), each with weight \(\tfrac12\). If new distances are bounded by the average over the two placements, the bounds are \((0+2D)/2\) and \((2D+0)/2\). If the old distance \(2D\) is retained, the triangle inequality forces both to equal \(D\). Shared placements give more. For two rays \(a\to z\) and \(b\to z\) cut at their half levels by the same coin, the two new labels are within \((d(a,b)+0)/2\) of each other. So the extension has to keep every old distance exactly and bound all new distances under one joint law.



### The wire power law and multiplicative selection

A cut with \(L\) separated terms can be routed through a wire of size \(L\). Section 2 uses this lemma to convert that size to a bridge cost of \(e_F(i,j)\log L\).

> **Lemma 1a (wire power law).** For every spectral point \(F\), every pair of legs \(i,j\) and every integer \(n\ge1\),
> \[
> F(W_n(i,j))=n^{e_F(i,j)}.
> \]

**Proof.** Larger wires restrict to smaller wires by keeping only the smaller set of labels. Products of wires multiply their sizes.

At fixed wire size the singleton restriction and the cover by \(n\) rank-one tensors give \(1\le F(W_n)\le n\) for \(n\ge1\). The same multiplicative and monotone sequence argument works for an equal-label tensor on any finite group of legs, assigned to the spectral legs by any placement.

At size two its positive spectral value gives the exponent \(e=\log_2 F(W_2)\); size one has value one and supplies no calibration.
Bracket \(n^k\) between consecutive powers of two. Taking a logarithm and dividing by \(k\) shrinks the bracket width to \(\log F(W_2)/k\), giving \(F(W_n)=n^e\).

[Anand’s two-leg wire power law](https://arxiv.org/html/2611.36285v1) uses the same size monotonicity, multiplicativity and dyadic comparison.

∎

Tensors are restriction-equivalent when each is a restriction of the other. A **pre-gauge** on these classes is nonnegative, takes \(1\) to \(1\), is submultiplicative and satisfies the cover inequality. Write \(P\) for such a gauge.

> **Lemma 1b (multiplicative selection).** Below any pre-gauge \(P_{\rm start}\) there is a multiplicative pre-gauge \(F\). For every pair of tensors \(A,B\) and every \(c\ge0\), if \(P_{\rm start}(TA)\le cP_{\rm start}(TB)\) for all tensors \(T\), then \(F(TA)\le cF(TB)\) for all \(T\).

**Proof.** *A minimal gauge.* Start with the pre-gauge \(P_{\rm start}\) of the lemma and collect every triple \((X,Y,c)\) with \(X,Y\) tensors and \(c\ge0\) for which \(P_{\rm start}(TX)\le cP_{\rm start}(TY)\) holds for every tensor \(T\). Require each candidate gauge to satisfy the same inequality for every \(T\) and every triple on this list. A descending chain has a pointwise infimum that still satisfies the axioms and these inequalities. Directedness gives a common index close to the infima at both factors or at every member of a finite cover, so the product and sum bounds survive.
Zorn's lemma† gives a minimal pre-gauge \(P\). The next two operations each construct a pre-gauge below \(P\) preserving the specified comparisons, so minimality forces equality in each case. The power operation first gives \(P(T^m)=P(T)^m\). That equality makes the subsequent localization normalized, since its numerator at the unit equals its denominator.

*Power regularization.* First replace \(P(T)\) by the infimum of positive \(a\) for which \(P(T^m)\le C a^m\) for all \(m\ge1\) and some fixed \(C\). The infimum is at most \(P(T)\) since submultiplicativity gives \(P(T^m)\le P(T)^m\), including the zero case. This removes the prefactor. At the unit, \(1\le Ca^m\) forces \(a\ge1\).
For a cover \(T\) by \(T_j\), expand the cover of \(T^m\) and group terms by multiplicity. Submultiplicativity applies each prefactor \(C_j\) once to the whole power of \(T_j\). The common prefactor \(\prod_j\max(1,C_j)\) then multiplies \((\sum_j a_j)^m\); charging a prefactor per occurrence would change the exponential base.
Product bounds use products of admissible exponential rates. To preserve a protected inequality, iterate it to compare \(P(T^m X^m)\) with \(c^mP(T^mY^m)\). At \(c=0\), \(P((TX)^m)=0\) for every \(m\ge1\), so the radius at \(TX\) is zero.
The radius at \(T^n\) is the \(n\)th power of that at \(T\) for \(n\ge1\). The reverse estimate uses \(m=nq+r,\ 0\le r<n\). If \(b^n\) is an admissible rate for \(T^n\) with prefactor \(C\), set \(C_*=\max(1,C)\) so the bound also holds at \(q=0\). Choose \(E\ge\max(1,P(T)/b)\). Submultiplicativity bounds \(P(T^m)\) by \(C_* b^{nq} E^r b^r\le C_*E^n b^m\). By minimality \(P\) equals its radius and therefore is power-multiplicative.

*Localization.* Next localize at a tensor \(S_0\) with \(P(S_0)>0\), using
\[
Q(T)=\inf_{m\ge0}\frac{P(TS_0^m)}{P(S_0)^m}.
\]
The normalized values decrease, and power equality gives \(Q(1)=1\). The denominator also yields \(Q(TS_0)=P(S_0)Q(T)\) by an index shift; without normalization the unit can vanish.
Products of two stage-\(m\) estimates bound the stage-\(2m\) value of a product, since both numerators contribute \(m\) copies of \(S_0\). Cover and protected comparisons pass through the decreasing limits at a common stage. When passing product bounds for decreasing infima, limits can also be checked with a common \(\varepsilon\le1\) and product slack \(\varepsilon(A+B)+\varepsilon^2\), for factor infima \(A,B\). Any \(\varepsilon\le\min(1,\delta/(1+A+B))\) gives tolerance \(\delta\). For a finite sum use at most its number of terms times \(\varepsilon\); an extra unit in the denominator handles the empty family and, for radius rates, leaves a strictly positive slack.
Minimality gives \(Q=P\), and hence the opposite product inequality. For a factor of value zero, nonnegativity and submultiplicativity already force zero. The resulting multiplicative pre-gauge preserves the specified comparisons by construction.

∎

### Coupled extensions

> **Proposition 1.** Every price is a pseudometric. If \(d\) is a price on \(Y\), \(Q\) is any set, and \(\sigma_l:Q\to Y\) are finitely many placements with weights \(\theta_l\ge0\), \(\sum_l\theta_l=1\), there is a price \(d'\) on \(Y\sqcup Q\) with \(d'|_{Y\times Y}=d\) and
> \[
> d'(a,b)\le\sum_l\theta_l d(\bar\sigma_l(a),\bar\sigma_l(b))
> \]
> for every \(a,b\), where \(\bar\sigma_l\) fixes \(Y\).

Strassen’s extension of spectral points from a subsemiring, as restated in [Vrana and Zuiddam, Proposition 2.15](https://arxiv.org/pdf/2611.34664v1#page=20), supplies an earlier precedent. [Vrana, Proposition 3.9](https://arxiv.org/pdf/2003.14176v1#page=13), extends spectral points from a subsemiring under a comparison hypothesis. [Vrana, Corollary 1.3](https://arxiv.org/pdf/2003.14176v1#page=16), applies the result after localization. Here the extension must obey the retraction bounds and preserve the old wire values.

**Proof.** We first record how wires restrict and deduce the pseudometric laws. We extend a spectral table by protecting the old-wire product and applying Lemma 1b. Compactness passes the extension to prices and to arbitrary label sets.

*Wires and the pseudometric laws.* A local wire network is evaluated by summing over a label at each incidence and inserting an equality tensor on each edge. The two endpoint labels keep the vertex maps local, and the equality tensor turns their sum back into one label per edge.
In particular, along a two-edge path the middle map enforces agreement, leaving exactly one compatible middle label for an agreeing endpoint pair. Thus the direct wire is a restriction of the two-wire product with no multiplicity.
More generally a tree of equal-size wires restricts to the equal-label tensor on its vertex labels: an edge rejects a nonconstant labelling somewhere by connectivity, and a constant labelling leaves exactly one compatible assignment.

The path restriction gives the triangle inequality on spectral tables. Nonnegativity, symmetry, zero diagonal and the triangle inequality are closed conditions on at most three labels and pass through finite approximation to prices.

The tree restriction gives the triangle inequality used in the coupled extensions below. The same local network calculation will evaluate the hub routings in Section 2. Regrouping leg coordinates commutes with products and restrictions. In comparing two ways of placing identical equal-label indices, one may first pass through their common range: merging repeats gives restriction-equivalent one-label tensors there, even when the original index sets differ.

*The cover envelope.* Fix finite disjoint leg sets \(Y,Q\) and a spectral point \(F\) on \(Y\). Use the retractions \(\pi_l=\bar\sigma_l:Y\sqcup Q\to Y\) with their prescribed weights. Put \(G(T)=\prod_l F(\pi_l T)^{\theta_l}\), omitting zero weights. This geometric mean is multiplicative, but the flattening example under “Averaging functionals” shows how it can fail the cover inequality. Its cover envelope is
\[
P_0(T)=\inf_{T\ \mathrm{covered\ by}\ (T_j)}\sum_jG(T_j).
\]
Composition of covers proves the cover axiom and products of covers give submultiplicativity. Suppose the \(T_j\) cover an old tensor \(T\). Apply the cover maps to each \(T_j\) to obtain a summand \(S_j\) of \(T\). On each new leg the target space is one-dimensional, so the map on that leg is a scalar contraction. We can group it with the map on whichever old leg \(\pi_l\) selects without changing \(S_j\). Thus the same \(S_j\) is a restriction of \(\pi_l T_j\) for every \(l\).

Restriction monotonicity gives \(F(S_j)\le F(\pi_l T_j)\) for each \(l\). Taking the weighted geometric mean over \(l\) gives \(F(S_j)\le G(T_j)\) because the weights sum to one. Hence \(F(T)\le\sum_j F(S_j)\le\sum_j G(T_j)\). Taking the infimum gives \(F(T)\le P_0(T)\). The singleton cover gives \(P_0\le G\) on all tensors, and \(G(T)=F(T)\) on old tensors. Thus \(P_0=F\) there, in particular at the unit.

The proof uses localization twice. First take the infimum of total costs over finite covers. Localize this cover envelope at the product of old wires to protect that product during minimization. Then use power regularization on the minimal gauge before localizing at an arbitrary positive-valued factor. This second localization gives multiplicativity.

*Protect the old-wire product before minimizing.* Let \(C_0\) be the product of the old size-two wires. The cover calculation gives \(P_0(C_0^m)=F(C_0)^m\). These known powers let us localize the cover envelope and keep its unit value. Lemma 1b establishes power multiplicativity before it localizes at a general factor. Every old size-two wire has value at least one, so \(F(C_0)\ge1\). Start below the localized gauge
\[
P_{\rm start}(T)=\inf_{m\ge0}\frac{P_0(TC_0^m)}{F(C_0)^m}.
\]
The normalized sequence decreases by submultiplicativity of \(P_0\). The power values at \(C_0\) give \(P_{\rm start}(1)=1\); taking the bounds for products and covers at common stages gives their corresponding axioms for \(P_{\rm start}\). Also \(P_{\rm start}\le P_0\). Shifting the index by one gives \(P_{\rm start}(TC_0)=F(C_0)P_{\rm start}(T)\). The two comparisons in this equality are the triples \((C_0,1,F(C_0))\) and \((1,C_0,1/F(C_0))\) of Lemma 1b. At \(T=1\) they keep the value \(F(C_0)\) of the old-wire product.

Lemma 1b supplies a multiplicative pre-gauge below the localized one that preserves both comparisons in the equality for the old-wire product. This is a spectral point on the enlarged set. At the unit the two comparisons fix the value of the product. Every old wire can only lose value, and the unchanged product makes the sum of those logarithmic losses zero.

*Recover the individual distances.* The selected spectral point \(F_{\rm ext}\) satisfies
\[
F_{\rm ext}\le P_{\rm start}\le P_0\le G.
\]
On each wire, taking logarithms turns the weighted geometric mean defining \(G\) into a weighted average of the retraction exponents. This bounds the new exponent by that average. For old pairs each loss is nonnegative, and their sum is zero by preservation of \(C_0\); therefore every old exponent is fixed.
The bound scales with the old table. To pass from one spectral table to an arbitrary price, approximate the price on the finite set of tested old labels and placement images by scaled spectral tables. The approximate extensions satisfy the same placement bounds, which pass to the limit. Each extension agrees with its approximant on every old pair. The approximants converge to the original price there, so the limiting extension preserves those distances.

*One limit for all finite tests.* For each finite test, first pass to a limit of its approximate witnesses in the product of the closed coordinate intervals given by the desired bounds enlarged by one. Closedness of the finite price class gives an exact witness with the requested constraints. For arbitrary sets, choose an ultrafilter on the directed family of finite tests that contains every tail. Take coordinate limits of the exact witnesses along that ultrafilter. Each finite constraint holds on a tail, so the limits give compatible prices with all the requested bounds.

∎

**Coupled rays.** For all the rays in a finite test, use one uniform threshold to place every new label at its far endpoint when its level exceeds the threshold, and at its base otherwise. Proposition 1 supplies a price for this joint placement. The triangle inequality forces exact fractions along each ray. At a common fraction \(t\), the distance between the corresponding labels on \(a\to x\) and \(b\to y\) is at most \((1-t)d(a,b)+t\,d(x,y)\), by the expected distance of the two placements. The argument applies to arbitrary families by the same finite-test construction. On each finite test only the joint placement law enters. The common threshold is the two-state case of realizing a monotone family of distributions by one random input, as in [Fill and Machida](https://arxiv.org/abs/math/0010026).

**Independent coins.** For two copies of a length-\(L\) segment the independent midpoint placements give the upper bound \(L/2\), whereas coincident rays require zero. The same probability \(1/2\) of disagreement occurs for independent placements at \(1/2,\ 1/2+1/M\) when \(M\) is even; a common threshold gives precisely \(1/M\).

**Example.** For a ray from \(a\) to \(z\) of length \(L>0\), fix an integer \(M\ge1\), use integer levels \(0\le j,j'\le M\), and place level \(j/M\) at \(z\) if a single uniform integer \(l\in\{0,\dots,M-1\}\) satisfies \(l<j\), and at \(a\) otherwise. For \(0\le j\le j'\le M\), the bound on two levels is \(|j-j'|L/M\) and the triangle inequality through the endpoints forces equality. For two different rays ending at \(z\), the same level has distance at most \((1-j/M)d(a,b)\). The construction works for any positive integer \(M\) and both final labels have distance zero. This is the coupled family of Section 4: exact fractions along each ray and contraction between rays at a common level, in one price.



## 2. One crossing coefficient, two cheap cuts

Proposition 1 supplies coupled distances with linear bounds. The squared midpoint inequality needs a quadratic estimate. This section proves it from the wire power law and the network restrictions of Section 1. Section 3 then applies it to distances.

The two connections are \(x\!-\!v\) and \(y\!-\!u\). The first routing sends \(x,y\) to \(o\) and \(v,u\) to \(o'\), then uses the bridge \(o\!-\!o'\). The second sends \(x,u\) to \(w\) and \(v,y\) to \(w'\), with bridge \(w\!-\!w'\). The bridge distances are \(h_{AB},h_{AD}\), respectively. Each alphabet is the set of available wire labels. In the counting argument, normalized logarithmic size means the logarithm of the number of labels divided by the common scale \(L_{\rm en}=\kappa\sqrt{n_{\rm en}}\), with \(n_{\rm en}\) the energy scale and \(\kappa\) the growth constant of Proposition 2b.

> **Proposition 2.** For every field \(K\), price \(\rho\), eight labels \(x,v,y,u,o,o',w,w'\) of \(\rho\), and \(p,q\ge0\), set
> \[
> \begin{aligned}
> P_\times&=p\,\rho(x,v)+q\,\rho(y,u),\quad h_{AB}=\rho(o,o'),\quad h_{AD}=\rho(w,w'),\\
> C_{AB}&=p[\rho(x,o)+\rho(v,o')]+q[\rho(y,o)+\rho(u,o')],\\
> C_{AD}&=p[\rho(x,w)+\rho(v,w')]+q[\rho(u,w)+\rho(y,w')].
> \end{aligned}
> \]
> There exist \(r_{AB},r_{AD}\ge0\) with \(r_{AB}^2+r_{AD}^2\le2(p^2+q^2)\) such that \(P_\times\le C_{AB}+r_{AB}h_{AB},\ P_\times\le C_{AD}+r_{AD}h_{AD}\). For all \(\tau>0\),
> \[
> 2P_\times\le C_{AB}+C_{AD}+\tau(p^2+q^2)+(h_{AB}^2+h_{AD}^2)/(2\tau).
> \]

The passage from the tensor identity to Proposition 2 uses the cover inequality and the wire power law of Lemma 1a. The proof has an algebraic half and a counting half. Proposition 2a decomposes the crossing identity so that each term has both cuts under control. Proposition 2b uses one growth constant for the alphabet sizes and the upper bounds on the cut sizes, which makes the two controls add up to the budget in the limit. The proof of Proposition 2 then passes from tensors to prices.

A state is an ordered pair of finite subsets of \(\mathbb N\) of equal cardinality, each read in increasing order. Its half-length is the cardinality of either subset. Its energy is the sum of \(2i+1\) over entries of both subsets, counting an entry in both halves twice. Let \(C(E)\) count states of energy at most \(E\). The alphabets consist of states, and a letter in an alphabet is one such state.

For a four-leg tensor, a split across a cut is an expression as a sum of products of functions of the two pairs of legs.

### The determinant coefficients

> **Proposition 2a.** For every pair of alphabets of states of specified half-length and energy \(e_1,e_2\), respectively, the integer tensor \([a=c][b=d]\), with \(a,c\) in the first alphabet and \(b,d\) in the second, is a sum of \(H+1\) tensors \(\Psi_\nu\), where \(H=2(e_1+e_2)\), \(0\le \nu\le H\). The \(ab|cd\) split has at most \((H-\nu+1)C(H-\nu)\) terms, and the \(ad|bc\) split has at most \((\nu+1)C(\nu)\) terms.

The coefficient of \(X^\nu\) in \(\det M\) is \(\Psi_\nu\), with the word insertions described below. At \(X=1\) the identity is
\[
[a=c][b=d]=\sum_{\nu=0}^{H}\Psi_\nu(a,b,c,d),\qquad H=2(e_1+e_2).
\]

*The budget.* Two hub groupings of a crossing ask for small ranks across different cuts of the same tensor. With bridge costs \(r_{AB},r_{AD}\) and bridge distances \(h_{AB},h_{AD}\), completing squares charges \(\tau(r_{AB}^2+r_{AD}^2)/2+(h_{AB}^2+h_{AD}^2)/(2\tau)\). The coefficient needed for the midpoint argument therefore asks for \(r_{AB}^2+r_{AD}^2\le2(p^2+q^2)\), where \(p,q\) are normalized logarithmic wire sizes. For \(p=q=1\) the direct bridges both have weight \(2\). At the boundary where one bridge coefficient is \(2\), the budget forces the other to be \(0\). A degree parameter \(\nu\) and its complement \(H-\nu\) split the energy budget exactly and give asymptotic upper bounds on the squared normalized logarithmic cut costs.

*Coincidence at one.* The required value at \(X=1\) is the product of two equality tests, one for each wire. On two increasing lists of the same length, the matrix of entrywise coincidence indicators has determinant one when the lists match and zero otherwise. This suggests putting the matching tests in blocks that connect the two sides \((a,d)\) and \((c,b)\). At \(X=1\) a column exchange will expose these blocks on the diagonal.

*Controlling the degree.* Give each product of a row factor and a column factor an index \(i\), its mode, with weight \(X^{2i+1}\). In each direction across the block boundary, a determinant minor cannot use a mode twice. A permutation crosses the boundary equally often in both directions. The surviving choice is a pair of equally large subsets with energy equal to the sum of their mode exponents. That is exactly a state, so the same count controls the alphabet sizes and the cut costs. The odd weights also give exact energy scaling in Proposition 2b. Sending a pair of indices to complementary residues modulo \(k\) multiplies the sum of their odd weights by \(k\), and equal cardinalities let us sum over pairs.

*Sharing the modes.* The block across the cut should factor through the mode weights. As in the matrix proof, write \(A=a\), \(\mathsf B=b\), and let \(\mathsf C,D\) be \(c,d\) with their halves exchanged. Use the polynomial entries \(B_i(j;y)=[t^j](1+t)^i/(1+yt)^{i+1}\), with \(y=X^2\). The kernel calculation in Proposition 2a derives them from the required orthogonality. A contribution from mode \(i\) has the form
\[
X^{2i+1}
\begin{pmatrix}
  [A_1=i] \\ B_i(D_1)
\end{pmatrix}
\begin{pmatrix}
  [\mathsf C_2=i] & (y-1)B_i(\mathsf B_2)
\end{pmatrix},
\qquad y=X^2,
\]
where each subscript selects an entry of the indicated half-word. The indicators directly compare the \(a,c\) entries. For two entries \(j,j'\) of the other words, the lower-right corner must be the negative coincidence test with weight \(X^{2j+1}\). Dividing out \(X\) gives the kernel requirement
\[
(1-y)\sum_i y^i B_i(j)B_i(j')=[j=j']y^j.
\]
The constant column is \(B_i(0)=1\). The geometric weights \((1-y)y^i\) have mean \(y/(1-y)\) and variance \(y/(1-y)^2\), so the column \((1-y)i-y\) has weighted mean zero and weighted square \(y\).

The reciprocal family \(y^jB_i(j;1/y)\) supplies the within-side entries. Under inversion these trade places with the mixed entries. The proof of Proposition 2a derives the generating function for \(B_i\) and displays the factorization through the shared modes.

The example after Proposition 2a shows a nonzero coefficient at an input where the crossing tensor vanishes.

The [Meixner generating function, DLMF (18.23.4)](https://dlmf.nist.gov/18.23) gives the coefficients \(B_i(j;y)\) with parameters \(1,y\) and variable \(-yt\), and the weighted identity below is Meixner orthogonality after rescaling the coefficients by \((-y)^j\) ([DLMF Table 18.19.1](https://dlmf.nist.gov/18.19#T1)).

[Majdoddin](https://arxiv.org/html/2610.41622) credits Anthropic with an eight-square identity that writes twice the crossing on each three-bit block as a sum of two pieces, each factoring cheaply across its own cut. [Zhou, §1.6](https://arxiv.org/html/2611.38525v1) notes the factorial denominators in the partition-based identities from his reference 7, *A \(2^{o(n)}\) time algorithm for 3-SAT* (Claude, Anthropic). Zhou also cites Khoruzhii among the sources for integral two-summand identities with each summand of low rank across its own cut. Here we need both cut bounds for each coefficient of a single integral determinant. We obtain them by pairing the kernel with its reciprocal. [Zhu et al.](https://arxiv.org/html/2612.31998) also use an integral crossing polynomial with complementary degree bounds in Appendix A.

**Proof.** The three conclusions use different parts of the calculation.

1. Truncated orthogonality factors the off-diagonal blocks. Expanding by the selected modes yields balanced minors and the low-degree term count across \(ad|bc\).
2. Inversion transfers that count to \(ab|cd\) at the complementary degree.
3. The determinant at \(X=1\) recovers the crossing, so the coefficients give the required sum.

*The kernel.* With \(y=X^2\) and \(B_i\) as defined above, write \(\widetilde B_i(j;y)=y^jB_i(j;1/y)\). The expression for \(\widetilde B_i(j;y)\) is a polynomial because \(B_i(j;y)\) has degree at most \(j\). To derive the generating functions from the target kernel \(1/(1-ytu)\), seek \(F_i(t)=\alpha(t)\gamma(t)^i\). Summing the product with weights \((1-y)y^i\) is a geometric series. Setting the second variable to zero gives \(\alpha(t)=(1-y\gamma(t))/(1-y)\) when \(\gamma(0)=1\) and \(F_i(0)=1\). Substitution in the full kernel equation gives
\[
y(\gamma(t)-1)(\gamma(u)-1)
=ytu(1-y\gamma(t))(1-y\gamma(u)).
\]
Thus \((\gamma(t)-1)/(1-y\gamma(t))=\pm t\). Under the positive choice, \(\gamma(t)=(1+t)/(1+yt)\) and the degree-one column is \((1-y)i-y\). Its weighted mean is zero since the geometric weights have mean index \(y/(1-y)\). The choice of sign sets the orientation of the degree-one column. Write \(F_i(t)=(1+t)^i/(1+yt)^{i+1}\). Summing the geometric series gives
\[
(1-y)\sum_{i\ge0}y^i F_i(t)F_i(u)
=\frac{1-y}{(1+yt)(1+yu)-y(1+t)(1+u)}
=\frac1{1-ytu}.
\]
Extracting \(t^j u^{j'}\) gives the full diagonal sum. Each \(B_i(j;y)B_i(j';y)\) is a polynomial in \(y\), so the omitted summands with \(i\ge J_{\rm mode}\) are divisible by \(y^{J_{\rm mode}}\). This gives
\[
(1-y)\sum_{i<J_{\rm mode}}y^i B_i(j;y)B_i(j';y)\equiv [j=j']y^j\pmod{y^{J_{\rm mode}}}.
\]

For \(j=j'=0\), the finite sum is \(1-y^{J_{\rm mode}}\). Subtracting the diagonal value \(1\) leaves \(-y^{J_{\rm mode}}\), as the congruence requires. The product recurrence \((1+yt)\sum_j B_{i+1}(j)t^j=(1+t)\sum_j B_i(j)t^j\) telescopes in the zero-index case and shifts the diagonal power by one in the two-positive-index case, as the kernel formula also shows.

*The matrix.* Use inserted words \(A=a,\mathsf B=b,\mathsf C=\operatorname{swap}(c),D=\operatorname{swap}(d)\), where swap exchanges halves. Use the groups below in the stated order. Each group has one row or column per entry of the named half, in increasing order. The half-lengths of the first and second alphabets are \(j_1,j_2\).

| Group | Row labels | Column labels | Size |
| --- | --- | --- | --- |
| 1 | \(A_1\) | \(A_2\) | \(j_1\) |
| 2 | \(D_1\) | \(D_2\) | \(j_2\) |
| 3 | \(\mathsf C_1\) | \(\mathsf C_2\) | \(j_1\) |
| 4 | \(\mathsf B_1\) | \(\mathsf B_2\) | \(j_2\) |

The first two groups form the \(AD\) side and the last two the \(CB\) side. The cut of this block decomposition is \(ad|bc\). Inverting the determinant variable exchanges it with \(ab|cd\). Each outer block is \((j_1+j_2)\) square. Here \(A,\mathsf B,\mathsf C,D\) name words and the indexed \(B_i,\widetilde B_i\) are polynomial columns. In the following arrays each pair of subscripts selects the row and column entries from its two labelled half-words. Write \(m_X=y-1,\ O(i)=X^{2i+1}\), and \(T(i,j)=O(i)[i=j]\). The upper right block is
\[
U=\begin{pmatrix}
T(A_1,\mathsf C_2)&m_X O(A_1)B_{A_1}(\mathsf B_2;y)\\
O(\mathsf C_2)B_{\mathsf C_2}(D_1;y)&-T(D_1,\mathsf B_2)
\end{pmatrix}.
\]
The whole determinant has the block form
\[
M=\begin{pmatrix}
L_{AD}&U\\
-U_{\rm swap}^{\mathsf T}&L_{CB}
\end{pmatrix}.
\]
Here \(U_{\rm swap}\) is \(U\) with both halves of every word exchanged. The internal blocks stay on their own side of the cut. The two off-diagonal blocks are the only entries that cross it. The internal blocks are
\[
L_{AD}=\begin{pmatrix}
0&\widetilde B_{A_1}(D_2;y)\\
-\widetilde B_{A_2}(D_1;y)&0
\end{pmatrix},
\qquad
L_{CB}=\begin{pmatrix}
0&-m_X\widetilde B_{\mathsf C_1}(\mathsf B_2;y)\\
m_X\widetilde B_{\mathsf C_2}(\mathsf B_1;y)&0
\end{pmatrix}.
\]
Each internal entry uses only word labels from its own side. In the mode factorization below the row factors of \(U\) use only \(A,D\) and the column factors use only \(\mathsf C,\mathsf B\). The return block reverses these roles. Once the two mode sets are fixed, each resulting minor can therefore be computed from the two words on its own side.

*Truncated mode factorization.* Define the rectangular arrays by their label and mode entries. The row arrays have entries \(I_A=[A_1=i]\) and \(R_D=B_i(D_1;y)\). The column arrays have entries \(I_C=[\mathsf C_2=i]\) and \(V_B=B_i(\mathsf B_2;y)\). The mode index runs over \(i<J_{\rm mode}\). The forward block is
\[
U\equiv
\begin{pmatrix} I_A\\ R_D\end{pmatrix}
\operatorname{diag}(O(i))
\begin{pmatrix} I_C & m_X V_B\end{pmatrix}
\pmod{X^{2J_{\rm mode}}}.
\]
For the first three subblocks the indicator supplies the asserted entry or a discarded odd power of degree at least \(2J_{\rm mode}+1\); in the fourth subblock the weighted kernel supplies the negative diagonal. The return block follows by transposition and swaps.
With \(J_{\rm mode}=\nu+1\), multilinearity therefore preserves the integer coefficient of \(X^\nu\) in the determinant.

Any mode cutoff \(J_{\rm mode}\) with \(2J_{\rm mode}>\nu\) works, with the same counting bound. A retained mode affecting degree \(\nu\) necessarily has \(2i+1\le \nu\).

#### Mode sets and the low-degree cut

*Balanced minors.* Write the two internal blocks as \(L_1,L_2\), and the off-diagonal blocks as \(U_1 D_{\rm mode} V_2,U_2 D_{\rm mode} V_1\), where \(U_i\) maps modes into side \(i\), \(V_i\) maps side \(i\) into modes, and \(D_{\rm mode}=\operatorname{diag}(O(i))\). The Schur complement† of the identity on the two mode spaces expresses the truncated determinant, which agrees with the original modulo \(X^{2J_{\rm mode}}\), as the determinant of
\[
\begin{pmatrix}
L_1&0&U_1&0\\
0&L_2&0&U_2\\
0&-D_{\rm mode}V_2&\mathbf I&0\\
-D_{\rm mode}V_1&0&0&\mathbf I
\end{pmatrix}.
\]
Expand the lower rows by multilinearity, choosing their nonidentity parts on mode sets \(I,J\), respectively. Delete the unused identity rows and matching columns. After extracting the selected mode weights and regrouping, the first side has its original rows plus \(J\) and original columns plus \(I\), and the second side has its original rows plus \(I\) and original columns plus \(J\). Each block depends only on its own word pair. If \(|I|\ne|J|\), no permutation can match all rows to columns within their blocks. If \(|I|=|J|\), the two square determinants give one separated product up to the shuffle sign. The internal row and column choices are already summed inside those determinants.

The chosen modes contribute \(X^{\sum_{i\in I}(2i+1)+\sum_{j\in J}(2j+1)}\). The ordered pair \(I,J\) records the choice, its balance and its energy. Thus only \(C(\nu)\) choices can survive and each product has at most \(\nu+1\) coefficient splits. Counting every subset of \(2J_{\rm mode}\) modes would give \(4^{J_{\rm mode}}\).

#### Reversing the cuts and evaluating at one

*Inversion exchanges the cuts.* For the other cut exchange the inserted words \(\mathsf B,D\), and simultaneously permute the corresponding row and column blocks. On the original determinant at \(1/X\), scale rows by
\[
X^{2A_1+1},\quad (y-1)y^{D_1},\quad X^{2\mathsf C_1+1},\quad y^{\mathsf B_1+1}
\]
in the four positions, and columns by the same expressions with half 2. On the exchanged determinant at \(X\), the factors are \(1,1,1,1-y\) on both sides after reindexing to the original block order.

These scaled matrices agree entrywise. In the matched blocks the equal indices cancel inverse powers. In the mixed blocks use \(y^j B_i(j;1/y)=\widetilde B_i(j;y)\) and \(y^j \widetilde B_i(j;1/y)=B_i(j;y)\), and \(y(y^{-1}-1)=1-y\). For instance \((y^{-1}-1)X^{-2i-1}B_i(j;1/y)\) multiplied by \(X^{2i+1}X^{2j+2}\) gives \((1-y)\widetilde B_i(j;y)\). The minus signs in the transposed block give the same check with the halves interchanged.
The row and column powers count \(2i+1\) on \(A,\mathsf C\), \(2i\) on \(D\), \(2i+2\) on \(\mathsf B\); offsets cancel because the lengths of \(\mathsf B,D\) agree. The common factor \((1-y)^{2j_2}\), with \(j_2\) the second half-length, cancels in the rational function field. Thus
\[
X^H\det M(1/X;A,\mathsf B,\mathsf C,D)=\det M(X;A,D,\mathsf C,\mathsf B).
\]
The polynomial identity is obtained at a free variable, so no pointwise inversion at zero or cancellation at \(X^2=1\) is needed. A nonzero term above degree \(H\) would give a negative power on the left and none on the right. Thus \(H\) is a common reversal degree, even if an individual polynomial has smaller actual degree. The low-degree split of the exchanged expression is across \(ab|cd\), at degree \(H-\nu\).

*Specialization at one.* At \(X=1\) the reflection scaling is zero on both sides if \(j_2>0\). Evaluate the unscaled determinant separately. The factor \(m_X\) vanishes, so swapping the two column blocks gives
\[
\begin{pmatrix}
U(1)&L_{AD}(1)\\
0&-U_{\rm swap}(1)^{\mathsf T}
\end{pmatrix}.
\]
The diagonal blocks are themselves triangular by halves. The diagonal subblocks of \(U(1)\) give the index coincidence matrices for \((A_1,\mathsf C_2)\) and \((D_1,\mathsf B_2)\), with a minus sign on the second matrix. Equal increasing sequences give the identity coincidence matrix. Unequal sequences of the same length leave some row without a match. The swapped block tests the other halves and supplies the same factor \((-1)^{j_2}\). For \(j=j_1+j_2\), the column exchange and the outer negative transpose contribute \((-1)^{j^2+j}=1\). The two factors \((-1)^{j_2}\) also cancel, leaving \([a=c][b=d]\). At \(X=-1\) the odd powers reverse the signs of both off-diagonal blocks and their combined determinant sign is \(1\). The exchange identity there gives symmetry. At zero the whole off-diagonal block vanishes by its positive odd powers. Keep coefficients separate until their cut bounds are obtained, since evaluating at one erases that information.

∎

**Example.** At half-length one and energy two, the only word is \((0,0)\), with singleton subsets in both halves. At half-length one and energy four, the two words are \(0=(0,1)\), \(1=(1,0)\). Both alphabets use them, so \(H=16\). At \((a,b,c,d)=(0,0,1,1)\) all inserted words are \((0,1)\). The matrix is
\[
\begin{pmatrix}0&-1&0&-m_X X^3\\-1&0&X^3&0\\0&X^3&0&m_X\\-m_X X^3&0&m_X&0\end{pmatrix}.
\]
Grouping indices \(\{1,3\},\{2,4\}\) gives determinant \((1-y)^2(1-y^3)^2\). Its nine coefficients in \(y\) are \(1,-2,1,-2,4,-2,1,-2,1\). The constant tensor is \(v(a,d)v(b,c)\), with \(v=(2,1,1,2)\) in order \(00,01,10,11\), from the two internal determinants at zero. The leading tensor is \(v(a,1-b)v(1-d,c)\), because swapping a word flips its letter. At \(0000\) the constant and leading values are \(4,1\), and at \(0101\) they are \(1,4\). This shows how the outermost degrees can favor different cuts, and how cancellation gives a zero crossing entry even with a nonzero constant coefficient.

### Counting the alphabets and the cuts

> **Proposition 2b.** There is a constant \(\kappa>0\) with \(\log C(E)\le\kappa\sqrt E\) for every integer \(E\ge0\) and \(\log C(E)/\sqrt E\to\kappa\) as integer \(E\to\infty\). For every \(p,q\ge0\) and \(\delta>0\) there are nonempty finite alphabets, a finite decomposition of their crossing identity over \(K\), and a scale \(L_{\rm en}>0\) such that the normalized log alphabet sizes differ from \(p,q\) by at most \(\delta\), the normalized log number of terms is at most \(\delta\), and each term has normalized log split sizes across \(ab|cd\) and \(ad|bc\) bounded respectively by \(r_{AB}+\delta,r_{AD}+\delta\) for nonnegative \(r_{AB},r_{AD}\) chosen for that term with \(r_{AB}^2+r_{AD}^2\le2(p^2+q^2)\).

Balanced pairs of total energy \(2k\) are counted by the partitions of \(k\), so the [Hardy–Ramanujan asymptotic, DLMF (27.14.8)](https://dlmf.nist.gov/27.14) would identify \(\kappa=\pi/\sqrt3\). The proof does not use the value. It needs the same leading constant for the alphabet sizes and the upper bounds on the cut sizes, which the product estimate and interleaving supply for balanced states.

The correspondence uses [Frobenius coordinates, Macdonald I.1](https://math.berkeley.edu/~corteel/MATH249/macdonald.pdf#page=14). Read in decreasing order, the two subsets give the arm and leg lengths at successive diagonal boxes. Each hook contributes one diagonal box plus its arm and leg. Equal cardinalities make the sum of the odd weights twice the sum of those hook sizes.

**Proof.** The two growth estimates must share their constant. We bound the count above, show that it is supermultiplicative along squares, restrict to one fiber of half-length and energy, and then read off the budget.

*An upper bound.* Dropping balance and weighting each subset pair by \(t\) to the power of its energy gives \(C(E)t^E\le\prod_{i\ge0}(1+t^{2i+1})^2\) for \(0<t<1\). At the endpoint \(t=1\) a finite product gives only the unrestricted subset bound, and at \(t=0\) one cannot divide by \(t^E\) for \(E>0\). Writing \(t=1-u\), the logarithmic costs are \(O(1/u)\) and \(E[-\log(1-u)]\), with the latter between \(Eu\) and \(2Eu\) for \(u\le1/2\). Taking \(u=1/(2\sqrt E)\) balances them at order \(\sqrt E\); fixed \(t<1\) leaves a linear cost.
Thus \(\kappa=\sup_{E\ge1}\log C(E)/\sqrt E\) is finite and is positive since \(C(2)=2\). The empty state at \(E=0\) has log count zero.

*Interleaving.* Interleave \(k\) states by sending their two sets to residues \(j,k-1-j\bmod k\). Each balanced pair has its energy multiplied by \(k\), because the two offsets sum to \(2k\) per matched element. Using the same residue on both halves could exceed this allowance. Residues recover the inputs, so \(C(k^2E)\ge C(E)^k\).
Choose \(E_0\ge1\) with \(\log C(E_0)/\sqrt{E_0}>\kappa-\varepsilon/2\) and take \(k=\lfloor\sqrt{E/E_0}\rfloor\). Rounding costs at most \(\kappa\sqrt{E_0}\), absorbed by \(\varepsilon\sqrt E/2\) for \(E\ge4\kappa^2 E_0/\varepsilon^2\). If \(\varepsilon\ge\kappa\), the lower bound follows from \(C(E)\ge1\).

*One fiber.* Group jointly by half-length and energy. The half-length fixes the block dimensions. The energies fix one reversal degree \(H\) for the entire coefficient tensor, so the second split uses the same index \(H-\nu\) at every entry. There are at most \((E+1)^2\) fibers, so the largest loses at most \(2\log(E+1)\), with a singleton at zero energy.

*The budget.* Use energy ceilings \(\lfloor p^2n_{\rm en}\rfloor,\lfloor q^2n_{\rm en}\rfloor\) and \(L_{\rm en}=\kappa\sqrt{n_{\rm en}}\). For positive \(p\), reaching an energy threshold \(E_0\) needs \(n_{\rm en}\ge E_0/p^2\); the unit floor loss is bounded in \(\sqrt{p^2n_{\rm en}}\) and becomes negligible once \(p\sqrt{n_{\rm en}}\ge1\) and \(n_{\rm en}\) is large. At \(p=0\) the log size is zero identically. The same applies to \(q\). The energy bound uses a common sufficiently large \(n_{\rm en}\) for the two input approximations and the two logarithmic overheads. The \(E^{-1/2}\) choice of \(u\) allows any fixed positive leading multiple.
At every degree use \(r_{AB}=\sqrt{(H-\nu)/n_{\rm en}},r_{AD}=\sqrt{\nu/n_{\rm en}}\). The logarithmic bound \(\log C(\nu)\le\kappa\sqrt \nu\) and the coefficient prefactors give these normalized costs up to \(O(\log(n_{\rm en}+1)/L_{\rm en})\), also the size of the term-count charge. The two squared normalized split sizes therefore sum to at most
\[
(H-\nu)/n_{\rm en}+\nu/n_{\rm en}+o(1)
=H/n_{\rm en}+o(1)\le2(p^2+q^2)+o(1).
\]

In particular, the bounds before the vanishing errors satisfy \(r_{AB}^2+r_{AD}^2=H/n_{\rm en}\le2(p^2+q^2)\). Two independent worst degrees could double the budget. If both weights are zero the alphabets are singleton empty states, the sole degree is zero, and the scale is still positive for \(n_{\rm en}\ge1\). The polynomial identities and splits reduce over \(K\).

∎

**Proof of Proposition 2.** Proposition 2a gave two splits of each coefficient. Proposition 2b controls their sizes on the required logarithmic scale. We use those splits to bound the spectral value of one coefficient along both hub networks, then pass the comparison to prices. Section 3 uses the square-completed form of this comparison.

1. Realize each split using a network of arms and a bridge.
2. Fix a spectral point and an alphabet tolerance. Choose one coefficient and bound its value by both networks.
3. Send the tolerance to zero at the fixed spectral point. Only then approximate the price table on the eight labels.

*The hub contraction.* Let \(\alpha\) be the alphabet for the first wire and \(\beta\) the alphabet for the second. In the \(ab|cd\) split write a coefficient as
\[
\sum_{\iota=1}^{N_{AB}}g_\iota(a,b)j_\iota(c,d).
\]
Run wires of sizes \(|\alpha|,|\beta|\) from \(x,y\) to hub \(o\) and from \(v,u\) to hub \(o'\), respectively. Join the hubs by a wire of size \(N_{AB}\). At \(o\), send a basis tuple \((a,b,\iota)\) to the scalar \(g_\iota(a,b)\). At \(o'\), send \((c,d,\iota)\) to \(j_\iota(c,d)\). The four arms copy the external labels to the hubs and the bridge matches the two occurrences of \(\iota\). Contracting therefore gives exactly the displayed sum. The second grouping uses \(x,u\) at \(w\), \(y,v\) at \(w'\), and the \(ad|bc\) split of size \(N_{AD}\). A split of size zero is a zero tensor, so it will not enter the logarithmic bounds.

*Selection and the two inequalities.* Fix a spectral point \(F\) and the tolerance in Proposition 2b. With rates \(p_F=\log|\alpha|\), \(q_F=\log|\beta|\), evaluate the crossing cost \(P_{\times,F}\), arm costs \(C_{AB,F},C_{AD,F}\) and bridge distances \(h_{AB,F},h_{AD,F}\) from Proposition 2 on the unscaled wire table \(e_F\). The full crossing is a product of two wires, of sizes \(|\alpha|\) and \(|\beta|\). Its logarithmic spectral value is \(P_{\times,F}\) by multiplicativity and the wire power law. Let \(J_{\rm coeff}\) be the number of coefficients. The cover bound selects a coefficient with spectral value at least that of the crossing divided by \(J_{\rm coeff}\). The positivity of the crossing evaluation makes the chosen coefficient positive in spectral value. Restricting each hub network to that coefficient and applying the wire power law gives
\[
\begin{aligned}
P_{\times,F} &\le C_{AB,F}+h_{AB,F}\log N_{AB}+\log J_{\rm coeff},\\
P_{\times,F} &\le C_{AD,F}+h_{AD,F}\log N_{AD}+\log J_{\rm coeff}.
\end{aligned}
\]
Both inequalities refer to the same selected coefficient. After division by the common scale \(L_{\rm en}\), the rates approach \(p,q\), the normalized logarithmic split sizes are bounded by \(r_{AB}+\delta,r_{AD}+\delta\), and the term-count charge is at most \(\delta\). Since every \(e_F\) entry is in \([0,1]\), the remaining errors tend to zero with \(\delta\). A common tolerance of \(\delta/8\) pays for two input errors, five hub errors and one term-count error. Compactness of the closed quarter disk for \(r_{AB},r_{AD}\) gives exact inequalities for \(e_F\).

*From spectral distances to prices.* The inequalities are linear in the distance table at fixed \(p,q,r_{AB},r_{AD}\), so they hold on every nonnegative multiple of \(e_F\). Pull back to the eight tested labels, approximate by such multiples and choose a convergent subsequence of the two split coefficients in the same quarter disk. This gives both inequalities for the price \(\rho\).

Finally apply Young’s inequality† in the form \(ab\le\tau a^2/2+b^2/(2\tau)\) on each bridge. The difference is \((\tau a-b)^2/(2\tau)\), with equality for positive \(a,b\) at \(\tau=b/a\). This gives exactly the claimed penalty.

∎



## 3. Averaging the crossing into a parallelogram law

The crossing inequality has quadratic costs that pass through a root-mean-square (RMS) average. This section takes the \(\tau\)-inequality of Proposition 2 and the pseudometric laws of Proposition 1 for lattice prices with a common same-branch Lipschitz bound, and produces a length on the lattice \(\mathbb Z^2\) that satisfies the parallelogram law. The calculation takes place on the lattice labels with the crossing inequality and the pseudometric laws. Section 4 supplies the labels from a fan and applies the parallelogram law to control all slopes from a few directions.

To see why the coefficient of Proposition 2 is the right one, choose \(p,q\) pointwise equal to the two long distances and average. Under the uniform same-branch Lipschitz bound, Cauchy–Schwarz† bounds the mean of each product of distances by the product of its RMS lengths, so the inequality passes to \(L\) and then to its long-step limit \(N\). At antipodal points it reads \(N(P)\Delta_b(P)+N(Q)\Delta_{-b}(Q)\le\tau(N(P)^2+N(Q)^2)+U_{\rm norm}/(2\tau)\), with \(\Delta_b(P)=2N(P)-N(P-a)-N(P-b)\) and \(U_{\rm norm}=N(a)^2+N(b)^2\). Put \(c=a+b\), \(e=a-b\) and \(F_0=N(c)^2+N(e)^2\). For a norm differentiable away from the origin, the signed difference at \(P=Mc\) tends to \(N(c)\) when \(c\ne0\), and the one at \(Q=Me\) tends to \(N(e)\) when \(e\ne0\). In each case the derivative acts on the radial direction. If either direction vanishes, its multiplier in the comparison vanishes. Taking \(\tau=1/(2M)\) would then yield \(F_0\le F_0/2+U_{\rm norm}\). The homogeneous length need not be differentiable. Pairing neighbouring differences makes the non-radial parts telescope and gives the same estimate.



The two copies of the lattice will sample the two half-fans \(x_+\to m\) and \(x_-\to m\) of Section 4 along the diagonal band. The argument proves the averaging statement for any two branches with the same-branch Lipschitz bound.

> **Proposition 3.** Let \(d_n\), \(n\ge1\), be prices on \(\{+,-\}\times\mathbb Z^2\) with same-branch bounds \(d_n((\epsilon,P),(\epsilon,P+g))\le L_0\|g\|_1\) for all \(n,\epsilon,P,g\), for some \(L_0\ge0\). Fix a free ultrafilter on the positive integers for the limiting means. Let \(\langle\,\cdot\,\rangle\) be the ultralimit of uniform averages over both branches and the boxes \(0\le i<n^2,\ 0\le k<n\), where \(P=(i,k)\). Then
> \[
> L(g)=\sqrt{\langle d_n((\epsilon,P),(\epsilon,P+g))^2\rangle},\qquad
> N(g)=\lim_{S\to\infty}L(Sg)/S=\inf_{S\ge1}L(Sg)/S
> \]
> define lengths (nonnegative, even, subadditive functions vanishing at zero, which may also vanish at nonzero steps).
>
> For either length \(\ell\in\{L,N\}\), use \(d(\xi,\eta)=\ell(\xi-\eta)\) on the eight labels in Proposition 2 and set \(p=d(x,v)\), \(q=d(y,u)\). With the arm and bridge costs defined there, for every \(\tau>0\),
> \[
> 2(p^2+q^2)\le C_{AB}+C_{AD}+\tau(p^2+q^2)+\frac{h_{AB}^2+h_{AD}^2}{2\tau}.
> \]
> The length \(N\) is homogeneous under nonnegative integer dilation, with evenness handling negative integers, and satisfies
> \[
> N(a+b)^2+N(a-b)^2=2N(a)^2+2N(b)^2.
> \]

The long-step limit has the form of the stable-norm limit used by [Cerocchi and Sambusetti](https://ar5iv.arxiv.org/html/1412.6516) in their discussion of Burago’s bounded-distance theorem. Averaging squares over expanding boxes assigns a length to each displacement, independent of the base point. That length can still fail to scale with the step size. Passing to long steps and dividing by their integer dilation gives the homogeneous length \(N\). Paired differences then supply its quadratic identity.

**Proof.** Use \(a,b\) for lattice steps and \(P,Q\) for lattice points.

1. Fix displacements and average over the lattice boxes to obtain the quadratic comparison for the RMS length \(L\).
2. Dilate the displacements and take the long-step limit to obtain the same comparison for \(N\).
3. Compare pairs of points on rays of length \(M\) at \(R\) transverse positions, with \(M\ge R\). Taking \(M=R^2\) and then \(R\to\infty\) gives the parallelogram law.

*Shift invariance.* Fixed shifts of the box preserve bounded means. A unit shift in \(k\) leaves two faces with total contribution at most \(4Cn^2\) for integrands bounded by \(C\), hence error at most \(2C/n\) after normalization. A unit shift in \(i\) similarly costs \(2C/n^2\). Bounds on the two averages separately would give a constant error.
Thus the RMS of the increment from \(P+u\) to \(P+v\) is \(L(v-u)\); only the mean is translation invariant. Minkowski's inequality† gives subadditivity, and symmetry follows by a shift.

*The crossing passes to \(L\).* The Lipschitz and metric properties bound all the quantities, while the additional crossing comparison supplies the quadratic inequality that ordinary metric axioms cannot pass to the limit. Apply it at eight fixed lattice displacements from \(P\) and take \(p,q\) pointwise to be the two crossing distances. Averaging the left side gives the sum of their two squared RMS lengths with coefficient two. Cauchy–Schwarz† bounds every mixed product on the right by the product of the corresponding RMS lengths. The remaining terms are already squares.

*Long steps.* The subadditive limit lemma (Fekete’s lemma†) gives the long-step limit and its greatest-lower-bound formula by dividing an integer into multiples of a fixed positive integer plus a bounded remainder. This identifies the precise homogenization with the infimum, which will let the fan pass lower estimates uniform over all step sizes to \(N\). Dilate the eight displacements by \(S\) and divide the inequality by \(S^2\); every term is quadratic and survives the limit.

In the homogeneous comparison use the eight lattice labels and the arm and bridge costs of Proposition 2 with \(d(\xi,\eta)=N(\xi-\eta)\). Take \(p=N(x-v)\) and \(q=N(y-u)\) as the two rates. The inequality obtained above is
\[
2(p^2+q^2)\le C_{AB}+C_{AD}+\tau(p^2+q^2)+\frac{h_{AB}^2+h_{AD}^2}{2\tau},\qquad \tau>0.
\]
Here \(C_{AB},C_{AD}\) use the rates \(p,q\) to weight the arm distances. The RMS comparison has the same form with \(L\) in place of \(N\).

*Antipodal points.* In the homogeneous comparison for \(N\), set \(x=P,\ v=-P,\ y=Q,\ u=-Q\), with \(o=a,\ o'=-a,\ w=b,\ w'=-b\). Take \(p=2N(P)\) and \(q=2N(Q)\). Evenness pairs each outer cost, and the two bridge lengths are \(2N(a)\) and \(2N(b)\). Divide the comparison by four. Define \(\Delta_b(P)=2N(P)-N(P-a)-N(P-b)\), with \(a\) fixed, and \(U_{\rm norm}=N(a)^2+N(b)^2\). The quadratic inequality becomes
\[
N(P)\Delta_b(P)+N(Q)\Delta_{-b}(Q)
 \le\tau(N(P)^2+N(Q)^2)+U_{\rm norm}/(2\tau).
\]
This is the square-completed version of the crossing used in the model calculation (2). The reciprocal term requires a positive comparison parameter.

*Pairing.* The steps \(a,b\) are \(a_0,b_0\) in the outline. Put \(c=a+b,\ e=a-b,\ f_+=N(c),\ f_-=N(e)\), and \(K_0=N(a)+N(b)\). The smooth model of the section opening would take \(P=Mc\), \(Q=Me\). We recover its estimate without assuming smoothness. Let \(P_i=Mc+ie,\ Q_i=Me+ic\) for \(0\le i<R\le M\). Pair \(P_i\) with \(P_i-a\) and \(Q_i\) with \(Q_i-a\). The signed expression is a sum of length increments bounded individually by \(N(a),N(b)\); the undifferenced \(2N(P_i)\) would have an order-\(M\) bulk term. Expansion gives
\[
\Delta_b(P_i)+\Delta_b(P_i-a)
=2[N(P_i)-N(P_i-c)]+\delta_i-\delta_{i+1},\quad
\delta_i=N(P_i-a)-N(P_i-2a).
\]
The transverse differences are consecutive: \(P_{i+1}-a=P_i-b\) and \(P_{i+1}-2a=P_i-c\). Summing over the strip cancels them in pairs, leaving only the two endpoint differences. The analogous computation for \(Q_i\) replaces \(b\) by \(-b\). The surviving radial increments take the place of the directional derivatives in (2).

*Convexity.* A homogeneous subadditive length is convex along integer steps: the second difference is nonnegative by the triangle inequality at the doubled middle point. The last radial increment dominates the average of the first \(M\) increments. Hence
\[
N(Mc+ie)-N((M-1)c+ie)
 \ge [N(Mc+ie)-N(ie)]/M\ge f_+-2if_-/M.
\]
A reverse triangle estimate alone would only give \(-f_+\). The displacement charge is \(2if_-/M\) and the telescoping \(\delta_i\) charges at most \(2N(a)\) at the ends.

*Summation.* With \(\tau=\eta/M\) for \(0<\eta<1\), the leading right-hand terms in one comparison are \(M\eta F_0\) and \(M U_{\rm norm}/(2\eta)\), where \(F_0=f_+^2+f_-^2\). The leading term on the left is \(MF_0\) after pairing and averaging. Thus the limiting coefficient against \(U_{\rm norm}\) would be \(1/[2\eta(1-\eta)]\), minimized at \(\eta=1/2\). Use the antipodal inequality with \(\tau=1/(2M)\) at the pair \(P_i,Q_i\) and at the pair \(P_i-a,Q_i-a\). In either paired comparison the long lengths differ from \(Mf_+,Mf_-\) by at most \(2RK_0\). Replacing the linear factors by \(Mf_+,Mf_-\) costs at most \(4RK_0^2\) because \(|\Delta|\le K_0\). Each squared factor divided by \(2M\) increases by at most \((4MR+4R^2)K_0^2/(2M)\le4RK_0^2\). Adding both comparisons at each of the \(R\) positions bounds the left side below and the right side above by
\[
2RMF_0-8R^2f_+f_--2MN(a)(f_++f_-)
 \le RM(F_0+2U_{\rm norm})+24R^2K_0^2.
\]
After division the two error scales are \(R/M\) and \(1/R\). We need \(R\to\infty\) and \(R/M\to0\), so \(M=R^2\) gives \(F_0\le2U_{\rm norm}+36K_0^2/R\). Let \(R\to\infty\).

*The reverse inequality.* Apply the resulting inequality to \(a+b,a-b\). Their sum and difference are \(2a,2b\), so homogeneity yields \(4U_{\rm norm}\le2F_0\), giving equality.

∎

**Example.** Take \(a=(1,0), b=(0,1)\) in the max norm as a test of the convexity argument alone. With \(P=M(a+b)\), \(M\ge1\), both backward neighbors have length \(M\), so the single signed increment is zero. But at \(P-a\) the signed increment is one for \(M\ge2\), and \(\delta_0=0,\delta_1=1\) in the paired identity. The radial difference is one, so the pair gives \(2-1=1\). This illustrates why pairing and telescoping are needed. The max norm itself does not meet the crossing hypothesis.



## 4. The fan, the midpoint correction and the host

Proposition 1 supplies coupled placements for the fan. Proposition 3 gives the parallelogram law for the limiting fan lengths. The fan estimates below turn that law into the squared midpoint inequality. These inputs hold for all prices. Part II uses the resulting complete price space from Proposition 4b, the closure properties of prices and the pseudometric laws.

*Designing the fan.* Let \(d(x_+,x_-)=2h_0\), let \(m\) be a label at distance at most \(h_0\) from each endpoint, and put \(b_z=d(z,m)\) and \(G=b_z^2-\tfrac12(d(z,x_+)^2+d(z,x_-)^2)\). The target is \(G\le-h_0^2\). So run two paths from \(x_\pm\) to \(m\) along which the signed changes of the squared distance to \(z\) average to \(G\), and from each point of each path draw the ray toward \(z\). To compare neighbouring paths at one height with a path that rises toward \(z\), label a point by \((i,k)\) and give it radial index \(j=i+k+n\). Direction \((1,-1)\) keeps \(j\) fixed, \((1,0)\) raises \(j\) by one, and \((1,-1-a_{\rm sh})\) lowers it by \(a_{\rm sh}\). For each fixed nonnegative integer decrease \(a_{\rm sh}S\), the shift \(n\) keeps the decreased radial index nonnegative once \(n\ge a_{\rm sh}S\). The fan turns the desired CN correction into the first-order term of a comparison of squares, and the parallelogram law is what makes the squared length of \((1,-1-a_{\rm sh})\) a controlled quadratic in \(a_{\rm sh}\).

*The small case.* Take \(h_0>0\), \(n=T=2\), and a branch whose base steps have length \(h_0/4\). The radial denominator is \(8\). At \((1,0)\) the radial index is \(3\). Its neighbors \((2,-1),(2,0),(2,-2)\) have radial indices \(3,4,2\). The first comparison stays at one level and costs at most \((5/8)(h_0/4)=5h_0/32\). In the third, the distance to \(z\) changes from \(5g_1/8\) to \(6g_2/8\), where \(g_i\) is the distance from the \(i\)th base point to \(z\). Squaring that signed change is the source of the mixed term in the proof. Such a branch occurs on a scaled cut metric with segment labels supplied by Proposition 1. The small grid exhibits the directions, while the growing box removes the boundary error.

*The scales.* Take width \(n^2\), offset and transverse width \(n\), radial denominator \(n^2T\), and multiply distances by \(n^2\). For fixed integer \(T\ge2\) and sufficiently large \(n\), fixed lattice shifts lose a fraction \(O(1/n)\) of the box, the initial radial fraction is at most \(2/(nT)\), and a traverse of the width changes the radial fraction by \(1/T\). A transverse width and offset of order \(n^2\) would leave an initial error of order \(1/T\), exactly the order to be measured. The two widths must both grow for shifts of the averaging box, while the transverse width and offset must be small compared with the horizontal width to make the initial radial fraction negligible. The choice \(n^2\times n\) meets both requirements.



### Curvature from the fan

> **Proposition 4a.** For any field \(K\), price \(d\), and labels \(x_+,x_-,m,z\) with \(d(x_+,x_-)=2h_0\) and \(d(x_\pm,m)\le h_0\),
> \[
> d(z,m)^2\le \tfrac12[d(z,x_+)^2+d(z,x_-)^2]-h_0^2.
> \]

### What the sheared step measures

In a smooth model of the sheared direction with \(a_{\rm sh}\ge0\), let \(b_z=d(z,m)\) and \(C_z=h_0+b_z\). Let \(g=g_\pm(t)\) be the distance to \(z\) along each base branch parametrized at speed \(h_0\). Then \(g\) is \(h_0\)-Lipschitz and bounded by \(C_z\). The change in distance to \(z\) has signed rate
\[
(1-\theta t)g'(t)+a_{\rm sh}\theta g(t).
\]
Let \(\langle\cdot\rangle\) denote the average over the two branches and \(0\le t\le1\), so \(\langle g^2\rangle=\Lambda\). The squared speed is at least the square of this radial rate. On expanding, discard the pure horizontal square and retain the signed cross term \(a_{\rm sh}\theta(1-\theta t)(g^2)'\). The endpoint values give \(\langle(g^2)'\rangle=G\), and \(|(g^2)'|\le2h_0 C_z\). The model therefore gives the lower bound
\[
a_{\rm sh}^2\theta^2\Lambda+a_{\rm sh}(\theta G-2\theta^2 h_0 C_z).
\]
The point of the calculation is the endpoint difference \(G\). Taking absolute values before averaging would erase it. The discrete argument below replaces \(1-\theta t\) by a remaining radial fraction \(\omega\) with \(1-\omega\le2\theta\), giving \(4h_0 C_z\) in place of \(2h_0 C_z\) in the error.

**Proof.** Write \(b_z=d(z,m)\), \(C_z=h_0+b_z\) and \(G=b_z^2-\tfrac12[d(z,x_+)^2+d(z,x_-)^2]\). The aim is \(G+h_0^2\le0\). At \(z=x_+\) the midpoint square is \(h_0^2\) and the mean endpoint square is \(2h_0^2\). Then \(G=-h_0^2\), so the midpoint inequality is sharp.

1. Fix the radial refinement factor \(T\ge2\), put \(\theta=1/T\), and fix the slope \(a_{\rm sh}\) and step length \(S\) before refining the lattice.
2. Obtain the full-traverse, fixed-level and vertical estimates. Keep the sign of the change in squared distance to \(z\) for the sheared step.
3. Divide the averaged bounds by \(S^2\) and use the long-step infimum from Proposition 3. Compare the two slope bounds, let \(a_{\rm sh}\to\infty\) at fixed \(T\), then let \(T\to\infty\).

*The grid.* Fix an integer \(T\ge2\), put \(\theta=1/T\), and use a grid with horizontal width \(m_{\rm grid}=n^2\), transverse width \(n\), and offset \(n\). Use the coupled placements of Proposition 1 to divide each branch \(x_\epsilon\to m\), \(\epsilon\in\{+,-\}\) into \(m_{\rm grid}\) parts, with base points \(u_{\epsilon,i}\). Then divide all rays from these points to \(z\) into \(m_{\rm grid}T\) parts, again with a common threshold.

The initial and final base points are at distance zero from \(x_\epsilon,m\); the two copies of the tip remain at distance zero when moved to the same radial level.
Put \(g_i=d(u_{\epsilon,i},z)\) on each branch. Its successive changes are at most \(h_0/m_{\rm grid}\), and \(g_i\le C_z\). At site \((i,k)\) use base index \(i\) and radial index \(j=i+k+n\), clamping both indices to their legal intervals on the whole lattice. The sum \(i+k\) is constant along \((1,-1)\), and the offset \(n\) ensures \(j\ge n\) in the averaging box. This makes any fixed decrease \(a_{\rm sh}S\) legal at the lower end for sufficiently large \(n\).

The exact distance from the site to \(z\) is \((1-j/(m_{\rm grid}T))g_i\) with the clamped indices. At a common radial index a base comparison contracts by the remaining fraction, and a vertical move costs the change in fraction times \(g_i\). The transverse width tends to infinity but gives only \(O(1/(nT))\) variation in radial fraction. A full horizontal traverse gives order \(1/T\). Rescaling by \(m_{\rm grid}\) preserves both the horizontal speed and the radial change.
Clamping is \(1\)-Lipschitz, so the rescaled tables on both lattices satisfy Proposition 3 with a common same-branch bound, for example \(h_0+\theta C_z\) times \(\ell_1\) displacement. They are prices by pullback and scaling. Write \(N\) for their homogeneous length, \(\Lambda=\langle g_i^2\rangle\), and \(q_{\rm fan}(a_{\rm sh})=N(1,-1-a_{\rm sh})^2\) for every integer \(a_{\rm sh}\).

*Traverse.* For fixed positive integer \(S\) telescope the signed changes of the distance to each branch's own endpoint in direction \(S(1,0)\). Summation over \(i\) leaves the last and first \(S\) values. At the first face the potential is at most \(Sh_0/m_{\rm grid}+(S+2n)\theta C_z/m_{\rm grid}\), which tends to zero. At the far face the base is clamped at \(m\), and for each \(k\) both radial tips agree at their common level. The sum of their distances to the endpoints is at least \(2h_0\). Multiplying increments by \(m_{\rm grid}\), averaging and using RMS domination of the signed mean gives \(L(S(1,0))\ge Sh_0\), in the notation of Proposition 3. Taking the infimum of \(L(S(1,0))/S\) over positive integers \(S\) gives \(N(1,0)\ge h_0\), so \(q_{\rm fan}(-1)\ge h_0^2\). Local upper bounds on steps alone would not supply the lower bound.

*Fixed level and vertical step.* A step \((1,-1)\) preserves \(j\), so its rescaled cost is at most \((1-j\theta/m_{\rm grid})h_0\). In the box \(j/m_{\rm grid}-i/m_{\rm grid}\to0\) uniformly, \(i/m_{\rm grid}\) has limiting mean \(1/2\), and its square is bounded by one. Hence \(q_{\rm fan}(0)\le h_0^2(1-\theta+\theta^2)\). A uniform bound \(h_0\) would lose \(-\theta h_0^2\).
A vertical step changes \(j\) by one, giving the rescaled bound \(\theta g_i\), hence \(N(0,1)^2\le\theta^2\Lambda\).

The upper index for that step is at most \(m_{\rm grid}+2n-1\), within \(m_{\rm grid}T\) for \(n\ge2\). At \(T=1\) the upper buffer would fail.

*Sheared step.* Fix integers \(a_{\rm sh}\ge0,\ S\ge1\) before sending \(n\) to infinity. A step \(S(1,-1-a_{\rm sh})\) decreases the radial index by \(a_{\rm sh}S\). Since its initial index ranges from \(n\) to \(m_{\rm grid}+2n-2\), eventually both indices are legal; the lower buffer requires \(n\ge a_{\rm sh}S\). Put \(\omega=1-j\theta/m_{\rm grid},\ g'=g_{i+S}\), with the base index clamped. Reverse triangle comparison with \(z\) bounds the rescaled distance below by \(|m_{\rm grid}\omega(g'-g_i)+a_{\rm sh}S\theta g'|\).
On squaring, \(2g'(g'-g_i)=g'^2-g_i^2+(g'-g_i)^2\). Dropping nonnegative squares keeps the signed cross term. The square difference times \(m_{\rm grid}\) has absolute value at most \(2C_zSh_0\) because the difference of lengths costs \(Sh_0/m_{\rm grid}\) and their sum is at most \(2C_z\). The two squares separately need not be bounded after multiplying by \(m_{\rm grid}\). Replacing \(\omega\) by one incurs error at most \((2\theta)(a_{\rm sh}S\theta)(2C_zSh_0)\), using \(m_{\rm grid}+2n\le2m_{\rm grid}\).
Thus the mean square is at least the mean of
\[
(a_{\rm sh}S\theta)^2 g'^2+a_{\rm sh}S\theta m_{\rm grid}(g'^2-g_i^2)-4a_{\rm sh}S^2\theta^2h_0 C_z.
\]
The shifted square has mean \(\Lambda\). The signed difference telescopes to \(S G\) after averaging the two branches: the last \(S\) values tend to \(b_z^2\), and the first \(S\) values on branch \(\epsilon\) tend to \(d(z,x_\epsilon)^2\). An absolute-value estimate on the cross term would permit an order-\(\theta\) error. Dividing by \(S^2\) and using the infimum in Proposition 3 therefore gives \(q_{\rm fan}(a_{\rm sh})\ge a_{\rm sh}^2\theta^2\Lambda+a_{\rm sh}(\theta G-4\theta^2h_0 C_z)\).

*Comparison.* The second difference of \(q_{\rm fan}\) is \(2N(0,1)^2\) by the parallelogram law, so for \(a_{\rm sh}\ge1\),
\[
q_{\rm fan}(a_{\rm sh})\le q_{\rm fan}(0)+a_{\rm sh}[q_{\rm fan}(0)-q_{\rm fan}(-1)+\theta^2\Lambda]+a_{\rm sh}^2\theta^2\Lambda.
\]
The traverse needs a lower bound because its square \(q_{\rm fan}(-1)\) is subtracted in the coefficient of the slope. The radial upper bound \(N(0,1)^2\le\theta^2\Lambda\) supplies the same quadratic coefficient as the sheared lower bound, so comparison leaves only the linear terms and a bounded constant. The same quadratic coefficient \(\theta^2\Lambda\) cancels. With
\(\Delta=\theta G-4\theta^2h_0 C_z-q_{\rm fan}(0)+q_{\rm fan}(-1)-\theta^2\Lambda\), comparison gives \(a_{\rm sh}\Delta\le q_{\rm fan}(0)\). Letting \(a_{\rm sh}\to\infty\) at fixed \(T\) gives \(\Delta\le0\).
Using the first three estimates and \(\Lambda\le C_z^2\) now gives \(G+h_0^2\le\theta(h_0^2+C_z^2+4h_0 C_z)\). Let \(T\to\infty\).

∎

**Example.** Take a segment with endpoints \(x_+,x_-\) at distance \(2h_0>0\) and midpoint \(m\), as supplied by the Example of Section 1, and test at \(z=x_+\). Along the branch from \(x_+\) the base distance to \(z\) at fraction \(t\) is \(th_0\), and along the branch from \(x_-\) it is \((2-t)h_0\). So \(b_z=h_0\), \(C_z=2h_0\), \(G=h_0^2-\tfrac12(0+4h_0^2)=-h_0^2\), and \(\Lambda=\tfrac12(\tfrac13+\tfrac73)h_0^2=\tfrac43h_0^2\). The signed telescope returns \(\tfrac12[(h_0^2-0)+(h_0^2-4h_0^2)]=-h_0^2\), which is \(G\). The sheared lower bound reads \(q_{\rm fan}(a_{\rm sh})\ge\tfrac43a_{\rm sh}^2\theta^2h_0^2-a_{\rm sh}\theta h_0^2(1+8\theta)\), and the conclusion reads \(0\le13\theta h_0^2\). The first-order term \(-\theta h_0^2\) from the sheared step and the first-order term \(-\theta h_0^2\) from the fixed level cancel exactly, and only the second-order remainder is left. The midpoint estimate is an equality here. Losing a fixed multiple of \(\theta h_0^2\) in either estimate would leave a first-order error.

Proposition 4a is the midpoint inequality for one midpoint and one test point of a price. The host needs midpoints for all pairs, including pairs of midpoints, and all limits. Once CN holds on the midpoint terms, the same inequality controls their limits in the completion.

> **Proposition 4b.** For every field \(K\) and price \(d\) on \(Y\), there are a complete CN space \(X\) with price metric and a map \(Y\to X\) preserving every distance.

**Proof.** Adjoin formal midpoint labels by depth. At each stage extend all existing pairs simultaneously by the half-half placement from Proposition 1.

If the endpoints are distinct at distance \(d_0>0\), weights \(\lambda,1-\lambda\) would give upper bounds \((1-\lambda)d_0,\lambda d_0\); both are at most \(d_0/2\) precisely at equal weights. The triangle inequality forces the halves.

Every pair has its distance frozen once both depths are present, and its new midpoint distance is fixed one stage later. Any finite pullback belongs to a single sufficiently deep stage. Quotient by zero distance to get a metric. Proposition 4a supplies the full squared-distance comparison for each such midpoint and every point of this dense set.
The CN inequality itself implies the two half-length bounds upon testing each endpoint and the triangle inequality makes them equalities. Omitting the correction would give only the length divided by \(\sqrt2\) in these two tests.

In the completion first extend the inequality in the test point by continuity for the same midpoint. Then approximate the two endpoints. If their discrepancies from a second pair are each at most \(e\) and the first pair has length \(2h_0\le R\), use the second midpoint bound at the first midpoint. For \(h_0\ge e\) this gives \((h_0+e)^2-(h_0-e)^2=4h_0e\); for \(h_0<e\) it gives at most \((h_0+e)^2\le4e^2\). Thus for \(e\le1\) the error is at most \((2R+4)e\). A tolerance \(\min(1,\varepsilon^2/(2R+4))\) suffices for midpoint accuracy \(\varepsilon\), and the correction cancels the half-length square even for identical endpoints. The approximating midpoints are Cauchy, so completeness rather than compactness supplies their limit. Pass the midpoint inequalities to this limit. Finite tables in the completion are entrywise limits of dense finite tables, hence prices.

∎

**Remarks.** The statement allows a distance-preserving map from a pseudometric space, so labels at distance zero may coincide in the host.



## Part II. The alternative as an equality case

Part II takes the host of Proposition 4b and the closure of prices under pullback, scaling and limits. The quadrangle inequality below gives the nonnegative defects in Section 5. The segment comparison and the bound on \(\Phi\) determine interior distances in Section 6.

### Three comparisons in a complete CN space

#### Comparison 1. Quadrangles

In cyclic order \(A,B,C,D\), midpoint CN at the midpoint \(m\) of \(AC\) gives
\[
BD^2\le2(Bm^2+Dm^2)\le AB^2+BC^2+CD^2+DA^2-AC^2,
\]
where two letters denote distance. The [Berg–Nikolaev characterization](https://portal.mardi4nfdi.de/wiki/Publication:960729) of CAT(0) among geodesic spaces uses this same bound on the two squared diagonals by the four squared sides. Here the midpoint inequality of the price host gives the bound directly. If the diagonals attain the side-square bound, the first inequality forces \(Bm=Dm=BD/2\), and both midpoint inequalities are equalities. Therefore \(AB^2+BC^2=CD^2+DA^2\). Repeating with the midpoint of \(BD\) yields equal opposite sides.

#### Comparison 2. Points on a segment

We construct the unique point at fraction \(s\in[0,1]\) on a segment by minimizing \(\Theta(v)=(1-s)d(v,x)^2+sd(v,y)^2\). Its midpoint correction is \(c\,d(v,v')^2/4\) with \(c=1\). More generally, for a continuous nonnegative objective with this correction for all pairs in a nonempty closed midpoint-convex subset of a complete CN space, two approximate minimizers with errors below \(c\varepsilon^2/4\) have distance below \(\varepsilon\) because their midpoint cannot have value below the infimum. This requires positive \(c\) and accuracy tending to zero. For errors at most \(1/(n+1)\), take indices with \(n+1>4/(c\varepsilon^2)\). At \(c=0\) this Cauchy argument supplies no control.

Completeness gives a limit in the closed set, and continuity gives the minimum. At the minimum, one comparison gives a quadratic growth coefficient \(c/2\). Iteration along successive midpoints with the minimizer gives \(c(1-2^{-k})\), hence
\[
\Theta(z)\ge\Theta(v)+c\,d(z,v)^2.
\]
This is the variance inequality. For the two-endpoint objective we use \(c=1\).

For these two endpoints, testing the variance inequality at each endpoint gives \(d(v,x)\le s\,d(x,y)\), \(d(v,y)\le(1-s)d(x,y)\) at the minimizer. To see the first bound, put \(a=d(v,x)\) and \(b=d(x,y)\). The triangle inequality gives \(d(v,y)\ge|b-a|\). The variance inequality at \(x\) gives \((2-s)a^2+s(b-a)^2\le sb^2\), or \(2a(a-sb)\le0\). Testing at \(y\) exchanges the weights. The two fraction bounds are equalities because their sum is the endpoint distance. The variance inequality and the two endpoint distances give the segment comparison at the point \(v\),
\[
d(z,v)^2\le (1-s)d(z,x)^2+s\,d(z,y)^2-s(1-s)d(x,y)^2.
\]
Any other point at the same fractions has the same objective value as \(v\), so quadratic growth gives uniqueness. This is the finite weighted case of the barycenter variance inequality in [Sturm, Proposition 4.4](https://publish.illinois.edu/ymb/files/2020/04/Sturm-2003-Probability-measures-on-metric-spaces-of-nonpositi.pdf#page=15).

#### Comparison 3. A four-point bound

The metric Cauchy–Schwarz inequality of [Berg and Nikolaev](https://experts.illinois.edu/en/publications/quasilinearization-and-curvature-of-aleksandrov-spaces/) bounds the following four-point expression. Write
\[
\Phi(p,p';r,r')=d(p,r')^2+d(p',r)^2-d(p,r)^2-d(p',r')^2.
\]
Let \(q_t\) and \(q_t'\) be the points at fraction \(t=\tau/(1+\tau)\) on \([p,r']\) and \([p',r]\), where \(\tau>0\). Apply the segment comparison first along one segment and then along the other. The terms comparing the two initial endpoints have weight \((1-t)^2\), and those comparing the two final endpoints have weight \(t^2\). The two cross-distances and the two segment corrections have weight \(t(1-t)\). Together they give
\[
0\le d(q_t,q_t')^2\le (1-t)^2d(p,p')^2+t^2d(r',r)^2-t(1-t)\Phi(p,p';r,r').
\]
Dividing by \(t(1-t)\) gives
\[
\Phi(p,p';r,r')\le d(p,p')^2/\tau+\tau d(r,r')^2.
\]
Taking the infimum gives \(\Phi(p,p';r,r')\le 2d(p,p')d(r,r')\), also for zero lengths by a limit.

## 5. A rank inequality, its extremizers and their rigidity

The CN host bounds a quadrangle defect on every price table. The rank graph lets us average these defects with exact orbit multiplicities, which gives the non-strict bound against which \(\mathrm{Contracting}(K)\) is measured. The host supplies the quadrangle inequality, and the price pseudometric laws bound distances along paths. Equality in the mean controls every transversal frame, including the changes of frame needed to recover individual squared distances. If contraction fails, each size \(\mu\ge3\) supplies a price on \(\mathcal M_\mu\) whose squared distance is rank, and Section 6 uses its diagonal matrices as the vertices of a cube.



### Averaging the quadrangle defect

Call a finite family of matrices **transversal** if their column spaces form a direct sum and their row spaces also form a direct sum. Equivalently there are common invertible matrices \(P,Q\) expressing every member as \(PD_SQ\) for pairwise disjoint coordinate sets \(S\), where \(D_S\) is diagonal with ones on \(S\).

> **Proposition 5a.** For any price \(d\) on \(\mathcal M_\mu\) and integers \(i,j\ge0\) with \(i+j\le\mu\), \(M_{i+j}\le M_i+M_j\). In particular \(M_r\le rM_1\) for \(0\le r\le\mu\). If \(M_\mu=\mu M_1\), every quadrangle \((a,a+U,a+U+V,a+V)\) for a transversal pair \(U,V\) has equality of its side-square sum and diagonal-square sum, and its opposite sides have equal lengths.[^normalized-equality]

[^normalized-equality]: The proof assistant checked the equality statement with \(M_1=1\) and \(M_\mu=\mu\), the case used in Proposition 5c.

**Proof.** Realize \(d\) in a host by Proposition 4b. The host distances agree with \(d\) on the given labels. Comparison 1 applies to quadrangles on those labels. We describe transversal pairs by common masks and use their average to determine the equality case.

A transversal frame consists of the four points \(a,a+U,a+U+V,a+V\) for a transversal pair \(U,V\). Its quadrangle defect is the sum of its squared sides minus the sum of its squared diagonals.

*Common masks.* A rank decomposition pairs a basis of the column space with a basis of the row space. Transversality lets both combined lists be extended to ambient bases with the same index for each pair, which proves the common-mask description. Individual normal forms would lose that pairing.

*Averaging.* Fix disjoint coordinate sets of sizes \(i,j\), and make their masks \(U,V\) into \(PD_SQ,PD_TQ\) with uniform independent invertible \(P,Q\). Use a uniform independent base \(a\). Every rank-\(r\) orbit sample is uniform by transitivity and equal fiber size, and translating the base by an increment preserves its conditional uniform law. Both diagonals have increment \(U+V\) since the field of the matrices is binary. Thus the expected nonnegative defect is \(2(M_i+M_j-M_{i+j})\), without taking an average of prices as a new price. Iteration and \(M_0=0\) give the non-strict rank bound.

*Equality.* Under the equality hypothesis, \(\mu M_1=M_\mu\le M_r+M_{\mu-r}\le\mu M_1\) forces both rank bounds to be equalities, for every \(r\). With \(M_r=rM_1\) at every rank, the mean defect vanishes for every split \(i+j\le\mu\). Every transversal frame of the given ranks occurs with positive probability, so the defect is zero on each one. A positive \(M_1\) permits scaling to \(M_1=1\). If \(M_1=0\), the rank bounds give zero on every rank, so every distance vanishes.

∎

**Remarks.** This is an orbit average of scalar comparisons. The proof uses neither a representation in Hilbert coordinates nor invariance of the original table under the orbit action.

**Example.** The identity for the mean defect uses no property of the table, so it can be tested on any table that satisfies the quadrangle comparison. Take \(\mu=2\) and let \(d(a,a')\) be \(1\) if the \((1,1)\) entries of \(a,a'\) differ and \(0\) otherwise. Of the nine rank-one increments four have \((1,1)\) entry one, and of the six invertible increments four do. So \(M_1=4/9\), \(M_2=2/3\), and the mean defect of the split \(1+1\) is \(2(8/9-2/3)=4/9\). On a single frame the defect is \(4\) when both \(U\) and \(V\) have \((1,1)\) entry one, because then all four sides are charged and both diagonals, with increment \(U+V\), are free. Otherwise it is \(0\). Such frames have probability \(1/9\), which recovers \(4/9\). The mean defect therefore measures how often a diagonal cancels. Equality \(M_2=2M_1\) would forbid this cancellation on every sampled frame. The table with \(d^2=\operatorname{rank}\) has \(M_r=r\) for \(0\le r\le\mu\) and zero defect on every transversal frame.

### Attainment and rigidity

> **Proposition 5b.** If contraction fails over \(K\), then for each integer \(\mu\ge2\) there exists a price \(d\) on \(\mathcal M_\mu\) with \(M_1(d)=1\) and \(M_\mu(d)=\mu\).

[Mendel, §4.1, Theorem 3 and Lemma 5](https://arxiv.org/pdf/0710.1994v3#page=6) states the [Bourgain–Milman–Wolfson](https://cris.tau.ac.il/en/publications/on-type-of-metric-spaces/) distortion dichotomy and gives the related statement that saturation of the cube inequality yields distortion with infimum one. Here normalization at each matrix size gives an exact extremizer in the closed price class.

**Proof.** Put \(s_n=\sqrt{\mu-1/(n+1)}\), \(n\ge0\). Failure of the uniform contraction inequality gives a witness at each \(s_n\), which has \(M_1>0\) by Proposition 5a. Divide distances by \(\sqrt{M_1}\) to enforce \(M_1=1\). The normalization prevents a zero limit and makes all witnesses bounded by a fixed constant at this size.
There are \(c=2^{\mu^2}(2^\mu-1)^2\) rank-one samples, since a binary rank-one matrix has unique nonzero vector factors. Each rank-one square is at most the entire sum \(c\), so paths of at most \(\mu\) rank-one steps bound every distance by \(\mu\sqrt c\). This average-to-maximum estimate depends on \(\mu\).
The price condition is closed and the finite coordinate box is compact. Continuity of the means gives a limit with \(M_1=1\) and \(M_\mu=\mu\). By Proposition 5a the limit attains the maximum of \(M_\mu\) among prices with \(M_1=1\), which is the maximum used in the outline. A zero rank-one mean would also have zero top mean.

∎

**Remarks.** Any sequence of squared targets in \([1,\mu)\) tending to \(\mu\) gives the same limit argument. A separate compactness argument is used at each fixed \(\mu\).

> **Proposition 5c.** Let \(\mu\ge3\) and let \(d\) be a price on \(\mathcal M_\mu\) with \(M_1(d)=1\) and \(M_\mu(d)=\mu\). Then for every pair of matrices \(a,a'\),
> \[
> d(a,a')^2=\operatorname{rank}(a-a').
> \]

The three-term identity below is the Fréchet functional equation for squared norms, here restricted to transversal triples, as described by [Malejki, p. 70, equation (3)](https://rep.up.krakow.pl/xmlui/bitstream/handle/11716/10093/AF160--06--Stability-of-a-generalization--Malejki.pdf). The binary exchanges that follow eliminate the mixed terms without translation invariance.

**Proof.** By Proposition 5a every transversal quadrangle has zero defect and equal opposite sides. We polarize, prove additivity of the mixed term on transversal triples, show by exchanges that the mixed term is one number at each base, kill that number by a reflection, and then fix the scale.

*Polarization.* Write \(n_a(U)=d(a,a+U)^2\) and \(b_a(U,V)=(n_a(U+V)-n_a(U)-n_a(V))/2\). Polarization removes both separate costs; it gives zero for one zero increment, and for two equal increments it is \(-n_a(U)\) in characteristic two. Its vanishing on disjoint directions will drive the rank induction.
On transversal pairs, opposite-side equality yields \(n_{a+V}(U)=n_a(U)\). The other diagonal square is \(2n_a(U)+2n_a(V)-n_a(U+V)\), so \(b_{a+U}(U,V)=-b_a(U,V)\).

*Additivity.* For a transversal triple \(U,V,W\), abbreviate \(n_a(U+V)\) by \(n_{UV}\) and likewise for other subscripts. Evaluate the square from \(a+U+V\) to \(a+W\) using the frame at \(a\) with increments \((U+V,W)\) and the frame at \(a+U\) with increments \((V,U+W)\). Equating the two evaluations gives
\[
2n_{UV}+2n_W-n_{UVW}
 =2n_V+2(2n_U+2n_W-n_{UW})-(2n_U+2n_{VW}-n_{UVW}).
\]
Consequently \(n_{UVW}=n_{UV}+n_{UW}+n_{VW}-n_U-n_V-n_W\), and \(b_a(W,U+V)=b_a(W,U)+b_a(W,V)\). This identity allows blocks of any ranks in the transversal triple.

*The exchange claim.* We use the exchange twice. The first application makes the mixed term constant on transversal rank-one pairs at a fixed base. After reflection forces it to vanish, the second makes the squared lengths of rank-one steps equal. Fix \(W\) with \(\operatorname{rank}W+2\le\mu\), and any real-valued function \(\varphi\) additive on \(V_1,V_2\) whenever \(W,V_1,V_2\) are transversal. Then \(\varphi\) is constant on rank-one partners of \(W\). A direct comparison may involve partners with dependent row or column directions modulo \(W\). We change one vector factor at a time.
Choose \(u,v\) independent modulo the column space of \(W\) and \(x,y\) independent modulo its row space. An independent partner exists after one nonzero quotient direction is fixed because the quotient dimension is at least two.
The decompositions
\[
ux^{\mathsf T}+vy^{\mathsf T}=u(x+y)^{\mathsf T}+(u+v)y^{\mathsf T}
\]
are both transversal to \(W\). Thus \(\varphi(ux^{\mathsf T})-\varphi(u(x+y)^{\mathsf T})=\varphi((u+v)y^{\mathsf T})-\varphi(vy^{\mathsf T})\). Replace \(x\) by \(x+y\). Since \((x+y)+y=x\), the left difference changes sign and the right stays fixed. Both differences vanish over the reals. For row vectors \(x,x'\) in distinct nonzero quotient classes, take \(y=x+x'\). Its class is independent of the class of \(x\), and the exchange replaces \(x\) by \(x'=x+y\). Two lifts of the same class can be linked through a third vector in a distinct nonzero class. Therefore either factor can be changed arbitrarily among its admissible vectors, proving the claim.

*One mixed term at each base.* Apply the claim to \(\varphi(V)=b_a(W,V)\) for rank-one \(W\). The exchanges connect all rank-one partners of a fixed first argument and give the same mixed term on each of those pairs. Symmetry and a common rank-one partner of any two first arguments then give one mixed term \(\lambda(a)\) for all transversal rank-one pairs. To find the common partner choose each vector outside the corresponding joint span, whose dimension is at most two.

*Reflection.* For a transversal rank-one triple \(U,V,W\), translating by \(U\) flips \(\lambda\), and translating by \(V\) flips it again. Thus \(\lambda(a+U+V)=\lambda(a)\). Additivity at both base points and reflection across \(U+V\) give
\[
b_{a+U+V}(U+V,W)
=2\lambda(a+U+V)
=2\lambda(a),
\qquad
b_{a+U+V}(U+V,W)=-b_a(U+V,W)=-2\lambda(a).
\]
Hence \(\lambda(a)=0\). The comparison uses the third direction \(W\) at both base points.

*Scale and induction.* Take any transversal pair \(U,V\), and write it in a common frame on disjoint coordinate sets \(S,T\). Let \(U_i\) be the singleton increment at coordinate \(i\) in that frame. Split off one singleton at a time in the second argument using the triple identity. Symmetry permits the same splitting in the first argument. Blocks on disjoint sets in a common frame are transversal at every split, so
\[
b_a(U,V)=\sum_{i\in S}\sum_{j\in T}b_a(U_i,U_j)=0.
\]
Each summand vanishes by the reflection argument, which applies to transversal pairs of distinct singletons. This gives \(n_a(U+V)=n_a(U)+n_a(V)\), the additivity needed to apply the exchange claim with \(W=0\) and \(\varphi=n_a\). Hence all rank-one squares at \(a\) are equal. Opposite sides transport the common value across every rank-one step by testing a transversal partner. Such steps connect all matrices. The normalized mean divides by the sample count, so the common rank-one square is \(1\). In any common frame the square is consequently the number of indices in its block, which is the rank.

∎

**Remarks.** Choosing vectors outside the joint spans uses \(\mu\ge3\). Merely choosing them outside the union of two binary lines can work in dimension two, but does not supply the independent triple used in the reflection.

**Example.** In dimension three take \(W=E_{33}\), where \(E_{ij}\) is one in entry \((i,j)\) and zero elsewhere. The increments \(E_{11}\) and \(E_{12}\) share a column direction, so triple additivity does not compare them directly. Take \(u=e_1\), \(v=e_2\), \(x=e_1\) and \(y=e_2\) in the exchange. The two decompositions of \(E_{11}+E_{22}\) equate the mixed terms of \(E_{11}\) and \(E_{11}+E_{12}\) against \(W\). Keep \(u,v\) and take \(x=e_1+e_2\), \(y=e_1\) for the next exchange. The row directions are again independent modulo \(W\), and now \(x+y=e_2\), so the same argument equates the mixed terms of \(E_{11}+E_{12}\) and \(E_{12}\) against \(W\). The two moves give equality for the original pair before reflection forces the common value to vanish.



## 6. Interpolation inside the host, and the alternative

Under failure of contraction, the price with squared distance equal to rank restricts on the diagonal binary matrices to the vertex metric of a Euclidean cube. The outline began with the obstacle that interior points of such a cube have no evident price. This section removes it. The price realization from Proposition 4b makes it possible to interpolate between the vertices of Proposition 5c without leaving the price class, and the proof of the Theorem follows. The filling itself is a statement about complete CN spaces and uses nothing else. The inductive invariant is all pairwise distances on the partially filled cube, including distances between points on different new segments.



> **Proposition 6.** Let \(X\) be a complete CN space and let \(f:\{0,1\}^\mu\to X\) give squared distances equal to Hamming distance, the number of coordinates in which the vertices differ, for every pair of vertices. There is an extension \(\mathcal F:[0,1]^\mu\to X\) with
> \[
> d(\mathcal F(x),\mathcal F(y))^2=\sum_{i=1}^{\mu}(x_i-y_i)^2
> \quad\text{for every }x,y\in[0,1]^\mu.
> \]

The Flat Quadrilateral Theorem is a classical comparison for this rigidity ([Bridson and Haefliger, II.2.11](https://webhomes.maths.ed.ac.uk/~v1ranick/papers/bridsonhaefligerx.pdf), with background in [Poulsen](https://arxiv.org/abs/2406.09883)). [Poulsen, Theorem 3.4.6](https://arxiv.org/pdf/2406.09883v2#page=22) states a threshold of at least \(2\pi\) for the sum of four comparison angles. The argument below uses distances only, through a four-point form whose equality passes to subsegments.

**Proof.** Fill coordinates in order. Given an isometry on the skeleton with the first \(j\) coordinates in \([0,1]\) and the rest binary, interpolate each unit segment in coordinate \(j+1\). The two endpoints remain fixed. The invariant requires comparison of every new point with every other new point, even across distinct segments. Comparison 2 supplies the points. We pass equality in Comparison 3 to subsegments, compute the squared distances from the starting endpoints, and use them to determine the distance between the new points.

*The target.* From here on \(x,u\) and \(y,y_1\) are the endpoints of two unit segments in the new coordinate, with \(x,y\) at its value zero. Let \(\sigma\) be the sum of squared differences in the other coordinates. By induction the endpoint distances satisfy
\[
d(x,y)^2=d(u,y_1)^2=\sigma,
\qquad d(x,y_1)^2=d(u,y)^2=\sigma+1.
\]
For points \(a,b\) at fractions \(s,t\) along \([x,u]\), \([y,y_1]\), we seek \(d(a,b)^2=\sigma+(s-t)^2\). The endpoint distances saturate the four-point bound above, and splitting that equality gives the interior distances.

*Equality passes to subsegments.* The endpoint squares give \(\Phi(x,u;y,y_1)=2\). Cutting at \(a,b\) gives the identity
\[
\Phi(x,u;y,y_1)=\Phi(x,a;y,b)+\Phi(x,a;b,y_1)
+\Phi(a,u;y,b)+\Phi(a,u;b,y_1).
\]
The distances to the cut points cancel from the sum. The four bounds sum to \(2[s+(1-s)][t+(1-t)]=2\). Since each term is at most its bound, all four attain theirs. The first term gives
\[
d(x,b)^2+d(a,y)^2-\sigma-d(a,b)^2=2st.
\]

*Equal fractions.* For \(s=t\), apply the bound to \(\Phi(x,y;a,b)\). Since \(d(x,a)=d(y,b)=s\), the two mixed squares sum to at most \(2s^2+2\sqrt \sigma\,d(a,b)\). The equality just proved gives \((d(a,b)-\sqrt \sigma)^2\le0\). The segment comparison bounds each mixed square by \(\sigma+s^2\), and their sum equals \(2\sigma+2s^2\), so each attains its bound.

*General fractions.* For general \(s,t\), compute \(d(x,b)^2\) by pairing \(b\) with a point at fraction \(t\) on the first segment. Compute \(d(a,y)^2\) by pairing \(a\) with a point at fraction \(s\) on the second. This gives \(\sigma+t^2\) and \(\sigma+s^2\), respectively. Substitution gives \(\sigma+(s-t)^2\). Applying this comparison to every pair of segments at each stage preserves the entire cube metric.

∎

**Remarks.** The induction works with any coordinate order.

**Example.** Take two distinct rows of the binary square with \(\sigma=1\). For fractions \(1/4\) and \(3/4\), the equal-fraction comparisons give mixed squares \(25/16\) and \(17/16\). The bound on the first pair of subsegments is attained at \(2(1/4)(3/4)=3/8\). The unknown squared distance is therefore \(25/16+17/16-1-3/8=5/4\). The row lengths and the distances from each new point to its own row endpoints alone would leave this cross-row distance undetermined. The second coordinate is filled next. The two unit segments over the first-coordinate values \(1/4\) and \(3/4\) have \(\sigma=1/4\), and their crossed endpoint squares are the value \(5/4\) just computed. At fractions \(0\) and \(1/2\) the formula returns \(1/4+1/4=1/2\).

### Conclusion of the alternative

**Proof of the Theorem.** In the absence of contraction choose \(\mu=k+3\) for a target map \(E:V\to\mathbb R^k\). Propositions 5b and 5c give a price with rank as squared distance on \(\mathcal M_\mu\); the diagonal masks have Hamming squared distances. Apply Propositions 4b and 6 to get a Euclidean cube in a price host. Choose \(R=1+\sum_{v,i}|E_i(v)|\). Then \(R>0\), even for an empty or zero input, and \((E_i(v)+R)/(2R)\) sends the coordinate range to \([0,1]\), with \(-R,R\) mapping to \(0,1\). Pad by zeros in the remaining coordinates. The padded coordinates contribute zero, and squared distances in the cube are the target squared distances divided by \(4R^2\). The pullback of the price metric and rescaling by \(2R\) gives the required table. If contraction holds the other branch is immediate.

∎

**Remarks.** Any positive \(R\) bounding all absolute coordinates works; the sum avoids a maximum over an empty set. Any size \(\mu\ge\max(3,k)\) suffices.

**Example.** For the three points \((-1,-1),(0,-1),(1,1)\) of the plane, \(k=2\), \(\mu=5\) and \(R=1+5=6\). The points go to \((5/12,5/12)\), \((6/12,5/12)\), \((7/12,7/12)\), padded by three zeros. Their squared distances in the cube are \(1/144,\ 8/144,\ 5/144\). Rescaling distances by \(2R=12\) multiplies the squares by \(144\) and returns \(1,8,5\) as the squared distances. The size-three calculation used the smaller box \(R=1\) and size \(3\) for the same configuration, which the remarks permit.



## Related work

The [Bourgain–Milman–Wolfson](https://cris.tau.ac.il/en/publications/on-type-of-metric-spaces/) cube dichotomy, as presented in [Naor’s survey, §2.4](https://ar5iv.arxiv.org/html/1205.5993), gives Hamming cubes with distortion arbitrarily close to one in the absence of metric type greater than one in their sense. The comparison of diagonals with sides is Enflo’s, as stated by [Lafont and Prassidis](https://ar5iv.arxiv.org/html/math/0412219). [Berg and Nikolaev](https://portal.mardi4nfdi.de/wiki/Publication:960729) characterize CAT(0) among geodesic spaces by the quadrilateral inequality. The proof builds a complete nonpositively curved space, called the price host because its metric is itself a price. It obtains the uniform rank bound by averaging the host’s quadrangle comparison over four-point frames formed by two binary matrix increments with independent row and column spaces. Write \(M_r\) for the mean squared distance over rank-\(r\) differences. At each size \(\mu\ge3\), the normalized equalities \(M_1=1\) and \(M_\mu=\mu\) force the pointwise identity \(d(a,a')^2=\operatorname{rank}(a-a')\). The proof then fills the resulting cube inside the price class.

Strassen introduced spectral points in his work on asymptotic tensor restriction, as described by [Christandl et al.](https://arxiv.org/abs/1709.07851v3). [Christandl et al.](https://arxiv.org/abs/1709.07851) give universal examples over \(\mathbb C\) through quantum functionals. [Alman et al.](https://arxiv.org/abs/2604.01386) show that Strassen’s upper support functionals on the edges of the parameter triangle are spectral points over arbitrary fields.

For wires, [Anand](https://arxiv.org/html/2611.36285v1) derives the pseudometric laws for spectral wire prices and proves a sharp five-point inequality for CAT(0) spaces, without claiming that these inequalities characterize spectral wire metrics. [Zhou, Lemma 5.1 and §5.3](https://arxiv.org/html/2610.34273v3#S5) bounds asymptotic rank using triangle inequalities and the constraint that \(J-2P\) be copositive, meaning its quadratic form is nonnegative on entrywise nonnegative vectors. Here \(P\) is the unscaled spectral wire table and \(J\) is the all-ones matrix. The triangle inequalities persist under scaling and limits, while the stated copositivity constraint concerns the unscaled spectral table. Here we ask the converse question for Euclidean tables: when do prescribed Euclidean distances arise as limits of scaled wire tables?

Several recent results give estimates for the crossing, and the sources cited here do not settle priority among them. [Majdoddin](https://arxiv.org/html/2610.41622) describes a two-term identity for twice the crossing on a three-bit block, with each term of low rank across its designated cut. [Zhou](https://arxiv.org/html/2611.38525v1) reports integral crossing identities in §1.6 and gives in Lemma 6.7 a decomposition whose pieces satisfy simultaneous factorization bounds across both cuts over every field. [Zhu et al.](https://arxiv.org/html/2612.31998) give an integral crossing polynomial with a quadratic trade-off between the logarithmic ranks across the two transverse cuts.

## Simpler approaches and where they stop

Each shortcut below is a natural first attempt at one part of the argument. They are grouped by the part of the argument they would replace, and each is carried to the number or example at which it stops. Most leave the price class or lose a constant that the next step needs exactly. Vertex rescaling cannot realize a particular distance ratio, and the Hilbert-coordinate test requires a Hilbert representation.

### Shortcuts to the Euclidean branch

**Cuts and stars.** Coordinate cuts \(H_{\rm cut},V\) and the checkerboard cut \(J_{\rm cut}\) give the Euclidean square as \((H_{\rm cut}+V)/\sqrt2+(1-1/\sqrt2)J_{\rm cut}\). Every finite \(L_1\) metric can be written as a nonnegative linear combination of cuts ([Matoušek, Proposition 1.4.1](https://kam.mff.cuni.cz/~matousek/ba-2pp.pdf#page=8)). Here we must realize the square within the price class. Closure under addition would also give \(H_{\rm cut}+V\), whose squared side sum is \(4\) and whose squared diagonal sum is \(8\), contrary to the quadrangle inequality in Comparison 1. This is the square obstruction in Enflo’s roundness comparison, as stated by [Lafont and Prassidis](https://ar5iv.arxiv.org/html/math/0412219). The test refutes the addition rule and leaves the particular Euclidean combination open to a different construction. A star has all three opposite-pair distance sums equal. The square has sums \(2,2,2\sqrt2\).

**Rescaling vertices.** Unit binary cube vertices have integral squared distances, so one scale cannot produce the irrational squared-distance ratio \(\sqrt2\) of the collinear points \(0,1,2^{1/4}\) measured from zero. Even weighted binary-cube squared distances satisfy the triangle inequality, which the squares on \(0,1,2\) violate since \(4>1+1\). An abstract Euclidean interpolation gives the desired distances but provides no price on interior labels. The CN host carrying a price is what makes the interpolation legal.

### Shortcuts to the host

**Squaring linear interpolation.** At equal endpoint distances \(h_+=h_-=h_0=1\) from \(z\), a linear midpoint upper bound permits distance one, whereas CN requires zero. The max-norm points \((1,0),(-1,0),(0,1)\) with midpoint \((0,0)\) realize that gap. Even in the fan, replacing the fixed-level contraction by the uniform bound \(h_0\) erases the term \(-h_0^2/T\), leaving only convexity of squared distance.

**Averaging functionals.** Take the flattening rank across old legs \(p,q\), and retract \(t\) equally to \(p,q\). For \(W_2(t,p),W_2(t,q)\) the rank pairs are \((1,2),(2,1)\). On the block direct sum each retraction gives rank \(3\), while the sum of geometric mean values is \(2\sqrt2<3\). The geometric mean supplies domination but fails the cover axiom. The cover envelope and subsequent multiplicativity argument in Proposition 1 address these separate requirements.

**Linear means and radial convexity.** For a hub distance that is \(0\) or \(2\) with equal probability, its mean square is \(2\) and its squared mean is \(1\). Replacing the former by the latter discards a needed upper bound. Even RMS need not be homogeneous: pull back a unit two-point price by parity on \(\mathbb Z\). The raw lengths of \(1,2\) are \(1,0\), respectively. Homogenizing still leaves the obstruction to bounding a single unpaired signed increment shown by the max norm in the Example of Section 3.

### Shortcuts to the crossing estimate

**Direct wire routing.** For alphabets \(\alpha,\beta\) of the two crossings, the crossing identity has rank \(|\alpha||\beta|\) on each cut. Paying that bridge twice gives normalized squared cost \(2(p+q)^2\), exceeding the target by \(4pq\). Splitting into \(|\alpha||\beta|\) basis tensors gives rank one twice but leaves a normalized log term-count cost tending to \(p+q\) at the scale of Proposition 2b. One low-rank cut alone is also insufficient: on equal alphabets \([a=d][b=c]\) has rank one across \(ad|bc\) and full rank across \(ab|cd\). The shared budget built from complementary degrees avoids both losses. Direct routing does suffice when \(pq=0\).

**One degree bound for both cuts.** Using the worst degree \(H\) on each side gives squared budget \(2H/n_{\rm en}\) in place of \(H/n_{\rm en}\). Specializing to the identity at once returns the full ranks of direct routing. The inversion is what moves the second cut to degree \(H-\nu\).

**Counting ambient modes.** At degree \(\nu\) the crude bound \(4^{\nu+1}\) has logarithm of order \(\nu\), diverging after division by \(\sqrt{n_{\rm en}}\) when \(\nu\) is of order \(n_{\rm en}\). Even upper and lower entropy estimates \(C_0\sqrt E\) and \(c_0\sqrt E\) with different positive constants can inflate the squared budget by \((C_0/c_0)^2\) when using the lower constant for the alphabet scale.

### Shortcuts to the equality case

**Paths and Hilbert coordinates.** Start at an independent uniform base and take the \(r\) singleton increments of a uniformly chosen common row and column frame, so that each step has mean square \(M_1\) and Cauchy–Schwarz† bounds the endpoint mean square \(M_r\) by \(r^2M_1\). The rank metric itself has path length \(r\) on rank-\(r\) increments, so this argument is sharp for general metrics. [Delsarte’s bilinear-forms scheme, §2, (2.6)–(2.9)](https://www.sciencedirect.com/science/article/pii/0097316578900158) groups pairs of forms by the rank of their difference. Proposition 5a averages scalar inequalities in these rank classes.

For a Hilbert-valued map, Fourier expansion and Parseval’s identity† give a stronger comparison. At \(\mu=2\), using the binary pairing \(\langle Z,a\rangle=\sum_{i,j}Z_{ij}a_{ij}\) in \(\mathbb F_2\), each matrix character \(a\mapsto(-1)^{\langle Z,a\rangle}\) contributes four times the squared Fourier coefficient times the probability that \(\langle Z,W\rangle=1\). For representatives \(Z=E_{11},I_2\), respectively, the counts among the nine rank-one increments are \(4,6\) and among the six invertible increments \(4,2\). Hence \(M_2/M_1\le\max\{(4/6)/(4/9),(2/6)/(6/9)\}=3/2\) when \(M_1>0\). A Hilbert representation is the missing input. Even a complete CN tree can have a center and three unit leaves with each pair of leaves at distance two, which would make all three leaf pairs antipodal about a single Hilbert point.

**Near-extremizers and a single square.** With \(M_1=1\) and \(M_\mu>\mu-1/(n+1)\), the expected defect for a top split is at most \(2/(n+1)\), which still permits positive defect on individual frames. Without normalization, shrinking every witness by \(1/((n+1)(1+\max d))\) preserves its ratio and forces the zero limit. Even exact equality on one parallelogram permits sides of unit length at angle \(60^\circ\), with diagonal squares \(3,1\), or a rectangle of unequal squared sides \(1/2,3/2\). The full frame argument recovers angles and weights.





## Role of the alternative

### What it is used for

The argument in [*VP ≠ VNP over every field*](https://github.com/anthropics/formal-math/blob/db8472ee0fe3ebea21765160a6e3a04f5eaba4c5/vp-vnp/paper.pdf) uses D.2 in its proposed Hamiltonian-cycle and permanent lower bounds, with the permanent application restricted to characteristic different from two. The formal audit here covers the disjunction. The companion’s applications are outside that audit.

Proposition 4b supplies a complete CN host for every price. Its quadrangle inequality gives the bound tested for contraction. After the failure of contraction produces an extremal price and rigidity identifies its cube vertices, the host of that price supplies the interpolated points and their price distances.

### Where the hypothesis comes from

The alternative takes an arbitrary tensor field \(K\), with its field operations and axioms supplied as input. The binary matrices used in the proof are over the fixed field with two elements, independently of \(K\). A case split on the existence of a uniform contraction bound gives the assumption for each branch. In the positive case the bound is available from the split itself, and in the negative case its failure is the input to the Euclidean realization argument. On failure of contraction, the admissible factors approaching \(\sqrt\mu\) give the near-extremizers in Proposition 5b, with the rank-one mean square setting the normalization and the full-rank mean square attaining \(\mu\) in the limit. The proof takes \(\mu=k+3\) for a target of dimension \(k\). The argument only needs \(\mu\ge3\) for rigidity and \(\mu\ge k\) for the target coordinates. Finiteness bounds those coordinates for translation and scaling into the cube of Proposition 6, and the price metric of Proposition 4b supplies the Euclidean table by pullback and rescaling.

### Beside the classical arguments

The [Bourgain–Milman–Wolfson](https://cris.tau.ac.il/en/publications/on-type-of-metric-spaces/) cube dichotomy, as presented in [Naor’s survey, §2.4](https://ar5iv.arxiv.org/html/1205.5993), tests maps of Boolean cubes into a metric space and finds Hamming cubes with distortion arbitrarily close to one in the absence of metric type greater than one in their sense. The test here ranges over prices on a binary matrix graph and asks for one strict improvement at one size. If contraction fails, normalization gives an exact extremizer at every size \(\mu\ge2\), and for \(\mu\ge3\) rigidity gives a diagonal cube with distance equal to the square root of Hamming distance. Enflo’s roundness comparison of diagonals with sides, as stated by [Lafont and Prassidis](https://ar5iv.arxiv.org/html/math/0412219), uses the sum of the two squared diagonals and the sum of the four squared sides. In the rank averaging, both diagonals have the same binary rank, so equality of the means forces equality in every transversal frame. Exchanges and reflection then identify rank as squared distance, and Proposition 6 fills the diagonal cube inside the price host.

The classical characterizations of CAT(0) spaces below have additional geometric hypotheses. [Berg and Nikolaev](https://portal.mardi4nfdi.de/wiki/Publication:960729) obtain CAT(0) from the quadrilateral inequality in a geodesic space, and [Foertsch et al.](https://ar5iv.arxiv.org/html/0705.1042) obtain it from Ptolemy’s inequality with Busemann convexity. The construction of the price host starts from the crossing estimate. Coupled placements supply the midpoints, the fan proves their curvature inequality, and completion gives the host in which we derive the classical quadrangle comparison, without assuming Ptolemy’s inequality or Busemann convexity.

### Scope: what this theorem does not do

The theorem assumes only a tensor field \(K\) and establishes the disjunction without deciding either branch for a given field. In the contracting case it returns the same size \(\mu\ge2\) and factor \(1\le s<\sqrt\mu\) for the entire price class on binary matrices, comparing root-mean-square distances at full rank and rank one. The Euclidean branch is a realizability statement for limits of scaled spectral wire tables. It does not assert that one spectral point realizes a Euclidean table. An application that needs a particular branch must establish that branch separately.



## About this document

The initial draft was generated from the formal proof of Theorem D.2 in [Anthropic’s *VP ≠ VNP over every field* archive](https://github.com/anthropics/formal-math/blob/db8472ee0fe3ebea21765160a6e3a04f5eaba4c5/vp-vnp/paper.pdf).

## Sources and checking

The proof assistant built the source successfully and checked the theorem over arbitrary fields, including spectral extension, the integral crossing split, complete CN realization with a price metric, the rank bound and its normalized equality case \(M_1=1\), \(M_\mu=\mu\), and cube interpolation. The checked argument applies to the closure of scaled wire tables. The theorem uses propositional extensionality, classical choice and the standard quotient principle. The companion concordance records the toolchain version, build and axiom audit.

The check concerns those mathematical declarations. It leaves the translation into prose, the cited and dagger-marked source attributions and comparisons, the independent worked examples and illustrations and failed shortcuts, and the motivation for the construction outside its scope, as described in Notation. A dagger marks the attribution or comparison. The mathematical step may still correspond to a checked declaration. Elementary linear algebra, Fourier expansion and Parseval, Minkowski’s inequality, and the subadditive limit lemma are standard tools used without a separate source citation. The companion concordance identifies the formal declaration for the theorem and the declarations behind the numbered results.

## Bibliography

- Josh Alman, Baitian Li, and Kevin Pratt. *The edge of the asymptotic spectrum of tensors*. arXiv, 2026. arXiv:2604.01386v2.
- Emile Anand. *The Asymptotic Rank of the Five-Cycle Tensor*. arXiv, 2026. arXiv:2611.36285v1.
- Anthropic. *VP ≠ VNP over every field*. Formal-math archive, Theorem D.2, pp. 30–31. [Source edition](https://github.com/anthropics/formal-math/blob/db8472ee0fe3ebea21765160a6e3a04f5eaba4c5/vp-vnp/paper.pdf).
- T. M. Apostol. *Functions of Number Theory*. NIST Digital Library of Mathematical Functions, National Institute of Standards and Technology, release 1.2.9, 2026, chapter 27. [Chapter 27](https://dlmf.nist.gov/27).
- I. David Berg and Igor G. Nikolaev. *On a distance characterization of A. D. Aleksandrov spaces of nonpositive curvature*. Doklady Mathematics 75(3), 336–338, 2007. [Publisher record](https://link.springer.com/article/10.1134/S1064562407030027).
- I. David Berg and Igor G. Nikolaev. *Quasilinearization and curvature of Aleksandrov spaces*. Geometriae Dedicata 133(1), 195–218, 2008. [Article record](https://experts.illinois.edu/en/publications/quasilinearization-and-curvature-of-aleksandrov-spaces/).
- J. Bourgain, V. Milman, and H. Wolfson. *On type of metric spaces*. Transactions of the American Mathematical Society 294(1), 295–317, 1986. [Journal metadata](https://cris.tau.ac.il/en/publications/on-type-of-metric-spaces/).
- Martin R. Bridson and André Haefliger. *Metric Spaces of Non-Positive Curvature*. Springer, 1999. [Publisher record](https://link.springer.com/book/10.1007/978-3-662-12494-9).
- Filippo Cerocchi and Andrea Sambusetti. *Quantitative Bounded Distance Theorem and Margulis’ Lemma for Z^n-actions, with Applications to Homology*. arXiv, 2015. arXiv:1412.6516v2.
- Matthias Christandl, Péter Vrana, and Jeroen Zuiddam. *Universal points in the asymptotic spectrum of tensors*. arXiv, 2018. arXiv:1709.07851v3.
- P. Delsarte. *Bilinear forms over a finite field, with applications to coding theory*. Journal of Combinatorial Theory, Series A 25(3), 226–241, 1978. [Publisher record](https://www.sciencedirect.com/science/article/pii/0097316578900158).
- James Allen Fill and Motoya Machida. *Realizable Monotonicity and Inverse Probability Transform*. arXiv, 2000. arXiv:math/0010026v1.
- Thomas Foertsch, Alexander Lytchak, and Viktor Schroeder. *Non-Positive Curvature and the Ptolemy Inequality*. arXiv, 2007. arXiv:0705.1042v1.
- T. H. Koornwinder, R. Wong, R. Koekoek, R. F. Swarttouw, and W. P. Reinhardt. *Orthogonal Polynomials*. NIST Digital Library of Mathematical Functions, National Institute of Standards and Technology, release 1.2.9, 2026, chapter 18. [Chapter 18](https://dlmf.nist.gov/18).
- Jean-François Lafont and Stratos Prassidis. *Roundness properties of groups*. arXiv, 2004. arXiv:math/0412219v1.
- Ruhollah Majdoddin. *Lowered crossover points of Anthropic’s subexponential 3-SAT algorithm*. arXiv, 2026. arXiv:2610.41622v1.
- I. G. Macdonald. *Symmetric Functions and Hall Polynomials*. Second edition, Oxford University Press, 1995, Chapter I, §1. [Frobenius notation](https://math.berkeley.edu/~corteel/MATH249/macdonald.pdf#page=14).
- Renata Malejki. *Stability of a generalization of the Fréchet functional equation*. Annales Universitatis Paedagogicae Cracoviensis Studia Mathematica XIV, 69–79, 2015. [University repository](https://rep.up.krakow.pl/xmlui/bitstream/handle/11716/10093/AF160--06--Stability-of-a-generalization--Malejki.pdf).
- Jiří Matoušek. *Lecture notes on metric embeddings*. Author-hosted lecture notes, Charles University, 2013. [January 1, 2013 edition](https://kam.mff.cuni.cz/~matousek/ba-2pp.pdf#page=1).
- Manor Mendel. *Metric Dichotomies*. arXiv, 2008. arXiv:0710.1994v3.
- Assaf Naor. *An introduction to the Ribe program*. arXiv, 2012. arXiv:1205.5993v1.
- Søren R. B. Poulsen. *A gentle introduction to CAT(0) spaces*. arXiv, 2026. arXiv:2406.09883v2.
- V. Strassen. *The asymptotic spectrum of tensors*. Journal für die reine und angewandte Mathematik 384, 102–152, 1988. [Publisher record](https://www.degruyterbrill.com/document/doi/10.1515/crll.1988.384.102/html).
- Karl-Theodor Sturm. *Probability measures on metric spaces of nonpositive curvature*. Contemporary Mathematics 338, 357–390, 2003. [Article](https://publish.illinois.edu/ymb/files/2020/04/Sturm-2003-Probability-measures-on-metric-spaces-of-nonpositi.pdf#page=1).
- Péter Vrana. *A generalization of Strassen’s spectral theorem*. arXiv, 2020. arXiv:2003.14176v1.
- Péter Vrana and Jeroen Zuiddam. *The asymptotic spectrum of tensors is connected*. arXiv, 2026. arXiv:2611.34664v1.
- Huanyi Zhou. *Asymptotic Spectral Geometry and the Complexity of Tensors*. arXiv, 2026. arXiv:2611.38525v1.
- Huanyi Zhou. *Asymptotic Rank of Weighted Graph Tensors via Completely Positive Bounds*. arXiv, 2026. arXiv:2610.34273v3.
- Zetong Zhu, Jiankang Ren, and Qianli Liu. *Sharp Two-Cut Trade-offs and Three-Cut Separations for Restricted Partition Rank*. arXiv, 2026. arXiv:2612.31998v1.
