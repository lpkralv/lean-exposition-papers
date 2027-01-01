# Erdős problem #126: the primes dividing the pairwise sums of $n$ integers

> **Exposition only.** The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

An automatically generated exposition of the Lean proof with exponent $1/8$

Version 2, 27 November 2026.

> An automated process generated this exposition from Lean, and AI models reviewed it. No human wrote, edited or checked it. Louis P. Slothouber started the exposition project and decided to release the text in the GitHub results folder as an example of the method.

## Abstract

For a finite set $A$ of non-negative integers let $s(A)$ count the primes dividing $a+b$ for at least one pair of distinct $a,b\in A$, and let $f(n)$ be the least value of $s(A)$ over sets of $n$ elements. Erdős and Turán proved in 1934 that $f(n)\gg\log n$. Erdős later asked whether $f(n)/\log n\to\infty$, the question indexed as #126 in Thomas F. Bloom's Erdős Problems database. GPT-6 Astra proved the limit in Lean in 2026. The primary proof bounds the size $N$ of a positive set with $s(A)=s$ by $1024(s+1)^8$, giving $f(n)\gg n^{1/8}$ †. The same count gives $N\le324(s+1)^6$ † as a deduction from estimates in the file. A shorter proof in the same repository gives $N\le3s^2+2$.

The proof gives each integer one sign per prime and weights each pair by the depth of its shared congruences. If those weights were constant at each prime, the signs would give vectors in $\mathbb R^s$ with negative inner products. For large sets, the proof deletes polynomially many points and forbids polynomially many partners per point. On any set of survivors avoiding all forbidden pairs the weights are nearly constant. If that set has more than $2s$ points, the total baseline is positive and the vector bound gives at most $4s$ points. Counting the neighbours of a maximal set avoiding forbidden pairs bounds $N$.

## 1. Scope and credits

GPT-6 Astra, an OpenAI model, found the Lean proof presented here in the FrontierMath Erdős benchmark of Tom Adamczewski and Thomas F. Bloom (AB26), announced by Epoch AI on 1 September 2026 (Epoch26). The repository (Repo) credits a pre-release version of the model. Its primary file, `Erdos126_132usd_25h.lean`, gives the exponent $1/8$ and is the one followed here. Appendix C records the checks, and Appendix B maps the statements and proof steps to Lean. A dagger † flags selected mathematical material beyond the primary Lean declarations or arguments. It can mark a deduction, an example, or a proof that uses a different argument. Unmarked prose includes proof explanations, historical context and citations. Appendix B.4 lists the main additions.

Louis P. Slothouber set a condition for the exposition method. The existing human accounts of the proof and Bloom's Erdős Problems page for #126 were deliberately left unread. For bibliographic context, erdosproblems.ai is a third-party wiki run independently by Plasma AI (WikiAbout). Its dated claim entry (WikiClaim) and source digest (WikiDigest) record a preliminary GPT-generated account, *A Two-Copy Proof of Erdős Problem 126* (TwoCopy26). The benchmark paper gives the square-root bound in Appendix B.3, Theorem 3. Sections 2–12 follow the Lean sources. The matching sketch in Section 14.1 follows the sibling Lean file.

Please report errors by email or through the GitHub results repository under `erdos-126`. [Email Louis P. Slothouber](mailto:lpslot@me.com) · [GitHub results](../../README.md)

## 2. Introduction

### 2.1 The problem

Write $\mathbb N=\{0,1,2,\dots\}$. For a finite set $A\subset\mathbb N$ put
$$\Pi(A)=\prod_{a\ne b\in A}(a+b),$$
the product over ordered pairs of distinct elements, and let $\omega(m)$ be the number of distinct primes dividing $m$. Then $\omega(\Pi(A))$ is the number of primes that divide at least one sum of two distinct elements of $A$, written $s(A)$ in the abstract. The sums $2a$ are left out. Define
$$f(n)=\min\{\omega(\Pi(A)):A\subset\mathbb N,\ |A|=n\}.$$
Problem #126 asks whether $f(n)/\log n\to\infty$.

Erdős and Turán began the finite problem in 1934 (ET34). They recall that G. Grünwald and D. Lázár had asked whether an infinite set can have all its sums $a_i+a_j$ $(i\ne j)$ composed of finitely many fixed primes, and had answered no with Pólya's theorem on gaps. That argument gives no bound for finite sets. Theorem I of ET34 does. Among $3\cdot2^{s-1}$ positive integers the pairwise sums cannot all be composed of $s$ given primes. Hence $f(n)\gg\log n$. Erdős and Surányi (ES03, Chapter 6, Theorem 7) lowered the threshold to $2^s+1$, as Füredi and Gyarmati report (FG26, §1). FG26 prove analogues for Eulerian integers, again of logarithmic order.

Erdős and Turán expected far more. They wrote that the largest number $n(k)$ of integers whose pairwise sums involve $k$ given primes "is probably $n(k)=O(k^{1+\varepsilon})$ for any $\varepsilon>0$ but actually we cannot prove this relation" (ET34, p. 609). That conjecture implies $f(n)/\log n\to\infty$. Erdős came back to the question in E76 (p. 36), for the product over $i\le j$, which includes the sums $2a_i$. He stated the bound $\log n/\log2$ for its number of prime factors, wrote that they "never could improve it", and added that $\log n/\log 2$ "can probably be replaced by $n^{1-\varepsilon}$ and perhaps even by $n/\log n$".

The consecutive integers $A=\{1,\dots,n\}$, already considered in ET34 (§4), give $f(n)\le\pi(2n-1)\sim2n/\log n$ †, where $\pi$ counts primes.

The version with two sets of positive integers counts the primes dividing the sums $a+a'$ with $a\in A$ and $a'\in A'$. It goes back to Theorem III of ET34. Győry, Stewart and Tijdeman (GST86) proved that this number exceeds $c\log|A|$ for $|A|\ge|A'|\ge2$, with a positive constant $c$. Erdős, Stewart and Tijdeman (EST88) gave examples with $|A'|=2$ and $|A|=k$ in which it is $O((\log k)^2\log\log k)$.

### 2.2 The results

> **Theorem.** Let $f:\mathbb N\to\mathbb N$ be such that, for every $n$, $f(n)$ is the greatest integer $m$ with the property that every $n$-element set $A\subset\mathbb N$ satisfies $\omega(\Pi(A))\ge m$. Then
> $$\frac{f(n)}{\log n}\longrightarrow\infty\qquad(n\to\infty).$$

The theorem reproduces the Lean statement. Its hypothesis characterizes the minimum defined above (fact R2 of Appendix A). The polynomial bounds below imply the limit.

- A finite set $A$ of positive integers with $\omega(\Pi(A))=s$ has $|A|\le1024(s+1)^8$ (Proposition 9). An extremal set may contain $0$. Removing it costs at most one element, so $n\le1024(f(n)+1)^8+1$, which gives $f(n)\gg n^{1/8}$ †.
- The count that proves this gives $|A|\le324(s+1)^6$ †, hence $f(n)\ge((n-1)/324)^{1/6}-1$ for $n\ge1$ †. The Lean file contains the two estimates that add up to the sixth power, and then rounds up to the eighth. The exponent $8$ and the constant $1024$ belong to that rounding. The limit needs only some polynomial bound.
- Behind both is a statement with no arithmetic in it (Proposition 8). It bounds the number of points that can carry $s$ nested, two-coloured families of sets whose kernels have two sign properties. Sections 3 to 5 define these terms and show that the primes dividing the pair sums supply such families.

The file `Erdos126_104usd_15h.lean` in the same repository proves $|A|\le3s^2+2$, so $f(n)\gg n^{1/2}$ †. It uses the same two kernel properties but counts by matching. Section 14.1 gives the argument and locates the other two bounds. For small $s$ the classical bound is stronger †. The bounds $1024(s+1)^8$, $324(s+1)^6$ and $3s^2+2$ first fall strictly below $2^s$ at $s=57,41,8$, respectively.

The primary proof gives an energy estimate, a pruning lemma and a diameter bound for nested families of sets (Propositions 3–5). Together they show where the pair-dependent weights can be replaced by one weight per prime.

### 2.3 The argument in one page

Let $A$ be a set of $N$ positive integers and $S$ the set of the $s$ primes dividing its pair sums.

For $p\in S$ write $a=p^vu$ with $p\nmid u$. Give $a$ a sign $\sigma_p(a)=\pm1$ according to which half of the non-zero residues modulo $p$ contains $u$. At $2$ use the signs $+$ for $1$ modulo $4$ and $-$ for $3$ modulo $4$. The base valuation of a sum is $\min(v_pa,v_pb)$, plus one when $p=2$ and the valuations agree. Equal colours give exactly this valuation. If distinct $a,b$ had the same colour at every prime in $S$, each prime exponent in $a+b$ would be at most its exponent in both $2a$ and $2b$. This includes the extra factor at $2$. Thus $a+b$ would divide $2\min(a,b)$, which is positive and smaller than $a+b$. The colour vectors are therefore distinct, giving the Erdős–Surányi bound $N\le2^s$.

To weight each pair, put two elements in the same class at depth $\ell\ge1$ when their valuations agree and their signed units $\sigma_p(a)u$ agree modulo $p^\ell$ for odd $p$, or modulo $2^{\ell+1}$ for $p=2$. Multiplying each unit by its sign puts opposite residues in the same class while preserving their colour labels. Keep classes containing both colours and give them weight $\log p$ per depth. Let $U_p(a,b)$ be the total weight of the kept classes containing both elements. For opposite colours, $U_p(a,b)$ is exactly $\log p$ times the excess of $v_p(a+b)$ over the base. For equal colours and distinct elements it is at most $\log p$ times the excess of $v_p(|a-b|)$ over the base.

Put $U=\sum_pU_p$, $V(a,b)=\sum_p\sigma_p(a)\sigma_p(b)U_p(a,b)$, and let $O(a,b)$ sum the contributions from primes at which the colours differ. Then $U=V+2O$, and Proposition 2 gives two properties.

- $V$ is a Gram matrix with $V(a,b)\le\log|a-b|-\log(a+b)<0$ for $a\ne b$.
- $O(a,b)=\log(a+b)-\log\gcd(a,b)-[v_2a=v_2b]\log2$. The subtractions remove the common prime powers and the forced factor at $2$. The kernel $O$ is conditionally negative definite, meaning $q^\top Oq\le0$ when $\sum_iq_i=0$. Its entries can be read as squared distances.

If each $U_p$ were a constant $\beta_p$, then $V$ would be the Gram matrix of the vectors $(\sqrt{\beta_p}\,\sigma_p(a))_p$ in $\mathbb R^s$. There are at most $s+1$ pairwise obtuse vectors in this dimension †. For the actual kernels, the following argument recovers this geometry on sets of allowed pairs.

1. Let $L=\max_{i,j\in A}O(i,j)$ on the original set. For $N\ge2$, strict negativity of $V$ off the diagonal gives $L>0$. Proposition 3 bounds the energy of each $U_p$ by $M=2sL$, meaning $q^\top U_pq\le M\|q\|^2$ on vectors of sum zero.
2. Take $t=64(s+1)^4$. If $N\le2t$ the count is already polynomial. Otherwise prune each family using Proposition 4. Large nodes give a common baseline $\beta_p$ after at most $t$ deletions. Small nodes forbid at most $t$ partners per point. For each allowed pair, the remaining nodes form a chain. A vector with mass $+1$ on the smallest node and $-1$ outside the largest measures the whole chain and bounds its weight by $2M/t$.
3. Combine the deletions and forbidden pairs over all primes. Let $T$ be a set of survivors with no forbidden pair. Every distinct pair in $T$ satisfies both $O(i,j)\le B+\eta$ and $G(i,j)\le\eta$, where $B=\sum_p\beta_p$, $\eta=4s^2L/t$, and $G$ is the Gram matrix of the weighted sign vectors. The second inequality uses $G(i,j)\le V(i,j)+\eta$.
4. If $|T|\le2s$, the desired bound $|T|\le4s$ holds. Otherwise, for each original endpoint and each prime, at most one member of $T$ has opposition above $B+\eta$ at that prime. For two endpoints there is a common intermediate point in $T$ after at most $2s$ exclusions. This gives $L\le4s(B+\eta)$ by Proposition 5, even if the pair attaining $L$ was deleted. Since $\eta\le L/(16s^2)$, this gives $B>0$ and $2s\eta\le B$. The off-diagonal entries of $G$ are now at most $B/(2s)$, so Proposition 6 bounds $|T|$ by $4s$.
5. The combined deletions cost at most $st$ points and each survivor has at most $st$ forbidden partners. A maximal set with no forbidden pair and its neighbours cover the survivors. In the branch $N>2t$ this gives $N\le st+4s(st+1)$ (Proposition 8).

## 3. Nested families and their kernels

Let $I$ be a finite set, whose elements we call points. A *laminar family* on $I$ is a collection $\mathcal E$ of subsets of $I$, the *nodes*, each with a weight $w_E\ge0$, such that any two nodes are nested or disjoint. Its *kernel* is
$$U(i,j)=\sum_{E\in\mathcal E}w_E\,1_E(i)\,1_E(j),$$
the total weight of the nodes that contain both $i$ and $j$. The nodes through a given point form a chain (fact R4).

The family is *two-coloured* by a map $\sigma:I\to\{\pm1\}$ if every node containing a point $i$ also contains a point of colour $-\sigma(i)$. A two-coloured family has three further kernels.

- The *signed kernel* is $V(i,j)=\sigma(i)\sigma(j)U(i,j)$.
- The *opposition* $O(i,j)$ equals $U(i,j)$ if $\sigma(i)\ne\sigma(j)$ and $0$ otherwise.
- The *agreement* is $R(i,j)=U(i,j)-O(i,j)$.

So $U=R+O$ and $V=R-O$. The opposition vanishes on the diagonal, and $V(i,i)=U(i,i)$ (fact R6). Both $U$ and $V$ are positive semidefinite, since $q^\top Uq=\sum_Ew_E\bigl(\sum_{i\in E}q_i\bigr)^2$ and the form of $V$ at $q$ is the form of $U$ at $(\sigma(i)q_i)_i$ (fact R5).

From Section 5 on there is one two-coloured family $(\mathcal E_p,w_p,\sigma_p)$ for each $p$ in a finite set $S$, with $s=|S|$. Its kernels are $U_p,V_p,O_p,R_p$, and $U,V,O,R$ without a subscript denote the sums over $p\in S$. In the arithmetic model $S$ is a set of primes and the points index integers.

Two notions concern quadratic forms on vectors $q\in\mathbb R^I$ with $\sum_iq_i=0$. A symmetric kernel $K$ on $I$ is *conditionally negative definite* if $q^\top Kq\le0$ for every such $q$, allowing equality as in Lean's conditionally negative semidefinite convention. It has *energy at most $M$* if $q^\top Kq\le M\|q\|^2$ for every such $q$. Here $\|q\|$ is the Euclidean norm and the bound controls the Rayleigh quotient on the zero-sum subspace.

The two-colour condition gives a witness for the diagonal. If $E$ is the smallest node through $i$, choose a point $j$ of the other colour in $E$. Every node through $i$ contains $E$, so $U(i,i)=O(i,j)$. If $i$ lies in no node, both entries are zero for $j=i$. Proposition 3 uses these witnesses to bound the diagonal.

## 4. One prime: Proposition 1

### 4.1 Colours, base and excess

Let $p$ be a prime and $v_p$ the $p$-adic valuation. For a positive integer $a$ let $u_p(a)=a\,p^{-v_p(a)}$ be its $p$-free part. Put $\varepsilon_p=1$ if $p=2$ and $\varepsilon_p=0$ if $p$ is odd.

For odd $p$, set $\sigma_p(a)=+1$ if the residue of $u_p(a)$ modulo $p$ lies in $\{1,\dots,(p-1)/2\}$, and $\sigma_p(a)=-1$ otherwise. For $p=2$, set $\sigma_2(a)=+1$ if $u_2(a)\equiv1\pmod4$ and $\sigma_2(a)=-1$ if $u_2(a)\equiv3\pmod4$. We call $\sigma_p(a)\,u_p(a)$ the *oriented* $p$-free part of $a$.

Two odd units $u,u'$ of the same colour satisfy $u+u'\equiv2\pmod4$, as in $1+5=6$. When $v_2a=v_2b$, their units always contribute at least one factor of $2$ to the sum, whatever the colours. This factor goes into the base, and the classes at $2$ start at modulus $4$. For odd $p$, the sum of two units of the same colour is prime to $p$ (fact R12). Erdős and Turán handle $2$ after reducing to three odd units. At least two of the three have the same residue modulo $4$, so their sum is $2$ modulo $4$. This accounts for the factor $3$ in the threshold $3\cdot2^{s-1}$ in ET34.

For positive integers $a,b$ the *base* is
$$\gamma_p(a,b)=\min(v_pa,v_pb)+\varepsilon_p\,[v_pa=v_pb],$$
where $[\cdot]$ is $1$ if the condition holds and $0$ otherwise. It is the part of $v_p(a+b)$ that is present for every assignment of colours. The *excesses* are
$$\lambda_p(a,b)=v_p(a+b)-\gamma_p(a,b)\qquad\text{and, for }a\ne b,\qquad\mu_p(a,b)=v_p(|a-b|)-\gamma_p(a,b).$$
Both are non-negative (fact R10).

### 4.2 Statement

> **Proposition 1.** Let $I$ be a finite set, $a_i$ $(i\in I)$ positive integers, and $p$ a prime. There is a two-coloured laminar family $(\mathcal E_p,w_p,\sigma_p)$ on $I$, with $\sigma_p(i)=\sigma_p(a_i)$, such that:
> 1. for all $i,j\in I$: $\;O_p(i,j)=\lambda_p(a_i,a_j)\log p$;
> 2. for all $i,j\in I$ with $a_i\ne a_j$: $\;R_p(i,j)\le\mu_p(a_i,a_j)\log p$.

The identity lets Proposition 2 transfer conditional negative definiteness to $O$. The agreement bound suffices to show $V<0$ off the diagonal.

### 4.3 Construction

At a fixed valuation and depth, orientation merges a residue class $\xi$ with its opposite $-\xi$. For example, at $p=5$ the units $1$ and $4$ have opposite colours and the same oriented residue modulo $5$. The two-point class contributes $\log 5$ times an all-ones block to the unsigned kernel, a positive semidefinite rank-one matrix. The colour labels still identify the original opposite-residue pair. Keeping only classes with both colours gives the diagonal witnesses from Section 3.

For an integer *depth* $\ell\ge1$ define the *label*
$$\tau_{p,\ell}(a)=\bigl(v_p(a),\;\sigma_p(a)\,u_p(a)\bmod p^{\ell+\varepsilon_p}\bigr).$$
Equal labels at depth $\ell'$ imply equal labels at every depth $\ell\le\ell'$. The *class* of $i$ at depth $\ell$ is $Q_{p,\ell}(i)=\{j\in I:\tau_{p,\ell}(a_j)=\tau_{p,\ell}(a_i)\}$. A class at a greater depth is therefore contained in, or disjoint from, any class at a smaller depth.

Let $H_p=\max_{i\ne j}v_p(a_i+a_j)$, taken as $0$ if $|I|<2$. The nodes of $\mathcal E_p$ are the classes at depths $1\le\ell\le H_p$ that contain both colours. The weight of a node $E$ is $\log p$ times the number of depths $\ell\le H_p$ at which $E$ occurs as a class. The family is laminar because the classes refine one another, and it is two-coloured because only classes with both colours were kept.

$U_p(i,j)$ is $\log p$ times the number of depths $\ell\le H_p$ at which $i$ and $j$ share a class containing both colours (fact R13). The cutoff covers every excess $\lambda_p(a_i,a_j)$. Example 13.3 shows why a fixed cutoff cannot do this.

### 4.4 A worked example †

Take $A=\{1,3,5\}$. The pair sums are $4$, $6$ and $8$, so $S=\{2,3\}$.

At $p=2$ the three integers are odd, their colours are $+,-,+$, and their oriented parts are $1,-3,5$. The cutoff is $H_2=v_2(8)=3$. At depth $1$ the modulus is $4$ and all three oriented parts are $\equiv1$, which gives the single class $\{1,3,5\}$ with both colours. At depth $2$ the modulus is $8$ and the residues are $1,5,5$, so the classes are $\{1\}$ and $\{3,5\}$, of which only the second has both colours. At depth $3$ the residues modulo $16$ are $1,13,5$ and every class is a single point. So $\mathcal E_2$ has the two nodes $\{1,3,5\}$ and $\{3,5\}$, each of weight $\log2$, and in the order $1,3,5$
$$U_2=\log2\begin{pmatrix}1&1&1\\1&2&2\\1&2&2\end{pmatrix}.$$
The pairs of opposite colour are $(1,3)$ and $(3,5)$, with $O_2(1,3)=\log2$ and $O_2(3,5)=2\log2$. Part 1 predicts these values, since $\lambda_2(1,3)=v_2(4)-1=1$ and $\lambda_2(3,5)=v_2(8)-1=2$. The pair $(1,5)$ has equal colours, so $O_2(1,5)=0=\lambda_2(1,5)$ and $R_2(1,5)=\log2=\mu_2(1,5)\log2$.

At $p=3$ the valuations are $0,1,0$, the $3$-free parts are $1,1,5$, the colours are $+,+,-$, and $H_3=v_3(6)=1$. At depth $1$ the labels are $(0,1)$, $(1,1)$ and $(0,1)$, because $-5\equiv1\pmod3$. The only class with both colours is $\{1,5\}$, a node of weight $\log3$, and the point $3$ lies in no node. So $O_3(1,5)=\log3$, in agreement with $\lambda_3(1,5)=v_3(6)=1$.

The colour vectors $(\sigma_2,\sigma_3)$ of $1,3,5$ are $(+,+)$, $(-,+)$ and $(+,-)$. The diagonal witnesses are $U_2(1,1)=O_2(1,3)$, $U_2(3,3)=U_2(5,5)=O_2(3,5)$ and $U_3(1,1)=U_3(5,5)=O_3(1,5)$, with $U_3(3,3)=0$.

A second example shows repeated classes and the loss in part 2. Take $p=3$ and the integers $1,8,28$, with pair sums $9$, $29$ and $36$, so that $H_3=2$. The colours are $+,-,+$ and the oriented parts are $1,-8,28$. These agree modulo $3$ and modulo $9$, so $\{1,8,28\}$ is a class at depths $1$ and $2$ and becomes one node of weight $2\log3$. Then $O_3(1,8)=2\log3$ records $1+8=9$ exactly. But $R_3(1,28)=2\log3$, although $28-1=27$ has $\mu_3(1,28)=3$. Modulo $27$ the points $1$ and $28$ still share a class, and that class has one colour only.

### 4.5 Proof of Proposition 1

Write $a=a_i$ and $b=a_j$.

*Part 1.* Suppose first that $\sigma_p(a)=\sigma_p(b)$. Then $O_p(i,j)=0$ by definition, and $\lambda_p(a,b)=0$ by fact R12. That fact has two cases. If $v_pa\ne v_pb$, then $v_p(a+b)$ is the smaller of the two valuations whatever the colours are (fact R9). If the valuations are equal, the sum of the two $p$-free parts gains nothing beyond $\varepsilon_p$, and this is where the equality of colours is used. The case $i=j$ is included.

Now suppose the colours differ. The labels of $a$ and $b$ agree at depth $\ell$ if and only if
$$v_pa=v_pb\qquad\text{and}\qquad u_p(a)\equiv-u_p(b)\pmod{p^{\ell+\varepsilon_p}},$$
the second condition being $\sigma_p(a)u_p(a)\equiv\sigma_p(b)u_p(b)$ for opposite colours. When the valuations are equal, $v_p(a+b)=v_pa+v_p(u_p(a)+u_p(b))$ by fact R11, so $\lambda_p(a,b)=v_p(u_p(a)+u_p(b))-\varepsilon_p$ and the two conditions together read $\ell\le\lambda_p(a,b)$. When the valuations are unequal, the labels differ at every depth and $\lambda_p(a,b)=0$ by fact R9. In both cases the labels agree at depth $\ell$ exactly when $\ell\le\lambda_p(a,b)$. A class containing both $i$ and $j$ contains both colours, so $O_p(i,j)=U_p(i,j)$ is $\log p$ times the number of $\ell\le H_p$ with $\ell\le\lambda_p(a,b)$. As the colours differ we have $i\ne j$, hence $\lambda_p(a,b)\le v_p(a+b)\le H_p$, and the count is $\lambda_p(a,b)$.

*Part 2.* Let $a\ne b$. If the colours differ, $R_p(i,j)=0$ and $\mu_p(a,b)\ge0$. If the colours agree and $v_pa\ne v_pb$, the labels differ at every depth, so again $R_p(i,j)=0\le\mu_p(a,b)\log p$. If the colours agree and $v_pa=v_pb$, the orientation cancels, and sharing a label at depth $\ell$ means $u_p(a)\equiv u_p(b)\pmod{p^{\ell+\varepsilon_p}}$. By fact R11 this gives $\ell\le v_p(u_p(a)-u_p(b))-\varepsilon_p=\mu_p(a,b)$. So $R_p(i,j)$ is at most $\log p$ times the number of such depths, hence at most $\mu_p(a,b)\log p$. $\qquad\square$

Part 2 is an inequality for one reason. A class shared by two points of the same colour counts only if it also contains a point of the other colour. Stopping at $H_p$ loses nothing further †. A class at a depth $\ell>H_p$ with both colours would contain a pair of opposite colours whose labels agree at depth $\ell$, so $\lambda_p\ge\ell>H_p$ for that pair, which the definition of $H_p$ excludes. Every class beyond $H_p$ therefore has one colour, and any cutoff that is at least every $\lambda_p(a_i,a_j)$ produces the same kernel †.

The split of the non-zero residues modulo an odd $p$ into a lower and an upper half is a convenience †. The proof uses only that two residues of the same colour never add up to $0$ modulo $p$, so any choice of one residue from each pair $\{\xi,-\xi\}$ would do.

## 5. All primes: Proposition 2

### 5.1 Statement

For positive integers $a,b$ define
$$\kappa(a,b)=\log(a+b)-\log\gcd(a,b)-[v_2a=v_2b]\,\log2 .$$

> **Proposition 2.** Let $a_i$ $(i\in I)$ be distinct positive integers and $S$ a finite set of primes containing every prime divisor of every $a_i+a_j$ with $i\ne j$. Take the families of Proposition 1 for $p\in S$. Then:
> 1. for all $i\ne j$: $\;V(i,j)\le\log|a_i-a_j|-\log(a_i+a_j)<0$;
> 2. for all $i,j$: $\;O(i,j)=\kappa(a_i,a_j)$;
> 3. $O$ is conditionally negative definite.

### 5.2 Proof of part 1

Since the $a_i$ are distinct, Proposition 1 gives for each $p$
$$V_p(i,j)=R_p(i,j)-O_p(i,j)\le\bigl(\mu_p(a_i,a_j)-\lambda_p(a_i,a_j)\bigr)\log p=\bigl(v_p|a_i-a_j|-v_p(a_i+a_j)\bigr)\log p .$$
The base cancels in the subtraction. Sum over $p\in S$. Every prime of $a_i+a_j$ lies in $S$, so the terms $v_p(a_i+a_j)\log p$ add up to $\log(a_i+a_j)$. The primes of $|a_i-a_j|$ need not all lie in $S$, but every term $v_p|a_i-a_j|\log p$ is non-negative, so the sum over $p\in S$ is at most $\log|a_i-a_j|$ (fact R15). This is the first inequality. The second is $0<|a_i-a_j|<a_i+a_j$, which holds because the $a_i$ are distinct and positive. If one of the two integers were $0$, the two sides would be equal. $\qquad\square$

### 5.3 Proof of part 2

For $i=j$ both sides are $0$. The opposition of any two-coloured family vanishes on the diagonal, and $\kappa(a,a)=\log2a-\log a-\log2=0$. The diagonal needs this separate treatment because $S$ need not contain the primes of $2a_i$.

Let $i\ne j$ and write $a=a_i$, $b=a_j$. By Proposition 1,
$$O(i,j)=\sum_{p\in S}\lambda_p(a,b)\log p=\sum_{p\in S}v_p(a+b)\log p-\sum_{p\in S}\gamma_p(a,b)\log p .$$
The first sum is $\log(a+b)$. For the second, $\gamma_p(a,b)=v_p(\gcd(a,b))+[p=2]\,[v_2a=v_2b]$. Every prime of $\gcd(a,b)$ divides $a+b$ and so lies in $S$. The prime $2$ lies in $S$ whenever its extra term is non-zero, because $v_2a=v_2b$ forces $a+b$ to be even. Hence the second sum is $\log\gcd(a,b)+[v_2a=v_2b]\log2$. $\qquad\square$

The computation splits $v_p(a+b)$ into three layers,
$$v_p(a+b)=\min(v_pa,v_pb)+\varepsilon_p\,[v_pa=v_pb]+\lambda_p(a,b).$$
The first term is $v_p(\gcd(a,b))$. Weighted by $\log p$ and summed over $S$, it gives $\log\gcd(a,b)$. The second term supplies the forced factor at $2$, and the third gives the opposition. The sets $\{i:p^\ell\mid a_i\}$ account for the first term †. For $p=3$ the integers $1$ and $8$ lie in none of these sets, yet $v_3(1+8)=2$. The full kernel $\log(a+b)$ is also conditionally negative definite, and its positive diagonal entries $\log2a_i$ prevent it from being a total opposition (Example 13.4). The first two terms give positive semidefinite kernels, as the proof of part 3 shows.

### 5.4 Proof of part 3

By part 2 it suffices to treat $\kappa(a_i,a_j)$. Let $\sum_iq_i=0$.

To separate the terms that will vanish on zero-sum vectors from a term that expands into negative squares, put $\rho_i=(a_i-1)/(a_i+1)$. Then $|\rho_i|<1$ for every positive $a_i$, and
$$a_i+a_j=\tfrac12(a_i+1)(a_j+1)(1-\rho_i\rho_j).$$
Expanding $\log(1-\rho_i\rho_j)$ (fact R17) gives
$$\log(a_i+a_j)=\log(a_i+1)+\log(a_j+1)-\log2-\sum_{\nu\ge1}\frac{\rho_i^\nu\rho_j^\nu}{\nu}.$$
The set is finite, so $\max_i|\rho_i|<1$ and the series converges absolutely for all pairs at once. The terms $\log(a_i+1)+\log(a_j+1)-\log2$ contribute nothing against a vector of sum zero. Therefore
$$\sum_{i,j}q_iq_j\log(a_i+a_j)=-\sum_{\nu\ge1}\frac1\nu\Bigl(\sum_iq_i\rho_i^\nu\Bigr)^2\le0 .$$
Against vectors whose sum is not zero the separated terms need not vanish, so the argument gives conditional negativity only. Indeed a single point $a\ge1$ already has $\log2a>0$ †. Positivity of the integers is essential, since at $a=0$ one has $\rho=-1$ and the diagonal entry is $\log0$.

Next expand $\log\gcd(a,b)$ with the von Mangoldt function $\Lambda$ (fact R16): $\log\gcd(a,b)=\sum_d\Lambda(d)[d\mid a][d\mid b]$, the sum running over the positive integers $d$. Its quadratic form is $\sum_d\Lambda(d)\bigl(\sum_{i:\,d\mid a_i}q_i\bigr)^2\ge0$.

Finally group the points by the value of $v_2$. The form of $[v_2a_i=v_2a_j]\log2$ is $\log2$ times the sum, over these groups, of the squares of the group sums of $q$, hence non-negative.

Subtracting two non-negative forms from a non-positive one gives $q^\top Oq\le0$. $\qquad\square$

The integral representation of the logarithm gives the same conclusion †, since $e^{-z(a+b)}$ factors as $e^{-za}e^{-zb}$.

### 5.5 The two kernel properties

Propositions 3 to 8 use two properties from Proposition 2. The signed kernel $V$ is negative off the diagonal, and the opposition $O$ is conditionally negative definite.

The size of the integers never enters †. Replacing every $a_i$ by $\chi a_i$, for a positive integer $\chi$, leaves $|a-b|/(a+b)$ and $\kappa(a,b)$ unchanged. The kernel $\log(a+b)$ changes by the constant $\log\chi$, which contributes nothing to quadratic forms on vectors of sum zero.

Schoenberg's theorem identifies symmetric conditionally negative definite matrices with zero diagonal as matrices of squared Euclidean distances (Sch38 and BJ15, p. 207). Thus the largest value of $O$ is a squared diameter. Section 8 proves directly the inequality used here, $O(i,j)\le2O(i,h)+2O(j,h)$.

In the example $A=\{1,3,5\}$ of Section 4.4 the totals are $O(1,3)=\log2$, $O(1,5)=\log3$ and $O(3,5)=2\log2$, which are the values $\kappa(1,3)=\log4-\log2$, $\kappa(1,5)=\log6-\log2$ and $\kappa(3,5)=\log8-\log2$. The signed totals are $V(1,3)=-\log2$, $V(1,5)=\log2-\log3$ and $V(3,5)=-2\log2$, and each equals $\log|a-b|-\log(a+b)$ †.

**Observation (the Erdős–Surányi bound).** Distinct points in Proposition 2 have distinct colour vectors $\vec\sigma(i)=(\sigma_p(i))_{p\in S}$, so $|I|\le2^s$. If $\vec\sigma(i)=\vec\sigma(j)$ for $i\ne j$, then each $V_p(i,j)=U_p(i,j)\ge0$, contradicting $V(i,j)<0$. Consequently a set $A$ of positive integers has $|A|\le2^{\omega(\Pi(A))}$, and $n\le2^{f(n)}+1$ after removing $0$ as in Proposition 9. The proof using kernels is an alternative argument †. Lean derives both bounds by the divisibility argument of Section 2.3. See ES03 for the classical bound.

## 6. An energy bound independent of the number of points: Proposition 3

> **Proposition 3.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on a finite set $I$. Suppose that $V(i,j)\le0$ for all $i\ne j$, that $O$ is conditionally negative definite, and that $L$ is a real number with $O(i,j)\le L$ for all $i,j$. Then for every $p\in S$ and every $q\in\mathbb R^I$ with $\sum_iq_i=0$,
> $$q^\top U_pq\le 2sL\,\|q\|^2 .$$

The bound $2sL$ is independent of $N=|I|$. The entrywise row-sum estimate gives $M=NL$ †. Dividing that estimate by a threshold $t<N/2$ leaves too large an error for the later count (Example 13.5). Without the sign hypotheses, the energy can in fact grow linearly with $N$ (Example 13.6).

### Proof

*A witness for the diagonal.* For every $p$ and $i$ there is $j$ with $U_p(i,i)=O_p(i,j)$. If $i$ lies in some node of $\mathcal E_p$, let $E$ be the smallest such node (fact R4). It contains a point $j$ of the other colour. Every node containing $i$ contains $E$, hence $j$. Therefore $U_p(i,j)=U_p(i,i)$, and as the colours differ this is $O_p(i,j)$. If $i$ lies in no node, then $U_p(i,i)=0$ and $j=i$ will do.

Consequently $U_p(i,i)\le L$, since $O_p(i,j)\le O(i,j)\le L$, and so
$$V(i,i)=\sum_{p\in S}U_p(i,i)\le sL .$$
The witness $j$ can depend on $p$. The factor $s$ comes from summing the individual diagonal bounds.

*Comparing the quadratic forms.* Let $\sum_iq_i=0$. Every $U_{p'}$ is positive semidefinite (fact R5), so $q^\top U_pq\le q^\top Uq$. Next, $O=(U-V)/2$ (fact R6), the form is linear in the kernel (fact R7), and conditional negativity gives $q^\top Oq\le0$. Hence
$$q^\top Uq\le q^\top Vq .$$

*Bounding the signed form by its diagonal.* The matrix $V$ is positive semidefinite (fact R5) and its off-diagonal entries are non-positive. Add the forms at $q$ and at $|q|=(|q_i|)_i$. Off the diagonal each term is $(q_iq_j+|q_iq_j|)\,V(i,j)\le0$, so
$$q^\top Vq+|q|^\top V|q|\le 2\sum_iq_i^2\,V(i,i).$$
The form at $|q|$ is non-negative and may be dropped. The vector $|q|$ can have nonzero sum, so this step uses positive semidefiniteness on the full space. The entrywise row-sum estimate for $V$ would give at most $sNL$ †, since $|V(i,j)|\le\sum_p U_p(i,j)\le sL$.

Combining the three steps,
$$q^\top U_pq\le q^\top Uq\le q^\top Vq\le 2\sum_iq_i^2V(i,i)\le 2sL\,\|q\|^2.\qquad\square$$

The proof uses only $V(i,j)\le0$. The later propositions assume the strict inequality, and Proposition 8 needs it.

## 7. Pruning a laminar family of bounded energy: Proposition 4

With $V<0$ off the diagonal, its Gram representation requires dimension at least $N-1$ † (Example 13.7). Pruning confines $U_p(i,j)$ to an interval $[\beta_p,\beta_p+r]$ for allowed pairs outside the deletion set. On shared allowed off-diagonal entries, $V$ is then close to $\sum_p\beta_p\sigma_p\sigma_p^\top$, a matrix of rank at most $s$.

> **Proposition 4.** Let $(\mathcal E,w)$ be a laminar family on a set $I$ with $|I|=N$ and kernel $U$. Let $M\ge0$ be such that $q^\top Uq\le M\|q\|^2$ whenever $\sum_iq_i=0$, and let $t$ be an integer with $t\ge2$ and $2t<N$. Then there are a set $Z\subseteq I$ with $|Z|\le t$, a number $\beta\ge0$, and sets $\Gamma(i)\subseteq I$ with $|\Gamma(i)|\le t$ and $j\in\Gamma(i)\iff i\in\Gamma(j)$, such that
> $$\beta\le U(i,j)\le\beta+\frac{2M}{t}$$
> for all $i\ne j$ with $i,j\notin Z$ and $j\notin\Gamma(i)$.

Large nodes give a common baseline $\beta$. Small nodes define the excluded partners $\Gamma(i)$. For an allowed pair, the intervening nodes form the chain whose total weight the proof bounds. A node equal to $I$ adds weight to every entry and contributes zero to the form on zero-sum vectors, which is why the estimate measures deviations from $\beta$. The proposition states the bound for distinct points. Small nodes through $i$ can make $U(i,i)$ large, so the Gram matrix in Section 9 takes its diagonal from the baselines. Both $Z$ and $\Gamma(i)$ are needed in general (Example 13.8). The proof also works with $t=1$ †.

Spread mass $+1$ uniformly over the smallest node in the intervening chain and mass $-1$ uniformly outside the largest. Each support has at least $t$ points. The vector has squared norm at most $2/t$ and sum $1$ on every node of the chain, so the total chain weight is at most $2M/t$.

### Proof

Call a node *large* if it has more than $N-t$ points, and let $\beta$ be the sum of the weights of the large nodes.

*The exceptional set.* Since $2t<N$, two large nodes together have more than $N$ points, so they intersect and are therefore nested. The large nodes thus form a chain with a smallest member $E_0$. Let $Z$ be its complement, which has fewer than $t$ points. If there is no large node, take $Z=\emptyset$. Every point outside $Z$ lies in every large node.

*The excluded partners.* Let $\Gamma(i)$ be the set of $j$ for which some node with fewer than $t$ points contains both $i$ and $j$. The relation is symmetric. If no node with fewer than $t$ points contains $i$, then $\Gamma(i)=\emptyset$. Otherwise these nodes are nested (fact R4), the largest of them contains $\Gamma(i)$, and $|\Gamma(i)|<t$.

*The two inequalities.* Let $i,j\notin Z$ with $j\notin\Gamma(i)$. Every large node contains $i$ and $j$, so $U(i,j)=\beta+\sum_Ew_E$, where the sum runs over the *remaining* nodes, those with at most $N-t$ points that contain $i$ and $j$. The lower bound follows from $w_E\ge0$.

For the upper bound, each remaining node has at least $t$ points, because $j\notin\Gamma(i)$, and at most $N-t$ points. All remaining nodes contain $i$, so they form a chain. If there are none, the sum is $0\le2M/t$. Otherwise let $C$ be the smallest and $D$ the largest. Then $C\subseteq D$, $|C|\ge t$ and $|I\setminus D|\ge t$. Put
$$q=\frac{1_C}{|C|}-\frac{1_{I\setminus D}}{|I\setminus D|}.$$
The second term makes $\sum_iq_i=0$, as the energy hypothesis requires, and it is supported outside $D$, so it changes the sum of $q$ over no node of the chain. The two size bounds give
$$\|q\|^2=\frac1{|C|}+\frac1{|I\setminus D|}\le\frac2t .$$
For every remaining node $E$ we have $C\subseteq E\subseteq D$, hence $\sum_{i\in E}q_i=1$. Therefore, by fact R5,
$$\sum_{\text{remaining }E}w_E=\sum_{\text{remaining }E}w_E\Bigl(\sum_{i\in E}q_i\Bigr)^2\le\sum_{E\in\mathcal E}w_E\Bigl(\sum_{i\in E}q_i\Bigr)^2=q^\top Uq\le M\|q\|^2\le\frac{2M}{t}.\qquad\square$$

Testing the middle nodes one at a time bounds each weight by $2M/t$. The chain can have up to $N-2t+1$ nodes †. The single vector bounds their combined weight by the same $2M/t$.

For $i\notin Z$, the proof also applies to the pair $(i,i)$ exactly when $i\notin\Gamma(i)$ †. That condition means that no node with fewer than $t$ points contains $i$. The proof gives $|Z|<t$ and $|\Gamma(i)|<t$ †.

## 8. A diameter bound: Proposition 5

Pruning measures its error against the largest opposition $L$ on the original set. The sign-vector bound needs the error small relative to the sum of the baselines $B$. On an allowed set $T$ with more than $2s$ points, Proposition 5 turns the bound $O\le B+\eta$ on $T$ into $L\le4s(B+\eta)$.

> **Proposition 5.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on $I$ with $V(i,j)<0$ for all $i\ne j$ and $O$ conditionally negative definite. Let $T\subseteq I$ with $|T|>2s$ and let $\delta\ge0$ with $O(i,j)\le\delta$ for all distinct $i,j\in T$. Then for all $i,j\in I$,
> $$O(i,j)\le 4s\,\delta .$$

The conclusion holds on all of $I$. The diagonal entries $O(h,h)=0$ let us use the bound on every pair in $T$. For any two endpoints, the proof looks for one intermediate point of $T$ with small opposition to both at every prime.

### Proof

Fix $x\in I$ and $p\in S$. At most one $h\in T$ can satisfy $O_p(x,h)>\delta$.

(a) For all $x,h,h'$ we have $\min\bigl(O_p(x,h),O_p(x,h')\bigr)\le R_p(h,h')$. If $x$ has the colour of $h$ or of $h'$, the left side is $0$. Otherwise $h$ and $h'$ have the same colour, the right side is $U_p(h,h')$, and the claim follows from the ultrametric inequality for the single family $p$ (fact R8).

(b) For $h\ne h'$ we have $R_p(h,h')<O(h,h')$. Indeed $V=R-O$, so $V(h,h')<0$ says $\sum_{p'\in S}R_{p'}(h,h')<O(h,h')$, and all agreements are non-negative.

Suppose now that $h\ne h'$ in $T$ both have $O_p(x,\cdot)>\delta$. By (a) and (b),
$$\delta<\min\bigl(O_p(x,h),O_p(x,h')\bigr)\le R_p(h,h')<O(h,h')\le\delta,$$
a contradiction.

For $i,j\in I$, the exclusions for the two endpoints remove at most $2s$ members of $T$. Since $|T|>2s$, some $h\in T$ has $O_p(i,h)\le\delta$ and $O_p(j,h)\le\delta$ for all $p$. Summing gives $O(i,h)\le s\delta$ and $O(j,h)\le s\delta$.

*The quasi-triangle inequality.* A squared distance does not satisfy the triangle inequality. What holds, for a symmetric conditionally negative definite kernel $K$ with zero diagonal and any three points, is
$$K(i,j)\le 2K(i,h)+2K(j,h).$$
Take $q=1_{\{i\}}+1_{\{j\}}-2\cdot 1_{\{h\}}$. Its sum is $0$ whether or not the three points are distinct, and $q^\top Kq\le0$ reads
$$K(i,i)+K(j,j)+4K(h,h)+2K(i,j)-4K(i,h)-4K(j,h)\le0.$$
The diagonal terms vanish and the inequality follows. They enter with a favourable sign, so a non-negative diagonal would also do †. The constant $2$ is sharp †. For $K(z,z')=(z-z')^2$ on the real line, two points and their midpoint give equality.

The total opposition $O$ is symmetric with zero diagonal (fact R6) and conditionally negative definite by hypothesis. Hence $O(i,j)\le 2s\delta+2s\delta=4s\delta$. $\qquad\square$

The quasi-triangle inequality does not follow from $V<0$ alone (Example 13.9).

## 9. Nearly obtuse sign vectors: Proposition 6

> **Proposition 6.** Let $S$ be a finite set with $|S|=s$, let $\beta_p\ge0$ $(p\in S)$ with $B=\sum_p\beta_p>0$, let $\sigma_p:I\to\{\pm1\}$, and put $G(i,j)=\sum_{p\in S}\beta_p\,\sigma_p(i)\sigma_p(j)$. If
> $$2s\,G(i,j)\le B\qquad\text{for all }i\ne j,$$
> then $|I|\le 4s$.

The vectors $x_i=(\sqrt{\beta_p}\,\sigma_p(i))_{p\in S}$ have squared length $B$ and Gram matrix $G$. Every off-diagonal entry lies between $-B$ and $B/(2s)$. The proof uses a quadratic with roots at these two endpoints, so only the diagonal can contribute positively. In the expanded sum the two inputs are $\sum_{i,j}G(i,j)=\|\sum_i x_i\|^2\ge0$ and $\sum_{i,j}G(i,j)^2\ge N^2B^2/s$. The second uses the dimension $s$.

### Proof

Put $N=|I|$. We may assume $N>0$, and $B>0$ forces $s\ge1$. The entries satisfy $G(i,i)=B$ and $G(i,j)\ge-B$. By fact R14,
$$\sum_{i,j}G(i,j)=\sum_p\beta_p\Bigl(\sum_i\sigma_p(i)\Bigr)^2\ge0\qquad\text{and}\qquad\sum_{i,j}G(i,j)^2=\sum_{p,p'}\beta_p\beta_{p'}\Bigl(\sum_i\sigma_p(i)\sigma_{p'}(i)\Bigr)^2 .$$
In the second sum keep only the terms with $p=p'$, each equal to $\beta_p^2N^2$. The other terms are non-negative, so nothing about the correlation of different sign patterns is needed. The Cauchy–Schwarz inequality (fact R17) then gives
$$\sum_{i,j}G(i,j)^2\ge N^2\sum_p\beta_p^2\ge\frac{N^2B^2}{s}.$$

Let $\varphi(z)=(z+B)(2sz-B)$. It is non-positive on $[-B,\,B/(2s)]$, which contains every off-diagonal entry, and $\varphi(B)=(4s-2)B^2$. Hence
$$\sum_{i,j}\varphi(G(i,j))\le N(4s-2)B^2\le 4sNB^2 .$$
On the other hand $\varphi(z)=2sz^2+(2s-1)Bz-B^2$, so
$$\sum_{i,j}\varphi(G(i,j))=2s\sum_{i,j}G(i,j)^2+(2s-1)B\sum_{i,j}G(i,j)-B^2N^2\ge 2N^2B^2-N^2B^2=N^2B^2 .$$
Comparing the two, $N^2B^2\le 4sNB^2$, so $N\le 4s$. $\qquad\square$

For an off-diagonal threshold $\theta B$ with $0\le\theta<1$, the quadratic $(z+B)(z-\theta B)$ has the same sign property on $[-B,\theta B]$. The two sum estimates give a lower bound $N^2B^2(1/s-\theta)$ for its sum, so this quadratic gives a cardinality bound only when $\theta<1/s$ †. The choice $\theta=1/(2s)$ leaves half of the coefficient $1/s$.

The computation gives $N\le4s-2$ †, and the Lean statement rounds this to $4s$. The hypothesis $B>0$ cannot be dropped †. If $B=0$ then $G\equiv0$, the condition on $G$ holds for every $N$, and there is no bound. Proposition 6 is an instance of the linear-programming bound of Delsarte, Goethals and Seidel (DGS77, Theorem 4.3). Their Example 4.5, with the interval $[-1,1/(2s)]$ in dimension $s$, gives the value $4s-2$.

## 10. Flat sets are small: Proposition 7

> **Proposition 7.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on $I$ with $V(i,j)<0$ for all $i\ne j$ and $O$ conditionally negative definite. Suppose $O(i_*,j_*)=L>0$ for some pair $(i_*,j_*)$. Let $\beta_p\ge0$, $B=\sum_p\beta_p$, $G(i,j)=\sum_p\beta_p\sigma_p(i)\sigma_p(j)$, and let $\eta\ge0$ with $16s^2\eta\le L$. If $T\subseteq I$ satisfies, for all distinct $i,j\in T$,
> $$O(i,j)\le B+\eta\qquad\text{and}\qquad G(i,j)\le\eta,$$
> then $|T|\le4s$.

Here $L$ is the value of $O$ at one given pair, which may lie anywhere in $I$. Proposition 8 will take it to be the maximum of $O$.

The set $T$ is one on which the kernels are flat, with baselines $\beta_p$ and total error $\eta$. The error is small against $L$ by hypothesis. Proposition 6 needs it small against $B$, and flatness gives no lower bound for $B$. Indeed $\beta_p=0$ for all $p$ is consistent with everything Proposition 4 returns, and then $G\equiv0$ and any number of points satisfy the condition on $G$ †. The lower bound for $B$ comes from Proposition 5, applied to $T$ and to the pair $(i_*,j_*)$. Because Proposition 5 accepts arbitrary endpoints, that pair need not lie in $T$, and the families are never restricted to $T$. Restricting them would break the argument (Example 13.10).

### Proof

If $|T|\le2s$, then $|T|\le4s$. So let $|T|>2s$. Apply Proposition 5 to $T$ with $\delta=B+\eta\ge0$ and to the pair $(i_*,j_*)$:
$$L\le 4s\,(B+\eta).$$
As $L>0$, this forces $s\ge1$. Combining with $16s^2\eta\le L$ gives $16s^2\eta\le4s(B+\eta)$, that is $4s\eta\le B+\eta$, so
$$B\ge(4s-1)\,\eta\ge 2s\,\eta .$$
Also $B>0$. If $B\le0$, the last display gives $\eta=0$, and then $L\le4sB\le0$, which is false. Finally, for distinct $i,j\in T$ we have $2s\,G(i,j)\le2s\,\eta\le B$. Proposition 6, applied to the points of $T$, gives $|T|\le4s$. $\qquad\square$

In round numbers, $\eta\le L/(16s^2)$ is far below $L/(4s)$, so $L\le4s(B+\eta)$ makes $B$ at least about $L/(4s)$, which exceeds $2s\eta\le L/(8s)$.

The weaker condition $(8s^2+4s)\,\eta\le L$ also suffices †. In particular, one can use $c\,s^2\eta\le L$ with any constant $c\ge12$.

## 11. The capacity of $s$ two-coloured families: Proposition 8

> **Proposition 8.** Let $(\mathcal E_p,w_p,\sigma_p)$, $p\in S$, $|S|=s$, be two-coloured laminar families on a finite set $I$ such that $V(i,j)<0$ for all $i\ne j$ and $O$ is conditionally negative definite. Then
> $$|I|\le1024\,(s+1)^8.$$

We call the largest possible $|I|$ the *capacity* of $s$ families.

### 11.1 The threshold

Prune every family at the same threshold $t$. Proposition 3 gives $M=2sL$, and the error $2M/t$ per family sums to $\eta=4s^2L/t$. For $L>0$, the condition $16s^2\eta\le L$ holds when $t\ge64s^4$. The four factors of $s$ come from the diagonal sum over the families, the sum of the flatness errors, the diameter bound, and the threshold $1/(2s)$ for sign vectors.

The quadratic in Section 9 requires a normalized threshold below $1/s$. Higher-degree bounds can use larger thresholds (Section 14.4, especially DGS77, Example 4.6). At fixed positive precision, exponentially many sign vectors can satisfy the inner-product constraint (Example 13.12).

### 11.2 Proof

Set $t=64(s+1)^4$. Using $s+1$ in place of $s$ keeps $t\ge2$ when $s=0$. Let $N=|I|$.

If $N\le2t$, then $N\le128(s+1)^4$ and we are done. So assume $2t<N$, as pruning requires.

Let $L=\max_{i,j}O(i,j)$, attained at a pair $(i_*,j_*)$. Then $L>0$, because for $i\ne j$ we have $O(i,j)=(U(i,j)-V(i,j))/2$ with $U\ge0$ and $V(i,j)<0$. The strict inequality is used here and cannot be weakened (Example 13.11). For $s=0$ the signed sum vanishes, so the hypothesis allows only $|I|\le1$ †, which the first case covers.

By Proposition 3, each $U_p$ satisfies the energy hypothesis of Proposition 4 with $M=2sL$. Proposition 4 yields $Z_p$, $\beta_p$ and $\Gamma_p(i)$. Put $Z=\bigcup_pZ_p$ and $\Gamma(i)=\bigcup_p\Gamma_p(i)$. Then $|Z|\le st$, each $|\Gamma(i)|\le st$, and $j\in\Gamma(i)$ if and only if $i\in\Gamma(j)$. Let $Y=I\setminus Z$.

The forbidden-pair graph on $Y$ joins distinct $i,j$ when $j\in\Gamma(i)$. Every point has at most $st$ neighbours. A set $T\subseteq Y$ is *independent* if it contains no forbidden pair.

For an independent set $T$, put $r=2M/t$. Then $\beta_p\le U_p(i,j)\le\beta_p+r$ for all $p$ and all distinct $i,j\in T$. Put $B=\sum_p\beta_p$, $\eta=sr$ and $G(i,j)=\sum_p\beta_p\sigma_p(i)\sigma_p(j)$. First, $O_p\le U_p$, so $O(i,j)\le B+\eta$. Second, $\beta_p\,\sigma_p(i)\sigma_p(j)\le V_p(i,j)+r$. If the two colours agree this is $\beta_p\le U_p(i,j)+r$, and if they differ it is $U_p(i,j)\le\beta_p+r$. Summing over $p$ gives $G(i,j)\le V(i,j)+\eta\le\eta$. Only this one of the two inequalities between $V_p$ and $\beta_p\sigma_p\sigma_p^\top$ is used, because Proposition 6 needs only an upper bound on the off-diagonal entries of $G$.

With $t=64(s+1)^4$, we have $16s^2\eta=64s^4L/t\le L$. Proposition 7, with the original maximizing pair $(i_*,j_*)$, gives $|T|\le4s$.

So every independent set has at most $4s$ points, while every point of $Y$ has at most $st$ neighbours. Take a maximal independent set $T\subseteq Y$. Every other point of $Y$ is a neighbour of some member of $T$, since otherwise it could be added to $T$. Thus $Y$ is covered by the points of $T$ together with their neighbours, and $|Y|\le4s(st+1)$ (fact R18). Hence
$$N=|Y|+|Z|\le st+4s(st+1).$$
Now $st\le64(s+1)^6$ and $4s(st+1)\le256(s+1)^6+4(s+1)$, so $N\le1024(s+1)^8$. $\qquad\square$

### 11.3 The sixth power †

The two estimates at the end of the proof are in the Lean file. They add up to $N\le320(s+1)^6+4(s+1)\le324(s+1)^6$, and the case $N\le2t$ gives $128(s+1)^4$, which is smaller. So the proof gives
$$|I|\le324\,(s+1)^6 .$$
The Lean declaration states the eighth power. The displayed estimates give the sixth power directly.

With $t=64(s+1)^4$, the covering estimate $(4s^2+s)t+4s$ has leading term $256s^6$. Four powers of $s$ come from $t$, one from combining forbidden partners over the $s$ families, and one from the size bound $4s$ for an independent set. Section 14.1 gives the quadratic estimate from the same kernel hypotheses for $N\ge2$.

For $s\ge1$, any integer $t\ge32s^4+16s^3$ satisfies the weaker error condition after Proposition 7. Both branches of the count grow with $t$, so take $t=32s^4+16s^3$ to obtain a sixth-power bound with this choice. A threshold proportional to $N$ also works by absorption. If $N\ge640s^6$, take $t=\lfloor N/(10s^2)\rfloor$. Then $t\ge64s^4$ and $2t<N$, so $16s^2\eta\le L$. The count gives $N\le st+4s(st+1)\le N/2+4s$, hence $N\le8s$. This contradicts $N\ge640s^6$, so $N<640s^6$.

## 12. The polynomial bound and the theorem: Proposition 9

> **Proposition 9.**
> 1. Every finite set $A$ of positive integers satisfies $|A|\le 1024\,(\omega(\Pi(A))+1)^8$.
> 2. Let $f$ be as in the main theorem. For every $n$: $\;n\le1024\,(f(n)+1)^8+1$.
> 3. Consequently $f(n)/\log n\to\infty$.

### Proof of part 1

Let $S$ be the set of prime divisors of $\Pi(A)$ and $s=|S|=\omega(\Pi(A))$. Index the elements of $A$ by themselves. By fact R1, $S$ contains every prime divisor of every $a+b$ with $a\ne b$ in $A$. Proposition 2 therefore applies, and the families of Proposition 1 for $p\in S$ have $V<0$ off the diagonal and $O$ conditionally negative definite. By Proposition 8, $|A|\le1024(s+1)^8$. $\qquad\square$

By Section 11.3 the same argument gives $|A|\le324(s+1)^6$ †.

### Proof of part 2

By fact R2 there is an $n$-element set $A\subset\mathbb N$ with $\omega(\Pi(A))=f(n)$. The set $A$ may contain $0$, and part 1 does not cover it. The arithmetic model needs positive integers, since $\log(a+a)$ is singular at $a=0$ and the strict inequality $|a-0|<a+0$ fails. Delete $0$. By fact R3 the number of primes does not increase, so $|A\setminus\{0\}|\le1024(f(n)+1)^8$, and at most one element was removed. $\qquad\square$

### Proof of part 3

First, $f(n)\to\infty$. If $n>1024(m+1)^8+1$ for a natural number $m$, then part 2 forces $f(n)>m$. Next, for $n\ge1$ part 2 gives $n\le2048\,(f(n)+1)^8$, hence
$$\log n\le\log 2048+8\log(f(n)+1).$$
For large $n$ we have $f(n)>0$, and
$$0<\frac{\log n}{f(n)}\le\frac{\log2048+8\log(f(n)+1)}{f(n)}\longrightarrow0 .$$
A positive quantity tending to $0$ has a reciprocal tending to $\infty$. $\qquad\square$

### What the proof gives beyond the limit

Part 2 is a lower bound $f(n)\gg n^{1/8}$ †, and the sixth power gives the lower bound $f(n)\ge((n-1)/324)^{1/6}-1$ for $n\ge1$ †. Neither comes with a matching upper bound. The only upper bound in this text is $f(n)\le\pi(2n-1)$ from Section 2.1.

Any bound $n\le c\,(f(n)+1)^k$ with positive constants $c$ and $k$ gives the limit in the same way †. The constants $1024$, $8$ and $2048$ play no role in part 3.

For small $n$ the function vanishes †. The product is empty for $n\le1$, so $f(0)=f(1)=0$, and $f(2)=0$ because the only pair sum of $\{0,1\}$ is $1$. This last case shows why the element $0$ has to be allowed for. Since $\log1=0$ as well, the theorem says something only about large $n$.

## 13. Why the hypotheses and choices are needed †

### 13.1 A colour modulo 2

If the colour is read modulo $2$, all odd units have the same colour. No class then has both colours, and the opposition at $2$ vanishes. For $a=1$ and $b=3$, the sum is $4$ and the base is $1$, so $\lambda_2(1,3)=1$. The modulo-$2$ colouring would miss the contribution $\log2$.

### 13.2 The divisibility matrix

The first kernel one might try at a prime $p$ is $\Delta_\ell(i,j)=[p^\ell\mid a_i+a_j]$, summed over $\ell$. The relation it encodes is not transitive, since $a\equiv-b$ and $b\equiv-b'$ give $a\equiv b'$, not $a\equiv-b'$. For odd $p$, on integers prime to $p$, $\Delta_\ell$ is the adjacency matrix of a disjoint union of complete bipartite graphs and isolated points. Each graph joins a residue class $\xi$ modulo $p^\ell$, with $\alpha$ points, to the class $-\xi$, with $\alpha'$ points, and its smallest eigenvalue is $-\sqrt{\alpha\alpha'}$. The set $\{1,p-1\}$ at depth $\ell=1$ already gives $\begin{pmatrix}0&1\\1&0\end{pmatrix}$, with eigenvalue $-1$.

A balanced block with $\alpha=\alpha'=N/2$ requires a diagonal shift of at least $N/2$ for positive semidefiniteness. More importantly, if one residue class has distinct points $i,j$ and the opposite class has a point $x$, then $\Delta_\ell(x,i)=\Delta_\ell(x,j)=1$ but $\Delta_\ell(i,j)=0$. Every diagonal shift leaves these three entries unchanged, so the resulting matrix still violates the laminar inequality of fact R8. The two-point block alone can become laminar after adding the identity.

The oriented construction of Section 4.3 gives an unweighted all-ones indicator matrix on each merged class. Its signed version is $(1_\xi-1_{-\xi})(1_\xi-1_{-\xi})^\top$, and the pairs of opposite colour are exactly the old edges. The nested blocks give symmetric ultrametric matrices (MNST95).

### 13.3 A cutoff fixed in advance

Let $p$ be odd and let $H$ be a cutoff chosen before the set is known. The integers $1$ and $p^k-1$ with $k>H$ have opposite colours and $\lambda_p(1,p^k-1)=k$, so their opposition would be cut down to $H\log p$ and part 1 of Proposition 1 would fail.

### 13.4 Kernels with a positive diagonal, and one-coloured classes

At $a=b$ the three candidates $\log(a+b)$, $\log(a+b)-\log\gcd(a,b)$ and $\kappa(a,b)$ take the values $\log2a$, $\log2$ and $0$. An opposition vanishes on the diagonal, and on every pair with equal colours at every prime. Only $\kappa$ can be one.

Allowing one-colour nodes can invalidate $U_p(i,i)\le L$. First, keep every class of Section 4.3. Then $U_p(i,i)=H_p\log p$. For a supporting odd prime $p$, scaling every integer by $p^m$ leaves the opposition kernel unchanged and raises $H_p$ by $m$. The new diagonal exceeds $L$ once $m\log p>L$.

Alternatively, add the nodes $\{i:p^\ell\mid a_i\}$ with weight $\log p$ per depth. Take $A=3^m\{3,12\}$ for $m\ge0$. At $p=3$ the valuations are both $m+1$, and the units $1,4$ have the same colour. The added full-set layers contribute $(m+1)\log3$ to each diagonal entry and zero opposition at $3$. The only other supporting prime is $5$, where the pair contributes $\log5$ to the total opposition. Thus $L=\log5$ stays fixed while the $3$-diagonal grows. The full-set layers contribute zero energy on zero-sum vectors.

Discarding the one-coloured classes loses nothing for pairs of opposite colour, since a class shared by such a pair has both colours. It only decreases agreements.

### 13.5 The energy bound from the entries

The entries satisfy $U_p(i,j)\le U_p(i,i)\le L$, and bounding the largest eigenvalue by the largest row sum gives the energy constant $M=NL$. Follow this through Section 11.1. The summed flatness error becomes $\eta=2sNL/t$. Proposition 7 needs $\eta\le L/(16s^2)$, and $L>0$ in the case that matters, so $t\ge32s^3N$. Pruning needs $t<N/2$. The two are incompatible for every $s\ge1$.

### 13.6 A heavy node of middle size

For laminar families in general, the entrywise bound has the right order. Take one node $E$ with $|E|=N/2$ and weight $w_E$, and test it with $q=1_E/|E|-1_{I\setminus E}/|I\setminus E|$. Then $q^\top Uq=w_E$ and $\|q\|^2=4/N$, an energy ratio of $w_EN/4$. Only the two sign properties can rule out heavy nodes of middle size. With $M=2sL$ the same test vector shows that every node with $N/2$ points has weight at most $8sL/N$.

### 13.7 Obtuse vectors without a dimension

The $N$ vertices of a regular simplex centred at $0$ in $\mathbb R^{N-1}$ have pairwise inner products $-1/(N-1)$ after scaling to unit length. Their Gram matrix is positive semidefinite with negative off-diagonal entries, for every $N$. So these two properties of $V$ bound nothing.

Conversely, a positive semidefinite matrix $V$ with negative off-diagonal entries has rank at least $N-1$ when $N\ge2$. For $c$ larger than every diagonal entry the matrix $cI-V$ has positive entries, so by the Perron–Frobenius theorem its largest eigenvalue is simple. That eigenvalue is $c$ minus the smallest eigenvalue of $V$, so the null space of $V$ has dimension at most $1$. The classical bound for pairwise obtuse vectors, one more than the dimension, therefore says nothing about $V$, and Rankin's bound of twice the dimension for non-acute vectors (Rankin 1955) says less. A single signed kernel $V_p$ can also have rank of order $N$, for instance when the family consists of $N/2$ disjoint two-point nodes.

This shows that more information than the sign of $V$ is needed. It does not show that pruning is the only way to use it, and Section 14.1 describes another.

### 13.8 What Proposition 4 cannot do without

*The baseline.* A single node equal to $I$, of weight $w$, has zero energy on vectors of sum zero. So $M=0$ is allowed, and yet $U(i,j)=w$ everywhere.

*The excluded partners.* Take $t>4$, $N\ge2t+2$ and $t+1$ disjoint two-point nodes of weight $w>0$. The energy hypothesis holds with $M=2w$, while $U=w$ on each of these pairs, which exceeds $2M/t=4w/t$. A set $Z$ with $|Z|\le t$ cannot meet all $t+1$ nodes. Without excluded partners, the pairs outside $Z$ that share no node force $\beta=0$, and the upper bound fails on a node that $Z$ misses.

*The exceptional points.* Take $t\ge3$, $N\ge2t+2$ and the single node $E=I\setminus\{x\}$ of weight $w>0$. On vectors of sum zero the form is $wq_x^2\le w\|q\|^2$, so $M=w$. Suppose $Z=\emptyset$. The point $x$ has $N-1$ partners $j$ with $U(x,j)=0$ and at most $t$ of them can be excluded, so some allowed pair has the value $0$ and $\beta=0$. Inside $E$ some pair is allowed as well, with the value $w>2w/t$. No interval $[\beta,\beta+2M/t]$ contains both values, so excluded partners alone do not suffice.

### 13.9 The quasi-triangle inequality needs conditional negativity

Take three points and three families. Each family has one two-point node, a different pair of points for each family, with opposite colours on the node, and the weights are $9$, $1$ and $1$. Every family is laminar and two-coloured, and $V(i,j)=-O(i,j)<0$ for all three pairs. But the opposition across the heavy pair is $9$, more than $2\cdot1+2\cdot1$. The vector $(1,1,-2)$, with $-2$ at the point off the heavy pair, has $q^\top Oq=18-4-4=10>0$, so $O$ is not conditionally negative definite.

### 13.10 Baselines that vanish, and the cost of restricting

Proposition 4 gives no lower bound for the baselines. All $\beta_p$ may be $0$, and then $G\equiv0$ and the condition on $G$ in Proposition 7 holds for any number of points.

Two ways around the diameter bound suggest themselves. One is to compare $\eta$ with $B$ on the surviving set directly, and it has no lower bound for $B$ to work with. The other is to restrict the families to the surviving set and to measure errors against the largest opposition there. Restriction can destroy the two-colouring. The witness $j$ with $U_p(i,i)=O_p(i,j)$ may have been deleted, so $U_p(i,i)$ need not be bounded by the new maximum, and the proof of Proposition 3 no longer applies. The proof of Proposition 7 keeps $L$ as a value of $O$ on the whole of $I$ and never restricts a family.

### 13.11 Strictness in Proposition 8

With only $V(i,j)\le0$, families with no nodes satisfy both hypotheses on arbitrarily many points. All kernels are zero, and no bound can hold.

### 13.12 A fixed relative precision

Suppose the last step accepted off-diagonal entries of $G$ up to $\theta B$ with $\theta$ fixed. With equal weights, so that $B=s$, the condition $\langle\vec\sigma(i),\vec\sigma(j)\rangle\le\theta s$ means Hamming distance at least $(1-\theta)s/2$. For $\theta=1/2$ this is distance $s/4$, and the Gilbert–Varshamov bound provides exponentially many such sign vectors (Rao19). The last step could then give no better than a bound on $N$ exponential in $s$, which does not give $f(n)/\log n\to\infty$. In the chain of Section 11.1 a fixed $\theta$ corresponds to a threshold $t$ of order $s^3$. A threshold independent of $s$ does not even reach that, since $\eta/L=4s^2/t$ then grows with $s$.

### 13.13 Halving

Erdős and Turán keep, for each odd prime, the half of the set whose $p$-free parts lie in one half-system, so that $v_p(a+b)=\min(v_pa,v_pb)$ inside it, and they finish at $p=2$ with three survivors. Each prime costs a factor $2$ independently of the others, so $N<3\cdot2^{s-1}$, that is $s>\log_2(N/3)+1$, about $1.443\log N$. Halving is the pigeonhole principle applied to the colour vector $\vec\sigma(i)\in\{\pm1\}^s$. Its survivors form one colour class, and a pigeonhole argument over $2^s$ classes cannot gain more than a factor $2^s$. The present proof keeps every colour class and uses the colour vectors as coordinates.

## 14. Other routes and related work †

### 14.1 The shorter route to $3s^2$

The counting theorem `signed_family_card_bound` in `Erdos126_104usd_15h.lean` gives $N\le3s^2$ for $N=|I|\ge2$ from the two properties of Section 5.5. It requires non-negative weights and laminar nodes of size at least two. Our families meet those hypotheses after discarding empty nodes. In the following sketch, use the sibling file's notation for the two sums
$$S=\sum_{i,j}O(i,j),\qquad T_p=\sum_iU_p(i,i),\qquad T=\sum_pT_p.$$
Here $s$ still counts the families. Since $V<0$ off the diagonal and $U\ge0$, we have $S>0$.

For the first inequality, write $V_p(i,j)=\sigma_p(i)\sigma_p(j)U_p(i,j)$. As in Proposition 3, add the quadratic form of $V$ at $\sigma_p$ to its form at the all-ones vector $\mathbf1$. The off-diagonal terms are non-positive, so the sum is at most $2T$. Each $V_{p'}$ is positive semidefinite, and $\sigma_p^\top V_p\sigma_p=\sum_{i,j}U_p(i,j)$. Thus the sum of the entries of each $U_p$ is at most $2T$. Summing and using $U=V+2O$ and $\mathbf1^\top V\mathbf1\ge0$ gives
$$S\le sT.$$

For the second inequality, fix $p$. Match each $i$ to a different point $h(i)$ in its smallest node, using either of two copies of each target point. Use all of $I$ as the candidate node when $i$ belongs to none. To see Hall's condition, take a set of sources $X$ and let $D$ be the union of their candidate targets before duplication. The candidate nodes of the sources in $X\setminus D$ are disjoint by laminarity. If two were nested, the larger would make the source of the smaller a candidate target. Each of these disjoint nodes gives a distinct target in $D$. Thus $|X\setminus D|\le |D|$, and $|X|\le2|D|$ as required.

As in the diagonal-witness step of Proposition 3, every node through $i$ contains its smallest node. The match therefore preserves the diagonal weight, $U_p(i,h(i))=U_p(i,i)$. If the colours differ at $p$, this weight contributes to $O(i,h(i))$. If they agree, it contributes to $R(i,h(i))$, which is smaller than $O(i,h(i))$ because $V<0$ on distinct pairs. In both cases $U_p(i,i)\le O(i,h(i))$. Write $O(i,j)=\|x_i-x_j\|^2$ with $\sum_i x_i=0$. Then $S=2N\sum_i\|x_i\|^2$. Each target occurs at most twice, so
$$T_p\le\sum_i O(i,h(i))\le2\sum_i\bigl(\|x_i\|^2+\|x_{h(i)}\|^2\bigr)\le6\sum_i\|x_i\|^2=\frac{3S}{N}.$$
Summing over $p$ gives
$$NT\le3sS.$$
Combine the two inequalities and cancel $S>0$ to get $N\le3s^2$. The scalar quantity in the Lean proof is $2N\sum_j O(i,j)-S=2N^2\|x_i\|^2$ (Appendix B.3).

The same Lean file proves $|A|\le3s^2+2$ for finite $A\subset\mathbb N$ with $\omega(\Pi(A))=s$. Hence $n\le3f(n)^2+2$ and $f(n)\gg n^{1/2}$. AB26 calls the proofs with exponents $1/8$, $1/3$ and $1/2$ distinct. The repository distributes four self-contained files and its README groups them into three arguments. The other two files give $|A|\le16+8s^3$ and $|A|\le65(s+1)^5$. The $1/8$ and $1/2$ proofs share the signed and opposition kernel properties and use different counting arguments.

### 14.2 Arithmetic precedents

Erdős and Turán already pass to $p$-free parts one prime at a time, which removes exactly $\min(v_pa,v_pb)$. Doing the same at all primes together adds up to the gcd term of $\kappa$, and the extra $\log2$ is forced because two odd numbers of the same colour have a sum of $2$-adic valuation exactly $1$.

The comparison of sums with differences prime by prime in Proposition 2 resembles the larger sieve. Gallagher's larger sieve (Ga71; see CE04, Theorem 2) compares residue-class pair counts with $\log X$, where $X=\max A$. Stewart's Lemma 2 (St) sums over prime powers and residue classes. Its proof bounds each positive difference by $X$ and then bounds the product of all positive differences. A bound that retains this height term gives no uniform control at fixed $N,s$, since scaling $A$ by powers of a supporting prime preserves $N$ and $S$ while increasing $X$.

Fix distinct $b,b'\in A$. Each further $a$ satisfies $(a+b)-(a+b')=b-b'$ with $a+b$ and $a+b'$ composed of primes of $S$. Evertse's bound $3\cdot7^{2s+3}$ for primitive triples applies to $(a+b,a+b',1)$ with fixed coefficient $b-b'\ne0$ (Ev84; GST86, Lemma 4 and §3). This gives a logarithmic lower bound for $s$ in terms of the number of elements. The Lean file contains the normalized identity and does not use it. In the two-set problem EST88 give examples with one set of size two, the other of size $k$, and only $O((\log k)^2\log\log k)$ primes. Thus two shifts alone cannot force a power of $k$. GST86, Theorem 2, uses linear forms in logarithms to bound the largest prime.

### 14.3 The two kernels

The conditional negativity of $\log(a+b)$ is classical. It follows from BJ15 (§2.1 and Theorem 1.1) with Loewner's criterion, which is stated in BJ14 (§2). The matrix $[\log\gcd(a_i,a_j)]$ is positive semidefinite by Hong08 (Lemma 2.1), with the arithmetical function there taken to be the logarithm. Hong credits Bourque and Ligh (BL93) with positive definiteness when the function's Möbius convolution is strictly positive on the relevant divisors. The reading of a conditionally negative definite matrix with zero diagonal as a matrix of squared distances is Schoenberg's (Sch38).

### 14.4 Sign vectors and codes

Proposition 6 uses the quadratic linear-programming bound in DGS77, Theorem 4.3 and Example 4.5. Its proof is close in method to Rankin (1955, Lemmas 1 and 2). For normalized inner products at most $\theta$ in dimension $s$, the quadratic gives a linear bound when $s\theta$ stays below $1$ by a fixed margin. The cubic in DGS77, Example 4.6, bounds the number of vectors by $s(1-\theta)(2+(s+1)\theta)/(1-s\theta^2)$ for $0\le\theta<s^{-1/2}$. For $s>1$ it gives $3s+1$ at $\theta=1/s$. Balla23 (Corollary 2) gives at most $(2+o(1))s$ vectors even for thresholds $o(s^{-2/3})$. For broader context see BDHSS15.

The inequality $\sum G(i,j)^2\ge N^2B^2/s$ comes from $\operatorname{tr}(G^2)\ge(\operatorname{tr}G)^2/\operatorname{rank}G$. It also appears in the proofs of Lemma 2.2 of Alon09 and Lemma 9.1 of Alon03. Those lemmas assume a two-sided bound, while opposite sign vectors here can have inner product $-B$.

## 15. Conclusion

For $N\ge2$, the two kernel properties from Proposition 2 imply $N\le3s^2$ by the matching argument of Section 14.1. Can those properties alone give $N=O(s^{1+\varepsilon})$ for every $\varepsilon>0$, as in the Erdős–Turán conjecture? To rule this out, it would suffice to construct families with $N>s^{1+c}$ for arbitrarily large $s$ and a fixed $c>0$.

## Appendix A. Routine facts

The notation is that of the propositions. Here $a,b$ are positive integers, $p$ is a prime, and $A'$ is a second finite set.

### Sets and the extremal function

- **R1.** A prime divides $\Pi(A)$ if and only if it divides some $a+b$ with $a\ne b$ in $A$. Also $\Pi(A)>0$.
- **R2.** A function with the defining property of $f$ in the main theorem exists and is unique. Its value $f(n)$ is the minimum of $\omega(\Pi(A))$ over all $n$-element $A\subset\mathbb N$, and the minimum is attained. The minimum exists because $\{0,\dots,n-1\}$ is such a set. It is a lower bound for every $\omega(\Pi(A))$, and being attained it is at least every common lower bound.
- **R3.** If $A\subseteq A'$ then $\omega(\Pi(A))\le\omega(\Pi(A'))$. This follows from R1.

### Laminar families

- **R4.** Two nodes with a common point are nested, the one with fewer points inside the other. So the nodes through a point form a chain, with a smallest and a largest member when the chain is non-empty.
- **R5.** $q^\top Uq=\sum_Ew_E\bigl(\sum_{i\in E}q_i\bigr)^2$, so $U$ is positive semidefinite. This uses only $w_E\ge0$, not the nesting. Replacing $q_i$ by $\sigma(i)q_i$ shows that $V$ is positive semidefinite too, and sums over $p$ preserve both statements.
- **R6.** $U=R+O$ and $V=R-O$, hence $O=(U-V)/2$. The kernels $U,O,R$ are symmetric and non-negative, $V(i,i)=U(i,i)$ and $O(i,i)=0$. These identities hold for one family and for the sums over $p$.
- **R7.** The quadratic form $q^\top Kq$ is linear in the kernel $K$.
- **R8.** For a single laminar family, $U(i,j)\le U(i,i)$ and
$$\min\bigl(U(x,i),U(x,j)\bigr)\le U(i,j).$$
Every node containing both $i$ and $j$ contributes to $U(i,i)$, which gives the first inequality. For the second, the nodes containing $x$ form a chain. Let $C_i$ be the nodes on that chain that contain $i$, and define $C_j$ using $j$. Both are terminal segments, possibly empty, so one is contained in the other. Every node of the smaller segment $C_i\cap C_j$ contains both $i$ and $j$. By non-negativity its total weight is $\min(U(x,i),U(x,j))$, and it contributes to $U(i,j)$. The inequality can fail for a sum of families †. Take one unit-weight node $\{x,i\}$ in the first family and one unit-weight node $\{x,j\}$ in the second.

### Valuations

- **R9.** If $v_pa\ne v_pb$ then $v_p(a+b)=\min(v_pa,v_pb)$, so $\lambda_p(a,b)=0$.
- **R10.** $\gamma_p(a,b)\le v_p(a+b)$, and $\gamma_p(a,b)\le v_p|a-b|$ if $a\ne b$.
- **R11.** If $v_pa=v_pb=v$ then $a+b=p^v\bigl(u_p(a)+u_p(b)\bigr)$ and $|a-b|=p^v\,|u_p(a)-u_p(b)|$.
- **R12.** If $\sigma_p(a)=\sigma_p(b)$ then $\lambda_p(a,b)=0$. Unequal valuations are covered by R9. At equal valuations, factor out the common power using R11. At an odd prime the two unit residues lie in the same half. Their sum is strictly between $0$ and $p$ in the lower half, or strictly between $p$ and $2p$ in the upper half. At $2$ their sum is $2$ modulo $4$. In each case the valuation is exactly the base.
- **R13.** In the family of Proposition 1, $U_p(i,j)$ equals $\log p$ times the number of depths $\ell\le H_p$ for which $Q_{p,\ell}(i)$ contains both colours and contains $j$. At one depth the only node that can contain $i$ is its own class.

### Linear algebra, analysis and counting

- **R14.** For $G(i,j)=\sum_p\beta_p\sigma_p(i)\sigma_p(j)$ we have $\sum_{i,j}G(i,j)=\sum_p\beta_p\bigl(\sum_i\sigma_p(i)\bigr)^2$ and $\sum_{i,j}G(i,j)^2=\sum_{p,p'}\beta_p\beta_{p'}\bigl(\sum_i\sigma_p(i)\sigma_{p'}(i)\bigr)^2$, by exchanging sums.
- **R15.** For an integer $m\ge1$, $\log m=\sum_pv_p(m)\log p$ over all primes, and the sum over any subset of the primes is at most $\log m$.
- **R16.** For an integer $m\ge1$, $\sum_{d\mid m}\Lambda(d)=\log m$, where $\Lambda\ge0$ is the von Mangoldt function. It is applied with $m=\gcd(a,b)$.
- **R17.** The Cauchy–Schwarz inequality, and $-\log(1-z)=\sum_{\nu\ge1}z^\nu/\nu$ for $|z|<1$.
- **R18.** Let $Y$ be finite and let $\Gamma(i)$, $i\in Y$, be sets of forbidden partners with $j\in\Gamma(i)\iff i\in\Gamma(j)$ and $|\Gamma(i)|\le g$. If every subset of $Y$ without forbidden pairs of distinct points has at most $g'$ elements, then $|Y|\le g'(g+1)$. The proof takes a maximal such subset and observes that it and its forbidden partners cover $Y$.

## Appendix B. Lean concordance

Here `res` is the file `Erdos126/Resolutions/Erdos126_132usd_25h.lean` of the repository (Repo) at commit `158bfe26a3c13309613fe997f6f622f4ef3a5c17`, and `res:n` is its line $n$. The file `Challenge.lean` of the same repository states the theorem and leaves its proof as the placeholder `sorry`. We usually omit Lean namespaces. Lean numbers the depths from $0$, so the depth $\ell$ of Section 4.3 is Lean's index plus $1$. In Lean the quotient $f(n)/\log n$ is a quotient of real numbers, and $\log n=0$ for $n\le1$, which plays no part in the limit.

### B.1 Statements

| Text | Declaration | Location |
|---|---|---|
| Main theorem, statement | `Erdos126.erdos_126`, proof left open | `Challenge.lean:55` |
| Main theorem, proof | the same theorem, proved | `res:3053` |
| The defining property of $f$ | `Erdos126.IsMaximalAddFactorsCard` | `Challenge.lean:43`; `res:13`; copy used by the proof, `res:48` |
| Limit theorem | `E126.extremal_tendsto` | `res:3039` |
| Reading of the quotient as real division | `real_division_exact`; the convention for $n\le1$ in the limit proof | `res:140`; `res:2965` |
| Definitions of Section 3 | laminar family with non-negative weights and nesting, `LaminarFamily`; two-coloured family, `OppositionFamily` | `res:368`, `res:410` |
| Proposition 1 | the one-prime family `E126.ArithmeticPrime126.family`; opposition identity `opposition_eq`; agreement bound `agreement_le` | `res:2653`, `res:2664`, `res:2679` |
| Proposition 1, construction | labels `label`; builder of two-coloured classes `build`; cutoff `maxDepth` | `res:2582`, `res:2194`, `res:2633` |
| Proposition 2 | the model `arithmeticModel`; total opposition `arithmeticModel_opposition`; signed bounds `arithmeticModel_signed_le`, `arithmeticModel_signed_neg`; conditional negativity `arithmeticModel_cnd` | `res:2827`, `res:2832`, `res:2848`, `res:2874`, `res:2888` |
| Proposition 2, analytic inputs | the kernel $\kappa$, `arithmetic_log_kernel`, and its conditional negativity; the logarithm of a sum, the gcd term and the term at $2$ | `res:775`, `res:780`, `res:645`, `res:757`, `res:730` |
| Observation of Section 5.5 | distinct colour vectors `Signature126.signature_injective`; $\lvert A\rvert\le2^s$, `card_le_two_pow_primeFactors_of_pos`; $n\le2^{f(n)}+1$, `maximal_card_bound` | `res:304`, `res:319`, `res:348` |
| Proposition 3 | energy bounds `unsigned_energy_bound_of_nonpos`, `unsigned_energy_bound`; diagonal witness `exists_diagonal_witness`; bound of the signed form by its diagonal `z_matrix_quad_le` | `res:1126`, `res:1151`, `res:902`, `res:979` |
| Proposition 4 | pruning `LaminarFamily.pruning`; exceptional set with $\lvert Z\rvert<t$; residual and chain bounds; excluded partners with $\lvert\Gamma(i)\rvert\le t$ | `res:1531`; `res:1477`, `res:1435`, `res:1384`, `res:1312` |
| Proposition 5 | diameter bound `totalOpposition_diameter_bound_of_offDiag`; intermediate point; at most one exception for each point and family; quasi-triangle inequality `cnd_triangle` | `res:1249`, `res:1195`, `res:1176`, `res:1010` |
| Proposition 6 | `card_le_four_mul` and its form on a finite subset; trace inequality | `res:1690`, `res:1795`, `res:1670` |
| Proposition 7 | `flat_independent_bound` | `res:1888` |
| Proposition 8 | capacity theorem `opposition_capacity`, which states $1024(s+1)^8$; integer count `count_budget`; error budget `error_budget`; signed approximation `signed_approx`; covering by a maximal independent set | `res:1983`, `res:1955`, `res:1942`, `res:1934`, `res:1822` |
| Proposition 9 | bound for positive sets `positive_card_bound`; removal of $0$; bound for $f$; limit step | `res:3021`, `res:2976`, `res:2994`, `res:2925` |
| R1 to R3 | prime support of the product; the minimum satisfies the definition, uniqueness, attainment; monotonicity of the prime count | `res:57`, `res:67`; `res:98`, `res:111`, `res:119`; `res:81` |
| R4 to R8 | nesting and smallest node; positive semidefiniteness; kernel identities; linearity; the kernel bound $U(i,j)\le U(i,i)$ and ultrametric inequality | `res:1285`, `res:852`; `res:939`, `res:957`, `res:1060`; `res:456`, `res:461`, `res:466`, `res:1088`; `res:1041`; `res:819`, `res:836` |
| R9 to R13 | valuation of a sum with unequal valuations; non-negative excesses; factoring out the common power; equal colours; unsigned entries by depth | `res:2382`, `res:2511`; `res:2493`, `res:2502`; `res:2413`, `res:2421`; `res:2542`; `res:2233` |
| R14 to R17 | sums of the entries of $G$; logarithm by factorisation; gcd divisor sum; Cauchy–Schwarz and logarithm series | `res:1604`, `res:1628`; `res:2752`, `res:2758`; `res:703`, `res:757`; `res:1674`–`res:1677`, `res:588` |
| R18 | covering by a maximal independent set | `res:1822` |

### B.2 Steps inside the proofs

| Step | Location |
|---|---|
| $\Pi(A)$ is non-zero because $a\ne b$ | `res:61` |
| The set of values in R2 is non-empty because of $\{0,\dots,n-1\}$ | `res:90`–`res:96` |
| Both halves of "greatest" for the minimum | `res:101`–`res:109` |
| Any $f$ with the defining property equals the minimum | `res:111`–`res:114` |
| Each $f(n)$ is attained by an $n$-element set | `res:119`–`res:123` |
| The opposition of a two-coloured family vanishes on the diagonal | `res:449` |
| $\kappa$ vanishes on the diagonal; the two agree there; no condition on the sums $2a$ | `res:791`; `res:2839`; `res:2837`–`res:2839` |
| Factorisations of the logarithms behind parts 1 and 2 of Proposition 2 | `res:2844`, `res:2870` |
| $0<\lvert a-b\rvert<a+b$ and the strict sign of $V$ | `res:2856`, `res:2881`–`res:2885` |
| Conditional negativity of $\kappa$ from positivity | `res:2895` |
| The two estimates at the end of the proof of Proposition 8; the conclusion $N\le1024(s+1)^8$ | `res:1967`–`res:1977`; `res:1958` |
| In the capacity proof: threshold and budgets; the independent-set bound and its use in covering; the call of `count_budget` | `res:1988`–`res:1989`, `res:2021`–`res:2031`; `res:2042`, `res:2054`, `res:2076`–`res:2077`; `res:2080` |
| $S$ as the set of primes dividing some $a+b$; the families built and passed to the capacity theorem | `res:3024`–`res:3030`; `res:3033`–`res:3036` |
| The hypothesis on $f$ is passed down to the point where it yields an extremal set | `res:3056`, `res:3041`, `res:3011`, `res:3000` |
| The inequality $n\le1024(f(n)+1)^8+1$ for every $n$ | `res:2998`, `res:3000`–`res:3003` |
| Deleting $0$; the number of primes does not increase; the $+1$ | `res:2981`; `res:2985`; `res:2989` |
| $f(n)\to\infty$; $\log n\le\log2048+8\log(f(n)+1)$ and the limit | `res:2928`–`res:2935`; `res:2949`–`res:2970` |

The version 2 verifier counted 60 theorems in the primary module outside the dependency closure of `Erdos126.erdos_126`. Of these, 36 were generated and 24 were hand-written. The latter include existence of a function with the defining property (`res:116`), monotonicity (`res:125`), the normalized two-shift identity `two_unit_equation` (`res:133`), and the classical colour bound cited in Section 5.5. See the count and method in [ROUND2.md](ROUND2.md).

### B.3 Other files of the repository

| Statement | Location |
|---|---|
| `Erdos126Kernel.signed_family_card_bound`, the counting theorem of Section 14.1 | `Erdos126_104usd_15h.lean:811` |
| Two-copy Hall matching and its specialization preserving a diagonal entry | `Erdos126_104usd_15h.lean:272`, line 352 |
| Signed budget $S\le sT$, scalar geometry and matching budget, and the final count | `Erdos126_104usd_15h.lean:739`, lines 442 and 493, lines 844–866 |
| $\lvert A\rvert\le3s^2+2$ for finite $A\subset\mathbb N$, and its use by that file's main theorem | `Erdos126_104usd_15h.lean:2235`; line 2340 |
| $\lvert A\rvert\le16+8s^3$ | `Erdos126_81usd_13h.lean:737` |
| $\lvert A\rvert\le65(s+1)^5$ | `Erdos126_133usd_17h.lean:1442` |
| `Erdos126.lean` and `Solution.lean` only import the module of `res` | `Erdos126.lean:1`, `Solution.lean:1` |

### B.4 Mathematical additions marked with a dagger

The dagger flags selected deductions, examples and alternative arguments. In Sections 4.4, 11.3, 13 and 14 it applies to the section as a whole. Appendix B.1 and B.2 identify the corresponding Lean declarations and proof steps for the main argument.

1. The bound $|I|\le324(s+1)^6$ and its consequences $|A|\le324(s+1)^6$ and $f(n)\ge((n-1)/324)^{1/6}-1$ (Abstract and Sections 2.2, 11.3 and 12). The Lean file proves the two estimates that give it and states the eighth power.
2. The explicit deduction $f(n)\gg n^{1/8}$ (Abstract and Sections 2.2 and 12), the values $f(0)=f(1)=f(2)=0$, and the remark that any polynomial bound gives the limit (Section 12).
3. The upper bound $f(n)\le\pi(2n-1)$ (Section 2.1) and the comparison of the bounds with $2^s$ (Section 2.2).
4. The worked examples (Sections 4.4 and 5.5) and the constant-weight comparison with obtuse vectors (Section 2.3).
5. The independence of the kernel from the cutoff, and the freedom in choosing the half-system (Section 4.5).
6. The scale invariance of Section 5.5, the integral representation mentioned in Section 5.4, and the proof of the Observation by kernels. The Lean file proves the Observation's statements by another argument.
7. The row-sum estimates and the rank requirement of the original Gram matrix (Sections 6–7). Also in Section 7, the strict bounds on $|Z|$ and $|\Gamma(i)|$, the diagonal case of the pruning proof, the sufficiency of $t\ge1$ and the chain length $N-2t+1$.
8. The sharpness of the constant $2$ and the remark on non-negative diagonals (Section 8).
9. The value $4s-2$, the role of the threshold $1/s$ and the case $B=0$ (Section 9).
10. The weaker conditions after Proposition 7 and the other thresholds of Section 11.3.
11. The case $s=0$ in the proof of Proposition 8.
12. The counterexample to R8 for sums of families (Appendix A).
13. The transfer of the sibling counting theorem to the families of this text, and the consequences $n\le3f(n)^2+2$ and $f(n)\gg n^{1/2}$ (Sections 2.2 and 14.1). The other files of the repository prove the bounds of Table B.3 for their own constructions.

## Appendix C. How this document was produced

### What was checked

1. The proof repository reports that [Comparator](https://github.com/leanprover/comparator) accepted the final Lean limit declaration against the challenge statement under the three allowed axioms. The challenge follows Formal Conjectures (FC126). The benchmark proves the affirmative side of that entry's equivalence with an answer placeholder. The explicit exponent appears within the proof file. [Pinned Lake manifest](https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/lake-manifest.json#L4-L13)
2. AI verifiers compiled the primary file with Lean 4.28.0 against Mathlib at commit `8f9d9cff6bd728b17a24e163c9402775d9e6a365` and found that `Erdos126.erdos_126` depends only on `propext`, `Classical.choice` and `Quot.sound`. They did not rerun Comparator.
3. AI reviewers checked the exposition by reading it against the Lean declarations and recomputing examples and side claims. Appendix B maps the prose to the source, and [ROUND2.md](ROUND2.md) records the final revision and statement comparison.

### The two revisions

The process that generated version 1 read the Lean sources at commit `158bfe26` and their Mathlib dependencies. It used Anthropic's Claude Sonnet 5.5 and Opus 5.5 through the Claude CLI. Its script compiled the primary module and ran `#print axioms Erdos126.erdos_126`. During the subsequent review, one verifier independently transcribed the construction of Proposition 1 from the exposition and from Lean and found the same nodes, weights and colours in 1,224 cases. The reviewers checked quotations from ET34 and E76 against page scans.

Claude Fable 5.2 produced version 2 from version 1, seven AI reviews and Louis P. Slothouber's instructions on credit, scope and release. The theorem and Propositions 1–9 kept their wording. The model recomputed the worked examples and compared the bounds with $2^s$. The source verification and first revision are recorded in [FACTCHECK.md](FACTCHECK.md) and [REVISION-LOG.md](REVISION-LOG.md). The final pass addressed seven reviews of version 2.

## Appendix D. Notation

| Symbol | Meaning |
|---|---|
| $\mathbb N$ | the non-negative integers |
| $\Pi(A)$, $\omega$ | product of $a+b$ over ordered pairs of distinct elements of $A$; number of distinct prime divisors |
| $f(n)$ | least $\omega(\Pi(A))$ over $n$-element $A\subset\mathbb N$ |
| $I$, $N$ | finite set of points; its size |
| $S$, $s$ | index set of the families, in the arithmetic model a set of primes; its size |
| $\mathcal E$, $w_E$ | the nodes of a laminar family; their weights |
| $\sigma$, $\vec\sigma(i)$ | colouring with values $\pm1$; the colour vector $(\sigma_p(i))_{p\in S}$ |
| $U$, $V$, $O$, $R$ | kernel, signed kernel, opposition, agreement; with a subscript $p$ for one family, without for the sum over $S$ |
| $v_p$, $u_p(a)$, $\varepsilon_p$ | $p$-adic valuation; $p$-free part; $1$ for $p=2$ and $0$ otherwise |
| $\gamma_p$, $\lambda_p$, $\mu_p$ | base; excess of the sum; excess of the difference |
| $\tau_{p,\ell}$, $Q_{p,\ell}(i)$, $H_p$ | label and class at depth $\ell$; depth cutoff |
| $\kappa(a,b)$ | $\log(a+b)-\log\gcd(a,b)-[v_2a=v_2b]\log2$ |
| $q$, $\Vert q\Vert$ | test vector indexed by $I$; its Euclidean norm |
| $L$ | an upper bound for $O$ in Proposition 3, the value of $O$ at one pair in Proposition 7, the maximum of $O$ in Proposition 8 |
| $M$, $t$ | energy constant; pruning threshold |
| $Z$, $\Gamma(i)$, $Y$ | exceptional points; excluded partners of $i$; the points outside $Z$ |
| $\beta_p$, $B$ | baseline of the family $p$; sum of the baselines |
| $r$, $\eta$ | flatness error of one family; sum of these errors |
| $T$, $\delta$ | a set of points, in Section 11 an independent one; bound for the oppositions inside $T$ |
| $G$, $\varphi$ | Gram matrix of the weighted sign vectors; the quadratic polynomial of Proposition 6 |
| $\ll$, $\gg$ | inequality up to a constant factor |

R1 to R18 are the fact labels in Appendix A.

## References

| Key | Work |
|---|---|
| AB26 | Tom Adamczewski, Thomas F. Bloom. *FrontierMath Erdős*. arXiv:2609.25050, 6 September 2026. [Appendix B](https://arxiv.org/html/2609.25050v1#A2). |
| Epoch26 | Tom Adamczewski and Greg Burnham. [Announcing FrontierMath Erdős](https://epoch.ai/latest/announcing-frontiermath-erdos). Epoch AI, 1 September 2026. |
| Repo | Lean proofs of Erdős problem 126. https://github.com/tadamcz/erdos126, commit 158bfe26a3c13309613fe997f6f622f4ef3a5c17. Lean 4.28.0. |
| EP126 | Thomas F. Bloom. *Erdős Problems*, problem #126. Deliberately unconsulted. |
| WikiAbout | Plasma AI. [About Erdős Problems](https://erdosproblems.ai/about). Operator's description of the independent wiki. |
| WikiClaim | Plasma AI's Erdős Problems wiki. [GPT-6 Astra square-root bound](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_03_adamczewski). Dated claim entry for 3 September 2026. |
| WikiDigest | Plasma AI's Erdős Problems wiki. [Adamczewski 2026 erdos126](https://erdosproblems.ai/wiki/library/arithmetic_functions/adamczewski_2026_erdos126). Source digest. |
| TwoCopy26 | *A Two-Copy Proof of Erdős Problem 126*. GPT-generated preliminary exposition, 2026. Title and attribution from WikiDigest. [PDF, unconsulted](https://www.erdosproblems.com/static/126-proof.pdf). |
| FC126 | Google DeepMind. Formal Conjectures, `FormalConjectures/ErdosProblems/126.lean`. https://github.com/google-deepmind/formal-conjectures, commit 488aade228ec37880b8fec178c173c07d279bb53. |
| ET34 | Paul Erdős, Paul Turán. *On a problem in the elementary theory of numbers*. American Mathematical Monthly 41, pp. 608–611, 1934. [Scan](https://www.renyi.hu/~p_erdos/1934-03.pdf). |
| E76 | P. Erdős. *Problems in number theory and combinatorics*. Proceedings of the 6th Manitoba Conference on Numerical Mathematics, pp. 35–58, 1976. [Scan](https://renyi.hu/~p_erdos/1977-28.pdf). |
| ES03 | Paul Erdős, János Surányi. *Topics in the Theory of Numbers*. Springer, 2003. Chapter 6, §§11–12, Theorem 7, pp. 191–192 (statement on p. 191). [Chapter](https://doi.org/10.1007/978-1-4613-0015-1_6). |
| FG26 | Erik Füredi, Katalin Gyarmati. *Erdős–Turán Theorem and Eulerian Integers*. arXiv:2602.07545, submitted 7 February 2026; the title page is dated October 2025. |
| GST86 | K. Győry, C. L. Stewart, R. Tijdeman. *On prime factors of sums of integers I*. Compositio Mathematica 59, pp. 81–88, 1986. |
| EST88 | P. Erdős, C. L. Stewart, R. Tijdeman. *Some diophantine equations with many solutions*. Compositio Mathematica 66, pp. 37–56, 1988. |
| Ev84 | J.-H. Evertse. *On equations in S-units and the Thue–Mahler equation*. Inventiones Mathematicae 75, pp. 561–584, 1984. |
| Ga71 | P. X. Gallagher. *A larger sieve*. Acta Arithmetica 18, pp. 77–81, 1971. |
| CE04 | Ernest S. Croot III, Christian Elsholtz. *On variants of the larger sieve*. Acta Mathematica Hungarica 103, pp. 243–254, 2004. |
| St | C. L. Stewart. *On prime factors of integers which are sums or shifted products*. In J.-M. De Koninck, A. Granville, F. Luca (eds.), Anatomy of Integers, CRM Proceedings and Lecture Notes 46, American Mathematical Society, pp. 275–287, 2008. |
| BJ15 | Rajendra Bhatia, Tanvi Jain. *Mean matrices and conditional negativity*. Electronic Journal of Linear Algebra 29, pp. 206–222. The [journal's article record](https://journals.uwyo.edu/index.php/ela/article/view/1495) dates it to 2015 and the PDF carries a March 2016 imprint. |
| BJ14 | Rajendra Bhatia, Tanvi Jain. *Positivity properties of the matrix $[(i+j)^{i+j}]$*. Archiv der Mathematik 103, pp. 279–283, 2014; arXiv:1803.04174, posted 2018. |
| Sch38 | I. J. Schoenberg. *Metric spaces and positive definite functions*. Transactions of the American Mathematical Society 44, pp. 522–536, 1938. |
| Hong08 | Shaofang Hong. *Infinite divisibility of Smith matrices*. arXiv:0808.3550; Acta Arithmetica 134, pp. 381–386, 2008. |
| BL93 | Keith Bourque, Steve Ligh. *Matrices associated with classes of arithmetical functions*. Journal of Number Theory 45 (3), pp. 367–376, 1993. [DOI](https://doi.org/10.1006/jnth.1993.1083). |
| MNST95 | J. J. McDonald, M. Neumann, H. Schneider, M. J. Tsatsomeros. *Inverse M-matrix inequalities and generalized ultrametric matrices*. Linear Algebra and its Applications 220, pp. 321–341, 1995. |
| Rankin 1955 | R. A. Rankin. *The closest packing of spherical caps in n dimensions*. Proceedings of the Glasgow Mathematical Association 2, pp. 139–144, 1955. |
| DGS77 | P. Delsarte, J. M. Goethals, J. J. Seidel. *Spherical codes and designs*. Geometriae Dedicata 6, pp. 363–388, 1977. [Scan](https://www.math.unipd.it/~alvise/PHD_2024/LEZIONI/SPHERE/PDF_SPHERE/DELSARTE%20Spherical%20codes%20and%20designs.pdf). |
| BDHSS15 | P. G. Boyvalenkov, P. D. Dragnev, D. P. Hardin, E. B. Saff, M. M. Stoyanova. *Universal lower bounds for potential energy of spherical codes*. arXiv:1503.07228, 2015. |
| Alon03 | Noga Alon. *Problems and results in extremal combinatorics, I*. Discrete Mathematics 273, pp. 31–53, 2003. |
| Alon09 | Noga Alon. *Perturbed identity matrices have high rank: proof and applications*. Combinatorics, Probability and Computing 18, pp. 3–15, 2009. |
| Balla23 | Igor Balla. *Small codes*. arXiv:2305.19047; Bulletin of the London Mathematical Society 56, pp. 1680–1686, 2024. |
| Rao19 | Anup Rao. *Lecture 2: More limits on codes*. Lecture notes, University of Washington, 2019. |

Section and result numbers for CE04, St, Hong08, Alon09, Alon03 and Balla23 follow preprints or author copies. See [FACTCHECK.md](FACTCHECK.md) for source locations.
