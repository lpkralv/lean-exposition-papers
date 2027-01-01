# The finite congruence lattice graph criterion

> **Exposition only.** The graph criterion restates a classical closure theorem. An OpenAI model produced the Lean proof released in `openai/math`. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Version 2, 29 November 2026.

## Abstract

The classical closure criterion for finite congruence lattices can be stated using a lattice-valued distance on a complete graph. A finite lattice is the full congruence lattice of a finite algebra exactly when such a distance satisfies the witness conditions. The equivalence holds at each positive carrier size. Starting with a finite set of pairs, the proof compares two relations. One connects points by paths of images under maps that can only decrease colors. The other consists of all pairs whose colors lie below the join of the starting colors. The witness conditions make these relations equal.

> AI models automatically generated, revised and reviewed this exposition from the Lean proof. No human checked the mathematics during preparation of this exposition. This GitHub-only note shows how the automatic exposition method explains a Lean proof. An internal OpenAI model produced the proof, released on 6 October 2026. The AI-written preprint dated 24 September 2026 is the only other proof account of this formulation the project identified. The exposition follows the Lean proof. The preprint supplies context for the result and the Plectis Atlas records the scope of the external checks. [OpenAI release][release] · [OpenAI, *Finite congruence lattices: characterization and undecidability*, pinned OpenReferee version][preprint] · [Plectis Atlas][atlas]

## The finite representation problem

The graph criterion restates the known closure theorem for finite congruence lattices using a lattice-valued distance on a graph. The source preprint calls the graph method established background in §1.2. This note explains the AI-generated Lean proof of the restatement and how its conditions express the classical closure test. [DeMeo, Theorem 3.2.1][demeo] · [Snow, Corollary 2.2][snow] · [Werner, as cited by Snow][snow-bib] · [OpenAI preprint, §1.2][preprint]

An algebra consists of a set, its *carrier*, and basic operations. Here the operations form a finite list and are total, with each taking a finite number of inputs. A *congruence* is an equivalence relation compatible with every basic operation. If two input tuples have related entries in each coordinate, then their outputs must be related. Write $\operatorname{Con}(A)$ for all congruences of $A$, ordered by inclusion. The finite lattice representation problem asks whether every finite lattice is isomorphic to $\operatorname{Con}(A)$ for some finite algebra $A$. On a finite carrier, even an arbitrary set of finitary operations can be replaced by the finitely many distinct unary maps obtained by fixing all but one input. Those maps give the same congruences. [Burris and Sankappanavar, Chapter II, §5, for congruences][burris] · [Freese, Lemma 1][freese]

Grätzer and Schmidt proved that every algebraic lattice occurs as the congruence lattice of a finitary algebra, allowing an infinite carrier. Pálfy and Pudlák proved that the assertion that every finite lattice is the congruence lattice of a finite algebra is equivalent to the assertion that every finite lattice is isomorphic to an interval in the subgroup lattice of a finite group. The proof from algebras to groups uses a finite enlargement of the given lattice. Tůma proved that every algebraic lattice is isomorphic to an interval in the subgroup lattice of an infinite group. [Grätzer and Schmidt, Introduction, §1, Theorem I][gs] · [Pálfy and Pudlák, Theorems 1–2 and proof of Theorem 2][pp] · [Tůma, abstract][tuma]

In 1980 Pudlák and Tůma stated that every finite lattice embeds in a finite partition lattice, with bottom and top sent to equality and the universal relation. A chosen embedding gives a family of equivalence relations that operations must preserve. Sometimes every operation preserving that family also preserves an equivalence outside it. This forces an extra congruence and prevents the embedding from giving the full congruence lattice. In the plane example below, the extra congruence is the partition by $x-y$. [Pudlák and Tůma (1980), Theorem 7.10 and Conclusions][pt]

Lean checks the graph criterion. The examples, literature comparisons and fixed-size decision procedure are outside this formalization. The source preprint claims that representability is undecidable, that the finite lattice representation problem has a negative answer, and that recognizing full subgroup intervals in finite groups is undecidable. The Lean proof covers the graph criterion alone, as the family scope note and the coverage records from MathVet ("supporting-only") and Toledo ("DIFFERENT") indicate. This note takes no position on the preprint's broader claims. [OpenAI preprint, abstract][preprint] · [OpenAI formalization scope, family 206][scope] · [MathVet and Toledo coverage][atlas]

A color bound selects an equivalence on the vertices, called a *cut*. Conditions 1–4 make the cut map preserve meets, reflect order and send bottom and top to equality and the universal relation. Conversely, such a map determines the distance by giving each pair the least label whose cut contains it. A family of equivalences is *closed* if it contains every equivalence preserved by all self-maps that preserve the family. Here those self-maps are precisely the ones that can only decrease colors, and condition 5 expresses closure through paths of seed images.

To build a witness from a representation, color each pair by the label of the least congruence containing it. Each original congruence is a cut. For a finite set of seed pairs, follow paths made from images of those seeds under maps that can only decrease colors. Fixing all but one input of an operation gives a map that preserves paths. Changing the inputs one at a time then makes the path relation an original congruence. It must therefore contain the least original congruence containing the seeds. That least congruence is the cut at the join of the seed colors.

To build an algebra from a witness, take every self-map that preserves the cuts as a unary operation. Any equivalence that these maps all preserve is a congruence of this algebra. Seeding with all the pairs of such a congruence lets the path condition recover the whole congruence as one cut. Conversely, if the cuts are closed, the path relation is itself a cut since all admissible maps preserve it. It contains the seeds and therefore contains the least cut containing them, as condition 5 requires.

## Notation

Let $X$ be a set and $L$ a lattice with bottom $\bot$. Use the complete graph on $X$, including loops. A coloring assigns $c(x,y)\in L$ to every ordered pair in $X\times X$. A self-map $F\colon X\to X$ is *admissible* if $c(F(x),F(y))\le c(x,y)$ for every $x,y\in X$. Given a finite set $S\subseteq X\times X$ of *seed pairs*, mark $(F(u),F(v))$ for each $(u,v)\in S$ and each admissible $F$. The relation $P_S$ connects endpoints of finite paths through marked pairs in either direction. A path can have length zero, and successive edges can come from different seeds and maps.

The *cut* at $b\in L$ is $R_b=\{(x,y)\in X\times X:c(x,y)\le b\}$. Write $\vee$ for binary join and $J_S=\bigvee_{(u,v)\in S}c(u,v)$ for the finite join of seed colors, with $\bot$ as the empty join. A witness has a finite nonempty vertex set $X$ and satisfies the five conditions below. The clauses themselves also make sense on an arbitrary set. Conditions 1–3 give the lattice-valued distance axioms and make each cut an equivalence. Condition 4 makes cut inclusion reflect the order in $L$. Condition 5 requires marked paths for every pair in the least cut containing the seeds.

1. $c(x,y)=c(y,x)$ for all $x,y\in X$.
2. $c(x,y)=\bot$ if and only if $x=y$, for all $x,y\in X$.
3. $c(x,y)\le c(x,z)\vee c(z,y)$ for all $x,y,z\in X$.
4. For all $a,b\in L$ with $a\nleq b$, some $x,y\in X$ satisfy $c(x,y)\le a$ and $c(x,y)\nleq b$.
5. For every nonempty finite $S\subseteq X\times X$ and all $x,y\in X$, $c(x,y)\le \bigvee_{(u,v)\in S}c(u,v)$ implies $(x,y)\in P_S$.

See [Two ways a chosen coloring can fail](#two-ways-a-chosen-coloring-can-fail) for examples that satisfy conditions 1–4 and fail condition 5.

## Lemma 1. Path closure and the seed cut

The relation $P_S$ is the least equivalence containing $S$ and preserved by every admissible map. If the coloring satisfies conditions 1–3, $P_S\subseteq R_{J_S}$. For a witness, $P_S=R_{J_S}$, including for empty $S$.

**Proof.** Paths of length zero, reversal and concatenation give the equivalence laws. Applying the identity map marks each seed pair. For admissible maps $F,G$ and any $x,y\in X$,

$$
c(G(F(x)),G(F(y)))\le c(F(x),F(y))\le c(x,y).
$$

Thus $G$ sends an edge marked by $F$ to one marked by $G\circ F$ using the same seed. Applying $G$ to the vertices of a path also preserves reversed steps and paths of length zero. Any invariant equivalence containing $S$ contains every marked edge and therefore the endpoints of every marked path.

The cut $R_{J_S}$ is the least cut containing $S$, since any bound for the seeds is at least their join. Each cut contains the diagonal by condition 2 and is symmetric by condition 1. For transitivity, if two successive pairs have colors at most $b$, their join is at most $b$. Condition 3 then puts their endpoints in $R_b$. Each marked edge has color at most its seed color, so it belongs to $R_{J_S}$. As this cut is an equivalence, $P_S\subseteq R_{J_S}$. For a witness, condition 5 supplies $R_{J_S}\subseteq P_S$ for every nonempty finite $S$. Hence

$$
P_S=R_{J_S}.
$$

For empty $S$, both sides are equality. There are only paths of length zero, and the join cut is the bottom cut.

## The graph criterion

**Theorem.** Let $L$ be a finite lattice with bottom element $\bot$. The following are equivalent.

$$
\begin{gathered}
L\text{ is order-isomorphic to the full congruence lattice of an algebra}\\
\text{on a nonempty finite set with a finite list of finitary operations},\\[3pt]
L\text{ admits a colored-graph witness on a nonempty finite set.}
\end{gathered}
$$

A colored-graph witness is a coloring of all ordered pairs satisfying the five conditions under Notation. Each implication uses the carrier of its input. In particular, the equivalence holds separately at every positive size $n$, where $n$ is the number of elements of the carrier.

**Proof.** Proposition 4 supplies the witness on the carrier of the given algebra. Proposition 6 gives the representation on the vertex set of the witness.

Lean's theorem quantifies existentially over the size on each side. The fixed-size equivalence follows from the proof, which uses `principalColor_isGraphWitness` and `graphOrderIso` on the given carrier. The declaration assumes `[Fintype Lat]`, which the proof does not use. [Lean theorem][root] · [Forward lemma][g-forward] · [Reverse lemma][g-backward]

## From an algebra to a witness

Take $A$ on $X$ and an order isomorphism $e\colon L\to\operatorname{Con}(A)$. Write $\theta_A(x,y)$ for the principal congruence, the least congruence containing $(x,y)$. Intersect all the congruences containing that pair to obtain it. The universal relation is one of them, and intersections preserve the equivalence laws and compatibility with the basic operations.

### Proposition 1. Principal colors recover the original congruences

Let $X$ be any set, $A$ an algebra on $X$ with a finite list of finitary operations, $L$ a lattice, and $e\colon L\to\operatorname{Con}(A)$ an order isomorphism. Define $c(x,y)=e^{-1}(\theta_A(x,y))$ for all $x,y\in X$. Then

$$
\forall b\in L\;\forall x,y\in X,\qquad
c(x,y)\le b\quad\Longleftrightarrow\quad (x,y)\in e(b).
$$

**Proof.** By the definition of the principal congruence, $(x,y)\in e(b)$ exactly when $\theta_A(x,y)\subseteq e(b)$. Apply $e^{-1}$ to that inclusion. Thus $R_b=e(b)$.

### Proposition 2. Unary sections decrease principal colors

Let $X$ be any set, $A$ an algebra on $X$ with a finite list of finitary operations, $L$ a lattice, and $e\colon L\to\operatorname{Con}(A)$ an order isomorphism. Let $c(x,y)=e^{-1}(\theta_A(x,y))$. For every basic operation of $A$, every choice of one of its coordinates, and every assignment of values in $X$ to the other coordinates, let $T$ be the resulting unary translation. Then

$$
\forall x,y\in X,\qquad c(T(x),T(y))\le c(x,y).
$$

**Proof.** Choose one input of a basic operation and fix the others at elements of $X$. This gives a unary section. Preservation by these sections will let us check compatibility by changing one coordinate at a time. Mal'cev calls a single section a *principal translation* and a finite composite of sections an *elementary translation*. Apply compatibility of $\theta_A(x,y)$ to the two tuples for $T(x)$ and $T(y)$. The varying coordinate gives the pair $(x,y)$ and the fixed coordinates use reflexivity. Thus $(T(x),T(y))\in\theta_A(x,y)=e(c(x,y))$, and Proposition 1 gives the inequality. [Mal'cev, §1, pp. 4–5, Theorem 1][malcev]

### Proposition 3. The path relation contains the cut at the seed join

Let $X$ be any set, $A$ an algebra on $X$ with a finite list of finitary operations, $L$ a lattice with bottom, and $e\colon L\to\operatorname{Con}(A)$ an order isomorphism. Use the coloring $c(x,y)=e^{-1}(\theta_A(x,y))$. For every finite $S\subseteq X\times X$, including $S=\varnothing$,

$$
P_S\in\operatorname{Con}(A),\qquad
\forall x,y\in X,\quad c(x,y)\le\bigvee_{(u,v)\in S}c(u,v)
\quad\Longrightarrow\quad (x,y)\in P_S .
$$

**Proof.** We first show that $P_S$ is a congruence of $A$. Then its label under $e^{-1}$ will give an upper bound for all the seed colors. By Proposition 2 every unary section is admissible, so Lemma 1 shows that these maps preserve $P_S$.

Let $f$ be a basic operation of arity $m$, and let $\mathbf x,\mathbf y$ be tuples with $x_i$ related to $y_i$ by $P_S$ at every coordinate. For $0\le i\le m$ put

$$
\mathbf z^{(i)}=(y_1,\ldots,y_i,x_{i+1},\ldots,x_m).
$$

For $1\le i\le m$, the section at step $i$ with all coordinates except $i$ fixed sends the related inputs $x_i,y_i$ to $f(\mathbf z^{(i-1)}),f(\mathbf z^{(i)})$. Transitivity relates the outputs at $\mathbf x$ and $\mathbf y$. If $m=0$ the input tuples are equal and reflexivity suffices. Thus $P_S$ is compatible with every basic operation.

Now $P_S$ is an original congruence. Since $e$ is onto, it has a label $d=e^{-1}(P_S)$, and Proposition 1 gives $P_S=R_d$. Every seed belongs to $P_S$, so each seed color is at most $d$. Their join satisfies $J_S\le d$, also for empty $S$ because $\bot$ is least. It follows that $R_{J_S}\subseteq P_S$.

Each marked edge lies in $R_{J_S}$, which is a congruence of $A$ by Proposition 1. It contains the endpoints of every marked path, so $P_S=R_{J_S}$. Every congruence containing $S$ is a cut containing $S$, so this is the least congruence of $A$ containing the seeds.

### Proposition 4. Principal colors satisfy the five witness conditions

Let $X$ be any set, $A$ an algebra on $X$ with a finite list of finitary operations, $L$ a lattice with bottom, and $e\colon L\to\operatorname{Con}(A)$ an order isomorphism. Then

$$
c(x,y)=e^{-1}(\theta_A(x,y))\qquad(x,y\in X)
\quad\text{is a coloring satisfying all five witness conditions on }X.
$$

**Proof.** A congruence contains a pair exactly when it contains the reverse, so the two principal congruences agree. Equality is compatible with every operation, and every equivalence contains it. Thus $e(\bot)$ is equality, and Proposition 1 identifies it with the bottom cut. For the triangle condition, the cut at $c(x,z)\vee c(z,y)$ contains $(x,z)$ and $(z,y)$. It is a congruence, so it also contains $(x,y)$.

If $a\nleq b$, then $e(a)\nsubseteq e(b)$, which gives the separating pair by Proposition 1. Apply Proposition 3 to every nonempty finite seed set for condition 5. These five clauses hold on $X$ without a size restriction. In the theorem, $X$ comes from a finite representation on a nonempty carrier, so the coloring gives a witness there.

### A path through three points

Take $X=\{0,1,2\}$ with no operations, so every equivalence on $X$ is a congruence. The congruence lattice $M_3$ has equality at bottom, the three partitions merging just one pair as atoms, and the universal relation at top. Use these partitions as labels. Color a diagonal pair by bottom and each off-diagonal pair by the partition merging its endpoints. These are the principal colors, so Proposition 4 gives a witness.

The colors of seeds $(0,1)$ and $(1,2)$ join to top. Their join cut contains $(0,2)$, whose color is the third atom. That atom lies below neither seed color, so no admissible image of either seed marks the pair in either direction. The identity marks both seed pairs, giving the two-step path $0,1,2$.

## From a witness to an algebra

An admissible map preserves every cut. Conversely, a self-map that preserves every cut sends $(x,y)$ into the cut at $c(x,y)$ and is therefore admissible. Taking all these maps as operations gives the fewest invariant equivalences any unary algebra preserving the cuts can have. If an equivalence survives all these maps, it also survives any finitary operation preserving the cuts. Each section of that operation preserves the cuts, so the coordinate argument of Proposition 3 gives compatibility.

To recover a congruence, use all its pairs as seeds. Its paths stay inside the congruence, while condition 5 puts the whole join cut inside those paths.

### Proposition 5. The cuts give an order embedding into the unary congruences

Let $X$ be a finite set, $L$ a lattice with bottom, and $c$ a coloring on $X$ satisfying all five witness conditions for $L$. Let $B_c$ have carrier $X$ and one unary operation for each admissible self-map of $X$. Then

$$
\forall a,b\in L,\qquad R_a\in\operatorname{Con}(B_c)
\quad\text{and}\quad
\bigl(R_a\subseteq R_b\ \Longleftrightarrow\ a\le b\bigr).
$$

**Proof.** The admissible maps are a subset of the finite set of self-maps of $X$, so $B_c$ has finitely many operations. By conditions 1–3 each cut is an equivalence. Each unary operation preserves $R_a$ because it can only decrease the color of a related pair. Thus $R_a$ is a congruence. If $a\le b$, then $R_a\subseteq R_b$. If $a\nleq b$, condition 4 gives a pair in $R_a$ outside $R_b$.

### Proposition 6. Every congruence of the unary algebra is a cut

Let $X$ be a finite nonempty set, $L$ a lattice with bottom, and $c$ a coloring on $X$ satisfying all five witness conditions for $L$. Give $B_c$ the operations of Proposition 5. Then

$$
\forall\rho\in\operatorname{Con}(B_c),\qquad
\rho=R_b\quad\text{for}\quad b=\bigvee_{(u,v)\in\rho}c(u,v).
$$

In particular, $b\mapsto R_b$ is an order isomorphism from $L$ onto $\operatorname{Con}(B_c)$.

**Proof.** Let $\rho$ be a congruence of $B_c$. Use all its ordered pairs as seeds. There are finitely many, including $(x,x)$ for any vertex $x$.

$$
\rho\subseteq R_{J_\rho}\subseteq P_\rho\subseteq\rho.
$$

The first inclusion holds because each pair's color contributes to the join. The second is condition 5. The third holds because $\rho$ is invariant under the unary operations, so it contains the least invariant equivalence containing its pairs. Every congruence therefore equals a cut, and Proposition 5 makes the cut map an order isomorphism.

## Two ways a chosen coloring can fail

Write $\operatorname{Eq}(X)$ for the lattice of equivalences on $X$, ordered by inclusion. The join of two equivalences relates endpoints of paths whose steps belong to either equivalence.

A *singleton test* is condition 5 applied to a single seed $(u,v)$. It asks whether $R_{c(u,v)}\subseteq P_{\{(u,v)\}}$.

### The affine plane over $\mathbb F_3$ preserves joins and fails a singleton test

On $\mathbb F_3^2$, assign the three atoms of $M_3$ to the partitions into fibers of $x$, $y$ and $x+y$. Assign equality to bottom and the universal relation to top. Any two of the three forms are independent, so their partitions meet in equality. Their join is universal. Given two endpoints, there is a point with the first form equal to its value at the first endpoint and the second form equal to its value at the second endpoint. The two resulting steps give a path between the endpoints.

Color each pair by the least label whose assigned partition relates its endpoints. Diagonal pairs have color bottom, and a distinct pair can share at most one of the three forms. Thus the assigned partitions are exactly the cuts. They separate the labels and preserve binary joins. Since the cut at the join of two step colors is an equivalence containing both steps, the triangle inequality holds as well.

Preserving the $x$ and $y$ partitions forces an admissible map to have the form $(p(x),q(y))$. Preserving the $x+y$ partition gives $p(x)+q(y)=r(x+y)$ for some $r$. Setting $y=0$ and $x=0$ in turn shows that $p-p(0)$ and $q-q(0)$ both equal $r-r(0)$. The same identity then says that $r-r(0)$ is additive, hence multiplication by a scalar $\lambda$ on $\mathbb F_3$. Conversely, all maps of the form $(x,y)\mapsto(\lambda x+h,\lambda y+k)$ preserve the three partitions and therefore all the cuts. [Delhommé et al., Theorem 3.2][affine]

These maps also preserve the partition by $x-y$, which differs from every cut. The seed $((0,0),(1,1))$ has top color since its endpoints differ in all three defining forms. Its endpoints share a value of $x-y$, so marked paths stay within fibers of $x-y$. The pair $((0,0),(1,0))$ belongs to the top cut and has no marked path. The three-point example already realizes $M_3$ on a different carrier.

### The Boolean square passes singleton tests and fails to preserve joins

Let $L$ be the four-element Boolean lattice with atoms $a,b$. On $X=\{0,1,2,3\}$ give $(0,1)$ and $(2,3)$ colors $a$ and $b$, respectively, in both directions. Give the diagonal bottom color and all cross-block pairs top color. The cuts are equivalences ordered as the Boolean square, so the first four conditions hold. For an atomic seed, that seed and its reverse, together with the diagonal, give its entire cut by paths. For a top-colored seed, a map constant on each of the two blocks can send its endpoints to any pair while preserving the cuts. Diagonal seeds have the equality cut.

Use both atomic pairs as seeds. Each marked edge stays within one of the two blocks, and the identity marks both seeds. Their path relation is the partition $01\mid23$ into the blocks $\{0,1\}$ and $\{2,3\}$. The cut at the join of the seed colors is universal, so

$$
R_a\vee_{\operatorname{Eq}(X)}R_b=01\mid23<R_{a\vee b}.
$$

The two-block partition is an extra invariant equivalence.

On a finite nonempty carrier, given conditions 1–4, condition 5 is equivalent to passing every singleton test and preserving binary joins by the cut map.

If all singleton tests pass, $P_S$ contains $R_{c(u,v)}$ for each seed $(u,v)\in S$, since every path from a single seed is available with all seeds present. As an equivalence, $P_S$ contains the join of those cuts in $\operatorname{Eq}(X)$. For nonempty finite $S$, repeated binary join preservation identifies this join with $R_{J_S}$.

Conversely, condition 5 gives the singleton tests. For binary joins, first note that each label $a$ is the join of all colors at most $a$. Write $d$ for that join. If $a\nleq d$, condition 4 supplies a color at most $a$ that does not lie below $d$, a contradiction. Now take $S=R_a\cup R_b$. This is a nonempty finite seed set, and the join of its colors is $a\vee b$. Since admissible maps preserve both cuts, every marked edge stays in one of them. Thus $P_S$ is contained in $R_a\vee_{\operatorname{Eq}(X)}R_b$. Condition 5 puts $R_{a\vee b}$ inside $P_S$, and $R_{a\vee b}$ contains both cuts, giving equality.

## Representations at a fixed size

For a given $n>0$, enumerate the color tables on $n$ vertices. Test the first four conditions on all relevant pairs, triples and labels. Enumerate self-maps to find the admissible ones, then check reachability for each singleton seed and compare the binary joins of the cuts with the cuts at the joined labels. There are finitely many tables, self-maps and tests. By the same-carrier proof, $L$ has a representation on $n$ points exactly when one of the tables passes. One can also decide representability at size $n$ by enumerating all sets of unary operations on those points. Searching over increasing sizes eventually finds a witness if one exists. The criterion supplies no size bound at which a search with no witness can stop. DeMeo describes the related closure test for a prescribed system of partitions on a finite set. [DeMeo, §3.2, Theorem 3.2.1 and §6.2][demeo]

## Related constructions

The congruence generation theorem describes membership in a finitely generated congruence by a chain of term evaluations. In $B_c$, Proposition 6 identifies $R_{c(x,y)}$ with the principal congruence of $(x,y)$ because it is the least cut containing that pair. Thus $c(x,y)\le J_S$ puts this principal congruence below the join of the seed principal congruences for nonempty $S$. In the chain from Gillibert's Lemma 5.11, a term of the unary algebra with its parameters fixed is constant or applies a composite of the basic maps to one variable, with the identity allowed. Each step is therefore a loop or a marked seed image, possibly reversed. [Grätzer, Theorem 10.4, as cited by Gillibert][gratzer] · [Gillibert, Lemma 5.11, p. 13][gillibert]

Gillibert also compares bounds on joins of distances with bounds on joins of principal congruences. In his setting, generation by the pair distances gives surjectivity. Here condition 4 gives that generation, as shown in the proof about binary joins of cuts above. [Gillibert, Definition 5.1 and Lemma 5.14][gillibert-distance]

Pudlák's construction uses selected edges and requires every nonzero compact label to occur. Stable maps collapse an edge or preserve its label. On the union of his construction's stages, Pudlák verifies separate conditions for binary-join paths and for images of a single seed. Pudlák and Tůma's yeast graphs allow a surviving edge to have a weakly smaller label. Here every pair has a color, separation detects the order of the labels, and the finite-seed condition specifies congruence generation on the given carrier. [Pudlák, §§I–III][pudlak] · [Pudlák and Tůma (1976), Definition 1.2(b)–(c) and Theorem 1.6][yeast]

The equivalences preserved by all the cut-preserving maps are an instance of the fixed-carrier construction of Jakubíková-Studenovská, Pöschel and Radeleczki. Freese gives the same-carrier reduction to basic unary sections. The fixed inputs in a section come from the carrier and need no constant symbols. [Jakubíková-Studenovská, Pöschel and Radeleczki, §§2.1–2.2][fixed] · [Freese, Lemma 1][freese]

Let $L$ be a sublattice of the equivalences on a finite set $X$, containing equality and the universal relation. Snow’s Corollary 2.2 says that $L$ is the full congruence lattice of some algebra on $X$ exactly when every equivalence on $X$ definable from $L$ by a primitive positive formula belongs to $L$. Snow identifies his criterion with Werner's closure criterion via graphical composition. [Snow, Corollary 2.2 and p. 281][snow] · [Werner, preprint catalog][werner]

Kenney's 2009 slides label the complete graph of an algebra by least congruences and define homomorphisms that can only decrease labels. His flexibility condition uses paths of homomorphic images of seed edges when a target label lies below the join of the seed labels. Under his flexibility hypotheses, he reconstructs the congruence graphical algebra using all label-decreasing graph endomorphisms as unary operations. His formulation uses graphical composition and maps from flexible graphs. In this note the test uses the lattice order and self-maps of a single graph. On p. 19 Kenney credits Werner with reducing the graphical composition test to the complete graph whose pairs are labeled by the least equivalence in the chosen family that contains them. The comparison is based on the slides. The journal abstract and publication details were accessible, and the full text could not be checked. [Kenney, slides pp. 19 and 53–57][kenney-slides] · [Kenney, journal abstract][kenney]

## Lean concordance

The proof is `graph_criterion` in `GraphCriterion.lean` at line 291, with `Congruence.lean`, at `openai/math` commit `3344da59991ed94f9ba711217b29c1d760badfa6`. The Fable reviewers replayed both files with Lean v4.34.1 and Mathlib `d13f23b`, and Lean reported `propext`, `Classical.choice` and `Quot.sound` as the theorem's axioms. [Lean theorem][root] · [Congruence.lean][congruence] · [Lean version][toolchain] · [Mathlib pin][manifest]

MathVet, Toledo and McBurnett report Comparator acceptance for the graph challenge. MathVet classifies the result as supporting only, Toledo reports acceptance by Lean and nanoda, and McBurnett reports acceptance with nanoda disabled. These runs used `openai/math` commit `fd4aeeb`. The Fable reviews confirmed that the Lean sources and challenge file at that commit are byte-identical to those at `3344da5`. These records concern the Lean challenge. [MathVet Comparator][mathvet] · [Toledo][toledo] · [McBurnett][mcburnett]

The declarations below are in `OAI.FiniteCongruence`, including its nested `Congruence` namespace.

| Exposition | Declaration and source lines |
|---|---|
| Theorem | `graph_criterion`, [GraphCriterion.lean 291–298][root]. The statement asserts existence on each side. The proof applies the carrier-generic declarations in the Proposition 4 and Proposition 6 rows to the input size. |
| Algebra and congruence | `Algebra`, `Compatible`, `Congruence`, `Representable`, [Congruence.lean 18–37][c-model]. |
| Witness | `Admissible`, `Marked`, `Connected`, `IsGraphWitness`, `HasGraphWitness`, [GraphCriterion.lean 21–51][g-witness]. |
| Proposition 1 | `principalColor` and `principalColor_le`, [GraphCriterion.lean 58–66][g-color]. The definition and inclusion test for `Congruence.principal` are in [Congruence.lean 81–99][c-principal]. |
| Proposition 2 | `translation_admissible`, [GraphCriterion.lean 137–143][g-translation]. See `translation` and `translation_preserves` in [Congruence.lean 138–152][c-translation]. |
| Lemma 1 and Proposition 3 | `admissible_id`, `Admissible.comp`, `marked_map` and `connected_map`, [GraphCriterion.lean 104–130][g-path]. See `pathCongruence` and `principalColor_connected`, [GraphCriterion.lean 147–170][g-bound], and `relation_map_of_updates` and `compatible_iff_translations`, [Congruence.lean 111–163][c-updates]. |
| Proposition 4 | `principalColor_isGraphWitness`, [GraphCriterion.lean 172–179][g-forward], using `map_bot_equality`, `principalColor_eq_bot`, `principalColor_triangle` and `principalColor_reflect`, [GraphCriterion.lean 68–100][g-clauses]. See `Congruence.equality`, `Congruence.equality_le` and `Congruence.principal_comm`, [Congruence.lean 65–105][c-clauses]. |
| Proposition 5 | `graphAlgebra`, `labelCongruence`, `labelCongruence_apply` and `labelCongruence_le_iff`, [GraphCriterion.lean 188–239][g-cuts]. The proof uses conditions 1–4. |
| Proposition 6 | `connected_below_congruence`, `labelCongruence_surjective` and `graphOrderIso`, [GraphCriterion.lean 243–285][g-backward]. |

## References

- Stanley Burris and H. P. Sankappanavar, *A Course in Universal Algebra*. Springer, Graduate Texts in Mathematics 78 (1981). [Authors' online edition][burris]
- William J. DeMeo, *Congruence Lattices of Finite Algebras*. PhD dissertation, University of Hawai‘i at Mānoa, 2012. arXiv:1204.4305. [Dissertation][demeo]
- Christian Delhommé, Masahiro Miyakawa, Maurice Pouzet, Ivo G. Rosenberg and Hisayuki Tatsumi, "Semirigid systems of three equivalence relations." *Journal of Multiple-Valued Logic and Soft Computing* 28 (2017), 511–535. [Author preprint, arXiv:1505.02955][affine] · [Publisher record][affine-record]
- Ralph Freese, *Notes on Concrete Representations*. Lecture notes, 6 July 2009. [Author PDF][freese]
- Pierre Gillibert, "Categories of partial algebras for critical points between varieties of algebras." *Algebra Universalis* 71 (2014), 299–357. DOI 10.1007/s00012-014-0279-y. [Author PDF][gillibert]
- George Grätzer and E. Tamás Schmidt, "Characterizations of congruence lattices of abstract algebras." *Acta Scientiarum Mathematicarum (Szeged)* 24 (1963), 34–59. [Introduction][gs] · [Schmidt's bibliography][gs-bib]
- George Grätzer, *Universal Algebra*. D. Van Nostrand, 1968. Theorem 10.4 checked through Gillibert. [Edition record][gratzer-book]
- Danica Jakubíková-Studenovská, Reinhard Pöschel and Sándor Radeleczki, "The lattice of congruence lattices of algebras on a finite set." *Algebra Universalis* 79 (2018), article 4. DOI 10.1007/s00012-018-0486-z. [Publisher record][fixed-record]
- Toby Kenney, *Graphical Algebras – A New Approach to Congruence Lattices*. SSAOS, Stará Lesná, 9 September 2009. [Slides][kenney-slides]
- Toby Kenney, "Graphical algebras – a new approach to congruence lattices." *Algebra Universalis* 64 (2010), 313–338. DOI 10.1007/s00012-011-0105-8. Full text unavailable. [Publisher abstract][kenney]
- A. I. Mal'cev, "On the general theory of algebraic systems." *Matematicheskii Sbornik (N.S.)* 35(77), no. 1 (1954), 3–20. [Journal record and scan][malcev]
- OpenAI, *Finite congruence lattices: characterization and undecidability*. Preprint, 24 September 2026. [Pinned OpenReferee version][preprint]
- Péter Pál Pálfy and Pavel Pudlák, "Congruence lattices of finite algebras and intervals in subgroup lattices of finite groups." *Algebra Universalis* 11 (1980), 22–27. DOI 10.1007/BF02483080. [Paper][pp] · [Publisher record][pp-record]
- Pavel Pudlák, "A new proof of the congruence lattice representation theorem." *Algebra Universalis* 6 (1976), 269–275. DOI 10.1007/BF02485835. [Author PDF][pudlak] · [Publisher record][pudlak-record]
- Pavel Pudlák and Jiří Tůma, "Yeast graphs and fermentation of algebraic lattices." In *Lattice Theory* (Szeged, 1974), Colloq. Math. Soc. János Bolyai 14, North-Holland, 1976, 301–341. [Author PDF][yeast]
- Pavel Pudlák and Jiří Tůma, "Every finite lattice can be embedded in a finite partition lattice." *Algebra Universalis* 10 (1980), 74–95. DOI 10.1007/BF02482893. [Paper][pt] · [Publisher record][pt-record]
- John W. Snow, "A constructive approach to the finite congruence lattice representation problem." *Algebra Universalis* 43 (2000), 279–293. DOI 10.1007/s000120050159. [Author PDF][snow]
- Jiří Tůma, "Intervals in subgroup lattices of infinite groups." *Journal of Algebra* 125 (1989), 367–399. DOI 10.1016/0021-8693(89)90171-3. Checked through the indexed publisher abstract. [Publisher record][tuma]
- Heinrich Werner, "Which partition lattices are congruence lattices?" In *Lattice Theory* (Szeged, 1974), Colloq. Math. Soc. János Bolyai 14, North-Holland, 1976, 433–453. Full text unavailable. [Publication details in Snow, reference 9][snow-bib]

Please report errors by email or through the results repository. [Email Louis P. Slothouber][email] · [GitHub results (requires repository access)][results]

[release]: https://openai.com/index/sharing-ai-progress-in-mathematics/
[preprint]: https://openreferee.org/api/versions/4cadf1b5e243446b9deefb83a73b1b73/pdf
[atlas]: https://wcook04.github.io/plectis-atlas/statements/FiniteCongruenceGraph.html
[root]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L291-L298
[congruence]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/Congruence.lean
[toolchain]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/lean-toolchain
[manifest]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/lake-manifest.json#L3-L10
[mathvet]: https://raw.githubusercontent.com/mathvet/mathvet/14c7f918cd336d0da03a02aae5a0eed4a429d4db/reviews/openai-math/challenge-status.csv
[toledo]: https://raw.githubusercontent.com/carlostoledo1891/cert-machine/9814e4c06281e34a113ce853d7d99ccce160b750/certs/openai-math-kernel.json
[mcburnett]: https://raw.githubusercontent.com/nealmcb/openai-math-lean-tooling/824beb05b35eb09eeb8c8571be7dbb61975c2e46/results/cmp-all/configs.csv
[gs]: https://acta.bibl.u-szeged.hu/13983/1/math_024_fasc_001_002_034-037.pdf
[pp]: https://math.hawaii.edu/~ralph/Classes/619/PalfyPudlak.pdf
[tuma]: https://www.sciencedirect.com/science/article/pii/0021869389901713
[pt]: https://math.hawaii.edu/~ralph/Classes/619/PudlakTuma.pdf
[scope]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/206.md
[malcev]: https://www.mathnet.ru/eng/sm5264
[affine]: https://arxiv.org/pdf/1505.02955#page=14
[gillibert]: https://www.gillibert.fr/pierre/paper/Vcat.pdf#page=13
[pudlak]: https://users.math.cas.cz/~pudlak/a-new-proof.pdf
[yeast]: https://users.math.cas.cz/~pudlak/yeastgraphs.pdf
[fixed]: https://arxiv.org/pdf/1612.07648#page=2
[freese]: https://math.hawaii.edu/~ralph/Classes/619/concreteRep.pdf#page=1
[werner]: https://www.mathematik.tu-darmstadt.de/research/preprint_series/1972_1975/1972_1975.de.jsp
[snow]: https://jwsnow.github.io/research/cong.pdf#page=2
[burris]: https://www.math.uwaterloo.ca/~snburris/htdocs/ualg.html
[gratzer]: https://www.gillibert.fr/pierre/paper/Vcat.pdf#page=12
[gratzer-book]: https://books.google.com/books/about/Universal_algebra.html?id=DjqkAAAAIAAJ
[gillibert-distance]: https://www.gillibert.fr/pierre/paper/Vcat.pdf#page=11
[fixed-record]: https://link.springer.com/article/10.1007/s00012-018-0486-z
[kenney-slides]: https://im.saske.sk/ssaos2009/talks/wednesday/Kenney.pdf#page=53
[gs-bib]: https://math.bme.hu/~schmidt/publist.htm
[pp-record]: https://doi.org/10.1007/BF02483080
[pudlak-record]: https://doi.org/10.1007/BF02485835
[affine-record]: https://www.oldcitypublishing.com/journals/mvlsc-home/mvlsc-issue-contents/mvlsc-volume-28-number-4-5-2017/mvlsc-28-4-5-p-511-535/
[pt-record]: https://doi.org/10.1007/BF02482893
[kenney]: https://link.springer.com/article/10.1007/s00012-011-0105-8
[snow-bib]: https://jwsnow.github.io/research/cong.pdf#page=15
[demeo]: https://arxiv.org/pdf/1204.4305
[c-model]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/Congruence.lean#L18-L37
[g-witness]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L21-L51
[g-color]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L58-L66
[c-principal]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/Congruence.lean#L81-L99
[g-translation]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L137-L143
[c-translation]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/Congruence.lean#L138-L152
[g-path]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L104-L130
[g-bound]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L147-L170
[c-updates]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/Congruence.lean#L111-L163
[g-forward]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L172-L179
[g-clauses]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L68-L100
[c-clauses]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/Congruence.lean#L65-L105
[g-cuts]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L188-L239
[g-backward]: https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/OAI/Algebra/Universal/GraphCriterion.lean#L243-L285
[email]: mailto:lpslot@me.com
[results]: ../../../README.md
