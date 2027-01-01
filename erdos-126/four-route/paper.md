# Four Lean proofs of Erdős problem #126

> **Exposition only.** The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

**Generation and review:** OpenAI GPT-6.2 Sol drafted and revised the text. GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra and Claude Fable 5.2 reviewed it. Claude Opus 5.5 coordinated the work. No human edited the text. Send error reports to <lpslot@me.com>.

## Abstract

For a finite set $A$ of nonnegative integers, count a prime if it divides $a+b$ for at least one pair of distinct elements $a,b\in A$. Let $f(n)$ be the minimum of this count over all $n$-element sets. The classical lower bound is logarithmic. This exposition presents four machine-found Lean proofs that $f(n)/\log n\to+\infty$, answering Erdős's question. The strongest of the four bounds is $f(n)\ge\sqrt{(n-2)/3}$ for $n\ge2$, obtained by comparing the mass and trace of signed prime-power kernels with a two-copy matching. Pruning nested residue blocks and packing weighted sign vectors give the archived eighth-root bound. A gcd-distance estimate and a height comparison give a fifth-root bound. Normalized Cauchy minors and a cover at two anchors give a cube-root bound. The opposition kernel used in the first two proofs has entries equal to the logarithms of the reduced denominators in the cubic proof.

## Introduction

Write $r(A)$ for the number of sum primes. In 1934, Erdős and Turán proved that a positive set with sums supported on $k\ge1$ given primes has at most $3\cdot2^{k-1}-1$ elements. Erdős problem #126 asks whether $f(n)/\log n\to+\infty$. The quadratic bound answers this later question. If $n(k)$ is the largest size of a positive set whose sums use at most $k$ primes, the matching theorem in Part II gives $n(k)\le3k^2$ for $k\ge1$. In the other direction, $\{1,\ldots,n\}$ has every distinct-pair sum at most $2n-1$, so $f(n)\le\pi(2n-1)$ for $n\ge1$, where $\pi$ counts primes. The prime number theorem gives $f(n)\ll n/\log n$. Improving the square-root lower bound to the scale Erdős and Turán expected on p. 609 remains open. They suggested $n(k)=O_\varepsilon(k^{1+\varepsilon})$ for every $\varepsilon>0$, which would give $f(n)\gg_\varepsilon n^{1-\varepsilon}$ for every $\varepsilon>0$ by inversion and removal of zero. [Erdős–Turán, p. 609][et-lemma] · [Problem #126][bloom]

Sums with two fixed anchors alone cannot give a uniform bound polynomial in $r$. For distinct anchors $u,v$, the translates $X=x+u$ and $Y=x+v$ satisfy $X-Y=u-v$. Erdős, Stewart and Tijdeman construct shifts for which the number of positive solutions supported on the first $r$ primes grows faster than every fixed power of $r$. For a shift $k>0$, take $u=k+1$ and $v=1$, and recover $x=Y-1$, discarding at most three solutions with $x=0,u,v$. The remaining solutions meet the two translate conditions. The cubic proof also uses denominators between points in the same ball. [Erdős–Stewart–Tijdeman, Theorem 3][est-three]

The square-root, eighth-root and fifth-root proofs compare prime valuations of sums and differences. The square-root and eighth-root proofs use a common opposition kernel $O$, which counts the excess valuation of a sum after a baseline is removed. Its entry for a set of distinct positive inputs $a_i$ is
$$
O(i,j)=\log\operatorname{den}\!\left(\frac{2a_i}{a_i+a_j}\right),
$$
where $\operatorname{den}$ is the positive denominator in lowest terms. Matching and pruning use the quadratic form of $O$. The cubic proof uses the individual prime powers in those denominators. Part V proves the identity and checks that the arithmetic families built for pruning also satisfy the hypotheses of the square-root matching theorem H8. The fifth-root proof uses a positive semidefinite difference-minus-sum form to control gcd distance.

Part II gives the strongest of the four bounds. Part IV is the shortest route and can be read on its own. Parts III.A and III.B develop pruning and height recovery, respectively.

The archive attributes the four Lean resolutions to a pre-release OpenAI GPT-6 Astra used in FrontierMath Erdős, the Epoch AI benchmark developed by Tom Adamczewski and Thomas F. Bloom. The formal statement comes from Google DeepMind's Formal Conjectures. The draft was prepared independently of existing accounts of these four proofs, including the OpenWitness write-up of the cubic proof. In a separate claim posted on 4 September 2026, JohnVictor36 reported a Lean proof of $|A|\le13r^2$ for $|A|>2$. The claim remains unverified here. [Benchmark paper][ab] · [Two-copy account][twocopy] · [OpenWitness][ow] · [Epoch AI][epoch] · [Lean archive][archive] · [Formal Conjectures][fc] · [JohnVictor36 claim][johnvictor]

Part II reuses H1–H8, Theorems 1–2 and Corollary 3 from the released square-root exposition. Part III reuses E1–E9 and F1–F20 from the released eighth-root and fifth-root expositions. All three sources are version 2. The reuse ledger identifies each statement and its source lines. [Square root][half-v2] · [Eighth root][eighth-v2] · [Fifth root][fifth-v2] · [Reuse ledger](REUSE.md)

## Part I. The problem and the signed kernels

### Prime support and the extremal function

For a finite $A\subseteq\mathbb N=\{0,1,\ldots\}$ define
$$
\Pi(A)=\prod_{(a,b)\in A\times A,\ a\ne b}(a+b),\qquad
S(A)=\operatorname{primes}(\Pi(A)),\qquad r(A)=|S(A)|.
$$
The product is positive because a pair of distinct nonnegative integers has positive sum. An empty product is one. Passing to unordered pairs gives the same prime support. The set $A_+=A\setminus\{0\}$ has at least $|A|-1$ elements, and every factor in $\Pi(A_+)$ also occurs in $\Pi(A)$.

Let $f(n)=\min_{|A|=n}r(A)$, with the minimum over finite subsets of $\mathbb N$. There are sets of every size $n$, including $n=0$, so the nonempty set of prime counts has a least element. Hence $f(n)$ is exactly the greatest element of Lean's set $\mathcal M_n=\{m\in\mathbb N:m\le r(A)\text{ for all } A\subseteq\mathbb N\text{ of size }n\}$.

With $r=r(A)$, the four resolutions give the following finite-set bounds.

| Route | Upper bound on set size |
|---|---:|
| Square root | $3r^2+2$ |
| Eighth root | $1024(r+1)^8+1$ |
| Fifth root | $65(r+1)^5$ |
| Cube root | $16+8r^3$ |

The calculation in E8 also gives $|A|\le324(r+1)^6+1$ after restoring zero. This sixth-power estimate is a calculation in the exposition. The Lean theorem gives the eighth-power bound in the table. [Pruning estimate](#kernels-and-packing)

Apply any row to a set attaining $f(n)$ to get $n\le c(f(n)+1)^d+c_0$ for fixed constants $c>0,d>0,c_0\ge0$. For a fixed real $K\ge0$, the inequality $f(n)\le K\log n$ would then give $n\le c((K+1)\log n)^d+c_0$ once $\log n\ge1$. Since $(\log n)^d/n\to0$, this is impossible for all sufficiently large $n$. Thus $f(n)/\log n\to+\infty$.

### Unit signs, valuations and quadratic forms

When a prime power divides a sum, the two summands have opposite residues modulo that power. When it divides a difference, the residues agree.

For a prime $p$ write $v_p(x)$ for the exponent of $p$ in a nonzero integer $x$ and $u_p(a)=a/p^{v_p(a)}$ for the unit part of a positive integer. Put $\epsilon_p=v_p(2)$. Use modulus $q_p=p$ for odd $p$ and $q_2=4$. Give $a$ sign $\sigma_p(a)=+1$ if the least residue of $u_p(a)$ modulo $q_p$ is below $q_p/2$, and $-1$ otherwise. Negation exchanges the two halves of the unit residues, including the two odd classes modulo $4$. This is the odd-prime residue split used in the halving lemma of Erdős and Turán. [Erdős–Turán, §§2–3][et-halves]

If $v_p(a)\ne v_p(b)$, both $a+b$ and the nonzero difference have the smaller valuation. For equal valuation $s$, factor out $p^s$. A sum of equal-sign units has valuation $\epsilon_p$. A nonzero difference of units always has valuation at least $\epsilon_p$, and it has exactly that valuation when the signs differ.

This gives a sign-vector count. If distinct positive integers $a,b\in A$ have equal signs at every prime in $S(A)$, then each prime power in $a+b$ divides both $2a$ and $2b$, by the valuation rules just given. Thus $a+b$ divides $2\gcd(a,b)<a+b$, a contradiction. The sign vectors are distinct, so a positive set has size at most $2^{r(A)}$. Applying the count after erasing zero from a set attaining $f(n)$ gives $n\le 2^{f(n)}+1$. Erdős and Surányi give the same numerical bound using a three-number argument at $2$. The eighth-root module proves the sign-vector count at lines 319–324, outside the dependency cone of its root theorem. [Erdős–Surányi, Ch. 6, Theorem 7][es] · [Sign-vector count in Lean][eighth-signs]

For a positive integer $x$, $\sum_{p\in S(A)}v_p(x)\log p\le\log x$. Equality holds for a distinct-pair sum, and the upper bound for a difference still holds when truncated at level $K$. Parts II and III.A subtract a common baseline from both counts. The remainder for the sum is opposition, and the remainder for the difference bounds agreement. For distinct positive inputs, $|a-b|<a+b$ makes agreement strictly smaller than opposition.

For a weighted family of blocks $E$ on $I$ with weights $w_E\ge0$, the kernel $U(i,j)=\sum_E w_E1_E(i)1_E(j)$ has nonnegative entries, where $1_E$ is the indicator of $E$. Its quadratic form is
$$
z^\top Uz=\sum_Ew_E\left(\sum_{i\in E}z_i\right)^2.
$$
Fix a sign map $\sigma:I\to\{\pm1\}$. The twist $V(i,j)=\sigma(i)\sigma(j)U(i,j)$ is positive semidefinite because $z^\top Vz=(\sigma z)^\top U(\sigma z)$, where $\sigma z$ is the coordinatewise product. Define agreement and opposition by
$$
R(i,j)=U(i,j)1\{\sigma(i)=\sigma(j)\},\qquad
O(i,j)=U(i,j)1\{\sigma(i)\ne\sigma(j)\}.
$$
Then $U=R+O$, $V=R-O$, and $O(i,i)=0$. A family is laminar if any two blocks are disjoint or nested, so the blocks containing a given point form a chain.

We call a symmetric kernel $K$ conditionally negative definite when $z^\top Kz\le0$ for $\sum_i z_i=0$. For positive real $a_i$, put $\xi_i=(a_i-1)/(a_i+1)$. The logarithm of the sum splits as
$$
\log(a_i+a_j)=\log(a_i+1)+\log(a_j+1)-\log 2+\log(1-\xi_i\xi_j).
$$
The first three terms give zero on zero-sum vectors. Since $|\xi_i|<1$ and the index set is finite, expansion of the last term and summation give
$$
\sum_{i,j}z_i z_j\log(1-\xi_i\xi_j)
=-\sum_{\nu\ge1}\frac1\nu\left(\sum_i z_i\xi_i^\nu\right)^2\le0.
$$
This last inequality holds on the full space. The log-sum matrix is conditionally negative definite. Subtracting a positive semidefinite kernel or a diagonal matrix with nonnegative entries preserves this property. H4 and E2 obtain conditional negative definiteness of opposition by those subtractions.

If $K(i,j)\le0$ for $i\ne j$, then
$$
z^\top Kz+|z|^\top K|z|\le 2\sum_i z_i^2 K(i,i).
$$
Indeed $z_i z_j+|z_i z_j|\ge0$ and the diagonal coefficient is $2z_i^2$. For a sign vector, $|z|=\mathbf1$. When $K$ has a nonnegative form on the full space, we may discard the absolute-value term. H5 and E3 use the resulting bound by the diagonal of the signed form.

## Part II. The square-root bound

### Residues, blocks and the baseline

Let $I$ be a finite index set, $(a_i)_{i\in I}$ positive integers, $S$ a finite set of primes, and $K$ a nonnegative integer. At prime $p\in S$ and level $1\le k\le K$, use the direct residue $\rho_i=a_i\bmod p^k$ in $\mathbb Z/p^k\mathbb Z$. A residue $c$ is self-opposite if $c=-c$. A sign map separates the residues if $\rho_i=-\rho_j$ and $\rho_i\ne-\rho_i$ imply that $i,j$ have opposite signs. Use the unit sign $\sigma_p$ of Part I at every level.

The family $\mathcal F_{p,k}$ consists of the full preimages $\{i:\rho_i\in\{c,-c\}\}$ of the two-element negation orbits for which both $c$ and $-c$ occur. Take each such block once at its level. Give it weight $\log p$ in $U_p$, counting it again if it occurs at another level. With signs $\sigma_p$, sum the agreement and opposition kernels over $S$ to obtain $R$ and $O$.

The baseline $B(i,j)$ counts common self-opposite levels, with weight $\log p$ at prime $p$.
$$
B(i,j)=\sum_{p\in S}(\log p)\sum_{k=1}^K
   1\{\rho_i=\rho_j,\ \rho_i=-\rho_i\}.
$$
Both indices must lie in the same self-opposite class at the given level. For instance, at $p=2$ the pair $1,3$ has the common self-opposite residue $1$ modulo $2$. Modulo $4$ the residues $1,3$ form a mixed orbit and have opposite signs. The two levels of divisibility of $1+3$ contribute $\log 2$ each, one to the baseline and the other to opposition. For the valuation comparison, take the $a_i$ distinct, let $S$ contain every prime dividing an off-diagonal sum, and choose $K\ge v_p(a_i+a_j)$ for every $p\in S$ and all $i,j$, including the diagonal.

In the source statements, $V$ and $\mathcal P$ denote $I$ and $S$. The signs $s_p$, matrices $M_p$ and cross matrix $C$ are $\sigma_p$, $U_p$ and $O$ here. The source's Section 2 refers to the definitions above together with H2. Its Section 3 refers to H3, and its proposition numbers refer to Part II.

### H1. One colour per prime
<!-- begin reused statement -->

> **Proposition 1 (colour separation).** Let p be a prime.
>
> (a) If a, b are positive integers with s_p(a) = s_p(b), then v_p(a+b) ≤ v_p(2a).
>
> (b) Let (a_i), i in V, be positive integers, let k ≥ 1, and let i, j be in V with ρ_i = −ρ_j and ρ_i ≠ −ρ_i in ℤ/p^kℤ. Then s_p(i) ≠ s_p(j).
<!-- end reused statement -->

If $v_p(a+b)>v_p(2a)$, the valuations of $a$ and $b$ must agree. The sum of their unit parts is then zero modulo $q_p$, so the signs differ by Part I. This proves (a). In (b), the residue conditions say $p^k\mid a_i+a_j$ and $p^k\nmid 2a_i$. Part (a) rules out equal signs.

### H2. Mixed orbit blocks

At a fixed prime and level, the statement writes $\mathcal F$ for the family $\mathcal F_{p,k}$.
<!-- begin reused statement -->

> **Proposition 2 (blocks).**
>
> (a) Every U in 𝓕 has at least two elements, every i in U satisfies ρ_i ≠ −ρ_i, and two different members of 𝓕 are disjoint.
>
> (b) If s separates ρ, then for all i, j in V
>
> Σ_{U ∈ 𝓕} 1_U(i) 1_U(j) 1{s(i) ≠ s(j)} = 1{ρ_i = −ρ_j and ρ_i ≠ −ρ_i},
>
> Σ_{U ∈ 𝓕} 1_U(i) 1_U(j) 1{s(i) = s(j)} ≤ 1{ρ_i = ρ_j and ρ_i ≠ −ρ_i}.
>
> (c) For positive integers a_i and levels k ≤ k′, every U in 𝓕_{p,k′} is disjoint from, or contained in, every member of 𝓕_{p,k}.
>
> (d) For any finite family of sets U_t (t in J) with weights w_t ≥ 0, the matrix M = Σ_t w_t 1_{U_t} 1_{U_t}^⊤ is symmetric, has non-negative entries, and satisfies z^⊤Mz = Σ_t w_t (Σ_{i ∈ U_t} z_i)² ≥ 0 for every real vector z. In particular this applies to each M_p.
<!-- end reused statement -->

Two distinct orbits are disjoint since equality up to sign is an equivalence relation. A mixed orbit has at least two points and no self-negative residues. For any separating sign map $s$, opposite residues have opposite signs. Two points of the same residue in a mixed orbit both have sign opposite to that of any point on the other side, so they have equal signs. Each point belongs to at most one block at the level. An opposite-residue pair as in (b) supplies its own mixed orbit. A same-residue pair contributes only if a point of the opposite residue exists. 

Reduction in modulus sends equal or opposite residues to equal or opposite residues. A higher-level block meeting a lower-level block therefore lies inside it, proving (c). The block-square formula of Part I gives (d).

### H3. Valuation comparison
<!-- begin reused statement -->

> **Proposition 3.** Let the a_i (i in V) be distinct positive integers, let 𝒫 be a set of primes containing every prime factor of a_i + a_j for all i ≠ j, and let K ≥ v_p(a_i + a_j) for all p in 𝒫 and all i, j, including i = j. Then:
>
> (a) C(i,j) + B(i,j) = log(a_i + a_j) for i ≠ j;
>
> (b) R(i,j) + B(i,j) ≤ log |a_i − a_j| for i ≠ j;
>
> (c) C(i,i) = 0 and B(i,i) ≤ log(2a_i) for every i;
>
> (d) R(i,j) < C(i,j) for i ≠ j.
<!-- end reused statement -->

At one level the condition $p^k\mid a_i+a_j$ splits into the non-self-negative opposition event and the self-negative event counted by this baseline. The condition $p^k\mid a_i-a_j$ splits into equality at a non-self-negative residue and equality at a self-negative residue. The former bounds the agreement indicator, which may vanish if the orbit has only one side. Summing and using the cutoff in the statement proves the sum equality and difference upper bound. The cutoff exists by finiteness. On the diagonal, opposition is zero and the baseline counts at most the valuation of $2a_i$ at each prime, giving the stated upper bound. Since $|a_i-a_j|<a_i+a_j$ for distinct positive inputs, subtracting the common baseline gives $R(i,j)<O(i,j)$.

### H4. Conditional negativity of opposition
<!-- begin reused statement -->

> **Proposition 4.**
>
> (a) If ξ_i is a real number in (−1, 1) for all i in V, then Σ_{i,j} z_i z_j log(1 − ξ_i ξ_j) ≤ 0 for every real vector z.
>
> (b) If all a_i > 0 are real, then the matrix log(a_i + a_j) is conditionally negative definite.
>
> (c) The baseline matrix B is positive semidefinite.
>
> (d) Under the hypotheses of Proposition 3, C is conditionally negative definite.
<!-- end reused statement -->

Parts (a) and (b) are the expansions in Part I. At each level the baseline is a sum of indicator outer products over the self-negative residue classes. Their weights $\log p$ are nonnegative, which proves (c). Put $L_{\log}(i,j)=\log(a_i+a_j)$ and let $\Delta_{\mathrm{diag}}$ be diagonal with entries $\log(2a_i)-B(i,i)\ge0$. H3 gives
$$O=L_{\log}-B-\Delta_{\mathrm{diag}}.$$
Subtracting the two nonnegative forms proves (d).

Write $S_O=\sum_{i,j}O(i,j)$ and $T=\sum_p\operatorname{tr}U_p$. H5 bounds $S_O$ by $rT$. To bound the trace, H6 assigns each $i$ a partner $\pi(i)\ne i$ with $U_p(i,\pi(i))=U_p(i,i)$, using each partner at most twice. H7 bounds the matched entries by a sum of contributions from their two endpoints.

In H5, the source writes $M_p=U_p$, $s_p=\sigma_p$, $C=O$ and $S_C=S_O$.

### H5. Signed mass and the trace
<!-- begin reused statement -->

> **Proposition 5.** Let V be a finite set, 𝒫 a finite set with r elements, and for each p in 𝒫 let M_p be a real V × V matrix with z^⊤M_p z ≥ 0 for all real z, and s_p a function from V to {+1, −1}. Define R and C as in Section 2 and suppose R(i,j) < C(i,j) for all i ≠ j. Then
>
> S_C = Σ_{i,j} C(i,j) ≤ r · T,  where T = Σ_{p ∈ 𝒫} tr M_p.
<!-- end reused statement -->

Put $V_p(i,j)=\sigma_p(i)\sigma_p(j)U_p(i,j)$ and $V_{\mathrm{sgn}}=\sum_p V_p=R-O$. For any $z$, the form of $V_p$ at $z$ is the form of $U_p$ at the entrywise product of $z$ and $\sigma_p$. Thus each $V_p$ has nonnegative form, and their sum has trace $T$. Let $\mu_p=\mathbf1^\top U_p\mathbf1$. The identity $\sum_p U_p=2O+V_{\mathrm{sgn}}$ gives $\sum_p\mu_p\ge2S_O$. For each $p$, testing $V_p$ on its own sign vector gives $\mu_p$. Adding the other nonnegative forms at that same vector bounds $\mu_p$ by $\sigma_p^\top V_{\mathrm{sgn}}\sigma_p$. The form estimate of Part I gives $\sigma_p^\top V_{\mathrm{sgn}}\sigma_p+\mathbf1^\top V_{\mathrm{sgn}}\mathbf1\le2T$. The second term is nonnegative. Summing gives $S_O\le rT$.

### H6. Two copies for the matching

In H6, $M$ is the unsigned kernel for one prime and $\eta(i)$ is the partner $\pi(i)$. The second component of the matching labels the two available copies.

<!-- begin reused statement -->

> **Proposition 6.** Let V have at least two elements, let (U_t), t in J, be a finite family of subsets of V, each with at least two elements, any two disjoint or nested, let w_t be real weights, and let M = Σ_t w_t 1_{U_t} 1_{U_t}^⊤. Then there is an injective map H from V to V × {1, 2}, written H(i) = (η(i), λ_i), such that for every i
>
> η(i) ≠ i  and  M(i, η(i)) = M(i, i).
<!-- end reused statement -->

For each $i$ choose the smallest block $W_i$ containing it. All blocks through $i$ contain $W_i$. If no block contains $i$, use $W_i=I$. Then its entire row in the kernel is zero. The sets $W_i$ are laminar and have at least two points. Give $i$ the candidates $(W_i\setminus\{i\})\times\{1,2\}$. For a source set $X$, write $Y=\bigcup_{i\in X}(W_i\setminus\{i\})$. For distinct $i,j\in X\setminus Y$, the sets $W_i,W_j$ are disjoint. Indeed, if $W_i\subseteq W_j$, then $i\in W_j\setminus\{j\}\subseteq Y$, and the reverse inclusion gives the analogous contradiction for $j$. Choosing a point in $W_i\setminus\{i\}$ for each $i\in X\setminus Y$ injects this set into $Y$. Thus $|X|\le2|Y|$, which verifies Hall's criterion for the candidate copies. [Hall, Theorem 1][hall]

An injective representative map $H_{\mathrm{match}}$ gives a partner $\pi(i)\ne i$ in $W_i$. Every block containing $i$ contains $\pi(i)$, so each block contributes equally to $U(i,i)$ and $U(i,\pi(i))$. Every index is a partner at most twice.

### H7. The centroid and the matched sum

In H7, $C=O$, $S_C=S_O$ and $\eta=\pi$. Conditional negative definiteness and the zero diagonal make $O$ a squared-distance matrix. To see this, let $P$ be the orthogonal projection onto the zero-sum subspace. Then $-POP/2$ is positive semidefinite and is the Gram matrix of vectors $x_i$ with centroid zero. The squared distance between $x_i$ and $x_j$ is $-\tfrac12(\mathbf e_i-\mathbf e_j)^\top O(\mathbf e_i-\mathbf e_j)=O(i,j)$.

The two tests below measure squared distance to the centroid and bound a matched entry in terms of its two endpoints. [Schoenberg][schoenberg35]

<!-- begin reused statement -->

> **Proposition 7.** Let V have n ≥ 1 elements and let C be a symmetric, conditionally negative definite V × V matrix with zero diagonal. Put S_C = Σ_{i,j} C(i,j).
>
> (a) There are numbers h_i ≥ 0 (i in V) with n² C(i,j) ≤ h_i + h_j for all i, j, and Σ_i h_i = n·S_C.
>
> (b) If H is an injective map from V to V × {1, 2}, with first component η, and D_i are real numbers with D_i ≤ C(i, η(i)), then n · Σ_i D_i ≤ 3 S_C.
<!-- end reused statement -->

Define $h_i=2n\sum_j O(i,j)-S_O$. In the distance representation this equals $2n^2\|x_i\|^2$. Algebraically, the zero-sum vector $n\mathbf e_i-\mathbf1$ has form $-h_i$ by symmetry and the zero diagonal. Thus $h_i\ge0$. The zero-sum vector $n(\mathbf e_i+\mathbf e_j)-2\mathbf1$ has form
$$
2n^2O(i,j)-4n\left(\sum_l O(i,l)+\sum_l O(j,l)\right)+4S_O\le0 .
$$
This gives $n^2O(i,j)\le h_i+h_j$. Summing the definition gives $\sum_i h_i=nS_O$. For a matching with at most two copies of each partner,
$$n^2\sum_i D_i\le\sum_i(h_i+h_{\pi(i)})\le3\sum_i h_i=3nS_O.$$
Divide by $n>0$.

### H8. Combining the bounds
<!-- begin reused statement -->

> **Proposition 8.** Let V be a finite set with n ≥ 2 elements and 𝒫 a finite set with r elements. For each p in 𝒫 let there be finitely many blocks U ⊆ V with weights w ≥ 0, each block with at least two elements, any two blocks *of the same p* disjoint or nested; let M_p = Σ w·1_U 1_U^⊤ be the corresponding matrix, and let s_p be a function from V to {+1, −1}. Form R and C as in Section 2. Suppose that C is conditionally negative definite and that R(i,j) < C(i,j) for all i ≠ j. Then n ≤ 3r².
<!-- end reused statement -->

The block kernels are positive semidefinite and entrywise nonnegative. Thus $O$ is symmetric and nonnegative with diagonal zero. As $n\ge2$, there is an off-diagonal entry with $O(i,j)>R(i,j)\ge0$ and hence $S_O>0$. Apply H6 separately for each prime. Off the diagonal, $U_p(i,j)\le O(i,j)$ because the entry is bounded by $O(i,j)$ if the signs differ and by $R(i,j)<O(i,j)$ if they agree. The matched entry equals the diagonal entry, so H7 gives $n\operatorname{tr} U_p\le3S_O$. Summing gives $nT\le3rS_O$. Together with H5 this gives $nS_O\le3r^2S_O$. Cancel the positive mass.

### H theorem 1
<!-- begin reused statement -->

> **Theorem 1 (quadratic bound).** For every finite set A of non-negative integers,
>
> card A ≤ 3 · ω(A)² + 2,
>
> where ω(A) is the number of distinct primes dividing the product of a + b over all ordered pairs of distinct a, b in A.
<!-- end reused statement -->

For $|A_+|\ge2$, apply H1–H8 to $A_+$ with $S=S(A)$ and a common cutoff bounding all the sum valuations, including the diagonal. We get $|A_+|\le3r(A)^2$ and $|A|\le3r(A)^2+1$. For $|A_+|\le1$ there are at most two elements in $A$, giving the claimed uniform constant.

### H theorem 2
<!-- begin reused statement -->

> **Theorem 2 (Erdős problem 126).** Let f be such that for every n ≥ 0, f(n) is the largest integer m with ω(A) ≥ m for every set A of n non-negative integers. Then f(n)/log n → ∞ as n → ∞.
<!-- end reused statement -->

### H corollary 3
<!-- begin reused statement -->

> **Corollary 3.** For every n ≥ 0, n ≤ 3·f(n)² + 2. Hence f(n) ≥ √((n − 2)/3) for all n ≥ 2.
<!-- end reused statement -->

Apply H theorem 1 to an attaining set for Corollary 3 and use the common limit argument of Part I for Theorem 2.

## Part III. Two signed prime-power energy routes

### III.A. The eighth-root bound

| From the square-root proof | In the eighth-root proof |
|---|---|
| Carried over | Unit signs, weighted bisigned blocks, a strictly negative signed sum off the diagonal, and the sum-log form on zero-sum vectors. |
| Replaced | Residue-negation orbits and the self-opposite baseline give way to oriented unit classes carrying the valuation as part of the label and to a gcd and parity baseline. |
| New | A bound on unsigned energy, pruning, a diameter estimate, and a degree-two polynomial test giving at most $4r$ weighted sign vectors. |

In this subsection $r=|S|$, $n=|I|$ and $q$ is a test vector. The quoted statements write $s$ for $r$, $N$ for $n$ and $T$ for the test subset $J$ in E5 and E7. Proposition numbers refer to the statements in III.A. The letters $U,V,R,O$ without a prime index denote sums of the one-prime kernels from Part I. In particular $V=R-O$. A laminar family with sign map $\sigma$ is two-coloured if every node contains both signs. Repeated occurrences of a node can be collected into its weight. For a single laminar family, $U(i,j)\le U(i,i)$ and
$$\min(U(x,i),U(x,j))\le U(i,j).$$
On the chain of nodes through $x$, the nodes also containing $i$ and those also containing $j$ form two terminal segments. One contains the other. Every node of the smaller segment contains $i,j$, and its total weight is the smaller of the two entries.

Let $L=\max_{i,j}O(i,j)$ on the original set. Pruning deletes vertices and marks some surviving pairs as forbidden. In the graph with those forbidden pairs as edges, an independent set consists of points whose mutual entries are all available for the approximation. With $B$ the diagonal of the sign Gram matrix and $\eta$ the summed approximation error, E5 gives $L\le4r(B+\eta)$ if the independent set has more than $2r$ vertices. It tests the maximizing pair in the original set, where $L$ is attained even if an endpoint has been deleted. Together with $16r^2\eta\le L$, this gives $B\ge2r\eta$ and $B>0$, as the packing test requires.

E3 gives an energy bound $2rL$ for each prime, and E4 gives a per-prime error $4rL/t$ at pruning threshold $t$. Summing over primes gives $\eta=4r^2L/t$, so $t=64(r+1)^4$ suffices for the diameter comparison. At most $rt$ vertices are deleted and each surviving vertex has at most $rt$ forbidden neighbours. A maximal independent set of at most $4r$ vertices covers the survivors together with its neighbours. The count in E8 is therefore at most $rt+4r(rt+1)$ in the pruning branch, of degree six in $r$. The bound stated in Lean uses the eighth power.

#### E1. Oriented unit classes

For positive integers $a,b$ the *base* is
$$\gamma_p(a,b)=\min(v_pa,v_pb)+\epsilon_p\,[v_pa=v_pb],$$
where $[\cdot]$ is $1$ if the condition holds and $0$ otherwise. It is the part of $v_p(a+b)$ that is present for every assignment of colours. The *excesses* are
$$\lambda_p(a,b)=v_p(a+b)-\gamma_p(a,b)\qquad\text{and, for }a\ne b,\qquad\mu_p(a,b)=v_p(|a-b|)-\gamma_p(a,b).$$
Both are non-negative.

<!-- begin reused statement -->

> **Proposition 1.** Let $I$ be a finite set, $a_i$ $(i\in I)$ positive integers, and $p$ a prime. There is a two-coloured laminar family $(\mathcal E_p,w_p,\sigma_p)$ on $I$, with $\sigma_p(i)=\sigma_p(a_i)$, such that:
> 1. for all $i,j\in I$: $\;O_p(i,j)=\lambda_p(a_i,a_j)\log p$;
> 2. for all $i,j\in I$ with $a_i\ne a_j$: $\;R_p(i,j)\le\mu_p(a_i,a_j)\log p$.
<!-- end reused statement -->

For an integer *depth* $\ell\ge1$ define the *label*
$$\tau_{p,\ell}(a)=\bigl(v_p(a),\;\sigma_p(a)\,u_p(a)\bmod p^{\ell+\epsilon_p}\bigr).$$
Equal labels at depth $\ell'$ imply equal labels at every depth $\ell\le\ell'$. The *class* of $i$ at depth $\ell$ is $Q_{p,\ell}(i)=\{j\in I:\tau_{p,\ell}(a_j)=\tau_{p,\ell}(a_i)\}$. A class at a greater depth is therefore contained in, or disjoint from, any class at a smaller depth.

Let $H_p=\max_{i\ne j}v_p(a_i+a_j)$, taken as $0$ if $|I|<2$. The nodes of $\mathcal E_p$ are the classes at depths $1\le\ell\le H_p$ that contain both colours. The weight of a node $E$ is $\log p$ times the number of depths $\ell\le H_p$ at which $E$ occurs as a class. The family is laminar because the classes refine one another, and it is two-coloured because only classes with both colours were kept.

$U_p(i,j)$ is $\log p$ times the number of depths $\ell\le H_p$ at which $i$ and $j$ share a class containing both colours. The cutoff covers every excess $\lambda_p(a_i,a_j)$.

Write $a=a_i$ and $b=a_j$. For opposition, suppose first that $\sigma_p(a)=\sigma_p(b)$. Then $O_p(i,j)=0$ by definition, and $\lambda_p(a,b)=0$ by the unit-sign rule. If $v_pa\ne v_pb$, then $v_p(a+b)$ is the smaller of the two valuations whatever the colours are. If the valuations are equal, the sum of the two $p$-free parts gains nothing beyond $\epsilon_p$, and this is where the equality of colours is used. The case $i=j$ is included.

Now suppose the colours differ. The labels of $a$ and $b$ agree at depth $\ell$ if and only if
$$v_pa=v_pb\qquad\text{and}\qquad u_p(a)\equiv-u_p(b)\pmod{p^{\ell+\epsilon_p}},$$
the second condition being $\sigma_p(a)u_p(a)\equiv\sigma_p(b)u_p(b)$ for opposite colours. When the valuations are equal, $v_p(a+b)=v_pa+v_p(u_p(a)+u_p(b))$ by factoring out the common power, so $\lambda_p(a,b)=v_p(u_p(a)+u_p(b))-\epsilon_p$ and the two conditions together read $\ell\le\lambda_p(a,b)$. When the valuations are unequal, the labels differ at every depth and $\lambda_p(a,b)=0$ by the unequal-valuation rule. In both cases the labels agree at depth $\ell$ exactly when $\ell\le\lambda_p(a,b)$. A class containing both $i$ and $j$ contains both colours, so $O_p(i,j)=U_p(i,j)$ is $\log p$ times the number of $\ell\le H_p$ with $\ell\le\lambda_p(a,b)$. As the colours differ we have $i\ne j$, hence $\lambda_p(a,b)\le v_p(a+b)\le H_p$, and the count is $\lambda_p(a,b)$.

For agreement take $a\ne b$. If the colours differ, $R_p(i,j)=0$ and $\mu_p(a,b)\ge0$. If the colours agree and $v_pa\ne v_pb$, the labels differ at every depth, so again $R_p(i,j)=0\le\mu_p(a,b)\log p$. If the colours agree and $v_pa=v_pb$, the orientation cancels, and sharing a label at depth $\ell$ means $u_p(a)\equiv u_p(b)\pmod{p^{\ell+\epsilon_p}}$. By factoring out the common power this gives $\ell\le v_p(u_p(a)-u_p(b))-\epsilon_p=\mu_p(a,b)$. So $R_p(i,j)$ is at most $\log p$ times the number of such depths, hence at most $\mu_p(a,b)\log p$.

#### E2. The signed sum and opposition

For positive integers $a,b$ define
$$\kappa(a,b)=\log(a+b)-\log\gcd(a,b)-[v_2a=v_2b]\,\log2 .$$

<!-- begin reused statement -->

> **Proposition 2.** Let $a_i$ $(i\in I)$ be distinct positive integers and $S$ a finite set of primes containing every prime divisor of every $a_i+a_j$ with $i\ne j$. Take the families of Proposition 1 for $p\in S$. Then:
> 1. for all $i\ne j$: $\;V(i,j)\le\log|a_i-a_j|-\log(a_i+a_j)<0$;
> 2. for all $i,j$: $\;O(i,j)=\kappa(a_i,a_j)$;
> 3. $O$ is conditionally negative definite.
<!-- end reused statement -->

For $i\ne j$, E1 gives
$$V_p(i,j)\le\bigl(\mu_p(a_i,a_j)-\lambda_p(a_i,a_j)\bigr)\log p
=\bigl(v_p(|a_i-a_j|)-v_p(a_i+a_j)\bigr)\log p.$$
Summing over $S$ accounts for all prime factors of $a_i+a_j$ and at most those of $|a_i-a_j|$. The strict inequality follows from $|a_i-a_j|<a_i+a_j$.

For the opposition identity with $i\ne j$, put $a=a_i$ and $b=a_j$. By E1, $O(i,j)=\log(a+b)-\sum_{p\in S}\gamma_p(a,b)\log p$. The base includes $v_p(\gcd(a,b))$ and an extra level at $2$ if $v_2(a)=v_2(b)$. Every prime in this base divides $a+b$, so the base sum is $\log\gcd(a,b)+[v_2(a)=v_2(b)]\log2$. On the diagonal $O(i,i)=0=\kappa(a_i,a_i)$ directly, even if $S$ omits primes of $2a_i$.

For conditional negativity, use the log-sum identity of Part I. The matrix $\log\gcd(a_i,a_j)$ is positive semidefinite. By unique factorization it is a sum of the indicator outer products of the sets $\{i:p^\ell\mid a_i\}$ with weights $\log p$, over all prime powers dividing some input. The parity term $[v_2a_i=v_2a_j]\log 2$ is likewise a sum of indicator outer products of the groups with fixed valuation at $2$. Since $O=\kappa$, subtracting these two forms gives $q^\top Oq\le0$ for $\sum_i q_i=0$.

#### E3. Energy on zero-sum vectors

<!-- begin reused statement -->

> **Proposition 3.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on a finite set $I$. Suppose that $V(i,j)\le0$ for all $i\ne j$, that $O$ is conditionally negative definite, and that $L$ is a real number with $O(i,j)\le L$ for all $i,j$. Then for every $p\in S$ and every $q\in\mathbb R^I$ with $\sum_iq_i=0$,
> $$q^\top U_pq\le 2sL\,\|q\|^2 .$$
<!-- end reused statement -->

For every $p$ and $i$ there is $j$ with $U_p(i,i)=O_p(i,j)$. If $i$ lies in some node of $\mathcal E_p$, let $E$ be the smallest such node. It contains a point $j$ of the other colour. Every node containing $i$ contains $E$, hence $j$. Therefore $U_p(i,j)=U_p(i,i)$, and as the colours differ this is $O_p(i,j)$. If $i$ lies in no node, then $U_p(i,i)=0$ and $j=i$ will do.

Consequently $U_p(i,i)\le L$, since $O_p(i,j)\le O(i,j)\le L$, and so
$$V(i,i)=\sum_{p\in S}U_p(i,i)\le rL .$$
The witness $j$ can depend on $p$. The factor $r$ comes from summing the individual diagonal bounds.

Let $\sum_iq_i=0$. Every $U_{p'}$ is positive semidefinite, so $q^\top U_pq\le q^\top Uq$. Next, $O=(U-V)/2$, the form is linear in the kernel, and conditional negativity gives $q^\top Oq\le0$. Hence
$$q^\top Uq\le q^\top Vq .$$

The matrix $V$ is positive semidefinite and its off-diagonal entries are non-positive. Add the forms at $q$ and at $|q|=(|q_i|)_i$. Off the diagonal each term is $(q_iq_j+|q_iq_j|)\,V(i,j)\le0$, so
$$q^\top Vq+|q|^\top V|q|\le 2\sum_iq_i^2\,V(i,i).$$
The form at $|q|$ is non-negative and may be dropped. The vector $|q|$ can have nonzero sum, so this step uses positive semidefiniteness on the full space.

Combining the three steps,
$$q^\top U_pq\le q^\top Uq\le q^\top Vq\le 2\sum_iq_i^2V(i,i)\le 2rL\,\|q\|^2.$$

#### E4. Pruning one family

<!-- begin reused statement -->

> **Proposition 4.** Let $(\mathcal E,w)$ be a laminar family on a set $I$ with $|I|=N$ and kernel $U$. Let $M\ge0$ be such that $q^\top Uq\le M\|q\|^2$ whenever $\sum_iq_i=0$, and let $t$ be an integer with $t\ge2$ and $2t<N$. Then there are a set $Z\subseteq I$ with $|Z|\le t$, a number $\beta\ge0$, and sets $\Gamma(i)\subseteq I$ with $|\Gamma(i)|\le t$ and $j\in\Gamma(i)\iff i\in\Gamma(j)$, such that
> $$\beta\le U(i,j)\le\beta+\frac{2M}{t}$$
> for all $i\ne j$ with $i,j\notin Z$ and $j\notin\Gamma(i)$.
<!-- end reused statement -->

Call a node *large* if it has more than $n-t$ points, and let $\beta$ be the sum of the weights of the large nodes.

Since $2t<n$, two large nodes together have more than $n$ points, so they intersect and are therefore nested. The large nodes thus form a chain with a smallest member $E_0$. Let $Z$ be its complement, which has fewer than $t$ points. If there is no large node, take $Z=\emptyset$. Every point outside $Z$ lies in every large node.

Let $\Gamma(i)$ be the set of $j$ for which some node with fewer than $t$ points contains both $i$ and $j$. The relation is symmetric. If no node with fewer than $t$ points contains $i$, then $\Gamma(i)=\emptyset$. Otherwise these nodes are nested, the largest of them contains $\Gamma(i)$, and $|\Gamma(i)|<t$.

Let $i,j\notin Z$ with $j\notin\Gamma(i)$. Every large node contains $i$ and $j$, so $U(i,j)=\beta+\sum_Ew_E$, where the sum runs over the *remaining* nodes, those with at most $n-t$ points that contain $i$ and $j$. The lower bound follows from $w_E\ge0$.

For the upper bound, each remaining node has at least $t$ points, because $j\notin\Gamma(i)$, and at most $n-t$ points. All remaining nodes contain $i$, so they form a chain. If there are none, the sum is $0\le2M/t$. Otherwise let $C$ be the smallest and $D$ the largest. Then $C\subseteq D$, $|C|\ge t$ and $|I\setminus D|\ge t$. Put
$$q=\frac{1_C}{|C|}-\frac{1_{I\setminus D}}{|I\setminus D|}.$$
The second term makes $\sum_iq_i=0$, as the energy hypothesis requires, and it is supported outside $D$, so it changes the sum of $q$ over no node of the chain. The two size bounds give
$$\|q\|^2=\frac1{|C|}+\frac1{|I\setminus D|}\le\frac2t .$$
For every remaining node $E$ we have $C\subseteq E\subseteq D$, hence $\sum_{i\in E}q_i=1$. Therefore, by the block-square formula,
$$\sum_{\text{remaining }E}w_E=\sum_{\text{remaining }E}w_E\Bigl(\sum_{i\in E}q_i\Bigr)^2\le\sum_{E\in\mathcal E}w_E\Bigl(\sum_{i\in E}q_i\Bigr)^2=q^\top Uq\le M\|q\|^2\le\frac{2M}{t}.$$

#### E5. The diameter of the original set

<!-- begin reused statement -->

> **Proposition 5.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on $I$ with $V(i,j)<0$ for all $i\ne j$ and $O$ conditionally negative definite. Let $T\subseteq I$ with $|T|>2s$ and let $\delta\ge0$ with $O(i,j)\le\delta$ for all distinct $i,j\in T$. Then for all $i,j\in I$,
> $$O(i,j)\le 4s\,\delta .$$
<!-- end reused statement -->

Fix $x\in I$ and $p\in S$. At most one $h\in J$ can satisfy $O_p(x,h)>\delta$.

(a) For all $x,h,h'$ we have $\min\bigl(O_p(x,h),O_p(x,h')\bigr)\le R_p(h,h')$. If $x$ has the colour of $h$ or of $h'$, the left side is $0$. Otherwise $h$ and $h'$ have the same colour, the right side is $U_p(h,h')$, and the claim follows from the ultrametric inequality for the single family $p$.

(b) For $h\ne h'$ we have $R_p(h,h')<O(h,h')$. Indeed $V=R-O$, so $V(h,h')<0$ says $\sum_{p'\in S}R_{p'}(h,h')<O(h,h')$, and all agreements are non-negative.

Suppose now that $h\ne h'$ in $J$ both have $O_p(x,\cdot)>\delta$. By (a) and (b),
$$\delta<\min\bigl(O_p(x,h),O_p(x,h')\bigr)\le R_p(h,h')<O(h,h')\le\delta,$$
a contradiction.

For $i,j\in I$, the exclusions for the two endpoints remove at most $2r$ members of $J$. Since $|J|>2r$, some $h\in J$ has $O_p(i,h)\le\delta$ and $O_p(j,h)\le\delta$ for all $p$. Summing gives $O(i,h)\le r\delta$ and $O(j,h)\le r\delta$.

For a symmetric conditionally negative definite kernel $K$ with zero diagonal and any three points, we have
$$K(i,j)\le 2K(i,h)+2K(j,h).$$
Take $q=1_{\{i\}}+1_{\{j\}}-2\cdot 1_{\{h\}}$. Its sum is $0$ whether or not the three points are distinct, and $q^\top Kq\le0$ reads
$$K(i,i)+K(j,j)+4K(h,h)+2K(i,j)-4K(i,h)-4K(j,h)\le0.$$
The diagonal terms vanish and the inequality follows.

The total opposition $O$ is symmetric with zero diagonal and conditionally negative definite by hypothesis. Hence $O(i,j)\le 2r\delta+2r\delta=4r\delta$.

#### E6. A degree-two packing test for weighted sign vectors

<!-- begin reused statement -->

> **Proposition 6.** Let $S$ be a finite set with $|S|=s$, let $\beta_p\ge0$ $(p\in S)$ with $B=\sum_p\beta_p>0$, let $\sigma_p:I\to\{\pm1\}$, and put $G(i,j)=\sum_{p\in S}\beta_p\,\sigma_p(i)\sigma_p(j)$. If
> $$2s\,G(i,j)\le B\qquad\text{for all }i\ne j,$$
> then $|I|\le 4s$.
<!-- end reused statement -->

Put $n=|I|$. We may assume $n>0$, and $B>0$ forces $r\ge1$. The entries satisfy $G(i,i)=B$ and $G(i,j)\ge-B$. By expanding the finite sums,
$$\sum_{i,j}G(i,j)=\sum_p\beta_p\Bigl(\sum_i\sigma_p(i)\Bigr)^2\ge0\qquad\text{and}\qquad\sum_{i,j}G(i,j)^2=\sum_{p,p'}\beta_p\beta_{p'}\Bigl(\sum_i\sigma_p(i)\sigma_{p'}(i)\Bigr)^2 .$$
In the second sum keep only the terms with $p=p'$, each equal to $\beta_p^2n^2$. The other terms are non-negative. The Cauchy–Schwarz inequality then gives
$$\sum_{i,j}G(i,j)^2\ge n^2\sum_p\beta_p^2\ge\frac{n^2B^2}{r}.$$

Let $\varphi(z)=(z+B)(2rz-B)$. It is non-positive on $[-B,\,B/(2r)]$, which contains every off-diagonal entry, and $\varphi(B)=(4r-2)B^2$. Hence
$$\sum_{i,j}\varphi(G(i,j))\le n(4r-2)B^2\le 4rnB^2 .$$
On the other hand $\varphi(z)=2rz^2+(2r-1)Bz-B^2$, so
$$\sum_{i,j}\varphi(G(i,j))=2r\sum_{i,j}G(i,j)^2+(2r-1)B\sum_{i,j}G(i,j)-B^2n^2\ge 2n^2B^2-n^2B^2=n^2B^2 .$$
Comparing the two, $n^2B^2\le 4rnB^2$, so $n\le 4r$.

#### E7. Independent sets after pruning

<!-- begin reused statement -->

> **Proposition 7.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on $I$ with $V(i,j)<0$ for all $i\ne j$ and $O$ conditionally negative definite. Suppose $O(i_*,j_*)=L>0$ for some pair $(i_*,j_*)$. Let $\beta_p\ge0$, $B=\sum_p\beta_p$, $G(i,j)=\sum_p\beta_p\sigma_p(i)\sigma_p(j)$, and let $\eta\ge0$ with $16s^2\eta\le L$. If $T\subseteq I$ satisfies, for all distinct $i,j\in T$,
> $$O(i,j)\le B+\eta\qquad\text{and}\qquad G(i,j)\le\eta,$$
> then $|T|\le4s$.
<!-- end reused statement -->

If $|J|\le2r$, then $|J|\le4r$. So let $|J|>2r$. Apply E5 to $J$ with $\delta=B+\eta$ and evaluate at $(i_*,j_*)$.
$$L\le 4r\,(B+\eta).$$
As $L>0$, this forces $r\ge1$. Combining with $16r^2\eta\le L$ gives $16r^2\eta\le4r(B+\eta)$, that is $4r\eta\le B+\eta$, so
$$B\ge(4r-1)\,\eta\ge 2r\,\eta .$$
Also $B>0$. If $B=0$, the last display gives $\eta=0$, and then $L\le0$, a contradiction. Finally, for distinct $i,j\in J$ we have $2r\,G(i,j)\le2r\,\eta\le B$. Proposition E6, applied to the points of $J$, gives $|J|\le4r$.

#### E8. Counting points

<!-- begin reused statement -->

> **Proposition 8.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on a finite set $I$ such that $V(i,j)<0$ for all $i\ne j$ and $O$ is conditionally negative definite. Then
> $$|I|\le1024\,(s+1)^8.$$
<!-- end reused statement -->

Set $t=64(r+1)^4$. Using $r+1$ in place of $r$ keeps $t\ge2$ when $r=0$. Let $n=|I|$.

If $n\le2t$, then $n\le128(r+1)^4$ and we are done. So assume $2t<n$, as pruning requires.

Let $L=\max_{i,j}O(i,j)$, attained at a pair $(i_*,j_*)$. Then $L>0$, because for $i\ne j$ we have $O(i,j)=(U(i,j)-V(i,j))/2$ with $U\ge0$ and $V(i,j)<0$. If $r=0$, the signed sum vanishes, contrary to strictness in this branch.

By Proposition E3, each $U_p$ satisfies the energy hypothesis of Proposition E4 with $M=2rL$. Proposition E4 yields $Z_p$, $\beta_p$ and $\Gamma_p(i)$. Put $Z=\bigcup_pZ_p$ and $\Gamma(i)=\bigcup_p\Gamma_p(i)$. Then $|Z|\le rt$, each $|\Gamma(i)|\le rt$, and $j\in\Gamma(i)$ if and only if $i\in\Gamma(j)$. Let $Y=I\setminus Z$.

The forbidden-pair graph on $Y$ joins distinct $i,j$ when $j\in\Gamma(i)$. Every point has at most $rt$ neighbours. A set $J\subseteq Y$ is *independent* if it contains no forbidden pair.

For an independent set $J$, put $\xi=2M/t$. Then $\beta_p\le U_p(i,j)\le\beta_p+\xi$ for all $p$ and all distinct $i,j\in J$. Put $B=\sum_p\beta_p$, $\eta=r\xi$ and $G(i,j)=\sum_p\beta_p\sigma_p(i)\sigma_p(j)$. First, $O_p\le U_p$, so $O(i,j)\le B+\eta$. Second, $\beta_p\,\sigma_p(i)\sigma_p(j)\le V_p(i,j)+\xi$. If the two colours agree this is $\beta_p\le U_p(i,j)+\xi$, and if they differ it is $U_p(i,j)\le\beta_p+\xi$. Summing over $p$ gives $G(i,j)\le V(i,j)+\eta\le\eta$. Only this one of the two inequalities between $V_p$ and $\beta_p\sigma_p\sigma_p^\top$ is used, because Proposition E6 needs only an upper bound on the off-diagonal entries of $G$.

Since $M=2rL$ and $\eta=r\xi$, we have $\eta=4r^2L/t$. With $t=64(r+1)^4$, this gives $16r^2\eta=64r^4L/t\le L$. Proposition E7, with the original maximizing pair $(i_*,j_*)$, gives $|J|\le4r$.

So every independent set has at most $4r$ points, while every point of $Y$ has at most $rt$ neighbours. Take a maximal independent set $J\subseteq Y$. Every other point of $Y$ is a neighbour of some member of $J$, since otherwise it could be added to $J$. Thus $Y$ is covered by the points of $J$ together with their neighbours, and $|Y|\le4r(rt+1)$. Hence
$$n=|Y|+|Z|\le rt+4r(rt+1).$$
Since $rt=64r(r+1)^4$, this is at most $320(r+1)^6+4(r+1)$ and hence at most $1024(r+1)^8$. The [end note on pruning](#kernels-and-packing) gives the sixth-power consequence of the two branch estimates.

#### E9. Erasure and the limit

Here $\omega(\Pi(A))=r(A)$. The main theorem is the limit stated in Part I.

<!-- begin reused statement -->

> **Proposition 9.**
> 1. Every finite set $A$ of positive integers satisfies $|A|\le 1024\,(\omega(\Pi(A))+1)^8$.
> 2. Let $f$ be as in the main theorem. For every $n$: $\;n\le1024\,(f(n)+1)^8+1$.
> 3. Consequently $f(n)/\log n\to\infty$.
<!-- end reused statement -->

Apply E1–E2 with $S=S(A)$ and use E8. For an attaining set of nonnegative integers, apply the positive-set bound to $A_+$, using $S(A_+)\subseteq S(A)$ and $n\le|A_+|+1$. Part I gives the limit.

### III.B. The fifth-root bound

| From the square-root proof | In the fifth-root proof |
|---|---|
| Carried over | The prime-specific signs, prime-power counts and valuation comparison with differences. A sign vector for one prime tests a sum of positive semidefinite forms. |
| Replaced | A difference-minus-sum form replaces the unsigned block and opposition kernels. The upper bound uses the diagonal of the sum of forms before signing. |
| New | A gcd-distance estimate selects a subset of small primitive height. Coprime affine parameters recover the ambient height from that same subset. |

Work first with a finite positive set $A$. The quoted statements use $\mathbb N_0$ for the nonnegative integers and $\varepsilon_p(x)$ for the residue sign of $x$. On the unit part $u_p(a)$ this residue sign gives $\sigma_p(a)$ of Part I. The notation $\epsilon_p=v_p(2)$ from Parts I and III.A denotes a numerical parity correction. Write $C^\ast$ for the image of a finite set $C$ under division by its gcd if that gcd is positive, and $C^\ast=C$ otherwise. Put $h(C)=\max C^\ast$, with empty gcd and maximum both zero. For positive $a,b$ the quoted statements use $d$ for the gcd distance, written here as
$$
d_{\mathrm{gcd}}(a,b)=\log\frac a{\gcd(a,b)}+\log\frac b{\gcd(a,b)}.
$$
It is nonnegative and vanishes for $a=b$. When recovering height, $C$ is the selected set, $g=\gcd C$, $B$ is the set of normalized anchors and $H=\max A$. For a real array $\mathcal Z$ on $I$, write $Q_{\mathcal Z}(\mathbf c)=\sum_{i,j}c_ic_j\mathcal Z(i,j)$, and denote the indicator of a condition by $\mathbf1$ with that condition as subscript. The notation $\operatorname{supp}(m)$ denotes the prime divisors of the positive integer $m$.

#### F1. Positivity from permuting the residue classes

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For all finite sets }I,Y,\ \rho:I\to Y,\ \text{permutations }e:Y\to Y,\text{ and }\mathbf c\in\mathbb R^I,\\
\sum_{i,j\in I} c_i c_j
  \bigl(\mathbf1_{\rho(j)=\rho(i)}-\mathbf1_{\rho(j)=e(\rho(i))}\bigr)\ \ge 0 .
\end{gathered}
$$
<!-- end reused statement -->

Set $V_z=\sum_{\rho(i)=z}c_i$. Grouping the ordered pairs by their labels gives $\sum_z V_z^2$ from the first indicator and $\sum_z V_zV_{e(z)}$ from the second. The permutation $e$ reindexes the labels, so the difference is
$$
\sum_z V_z^2-\sum_z V_zV_{e(z)}=\tfrac12\sum_z(V_z-V_{e(z)})^2\ge0 .
$$
For residue labels and $e(z)=-z$, each pair of distinct opposite labels contributes one square, and each self-opposite label contributes zero.

#### F2. Opposite residues have opposite signs

<!-- begin reused statement -->

For each prime $p$, put $q_p=4$ when $p=2$ and $q_p=p$ otherwise. For $x\in\mathbb N_0$ let $\varepsilon_p(x)=+1$ if its least nonnegative residue modulo $q_p$ is less than $q_p/2$, and $-1$ otherwise.

For odd primes this is the residue split in Erdős and Turán's halving lemma. The modulus $4$ separates the two odd residue classes at $2$. [Erdős and Turán, §2, p. 610][et-halves]

$$
\begin{gathered}
\text{For every prime }p\text{ and all }a,b\in\mathbb N_0,\\
p\nmid a,\quad p\nmid b,\quad p\mid a+b,\quad
(p=2\ \Rightarrow\ 4\mid a+b)
\quad\Longrightarrow\quad \varepsilon_p(a)\ne\varepsilon_p(b).
\end{gathered}
$$
<!-- end reused statement -->

For odd $p$, the nonzero residues of $a,b$ sum to $p$, so exactly one is below $p/2$. At $2$, divisibility by $4$ makes the odd residues negatives of each other modulo $4$. Negation exchanges $1$ and $3$, so their signs differ.

#### F3. Signed valuation comparison for units

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every prime }p\text{ and distinct }a,b\in\mathbb N_0
\text{ with }p\nmid a,\ p\nmid b,\\
v_p(a+b)-v_p(2)\ \le\
\varepsilon_p(a)\varepsilon_p(b)\bigl(v_p(|a-b|)-v_p(a+b)\bigr).
\end{gathered}
$$
<!-- end reused statement -->

For equal signs, Proposition F2 gives $v_p(a+b)\le v_p(2)$. Also $v_p(|a-b|)\ge v_p(2)$, by evenness at $2$ and nonnegativity at odd primes. Thus the left side is nonpositive and the right side is nonnegative. For opposite signs the residues are distinct modulo $p$ at odd $p$ and modulo $4$ at $2$. Hence $v_p(|a-b|)\le v_p(2)$, which is the desired inequality after inserting the sign product $-1$ and cancelling $v_p(a+b)$.

#### F4. Signed valuation comparison after removing common powers

<!-- begin reused statement -->

For $x>0$ write $x^{(p)}=x/p^{v_p(x)}$ and $\sigma_p(x)=\varepsilon_p(x^{(p)})$. For $a,b,k\in\mathbb N_0$ put
$$
T_{p,k}(a,b)=\sum_{j=1}^k\bigl(\mathbf1_{p^j\mid |a-b|}-\mathbf1_{p^j\mid a+b}\bigr).
$$

For odd primes, the sign $\sigma_p$ uses Erdős and Turán’s halving lemma on the $p$-free part. [Halving lemma, p. 609][et-lemma] · [Residue split, p. 610][et-halves]

$$
\begin{gathered}
\text{For every prime }p,\ k\in\mathbb N_0,\text{ and distinct }a,b\in\mathbb N_{>0}
\text{ with }v_p(|a-b|),v_p(a+b)\le k,\\
v_p(a+b)-v_p(\gcd(a,b))-v_p(2)
\ \le\ \sigma_p(a)\sigma_p(b)T_{p,k}(a,b).
\end{gathered}
$$
<!-- end reused statement -->

A positive integer $x$ contributes $\min(k,v_p(x))$ to the count of powers $p^j$ with $1\le j\le k$ dividing it. The hypotheses therefore give $T_{p,k}(a,b)=v_p(|a-b|)-v_p(a+b)$. If $v_p(a)=v_p(b)=s$, division by $p^s$ removes the same exponent from the sum and difference, and $v_p(\gcd(a,b))=s$. Apply Proposition F3 to $a^{(p)},b^{(p)}$. If the valuations are unequal, the sum, difference and gcd all have the smaller valuation. Then $T_{p,k}(a,b)=0$ and the inequality reduces to $-v_p(2)\le0$.

#### F5. A diagonal bound for a quadratic form

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }I,\ \mathcal Z:I\times I\to\mathbb R,\ D\in\mathbb R,\text{ and }\mathbf c\in\mathbb R^I,\\
Q_{\mathcal Z}(\mathbf c')\ge0\quad\quad\text{for every }\mathbf c'\in\mathbb R^I,\qquad
\mathcal Z(i,j)\le0\quad(i\ne j),\qquad
\mathcal Z(i,i)\le D\quad(i\in I)\\
\Longrightarrow\qquad Q_{\mathcal Z}(\mathbf c)\le 2D\sum_{i\in I}c_i^2 .
\end{gathered}
$$
<!-- end reused statement -->

Add $Q_{\mathcal Z}(|\mathbf c|)\ge0$ to $Q_{\mathcal Z}(\mathbf c)$, taking absolute values coordinatewise. Each off-diagonal entry then has a nonnegative coefficient $c_i c_j+|c_i c_j|$, so its contribution is nonpositive. The diagonal terms give the bound $2D\sum_i c_i^2$. In particular, on any sign vector the bound is $2D|I|$.

#### F6. Total gcd-distance bound

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For all finite }A\subseteq\mathbb N_{>0},\ \text{finite prime sets }S,
\text{ and }H\in\mathbb N_{>0},\\
A\subseteq[1,H],\quad S(A)\subseteq S
\quad\Longrightarrow\quad
E:=\sum_{a,b\in A}d(a,b)\ \le\ 4|S|^2|A|\log(2H).
\end{gathered}
$$
<!-- end reused statement -->

Put $n=|A|$, $r=|S|$ and $k_p=\lfloor\log_p(2H)\rfloor$. For $p\in S$, let $\mathcal M_p=(\log p)T_{p,k_p}$ on $A$, and put $\mathcal T=\sum_{p\in S}\mathcal M_p$. Apply Proposition F1 to negation modulo $p^j$ for each $1\le j\le k_p$. This gives $Q_{\mathcal M_p}\ge0$ on every vector. On the diagonal, $p^j$ always divides $a-a=0$, so $\mathcal M_p(a,a)$ counts the $j$ for which $p^j\nmid 2a$, with weight $\log p$. Thus $0\le\mathcal M_p(a,a)\le k_p\log p\le\log(2H)$, and the diagonal of $\mathcal T$ is bounded by $D=r\log(2H)$.

For $a\ne b$ the sum and absolute difference are positive and at most $2H$, so the truncations count their full valuations. Since $S$ contains every prime of $a+b$, prime factorization gives
$$
\mathcal T(a,b)\le\log|a-b|-\log(a+b)\le0 .
$$

For distinct $a,b$, multiply Proposition F4 by $\log p$ and sum over $S$. The sum term again counts all of $\log(a+b)$ because $S$ contains every prime of $a+b$. The subtractions count at most $\log\gcd(a,b)+\log 2$. Using $(a+b)/2\ge\sqrt{ab}$ gives
$$
\frac{d_{\mathrm{gcd}}(a,b)}{2}\le
\log\!\left(\frac{a+b}{2\gcd(a,b)}\right)
\le \sum_{p\in S}\sigma_p(a)\sigma_p(b)\mathcal M_p(a,b).
$$
This also bounds $d_{\mathrm{gcd}}(a,a)/2$ by the signed sum, since $d_{\mathrm{gcd}}(a,a)=0$, $\sigma_p(a)^2=1$ and $\mathcal M_p(a,a)\ge0$.

Fix $p$ and evaluate all the forms at $\sigma_p$.
$$
Q_{\mathcal M_p}(\sigma_p)
\le Q_{\mathcal M_p}(\sigma_p)+\sum_{q\in S\setminus\{p\}}Q_{\mathcal M_q}(\sigma_p)
=Q_{\mathcal T}(\sigma_p)
\le 2Dn .
$$
Each term added is nonnegative. The last inequality uses Proposition F5 and $\sum_{a\in A}\sigma_p(a)^2=n$. Sum the distance comparison over $(a,b)\in A^2$ to obtain
$$
E\le 2\sum_{p\in S}Q_{\mathcal M_p}(\sigma_p)\le4rDn=4nr^2\log(2H).
$$

F7–F10 choose a center with a small total gcd distance to the selected subset $C$. Including the center lets F9 compare its quotient by $\gcd C$ with the pairwise quotients. F11–F16 then use the same $C$ to recover the ambient height of a primitive set $A$. The two estimates allow F17 to cancel the logarithm of that height.

#### F7. Choosing a center

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every nonempty finite }A\subseteq\mathbb N_{>0}
\text{ and }H\in\mathbb N_{>0}\text{ with }A\subseteq[1,H],\\
\exists a\in A\qquad \sum_{b\in A}d(a,b)\le4|S(A)|^2\log(2H).
\end{gathered}
$$
<!-- end reused statement -->

Some $a\in A$ has total distance to $A$ at most the average of those totals, which Proposition F6 bounds by $4|S(A)|^2\log(2H)$.

#### F8. Choosing elements of small total weight

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For all finite sets } I,\ w:I\to\mathbb R_{\ge0},\
m\in\mathbb N_{>0}\text{ with }2m\le|I|,\\
\exists J\subseteq I\qquad |J|=m,\qquad
|I|\sum_{i\in J}w(i)\le2m\sum_{i\in I}w(i).
\end{gathered}
$$
<!-- end reused statement -->

Put $W=\sum_{i\in I}w(i)$. If fewer than $m$ indices satisfy $|I|w(i)\le2W$, more than $|I|/2$ violate it because $2m\le |I|$. Those indices alone would have total weight greater than $W$. Sum $|I|w(i)\le2W$ over any $m$ indices that satisfy it.

#### F9. The quotient at the center

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }C\subseteq\mathbb N_{>0}\text{ and every }a\in C,\\
\log\!\left(\frac{a}{\gcd C}\right)\le \sum_{b\in C}d(a,b).
\end{gathered}
$$
<!-- end reused statement -->

Put $g=\gcd C$. At each prime, the exponent in $a/g$ is the largest exponent in any $a/\gcd(a,b)$ for $b\in C$. The sum of these exponents bounds the largest one, so $a/g$ divides $\prod_{b\in C}a/\gcd(a,b)$. Taking logarithms bounds $\log(a/g)$ by the sum of the first terms of $d_{\mathrm{gcd}}(a,b)$, which is at most the total distance from $a$.

#### F10. Primitive height from a row

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }C\subseteq\mathbb N_{>0}\text{ and every }a\in C,\\
\log h(C)\le 2\sum_{b\in C}d(a,b).
\end{gathered}
$$
<!-- end reused statement -->

Let $g=\gcd C$ and $c=\max C$. Proposition F9 bounds $\log(a/g)$ by the total distance from $a$. Also $\log(c/a)\le d_{\mathrm{gcd}}(a,c)$ since $d_{\mathrm{gcd}}(a,c)-\log(c/a)=2\log(a/\gcd(a,c))\ge0$. Thus each of the two terms in $\log h(C)=\log(a/g)+\log(c/a)$ is at most that total distance.

To recover the ambient height, write the selected set as $C=gB$. For each $x\in A$, the affine values
$$
t_x+u_xb,\qquad t_x=\frac{x}{\gcd(x,g)},\qquad u_x=\frac{g}{\gcd(x,g)}
$$
are the sums with the scaled anchors after cancellation of the common factor. At most one scaled anchor equals $x$, leaving at least $r+1$ distinct values from $r+2$ anchors. Their prime factors lie in $S(A)$ because each value divides an off-diagonal sum. Any common divisor of two values divides the difference of their anchors because it is coprime to $u_x$. A prime power larger than the largest possible anchor difference can therefore occur in at most one value for each prime. With more values than primes, one value has all its prime powers bounded by the anchor height. This bounds both coprime parameters. Finally, primitivity of $A$ supplies, for each prime dividing $g$, an $x$ that retains the full prime power of $g$ in $u_x$.

#### F11. A value dividing the common bound

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }I,\ F:I\to\mathbb N_{>0},\ \text{finite prime set }S,
\text{ and }M\in\mathbb N_{>0},\\
|I|>|S|,\qquad \operatorname{supp}(F(i))\subseteq S\quad(i\in I),\\
\gcd(F(i),F(j))\mid M\quad(i,j\in I,\ i\ne j)\\
\Longrightarrow\qquad \exists i\in I\quad F(i)\mid M .
\end{gathered}
$$
<!-- end reused statement -->

For each $i$ with $F(i)\nmid M$, choose a prime $p\in S$ with $v_p(F(i))>v_p(M)$. Two indices assigned the same prime would give a gcd with exponent greater than $v_p(M)$. Thus at most $|S|$ indices have $F(i)\nmid M$.

#### F12. Bounding reduced affine parameters

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }B\subseteq\mathbb N_{>0},\ \text{finite prime set }S,\
t\in\mathbb N_0,\ u,h\in\mathbb N_{>0},\\
B\subseteq[1,h],\quad \gcd(t,u)=1,\quad
\operatorname{supp}(t+ub)\subseteq S\quad(b\in B),\quad |B|>|S|\\
\Longrightarrow\qquad t+u\le h^{|S|}.
\end{gathered}
$$
<!-- end reused statement -->

For distinct $b,y\in B$, the gcd of $t+ub$ and $t+uy$ divides $u(b-y)$ and is coprime to $u$, since $\gcd(t,u)=1$. It therefore divides $|b-y|$ and is at most $h$. Define $M(S,h)$ as the product of the largest powers of primes in $S$ that are at most $h$.
$$
M(S,h)=\prod_{p\in S}p^{\lfloor\log_p h\rfloor}.
$$
Any positive integer at most $h$ with support in $S$ divides $M(S,h)$, since each of its prime powers is at most $h$. This applies to the gcd of two affine values. Apply Proposition F11 with $I=B$, $F(b)=t+ub$ and $M=M(S,h)$. For an index $b$ with $F(b)\mid M(S,h)$, we have
$$
t+u\le F(b)\le M(S,h)\le h^{|S|}.
$$

#### F13. Reduced quotients from scaled anchors

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }A\subseteq\mathbb N_0,\ \text{finite }B\subseteq\mathbb N_{>0},
\text{ and }g,h\in\mathbb N_{>0},\\
B\subseteq[1,h],\quad \{gb:b\in B\}\subseteq A,\quad |B|\ge |S(A)|+2\\
\Longrightarrow\qquad
\forall x\in A,\quad \frac{x}{\gcd(x,g)}+\frac{g}{\gcd(x,g)}\le h^{|S(A)|}.
\end{gathered}
$$
<!-- end reused statement -->

Fix $x\in A$ and remove the anchor with $gb=x$ if it exists. More than $r=|S(A)|$ anchors remain, and for each of them $x$ and $gb$ are distinct. Set $\eta_x=\gcd(x,g)$, $t=x/\eta_x$ and $u=g/\eta_x$. Then $u>0$, $\gcd(t,u)=1$ and $x+gb=\eta_x(t+ub)$. Every prime of $t+ub$ thus belongs to $S(A)$. Proposition F12 gives $t+u\le h^r$.

Lean erases $\lfloor x/g\rfloor$ from the anchor set whether or not $g$ divides $x$. This costs at most one anchor and removes any possible equality $gb=x$. The same count therefore applies.

#### F14. Bounding the common scale

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For all finite }A,S\subseteq\mathbb N_0\text{ and }g,L\in\mathbb N_{>0},\\
\gcd A=1,\qquad \operatorname{supp}(g)\subseteq S,\qquad
g/\gcd(x,g)\le L\quad(x\in A)\\
\Longrightarrow\qquad g\le L^{|S|}.
\end{gathered}
$$
<!-- end reused statement -->

For each prime $p\mid g$, choose $x_p\in A$ with $p\nmid x_p$. The condition $\gcd A=1$ guarantees such an element for each $p$, and the choices can differ. The full power $p^{v_p(g)}$ divides $g/\gcd(x_p,g)$ and is at most $L$. Multiplying these bounds gives $g\le L^{|\operatorname{supp}(g)|}\le L^{|S|}$.

#### F15. Bounding each $x\in A$

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }A\subseteq\mathbb N_0,\ \text{finite }B\subseteq\mathbb N_{>0},
\text{ and }g,h\in\mathbb N_{>0},\\
\gcd A=1,\quad B\subseteq[1,h],\quad \{gb:b\in B\}\subseteq A,\quad
|B|\ge|S(A)|+2\\
\Longrightarrow\qquad
\forall x\in A,\quad x\le h^{\,|S(A)|(|S(A)|+1)}.
\end{gathered}
$$
<!-- end reused statement -->

Put $r=|S(A)|$. Two distinct scaled anchors have a sum divisible by $g$, so $\operatorname{supp}(g)\subseteq S(A)$. Proposition F13 bounds both $x/\gcd(x,g)$ and $g/\gcd(x,g)$ by $h^r$ for every $x\in A$. Proposition F14 with $L=h^r$ gives $g\le h^{r^2}$. Multiplying the first quotient by $\gcd(x,g)\le g$ gives $x\le h^{r(r+1)}$.

#### F16. Applying the bound to $C^\ast$

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every finite }A\subseteq\mathbb N_0\text{ and }C\subseteq A\cap\mathbb N_{>0},\\
\gcd A=1,\qquad |C|\ge |S(A)|+2
\quad\Longrightarrow\quad
\forall x\in A,\quad x\le h(C)^{\,|S(A)|(|S(A)|+1)}.
\end{gathered}
$$
<!-- end reused statement -->

Put $g=\gcd C$ and $B=C^\ast$. Division by $g$ preserves positivity and cardinality, and scaling $B$ by $g$ recovers $C$. Apply Proposition F15 with $h=h(C)$.

#### F17. Polynomial cardinality bound for primitive positive sets

<!-- begin reused statement -->

$$
\text{For every finite }A\subseteq\mathbb N_{>0}\text{ with }\gcd A=1,\qquad
|A|\le64\bigl(|S(A)|+1\bigr)^5.
$$
<!-- end reused statement -->

Put $n=|A|$, $r=|S(A)|$ and $m=r+2$. If $n<2m$, then $n<2(r+2)\le4(r+1)\le64(r+1)^5$. Otherwise $n\ge4$, so the distinct positive elements have maximum $H\ge2$. Proposition F7 gives a center $a$ with total distance $R\le4r^2\log(2H)$. Use the weights $d_{\mathrm{gcd}}(a,b)$ in Proposition F8 to find $J\subseteq A$ of size $m$ with $n\sum_{b\in J}d_{\mathrm{gcd}}(a,b)\le2mR$. Set $C=J\cup\{a\}$. Including $a$ costs zero distance. The set $C$ has at least $r+2$ anchors for the height comparison. Proposition F10 gives $n\log h(C)\le4mR\le16mr^2\log(2H)$.

Apply Proposition F16 at $x=H$ using $|C|\ge r+2$ to get $\log H\le r(r+1)\log h(C)$. Substituting and using $\log(2H)\le2\log H$ gives
$$
n\log H\le16mr^3(r+1)\log(2H)\le32mr^3(r+1)\log H .
$$
Dividing by $\log H>0$ gives $n\le32(r+2)r^3(r+1)$. Using $r+2\le2(r+1)$ gives $n\le64(r+1)^5$.

#### F18. Polynomial cardinality bound with zero allowed

<!-- begin reused statement -->

$$
\text{For every finite }A\subseteq\mathbb N_0,\qquad |A|\le65\bigl(|S(A)|+1\bigr)^5 .
$$
<!-- end reused statement -->

Put $A_+=A\setminus\{0\}$ and $r=|S(A)|$. If $|A_+|<2$, then $|A|\le2$ and the estimate holds. Otherwise divide $A_+$ by its positive gcd. The division is injective, and the resulting set $A_+^\ast$ is positive with gcd one. Each normalized pair sum divides the corresponding original sum, so $S(A_+^\ast)\subseteq S(A_+)\subseteq S(A)$. Proposition F17 gives
$$
|A|\le |A_+^\ast|+1\le64(r+1)^5+1\le65(r+1)^5 .
$$

#### F19. An eventual bound for each logarithmic coefficient

<!-- begin reused statement -->

$$
\begin{gathered}
\text{For every }K\in\mathbb R\text{ there exists }N\in\mathbb N_0,\ N\ge2,\text{ such that}\\
K\log |A|<|S(A)|\quad\text{for every finite }A\subseteq\mathbb N_0\text{ with }|A|\ge N.
\end{gathered}
$$
<!-- end reused statement -->

The common limit argument of Part I applied to F18 gives this estimate for every set of sufficiently large size. Lean's `uniform_superlog` asserts the existence of $N\in\mathbb N_0$ without an explicit lower bound on $N$. The root proof uses $\max(N,2)$, which also gives the threshold in the quoted statement. [Lean, lines 1469–1471 and 1528–1529][fifth-lean]

#### F20. Erdős problem 126

<!-- begin reused statement -->

$$
\begin{gathered}
\text{Let } f:\mathbb N_0\to\mathbb N_0.
\text{ Assume that for every }n\in\mathbb N_0,\quad\\
f(n)\text{ is the greatest } b_0\in\mathbb N_0\text{ such that }\\
 b_0\le |S(A)|\text{ for every finite }A\subseteq\mathbb N_0\text{ of size }n.\\
\text{Then }\lim_{n\to\infty}\frac{f(n)}{\log n}=+\infty .
\end{gathered}
$$
<!-- end reused statement -->

Apply F19 to a set attaining $f(n)$ and divide by the positive logarithm.

## Part IV. The cube-root bound

For every finite set $A$ of nonnegative integers, $|A|\le16+8r(A)^3$. The proof first bounds positive rational families by the prime support of their reduced denominators.

To bound the size of a family, take pairwise distinct positive rational inputs $b=(b_i)_{i\in I_n}$, where $I_n=\{0,\ldots,n-1\}$. Let $S$ be a set of $r$ primes that contains the prime factors of every reduced entry denominator of $M$, where
$$
M(b)_{ij}=\frac{2b_i}{b_i+b_j},\qquad
D(b)=\det M(b),\qquad
W_{ij}=\frac{b_i-b_j}{b_i+b_j}.
$$
Write $\operatorname{den}$ and $\operatorname{num}$ for the positive denominator and signed numerator in lowest terms, and put $d(x,y)=\operatorname{den}(2x/(x+y))$. Scaling each row of the Cauchy matrix $(1/(b_i+b_j))_{ij}$ by $2b_i$ makes the diagonal one and leaves each reduced denominator on integer inputs a divisor of the corresponding sum. The matrix can be asymmetric. Its denominators are symmetric because $2y/(x+y)=2-2x/(x+y)$.

For a nonempty such family, let $T$ be the largest reduced entry denominator and $Q$ a common multiple of all those denominators with $Q\le T^r$, supplied by C4. For $T\ge4$, choose a pair attaining the maximum as anchors. If a point has denominators $x,y$ to the two anchors, C5 gives $T<2xy$. Both $x$ and $y$ being at most $T^{1/4}$ would give $2xy\le 2\sqrt{T}\le T$. Thus at least one endpoint denominator has a prime power exceeding $T^{1/(4r)}$, where $r>0$ is the number of allowed primes. For a positive rational anchor $a$ and a prime $p$, the ball consists of the indices meeting this denominator threshold.
$$B_p(a)=\{i\in I_n:T<p^{4r v_p(d(a,b_i))}\}.$$

To see why a ball is small, suppose its $m$ anchor denominators are divisible by $p^e$. The reciprocals $(a+b_i)/(2a)$ have $p$-adic norm at most $p^{-e}$. The difference of two reciprocals has that bound as well, and their sum minus one is a unit. Their quotient is the mutual ratio $W_{ij}$. The Cauchy determinant squares the ratio for each pair, giving a factor $p^{em(m-1)}$ in the cleared integer. Clearing uses one factor of $Q$ per row. Subtracting one fixed row from the other $m-1$ rows of the normalized matrix, whose entries are $1+W_{ij}$, supplies $m-1$ factors of $p^e$ in each determinant term after clearing denominators. The product formula supplies $m(m-1)$ factors, which cancels the $m$ in the row-clearing exponent and leaves $p^{e(m-1)}\le Q$. C3–C8 turn this estimate into the size bound for the cover.

### C1. The normalized determinant

For any positive rational family,
$$D(b)=\prod_{i<j}W_{ij}^2.$$
If the entries are distinct, then $0<D(b)\le1$. The empty determinant and product are one. This is the row-normalized Cauchy determinant. [Krattenthaler, equation (2.7)][kratt] · [Cauchy memoir][cauchy-record]

Add $a>0$ as the first entry of the family $b$. In block form the matrix is $\left(\begin{smallmatrix}1&L\\K&M(b)\end{smallmatrix}\right)$, and left multiplication by $\left(\begin{smallmatrix}1&0\\-K&\mathrm{Id}\end{smallmatrix}\right)$ has determinant one. The result is block triangular with lower block $M(b)-KL$. Its entries are
$$
\frac{2b_i}{b_i+b_j}-\frac{2b_i}{b_i+a}\frac{2a}{a+b_j}
=\frac{b_i-a}{b_i+a}\frac{2b_i}{b_i+b_j}\frac{b_j-a}{b_j+a}.
$$
With $w_i=(b_i-a)/(b_i+a)$, this block is a diagonal scaling of $M(b)$.
$$M(b)-KL=\operatorname{diag}(w) M(b)\operatorname{diag}(w).$$
Taking determinants gives $D((a,b))=(\prod_i w_i)^2D(b)$. This remains valid when some $w_i$ vanish. A simultaneous permutation of rows and columns preserves the determinant. Starting with the empty determinant one, each added entry contributes a squared factor for every existing entry. Each factor has $|W_{ij}|<1$ by positivity, and $W_{ij}\ne0$ if the inputs are distinct. If two inputs coincide, the corresponding factor is zero. [Demmel, §4][demmel] · [Demmel, Dumitriu, Holtz and Koev, §2.3.5][ddhk]

### C2. The prime norm of the determinant

For nonzero rational $x$, define $v_p(x)$ by subtracting its denominator's exponent from its numerator's exponent and $|x|_p=p^{-v_p(x)}$. Set $|0|_p=0$ and $v_p(0)=+\infty$. The norm is multiplicative and satisfies the strong triangle inequality $|x+y|_p\le\max(|x|_p,|y|_p)$. If $|x|_p>|y|_p$, applying that inequality to $x=(x+y)-y$ gives $|x|_p\le|x+y|_p$, so equality holds in the original bound. For an integer $z$ and $e\in\mathbb N_0=\{0,1,\ldots\}$, $|z|_p\le p^{-e}$ is equivalent to $p^e\mid z$.

If $|W_{ij}|_p\le\rho$ for distinct indices and $\rho\ge0$, taking the multiplicative norm of C1's product gives
$$|D(b)|_p\le\rho^{n(n-1)}.$$
The square for each of the $n(n-1)/2$ pairs gives the exponent $n(n-1)$. For $n=0,1$ the product is empty and both sides are one, including at radius zero.

### C3. Clearing a minor in one prime ball

Let $p$ be prime, $a>0$ rational and $e,m,Q$ positive integers. Take $m$ distinct positive rationals $b_i$. If $p^e\mid d(a,b_i)$ for each $i$ and $d(b_i,b_j)\mid Q$ for all $i,j$, then
$$p^{e(m-1)}\le Q.$$

The anchor $a$ may lie outside the selected family. Write $t_i=(a+b_i)/(2a)$ for the reciprocal of the anchor quotient. In lowest terms $2a/(a+b_i)=u_i/v_i$ with $p^e\mid v_i$ and $p\nmid u_i$. Thus $|t_i|_p\le p^{-e}<1$. These small coordinates give the mutual ratios
$$
W_{ij}=\frac{t_i-t_j}
              {t_i+t_j-1}.
$$
The numerator has norm at most $p^{-e}$. The strong triangle inequality gives $|t_i+t_j|_p\le p^{-e}<1$. The unequal-norm rule of C2 then gives $|t_i+t_j-1|_p=1$, also at $p=2$. Thus each mutual ratio has norm at most $p^{-e}$. Equivalently, the denominator reduces to $-1$ modulo the maximal ideal of the valuation ring, so it is a unit. [Neukirch, Ch. II, §3, Proposition (3.8)][neukirch]

Each entry of $QM(b)$ is an integer, by reduced-denominator divisibility. Its determinant is the integer $z=Q^mD(b)$ since the scaling multiplies each row by $Q$. C1 gives $0<z\le Q^m$, and C2 with $|Q|_p\le1$ gives $|z|_p\le p^{-em(m-1)}$. Therefore $p^{em(m-1)}\mid z$. As $z$ is a positive integer, $p^{em(m-1)}\le z\le Q^m$. Taking $m$th roots gives $p^{e(m-1)}\le Q$.

For example, take anchor $2$ and selected points $1,4$. Both anchor denominators are $3$, so $p=3$ and $e=1$ work. The selected minor has off-diagonal entries $2/5$ and $8/5$, determinant $9/25$ and common entry denominator $5$. Multiplying the determinant by $5$ gives $9/5$. Clearing both rows gives $5^2(9/25)=9$, which is divisible by $3^{1\cdot2\cdot1}$.

### C4. A bound on the least common multiple

Let a nonempty finite family of positive integers $\delta_j\le T$ have prime support in a finite set $S$ of size $r$. For each $p\in S$ let $e_p=\max_j v_p(\delta_j)$. Then $p^{e_p}$ divides a denominator attaining that maximum and is at most $T$. Taking the product gives the clearing integer and its bound
$$Q=\prod_{p\in S}p^{e_p}\le T^r.$$
If $S$ is empty, all denominators are one and the product is one. This product is the least common multiple by unique factorization. Lean's `denominator_budget` constructs the same product and asserts that it is a positive common multiple at most $T^r$. [Shoup, §1.3, equation (1.10)][shoup]

### C5. Bounding a denominator using a third point

In C8, $a,b$ will be the two anchors and $c$ any point. The bound on the product of the two denominators to $c$ ensures that at least one of them is large.

For positive rationals $a,b,c$ that may coincide,
$$d(a,b)<2d(a,c)d(b,c).$$

Indeed, set $q_1=2a/(a+c)$ and $q_2=2b/(b+c)$. Both lie in $(0,2)$ and
$$\frac{2a}{a+b}=\frac{q_1(2-q_2)}{q_1+q_2-q_1q_2}.$$
The identity follows by writing $q_1/(2-q_1)=a/c$ and $q_2/(2-q_2)=b/c$. For any rational $q_1,q_2$ in that open interval, write $q_j=u_j/v_j$ in lowest terms. At the common scale $v_1v_2$, the numerator becomes the integer $u_1(2v_2-u_2)$ and the denominator becomes the integer $u_1v_2+u_2v_1-u_1u_2$. Since $q_1+q_2-q_1q_2=1-(1-q_1)(1-q_2)$ lies in $(0,2)$, this integer denominator lies strictly between zero and $2v_1v_2$. The reduced denominator divides it.

### C6. Finding a prime power above the cutoff

Let $S$ be a nonempty finite set of natural bases, $r=|S|$, $\tau:S\to\mathbb N$ and $\Delta=\prod_{p\in S}p^{\tau(p)}$. If $T<\Delta^4$, then $T<p^{4r\tau(p)}$ for some $p\in S$.

Otherwise multiplication of the reverse inequalities gives $\Delta^{4r}\le T^r$, contradicting strictness because $r>0$. In the application the bases are the allowed primes and the exponents come from factorization of a reduced denominator.

Győry, Stewart and Tijdeman use the same prime-power selection in §4, equation (13), with a sum in place of the reduced denominator. They group shifts by their selected prime and use the resulting $p$-adic closeness in an estimate for linear forms in logarithms. Here the groups are the balls at the two anchors, and the Cauchy minor bounds their sizes. [Győry–Stewart–Tijdeman I, §4, equation (13), p. 86][gst-13]

### C7. The size of a ball

Let $T\ge4$ be an integer threshold, later taken to be the largest denominator, and let $r,Q$ be positive integers with $Q\le T^r$. Assume $Q$ clears every entry denominator of a distinct positive rational family $b$. For a positive rational anchor $a$ and a prime $p$, the ball $B_p(a)$ defined above has at most $4r^2$ points.

For a nonempty ball set $e=\min_{i\in B_p(a)} v_p(d(a,b_i))$. The strict cutoff forces $e>0$ and gives $T<p^{4re}$. The selected points still have mutual denominators dividing $Q$. Apply C3 to their minor with $m=|B_p(a)|$ to get
$$p^{e(m-1)}\le Q\le T^r<p^{4r^2e}.$$
Since $p>1$ and $e>0$, it follows that $m-1<4r^2$, hence $m\le4r^2$.

### C8. The cover at two anchors

Suppose in addition to the hypotheses of C7 that every reduced matrix-entry denominator has prime factors in $S$, a set of $r>0$ primes. Suppose the pair $i_\ast,j_\ast$ has denominator $T$. The anchors have distinct indices since the diagonal denominator is one and $T\ge4$. For any $i$, write $x=d(b_{i_\ast},b_i)$ and $y=d(b_{j_\ast},b_i)$. By C5,
$$T<2xy.$$
If $x^4,y^4\le T$, then $2xy\le2\sqrt{T}\le T$. The strict inequality $T<2xy$ gives a contradiction even at $T=4$. Apply C6 to the endpoint denominator whose fourth power exceeds $T$. The prime power given by C6 supplies a ball containing $i$. At an anchor, the denominator with itself is one, so the other endpoint supplies the ball. There are at most $2r$ balls, each of size at most $4r^2$ by C7, whence $n\le8r^3$. In this count one factor of $r$ comes from selecting a prime power in C6, one from the clearing bound in C4, and one from the number of primes in the cover.

### C9. Small denominators in one column

Take a distinct positive rational family $b=(b_i)_{i\in I_n}$ and suppose every matrix-entry denominator is at most $3$. The empty case is immediate. Otherwise choose an anchor $a=b_j$ from it. The quotients $q_i=2b_i/(b_i+a)$ in column $j$ are distinct because $b_i=aq_i/(2-q_i)$. Since $0<q_i<2$, we have $1\le\operatorname{num}(q_i)\le5$. Lean's small-denominator lemma applies to any positive anchor whose quotients have denominators at most $3$. It bounds the family size by counting all $5\cdot3=15$ numerator–denominator slots. The actual counts of reduced fractions in $(0,2)$ at denominators $1,2,3$ are $1,2,4$, respectively.

### C10. The rational-family bound

If every matrix-entry denominator of a distinct positive rational family factors over a set $S$ of $r$ primes, then $n\le15+8r^3$. For $n=0$ the bound holds. Otherwise the diagonal consists of ones and the largest denominator $T\ge1$ is attained. If $T\le3$, apply C9. If $T\ge4$, then $S$ is nonempty and C4 and C8 give $n\le8r^3$.

### C11. From sum primes to denominator primes

For distinct positive integers with all off-diagonal sums supported on $S$, the diagonal denominator is one, and every other reduced denominator divides its original sum. C10 thus gives $n\le15+8r^3$ also for these integer inputs. For a finite $A\subseteq\mathbb N$, enumerate $A_+$ and take $S=S(A)$. The sums of distinct members of $A_+$ divide $\Pi(A)$, so the reduced denominators have prime factors in $S(A)$. Restoring zero gives $|A|\le16+8r(A)^3$.

### C12. The cubic inequality for the extremal function

The inequality $n\le16+8f(n)^3$ follows from an attaining set. Lean applies the definition of $\mathcal M_n$ directly. If $n>16+8f(n)^3$, the bound in C11 would force $r(A)>f(n)$ for every $n$-element $A$. Since the counts are integers, $f(n)+1$ would be a universal lower bound, contradicting the choice of $f(n)$.

### C13. The limit

The inequality in C12 implies $f(n)/\log n\to+\infty$ by Part I.

## Part V. Comparison of the four resolutions

### Exact identities on positive integer inputs

The opposition entry equals the logarithm of the reduced denominator. To see this, take positive integers $a,b$ and write $g=\gcd(a,b)$, $a=gx$ and $b=gy$. Since $\gcd(x,x+y)=1$, reducing $2a/(a+b)=2x/(x+y)$ gives
$$
d(a,b)=\frac{x+y}{\gcd(2,x+y)},\qquad
v_p(d(a,b))=\lambda_p(a,b).
$$
Indeed $\gcd(2,x+y)=2$ exactly when both $x,y$ are odd, which is equivalent to $v_2(a)=v_2(b)$. Cancelling $g$ therefore removes $v_p(g)$ levels and this parity correction removes exactly the extra level at $2$ in $\gamma_p$. Taking logarithms gives
$$\log d(a,b)=\kappa(a,b)=O(i,j)\qquad(a=a_i,\ b=a_j).$$
When $a=b$, the reduced denominator is one and the logarithm and opposition both vanish.

H and E count the same baseline on distinct pairs. Use the same distinct positive integer inputs and sum-prime set. For a pair $a\ne b$ and a prime $p$ in that set, H counts level $k$ in its baseline exactly when $p^k\mid a-b$ and $p^k\mid 2a$. These conditions imply $p^k\mid a+b$, so every such level lies within H's cutoff. The unweighted count is $\min(v_p(|a-b|),v_p(2a))$. If the valuations of $a$ and $b$ differ, the valuation of the difference is their minimum. If both valuations equal $s$, the difference has valuation at least $s+\epsilon_p$, and $v_p(2a)=s+\epsilon_p$. In both cases the count equals E's $\gamma_p(a,b)$. Subtraction from $\log(a+b)$ gives the same opposition kernel in H3 and E2, with both opposition diagonals zero.

The E1 families satisfy H8. E1 gives nonnegative weights and laminarity prime by prime, and every retained block contains both signs, hence at least two points. E2 gives conditional negative definiteness of $O$ and strict negativity of $R-O$ off the diagonal. For $n\ge2$, H8 therefore gives $n\le3r^2$ on these families. This implies the capacity bound required by III.A. The two arguments share the global kernel inequalities. H8 permits a block of size at least two to have constant sign. E3 uses an opposite-colour witness in each nonempty block.

Matching bounds the trace in terms of total opposition. Pruning uses the opposition form on zero-sum vectors to bound unsigned block energy. The cubic proof uses the individual prime powers of the same denominators. The fifth-root proof uses the signed valuation comparison to estimate gcd distance. In its large-set branch, after dividing the positive set by its gcd, it selects at least $r+2$ anchors $C$ and uses $\log H\le r(r+1)\log h(C)$ for that same subset.

**The Cauchy matrix in Parts I and IV.** For $C_{ij}=1/(a_i+a_j)$ and $t>0$, its entrywise power is positive semidefinite. Indeed,
$$
(C_{ij})^t=\frac1{\Gamma(t)}\int_0^\infty e^{-u a_i}e^{-u a_j}u^{t-1}\,du .
$$
This is a Gram integral, so $C$ is infinitely divisible. On a vector $z$ with $\sum_i z_i=0$, the quadratic form of the entrywise power starts at zero for $t=0$ and has right derivative $-\sum_{i,j}z_i z_j\log(a_i+a_j)\ge0$. This recovers the log-sum inequality used by H4 and E2. C1 gives the determinant of the same matrix after row scaling by $2a_i$. [Sra, equation (3.3)][sra] · [Bhatia][bhatia06] · [Horn][horn69]

**The two-anchor cover and E5.** On positive integer inputs, write $x=d(a,c)$ and $y=d(b,c)$. Applying E5's three-point inequality to $O=\log d$ gives $d(a,b)\le x^2y^2\le\max(x,y)^4$. At a maximizing pair this yields the weak endpoint test $\max(x,y)^4\ge T$. C6 needs strictness. C5 gives $T<2xy\le2\sqrt{T}\le T$ if both fourth powers are at most $T$ and $T\ge4$. In logarithms, C5 gives $O(a,b)<O(a,c)+O(b,c)+\log 2$, with kernel indices identified with their inputs.

The Lean archive proves the route bounds separately. The identities, the application of H8 to E1–E2 and the two comparisons above are deductions of this exposition. Adamczewski and Bloom tentatively counted three distinct arguments among the four resolutions. Their Appendix B.3 lists the eighth-, cube- and square-root exponents. The comparison here groups matching and pruning by their common opposition inequalities and distinguishes the affine height argument and the Cauchy determinant argument. [Adamczewski–Bloom, §4.2][ab-distinct] · [Appendix B.3][ab-126]

### The Lean archive and verification

The source-line count includes each resolution and any archive-local imports. Each resolution imports only Mathlib, so the count covers one file. The links use the public archive at commit `158bfe26a3c13309613fe997f6f622f4ef3a5c17`.

| Lower-bound exponent | Method | Module under `Erdos126.Resolutions` | Root and quantitative declaration | Source lines | Root axioms |
|---|---|---|---|---:|---|
| $1/2$ | Signed orbit blocks and two-copy matching | [`Erdos126_104usd_15h`][half-lean] | `Erdos126.erdos_126`, `Erdos126Arithmetic.quadraticBound` | 2,342 | `propext`, `Classical.choice`, `Quot.sound` |
| $1/8$ ([sixth-power note](#kernels-and-packing)) | Laminar pruning and weighted sign-vector packing | [`Erdos126_132usd_25h`][eighth-lean] | `Erdos126.erdos_126`, `E126.positive_card_bound` | 3,058 | `propext`, `Classical.choice`, `Quot.sound` |
| $1/5$ | Signed gcd distance and affine height recovery | [`Erdos126_133usd_17h`][fifth-lean] | `Erdos126.erdos_126`, `Erdos126GlobalPolynomial.card_polynomial` | 1,545 | `propext`, `Classical.choice`, `Quot.sound` |
| $1/3$ | Cauchy minors, denominator clearing and two-anchor cover | [`Erdos126_81usd_13h`][cubic-lean] | `Erdos126.erdos_126`, `Erdos126Adelic.restricted_product_cubic_bound` | 838 | `propext`, `Classical.choice`, `Quot.sound` |

The archive uses Lean and Mathlib v4.28.0. At the pinned commit, Comparator checks only the eighth-root module via `Solution.lean`, comparing its limit theorem `Erdos126.erdos_126` with the challenge and checking the allowed axioms. The archive's `formalization.yaml` lists the other three modules as built by the separate Lake library `Erdos126Alternates` and outside Comparator's scope at this commit. The README reports the original benchmark Comparator checks under Lean v4.27.0 before the archive's import and toolchain changes. The Fable verifier re-elaborated all four sources under Lean v4.28.0. The referee inspected the axioms from the compiled modules and found only `propext`, `Classical.choice` and `Quot.sound` for the limit and quantitative declarations. The quantitative bounds are internal to the resolutions. [Toolchain][toolchain] · [Mathlib pin][manifest] · [Comparator configuration][comparator] · [Solution.lean][solution] · [Formalization metadata][formalization] · [Archive README][archive] · [Fact-check and replay command](FACTCHECK.md#fable-round)

## Lean reference

The four resolutions use the same specification and root theorem signature. In the eighth-root module, 174 of the 234 local declarations passing the `thmInfo` and non-internal-name filter are reachable from the root. The 234 include 41 compiler-generated declarations and three structure proof fields. The 174 include five generated declarations and all three proof fields. At source level, 166 of 190 public theorems and lemmas are reachable. The traversal follows references in local declaration types and bodies, includes the root, and passes through internal names.

```lean
def IsMaximalAddFactorsCard (f : ℕ → ℕ) : Prop := ∀ n,
    IsGreatest
      { m | ∀ (A : Finset ℕ), A.card = n →
        m ≤ (∏ ⟨a, b⟩ ∈ A.offDiag, (a + b)).primeFactors.card}
      (f n)

theorem erdos_126 : ∀ (f : ℕ → ℕ), IsMaximalAddFactorsCard f →
    Tendsto (fun n => f n / Real.log n) atTop atTop := by
```

### Quantitative Lean statements

Square root.

```lean
theorem quadraticBound (A : Finset ℕ) :
    A.card ≤ 3 * (Erdos126Reduction.P A) ^ 2 + 2 := by
```

Eighth root, followed by the erasure step.

```lean
theorem positive_card_bound (A : Finset ℕ) (hpos : ∀ a ∈ A, 0 < a) :
    A.card ≤ 1024 * ((∏ ⟨a, b⟩ ∈ A.offDiag, (a + b)).primeFactors.card + 1) ^ 8 := by

theorem card_bound_of_positive_bound
    (hpos : ∀ (A : Finset ℕ), (∀ a ∈ A, 0 < a) →
      A.card ≤ 1024 * ((∏ ⟨a, b⟩ ∈ A.offDiag, (a + b)).primeFactors.card + 1) ^ 8)
    (A : Finset ℕ) :
    A.card ≤ 1024 * ((∏ ⟨a, b⟩ ∈ A.offDiag, (a + b)).primeFactors.card + 1) ^ 8 + 1 := by
```

Fifth root.

```lean
theorem card_polynomial (A : Finset ℕ) :
    A.card ≤ 65 * ((sumProduct A).primeFactors.card + 1)^5 := by
```

Cube root.

```lean
theorem restricted_product_cubic_bound (A : Finset ℕ) :
    A.card ≤ 16+8*(restrictedSumProduct A).primeFactors.card^3 := by
```

### Limit wrappers

Part I proves the common transfer by attainment. The square-root wrapper bounds a uniform logarithmic target by taking square roots of $3(K\log n)^2<n-2$ for sufficiently large $n$ for any real $K$ and uses that the prime count is nonnegative. The eighth-root wrapper first shows that $f(n)\to\infty$ from the degree-eight bound. Taking logs and dividing by $f(n)$ gives $\log n/f(n)\to0$, and inversion gives the limit. The fifth-root wrapper proves the eventual bound for all sets in F19 and uses the natural ceiling of $K\log n$ in greatestness. The cubic wrapper first uses greatestness to get C12, then compares $16+8(\max(K,1)\log n)^3$ with $n$ for large $n$.

### Lean concordance for the square-root route

The Lean level index starts at zero and represents modulus $p^{k+1}$. The node representation pairs the level with the block. `Erdos126Orbit.family_disjoint_or_eq` (line 1020) proves the disjoint-or-equal property used to explain H2 and lies outside the root theorem's dependency cone. The root obtains laminarity through the nested-block results at lines 1598 and 1613.

| Statement | Declaration or derivation |
|---|---|
| H1 | `Erdos126PrimeCode.factorization_sum_le_of_color_eq` (107), `Erdos126PrimeFamily.color_separation` (1551) |
| H2 | `Erdos126Orbit.card_two_le_of_mem_family` (997), `Erdos126Orbit.nonself_of_mem_family` (1006), `Erdos126Orbit.family_disjoint_or_eq` (1020), `Erdos126Orbit.sum_cross_entries` (1127), `Erdos126Orbit.sum_same_entries_le` (1149), `Erdos126PrimeFamily.nodes_laminar` (1613), `Erdos126Kernel.qform_familyKernel` (540), `Erdos126Kernel.familyKernel_psd` (579) |
| H3 | `Erdos126Arithmetic.C_add_B_eq_log` (2122), `Erdos126Arithmetic.R_add_B_le_log_dist` (2145), `Erdos126Arithmetic.B_diag_le` (2133), `Erdos126Kernel.crossKernel_diag` (659), `Erdos126Arithmetic.R_lt_C` (2194) |
| H4 | `Erdos126Log.log_one_sub_mul_nonpos` (1314), `Erdos126Log.log_add_cnd` (1361), `Erdos126Arithmetic.B_psd` (2102), `Erdos126Arithmetic.C_cnd` (2162) |
| H5 | `Erdos126Kernel.signed_budget` (739), using `Erdos126Kernel.qform_sign_bound` (714) |
| H6 | `Erdos126Kernel.familyKernel_matching` (352), using `Erdos126Kernel.exists_minimal_support` (325) and `Erdos126Kernel.laminar_two_copy_matching` (272) |
| H7 | `Erdos126Kernel.cnd_geometry` (442), `Erdos126Kernel.cnd_matching_budget` (493) |
| H8 | `Erdos126Kernel.signed_family_card_bound` (811) |
| H theorem 1 | `Erdos126Arithmetic.card_le_three_sq` (2215), `Erdos126Arithmetic.quadraticBound` (2235) |
| H theorem 2 | `Erdos126Limit.uniformBound_of_quadratic` (2287), `Erdos126Reduction.tendsto_of_uniformBound` (1879), `Erdos126Limit.tendsto_of_quadratic` (2315), `Erdos126.erdos_126` (2337) |
| H corollary 3 | Apply `Erdos126Arithmetic.quadraticBound` (2235) to an attaining set from `Erdos126Reduction.attained` (1825) and take square roots. |

### Lean concordance for the eighth-root route

The depth in the text is one more than Lean's depth index.

| Statement | Declaration or derivation |
|---|---|
| E1 | `E126.ArithmeticPrime126.family` (2653), `E126.ArithmeticPrime126.opposition_eq` (2664), `E126.ArithmeticPrime126.agreement_le` (2679), with `E126.ArithmeticPrime126.maxDepth` (2633) |
| E2 | `E126.arithmeticModel_signed_le` (2848), `E126.arithmeticModel_signed_neg` (2874), `E126.arithmeticModel_opposition` (2832), `E126.arithmeticModel_cnd` (2888) |
| E3 | `E126.unsigned_energy_bound_of_nonpos` (1126), `E126.OppositionFamily.exists_diagonal_witness` (902), `E126.z_matrix_quad_le` (979) |
| E4 | `E126.LaminarFamily.pruning` (1531) |
| E5 | `E126.totalOpposition_diameter_bound_of_offDiag` (1249), `E126.exists_good_intermediate` (1195), `E126.cnd_triangle` (1010) |
| E6 | `E126.Spherical126.card_le_four_mul` (1690), `E126.Spherical126.card_finset_le_four_mul` (1795), `E126.Spherical126.trace_sq_le` (1670) |
| E7 | `E126.Capacity126.flat_independent_bound` (1888) |
| E8 | `E126.opposition_capacity` (1983), `E126.Capacity126.signed_approx` (1934), `E126.Capacity126.error_budget` (1942), `E126.Capacity126.count_budget` (1955), `E126.Packing126.card_le` (1822) |
| E9 | `E126.positive_card_bound` (3021), `E126.card_bound_of_positive_bound` (2976), `E126.maximal_polynomial_bound` (2994), `E126.polynomial_bound_tendsto` (2925), `E126.extremal_tendsto` (3039), `Erdos126.erdos_126` (3053) |

### Lean concordance for the fifth-root route

| Statement | Declaration or derivation |
|---|---|
| F1 | `Erdos126ValuationUnwinding.reflection_positive` (143, used at 179) |
| F2 | `Erdos126ValuationUnwinding.opposite_residue_colors` (279) |
| F3 | `Erdos126GeneralValuation.unit_unwound_lower` (428) |
| F4 | `Erdos126GeneralValuation.general_unwound_lower` (465, used at 687) |
| F5 | `Erdos126SignUnwinding.quad_upper_of_nonpos_offDiag` (32) |
| F6 | `Erdos126GcdEnergy.gcd_distance_energy_bound` (603, used at 1327. The pointwise distance comparison is `hlower` at 678. `Erdos126SignUnwinding.sign_unwinding_bound` (96), called at 713, proves the upper bound on the signed forms. Line 715 combines the bounds.) |
| F7 | `Erdos126GlobalPolynomial.exists_small_distance_row` (1322, used at 1373) |
| F8 | `Erdos126GcdAnchors.exists_small_weight_subset` (937, used at 1374) |
| F9 | `Erdos126GcdAnchors.log_base_quotient_le_sum_distance` (868, used at 913) |
| F10 | `Erdos126GcdAnchors.log_primitiveHeight_le_sum_distance` (902, used at 1388) |
| F11 | `Erdos126Anchors.exists_dvd_of_few_primes` (1008, used at 1148) |
| F12 | `Erdos126AffineAnchors.affine_star_parameter_bound` (1121, used at 1186) |
| F13 | `Erdos126AffineAnchors.scaled_anchor_quotient_bound` (1167, used at 1255. Lean erases $\lfloor x/g\rfloor$ from $B$. The erasure size bound `Erdos126AffineAnchors.card_le_erase_add_one` (1158) is used at 1183.) |
| F14 | `Erdos126AffineAnchors.scale_le_of_primitive` (1216, used at 1267) |
| F15 | `Erdos126AffineAnchors.primitive_height_from_scaled_anchors` (1246, used at 1315) |
| F16 | `Erdos126GlobalPolynomial.height_from_primitive_subset` (1299, used at 1394) |
| F17 | `Erdos126GlobalPolynomial.primitive_card_polynomial` (1339, used at 1462) |
| F18 | `Erdos126GlobalPolynomial.card_polynomial` (1442, used at 1493. Support monotonicity at 1435, erasure size bound used at 1446.) |
| F19 | `Erdos126GlobalPolynomial.uniform_superlog` (1469, used at 1528) |
| F20 | `Erdos126.erdos_126` (1523), with `Erdos126.IsMaximalAddFactorsCard` (1512) |

### Lean concordance for the cube-root route

All names in the table except the common root have prefix `Erdos126Adelic.`.

| Statement | Declaration or derivation |
|---|---|
| C1 | `normCauchy` (74), `cauchy_schur_step` (26), `normalized_block_det` (36), `normalized_succ_det` (78), `normalized_cauchy_det` (108), `normalized_cauchy_det_bounds` (127) |
| C2 | `pnHom` (158), `normalized_cauchy_norm_bound` (164, by induction on the first-point determinant recursion) |
| C3 | `reciprocal_norm_of_den_dvd` (275), `ball_ratio_identity` (263), `small_padic_ball_ratio` (249), `scaled_det_integral` (190), `denominator_ball_tax` (307–363) |
| C4 | `factorization_over_support` (540), `denominator_budget` (550) |
| C5 | `transport_identity` (210), `transport_den_bounds` (225), `transport_den_quasitriangle` (382), `denominator_quasitriangle` (417) |
| C6 | `high_prime_factor` (433) |
| C7 | `highBall` (454), `high_ball_card` (366), `highBall_card` (458) |
| C8 | `far_endpoint` (237), `cubic_bound_of_denominator_data` (492) |
| C9 | `small_denominator_card` (579) |
| C10 | `cardinality_of_denominator_support` (635) |
| C11 | `positive_integer_clique_bound` (675), `positive_finset_clique_bound` (704), `natural_finset_clique_bound` (717), `restricted_product_cubic_bound` (737) |
| C12 | `maximal_lower_bound_cubic` (756) |
| C13 | `ratio_tendsto_atTop_of_cubic_bound` (775), `erdos126_from_maximal_lower_bound` (810), `Erdos126.erdos_126` (832) |

## End notes

### The earlier logarithmic bound and two fixed shifts

Erdős and Turán credit Grünwald and Lázár with proposing the question about infinite positive sets and proving impossibility via Pólya's theorem. Stewart and Tijdeman II gives an elementary bound for the two-set version treated by Győry, Stewart and Tijdeman I. Theorem I of Erdős and Turán gives the finite exponential bound cited in the introduction, and their expectation on p. 609 puts the maximum positive-set size near linear in the number of allowed primes. In 1977 Erdős suggested improving the logarithmic bound to a power of $n$ for a product that includes diagonal sums. Bloom's source index for the restricted-sum question also lists three later papers by Erdős. [Erdős–Turán, pp. 608–609][et] · [Pólya][polya] · [Erdős, p. 36][erdos-manitoba] · [Later references indexed under #126][bloom] · [Stewart–Tijdeman II][gst-ii]

The square-root constant $+2$ is necessary at $A=\{0,1\}$, whose product is one.

In the fixed-shift argument of Erdős and Turán, each excessive prime power belongs to at most one shift because the gcd of two translates divides their difference. F11–F13 use the same observation after cancelling a common divisor, so it applies to the two coprime affine parameters. [Erdős–Turán, Theorem III and §5][et-iii]

Two distinct anchors $u,v$ in an $n$-element positive set $A$ with sum support $S$ give $n-2$ distinct positive pairs $(x+u,x+v)$ with fixed nonzero difference $u-v$. The primitive triples in Győry, Stewart and Tijdeman's argument satisfy
$$
(x+u)-(x+v)=(u-v)\cdot1,\qquad x\in A\setminus\{u,v\}.
$$
The last coordinate enforces primitivity. The two sums are supported on $S$, and $1$ has no prime factors. The difference $u-v$ is a coefficient, so its primes do not enter the support. If $|S|=r$, their bound is $3\cdot7^{2r+3}=1029\cdot49^r$. [Győry–Stewart–Tijdeman I, Lemma 4 and §3][gst] · [Evertse][evertse]

Győry, Stewart and Tijdeman III, §6, Lemma 2 gives the bound $4r+1$ for integer solutions of $X+Y=d$ supported on $S$ when the largest divisor of $|d|$ coprime to all primes of $S$ exceeds $\exp(((2r)^rP)^c)$. Here $d\ne0$, $P$ bounds the primes in $S$, and $c$ is an effective absolute constant. The two translates give the signed pair $(X,Y)=(x+u,-(x+v))$ with $d=u-v$. The size hypothesis can fail. For $(1,2,3)$ every anchor difference has prime-to-support part one. [Győry–Stewart–Tijdeman III, Lemma 2][gst-iii]

### Kernels and packing

The quadratic in E6 is nonpositive on the allowed off-diagonal inner products, and the dimension $r$ gives a lower bound on its sum over all pairs. This is the degree-two linear-programming argument for spherical codes. In E8 the small branch gives $128(r+1)^4$ and the large branch gives $320(r+1)^6+4(r+1)$. As $r+1\ge1$, both bounds imply the supplemental estimate $|I|\le324(r+1)^6$. The archive’s capacity declaration uses the eighth power. [Delsarte–Goethals–Seidel, Theorem 4.3 and Example 4.5][dgs]

Sra's scalar squared distance is $\log((a+b)/2)-\tfrac12\log a-\tfrac12\log b$. It induces the same quadratic form as $\log(a+b)$ on zero-sum vectors because the constant and the single-index terms vanish there. The zero-sum tests in H7 are inequalities for squared Hilbert-space distances. E2 expands the gcd term by divisor incidence, as in Smith matrices. The larger sieve likewise counts prime powers in differences, with the interval length bounding the logarithm of each difference. [Sra, Lemma 3.4][sra] · [Schoenberg][schoenberg35] · [Bhatia–Jain][bj15] · [Hong, Lemma 2.1][hong] · [Gallagher][gallagher] · [Croot–Elsholtz, Theorem 2][ce04]

### Checks and examples for the cubic route

Alon–Solymosi's Theorem 9 is a direct antecedent for restricted sums. Their rank argument uses a uniform bound for solutions of linear equations in a multiplicative group of finite rank, due to Evertse, Schlickewei and Schmidt. The ordinary sum matrix $(b_i+b_j)_{ij}=b\mathbf1^\top+\mathbf1 b^\top$ has rank at most two, and its off-diagonal entries lie in the multiplicative group generated by the $r$ sum primes. The rectangle difference in Definition 8 is
$$(2x)(y+z)-(x+z)(y+x)=-(x-y)(x-z),$$
where $x$ differs from both $y$ and $z$. It is therefore nonzero. For $r\ge1$, Theorem 9 with $D=3$ gives a bound depending only on $r$. If $r=0$, there can be at most one positive element, so allowing zero gives at most two points. Corollary 10 states the full-sumset application, including diagonal sums. The cubic route gets a polynomial bound by using the normalized reciprocal matrix, whose principal minors are positive on distinct positive inputs. [Alon–Solymosi, §5.1, Definition 8, Theorem 9 and Corollary 10][alon-solymosi] · [Evertse–Schlickewei–Schmidt][ess]

At $(1,2,3,1024)$ the six off-diagonal denominators, in lexicographic pair order, are $3,2,1025,5,513,1027$. The maximum $1027$ occurs at the anchors $3,1024$. The denominators from $2$ to those anchors are $5,513$. Since $5^4<1027<513^4$, the fourth-power test in C8 selects the denominator at $1024$. The denominator prime support is $S=\{2,3,5,13,19,41,79\}$, and $513=3^3\cdot19$. For $p=3$ the inequality $1027<3^{4\cdot7\cdot3}$ puts $2$ in $B_3(1024)$. For $(1,5,9)$ the denominators are $3,5,7$. At anchors $5,9$, the endpoints are covered using $7$, which misses $1$. The point $1$ is covered using $3$ or $5$, and neither of these primes covers either endpoint. The prime in the cover can therefore depend on the point.

Heath-Brown compares the prime divisibility of an interpolation determinant with its size to force vanishing. Salberger combines local divisors. C3 uses the same comparison to bound the number of points in a ball, since the Cauchy product gives a positive determinant. [Heath-Brown, §3, Lemma 6 and (3.9)][heath] · [Salberger, Lemma 1.4 and proof of Theorem 1.2][salberger]

## Bibliography

### Problem, archive and contemporary accounts

- Tom Adamczewski and Thomas F. Bloom. *FrontierMath Erdős*. arXiv:2609.25050 (2026). [Record][ab]
- Tom Adamczewski and Greg Burnham. *Announcing FrontierMath Erdős*. Epoch AI (2026). [Announcement][epoch]
- Thomas F. Bloom. *Erdős Problems*, problem #126. [Problem page][bloom]
- *A Two-Copy Proof of Erdős Problem 126*. GPT-generated exposition (2026), identified by the Plasma AI catalogue. [PDF][twocopy] · [Catalogue][wiki-digest]
- @remainder. *A paper written from a Lean proof of Erdős #126. Referees wanted.* OpenWitness, post 13118, 21 November 2026. [Post][ow]
- Plasma AI. *About Erdős Problems*, claim entries and library catalogue. [About][wiki-about] · [3 September claim][wiki-claim] · [Catalogue][wiki-digest] · [4 September claim][johnvictor]
- Tom Adamczewski. Lean archive for Erdős problem #126, with GPT-6 Astra's four resolution modules. [Pinned archive][archive]
- Google DeepMind. Formal Conjectures, Erdős problem #126. [Pinned Lean statement][fc]
- Louis P. Slothouber (exposition initiator). *Erdős problem 126: at least √((n − 2)/3) distinct prime divisors among the pairwise sums of n distinct non-negative integers (n ≥ 2)*. Lean Exposition Results, version 2, 27 November 2026. [Square-root release][half-v2]
- Louis P. Slothouber (exposition initiator). *Erdős problem #126: the primes dividing the pairwise sums of n integers*. Lean Exposition Results, version 2, 27 November 2026. [Eighth-root release][eighth-v2]
- Louis P. Slothouber (exposition initiator). *Erdős problem #126 and the fifth-root lower bound on the number of sum primes*. Lean Exposition Results, version 2, round 2, 28 November 2026. [Fifth-root release][fifth-v2]

### Number theory and sieve methods

- Jan-Hendrik Evertse, Hans Peter Schlickewei and Wolfgang M. Schmidt. *Linear equations in variables which lie in a multiplicative group*. Annals of Mathematics 155 (2002), 807–836. [Article][ess]
- Georg Pólya. *Zur arithmetischen Untersuchung der Polynome*. Mathematische Zeitschrift 1 (1918), 143–148. [Article][polya]
- Paul Erdős and Paul Turán. *On a problem in the elementary theory of numbers*. American Mathematical Monthly 41 (1934), 608–611. Theorem I and §§2–3, pp. 609–610. Theorem III and §5, pp. 609 and 611. [Article][et]
- Paul Erdős. *Problems in number theory and combinatorics*. Proceedings of the Sixth Manitoba Conference on Numerical Mathematics (1976), Congressus Numerantium 18 (1977), 35–58. [Scan][erdos-manitoba]
- Paul Erdős. *Some problems in number theory*. Octogon Mathematical Magazine 3(2) (1995), 3–5. [Bibliographic record][erdos-octogon]
- Paul Erdős. *Problems in number theory*. New Zealand Journal of Mathematics 26(2) (1997), 155–160. [Bibliographic record][erdos-nz]
- Paul Erdős. *Some of my favourite unsolved problems*. Mathematica Japonica 46(3) (1997), 527–537. [Issue contents][erdos-japonica]
- Paul Erdős and János Surányi. *Topics in the Theory of Numbers*. Translated by Barry Guiduli. Springer (2003), Ch. 6, Theorem 7, pp. 191–192. [Chapter][es]
- J.-H. Evertse. *On equations in S-units and the Thue–Mahler equation*. Inventiones Mathematicae 75 (1984), 561–584. [Article][evertse]
- P. Erdős, C. L. Stewart and R. Tijdeman. *Some diophantine equations with many solutions*. Compositio Mathematica 66 (1988), 37–56. [Theorem 1](https://www.numdam.org/item/CM_1988__66_1_37_0.pdf#page=4) · [Theorem 3][est-three]
- K. Győry, C. L. Stewart and R. Tijdeman. *On prime factors of sums of integers I*. Compositio Mathematica 59 (1986), 81–88. [Lemma 4 and §3][gst] · [§4, equation (13)][gst-13]
- C. L. Stewart and R. Tijdeman. *On prime factors of sums of integers II*. In *Diophantine Analysis*, London Mathematical Society Lecture Note Series 109, Cambridge University Press (1986), 83–98. [Chapter][gst-ii]
- K. Győry, C. L. Stewart and R. Tijdeman. *On prime factors of sums of integers III*. Acta Arithmetica 49 (1988), 307–312. [§6, Lemma 2][gst-iii]
- P. X. Gallagher. *A larger sieve*. Acta Arithmetica 18 (1971), 77–81. [Article][gallagher]
- Ernest S. Croot III and Christian Elsholtz. *On variants of the larger sieve*. Acta Mathematica Hungarica 103 (2004), 243–254. [Preprint][ce04]

### Kernels, matching and codes

- Philip Hall. *On representatives of subsets*. Journal of the London Mathematical Society s1-10 (1935), 26–30. Theorem 1, p. 27. [Article][hall]
- I. J. Schoenberg. *Remarks to Maurice Fréchet's article “Sur la définition axiomatique d'une classe d'espace distanciés vectoriellement applicable sur l'espace de Hilbert”*. Annals of Mathematics 36 (1935), 724–732. [Article][schoenberg35]
- Rajendra Bhatia and Tanvi Jain. *Mean matrices and conditional negativity*. Electronic Journal of Linear Algebra 29, 206–222, journal record 2015 and PDF imprint 2016. [Article][bj15]
- Rajendra Bhatia. *Infinitely divisible matrices*. American Mathematical Monthly 113 (2006), 221–235. [Article][bhatia06]
- Roger A. Horn. *The theory of infinitely divisible matrices and kernels*. Transactions of the American Mathematical Society 136 (1969), 269–286. [Article][horn69]
- Suvrit Sra. *Positive definite matrices and the S-divergence*. [Preprint, Lemma 3.4][sra]
- Shaofang Hong. *Infinite divisibility of Smith matrices*. Acta Arithmetica 134 (2008), 381–386. [Preprint][hong]
- P. Delsarte, J. M. Goethals and J. J. Seidel. *Spherical codes and designs*. Geometriae Dedicata 6 (1977), 363–388. [Article][dgs]

### Determinants and fractions

- Augustin-Louis Cauchy. *Mémoire sur les fonctions alternées et sur les sommes alternées*. Exercices d’analyse et de physique mathématique, vol. II (1841). Reprinted in *Œuvres complètes*, series II, vol. XII (1916), 173–182. [Publisher record][cauchy-record] · [Historical locator, equation (10), p. 177, not reverified][cauchy]
- Christian Krattenthaler. *Advanced Determinant Calculus*. Séminaire Lotharingien de Combinatoire 42 (1999), article B42q. [§2.1, equation (2.7)][kratt]
- James Demmel. *Accurate SVDs of Structured Matrices*. LAPACK Working Note 130, University of Tennessee Computer Science Report UT-CS-97-375 (1997). [§4, Algorithm 3][demmel]
- James Demmel, Ioana Dumitriu, Olga Holtz and Plamen Koev. *Accurate and efficient expression evaluation and linear algebra*. Acta Numerica 17 (2008), 87–145. [§2.3.5, p. 101][ddhk]
- Noga Alon and József Solymosi. *Rank of Matrices with Entries from a Multiplicative Group*. International Mathematics Research Notices 2023, 12383–12399. [§5.1, Definition 8, Theorem 9 and Corollary 10][alon-solymosi] · [Evertse–Schlickewei–Schmidt][ess]
- Jürgen Neukirch. *Algebraic Number Theory*. Translated by Norbert Schappacher. Springer (1999), Ch. II, §2, p. 107, and §3, pp. 119–120. [Proposition (3.8)][neukirch]
- D. R. Heath-Brown. *The density of rational points on curves and surfaces*. Annals of Mathematics 155 (2002), 553–598. [§3, pp. 570–572][heath]
- Per Salberger. *Counting rational points on projective varieties*. Proceedings of the London Mathematical Society 126 (2023), 1092–1133. [Lemma 1.4][salberger] · [Published article](https://doi.org/10.1112/plms.12508)
- Victor Shoup. *A Computational Introduction to Number Theory and Algebra*. Cambridge University Press, first edition (2005). [§1.3, equation (1.10)][shoup]

[ess]: https://annals.math.princeton.edu/2002/155-3/p04
[ab]: https://arxiv.org/abs/2609.25050v1
[ab-distinct]: https://arxiv.org/html/2609.25050v1#S4.SS2
[ab-126]: https://arxiv.org/html/2609.25050v1#A2.SS3
[epoch]: https://epoch.ai/latest/announcing-frontiermath-erdos
[bloom]: https://www.erdosproblems.com/126
[twocopy]: https://www.erdosproblems.com/static/126-proof.pdf
[ow]: https://openwitness.net/p/13118
[wiki-about]: https://erdosproblems.ai/about
[wiki-claim]: https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_03_adamczewski
[wiki-digest]: https://erdosproblems.ai/wiki/library/arithmetic_functions/adamczewski_2026_erdos126
[johnvictor]: https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_04_johnvictor36
[archive]: https://github.com/tadamcz/erdos126/tree/158bfe26a3c13309613fe997f6f622f4ef3a5c17
[fc]: https://github.com/google-deepmind/formal-conjectures/blob/488aade228ec37880b8fec178c173c07d279bb53/FormalConjectures/ErdosProblems/126.lean#L26-L39
[et]: https://www.renyi.hu/~p_erdos/1934-03.pdf
[et-lemma]: https://www.renyi.hu/~p_erdos/1934-03.pdf#page=2
[et-halves]: https://www.renyi.hu/~p_erdos/1934-03.pdf#page=3
[et-iii]: https://www.renyi.hu/~p_erdos/1934-03.pdf#page=4
[polya]: https://link.springer.com/article/10.1007/BF01203608
[erdos-manitoba]: https://renyi.hu/~p_erdos/1977-28.pdf#page=2
[erdos-octogon]: https://emis.muni.cz/classics/Erdos/cit/96041777.htm
[erdos-nz]: https://emis.muni.cz/classics/Erdos/cit/98015178.htm
[erdos-japonica]: https://www.jams.jp/notice/mj/46-3.html
[es]: https://doi.org/10.1007/978-1-4613-0015-1_6
[evertse]: https://doi.org/10.1007/BF01388644
[gst]: https://www.numdam.org/item/CM_1986__59_1_81_0.pdf#page=5
[gst-13]: https://www.numdam.org/item/CM_1986__59_1_81_0.pdf#page=7
[gst-ii]: https://doi.org/10.1017/CBO9780511721304.006
[gst-iii]: https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/acta-arith-1988.pdf#page=4
[est-three]: https://www.numdam.org/item/CM_1988__66_1_37_0.pdf#page=14
[gallagher]: https://doi.org/10.4064/aa-18-1-77-81
[ce04]: https://ecroot.math.gatech.edu/gallagher.pdf
[hall]: https://doi.org/10.1112/jlms/s1-10.37.26
[dgs]: https://www.math.unipd.it/~alvise/PHD_2024/LEZIONI/SPHERE/PDF_SPHERE/DELSARTE%20Spherical%20codes%20and%20designs.pdf
[bhatia06]: https://doi.org/10.1080/00029890.2006.11920300
[horn69]: https://doi.org/10.1090/S0002-9947-1969-0264736-5
[sra]: https://arxiv.org/pdf/1110.1773v4
[schoenberg35]: https://doi.org/10.2307/1968654
[bj15]: https://journals.uwyo.edu/index.php/ela/article/view/1495
[hong]: https://arxiv.org/abs/0808.3550
[cauchy-record]: https://www.cambridge.org/core/books/abs/oeuvres-completes/memoire-sur-les-fonctions-alternees-et-sur-les-sommes-alternees/31524DAEF99769C7EC05D6845E3B9B76
[cauchy]: https://upload.wikimedia.org/wikipedia/commons/c/c8/%C5%92uvres_compl%C3%A8tes_d%27Augustin_Cauchy_%28IA_oeuvresdaugusti212caucrich%29.pdf#page=189
[kratt]: https://arxiv.org/pdf/math/9902004v3#page=6
[demmel]: https://www.netlib.org/lapack/lawnspdf/lawn130.pdf#page=6
[ddhk]: https://people.eecs.berkeley.edu/~demmel/Demmel_pubs_07_11_final/B15_ActaNumerica08.pdf#page=15
[alon-solymosi]: https://web.math.princeton.edu/~nalon/PDFS/subspacem8.pdf#page=7
[neukirch]: https://www.math.toronto.edu/~ila/Neukirch_Algebraic_number_theory.pdf#page=132
[heath]: https://arxiv.org/pdf/math/0405392v1#page=18
[salberger]: https://research.chalmers.se/publication/535246/file/535246_Fulltext.pdf#page=8
[shoup]: https://assets.cambridge.org/97805218/51541/excerpt/9780521851541_excerpt.pdf#page=9
[half-lean]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/Erdos126/Resolutions/Erdos126_104usd_15h.lean
[eighth-lean]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/Erdos126/Resolutions/Erdos126_132usd_25h.lean
[fifth-lean]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/Erdos126/Resolutions/Erdos126_133usd_17h.lean
[cubic-lean]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/Erdos126/Resolutions/Erdos126_81usd_13h.lean
[toolchain]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/lean-toolchain
[manifest]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/lake-manifest.json#L4-L13
[comparator]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/comparator.json
[formalization]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/formalization.yaml#L74-L81
[solution]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/Solution.lean#L1-L11
[eighth-signs]: https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/Erdos126/Resolutions/Erdos126_132usd_25h.lean#L319-L324
[half-v2]: ../n-half/v2/exposition.md
[eighth-v2]: ../n-eighth/v2/exposition.md
[fifth-v2]: ../n-fifth/v2/exposition.md
