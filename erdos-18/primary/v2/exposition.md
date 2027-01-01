# Short sums of distinct divisors of factorials

> **Exposition only.** The Lean proof is by vinnor. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Version 2, revised 1 December 2026.

> AI models automatically generated, revised and reviewed this exposition from the Lean proof. No human has checked the mathematics in this exposition. The project deliberately excluded vinnor's Hexagon manuscript and repository proof notes from the models' reading.

## Abstract

For every $n\ge2$, every integer from $1$ to $n!$ is a sum of distinct divisors of $n!$ with at most $C(\log n)^3\log\log(n+16)$ terms for one absolute constant $C$. This Lean theorem by vinnor lowers the exponent in the earlier factorial bound for Erdős problem 18 from $9$ to $3$, with the extra $\log\log(n+16)$ factor. Counting gives a lower bound of order $(\log n)^2$. The proof uses successive division in radices of different sizes to reduce the target to digits and a final quotient. To construct a digit, the proof builds a random sum modulo a product of primes. In each round it draws a uniformly random subset of a prescribed size from a pool of small primes and uses their product in the next divisor. Entropy growth shows that the resulting sums cover enough residues for two such runs to reach any residue. A binary correction gives the exact digit, and recursion at half the factorial index handles the final quotient.

## Introduction

Following A. K. Srinivasan, call a positive integer $N$ practical if every integer $1\le t\le N$ is a sum of distinct positive divisors of $N$. For practical $N$, let $h(N)$ be the least integer $k$ such that at most $k$ terms suffice for every such target. Write $\log$ for the natural logarithm, $\log_2$ for the binary logarithm, and $\ell(z)=\log\log(z+16)$. [Srinivasan, as cited by Weingartner, §1 and reference 9][Weingartner]

### Main theorem

$$
\begin{gathered}
\exists C\in\mathbb R\quad\forall n\in\mathbb Z_{\ge2}\quad
\forall t\in\{1,\ldots,n!\}\quad\exists S\subseteq\{d\in\mathbb Z_{>0}:d\mid n!\}:\\
\sum_{d\in S}d=t,\qquad |S|\le C(\log n)^3\log\log(n+16).
\end{gathered}
$$

The shift makes $\ell(n)$ positive throughout the stated range. Lean verifies the displayed factorial theorem with the axiom dependencies listed in Appendix B. [Lean release][Release] · [Lean concordance](#appendix-b-lean-concordance)

### Erdős problem 18 and earlier bounds

Erdős's three questions ask whether

- (a) $h(m)<(\log\log m)^C$ for some fixed $C>0$ and infinitely many practical integers $m$,
- (b) $h(n!)<n^\varepsilon$ for each $\varepsilon>0$ and all sufficiently large $n$ depending on $\varepsilon$, and
- (c) $h(n!)<(\log n)^C$ for some fixed $C>0$ and all sufficiently large $n$.

The problem page uses targets strictly below the practical integer. Including the integer itself gives the same $h$ for $m\ge2$, since $m$ needs just one divisor. [Erdős, 1981, p. 172][Erdos81] · [Erdős, 1995, problem 13][Erdos95] · [Erdős problem 18][Problem] · [Formal Conjectures, parts (a)–(c)][FC]

All three questions had affirmative answers before vinnor's release of 27 November 2026. For (a), Liam Price prompted GPT-5.6 Sol Pro to produce the proof he posted as *Sparse Divisor Sums*. Wouter van Doorn and GPT-6 Astra Pro simplified the proof and obtained the explicit bound $h(m)\le(14/\log 2)(\log\log m)^2$ on an infinite sequence of practical integers. [van Doorn and GPT-6 Astra Pro, Theorem 1.1 and bibliography][VD]

For (b), Jensen Kohlmeyer and Liam Kruer obtained the subpower bound in their manuscript dated 16 September 2026. The formal account of part (b) is the Lean proof submitted by Kohlmeyer under the handle JenW1N and approved by Conjectures.io on the same date. [Kohlmeyer and Kruer, cited by Howe et al., reference 1][Howe] · [Accepted Lean submission][Jen] · [Contributor attribution][HoweCredit]

For (c), Will Howe, Grant Huffman, Jensen Kohlmeyer and Liam Kruer proved $h(n!)=O((\log n)^9)$ in their preprint released on 20 November 2026. Corollary 6 derives affirmative answers to all three questions. Their companion Lean development verifies the ninth-power bound and the three Formal Conjectures targets, as described in §9. [Howe et al., Theorem 1, Corollary 6 and §9][Howe] · [Hexagon release record][HoweRecord]

Vinnor's theorem reduces the factorial upper bound to $O((\log n)^3\ell(n))$. This implies (c) and, since every fixed power of $\log n$ is eventually smaller than $n^\varepsilon$ for each $\varepsilon>0$, also (b). For (a), take the practical integers $m=n!$. Since $\log\log(n!)\sim\log n$, we eventually have $h(m)<(\log\log m)^4$. These implications are given here in prose. The pinned Lean release proves the displayed factorial bound directly. [Lean release][Release] · [Main declaration][Root]

Counting gives a lower bound of order $(\log n)^2$. Let $D=\tau(n!)$, the number of divisors of $n!$, and $k=h(n!)$. Pad each representing list to length $k$ with zeros. Each word from the $D+1$ symbols has one sum, so $n!\le(D+1)^k$. Since $\log(D+1)=O(n/\log n)$ and $\log(n!)\sim n\log n$, we have $h(n!)=\Omega((\log n)^2)$. [Erdős, S. W. Graham, Ivić and Pomerance, Theorem 1][EGIP] · [Hughes, Remark 2][Hughes]

Erdős's factorial induction gives a linear bound. He divides the target by $n$, represents the quotient using divisors of $(n-1)!$, and uses a nonzero remainder as one divisor. The packing step here chooses the radices by factoring part of the host before seeing the target. [Erdős, Auxiliary Lemma 1, equation (22)][Erdos50] · [Erdős and Graham][EG]

The greedy divisor-subtraction methods of Tenenbaum and Yokota, Yokota, and Hughes use estimates for gaps between divisors. Tenenbaum and Yokota obtain $O(n/(\log n)^{1/2-\varepsilon})$ for each fixed $0<\varepsilon<1/2$. Hughes reports the same exponent for Yokota's 1995 note and uses the divisor gaps of Berend and Harmse to obtain $(2\log 2+o(1))n/\log n$. Tenenbaum's earlier work studies the divisor gaps of factorials and least common multiples. [Tenenbaum and Yokota, Lemma 4][TY] · [Yokota 1995, bibliographic record][Yokota95] · [Berend and Harmse, Theorem 2][BH] · [Hughes, Theorem 1 and Remarks 2–3][Hughes] · [Tenenbaum, 1987][Ten87] · [Corrigendum][Ten00]

In 1995, Erdős wrote that Vose had proved $h(n!)<c\sqrt n$ and asked whether a fixed power of $\log n$ would suffice. Yokota gives a different account of Vose's result. He describes Vose's bound as $h(N)=O(\sqrt{\log N})$ along a particular sequence of practical numbers built from powers of two and squares of distinct odd primes. Yokota proves a matching order on that sequence. We could not confirm that Vose proved the factorial estimate Erdős attributed to him. [Erdős, problem 13][Erdos95] · [Vose 1984][Vose84] · [Vose 1985][Vose85] · [Yokota, introduction, §2 and Corollary 1][Yokota]

Saias studies integers with dense divisors, Weingartner counts practical integers up to a given size, and Melfi studies sums of practical integers. The quantity $h(N)$ measures the number of divisors needed for targets within one practical integer. [Saias][Saias] · [Weingartner, Theorem 1][Weingartner] · [Melfi][Melfi]

### Where the term count comes from

At scale $m$ reserve a divisor $M(m)$ of $m!$ with $\log M(m)=O(m)$. A set of primes above $m/2$, called the strip, has product $P$ and gives an exponentially large radix cap $K_m=\lfloor P/m^5\rfloor$. Proposition 3 supplies these strips above a fixed cutoff $m_*$, with a constant $c>0$ controlling the lower bound on the log radix. Even the lower bound on $m_*$ from Proposition 3 is about $2\cdot10^{28}$, so these constants give an asymptotic estimate. At the outer scale, factoring $n!/M(n)$ into radices at most $K_n$ takes $O(\log n)$ blocks, since $\log(n!/M(n))=O(n\log n)$ and the log of a nonfinal radix is $\Omega(n)$.

To make one digit, choose a strip subproduct $P'$ and cover the residues modulo $P'$ with short sums of divisors of $M(m)$. Start at residue zero and add one randomly chosen divisor per round, using a fresh prime tag to distinguish terms chosen in different rounds. The divisor uses the product of a uniformly chosen $r$-element subset of the pool, where the round chooses $r$ from the law of the running sum. If $X$ is that law on the residues, its entropy is $H(X)=-\sum_\xi X(\xi)\log X(\xi)$, with $0\log0=0$. Its deficit is $\log P'-H(X)$, the shortfall from uniform entropy.

For independent $X,Y$ in a field of size $q$, the entropy gained by adding $Y$ is at most $H(Y)$, since the sum is a function of the pair. The initial deficit of $X$ can be as large as $\log q$. In Proposition 4, the guaranteed fraction of deficit recovered is proportional to the increment entropy after the small-atom correction, divided by $\log q$. In the covering proof we use $\log q\le\log m$, which gives the factor $\log m$ in the denominator. Choosing which coordinates receive the increment costs the factor $\ell(m)+4$. A round thus removes at least a fraction $\eta_m=1/[193600\log m\,(\ell(m)+4)]$ of the remaining deficit. The starting deficit is $O(m)$, so $O((\log m)^2\ell(m))$ rounds bring it below $\log 2$.

Since $H(X)\le\log|\operatorname{supp} X|$, where the support is the set of positive-mass residues, each completed run reaches more than half the residues. Use two runs with disjoint tags. For any target residue $y$, the first support meets $y$ minus the second support because the two sizes sum to more than $P'$. Adding the corresponding two tagged sums reaches $y$. Choose $P'$ small enough for the sum $s$ to fit below the digit $x$ and large enough that $(x-s)/P'$ is polynomial in $m$. Its binary expansion adds only $O(\log m)$ terms.

A large final quotient below $M(m)$ admits a lift modulo the full strip $P$. After subtraction and division by $P$, the new target is below $M(m_0)U$ with $m_0=\lfloor m/2\rfloor$ and $U=M(m)/(PM(m_0))$. Now $\log U=O(m)$ against a half-scale log radix of order $m$, so each halving uses $O(1)$ new digits and recurses on one quotient. A halving adds one modular sum and the new digit terms, for a total of $O((\log m)^2\ell(m))$ at that scale. Summing over the $O(\log n)$ halvings gives $O((\log n)^3\ell(n))$ terms for the tail. The $O(\log n)$ outer digits give the same bound.

### One covering round

The Chinese remainder theorem identifies a residue modulo the strip subproduct $P'$ with one coordinate per prime $q_i\mid P'$. Fix the coordinate order. The conditional deficit at coordinate $i$ is $\log q_i$ minus the entropy of that coordinate given the preceding coordinates. Even uniform marginals can leave a joint deficit when the coordinates are dependent. The conditional deficits add up to the joint deficit.

Let $N$ be the size of the pool, the primes at most $m/8$. Rank the conditional deficits of the input law from largest to smallest, writing $\delta_{(r)}$ for rank $r$. Over ranks $r$ from one up to the number of coordinates, maximize $\delta_{(r)}r\log(N/r)$ and call the top $r$ coordinates active. The original coordinate order still defines the conditional entropies. Each supported input has a representation using one divisor for each tag already used.

The round chooses its active set from the input law, then samples its increment independently of the input residue. Draw an unordered $r$-element subset $I$ uniformly from the pool. Independently of $I$ and of each other, draw $a_1,a_2$ uniformly from the smooth integers $\mathcal A_b$, the positive integers at most $\lfloor14b/25\rfloor$ with prime factors at most $\lfloor7b/25\rfloor$. The band from Proposition 3 puts the strip and tags above this multiplier range. With a fresh tag $\tau$, the divisor added in the round is
$$
d=\underbrace{\tau}_{\text{fresh tag}}\,
  \underbrace{a_1a_2}_{\text{shared multipliers}}\,
  \underbrace{P_{\rm inact}}_{\text{product of inactive primes}}\,
  \underbrace{\prod_{p\in I}p}_{\text{one pool product}} .
$$
Every active field receives the same product reduced modulo its prime. Every inactive coordinate is zero. The tag, multipliers and inactive primes are units modulo the active product $P_{\rm act}$, and the pool product satisfies
$$
\prod_{p\in I}p\le(m/8)^r<(m/2)^r<P_{\rm act}.
$$
For fixed multipliers, cancel the units to recover the pool product as an integer and then recover $I$ by unique factorization. This gives $\log\binom Nr\ge r\log(N/r)$ units of noise entropy on the active coordinates. The least active deficit is $\delta_{(r)}$, which explains the score. Summing the reciprocal rank weights $1/[r\log(N/r)]$ bounds the loss from selecting one set by $\ell(m)+4$.

When the input already varies on active coordinates, different input and increment pairs can give the same output even if all increments are distinct. Averaging over all nonzero slopes spreads each nonzero difference of increments uniformly over the nonzero displacements of a prime field. Proposition 5 shows that the two draws supply a fixed fraction of the uniform weight for each slope in every field. Proposition 6 uses that gain to contract the deficit and preserves the support invariant by appending one divisor with the fresh tag.

For a small CRT example take strip primes $37,41,43$, pool $\{2,3,5,7,11,13\}$ and tag $47$. Start with the uniform law on $(0,j,0)$ for $j\in\mathbb F_{41}$. In the order $37,41,43$ the conditional deficits are $\log37,0,\log43$. The scores for one, two and three active fields are $\log6\log43$, $2\log3\log37$ and $0$. The two largest deficits occur at $37$ and $43$, and their score wins. With $a_1=2$, $a_2=3$ and $I=\{2,5\}$ the lift is $47\cdot6\cdot41\cdot10=115620$, with tuple $(32,0,36)$. Each of the fifteen pool pairs gives a distinct active tuple. The input varies only on the inactive field, so for this fixed multiplier pair the sum is uniform on $41\cdot15$ tuples and gains exactly $\log15$ in entropy. The same count holds for any fixed pair of unit multipliers. Mixing over the draws preserves the lower bound $\log15$ by concavity.

## Proof of the main theorem

We use the following multiplication step. If every $0\le x<M$ has a representation by distinct positive divisors of $M$ and $1\le a\le M$, the same holds below $aM$. Write $x=aq+r$ with $0\le r<a$. Both $q$ and $r$ are below $M$. Keep the terms for $r$ and multiply the terms for $q$ by $a$. The former are below $a$, the latter are at least $a$, and all divide $aM$. This proof applies to composite multipliers and repeated prime factors. The classical Stewart–Sierpiński criterion characterizes practical numbers by their prime factorizations. [Stewart][Stewart] · [Sierpiński, Theorem 1][Sierpinski] · [Weingartner, equation (1)][Weingartner]

The endpoint $t=n!$ uses $\{n!\}$. For bounded $n$ practicality suffices. For $1!,2!,3!$, use zero, the available singletons, and $4=1+3$, $5=2+3$ below $3!$. For $n\ge4$ apply the multiplication step with $a=n\le(n-1)!$. Since $(\log n)^3\ell(n)>0$ for $n\ge2$, a constant covers every cost below the fixed threshold $m_*$. The Lean proof uses the dyadic estimate in Proposition 11 for this branch.

For $n\ge m_*$ choose the strip supplied by Proposition 3 with $m=n$. Its product $P$ sets the cap $K_n=\lfloor P/n^5\rfloor$. Reserve $M(n)\mid n!$ by Proposition 2. Every prime factor of $U=n!/M(n)$ is at most $n$. Proposition 1 with $A=n$ and $K=K_n$ gives $v$ blocks. For $v\ge1$, the length inequality and Proposition 3 give
$$
(v-1)\frac{cn}{32}\le (v-1)\log\lfloor K_n/n\rfloor\le\log U\le n\log n.
$$
Thus $v\le 1+(32/c)\log n$, which also holds for $v=0$. Proposition 7 represents each digit below $K_n$ with at most $C_d(\log n)^2\ell(n)$ terms, with $C_d$ as in Proposition 8. Proposition 8 represents the final quotient below $M(n)$ with at most $C_t(\log n)^3\ell(n)$ terms. Proposition 1 assembles the exact sum with at most $v C_d(\log n)^2\ell(n)+C_t(\log n)^3\ell(n)$ distinct divisors of $n!$. One constant covers this bound, the bounded indices and the endpoint.

## Proposition 1. Packing and exact mixed radix

For a nonnegative integer $W$, a representation of $x$ in $W$ is a finite set of positive integers dividing $W$ whose sum is $x$.

**Packing**

$$
\begin{gathered}
\text{For all integers }A\ge1,\ K\ge A,\ U\ge1
\text{ with every prime factor of }U\text{ at most }A,\\
U=B_1\cdots B_v,\quad 1\le B_i\le K,\quad
\lfloor K/A\rfloor^{\max(v-1,0)}\le U
\quad\text{for some }v\ge0.
\end{gathered}
$$

**Representation**

$$
\begin{gathered}
\text{For any integers }W,K\ge0\text{ and list }1\le B_i\le K\text{ with product }U,\\
\text{and any }L_d,L_t\in\mathbb R,\\
\text{if every integer }0\le r<K\text{ has a representation in }W\text{ of size at most }L_d\\
\text{and every integer }0\le x<W\text{ one of size at most }L_t,\text{ then every integer }\\
0\le y_{\rm mix}<WU\text{ has a representation in }WU\text{ of size at most }vL_d+L_t.
\end{gathered}
$$
**Proof.** At each step take the largest divisor $B_i\le K$ of the remaining factor. Stop when the remainder is at most $K$ and take it as the final block. If the remainder exceeds $K$, multiplying $B_i$ by any prime factor of its quotient would exceed $K$, by maximality. That prime is at most $A$, so $B_i>K/A$. This gives the length inequality by multiplying the lower bounds on all nonfinal blocks.

The blocks depend only on $U$ and $K$. If $W=0$ the representation assertion is vacuous. Otherwise use successive Euclidean divisions, with a zero digit at a radix-one position.

Divide $y_{\rm mix}$ by $B_1$, then the quotient by $B_2$, and so on. The final quotient is below $W$. A digit at position $i$ is below $B_i$ and is represented in $W$. Scale each of its terms by $B_1\cdots B_{i-1}$, with the empty product equal to one. Substituting the division equations in order gives the sum of the scaled digits plus $U$ times the final quotient. Each scaled term divides $WU$ and is strictly below $B_1\cdots B_i$, since the positive digit terms are individually at most the digit. All terms from higher positions are at least $B_1\cdots B_i$. Scaling the tail by $U$ has the same separation property. Zero digits and zero tail contribute empty sets. Summing the scaled representations gives $y_{\rm mix}$ with the asserted length. [Knuth, vol. 2, 3rd ed., §4.1, equations (9)–(10)][Knuth]

### Worked example

Take $W=6$, $A=3$, $K=4$, $U=12$ and $y_{\rm mix}=53$. The primes of $U$ are $2,2,3$, so packing gives $B_1=4$ and $B_2=3$. All digits below four and tails below six are representable by divisors of six, with at most two terms: $0,1,2,3$ use the empty set or singletons, $4=1+3$, and $5=2+3$. Now $53=4\cdot13+1$ and $13=3\cdot4+1$. The two digits are $1,1$ and the tail is $4$. Their scaled representations give $1+4+12+36=53$. The terms are distinct divisors of $72=WU$ and lie in disjoint intervals $[1,4)$, $[4,12)$ and $[12,\infty)$.

A block of size one requires only the digit zero. When $U=1$ the entire target is the tail.

## Proposition 2. The reserved divisor

Write $J(z)$ for the product of the odd primes at most $z$, and $\Pi(z)$ for the product of all primes at most $z$. Set
$M(m)=2^{\lfloor m/4\rfloor}\Pi(m)\Pi(\lfloor m/3\rfloor)^2 \Pi(\lfloor\sqrt m\rfloor)^{2\lfloor\log_2m\rfloor}$ for $m\ge1$.

$$
\forall m\in\mathbb Z_{\ge4096},\qquad M(m)\mid m!,\qquad M(m)\le 2^{6m}.
$$

**Proof.** The strip and tag primes are distinct and above $m/2$, so each uses one copy from $\Pi(m)$. The multiplier cutoffs in Proposition 5 give integers at most $m$ with prime factors at most $7m/25$. Proposition 3's pool uses primes at most $m/8$. For $\sqrt m<p\le m/3$, each multiplier and the pool product can use at most one copy of $p$, giving the three copies in $\Pi(m)\Pi(\lfloor m/3\rfloor)^2$. For $p\le\sqrt m$, each multiplier uses at most $\lfloor\log_2m\rfloor$ copies because it is at most $m$, so the last primorial layer supplies the two additional allowances. The factor $2^{\lfloor m/4\rfloor}$ supplies binary corrections. The size bound controls the initial entropy deficit and the number of extra half-scale digits.

Legendre's valuation formula gives $v_p(m!)=\sum_{j\ge1}\lfloor m/p^j\rfloor$, hence $v_p(m!)\ge\lfloor m/p\rfloor$. For odd $p\le\sqrt m$ the layer requires $3+2\lfloor\log_2m\rfloor$ copies. For $\sqrt m<p\le m/3$ it requires three, and for $m/3<p\le m$ it requires one. Extending the three-copy layer past $m/3$ would lose its direct valuation guarantee. For $p=2$ the three primorial layers each contribute as for other small primes, and the separate binary layer adds $\lfloor m/4\rfloor$. The first term of Legendre's formula covers their sum since $3+2\lfloor\log_2m\rfloor\le\lfloor m/4\rfloor$.

For the small-prime valuation put $e_m=\lfloor\log_2m\rfloor\ge12$. Then $\lfloor\sqrt m\rfloor\ge 2^{\lfloor e_m/2\rfloor}\ge 3+2e_m$, the last inequality following for $e_m=12,13$ and then by doubling every two steps. This also gives $4\lfloor\sqrt m\rfloor e_m\le m$: indeed $2^{\lfloor e_m/2\rfloor}\ge 4e_m$ for $e_m=12,13$ and hence for all larger $e_m$. Using the Chebyshev primorial bound $\prod_{p\le z}p\le4^z$, the respective binary logarithms of $2^{\lfloor m/4\rfloor},\Pi(m),\Pi(\lfloor m/3\rfloor)^2,\Pi(\lfloor\sqrt m\rfloor)^{2e_m}$ are bounded by $m,2m,2m,m$. Their sum is at most $6m$. [Mathlib, primorial bound][Primorial]

## Proposition 3. Prime bands and the exponential radix

Let $b_*=4\cdot4^{45}$ and $\mathcal P_m=\{p\le\lfloor m/8\rfloor:p\text{ prime}\}$. For integer $m>1$ put $\eta_m=1/[193600\log m\,(\ell(m)+4)]$ and $R_m=\lceil\eta_m^{-1}\log(12m)\rceil$. Say $(b,\mathcal Q,\mathcal T)$ is admissible at $m$ if $b$ is an integer, $b_*\le b\le m$, the finite sets $\mathcal Q,\mathcal T$ are disjoint, and every $q\in\mathcal Q\cup\mathcal T$ is prime with $\lfloor m/2\rfloor<q$ and $\lfloor14b/25\rfloor<q\le b$. Write $P=\prod_{q\in\mathcal Q}q$ and $K_m=\lfloor P/m^5\rfloor$ for such a strip.

**Band**

$$
\begin{gathered}
\exists c>0,\ m_{\rm band}\in\mathbb Z,\quad m_{\rm band}\ge\max(4096,2b_*)\quad
\forall m\in\mathbb Z_{\ge m_{\rm band}}\quad
\exists (b,\mathcal Q,\mathcal T)\text{ admissible at }m:\\
|\mathcal Q|,|\mathcal T|\ge cm/\log m,\qquad
12\le |\mathcal Q|\le\lfloor |\mathcal P_m|/2\rfloor,\qquad |\mathcal P_m|\ge8.
\end{gathered}
$$

**Threshold**

$$
\begin{gathered}
\text{For every }c>0,\ m_{\rm band}\in\mathbb Z_{\ge0}\text{ there is an integer }\\
m_*\ge\max(2m_{\rm band}+4,16384,\lceil64/c\rceil+16)
\text{ such that for every integer }m\ge m_*:\\
2R_m\le cm/\log m,\qquad 12\log m+4\le cm/4.
\end{gathered}
$$

**Radix bound**

$$
\begin{gathered}
\text{If the preceding band bounds also hold, then }\quad
K_m\ge m,\qquad
\lfloor K_m/m\rfloor\ge 2^{\lfloor cm/8\rfloor},
\qquad \log\lfloor K_m/m\rfloor\ge cm/32.
\end{gathered}
$$

The common band lets the same multipliers act in every strip field. The interval for their values has room for more than half the units of any strip field, and its upper endpoint keeps every multiplier a unit. The cutoff on their prime factors retains enough of that interval for the overlap argument in Proposition 5. Each covering round uses a fresh tag. The tail can delete eleven primes because the strip contains at least twelve. The strip's exponential size lets the radix cap retain an exponential lower bound after division by $m^5$. In the digit proof, a modular sum is below $m^5P'$, so choosing $P'\le x/(2m^5)$ leaves room to subtract it from the target $x$.

**Proof.** Erdős's quantitative Bertrand estimate gives at least $c_B z/\log z$ primes in $(z,2z]$ for some $c_B>0$ and all large $z$. Chebyshev's lower bound gives a pool of size at least $(c_0/16)m/\log m$ for a constant $c_0>0$ and large $m$. [Erdős, §6, equation (10)][Erdos32] · [Chebyshev, §§ V–VI][Chebyshev]

The lower endpoint of $(\lfloor m/2\rfloor,m]$ lies below $14m/25$. Divide the interval into sixteen subintervals with endpoints $b_j=\lfloor m/2\rfloor+\lfloor j(m-\lfloor m/2\rfloor)/16\rfloor$ for $0\le j\le16$. A subinterval containing at least one sixteenth of its primes has upper endpoint $b=b_{j+1}$. For large $m$, $b_j>14b/25$ uniformly in $j$ since $b_j\ge m/2-1$ and $b-b_j\le m/32+2$. Thus all its primes belong to the required common band.

At $z=\lfloor m/2\rfloor$ the interval contains at least $(c_B/4)m/\log m$ primes for large $m$. Split the populated subinterval into two parts as evenly as possible. Use the larger part for tags and cap the strip part at $\lfloor|\mathcal P_m|/2\rfloor$. The bounds hold, for example, with $c=\min(c_B/256,c_0/64)$ and a sufficiently large $m_{\rm band}$. For fixed $c$, $R_m=O((\log m)^2\ell(m))=o(m/\log m)$ and $12\log m+4=o(m)$. A sufficiently large $m_*$ therefore satisfies both threshold inequalities and the required lower bound on $m_*$.

Each $q$ in the strip has $q>m/2\ge\sqrt m$, so $\log P\ge cm/2$. Put $e_{\rm rad}=\lfloor cm/8\rfloor$. The condition $12\log m+4\le cm/4$ gives $\log(2m^6 2^{e_{\rm rad}})\le cm/2$, using $\log2<1$. Thus $P\ge 2m^6 2^{e_{\rm rad}}$. Applying the two floor divisions gives $K_m\ge m$ and $\lfloor K_m/m\rfloor\ge 2^{e_{\rm rad}}$. With $m\ge\lceil64/c\rceil+16$, the exponent is at least $cm/16$, and $\log2>1/2$ gives the claimed logarithmic lower bound.

## Proposition 4. Entropy gain under field dilation

A finite law is a nonnegative mass function summing to one. For a finite law $X$ let $H(X)=-\sum_\xi X(\xi)\log X(\xi)$ over the finite ambient group, with $0\log0=0$. Its support $\operatorname{supp}X$ is the set of points with positive mass. Write $\Delta_G(X)=\log|G|-H(X)$ for a law on a finite group $G$. In sums such as $X+aY$, the inputs are independent.

$$
\begin{gathered}
\forall q\ge3\text{ prime},\quad
\forall X,Y\text{ on }\mathbb F_q:\\
\frac{1}{q-1}\sum_{a\in\mathbb F_q^\times}
  [H(X+aY)-H(X)]\ge
\frac{H(Y)-5\log q/q}{2420\log q}\,\Delta_{\mathbb F_q}(X).
\end{gathered}
$$

**Proof.** Concavity and translation invariance of entropy make each gain nonnegative. A point mass $Y$ gives zero gain and satisfies the bound. For other laws, average over slopes while keeping the stationary mass of each atom. The average gives a relative-entropy lower bound for the gain. To turn it into a contraction, we need that relative entropy to be at least a fraction of the input deficit. The fraction will depend on the atom mass $\omega$ through $\min(\log(1/\omega),\log q)$. The cap at $\log q$ limits the contribution of very small noise probabilities. [Shannon, §6][Shannon]

For example, give a nonzero atom of $Y$ mass $\varepsilon>0$ in $\mathbb F_3$ and put the rest at zero. For a fixed nonuniform full-support $X$, the gain is $O(\varepsilon)$ under either unit dilation, while $H(Y)$ is of order $\varepsilon\log(1/\varepsilon)$ as $\varepsilon\downarrow0$. The gain divided by $H(Y)\Delta_{\mathbb F_3}(X)$ tends to zero.

For laws $X,Z$ with $Z(\xi)>0$ on the support of $X$, write $\mathrm{KL}(X\|Z)=\sum_{X(\xi)>0}X(\xi)\log(X(\xi)/Z(\xi))$. Expanding the entropy of the mixture $X+aY$ expresses its gain over $H(X)$ as the mean, with weights $Y(\zeta)$, of the relative entropies from the translates $X+a\zeta$ to that mixture. Where $X(\xi)Y(\zeta)>0$ the mixture at $\xi+a\zeta$ is at least $X(\xi)Y(\zeta)$, so all these logarithms exist.

For each field element $\zeta$ of positive mass $\omega=Y(\zeta)<1$, extract the stationary term $\omega X(\xi)$ from the mixture evaluated at $\xi+a\zeta$. For a different field element $\zeta'$, multiplication by $\zeta-\zeta'$ sends the nonzero dilations bijectively to the nonzero displacements. Their orbit sum of $X$ is $1-X(\xi)$. For $\zeta'=\zeta$ the displacement is stationary and the sum would instead be $(q-1)X(\xi)$. Thus the average denominator is $(\mathcal K_\omega X)(\xi)=\omega X(\xi)+(1-\omega)(1-X(\xi))/(q-1)$. Jensen's inequality for $-\log$ gives a gain at least the sum over $\zeta$ of $Y(\zeta)\mathrm{KL}(X\|\mathcal K_{Y(\zeta)}X)$, with zero-mass $\zeta$ omitted.

**The relative-entropy bound.** For $0<\omega\le1/2$ put $\theta=(q\omega-1)/(q-1)$ and $u=qX(\xi)$. The normalized density obeys $0\le u\le q$. At the uniform density $u=1$, subtract the tangent of each integrand.
$$
F(u)=u\log u-(u-1),\qquad
F_\theta(u)=u\log\frac{u}{1-\theta+\theta u}-(1-\theta)(u-1).
$$
Their averages over $q$ coordinates give $\Delta_{\mathbb F_q}(X)$ and $\mathrm{KL}(X\|\mathcal K_\omega X)$ because $\sum_\xi(qX(\xi)-1)=0$. The centered integrands have value and slope zero at $1$.

At $\omega=1/q$, $\theta=0$ and the transition is uniform. For $\omega<1/q$, set $s_\theta=\theta(u-1)$. On the support of $X$ the transition denominator $1+s_\theta$ is positive, so $\log(1+s_\theta)\le s_\theta$ gives $\sum_\xi X(\xi)\log(1+\theta(u-1))\le\theta(q\sum_\xi X(\xi)^2-1)\le0$. Thus the relative entropy is at least the full deficit in this case as well.

For $\omega>1/q$, $0<\theta<\omega\le1/2$. The curvature ratio $F_\theta''/F''=(1-\theta)^2/(1-\theta+\theta u)^2$ depends on $\theta u$, so use a threshold at $10/\theta$. On $0<u\le 10/\theta$ the ratio is at least $1/(4\cdot11^2)=1/484$. The difference $F_\theta-F/484$ is convex there with value and slope zero at $1$. This proves the pointwise inequality below and above $1$ in this interval, and continuity supplies $u=0$.

For $10/\theta<u\le q$, $1-\theta+\theta u\le(11/10)\theta u$ and $F(u)\le u\log q$. The required logarithm bound is
$$
\log(1/\theta)-\log(11/10)-(1-\theta)\ge\tfrac1{484}\log(1/\theta).
$$
Indeed $\log(11/10)\le1/10$ and $\log(1/\theta)\ge\log2+1-2\theta$ give this inequality for $0<\theta\le1/2$. Substituting the upper bound for $1-\theta+\theta u$ in $F_\theta$ gives
$$
F_\theta(u)\ge u[\log(1/\theta)-\log(11/10)-(1-\theta)]+(1-\theta)
\ge \frac{u}{484}\log(1/\omega).
$$
Together with $F(u)\le u\log q$ in this range, this gives the pointwise comparison. Combining the ranges and averaging yields
$$
\mathrm{KL}(X\|\mathcal K_\omega X)\ge
\frac{\min(\log(1/\omega),\log q)}{484\log q}\,\Delta_{\mathbb F_q}(X)
\quad(0<\omega\le1/2).
$$

Sum this inequality over the atoms of $Y$ of mass at most $1/2$. For $Y(\zeta)\ge q^{-2}$ the clipped entropy contribution is at least half the true one. Smaller positive probabilities contribute at most $2\log q/q^2$ apiece to true entropy by monotonicity of $-s\log s$ on $[0,1/e]$. There are at most $q$ atoms, so the total omitted true entropy is at most $2\log q/q$. Thus the clipped sum on any set is at least half its true entropy minus $\log q/q$. If one atom has mass greater than $1/2$, discard its nonnegative relative entropy. Its own entropy is at most the remaining mass $\epsilon_{\rm tail}$, and the remaining atoms contribute at least $\epsilon_{\rm tail}\log2$, hence at least $2/5$ of the total entropy. The factors $1/2$ and $2/5$ yield $1/5$ before the $1/484$ from curvature, giving $2420=5\cdot484$. The additive loss $\log q/q$ becomes the subtraction of $5\log q/q$ in the numerator. Zero probabilities contribute zero.

## Proposition 5. Joint gain with small integer dilators

For integers $b\ge b_*$ define $\mathcal A_b$ to be the positive integers at most $\lfloor14b/25\rfloor$ whose prime factors are at most $\lfloor7b/25\rfloor$. For a law $X$ on an ordered product of prime fields $\mathbb F_{q_i}$, write $H_i(X)=H(X_i\mid X_1,\ldots,X_{i-1})$ and $\delta_i(X)=\log q_i-H_i(X)$. Here $X_i$ denotes the $i$-th coordinate of a random variable with law $X$. The prefix is empty when $i=1$. The expectation below is over two independent uniform draws $a_1,a_2$ from $\mathcal A_b$.

$$
\begin{gathered}
\forall b\in\mathbb Z_{\ge b_*},\quad
45|\mathcal A_b|\ge44\lfloor14b/25\rfloor.\\
\text{For every ordered list of distinct primes }q_i\in(\lfloor14b/25\rfloor,b]
\text{ and all laws }X,Y\text{ on }G=\prod_i\mathbb F_{q_i},\\
\mathbb E_{a_1,a_2}[H(X+a_1a_2Y)-H(X)]\ge
\sum_i\max\!\left\{0,\frac{(H_i(Y)-5\log q_i/q_i)\,\delta_i(X)}
{96800\log q_i}\right\}.
\end{gathered}
$$

**Proof.** Any composite integer up to $\lfloor14b/25\rfloor$ has prime factors at most its half, hence at most $\lfloor7b/25\rfloor$. The exceptions are primes in the upper part of that interval. Each exceeds $4^{45}$ since $b\ge4\cdot4^{45}$ and $7b/25>b/4$. Their product is at most $4^{\lfloor14b/25\rfloor}$ by the Chebyshev primorial bound. Comparing exponents gives at most $\lfloor14b/25\rfloor/45$ exceptions.

Use the same pair of integer factors in all fields. Because $q>\lfloor14b/25\rfloor$, $\mathcal A_b$ injects into the units. The density estimate uses $(44/45)(14/25)=616/1125>1/2$ before the floor. For any nonzero unit $a$, all products equal to $a$ correspond to the overlap $\mathcal A_b\cap(a/\mathcal A_b)$, where $a/\mathcal A_b=\{a/z:z\in\mathcal A_b\}$ inside the field. Both sets have the same size because inversion and multiplication by a unit are bijections. By inclusion–exclusion their intersection has size at least $2|\mathcal A_b|-(q-1)$.

The overlap satisfies $2|\mathcal A_b|-(q-1)\ge(107/1125)q-1\ge\lfloor q/20\rfloor$ by the density bound, $q\le b$ and the size of $b_*$. Dividing by $|\mathcal A_b|^2$ gives at least $1/[40(q-1)]$ because $|\mathcal A_b|\le q-1$ and $\lfloor q/20\rfloor\ge(q-1)/40$ in this range. At zero the count is zero because both factors are units. Each slope's entropy gain is nonnegative, so this pointwise lower bound transfers Proposition 4 to the law of $a_1a_2$. The factor $40$ from this comparison multiplies $2420$ in the field bound, giving $96800$.

The chain rule gives $\Delta_G(X)=\sum_i\delta_i(X)$. For an example where conditioning matters, take $V$ uniform on $[0,1)$ and use $(\lfloor5V\rfloor,\lfloor7V\rfloor)$ in $\mathbb F_5\times\mathbb F_7$. Each marginal is uniform, but the four interior multiples of $1/5$ and six interior multiples of $1/7$ cut $[0,1)$ into only eleven intervals. The law has eleven possible pairs out of $35$. Since the first coordinate has no deficit, the chain rule assigns all of the joint deficit to the second coordinate.

For fixed $a=a_1a_2$ and coordinate $i$, let $\mu_u=\Pr(X_{<i}=u)$ and $\nu_v=\Pr(Y_{<i}=v)$ be the two prefix weights. Write $X_{i\mid u}$ and $Y_{i\mid v}$ for their conditional laws. The output prefix $w=u+av$ has mass $p_w=\sum_{u+av=w}\mu_u\nu_v$. On a positive-mass output prefix the next-coordinate law is a mixture with weights $\mu_u\nu_v/p_w$. Concavity gives
$$
H_i(X+aY)-H_i(X)
\ge\sum_{u,v}\mu_u\nu_v
   \big[H(X_{i\mid u}+aY_{i\mid v})-H(X_{i\mid u})\big].
$$
The sums omit prefixes of zero mass. Average over the slope and apply the field estimate to each pair. Let $c_i=5\log q_i/q_i$. Independence of the inputs lets us factor the sum over their prefixes.
$$
\begin{aligned}
&\frac{1}{96800\log q_i}
 \sum_{u,v}\mu_u\nu_v
 \big(\log q_i-H(X_{i\mid u})\big)
 \big(H(Y_{i\mid v})-c_i\big)\\
&\quad=\frac{
 \left(\sum_u\mu_u[\log q_i-H(X_{i\mid u})]\right)
 \left(\sum_v\nu_v[H(Y_{i\mid v})-c_i]\right)}{96800\log q_i}
 =\frac{\delta_i(X)(H_i(Y)-c_i)}{96800\log q_i}.
\end{aligned}
$$
The same integer slope acts in every coordinate. Each conditional gain is nonnegative by the first inequality and the one-field concavity argument. Take the maximum with zero and sum over $i$. For an empty list the group has one element and the sum is empty. [Shannon, §6][Shannon]

## Proposition 6. Short sums modulo a strip product

$$
\begin{gathered}
\text{For every integer }m\ge4096,\text{ every admissible }(b,\mathcal Q,\mathcal T)
\text{ at }m,\text{ and every nonempty }\mathcal Q'\subseteq\mathcal Q\text{ with }P'=\prod_{q\in\mathcal Q'}q,\\
|\mathcal P_m|\ge8,\quad |\mathcal Q'|\le\lfloor|\mathcal P_m|/2\rfloor,
\quad |\mathcal T|\ge2R_m
\quad\Longrightarrow\\
\forall y_{\rm res}\in\mathbb Z/P'\mathbb Z,\quad\exists S\subseteq\{d>0:d\mid M(m),\ P'\nmid d,\ d<m^3P'\}:\\
|S|=2R_m,\qquad \sum_{d\in S}d\equiv y_{\rm res}\pmod{P'},\qquad \sum_{d\in S}d<m^5P'.
\end{gathered}
$$

**Proof.** Write $G=\mathbb Z/P'\mathbb Z$ and $N=|\mathcal P_m|$. Fix the strip coordinate order for the conditional entropies. A round uses the divisor formula in [One covering round](#one-covering-round).

If the deficit is spread across many coordinates, activating only the largest spends the pool entropy on just one coordinate. Activating $r_{\rm act}$ coordinates makes a uniform choice among $\binom{N}{r_{\rm act}}$ prime subsets possible. The rank score uses the lower bound $r_{\rm act}\log(N/r_{\rm act})$ for that entropy and weights it by the smallest active deficit.

Let $s_Q=|\mathcal Q'|$ and $\delta_{(r_{\rm act})}$ be the $r_{\rm act}$-th largest conditional deficit of $X$. Maximize $\delta_{(r_{\rm act})}r_{\rm act}\log(N/r_{\rm act})$ over $1\le r_{\rm act}\le s_Q$. The deficit is the sum of the $\delta_{(r_{\rm act})}$, so it is bounded by the maximum score times the sum of $1/[r_{\rm act}\log(N/r_{\rm act})]$. Using only $\log(N/r_{\rm act})\ge\log2$ would give a bound of order $\log N$ for this sum.

The integrand $1/[s\log(N/s)]$ decreases for $1\le s\le N/e$ and has primitive $-\log\log(N/s)$. Sum through $\min(s_Q,\lfloor N/3\rfloor)$ using the first term and the integral. This part is bounded by $1/\log N+\log\log N$ since $\log3>1$. Beyond $\lfloor N/3\rfloor$ each term is at most $3/(N\log2)$ and there are at most $N/2$ terms. Thus the entire sum is at most $\log\log N+4\le\ell(m)+4$, and the maximum score is at least $\Delta_G(X)/(\ell(m)+4)$.

Select the $r_{\rm act}$ active coordinates $A_{\rm act}$ by deficit rank and compute conditional entropies in the original coordinate order. Write $P_{\rm act}$ and $P_{\rm inact}$ for the two products and take a fresh tag $\tau$. Let $Y_0$ be the law of $\tau P_{\rm inact}\prod_{p\in I}p$ modulo $P'$, with $I$ uniform among the $r_{\rm act}$-element subsets of the pool. The tag and inactive factors are units modulo $P_{\rm act}$, and the pool product is smaller than $P_{\rm act}$. Cancelling the units recovers the pool product and hence $I$, so $Y_0$ is uniform on $\binom N{r_{\rm act}}$ tuples. The inactive coordinates are zero, so all their conditional entropies vanish. The chain rule gives
$$
\begin{aligned}
\sum_{i\in A_{\rm act}}\delta_i(X)H_i(Y_0)
&\ge \delta_{(r_{\rm act})} \sum_{i\in A_{\rm act}}H_i(Y_0)\\
&=\delta_{(r_{\rm act})}\log\binom N{r_{\rm act}}
\ge\delta_{(r_{\rm act})}r_{\rm act}\log(N/r_{\rm act})
\ge \frac{\Delta_G(X)}{\ell(m)+4}.
\end{aligned}
$$
The binomial bound follows by writing the coefficient as a product of factors $(N-j)/(r_{\rm act}-j)\ge N/r_{\rm act}$.

Mix over the independent draws $a_1,a_2$ from $\mathcal A_b$ to get the increment law $Y$ of $a_1a_2Y_0$. Every residue of positive mass has a lift $d$ given by the divisor formula. Its only tag prime is $\tau$, and all its valuations fit the layers in Proposition 2. It is nonzero in every active field, hence $P'\nmid d$. The pool product is below $P_{\rm act}$, while $\tau,a_1,a_2\le m$, so $d<m^3P'$.

Concavity gives a gain for the mixture $Y$ at least the average over multiplier pairs, with weights $1/|\mathcal A_b|^2$. In Proposition 5, drop the inactive terms using the nonnegative maximum. For each active term split the positive contribution from the correction before using $\log q_i\le\log m$ in the positive part. The $\log q_i$ in the correction cancels, leaving
$$
H(X+Y)-H(X)\ge
\frac{\sum_{i\in A_{\rm act}}\delta_i(X)H_i(Y_0)}{96800\log m}
-\sum_{i\in A_{\rm act}}\frac{5\delta_i(X)}{96800q_i}.
$$
The weighted sum in the numerator is at least the rank score. The correction is at most $10\Delta_G(X)/(96800m)$ since $q_i>m/2$. The estimate $20\log m(\ell(m)+4)\le m$ bounds it by half the lower bound for the positive part.

For that estimate take $\rho=m^{1/4}\ge8$. The inequality $\log z\le z-1$ at $z=\rho/4$ gives $\log m\le\rho+2$. Then $\log(m+16)\le\rho+3$ and $\log(\rho+3)+4\le\rho$, the latter by comparison at $8$ and differentiation. Hence $20\log m(\ell(m)+4)\le25\rho^2\le m$. Consequently
$$
H(X+Y)-H(X)\ge\eta_m\Delta_G(X),\qquad
\Delta_G(X+Y)\le(1-\eta_m)\Delta_G(X).
$$

Start at the point mass at zero. Each residue in the support after one more convolution is the sum of a preceding supported residue and an increment with the current tag. Iteration gives one term per round, with distinct terms because their tags differ.

Run $R_m$ rounds with each of two disjoint tag lists. Since $P'\mid M(m)$, the starting deficit $\log P'$ is at most $6m\log 2$. The inequality $(1-\eta_m)^{R_m}\le e^{-\eta_m R_m}\le 1/(12m)$ gives final deficit at most $(\log 2)/2$ in each run. For a law supported on $B$, $H(X)\le\log |B|$, so each final support has more than $P'/2$ residues. If they are $B_1,B_2$, then $B_1$ intersects $y_{\rm res}-B_2$ because their sizes sum to more than $P'$. The two tagged sums give $2R_m$ distinct terms. The tag hypothesis gives $2R_m\le|\mathcal T|\le m$, so the sum is below $m^4P'<m^5P'$. Lean uses $2R_m<m^2$ to get the stated bound $m^5P'$. [Shannon, §6][Shannon] · [Grynkiewicz, Theorem 5.1(i)][Grynkiewicz]

The field normalization gives the $\log m$ in $\eta_m^{-1}$, and the reciprocal rank sum gives $\ell(m)+4$. Shrinking a deficit at most linear in $m$ to a constant takes a further factor of $\log m$, so $R_m=O((\log m)^2\ell(m))$.

## Proposition 7. Exact prime-field digits

$$
\begin{gathered}
\text{For every integer }m\ge4096\text{ and every admissible }(b,\mathcal Q,\mathcal T)
\text{ at }m,\\
|\mathcal Q|\le\lfloor|\mathcal P_m|/2\rfloor,\quad |\mathcal P_m|\ge8,\quad |\mathcal T|\ge2R_m
\quad\Longrightarrow\\
\forall r\in\mathbb Z,\ 0\le r<K_m:\quad
r\text{ has a representation in }M(m)\text{ of size at most }
2R_m+6\lfloor\log_2m\rfloor+8.
\end{gathered}
$$

**Proof.** If $r<2m^6$, use binary directly, including the empty set at $r=0$. The exponents needed are below $6\lfloor\log_2m\rfloor+8\le\lfloor m/4\rfloor$. For the last inequality put $e_m=\lfloor\log_2m\rfloor\ge12$ and use $6e_m+8\le2^{e_m-2}\le\lfloor m/4\rfloor$.

For $r\ge2m^6$, put $T=\lfloor r/(2m^5)\rfloor$. We need $T/m<P'\le T$ so that the lift fits below $r$ and the correction quotient is polynomial in $m$. Choose a subset of the strip of maximal cardinality with product $P'\le T$. Since $T\ge m$, every singleton fits. Since $T<P$, at least one prime is omitted. Appending any omitted prime $q$ gives $T<qP'\le mP'$ by maximality. Both $T$ and $mP'$ are integers, so $T+1\le mP'$. For example, in the selection step alone take $m=20$, strip $\{11,13,17,19\}$ and $T=200$. The pair with product $11\cdot17=187$ has maximal cardinality among subsets that fit.

Apply Proposition 6 to the residue of $r$ modulo $P'$. Its sum $s_r$ satisfies
$$
s_r\equiv r\pmod{P'},\qquad s_r<m^5P'\le m^5T\le r/2,\qquad
r<2m^5(T+1)\le2m^6P'.
$$
The congruence makes $(r-s_r)/P'$ integral, the bound on $s_r$ makes it nonnegative, and the bound on $r$ puts it below $2m^6$. Expand the quotient in binary and scale each power $2^j$ by $P'$. The powers divide the explicit binary layer and $P'$ divides $\Pi(m)$, so the scaled terms divide $M(m)$. These multiples of $P'$ are disjoint from the terms of $s_r$, all of which are nonmultiples. The same binary bound as in the first branch gives the stated count.

The target $1082$ at $m=20$ falls in the direct binary range $r<2m^6$. Its binary terms are $1024,32,16,8,2$, all divisors of $M(20)$. To illustrate the subtraction arithmetic separately, take modulus $187$ and the nonmultiples $140$ and $7$. Their sum $147$ has the same residue as $1082$. The quotient is $(1082-147)/187=5=1+4$. The correction contributes $187$ and $748$, both multiples of $187$. The four terms are distinct divisors of $M(20)$.

The middle tail range will use $m^{16}<2^{\lfloor m/4\rfloor}$. This follows from $16(e_m+1)<2^{e_m-2}$ for $e_m=\lfloor\log_2m\rfloor\ge12$.

## Proposition 8. The prime-field tail

$$
\begin{gathered}
\exists C_t>0\quad\forall m\in\mathbb Z_{\ge20}\quad\forall x\in\{0,\ldots,M(m)-1\},\\
x\text{ has a representation in }M(m)\text{ of size at most }
C_t(\log m)^3\ell(m).
\end{gathered}
$$

**Proof.** Fix the constants from Proposition 3. For $20\le m\le2m_*$ start with binary representations below $2^{\lfloor m/4\rfloor}$. This power is at least $m$, so the multiplication step from the main proof adjoins each prime of the other layers, with multiplicity. Thus every $x<M(m)$ has a representation and a constant covers the finite range. For $m>2m_*$ the bands exist at both $m$ and $m_0=\lfloor m/2\rfloor$.

For $m\ge4096$, the number of modular terms plus the larger binary allowance satisfies
$$
2R_m+16\lfloor\log_2m\rfloor+18\le C_d(\log m)^2\ell(m),
\qquad C_d=6000000.
$$
Indeed $\log(12m)\le2\log m$ and $\ell(m)+4\le5\ell(m)$ since $\ell(m)>1$. This bounds twice the expression before rounding in $R_m$ by $3872000(\log m)^2\ell(m)$. The remaining allowance covers the two units of rounding and the binary correction, using $\log 2>1/2$ and $\log m>1$.

For each modulus $D$ in the table, Proposition 6 supplies a sum $s_x\equiv x\pmod D$. Choosing $D$ so that $s_x\le x$ lets us represent the remaining nonnegative integer $(x-s_x)/D$ and scale its terms by $D$. In the middle range $P''$ is the strip product after deleting eleven primes. In the large range set $U=M(m)/(P M(m_0))$.

| Target $x$ | Choice of modulus | Quotient after subtraction | Next step |
| --- | --- | --- | --- |
| $0\le x<K_m$ | The target-dependent $P'$ keeps both the lift and the quotient small when $x\ge2m^6$. | Below $2m^6$ in that case | Use Proposition 7, with direct binary for $x<2m^6$. |
| $K_m\le x<m^5P$ | A full-strip lift may exceed $x$. Deleting eleven primes gives $P''$ with $m^5P''\le x$. | Below $m^{16}$ | Correct in binary with multiples of $P''$. |
| $m^5P\le x<M(m)$ | A lift modulo the full strip $P$ fits below $x$, and $P$ is coprime to the half-scale reserve. | Below $M(m_0)U$ | Pack $U$ into half-scale radices and recurse once. |

For the middle range, the omitted product $F_{\rm rem}=P/P''$ satisfies $2m^{10}\le F_{\rm rem}\le m^{11}$. The lower bound follows from $(m/2)^{11}=m^{10}(m/2^{11})$ and $m\ge16384$. It gives $K_m\ge 2m^5P''$, so Proposition 6 provides a lift sum $s_x<m^5P''\le x$. The upper bound gives
$$
0\le (x-s_x)/P'' <m^5 F_{\rm rem}\le m^{16}.
$$
The binary correction from Proposition 7 now gives the bound with at most $16\lfloor\log_2m\rfloor+18$ binary terms. Lean's middle branch uses the eleven-prime deletion.

**Remark.** Under the hypotheses of Proposition 7 on the band, pool and tags, its target-dependent modulus also handles the middle range. For any $0\le x<2m^5P$, use direct binary if $x<2m^6$. Otherwise $m\le T=\lfloor x/(2m^5)\rfloor<P$ gives the same substrip choice and binary correction. Thus for this range the exposition's alternative needs no deletion and no minimum strip size of twelve. This observation belongs to the exposition and has no Lean counterpart.

In the large range $M(m_0)\mid M(m)$ layer by layer. The strip product $P$ divides $\Pi(m)$ and has primes above $m_0$, hence it is coprime to $M(m_0)$. Thus $U$ is a positive integer and
$$
M(m)=P M(m_0) U.
$$
Take the full-strip lift sum $s_x<m^5P\le x$. The quotient $y_{\rm quo}=(x-s_x)/P$ is a nonnegative integer below $M(m_0)U$.

Pack $U$ with prime bound $m$ and cap $K_{m_0}$. The numerator in the block count is $\log U=O(m)$ by Proposition 2, and the denominator is of order at least $m$ by the half-scale exponential estimate. In detail, put $e_0=\lfloor cm_0/8\rfloor$. Since $m\le4m_0$ and $e_0\ge4$, Proposition 3 gives $K_{m_0}\ge m$ and $\lfloor K_{m_0}/m\rfloor\ge 2^{e_0-2}$. The threshold at $m_0$ gives $e_0-2\ge cm_0/16\ge cm/64$. Proposition 1 then gives
$$
\max(v-1,0)\le
\frac{\log U}{\log\lfloor K_{m_0}/m\rfloor}
\le\frac{6m\log2}{(cm/64)\log2}=\frac{384}{c}.
$$
In the mixed-radix expansion of $y_{\rm quo}$, each of the $v$ digits is below its radix and hence below $K_{m_0}$. Apply Proposition 7 to those digits in $M(m_0)$. The final quotient is below $M(m_0)$ because $y_{\rm quo}<M(m_0)U$. Apply the induction hypothesis only to that quotient. Proposition 1 combines these representations in $M(m_0)U$. Scaling every term by $P$ gives divisors of $PM(m_0)U=M(m)$, all multiples of $P$. The terms of $s_x$ are nonmultiples of $P$, so adjoining them preserves distinctness.

Let $L_m=\log m$, $L_0=\log m_0$. We have $L_m-L_0\ge\log2>1/2$ and $L_0\ge0$, so $L_m^3-L_0^3=(L_m-L_0)(L_m^2+L_mL_0+L_0^2)\ge L_m^2/2$. Since $\ell(m_0)\le\ell(m)$, the decrease in the cubic bound covers the terms of $s_x$ and the new digit terms if $C_t\ge2C_d(512/c+3)$, using the relaxed bound $512/c+2$ on the extra positions. Increase $C_t$ as needed for the finite range.

## Related work

Tao develops sumset estimates for Shannon entropy. Abbe, Li and Madiman choose slopes for the entropy of weighted sums of independent, identically distributed variables. Green, Manners and Tao split entropy over a quotient and its fibers. Hochman conditions on both inputs in a multiscale estimate for convolution. Proposition 5 uses a common integer slope across prime coordinates and a bound for arbitrary independent input laws. [Tao][Tao] · [Abbe, Li and Madiman, §3.3, equation (38)][ALM] · [Green, Manners and Tao, Proposition 1.4 and §4][GMT] · [Hochman, Lemma 3.5][Hochman]

Van Doorn and GPT-6 Astra Pro cover residues with sums of nonmultiples of the modulus. They subtract the sum, represent the quotient and scale its terms by the modulus to keep the two sets of divisors disjoint. Here Propositions 7 and 8 use the same separation after constructing the modular sums with fresh tags. [van Doorn and GPT-6 Astra Pro, “Extending a practical number,” first lemma][VD]

The binary comparison in Proposition 9 is related to Wyner and Ziv's binary lemma and Jog and Anantharam's extension to cyclic groups of order $2^n$. Howe, Huffman, Kohlmeyer and Kruer also shift dyadic blocks, using a harmonic distribution. Their covering argument uses majority support and permits repetitions in modular representatives. In their positive lifting, they assemble the scaled representatives from all quotient stages, including the terminal copies of 1, then apply binary carrying to the entire exact sum to remove repetitions. Their factorial radix step separates low and high terms by size. The positive lifting and factorial radix methods are due to Jensen Kohlmeyer and Liam Kruer. In Propositions 6 and 9 the tags enforce distinctness within the modular sums. [Wyner and Ziv, abstract][WZ] · [Jog and Anantharam, Theorem 1.2 and §4][JA] · [Howe et al., Lemma 2 and §§4–6][Howe]

## Provenance

The Lean proof is by vinnor. The original exposition credits AI assistance on that proof. The proof is pinned at commit `92de2ab5d5025fc5bb20edaa04705f958e517d11`, release v1.0.0, 27 November 2026, with Lean and Mathlib 4.36.0. The main declaration is `Erdos18.erdos18_alpha3_loglog1` in `Erdos18/PrimeFieldMain.lean`. [Release][Release] · [Main declaration][Root] · [Fact-check](FACTCHECK.md#provenance-and-open-checks)

Louis P. Slothouber initiated the exposition project. This note demonstrates automatic generation of an exposition from a Lean proof. The project archive records GPT-6.1 Terra, GPT-6.2 Astra and GPT-6.2 Sol as the models configured for the original run. [Revision record](REVISION-LOG.md) · [Email corrections](mailto:lpslot@me.com)

### Vinnor's accounts

[Primarily AI-generated Hexagon manuscript, 2611.01177v1][AuthorPaper] · [Repository proof notes, PROOF.md at v1.0.0][AuthorNotes]

## Appendix A. Dyadic fallback in the Lean proof

The main proof uses factorial practicality for the finite range $n<m_*$. Propositions 9–11 give a proof by dyadic shifts of the bound $O((\log n)^3\ell(n)^2)$, the route used by the Lean theorem in this range. There the extra factor of $\ell(n)$ is bounded by $\ell(m_*)$. The harmonic shifts of Howe et al. also use a mixture over dyadic scales. [Howe et al., Lemma 2][Howe]

### Proposition 9. Short sums modulo a power of two

Write $\pi_o(z)$ for the number of odd primes at most $z$.

$$
\begin{gathered}
\exists C_o>0\quad\forall k,Q_{\max}\in\mathbb Z,\quad
k\ge2,\ Q_{\max}\ge3,\quad
R^{(2)}_k=\left\lceil C_o(\log(k+2))^2\ell(k)^2\right\rceil:\\
2R^{(2)}_k\le\pi_o(Q_{\max})-\pi_o(\lfloor(k+1)/4\rfloor)
\quad\Longrightarrow\quad
\forall y_{\rm res}\in\mathbb Z/2^k\mathbb Z\quad\exists S:\\
S\subseteq\{d>0:d\mid 2^kJ(Q_{\max}),\ 2^k\nmid d,\ d<Q_{\max}2^k\},
\quad |S|\le2R^{(2)}_k,\quad \sum_{d\in S}d\equiv y_{\rm res}\pmod{2^k}.
\end{gathered}
$$

**Proof.** We condition on lower bits because odd multiplication preserves the even subgroup. For example, if both laws modulo $2^k$ are uniform on the even residues, convolving after any odd dilation gives zero entropy gain.

The noise comes in blocks of dyadic width $w=2^i$ for integers $i\ge0$. At each width, a family of divisors below $2^w$ supplies the possible nonzero block values. For each bit, one width places it inside the block in every possible offset using a fixed fraction of the allowed starts. The entropy per bit at that width controls its gain. Sampling widths with weights inverse to their gains gives every bit the same lower bound.

Let $H_{\rm bit}(p_b)=-p_b\log p_b-(1-p_b)\log(1-p_b)$ for a bit with probability $p_b$ of being one. The absolute biases of independent bits multiply under addition modulo two. The binary entropy deficit of the output is at most the squared noise bias times the input deficit. For input and noise biases $\alpha$ and $\beta$, put $D(a)=\log2-H_{\rm bit}((1-a)/2)$ for $0\le a\le1$. To see the squared factor, integrate $D'(a)=\operatorname{arctanh}(a)$ to get $D(a)=\sum_{j\ge1} a^{2j}/[(2j)(2j-1)]$ for $0\le a<1$. Thus $D(a)/a^2$ is increasing for $a>0$, with the endpoint by continuity. This gives $D(\alpha\beta)\le\beta^2D(\alpha)$, including zero bias. For the noise parameter $p_b$, put $f(0)=0$ and $f(s)=s/\log(4/s)$ for $0<s\le1$. With $a=\min(p_b,1-p_b)>0$, the bound $\log z\le(z-1)/\sqrt z$ for $z\ge1$ and Cauchy–Schwarz give $H_{\rm bit}(a)\le\sqrt{2a}$. For $s=H_{\rm bit}(a)>0$, the square-root bound gives $4/s\ge\sqrt{e/a}$. Since $s\le a(1-\log a)$, we get $2\log(4/s)\ge s/a$, giving $f(s)\le 2a\le 4p_b(1-p_b)$. At $a=0$ both sides vanish. The squared-bias estimate therefore gives a gain of at least $f(H_{\rm bit}(p_b))$ times the input deficit.

For $0\le j<k$ let $H_j^{(2)}(X)$ be the entropy of bit $j$ given the lower bits of a law $X$ modulo $2^k$. The lower prefixes determine the incoming carry, so conditioned on both prefixes the sum bit is addition modulo two up to a flip. The function $f$ is convex. For $s>0$ and $L=\log(4/s)$, $f''(s)=(L+2)/(sL^3)>0$, and $f$ extends continuously to zero. Shannon's chain rule sums the conditional entropies to $H(X)$. Shannon concavity applied over compatible prefixes and Jensen's inequality for the convex $f$ give a gain of at least $f(H_j^{(2)}(Z))(\log2-H_j^{(2)}(X))$ at bit $j$ for independent noise $Z$. [Shannon, §6][Shannon]

Put $x_o=\lfloor(k+1)/4\rfloor$ and consider the dyadic widths $w\le\lfloor(k+1)/2\rfloor$. Fix $0<c_o\le1$ such that $\pi_o(z)\ge c_o z/\log z$ for $z\ge3$. [Chebyshev, §§ V–VI][Chebyshev]

Choose $\mathcal D_w$ as a largest of these four families.

- The singleton $\{1\}$.
- Odd primes up to $\min(2^w-1,x_o)$.
- When $x_o\ge3$ and $1\le s\le\pi_o(x_o)$, products of $s=\lfloor\log_{x_o}(2^w-1)\rfloor$ distinct odd primes at most $x_o$. Use the empty family if the conditions fail.
- Divisors of $J(\lfloor w/2\rfloor)$.

Every member divides $J(x_o)$ and is below $2^w$. For the last family use $J(\lfloor w/2\rfloor)\le4^{\lfloor w/2\rfloor}\le2^w$ and oddness for strictness. [Erdős, §1, equation (1), by iteration][Erdos32]

The width-$w$ noise law assigns $1/2$ to zero and shares $1/2$ uniformly over $\mathcal D_w$. Its entropy is $\log2+\tfrac12\log|\mathcal D_w|$, positive even for a singleton. Write $g_w$ for this entropy divided by $w$, the per-bit rate. Put $\psi(s)=1/f(s)$ for $0<s\le1$. The support entropy bound gives $g_w\le\log2$, with equality at $w=1$. Without the zero atom the rate of a singleton would be zero and the inverse weight singular.

Allow starts $s_b$ with $0\le s_b\le k-w$ and either $s_b<2w$ or $k<s_b+3w$. These restrictions leave at most $2w$ starts at each end, so there are at most $4w$ in all. For bit $j$ put $d_j=\min(j+1,k-j)$ and take the largest dyadic $w\le d_j$, so $w\le d_j<2w$. The $w$ starts $j-w+1,\ldots,j$ fit in $[0,k-w]$ and cover bit $j$ at every offset. If $d_j=j+1$, every such start is less than $2w$. If $d_j=k-j$, even the leftmost satisfies $k<(j-w+1)+3w$, so every such start satisfies the right-end condition.

For example, with $k=16$ and $j=5$ we have $d_j=6$ and $w=4$. Here are the starts covering bit $5$ at that width.
$$
\begin{array}{c|cccc}
\text{start }s_b & 2 & 3 & 4 & 5\\
\text{bits in the block} & 2,3,4,\mathbf{5} & 3,4,\mathbf{5},6 & 4,\mathbf{5},6,7 & \mathbf{5},6,7,8\\
\text{offset }j-s_b & 3 & 2 & 1 & 0
\end{array}
$$

Let $\Sigma_k=\sum_w\psi(g_w)$. Sample a width with probability $\psi(g_w)/\Sigma_k$, then a uniform allowed start. A start $s_b$ multiplies the block value by $2^{s_b}$. Since $s_b+w\le k$, the shift has no wraparound, and at a covered bit $j$ its lower prefix determines exactly the block prefix below bit $j-s_b$. At the selected width, the $w$ starts covering bit $j$ each use a different offset. The conditional entropies at those offsets average to $g_w$ by the chain rule, so convexity gives an average gain factor of at least $f(g_w)$. These starts are at least a quarter of the allowed starts since there are at most $4w$ in all. Multiplying by the width probability gives a coefficient of at least $\psi(g_w)f(g_w)/(4\Sigma_k)=1/(4\Sigma_k)$ for bit $j$.

Convolution with the input law distributes over the mixture of shifted-block laws. Entropy concavity bounds the gain for the mixture below by the weighted average of the gains for those laws. Summing the bitwise bounds shows that the new deficit is at most $1-1/(4\Sigma_k)$ times the old deficit. [Shannon, §6][Shannon]

To bound $\Sigma_k$, group the widths by the divisor family that gives a lower bound for $g_w$. At bounded widths $g_w\ge(\log 2)/w$. For large widths with $x_o\ge2^{w/2}$, the prime family gives $\log|\mathcal D_w|\gg w$ by the odd-prime count, so $g_w$ has a positive constant lower bound. These widths contribute $O(\log(k+2))$ to $\Sigma_k$.

For intermediate widths with $2\log x_o<w\log2$ and $w\le c_o x_o/2$, put $x=x_o$, $N=\pi_o(x)$ and $s=\lfloor\log_x(2^w-1)\rfloor$. Since $2^w>x^2$ and both are integers, $s\ge2$. The definition gives $x^{s+1}\ge 2^w$, also by integrality. Together with $s\le w\log2/\log x$, this yields
$$
\frac{w\log2}{2\log x}\le s\le\frac{w\log2}{\log x}.
$$
If $i_*$ is the largest intermediate scale index and $w=2^i$, then
$$
\frac{N}{s}\ge\frac{c_o x}{w}\ge 2^{i_*-i+1},
$$
where the last inequality uses $2^{i_*}\le c_o x/2$. Thus $1\le s\le N$, so the product family is available. Its cardinality is $\binom Ns\ge(N/s)^s$. Writing $u_i=i_*-i+1$ gives
$$
g_w\ge \frac{s}{2w}\log(N/s)
\ge \frac{(\log2)^2}{4\log x}\,u_i
\ge\frac{u_i}{10\log x}.
$$
There are at most $O(\log k)$ scale indices. The sum of $1/u_i$ over them is $O(\log\log k)$ by the harmonic bound. Hence $\sum_i 1/g_{2^i}=O(\log x\,\log\log k)$ in the intermediate range. The extra factor $\log(4/g_w)$ in $\psi(g_w)$ is $O(\log\log k)$ there. An empty range contributes zero.

At the widest scales $c_o x_o/2<w\le2x_o+1$, there are only a bounded number of dyadic widths. The primorial has $2^{\pi_o(\lfloor w/2\rfloor)}$ divisors, so the rate is bounded below by a constant times $1/\log(w+2)$. Combining the four ranges gives $\Sigma_k\le C_\Sigma\log(k+2)\ell(k)^2$ for some $C_\Sigma>0$.

Choose $C_o=8C_\Sigma$ so that $R^{(2)}_k\ge4\Sigma_k\log(2k)$, using $\log(2k)\le2\log(k+2)$. The prime-count hypothesis supplies two lists of fresh odd tags above $x_o$, excluding the core primes used by the blocks.

For a fixed odd tag $\tau$, multiplication by $\tau$ is a permutation modulo $2^k$. If $Z$ is the untagged increment, then $H(X+\tau Z)=H(\tau^{-1}X+Z)$ and $H(\tau^{-1}X)=H(X)$. Apply the gain bound to the law of $\tau^{-1}X$ to get the same contraction for $X+\tau Z$.

Every positive lift from a shifted block is below $2^k$ and divides $2^kJ(x_o)$. Tagging multiplies by an odd prime at most $Q_{\max}$, so the lift divides $2^kJ(Q_{\max})$, has size below $Q_{\max}2^k$, and is not divisible by $2^k$. Its only odd prime divisor above $x_o$ is its tag. Zero increments add no summand, which explains the upper bound $2R_k^{(2)}$ instead of an exact count.

The initial law is the point mass at zero, so its deficit is $k\log2$. With $\log(2k)$ in the round allowance the final deficit is at most $(\log2)/2$ in both runs. Shannon's support bound gives more than half the residues in each support. By the pigeonhole principle, one support meets the reflected translate of the other, so their sum covers the group. Together the two tagged sums have at most $2R^{(2)}_k$ terms and sum to the target modulo $2^k$. Disjoint tag lists give distinct terms across the two sums. [Shannon, §6][Shannon] · [Grynkiewicz, Theorem 5.1(i)][Grynkiewicz]

### Proposition 10. Exact dyadic digits

Write $M_2(E)=2^EJ(\lfloor E/4\rfloor)$ for integers $E\ge0$.

$$
\begin{gathered}
\exists C_4>0\quad\forall B,E,r\in\mathbb Z_{\ge0},\quad
2B\le E,\quad r<2^B:\\
r\text{ has a representation in }M_2(E)\text{ of size at most }
C_4(\log(B+2))^2\ell(B)^2.
\end{gathered}
$$

**Proof.** At large $k$, Erdős's quantitative Bertrand estimate supplies the tags up to $Q_{\max}=\lfloor k/2\rfloor$, since the count grows faster than the fourth power of $\log(k+2)$. Moving the lower endpoint from $\lfloor k/4\rfloor$ to $\lfloor(k+1)/4\rfloor$ costs at most one prime. [Erdős, §6, equation (10)][Erdos32]

Use binary for bounded $B$. For large $B$, if $r<2^{B-1}$ apply the induction hypothesis with $B-1$ at the same $E$. Otherwise leave $w_c=\lfloor\sqrt B\rfloor+1$ bits and take the representative modulo $2^k$, where $k=B-w_c$. The tagged sum can exceed $2^k$ by a polynomial factor in $B$. Since $2^{w_c-1}$ exceeds $2R^{(2)}_k\lfloor k/2\rfloor$ for large $B$, the tagged sum is below $2^{B-1}\le r$. After subtraction and division by $2^k$, the quotient is a nonnegative integer below $2^{w_c}$.

The recursive exponent condition is $2w_c\le E-k$, which follows from $E\ge2B$ and $w_c<B$. Also $E\ge2B$ puts the tag primes up to $\lfloor k/2\rfloor$ inside $J(\lfloor E/4\rfloor)$. Thus each residue term divides $M_2(E)$, since it divides $2^kJ(\lfloor k/2\rfloor)$ and $k\le E$. Scaling the recursive terms by $2^k$ preserves divisibility in $M_2(E)$ and separates them from the residue terms.

For large $B$ the chosen width satisfies $w_c+2\le(B+2)^{3/4}$, so the recursive squared logarithm costs at most $9/16$ of the current one, and $\ell(w_c)\le\ell(B)$. The remaining $7/16$ covers the residue terms when $C_4$ is large enough. Enlarge $C_4$ also for bounded $B$.

### Proposition 11. The dyadic tail and factorial fallback

$$
\begin{gathered}
\exists C_5>0\quad\forall E\in\mathbb Z_{\ge1}\quad\forall x\in\{0,\ldots,M_2(E)-1\},\\
x\text{ has a representation in }M_2(E)\text{ of size at most }
C_5(\log(E+2))^3\ell(E)^2.\\
\exists C_{\rm old}\in\mathbb R\quad\forall n\in\mathbb Z_{\ge2}\quad\forall t\in\{1,\ldots,n!\},\\
t\text{ has a representation in }n!\text{ of size at most }
C_{\rm old}(\log n)^3\ell(n)^2.
\end{gathered}
$$

**Proof.** For bounded $E$, use the multiplication step from the main proof. Start with $2^E$ and adjoin the odd primes of $M_2(E)$ one at a time. Each is below $2^E$. At larger $E$, use Proposition 10 directly for targets below $2^{\lfloor E/2\rfloor}$.

For larger targets set $k=\lfloor45E/100\rfloor$ and $E'=E-k$. Choose $E$ sufficiently large that $2R_k^{(2)}\lfloor E/4\rfloor2^k\le2^{\lfloor E/2\rfloor}$, so the nonnegative modular sum obtained using tags up to $\lfloor E/4\rfloor$ is at most the target. This cutoff is at least $\lfloor k/2\rfloor$, so the same prime-count estimate supplies the tags. For sufficiently large $E$, the floor bounds give $(E'+2)/(E+2)\le 56/100$, and $\log(56/100)\le-1/2$, giving the required log drop.

After subtracting the modular sum and dividing by $2^k$ the quotient is below $M_2(E')U_{\rm top}$, where $U_{\rm top}=J(\lfloor E/4\rfloor)/J(\lfloor E'/4\rfloor)$. Divide once more by $U_{\rm top}$, leaving a remainder below it and a quotient below $M_2(E')$. To bound the top product put $a_{\rm top}=\lfloor E/4\rfloor$ and $b_{\rm top}=\lfloor E'/4\rfloor$. For large $E$, $a_{\rm top}<2b_{\rm top}$ and $a_{\rm top}<\lfloor E'/2\rfloor$. Each prime in $(b_{\rm top},a_{\rm top}]$ divides the numerator $a_{\rm top}!$ of $\binom{a_{\rm top}}{b_{\rm top}}$. Both denominator factorials are coprime to that prime because it exceeds both $b_{\rm top}$ and $a_{\rm top}-b_{\rm top}$, so the product of these distinct primes divides the binomial coefficient.

By the binomial theorem, $\binom{a_{\rm top}}{b_{\rm top}}\le2^{a_{\rm top}}$, so $U_{\rm top}\le 2^{a_{\rm top}}<2^{\lfloor E'/2\rfloor}$.

The digit bound therefore applies to the remainder in $M_2(E')$. Use tail recursion for the final quotient there. Scale the remainder and quotient sets by $2^k$ and $2^kU_{\rm top}$, respectively. Both scaled sets consist of divisors of $M_2(E)=2^kM_2(E')U_{\rm top}$, since their unscaled terms divide $M_2(E')$. These groups occupy disjoint ranges because each term in the remainder is below $U_{\rm top}$, and both groups consist of multiples of $2^k$, separating them from the original lift. The cube of the logarithm decreases by at least $(\log(E+2))^2/2$, and $\ell(E')\le\ell(E)$. For large enough $C_5$, the resulting decrease in the tail bound pays for the terms in the digit and modular sums. Enlarging $C_5$ also covers the finite base.

For the factorial bound, the case $t=n!$ uses one term. For $2\le n<64$ use practicality of $n!$ and at most $64!$ terms, absorbing this bounded cost into the constant. For $n\ge64$ put $E=v_2(n!)$. The first term of Legendre's formula gives $\lfloor n/2\rfloor\le E$, and summing its geometric bound gives $E\le n$. Thus $M_2(E)$ divides $n!$, including all the odd primes up to $\lfloor E/4\rfloor$. Pack the remaining factorial factor with prime bound $n$ and cap $2^{\lfloor E/2\rfloor}$. Dividing this cap by $n$ and taking the floor still leaves at least $2^{\lfloor n/8\rfloor}$, yielding at most $25\log n$ positions. The exponent $E$ supports digits of width $\lfloor E/2\rfloor$ and the final quotient lies below $M_2(E)$. Since $\log(E+2)\le3\log n$ and $\ell(E)\le\ell(n)$, assembly gives the factorial bound with two iterated-log factors.

## Appendix B. Lean concordance

The declarations below are at the release commit. The release records a passing Lean CI job. For this revision, Lean 4.36.0 checked the type restatement in `Verify.lean` against the existing compiled dependencies. A separate query printed the type and axioms of the main theorem. For both `Erdos18.erdos18_alpha3_loglog1` and `check_alpha3_loglog1`, Lean reported `propext`, `Classical.choice` and `Quot.sound`. [CI job][CI] · [Verify.lean, lines 23–34][Verify]

| Passage | Lean declaration | Location |
| --- | --- | --- |
| Main theorem | `Erdos18.erdos18_alpha3_loglog1` | `Erdos18/PrimeFieldMain.lean:894` |
| 1, packing | `Erdos18.greedy_factorize` | `Erdos18/MainTheorem.lean:1103` |
| 1, representation | `Erdos18.mixed_radix_stage1` | `Erdos18/MainTheorem.lean:1177` |
| 2, factorial divisibility | `Erdos18.M_core_dvd_factorial` | `Erdos18/PrimeFieldCovering.lean:792` |
| 2, size bound | `Erdos18.M_core_le_two_pow` | `Erdos18/PrimeFieldCovering.lean:869` |
| 3, prime bands | `Erdos18.exists_prime_band` | `Erdos18/PrimeFieldCovering.lean:1163` |
| 3, large-index threshold | `exists_primefield_threshold` (private) | `Erdos18/PrimeFieldMain.lean:208` |
| 3, exponential radix | `K_strip_exponential_lower` (private) | `Erdos18/PrimeFieldMain.lean:329` |
| 4, uniform field gain | `Erdos18.fq_uniform_dilation_entropy_gain` | `Erdos18/PrimeFieldEntropy.lean:867` |
| 4, relative-entropy estimate | `Erdos18.pointwise_kl_contraction_le` | `Erdos18/PrimeFieldEntropy.lean:367` |
| 4, centered deficit identity | `Erdos18.deficit_zmod_eq_sum_B` | `Erdos18/PrimeFieldEntropy.lean:80` |
| 5, smooth-set density | `Erdos18.smoothSet_card_ge` | `Erdos18/PrimeFieldDilation.lean:224` |
| 5, joint field gain | `Erdos18.crt_list_dilation_entropy_gain` | `Erdos18/PrimeFieldCovering.lean:530` |
| 5, conditional CRT chain rule | `Erdos18.Hnat_crt_chain_rule` | `Erdos18/PrimeFieldCovering.lean:100` |
| 6, strip covering | `Erdos18.mod_Mprime_covering` | `Erdos18/PrimeFieldCovering.lean:2802` |
| 6, adaptive gain | `Erdos18.adaptive_dilation_contraction` | `Erdos18/PrimeFieldCovering.lean:2037` |
| 7, exact prime-field digits | `Erdos18.exact_digit_rep_primefield` | `Erdos18/PrimeFieldCovering.lean:3032` |
| 8, prime-field tail | `Erdos18.stage2_tail_recursion_primefield` | `Erdos18/PrimeFieldMain.lean:582` |
| 8, middle range | `branchB_eleven_prime_rep` (private) | `Erdos18/PrimeFieldMain.lean:432` |
| 8, numerical cost | `R_cover_le_const` (private) | `Erdos18/PrimeFieldMain.lean:118` |
| 9, dyadic covering | `Erdos18.mod_two_pow_covering_alpha3` | `Erdos18/Alpha3Covering.lean:1867` |
| 9, conditional bit gain | `Erdos18.condBitEnt_conv_sub_ge_f4nat` | `Erdos18/Alpha3Entropy.lean:360` |
| 9, scale sum | `Erdos18.SigmaStar_le` | `Erdos18/Alpha3Covering.lean:725` |
| 9, block divisor properties | `Erdos18.D_kt_props` | `Erdos18/Alpha3Covering.lean:175` |
| 9, rate upper bound | `Erdos18.g_kt_le_log_two` | `Erdos18/Alpha3Covering.lean:579` |
| 9, inverse-rate monotonicity | `Erdos18.psiNat_anti` | `Erdos18/Alpha3Entropy.lean:78` |
| 9, shift-weight normalization | `Erdos18.shiftWeightStar_sum_one` | `Erdos18/Alpha3Covering.lean:1429` |
| 9, convex gain factor | `Erdos18.convexOn_f4nat` | `Erdos18/Alpha3Entropy.lean:169` |
| 10, carry recursion | `Erdos18.lemma4_carry_recursion_alpha3` | `Erdos18/Alpha3Main.lean:86` |
| 10, tag supply | `Erdos18.exists_bertrand_exceeds_R` | `Erdos18/MainTheorem.lean:225` |
| 11, dyadic tail | `Erdos18.stage2_tail_recursion_alpha3` | `Erdos18/Alpha3Main.lean:294` |
| 11, factorial fallback | `Erdos18.erdos18_alpha3_loglog2` | `Erdos18/Alpha3Main.lean:581` |
| Quantitative Bertrand estimate | `Erdos18.bertrand_quantitative` | `Erdos18/Chebyshev.lean:266` |
| Chebyshev prime-count lower bound | `Erdos18.prime_counting_lower`, using Mathlib's `Chebyshev.pi_ge_of_four_le` | `Erdos18/Chebyshev.lean:104–112` |
| Remove the prime two | `Erdos18.oddPrimeCounting_eq_primeCounting_sub_one` | `Erdos18/Chebyshev.lean:83` |
| Chebyshev primorial bound | `primorial_le_four_pow` | `Mathlib/NumberTheory/Primorial.lean:142`, used at `Erdos18/PrimeFieldCovering.lean:873`, `:877`, `:888` |
| Factorial valuations | `Nat.factorization_factorial`, `Erdos18.factorial_two_val_bounds`, `pow_div_dvd_factorial'` (private) | Full Legendre formula for the exposition at `Mathlib/Data/Nat/Choose/Factorization.lean:42`. Local bounds at `Erdos18/MainTheorem.lean:1031`, used at `Erdos18/Alpha3Main.lean:637–639`, and `Erdos18/PrimeFieldCovering.lean:728`, used at `:796–797`. |
| Shifted logarithm | `Erdos18.one_lt_log_log_add16_all` | `Erdos18/Alpha3Main.lean:21`, used at `Erdos18/PrimeFieldMain.lean:910` |
| Strip-product logarithm | `log_prod_Qstrip_ge` (private) | `Erdos18/PrimeFieldMain.lean:165`, used at `:974` and at half scale at `:733` |
| Reserved divisor and monotonicity | `Erdos18.M_core`, `Erdos18.M_core_mono_dvd` | `Erdos18/PrimeFieldCovering.lean:719`, `:859` |
| Practicality of the reserves | `Erdos18.practical_mul_step`, `Erdos18.practical_factorial`, `Erdos18.M_core_practical`, `Erdos18.practical_M_tail` | `Erdos18/MainTheorem.lean:70`, `:141`, `Erdos18/PrimeFieldMain.lean:94`, `Erdos18/MainTheorem.lean:111` |
| Strip-prime selection for a digit and the binary correction | `exists_greedy_prime_subset` (private), `Erdos18.binary_rep_pow2` | `Erdos18/PrimeFieldCovering.lean:2942`, `:2908` |
| Chinese remainder isomorphism | `ZMod.chineseRemainder` | `Mathlib/Data/ZMod/Basic.lean:888`, first applied in `fstMarg` at `Erdos18/PrimeFieldCovering.lean:65` |
| Uniform and two-draw laws | `Erdos18.PMF_ZMod`, `Erdos18.unifFinsetPMF`, `Erdos18.mixDilate` | `Erdos18/PrimeFieldEntropy.lean:34`, `Erdos18/PrimeFieldCovering.lean:32`, `:1695`. The caller constructs them at `:2241–2250`. The fields give nonnegative masses summing to one. |
| Field gain by averaging and Jensen's inequality | `fq_dilation_jensen_ge_kl` (private) | `Erdos18/PrimeFieldEntropy.lean:685` |
| Smooth-dilator probability and transfer to field gain | `Erdos18.two_factor_smooth_dilator_prob`, `Erdos18.fq_general_dilation_entropy_gain` | `Erdos18/PrimeFieldDilation.lean:353`, `Erdos18/PrimeFieldEntropy.lean:1072` |
| Conditional and mixture gains | `Erdos18.Hnat_conv_dilate_crt_ge`, `Erdos18.Hnat_conv_mixDilate_ge`, `Erdos18.Hnat_conv_dilate_sub_nonneg` | `Erdos18/PrimeFieldCovering.lean:200`, `:1754`, `Erdos18/PrimeFieldEntropy.lean:565` |
| Prime-strip support entropy and the pigeonhole principle | `Erdos18.Hnat_zmod_le_log_supp`, `pigeonhole_sum_zmod` (private) | `Erdos18/PrimeFieldCovering.lean:1626`, `:2651` |
| Dyadic law and its construction | `Erdos18.PMF_Fin`, `Erdos18.divPMF`, `Erdos18.Y_star` | `Erdos18/Entropy.lean:313`, `Erdos18/Alpha3Covering.lean:276`, `:1459`, using the normalized shift weights at `:1429` |
| 9, shifted-block convolution and entropy concavity | `Erdos18.convPMF_mixPMF_right`, `Erdos18.Hnat_mixPMF_ge` | `Erdos18/Entropy.lean:498`, `:408`, used at `Erdos18/Alpha3Covering.lean:1467–1478`. |
| Binary support bound and chain rule | `Erdos18.Hnat_le_log_supp`, `Erdos18.Hnat_eq_sum_condBitEnt` | `Erdos18/Entropy.lean:331`, `:708` |
| Binary entropy comparison and block placement | `Erdos18.binEntropy_deficit_mul_le`, `Erdos18.shiftSet_coverage`, `Erdos18.Hnat_conv_Y_star_sub_ge` | `Erdos18/Entropy.lean:118`, `Erdos18/Covering.lean:418`, `Erdos18/Alpha3Covering.lean:1464` |
| 9, logarithm bound, Cauchy–Schwarz and finite binary gain | `Erdos18.log_le_sub_one_div_sqrt`, `Erdos18.binEntropy_sq_le`, `Erdos18.binEntropy_f4nat_le` | `Erdos18/Entropy.lean:24`, `:61` (the squared-difference estimate at `:102–106`). The finite gain comparison at `Erdos18/Alpha3Entropy.lean:216` uses the squared entropy bound at `:248` and is applied at `:325`. |
| Guarded product family | `Erdos18.candB`, `Erdos18.D_kt` | `Erdos18/Alpha3Covering.lean:39`, `:67` |
| Dyadic top-product bound and binomial theorem | `Erdos18.uTop_dvd_choose`, `Nat.sum_range_choose` | `Erdos18/Chebyshev.lean:364`, `Mathlib/Data/Nat/Choose/Sum.lean:94`, applied at `Erdos18/Alpha3Main.lean:380–387` |
| Dyadic binary expansion | `Erdos18.binary_rep` | `Erdos18/MainTheorem.lean:22`, used at `Erdos18/Alpha3Main.lean:108` |
| Dyadic majority intersection | `Erdos18.pigeonhole_finset_cover` | `Erdos18/Covering.lean:1084`, used at `Erdos18/Alpha3Covering.lean:2013` |
| Dyadic reserve divisibility | `Erdos18.M_tail_dvd_factorial` | `Erdos18/MainTheorem.lean:1067`, used at `Erdos18/Alpha3Main.lean:641` |

### Dependencies of the main theorem

`erdos18_alpha3_loglog1` uses the dyadic factorial bound for small indices (`PrimeFieldMain.lean:899, 934–957`). For large indices it takes the prime band, radix bound and reserve (`:900–902, 965–978`), then packs the excess and bounds the block count (`:991–1032`). The exact digit and tail theorems supply representations for the calls to mixed radix (`:1035–1061`). Within the digit theorem, the working modulus is chosen in `PrimeFieldCovering.lean:3079–3087`. Within the tail theorem, the two-scale divisibility and packing step is in `PrimeFieldMain.lean:693–738, 812–825`.

The wrapper `check_alpha3_loglog1` in `Verify.lean:23–29` restates the result and directly invokes `erdos18_alpha3_loglog1`.

## References

- vinnor. [*Erdős problem 18*, Lean release v1.0.0][Release], 27 November 2026, commit `92de2ab5d5025fc5bb20edaa04705f958e517d11`.
- vinnor. [Hexagon manuscript 2611.01177v1][AuthorPaper], 27 November 2026. Citation only.
- The Formal Conjectures Authors. [*Erdős Problem 18*, parts (a)–(c)][FC]. Lean source, pinned revision.
- Mathlib contributors. [*Primorial.lean*, primorial bound][Primorial]. Lean source, pinned revision.
- GPT-5.6 Sol Pro, prompted by Liam Price. *Sparse Divisor Sums*, 2026. Bibliographic credit from [van Doorn and GPT-6 Astra Pro][VD].

- Emmanuel Abbe, Jiange Li and Mokshay Madiman. [*Entropies of Weighted Sums in Cyclic Groups and an Application to Polar Codes*][ALM]. Entropy 19(9), 235, 2017.
- Daniel Berend and J. E. Harmse. [*Gaps between Consecutive Divisors of Factorials*][BH]. Annales de l'Institut Fourier 43(3), 569–583, 1993.
- Thomas F. Bloom. [Erdős Problems, problem 18][Problem].
- Pafnuty Chebyshev. [*Mémoire sur les nombres premiers*][Chebyshev]. Journal de Mathématiques Pures et Appliquées, first series, 17, 366–390, 1852.
- Pál Erdős. [*Beweis eines Satzes von Tschebyschef*][Erdos32]. Acta Scientiarum Mathematicarum (Szeged) 5, 194–198, 1932.
- Pál Erdős. [*Az 1/x₁ + 1/x₂ + … + 1/xₙ = a/b egyenlet egész számú megoldásairól*][Erdos50]. Matematikai Lapok 1, 192–210, 1950.
- Pál Erdős. [*Some problems and results on additive and multiplicative number theory*][Erdos81]. In *Analytic Number Theory* (Philadelphia, 1980), Lecture Notes in Mathematics 899, Springer, 171–182, 1981.
- Pál Erdős. [*Some of My Favourite Problems in Number Theory, Combinatorics, and Geometry*][Erdos95]. Resenhas 2(2), 165–186, 1995.
- Pál Erdős and Ronald L. Graham. [*Old and New Problems and Results in Combinatorial Number Theory*][EG]. L'Enseignement Mathématique, Monographie 28, 1980.
- Pál Erdős, S. W. Graham, Aleksandar Ivić and Carl Pomerance. [*On the Number of Divisors of n!*][EGIP]. In *Analytic Number Theory*, vol. I, Birkhäuser, 1996.
- Ben Green, Freddie Manners and Terence Tao. [*Sumsets and Entropy Revisited*][GMT]. Random Structures & Algorithms 66(1), e21252, 2025. Link to author preprint.
- David J. Grynkiewicz. [*The Pigeonhole and Multiplicity Bounds*][Grynkiewicz]. In *Structural Additive Theory*, Springer, 57–60, 2013.
- Michael Hochman. [*On Self-Similar Sets with Overlaps and Inverse Theorems for Entropy*][Hochman]. Annals of Mathematics 180(2), 773–822, 2014.
- Will Howe, Grant Huffman, Jensen Kohlmeyer and Liam Kruer. [*Harmonic Dyadic Shifts and Short Sums of Factorial Divisors*][Howe]. Hexagon preprint 2611.00748v1, 20 November 2026.
- Scott D. Hughes. [*Sums of Distinct Divisors of Factorials*][Hughes]. Integers 26, A140, 2026.
- JenW1N. [Lean submission for Erdős problem 18(b)][Jen]. Conjectures.io, approved 16 September 2026.
- Varun Jog and Venkat Anantharam. [*The Entropy Power Inequality and Mrs. Gerber's Lemma for Abelian Groups of Order 2ⁿ*][JA]. arXiv:1207.6355, 2012.
- Donald E. Knuth. [*The Art of Computer Programming*, vol. 2, *Seminumerical Algorithms*, 3rd ed., §4.1][Knuth]. Addison-Wesley, 1997. InformIT excerpt, 2014.
- Jensen Kohlmeyer and Liam Kruer. *Short sums of factorial divisors and Erdős Problem 18(b)*. Manuscript dated 16 September 2026. [Howe et al., dated bibliography entry][HoweBib]
- Giuseppe Melfi. [*On Two Conjectures about Practical Numbers*][Melfi]. Journal of Number Theory 56(1), 205–210, 1996.
- Éric Saias. [*Entiers à diviseurs denses 1*][Saias]. Journal of Number Theory 62(1), 163–191, 1997.
- Claude E. Shannon. [*A Mathematical Theory of Communication*][Shannon]. Bell System Technical Journal 27, 379–423 and 623–656, 1948.
- Wacław Sierpiński. [*Sur une propriété des nombres naturels*][Sierpinski]. Annali di Matematica Pura ed Applicata 39, 69–74, 1955.
- A. K. Srinivasan. *Practical Numbers*. Current Science 17, 179–180, 1948. [Bibliographic citation in Weingartner, reference 9][Weingartner]
- B. M. Stewart. [*Sums of Distinct Divisors*][Stewart]. American Journal of Mathematics 76(4), 779–785, 1954.
- Terence Tao. [*Sumset and inverse sumset theorems for Shannon entropy*][Tao]. Combinatorics, Probability and Computing 19(4), 603–639, 2010.
- Gérald Tenenbaum. [*Sur un problème extrémal en arithmétique*][Ten87]. Annales de l'Institut Fourier 37(2), 1–18, 1987. [Corrigendum][Ten00], 50(1), 317–319, 2000.
- Gérald Tenenbaum and Hisashi Yokota. [*Length and Denominators of Egyptian Fractions, III*][TY]. Journal of Number Theory 35(2), 150–156, 1990.
- Wouter van Doorn and GPT-6 Astra Pro. [*Practical Numbers and Egyptian Fractions*][VD]. GitHub manuscript, 2026.
- M. D. Vose. [*Integers with Consecutive Divisors in Small Ratio*][Vose84]. Journal of Number Theory 19(2), 233–238, 1984.
- M. D. Vose. [*Egyptian Fractions*][Vose85]. Bulletin of the London Mathematical Society 17(1), 21–24, 1985.
- Andreas Weingartner. [*Practical Numbers and the Distribution of Divisors*][Weingartner]. Quarterly Journal of Mathematics 66(2), 743–758, 2015.
- Aaron D. Wyner and Jacob Ziv. [*A Theorem on the Entropy of Certain Binary Sequences and Applications: Part I*][WZ]. IEEE Transactions on Information Theory 19(6), 769–772, 1973.
- Hisashi Yokota. [*On a Sum of Divisors*][Yokota]. Canadian Mathematical Bulletin 35(3), 423–430, 1992.
- Hisashi Yokota. [*On a Knapsack Problem Involving Divisors of n!*][Yokota95]. Research Bulletin of Hiroshima Institute of Technology 29, 25–28, 1995.

[ALM]: https://www.mdpi.com/1099-4300/19/9/235
[AuthorNotes]: https://github.com/vinnor/erdos-18/blob/v1.0.0/PROOF.md
[AuthorPaper]: https://hexagonmath.org/2611.01177v1
[BH]: https://www.numdam.org/article/AIF_1993__43_3_569_0.pdf
[Chebyshev]: https://www.numdam.org/item/JMPA_1852_1_17__366_0.pdf
[CI]: https://github.com/vinnor/erdos-18/actions/runs/45966950025
[EG]: https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf
[EGIP]: https://math.dartmouth.edu/~carlp/factorial.pdf
[Erdos32]: https://www.renyi.hu/~p_erdos/1932-01.pdf
[Erdos50]: https://www.renyi.hu/~p_erdos/1950-02.pdf#page=8
[Erdos81]: https://renyi.hu/~p_erdos/1981-33.pdf#page=2
[Erdos95]: https://users.ime.usp.br/~yoshi/resenhas/abstracts/Erdos.pdf#page=7
[FC]: https://github.com/google-deepmind/formal-conjectures/blob/a64e959c32c270df4dd0d96d2027481f15750534/FormalConjectures/ErdosProblems/18.lean#L214-L244
[GMT]: https://arxiv.org/pdf/2306.13403
[Grynkiewicz]: https://link.springer.com/chapter/10.1007/978-3-319-00416-7_5
[Hochman]: https://annals.math.princeton.edu/wp-content/uploads/annals-v180-n2-p07-p.pdf
[Howe]: https://hexagonmath.org/pdf/2611.00748v1
[HoweBib]: https://raw.githubusercontent.com/Ghuffy1/erdos18-harmonic-shifts/4b2ed2d07693602fa3b87fb5aa72fe16933f98af/paper/references.bib
[HoweCredit]: https://raw.githubusercontent.com/Ghuffy1/erdos18-harmonic-shifts/4b2ed2d07693602fa3b87fb5aa72fe16933f98af/ATTRIBUTION.md
[HoweRecord]: https://hexagonmath.org/2611.00748v1
[Hughes]: https://math.colgate.edu/~integers/aa140/aa140.pdf
[JA]: https://arxiv.org/pdf/1207.6355
[Jen]: https://conjectures.io/results/e93a2766-4c70-4564-b565-d0c556f35929/solution
[Knuth]: https://www.informit.com/articles/article.aspx?p=2221791
[Melfi]: https://www.sciencedirect.com/science/article/pii/S0022314X96900128
[Primorial]: https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/NumberTheory/Primorial.lean#L142
[Problem]: https://www.erdosproblems.com/18
[Release]: https://github.com/vinnor/erdos-18/releases/tag/v1.0.0
[Root]: https://github.com/vinnor/erdos-18/blob/92de2ab5d5025fc5bb20edaa04705f958e517d11/erdos18_lean/Erdos18/PrimeFieldMain.lean#L894
[Saias]: https://www.sciencedirect.com/science/article/pii/S0022314X97920576
[Shannon]: https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf
[Sierpinski]: https://link.springer.com/content/pdf/10.1007/BF02410762.pdf
[Stewart]: https://www.jstor.org/stable/2372651
[Tao]: https://arxiv.org/abs/0906.4387
[Ten87]: https://www.numdam.org/item/AIF_1987__37_2_1_0/
[Ten00]: https://www.numdam.org/item/AIF_2000__50_1_317_0/
[TY]: https://tenenb.perso.math.cnrs.fr/PPP/Egyptian.pdf
[VD]: https://raw.githubusercontent.com/Woett/ChatGPT-s-note-on-Erdos18/56b455ae6949b76f41292d35829034ebb8663241/Practical%20numbers%20and%20Egyptian%20fractions.tex
[Verify]: https://github.com/vinnor/erdos-18/blob/92de2ab5d5025fc5bb20edaa04705f958e517d11/erdos18_lean/Verify.lean#L23-L34
[Vose84]: https://doi.org/10.1016/0022-314X(84)90107-0
[Vose85]: https://londmathsoc.onlinelibrary.wiley.com/doi/10.1112/blms/17.1.21
[Weingartner]: https://arxiv.org/html/1405.2585
[WZ]: https://cris.technion.ac.il/en/publications/a-theorem-on-the-entropy-of-certain-binary-sequences-and-applicat/
[Yokota]: https://www.cambridge.org/core/services/aop-cambridge-core/content/view/422DDD1972CEF8DC6A7DF98EB7060A79/S0008439500010882a.pdf/on_a_sum_of_divisors.pdf
[Yokota95]: https://jglobal.jst.go.jp/detail?JGLOBAL_ID=200902179472007507
