# A dichotomy for tensor spectral distances

> **Exposition only.** The result is Theorem D.2 (`Paper.thm_alt`). The source is Claude’s *VP ≠ VNP over every field* and its Lean formalization in Anthropic’s `formal-math` repository at `db8472ee`. Comparisons with earlier work concern the source argument and make no claim of priority. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Strassen’s asymptotic spectrum tests asymptotic tensor restriction by spectral points, as described by Christandl–Vrana–Zuiddam (2023), §§1.1–1.2 [1]. Flattening ranks give basic examples, including the three gauge points in order three, as discussed by Alman–Li–Pratt (2026), §1 [2]. Christandl–Vrana–Zuiddam (2023), §§3.1 and 3.4 [1] construct spectral points from entropy over the complex numbers. Alman–Li–Pratt (2026), Theorem 1.1 and Corollary 8.7 [2] show that upper support functionals on the edges of the parameter triangle give spectral points for order-three tensors over arbitrary fields. Vrana–Zuiddam (2026), Theorems 1.1 and 3.1 [3] show that the spectrum of complex tensors of any fixed order at least two is path-connected.

Here the objects of interest are tables of spectral values on wires. A spectral functional assigns to each pair of parties the base-two logarithm of its value on the two-dimensional wire joining them. A price is a table whose finite pullbacks are limits of nonnegative multiples of such tables. The flattening rank across a bipartition gives the cut table, equal to one across the bipartition and zero inside each side (§16). Linial (2002), §5, p. 582 [4] identifies finite $\ell_1$ metrics with the cut cone. Averaging absolute one-dimensional projections gives a Euclidean cut representation, as explained in §3. On a finite set prices are limits of single scaled tables, and §3 shows that a sum of two cut tables can fail to be a price. The question is which metrics are prices.

The theorem relates the realization of finite Euclidean distance tables as prices to a uniform improvement of a rank-metric inequality. Over each field, either every finite Euclidean distance table is a price, or one coefficient strictly below the square-root coefficient bounds the root-mean-square length of full-rank jumps in terms of that of rank-one jumps, uniformly over all prices on a fixed binary matrix space.

Three intermediate results hold over every field, with no assumption about contraction. The crossing estimate (§7) bounds one spectral demand by two hub routes with a joint quadratic budget. Complete price realization (§11) maps every price, preserving distances, into a complete space that satisfies the squared midpoint inequality of nonpositive curvature and whose distance is itself a price. The rank bound (§12) shows that, for any price on a binary matrix space of size $\mu$ and $0\le r\le\mu$, the mean squared length of a rank-$r$ jump is at most $r$ times that of a rank-one jump. Failure of strict improvement enters only afterwards, when a normalized equality case of the rank bound is extracted.

The shape of the argument has classical relatives. As recalled by Mendel–Naor (2008), p. 251 [5], a metric space with no Bourgain–Milman–Wolfson type greater than one admits Hamming cubes of every dimension with distortion arbitrarily close to one. The squared quadrilateral inequality characterizes CAT(0) spaces among geodesic spaces, as Berg–Nikolaev restate in §1 of their 2015 preprint [6]. The Flat Quadrilateral Theorem of Bridson–Haefliger (1999), II.2.11 [7] identifies the convex hull of a geodesic quadrilateral in a CAT(0) space with the convex hull of a convex Euclidean quadrilateral when its angle sum is at least $2\pi$. The proof contributes the two constructions that bring this geometry inside the price class. One is a spectral extension that adds points and preserves all existing distances. The other is a determinant decomposition whose coefficients have separation bounds across two crossed cuts at complementary degrees, which supplies the squared deficit. When the rank-one mean square is normalized to one and the full-rank mean square attains the matrix size, binary exchanges in size at least three force squared length to equal rank. The proof fills the resulting cube inside one price.

## 1. Setting and main theorem



Fix a field $K$. It supplies the scalars for the tensors and local linear maps, which fixes the price predicate in both alternatives. Matrix rank in the theorem uses the binary field independently of $K$.



A tensor on a finite party set $I$ is an array $t(x)$ over $K$, indexed by one finite coordinate set per party. Tensor product is taken party by party, and $s\preceq t$ means that one linear map at each party takes $t$ to $s$. A finite family $(t_i)$ covers $s$ if $s$ is a sum of restrictions of the $t_i$. A spectral functional here is a nonnegative function $F$ on these tensors satisfying
$$
F(1)=1,\qquad F(st)=F(s)F(t),\qquad F(s)\le\sum_i F(t_i)\quad\text{for every cover }(t_i)\text{ of }s.
$$
We use this cover formulation throughout. The points of Strassen’s asymptotic spectrum are restriction-monotone and direct-sum additive by their defining axioms, as stated by Christandl–Vrana–Zuiddam (2023), §§1.1–1.2 [1]. They satisfy the cover inequality since a sum of restrictions is a restriction of the direct sum. The cover inequality alone does not force additivity. For example, the function equal to one on nonzero tensors and zero at zero satisfies all three conditions but takes the value one on the direct sum of two units. The class used here therefore contains the points of the asymptotic spectrum and is defined by a weaker condition.

The wire $W_m(a,b)$ is the two-leg diagonal tensor $\sum_{i=1}^m e_i\otimes e_i$, with its legs assigned to $a,b$ and trivial factors elsewhere. Assigning both legs to the same party groups their coordinates into one leg. Set
$$
e_F(a,b)=\log_2 F(W_2(a,b)).
$$
For a set $Y$, a **price** is a table $d:Y\times Y\to\mathbb R$ such that for every $n\ge0$ and every $f:\{1,\ldots,n\}\to Y$ the finite test is
$$
(d(f(i),f(j)))_{i,j}\in\overline{\{c e_F:c\ge0,\ F\text{ spectral on }\{1,\ldots,n\}\}}.
$$
The closure is Euclidean. The scalar and functional can vary with the approximation. The finite tests include maps with repeated values. The words wire and price are used in this paper in the sense just defined.

Write $\mathcal M_\mu=M_\mu(\mathbb F_2)$, with rank taken over $\mathbb F_2$ for every choice of tensor field $K$. For a table $d$ on this set put
$$
M_r(d)=\frac{\sum_{a\in\mathcal M_\mu}\sum_{\operatorname{rank}U=r} d(a,a+U)^2}
{|\mathcal M_\mu|\,|\{U:\operatorname{rank} U=r\}|},\qquad D_r(d)=\sqrt{M_r(d)} .
$$
An empty rank class gives mean zero by convention. Only ranks with positive denominator enter the theorem below.

> **Theorem.** For every field $K$, at least one of the following holds.
>
> **Flat.** For every $k\ge0$, every finite set $V$, and every $E:V\to\mathbb R^k$, the table $d(a,b)=\|E(a)-E(b)\|_2$ is a price over $K$.
>
> **Contracting.** There exist an integer $\mu\ge2$ and a real $s\ge1$ with $s^2<\mu$ such that every price $d$ over $K$ on $\mathcal M_\mu$ satisfies $D_\mu(d)\le sD_1(d)$.

The two alternatives are not asserted to exclude each other, and the theorem does not decide which one holds for a given field.

The rank bound already gives the coefficient $\sqrt\mu$ for every price. A single strictly smaller coefficient must work uniformly for the Contracting branch. Its negation gives a witness with $M_\mu>(\mu-1/(n+1))M_1$ for each integer $n\ge0$, since $\mu\ge2$ keeps the test coefficient $\sqrt{\mu-1/(n+1)}$ at least one. In the Flat branch the dimension $k$ determines the choice $\mu\ge\max(3,k)$, and finiteness bounds all coordinates so one affine scaling fits the configuration into the cube.



## 2. Proof in outline

### 2.1 The argument in words

If the field is contracting there is nothing to prove, so suppose it is not. Then for every binary matrix size $\mu\ge2$ and every constant $s\ge1$ with $s^2<\mu$ some price violates the bound $D_\mu\le sD_1$. The task is to produce every finite Euclidean distance table as a price.

**Why the theorem is true.** Prices behave like distances in a space of nonpositive curvature. In such a space the squared diagonals of a quadrilateral sum to at most its squared sides. Averaged over the binary matrix space, this says that a jump of rank $r$ has mean square at most $r$ times the mean square of a rank-one jump. Length grows at most like the square root of rank, as it would if the rank-one jumps were orthogonal steps of equal length. Contracting says that this bound can be beaten by a fixed factor. If it cannot, a limit of normalized near-violations attains the bound.

At saturation with $M_1=1$ and $M_\mu=\mu$ in matrix size $\mu\ge3$, transversal rank-one jumps, with independent column lines and independent row lines, become orthogonal, and all rank-one jumps have unit length. Squared distance then equals rank. The diagonal matrices are then the vertices of a Euclidean cube. Nonpositive curvature fills that cube with flat rectangles, and every finite configuration in $\mathbb R^k$ is a rescaled subset of the filled cube once the matrix size is at least $k$.

**The obstacle.** The definition of a price supplies none of this geometry. Every finite pullback of a price is a limit of nonnegative multiples of tables of single spectral functionals. Prices need not be closed under addition, so the classical representation of Euclidean distances as sums of cuts does not by itself realize them as prices.† A rank-one jump is one elementary move in the matrix space, and averaging the triangle and Cauchy–Schwarz bounds along chains of $r$ such moves gives $D_r\le rD_1$. The theorem needs length proportional to the square root of rank, with a description of equality. Two things are missing. The first is room for midpoints that leaves every existing price unchanged. The second is a quadratic law saying that those midpoints have the squared deficit of nonpositive curvature.

**Why the central construction addresses it.** The quadratic law comes from one tensor identity. Two wires, one joining $x$ to $v$ and one joining $y$ to $u$, can be routed through a pair of hubs in two ways, according to whether the terminals are grouped as $xy\mid vu$ or as $xu\mid yv$. Routing the whole two-wire tensor through either pair of hubs costs the full demand and only repeats the triangle inequality. The determinant construction instead writes the two-wire tensor as a short sum of coefficient tensors. Each coefficient has two separation bounds, governed by a degree $j$ and the complementary degree $H-j$, with the logarithm of each bound at most $\kappa\sqrt e+\log(e+1)$ for its degree $e\in\{j,H-j\}$. The logarithmic bounds have square-root leading terms and logarithmic overhead. The squares of the leading terms $\kappa\sqrt j$ and $\kappa\sqrt{H-j}$ of the two logarithmic cost bounds therefore add up to one fixed budget $\kappa^2H$.

Here $\kappa$ is the common counting constant for labels and coefficient separations. Some coefficient carries a fair share of the spectral value, and both routes apply to that same coefficient. For nonnegative demand weights $p,q$, the result gives nonnegative central rates $r,l$ for the two routes with $r^2+l^2\le2(p^2+q^2)$. Young’s inequality turns the route bounds into a quadratic inequality. On price grids with a common uniform bound on steps, it passes through translated averaging and dilation and forces the parallelogram law for the limiting length. A sheared family of segments then converts that law into the midpoint deficit. The midpoint deficit gives a quadrilateral inequality to average over transversal block pairs and independent starting matrices. At normalized saturation every such quadrilateral has zero slack. In size at least three, changes of both bases force orthogonality on transversal pairs and equal lengths for all rank-one jumps.

### 2.2 How each result supplies the next

The body follows the order in which the pieces are needed.

1. **Wires and prices (§5).** For a wire of positive dimension the spectral value is a power of its dimension, so its network cost is the exponent times the logarithm of that dimension. This makes every price a pseudometric, and the set of all prices satisfying fixed entrywise upper bounds is compact. The crossing estimate uses these network costs to bound the two routes.
2. **One determinant for two cuts (§6).** A count of balanced mode sets with one asymptotic constant $\kappa$ measures both the input alphabets and the two separations of each determinant coefficient. This gives the crossing estimate what it needs: one cover of the two-wire tensor whose summands have complementary costs.
3. **Crossing (§7).** Selecting one summand and passing to the rate limit gives central rates $r,l$ with $r^2+l^2\le2(p^2+q^2)$ for demands $p,q\ge0$. The weighted Young inequality turns this into a quadratic inequality among eight points, which is the form that can be averaged.
4. **Parallelogram law (§8).** Averaging the quadratic inequality on two sheets of price grids with a common uniform step bound and then dilating gives a homogeneous length $N$ on $\mathbb Z^2$. It satisfies the quadratic inequality with demand lengths as weights. Antipodal tests force $N(a+b)^2+N(a-b)^2=2N(a)^2+2N(b)^2$. The midpoint argument needs exactly this law.
5. **Placement (§9).** Independently of items 2 to 4, a spectral extension adjoins new points whose distances are bounded by the expected cost of a random retraction to old points, with every old distance unchanged. It supplies synchronized subdivided segments and, later, midpoints.
6. **Midpoint deficit (§10).** Placement builds a fan of segments from the two halves of a segment toward a test point. The parallelogram law, applied to the averaged length of that fan, gives the sharp squared inequality at any midpoint already present in a price.
7. **Host (§11).** Iterated midpoint placement followed by completion gives a complete space with the squared midpoint inequality whose distance is a price. In it one has segment comparison, the squared quadrilateral inequality with its equality case, and an exact distance formula for rectangles.
8. **Rank inequality (§12).** Pulling the quadrilateral inequality back to a price on $\mathcal M_\mu$ and averaging over disjoint blocks of sizes $i,j$ in common left and right bases sampled independently and uniformly, with an independent uniform starting matrix, gives $M_{i+j}\le M_i+M_j$. Up to this point nothing is assumed about the field. If the field is not contracting, then for each $\mu\ge2$ normalization and compactness give a price on $\mathcal M_\mu$ with $M_1=1$ and $M_\mu=\mu$.
9. **Rigidity (§13).** At such a price every transversal block quadrilateral has zero slack. For $\mu\ge3$, binary exchanges of bases give $d(a,b)^2=\operatorname{rank}(a-b)$.
10. **Cube (§14).** The diagonal matrices are the vertices of a Euclidean cube in the host of item 7. The rectangle formula fills it one coordinate at a time. Once $\mu\ge\max(3,k)$, pullback and rescaling give Flat in dimension $k$.

Two comparisons locate the argument. Linial (2002), §5, p. 582 [4] describes the finite $\ell_1$ cut cone. The representation by averaged absolute projections in §3 makes this a partial precedent for Euclidean realization.† To use it here one would have to add prices, an operation that can violate the quadrilateral inequality. The proof builds an entire Euclidean cube inside one price instead. As recalled by Mendel–Naor (2008), p. 251 [5], a metric space with no Bourgain–Milman–Wolfson type greater than one admits Hamming cubes of every dimension with distortion arbitrarily close to one. Here, compactness at a fixed matrix size turns near equality for full-rank jumps into exact equality. The resulting Euclidean vertex distances extend to a filled cube within a single price by the flat rectangles of §11.3 in a complete space satisfying the Bruhat–Tits midpoint inequality (Blumer, Definition 2.2 [8]).

### 2.3 The central identity and its matrix

The main tensor ingredient supplies **one decomposition for both cuts**. With terminal labels $a,c$ from one alphabet and $b,d$ from another, let $H$ be the degree budget, twice the sum of the two alphabet energies. Each alphabet is a class of states: pairs of finite sets of distinct modes, each listed in increasing order, with both sets of one common cardinality fixed by the class and with fixed total energy, mode $i$ carrying weight $2i+1$. Write $\nu$ for the common list cardinality of the second class, which enters the reciprocity factor $(1-X^2)^{2\nu}$ in §2.4. Write $T_j$ for the degree-$j$ coefficient and $\delta$ for the equality indicator. A separation of size $R$ across a cut is a sum of $R$ products, each with one factor on each side. The identity is
$$
\delta_{ac}\delta_{bd}=\sum_{j=0}^{H} T_j(a,b,c,d).
$$
The left side is the two-wire tensor. The $T_j$ are the coefficients of the powers of $X$ in the determinant, up to a fixed sign, of the block matrix
$$
\mathcal D(X)=
\begin{pmatrix}
\underbrace{Z(A,D)}_{\text{left internal}}&
\underbrace{U(A,D;C,B)}_{\text{left to right modes}}\\
\underbrace{-U(A^{\rm sw},D^{\rm sw};C^{\rm sw},B^{\rm sw})^{t}}_{\text{right to left modes}}&
\underbrace{-hZ(C,B)}_{\text{right internal}}
\end{pmatrix}.
$$
Here $y=X^2$ and $h=y-1$. The words $A,B$ are $a,b$, and $C,D$ are $c,d$ with their two lists exchanged, which is what the superscript sw does to any word. The matrix is written for the cut separating $A,D$ from $C,B$. Each internal block has entries depending only on the two words on its own side. Each mode block is, up to terms of high degree, a sum over modes $r$ of products of a factor depending only on the left words and a factor depending only on the right words, with weight $Xy^r$; in the upper right block the column factor comes from the left words, and in the lower left block from the right words. A term of the determinant that uses given sets of modes in the two directions is therefore divisible by $X$ to the power of their total energy, and it factors across the cut. Only balanced choices of total energy at most $j$ contribute to $T_j$. A balanced choice uses equally many distinct modes in each direction.

Here $w_r=Xy^r$, the polynomials $B_{ij}$ are defined by $\sum_{j\ge0}B_{ij}(y)t^j=(1+t)^i/(1+yt)^{i+1}$ with companions $C_{ij}(y)=y^jB_{ij}(1/y)$, rows use first lists and columns second lists, the internal block $Z$ has zero diagonal blocks and cross entries $C_{ij'}$ and $-C_{i'j}$ for row indices $i,j$ and column indices $i',j'$, and for row indices $i,j$ and column indices $k,l$ the block $U$ has the four types of entries $\delta_{ik}w_i$, $hw_iB_{il}$, $w_kB_{kj}$ and $-\delta_{jl}w_j$.

The coefficient $T_j$ of a determinant polynomial is separable with a degree-dependent size bound across $ad\mid cb$ at degree $j$, and reversal of the variable puts the other cut $ab\mid cd$ at degree $H-j$. The logarithms of the positive size bounds are at most $\kappa\sqrt j+\log(j+1)$ and $\kappa\sqrt{H-j}+\log(H-j+1)$, where $\kappa$ is the balanced-state counting constant of §2.5. Their leading squared sum consequently pays for $H$ once. The two separations route the same spectral demand through two pairs of hubs.

### 2.4 Example. How grading bounds one coefficient across both cuts

The identity has full rank across both cuts, and grading gives each summand separation bounds governed by complementary degrees, which can improve on full rank at finite sizes and yield the joint asymptotic budget of §2.5 without guaranteeing a strict saving for every summand. A factorization modulo powers of $X$ has to coexist with an exact evaluation at $X=1$ and with a reciprocity that exchanges the cuts. Two small models show the three properties.

**Model A: one mode on each side of a word.** Let each word be a pair of one-element lists. The two words $(0,1)$ and $(1,0)$ each have energy $1+3=4$ when mode $i$ costs $2i+1$. Take both alphabets to be this pair, so $H=2(4+4)=16$. Set $y=X^2$ and $h=y-1$. For four external words all equal to $(0,1)$, the matrix in the determinant construction, grouped into two rows and columns on each side of the cut, is
$$
\begin{pmatrix}
0&1&X&-hXy\\
2-y&0&-Xy&-X^3\\
-X^3&-X^3&0&-h(y-2)\\
-hX^3&X&h&0
\end{pmatrix}.
$$
The diagonal blocks depend on the two words on their respective sides. The other blocks transmit the coincidence tests through shared modes. At $X=1$ the lower right block vanishes and expansion along the last row gives determinant one, as the identity requires for equal words. Expanding the first row gives the sum of three coefficient lists in ascending powers of $y$,
$(4,-12,13,-7,5,-4,1)$, $(0,4,-8,5,0,-1,1)$ and $(0,0,0,-2,5,-5,3,-2,1)$. The determinant therefore has coefficients $(4,-8,5,-4,10,-10,5,-2,1)$, summing to $1$. Its degree in $X$ is $16=H$.

Swapping the second and fourth determinant inputs reverses the list, including the swaps within words used to encode the external labels. Scaling the rows of the matrix at $X^{-1}$ by $w_i,hy^j,w_k,y^{l+1}$ in the order $A,D,C,B$ and the columns by the corresponding second-list factors turns, for example, the $AD$ entry into $hw_iB_{ij'}(y)$ and the $AB$ entry into $(1-y)C_{il}(y)$, the entries of the matrix at $X$ with $B,D$ exchanged and its fourth row and column groups scaled by $1-y$. The scaling products are $h^2X^{16}$ on the reciprocal side and $(1-y)^2=h^2$ on the exchanged side. Hence the determinant for the external labels $(0,1,0,1)$ has the reversed list $(1,-2,5,-10,10,-4,5,-8,4)$. In the order of external words this takes $(0,0,0,0)$ to $(0,1,0,1)$, with $0,1$ standing for the two words.

At $X=0$ only the diagonal blocks remain, so the constant coefficient has split size one. It is the product of a function of the left pair of words and a function of the right pair. In the order $00,01,10,11$ both functions take the values $(2,1,1,2)$ up to sign, and the entry above is $2\cdot2=4$.

**Model B: one pair of crossings.** In the same alphabets, a term of the determinant that crosses the cut once in each direction uses one mode $r$ outward and one mode $s$ inward. The two rank-one insertions leave a product of two signed minors, one on each side, times $X^{2r+2s+2}$. At degree two only $r=s=0$ and the empty choice can contribute. In larger blocks a repeated mode gives proportional rows or columns and hence zero, and unequal numbers of outward and inward crossings leave a rectangular block and determinant zero. Each balanced choice of energy at most $j$ accounts for at most $j+1$ products by coefficient convolution. With $P(E)$ the number of balanced choices of energy at most $E$, degree two costs at most $3P(2)=6$ products.

**What a cruder argument gives.** The whole identity has split size four across either cut. Paying the full log size in bits at each cut gives $2^2+2^2=8$, while the eventual target for two unit log demands is $4$. The bound six at degree two is weaker than the rank four of the full tensor. The small determinant illustrates opposite grading. Its finite sizes need not attain the asymptotic budget, and the gain is in the growth rate computed in §2.5.

**What carries over.** For general fixed classes every index of the four words contributes its odd weight to the degree budget $H$, and a selected crossing mode $r$ contributes $2r+1$ to the power of $X$ dividing its term. The reversal identity clears a common factor $(1-X^2)^{2\nu}$ and leaves the power $X^H$ with $H=2(e_1+e_2)$ for class energies $e_1,e_2$. That factor vanishes at $X=1$ when $\nu>0$, so the evaluation at one is done directly from the triangular blocks. The split bounds are $(j+1)P(j)$ and $(H-j+1)P(H-j)$.

### 2.5 Example. Why the budget is $2(p^2+q^2)$

The budget has this form because labels and determinant terms are counted by the same law, and that law makes squared logarithmic size asymptotically linear in energy.

**Model A: counting balanced states.** For any energy cutoff $E$, a balanced state is a pair of equal-size finite mode sets of total odd weight at most $E$, and $P(E)$ counts these states. The empty pair and $(\{0\},\{0\})$ give $P(2)=2$, the count used at coefficient degree two in §2.4. In the Rankin generating-function bound,† for $0<t<1$, weighting a single set by $t$ to its odd energy bounds the number of such sets of energy at most $E$ by $t^{-E}\prod_{i<E}(1+t^{2i+1})$. For integers $E\ge1$, taking $1-t=1/(2\sqrt E)$ bounds the logarithm of the single-set count by $3\sqrt E$, while $P(0)=1$ directly. The square root appears because the first $m$ modes together cost $m^2$.

**Model B: interleaving.** Interleaving $k$ independently chosen states of energy at most $E$ in complementary residues gives $P(k^2 E)\ge P(E)^k$. The odd-weight offsets cancel within each state by equal cardinality. For $k=2$, placing $(\{0\},\{0\})$ in the second block with complementary residues gives $(\{1\},\{0\})$, of energy $3+1=4$, twice the original two. Interleaving at a cutoff whose log-count ratio is near the supremum proves $\log P(E)\sim\kappa\sqrt E$ with the same constant $\kappa$ as the upper bound.

**The budget.** Let $p,q$ be the two logarithmic demands after normalization. At cutoffs $\lfloor p^2n\rfloor,\lfloor q^2n\rfloor$, use the largest fixed classes. Fixing cardinality and energy loses at most $2\log(E+1)$ from the logarithm at cutoff $E$. The logarithm of the $H+1$ cover terms also contributes negligible overhead. Divide all log sizes by $\kappa\sqrt n$. The alphabets then have normalized logarithmic sizes tending to $p,q$. The two coefficient degrees $j,H-j$ give a limiting squared budget $H/n\le2(p^2+q^2)$.

**What cruder arguments give.** Using the whole degree for both cuts would spend twice that amount. A positive lower counting constant $c$ for the alphabets and an upper constant $C$ for the separations would multiply the squared budget by $(C/c)^2$. In the limiting logarithmic scale, routing the full identity pays $p+q$ on each route, for $2(p+q)^2$ in place of $2(p^2+q^2)$.

**How the budget yields the quadratic estimate.** A cover has a summand worth at least the spectral value of the wire product divided by the number of summands. The same summand supplies both routes. If their central wire rates are $r,l$ and their lengths are $h_o,h_w$, the central contributions after adding the routes satisfy
$$
rh_o+lh_w\le\frac{\tau}{2}(r^2+l^2)+\frac{h_o^2+h_w^2}{2\tau},\qquad \tau>0.
$$
The desired coefficient $\tau(p^2+q^2)$ therefore calls for $r^2+l^2\le2(p^2+q^2)$. Separate decompositions could select different large summands and need not provide a joint estimate for any one of them. The weighted Young inequality gives the quadratic comparison used with local demand lengths as weights in §8. With the uniform step bound there, that comparison survives averaging and dilation.

### 2.6 Example. Why averaging restores the slopes of a length

The crossing estimate concerns eight points and is one-sided. The parallelogram law is a statement about slopes of a length in two directions, and a backward difference at a corner of a norm ball need not approximate a linear functional. Four models separate the difficulties.

**Model A: a periodic cut.** For a cut obtained by pulling back the two-point distance along first-coordinate parity, the translation-invariant length satisfies $L(e_1)=1$ and $L(2e_1)=0$. Thus the parallelogram test with both input directions $e_1$ reads $0=4$. The limit $N(g)=\lim_{S\to\infty}L(Sg)/S$ removes this periodicity.

**Model B: a homogeneous length that fails crossing.** Homogeneity alone still leaves norms such as $\ell_1$. In that norm with $a=e_1,b=e_2$, the antipodal crossing test at $a+b,a-b$ would require $8\le8\tau+1/\tau$, which fails at $\tau=1/2$. Crossing therefore carries information beyond homogeneity.

**Model C: a corner.** At a corner, the backward increments of a norm need not agree with a single linear functional. In $\ell_\infty$, for integers $M\ge1$, both backward coordinate increments at $M(e_1+e_2)$ are zero, although the diagonal slope is one.

**Model D: the telescoped average.** For the calculation assume $N$ is a homogeneous lattice seminorm satisfying the quadratic crossing estimate with demand distances as weights. The proof takes two neighboring tests. For integers $1\le R\le M$, put $c=a+b$, $e=a-b$, $P_i=Mc+ie$ and $Q_i=Me+ic$ for $0\le i\le R$, and use the tests with $0\le i<R$. The crossing test uses the backward sum
$$
\Delta_b(P)=2N(P)-N(P-a)-N(P-b).
$$
With terminals $P,-P,Q,-Q$ and hubs $a,-a,b,-b$ it bounds $N(P)\Delta_b(P)+N(Q)\Delta_{-b}(Q)$ by $\tau[N(P)^2+N(Q)^2]+[N(a)^2+N(b)^2]/(2\tau)$. If the differences had the slopes $N(c),N(e)$ at lengths $MN(c),MN(e)$, the choice $\tau=1/(2M)$ would finish the argument. Writing $\delta_i=N(P_i-a)-N(P_i-2a)$ gives
$$
\Delta_b(P_i)+\Delta_b(P_i-a)=2[N(P_i)-N(P_i-c)]+\delta_i-\delta_{i+1}.
$$
Indeed $P_{i+1}-a=P_i-b$ and $P_{i+1}-2a=P_i-c$. The last increment of the convex sequence $N(tc+ie)$ is at least $N(c)-2iN(e)/M$. The correction telescopes and costs at most $2N(a)$ over the entire window, where estimating each correction separately would cost $2RN(a)$, a loss that survives division by $R$. The companion sum at $Q_i$ interchanges $c,e$. With $U=N(c)^2+N(e)^2$, $V=N(a)^2+N(b)^2$, and $J_0=N(a)+N(b)$, choosing $M=R^2$ gives $U\le2V+36J_0^2/R$. The terms in the error come from the chord comparison, the two endpoints, and the replacements of the length weights and squared lengths in crossing, with contributions $8$, $4$ and $24$. They are estimated in §8.2. Applying the bound with the directions $c,e$ recovers the reverse inequality by homogeneity.

**Why the constant matters.** With twice the hub budget, the Young term in $\tau$ doubles. Choosing $\tau=1/(4M)$ then gives only $U\le U/2+2V$ in the limit, hence $U\le4V$. The factor two in $r^2+l^2\le2(p^2+q^2)$ is the one for which the conclusion is the parallelogram law.

**What carries over.** On two sheets of price grids with a common uniform bound on unit steps the proof uses the mean of squares over a growing rectangle followed by an ultralimit. A fixed shift changes a bounded mean only through the faces of the rectangle. Crossing is applied with the local demand lengths as weights, and Cauchy–Schwarz bounds each averaged product by the product of the corresponding root-mean-square lengths. Subadditivity gives the dilation limit as an infimum. Scaling all eight points by $S$ and dividing by $S^2$ keeps crossing. The averaged table is not assumed to be a price.

### 2.7 Example. Why a long shear leaves the midpoint deficit

The dominant radial square in the fan is quadratic in the shear. Any unmatched leading coefficient swamps the signed linear information that the midpoint inequality needs.

**Model A: what placement alone gives.** As a test of what placement alone gives, in the sup norm take $x_\pm=(\pm1,0)$, $m=(0,0)$ and $z=(0,1)$. The convexity bound gives $d(z,m)\le1$. The desired midpoint inequality would give $d(z,m)^2\le1-1=0$, although the square is one. A different input is needed to obtain the deficit.

**Model B: the synchronized fan.** Fix an integer $T\ge2$ and set $\theta=1/T$. For a positive integer $n$, use $n^2$ side subdivisions and $n^2T$ radial subdivisions, in prices, and multiply lengths by $n^2$. Take two subdivided sides of length $D$ from $x_+,x_-$ to their common midpoint $m$, with $d(x_+,x_-)=2D$. On the grid point $(i,k)$ with $0\le i<n^2$ and $0\le k<n$, move the side point with index $i$ the fraction $\theta(i+k+n)/n^2$ toward $z$, using the same radial placement on both sides, so that the fraction is $\theta t+O(\theta/n)$ at $t=i/n^2$ and does not change along the direction $(1,-1)$. Extend the construction to the whole lattice by clamping the side index $i$ to $[0,n^2]$ and the radial index $i+k+n$ separately to $[0,n^2T]$. Write $L_i$ for the distance to $z$ before radial movement, $J$ for the limiting mean of $L_i^2$, $B=D+d(z,m)$, and $G=d(z,m)^2-\tfrac12\sum_\pm d(z,x_\pm)^2$.

In direction $(1,0)$, telescope signed increments of distance to each side’s starting point. The two final points have distance zero and the two starts have distance $2D$, so the mean final distance to the starts is at least $D$. The initial distances are at most $2\theta d(z,x_\pm)/n$ and tend to zero. A shift of any fixed number of indices preserves the mean, and RMS dominates the signed mean. This gives $N(1,0)\ge D$ after homogenizing. For $(1,-1)$ the radial fraction is fixed during the step. Its squared cost has mean at most $D^2(1-\theta+\theta^2)$, since the mean of $t$ tends to $1/2$. A uniform cost $D$ would lose the entire linear gain.

For a positive integer shear $A$, use direction $(1,-1-A)$. Over a fixed positive integer $S$ steps, take $n\ge\max(AS,2)$ to keep both radial indices in range. In this window put $L'=L_{i+S}$ and $\rho=1-\theta(i+k+n)/n^2$, the initial fraction of radial length remaining. The scaled distance is at least $|n^2\rho(L'-L_i)+AS\theta L'|$ by comparison with the two distances to $z$. Squaring and dropping nonnegative terms leaves the shear square and a mixed term containing $AS\theta n^2\rho(L'^2-L_i^2)$. Replacing $\rho$ by one costs at most $4AS^2\theta^2DB$, from $1-\rho\le2\theta$ and $n^2|L'^2-L_i^2|\le2BSD$. Average and divide by $S^2$ to bound the squared length from below by the quadratic term $A^2\theta^2 J$ and the signed linear term $A\theta G$ minus $4A\theta^2 DB$. The sign comes from telescoping the successive differences of $L_i^2$.

The scaled price grids have horizontal steps bounded by $D+\theta B$ and vertical steps bounded by $\theta B$, so §8 gives the parallelogram law, and on the averaging window the vertical radial increment $\theta/n^2$ gives scaled cost at most $\theta L_i$ and hence $N(0,1)^2\le\theta^2J$. For $F_j=N(1,-1-j)^2$ the second difference is $2N(0,1)^2\le2\theta^2J$. Summing it from $F_{-1}$ and $F_0$ gives
$$
F_A\le F_0+A(F_0-F_{-1})+A(A+1)\theta^2J.
$$
The two leading shear squares cancel using the very same $J$. Comparing the bounds and sending $A$ to infinity gives
$G+D^2\le\theta(D^2+B^2+4DB)$.
A bounded shear would leave an allowance of order $F_0/(A\theta)$. Sending $\theta$ to zero last gives exactly $G\le-D^2$.

**What carries over.** The argument uses the parallelogram law for the homogeneous length obtained from price grids with uniformly bounded unit steps, the prescribed radial indexing, exact radial distances, simultaneous contraction, the side and radial speed bounds, the common endpoint up to zero distance, the starting separation $d(x_+,x_-)=2D$ and the shared second moment $J$. Replacing $J$ by $B^2$ on the upper side before the comparison leaves $A\theta^2(B^2-J)$ after division by $A$, with no control as $A$ grows. The proof works with synchronized finite placements and their averages, so it requires no tangent-plane differentiability. The grid limit is taken for fixed $A,S,\theta$ before homogenization and the last two limits.

### 2.8 Example. How the rank bound yields a filled cube

This is the calculation that turns the main estimate into the conclusion. It uses the complete host and its rectangle formula.

**Model: matrix size three.** Assume strict contraction fails. At $\mu=3$ normalize a sequence violating the strict estimate to $M_1=1$ and $M_3>3-1/(n+1)$. There are $512\cdot49$ ordered rank-one steps. Each has length at most $\sqrt{512\cdot49}$, and all entries are bounded by three times this value. A limit satisfies
$$
3=M_3\le M_2+M_1\le3.
$$
The mean quadrilateral slacks for ranks $(1,1)$ and $(1,2)$ are $4-2\cdot2=0$ and $2+4-2\cdot3=0$. Their nonnegativity gives pointwise equality on transversal blocks. The equality case in the host makes opposite sides equal.

The common-partner argument of §13 then makes the mixed term $\lambda$ independent of the transversal rank-one pair at each base. For two transversal diagonal directions, translation by either one replaces $\lambda$ by $-\lambda$, so the two translations in succession preserve $\lambda$. Writing the first two diagonal directions as $I,J$ and a third as $K_0$, translation by $I+J$ reverses the mixed term of the rank-two block $I+J$ with $K_0$, which equals $2\lambda$ by additivity. Thus $2\lambda=-2\lambda$ and $\lambda=0$. The same exchanges yield unit rank-one squares. Diagonal vertices now have Hamming squared distances. The rectangle calculation on two unit fibers with other-coordinate square $E_\perp$ gives squared distance $E_\perp+(s-t)^2$ between parameters $s,t$. For $E_\perp=1,s=1/4,t=3/4$ the square is $5/4$, so the points $(0,1/4,0)$ and $(1,3/4,0)$ of the filled cube are at distance $\sqrt5/2$.

**What a cruder argument gives.** A path of three rank-one steps with the triangle and Cauchy–Schwarz inequalities bounds $M_3$ by $9M_1$. A table in which length equals rank has $M_3=9M_1$, so the path bound cannot detect the square root.

**What carries over.** In dimension $k$ fix $\mu\ge\max(3,k)$ before taking the limit. The squeeze $M_\mu\le M_r+M_{\mu-r}\le\mu$ handles every rank. Only the rank-one normalization, the zero slacks together with the equality case of the quadrilateral inequality in the host, which makes opposite sides equal, and three free coordinates for the reflection argument matter. Once the unit cube is filled, a finite configuration with coordinates bounded by $R>0$ maps there by $E_i\mapsto(E_i+R)/(2R)$, padding with zeros. Distances in the cube are the original lengths divided by $2R$. Pullback and multiplication by $2R$ give the desired price.

### 2.9 What remains unexplained

The calculations explain how complementary degrees, averaged increments and the shear comparison lead from spectral inequalities to a filled cube. The design of the determinant is explained only in part. The quadratic budget motivates grading by degree and counting by energy, but it does not force a determinant, the particular series used for its rows, or the signs and scalings of its blocks. §6 derives one working choice and verifies it. The argument for rigidity uses three free matrix coordinates, and nothing here addresses whether an extremal table at size two is rigid. The theorem leaves open which alternative holds for any particular field.





## 3. Where simpler arguments stop

Each paragraph takes the approach one would try first at some step and carries it to the number at which it fails. The discussion starts with the goal, then considers placement, routing, averaging, rank rigidity and cube filling.

**Adding cuts.** Linial (2002), §5, p. 582 [4] identifies finite $\ell_1$ metrics with nonnegative sums of cuts.

For the Euclidean cut representation, take a standard Gaussian vector $g$. Then $\mathbb E|\langle g,x-y\rangle|=\sqrt{2/\pi}\|x-y\|_2$. For each projection, absolute distance is the integral of cut distances over thresholds. On a finite point set there are finitely many possible cuts, so integrating and rescaling gives a finite nonnegative sum. On the unit square give each coordinate cut weight $\sqrt2-1$ and each of the four singleton cuts weight $1-1/\sqrt2$. Each pair crosses two singleton cuts, and a side crosses one coordinate cut while a diagonal crosses both. The resulting lengths are $1$ and $\sqrt2$, respectively. The decomposition is correct, and each cut is the table of a flattening rank. Realization does not follow, because a price requires approximation by single scaled tables. Adding even two unweighted coordinate cuts gives squared diagonals summing to $8$ against squared sides summing to $4$, violating the quadrilateral bound that every price obeys (§§11–12). The Euclidean square itself has $4=4$, so the failure concerns the general operation and leaves special combinations open. Multiplying two functionals in place of adding their tables can violate the cover inequality. On a diagonal tensor of size two spread over all parties, two flattening ranks each take the value two, so their product takes the value four, while the cover by the two rank-one terms costs two. Filling the cube inside one price avoids both operations.

**A geometric mean of retractions.** Multiplying the spectral evaluations for the two equally likely images of a midpoint also looks natural. Under the two retractions the two dimension-two midpoint wires have bipartite ranks $(1,2)$ and $(2,1)$. Put them into disjoint direct-sum blocks. The projected sum has rank three under either retraction, so its weighted geometric mean is three, while its two-term cover costs $2\sqrt2$. The cover infimum of §9 enforces exactly the inequality that fails in this example. Domination by that infimum alone would allow every positive old distance to shrink. Retaining the value of the product of all old wires makes the old-edge deficits, which have one sign, sum to zero. Vrana–Zuiddam (2026), Theorem 3.1 [3] give a partial precedent through paths from spectral points to flattening ranks for complex tensors on a fixed party set of size at least two. Here the party set grows over an arbitrary field, with every old edge fixed and every added edge bounded by its expected retraction cost.

**Independent choices, or completing first.** For an even integer $M\ge4$, independent endpoint choices give a length bound $b/2$ at times $1/2,1/2+1/M$ on a segment of positive length $b$, while a shared threshold gives $b/M$. The mismatch probability at times $s,t$ is $s+t-2st$, where a shared threshold gives $|s-t|$. Shared thresholds count the actual mismatches, as in the comonotone coupling of one-dimensional laws described by Abdellatif et al. (2024) [9]. Completing the given space first does not help, since the two-point metric is complete and has no midpoint.

**Routing the full identity.** For alphabets $\alpha,\beta$, routing the full identity puts a dimension-$|\alpha||\beta|$ wire on each cut. With two unit demands the rate-pair squares add to eight instead of four, and in general to $2(p+q)^2$ instead of $2(p^2+q^2)$. A decomposition into individual entries pays the full logarithmic demand $p+q$ in the cover count. Choosing a cheap summand separately for each cut gives no bound on the one summand that carries the spectral value.

**One polynomial, total degree on both cuts.** Take a polynomial whose value at one is the identity and estimate both separations by its total degree $H$. Even with a square-root count for each cut this spends $2H/n$ where the budget allows $H/n$. For the determinant of §6, its low-degree factorization and its reciprocity under exchange of the second and fourth inputs give one cover with complementary degree bounds. The reversal cannot be read off at $X=1$, where cancelling the factor $(1-X^2)^{2\nu}$ reads $0=0$ for $\nu>0$.

**Counting all subsets, or with two constants.** Using all subsets of two lists of $j+1$ modes already costs $2(j+1)\log2$ in the logarithm, whereas the balanced constraint and energy cutoff give $O(\sqrt j)$. Unrelated square-root estimates, with a positive lower constant $c$ for the alphabets and an upper constant $C$ for the separations, multiply the squared budget by $(C/c)^2$.

**A single cell, or pointwise slopes.** The crossing estimate must still be tested after homogenization. A single lattice cell sees the parity cut of §2.6, with $L(2e_1)=0<L(e_1)$. Substituting $a+b,a-b$ into an upper parallelogram inequality reverses it only for a length homogeneous at two, which $L$ is not. After homogenization a single nonsmooth norm increment can remain too small, as at the corner of $\ell_\infty$ in §2.6. Bounding the corrections in the shifted average one at a time costs $2RN(a)$ where telescoping costs $2N(a)$.

**Convexity of distance.** Convexity under interpolation stops short of the squared midpoint deficit. If both endpoints are at distance $b$ from $z$ and $d(x,v)=2D$, the random midpoint estimate gives $d(z,m)^2\le b^2$, and the deficit needs $b^2-D^2$. In the sup norm, take $x=(-1,0),v=(1,0),z=(0,1)$ and $m=0$. The two endpoint distances and the midpoint distance to $z$ are all one, so ordinary convexity holds but the midpoint inequality would require $1\le0$. Inside the fan, the uniform horizontal bound $D$ drops the first-order gain $-\theta D^2$, the absolute value of the radial difference loses the sign of the endpoint deficit, and a fixed shear $A$ leaves an allowance $N(1,-1)^2/(A\theta)$.

**Chains of rank-one steps.** Factoring a rank-$r$ jump into $r$ rank-one steps and applying the triangle and Cauchy–Schwarz inequalities gives $M_r\le r^2M_1$. At rank three this is $9M_1$ where the block quadrilateral gives $3M_1$. Averaging the table itself over changes of basis would need a closure property of prices that is not available. The proof averages the inequality.

**Testing the endpoint, or unnormalized limits.** The negation of Contracting gives witnesses only for $s^2<\mu$. A strict witness at the boundary $s=\sqrt\mu$ is impossible by the rank bound. A witness sequence can vanish in the limit without normalization, and letting $\mu$ vary along the sequence would change the domain.

**One diagonal cube.** After taking equality, one affine Hamming cube still has sign cancellation of mixed terms across its faces and can have unequal generators. Unit generators at $60^\circ$ have diagonal squares $3$ and $1$, which sum to the required $4$ with mixed term $1/2$. Orthogonal generators with squares $1/2$ and $3/2$ also saturate with mean one. The binary exchanges use different bases for the same jump. Orthogonality and the unit length then yield all vertex distances.

**Vertices alone.** Rescaled cube vertices do not approximate arbitrary Euclidean tables. Their squared distances are a common nonnegative multiple of Hamming distances and obey the triangle inequality, whereas the squared distances among $0,1,2$ give $4>1+1$. Interpolating each unit segment from its own endpoints does not in general determine all distances between interior points on different segments. The flat rectangle identity is needed for the interior.



## 4. Notation

| Symbol | Meaning |
| --- | --- |
| $K$ | Tensor field |
| $W_m(a,b)$ | Wire of dimension $m$ on the indicated parties |
| $F,e_F$ | Spectral functional and its edge exponent |
| $d$ | Price, or the distance of a space realizing that price |
| $\mathcal M_\mu,M_r,D_r$ | Binary matrix space, mean squared length, RMS length |
| $P(E),\kappa$ | Number of balanced states of energy at most $E$, and its growth constant |
| $H,T_j$ | Degree budget and coefficient arrays of the determinant decomposition |
| $p,q$ and $r,l$ | Demand weights, and central rates of the two hub routes |
| $L,N$ | Translation-invariant RMS length and its homogeneous version |
| $\langle f\rangle$ | Translated-window mean of a bounded array, after taking the ultralimit |
| $X(P,Q,S)$ | Matrix supported on the diagonal block $S$ in the left and right bases $P,Q$ |

Local letters are defined in the section or proof where they enter. In particular the capitals $A$ through $E$ are reused: for determinant inputs in §6, demand and route sums in §7, lattice lengths in §8, fan quantities in §10 and quadrilateral vertices in §11. Each use is defined where it occurs. The configuration $E$ of the theorem returns in §§2.8 and 14.

A sentence citing a source reports that work and is outside the formal check. The dagger † marks uncited claims taken from or compared with other work, which are also outside the formal check. Examples, illustrations, failed shortcuts and motivation are informal. Sources and checking gives the full scope of the check.

## 5. Wires and prices



This section supplies the cost calculus for everything that follows, and it takes only the definitions of §1. A logarithmic route budget needs wire cost to depend linearly on the logarithm of its dimension. Grouping legs and multiplying wires give that law. Contraction along a network then turns the law into an upper bound for any tensor built from the network’s local factors, which is the form used for the triangle inequality here and for the two hub routes of §7. The wire inequalities pass to finite limits, so prices are pseudometrics, and coordinate bounds give compactness. Compactness serves the placements of §9 and the normalized rank witnesses of §12, and the same closedness keeps prices through iterative placement and metric completion in §11.



### 5.1 Diagonal units under regrouping

> **Image of a diagonal unit.** For any two maps of finite leg sets into the same party set with equal images, the diagonal tensors of any common size regrouped by those maps restrict to one another.

**Proof.** A diagonal tensor on a finite leg set has value one on constant coordinates and zero otherwise. Equal images alone give no bijection of legs. Factor each map through the common image and compress the surjective fibers.
At a party in the image, compress by sending each basis tuple to the basis vector of a chosen representative coordinate. Every tuple in the support of the input is constant on each fiber, so this gives the same compression as first testing constancy and discarding mixed tuples. In the reverse direction send each common-coordinate basis vector to the basis tuple with that coordinate repeated throughout the fiber. The resulting grouped array vanishes on mixed tuples.
The unit on the image compares the retained values across parties. Off the image there is a single coordinate choice. These maps act locally and give the two restrictions. ∎

**Example.** At dimension two, grouping three legs at one party and one at another gives a tensor supported at $(000,0)$ and $(111,1)$. Compression to a two-dimensional wire uses the two basis vectors indexed by $000$ and $111$. Mixed triples never enter the wire.

### 5.2 The power law for wires

Regrouping makes the occupied parties of a diagonal unit explicit. For positive sizes on a nonempty party set, multiplication and monotonicity give a power law for its spectral value.

> **Power law.** On a nonempty finite party set, for any map $\pi$ from a finite leg set and any spectral functional $F$, the value $f(m)$ of the regrouped diagonal unit of size $m\ge1$ equals $m^{\log_2 f(2)}$, with nonnegative exponent.

**Proof.** Restriction of coordinates gives monotonicity, and the one-coordinate tensor gives $f(m)\ge1$. Pairing the two labels in a product gives $f(mn)=f(m)f(n)$. Positivity forces $f(1)=1$, and the positive-size hypotheses imply no formula at size zero.
Size two determines the exponent, whereas at size one all exponents give the same value.
For $2^k\le m^j<2^{k+1}$, monotonicity bounds $j\log f(m)$ between $k\log f(2)$ and $(k+1)\log f(2)$. The discrepancy from $j\log_2(m)\log f(2)$ is at most $\log f(2)$ independently of $j$. A single comparison allows a multiplicative factor $f(2)$. Sending $j$ to infinity removes it. ∎

**Example.** For matrix rank on two parties, a wire of size three has rank three and the size-two exponent is one. Grouping both endpoints at one party gives a nonzero vector with spectral value one and exponent zero.

### 5.3 Contracting a network

The power law measures the price of one edge. Contraction bounds a tensor by a product of edges.

> **Network restriction.** Let the vertices of a finite network carry party labels and partition the external legs by party. If an array is a sum over independent edge labels of products of local factors, each factor depending only on incident labels and on external coordinates of its own party, the regrouped array is a restriction of the partywise product of the edge wires, each of dimension the size of that edge's label set.

**Proof.** The wire duplicates the edge label into two endpoint slots. Its diagonal support eliminates unequal copies, leaving one term per edge assignment.
Multiply local factors of vertices at the same party to form its linear-map coefficients. The contraction then gives the specified array. ∎

A connected network with equality tests on adjacent colors realizes the diagonal unit on its vertices. Connectivity forces all assigned colors equal. With at least two colors, a disconnected network allows a nonconstant assignment by giving two components different colors. At size one every assignment is constant, even without connectivity. Size two gives the desired exponent inequalities.
In particular route a wire through one intermediate party to obtain the triangle inequality. A positive-dimensional wire with coincident endpoints is equivalent to the unit. Reversal preserves the wire up to regrouping. The size-two wire is covered by its two rank-one terms and restricts to the unit, so $0\le e_F\le1$.

**Remarks.** The tree version of the diagonal-unit bound uses only connectedness. A tree presents the bound using a minimal connected edge family.

**Example.** On the path $a-b-c$ with wires of dimension three, party $b$ contracts its two indices with the equality matrix. Exactly one internal label survives for each equal pair of terminal indices, so the output is a dimension-three wire on $a,c$.

### 5.4 Closed families of prices

> **Pseudometric.** Every price on any set is symmetric and nonnegative, vanishes on the diagonal, and satisfies the triangle inequality.
>
> **Compactness.** For any set $Y$ and any real table $C$ on $Y$, prices $d\le C$ form a compact set in the product topology.

**Proof.** The pseudometric assertions hold for nonnegative multiples of every spectral table by the wire tests. Closedness of the individual inequalities gives them on every finite pullback. The price condition itself is closed, being the intersection of inverse images of the closed finite price sets. Nonnegativity supplies the lower endpoints of the intervals $[0,C(a,b)]$, and Tychonoff’s theorem gives compactness of their product even for infinite $Y$. The price conditions cut out a closed subset. ∎

**Remarks.** Each pseudometric axiom involves at most three points and is preserved by limits and nonnegative scaling, so these tests suffice for the pseudometric claim even on an infinite set.

**Example.** A nonzero two-point table with distance $b>0$ is a price, obtained by scaling the bipartite matrix rank evaluation. Pulling back along a surjection from three points to two gives one off-diagonal zero and two distances $b$. This illustrates why the host construction of §11 must permit distinct names for a single metric point.

## 6. One determinant for two cuts



This section constructs the decomposition displayed in §2.3. It uses only the definitions of §1, and it gives §7 two things: one family of coefficient tensors whose two separations have complementary costs, and a counting law with one constant for labels and coefficients alike.

The design can be reached by working back from what §7 needs. Adding two route inequalities and paying for the two central lengths by the weighted Young inequality costs $\tfrac\tau2(r^2+l^2)$ in the rates, so a coefficient $\tau(p^2+q^2)$ calls for $r^2+l^2\le2(p^2+q^2)$. The identity on two independent alphabets has full flattening rank across either crossed cut. Already for two binary labels its rank is four across both cuts. In bits the two costs are $(2,2)$, with squared sum eight where four is wanted, and splitting the identity into its four entries costs two bits to name the entry. So one looks for a short sum whose terms have ranks that vary in opposite directions on the two cuts. Grade the terms by a degree and package them as the coefficients of a polynomial evaluated at one. If the log cost of degree $j$ is about $\kappa\sqrt j$, its square spends $j$ units, and reversal of the polynomial together with an exchange of $b,d$ would spend $H-j$ on the other cut. A square-root log count arises from sets of distinct modes of linearly increasing cost. A determinant makes duplicate modes disappear by alternating multilinearity, and a permutation crossing between two square blocks goes out as often as it comes back, which suggests pairs of sets of equal size. With weights $2i+1$ the first $m$ modes cost $m^2$, and interleaving in complementary residues preserves the rate exactly. The same pairs of sets serve as labels, with size and energy fixed so that reversal has a common $H$. The one-mode label $(0,0)$ costs two and gives no choice. At energy four there are $(0,1)$ and $(1,0)$, the first alphabet with two labels, which is the model of §2.4.

Here is how to fit two coincidence tests into the modes. Put $y=X^2$. In the top and bottom halves of one off-diagonal block use the column with entries $(\delta_{ir}, B_{rj})$ and row with entries $(\delta_{rk},(y-1)B_{rl})$, with mode weight $Xy^r$. The first coincidence comes for free, since the top left entry summed over $r$ is $\delta_{ik}Xy^i$. The second asks for $(1-y)\sum_r y^r B_{rj}B_{rl}=\delta_{jl}y^j$. For $0\le y<1$, the geometric weights $(1-y)y^r$ have mean $y/(1-y)$ and variance $y/(1-y)^2$, so with $B_{r0}=1$ the choice $B_{r1}=(1-y)r-y$ has mean zero and squared norm $y$. To continue, try a row series $\phi(t)\psi(t)^r$. The requirement becomes $(1-y)\phi(t)\phi(u)/(1-y\psi(t)\psi(u))=1/(1-ytu)$. Choose $\phi(t)=(1+yt)^{-1}$ and normalize $\psi(0)=1$, so that setting $u=0$ in the formal identity gives $1-y\psi(t)=(1-y)\phi(t)$ and hence $\psi(t)=(1+t)/(1+yt)$. This supplies the identity used in §6.2. Reversal forces the companion polynomial $C_{ij}(y)=y^jB_{ij}(1/y)$, and these companions are placed in the two internal blocks so that the exchange carries them to the mode entries.

**Small case.** At indices zero and one the first two rows of $B$ are $(1,-y)$ and $(1,1-2y)$. The corresponding rows of $C$ are $(1,-1)$ and $(1,y-2)$. In the two-word model of the outline, the constant block determinants give the factors $(2,1,1,2)$ up to sign on both sides in the order $00,01,10,11$. At degree two the only possible paired crossing uses mode zero in both directions, with energy two. Coefficient convolution therefore uses at most $3P(2)=6$ products. This small bound can be weaker than using the full tensor. The gain below comes from the growth rate.

**What is not explained.** The budget suggests grading, and the energy argument suggests equal-size sets of distinct modes. Neither determines the determinant, the row-series ansatz or the block signs and scalings. The proof verifies one working choice.



### 6.1 Balanced mode counts

The tensor coefficients use pairs of mode sets. Each set has distinct indices within its crossing direction, and the two sets may coincide.

A **state** is a pair $(S,T)$ of finite subsets of nonnegative integers of equal cardinality. Its energy is $\sum_{i\in S}(2i+1)+\sum_{i\in T}(2i+1)$. Write $P(E)$ for the number of states of energy at most $E$. A class fixes both energy and cardinality. Its words list each subset in increasing order.

> **Balanced-state growth.** There is a constant $\kappa>0$ such that $\log P(E)\le\kappa\sqrt E$ for every integer $E\ge0$, and $\log P(E)/\sqrt E\to\kappa$ as $E\to\infty$.

**Proof.** All indices of a nonempty state of energy at most $E$ are less than $E$. For the Rankin generating-function bound,† take $0<t<1$. Each single set with energy at most $E$ contributes at least $t^E$ to the generating product $\prod_{i<E}(1+t^{2i+1})$. This lower weight disappears at $t=0$ for positive $E$, and the infinite geometric majorant diverges at $t=1$.
Writing $\sigma=1-t\le1/2$, the logarithm of the resulting single-set count is at most $2E\sigma+1/\sigma$. Choose $\sigma=1/(2\sqrt E)$ for $E\ge1$, and square the count for pairs. Thus $\kappa=\sup_{E\ge1} \log P(E)/\sqrt E$ is finite and positive since $P(2)=2$. At $E=0$ the empty pair gives $\log P(0)=0$ directly.

Interleave $k$ states using residues $r$ on the first side and $k-1-r$ on the other. The new indices $ki+r$ have odd weight $k(2i+1)+2r+1-k$. The complementary offsets sum to zero and equal cardinalities cancel them in each block.
Residue recovery gives an injection, so $P(k^2E)\ge P(E)^k$. Using the same residues can overspend: with $k=2$ and only block one carrying $(\{0\},\{0\})$, the spent energy is six instead of four.
As in Fekete’s lemma,† fix a nearly optimal block and repeat it. Use a block at energy $E_1$ with ratio at least $\kappa-\varepsilon/2$ and $k=\lfloor\sqrt{E/E_1}\rfloor$. The rounding loss is at most $\kappa\sqrt{E_1}$, absorbed in $(\varepsilon/2)\sqrt E$ for $E\ge4\kappa^2 E_1/\varepsilon^2$. For $\varepsilon\ge\kappa$ nonnegativity suffices. ∎

**Remarks.** The two terms $2E\sigma$ and $1/\sigma$ already predict the scale $\sigma\asymp E^{-1/2}$. Any comparable choice with $t\ge1/2$ gives an upper bound of the required order.
Cardinality and energy both lie in $[0,E]$, so there are at most $(E+1)^2$ classes, including unused pairs of parameters.
Under Frobenius coordinates [10] a state of energy $2n$ corresponds to a partition of $n$, so $P(E)$ counts the partitions of the integers up to $E/2$. The partition asymptotic $\log p(n)\sim\pi\sqrt{2n/3}$, in Nathanson’s exposition of Erdős’s elementary proof [11], then identifies $\kappa=\pi/\sqrt3$ for natural logarithms. The proof above needs only that one constant serves as both upper bound and limit, and interleaving gives this without evaluating it.

**Example.** For energy at most four, the empty pair and the one-mode pairs $(0,0),(0,1),(1,0)$ give $P(4)=4$. The largest class has the two states at energy four. Two-mode pairs first become possible at energy eight.

### 6.2 The reciprocal coefficient decomposition

> **Reciprocal coefficient decomposition.** For any two fixed classes of energies $e_1,e_2$, put $H=2(e_1+e_2)$. There is one family of integer coefficient arrays $T_0,\ldots,T_H$ on the product of the four word alphabets, with $a,c$ in the first class and $b,d$ in the second. Their sum is $\delta_{ac}\delta_{bd}$ simultaneously for every quadruple. For each $j$ and cut the split factors are functions fixed on the two sides of the cut, with the decomposition holding for every quadruple. The $ad\mid cb$ separation size of $T_j$ is at most $(j+1)P(j)$, and its $ab\mid cd$ separation size is at most $(H-j+1)P(H-j)$. Separation size counts products of a function on each side of the cut.

**Proof.** The generating function of the Meixner polynomials, in the normalization of DLMF 18.23.4 [12], provides a partial precedent for the determinant construction: with parameters $\beta=1$, $c=y$ and variable $z=-yt$ it is the row series below. We use its rescaled coefficients in a block determinant whose reversal interchanges the two cuts. Work over $\mathbb Z[X]$. Let $w_i=Xy^i$, $h=y-1$ and define the coefficients and their reciprocals by
$$
\sum_{j\ge0} B_{ij}(y)t^j=\frac{(1+t)^i}{(1+yt)^{i+1}},\qquad C_{ij}(y)=y^jB_{ij}(1/y).
$$
Use determinant inputs $(A,B,C,D)=(a,b,c^{\rm sw},d^{\rm sw})$, where swapping a word exchanges its two lists. The capital word names in the matrix designate lists, and the subscripted $B_{ij}, C_{ij}$ designate polynomials. Order row and column groups $A,D,C,B$ and use first lists for rows and second lists for columns. For the $AD\mid CB$ partition the matrix is
$$
\mathcal D(X)=
\begin{pmatrix}
\underbrace{Z(A,D)}_{\text{left internal}}&
\underbrace{U(A,D;C,B)}_{\text{left to right modes}}\\
\underbrace{-U(A^{\rm sw},D^{\rm sw};C^{\rm sw},B^{\rm sw})^{t}}_{\text{right to left modes}}&
\underbrace{-hZ(C,B)}_{\text{right internal}}
\end{pmatrix}.
$$
The internal block $Z$ has zero diagonal blocks. Its cross entries for row indices $i,j$ and column indices $i',j'$ are $C_{ij'}$ and $-C_{i'j}$. For row indices $i,j$ and column indices $k,l$, the four types of entries of $U$ are
$$
U=\begin{pmatrix}\delta_{ik}w_i & h w_i B_{il}\\
 w_k B_{kj}&-\delta_{jl}w_j\end{pmatrix}.
$$
The target is the degree and the two separation bounds. First evaluate at one, then verify reciprocity and finally bound low coefficients by truncating the modes.

*Evaluation at one.* At one, $h=0$, and exchanging the column halves exposes two triangular coincidence blocks. A coincidence matrix from equal increasing lists is the identity. Unequal increasing lists of the same length have a missing index and a zero row. Strict ordering prevents a mere reordering of one list.
Both halves therefore test the two lists of $a=c$ and $b=d$, with a fixed sign $\epsilon$ from the block swap and the negative transpose. This direct evaluation avoids canceling a vanishing factor at $X=1$.
Multiply the determinant by that same integer unit $\epsilon$, so its coefficients sum to the identity in every field.

*Reciprocity.* For the reciprocal check, scale the rows at $X^{-1}$ by $w_i,h y^j,w_k,y^{l+1}$ in the order $A,D,C,B$ and the columns by the corresponding second-list factors. Compare with the matrix at $X$ with determinant inputs $B,D$ exchanged, reordered back, and its fourth row and column groups scaled by $1-y$. For example the $AD$ entry becomes $w_i h y^{j'}C_{ij'}(1/y)=h w_i B_{ij'}(y)$, and $AB$ becomes
$$
w_i y^{l+1}(1/y-1)w_i^{-1} B_{il}(1/y)=(1-y)C_{il}(y).
$$
The $AC$ coincidence stays $w_i$ when $i=k$, the $DB$ coincidence becomes $(1-y)w_j$ when $j=l$, and the $DC$ and $CB$ entries become $h C_{k'j}$ and $h w_k B_{kl}$. The reverse entries follow by transposition with lists swapped. The powers of $X$ clear the inverse-variable powers entrywise. This check needs an invertible $X$ and no inverse of $1-y$.
If the second class has cardinality parameter $\nu$, both scaling products have a common $(1-y)^{2\nu}$. On the reciprocal side the remaining power is $X^H$, because the shifts by minus one on $D$ and plus one on $B$ balance. Cancel in the integral Laurent polynomial ring. The canceled factor may vanish at $y=1$, where the direct evaluation above applies. Thus degree $j$ on one cut becomes degree $H-j$ on the other, and no degree exceeds $H$.
The grading spends $j$ and its complement instead of charging $H$ independently to both cuts.

*Low coefficients.* For the low-degree estimate, the row series give
$$
(1-y)\sum_{r\ge0}y^r
\frac{(1+t)^r}{(1+yt)^{r+1}}\frac{(1+u)^r}{(1+yu)^{r+1}}
=\frac{1}{1-ytu}.
$$
The denominator identity is $(1+yt)(1+yu)-y(1+t)(1+u)=(1-y)(1-ytu)$. Comparing coefficients gives the diagonal term $y^j\delta_{jl}$. Equivalently the recurrence from multiplying each row series by $1+yt$ starts with one for $(0,0)$, zero for mixed zero and positive indices, and propagates the diagonal by a factor of $y$ when both are positive.
Truncating at $r<r_0$ gives a polynomial congruence modulo $y^{r_0}$ since the tail is divisible by $y^{r_0}$. It needs no division by $1-y$ in the polynomial statement. At $y=1$ the remainder cancels the diagonal. At zero only $r=0$ survives and agrees with the zero-index coincidence.
Consequently the outer-product model in the opening of this section replaces $U$ entrywise modulo $X^{2r_0}$, including the truncated tail and any omitted Kronecker term. The analogous replacement works for the reverse block. Choose $r_0=j+1$ before taking coefficient $j$.

For completeness, write the truncated off-diagonal blocks $G W H_{\rm R}$ and $J W I$ with $W=\operatorname{diag}(w_0,\ldots,w_{r_0-1})$, where $G,I$ depend only on the left pair and $J,H_{\rm R}$ only on the right. The signs may be placed in $I$. The determinant equals the determinant of
$$
\begin{pmatrix}
Z&0&G&0\\
0&-hZ'&0&J\\
0&-WH_{\rm R}&1&0\\
-WI&0&0&1
\end{pmatrix}
$$
by eliminating the last block of columns. Expand the last two block rows multilinearly between identity rows and weighted rows. Each selected mode is used at most once per direction. Unselected identity rows remove the corresponding auxiliary columns. After permutation the remaining matrix separates into a left and a right block precisely when the counts agree: the left part has its own original rows plus inward auxiliary rows, and its own original columns plus outward auxiliary columns. With unequal counts the determinant is zero, since one rectangular block has more rows than available columns. The permutation sign can be assigned to one factor in the balanced case.
The product of selected weights contributes $X^{\sum(2r+1)}$, so energy above $j$ never contributes. Counting all mode subsets would give $2^{2r_0}$ before convolution, with log of order $j$ instead of $\sqrt j$.
A balanced choice injects into the states counted by $P(j)$ by keeping the two sets of selected indices and their energy. Coefficient convolution contributes at most $j+1$ products for each. The reciprocal identity supplies the complementary bound using the same arrays. ∎

**Remarks.** The coefficient argument only needs $2r_0>j$. One can take any $r_0$ from $\lfloor j/2\rfloor+1$ through $j+1$ with the same bound.

**Example.** Truncate the orthogonality relation at $r_0=2$ with the rows of the small case. For $j=l=1$,
$(1-y)(B_{01}^2+yB_{11}^2)=(1-y)(y-3y^2+4y^3)=y-4y^2+7y^3-4y^4$, which is $y$ modulo $y^2$. For $j=0$, $l=1$ the sum is $(1-y)(-y+y(1-2y))=-2y^2(1-y)$, which vanishes modulo $y^2$. Two modes therefore reproduce both coincidence tests up to degree three in $X$, enough for the coefficients $T_0,\ldots,T_3$, and the discarded tail is where the higher coefficients acquire their additional modes.

## 7. Two routes for one demand



The reciprocal coefficient bounds of §6 become two simultaneous routes through pairs of hubs. Network restriction and the power law of §5 price each route. The balanced-state estimate sizes the alphabets and the intermediate wires with one common asymptotic constant, which preserves the coefficient of the quadratic term. The output is a quadratic inequality among eight points with a free parameter, and §8 averages it.



> **Crossing estimate.** For a price $d$, any terminals $x,v,y,u$, any hubs $o,o',w,w'$, and $p,q\ge0$, put $A=p\,d(x,v)+q\,d(y,u)$ and
> $$
> \begin{aligned}
> B_o&=p[d(x,o)+d(v,o')]+q[d(y,o)+d(u,o')],\\
> B_w&=p[d(x,w)+d(v,w')]+q[d(u,w)+d(y,w')].
> \end{aligned}
> $$
> There exist $r,l\ge0$ with $r^2+l^2\le 2(p^2+q^2)$ such that $A\le B_o+r\,d(o,o')$ and $A\le B_w+l\,d(w,w')$. In particular for all $\tau>0$,
> $$
> 2A\le B_o+B_w+\tau(p^2+q^2)+\frac{d(o,o')^2+d(w,w')^2}{2\tau}.
> $$

**Proof.** The target is the pair of route inequalities with a joint bound on $r,l$. The intermediate estimates come in order: two network routes for one summand of the decomposition, the sizes of the alphabets, the sizes of the two central wires, and the passage from spectral tables to prices.

First take $d=e_F$ on finitely many parties. A split of size $R$ across $ab\mid cd$ routes the two labels on the $x,y$ side to $o$ and their partners $v,u$ to $o'$. Only the central wire carries the $R$-dimensional split.
The other cut uses $x,u$ at $w$ and $y,v$ at $w'$, so the second pair of terminals changes sides. Its own split dimension controls its central wire.
These are network restrictions. The tensor being decomposed is a product of two wires. By the cover inequality a single summand has value at least that of the product divided by the number of summands. Apply both route bounds to this same summand, take their minimum, and add the log of the number of terms. Choosing one summand per cut would not bound the term carrying the spectral demand.

For a scale parameter $n$, choose the largest fixed class below energy $\lfloor p^2n\rfloor$, and the corresponding class for $q$. Fixing energy and cardinality loses at most $2\log(E+1)$ in log-size, sublinear on scale $\sqrt n$.
For $p>0$ the bound $\log P(E)\ge(\kappa-\varepsilon)\sqrt E$ applies above some $E_0$. Take $n\ge E_0/p^2$ to pass the threshold and $p\sqrt n\ge1$ to use $\sqrt{\lfloor p^2n\rfloor}\ge p\sqrt n-1$. For desired error $\eta$, choose $\varepsilon\le\min(\kappa,\eta/(4p))$ and let $n$ be large enough to absorb the constant loss $\kappa$ and the logarithmic loss in $\eta\sqrt n$.

At $p=0$ the class is the empty state alone, with log-size zero. No inverse-demand restriction on $n$ is needed. The same choices apply to $q$.
Thus the two alphabet log-sizes divided by $\kappa\sqrt n$ tend to $p,q$. The same $\kappa$ is essential: using positive input constant $c$ and output constant $C$ would multiply the squared budget by $(C/c)^2$.
For each coefficient, the two central log sizes divided by $\kappa\sqrt n$ are at most $\sqrt{(H-j)/n}$ and $\sqrt{j/n}$ plus a uniform $o(1)$ from the polynomial factors. Their leading squared sum is $H/n\le2(p^2+q^2)$, while counting both cuts at the total degree gives twice this budget.
Also $\log(H+1)/(\kappa\sqrt n)\to0$. Since the exponents lie in $[0,1]$, all rate and overhead errors disappear uniformly across the coefficients. Compactness of the bounded rate pairs then gives the two route inequalities for the spectral table. This moves beyond full-identity routing, whose two wirings each pay $p+q$, giving $2(p+q)^2$ instead of $2(p^2+q^2)$.

Scaling an edge table scales both sides of the route inequalities. Approximate the finite table on the eight ports by such scaled tables and take a limit of rate pairs in the closed quarter disk. With squared radius $\rho=2(p^2+q^2)$, an entry error $\eta$ costs at most $\eta[3(p+q)+\sqrt\rho]$ on each branch including its demand. For target error $\delta$ one may use $\eta=\delta/[3(p+q)+\rho+1]$.
Adding the two routes and using weighted Young on their central wires proves the second assertion. ∎

**Remarks.** When approximating the three normalized log sizes and the summand-count loss on each route, two demand terms, five route terms and one count error give the sufficient tolerance $\delta/8$ at exponents in $[0,1]$.
The free Young parameter can optimize a fixed configuration. The antipodal test of §8.2 prescribes it from the long displacement scale.
The plaquette conversions of Christandl–Lucia–Vrana–Werner (2020), §§4–5 [13] control degeneration and exact representation costs. The graph-tensor estimates of Christandl–Vrana–Zuiddam (2019) [14] control asymptotic rank and subrank. The estimate above concerns the joint cost of two separations of the same selected coefficient.

**Example.** With both demands one and both central distances equal to $h>0$, the hub contribution is at most $\sqrt{(1^2+1^2)(r^2+l^2)}\,h\le2\sqrt2\,h$. The quadratic bound gives the same by choosing $\tau=h/\sqrt2$. Two full-identity routes would instead give $4h$.

## 8. A parallelogram law from translated averages



The crossing estimate compares two routes on an arbitrary finite configuration. This section takes its quadratic form, together with the pseudometric properties of §5, and removes the dependence on the configuration. Averaging on growing rectangles yields a translation-invariant comparison. Homogenization then permits a test at antipodal pairs. Long antipodal pairs and an average of shifted tests extract the directional slopes needed for the parallelogram law. The conclusion is the parallelogram identity in the Jordan–von Neumann characterization of inner-product norms.† The fan of §10 applies it to the homogeneous length of a grid of prices in sheared directions.



### 8.1 Averaging and homogenization

> **Averaging and homogenization.** For each positive integer $n$, let $d_n$ be a price on $\{+,-\}\times\mathbb Z^2$. Suppose on each copy $d_n((b,P),(b,P+g))\le \Lambda\|g\|_1$ uniformly for all $n,b,P,g$. Fix a free ultrafilter on the positive integers. Write $\langle f\rangle$ for the ultralimit of the means of a bounded array over both copies of $0\le i<n^2$, $0\le k<n$. Then $\langle f\rangle$ is invariant under every fixed translation of $(i,k)$, and
> $$
> \sqrt{\langle d_n((b,P+u),(b,P+v))^2\rangle}=L(u-v),\quad
> L(g)=\sqrt{\langle d_n((b,P),(b,P+g))^2\rangle}.
> $$
> The limit $N(g)=\lim_{S\to\infty}L(Sg)/S$ exists on $\mathbb Z^2$ and is a homogeneous seminorm there. It satisfies the quadratic crossing inequality with $d(x,y)=N(x-y)$ and with demand weights $p=N(x-v)$, $q=N(y-u)$.

**Proof.** Horizontal translation by one changes only the two vertical faces of the rectangle. For a bound $C$ the two copies cost at most $4Cn$ in the numerator, hence at most $2C/n^2$ after dividing by $2n^3$.
A vertical shift by one costs at most $2C/n$ by the other two faces. Each fixed shift is a finite iteration, and these defects disappear.
Translation invariance reduces an arbitrary RMS pair to a displacement from zero. Symmetry reverses the displacement, so $L(g)=L(-g)$.
Nonnegativity, vanishing on zero, symmetry and the triangle inequality hold on each copy, as does the quadratic crossing estimate for every local weight. Minkowski and shift invariance give the triangle inequality for $L$. In crossing use the two local demand distances as weights. On taking means the left becomes $2(L(x-v)^2+L(y-u)^2)$, and Cauchy–Schwarz bounds the mixed route terms by the products of the corresponding RMS lengths. The remaining squares pass to the average exactly. The averaged table itself need not be realized as a price.

Fekete’s subadditive limit lemma† on each ray gives $N(g)=\inf_{S\ge1} L(Sg)/S$. A positive integral multiple uses a subsequence of the same limit and gives homogeneity, and $N(0)=0$ gives the zero case. Scale all eight arguments by $S$ and divide the crossing inequality by $S^2$ before taking the limit.
The resulting length is exactly the infimum of normalized RMS lengths, so the homogeneous length defined by that infimum has the full quadratic inequality. ∎

**Remarks.** Dividing the length of a long multiple by the multiplier is the stable-norm construction for periodic metrics, in the setting described by Cerocchi–Sambusetti (2016), §1 [15]. Here it is applied to an averaged table whose realization as a single price is not assumed, and the crossing inequality has to pass through both limits.

**Example.** Pull back the ordinary two-point distance along $P\mapsto P_1\bmod 2$ on both copies. Every shift of odd first coordinate has RMS length one and every even shift has length zero, so $L$ is nonzero but $N$ vanishes.

### 8.2 The antipodal test

> **Parallelogram.** For every symmetric nonnegative subadditive length $N$ on $\mathbb Z^2$ homogeneous at nonnegative integers, with the quadratic crossing estimate of the preceding proposition, one has
> $$
> N(a+b)^2+N(a-b)^2=2N(a)^2+2N(b)^2
> $$
> for all $a,b\in\mathbb Z^2$.

**Proof.** Put $c=a+b$, $e=a-b$, $C=N(c)$, $E=N(e)$, $J_0=N(a)+N(b)$, $U=C^2+E^2$ and $V=N(a)^2+N(b)^2$. These letters are local to this proof. The antipodal estimate uses $P,-P,Q,-Q$ and hubs $a,-a,b,-b$. With $\Delta_b(P)=2N(P)-N(P-a)-N(P-b)$ it reads
$$
N(P)\Delta_b(P)+N(Q)\Delta_{-b}(Q)
\le\tau[N(P)^2+N(Q)^2]+\frac{V}{2\tau}.
$$
The target is $U\le2V$. We estimate the signed increments by telescoping, replace the two radial weights by their long-scale approximations, and then send the window size to infinity.

For integers $1\le R\le M$, define $P_i=Mc+ie$ and $Q_i=Me+ic$ for $0\le i\le R$, and sum the tests over $0\le i<R$. If the backward differences had their asymptotic slopes $C,E$, choosing $\tau=1/(2M)$ would give $U\le U/2+V$. To control the fluctuations, add the displayed estimate at $(P_i,Q_i)$ and at $(P_i-a,Q_i-a)$. The left differences at $P_i$ sum to $2[N(P_i)-N(P_i-c)]+\delta_i-\delta_{i+1}$ with $\delta_i=N(P_i-a)-N(P_i-2a)$. This follows from $P_{i+1}-a=P_i-b$ and $P_{i+1}-2a=P_i-c$. The correction costs only $2N(a)$ over the whole sum, against $2RN(a)$ if each term is bounded separately.
The discrete increments of $N(tc+ie)$ are nondecreasing, since homogeneity at two and triangle give midpoint convexity. The last increment dominates the chord slope, at least $C-2iE/M$. A reverse triangle bound alone would give only $-C$.
The two sums of differences are therefore at least $2R(C-2RE/M)-2N(a)$ and $2R(E-2RC/M)-2N(a)$.

For either application, its two length weights differ from $MC,ME$ by at most $2RJ_0$, and $|\Delta|\le J_0$ by the triangle inequality. Replacing them on the left costs at most $4RJ_0^2$. On the right the square of each length differs from its long-scale square by at most $(4MR+4R^2)J_0^2$. At $\tau=1/(2M)$ this costs at most $4RJ_0^2$ per square. Consequently the new right side costs at most $M(U/2+V)+12RJ_0^2$ per application. Summing and dividing by $MR$ gives
$$
2U-\frac{8RCE}{M}-\frac{2N(a)(C+E)}R
\le U+2V+\frac{24RJ_0^2}{M}.
$$
The choice $M=R^2$ balances the errors of order $R/M$ and $1/R$. Any $M\ge R$ with $R\to\infty$ and $M/R\to\infty$ works.
With this choice the normalization is $R^3$, leaving errors of order $J_0^2/R$. The zero-scale test supplies no leading-term information.
Letting $R$ tend to infinity gives the upper inequality. Apply it to $c,e$ to get $N(2a)^2+N(2b)^2\le2U$. Homogeneity at two gives the reverse inequality. ∎

**Remarks.** Antipodal symmetry pairs equal port distances and homogeneity doubles the central and demand lengths, leaving the same free Young parameter.
Its value $1/(2M)$ gives coefficient $M$ on $V$. Before using $R^2/M\le R$, the error in a single application is $(8R+4R^2/M)J_0^2$.

**Example.** For Euclidean length and $a=(1,0),b=(1,1)$, the crossed squares are $5$ and $1$. The two input squares sum to three. The identity compares two unequal antipodal scales and the factor two restores the total six. With a periodic parity cut, the corresponding nonhomogeneous length can fail the identity even though it is an RMS length.

## 9. Adding points without moving old ones



This section is the second tensor construction, independent of §§6–8. It takes covers and wire tables from §§1 and 5 and compactness from §5.4. Averaging spectral evaluations multiplicatively respects tensor products but may violate a sum bound. A cover infimum supplies the sum bound, and two gauge facts, on directed infima and on localization, allow one to recover multiplicativity while retaining a value. Joint placement uses them with tensor products of old wires as the prescribed objects. It converts a joint random assignment into a price and preserves old coordinates exactly, which allows successive placements to share their earlier points. The section feeds §10 with synchronized subdivided segments and §11 with midpoints.



### 9.1 Directed infima of pregauges

On a commutative monoid with finite covers, call $p$ a pregauge if it is nonnegative, normalized at $1$, submultiplicative, and bounded above at a covered object by the sum on any cover. The covers used here admit singletons, composition and multiplication by a fixed object. Say a comparison $(x,y,c)$ is retained by $p$ if $p(tx)\le c p(ty)$ for every $t$.

> **Directed infima.** A nonempty downward directed family $(p_i)$ of nonnegative normalized functions obeying cover inequalities has pregauge infimum if for every $i,s,t$ some $j$ satisfies $p_j(st)\le p_i(s)p_i(t)$.

**Proof.** Nonnegativity and normalization pass to the infimum. Separate approximants at unrelated indices need not be compatible. Directedness gives one index approximating all entries of a finite cover, or both $s,t$ before choosing the product witness $j$.
If a cover has $k$ terms, simultaneous error $\delta/(k+1)$ contributes at most $k\delta/(k+1)$, also covering the empty family. For a product, bound it by the product of the two upper approximants and let the errors go to zero. Retained comparisons with $c\ge0$ pass to the infimum. ∎

**Example.** On the free commutative monoid generated by $g$ with identity covers, the decreasing family $p_i(g^m)=(1+1/i)^m$ for $i\ge1$ consists of multiplicative functions. Its infimum is one on every power, preserving the cover inequality.

### 9.2 Localizing at a tensor

Directed infima allow normalized translates to converge without losing cover bounds. Localization uses this to preserve the contribution of one designated tensor through minimization.

> **Localization.** For a pregauge $p$ and $f$ with $p(f)>0$ and $p(f^n)=p(f)^n$ for every $n\ge0$, there is a pregauge $p'\le p$ retaining $(1,f,1/p(f))$ and every nonnegative comparison retained by $p$.

**Proof.** Set $p_n(t)=p(tf^n)/p(f)^n$ and $p'=\inf_n p_n$. At $n=0$ this is the original function in the family. The denominators keep the unit value one and make the sequence decreasing, where unnormalized translates could grow or decay.
Covers persist on multiplying by $f^n$, and $p_{2n}(st)\le p_n(s)p_n(t)$. The directed-infimum proposition applies. Shifting the sequence shows $p'(tf)=p(f)p'(t)$, and all earlier comparisons hold for every translate. ∎

**Example.** On the free commutative monoid in $f,g$ with singleton identity covers, let $p(f^ng^m)=2^n3^m2^{-\min(n,m)}$. Superadditivity of $\min$ gives submultiplicativity, and pure powers of $f$ have exact growth. With $p(f)=2$, the normalized translate has value $3/2$ at $g$ for every positive translate exponent, so localization reduces $p(g)=3$ to $p'(g)=3/2$.

### 9.3 Joint placement

> **Joint placement.** Let $d$ be a price on any set $Y$, let $Q$ be a set of new points, and let finitely many maps $\pi_j:Y\sqcup Q\to Y$ be the identity on $Y$. For any weights $\theta_j\ge0$ summing to one there is a price $\widetilde d$ on the union that extends $d$ and satisfies $\widetilde d(x,y)\le\sum_j\theta_jd(\pi_jx,\pi_jy)$ for all $x,y$.

**Proof.** The proof has five steps: a cover infimum that agrees with the old functional on embedded tensors, a minimal gauge that retains one designated value, the identification of that minimal gauge with a spectral functional, the choice of the designated tensor that pins every old edge, and the passage from spectral tables to prices on arbitrary sets.

*The cover infimum.* First take finite party sets $I\subset I'$ and a spectral functional $F$ on $I$. Discard zero weights and regroup tensor legs along each retraction. The cost of $t$ is $f(t)=\prod_j F(\pi_{j*}t)^{\theta_j}$. For the gauge argument identify tensors that restrict to one another. Covers and costs respect these classes, whose products are associative and commutative. Define $p(t)=\inf\sum_i f(b_i)$ over covers of $t$. A singleton bounds $p$ by $f$, refinement gives the cover inequality, and multiplying covers gives submultiplicativity.
If an embedded tensor is covered, pull the actual local summands back to its original coordinates. This yields a single cover $(c_i)$ downstairs. Each $c_i$ restricts from $\pi_{j*}b_i$ for every $j$, since insertion followed by regrouping is the identity. Separate covers would give no common sum.
Consequently $F(A)\le\sum_i F(c_i)\le\sum_i f(b_i)$ and $p(\iota_* A)=F(A)$, including $A=1$ and all powers. The construction uses a cover infimum because the product majorant can exceed the sum of the costs of its summands.

*A minimal gauge.* Designate the embedding $C=\iota_*C_0$ of an old tensor $C_0$. On its powers the preceding equality and multiplicativity of $F$ give $p(C^n)=F(C_0)^n=p(C)^n$. If $p(C)>0$, these values are positive. Localize at $C$ and retain both comparisons expressing equality $q(tC)=p(C)q(t)$ for every $t$. If $p(C)=0$, domination already pins its value to zero.
In either case take a minimal pregauge under the resulting upper bound and with the designated comparisons. Pointwise infima of nonempty chains remain pregauges by directedness and preserve the comparisons, so the minimal element exists by Zorn's lemma.

*The minimal gauge is spectral.* For such a minimal gauge $q$, use the growth rate $\rho(t)=\inf_{m\ge1}q(t^m)^{1/m}$. The multiplicative form of Fekete’s lemma† gives the limit and $\rho\le q$. Submultiplicativity of $q$ then gives submultiplicativity of $\rho$. The value at the unit is one, since a bound $1\le C a^m$ for all $m$ precludes $a<1$.
A retained comparison iterates to $q(t x^m)\le c^m q(t y^m)$ and therefore persists for $\rho$. At $c=0$ all positive powers on the left vanish.

For the cover inequality, for each cover member choose a positive rate $a_i>\rho(b_i)$ and $C_i\ge1$ with $q(b_i^m)\le C_i a_i^m$ for all $m$. Applying the cover to one original factor at a time bounds $q(t^m)$ by the sum over words of length $m$ of the costs of the corresponding products. Group repeated factors first, so the constant for each member is paid once. The multinomial sum is at most $(\prod_i C_i)(\sum_i a_i)^m$, instead of $(\sum_i C_i a_i)^m$.
For $k$ cover members the rates and a positive slack fit in error $\delta$ by choosing each increment at most $\delta/(k+1)$, including the empty cover.
Thus $\rho$ is admissible and minimality yields $q=\rho$, giving equality on powers. For $q(f)>0$, localizing at $f$ retains the designated comparisons, so minimality forces $q(tf)=q(t)q(f)$. At a zero factor, nonnegativity and submultiplicativity already force a zero product.
The minimal gauge is spectral.

*Pinning every old edge.* Now let $C$ be the product of all dimension-two wires on old pairs, embedded upstairs. Equality on this tensor gives equality of the sum of all old edge exponents, and each old exponent is individually bounded above by its original value. The deficits have one sign and hence all vanish.
On new pairs the logarithm of the cost bound is the stated joint-placement bound.

*From spectral tables to prices.* For a finite test, retain all old points involved and the images of each test point under every placement, so every sampled location lies in the finite old set.
Use a single scaled spectral approximation on that finite set. Its error on the weighted upper bounds is at most its largest entry error. Each scaled extension passes all finite tests. For a test map $g$ and an extended functional $F'$, the functional $t\mapsto F'(g_*t)$ is spectral because regrouping respects the unit, products and covers. Its wire table is $e_{F'}(g(i),g(j))$, even for repeated points. Take a convergent subnet of the bounded extensions to pass to the finite price case. The weights are joint fiber probabilities if the placements are specified by a random map, since paired evaluations use the same outcome. The constant function one verifies their sum.

For arbitrary $Y,Q$, apply the finite assertion on each finite subset with its retained old images. Extend the tables by zero to a common product box and take a limit along an ultrafilter containing the tails of finite supersets. Every finite test and every old equality holds throughout its tail. The limit gives one table even when the finite solutions disagree on overlaps. ∎

**Remarks.** The finite weighted sum can equally be obtained by integrating the joint map on a discrete probability space and collecting its joint fibers.
Any bounded positive approximation error tending to zero gives compactness, with its uniform bound setting the extra allowance.
In the power-rate bound, if one power of order $n$ is below $a^n$, the remainder $m\bmod n$ costs at most $c_0^{n-1}$ with $c_0=\max(1,q(t)/a)$. $c_0^n$ also suffices.
Strassen’s extension theorem preserves every value on the prescribed subsemiring, as restated by Vrana–Zuiddam (2026), Proposition 2.15 [3]. The extension here prescribes every old edge and bounds every new one.

> **Synchronized segments.** Let $d$ be a price on $Y$, let $(a_q,b_q)$ be a family of pairs of points of $Y$, and let $M$ be a positive integer, with subdivision indices $j,j'\in\{0,\ldots,M\}$ and labels $\omega\in\{0,\ldots,M-1\}$.
> There is a price extension with points $\gamma_q(j)$ that have the subdivision distances on each segment. At each common index $j$, the distance between points on two segments is at most the weighted average of the two endpoint distances, with weights $1-j/M$ and $j/M$.

**Proof.** Adjoin points $\gamma_q(j)$ for $0\le j\le M$, and use the $M$ equally weighted maps indexed by a label $\omega<M$, where the map with label $\omega$ sends $\gamma_q(j)$ to $b_q$ if $\omega<j$ and to $a_q$ otherwise. For $j\le j'$ exactly $j'-j$ labels give different threshold decisions at $\gamma_q(j),\gamma_q(j')$, so the extension satisfies $\widetilde d(\gamma_q(j),\gamma_q(j'))\le (j'-j)\,d(a_q,b_q)/M$. In the same way $\gamma_q(j)$ is within $j\,d(a_q,b_q)/M$ of $a_q$ and within $(1-j/M)\,d(a_q,b_q)$ of $b_q$. The endpoint bounds at indices $0$ and $M$ pin the two ends to $a_q,b_q$ at distance zero, and the triangle inequality forces equality in all three bounds. For two segments at a common time the same threshold gives $\widetilde d(\gamma_q(j),\gamma_{q'}(j))\le(1-j/M)\,d(a_q,a_{q'})+(j/M)\,d(b_q,b_{q'})$. In particular motion toward one common point contracts separations by the remaining fraction $1-j/M$. ∎

**Example.** Take a segment of length $b=2$ and $M=4$. At times $1/4$ and $3/4$ the labels $\omega=1,2$ disagree and the bound is $2\cdot2/4=1$, the distance along the segment. With independent choices, mismatch for two times $s,t$ on the same segment has probability $s+t-2st$. At $s=1/4,t=3/4$ this is $5/8$ and the bound is $5/4$. At $s=t=1/2$ it is $1/2$, which bounds the distance from a point to its own copy by $1$ where the shared label gives zero.

## 10. The squared midpoint deficit



Here the two tensor constructions meet. From §9 the section takes synchronized subdivisions, including motion from each subdivision point toward a test point. From §8 it takes the parallelogram law for the averaged length of the resulting grid of prices. In the grid limit the radial fraction approaches $\theta t$, and the common-time placement bounds tangential lengths by the remaining fraction times their original bound, whose squared factor averages to $1-\theta+O(\theta^2)$. The change of the radial square must therefore be measured to first order too, which is the purpose of the shear. The parallelogram law lets motions at different shears be compared. The leading radial square cancels, exposing the first-order tangential contraction and the signed change of radial square. The result holds at any midpoint that a price already contains, and §11 applies it to the midpoints inserted by placement.



> **Midpoint deficit for prices.** For any price $d$ and points $x_+,x_-,m,z$ with $d(x_+,m)=d(x_-,m)=D$ and $d(x_+,x_-)=2D$,
> $$
> d(z,m)^2\le \tfrac12[d(z,x_+)^2+d(z,x_-)^2]-D^2.
> $$

**Proof.** Fix an integer $T\ge2$ and let $\theta=1/T$. At scale $n$ use the synchronized segments of §9.3 twice, with $n^2$ steps on each side from $x_b$ to $m$, then $n^2T$ radial steps from every side point $\gamma_{b,i}$ to $z$. Horizontal speed is bounded by $D/n^2$ and the common radial placement bounds horizontal distances by their original bound times the remaining fraction. Both sides have zero distance at their final endpoint and stay at zero distance at common radial times.
On lattice point $(i,k)$ take side index $i$ and radial index $u=i+k+n$, clamping the two indices separately to their allowed ranges. Scale the price by $n^2$ and write $L_i=d(z,\gamma_{b,i})$ with side index clamped. Put $B=D+d(z,m)$, $J=\langle L_i^2\rangle$, and $G=d(z,m)^2-\tfrac12\sum_b d(z,x_b)^2$. Each $L_i\le B$. At neighboring lattice points the scaled cost is bounded by $D+\theta B$ horizontally and $\theta B$ vertically, so the averaged homogeneous length $N$ of §8 applies. In particular, for any $S\ge0$,
$$
n^2 |L_{i+S}^2-L_i^2|\le 2BSD
$$
by factoring the difference, using the horizontal chain for the first factor, and bounding the sum by $2B$.

We need four bounds on $N$: a horizontal lower bound, a diagonal upper bound, a vertical upper bound, and a lower bound along long oblique steps. Their comparison must preserve the signed coefficient of $G$.

For $(1,0)$ use signed increments of distance to the starting point of each side. Summing through $i=0,\ldots,n^2-1$ gives the final minus the initial distance, with the $n^2$ scaling canceled by the horizontal mean. At the far end the two points have distance zero, hence the sum of their final distances to the two starts is at least $2D$. At the near end the initial distances are at most $2\theta d(z,x_b)/n$. Thus the limiting signed mean is at least $D$. Shift invariance gives at least $SD$ for $S$ steps by telescoping, and RMS dominates this signed mean. Hence $N(1,0)\ge D$.

For $(1,-1)$ the radial time is fixed along the step. The scaled distance is at most $D(1-\theta i/n^2)$ on the averaging window. The positions run from $0$ through $1-1/n^2$, with mean $1/2-1/(2n^2)$ on this half-open grid.
Squaring before averaging retains the gain $-\theta D^2$ and costs at most $\theta^2D^2$ in the remainder. Hence $N(1,-1)^2\le D^2(1-\theta+\theta^2)$. The uniform step bound $D$ loses the gain.
A vertical step changes the radial fraction by $1/(n^2T)$, so its scaled cost is at most $\theta L_i$ and $N(0,1)^2\le\theta^2J$.

For positive integers $A,S$, move by $S(1,-1-A)$. The radial index changes from $u$ to $u-AS$. For $AS\le u\le n^2 T$ both radial indices stay in range and their fractions differ by $AS/(n^2T)$.
Take $n\ge\max(AS,2)$ so this holds throughout the window and $u\le2n^2$. A threshold independent of $AS$ could fail already at $i=k=0$.
Write $\rho=1-\theta u/n^2$, $L'=L_{i+S}$, and $a_*=AS\theta$. Radial distances to $z$ are exact by the two endpoint bounds and triangle. The scaled distance $W$ of the oblique step is at least $|n^2\rho(L'-L_i)+a_*L'|$. Square, drop the first square and use $2L'(L'-L_i)=L'^2-L_i^2+(L'-L_i)^2$. Replacing $\rho$ by one in the signed difference costs at most $4AS^2\theta^2DB$, since $1-\rho\le2\theta$ and $n^2|L'^2-L_i^2|\le2BSD$. Thus
$$
W^2\ge a_*^2 L'^2 + a_*n^2(L'^2-L_i^2)-4AS^2\theta^2DB .
$$
The mean of the signed difference with the $n^2$ factor is $SG$ in the limit. The last $S$ terms telescope at the common endpoint, and the first $S$ terms approach the two starts. Replacing this difference by its magnitude would erase the information about the sign of $G$.
The mean of $L'^2$ is $J$ by shift invariance. Divide by $S^2$ and take the homogeneous limit. With $F_j=N(1,-1-j)^2$ this gives
$$
F_A\ge A^2\theta^2J+A(\theta G-4\theta^2DB).
$$

The parallelogram law bounds the second difference of $F_j$ by $2\theta^2J$, starting at $j=0$ with $F_{-1}=N(1,0)^2$. Summing the increments gives $F_A\le F_0+A(F_0-F_{-1})+A(A+1)\theta^2J$. The leading $A^2$ terms cancel, leaving only $F_0/A$ after division by $A$. Take $A$ to infinity at fixed $T$ to remove this allowance.
Keeping the shared second moment $J$ is essential. An early replacement by $B^2$ on the upper side leaves an allowance $A\theta^2(B^2-J)$ after division by $A$.
Using $J\le B^2$ now gives $\theta(G+D^2)\le\theta^2(D^2+B^2+4DB)$. Divide by positive $\theta$ and then send $T$ to infinity. Substituting zero first would lose the entire linear deficit. ∎

**Remarks.** Foertsch–Lytchak–Schroeder (2007), Theorem 1.3 [16] give a partial precedent: they characterize nonpositive curvature of geodesic spaces by the Ptolemy inequality together with Busemann convexity, passing through a blow-up to a normed plane and through angles. Here there is no convexity to start from, and the deficit is computed directly from the parallelogram law of the averaged length.

**Example.** In a Euclidean plane take the two ends $(\pm D,0)$ and $z=(0,b)$ for $D,b>0$. Along each side the pre-radial square at position $t$ is $b^2+D^2(1-t)^2$. Thus $J=b^2+D^2/3$, strictly below $(D+b)^2$, and its endpoint change is $-D^2$. The model exhibits both why the squared shear coefficient must match and what signed quantity survives.

## 11. A complete host inside the price class



The deficit of §10 holds whenever a midpoint is already present. Joint placement (§9) inserts midpoints without altering any old values, so iterating and completing supplies a space in which all pairs admit the deficit inequality, and the closedness of §5.4 keeps all finite configurations prices. For two given host points $x,v$ and $0\le t\le1$, the complete host supplies a minimizer of $(1-t)d(\,\cdot\,,x)^2+t\,d(\,\cdot\,,v)^2$. The full quadratic growth at that minimizer gives segment comparison with its exact coefficient. Segment comparison controls equality in quadrilaterals. The quadrilateral inequality feeds the rank bound of §12, its equality case feeds the rigidity argument of §13, and the rectangle formula fills the Euclidean cube in §14.



### 11.1 Completing a price with midpoints

A **complete CN space** here is a complete metric space $(X,d_X)$ in which each pair $x,v$ admits a point $m$ satisfying the Bruhat–Tits midpoint inequality [8]
$$
d_X(z,m)^2\le [d_X(z,x)^2+d_X(z,v)^2]/2-d_X(x,v)^2/4
\quad\text{for every }z.
$$
Testing the endpoints makes both distances at most $d_X(x,v)/2$, with equality by triangle. Without the subtraction, these tests only force the upper bound $d_X(x,v)/\sqrt2$. For $x=v$ the same test gives $m=x$.

> **Complete price realization.** For every set $V$ with a price $d$ over $K$, there exist a complete CN space $X$ and a distance-preserving map $V\to X$ such that $d_X$ is itself a price over $K$.

**Proof.** Start with named points of depth zero. At stage $n+1$ adjoin midpoint terms for pairs whose maximum depth is $n$. Use joint placement with two equally likely outcomes sending every term to its first or second endpoint. For one positive length $b$, probabilities $t,1-t$ give endpoint bounds $tb,(1-t)b$. They both reach the required $b/2$ bound only at $t=1/2$. Existing distances are preserved by the extension.
The distance between two terms is frozen once the stage contains both, at depth at least the maximum of their depths. Their own midpoint is present by the next stage. No finite stage includes all depths.
Every finite tuple comes from some stage, so the stabilized pseudometric is a price. The midpoint deficit of §10 gives the deficit on these terms. Distinct names can have distance zero. Quotient by zero distance and complete the metric quotient, preserving the original distances.
Every finite tuple of completion points is a limit of tuples from the dense set. The finite price sets are closed, giving the price property on $X$.

For endpoints in the dense set, first extend the deficit to every test point by continuity with its same midpoint. Then for arbitrary endpoints take approximating pairs in the dense set and test the inequality at another approximate midpoint.
For the quantitative check, let the endpoints of two approximating pairs be within $\eta$ of each other and bound the length of the second pair by $R$. The second midpoint is within $\ell/2+\eta$ of both first endpoints, where $\ell$ is the second pair's length. The first half-length is at least $\max(0,\ell/2-\eta)$. The midpoint square is consequently bounded by $2R\eta+4\eta^2$. In particular a tolerance $\eta\le1$ with $(2R+4)\eta<\varepsilon^2$ suffices. This particular estimate uses a bound on pair length. In fact, midpoints with a common endpoint satisfy $d(m(x,v),m(x,v'))\le d(v,v')/2$. Apply CN to $(x,v)$ at $m(x,v')$, then to $(x,v')$ at $v$. Using the half-length distances, the squared bound reduces to $d(v,v')^2/4$. Changing both endpoints by way of one common endpoint gives $d(m(x,v),m(x',v'))\le [d(x,x')+d(v,v')]/2$ already on the dense midpoint space.
The midpoints are Cauchy and their limit satisfies the deficit by continuity. ∎

**Example.** The two-point metric at distance two is already complete, yet has no midpoint. A placement with equal weights adds a point at distance one from each endpoint, with both distances forced by triangle. Completing the old two-point space cannot do this.

### 11.2 Strong convexity and segment comparison

> **Strong convexity.** Let $C$ be a nonempty closed midpoint-convex subset of a complete CN space, and let $\Theta$ be a continuous nonnegative function on the space. If for some $c>0$ and all $x,y\in C$ one has $\Theta(m)\le(\Theta(x)+\Theta(y))/2-cd(x,y)^2/4$ at their midpoint, then there exists $b\in C$ with $\Theta(b)+cd(b,y)^2\le\Theta(y)$ for all $y\in C$.

**Proof.** Choose $x_n\in C$ within $1/(n+1)$ of the infimum. The deficit controls $cd(x_n,x_m)^2/4$ by the mean of these two errors. To ensure distance less than $\varepsilon$, take indices beyond $n_0$ with $n_0+1>4/(c\varepsilon^2)$. This bound deteriorates as $c$ decreases. Completeness, closedness and continuity give a minimizer $b$.
Comparing against a single midpoint gives only $c/2$ as a growth coefficient. If the bound holds with coefficient $c(1-2^{-k})$, evaluate it at the midpoint of $b,y$, use the midpoint upper bound for $\Theta$, and rearrange to get coefficient $c(1-2^{-(k+1)})$ at $y$. Start at zero and let $k$ tend to infinity. ∎

Segment comparison is the following consequence. In a complete CN space, for points $x,v$ and $0\le t\le1$ there is a unique point $b$ at distances $t\,d(x,v)$ and $(1-t)\,d(x,v)$ from $x$ and $v$, and every $z$ satisfies $d(z,b)^2\le(1-t)d(z,x)^2+td(z,v)^2-t(1-t)d(x,v)^2$.

**Proof of segment comparison.** For $0\le t\le1$, minimize $\Theta(y)=(1-t)d(y,x)^2+td(y,v)^2$ on the complete host. The CN inequality gives midpoint strong convexity with $c=1$, so its minimizer $b$ satisfies $d(z,b)^2\le\Theta(z)-\Theta(b)$. By completing a square, $\Theta(b)\ge t(1-t)[d(b,x)+d(b,v)]^2\ge t(1-t)d(x,v)^2$. The resulting comparison at $z=x$ and $z=v$ bounds the distances to $b$ by $td(x,v)$ and $(1-t)d(x,v)$. Triangle forces both to be equalities. Any other point with those distances has the same value of $\Theta$ and coincides with $b$ by quadratic growth. Thus $b$ is the unique segment point at fraction $t$, and the comparison has deficit $t(1-t)d(x,v)^2$. ∎

**Example.** On the line let $\Theta(t)=t^2+(t-2)^2$. The midpoint deficit has $c=2$. The minimizer is $1$ and $\Theta(t)-\Theta(1)=2(t-1)^2$. At $t=3$ the growth is eight, while the single-midpoint coefficient accounts for only four.

### 11.3 Equality on a quadrilateral

> **Quadrilateral and rectangle.** In a complete CN space the sum of squared diagonals of any quadrilateral is at most the sum of its squared sides. Equality forces equality of opposite sides. Moreover, suppose two segments $A_0A_1,B_0B_1$ have common length $h$, both matching endpoint distances are $\delta$, and both crossed endpoint squares are $\delta^2+h^2$. For all $s,t\in[0,1]$ the segment points satisfy $d(A_s,B_t)^2=\delta^2+(s-t)^2h^2$.

**Proof.** The CN midpoint inequality and triangle bound give, for diagonals $AC,BD$ and midpoint $O$ of $AC$,
$$
d(B,D)^2\le2[d(B,O)^2+d(D,O)^2]
\le d(A,B)^2+d(B,C)^2+d(C,D)^2+d(D,A)^2-d(A,C)^2.
$$
Use the weighted segment CN inequality from quadratic growth in §11.2. Replacing $O$ by the point of parameter $t$ on $AC$ yields a differentiable quadratic upper bound for the constant $d(B,D)^2$. If it is attained at $t=1/2$, its derivative there vanishes, giving $d(A,B)^2+d(A,D)^2=d(C,B)^2+d(C,D)^2$. Interchanging the diagonals supplies the other relation, and the two give equality of opposite sides.

For the rectangle, the four-point Cauchy–Schwarz inequality restated by Berg–Nikolaev in §1 of their 2015 preprint [6] gives $\Phi(p,p';r,r')\le 2d(p,p')d(r,r')$, where $\Phi=d(p,r')^2+d(p',r)^2-d(p,r)^2-d(p',r')^2$. We derive it below by subdividing the segments and applying the squared quadrilateral bound. The full endpoint form equals $2h^2$. Cutting both segments at $s,t$ splits the form additively into four pieces. Their upper bounds sum to $2h^2$, so each piece attains its bound, including
$$
d(A_0,B_t)^2+d(A_s,B_0)^2-\delta^2-d(A_s,B_t)^2=2sth^2.
$$
For the subdivision inequality, the squared quadrilateral bound gives $\Phi\le d(p,p')^2+d(r,r')^2$ on each cell. Subdivide the two segments into $m,n$ equal steps, sum all cells, and obtain $\Phi\le (n/m)d(p,p')^2+(m/n)d(r,r')^2$. Approximate the ratio that equalizes the terms. If one segment is constant the form vanishes. At $s=t$, applying the same form inequality with the endpoint pair $(A_0,B_0)$ and intermediate pair $(A_s,B_s)$ gives
$$
d(A_0,B_s)^2+d(A_s,B_0)^2-2s^2h^2\le 2\delta d(A_s,B_s).
$$
Together the two estimates yield $(d(A_s,B_s)-\delta)^2\le0$. Then segment CN bounds each cross square above by $\delta^2+s^2h^2$, with the sum attaining twice that bound. Thus $d(A_0,B_t)^2=\delta^2+t^2h^2$ and $d(A_s,B_0)^2=\delta^2+s^2h^2$, and substitution proves the formula. ∎

**Remarks.** The Flat Quadrilateral Theorem of Bridson–Haefliger (1999), II.2.11 [7] gives a partial precedent for filling the cube. Under the angle-sum hypothesis stated in the introduction, the convex hull is isometric to the convex hull of a convex planar quadrilateral [7]. Here the six endpoint distances determine a rectangle, and we apply the distance formula successively in each coordinate while keeping the entire cube inside one price.

**Example.** Take side lengths $h=2$ and $\delta=3$. Endpoint diagonals have squares thirteen. At $s=1/4,t=3/4$, the exact cross square is $9+4(1/2)^2=10$.

## 12. The rank inequality and its boundary



A price is the pullback of the metric of its complete host (§11), so the squared quadrilateral inequality holds for any four points of any price. This section applies it on the binary matrix space. The two diagonals of a binary block face have the same rank, so averaging before taking equality gives the rank bound and identifies its equality constraints. Disjoint coordinate blocks in common uniform left and right bases produce the two jumps of a quadrilateral, and averaging their squared lengths also over an independent uniform starting matrix gives the desired rank averages. The rank estimate sets the boundary of the admissible mean squares. Normalization and the uniform coordinate bound, with the compactness of §5.4, give a price on that boundary when strict contraction fails. This last step is the only place where the hypothesis on the field enters, and its output is the input of §13.



### 12.1 Common bases for transversal families

Call a finite family of binary matrices **transversal** if their column spaces form a direct sum and so do their row spaces. Write $X(P,Q,S)=P\,\operatorname{diag}(1_S)Q$ for invertible binary matrices $P,Q$ and a subset of coordinate indices $S$.

> **Common bases.** A finite family in $\mathcal M_\mu$ is transversal if and only if all its matrices have the form $X(P,Q,S_j)$ in common bases, with pairwise disjoint $S_j$.

**Proof.** Factor each matrix as a full-column-rank matrix times a full-row-rank matrix, with the inner index running over its rank. The column and row families are separately independent. Extend each family to a basis, assigning each factor's inner indices to the same coordinate positions in both extensions. Individual diagonalizations need not align, whereas these two common extensions produce disjoint blocks simultaneously. Conversely such disjoint blocks have independent column spaces and independent row spaces. ∎

**Example.** In dimension three, the rank-one matrices $e_1(e_1+e_2)^t$ and $(e_1+e_2)e_2^t$ are transversal. Take the first two column factors as columns of $P$ and the two row factors as rows of $Q$, appending $e_3$ and $e_3^t$. Their sum is supported on the first two common coordinates.

### 12.2 Subadditivity across rank classes

> **Rank bound.** For every price on $\mathcal M_\mu$ and all $i,j\ge0$ with $i+j\le\mu$, $M_{i+j}\le M_i+M_j$. In particular $M_r\le rM_1$ for $0\le r\le\mu$.

**Proof.** By complete price realization the price is the pullback of the metric of a complete CN space, so the squared quadrilateral inequality of §11.3 holds for any four of its points. Fix disjoint blocks of sizes $i,j$. Use the quadrilateral at $a,a+U,a+U+V,a+V$ with $U,V$ the blocks in common uniform independent left and right bases. Its two diagonals are jumps by $U+V$ because the matrices are binary. Their bases are uniform when $a$ is uniform and independent, even for the diagonal based at $a+U$. The invertible left and right action is transitive on each rank class, so the mean diagonal sum is $2M_{i+j}$ and the mean side sum is $2M_i+2M_j$. This makes the marginals uniform without averaging the price table itself.
Induct using $M_0=0$, which follows from the diagonal of a price. ∎

**Remarks.** These rank classes are the distance classes in the bilinear forms graph described by van Bon–Brouwer (1988), §8 [17]. The comparison for summing inequalities over cube directions is Enflo-type cube averaging: Ohta (2009), Proposition 5.2 [18] proves the corresponding cube inequality in nonpositive curvature by induction on the dimension of a Hamming cube, summing a four-point inequality over the cube. Here the domain is the matrix space, and the common random bases produce uniform rank marginals even when the table varies with the base point.

**Example.** At matrix size three, disjoint blocks of ranks one and two in common uniform bases, with an independent uniform starting matrix, give two full-rank diagonals and an expected sum of squared sides of $2M_1+2M_2$. Thus the full-rank mean obeys $M_3\le M_1+M_2$ before any extremality hypothesis.

### 12.3 Compactness at the rank bound

> **Normalized saturation.** Call a table on $\mathcal M_\mu$ extremal if it is a price and has $M_1=1$ and $M_\mu=\mu$. If the field is not contracting, for each $\mu\ge2$ there exists an extremal table.

**Proof.** The conditions express equality in the rank comparison with one fixed unit of squared length. A zero table cannot satisfy them.
For each $n$ use $t=\mu-1/(n+1)\ge1$. Failure of contraction supplies a price with $M_\mu>tM_1$, since $\sqrt t$ is in the stipulated range. At $t=\mu$ strict violation is ruled out by the rank bound. That bound also forces $M_1>0$ for every witness, so scale lengths by $1/\sqrt{M_1}$.
The number of ordered rank-one steps is $c_\mu=2^{\mu^2}(2^\mu-1)^2$, since each nonzero column and nonzero row gives exactly one rank-one matrix over $\mathbb F_2$. In the normalized table each step costs at most $\sqrt{c_\mu}$ by its contribution to the mean. Rank factorization connects any two points in at most $\mu$ such steps, bounding every entry by $\mu\sqrt{c_\mu}$. The empty chain has cost zero. The bound uses a positive test count whenever a rank-one step exists.
Fixing $\mu$ keeps this box in one coordinate space throughout the sequence. Compactness and continuity give a price with $M_1=1$, $M_\mu=\mu$. Without normalization, arbitrary rescalings could converge to the zero table. ∎

**Remarks.** In §2 of Mendel’s survey (2009) [19], the sketch of the second part of Theorem 1 uses a Rado-style compactness argument based on Matoušek’s Lemmas 3.4 and 4.4 to obtain an auxiliary host. The specifics here are the thresholds $\mu-1/(n+1)$, the normalization $M_1=1$ and the entry bound $\mu\sqrt{c_\mu}$.

**Example.** At $\mu=3$, the triangle and Cauchy–Schwarz estimate on a path of three rank-one steps gives mean square at most $9M_1$. Averaging the quadrilateral with diagonal blocks of ranks one and two gives $M_3\le M_1+M_2\le3M_1$. In an extremal table both splits attain equality.

## 13. Rigidity at the boundary



An extremal table from §12 starts with only two average equalities. Zero quadrilateral slack, through the equality case of §11.3, gives exact identities for transversal blocks. One face is not enough. With unit sides, equality on a single quadrilateral leaves the two diagonal squares equal to two plus and minus twice a mixed term, so the target is to make the same jump appear in different bases. In the smallest block,
$E_{11}+E_{22}=e_1(e_1+e_2)^t+(e_1+e_2)e_2^t$,
where both summands on the right contain the same off-diagonal entry and it cancels over $\mathbb F_2$. Independent changes in both matrix bases then remove the mixed terms between transversal directions and all variation among rank-one lengths. For a mixed term with one rank-one argument held fixed, the exchange takes place in the remaining two coordinates of a three by three matrix. This explains the use of the full matrix space before restriction to its diagonal, and the size at least three even for one square. The output, squared distance equal to rank, gives §14 the vertices of its cube.



### 13.1 Binary exchanges

> **Rank-one exchange.** Fix $W\in\mathcal M_\mu$ with $\operatorname{rank}W+2\le\mu$. If $\Phi:\mathcal M_\mu\to\mathbb R$ is additive on pairs that are transversal together with $W$, then $\Phi$ is constant on rank-one matrices transversal to $W$.
>
> **Common partner.** For $\mu\ge3$, any two rank-one matrices in $\mathcal M_\mu$ have a common rank-one transversal partner.

**Proof.** Write a rank-one matrix as $ux$ for column $u$ and row $x$. With $u,v$ independent modulo the column space of $W$ and $x,y$ independent modulo its row space, use the binary exchange
$$
ux+vy=u(x+y)+(u+v)y.
$$
Additivity gives $\Phi(ux)-\Phi(u(x+y))=\Phi((u+v)y)-\Phi(vy)$. Replace $x$ by $x+y$. The left reverses sign over the binary field and the right is unchanged, so both differences vanish over the reals. A single exchange would equate two differences and leave both free.
Even when only changing the row, a spare column outside $\operatorname{col}(W)+\langle u\rangle$ is needed, and conversely for a column change. This is where two available quotient directions matter. Codimension one may leave no spare.
Two distinct nonzero quotient classes over $\mathbb F_2$ are independent and hence can be connected by this move. Two lifts of the same class connect through another class. Change the row and then the column, since transversality of the endpoints alone provides no additivity relation between them. ∎

**Proof of the common partner assertion.** Choose a column outside the joint span of the two given columns, and independently a row outside the joint span of the two rows. Each span has dimension at most two. Their outer product has the required transversality. ∎

**Remarks.** Choosing a partner outside both joint spans as above requires those spans to be proper. For a common partner alone it suffices to avoid the two column lines and the two row lines separately. Size two already allows that choice, since there are three lines in each binary plane. The exchange argument needs $\operatorname{rank}W+2\le\mu$, so size two suffices for $W=0$, while size at least three is needed when a rank-one $W$ is held fixed.

**Example.** In dimension three hold $E_{33}$ fixed and exchange the factorizations of $E_{11}+E_{22}$ in the first two coordinates. Both exchanged pairs remain transversal together with $E_{33}$. Applying the reversed row change equates the values on $E_{11}$ and $e_1(e_1+e_2)^t$.

### 13.2 From average saturation to a rank formula

Equality of rank averages forces each transversal face to saturate. Binary exchange and a common partner then remove the mixed terms and identify all rank-one squares.

> **Rank rigidity.** Let $\mu\ge3$ and $d$ be extremal on $\mathcal M_\mu$. For every base $a$, invertible $P,Q$, and index set $S$, the square of the jump $X(P,Q,S)$ equals the sum of the squared jumps $X(P,Q,\{i\})$ for $i\in S$. In fact $d(a,b)^2=\operatorname{rank}(a-b)$ for all bases $a,b$.

**Proof.** The two scale conditions initially constrain averages only. Retain the price condition to apply pointwise quadrilateral nonnegativity.
The squeeze $M_\mu\le M_r+M_{\mu-r}\le\mu$ gives $M_r=r$ for all $r$. For each transversal face of ranks $i,j$ the mean slack is now zero. The finite uniform average tests every transversal pair and base with positive probability by the common-bases assertion. Every such face saturates, so opposite sides are equal.

Put $q_a(U)=d(a,a+U)^2$ and $\beta_a(U,V)=[q_a(U+V)-q_a(U)-q_a(V)]/2$. On a transversal pair the other diagonal square is $2q_a(U)+2q_a(V)-q_a(U+V)$, and opposite sides give $q_{a+U}(V)=q_a(V)$. The face also gives $\beta_{a+U}(U,V)=-\beta_a(U,V)$. For three transversal blocks, suppress $a$ and write subscripts for partial sums. Apply the face identity at $a+U_1$ with directions $U_1+U_2,U_3$. The other-diagonal formula yields
$$
(2q_1+2q_{23}-q_{123})+(2q_2+2q_{13}-q_{123})
=2(2q_1+2q_2-q_{12})+2q_3 .
$$
Hence $q_{123}=q_{12}+q_{13}+q_{23}-q_1-q_2-q_3$, precisely additivity of $\beta_a(U_1,\cdot)$ on the other two blocks.

For rank-one $W$, apply rank-one exchange to $\Phi(V)=\beta_a(W,V)$. The common partner and symmetry make its value $\lambda_a$ independent of the transversal rank-one pair. For three distinct diagonal units $I,J,K_0$, translating the base by $I$ and then by $J$ reverses the common value twice. But translating by $I+J$ reverses $\beta_a(I+J,K_0)=2\lambda_a$ once. Therefore $2\lambda_a=-2\lambda_a$, and $\lambda_a=0$. The available third direction is essential to this comparison.
Additivity extends the vanishing by decomposition into rank-one blocks in common bases. Hence squared lengths add across transversal pairs, the mixed term being exactly their defect of additivity. Splitting off one singleton at a time gives the asserted sum. An empty block has zero square.
Now the same exchange with $W=0$ applies to $\Phi=q_a$ and equates all rank-one values at each base. A rank-one shift preserves the common value by comparing a transversal opposite side. Such shifts generate the matrix space. The common value is one, since its mean $M_1$ is one and the test count is positive.
Factor every displacement into disjoint rank-one blocks to obtain the pointwise formula. ∎

**Example.** In a Euclidean parallelogram with two unit generators meeting at $60^\circ$, the diagonals have squares three and one, so the quadrilateral inequality saturates despite a mixed term of $1/2$. Orthogonal generators with squares $1/2$ and $3/2$ likewise saturate without equal edge lengths. The binary proof needs more decompositions than one diagonal cube supplies. Already $E_{11}+E_{22}=e_1(e_1+e_2)^t+(e_1+e_2)e_2^t$ cancels the extra off-diagonal entry. Use this exchange in two directions complementary to a fixed rank-one matrix to control its mixed terms.

## 14. Filling the cube and proving the dichotomy



Pointwise rank gives the vertex distances of a Euclidean cube. This section fills its coordinates in the complete price host of §11, where the rectangle identity of §11.3 determines distances between different fibers as well as within each fiber. It then assembles the theorem from the host, the extremal price of §12 and the rank formula of §13.



> **Cube filling.** In a complete CN space, for each $\mu\ge0$, any map from $\{0,1\}^\mu$ preserving all Euclidean distances extends to an isometric map of $[0,1]^\mu$.

**Proof.** Start with all coordinates binary. The squared coordinate difference is then the indicator that two vertex subsets differ in that coordinate. Induct by freeing one coordinate while keeping the old endpoint values.
At a parameter $s$ on an individual fiber choose the unique segment point at fraction $s$. To compare distinct fibers, their six endpoint squares are $1,1,E_\perp,E_\perp,E_\perp+1,E_\perp+1$, where $E_\perp$ is the squared distance in the other coordinates. Interpolating along each segment fixes its internal distances only. Rectangle equality fixes the squared cross distance at $E_\perp+(s-t)^2$.
When $E_\perp=0$ the fibers coincide by uniqueness, and the same formula gives their one-segment squared distance. This preserves all earlier values. ∎

**Example.** The points $(0,1/4)$ and $(1,3/4)$ are in different unit fibers. The cross square is $1+(1/4-3/4)^2=5/4$. Vertices alone do not approximate arbitrary squared Euclidean distances by rescaling: squared vertex distances are Hamming distances and obey the triangle inequality, whereas the squared distances at $0,1,2$ give $4>1+1$. Filling produces new cross-fiber distances while remaining in a price space.

**Proof of the theorem.** If $K$ is contracting there is nothing to construct. Otherwise fix a dimension $k$ and choose $\mu\ge\max(3,k)$. The rank argument uses $\mu\ge3$. The bound $\mu\ge k$ supplies enough coordinates to pad the configuration with zeros. The choice $\mu=k+3$ meets both bounds.
Take the normalized extremal price and its complete price realization. By rank rigidity the diagonal binary matrices give a Euclidean vertex cube there, and cube filling gives an isometric unit cube. For the given finite configuration $E$, choose any $R>0$ bounding all absolute coordinates. The affine coordinates $(E_i+R)/(2R)$ send $-R,R$ to zero and one. Pad the remaining coordinates with zeros. Translation cancels in differences, so the pullback lengths are the given lengths divided by $2R$. This common affine map suffices. For example, with $R=3$ the points $-3$ and $-5/2$ go to $0$ and $1/12$, at distance $1/12=(1/2)/(2R)$. Multiply the price by $2R$ to obtain Flat. ∎



## 15. Role of the dichotomy

If no binary matrix size $\mu\ge2$ admits a uniform strict contraction bound, every finite Euclidean distance table is a price. Read the other way, a field over which some finite Euclidean table is not a price must be contracting. The proof fixes the matrix size before passing to a limit. Only the matrix geometry uses the binary field. The tensor field is arbitrary. No downstream application of the dichotomy has been verified, so the payoff described here is internal to the paper.

Within the proof, the binary rank estimate consumes the quadrilateral inequality by pullback, and the Euclidean branch uses the same realization theorem again after rank rigidity. The first use needs only the four-point inequality. The second also needs the complete host to extend the vertices by geodesic interpolation.

### What the intermediate results let the proof do

The unconditional ingredients are usable before the alternative is decided. The determinant gives a joint spectral routing budget even before there are midpoints. The placement theorem adds points without changing old distances, and the fan proves the exact CN deficit without changing the field or making smoothness assumptions. Complete price realization maps the points of any price into a complete space with the midpoint inequality while preserving all distances, so every four points of the price satisfy the squared quadrilateral inequality. The rank bound follows for every price over every field, in the form $D_r\le\sqrt r\,D_1$. Contracting is thus a strict improvement of an inequality that always holds at $s=\sqrt\mu$. These two inputs meet again at cube filling: rank equality supplies the vertices, while the host supplies the interior as prices.

### Where the hypotheses come from

The theorem takes an arbitrary field $K$ as input, with its field operations and axioms given. The field $K$ is the coefficient field of the tensors, and through the spectral functionals on these tensors it determines which tables are prices in both branches. The binary field is fixed separately for the matrix ranks, and the distances are real-valued. The two cases of the proof come from testing whether a uniform strict contraction bound exists over the given $K$.

The conditions inside Contracting are the ones the extremizer argument consumes. The strict inequality $s^2<\mu$ leaves room for test values with squared thresholds $\mu-1/(n+1)$ approaching $\mu$, and $\mu\ge2$ keeps these test values at least one. At $s^2=\mu$ the comparison holds for every price by the rank bound, so the strict inequality is what gives the alternative content. The quantifier over all prices on $\mathcal M_\mu$ means that the negation supplies a price witness at each admissible coefficient. The rank-one length $D_1$ is positive for every such witness, fixes the normalization, and bounds every entry at fixed size. Squaring the full-rank RMS length gives $D_\mu^2=M_\mu$, and the normalized limit saturates $M_\mu=\mu$.

The conditions inside Flat are the ones the final construction meets. Flat quantifies over every dimension $k\ge0$, every finite set and every map into $\mathbb R^k$, with repeated points allowed. Finiteness bounds all coordinates at once, and $k$ sets the matrix size through $\mu\ge\max(3,k)$. An equivalent form asks that the Euclidean distances on each finite subset of every real Euclidean space form a price, by pullback from the image. The Euclidean branch uses failure of contraction to produce a normalized price at each fixed binary matrix size $\mu\ge2$. The rank formula makes the diagonal matrices the cube vertices. Complete price realization then preserves those distances, and filling, pullback and positive rescaling give the price required by Flat.

### Beside classical arguments

The Bourgain–Milman–Wolfson cube alternative, recalled by Mendel–Naor (2008), p. 251 [5], is a partial precedent. A metric space with no Bourgain–Milman–Wolfson type greater than one admits Hamming cubes of every dimension with distortion arbitrarily close to one [5]. Here equality in a rank average produces an isometric filled Euclidean cube. Berg–Nikolaev restate their characterization of geodesic CAT(0) spaces by the squared quadrilateral inequality in §1 of their 2015 preprint [6]. The inequality applies here because joint placement and the two-cut estimate give the complete space its CN inequality. Toyoda restates the characterization and displays the inequality in equation (1.1) [20]. The complete host’s distance is itself a price, so restriction to the filled cube preserves the spectral condition.

In the cited comparisons we found no statement that tables of spectral values on wires, or their completions, carry the geometry of nonpositive curvature.† The square-root bound on the binary matrix space has classical analogues for cubes in spaces of nonpositive curvature, such as Ohta (2009), Proposition 5.2 [18], and here it holds for a class defined by tensors over any field. The equality case is converted into the realization of every finite Euclidean table, and we found no precedent in those sources for the binary exchanges that force it.† According to Alman–Li–Pratt (2026) [2], for order-three tensors over fields of positive characteristic the three flattening ranks were the only explicit spectral points previously known, and the argument here uses no construction specific to the complex numbers.



## 16. Routine facts

The argument uses a small collection of standard restriction, averaging and metric facts. Restriction and cover rules enter the wire and placement arguments. The mean and limit rules pass crossing to a homogeneous length, and the metric and rank facts are used in the last three sections.

- Restriction is transitive and respects tensor products. Regrouping respects products, composites and covers up to mutual restriction.
- Singleton covers give monotonicity, cover refinement composes finite sums of restrictions, and products of covers use all pairs of cover terms.
- Matrix rank of a bipartite flattening is multiplicative and obeys cover bounds by rank subadditivity. Its wire exponent is one on the associated cut and zero within each side.
- Bounded real arrays admit ultralimits along a free ultrafilter. Ultralimits preserve finite algebraic combinations and closed inequalities. The limiting positive mean obeys Cauchy–Schwarz and its RMS obeys Minkowski.
- Fekete’s subadditive limit formula† is $\lim_{m\to\infty}h(m)/m=\inf_{m\ge1}h(m)/m$ for real subadditive sequences bounded below by zero. For a nonnegative submultiplicative sequence, writing $m=kn+r$ and bounding $a_m\le a_n^k a_r$ gives $\lim_{m\to\infty}a_m^{1/m}=\inf_{n\ge1}a_n^{1/n}$, with a zero term giving eventual zero.
- In complete CN spaces each segment has unique points of every fractional length. Dyadic midpoint comparisons followed by limits give
  $d(z,\gamma(t))^2\le(1-t)d(z,\gamma(0))^2+td(z,\gamma(1))^2-t(1-t)d(\gamma(0),\gamma(1))^2$. §11.2 proves the same comparison from quadratic growth.
- Matrix rank classifies the orbits under invertible left and right multiplication. The rank-one factorization over $\mathbb F_2$ has no scalar ambiguity. These orbits are the distance classes from the zero matrix in the bilinear forms graph described by van Bon–Brouwer (1988), §8 [17].

## Sources and checking

A proof assistant checked the dichotomy and the formal proofs it uses, including spectral extension, crossing, the midpoint deficit, rank rigidity and cube filling. It accepted the proof of the main theorem. The axiom check for that theorem found only standard axioms. A separate axiom check for a downstream route was not run.

As explained in Notation (§4), sentences citing a source report that work and are outside the formal check, as are uncited claims marked with a dagger (†). Examples, illustrations, failed shortcuts and motivation are informal. The prose derivations are informal accounts of the formal proofs and are not themselves part of the formal check. The formal averaging construction uses a particular free ultrafilter, while §8 describes the argument for an arbitrary one. The classical identifications in §6 are outside the formal check. No downstream use is verified.

## References

1. Matthias Christandl, Péter Vrana and Jeroen Zuiddam, *Universal points in the asymptotic spectrum of tensors*, Journal of the American Mathematical Society 36 (2023), 31–79, arXiv:1709.07851v3. <https://arxiv.org/html/1709.07851>
2. Josh Alman, Baitian Li and Kevin Pratt, *The edge of the asymptotic spectrum of tensors*, arXiv:2604.01386v2 (2026). <https://arxiv.org/html/2604.01386>
3. Péter Vrana and Jeroen Zuiddam, *The asymptotic spectrum of tensors is connected*, arXiv:2611.34664v1 (2026). <https://arxiv.org/html/2611.34664>
4. Nathan Linial, *Finite metric spaces—combinatorics, geometry and algorithms*, Proceedings of the International Congress of Mathematicians, Beijing 2002, vol. III, 573–586, arXiv:math/0304466v1 (2003). <https://arxiv.org/pdf/math/0304466>
5. Manor Mendel and Assaf Naor, *Metric cotype*, Annals of Mathematics 168 (2008), 247–298. <https://annals.math.princeton.edu/wp-content/uploads/annals-v168-n1-p07.pdf>
6. I. D. Berg and Igor G. Nikolaev, *A $K$-quadrilateral cosine characterization of Aleksandrov spaces of curvature bounded above*, arXiv:1512.01736v1 (2015). <https://arxiv.org/html/1512.01736>
7. Martin R. Bridson and André Haefliger, *Metric Spaces of Non-Positive Curvature*, Springer, Grundlehren 319 (1999), II.2.11, p. 181. <https://webhomes.maths.ed.ac.uk/~v1ranick/papers/bridsonhaefligerx.pdf#page=204>
8. Simone Blumer, *Spazi CAT(0), Teorema di Gromov e Oriented Right-Angled Artin Groups*, Università di Milano-Bicocca master’s thesis (2019–2020), arXiv:2105.04227v1 (2021), Definition 2.2. <https://arxiv.org/pdf/2105.04227#page=15>
9. Mariem Abdellatif, Peter Kuchling, Barbara Rüdiger and Irene Ventura, *Wasserstein distance in terms of the comonotonicity Copula*, arXiv:2410.19914v1 (2024). <https://arxiv.org/html/2410.19914>
10. Edward Pearce, “Notation,” *Integer Partitions Tutorial* (site copyright 2020), “Frobenius Coordinates”. <https://edwardmpearce.github.io/tutorial-partitions/intro/notation/#frobenius-coordinates>
11. Melvyn B. Nathanson, *On Erdős’s elementary method in the asymptotic theory of partitions*, arXiv:math/0002171v1 (2000), §1, Eq. (2). <https://arxiv.org/pdf/math/0002171#page=1>
12. T. H. Koornwinder, R. Wong, R. Koekoek, R. F. Swarttouw and W. P. Reinhardt, “Orthogonal Polynomials,” *NIST Digital Library of Mathematical Functions*, National Institute of Standards and Technology, version 1.2.9 (2026), §18.23, “Hahn Class: Generating Functions,” Eq. 18.23.4. <https://dlmf.nist.gov/18.23#E4>
13. Matthias Christandl, Angelo Lucia, Péter Vrana and Albert H. Werner, *Tensor network representations from the geometry of entangled states*, SciPost Physics 9 (2020), 042, arXiv:1809.08185v3. <https://arxiv.org/pdf/1809.08185>
14. Matthias Christandl, Péter Vrana and Jeroen Zuiddam, *Asymptotic tensor rank of graph tensors: beyond matrix multiplication*, Computational Complexity 28 (2019), 57–111, arXiv:1609.07476v2. <https://arxiv.org/pdf/1609.07476>
15. Filippo Cerocchi and Andrea Sambusetti, *A quantitative bounded distance theorem and a Margulis’ lemma for ℤⁿ-actions, with applications to homology*, Groups Geom. Dyn. 10 (2016), 1227–1247, arXiv:1412.6516v2 (2015). <https://arxiv.org/pdf/1412.6516#page=1>
16. Thomas Foertsch, Alexander Lytchak and Viktor Schroeder, *Nonpositive Curvature and the Ptolemy Inequality*, Int. Math. Res. Not. IMRN (2007), rnm100, arXiv:0705.1042v1, Theorem 1.3. <https://arxiv.org/pdf/0705.1042>
17. J. T. M. van Bon and A. E. Brouwer, *The Distance-regular Antipodal Covers of Classical Distance-regular Graphs*, in *Combinatorics, Eger (Hungary), 1987*, Colloquia Mathematica Societatis János Bolyai 52, North-Holland (1988). <https://ir.cwi.nl/pub/1536/1536D.pdf>
18. Shin-ichi Ohta, *Markov type of Alexandrov spaces of nonnegative curvature*, Mathematika 55 (2009), 177–189, arXiv:0707.0102v3, Proposition 5.2. <https://arxiv.org/pdf/0707.0102>
19. Manor Mendel, *Metric Dichotomies*, in *Limits of Graphs in Group Theory and Computer Science*, EPFL Press (2009), §2, arXiv:0710.1994v3 (2008). <https://arxiv.org/pdf/0710.1994#page=4>
20. Tetsu Toyoda, *An intrinsic characterization of five points in a CAT(0) space*, Anal. Geom. Metr. Spaces 8 (2020), 114–165, arXiv:1907.09074v3 (2020). <https://arxiv.org/pdf/1907.09074#page=1>
