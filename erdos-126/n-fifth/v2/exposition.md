# Erdős problem #126 and the fifth-root lower bound on the number of sum primes

> **Exposition only.** The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Version 2, round 2, 28 November 2026.

> AI models wrote, revised and reviewed this exposition from the Lean proof. No human wrote or checked the text. Louis P. Slothouber initiated the exposition project. The deliberate reading condition excluded two existing accounts. [Thomas F. Bloom's informal account on erdosproblems.com/126][bloom] · [Tom Adamczewski and Thomas F. Bloom's Epoch AI paper, *FrontierMath Erdős*, arXiv:2609.25050][ab]

## Abstract

Let $S(A)$ be the primes dividing sums of two distinct members of a finite set $A$ of nonnegative integers. The main theorem is $|A|\le65(|S(A)|+1)^5$. The same repository proves the stronger bound $|A|\le3|S(A)|^2+2$, which gives a square-root lower bound for the number of sum primes. The fifth-power proof, found by a pre-release version of GPT-6 Astra, uses two estimates on the height of a subset. For positive sets of gcd one, signed prime-power counts give a subset whose maximum after division by its gcd is small in terms of $H=\max A$. A second estimate bounds $H$ in terms of that same maximum. Substituting one estimate into the other lets us cancel $\log H$ and bound $|A|$ in terms of $|S(A)|$ alone. [Fifth-power Lean file][fifth] · [Quadratic Lean file][quadratic] · [Repository provenance][repo-yaml]

## 1. Introduction

This note explains the fifth-power bound on $|A|$ in terms of $r=|S(A)|$, the number of sum primes. The same Lean repository proves the stronger inequality $|A|\le3r^2+2$. The fifth-power proof uses a small subset to control the height of a set whose elements can be arbitrarily large. [Fifth-power Lean file][fifth] · [Quadratic Lean file][quadratic]

Write $\mathbb N_0=\{0,1,2,\ldots\}$ and $\mathbb N_{>0}=\{1,2,\ldots\}$. For a positive integer $x$ let $\operatorname{supp}(x)$ be the set of primes dividing $x$. For a finite set $A\subseteq\mathbb N_0$, put
$$
P(A)=\prod_{\substack{a,b\in A\\a\ne b}}(a+b),\qquad S(A)=\operatorname{supp}(P(A)).
$$
Every factor is positive, even if $0\in A$. Each unordered pair occurs twice, so the ordered and unordered products have the same prime support. The empty product is $1$. Write $\log$ for the natural logarithm. Let $f(n)$ be the least value of $|S(A)|$ among $n$-element sets. The possible counts form a nonempty set of nonnegative integers, so the minimum is attained.

**Main theorem (Proposition 18).** Every finite set $A\subseteq\mathbb N_0$ satisfies $|A|\le65(r+1)^5$ for $r=|S(A)|$.

Taking fifth roots for a minimizing set gives the following inequality (not formalized).
$$
f(n)\ge (n/65)^{1/5}-1.
$$

Grünwald and Lázár asked whether all the distinct-pair sums in an infinite set of positive integers could be composed of a fixed finite list of primes. They gave a negative answer using a theorem of Pólya (not formalized). Erdős and Turán's Theorem I (1934) gives $n<3\cdot2^{r-1}$ for a positive set of size $n\ge2$ with $r$ sum primes (not formalized). Deleting a possible zero loses at most one element, so $f$ grows at least logarithmically (not formalized). Erdős and Turán conjectured that the maximal size with $r$ sum primes is $O(r^{1+\epsilon})$ for every $\epsilon>0$ (not formalized). In the other direction, $A=\{1,\ldots,n\}$ has all its distinct-pair sums at most $2n-1$, so $f(n)\le\pi(2n-1)$ for $n\ge2$, where $\pi(x)$ counts the primes at most $x$ (not formalized). [Erdős and Turán, §§1–3, pp. 608–610][et] · [Pólya's paper][polya]

Erdős later asked whether $f(n)/\log n\to+\infty$. His 1976 conference paper proposed stronger growth for a related product that includes the diagonal sums (not formalized). The limit for distinct pairs is a corollary of the main theorem. [Repository problem statement and source notes][repo-yaml] · [Erdős, p. 36][erdos-manitoba]

**Theorem 20 (Erdős problem 126).**

$$
\begin{gathered}
\text{Let } f:\mathbb N_0\to\mathbb N_0.
\text{ Assume that for every }n\in\mathbb N_0,\quad\\
f(n)\text{ is the greatest } b_0\in\mathbb N_0\text{ such that }\\
 b_0\le |S(A)|\text{ for every finite }A\subseteq\mathbb N_0\text{ of size }n.\\
\text{Then }\lim_{n\to\infty}\frac{f(n)}{\log n}=+\infty .
\end{gathered}
$$

### The two height estimates

Work first with a positive set $A$ of gcd one, put $n=|A|$, $r=|S(A)|$, and write $H=\max A$. For a finite set $C\subseteq\mathbb N_0$, its primitive part $C^\ast$ is the image under division by $\gcd C$ when that gcd is positive, and is $C$ itself otherwise. The gcd of the empty set is $0$. Write $h(C)=\max C^\ast$, with $\max\varnothing=0$. For positive $a,b$, write the following distance, whose weighted valuation formula is not formalized:
$$
d(a,b)=\log\!\left(\frac{a}{\gcd(a,b)}\right)+\log\!\left(\frac{b}{\gcd(a,b)}\right)
       =\sum_p |v_p(a)-v_p(b)|\log p,
$$
where $v_p(x)$ is the exponent of $p$ in the nonzero integer $x$. The last equality follows by prime factorization. This weighted $\ell^1$ distance is nonnegative and vanishes on the diagonal. It is invariant under common scaling (not formalized).

The proof uses two ideas of Erdős and Turán. Their halving lemma assigns an odd-prime sign to the residue of an integer after its factors of that prime are removed. Here those signs weight prime-power counts in quadratic forms over all pairs. The proof of their Theorem III uses divisibility of gaps between fixed shifts. Here that argument bounds the coefficients of the linear expressions $t+ub$ in §4. [Erdős and Turán, §2 and the proof of Theorem III][et] · [Proof of Theorem III, §5][et-iii]

Average the total distance over the rows, where the row at $a$ consists of the distances $d(a,b)$ to all $b\in A$. Choose a row with a small total and call its index $a$ the center. When $n\ge2m$ for $m=r+2$, choose $m$ elements with small total distance from $a$. Let $C$ be those elements together with $a$. Including $a$ adds zero distance. These distances bound both the quotient $a/\gcd C$ and the size of the largest selected element relative to $a$. Later, one selected element may coincide with a given $x\in A$, and each prime can exclude one more. Choosing $r+2$ leaves at least one usable element. The two bounds for this $C$ are
$$
n\log h(C)\le16(r+2)r^2\log(2H),\qquad
\log H\le r(r+1)\log h(C).
$$
Substitute the first bound into the second and use $\log(2H)\le2\log H$ for $H\ge2$. Dividing by $\log H$ removes the dependence on height. The fifth power comes from two factors of order $r$ in the energy estimate, one from selecting $r+2$ elements, and two from recovering the ambient height. One energy factor counts primes in the diagonal bound and the other counts the sign vectors tested. With $h=h(C)$, the reduced parameters are at most $h^r$, and bounding the common scale over at most $r$ primes gives $h^{r^2}$.

### Scope and credits

A pre-release version of GPT-6 Astra found this proof in an additional attempt for Epoch AI's FrontierMath Erdős benchmark. The exposition follows the fifth-power proof at commit `158bfe26`. Google DeepMind's Formal Conjectures supplied the formal problem statement. Lean checks the source declarations. The prose and its references to Lean are an AI-written exposition. [Repository provenance][repo-yaml] · [Formal Conjectures statement][formal-conjectures] · [Fifth-power Lean file][fifth]

Please report errors by email or through the `erdos-126` folder in the GitHub results repository. [Email Louis P. Slothouber](mailto:lpslot@me.com) · [GitHub results](../../README.md)

## 2. Signed prime-power energy

Counting sign vectors gives the classical bound $|A|\le2^r$ for positive sets (not formalized). See §7 for the count. Keeping the depths of the prime-power congruences gives more information about each pair. For each prime $p$, subtract the count of congruences $a\equiv-b$ from the count of $a\equiv b$ at successive powers of $p$, and weight the difference by $\log p$. Negation permutes residue classes, so each prime matrix has a nonnegative quadratic form. Adding the matrices without signs accounts for every prime factor of $a+b$ and at most all the factors of $|a-b|$ for distinct $a,b$. The resulting off-diagonal entries are nonpositive, which lets us bound the total form using its diagonal.

To bound $d(a,b)$, give each element a sign at each prime and multiply the entry at $(a,b)$ by the product of its two signs. The sign product is $-1$ when the unit residues are opposite in the sense of Proposition 2, so the subtraction of the sum valuation then contributes positively. The signs depend on the prime. To bound one signed form, hold its sign vector fixed and add the other prime forms evaluated at that vector. Their nonnegativity gives the comparison with the total form. Proposition 6 sums these bounds over the primes.

For a real array $\mathcal Z$ on a finite set $I$, put $Q_{\mathcal Z}(\mathbf c)=\sum_{i,j\in I}c_i c_j\mathcal Z(i,j)$ for $\mathbf c\in\mathbb R^I$. Write $\mathbf1$ for the indicator of its subscripted condition.

### Proposition 1. Positivity from permuting the residue classes

$$
\begin{gathered}
\text{For all finite sets }I,Y,\ \rho:I\to Y,\ \text{permutations }e:Y\to Y,\text{ and }\mathbf c\in\mathbb R^I,\\
\sum_{i,j\in I} c_i c_j
  \bigl(\mathbf1_{\rho(j)=\rho(i)}-\mathbf1_{\rho(j)=e(\rho(i))}\bigr)\ \ge 0 .
\end{gathered}
$$

**Proof.** Set $V_z=\sum_{\rho(i)=z}c_i$. Grouping the ordered pairs by their labels gives $\sum_z V_z^2$ from the first indicator and $\sum_z V_zV_{e(z)}$ from the second. The permutation $e$ reindexes the labels, so the difference is
$$
\sum_z V_z^2-\sum_z V_zV_{e(z)}=\tfrac12\sum_z(V_z-V_{e(z)})^2\ge0 .
$$
For residue labels and $e(z)=-z$, each pair of distinct opposite labels contributes one square, and each self-opposite label contributes zero.

### Proposition 2. Opposite residues have opposite signs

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

**Proof.** For odd $p$, the nonzero residues of $a,b$ sum to $p$, so exactly one is below $p/2$. At $2$, divisibility by $4$ makes the odd residues negatives of each other modulo $4$. Negation exchanges $1$ and $3$, so their signs differ.

### Proposition 3. Signed valuation comparison for units

$$
\begin{gathered}
\text{For every prime }p\text{ and distinct }a,b\in\mathbb N_0
\text{ with }p\nmid a,\ p\nmid b,\\
v_p(a+b)-v_p(2)\ \le\
\varepsilon_p(a)\varepsilon_p(b)\bigl(v_p(|a-b|)-v_p(a+b)\bigr).
\end{gathered}
$$

**Proof.** For equal signs, Proposition 2 gives $v_p(a+b)\le v_p(2)$. Also $v_p(|a-b|)\ge v_p(2)$, by evenness at $2$ and nonnegativity at odd primes. Thus the left side is nonpositive and the right side is nonnegative. For opposite signs the residues are distinct modulo $p$ at odd $p$ and modulo $4$ at $2$. Hence $v_p(|a-b|)\le v_p(2)$, which is the desired inequality after inserting the sign product $-1$ and cancelling $v_p(a+b)$.

For example (not formalized), at $p=2$, $a=1,b=3$ give $v_2(a+b)=2$ and $v_2(|a-b|)=1$. The correction $v_2(2)=1$ makes the inequality an equality.

### Proposition 4. Signed valuation comparison after removing common powers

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

**Proof.** A positive integer $x$ contributes $\min(k,v_p(x))$ to the count of powers $p^j$ with $1\le j\le k$ dividing it. The hypotheses therefore give $T_{p,k}(a,b)=v_p(|a-b|)-v_p(a+b)$. If $v_p(a)=v_p(b)=s$, division by $p^s$ removes the same exponent from the sum and difference, and $v_p(\gcd(a,b))=s$. Apply Proposition 3 to $a^{(p)},b^{(p)}$. If the valuations are unequal, the sum, difference and gcd all have the smaller valuation. Then $T_{p,k}(a,b)=0$ and the inequality reduces to $-v_p(2)\le0$.

For example, at $p=3$ the pair $3,9$ gives a difference of $6$ and a sum of $12$. Both have valuation one, so the two counts cancel and the signs have no effect (not formalized).

### Proposition 5. A diagonal bound for a quadratic form

$$
\begin{gathered}
\text{For every finite }I,\ \mathcal Z:I\times I\to\mathbb R,\ D\in\mathbb R,\text{ and }\mathbf c\in\mathbb R^I,\\
Q_{\mathcal Z}(\mathbf c')\ge0\quad\quad\text{for every }\mathbf c'\in\mathbb R^I,\qquad
\mathcal Z(i,j)\le0\quad(i\ne j),\qquad
\mathcal Z(i,i)\le D\quad(i\in I)\\
\Longrightarrow\qquad Q_{\mathcal Z}(\mathbf c)\le 2D\sum_{i\in I}c_i^2 .
\end{gathered}
$$

**Proof.** Add $Q_{\mathcal Z}(|\mathbf c|)\ge0$ to $Q_{\mathcal Z}(\mathbf c)$, taking absolute values coordinatewise. Each off-diagonal entry then has a nonnegative coefficient $c_i c_j+|c_i c_j|$, so its contribution is nonpositive. The diagonal terms give the bound $2D\sum_i c_i^2$. In particular, on any sign vector the bound is $2D|I|$.

### Proposition 6. Total gcd-distance bound

$$
\begin{gathered}
\text{For all finite }A\subseteq\mathbb N_{>0},\ \text{finite prime sets }S,
\text{ and }H\in\mathbb N_{>0},\\
A\subseteq[1,H],\quad S(A)\subseteq S
\quad\Longrightarrow\quad
E:=\sum_{a,b\in A}d(a,b)\ \le\ 4|S|^2|A|\log(2H).
\end{gathered}
$$

**Proof.** Put $n=|A|$, $r=|S|$ and $k_p=\lfloor\log_p(2H)\rfloor$. For $p\in S$, let $\mathcal M_p=(\log p)T_{p,k_p}$ on $A$, and put $\mathcal T=\sum_{p\in S}\mathcal M_p$. Apply Proposition 1 to negation modulo $p^j$ for each $1\le j\le k_p$. This gives $Q_{\mathcal M_p}\ge0$ on every vector. On the diagonal, $p^j$ always divides $a-a=0$, so $\mathcal M_p(a,a)$ counts the $j$ for which $p^j\nmid 2a$, with weight $\log p$. Thus $0\le\mathcal M_p(a,a)\le k_p\log p\le\log(2H)$, and the diagonal of $\mathcal T$ is bounded by $D=r\log(2H)$.

For $a\ne b$ the sum and absolute difference are positive and at most $2H$, so the truncations count their full valuations. Since $S$ contains every prime of $a+b$, prime factorization gives
$$
\mathcal T(a,b)\le\log|a-b|-\log(a+b)\le0 .
$$
For example (not formalized), $1+5=6$ and $|1-5|=4$, so the two weighted entries at $2$ and $3$ are $\log 2$ and $-\log 3$. The units agree modulo $4$ and have opposite signs modulo $3$. The entries without signs add to $\log(2/3)$, while the signed entries add to $\log 6$. Twice the signed sum bounds $d(1,5)=\log 5$. Multiplying both entries by a common sign gives at most $2\log(3/2)<\log 5$ after doubling.

For distinct $a,b$, multiply Proposition 4 by $\log p$ and sum over $S$. The sum term again counts all of $\log(a+b)$ because $S$ contains every prime of $a+b$. The subtractions count at most $\log\gcd(a,b)+\log 2$. Using $(a+b)/2\ge\sqrt{ab}$ gives
$$
\frac{d(a,b)}{2}\le
\log\!\left(\frac{a+b}{2\gcd(a,b)}\right)
\le \sum_{p\in S}\sigma_p(a)\sigma_p(b)\mathcal M_p(a,b).
$$
This also bounds $d(a,a)/2$ by the signed sum, since $d(a,a)=0$, $\sigma_p(a)^2=1$ and $\mathcal M_p(a,a)\ge0$.

Fix $p$ and evaluate all the forms at $\sigma_p$.
$$
Q_{\mathcal M_p}(\sigma_p)
\le Q_{\mathcal M_p}(\sigma_p)+\sum_{q\in S\setminus\{p\}}Q_{\mathcal M_q}(\sigma_p)
=Q_{\mathcal T}(\sigma_p)
\le 2Dn .
$$
Each term added is nonnegative. The last inequality uses Proposition 5 and $\sum_{a\in A}\sigma_p(a)^2=n$. Sum the distance comparison over $(a,b)\in A^2$ to obtain
$$
E\le 2\sum_{p\in S}Q_{\mathcal M_p}(\sigma_p)\le4rDn=4nr^2\log(2H).
$$
For nonempty $A$, take $S=S(A)$. Dividing by $n^2$ gives an average distance over ordered pairs of at most $4r^2\log(2H)/n$ (not formalized). Some center therefore has small total distance to $A$.

## 3. A subset of small primitive height

The distance from the center to the selected elements controls the height after division by their joint gcd. We keep $m=r+2$ elements. For a given $x\in A$, the height argument may discard one that equals $x$ and still needs more than $r$ left. Keeping $m$ elements retains a factor $m/n$ in the distance total.

### Proposition 7. Choosing a center

$$
\begin{gathered}
\text{For every nonempty finite }A\subseteq\mathbb N_{>0}
\text{ and }H\in\mathbb N_{>0}\text{ with }A\subseteq[1,H],\\
\exists a\in A\qquad \sum_{b\in A}d(a,b)\le4|S(A)|^2\log(2H).
\end{gathered}
$$

**Proof.** Some $a\in A$ has total distance to $A$ at most the average of those totals, which Proposition 6 bounds by $4|S(A)|^2\log(2H)$.

### Proposition 8. Choosing elements of small total weight

$$
\begin{gathered}
\text{For all finite sets } I,\ w:I\to\mathbb R_{\ge0},\
m\in\mathbb N_{>0}\text{ with }2m\le|I|,\\
\exists J\subseteq I\qquad |J|=m,\qquad
|I|\sum_{i\in J}w(i)\le2m\sum_{i\in I}w(i).
\end{gathered}
$$

**Proof.** Put $W=\sum_{i\in I}w(i)$. If fewer than $m$ indices satisfy $|I|w(i)\le2W$, more than $|I|/2$ violate it because $2m\le |I|$. Those indices alone would have total weight greater than $W$. Sum $|I|w(i)\le2W$ over any $m$ indices that satisfy it.

### Proposition 9. The quotient at the center

$$
\begin{gathered}
\text{For every finite }C\subseteq\mathbb N_{>0}\text{ and every }a\in C,\\
\log\!\left(\frac{a}{\gcd C}\right)\le \sum_{b\in C}d(a,b).
\end{gathered}
$$

**Proof.** Put $g=\gcd C$. At each prime, the exponent in $a/g$ is the largest exponent in any $a/\gcd(a,b)$ for $b\in C$. The sum of these exponents bounds the largest one, so $a/g$ divides $\prod_{b\in C}a/\gcd(a,b)$. Taking logarithms bounds $\log(a/g)$ by the sum of the first terms of $d(a,b)$, which is at most the total distance from $a$.

For example (not formalized), if $a=12$ and $C=\{12,4,6\}$, then $12/\gcd(12,4)=3$ and $12/\gcd(12,6)=2$. The joint gcd is $2$, so $12/\gcd C=6$ picks up the factors from both quotients.

### Proposition 10. Primitive height from a row

$$
\begin{gathered}
\text{For every finite }C\subseteq\mathbb N_{>0}\text{ and every }a\in C,\\
\log h(C)\le 2\sum_{b\in C}d(a,b).
\end{gathered}
$$

**Proof.** Let $g=\gcd C$ and $c=\max C$. Proposition 9 bounds $\log(a/g)$ by the total distance from $a$. Also $\log(c/a)\le d(a,c)$ since $d(a,c)-\log(c/a)=2\log(a/\gcd(a,c))\ge0$. Thus each of the two terms in $\log h(C)=\log(a/g)+\log(c/a)$ is at most that total distance.

## 4. Recovering the ambient height

Write the selected elements as $gb$ with $b$ in a set $B\subseteq[1,h]$. Call $b$ an anchor and $gb$ its scaled anchor. For fixed $x\in A$, discard the scaled anchor equal to $x$ if there is one. Starting with $r+2$ anchors leaves at least $r+1$ sums $x+gb$. Dividing each sum by $\gcd(x,g)$ gives $t+ub$ with $\gcd(t,u)=1$.

The gcd of two reduced sums divides the normalized gap $|b-y|$. Since the gap is at most $h$, a power of $p$ greater than $h$ can divide at most one reduced sum for each $p\in S(A)$. Some reduced sum therefore contains only prime powers at most $h$. It bounds $t$ and $u$. To recover $g$, use $\gcd A=1$ to find, for each prime of $g$, a possibly different $x$ for which the full power of that prime survives in $u=g/\gcd(x,g)$.

Propositions 11 and 12 extend Erdős and Turán's proof of Theorem III from fixed shifts to coprime affine parameters. At $u=1$ and $t=x$, Proposition 12 gives $x+1\le h^r$ when more than $r$ distinct shifts $x+b$ are supported on $r$ primes (not formalized). This implies their fixed-shift threshold $x\le h^r$. [Erdős and Turán, Theorem III][et-lemma] · [Proof, §5][et-iii]

### Proposition 11. A value dividing the common bound

$$
\begin{gathered}
\text{For every finite }I,\ F:I\to\mathbb N_{>0},\ \text{finite prime set }S,
\text{ and }M\in\mathbb N_{>0},\\
|I|>|S|,\qquad \operatorname{supp}(F(i))\subseteq S\quad(i\in I),\\
\gcd(F(i),F(j))\mid M\quad(i,j\in I,\ i\ne j)\\
\Longrightarrow\qquad \exists i\in I\quad F(i)\mid M .
\end{gathered}
$$

**Proof.** For each $i$ with $F(i)\nmid M$, choose a prime $p\in S$ with $v_p(F(i))>v_p(M)$. Two indices assigned the same prime would give a gcd with exponent greater than $v_p(M)$. Thus at most $|S|$ indices have $F(i)\nmid M$.

### Proposition 12. Bounding reduced affine parameters

$$
\begin{gathered}
\text{For every finite }B\subseteq\mathbb N_{>0},\ \text{finite prime set }S,\
t\in\mathbb N_0,\ u,h\in\mathbb N_{>0},\\
B\subseteq[1,h],\quad \gcd(t,u)=1,\quad
\operatorname{supp}(t+ub)\subseteq S\quad(b\in B),\quad |B|>|S|\\
\Longrightarrow\qquad t+u\le h^{|S|}.
\end{gathered}
$$

**Proof.** For distinct $b,y\in B$, the gcd of $t+ub$ and $t+uy$ divides $u(b-y)$ and is coprime to $u$, since $\gcd(t,u)=1$. It therefore divides $|b-y|$ and is at most $h$. Define $M(S,h)$ as the product of the largest powers of primes in $S$ that are at most $h$.
$$
M(S,h)=\prod_{p\in S}p^{\lfloor\log_p h\rfloor}.
$$
Any positive integer at most $h$ with support in $S$ divides $M(S,h)$, since each of its prime powers is at most $h$. This applies to the gcd of two affine values. Apply Proposition 11 with $I=B$, $F(b)=t+ub$ and $M=M(S,h)$. For an index $b$ with $F(b)\mid M(S,h)$, we have
$$
t+u\le F(b)\le M(S,h)\le h^{|S|}.
$$
For example (not formalized), take $B=\{1,2,3\}$, $t=u=1$ and $h=3$. The values are $2,3,4$, and $M(\{2,3\},3)=6$. The pair gcd of $2$ and $4$ divides $6$ even though it does not divide $h=3$. The value $4$ contains $2^2>h$, while $2$ and $3$ both divide $6$.

### Proposition 13. Reduced quotients from scaled anchors

$$
\begin{gathered}
\text{For every finite }A\subseteq\mathbb N_0,\ \text{finite }B\subseteq\mathbb N_{>0},
\text{ and }g,h\in\mathbb N_{>0},\\
B\subseteq[1,h],\quad \{gb:b\in B\}\subseteq A,\quad |B|\ge |S(A)|+2\\
\Longrightarrow\qquad
\forall x\in A,\quad \frac{x}{\gcd(x,g)}+\frac{g}{\gcd(x,g)}\le h^{|S(A)|}.
\end{gathered}
$$

**Proof.** Fix $x\in A$ and remove the anchor with $gb=x$ if it exists. More than $r=|S(A)|$ anchors remain, and for each of them $x$ and $gb$ are distinct. Set $\eta_x=\gcd(x,g)$, $t=x/\eta_x$ and $u=g/\eta_x$. Then $u>0$, $\gcd(t,u)=1$ and $x+gb=\eta_x(t+ub)$. Every prime of $t+ub$ thus belongs to $S(A)$. Proposition 12 gives $t+u\le h^r$.

### Bounding the height of $A$ from a subset

#### Proposition 14. Bounding the common scale

$$
\begin{gathered}
\text{For all finite }A,S\subseteq\mathbb N_0\text{ and }g,L\in\mathbb N_{>0},\\
\gcd A=1,\qquad \operatorname{supp}(g)\subseteq S,\qquad
g/\gcd(x,g)\le L\quad(x\in A)\\
\Longrightarrow\qquad g\le L^{|S|}.
\end{gathered}
$$

**Proof.** For each prime $p\mid g$, choose $x_p\in A$ with $p\nmid x_p$. The condition $\gcd A=1$ guarantees such an element for each $p$, and the choices can differ. The full power $p^{v_p(g)}$ divides $g/\gcd(x_p,g)$ and is at most $L$. Multiplying these bounds gives $g\le L^{|\operatorname{supp}(g)|}\le L^{|S|}$.

For example (not formalized), with $A=\{2,3,6\}$ and $g=6$, the quotient for $x=3$ shows the factor $2$ and the quotient for $x=2$ shows the factor $3$. The quotient for $x=6$ is $1$ and bounds neither factor on its own.

#### Proposition 15. Bounding each $x\in A$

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

**Proof.** Put $r=|S(A)|$. Two distinct scaled anchors have a sum divisible by $g$, so $\operatorname{supp}(g)\subseteq S(A)$. Proposition 13 bounds both $x/\gcd(x,g)$ and $g/\gcd(x,g)$ by $h^r$ for every $x\in A$. Proposition 14 with $L=h^r$ gives $g\le h^{r^2}$. Multiplying the first quotient by $\gcd(x,g)\le g$ gives $x\le h^{r(r+1)}$.

#### Proposition 16. Applying the bound to $C^\ast$

$$
\begin{gathered}
\text{For every finite }A\subseteq\mathbb N_0\text{ and }C\subseteq A\cap\mathbb N_{>0},\\
\gcd A=1,\qquad |C|\ge |S(A)|+2
\quad\Longrightarrow\quad
\forall x\in A,\quad x\le h(C)^{\,|S(A)|(|S(A)|+1)}.
\end{gathered}
$$

**Proof.** Put $g=\gcd C$ and $B=C^\ast$. Division by $g$ preserves positivity and cardinality, and scaling $B$ by $g$ recovers $C$. Apply Proposition 15 with $h=h(C)$.

## 5. Cardinality and the limit

### Proposition 17. Polynomial cardinality bound for primitive positive sets

$$
\text{For every finite }A\subseteq\mathbb N_{>0}\text{ with }\gcd A=1,\qquad
|A|\le64\bigl(|S(A)|+1\bigr)^5.
$$

**Proof.** Put $n=|A|$, $r=|S(A)|$ and $m=r+2$. If $n<2m$, then $n<2(r+2)\le4(r+1)\le64(r+1)^5$. Otherwise $n\ge4$, so the distinct positive elements have maximum $H\ge2$. Proposition 7 gives a center $a$ with total distance $R\le4r^2\log(2H)$. Use the weights $d(a,b)$ in Proposition 8 to find $J\subseteq A$ of size $m$ with $n\sum_{b\in J}d(a,b)\le2mR$. Set $C=J\cup\{a\}$. Since $d(a,a)=0$, including $a$ leaves the total distance unchanged. Proposition 10 gives $n\log h(C)\le4mR\le16mr^2\log(2H)$.

Apply Proposition 16 at $x=H$ using $|C|\ge r+2$ to get $\log H\le r(r+1)\log h(C)$. Substituting and using $\log(2H)\le2\log H$ gives
$$
n\log H\le16mr^3(r+1)\log(2H)\le32mr^3(r+1)\log H .
$$
Dividing by $\log H>0$ gives $n\le32(r+2)r^3(r+1)$. Using $r+2\le2(r+1)$ gives $n\le64(r+1)^5$.

### Proposition 18. Polynomial cardinality bound with zero allowed

$$
\text{For every finite }A\subseteq\mathbb N_0,\qquad |A|\le65\bigl(|S(A)|+1\bigr)^5 .
$$

**Proof.** Put $A_+=A\setminus\{0\}$ and $r=|S(A)|$. If $|A_+|<2$, then $|A|\le2$ and the estimate holds. Otherwise divide $A_+$ by its positive gcd. The division is injective, and the resulting set $A_+^\ast$ is positive with gcd one. Each normalized pair sum divides the corresponding original sum, so $S(A_+^\ast)\subseteq S(A_+)\subseteq S(A)$. Proposition 17 gives
$$
|A|\le |A_+^\ast|+1\le64(r+1)^5+1\le65(r+1)^5 .
$$

### Proposition 19. An eventual bound for each logarithmic coefficient

$$
\begin{gathered}
\text{For every }K\in\mathbb R\text{ there exists }N\in\mathbb N_0,\ N\ge2,\text{ such that}\\
K\log |A|<|S(A)|\quad\text{for every finite }A\subseteq\mathbb N_0\text{ with }|A|\ge N.
\end{gathered}
$$

**Proof.** For $K\le0$, take $N=3$. A set with at least three nonnegative elements contains two distinct positive elements, whose sum has a prime divisor. Thus $|S(A)|\ge1>K\log |A|$. For $K>0$, choose $N\ge2$ so that for every $n\ge N$, $\log n\ge1$ and $65(K+1)^5(\log n)^5<n$. This is possible because $(\log n)^5/n\to0$. If $r=|S(A)|\le K\log n$ for some $n\ge N$, then $1\le r+1\le(K+1)\log n$. Proposition 18 gives $n\le65(r+1)^5\le65(K+1)^5(\log n)^5<n$, a contradiction.

**Proof of Theorem 20.** For every $K$, apply Proposition 19 to a minimizing set at each $n\ge N$. This gives $f(n)/\log n>K$ for every $n\ge N$, since $\log n>0$.

## 6. Relation to the other routes

The four Lean resolution files each import Mathlib directly and prove the same limit theorem.

The fifth- and eighth-power proofs both assign signs to $p$-free parts and use weighted prime-power congruence counts. The fifth-power proof uses these counts to select a subset and compare heights. The eighth-power proof prunes signed families of nested or disjoint sets and counts sign vectors, giving $|A|\le1024(r+1)^8$ for positive sets. [Fifth-power Lean file][fifth] · [Eighth-power Lean file][eighth]

The quadratic proof also uses signed prime-power counts. A matching and conditional negative definiteness bound the total weight across signs by a diagonal bound and give $|A|\le3r^2+2$. The cubic proof uses a Cauchy determinant and covers $A$ by sets with large prime powers in reduced denominators, giving $|A|\le16+8r^3$. [Quadratic Lean file][quadratic] · [Cubic Lean file][cubic]

## 7. Remarks

### Counting sign vectors (not formalized)

Erdős and Surányi give the bound $|A|\le2^r$ for positive sets. The eighth-power Lean file proves it by counting sign vectors. If two distinct elements had the same signs at every sum prime, then $v_p(a+b)\le v_p(\gcd(a,b))+v_p(2)$ there. For equal valuations this follows from Proposition 2 after removing the common power, and for unequal valuations it follows from the minimum rule. Hence $a+b$ would divide $2\gcd(a,b)$, which is smaller than $a+b$. The sign vectors must all differ, and there are at most $2^r$. For example, $\{1,5,7,11\}$ attains the bound at $r=2$. Its sums are $6,8,12,12,16,18$ (not formalized). [Erdős and Surányi, Theorem 7, p. 191][es] · [Eighth-power Lean file, sign-vector count][eighth-signs]

### Two fixed shifts (not formalized)

Erdős recorded the two-set conjecture in his 1976 conference paper. Győry, Stewart and Tijdeman proved that the sums between two finite positive sets $U,V$ with $|U|\ge|V|\ge2$ have at least $c\log|U|$ distinct prime divisors in total for an absolute $c>0$. Their proof uses an $S$-unit bound of Evertse. Stewart and Tijdeman also gave an elementary proof of a weaker two-set bound. [Erdős, p. 36][erdos-manitoba] · [Győry, Stewart and Tijdeman, Theorem 1][gst-theorem] · [Evertse][evertse] · [Stewart and Tijdeman, part II][st-ii]

For two distinct $b_1,b_2\in A$, take the primitive triples $(X,Y,Z)=(x+b_1,x+b_2,1)$ with $x\in A\setminus\{b_1,b_2\}$. They satisfy $X-Y=(b_1-b_2)Z$, and Lemma 4 gives $|A|-2\le3\cdot7^{2r+3}$. Erdős, Stewart and Tijdeman give examples with two shifts and only $O((\log k)^2\log\log k)$ prime divisors across the sums for arbitrarily large $k=|U|$. This rules out a polynomial cardinality bound in the number of primes for the general two-shift problem. Proposition 6 uses the support of all distinct-pair sums at once. [Győry, Stewart and Tijdeman, Lemma 4 and §3][gst] · [Erdős, Stewart and Tijdeman, §1 and Theorem 1][est-two]

### The larger sieve and the determinant (not formalized)

For an odd prime $p\notin S(A)$, each nonzero opposite pair of residue classes has at most one occupied class. Thus $A$ occupies at most $(p+1)/2$ classes. The larger sieve uses these counts $\nu(p)$ and an interval of length $N_{\mathrm{int}}$ containing $A$. It needs $\sum_{p}(\log p)/\nu(p)>\log N_{\mathrm{int}}$. A fixed cutoff $U$ on the primes can fail even for $r=1$. For $j\ge2$ take $A=\{1,2^j-1\}$, whose only sum is $2^j$. Its diameter $2^j-2$ can exceed $\prod_{p\le U}p$. Since $\nu(p)\ge1$, every choice of primes up to $U$ then gives a negative denominator. The cutoff has to account for the height. [Gallagher, Theorem 1][gallagher] · [Shao, Theorem 1.1][shao]

For a nonempty finite positive set, Cauchy's double alternant gives
$$
\det\bigl((1/(a+b))_{a,b\in A}\bigr)\prod_{a\in A}2a
 =\prod_{\substack{a,b\in A\\a<b}}\left(\frac{b-a}{a+b}\right)^2.
$$
For $A=\{2^{j-1}-1,2^{j-1}+1\}$ with $j\ge2$, the negative logarithm on the right is $2(j-1)\log 2$. This grows without bound even though the only sum prime is $2$. Even at $r=1$, the normalized determinant has no positive uniform lower bound. The cubic Lean proof uses the determinant together with a covering based on large prime powers in reduced denominators. [Krattenthaler, eq. (2.7)][kratt] · [Cubic Lean file][cubic]

### Constants and the number of anchors (not formalized)

The selection lemma uses twice the mean and assumes $2m\le|I|$. The $m$ smallest weights have mean at most the overall mean, giving constant $1$ for $1\le m\le|I|$. The row bound in Proposition 10 also admits constant $1$. The first sum of log quotients bounds $\log(a/\gcd C)$. The second includes $\log(\max C/\gcd(a,\max C))\ge\log(\max C/a)$. Adding these bounds gives $\log h(C)\le\sum_{b\in C}d(a,b)$.

For the height bound of Propositions 15 and 16, $r+1$ anchors suffice. With no collision, apply Proposition 12 to all of them. At a collision $x=gb$, the separate quotients are $b$ and $1$, both at most $h^r$ when $r\ge1$. There are then still at least two distinct scaled anchors, so the proof of Proposition 15 recovers $g$ using the separate bounds. For $r=0$, an ambient primitive set with a positive anchor has just one positive element, necessarily $1$.

Proposition 13 itself fails with only $r+1$ anchors. For $A=B=\{1,2\}$, $g=1$, $h=2$ and $x=2$, there is one sum prime, and the quotient sum is $3>2=h^r$.

The cardinality bound can be sharpened algebraically with the original choice $m=r+2$. In Proposition 17, use $r(r+2)=(r+1)^2-1$ and $r^2\le(r+1)^2$ to bound $32(r+2)r^3(r+1)$ by $32(r+1)^5$. The small-set case also satisfies this bound, and allowing zero gives $33(r+1)^5$. These constants follow independently of the smaller anchor count and the two constant-$1$ estimates.

## 8. Formal verification

`Challenge.lean` contains the problem statement and a `sorry` placeholder. `Solution.lean` imports the primary eighth-power proof. The repository's Comparator target is the primary module's limit theorem, `Erdos126.erdos_126`. The fifth-power file is an alternate build target outside that comparison. [Challenge][challenge] · [Solution][solution] · [Lake targets][lake] · [Comparator configuration][comparator]

The checked file is `Erdos126/Resolutions/Erdos126_133usd_17h.lean` at commit `158bfe26a3c13309613fe997f6f622f4ef3a5c17`. Its SHA-256 is `a8f8cf576fef7cc8c75dac5a8a2394204888ab0bfd16199a6b7dc73a581488d3`. On 28 November 2026 the command below compiled the file with Lean 4.28.0 and Mathlib at `8f9d9cff6bd728b17a24e163c9402775d9e6a365`. It exited zero with no errors or warnings. The file contains no `sorry`, and both declarations printed exactly the axioms `propext`, `Classical.choice` and `Quot.sound`. [Fifth-power Lean file][fifth] · [Lean toolchain][toolchain] · [Mathlib pin][manifest]

Run from the repository root in Bash or zsh with the pinned dependencies built and Lean 4.28.0 on `PATH`.

```sh
printf -v LEAN_PATH '%s:' "$PWD"/.lake/packages/*/.lake/build/lib/lean
export LEAN_PATH="$LEAN_PATH$PWD/.lake/build/lib/lean"
{
  cat Erdos126/Resolutions/Erdos126_133usd_17h.lean
  printf '\n#print axioms Erdos126.erdos_126\n'
  printf '#print axioms Erdos126GlobalPolynomial.card_polynomial\n'
} | lean --stdin
```

Proposition 19 raises the cutoff in Lean's `uniform_superlog` to at least $2$. Lean sets $\log 0=0$. The limit argument uses $n\ge2$, where $\log n>0$. The prose proof evaluates the estimate on a minimizing set. Its prime count is the greatest nonnegative-integer lower bound used in Lean. Lean takes the natural-number ceiling of $K\log n$, which is at most every integer prime count above the cutoff. Greatestness then gives the weak eventual bound $f(n)/\log n\ge K$. [Fifth-power Lean file, lines 1469–1543][fifth-end] · [Mathlib logarithm lemmas][mathlib-log]

## Appendix A. Lean concordance

Line numbers are in the [fifth-power Lean file at commit `158bfe26`][fifth] unless another file is named.

| Statement | Lean declaration | Lines and uses |
|---|---|---|
| 1 | `Erdos126ValuationUnwinding.reflection_positive` | 143, used at 179 |
| 2 | `Erdos126ValuationUnwinding.opposite_residue_colors` | 279 |
| 3 | `Erdos126GeneralValuation.unit_unwound_lower` | 428 |
| 4 | `Erdos126GeneralValuation.general_unwound_lower` | 465, used at 687 |
| 5 | `Erdos126SignUnwinding.quad_upper_of_nonpos_offDiag` | 32 |
| 6 | `Erdos126GcdEnergy.gcd_distance_energy_bound` | 603, used at 1327. The pointwise distance comparison is `hlower` at 678. `sign_unwinding_bound` (declared at 96, called at 713) proves the upper bound on the signed forms. Line 715 combines the bounds. |
| 7 | `Erdos126GlobalPolynomial.exists_small_distance_row` | 1322, used at 1373 |
| 8 | `Erdos126GcdAnchors.exists_small_weight_subset` | 937, used at 1374 |
| 9 | `Erdos126GcdAnchors.log_base_quotient_le_sum_distance` | 868, used at 913 |
| 10 | `Erdos126GcdAnchors.log_primitiveHeight_le_sum_distance` | 902, used at 1388 |
| 11 | `Erdos126Anchors.exists_dvd_of_few_primes` | 1008, used at 1148 |
| 12 | `Erdos126AffineAnchors.affine_star_parameter_bound` | 1121, used at 1186 |
| 13 | `Erdos126AffineAnchors.scaled_anchor_quotient_bound` | 1167, used at 1255. Lean erases $\lfloor x/g\rfloor$ from $B$. The erasure size bound `card_le_erase_add_one` (1158) is used at 1183. |
| 14 | `Erdos126AffineAnchors.scale_le_of_primitive` | 1216, used at 1267 |
| 15 | `Erdos126AffineAnchors.primitive_height_from_scaled_anchors` | 1246, used at 1315 |
| 16 | `Erdos126GlobalPolynomial.height_from_primitive_subset` | 1299, used at 1394 |
| 17 | `Erdos126GlobalPolynomial.primitive_card_polynomial` | 1339, used at 1462 |
| 18 | `Erdos126GlobalPolynomial.card_polynomial` | 1442, used at 1493. Support monotonicity at 1435, erasure size bound used at 1446. |
| 19 | `Erdos126GlobalPolynomial.uniform_superlog` | 1469, used at 1528 |
| 20 | `Erdos126.erdos_126` | 1523, `Challenge.lean:55` (challenge statement), with the specification at `Challenge.lean:43` and 1512 |

### Supporting Lean declarations

| Fact | Lean declaration | Lines and uses |
|---|---|---|
| Primitive-part positivity | `Erdos126GlobalPolynomial.primitivePart_pos` | 1284, division to gcd one at 815 and [Mathlib, `Finset.gcd_div_id_eq_one`][mathlib-gcd] |
| Distance nonnegativity | `Erdos126GcdEnergy.gcdDistance_nonneg` | 573, self-distance at 571 |
| Truncation on distinct pairs | `Erdos126ValuationUnwinding.truncatedKernel_eq` | 227, finite-count identity at 222 |
| Product reindexing | `Erdos126Normalization.sumProduct_image` | 747, injective gcd division and cardinality at 769, 780. Product factorization at 783 |
| Valuations of sums and differences | `Erdos126GeneralValuation.factorization_dist_eq_min_of_ne` | 384, sum valuation at 355 and logarithmic factorization at 517,530 |
| Divisibility by $M(S,h)$ | `Erdos126Anchors.dvd_primeBox` | 1048, definition and bounds at 1035, 1038, 1042 |
| Grouping by label | `Erdos126ValuationUnwinding.weighted_indicator_fibers` | 119 |

## Appendix B. Notation

| Symbol | Meaning |
|---|---|
| $P(A), S(A)$ | Restricted pair product and its prime support. |
| $n,r,H$ | Ambient cardinality, number of sum primes and ambient height. |
| $d(a,b)$ | Gcd distance of two positive integers. |
| $C^\ast,h(C)$ | Primitive part of $C$ and its maximum. |
| $T_{p,k}$ | Difference-minus-sum divisibility counts through $p^k$. |
| $q_p,\varepsilon_p,\sigma_p$ | Sign modulus, sign of the residue, and sign after removing factors of $p$. |
| $k_p,\mathcal M_p,\mathcal T$ | Prime-power cutoff, weighted matrix at $p$, and sum of the matrices before applying signs. |
| $\mathcal Z,Q_{\mathcal Z},D,E$ | A real matrix, its quadratic form, a diagonal bound, and the total gcd distance. |
| $m$ | Number of elements chosen from the row before including its center. |
| $g,B,h$ | Common scale of the anchors, the normalized anchor set and its height bound. |
| $\eta_x,t,u$ | $\gcd(x,g)$, the reduced intercept $x/\eta_x$, and the reduced slope $g/\eta_x$. |
| $M(S,h)$ | Product of the largest powers of the primes of $S$ at most $h$. |

## References

- Paul Erdős and Paul Turán. [*On a problem in the elementary theory of numbers*][et]. *American Mathematical Monthly* 41, no. 10 (1934), 608–611. [JSTOR record][et-jstor]
- Georg Pólya. [*Zur arithmetischen Untersuchung der Polynome*][polya]. *Mathematische Zeitschrift* 1 (1918), 143–148.
- Paul Erdős and János Surányi. [*Topics in the Theory of Numbers*][es]. Springer, 2003. Chapter 6, Theorem 7, p. 191.
- Paul Erdős. [*Problems in number theory and combinatorics*][erdos-manitoba]. Proceedings of the Sixth Manitoba Conference on Numerical Mathematics (1976), *Congressus Numerantium* 18 (1977), 35–58.
- Tom Adamczewski and Thomas F. Bloom. [*FrontierMath Erdős*][ab]. arXiv:2609.25050 (2026).
- P. X. Gallagher. [*A larger sieve*][gallagher]. *Acta Arithmetica* 18 (1971), 77–81.
- Xuancheng Shao. [*Polynomial values modulo primes on average and sharpness of the larger sieve*][shao]. *Algebra & Number Theory* 9, no. 10 (2015), 2325–2346.
- Christian Krattenthaler. [*Advanced determinant calculus*][kratt]. *Séminaire Lotharingien de Combinatoire* 42 (1999), article B42q.
- K. Győry, C. L. Stewart and R. Tijdeman. [*On prime factors of sums of integers I*][gst]. *Compositio Mathematica* 59, no. 1 (1986), 81–88.
- C. L. Stewart and R. Tijdeman. [*On prime factors of sums of integers II*][st-ii]. In *Diophantine Analysis*, LMS Lecture Note Series 109, Cambridge University Press, 1986, 83–98.
- J.-H. Evertse. [*On equations in $S$-units and the Thue–Mahler equation*][evertse]. *Inventiones Mathematicae* 75 (1984), 561–584.
- P. Erdős, C. L. Stewart and R. Tijdeman. [*Some diophantine equations with many solutions*][est-two]. *Compositio Mathematica* 66, no. 1 (1988), 37–56.
- K. Győry, C. L. Stewart and R. Tijdeman. [*On prime factors of sums of integers III*](https://www.impan.pl/en/publishing-house/journals-and-series/acta-arithmetica/all/49/3/105614/on-prime-factors-of-sums-of-integers-iii). *Acta Arithmetica* 49 (1988), 307–312.
- A. Balog and A. Sárközy. [*On sums of sequences of integers II*](https://link.springer.com/article/10.1007/BF01974113). *Acta Mathematica Hungarica* 44 (1984), 169–179.
- A. Sárközy and C. L. Stewart. [*On divisors of sums of integers I*](https://link.springer.com/article/10.1007/BF01949059). *Acta Mathematica Hungarica* 48 (1986), 147–154.
- A. Sárközy and C. L. Stewart. [*On divisors of sums of integers II*](https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/log_0012_0.pdf). *Journal für die reine und angewandte Mathematik* 365 (1986), 171–191.
- C. L. Stewart. [*On prime factors of integers which are sums or shifted products*](https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/prime_factors_integers_0.pdf). In *Anatomy of Integers*, CRM Proceedings & Lecture Notes 46, AMS and CRM, 2008, 275–287.

[et]: https://www.renyi.hu/~p_erdos/1934-03.pdf
[et-jstor]: https://www.jstor.org/stable/2301909
[et-iii]: https://www.renyi.hu/~p_erdos/1934-03.pdf#page=4
[polya]: https://link.springer.com/article/10.1007/BF01203608
[es]: https://link.springer.com/chapter/10.1007/978-1-4613-0015-1_6
[erdos-manitoba]: https://renyi.hu/~p_erdos/1977-28.pdf#page=2
[ab]: https://arxiv.org/abs/2609.25050
[et-halves]: https://www.renyi.hu/~p_erdos/1934-03.pdf#page=3
[et-lemma]: https://www.renyi.hu/~p_erdos/1934-03.pdf#page=2
[bloom]: https://www.erdosproblems.com/126
[formal-conjectures]: https://github.com/google-deepmind/formal-conjectures/blob/488aade228ec37880b8fec178c173c07d279bb53/FormalConjectures/ErdosProblems/126.lean#L25-L39
[repo-yaml]: https://github.com/tadamcz/erdos126/blob/158bfe26/formalization.yaml
[toolchain]: https://github.com/tadamcz/erdos126/blob/158bfe26/lean-toolchain
[manifest]: https://github.com/tadamcz/erdos126/blob/158bfe26/lake-manifest.json#L4-L12
[fifth]: https://github.com/tadamcz/erdos126/blob/158bfe26/Erdos126/Resolutions/Erdos126_133usd_17h.lean
[fifth-end]: https://github.com/tadamcz/erdos126/blob/158bfe26/Erdos126/Resolutions/Erdos126_133usd_17h.lean#L1469-L1543
[eighth]: https://github.com/tadamcz/erdos126/blob/158bfe26/Erdos126/Resolutions/Erdos126_132usd_25h.lean
[eighth-signs]: https://github.com/tadamcz/erdos126/blob/158bfe26/Erdos126/Resolutions/Erdos126_132usd_25h.lean#L319-L324
[quadratic]: https://github.com/tadamcz/erdos126/blob/158bfe26/Erdos126/Resolutions/Erdos126_104usd_15h.lean
[cubic]: https://github.com/tadamcz/erdos126/blob/158bfe26/Erdos126/Resolutions/Erdos126_81usd_13h.lean
[challenge]: https://github.com/tadamcz/erdos126/blob/158bfe26/Challenge.lean#L43-L57
[solution]: https://github.com/tadamcz/erdos126/blob/158bfe26/Solution.lean#L1-L11
[lake]: https://github.com/tadamcz/erdos126/blob/158bfe26/lakefile.toml#L3-L27
[comparator]: https://github.com/tadamcz/erdos126/blob/158bfe26/comparator.json
[mathlib-log]: https://github.com/leanprover-community/mathlib4/blob/8f9d9cff6bd728b17a24e163c9402775d9e6a365/Mathlib/Analysis/SpecialFunctions/Log/Basic.lean#L102-L107
[mathlib-gcd]: https://github.com/leanprover-community/mathlib4/blob/8f9d9cff6bd728b17a24e163c9402775d9e6a365/Mathlib/Algebra/GCDMonoid/Finset.lean#L259-L260
[gallagher]: https://doi.org/10.4064/aa-18-1-77-81
[shao]: https://msp.org/ant/2015/9-10/ant-v9-n10-p05-s.pdf#page=2
[kratt]: https://arxiv.org/pdf/math/9902004#page=6
[gst]: https://www.numdam.org/item/CM_1986__59_1_81_0.pdf#page=5
[gst-theorem]: https://www.numdam.org/item/CM_1986__59_1_81_0.pdf#page=2
[st-ii]: https://doi.org/10.1017/CBO9780511721304.006
[evertse]: https://link.springer.com/article/10.1007/BF01388644
[est-two]: https://www.numdam.org/item/CM_1988__66_1_37_0.pdf#page=4
