# Erdős problem 1: sets with distinct subset sums whose largest element is below ε·2^n

> **Exposition only.** The FrontierMath Erdős project credits OpenAI’s GPT-6 Astra with the disproof in Lean. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Version 2, 28 November 2026.

> **About this document.** An automated process generated this exposition from a Lean proof, and AI models reviewed and revised it. No human has checked the text. Louis P. Slothouber initiated this exposition and releases it as an example of automatic exposition. The formal proof is pinned at commit 4b1b079a [Repository]. Section 13 points to other accounts of the disproof.

## Abstract

For a finite set of positive integers whose subsets all have different sums, Erdős asked whether the largest element must be at least a fixed positive constant times $2^n$, where $n$ is the size of the set. GPT-6 Astra found a disproof in the FrontierMath Erdős project [AB26]. For every $\varepsilon>0$ and every sufficiently large $n$, there is such a set with largest element at most $\varepsilon\,2^n$.

For an integer $m\ge1$, take $r+1$ positive integer weights with no nonzero integer relation whose coefficients have absolute value below $Q=2^m$. Multiplying each weight by $2^j$ for $0\le j<m$ gives a set of $(r+1)m$ elements with distinct subset sums. The transfer starts with a full-rank lattice with a rational basis in $\mathbb R^r$ that meets the open cube section $K_r=\{u:\ |u_i|<1\text{ for all }i,\ |\sum_i u_i|<1\}$ only at zero. After lifting, scaling and an integral change of column basis, a fixed matrix perturbation of that basis generates all relations of the weights. As $m$ grows with the lattice fixed, each weight is asymptotic to $Q^r$ times the lattice determinant.

Composing matrices built from odd cycles yields arbitrarily small determinants as the rank grows. This also shows that the optimal constant $c_n$ in Siegel's lemma for the maximum norm is unbounded.

## 1. Introduction

### The problem

A finite set $A$ of positive integers is *sum-distinct* if different subsets of $A$ have different sums. The empty subset counts, with sum $0$.
A sum-distinct set with $n$ elements therefore has $2^n$ different subset sums.
The powers of two $1,2,4,\ldots,2^{n-1}$ form such a set, and its largest element is $2^{n-1}$.

For $n\ge1$, let $f(n)$ be the least possible largest element of a sum-distinct set of $n$ positive integers. The powers of two give $f(n)\le2^{n-1}$.
Erdős asked whether a positive constant times $2^n$ is also a lower bound, that is, whether $f(n)\ge C\,2^n$ for some $C>0$ and all $n$.
The benchmark paper dates the problem to 1931 and reports that Erdős called it perhaps his first serious problem [AB26, Appendix B.1]. Guy's 1982 survey reports that Erdős offered $500 for a solution [Guy82, p. 153].

### Bounds for the largest element

All bounds below are for the largest element $V$ of a sum-distinct set of $n\ge1$ positive integers.

The $2^n$ subset sums are distinct integers between $0$ and $nV$, so $2^n\le nV+1$ and $V\ge(2^n-1)/n$. Erdős gives a counting argument of this kind in [Erdős56, problem 6, p. 136].
In the same place he records a second-moment argument, joint with Moser, that improves the bound to the order $2^n/\sqrt n$ [Erdős56, problem 6, pp. 136–137]. Dubroff, Fox and Xu report the Erdős–Moser bound as $\tfrac14\,2^n/\sqrt n$ [DFX21].
Guy, Elkies, Bae and Aliev then improved the constant [DFX21, introduction; Bae96]. Elkies's improvement is [Elkies86]. Aliev used the maximum-norm form of Siegel's lemma to obtain $V\ge\sigma_n\,2^{n-1}$ for $n\ge2$, with $\sigma_n$ defined below [Aliev08, Corollary 1].
Dubroff, Fox and Xu prove a lower bound asymptotic to $\sqrt{2/\pi}\;2^n/\sqrt n$ [DFX21, Theorem 1]. They give two proofs. The first proof uses the Berry–Esseen normal approximation and an inequality of Moser. The second uses Harper's vertex-isoperimetric inequality on the cube and gives the exact bound $f(n)\ge\binom{n}{\lfloor n/2\rfloor}$. They credit the asymptotic bound with the constant $\sqrt{2/\pi}$ to earlier unpublished work of Elkies and Gleason.
Steinerberger obtains the same constant by Fourier analysis, for sets whose subset sums are $1$-separated [Steinerberger23, Corollary 2 and §2.2].

Conway and Guy devised a family of sets that beats the powers of two. Guy's survey describes the construction and lists their 1968 and 1969 announcements [Guy82, references 4 and 5].
Bohman proved that every set in the Conway–Guy family is sum-distinct [Bohman96, Theorem 1] and reports that its ratio $V/2^n$ tends to about $0.23513$ [Bohman96, p. 3628].
Lunnon checked numerically the finite sets derived from prefixes of the Conway–Guy sequence, searched for small optimal sets, and verified through index 67 that the recurrences he tabulates have no nontrivial signed relation of signature zero [Lunnon88, §§4–5 and 7].
Maltby showed how to pass from any sum-distinct set to a larger one with a smaller ratio [Maltby97].
Bohman later constructed sets with $V\le0.22002\cdot2^n$ for all large $n$ [Bohman98, abstract and §4, (10)].

Plasma AI's third-party transcription records a claim submitted by Boris Alexeev and credited to GPT-6 Astra. A separate dyadic-graph construction gives $N<2^{n+1}/\log_2 n$ for every $n\ge2$, and a companion result gives $N=O(2^n/n^{1/3})$ for all sufficiently large $n$. Plasma AI reports checking both statements in Lean against their Comparator challenges. It records no published outside review or journal refereeing of the two write-ups [Record, Alexeev claim].

Carlos Toledo reports two explicit sets below Bohman's constant. One has 1,701 elements and $\max A/2^{|A|}\approx0.217967$. The other has 121,500 elements and ratio about $0.136855$. Toledo's public listing reports exact-arithmetic checks of the finite certificates, and Notik also reports the 1,701-element example [Toledo listing; Notik26, introduction]. The draft is reported to give an upper bound for $f(n)/2^n$ of the form $n^{-(c-o(1))/\ln\ln n}$ for a positive constant $c$. The listing gives no Lean verification or journal refereeing for the rate [Toledo; Toledo listing]. These quantitative results go beyond the qualitative disproof explained here.

### Siegel's lemma for the maximum norm

For $n\ge2$, let $c_n$ be the least constant such that, for every nonzero $a\in\mathbb Z^n$, there is a nonzero $x\in\mathbb Z^n$ with $a\cdot x=0$ and
$$
\|x\|_\infty^{n-1}\le c_n\|a\|_\infty .
$$
Schinzel's $\gamma(n-1,\infty)$ is this constant. The first values are $c_2=1$, $c_3=4/3$ and $c_4=27/19$. Schinzel records $1\le c_n\le\sqrt n$ [Schinzel02, Corollaries 4–6]. The upper bound follows from Bombieri and Vaaler's theorem [BV83, Theorem 1]. Aliev's estimate is $c_n\le1/\sigma_n$ [Aliev08, introduction and §2], with
$$
\sigma_n=\frac{2}{\pi}\int_0^\infty\left(\frac{\sin t}{t}\right)^n\,dt,
\qquad \frac{1}{\sigma_n}\sim\sqrt{\frac{\pi n}{6}}\quad(n\to\infty).
$$

Aliev credits Schinzel with the link to sum-distinct sets [Aliev08, introduction after Remark 1]. If $a$ lists the elements of such a set, a nonzero relation in $\{-1,0,1\}^n$ would give two different subsets with equal sums. Thus the shortest nonzero integer relation has supremum norm at least two. Siegel's inequality then gives $f(n)\ge2^{n-1}/c_n$. In particular, a uniform bound on $c_n$ would imply Erdős's proposed lower bound. Section 2 shows directly how the construction forces $c_n$ to be unbounded.

### The result

As in the Lean statement, the natural numbers $\mathbb N$ include zero. The positive reals are $\mathbb R_{>0}$, and $|A|$ is the number of elements of $A$. The definition of a sum-distinct set applies to any finite $A\subset\mathbb N$.

**Theorem 1.**
$$
\neg\left[\exists C\in\mathbb R_{>0}\ \forall N\in\mathbb N\ \forall A\subset\mathbb N\text{ finite},\quad
\bigl(A\subseteq\{1,\ldots,N\},\ A\text{ sum-distinct},\ N\ne0\bigr)
\Longrightarrow C\,2^{|A|}<N\right].
$$

Equivalently, for every positive $C$ there are a positive integer $N$ and a sum-distinct $A\subseteq\{1,\ldots,N\}$ with $N\le C\,2^{|A|}$.
Lean proves the displayed form. A uniform weak lower bound with constant $C>0$ would give the strict form with constant $C/2$ for $N>0$. At $N=0$ the empty set would require $C<0$.

For a real number $C$, write $\mathcal U(C)$ for the statement inside Theorem 1 with that constant fixed:

$$
\mathcal U(C):\qquad \forall N\in\mathbb N\ \forall A\subset\mathbb N\text{ finite},\quad
\bigl(A\subseteq\{1,\ldots,N\},\ A\text{ sum-distinct},\ N\ne0\bigr)\Longrightarrow C\,2^{|A|}<N .
$$

Theorem 1 says that $\mathcal U(C)$ fails for every $C>0$.

**Corollary 2 †.** For every $\varepsilon>0$ and every $s\in\mathbb N$ there is a sum-distinct set $A$ of positive integers with $|A|>s$ and $\max A\le\varepsilon\,2^{|A|}$.

*Proof.* Apply Theorem 1 in its equivalent form with $C=\min(\varepsilon,2^{-s-1})$. It gives $N\ge1$ and a sum-distinct $A\subseteq\{1,\ldots,N\}$ with $N\le C\,2^{|A|}$. If $|A|\le s$ then $N\le2^{-s-1}2^{s}=1/2$, which contradicts $N\ge1$. So $|A|>s$, the set $A$ is nonempty, and $\max A\le N\le\varepsilon\,2^{|A|}$. ∎

The parity extension in Section 10 gives $f(n+1)\le2f(n)$, so $f(n)/2^n$ is nonincreasing. Corollary 2 is therefore equivalent to $f(n)=o(2^n)$.

### Conventions

Lean checks Theorem 1 and the formal counterparts of the numbered statements in Sections 3 to 7, subject to the differences in Appendix B. The appendix identifies the relevant declarations or proof steps. The proofs in this exposition can be read independently.

A dagger † marks mathematical material that has no counterpart in the Lean file: Corollaries 2 and 15, the examples, the remarks so marked, and the whole of Sections 8, 9 and 10. Each such claim comes with its proof or with a witness that the reader can check. Statements about the literature are not marked.

All vector norms are supremum norms, written $\|\cdot\|_\infty$, and a vector is *short* if its norm is strictly less than one. Matrices act on column vectors. Indices start at zero, and $[d]=\{0,\ldots,d-1\}$. The sum of the coordinates of a vector $v$ is $\sigma(v)$. Appendix A lists the notation.

The statements are given in the generality of the Lean file, which allows rank $r=0$ and block length $m=0$. The proofs in the text are written for the cases the theorem uses, and Appendix A records the conventions for the empty cases.

## 2. Overview of the argument

### The target

Fix an integer block length $m\ge1$ and set $Q=2^m$. Let $a_0,\ldots,a_r$ be positive integers. Call $a$ *relation-free below $Q$* if the only $c\in\mathbb Z^{r+1}$ with all $|c_i|<Q$ and $\sum_i a_ic_i=0$ is $c=0$.

If $a$ has this property, the map $p\mapsto\sum_i a_ip_i$ is injective on $\{0,\ldots,Q-1\}^{r+1}$, because differences of points in the box have entries of absolute value less than $Q$. The points $2^je_i$ for $0\le i\le r$ and $0\le j<m$ are all distinct, so their images are distinct elements of
$$
A=\{a_i2^j:\ 0\le i\le r,\ 0\le j<m\}.
$$
Each subset of $A$ corresponds to a point in the box, with the $j$th digit of $p_i$ recording whether the subset contains $a_i2^j$. Injectivity on the box gives distinct subset sums. The set has $(r+1)m$ elements and largest element $2^{m-1}\max_i a_i$, so
$$
\frac{\max A}{2^{|A|}}=\frac{\max_i a_i}{2\,Q^r}.
$$
To make the ratio small, seek weights of size about $\delta Q^r$ with $\delta$ small. Section 3 proves the binary block construction.

### From a lattice to weights

The integer relations of $a$ form a lattice of rank $r$ in the hyperplane orthogonal to $a$. If the $a_i$ are nearly equal, that hyperplane is nearly the zero-sum hyperplane $\{x\in\mathbb R^{r+1}:\sigma(x)=0\}$. The condition that $a$ is relation-free below $Q$ says that the lattice of relations meets the open cube $(-Q,Q)^{r+1}$ only at the origin.

This suggests starting with lattices in the zero-sum hyperplane that avoid the open cube $(-1,1)^{r+1}$, and then realize $Q$ times such a lattice as a lattice of relations.
Use the first $r$ coordinates as coordinates on the hyperplane. A point $u\in\mathbb R^r$ stands for $(u,-\sigma(u))$, which lies in the open cube $(-1,1)^{r+1}$ exactly when $u$ lies in
$$
K_r=\{u\in\mathbb R^r:\ \|u\|_\infty<1,\ |\sigma(u)|<1\}.
$$
A rational $r\times r$ matrix $B$ is called *admissible* if $Bz\in K_r$ implies $z=0$ for every $z\in\mathbb Z^r$. For nonsingular $B$ this says that the lattice $B\mathbb Z^r$ meets $K_r$ only at the origin.

The transfer (Proposition 14) starts from a nonsingular admissible $B$ and produces, for every $m$, a vector $a^{(m)}\in\mathbb Z^{r+1}$ that is relation-free below $Q=2^m$ and satisfies $a^{(m)}_i/Q^r\to|\det B|$ for every $i$.
Its proof builds integer matrices $M(t)$ whose columns span all integer relations of an explicit weight vector $a(t)$ and which have the form
$$
M(t)=Dt\,L(BW)-E .
$$
Here $L(Y)$ is the matrix of the lift $z\mapsto(Yz,-\sigma(Yz))$, $D$ is a positive integer for which $DB$ has integer entries, $W$ is an integer matrix of determinant $\pm1$, and $E$ is independent of $t$. Lemma 10 bounds the error by $\|Ez\|_\infty\le K\|L(BW)z\|_\infty$. Choose the least multiple of $D$ at or above $Q+K$. Then $Q+K\le Dt<Q+K+D$, every nonzero relation has norm at least $Q$, and $Dt/Q\to1$. The weights are positive for all sufficiently large $m$.

With the ratio above, a nonsingular admissible $B$ of rank $r$ therefore gives sum-distinct sets of $(r+1)m$ elements whose ratio tends to $|\det B|/2$ as $m\to\infty$ (Corollary 15).
The theorem follows once there are admissible matrices of arbitrarily small determinant.

### Admissible matrices of small determinant

The matrix construction uses the coordinate sum to reduce the dimension by one. Suppose a square rational matrix $H$ has positive determinant and sends every nonzero integer input outside the open unit cube. Suppose also that $\sigma(Hx)=h x_\alpha$ for some $h>0$ and a distinguished input coordinate $\alpha$, called the *anchor*.

Put the anchor last and add all the other rows to the last row. The last row becomes zero except for its entry $h$ in the last column. Thus $\det H=h\det B$, where $B$ is what remains after deleting the anchor row and column. When the anchor input is zero, the deleted output is minus the sum of the others. The gap for $H$ therefore gives admissibility of $B$, and the two determinant formulas give
$$
|\det B|=\frac{\det H}{h},
\qquad
\lim_{m\to\infty}\frac{\max A_m}{2^{|A_m|}}=\frac{\det H}{2h}.
$$
Since $H\mathbb Z^{r+1}$ avoids the open cube in full dimension, $\det H\ge1$ by the volume argument in Section 4. The design problem is to increase the height $h$ while keeping $\det H$ close to one.

An *anchored cube gadget* also satisfies a strip condition. If the input is integral away from the anchor and the output is short, then the anchor input has absolute value less than one, even when it is rational. To compose two gadgets, apply the parent to a column of anchors and then apply a copy of the child to each row (Section 6). Short final rows force all intermediate anchor entries to have absolute value less than one, by the child strip condition. This gives a short parent output. The heights multiply, and the determinant is the parent's determinant times one factor of the child's determinant for each row.

The seed uses a cycle of odd length $b\ge3$. Each output adds half the preceding input to the current one, after an integer coordinate change that concentrates the input sum at the anchor. Each column of the cycle matrix contributes $1+1/2$ to its output sum, while only a full circuit contributes to the determinant beyond the diagonal term. Thus the height is $3/2$ at determinant cost $1+2^{-b}$ (Proposition 20).

At depth $k\ge1$ there are $1+b+\cdots+b^{k-1}$ copies of the seed and the height is $(3/2)^k$ (Proposition 23). Choose $k$ large to make $(2/3)^k$ small. For this fixed $k$ choose odd $b$ large enough to make the determinant smaller than two, using $b^k2^{-b}\to0$. The resulting rank is $r=b^k-1$ and
$$
|\det B|=\rho_{b,k}
=\frac{(1+2^{-b})^{1+b+\cdots+b^{k-1}}}{(3/2)^k}<2\,(2/3)^k
$$
for those choices (Proposition 24).

### The order of the choices

Given $\varepsilon$, choose $k$, then odd $b$, so that $\rho_{b,k}<2\varepsilon$. Form $B$, fix the transfer data, and finally choose $m$. The rank stays fixed as $m$ grows. Corollary 15 and the construction in Section 6 give the direct proof in Section 7. Section 5 records the inequalities used by the formal proof by contradiction.

### Critical determinants and the constant $c_n$

For an open body $\mathcal B\subseteq\mathbb R^r$ containing the origin, its critical determinant $\Delta(\mathcal B)$ is the infimum of the determinants of full-rank lattices that meet $\mathcal B$ only at zero. The determinant uses the $r$ coordinates of the body. For $r\ge2$, Schinzel expresses $c_{r+1}$ as the supremum of reciprocals of critical determinants of generalized hexagons. Choosing all parameters equal to one gives the closure of $K_r$, where the admissibility test still excludes nonzero points in the interior. The proof of his Corollary 4 computes $\Delta(K_2)=3/4$, whose reciprocal is the stated value $c_3=4/3$ [Schinzel02, Theorem 2 and Corollaries 3–4; ChSc91]. The proof of Corollary 5 also gives $\Delta(K_3)=19/27$.

† For every $k\ge1$ and odd $b\ge3$, Section 6 gives a rational admissible basis with determinant $\rho_{b,k}$. Consequently
$$
\Delta(K_{b^k-1})\le\rho_{b,k},
\qquad
c_{b^k}\ge\frac{1}{\rho_{b,k}} .
$$
The first inequality follows from the definition of critical determinant, and the second from Schinzel's formula. The second also follows from Proposition 14 alone. The shortest nonzero integer relation of $a^{(m)}$ has norm at least $2^m$, so $c_{r+1}\ge (2^m)^r/\|a^{(m)}\|_\infty$. The right-hand side tends to $1/|\det B|$. At $(b,k)=(9,3)$ this gives $c_{729}\ge (3/2)^3(512/513)^{91}>2.82$. Proposition 24 implies that $\inf_{r\ge1}\Delta(K_r)=0$ and that $c_n$ is unbounded. At a fixed rank $r\ge1$, $K_r$ contains the open cube $(-1/r,1/r)^r$. The packing argument of Section 4 gives $\Delta(K_r)\ge r^{-r}$, so the rank must grow for the determinant to tend to zero.

### Connections with earlier work

Bohman reduces a collision between subset sums to a relation with coefficients in $\{-1,0,1\}$ by cancelling the common elements of the two subsets [Bohman96, pp. 3628–3629, Lemma 1]. For $Q>1$, a vector relation-free below $Q$ is $(Q-1)$-dissociated in the sense of Tao and Vu [TV09, Definition 2.2]. Binary expansion is the additive system with constant radix two in the terminology of de Bruijn and Nathanson [dB56; Nathanson14, §1, Example 2].

In Schinzel's proof, the maximal minors are coprime along an arithmetic progression of scales, so the perturbed basis spans the full integer relation lattice. At a dyadic target one can round up along that progression after adding a fixed buffer. The spacing is fixed, so the overshoot is bounded [Schinzel02, proof of Theorem 2, (14)–(22); AG06, Theorem 1.1 and §4]. Proposition 14 gives a fixed-coordinate construction using Smith normal form and a chain of linked columns. It gives the relation cutoff at every dyadic scale and positive weights with a common leading term for all sufficiently large $m$.

For a diagonal target, the linked columns $q_je_j-e_{j+1}$ of Proposition 9 agree with those of Sloane, Vaishampayan and Costa up to transposition and sign. Their row-equivalent basis displays an identity tail [SVC10, Theorem 1, (9)–(10); SVC11, Theorem 2 and §3.1]. Their error estimate and that of Campello and Strapasson concern normalized Gram matrices [SVC10, (11); CaSt13, §4]. Lemma 10 gives a relative error bound in the supremum norm.

## 3. From relation-free weights to sum-distinct sets

**Definition 3.** Let $a\in\mathbb Z^d$ and $Q\in\mathbb N$. The vector $a$ is *relation-free below $Q$* if for every $c\in\mathbb Z^d$, the conditions $\|c\|_\infty<Q$ and $a\cdot c=0$ imply $c=0$. Here $a\cdot c=\sum_ia_ic_i$.

In this section $[d]$ indexes the weights and $[m]$ the binary places.

**Lemma 4 (signed binary relations).**
$$
\begin{gathered}
\forall d,m\in\mathbb N\ \forall a\in\mathbb N^d
\ \forall\beta\in\mathbb Z^{[d]\times[m]},\\
\left(a\text{ is relation-free below }2^m,\quad
|\beta_{i,j}|\le1\text{ for all }(i,j),\quad
\sum_{i,j}a_i2^j\beta_{i,j}=0\right)
\Longrightarrow \beta=0.
\end{gathered}
$$

*Proof.* Group the digits by weight and put $c_i=\sum_{j=0}^{m-1}2^j\beta_{i,j}$. Then $|c_i|\le\sum_{j<m}2^j=2^m-1<2^m$ and $\sum_ia_ic_i=0$, so $c=0$ because $a$ is relation-free below $2^m$.
It remains to see that a signed binary expansion of zero is trivial. Fix $i$ and suppose some digit $\beta_{i,j}$ is nonzero. Let $j$ be the largest such place. That digit contributes $2^j$ in absolute value, and the lower places contribute at most $\sum_{p<j}2^p=2^j-1$ together, so $c_i\ne0$. This contradicts $c=0$, and hence $\beta=0$. ∎

**Lemma 5 (distinct indexed sums).**
$$
\begin{gathered}
\forall d,m\in\mathbb N\ \forall a\in\mathbb N^d,\quad
a\text{ is relation-free below }2^m\\
\Longrightarrow
\left(S\longmapsto\sum_{(i,j)\in S}a_i2^j\right)
\text{ is injective on the subsets of }[d]\times[m].
\end{gathered}
$$

*Proof.* Let $S$ and $S'$ be subsets with equal sums, and let $\beta$ be the difference of their indicator functions. Its entries lie in $\{-1,0,1\}$ and $\sum_{i,j}a_i2^j\beta_{i,j}=0$. Lemma 4 gives $\beta=0$, so $S=S'$. ∎

Lemma 5 does not need the weights to be positive. Positivity enters in Proposition 6, where the set has to lie in an interval $\{1,\ldots,N\}$.

Lemma 5 is the box argument of Section 2 in another form. A subset $S$ corresponds to the point $n\in\{0,\ldots,2^m-1\}^d$ with $n_i=\sum_{j:(i,j)\in S}2^j$, its sum is $a\cdot n$, and two points of the box differ by a vector of norm below $2^m$.

**Proposition 6 (binary block sets).**
$$
\begin{gathered}
\forall d,m,V\in\mathbb N\ \forall a\in\mathbb N^d,\quad
d>0,\ m>0,\ 0<a_i\le V\ \forall i,\ a\text{ is relation-free below }2^m\\
\Longrightarrow
\exists A\subseteq\{1,\ldots,2^{m-1}V\},\quad
|A|=dm,\quad A\text{ is sum-distinct}.
\end{gathered}
$$

*Proof.* By Lemma 5 applied to one-element subsets, the $dm$ numbers $a_i2^j$ are different. Let $A$ be the set of these numbers, so $|A|=dm$. Every subset of $A$ comes from exactly one subset of $[d]\times[m]$ with the same sum, and Lemma 5 shows that $A$ is sum-distinct. Each element satisfies $1\le a_i2^j\le2^{m-1}V$, because $a_i\ge1$ and $j\le m-1$. ∎

† The largest element of $A$ is exactly $2^{m-1}\max_ia_i$.

**Proposition 7 (what a uniform bound gives for one block set).** Recall the statement $\mathcal U(C)$ of Section 1.
$$
\begin{gathered}
\forall C\in\mathbb R\ \forall r,m,V\in\mathbb N\
\forall a\in\mathbb N^{r+1},\\
\left(\mathcal U(C),\ m>0,\ 0<a_i\le V\ \forall i,\
a\text{ is relation-free below }2^m\right)
\Longrightarrow C(2^m)^r<V.
\end{gathered}
$$

*Proof.* Put $Q=2^m$. Proposition 6 with $d=r+1$ gives a sum-distinct set $A\subseteq\{1,\ldots,N\}$ with $N=2^{m-1}V=(Q/2)V$ and $|A|=(r+1)m$, so that $2^{|A|}=Q^{r+1}$. The endpoint $N$ is not zero because $V\ge a_0\ge1$. Now $\mathcal U(C)$ gives $C\,Q^{r+1}<(Q/2)V\le QV$, and division by $Q$ gives $C\,Q^r<V$. ∎

† The proof discards a factor of two. Keeping it gives $2C\,Q^r<V$.

## 4. From an admissible matrix to relation-free weights

### The lift and admissibility

**Definition 8.** Let $B$ be a square matrix of size $r$ with rational or real entries. Its *lift* $L(B)$ is the $(r+1)\times r$ matrix with
$$
L(B)z=(Bz,\,-\sigma(Bz)) .
$$
A rational $B$ is *admissible* if for every $z\in\mathbb Z^r$, $\|L(B)z\|_\infty<1$ implies $z=0$.

The lifted vector is short when every coordinate of $Bz$ and their sum all have absolute value less than one. So $B$ is admissible exactly when $Bz\in K_r$ forces $z=0$ for integer $z$, in the notation of Section 2.

† The lattice $B\mathbb Z^r$ may contain nonzero points of the open cube $(-1,1)^r$. For
$$
B_3=\begin{pmatrix}1/2&-1/2\\1/2&1\end{pmatrix}
$$
the first column $(1/2,1/2)$ lies in the open square, but its coordinate sum is $1$, so its lift $(1/2,1/2,-1)$ is on the boundary of the three-dimensional cube and not inside. The deleted coordinate is still tested, as $-\sigma(Bz)$. Section 8 shows that $B_3$ is admissible.
In the coordinates of $K_r$, the lattice determinant is $|\det B|$. A lattice of rank $n$ in $\mathbb R^n$ that meets $(-1,1)^n$ only at the origin has determinant at least one, because the translates of the cube $(-\tfrac12,\tfrac12)^n$ by its points are disjoint. This is the packing argument for Minkowski's first theorem [AH23, proof of Theorem 1.2]. That argument does not apply to $B\mathbb Z^r$, which is tested against the smaller body $K_r$, and $|\det B|$ can be less than one. Measured with the Euclidean metric of the zero-sum hyperplane, the covolume of $L(B)\mathbb Z^r$ is $\sqrt{r+1}\,|\det B|$, since $L(\mathrm{Id})^{\mathsf T}L(\mathrm{Id})=\mathrm{Id}+\mathbf 1\mathbf 1^{\mathsf T}$ has determinant $r+1$. This text never uses that normalization.

### The plan of the transfer

Fix a nonsingular admissible rational $B$ of size $r$. For each integer scale $t$ the proof constructs a weight vector $a(t)\in\mathbb Z^{r+1}$ and an integer matrix $M(t)$ of size $(r+1)\times r$ with three properties.

1. Every integer relation of $a(t)$ is $M(t)z$ for some $z\in\mathbb Z^r$.
2. $M(t)=Dt\,L(Y)-E$, where $D$ is a positive integer, $Y=BW$ for an integer matrix $W$ of determinant $\pm1$, and $E$ does not depend on $t$.
3. Each $a_i(t)$ is a polynomial in $t$ with leading term $t^r\,D^r|\det B|$.

Let $K$ be the constant of Lemma 10, so $\|Ez\|_\infty\le K\|L(Y)z\|_\infty$. For $Q=2^m$, choose $t=t_m$ with $Q+K\le Dt_m<Q+K+D$ (Lemma 12). A nonzero relation is $c=M(t_m)z$ with $z\ne0$. Since $Y$ is admissible and $Dt_m-K\ge Q>0$,
$$
\|c\|_\infty\ge (Dt_m-K)\|L(Y)z\|_\infty\ge Dt_m-K\ge Q .
$$
At the exact scale $Dt=Q$ this estimate leaves room for a short relation. The three-cycle in Section 8 has one of norm $Q-1$, giving an actual collision of binary subset sums at $Q=16$. At $Q=2$ the short relation $(1,0,-1)$ identifies two copies of the weight $3$; the resulting set $\{3,4\}$ has the four distinct subset sums $0,3,4,7$. The rounded scale preserves the leading term since $Dt_m/Q\to1$, and therefore $a_i(t_m)/Q^r\to|\det B|$.

The columns must generate the full integer kernel. For the weights $(1,1)$, the multiples of $(t,-t)$ span the correct line but miss the relation $(1,-1)$ for integer $t>1$. Proposition 9 obtains the full kernel from the triangular tail of the linked columns.

The chain is built in the coordinates in which Smith normal form makes $DB$ diagonal. Since an output change of basis can move the cube, the proof returns to the original output coordinates by an integer shear before taking norms. The input change of basis $W$ maps $\mathbb Z^r$ onto itself.

### The chain and its kernel

For $r\in\mathbb N$ and $q\in\mathbb Z^r$, let $\Lambda_r$ be the $(r+1)\times r$ matrix with columns $e_{j+1}$, $0\le j<r$. Let $\mathcal C(q)$ be the $(r+1)\times r$ matrix with columns $q_je_j-e_{j+1}$, and set $w_0=1$, $w_{j+1}=q_jw_j$. For $r=2$,
$$
\mathcal C(q)=\begin{pmatrix}q_0&0\\-1&q_1\\0&-1\end{pmatrix},\qquad w=(1,\ q_0,\ q_0q_1).
$$
Write $w\cdot c=\sum_{i=0}^rw_ic_i$. The entries $-1$ are the *links*. As Section 2 says, these columns are those of the lifting construction [SVC10, (9)] for a diagonal target, up to a transposition and a sign.

**Proposition 9 (the chain spans the full integer kernel).**
$$
\begin{gathered}
\forall r\in\mathbb N\ \forall q\in\mathbb Z^r,\qquad
\det\bigl(\mathcal C(q)\text{ with row }0\text{ deleted}\bigr)=(-1)^r,\\
\mathcal C(q)\mathbb Z^r
=\{c\in\mathbb Z^{r+1}: w\cdot c=0\}.
\end{gathered}
$$

*Proof.* Each column is orthogonal to $w$, since $w\cdot(q_je_j-e_{j+1})=q_jw_j-w_{j+1}=0$. So $\mathcal C(q)\mathbb Z^r$ lies in the kernel.

Delete row $0$. Each link $-1$ is now on the diagonal. For $j>0$, the entry $q_j$ lies immediately above that link, and row deletion removes $q_0$. The remaining square matrix is upper triangular with diagonal entries $-1$, so its determinant is $(-1)^r$, whatever the $q_j$ are.

Now let $c\in\mathbb Z^{r+1}$ with $w\cdot c=0$. An integer matrix of determinant $\pm1$ has an integer inverse, so there is $z\in\mathbb Z^r$ such that $\mathcal C(q)z$ agrees with $c$ in coordinates $1,\ldots,r$. The difference $c-\mathcal C(q)z$ is orthogonal to $w$ and is supported in coordinate $0$, where $w_0=1$. So it is zero, and $c=\mathcal C(q)z$. ∎

### The perturbation estimate and the cutoff

**Lemma 10 (relative error).**
$$
\begin{gathered}
\forall r\in\mathbb N\ \forall Y\in\mathbb R^{r\times r}
\ \forall E\in\mathbb R^{(r+1)\times r},\quad
\det Y\ne0\\
\Longrightarrow\ 
\exists K\in\mathbb R_{\ge0}\ \forall z\in\mathbb R^r,\quad
\|Ez\|_\infty\le K\|L(Y)z\|_\infty .
\end{gathered}
$$

*Proof.* Write $Ez=(EY^{-1})(Yz)$ and take $K=\|EY^{-1}\|_{\infty\to\infty}$, the operator norm for the supremum norm, which is the largest absolute row sum. Then $\|Ez\|_\infty\le K\|Yz\|_\infty\le K\|L(Y)z\|_\infty$, because the coordinates of $Yz$ are among those of $L(Y)z$. ∎

The bound is homogeneous in $z$, so one constant $K$ serves for all $z$. It depends on $Y$ and $E$ and is chosen after them.

**Proposition 11 (a buffered scale has no short relation).** For every $r\in\mathbb N$, $a\in\mathbb Z^{r+1}$, $M\in\mathbb Z^{(r+1)\times r}$, $Y\in\mathbb R^{r\times r}$, $E\in\mathbb R^{(r+1)\times r}$, $K,u\in\mathbb R$ and $Q\in\mathbb N$, the following implication holds.
$$
\left(
\begin{gathered}
\forall c\in\mathbb Z^{r+1},\ a\cdot c=0\Longrightarrow \exists z\in\mathbb Z^r,\ Mz=c,\\
\forall z\in\mathbb Z^r,\ \|L(Y)z\|_\infty<1\Longrightarrow z=0,\\
\forall z\in\mathbb R^r,\ \|Ez\|_\infty\le K\|L(Y)z\|_\infty,\qquad M=uL(Y)-E,\\
u\ge0,\quad Q>0,\quad Q+K\le u
\end{gathered}
\right)
\Longrightarrow a\text{ is relation-free below }Q.
$$

*Proof.* Let $c\in\mathbb Z^{r+1}$ with $\|c\|_\infty<Q$ and $a\cdot c=0$. By the first hypothesis $c=Mz$ for some $z\in\mathbb Z^r$. Reading $M=uL(Y)-E$ over the reals and using $u\ge0$,
$$
\|c\|_\infty\ \ge\ u\,\|L(Y)z\|_\infty-\|Ez\|_\infty\ \ge\ (u-K)\,\|L(Y)z\|_\infty\ \ge\ Q\,\|L(Y)z\|_\infty .
$$
Since $\|c\|_\infty<Q$ and $Q>0$, this gives $\|L(Y)z\|_\infty<1$. The second hypothesis gives $z=0$, and so $c=Mz=0$. ∎

**Lemma 12 (the rounded scale).** Here $\lceil x\rceil$ is the least integer that is at least $x$.
$$
\forall D\in\mathbb N_{>0}\ \forall K\in\mathbb R_{\ge0},\qquad
t_m=\left\lceil\frac{2^m+K}{D}\right\rceil\ (m\in\mathbb N)
\quad\Longrightarrow\quad
\lim_{m\to\infty}\frac{t_m}{2^m}=\frac1D .
$$

*Proof.* Put $Q=2^m$. The ceiling gives $(Q+K)/D\le t_m<(Q+K)/D+1$. Multiplying by $D>0$ gives
$$
K\le Dt_m-Q<K+D ,
$$
and dividing the first pair of inequalities by $Q$, with $K\ge0$, gives
$$
\frac1D\le\frac{t_m}{Q}<\frac1D+\frac{K/D+1}{Q}.
$$
Both bounds tend to $1/D$ as $m\to\infty$. ∎

### The weights

For $r\in\mathbb N$ and an integer $r\times r$ matrix $R$, define $\Phi_R$ on $\mathbb Z^{r+1}$ by
$$
\Phi_R(v,\eta)=(Rv,\ \sigma(v)+\eta),
$$
where $v$ is the vector of the first $r$ coordinates and $\eta$ is the last coordinate. Let $w(t)$ be the weights of Proposition 9 for $q_j=ts_j$, with $s\in\mathbb Z^r$, and put $a(t)=\Phi_R^{\mathsf T}w(t)$. Each $a_i(t)$ is a polynomial in $t$. By the definition of the transpose,
$$
a(t)\cdot c=w(t)\cdot(\Phi_Rc)\qquad\text{for all }c\in\mathbb Z^{r+1}.
$$
So $\Phi_R$ carries the relations of $a(t)$ to relations of $w(t)$. To see the choice of shear, write $R=P^{-1}$ for the output change used to diagonalize $DB$. The inverse shear must send a diagonal leading column $(v,0)$ to the lift $(Pv,-\sigma(Pv))$. The formula above also gives an integer inverse on all columns, so it preserves the full-kernel property.

† Take $r=1$ and $B=(1)$, which is admissible because $L(B)z=(z,-z)$. Here $D=1$ and no change of basis is needed. The chain has the single column $(t,-1)$, which is a relation of the weights $w=(1,t)$. The shear $\Phi_R$ replaces the weights by $a(t)=(t+1,t)$ and the column by $M(t)=(t,-t-1)=t\,L(B)-E$ with $E=(0,1)$. Since $t$ and $t+1$ are coprime, the multiples of $M(t)$ are all the relations of $a(t)$. The constant in Lemma 10 can be taken to be $K=1$. With $Q=2^m$ and $t_m=Q+1$ the weights are $(Q+2,\,Q+1)$. For $m\ge1$ the block-set ratio is $(Q+2)/(2Q)=1/2+1/Q$, which tends to $|\det B|/2=1/2$.

**Lemma 13 (common leading term).**
$$
\begin{gathered}
\forall r\in\mathbb N\ \forall R\in\mathbb Z^{r\times r}\ \forall s\in\mathbb Z^r\
\forall (t_m)_{m\in\mathbb N}\in\mathbb Z^{\mathbb N}\ \forall\ell\in\mathbb R,\\
\lim_{m\to\infty}t_m/2^m=\ell
\quad\Longrightarrow\quad
\forall i\in[r+1],\
\lim_{m\to\infty}\frac{a_i(t_m)}{(2^m)^r}
=\ell^r\prod_{j=0}^{r-1}s_j .
\end{gathered}
$$

*Proof.* The recurrence gives $w_j(t)=t^j\prod_{p<j}s_p$. The matrix of $\Phi_R$ has the rows of $R$, each followed by a zero, and a last row of ones. Its transpose therefore gives
$$
a_i(t)=w_r(t)+\sum_{j=0}^{r-1}R_{ji}\,w_j(t)\quad(i<r),\qquad a_r(t)=w_r(t).
$$
Put $Q=2^m$. For $j<r$, $t_m^j/Q^r=(t_m/Q)^jQ^{j-r}\to0$, because $(t_m/Q)^j$ is bounded. The common term satisfies $w_r(t_m)/Q^r=(t_m/Q)^r\prod_js_j\to\ell^r\prod_js_j$. ∎

All $r+1$ weights thus share the term $w_r(t)$, and they differ in terms of lower degree.

### The transfer

**Proposition 14 (transfer).**
$$
\begin{gathered}
\forall r\in\mathbb N\ \forall B\in\mathbb Q^{r\times r},\quad
\det B\ne0,\ B\text{ admissible}\\
\Longrightarrow\
\exists (a^{(m)})_{m\in\mathbb N}\in(\mathbb Z^{r+1})^{\mathbb N},\
\bigl(\forall m,\ a^{(m)}\text{ is relation-free below }2^m\bigr),\\
\forall i\in[r+1],\qquad
\lim_{m\to\infty}\frac{a_i^{(m)}}{(2^m)^r}=|\det B|.
\end{gathered}
$$

Section 2 explains how this statement relates to Schinzel's theorem [Schinzel02, Theorem 2 and Corollary 3], whose proof contains the same transfer in outline.

*Proof.* Choose a positive integer $D$ such that $DB$ has integer entries. By Smith normal form there are integer matrices $P$ and $W$ of determinant $\pm1$ and nonzero integers $s_0,\ldots,s_{r-1}$ with
$$
DBW=P\operatorname{diag}(s),
$$
and after changing the signs of some columns of $W$ all $s_j$ are positive [Smith1861, art. 14; Stanley16, Theorem 2.1(4)]. The divisibility relations among the $s_j$ that Smith normal form also provides are not used. Taking determinants gives $\prod_js_j=|\det(DB)|=D^r|\det B|$. Put $Y=BW$ and $R=P^{-1}$. Since $W$ maps nonzero integer vectors to nonzero integer vectors and $L(Y)z=L(B)(Wz)$, the matrix $Y$ inherits the property of $B$: $\|L(Y)z\|_\infty<1$ implies $z=0$ for $z\in\mathbb Z^r$.

*Relations.* The map $\Phi_R$ has the integer inverse
$$
\Phi_R^{-1}(v,\eta)=(Pv,\ \eta-\sigma(Pv)) .
$$
For an integer $t$ let $q_j=ts_j$, let $a(t)=\Phi_R^{\mathsf T}w(t)$ as above, and let $M(t)=\Phi_R^{-1}\mathcal C(q)$. If $c\in\mathbb Z^{r+1}$ and $a(t)\cdot c=0$, then $w(t)\cdot(\Phi_Rc)=0$ and $\Phi_Rc$ is an integer vector. Proposition 9 gives $z\in\mathbb Z^r$ with $\mathcal C(q)z=\Phi_Rc$, and applying $\Phi_R^{-1}$ gives $M(t)z=c$.

*The affine identity.* The chain is $\mathcal C(q)=t\,\Theta-\Lambda_r$, where $\Theta$ is $\operatorname{diag}(s)$ with a row of zeros appended. The map $\Phi_R^{-1}$ sends $(v,0)$ to $(Pv,-\sigma(Pv))$, which is the lift of $Pv$. So $\Phi_R^{-1}\Theta=L(P\operatorname{diag}(s))=L(DBW)=D\,L(Y)$. With $E=\Phi_R^{-1}\Lambda_r$, which does not depend on $t$,
$$
M(t)=Dt\,L(Y)-E .
$$

Lemma 10, applied to $Y$ and $E$ over the reals, gives a constant $K\ge0$. Let $t_m=\lceil(2^m+K)/D\rceil$ and $a^{(m)}=a(t_m)$. Then $u=Dt_m$ is nonnegative and $2^m+K\le u$. Proposition 11 with $M=M(t_m)$ and $Q=2^m$ shows that $a^{(m)}$ is relation-free below $2^m$, for every $m$.

*The limit.* Lemma 12 gives $t_m/2^m\to1/D$. Lemma 13 with $\ell=1/D$ gives, for every $i$,
$$
\frac{a^{(m)}_i}{(2^m)^r}\ \longrightarrow\ D^{-r}\prod_js_j=|\det B| .
$$
∎

**Corollary 15 † (the ratio).** Let $B$ be a nonsingular admissible rational matrix of rank $r\ge1$ and let $a^{(m)}$ be the family of Proposition 14. For all sufficiently large $m$ the weights $a^{(m)}_i$ are positive, the set
$$
A_m=\{a^{(m)}_i2^j:\ 0\le i\le r,\ 0\le j<m\}
$$
is sum-distinct with $(r+1)m$ elements, and
$$
\frac{\max A_m}{2^{|A_m|}}=\frac{\max_ia^{(m)}_i}{2\,(2^m)^r}\ \longrightarrow\ \frac{|\det B|}{2}\qquad(m\to\infty).
$$

*Proof.* The $r+1$ normalized weights converge to $|\det B|>0$, so they are all positive for large $m$. Positive integers are natural numbers with the same relations, so Proposition 6 applies with $d=r+1$, and the set constructed in its proof is $A_m$. By the remark after that proof, $\max A_m=2^{m-1}\max_ia^{(m)}_i$, and $2^{|A_m|}=(2^m)^{r+1}$. The maximum of finitely many convergent sequences converges to the maximum of the limits. ∎

## 5. The lower bound used in the formal proof

The direct proof goes from Corollary 15 to the small determinants of Section 6. For the formal proof by contradiction, suppose $\mathcal U(C)$ held. The block sets of Proposition 6, built on the weights of Proposition 14, would then bound $C$ by the determinant of every admissible matrix.

**Proposition 16 (the bound at the limit).**
$$
\begin{gathered}
\forall C\in\mathbb R\ \forall\delta\in\mathbb R_{>0}\ \forall r\in\mathbb N\
\forall (a^{(m)})_{m\in\mathbb N}\in(\mathbb Z^{r+1})^{\mathbb N},\\
\left(\mathcal U(C),\
\forall m,\ a^{(m)}\text{ is relation-free below }2^m,\quad
\forall i\in[r+1],\ \lim_{m\to\infty}\frac{a_i^{(m)}}{(2^m)^r}=\delta\right)
\Longrightarrow C\le\delta .
\end{gathered}
$$

*Proof.* Suppose $\delta<C$. There are finitely many coordinates, and their normalized values all converge to $\delta$, which lies in the open interval $(0,C)$. So there is $m>0$ with $0<a^{(m)}_i/(2^m)^r<C$ for every $i$. For this $m$ the weights are positive integers. Regard them as natural numbers, which changes no relation, and let $V=\max_ia^{(m)}_i$. Then $V<C\,(2^m)^r$, while Proposition 7 gives $C\,(2^m)^r<V$. This is a contradiction, so $C\le\delta$. ∎

The conclusion is the weak inequality because normalized weights that stay above $C$ can still converge to $C$.

**Proposition 17 (determinant lower bound).**
$$
\begin{gathered}
\forall C\in\mathbb R_{>0},\quad \mathcal U(C)\Longrightarrow
\forall r\in\mathbb N_{>0}\ \forall B\in\mathbb Q^{r\times r},\\
(\det B\ne0,\ B\text{ admissible})\Longrightarrow C\le|\det B|.
\end{gathered}
$$

*Proof.* Proposition 14 gives a family that is relation-free below $2^m$ with limit $\delta=|\det B|$, which is positive because $B$ is nonsingular. Proposition 16 gives $C\le|\det B|$. ∎

**Proposition 18 (the same bound, with the constant quantified).**
$$
\left(\exists C\in\mathbb R_{>0},\ \mathcal U(C)\right)\Longrightarrow
\exists C_\star\in\mathbb R_{>0}\ \forall r\in\mathbb N_{>0}\ \forall B\in\mathbb Q^{r\times r},\
(\det B\ne0,\ B\text{ admissible})\Longrightarrow C_\star\le|\det B|.
$$

*Proof.* Take $C_\star=C$ in Proposition 17. ∎

Proposition 18 is the form in which the Lean file exports the bound. Section 7 uses Proposition 17.

† With the factor of two kept in Proposition 7, the same proofs give $2C\le|\det B|$, which matches the limit $|\det B|/2$ of Corollary 15.

## 6. Admissible matrices of small determinant

### Gadgets

**Definition 19.** For a finite nonempty index set $I$, an anchored cube gadget is a triple consisting of a rational $I\times I$ matrix $H$, an anchor $\alpha\in I$ and a rational height $h$, subject to the following conditions. Here $\sigma$ denotes coordinate sum, and a vector is *short* if its supremum norm is strictly less than one.

$$
\begin{array}{ll}
\text{(G1)}& h>0,\\
\text{(G2)}& \det H>0,\\
\text{(G3)}& \forall x\in\mathbb Q^I,\quad \sigma(Hx)=h x_\alpha,\\
\text{(G4)}& \forall x\in\mathbb Q^I,\quad
(x_i\in\mathbb Z\ \forall i\ne\alpha, \|Hx\|_\infty<1)\Longrightarrow |x_\alpha|<1,\\
\text{(G5)}& \forall z\in\mathbb Z^I,\quad \|Hz\|_\infty<1\Longrightarrow z=0.
\end{array}
$$

The text says *gadget* for short and uses these names: (G1) positive height, (G2) positive determinant, (G3) the sum identity, (G4) the strip condition, (G5) the gap condition.

The sum identity (G3) holds for all rational $x$. Applied to the unit vectors, it says that every column of $H$ sums to zero except the anchor column, which sums to $h$. An input with anchor entry zero therefore has an output in the zero-sum hyperplane. This is what turns the gadget into an admissible matrix when the anchor is deleted (Proposition 25).

The gap condition (G5) says that the lattice $H\mathbb Z^I$ meets the open cube only at the origin. † It implies that $H$ is nonsingular, because a rational vector in the kernel of $H$ could be scaled to a nonzero integer one. The volume comparison of Section 4 gives $|\det H|\ge1$, and (G2) gives $\det H>0$. Thus making $\det H/h$ small requires large $h$.

The strip condition (G4) is about inputs in which the anchor entry alone is allowed to be any rational number. It is not needed for Proposition 25. It is needed for composition (Propositions 21 and 22), where the anchor input of each child is an output coordinate of the parent, and such a coordinate need not be an integer. Positive height and determinant, (G1) and (G2), make $\det H/h$ a positive number and survive composition.

### The seed: an anchored odd cycle

For $b\ge1$ let $S_b$ be the cyclic predecessor shift on vectors indexed by $[b]$, defined by $(S_bv)_i=v_{i-1}$ with indices read modulo $b$. For a rational $\theta$ put $T_b(\theta)=\mathrm{Id}+\theta S_b$ and $T_b=T_b(1/2)$. Let $U_b$ leave every coordinate of $x$ but the one at $0$ fixed and replace $x_0$ by $x_0-\sum_{i\ne0}x_i$. Put $H_b=T_bU_b$. For $b=3$,
$$
T_3=\begin{pmatrix}1&0&1/2\\1/2&1&0\\0&1/2&1\end{pmatrix},\qquad
U_3=\begin{pmatrix}1&-1&-1\\0&1&0\\0&0&1\end{pmatrix},\qquad
H_3=\begin{pmatrix}1&-1&-1/2\\1/2&1/2&-1/2\\0&1/2&1\end{pmatrix}.
$$

**Proposition 20 (the anchored odd cycle).**
$$
\forall b\in\mathbb N\ (b\ge3,\ b\text{ odd}),\quad
(H_b,0,3/2)\text{ is an anchored cube gadget on }[b],
\qquad \det H_b=1+2^{-b}.
$$

*Proof.* Write $v=U_bx$, so that $H_bx=T_bv$ and row $i$ of the output is $v_i+\tfrac12v_{i-1}$.

*Determinant.* Let $b\ge2$. In the expansion of $\det T_b(\theta)$ as a sum over permutations, a term that uses the entry $\theta$ of some row takes the column that the neighbouring row needs for its diagonal entry, so that row must use its entry $\theta$ too, and so on around the cycle. Only the identity and the full cycle contribute, and $\det T_b(\theta)=1-(-\theta)^b$. The matrix $U_b$ is triangular with ones on the diagonal, so $\det U_b=1$. For odd $b$ this gives $\det H_b=1+2^{-b}>0$.

*Sum identity.* Every column of $T_b$ sums to $3/2$, so $\sigma(T_bv)=\tfrac32\sigma(v)$. The shear satisfies $\sigma(U_bx)=x_0$. Hence $\sigma(H_bx)=\tfrac32x_0$, and the height is $3/2$.

*Two facts about short outputs.* Suppose $T_bv$ is short. First, $|v_i|<2$ for every $i$. At an index $i$ where $|v_i|$ is largest, $1>|v_i+\tfrac12v_{i-1}|\ge|v_i|-\tfrac12|v_{i-1}|\ge\tfrac12|v_i|$. Second, if $v_i=1$ then row $i$ gives $-4<v_{i-1}<0$, and if $v_i=-1$ it gives $0<v_{i-1}<4$. So an entry equal to $\pm1$ has a nonzero predecessor of the opposite sign, even if that predecessor is only rational. In particular, if $v_{i-1}=0$ and $v_i$ is an integer, then $v_i=0$.

*Gap condition.* Let $z$ be an integer vector with $H_bz$ short. Then $v=U_bz$ is an integer vector with entries in $\{-1,0,1\}$. If some entry were nonzero, its predecessor would be nonzero of the opposite sign, and so on around the cycle. All $b$ entries would be nonzero with signs alternating around a cycle of odd length, which is impossible. So $v=0$, and $z=0$ because $U_b$ is invertible.

*Strip condition.* Let $x$ have integer entries away from $0$, with $H_bx$ short. Then $v=U_bx$ has integer entries $v_1,\ldots,v_{b-1}$, called the tail, a rational entry $v_0$, and $\sigma(v)=x_0$. We must show $|\sigma(v)|<1$. Replacing $v$ by $-v$ if necessary, assume $v_0\ge0$. By the first fact $v_0<2$ and the tail entries lie in $\{-1,0,1\}$. By the second fact a zero is followed by a zero along the tail, so the nonzero tail entries form an initial run $v_1,\ldots,v_\ell$. If $v_0=0$ the run is empty and $\sigma(v)=0$. Let $v_0>0$. If the run is nonempty, its first entry must be $v_1=-1$ by the predecessor sign rule. The tail has the form $(-1,+1,-1,\ldots,(-1)^\ell,0,\ldots,0)$, where the alternating part has length $\ell$ and may be empty.

- If $\ell$ is odd, the run sums to $-1$ and $\sigma(v)=v_0-1$, which lies in $(-1,1)$ because $0<v_0<2$.
- If $\ell$ is even, the run sums to $0$ and $\sigma(v)=v_0$. The last tail entry $v_{b-1}$ is $0$ if the run stops early and $+1$ if the run fills the tail. Row $0$ is the wraparound inequality $|v_0+\tfrac12v_{b-1}|<1$, and in both cases it gives $v_0<1$.

So $|x_0|=|\sigma(v)|<1$. ∎

The strip proof works for either parity. Oddness rules out alternating signs around the cycle in the gap proof and gives the plus sign in the determinant formula.

### Composition

Let $G=(H_G,\alpha_G,h_G)$ be a gadget on $I$ and $F=(H_F,\alpha_F,h_F)$ one on $J$. For $x\in\mathbb Q^{I\times J}$, write $x^*=(x_{i,\alpha_F})_{i\in I}$. Form inputs $y_i\in\mathbb Q^J$ by replacing $x_{i,\alpha_F}$ with $(H_Gx^*)_i$ and keeping all $x_{i,j}$ for $j\ne\alpha_F$. Define $H_{G\circ F}x$ to have block $H_Fy_i$ at $i$.

In words, think of $x$ as an array with one row for each $i\in I$. The entries $x_{i,\alpha_F}$ form the *anchor column* $x^*$. The composite acts in two stages. The parent $G$ acts on the anchor column and leaves everything else alone. Then one copy of the child $F$ acts on each row. As a product of matrices,
$$
H_{G\circ F}=\Bigl(\bigoplus_{i\in I}H_F\Bigr)\cdot\bigl(H_G\text{ on the anchor column}\ \oplus\ \mathrm{Id}\text{ elsewhere}\bigr).
$$
For $I=J=[3]$ and $G=F=(H_3,0,3/2)$, write $\xi=(x_{00},x_{10},x_{20})^{\mathsf T}$ and $\eta=H_3\xi$. One parent and three children act on the array by
$$
\begin{pmatrix}
\boxed{x_{00}}&x_{01}&x_{02}\\
\boxed{x_{10}}&x_{11}&x_{12}\\
\boxed{x_{20}}&x_{21}&x_{22}
\end{pmatrix}
\xrightarrow{\ \text{parent on column }0\ }
\begin{pmatrix}
\boxed{\eta_0}&x_{01}&x_{02}\\
\boxed{\eta_1}&x_{11}&x_{12}\\
\boxed{\eta_2}&x_{21}&x_{22}
\end{pmatrix}
\xrightarrow{\ \text{one child per row}\ }\ H_{G\circ F}x .
$$
For an integer input array, read the shortness argument from right to left. If all three output rows are short, the child strip inequalities give $|\eta_i|<1$. The parent gap applied to $\xi$ gives $\xi=0$. The intermediate anchors are then zero, so the child inputs are integral and the child gaps give zero in every row.

**Proposition 21 (short outputs bound the intermediate anchors).**
$$
\begin{gathered}
\text{For all such }G,F\text{ and all }x\in\mathbb Q^{I\times J},\\
\left(x_{i,j}\in\mathbb Z\text{ for }(i,j)\ne(\alpha_G,\alpha_F),\
\|H_{G\circ F}x\|_\infty<1\right)
\Longrightarrow
\forall i\in I,\quad |(H_Gx^*)_i|<1.
\end{gathered}
$$

*Proof.* Fix $i$. The entries of $y_i$ away from $\alpha_F$ are entries $x_{i,j}$ with $j\ne\alpha_F$, and these are integers by hypothesis. The block $H_Fy_i$ is part of $H_{G\circ F}x$, so it is short. The strip condition (G4) for $F$ gives $|y_{i,\alpha_F}|<1$, and $y_{i,\alpha_F}=(H_Gx^*)_i$. ∎

**Proposition 22 (composition).**
$$
\begin{gathered}
\text{For every gadget }G\text{ on }I\text{ and every gadget }F\text{ on }J,\\
G\circ F=(H_{G\circ F},(\alpha_G,\alpha_F),h_Gh_F)
\text{ is a gadget on }I\times J,\\
\det H_{G\circ F}=\det H_G\,(\det H_F)^{|I|}.
\end{gathered}
$$

*Proof.* *Determinant and positivity.* List the index pairs with the anchor column $(i,\alpha_F)$ first. In this order the first stage is block diagonal with blocks $H_G$ and an identity matrix, so its determinant is $\det H_G$. For the second stage, group the indices by row $i$. In that order the second factor is block diagonal with $|I|$ blocks $H_F$. Each change of order permutes rows and columns together and preserves the determinant. The product of the two determinants is the displayed formula, and it is positive by (G2). The height $h_Gh_F$ is positive by (G1).

*Sum identity.* By (G3) for $F$, block $i$ of the output sums to $h_Fy_{i,\alpha_F}=h_F(H_Gx^*)_i$. Summing over $i$ and using (G3) for $G$ gives $h_Fh_G\,x_{\alpha_G,\alpha_F}$.

*Strip condition.* Let $x$ have integer entries away from $(\alpha_G,\alpha_F)$, with $H_{G\circ F}x$ short. Proposition 21 shows that $H_Gx^*$ is short. The vector $x^*$ has integer entries away from $\alpha_G$, so (G4) for $G$ gives $|x_{\alpha_G,\alpha_F}|<1$.

*Gap condition.* Let $x$ be an integer array with $H_{G\circ F}x$ short. Proposition 21 again shows that $H_Gx^*$ is short, and now $x^*$ is an integer vector, so (G5) for $G$ gives $x^*=0$. Then $H_Gx^*=0$, and each $y_i$ is row $i$ of $x$, an integer vector with $H_Fy_i$ short. By (G5) for $F$ every $y_i$ is zero, so $x=0$. ∎

The child's strip condition is used first, on inputs whose anchors may be fractions. Only after the parent's gap condition has removed the anchor column are the child inputs integer vectors, and only then does the child's gap condition apply.

### Iteration

Let $G$ be a gadget on $I$ with $b=|I|$. Its iterates are defined as follows. $G_0$ is the gadget on one point with matrix $(1)$ and height $1$, for which (G4) and (G5) hold because $|x|<1$ is the hypothesis itself and $0$ is the only integer of absolute value less than one. Then $G_{k+1}=G\circ G_k$, with $G$ as parent and $G_k$ as child, and with its $b^{k+1}$ indices relabeled as $[b^{k+1}]$. Relabeling rows and columns by the same bijection changes neither the determinant nor any of the five conditions.

**Proposition 23 (iteration).**
$$
\begin{gathered}
\text{For every gadget }G\text{ on }I,\ b=|I|,\ \text{and every }k\in\mathbb N,\\
\text{there exists a gadget }G_k\text{ on }[b^k]\text{ with }
h_{G_k}=h_G^k,\qquad
\det H_{G_k}=(\det H_G)^{\kappa_{b,k}},
\quad \kappa_{b,k}=\sum_{j=0}^{k-1} b^j.
\end{gathered}
$$

*Proof.* By Proposition 22, each step multiplies the height by $h_G$ and replaces the determinant $\det H_{G_k}$ by $\det H_G\,(\det H_{G_k})^b$. The exponent of $\det H_G$ therefore satisfies $\kappa_{b,0}=0$ and $\kappa_{b,k+1}=1+b\,\kappa_{b,k}$, which is the stated sum. ∎

The iterate $G_k$ is a tree of depth $k$ in which every internal node is a copy of $G$ and has $b$ children. Its $b^k$ leaves are the coordinates. The height $h_G^k$ has one factor for each level. The determinant has one factor for each internal node, and $\kappa_{b,k}=1+b+\cdots+b^{k-1}$ counts them.

### Depth first, then length

For the cycle seed write $\gamma_b=1+2^{-b}$ and $\rho_{b,k}=\gamma_b^{\kappa_{b,k}}/(3/2)^k$.

**Proposition 24 (a small determinant relative to the height).**
$$
\forall\varepsilon\in\mathbb R_{>0}\ \exists k\in\mathbb N_{>0}\ \exists b\in\mathbb N,\quad
b\ge3,\quad b\text{ odd},\quad \rho_{b,k}<\varepsilon.
$$

*Proof.* Choose $k\ge1$ with $2\,(2/3)^k<\varepsilon$. From now on $k$ is fixed. For $b\ge2$ we have $\kappa_{b,k}<b^k$, and $1+x\le e^x$ for real $x$, so
$$
\gamma_b^{\kappa_{b,k}}\le\exp\bigl(b^k2^{-b}\bigr).
$$
A fixed power of $b$ times $2^{-b}$ tends to zero as $b\to\infty$, so the right side tends to one and is less than $2$ for all $b$ from some $b_0$ on. Take an odd $b\ge\max(3,b_0)$. Then $\rho_{b,k}<2\,(2/3)^k<\varepsilon$. ∎

† Keeping a single cycle length $b$ fails for arbitrarily small targets. With $b$ fixed, passing from depth $k$ to depth $k+1$ multiplies the height by $3/2$ and the determinant by $\gamma_b^{\,b^{k}}$, which eventually exceeds $3$, so $\rho_{b,k}$ eventually at least doubles with every further level. With $k$ fixed, a longer cycle adds nodes, but the excess $2^{-b}$ of each node shrinks faster than the number of nodes grows.

### Deleting the anchor

**Proposition 25 (the anchor-zero submatrix).** Let $r\in\mathbb N$, $H\in\mathbb Q^{(r+1)\times(r+1)}$ and $h\in\mathbb Q$. Put the anchor last and let $B$ be the leading principal $r\times r$ submatrix of $H$.
$$
\begin{aligned}
&\text{(a)}\quad
\bigl(\forall x\in\mathbb Q^{r+1},\ \sigma(Hx)=h x_r\bigr)
\Longrightarrow
\bigl(\det H=h\det B,\quad
       \forall z\in\mathbb Q^r,\ H(z,0)=L(B)z\bigr),\\
&\text{(b)}\quad
\left(
\begin{gathered}
h>0,\ \det H>0,\quad \forall x\in\mathbb Q^{r+1},\ \sigma(Hx)=h x_r,\\
\forall z\in\mathbb Z^{r+1},\ \|Hz\|_\infty<1\Longrightarrow z=0
\end{gathered}
\right)
\Longrightarrow
\bigl(B\text{ admissible},\ \det B\ne0,\ |\det B|=\det H/h\bigr).
\end{aligned}
$$
$$
\text{(c)}\quad
\forall\text{ gadgets }G\text{ on }I,\quad
|I|\ge2\Longrightarrow
\exists r>0\ \exists B\in\mathbb Q^{r\times r},\
B\text{ admissible},\ \det B\ne0,\ |\det B|=\det H_G/h_G.
$$

*Proof.* (a) Apply the sum identity to the unit vectors. The first $r$ columns of $H$ sum to zero and the last column sums to $h$. Add rows $0,\ldots,r-1$ to the last row. This changes neither the determinant nor $B$, and the last row becomes $(0,\ldots,0,h)$. Expanding along it gives $\det H=h\det B$. For $z\in\mathbb Q^r$ the first $r$ coordinates of $H(z,0)$ are $Bz$, and all $r+1$ coordinates sum to $h\cdot0=0$, so the last one is $-\sigma(Bz)$. That is, $H(z,0)=L(B)z$.

(b) By (a), $\det B=\det H/h>0$. If $z\in\mathbb Z^r$ and $L(B)z$ is short, then $H(z,0)$ is short and $(z,0)$ is an integer vector, so $z=0$.

(c) Let $r=|I|-1\ge1$ and relabel the indices, rows and columns alike, so that the anchor is last. The hypotheses of (b) are (G1), (G2), (G3) and (G5). ∎

## 7. Proof of Theorem 1

### Direct construction

† Given $\varepsilon>0$, choose $k$ and odd $b$ with $\rho_{b,k}<2\varepsilon$ by Proposition 24. Propositions 20 and 23 give a gadget on $[b^k]$ of height $(3/2)^k$ and determinant $\gamma_b^{\kappa_{b,k}}$. Proposition 25(c) gives an admissible matrix $B$ of rank $b^k-1$ with $|\det B|=\rho_{b,k}$. By Corollary 15 the sets $A_m$ have $b^km$ elements and $\max A_m/2^{|A_m|}\to \rho_{b,k}/2<\varepsilon$. Hence all sufficiently large $m$ give witnesses, proving Corollary 2 and Theorem 1. The parity extension in Section 10 gives a witness at every larger size.

### The formal contradiction

**Proposition 26.**
$$
\neg\exists C\in\mathbb R_{>0},\quad \mathcal U(C).
$$

By the definition of $\mathcal U(C)$ in Section 1, this is Theorem 1.

*Proof.* Assume $\mathcal U(C)$ for some $C>0$. Proposition 24 with $\varepsilon=C$ gives $k\ge1$ and an odd $b\ge3$ with $\rho_{b,k}<C$. By Propositions 20 and 23 there is a gadget on $[b^k]$ with height $(3/2)^k$ and determinant $\gamma_b^{\kappa_{b,k}}$. It has $b^k\ge3$ coordinates, so Proposition 25(c) gives a nonsingular admissible $B$ of positive rank with $|\det B|=\rho_{b,k}$. Proposition 17 gives $C\le|\det B|=\rho_{b,k}<C$, a contradiction. ∎

## 8. † A worked example: the three-cycle

### The seed and its submatrix

The matrix $H_3$ of Section 6 has determinant $9/8$ and column sums $(3/2,0,0)$. Deleting its anchor row and column, which are row and column $0$, leaves
$$
B_3=\begin{pmatrix}1/2&-1/2\\1/2&1\end{pmatrix},\qquad \det B_3=\frac34=\frac{9/8}{3/2}.
$$
The body $K_2$ is the hexagon $|x|<1$, $|y|<1$, $|x+y|<1$. Both columns $(1/2,1/2)$ and $(-1/2,1)$ of $B_3$ lie on the boundary of the hexagon. Their lifts $(1/2,1/2,-1)$ and $(-1/2,1,-1/2)$ lie on the boundary of the three-dimensional cube. By Proposition 25 no nonzero point of the lattice lies inside $K_2$. The hexagon has area $3$ and lattice translates of $\tfrac12 K_2$ are disjoint for an admissible lattice. Its determinant must therefore be at least $3/4$, attained by $B_3$ [Schinzel02, proof of Corollary 4].

### The transfer for this matrix

Take $D=2$, so that $2B_3$ has rows $(1,-1)$ and $(1,2)$. Adding its first column to its second gives the Smith data
$$
W=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad P=\begin{pmatrix}1&0\\1&1\end{pmatrix},\qquad s=(1,3),\qquad 2B_3W=P\operatorname{diag}(1,3).
$$
Smith data are not unique, and the figures below belong to this choice. Then
$$
Y=B_3W=\begin{pmatrix}1/2&0\\1/2&3/2\end{pmatrix},\qquad R=P^{-1}=\begin{pmatrix}1&0\\-1&1\end{pmatrix},\qquad
\Phi_R(v_0,v_1,\eta)=(v_0,\ v_1-v_0,\ v_0+v_1+\eta).
$$
The chain for $q=(t,3t)$ and its weights are
$$
\mathcal C(q)=\begin{pmatrix}t&0\\-1&3t\\0&-1\end{pmatrix},\qquad w(t)=(1,\ t,\ 3t^2),
$$
and the transferred weights are
$$
a(t)=\Phi_R^{\mathsf T}w(t)=(3t^2-t+1,\ 3t^2+t,\ 3t^2).
$$
All three have leading term $3t^2$, and $3=D^2\det B_3$. Applying $\Phi_R^{-1}(v,\eta)=(Pv,\eta-\sigma(Pv))$ to the columns of the chain gives
$$
M(t)=\begin{pmatrix}t&0\\t-1&3t\\1-2t&-1-3t\end{pmatrix}
=2t\begin{pmatrix}1/2&0\\1/2&3/2\\-1&-3/2\end{pmatrix}-\begin{pmatrix}0&0\\1&0\\-1&1\end{pmatrix}
=2t\,L(Y)-E .
$$
Both columns of $M(t)$ are orthogonal to $a(t)$. For the first, $(3t^2-t+1)t+(3t^2+t)(t-1)+3t^2(1-2t)=0$. The rows of $EY^{-1}$ are $(0,0)$, $(2,0)$ and $(-8/3,2/3)$, so Lemma 10 holds with $K=10/3$.

### Without the buffer

For $m\ge1$, the exact scale $2t=Q$ is available, and the first column of $M(t)$ is the relation
$$
\bigl(\tfrac Q2,\ \tfrac Q2-1,\ 1-Q\bigr)
$$
of norm $Q-1$, which is below the cutoff. For $Q=16$ the weights are $(185,200,192)$, and $8\cdot185+7\cdot200=15\cdot192$. In binary this is a collision in the block set: $8\cdot185+(4+2+1)\cdot200=(8+4+2+1)\cdot192=2880$. The perturbation $E$ reduces the norm of this relation from $Q$ to $Q-1$.

### With the buffer

Let $t_m=\lceil(2^m+10/3)/2\rceil$. The table lists the weights $a(t_m)$, the least norm of a nonzero relation, and the block set $A_m$ of Corollary 15.

| $m$ | $Q=2^m$ | $t_m$ | $a(t_m)$ | least relation norm | $\lvert A_m\rvert$ | $\max A_m/2^{\lvert A_m\rvert}$ |
|---|---|---|---|---|---|---|
| 1 | 2 | 3 | (25, 30, 27) | 5 | 3 | 3.75 |
| 2 | 4 | 4 | (45, 52, 48) | 7 | 6 | 1.625 |
| 3 | 8 | 6 | (103, 114, 108) | 11 | 9 | 0.8906 |
| 4 | 16 | 10 | (291, 310, 300) | 19 | 12 | 0.6055 |
| 5 | 32 | 18 | (955, 990, 972) | 35 | 15 | 0.4834 |
| 6 | 64 | 34 | (3435, 3502, 3468) | 67 | 18 | 0.4275 |

For every integer $t\ge1$, the first column of $M(t)$ has norm $2t-1$. If a nonzero relation $M(t)(u,v)$ had smaller norm, its first coordinate $tu$ would force $|u|\le1$. For $v\ne0$ the second coordinate would have absolute value at least $3t-(t-1)=2t+1$. For $v=0$ a nonzero $u$ gives last coordinate of absolute value at least $2t-1$. Hence the least relation norm is $2t-1$, and $2t\ge Q+1$ suffices for the cutoff in this example. In each table row the least norm is at least $Q$. For $m=6$ the set consists of the $18$ numbers $3435\cdot2^j$, $3502\cdot2^j$, $3468\cdot2^j$ with $0\le j<6$. Its largest element is $3502\cdot32=112064$, and its $262144$ subset sums are distinct. The ratio tends to $\det B_3/2=3/8$ as $m$ grows.

### Two levels

The depth-two composite has one parent and three children, giving a $9\times9$ matrix with determinant $(9/8)^4=6561/4096$ and column sums $(9/4,0,\ldots,0)$. Its anchor-zero submatrix is $8\times8$ with determinant $729/1024\approx0.712$, and the limit ratio is about $0.356$. That is only a little below $3/8$. A cycle of length three is too short for depth to help much, as Section 10 shows.

## 9. † What the hypotheses supply

For even $b$ the integer vector $v_i=(-1)^i$ satisfies $T_bv=v/2$, which is short. Then $z=U_b^{-1}v$ is a nonzero integer vector with $H_bz$ short, and the gap condition fails.

Without $U_b$ the coordinate sum of the output is $\tfrac32\sigma(v)$, which depends on every input. Setting one input to zero would then not put the output in the zero-sum hyperplane. After the shear the sum depends on the anchor alone.

With shift weight one, an odd cycle $\mathrm{Id}+S_b$ has determinant $2$ and column sums $2$. In an iteration each node would then contribute a determinant factor $2$ and each level a height factor $2$, and the quotient $2^{\kappa_{b,k}-k}$ never falls below one. The half weight gives height $3/2$ for a determinant of only $1+2^{-b}$.

For $b\ge2$ the vector $T_be_j$ has one entry $1$ and one entry $1/2$, so its norm is exactly one. The lattice of the seed touches the boundary of the cube. The conditions have to be stated for the open cube, with strict inequalities.

Let $H$ have rows $(2,-1)$ and $(-1,1)$, with anchor $0$ and height $1$. Its column sums are $(1,0)$ and its determinant is $1$, so (G1), (G2) and (G3) hold. It is an integer matrix of determinant one, so a nonzero integer vector has a nonzero integer image, and (G5) holds. But $x=(4/3,\,2)$ has the short image $(2/3,\,2/3)$ and anchor entry $4/3$, so (G4) fails.

Without the strip condition one could still bound a child anchor by the sum identity: $|(H_Gx^*)_i|=|\sigma(H_Fy_i)|/h_F<|J|/h_F$. For a cycle of length $b$ as child this bound is $2b/3\ge2$. Proposition 21 needs the bound $1$.

One could try to combine admissible matrices directly, side by side, with a single extra coordinate for the total sum. Take two copies of $B_3$ and the input that is $e_0$ in the first block and $-e_0$ in the second. Its image is $(1/2,1/2,-1/2,-1/2)$, with total zero, so the lifted vector has norm $1/2$. Each copy kept its first column out of the cube only through its own sum, and the two sums cancel. Composition therefore keeps every child as a full gadget with its own block of outputs.

The tensor product of two half-weight three-cycles acts on $3\times3$ arrays by $X\mapsto T_3XT_3^{\mathsf T}$. The nonzero integer array $X=S_3-S_3^{\mathsf T}$ satisfies $T_3XT_3^{\mathsf T}=\tfrac34X$, which is short. The same happens with anchors, for the input $U_3^{-1}XU_3^{-\mathsf T}$. This is why the parent acts only on the anchors of the children.

A lattice of relations of full rank need not contain all relations. In rank one, the multiples of $(t,-t)$ are relations of the weights $(1,1)$ and span the same line as all relations, yet for $t>1$ they miss $(1,-1)$, which has norm one. The links $-e_{j+1}$ of the chain are what make its integer span the full kernel. Without them the matrix of Proposition 9 with row $0$ deleted would have zeros on its diagonal and determinant zero for $r\ge1$.

If the $r+1$ weights were exactly equal, $e_i-e_j$ would be a relation of norm one. The terms of lower degree in Lemma 13 keep the weights apart, although they disappear after division by $Q^r$.

Section 8 shows a relation of norm $Q-1$ at the exact scale $Dt=Q$. The additive constant $K$ repairs this and does not change the limit of $Dt_m/Q$. A multiplicative margin $g>1$ on the scale would multiply the limit in Lemma 13, and hence the ratio, by $g^r$.

In rank one take $Y=(y)$ and $E=(1,0)^{\mathsf T}$. Then $\|Ez\|_\infty=|z|$ and $\|L(Y)z\|_\infty=|y|\,|z|$, so $K\ge1/|y|$ is forced. The constant has to be chosen after $Y$ and $E$, and before the scale.

The $r+1$ weights alone have $2^{r+1}$ subset sums, while their size is of order $Q^r$. The blocks use all $m$ binary places of each weight and raise the count to $Q^{r+1}$.

The weights $2$ and $3$ form a sum-distinct set, but their two-place block set $\{2,4,3,6\}$ has $2+4=6$. Proposition 6 needs weights that are relation-free below $2^m$.

## 10. † Limit ratios and witness sizes

### Limit ratios

By Corollary 15 the gadget with parameters $(b,k)$ gives sets whose ratio $\max A/2^{|A|}$ tends to $\rho_{b,k}/2$. Some values, rounded to four places:

| $b$ | $k$ | number of weights $b^k$ | $\rho_{b,k}/2$ |
|---|---|---|---|
| 3 | 1 | 3 | 0.3750 |
| 9 | 1 | 9 | 0.3340 |
| 3 | 2 | 9 | 0.3560 |
| 9 | 2 | 81 | 0.2266 |
| 15 | 2 | 225 | 0.2223 |
| 3 | 3 | 27 | 0.6850 |
| 7 | 3 | 343 | 0.2309 |
| 9 | 3 | 729 | 0.1769 |
| 11 | 3 | 1331 | 0.1581 |

With one level the limit ratio tends to $1/3$ as $b$ grows, and with two levels it tends to $2/9\approx0.2222$, which is above Bohman's $0.22002$. Within this family, for odd $b\ge3$ and $k\ge1$, $(9,3)$ is the unique pair with the fewest weights whose limit ratio is below $0.22002$. An exact search over the $385$ pairs with $b^k\le729$ finds only $(9,3)$ below the threshold. The row $(3,3)$ shows what happens when the cycle is too short for the depth.

These are limits as the block length $m$ grows with $B$ fixed. This text does not compute the block length at which a given set of parameters first falls below a given ratio. That threshold depends on the constant $K$ of Lemma 10 and on the rate of convergence in Lemma 13, and neither is evaluated here beyond the example of Section 8.

### How the sizes compare with the lower bound

Let $0<\varepsilon<1$. To bring $\rho_{b,k}$ below $\varepsilon$ one needs $(2/3)^k<\varepsilon$, so $k>\log(1/\varepsilon)/\log(3/2)$. The determinant factor $\gamma_b^{\kappa_{b,k}}$ must also stay below $(3/2)^k$. Since $\kappa_{b,k}\ge b^{k-1}$, $\log\gamma_b\ge2^{-b-1}$ and $\log(3/2)<1$, this requires $b^{k-1}2^{-b-1}<k$.

For $k\ge6$ this forces $b\ge k$. To see why, fix an odd $b<k$. The quotient $b^{k-1}/(k2^{b+1})$ increases with $k$. For $b=3$ its value at $k=6$ is $243/96>1$. For $b\ge5$, its value at $k=b+1$ is $(b/2)^b/(2(b+1))\ge 2^b/(2(b+1))>1$. Thus for small $\varepsilon$ the construction uses at least $k^k$ weights, which grows faster than any power of $1/\varepsilon$ as $\varepsilon\to0$. The lower bound of order $2^n/\sqrt n$ rules out witnesses below a constant times $1/\varepsilon^2$ elements.

### Every larger size

If $A$ is a nonempty sum-distinct set of positive integers, so is $2A\cup\{1\}$. The subset sums of $2A$ are distinct even numbers, and adding $1$ gives distinct odd numbers. The new set has one more element and twice the largest element, so its ratio is the same. Bohman notes this parity extension [Bohman96, p. 3627]. Starting from one set with $n_0$ elements and ratio at most $\varepsilon$, it gives sets with ratio at most $\varepsilon$ for every size $n\ge n_0$. With Corollary 2 this shows $f(n)/2^n\to0$.

### Computing witnesses

Every step of Sections 3 to 6 is an explicit computation: the matrices $H$ and $B$, the Smith data, the constant $K$, the scales $t_m$. Once the transfer data are fixed, increasing $m$ until the ratio is below $\varepsilon$ terminates by Corollary 15 if $|\det B|<2\varepsilon$. The benchmark description uses "ineffective" for the absence of a witness-size bound in terms of $\varepsilon$ in the proof as presented [AB26, Appendix B.1].

## 11. Related work

Maltby's construction lowers the ratio strictly at each step [Maltby97], and a strictly decreasing sequence can have a positive limit. † Repeating a seed of $n$ positive integers with total $\tau$ in radix $\tau+1$ never lowers the ratio. Each further copy multiplies it by $(\tau+1)/2^n$, and $\tau+1\ge2^n$ because the $2^n$ subset sums of the seed lie between $0$ and $\tau$. Doubling a set and adjoining $1$ leaves the ratio unchanged (Section 10). Lunnon's Lemma 8.1 is the corresponding step in his generalized Conway–Guy construction, where it acts on a generating sequence and not on a finite set [Lunnon88, Lemma 8.1 and Corollary 8.2].

Aliev's bound for sum-distinct sets starts from the lattice of integer points orthogonal to a given vector and tests it in the cube that contains it [Aliev08, §§4–5 and Corollary 1]. Schinzel's generalized hexagon is cut out by bounds on the coordinates and on one linear combination of them [Schinzel02, Corollary 3]. Aliev and Henk obtain such a linear inequality by projecting a section of the cube and solving for the omitted coordinate [AH23, proof of Theorem 6.6 and (37)]. For the zero-sum hyperplane the omitted coordinate is minus the sum of the others, as in Definition 8.

Cambie, Gao, Kim and Liu prove lower bounds of order $2^n$ for sets of $n$ positive integers whose subset sums are distinct modulo $2^n+t$, for a range of $t$ [CGKL25, Theorems 1.2 and 1.4]. Distinctness modulo an integer is a different condition, and it plays no part here.

## 12. Formal verification

### The file

Epoch AI credited the GPT-6 Astra disproof in its announcement of the FrontierMath Erdős project [Epoch26]. The formal proof is the file `Erdos1/Resolutions/Erdos1_219usd_38h.lean` in the repository github.com/tadamcz/erdos1 at commit `4b1b079a` (full hash `4b1b079aca49e7fea8ff47cc5a4e95af8285b168`). It has 2,427 lines and SHA-256 `b99ae0ce768fd02ee21c05f1392e9f6ab01988fbca9d2d359a4c51fd5e345107`. The repository pins Lean v4.28.0 and Mathlib v4.28.0 (revision `8f9d9cff6bd728b17a24e163c9402775d9e6a365`). The file's only import is Mathlib.

### The statement

The final theorem is

    theorem Erdos1.erdos_1.disproof : ¬ (∃ C > (0 : ℝ), ∀ (N : ℕ) (A : Finset ℕ)
        (_ : Erdos1.IsSumDistinctSet A N), N ≠ 0 → C * 2 ^ A.card < N)

where `IsSumDistinctSet A N` means that $A\subseteq\{1,\ldots,N\}$ and that the map from subsets of $A$ to their sums is injective. This is Theorem 1 and negates the pinned Formal Conjectures statement with the same definition [FC].

In the repository, `Challenge.lean` holds the definition and the statement with its proof left as `sorry`. That file is the specification. `Solution.lean` imports the module that proves it.

### What the repository checks

The benchmark checked that the statement proved by the model matched the challenge, using Comparator [AB26, §3.3]. The repository documents the mechanical edits made to package the model output as a Lean module. The verification script configures it to replay the proof with NanoDa, an independent Lean kernel implementation, on the primary module [Repository, "Edits relative to the benchmark output" and "Verification"; NanoDa configuration]. Section 13 records separate source re-elaborations and numerical checks.

### What is not in Lean

Material marked † is not in the Lean file. That covers Corollaries 2 and 15, every example and counterexample, Sections 8 to 10, the factor-of-two refinements after Propositions 7 and 18, the packing bound and the Euclidean covolume in Section 4, and the critical-determinant and Siegel-constant bounds in Section 2. Appendix B lists further points where the wording of this text and the exact Lean statements differ.

## 13. How this text was produced

An automated process generated version 1 from the Lean file named in Section 12. The writing step used OpenAI's GPT-6.2 Sol through Codex. Other steps used GPT-6.2 Astra and GPT-6.1 Terra through Codex. The writer received Lean excerpts and related-work notes. Later steps assembled examples and checked citations against the literature. The revision log records those steps.

Seven AI review reports followed. Anthropic's Claude Fable wrote a mathematical verification and a referee report. OpenAI's GPT-6.2 Astra, GPT-6.2 Sol and GPT-6.1 Terra wrote the other reports through Codex. A consolidated report merged the findings, and Louis P. Slothouber ruled on credit, scope and release. Claude Fable wrote version 2 from version 1, the reports and those rulings.

Version 2 adds the front matter, the overview, Corollaries 2 and 15, the worked example and Sections 9 to 13. It puts the binary blocks and the transfer before the gadget and moves the Lean concordance to Appendix B. A script compared version 1's numbered statements with the corresponding statements in version 2. A second comparison checked the fact-check edits against the writer's version 2. The fact-check also fetched attribution and literature sources and recomputed the new examples. In a final pass, a script checked all 26 numbered statements against the preceding text byte for byte.

### Other accounts of the disproof

The exposition makes no novelty or priority claim. By Louis P. Slothouber's decision, the drafting method excludes the other accounts of the disproof. For the Introduction's update, the text uses third-party records and public summaries. We did not read the original problem page, sketch or write-ups for this update. Readers can consult Bloom's problem page and sketch, the unsigned explanation it links to, Alexeev's two write-ups, and Toledo's draft. The links to the sketch and to Alexeev's write-ups are collected in Plasma AI's third-party record. The benchmark paper also points to Bloom's sketch [EP1; Record, Bloom claim, PDF entry and Alexeev claim; AB26, Appendix B.1; Toledo].

### Checks of the proof and examples

AI reviewers separately elaborated the pinned proof from source and queried the final theorem's axioms. The runs reported exactly `propext`, `Classical.choice` and `Quot.sound`. A copy with the seed height changed from $3/2$ to $2$ failed to elaborate. The verification reports also record the source hash and the comparison with Formal Conjectures. Section 12 describes the repository's separate Comparator/NanoDa check.

The worked examples were checked in exact arithmetic. For the cycle strip test, the bound $|v_i|<2$ reduces the integral tail to entries in $\{-1,0,1\}$. For each tail, the strict row inequalities give an open interval of possible anchor coordinates. Translating the interval by the tail sum tests the strip inequality for all rational anchor inputs. The adversarial check used this method for cycle lengths $2$ through $8$. Other reported checks include the composite and the subset sums in Section 8.

### Reporting errors

Report errors in the `erdos-1` folder of the results repository or by email to lpslot@me.com. [Results repository](../../../README.md)

## 14. Conclusion

Erdős's question has a negative answer. For every $\varepsilon>0$ there are arbitrarily large sum-distinct sets whose largest element is at most $\varepsilon\,2^n$, where $n$ is the size of the set, and with the parity step of Section 10 there is one of every sufficiently large size.
## Appendix A. Notation

| Symbol | Meaning |
|---|---|
| $\mathbb N,\mathbb Z,\mathbb Q,\mathbb R,\mathbb R_{>0}$ | Natural numbers including zero, integers, rationals, reals, positive reals |
| $[d]$ | The index set $\{0,\ldots,d-1\}$ |
| $\lvert A\rvert$, $\max A$ | Number of elements and largest element of a finite set $A$ |
| $f(n)$ | Least possible largest element of a sum-distinct set of $n$ positive integers |
| $C$, $\mathcal U(C)$ | A proposed constant, and the proposed bound with that constant (Section 1) |
| $N$ | Endpoint of the interval $\{1,\ldots,N\}$ containing $A$ |
| $\sigma(v)$ | Sum of the coordinates of $v$ |
| $c_n$, $\sigma_n$ | Maximum-norm Siegel constant and the sinc integral in Aliev's bound |
| $\lVert v\rVert_\infty$ | Supremum norm. A vector is short if its norm is less than one |
| $\lVert X\rVert_{\infty\to\infty}$ | Operator norm for the supremum norm, the largest absolute row sum |
| $\mathrm{Id}$, $e_i$, $X^{\mathsf T}$ | Identity matrix, unit vector, transpose |
| $m$, $Q$ | Binary block length, and the cutoff $Q=2^m$ |
| $d$, $r$ | Number of weights in Section 3. Rank of $B$, so that there are $r+1$ weights |
| $V$ | Largest set element in Section 1. Upper bound for the weights in Proposition 7 |
| $a$, $a(t)$, $a^{(m)}$ | Weight vector, as a function of the scale $t$, and at the scale $t_m$ |
| $c$ | An integer relation, $a\cdot c=0$ |
| $\beta$ | Array of signed binary digits in Lemma 4 |
| $L(B)$ | Lift, $L(B)z=(Bz,-\sigma(Bz))$ (Definition 8) |
| $K_r$ | The body $\{u\in\mathbb R^r:\lVert u\rVert_\infty<1,\ \lvert\sigma(u)\rvert<1\}$ |
| $\Delta(\mathcal B)$ | Critical determinant of the open body $\mathcal B$ (Section 2) |
| $\mathcal C(q)$, $\Lambda_r$, $w$ | Chain matrix, its matrix of links, and its weights (Proposition 9) |
| $\Phi_R$ | The shear $\Phi_R(v,\eta)=(Rv,\sigma(v)+\eta)$ |
| $D$, $P$, $W$, $s$ | Denominator of $B$ and Smith data, $DBW=P\operatorname{diag}(s)$ |
| $R$, $Y$, $E$ | $R=P^{-1}$, $Y=BW$, $E=\Phi_R^{-1}\Lambda_r$ |
| $M(t)$ | Matrix of relations of $a(t)$, equal to $Dt\,L(Y)-E$ |
| $K$, $u$ | Constant of Lemma 10. Real scale in Proposition 11, equal to $Dt_m$ in the transfer |
| $t$, $t_m$, $\ell$ | Integer scale, the scale $\lceil(2^m+K)/D\rceil$, and the limit of $t_m/2^m$ |
| $\delta$ | Limit of the normalized weights in Proposition 16 |
| $H$, $\alpha$, $h$ | Matrix, anchor and height of a gadget (Definition 19) |
| $G\circ F$, $x^*$, $y_i$ | Composite of parent $G$ and child $F$, the anchor column of $x$, and the input of child $i$ |
| $S_b$, $T_b(\theta)$, $T_b$, $U_b$, $H_b$ | Cyclic shift, $\mathrm{Id}+\theta S_b$, its value at $\theta=1/2$, the anchor shear, and the seed $T_bU_b$ |
| $b$, $k$ | Length of the cycle and depth of the iteration |
| $\gamma_b$ | Determinant $1+2^{-b}$ of the seed |
| $\kappa_{b,k}$ | $\sum_{j<k}b^j$, the number of copies of the seed in the iterate of depth $k$ |
| $\rho_{b,k}$ | $\gamma_b^{\kappa_{b,k}}/(3/2)^k$ |
| $\varepsilon$ | Target for the ratio |

The empty cases follow the usual conventions. Empty sums are zero, empty products and determinants are one, and the zero-dimensional vector has norm zero. In rank $r=0$ the chain has no columns, its single weight is $1$ with kernel zero, and the transfer returns the weight $1$ for every $m$. For $m=0$ or $d=0$ the digit arrays of Lemmas 4 and 5 are empty. The iterate of depth $0$ is the one-point gadget, with $\kappa_{b,0}=0$. Proposition 25(a) holds for every rational $h$, and for $h=0$ it gives $\det H=0$.

## Appendix B. Concordance with the Lean file

Line numbers refer to `Erdos1/Resolutions/Erdos1_219usd_38h.lean` at commit `4b1b079a`. A single number is the line on which the declaration starts. Names are in the namespace `ErdosCounter` unless they begin with `Erdos1`.

| This text | Content | Lean declarations and lines |
| --- | --- | --- |
| Theorem 1 | Disproof of the uniform bound | `Erdos1.erdos_1.disproof` 2419–2426. Definition of a sum-distinct set for $N$: `Erdos1.IsSumDistinctSet` 19–20. In the repository, `Challenge.lean` 42–54 holds the definition and the statement ending in `sorry`, and `Solution.lean` line 1 is the import |
| $\mathcal U(C)$ | The proposed bound for a fixed $C$ | `hC` 1004–1005, using `SumDistinct` 35. `UniformSubsetBound` 39–42 is $\exists C>0,\ \mathcal U(C)$ |
| Definition 3 | Relation-free below $Q$ | `RelationFree` 45 (natural weights), `IntegerRelationFree` 881 (integer weights), `IntegerRelationFree.toNat` 966 |
| Lemma 4 | Signed binary relations vanish | `binary_block_relation_zero` 109 (private); uses `binary_sum_abs_lt` 62, `binary_sum_eq_zero` 84 (private) |
| Lemma 5 | Indexed subset sums are distinct | `binary_block_sum_injective` 135 (private) |
| Proposition 6 | Binary block sets | `exists_binary_block_set` 158 |
| Proposition 7 | Bound from one block set | `uniform_relationFree_lower` 975 |
| Definition 8 | Lift and admissibility | `zeroSumLift` 488, `CubeAdmissible` 826, `cubeAdmissible_iff_norm` 832, `zeroSumLift_mulVec` 502 |
| Proposition 9 | The chain spans the integer kernel | `chainMatrix_tail_unit` 435, `chainMatrix_saturated` 465, `chainWeights_annihilate` 409; definitions `chainWeights` 342, `chainShift` 384, `chainMatrix` 388 |
| Lemma 10 | Relative error | `exists_perturbation_buffer` 609 |
| Proposition 11 | Buffered scale has no short relation | `integer_kernel_no_small_relation` 771 |
| Lemma 12 | Rounded scale | `binaryScale` 648, `binaryScale_buffer` 655, `binaryScale_limit` 663 |
| Lemma 13 | Common leading term | `transferWeights_limit` 708; definitions `snfShear` 493, `transferWeights` 560; uses `binaryScale_lower_power_limit` 692 |
| Proposition 14 | Transfer | `exists_integer_transfer_family` 886; uses `rational_matrix_integer_multiple` 297, `rational_integer_multiple_det` 318, `integer_mulVec_injective` 214, `integer_diagonalization` 225, `integer_positive_diagonalization` 274, `diagonalization_abs_det` 264, `snfUnshear` 498, `snfUnshear_mulVec` 520, `transferWeights_saturated` 580, `transferMatrix_affine` 592, `cubeAdmissible_integral_basis` 865 |
| Corollary 15 † | Ratio limit | none |
| Proposition 16 | Bound at the limit | `uniform_bound_le_transfer_limit` 1003 |
| Proposition 17 | Determinant lower bound, same constant | the proof of `lattice_lower_bound`, lines 1052–1059 |
| Proposition 18 | Determinant lower bound, exported form | the statement of `lattice_lower_bound`, lines 1049–1051 |
| Definition 19 | Gadget | `CubeGadget` 1402–1412; fields `height_pos` 1406 (G1), `det_pos` 1407 (G2), `sum_mulVec` 1408 (G3), `strip` 1409–1410 (G4), `admissible` 1411–1412 (G5) |
| Proposition 20 | Anchored odd cycle | `oddCycleGadget` 1728–1740, `det_cycleAnchorH` 1268, `oddCycleGadget_det` 1752; uses `det_cycleMatrix` 1183, `det_cycleMatrix_odd` 1201, `det_cycleAnchorU` 1229, `sum_cycleAnchorU_mulVec` 1673, `cycleB_short_coord_lt_two` 1475, `cycleB_strip` 1604, `cycleB_integral_short_eq_zero` 1621, `cycleAnchorH_strip` 1700, `cycleAnchorH_admissible` 1712 and the private lemmas `cycleShift_mulVec_zero` 1430, `cycleShift_mulVec_succ` 1442, `integral_ternary` 1492, `ternary_next_zero` 1500, `ternary_next_nonzero` 1506, `chain_zero` 1513, `chain_sum` 1523, `chain_alternates` 1558 |
| Proposition 21 | Short outputs bound the child anchors | `CubeGadget.composeMatrix_child_anchor_lt_one` 1925–1937 |
| Proposition 22 | Composition | `CubeGadget.compose` 1976, `CubeGadget.compose_det` 1997; uses `composeMatrix` 1787, `det_composeMatrix` 1839, `composeMatrix_sum_mulVec` 1914, `composeMatrix_strip` 1940, `composeMatrix_admissible` 1952 |
| Proposition 23 | Iteration | `CubeGadget.exists_iterate_fin_of_card_eq` 2232; definitions `leaf` 2072, `iterate` 2132, `reindex` 2020, `iterateFinOfCardEq` 2210 |
| Proposition 24 | Small determinant relative to height | `exists_odd_cycle_small_normalized_det` 1367, `cycleDet_eventually_lt_two` 1353, `cycleDet_pow_le_exp` 1337, `cycleDetExponent` 1287, `cycleDetExponent_lt_pow` 1318 |
| Proposition 25(a) | Determinant factor and lifted image | `gadgetMinor_det_mul_height` 2267, `gadgetMinor_mulVec_snoc` 2293 |
| Proposition 25(b) | The submatrix is admissible | `gadget_minor_of_sum_mulVec` 2312 |
| Proposition 25(c) | Submatrix of positive rank | `exists_gadget_minor` 2347 |
| Proposition 26 | No uniform bound | `no_uniform_subset_bound` 2389–2409 |

The file uses these Mathlib declarations, among others, at the lines shown: `Submodule.exists_smith_normal_form_of_rank_eq` (line 236, Smith normal form), `ContinuousLinearMap.le_opNorm` (629, operator norm), `tendsto_pow_const_mul_const_pow_of_lt_one` (1358, a power times a geometric sequence tends to zero), `Matrix.det_blockDiagonal` (1801) and `Matrix.det_fromBlocks_zero₂₁` (1836, block determinants).

The parts of the file, with the line ranges of their declarations:

| Lines | Content |
|---|---|
| 19–47 | Definitions of sum-distinct sets, the proposed bound and relation-free vectors |
| 62–198 | Binary blocks |
| 214–325 | Integer diagonalization and clearing of denominators |
| 342–484 | Chain weights, chain matrix and its kernel |
| 488–603 | Lift, shears and the affine identity for the transfer matrix |
| 609–742 | Perturbation constant, rounded scale and limits |
| 746–808 | Lift identities and the cutoff |
| 826–962 | Admissibility and the transfer family |
| 966–1059 | Lower bounds from a uniform bound |
| 1076–1270 | Cycle matrices and their determinants (the determinant formulas are at 1183–1209) |
| 1287–1390 | The exponent $\kappa_{b,k}$ and the choice of depth and length |
| 1402–1412 | The gadget structure |
| 1430–1754 | Conditions for the odd cycle (the ternary-entry and alternating-run lemmas are at 1492–1577, the gadget at 1728–1740) |
| 1777–2011 | Composition (sum identity, strip, gap and the composite gadget are at 1914–1999) |
| 2015–2237 | Reindexing and iteration |
| 2259–2379 | Deleting the anchor |
| 2389–2409, 2419–2426 | The final contradiction and the theorem in the benchmark's form |

### Where the text and the Lean statements differ

1. *Theorem 1 and Proposition 26.* Lean states the hypotheses on $A$ once as a pair (`IsSumDistinctSet`, in the final theorem) and once as two separate hypotheses (`UniformSubsetBound`). The final theorem unpacks the pair and applies `no_uniform_subset_bound`. The text's $\mathcal U(C)$ fixes $C$, as in the hypothesis `hC` of `uniform_bound_le_transfer_limit` (1004–1005). The declaration `UniformSubsetBound` (39–42) binds $C>0$ existentially, and Proposition 26 negates that existential statement.
2. *Definition 3.* Lean has the definition twice, for natural and for integer weights, and `IntegerRelationFree.toNat` passes from integer to natural weights when the weights are nonnegative.
3. *Definition 8.* Lean's `CubeAdmissible` is stated coordinate by coordinate. `cubeAdmissible_iff_norm` gives the form with the norm of the lift.
4. *Proposition 9.* The Lean statement `chainMatrix_tail_unit` says that the determinant of the tail is a unit. Its value $(-1)^r$ is computed inside the Lean proof (lines 450–461) and is not part of the exported statement.
5. *Lemma 12.* Lean uses the ceiling with values in the natural numbers. It agrees with the integer ceiling here because the argument is positive.
6. *Proposition 14.* Lean takes $D=d_0^2$ for a nonzero common denominator $d_0$ of the entries (line 306). Any positive integer $D$ with $DB$ integral serves.
7. *Propositions 7, 16, 17.* Lean discards the factor of two in the largest element (lines 975–1000) and proves $C\le|\det B|$. The sharper forms marked † in the text are not in Lean.
8. *Propositions 17 and 18.* Lean's `lattice_lower_bound` has the statement of Proposition 18. Its proof chooses the constant $C$ of the hypothesis, which is Proposition 17. The Lean proof of `no_uniform_subset_bound` takes the constant given by Proposition 18 (line 2391) and applies Proposition 24 with that constant as $\varepsilon$ (line 2392). Section 7 applies Proposition 17 with the original $C$.
9. *Proposition 20.* The size estimate $|v_i|<2$ for a short output is `cycleB_short_coord_lt_two`. The Lean strip lemma `cycleB_strip` holds for every $b\ge1$ and does not assume that $b$ is odd, as the text remarks.
10. *Proposition 23.* Lean first defines the iterate on a product index type (`iterate`) and then transports it to the index set $[b^k]$ (`iterateFinOfCardEq`). The one-point gadget is `leaf`.
11. *Proposition 24.* Lean takes the specific odd number $b=2(b_0+1)+1$ (line 1376). The text takes any odd $b\ge\max(3,b_0)$.
12. *Proposition 25.* Lean calls the submatrix a minor in its names. It is the submatrix of $H$ on the first $r$ rows and columns.

## References

### The proof and its record

- [AB26] Tom Adamczewski and Thomas F. Bloom. *FrontierMath Erdős*. arXiv:2609.25050, 2026. https://arxiv.org/abs/2609.25050
- [Repository] Lean proof of the disproof of Erdős problem 1 at commit `4b1b079a`. [Repository](https://github.com/tadamcz/erdos1/tree/4b1b079a), [README](https://raw.githubusercontent.com/tadamcz/erdos1/4b1b079a/README.md), [primary module](https://github.com/tadamcz/erdos1/blob/4b1b079a/Erdos1/Resolutions/Erdos1_219usd_38h.lean).
- [EP1] Erdős problem 1, public record. https://www.erdosproblems.com/1
- [FC] Google DeepMind, Formal Conjectures. [`FormalConjectures/ErdosProblems/1.lean` at `488aade2`](https://github.com/google-deepmind/formal-conjectures/blob/488aade228ec37880b8fec178c173c07d279bb53/FormalConjectures/ErdosProblems/1.lean).
- [Epoch26] Epoch AI. Announcement of FrontierMath Erdős, 1 September 2026. https://epoch.ai/latest/announcing-frontiermath-erdos
- [Record] Plasma AI, erdosproblems.ai. [Problem entry](https://erdosproblems.ai/wiki/problems/additive_combinatorics/E0001), [Bloom claim](https://erdosproblems.ai/wiki/problems/additive_combinatorics/E0001/claims/2026_09_03_adamczewski), [PDF entry](https://erdosproblems.ai/wiki/library/additive_combinatorics/adamczewski_2026_erdos1), [Alexeev claim](https://erdosproblems.ai/wiki/problems/additive_combinatorics/E0001/claims/2026_09_15_alexeev).
- [Toledo] Carlos Toledo. *Explicit sum-distinct sets below Bohman's constant: the Erdős problem #1 disproof made effective*. September 2026, v0.3 dated 19 October 2026. [Draft](https://carlostoledo.co/paper/erdos1-explicit.pdf).
- [Toledo listing] Carlos Toledo. [Public draft and certificate listing](https://carlostoledo.co/papers/index.html) and [verification status](https://carlostoledo.co/reports/ai-math-claims.html).
- [Notik26] Esther Notik. *Positive Dual Certificates for Real Separated Subset Sums: Chamber Optimality of the Conway–Guy and Bohman Sets, and Exact Values up to Eight*. [Preprint, introduction](https://borowiecki.dev/pdf/2611.17360).
- [NanoDa configuration] [`comparator.json`](https://raw.githubusercontent.com/tadamcz/erdos1/4b1b079a/comparator.json) and [`scripts/verify-comparator.sh`](https://raw.githubusercontent.com/tadamcz/erdos1/4b1b079a/scripts/verify-comparator.sh) at `4b1b079a`.

### Mathematical literature

- [Aliev08] Iskander Aliev. *Siegel's lemma and sum-distinct sets*. Discrete & Computational Geometry 39 (2008), 59–66. https://doi.org/10.1007/s00454-008-9059-9. arXiv:math/0503115. https://arxiv.org/pdf/math/0503115
- [AG06] Iskander Aliev and Peter M. Gruber. *Best simultaneous Diophantine approximations under a constraint on the denominator*. Contributions to Discrete Mathematics 1 (2006), no. 1, 29–46. https://cdm.ucalgary.ca/article/download/61911/46644/176578
- [AH23] Iskander Aliev and Martin Henk. *Minkowski's successive minima in convex and discrete geometry*. Communications in Mathematics 31 (2023), no. 2, 35–59. https://cm.episciences.org/11331/pdf
- [BV83] Enrico Bombieri and Jeffrey D. Vaaler. *On Siegel's lemma*. Inventiones Mathematicae 73 (1983), 11–32. https://doi.org/10.1007/BF01393823
- [Bohman96] Tom Bohman. *A sum packing problem of Erdős and the Conway–Guy sequence*. Proceedings of the American Mathematical Society 124 (1996), no. 12, 3627–3636. https://doi.org/10.1090/S0002-9939-96-03653-2
- [Bohman98] Tom Bohman. *A construction for sets of integers with distinct subset sums*. The Electronic Journal of Combinatorics 5 (1998), no. 1, R3. Published online in 1997. https://www.combinatorics.org/ojs/index.php/eljc/article/view/v5i1r3
- [CGKL25] Stijn Cambie, Jun Gao, Younjin Kim and Hong Liu. *The Erdős distinct subset sums problem in a modular setting*. Acta Arithmetica 217 (2025), no. 4, 295–307. https://doi.org/10.4064/aa231107-13-9. arXiv:2308.03748. https://arxiv.org/pdf/2308.03748
- [CaSt13] Antonio Campello and João Strapasson. *On sequences of projections of the cubic lattice*. Computational and Applied Mathematics 32 (2013), no. 1, 57–69. arXiv:1110.2995. https://arxiv.org/pdf/1110.2995
- [ChSc91] S. Chaładus and A. Schinzel. *A decomposition of integer vectors. II*. Pliska Studia Mathematica Bulgarica 11 (1991), 15–23. https://www.math.bas.bg/pliska/Pliska-11/Pliska-11-1991-015-023.pdf
- [dB56] N. G. de Bruijn. *On number systems*. Nieuw Archief voor Wiskunde, third series, 4 (1956), 15–17. Bibliographic details in [Nathanson14], reference 4.
- [DFX21] Quentin Dubroff, Jacob Fox and Max Wenqiang Xu. *A note on the Erdős distinct subset sums problem*. SIAM Journal on Discrete Mathematics 35 (2021), no. 1, 322–324. https://doi.org/10.1137/20M1385883. arXiv:2006.12988. https://arxiv.org/abs/2006.12988
- [Erdős56] Paul Erdős. *Problems and results in additive number theory*. Colloque sur la Théorie des Nombres (Bruxelles, 1955), G. Thone and Masson (1956), 127–137. https://users.renyi.hu/~p_erdos/1956-17.pdf
- [Lunnon88] W. F. Lunnon. *Integer sets with distinct subset-sums*. Mathematics of Computation 50 (1988), no. 181, 297–320. https://doi.org/10.1090/S0025-5718-1988-0917837-5
- [Maltby97] Roy Maltby. *Bigger and better subset-sum-distinct sets*. Mathematika 44 (1997), no. 1, 56–60. https://doi.org/10.1112/S0025579300011979
- [Nathanson14] Melvyn B. Nathanson. *Additive systems and a theorem of de Bruijn*. The American Mathematical Monthly 121 (2014), 5–17. arXiv:1301.6208. https://arxiv.org/pdf/1301.6208
- [Schinzel02] Andrzej Schinzel. *A property of polynomials with an application to Siegel's lemma*. Monatshefte für Mathematik 137 (2002), 239–251. https://doi.org/10.1007/s00605-002-0491-2. Preprint ESI 1160: https://www.esi.ac.at/preprints/esi1160.pdf
- [Smith1861] Henry J. Stephen Smith. *On systems of linear indeterminate equations and congruences*. Philosophical Transactions of the Royal Society of London 151 (1861), 293–326. https://upload.wikimedia.org/wikipedia/commons/5/56/On_Systems_of_Linear_Indeterminate_Equations_and_Congruences_%28IA_jstor-108738%29.pdf
- [SVC10] N. J. A. Sloane, Vinay A. Vaishampayan and Sueli I. R. Costa. *The lifting construction: a general solution for the fat strut problem*. IEEE International Symposium on Information Theory (2010), 1037–1041. [Proceedings record](https://dblp.org/db/conf/isit/isit2010.html#SloaneVC10). Author version, whose title page lists the authors as Vaishampayan, Sloane and Costa: https://neilsloane.com/doc/main_fat_strut.pdf
- [SVC11] N. J. A. Sloane, Vinay A. Vaishampayan and Sueli I. R. Costa. *A note on projecting the cubic lattice*. Discrete & Computational Geometry 46 (2011), no. 3, 472–478. https://doi.org/10.1007/s00454-010-9280-1. https://neilsloane.com/doc/FATS.pdf
- [Stanley16] Richard P. Stanley. *Smith normal form in combinatorics*. Journal of Combinatorial Theory, Series A, 2016. arXiv:1602.00166. https://arxiv.org/pdf/1602.00166
- [Steinerberger23] Stefan Steinerberger. *Some remarks on the Erdős distinct subset sums problem*. International Journal of Number Theory, 2023. arXiv:2208.12182. https://arxiv.org/pdf/2208.12182
- [TV09] Terence Tao and Van H. Vu. *Inverse Littlewood-Offord theorems and the condition number of random discrete matrices*. Annals of Mathematics 169 (2009), no. 2, 595–632. https://annals.math.princeton.edu/wp-content/uploads/annals-v169-n2-p06.pdf

- [Elkies86] N. D. Elkies. *An improved lower bound on the greatest element of a sum-distinct set of fixed order*. Journal of Combinatorial Theory, Series A 41 (1986), 89–94. [Author's publication list, item 2](https://people.math.harvard.edu/~elkies/math_pubs.html)
- [Guy82] R. K. Guy. *Sets of integers whose subsets have distinct sums*. Annals of Discrete Mathematics 12 (1982), 141–154. https://www.math.u-bordeaux.fr/~ybilu/various/subset_sums.pdf
- [Bae96] Jaegug Bae. *On subset-sum-distinct sequences*. In *Analytic Number Theory*, vol. 1, Birkhäuser Boston (1996), 31–37. https://link.springer.com/chapter/10.1007/978-1-4612-4086-0_3
