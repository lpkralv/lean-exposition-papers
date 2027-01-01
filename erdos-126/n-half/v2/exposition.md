# Erdős problem 126: at least √((n − 2)/3) distinct prime divisors among the pairwise sums of n distinct non-negative integers (n ≥ 2)

> **Exposition only.** The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Version 2, 27 November 2026.

> **About this document.** AI models drafted, reviewed and revised this exposition from a Lean proof. Lean has checked the formal proof (Section 13). The exposition has had AI review only. Louis P. Slothouber initiated this exposition and chose to release it as an example of automatic exposition written without reading the human accounts. Skipping those accounts was a deliberate condition of the method. Readers interested in the problem should read the human papers, starting with the benchmark paper cited below.

## Abstract

For a finite set A of non-negative integers, let ω(A) be the number of primes that divide a + b for some two distinct elements a, b of A, and let f(n) be the least value of ω(A) over sets with n elements.
Erdős and Turán proved in 1934 that f(n) is at least of order log n, and Erdős problem 126 asks whether f(n)/log n → ∞.
In 2026 the AI model GPT-6 Astra found a proof, written in Lean, of a stronger statement: card A ≤ 3·ω(A)² + 2 for every finite A, so that f(n) ≥ √((n − 2)/3) for n ≥ 2.
The proof strengthens the classical halving argument by weighting opposite residue classes at every prime power. Testing the resulting matrices with one sign vector per prime controls their total weight. A matching within each prime and a squared-distance estimate control their diagonals.

## Scope and credits

A pre-release version of GPT-6 Astra found the proof in an additional attempt on 2 September 2026 for the FrontierMath Erdős benchmark project [AB26, §§4.1–4.2; Repository, Provenance].
It is one of four Lean resolutions of Erdős problem 126 in the repository at commit 158bfe26 [Repository].
The four give lower bounds for f(n) of order n^c with c = 1/8, 1/2, 1/5 and 1/3.
The proof with exponent 1/8 is the repository's primary one.
This text concerns the proof with exponent 1/2, the file Erdos126/Resolutions/Erdos126_104usd_15h.lean.

Adamczewski and Bloom's benchmark paper, *FrontierMath Erdős*, states the square-root bound as Theorem 3 in Appendix B.3 with an unspecified constant. The explicit radical in this exposition comes from the Lean resolution. Appendix B.3 gives the background and lists the exponents of three proofs [AB26].
In the introduction to Appendix B, the authors describe the informal expositions as placeholders until "a more traditional paper, with full details and context, is prepared by human experts" [AB26, Appendix B].

The repository's AI-written README gives a brief account of each route [Repository, Proof account]. Epoch AI announced the benchmark on 1 September 2026 [Epoch26].

In his transcribed note of 3 September 2026, Thomas F. Bloom calls the earlier three-page AI-generated exposition of this proof, *A Two-Copy Proof of Erdős Problem 126*, a placeholder and invites a fuller write-up. He says he is working on his own informal exposition and is "convinced the proof can be made simpler" [Transcriptions].

The third-party transcription records a separate claim of the same square-root order registered by JohnVictor36 on 4 September 2026, with a written proof and Lean sources whose reported final bound card A ≤ 13r² applies to sets of more than two positive integers, where r counts the primes dividing their pairwise sums. The claimant asserts priority, and this exposition leaves priority undetermined and the separate proof unexamined [JohnVictor36].

## Introduction

A dagger † marks mathematical material without a counterpart in the Lean file. Appendix A gives the notation conventions.

### The problem and the result

Throughout, A is a finite set of non-negative integers.
Let 𝒫(A) be the set of primes dividing the product of a + b over all ordered pairs of distinct a, b in A, and let ω(A) be the number of elements of 𝒫(A).
Ordered pairs give the same primes as unordered pairs, so 𝒫(A) is the set of primes that divide at least one sum of two distinct elements of A.
If A has fewer than two elements the product is empty and ω(A) = 0.

For each n ≥ 0 let f(n) be the least value of ω(A) over the sets A of n non-negative integers.
Such sets exist for every n, so the least value exists, and it is the largest integer m such that ω(A) ≥ m for every set A of n non-negative integers.

Erdős and Turán proved in 1934 that f(n) is at least a constant times log n [ET34].
Erdős problem 126 asks whether f(n)/log n → ∞ [AB26, Appendix B.3]. Theorem 1 gives a square-root lower bound for f(n).

> **Theorem 1 (quadratic bound).** For every finite set A of non-negative integers,
>
> card A ≤ 3 · ω(A)² + 2,
>
> where ω(A) is the number of distinct primes dividing the product of a + b over all ordered pairs of distinct a, b in A.

> **Theorem 2 (Erdős problem 126).** Let f be such that for every n ≥ 0, f(n) is the largest integer m with ω(A) ≥ m for every set A of n non-negative integers. Then f(n)/log n → ∞ as n → ∞.

> **Corollary 3.** For every n ≥ 0, n ≤ 3·f(n)² + 2. Hence f(n) ≥ √((n − 2)/3) for all n ≥ 2.

Lean proves Theorems 1 and 2. Corollary 3 applies Theorem 1 to a set attaining f(n). Section 13 describes its verification.

† The set {1, …, n} gives an upper bound [ET34, §4; Erdős77, p. 36; AB26, Appendix B.3]. Every sum of two distinct elements is at most 2n − 1, so ω({1, …, n}) ≤ π(2n − 1), where π counts primes. Together,

√((n − 2)/3) ≤ f(n) ≤ π(2n − 1)  for n ≥ 2.

The prime number theorem gives π(2n − 1) ∼ 2n/log n. The lower bound gives f(n) ≫ √n.

### Earlier work

Erdős and Turán took up a question proposed orally by G. Grünwald and D. Lázár.
They proved that 3·2^{r−1} positive integers cannot have all their pairwise sums composed of r given primes, and they remarked that the largest possible number of such integers is probably O(r^{1+ε}) for every ε > 0, which they could not prove [ET34, pp. 608–609 and Thm I].
Their method is *halving*: for each odd prime, split the set according to residue classes x against −x and keep the larger half. Their proof treats 2 separately.
The sharper form, that 2^k + 1 positive integers force at least k + 1 primes, is proved in the book of Erdős and Surányi [ES03, Ch. 6, Thm 7, p. 191; see FG26, p. 2].

In his 1977 problem paper Erdős states the bound as log n / log 2, for the product that also includes the terms with a = b [Erdős77, p. 36].
With that same convention he writes that he and Turán always thought the bound very far from best possible, that it can probably be replaced by n^{1−ε} and perhaps even by n/log n, and that the choice a_i = i shows it cannot hold with (2 + ε)·n/log n. He also reports having found no counterexample to the lower bound (2 + o(1))·n/log n with that convention [Erdős77, p. 36, eqs. (1)–(2)].

Győry, Stewart and Tijdeman treated sums a + b between two finite sets of positive integers, each with at least two elements.
They proved a lower bound of the form c₀ log of the size of the larger set, with an effective positive constant c₀, using Evertse's bound for the number of solutions of unit equations [GST86, Thm 1 and Lemma 4; Evertse84].
Stewart and Tijdeman obtained an elementary but weaker bound [ST86, Thm 3].
For every ε > 0 and all sufficiently large integers k, Erdős, Stewart and Tijdeman construct sets A and B with card A = k and card B = 2 whose sums a + b involve at most (1/8 + ε)(log k)² log log k distinct primes [ESdT88, pp. 38–39 and Thm 1].
Thus the number of primes for sums between two sets cannot have a lower bound of order k^δ for any fixed δ > 0 when only the larger set has size k.

For dense subsets of {1, …, N}, sieve and circle-method results show that some sum has a large greatest prime factor, under hypotheses or with bounds that depend on N [Stewart, §4].
That is a different statistic from ω(A).

The lower bounds for f(n) that follow from the results above are of order log n at most (Section 12).
Theorem 1 gives a lower bound of order √n.
Erdős suggested n^{1−ε} and raised n/log n as a possibility, for the product including a = b, and the set {1, …, n} gives the upper bound of order n/log n.

## Overview of the argument

Take n ≥ 2 distinct positive integers a_i indexed by a finite set V. Let 𝒫 be a set of r primes containing every prime divisor of every sum a_i + a_j with i ≠ j. The claim is n ≤ 3r².

For each prime p, assign each index a sign s_p(i) = ±1 using the part of a_i prime to p, reduced modulo p (modulo 4 for p = 2). The same signs separate opposite residues at every level p^k when the residues differ (Section 1).

At each level, group the indices by residue up to sign. Keep a group as a block if both x and −x occur and x ≠ −x. For each p, add the indicator outer products 1_U 1_U^⊤ of its blocks U with weight log p, counting a set again each time it occurs at another level. This gives M_p, whose quadratic form is a sum of weighted squares. Blocks for a fixed prime are disjoint or nested (Section 2).

Split the entries of the M_p by colour. Let C(i,j) be the sum of M_p(i,j) over the primes where i and j have opposite signs, and R(i,j) the sum where their signs agree. Write S_C for the sum of the entries of C and T for the sum of the traces of the M_p. The same matrix C enters both estimates.

$$
S_C \le rT \qquad\text{and}\qquad nT \le 3rS_C.
$$

The sign test bounds the total S_C by r times the total trace. The matching bounds each prime's trace by 3/n times that same total. Each estimate sums over r primes. Since S_C > 0, combining them gives n·S_C ≤ 3r²·S_C and hence n ≤ 3r².

The arithmetic supplies two properties of C. The baseline matrix B counts the self-negative residue classes, where x = −x, that were omitted from the blocks. Off the diagonal, C + B equals log(a_i + a_j) and R + B is bounded by log |a_i − a_j|. Cancelling B gives R(i,j) < C(i,j), so S_C > 0 (Section 3). On the full matrix, start with the entries log(a_i + a_j), whose quadratic form is non-positive on zero-sum vectors, and subtract B and a non-negative diagonal correction. Both corrections have non-negative quadratic forms. Thus C is conditionally negative definite: z^⊤Cz ≤ 0 whenever Σ_i z_i = 0 (Section 4).

### The first inequality

Multiply the (i,j) entry of each M_p by s_p(i)s_p(j) and sum over p to obtain Q = R − C. Its quadratic form is non-negative, its trace is T, and its off-diagonal entries are negative.

Testing Q on s_p gives the sum μ_p of the entries of M_p plus the non-negative quadratic forms of the other signed matrices. The off-diagonal sign gives s^⊤Qs + 1^⊤Q1 ≤ 2 tr Q for every sign vector s. Thus μ_p ≤ 2T. Since Σ_p μ_p = 2S_C + 1^⊤Q1 ≥ 2S_C, summing gives S_C ≤ r·T (Section 5).

### The second inequality

For each p, match each diagonal entry M_p(i,i) to an equal off-diagonal entry M_p(i,η(i)). Choose η(i) in the smallest block containing i, with two copies of each possible partner available. An index in no block has a zero row and can use any other index. Hall's theorem gives a choice that uses each partner at most twice (Section 6). The inequality R(i,j) < C(i,j) gives M_p(i,η(i)) ≤ C(i,η(i)) whether the colours agree or differ.

Proposition 7 bounds the sum of the matched entries by 3·S_C/n for each prime. Summing the trace bounds over p gives n·T ≤ 3r·S_C.

† By Schoenberg's theorem, the entries of C are squared distances |φ_i − φ_j|². With the centroid at the origin, Σ_i |φ_i|² = S_C/(2n). Each matched entry is bounded by 2|φ_i|² + 2|φ_{η(i)}|². Each index occurs once as a source and at most twice as a partner, so the matched sum is at most 6·S_C/(2n) = 3·S_C/n. Section 7 derives this bound directly by testing C on centred vectors, as the Lean proof does.

### From the quadratic bound to the limit

Removing 0 from A and handling sets with at most one positive element gives Theorem 1 (Section 9). Theorem 2 follows from (log n)²/(n − 2) → 0 (Section 10).

† The two totals also have an arithmetic interpretation. For each row, form the product and the least common multiple of the reduced denominators of 2a_i/(a_i + a_j) over j ≠ i. Then S_C is the sum of the log products and T the sum of the log least common multiples (Section 12).

The running example in Sections 1–8 is a = (1, 8, 2).

## 1. One colour per prime

Fix a prime p.
For a positive integer a write u_p(a) = a / p^{v_p(a)} for its p-free part, where v_p(a) is the exponent of p in a.
Put d_p = p if p is odd and d_2 = 4.
The *colour* s_p(a) is +1 if the least non-negative residue of u_p(a) modulo d_p is smaller than d_p/2, and −1 otherwise.
For a family (a_i) write s_p(i) = s_p(a_i).
For k ≥ 1 write ρ_i for the residue of a_i in ℤ/p^kℤ (the prime and the level k are understood).
A residue ρ is *self-negative* if ρ = −ρ.

> **Proposition 1 (colour separation).** Let p be a prime.
>
> (a) If a, b are positive integers with s_p(a) = s_p(b), then v_p(a+b) ≤ v_p(2a).
>
> (b) Let (a_i), i in V, be positive integers, let k ≥ 1, and let i, j be in V with ρ_i = −ρ_j and ρ_i ≠ −ρ_i in ℤ/p^kℤ. Then s_p(i) ≠ s_p(j).

### One sign vector for all levels

The colour depends on the p-free part of a modulo p (modulo 4 when p = 2) and not on the level k.
So one colouring separates x from −x at all the moduli p^k simultaneously, and Proposition 5 can use a single sign vector per prime.
Proposition 5 sums over r sign vectors.

For odd p the colouring is the splitting in the Lemma of Erdős and Turán, who remove the full power of p, split by whether the residue modulo p is below or above p/2, and obtain v_p(a + a′) = min(v_p(a), v_p(a′)) for a, a′ in one class [ET34, pp. 609–610].
This proof keeps both classes and uses the odd part modulo 4 at p = 2.

† A heuristic remark, not a proved statement: if the sign were chosen separately for each pair (p, k), the argument of Section 5 would use one sign vector for each such pair, and its loss would be the number of pairs (p, k), which r does not control and which grows with the size of the elements.

### Self-negative residues and the prime 2

† At p = 2 the factor 2 in (a) is necessary. The numbers 1 and 5 have the same colour, and v_2(1 + 5) = 1 = v_2(2·1) while v_2(1) = 0.

† The condition ρ_i ≠ −ρ_i in (b) cannot be dropped. Take a_i = 1, a_j = 5, p = 2 and k = 1: the residues are opposite and self-negative, and both colours are +1.

In a self-negative class, the residue equals its negative. Section 3 counts these classes in B.

† The colours of two elements in one self-negative class are unrelated: modulo 2 the elements 1 and 3 share a class, and their colours at 2 are +1 and −1.

### Proof

(a) Suppose that v_p(a+b) > v_p(2a).
Since v_p(2a) ≥ v_p(a), we have v_p(a+b) > v_p(a), and for positive integers this forces v_p(a) = v_p(b). If the valuations differed, v_p(a+b) would equal the smaller one.
Call the common value τ, so that a + b = p^τ·(u_p(a) + u_p(b)).

If p is odd, v_p(a+b) ≥ τ + 1, so p divides u_p(a) + u_p(b).
If p = 2, then v_2(2a) = τ + 1, so v_2(a+b) ≥ τ + 2 and 4 divides u_2(a) + u_2(b).
The prime 2 needs the modulus 4 because modulo 2 a unit equals its own negative.

In both cases d_p divides u_p(a) + u_p(b): the residues of u_p(a) and u_p(b) modulo d_p are negatives of one another.
The residue of u_p(a) is not 0 modulo d_p, and it is not the midpoint d_p/2: for odd p the number d_p/2 is not an integer, and for d_p = 4 the p-free part is odd, hence not 2 modulo 4.
Therefore exactly one of the two residues lies below d_p/2, and s_p(a) ≠ s_p(b).
This contradicts the hypothesis.

(b) In ℤ/p^kℤ, ρ_i = −ρ_j holds exactly when p^k divides a_i + a_j, and ρ_i = −ρ_i exactly when p^k divides 2a_i.
So the conditions say that p^k divides a_i + a_j and does not divide 2a_i.
If s_p(i) = s_p(j), then (a) gives k ≤ v_p(a_i + a_j) ≤ v_p(2a_i), so p^k divides 2a_i, a contradiction.
∎

### The exponential bound

The colour vectors give the classical exponential bound, and the Lean file proves it before the main argument.
Let a and b be positive integers with the same colour at every prime dividing a + b.
By Proposition 1(a), v_p(a + b) ≤ v_p(2a) at each prime dividing a + b. At every other prime v_p(a + b) = 0. Thus a + b divides 2a and b ≤ a.
By symmetry a ≤ b, so a = b.

Now let A be a finite set of non-negative integers.
For distinct positive a, b in A every prime dividing a + b lies in 𝒫(A), so the map sending a positive element a of A to its vector of colours (s_p(a)), p in 𝒫(A), is injective.
Therefore A has at most 2^{ω(A)} positive elements, and card A ≤ 2^{ω(A)} + 1.

For positive integers this is n ≤ 2^r, the form of the bound in the book of Erdős and Surányi.
The exponential bound uses injectivity of the colour vectors. The quadratic bound counts the prime powers that separate each pair.

### † The colour vectors

Take a = (1, 8, 2), in this order.
The sums of two distinct elements are 9, 3 and 10, so 𝒫 = {2, 3, 5} and r = 3.
The colours are

s_2 = (+, +, +),  s_3 = (+, −, −),  s_5 = (+, −, +).

For instance, at p = 3 the 3-free parts 1, 8, 2 have residues 1, 2, 2 modulo 3, and only the first is below 3/2.
Proposition 1(b) can be read off: 9 divides 1 + 8 and not 2, and s_3 separates 1 from 8; 5 divides 8 + 2 and not 16, and s_5 separates 8 from 2.
The prime 2 divides 8 + 2 but also 2·8, so it imposes nothing on that pair.

## 2. Orbit blocks and the matrices M_p

Let G be an abelian group and let i ↦ ρ_i be a map from V to G.
Only the groups ℤ/p^kℤ, with ρ_i the residue of a_i, are used; parts (a) and (b) of the proposition below hold for any abelian group.
The *orbit* Ω(i) is the set of j in V with ρ_j = ρ_i or ρ_j = −ρ_i; it is a set of indices.
An orbit is *mixed* if it contains i, j with ρ_i = −ρ_j and ρ_i ≠ −ρ_i.
Let 𝓕 be the set of mixed orbits, each listed once; for G = ℤ/p^kℤ write 𝓕_{p,k}.
A sign function s on V *separates* ρ if s(i) ≠ s(j) whenever ρ_i = −ρ_j and ρ_i ≠ −ρ_i.
By Proposition 1(b) the colour s_p separates the residues modulo p^k for every k.

Fix a cut-off K and define

M_p = log p · Σ_{k=1}^{K} Σ_{U ∈ 𝓕_{p,k}} 1_U 1_U^⊤.

The members of the 𝓕_{p,k} are the *blocks* of p.
A block is counted with its level: a set of indices that is a mixed orbit at several levels k enters the sum once for each.
The cut-off K only makes the sum finite; Section 3 says how large it has to be.

Given signs s_p for each p in 𝒫, set

R(i,j) = Σ_{p : s_p(i) = s_p(j)} M_p(i,j),  C(i,j) = Σ_{p : s_p(i) ≠ s_p(j)} M_p(i,j).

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

### Mixed orbits and their matrices

† Take the residues of 1 and 2 modulo 3. The matrix recording whether each pair sums to 0 has diagonal entries 0 and off-diagonal entries 1. It has eigenvalue −1. The indicator outer product of the whole block has all entries 1 and quadratic form (z_1 + z_2)². The signs then sort same-residue and opposite-residue entries into R and C.

Every mixed orbit has at least two indices, as required for the matching in Section 6. Section 3 counts the self-negative classes in B. Equal-residue pairs in an orbit with no opposite side contribute nothing to the block sum, which accounts for the inequality in part (b).

### Proof

(a) Let U in 𝓕 be the orbit of some index.
All its members have residue x or −x for one x, and being mixed it contains members i, j with ρ_i = −ρ_j and ρ_i ≠ −ρ_i; hence x ≠ −x, every member has ρ ≠ −ρ, and i ≠ j.
Equality of residues up to sign is an equivalence relation, so distinct orbits are disjoint.

(b) Take i, j in a common U of 𝓕.
Then ρ_i = ρ_j or ρ_i = −ρ_j, and these exclude each other by (a).
If ρ_i = −ρ_j, then s(i) ≠ s(j) by separation.
If ρ_i = ρ_j, then, U being mixed, it contains an l with ρ_l = −ρ_i = −ρ_j; both s(i) and s(j) differ from s(l), and since there are only two colours, s(i) = s(j).
Hence inside a block, equal colour is the same as equal residue and different colour the same as opposite residue, and no member is self-negative.

At most one member of 𝓕 contains a given index i, namely Ω(i) when it is mixed.
If ρ_i = −ρ_j and ρ_i ≠ −ρ_i, then Ω(i) contains j and is mixed, and s(i) ≠ s(j), so this block and no other contributes to the first sum; otherwise no block contributes to it.
A block contributes to the second sum only if ρ_i = ρ_j ≠ −ρ_i, and at most one block does.

(c) Reduction ℤ/p^{k′}ℤ → ℤ/p^kℤ is a homomorphism taking the residue of a_i to its residue, so it preserves equality up to sign.
Hence the orbit of i at level k′ is contained in the orbit of i at level k.
If U in 𝓕_{p,k′} meets U′ in 𝓕_{p,k} in an index i, then U and U′ are the orbits of i at the two levels, so U ⊆ U′.

(d) Expanding, z^⊤(1_U 1_U^⊤)z = (Σ_{i ∈ U} z_i)², and the quadratic form of a finite sum of matrices is the sum of their forms.
∎

The proof of (c) does not use that the a_i are positive.

By (a) and (c) the blocks belonging to one prime p, over all levels, form a *laminar* family: any two are disjoint or nested.
Apply the matching in Section 6 to each prime separately. Blocks from different primes can cross.
Of (d), the later steps use the symmetry, the non-negativity of the entries and the inequality z^⊤M_p z ≥ 0.

### † Mixed orbits of {1, 8, 2}

For a = (1, 8, 2), any cut-off K ≥ 2 gives the same matrices; Section 3 fixes K = 4.

At p = 3 the residues modulo 3 are 1, 2, 2. Since 2 = −1, all three indices form one mixed orbit.
Modulo 9 the residues are 1, 8, 2. Since 8 = −1, {1, 8} is a mixed orbit, while the orbit of 2 is {2} alone and is not mixed.
Higher powers of 3 give no mixed orbit.
Naming indices by their elements, the blocks of 3 are {1, 8, 2} and {1, 8}, and

$$
M_3/\log 3 = \begin{bmatrix}
2 & 2 & 1 \\
2 & 2 & 1 \\
1 & 1 & 1
\end{bmatrix}
$$

The row and column order is 1, 8, 2.

At p = 5 the residues modulo 5 are 1, 3, 2, and 3 = −2, so {8, 2} is the only block: M_5 has the entry log 5 in the four positions indexed by 8 and 2, and zeros elsewhere.
At p = 2 no orbit is mixed at any level, so M_2 = 0: every class that contains two of the elements is self-negative.

The blocks of 3 are nested.
The block {8, 2} of 5 and the block {1, 8} of 3 overlap without nesting: laminarity fails across primes.

The colours s_3 = (+, −, −) and s_5 = (+, −, +) split the entries.
From M_3, the pairs (1, 8) and (1, 2) go to C and the pair (8, 2) goes to R; from M_5, the pair (8, 2) goes to C.
The diagonal always goes to R.
So

$$
C = \begin{bmatrix}
0 & 2\log 3 & \log 3 \\
2\log 3 & 0 & \log 5 \\
\log 3 & \log 5 & 0
\end{bmatrix}
$$

$$
R = \begin{bmatrix}
2\log 3 & 0 & 0 \\
0 & 2\log 3+\log 5 & \log 3 \\
0 & \log 3 & \log 3+\log 5
\end{bmatrix}
$$

The traces are tr M_3 = 5 log 3 and tr M_5 = 2 log 5, so T = 5 log 3 + 2 log 5 ≈ 8.71, and S_C = 6 log 3 + 2 log 5 ≈ 9.81.

## 3. Summing over the primes: sums, differences and R < C

Let the a_i, 𝒫, s_p, M_p, R and C be as above; in particular 𝒫 is finite. Define the *baseline* matrix

B(i,j) = Σ_{p ∈ 𝒫} log p · #{1 ≤ k ≤ K : ρ_i = ρ_j = −ρ_i in ℤ/p^kℤ}.

It counts, with weight log p, the levels at which a_i and a_j lie in one and the same self-negative class.
B records such a level whatever the colours of the two elements are.

> **Proposition 3.** Let the a_i (i in V) be distinct positive integers, let 𝒫 be a set of primes containing every prime factor of a_i + a_j for all i ≠ j, and let K ≥ v_p(a_i + a_j) for all p in 𝒫 and all i, j, including i = j. Then:
>
> (a) C(i,j) + B(i,j) = log(a_i + a_j) for i ≠ j;
>
> (b) R(i,j) + B(i,j) ≤ log |a_i − a_j| for i ≠ j;
>
> (c) C(i,i) = 0 and B(i,i) ≤ log(2a_i) for every i;
>
> (d) R(i,j) < C(i,j) for i ≠ j.

The condition on K is the one the Lean lemmas carry.
The proof uses it only for i ≠ j, in (a); the case i = j is never needed.
Any common upper bound for the valuations v_p(a_i + a_j) may serve as K.
If n ≥ 2 then a_i + a_j ≥ 3 for i ≠ j, so 𝒫 is non-empty and K ≥ 1.

### The sum over primes

After summing over all primes, (a), (b) and |a_i − a_j| < a_i + a_j give (d) by cancellation of B.
The link between primes and the size of an integer is the identity Σ_p v_p(m) log p = log m, and that identity needs all the primes of m.
For the sums a_i + a_j all primes are present in 𝒫, which gives the equality (a).
The difference |a_i − a_j| may have primes outside 𝒫, and then the sum over 𝒫 is smaller than log |a_i − a_j|, which is the direction (b) needs.

Gallagher's larger sieve applies the same identity, to the difference of each pair, before summing over pairs [Croot–Elsholtz, Thm 2 and p. 3]; Section 12 compares the two arguments.

### Proof

Apply Proposition 2(b) at each level k ≤ K with s = s_p, which separates by Proposition 1(b).
The cross-colour entry of M_p at (i,j) is log p times the number of k ≤ K with ρ_i = −ρ_j and ρ_i ≠ −ρ_i, and the same-colour entry is at most log p times the number of k ≤ K with ρ_i = ρ_j ≠ −ρ_i.

Three translations are used: in ℤ/p^kℤ, ρ_i = −ρ_j if and only if p^k divides a_i + a_j; ρ_i = −ρ_i if and only if p^k divides 2a_i; and ρ_i = ρ_j if and only if p^k divides |a_i − a_j|.

For the sums: if ρ_i = −ρ_i, then ρ_i = −ρ_j holds exactly when ρ_i = ρ_j.
Hence at each level

1{ρ_i = −ρ_j and ρ_i ≠ −ρ_i} + 1{ρ_i = ρ_j = −ρ_i} = 1{ρ_i = −ρ_j} = 1{p^k divides a_i + a_j}.

For the differences: the conditions ρ_i = ρ_j ≠ −ρ_i and ρ_i = ρ_j = −ρ_i exclude each other, so at each level

1{ρ_i = ρ_j and ρ_i ≠ −ρ_i} + 1{ρ_i = ρ_j = −ρ_i} = 1{ρ_i = ρ_j} = 1{p^k divides a_i − a_j}.

The first term bounds the same-colour entry of the level and the second is the baseline, so R + B counts each such level at most once.

Summing with weights log p over levels and primes gives, for all i, j,

C(i,j) + B(i,j) = Σ_{p ∈ 𝒫} log p · #{k ≤ K : p^k divides a_i + a_j},

R(i,j) + B(i,j) ≤ Σ_{p ∈ 𝒫} log p · #{k ≤ K : p^k divides |a_i − a_j|}  (a_i ≠ a_j).

For a prime p, an integer m ≥ 1 and K ≥ 0, the number of k with 1 ≤ k ≤ K and p^k dividing m is min(K, v_p(m)).
So for every finite set 𝒫 of primes

Σ_{p ∈ 𝒫} log p · #{1 ≤ k ≤ K : p^k divides m} ≤ log m,

with equality if 𝒫 contains all primes of m and K ≥ v_p(m) for all p in 𝒫; this is unique factorisation, log m = Σ_p v_p(m) log p.
Upper estimates need no condition on K, and exact identities need K at least the valuation.

(a) For m = a_i + a_j with i ≠ j, 𝒫 contains all primes of m and K ≥ v_p(m), so the right side is log m.

(b) Here only the upper bound is used, with m = |a_i − a_j|.
The prime factors of m need not lie in 𝒫, since 𝒫 is built from sums.

(c) C(i,i) = 0 because s_p(i) = s_p(i).
B(i,i) counts the k ≤ K with p^k dividing 2a_i, so B(i,i) ≤ log(2a_i) by the upper bound with m = 2a_i.
Again only an upper bound is available: 2a_i need not be a sum of two distinct elements, so its primes need not lie in 𝒫.

(d) By (b) and (a),

R(i,j) ≤ log |a_i − a_j| − B(i,j) < log(a_i + a_j) − B(i,j) = C(i,j).

Strictness needs the elements to be positive and distinct: |a_i − a_j| < a_i + a_j fails when one of them is 0, and a_i = a_j gives difference 0, which has no logarithm.
∎

### † The baseline matrix

For a = (1, 8, 2) the doubles 2a_i are 2, 16, 4, and the largest valuation in the hypothesis is v_2(16) = 4, so K = 4.
The only self-negative class containing two elements is the class of 8 and 2 modulo 2, so B(8,2) = log 2 and B(1,8) = B(1,2) = 0.
On the diagonal B(i,i) = log(2a_i), since 2 is the only prime of the doubles and it lies in 𝒫.

Part (a) reads 2 log 3 = log 9, log 3 = log 3 and log 5 + log 2 = log 10 for the three pairs.
Part (b) reads 0 ≤ log 7, 0 ≤ log 1 and log 3 + log 2 ≤ log 6.
Part (d) reads 0 < 2 log 3, 0 < log 3 and log 3 < log 5.
For the pair (8, 2), the level modulo 2 contributes log 2 to B because 8 and 2 have the same self-negative residue. Modulo 3 they have equal residues and 1 supplies the opposite residue, so the block contributes log 3 to R. Modulo 5 their residues are opposite and the block contributes log 5 to C. This gives log 10 = log 2 + log 5 and log 6 = log 2 + log 3 for the pair.

## 4. The cross matrix is conditionally negative definite

A real V × V matrix M is *conditionally negative definite* if z^⊤Mz ≤ 0 for every real z with Σ_i z_i = 0.

> **Proposition 4.**
>
> (a) If ξ_i is a real number in (−1, 1) for all i in V, then Σ_{i,j} z_i z_j log(1 − ξ_i ξ_j) ≤ 0 for every real vector z.
>
> (b) If all a_i > 0 are real, then the matrix log(a_i + a_j) is conditionally negative definite.
>
> (c) The baseline matrix B is positive semidefinite.
>
> (d) Under the hypotheses of Proposition 3, C is conditionally negative definite.

### The log-sum kernel

Section 3 proved R < C by comparing the sum and difference for each pair. To bound the matched entries, we also need conditional negative definiteness of C. We start with the matrix whose entries are log(a_i + a_j).

That log((c + d)/2) is a conditionally negative definite kernel in positive numbers c, d is known [Sra, proof of Lemma 3.4], and Bhatia and Jain use an analogous rank-one power-series argument for a related matrix [BJ16, §2.5].

† There is also a one-line proof of (b) from Frullani's integral. Since log x = ∫_0^∞ (e^{−t} − e^{−tx}) dt/t for x > 0, a vector z with Σ z_i = 0 gives

Σ_{i,j} z_i z_j log(a_i + a_j) = −∫_0^∞ (Σ_i z_i e^{−t a_i})² dt/t ≤ 0.

Conditional negative definiteness concerns a square matrix on one index set, and R < C compares a_i + a_j with a_i − a_j for the same pair.
The two-set examples discussed under "Earlier work" rule out a polynomial lower bound in the size of the larger set when the smaller set has size two [ESdT88, pp. 38–39].

### Subtracting the baseline

Write L for the matrix with entries L(i,j) = log(a_i + a_j), and Δ for the diagonal matrix with entries Δ(i,i) = log(2a_i) − B(i,i).
Parts (a) and (c) of Proposition 3 say that

C = L − B − Δ,

with Δ(i,i) ≥ 0: off the diagonal this is part (a), and on the diagonal it is C(i,i) = 0 together with L(i,i) = log(2a_i).
B and Δ are positive semidefinite, so subtracting them from the conditionally negative definite matrix L keeps that property.
The diagonal correction Δ is needed because the identity C + B = L holds only off the diagonal; the primes of 2a_i need not lie in 𝒫.

### Proof

(a) Expand −log(1 − θ) = Σ_{ν ≥ 1} θ^ν / ν with θ = ξ_i ξ_j; the series converges because |ξ_i ξ_j| < 1.
For each ν the matrix with entries (ξ_i ξ_j)^ν / ν has rank at most one and a non-negative quadratic form, so that

−Σ_{i,j} z_i z_j log(1 − ξ_i ξ_j) = Σ_{ν ≥ 1} (Σ_i z_i ξ_i^ν)² / ν ≥ 0.

This holds for every real vector z.

(b) Put ξ_i = (a_i − 1)/(a_i + 1).
Since a_i > 0, we have |ξ_i| < 1; at a = 0 one would have ξ = −1, where the series for log(1 − ξ²) diverges.
Since 1 − ξ_i ξ_j = 2(a_i + a_j) / ((a_i + 1)(a_j + 1)),

log(a_i + a_j) = log(a_i + 1) + log(a_j + 1) − log 2 + log(1 − ξ_i ξ_j).

The first three terms depend on i alone, on j alone, or on neither, so they vanish against weights z_i z_j with Σ z_i = 0.
The last term is handled by (a).

(c) For one prime and one level, the matrix with entries 1{ρ_i = ρ_j = −ρ_i} has quadratic form Σ_x (Σ_{i : ρ_i = x} z_i)², the outer sum running over the self-negative classes x.
B is a combination of these matrices with non-negative coefficients.

(d) Let Σ z_i = 0.
Off the diagonal, C + B = L by Proposition 3(a); an equality is needed there because the weights z_i z_j have either sign.
On the diagonal, C(i,i) = 0 and B(i,i) ≤ log(2a_i) = L(i,i) by Proposition 3(c); an inequality suffices there because the weights z_i² are non-negative.
Therefore

z^⊤Cz + z^⊤Bz ≤ Σ_{i,j} z_i z_j log(a_i + a_j) ≤ 0,

by (b), and z^⊤Bz ≥ 0 by (c).
∎

Part (d) does not use that the a_i are distinct; it uses the other hypotheses of Proposition 3.

### † Testing the cross matrix

For a = (1, 8, 2) the diagonal correction Δ vanishes, and C = L − B exactly.
The cross-colour contribution C_3 of p = 3 is

$$
C_3/\log 3 = \begin{bmatrix}
0 & 2 & 1 \\
2 & 0 & 0 \\
1 & 0 & 0
\end{bmatrix}
$$

The zero-sum vector z = (−1, −2, 3) gives z^⊤C_3 z = 2 log 3 > 0, so C_3 fails conditional negative definiteness.
The full matrix C gives z^⊤Cz = 2 log 3 − 12 log 5 < 0 on the same vector.
So neither R < C nor conditional negative definiteness holds prime by prime; both are properties of the sum.

## 5. The first inequality: S_C ≤ r·T

> **Proposition 5.** Let V be a finite set, 𝒫 a finite set with r elements, and for each p in 𝒫 let M_p be a real V × V matrix with z^⊤M_p z ≥ 0 for all real z, and s_p a function from V to {+1, −1}. Define R and C as in Section 2 and suppose R(i,j) < C(i,j) for all i ≠ j. Then
>
> S_C = Σ_{i,j} C(i,j) ≤ r · T,  where T = Σ_{p ∈ 𝒫} tr M_p.

The proposition is linear algebra: no integers appear in it.

### Testing with the colour vectors

The combinatorial use of the colours is the baseline of Section 1: distinct elements have distinct colour vectors, so n ≤ 2^r.

† The same conclusion can be read off the matrices of Proposition 8, whose entries are non-negative: R < C and R ≥ 0 give C(i,j) > 0 for i ≠ j, so some p has s_p(i) ≠ s_p(j). This uses R ≥ 0, which Proposition 5 in its generality does not assume.

That argument asks only whether C(i,j) is positive.
Proposition 5 uses how large it is: it evaluates each colour vector s_p in a quadratic form built from all the primes at once.

Define the twisted matrices

Q_p(i,j) = s_p(i) s_p(j) M_p(i,j)  and  Q = Σ_p Q_p.

Since s_p(i)s_p(j) is +1 or −1 according as the colours agree, Q = R − C.
The identity that drives the proof is

s_p^⊤ Q_p s_p = 1^⊤ M_p 1,

because s_p(i)² = 1: twisting by the colours and then testing on the same colours returns the total mass of M_p.
A bound for s_p^⊤Q s_p in terms of the trace of Q therefore bounds each mass by a multiple of T, with no factor n.
Positive semidefiniteness of M_p alone would give only 1^⊤M_p 1 ≤ n·tr M_p, which is useless here (Section 11.5).

† In the setting of Proposition 8 there is a picture. Let v_i be the vector with one coordinate for each block U of each p, equal to √w · s_p(i) · 1_U(i), where w is the weight of the block. Then ⟨v_i, v_j⟩ = Q(i,j), so the v_i are pairwise obtuse, and Σ_i |v_i|² = T. The sign lemma below says that such vectors satisfy |Σ_i ε_i v_i|² ≤ 2 Σ_i |v_i|² for every choice of signs ε_i. With ε = s_p, the coordinates belonging to p alone contribute 1^⊤M_p 1.

### A sign lemma

Let M be a real V × V matrix with M(i,j) ≤ 0 for i ≠ j, let s take values ±1, and let 1 be the all-ones vector.
Then

s^⊤Ms + 1^⊤M1 ≤ 2 tr M.

Indeed the left side is Σ_{i,j} (s(i)s(j) + 1) M(i,j).
Each weight s(i)s(j) + 1 is 0 or 2 and never negative, so the non-positive off-diagonal terms can be dropped, and the diagonal weights are 2.
Under the sign hypothesis alone, the term 1^⊤M1 is necessary (Section 11.4). In the application to Q, positive semidefiniteness gives 1^⊤Q1 ≥ 0.

### Proof of Proposition 5

With Q_p and Q as above, z^⊤Q_p z = (s_p ∘ z)^⊤ M_p (s_p ∘ z) ≥ 0, where ∘ is the entrywise product.
Hence Q has a non-negative quadratic form.
Its trace is T, since s_p(i)² = 1.
Since Q = R − C, we have Q(i,j) < 0 for i ≠ j.

Put μ_p = 1^⊤M_p 1.
Entrywise Σ_p M_p = R + C = 2C + Q, so

Σ_p μ_p = 2S_C + 1^⊤Q1 ≥ 2S_C.

On the other side, μ_p = s_p^⊤ Q_p s_p ≤ s_p^⊤ Q s_p, because the other matrices Q_q have non-negative quadratic forms.
By the sign lemma, μ_p ≤ 2T − 1^⊤Q1 ≤ 2T.
Summing over p gives Σ_p μ_p ≤ 2rT.
Hence S_C ≤ rT.
∎

† Keeping the term 1^⊤Q1 in both estimates gives 2S_C + (r + 1)·1^⊤Q1 ≤ 2rT.

### † Evaluating the signed matrix

For a = (1, 8, 2),

$$
Q = R - C = \begin{bmatrix}
2\log 3 & -2\log 3 & -\log 3 \\
-2\log 3 & 2\log 3+\log 5 & \log 3-\log 5 \\
-\log 3 & \log 3-\log 5 & \log 3+\log 5
\end{bmatrix}
$$

Its off-diagonal entries are negative and its trace is T.
The masses are μ_3 = 13 log 3, μ_5 = 4 log 5 and μ_2 = 0, and 1^⊤Q1 = log 3.
Testing Q on s_3 = (+, −, −) gives s_3^⊤Q s_3 = 13 log 3 = μ_3, and the bound μ_3 ≤ 2T − 1^⊤Q1 reads 13 log 3 ≤ 9 log 3 + 4 log 5, that is 14.28 ≤ 16.33.
The sum of the masses is 13 log 3 + 4 log 5 = 2S_C + log 3.
The inequality itself reads S_C ≈ 9.81 ≤ r·T ≈ 26.14.

## 6. A matching that uses each partner at most twice

> **Proposition 6.** Let V have at least two elements, let (U_t), t in J, be a finite family of subsets of V, each with at least two elements, any two disjoint or nested, let w_t be real weights, and let M = Σ_t w_t 1_{U_t} 1_{U_t}^⊤. Then there is an injective map H from V to V × {1, 2}, written H(i) = (η(i), λ_i), such that for every i
>
> η(i) ≠ i  and  M(i, η(i)) = M(i, i).

### Choosing partners

The standing assumption that V is finite lets us use finite Hall’s theorem. Each index has two copies available for use as a partner.

To compare M_p(i,i) with C, the proof first finds an equal off-diagonal entry.
The partner η(i) is chosen inside the smallest block containing i.
By laminarity every block containing i then contains the partner too, so M(i, η(i)) = M(i,i), block by block.

Blocks need at least two elements so that a partner different from i exists.
A singleton block {i} would put weight on M(i,i) that no off-diagonal entry matches.

The construction needs the blocks to be nested or disjoint, and so it is carried out for one prime at a time.
A single matching for the sum can fail (Section 11.6).

The second coordinate λ_i selects one of the partner’s two copies.
Injectivity of H means that each index is the partner of at most two others.

### † The partners at p = 3

For a = (1, 8, 2) and p = 3 the smallest block of 1 and of 8 is {1, 8}, and that of 2 is {1, 8, 2}.
Since M_3(1,2) < M_3(1,1) and M_3(8,2) < M_3(8,8), the indices 1 and 8 must be each other's partners.
The index 2 must also take its partner in {1, 8}.
Three indices share two partners, so one of 1 and 8 is used twice.
With two copies, both 8 and 2 can choose 1.

### Proof

If some block contains i, let W_i be one of smallest size among the blocks containing i.
A block U_t containing i is not disjoint from W_i, so one contains the other; if U_t ⊆ W_i then minimality forces U_t = W_i.
So W_i ⊆ U_t in all cases.
If no block contains i, take W_i = V: then M(i,i) = 0 = M(i,j) for every j, so any partner will do, and a second element exists because V has at least two; adding V keeps the family of sets W_i laminar.
Thus i lies in W_i, W_i has at least two elements, and the sets W_i are pairwise disjoint or nested.

Let the candidates of i be the pairs in (W_i ∖ {i}) × {1, 2}.
Hall's theorem says that finite sets Γ_i (i in V) admit distinct representatives if and only if every set X of indices satisfies card ∪_{i ∈ X} Γ_i ≥ card X [Hall35].
To check this condition for the candidate sets, let X be a set of indices, Y the union of the sets W_i ∖ {i} over i in X, and Z = X ∖ Y, the sources in X that no source in X can choose as a partner.
Each source in Z accounts for at most one extra slot at a different partner in Y. To see this, two distinct i, j in Z have disjoint sets W_i, W_j. If W_i ⊆ W_j then i lies in W_j ∖ {j}, so i lies in Y, which is false.
Choosing one element γ(i) in W_i ∖ {i} for each i in Z therefore defines an injective map from Z to Y, so card Z ≤ card Y.
Hence card X = card Z + card(X ∩ Y) ≤ 2 card Y, which is the number of candidates available to X.

Hall's theorem gives an injective H with H(i) a candidate of i.
Finally, a block containing i contains W_i and hence η(i); a block not containing i contributes to neither M(i,i) nor M(i, η(i)).
∎

## 7. Matched entries of a conditionally negative definite matrix

> **Proposition 7.** Let V have n ≥ 1 elements and let C be a symmetric, conditionally negative definite V × V matrix with zero diagonal. Put S_C = Σ_{i,j} C(i,j).
>
> (a) There are numbers h_i ≥ 0 (i in V) with n² C(i,j) ≤ h_i + h_j for all i, j, and Σ_i h_i = n·S_C.
>
> (b) If H is an injective map from V to V × {1, 2}, with first component η, and D_i are real numbers with D_i ≤ C(i, η(i)), then n · Σ_i D_i ≤ 3 S_C.

### Bounds on the matched sum

The entries C(i, η(i)) are n entries of C in distinct positions.
For a matrix with non-negative entries their sum is at most S_C. This can be an equality when all other entries are zero (Section 11.8).
In the proof of Proposition 8 that would give tr M_p ≤ S_C, hence T ≤ r·S_C, and together with S_C ≤ r·T only r ≥ 1.
Part (b) improves the bound on the matched sum to 3·S_C/n.

### † Squared distances

A theorem of Schoenberg says that a symmetric matrix with zero diagonal and non-negative entries is conditionally negative definite if and only if it is a matrix of squared Euclidean distances, C(i,j) = |φ_i − φ_j|² for some points φ_i [Schoenberg35; BJ16, p. 207].
A symmetric conditionally negative definite matrix with zero diagonal has non-negative entries, as the test vector δ_i − δ_j shows, so the theorem applies to the matrix C of the proposition.

Place the centroid of the points at the origin.
Then 2n·Σ_j C(i,j) − S_C = 2n²|φ_i|², so the numbers h_i of the proof below are 2n²|φ_i|², and the inequality of (a) is |φ_i − φ_j|² ≤ 2|φ_i|² + 2|φ_j|².
The total of the |φ_i|² is S_C/(2n).
In matrix terms, with P = I − 1 1^⊤/n the centred Gram matrix of the points is −PCP/2, and its diagonal entries are h_i/(2n²).
A sum of entries C(i, η(i)) in which every point is used a bounded number of times is therefore at most a constant times S_C/n.

The proof below tests C on centred vectors, as in Lean.

### Proof

Let δ_i be the i-th unit vector, and set

h_i = 2n Σ_j C(i,j) − S_C.

(a) The vector nδ_i − 1 has entry sum zero, and, by symmetry and C(i,i) = 0, its quadratic form equals −h_i; hence h_i ≥ 0.
The vector n(δ_i + δ_j) − 2·1 has entry sum zero, and its quadratic form equals

2n² C(i,j) − 4n (Σ_l C(i,l) + Σ_l C(j,l)) + 4 S_C ≤ 0,

which rearranges to n² C(i,j) ≤ h_i + h_j.
Summing the definition over i gives Σ_i h_i = 2n S_C − n S_C = n S_C.

(b) By (a),

n² Σ_i D_i ≤ Σ_i (h_i + h_{η(i)}) = Σ_i h_i + Σ_i h_{η(i)}.

Each element is a target at most twice and all h_i are non-negative, so Σ_i h_{η(i)} ≤ 2 Σ_i h_i.
The constant 3 is thus 1 + 2: one from the sources and two from the targets.
Hence n² Σ_i D_i ≤ 3 n S_C, and we divide by n.
∎

The zero diagonal of C removes the terms C(i,i) and C(j,j) from the expanded quadratic forms.
That is one reason the argument is run on the cross matrix and not on the matrix log(a_i + a_j), whose diagonal is log(2a_i).
The other is that S_C ≤ r·T is proved for C, and nothing in the proof bounds the total of the logarithmic matrix by the traces.

### † The row sums of C

For a = (1, 8, 2) the row sums of C are 3 log 3, 2 log 3 + log 5 and log 3 + log 5, so

h = (12 log 3 − 2 log 5, 6 log 3 + 4 log 5, 4 log 5) ≈ (9.96, 13.03, 6.44),

with sum 3·S_C.
For the pair (1, 8), part (a) reads 9 · 2 log 3 ≤ 18 log 3 + 2 log 5.

## 8. The abstract bound n ≤ 3r²

> **Proposition 8.** Let V be a finite set with n ≥ 2 elements and 𝒫 a finite set with r elements. For each p in 𝒫 let there be finitely many blocks U ⊆ V with weights w ≥ 0, each block with at least two elements, any two blocks *of the same p* disjoint or nested; let M_p = Σ w·1_U 1_U^⊤ be the corresponding matrix, and let s_p be a function from V to {+1, −1}. Form R and C as in Section 2. Suppose that C is conditionally negative definite and that R(i,j) < C(i,j) for all i ≠ j. Then n ≤ 3r².

Here 𝒫 is any finite set of labels, and no integers a_i are present.
The same set U may occur as a block several times, with several weights; in the arithmetic application it occurs once for each level at which it is a mixed orbit.

### Proof

Each M_p is symmetric, has non-negative entries and is positive semidefinite by Proposition 2(d).
Hence C is symmetric, has non-negative entries and zero diagonal.

Since n ≥ 2 there are i ≠ j, and C(i,j) > R(i,j) ≥ 0; as all entries of C are non-negative, S_C > 0.

Proposition 5 gives S_C ≤ r·T.

Now fix p.
Proposition 6 applied to the blocks of p gives H with M_p(i,i) = M_p(i, η(i)) and η(i) ≠ i.
For i ≠ j we have M_p(i,j) ≤ C(i,j): if the colours of i and j under p differ, M_p(i,j) is one of the non-negative summands of C(i,j); if they agree, M_p(i,j) ≤ R(i,j) < C(i,j).
So M_p(i,i) ≤ C(i, η(i)), and Proposition 7(b) with D_i = M_p(i,i) gives

n · tr M_p ≤ 3 S_C.

Summing over the r values of p gives n·T ≤ 3r·S_C.

Combining the two inequalities,

n · S_C ≤ n · r · T = r · (n · T) ≤ 3r² · S_C,

and S_C > 0 may be cancelled.
∎

### Why the bound is uniform in the integers

Both colour cases are needed in the proof because the matching says nothing about the colour of the partner: M_p(i, η(i)) need not be one of the cross terms.

The hypothesis R < C is used three times: for S_C > 0, for the sign of the off-diagonal entries of Q in Proposition 5, and for M_p(i, η(i)) ≤ C(i, η(i)).

† The second and third uses need only R ≤ C. The first is there to give S_C > 0, and Section 11.9 shows that S_C > 0, not strictness, is the condition that cannot be dropped.

The matrices and the cutoff K depend on the integers. The estimates use the sign of C − R, and the terms log(a_i + 1) + log(a_j + 1) cancel in the zero-sum quadratic form.
The final inequality n·S_C ≤ 3r²·S_C is homogeneous in S_C, which is divided out.

The exponent 2 comes from two factors of r: the r sign vectors in S_C ≤ r·T, and the r separate matchings in n·T ≤ 3r·S_C.

### † Combining the two estimates

For a = (1, 8, 2) we have n = 3 and r = 3.
The second inequality, prime by prime, reads n·tr M_3 = 15 log 3 ≈ 16.48 and n·tr M_5 = 6 log 5 ≈ 9.66, both at most 3·S_C ≈ 29.43.
Summed, n·T ≈ 26.14 ≤ 3r·S_C ≈ 88.29.
With S_C ≈ 9.81 ≤ r·T ≈ 26.14 from Section 5, the chain is 3·S_C ≤ 27·S_C, and the conclusion is 3 ≤ 27.

## 9. Proof of Theorem 1

The element 0 has to be removed before Sections 1 to 8 apply, for three reasons: R < C comes from |a_i − a_j| < a_i + a_j, which becomes an equality if one of the two is 0; the diagonal bound for B compares with log(2a_i); and the logarithmic matrix of Proposition 4 requires a_i > 0.

### Proof

Let 𝒫 = 𝒫(A) and r = ω(A), and let A⁺ = A ∖ {0}, so that card A ≤ card A⁺ + 1.

Suppose first that card A⁺ ≥ 2, and apply the previous sections with V = A⁺, a_i = i and n = card A⁺.
Every prime factor of a sum of two distinct elements of A⁺ lies in 𝒫.
Let K be the largest v_p(a_i + a_j) over p in 𝒫 and all i, j, including i = j.
For p in 𝒫 take as blocks the mixed orbits modulo p^k, 1 ≤ k ≤ K, each with weight log p ≥ 0, and as signs the colours s_p.
The blocks have at least two elements and, for fixed p, are laminar (Proposition 2(a), (c)).
C is conditionally negative definite by Proposition 4(d), and R < C by Proposition 3(d).
Proposition 8 gives card A⁺ ≤ 3r², hence card A ≤ 3r² + 1.

Suppose now that card A⁺ ≤ 1.
Then card A ≤ 2 ≤ 3r² + 2.
∎

The set 𝒫 is the set of primes of the product over all of A, including the sums with 0.
Sections 1 to 8 need only the primes of sums of distinct non-zero elements, so 𝒫 may be larger than necessary; a larger 𝒫 is allowed in Proposition 3.

† The second case forces the "+2". For A = {0, 1} the product of the sums is 1, so ω(A) = 0 while card A = 2, and the bound with "+1" would be false.

## 10. Proof of Theorem 2 and Corollary 3

Theorem 2 states that f(n)/log n → ∞, where f(n) is the largest integer m with ω(A) ≥ m for every set A of n non-negative integers.

For n = 0 and n = 1 there are no pairs of distinct elements, so f(n) = 0.
The quotient f(n)/log n is of interest only for n ≥ 2, and these two values play no part in the limit.

### Proof

For each n there are sets of n non-negative integers, so the values ω(A) over such sets have a smallest element.
That smallest value is a lower bound for all ω(A), and no larger integer is, so it is the largest m in the statement.
Hence f exists, is unique, and for every n some set A of n elements has ω(A) = f(n).

Apply Theorem 1 to such a set: n ≤ 3 f(n)² + 2.
This is the first assertion of Corollary 3, and for n ≥ 2 it gives f(n) ≥ √((n − 2)/3), since f(n) ≥ 0.

Now let β be any real number.
Since (log n)²/(n − 2) → 0 as n → ∞, there is n_0 ≥ 3 such that 3 (β log n)² < n − 2 for all n ≥ n_0.
For such n,

3 (β log n)² < n − 2 ≤ 3 f(n)²,

and since f(n) ≥ 0 this gives β log n ≤ f(n).
As log n > 0, we conclude f(n)/log n ≥ β for all n ≥ n_0.
∎

## 11. † Obstructions to simplifying the proof

### 11.1 Whole orbits, not the divisibility matrix

The matrix with entries 1{ρ_i = −ρ_j} records directly whether p^k divides a_i + a_j.
On two classes x ≠ −x it has zero diagonal blocks and all-ones off-diagonal blocks, and so it has a negative eigenvalue.
The p-part of log(a_i + a_j) is a non-negative combination of such matrices over the levels and can fail to be positive semidefinite in the same way: for a = (1, 2) and p = 3 it is log 3 times the matrix [[0, 1], [1, 0]], with eigenvalue −log 3.
The argument of Proposition 5 does not apply to it.
Twisting the indicator of a whole mixed block U by a separating colouring gives a square instead: with U_+ and U_− the two residue classes in U and ζ_+, ζ_− the sums of z_i over them, the twisted form is (Σ_{i ∈ U} s(i) z_i)² = (ζ_+ − ζ_−)² ≥ 0.

### 11.2 Prime by prime

The two properties of the sum can fail for an individual prime. For a = (1, 8, 2) and p = 3 (Sections 3 and 4), R_3(8,2) = log 3 > 0 = C_3(8,2), and z = (−1, −2, 3) gives z^⊤C_3 z = 2 log 3 > 0.

### 11.3 Conditional negative definiteness

Without conditional negative definiteness, the remaining hypotheses still give n ≤ 2^r. Indeed, if two indices have the same r signs, their cross entry is zero, contradicting 0 ≤ R(i,j) < C(i,j). The following example attains 2^r, so those hypotheses alone give no polynomial bound in r.
For r ≥ 1, let V = {0,1}^r, write i[p] for the p-th coordinate of i, and let 𝒫 = {1, …, r}; here p is only a label.
For the label p let the blocks be the sets of vectors with a fixed prefix of length p − 1, each of weight 2^p.
They have size 2^{r−p+1} ≥ 2 and form a partition.
Let s_p(i) = (−1)^{i[p]}.
If i ≠ j first differ in position σ, then C(i,j) = 2^σ and R(i,j) = 2^σ − 2 < C(i,j).

For every r ≥ 1 the construction satisfies all the other hypotheses of Proposition 8. For r ≥ 3, C fails to be conditionally negative definite. The vector z_i = (−1)^{i[1]} has entry sum zero and z^⊤Cz = (r − 2)·4^r > 0.
For r = 1, C gives the squared distances of two points a distance √2 apart. For r = 2 it gives the squared distances of (±1, 0) and (0, ±1), with each fixed first bit assigned to one axis. Hence C is conditionally negative definite in both cases.
The conclusion fails from r = 8 on, where n = 2^r exceeds 3r²: 256 > 192.

Here S_C = r·4^r and T = 2^r(2^{r+1} − 2), so S_C ≤ r·T still holds, but n·T = 4^r(2^{r+1} − 2) exceeds 3r·S_C = 3r²·4^r from r = 6 on.

### 11.4 The compensating term in the sign lemma

The sign condition alone does not give s^⊤Ms ≤ 2 tr M.
For the 2 × 2 matrix with zero diagonal and off-diagonal entries −1, and s = (1, −1), the left side is 2 and the right side is 0.
The term 1^⊤M1 = −2 restores the inequality.

### 11.5 Positive semidefiniteness alone

A positive semidefinite matrix satisfies 1^⊤M_p 1 ≤ n·tr M_p.
With this in place of the sign argument one gets 2S_C ≤ Σ_p μ_p ≤ n·T.
Combined with n·T ≤ 3r·S_C this says 2 ≤ 3r, which carries no information on n.
The twist by the colours removes the factor n: it bounds each mass μ_p by 2T.

### 11.6 One matching for all primes

Blocks from different primes can cross, so Proposition 6 need not apply to their sum.
For a = (1, 2, 3) the element 2 lies in the block {1, 2} of p = 3 and in the block {2, 3} of p = 5, and Σ_p M_p(2,2) = log 15 equals neither Σ_p M_p(2,1) = log 3 nor Σ_p M_p(2,3) = log 5.
The running example behaves the same way: for the element 8, Σ_p M_p(8,8) = log 45, while Σ_p M_p(8,1) = log 9 and Σ_p M_p(8,2) = log 15.

A single matching for the summed matrix would give n·T ≤ 6·S_C, because the matched entry of Σ_p M_p is R + C < 2C. Proposition 7(b) applies to half the summed diagonal, and S_C ≤ r·T then gives n ≤ 6r. Neither bound holds for every arithmetic input. For A = {1, …, 9} one has r = 7 and n·T ≈ 843.9 > 775.6 ≈ 6·S_C. On {1, …, n}, r = π(2n − 1) is of order n/log n, so n ≤ c·r fails for every fixed c when n is large.

Even when a common matching does exist, the abstract hypotheses do not give n·T ≤ 3·S_C by this argument. Take two vertices and two labels, each with the whole set as its single block. Give one label weight 1 and opposite signs and the other weight 0.9 and equal signs. Swapping the vertices matches both diagonals. The cross matrix has off-diagonal entries 1 and is conditionally negative definite, and R(1,2) = 0.9 < 1. Here n·T = 7.6 and 3·S_C = 6.

The smaller constants fail as universal arithmetic bounds too. On {1, …, 5}, r = 4 and n·T ≈ 121.4 > 88.1 ≈ 3·S_C. On {1, …, 1000}, r = π(1999) = 303 and 3r = 909 < 1000.

### 11.7 Two copies of each partner

One use per partner can be impossible.
At p = 3, the running example requires one partner to be used twice. The indices 1 and 8 must be each other's partners, and 2 must also take its partner in {1, 8} (Section 6).

### 11.8 The matched sum without conditional negative definiteness

For a general symmetric non-negative matrix with zero diagonal, the matched sum can be all of S_C.
Take six points in three disjoint pairs, with C(i,j) = 1 if i and j form a pair and 0 otherwise, and let η(i) be the other point of the pair of i.
Then S_C = 6 and Σ_i C(i, η(i)) = 6, so n·Σ_i C(i, η(i)) = 36 > 18 = 3·S_C.
This matrix is not conditionally negative definite.

### 11.9 Strictness, positivity of S_C, and n ≥ 2

With R ≤ C in place of R < C, Proposition 8 fails: matrices that are all zero satisfy the other hypotheses for every n, so the conclusion fails once n > 3r².
What the proof needs is R ≤ C off the diagonal together with S_C > 0.
Strict inequality at every pair is not necessary for that.
Take two vertices and two labels, each label with the whole set as its single block of weight 1; give the first label the signs (+, +) and the second (+, −).
Then R(1,2) = C(1,2) = 1, the matrix C is conditionally negative definite, and S_C = 2 > 0.
In the arithmetic setting the strict inequality guarantees S_C > 0.

The assumption n ≥ 2 is also necessary: for n = 1 and r = 0 the remaining hypotheses hold vacuously, but 1 ≤ 0 is false.

## 12. Comparison with earlier methods

### Halving and unit equations

The proof gives a bound that is polynomial in the number of primes and uniform in the size of the elements, and it uses no unit equations, linear forms in logarithms or subspace theorem.
Two earlier arguments are also uniform in the size of the elements.

One is halving, which for positive integers gives n ≤ 2^r, that is r ≥ log₂ n (Section 1).

† The other is the argument of Győry, Stewart and Tijdeman, applied here to a single set. Fix two distinct elements b_1, b_2 of A. Each further element a gives a solution (a + b_1, a + b_2) of a unit equation with difference b_1 − b_2, and Evertse's theorem bounds the number of solutions by 3·7^{2r+3} [GST86, Lemma 4 and §3; Evertse84]. So n − 2 ≤ 3·7^{2r+3}, that is r ≥ c·log n − O(1) with c = 1/(2 log 7) ≈ 0.257.

Both bounds are exponential in r, because every prime costs a constant factor in the size of the set.
Each therefore gives a lower bound for f(n) of order log n only.
The larger-sieve inequalities, in contrast, carry the logarithm of the size of the elements [Croot–Elsholtz, Thm 2; Stewart, Lemma 2].

### The larger sieve

Gallagher's larger sieve [Gallagher71], in the form given by Croot and Elsholtz, also counts coincidences of residue classes modulo prime powers with weight log p, and also compares them, pair by pair, with the logarithm of an integer [Croot–Elsholtz, Thm 2 and pp. 3–4].
For two distinct elements a, a′ of a set contained in a translate of {1, …, N} it uses

Σ_{p^k divides a − a′} log p = log |a − a′| < log N.

Brady places sieves of this kind in a semidefinite framework [Brady, §§3, 5].

Both proofs weight prime powers by log p. The larger sieve bounds differences using the length of the interval. Here the pairwise comparison gives R < C, and conditional negative definiteness supplies the second estimate. The resulting prime-count bound is uniform in the sizes of the integers.

### † Slack

For a = (1, 2) the first inequality S_C ≤ r·T is an equality.
For {1, …, n} with n = 5, 10, 20, 40, 80, the ratios S_C/(r·T) are approximately 0.302, 0.171, 0.145, 0.093 and 0.066, respectively. On these inputs n·T/(r·S_C) lies between approximately 0.88 and 1.03, within a factor of about three of saturating the upper bound of 3. On these inputs the first inequality has more slack than the second, and n·T is comparable to r·S_C.

The proof of Proposition 5 discards the non-negative number 1^⊤Q1 (Section 5), and the bounds in the Introduction leave the order of f(n) between √n and n/log n.
These calculations leave the sharpness of Proposition 8 for abstract block systems unresolved.

### † The product and least common multiple

Under the hypotheses of Proposition 3, with n ≥ 2, for i ≠ j put d_ij = (a_i + a_j)/gcd(a_i + a_j, 2a_i). It is the reduced denominator of 2a_i/(a_i + a_j) and is symmetric in i and j.

A level k contributes to B(i,j) exactly when p^k divides both a_i + a_j and 2a_i. All the prime factors of this gcd lie in 𝒫, and K includes their valuations. Hence B(i,j) = log gcd(a_i + a_j, 2a_i) and C(i,j) = log d_ij by Proposition 3(a).

At a fixed prime p, index i belongs to a mixed block at level k exactly when some j ≠ i satisfies v_p(2a_i) < k ≤ v_p(a_i + a_j). The union of these intervals has length max_{j ≠ i} v_p(d_ij), including length zero if they are all empty. Thus M_p(i,i) = log p · max_{j ≠ i} v_p(d_ij). The diagonal counts and the formula for C give

$$
T = \sum_i \log \operatorname{lcm}_{j\ne i} d_{ij}, \qquad S_C = \sum_i \log \prod_{j\ne i} d_{ij}.
$$

Take geometric means over i of the row products and row least common multiples. The geometric mean of the products is at most the r-th power of the geometric mean of the least common multiples. The latter is at most the (3r/n)-th power of the former. These inequalities follow by averaging the logarithms and exponentiating.

Proposition 4 and Schoenberg's theorem also give a distance interpretation. For distinct positive integers a_i, the numbers √(log d_ij) are the mutual distances of points in a Euclidean space.

### The other three proofs

The repository holds three more AI proofs of the same Lean statement, with exponents 1/8, 1/3 and 1/5.
In the README's account, the primary proof (exponent 1/8) uses weighted laminar opposition families, a signed Gram kernel with strictly negative off-diagonal entries and a conditionally negative semidefinite opposition kernel [Repository, Proof account].
For a finite set A of positive integers its bound is card A ≤ 1024(s + 1)^8, where s is the number of distinct primes that divide a + b for some distinct a, b in A. Lean counts the prime factors of the product of a + b over all ordered pairs of distinct elements of A [Repository, primary resolution].
The README also describes the 1/3 route in terms of the reduced denominator of 2a/(a + b), which is the d_ij above [Repository, Proof account]. The benchmark paper lists three proofs. The README also reports an initial assessment grouping the four resolutions into three arguments [AB26, Appendix B.3; Repository, Proof account].

## 13. Formal verification

### The file

The proof is the file Erdos126/Resolutions/Erdos126_104usd_15h.lean of the repository github.com/tadamcz/erdos126 at commit 158bfe26.
The repository pins Lean 4.28.0 and Mathlib at revision 8f9d9cff6bd728b17a24e163c9402775d9e6a365.

### The statement

In Lean, erdos_126 asserts that f(n)/log n tends to infinity for every function f on the natural numbers with the extremal property of Theorem 2.
It takes the extremal property as a hypothesis on f and does not define f.
The same file proves that the minimum of ω(A) over n-element sets has the property, that the property determines f, and that the minimum is attained; it also proves that the statement is equivalent to the limit for that explicit minimum function.
The statement matches the one in Challenge.lean, where the proof is left open. In Formal Conjectures the same assertion appears on the right-hand side of an answer(sorry) equivalence [FC, commit 488aade2].
Sets are finite sets of natural numbers, so 0 is allowed, and the product runs over ordered pairs of distinct elements.

### Which proof the repository checks

This file is an alternate resolution.
The repository's Solution.lean imports a different file, Erdos126_132usd_25h.lean, the primary proof with exponent 1/8.
The README records that Comparator verified the original submissions for the four resolutions in this repository [Repository, Provenance and Edits relative to the benchmark output; AB26, §3.3].
The repository's Comparator configuration names Solution.lean as the solution module, so its check of the limit statement uses the primary proof [Repository, comparator.json and Solution.lean].

### What was checked for this file

AI reviewers independently compiled the pinned file with Lean 4.28.0 and Mathlib.
It compiles with no error and no warning, and contains no sorry, axiom or native_decide.
For erdos_126, for the quadratic bound (Theorem 1) and for the abstract bound (Proposition 8), Lean reports dependence on the three standard axioms propext, Classical.choice and Quot.sound and on nothing else.
One reviewer confirmed that the file is identical to the repository's at the commit above; another recorded its SHA-256 as ba31945640818123ed07983c8eb51b60cb70897d626b03d73d88aa5504f8916d.
The two-element set {0, 1} disproves the stronger version of Theorem 1 with "+ 1" in place of "+ 2" (Section 9).

### Lean declarations and supplemental material

Propositions 1 to 8, Theorem 1 and Theorem 2 correspond to declarations of the file, listed in Appendix B.
The inequality n ≤ 3·f(n)² + 2 of Corollary 3 follows from the Lean theorem for Theorem 1 and the Lean lemma that the minimum is attained. An AI reviewer compiled that deduction separately, with the same three axioms. The exposition gives its square-root form and marks supplemental mathematics with †.
The reviewers recomputed the numerical examples of version 1, by script and by hand; nobody has checked by machine that the prose of this text matches the Lean proofs, beyond the name-and-line check described in Appendix B.

Four of the Mathlib theorems called directly in the file are Hall's theorem, the power series of the logarithm, the factorisation of log m, and the limit (log n)²/(n − 2) → 0.

## 14. How this text was produced

The drafting process read the Lean file and the older literature. The revision checked the credits against the benchmark paper, the pinned README and the third-party transcription.

AI reviewers recomputed the examples in Section 11. An AI reviewer derived the closed forms and tested them on 300 random sets, and another reproduced them on 400 random sets. Section 12 gives numerical ratios for the five stated inputs.

[REVISION-LOG.md](REVISION-LOG.md) records the first revision, and [ROUND2.md](ROUND2.md) records the final edits. [FACTCHECK.md](FACTCHECK.md) gives the earlier source locators and access limits. In the final pass the original problem page and short PDF could not be retrieved through the web tool. The claims about those postings use the third-party transcription and catalogue.

### Reporting errors

Please report errors in the `erdos-126` folder of the [Lean exposition results repository](../../../README.md) or by email to [lpslot@me.com](mailto:lpslot@me.com).

## 15. Conclusion

Testing the signed matrices gives S_C ≤ r·T. Matching within each prime and using conditional negative definiteness gives n·T ≤ 3r·S_C. Together these give n ≤ 3r² for a set of at least two distinct positive integers, uniformly in their sizes. Removing 0 and treating sets with at most one positive integer gives card A ≤ 3·ω(A)² + 2.

## Appendix A. Notation

Numbered propositions, Theorems 1 and 2, and their proofs follow the Lean file, and Appendix B lists the Lean declaration behind each of them.
A dagger † at the head of a paragraph, or on a heading, marks mathematical material that has no counterpart in the Lean file: examples, alternative derivations, heuristics and pictures.
Statements about earlier work rest on the cited sources and carry no dagger.

The natural logarithm is log and the binary logarithm is log₂.
For a statement E, 1{E} is 1 if E holds and 0 otherwise.
For a set U of indices, 1_U is its indicator vector, and 1 alone is the all-ones vector.
The letter n denotes the size of the set under discussion.

Symbols used in one proof only are defined where they occur.

| Symbol | Meaning |
|---|---|
| A, A⁺ | a finite set of non-negative integers; A with 0 removed |
| 𝒫(A), ω(A) | the set of primes dividing some a + b with a ≠ b in A; its number of elements |
| f(n) | the least value of ω(A) over sets of n non-negative integers |
| V, n | finite index set; its number of elements |
| i, j, l | elements of V |
| a_i | the positive integer attached to the index i |
| 𝒫, r | a finite set of primes (in Propositions 5 and 8, of labels); its number of elements |
| p, q | members of 𝒫 |
| v_p(m) | exponent of p in the integer m |
| u_p(a) | p-free part of a |
| d_p | colour modulus: p for odd p, 4 for p = 2 |
| s_p | colour of the prime p, with values +1 and −1 |
| k, K | level (the modulus is p^k); cut-off for the levels |
| ρ_i | residue of a_i in ℤ/p^kℤ |
| Ω(i) | orbit of i: the indices with residue ρ_i or −ρ_i |
| 𝓕_{p,k} | set of mixed orbits modulo p^k; its members, over all k, are the blocks of p |
| 1_U, 1 | indicator vector of the set U; all-ones vector |
| 1{E} | 1 if the statement E holds, 0 otherwise |
| M_p | matrix of the prime p: log p times the sum of 1_U 1_U^⊤ over its blocks |
| R, C | same-colour and cross-colour parts of the sum of the M_p |
| B | baseline matrix (self-negative levels) |
| S_C, T | sum of all entries of C; sum of the traces of the M_p |
| Q_p, Q | colour-twisted matrices; Q = R − C |
| μ_p | sum of all entries of M_p |
| z | real test vector on V |
| δ_i | i-th unit vector |
| H, η(i) | the matching of Proposition 6; the partner of i |
| h_i | the non-negative numbers of Proposition 7 |
| † | marks material with no counterpart in the Lean file |

## Appendix B. Concordance with the Lean file

The Lean file is Erdos126/Resolutions/Erdos126_104usd_15h.lean in the repository github.com/tadamcz/erdos126 at commit 158bfe26.
Each entry below gives a declaration and, after the comma, its one-based line in that file.

The file has 186 definitions, lemmas and theorems.
This appendix names 87 of them; the rest are auxiliary.
A reviewer checked the 65 name-and-line pairs of version 1 against the file by script, and the pairs below were checked the same way in revision.

Three conventions differ between the text and the file.
The file's level index k runs from 0 to K − 1 and stands for the modulus p^{k+1}, so it is the level k + 1 of the text.
A block in the file is a pair of a level and a set of indices, which is how the same set can count once for each level.
And the file writes P A for ω(A) and S for the finite set 𝒫 of primes.

In the repository, Challenge.lean states the theorem at line 55 (Erdos126.erdos_126) and the extremal property at line 43 (Erdos126.IsMaximalAddFactorsCard), with the proof at line 57 left as sorry.
A reviewer found these statements identical to lines 2337–2338 and 13–17 of the file.

| Item of the text | Lean declarations and lines |
|---|---|
| Theorem 2 | Erdos126.erdos_126, 2337. Steps: Erdos126Limit.tendsto_of_quadratic, 2315; Erdos126Limit.uniformBound_of_quadratic, 2287; Erdos126Reduction.tendsto_of_uniformBound, 1879 |
| The function f | the extremal property: Erdos126.IsMaximalAddFactorsCard, 13 (repeated as Erdos126Reduction.IsMaximalAddFactorsCard, 1758); ω(A): Erdos126Reduction.P, 1754; the minimum function: Erdos126Reduction.extremal, 1786; it has the property: Erdos126Reduction.extremal_spec, 1803; the property determines f: Erdos126Reduction.spec_unique, 1811 and Erdos126Reduction.existsUnique_spec, 1819; attainment: Erdos126Reduction.attained, 1825; equivalence with the limit for the minimum function: Erdos126Reduction.conjecture_iff_extremal_tendsto, 1940 |
| Theorem 1 | Erdos126Arithmetic.quadraticBound, 2235; for distinct positive integers: Erdos126Arithmetic.card_le_three_sq, 2215; the cut-off K: Erdos126PrimeLog.exists_factorization_cutoff, 1489; primes of sums lie in 𝒫(A): Erdos126PrimeCode.prime_mem_sumProduct, 175 |
| Corollary 3 | no declaration; it is Erdos126Arithmetic.quadraticBound applied to a set given by Erdos126Reduction.attained |
| Proposition 1 | the colour: Erdos126PrimeCode.primeColor, 42; (a) Erdos126PrimeCode.factorization_sum_le_of_color_eq, 107; (b) Erdos126PrimeFamily.color_separation, 1551; equal valuations: Erdos126PrimeCode.factorization_eq_of_lt_sum, 65 |
| Exponential baseline (Section 1) | Erdos126PrimeCode.sum_dvd_twice_of_colors_eq, 142; Erdos126PrimeCode.eq_of_colors_eq, 153; Erdos126PrimeCode.code_injective, 188; Erdos126PrimeCode.card_erase_zero_le, 202; Erdos126PrimeCode.card_le_two_pow_primeFactors_card_add_one, 210. None of these is used by erdos_126 |
| Proposition 2 | orbits and mixed orbits: Erdos126Orbit.orbit, 897; Erdos126Orbit.family, 905. (a) Erdos126Orbit.card_two_le_of_mem_family, 997; Erdos126Orbit.nonself_of_mem_family, 1006; Erdos126Orbit.family_disjoint_or_eq, 1020. (b) Erdos126Orbit.orbit_mem_family_of_opposite, 1027; Erdos126Orbit.sum_cross_entries, 1127; Erdos126Orbit.sum_same_entries_le, 1149; one block per index: Erdos126Orbit.sum_members_eq, 1094; the equivalence relation: Erdos126Orbit.mem_orbit_symm, 920; Erdos126Orbit.orbit_eq_of_mem, 928. (c) Erdos126PrimeFamily.family_disjoint_or_subset, 1598; Erdos126PrimeFamily.nodes_laminar, 1613. (d) and the matrices M_p: Erdos126PrimeFamily.nodes, 1572; Erdos126PrimeFamily.kernel, 1576; Erdos126PrimeFamily.kernel_eq_sum, 1632; Erdos126Kernel.qform_familyKernel, 540; Erdos126Kernel.familyKernel_nonneg, 562; Erdos126Kernel.familyKernel_symm, 573; Erdos126Kernel.familyKernel_psd, 579; linearity of the quadratic form: Erdos126Kernel.qform_sum, 527 |
| Proposition 3 | the matrices: Erdos126Arithmetic.C, 1981; Erdos126Arithmetic.R, 1986; Erdos126Arithmetic.B, 1991. (a) Erdos126Arithmetic.C_add_B_eq_log, 2122, through Erdos126Arithmetic.C_add_B_eq_sum, 2109; (b) Erdos126Arithmetic.R_add_B_le_log_dist, 2145; (c) Erdos126Arithmetic.B_diag_le, 2133; Erdos126Kernel.crossKernel_diag, 659; (d) Erdos126Arithmetic.R_lt_C, 2194. Entries of one prime: Erdos126PrimeFamily.kernel_cross_eq, 1651; Erdos126PrimeFamily.kernel_same_le, 1682; the level identity: Erdos126Arithmetic.cross_add_baselineLevel, 2007. Residue translations: Erdos126PrimeFamily.residue_eq_neg_iff_dvd, 1532; Erdos126PrimeFamily.residue_eq_self_neg_iff_dvd_twice, 1538; Erdos126Arithmetic.residue_eq_iff_dvd_dist, 1995. Counting: Erdos126PrimeLog.countPowers_eq_min, 1414; Erdos126PrimeLog.sum_log_count_le, 1464; Erdos126PrimeLog.sum_log_count_eq, 1476 |
| Proposition 4 | the definition: Erdos126Kernel.CND, 245; (a) Erdos126Log.log_one_sub_mul_nonpos, 1314; (b) Erdos126Log.log_add_cnd, 1361, with the identity for log(a_i + a_j): Erdos126Log.log_add_mobius, 1298; (c) Erdos126Arithmetic.B_psd, 2102, through Erdos126Orbit.equality_kernel_eq_sum_sq, 1179; (d) Erdos126Arithmetic.C_cnd, 2162 |
| Proposition 5 and the sign lemma | Erdos126Kernel.signed_budget, 739; the sign lemma: Erdos126Kernel.qform_sign_bound, 714; twisting: Erdos126Kernel.qform_twist, 599; the mass identity: Erdos126Kernel.kernel_mass_split, 631 |
| Proposition 6 | Erdos126Kernel.familyKernel_matching, 352; smallest blocks: Erdos126Kernel.exists_minimal_support, 325; Hall's condition: Erdos126Kernel.laminar_two_copy_matching, 272 |
| Proposition 7 | (a) Erdos126Kernel.cnd_geometry, 442; (b) Erdos126Kernel.cnd_matching_budget, 493; the two test vectors: Erdos126Kernel.qform_affine, 413; targets used at most twice: Erdos126Kernel.sum_fst_le_two_sum, 478 |
| Proposition 8 | Erdos126Kernel.signed_family_card_bound, 811; S_C > 0: Erdos126Kernel.crossKernel_total_pos, 695; M_p(i,j) ≤ C(i,j): Erdos126Kernel.kernel_le_cross_offdiag, 676; blocks of the application: Erdos126PrimeFamily.nodes_card_two_le, 1584 |
| Calls to Mathlib | Hall's theorem at line 319; the power series of the logarithm at line 1329; the factorisation of log m at line 1450; the limit (log n)²/(n − 2) → 0 at line 2294 |

## References

- [AB26] T. Adamczewski, T. F. Bloom. *FrontierMath Erdős*. arXiv:2609.25050v1, 6 September 2026. https://arxiv.org/html/2609.25050v1
- [BJ16] R. Bhatia, T. Jain. *Mean matrices and conditional negativity*. Electronic Journal of Linear Algebra 29, 206–222, 2016. https://journals.uwyo.edu/index.php/ela/article/download/1495/1495/
- [Brady] Zarathustra Brady. *A semidefinite framework for the sieve*. arXiv:2112.02722, 2021. https://arxiv.org/pdf/2112.02722
- [Croot–Elsholtz] Ernest S. Croot III, Christian Elsholtz. *On variants of the larger sieve*. Acta Mathematica Hungarica 103, 243–254, 2004. Pinpoints refer to the preprint dated 29 September 2003, https://ecroot.math.gatech.edu/gallagher.pdf
- [Epoch26] Epoch AI. Announcement of the FrontierMath Erdős benchmark, 1 September 2026. https://epoch.ai/latest/announcing-frontiermath-erdos
- [Erdős77] P. Erdős. *Problems in number theory and combinatorics*. Proceedings of the Sixth Manitoba Conference on Numerical Mathematics (Winnipeg, 1976), Congressus Numerantium 18, Utilitas Mathematica, 35–58, 1977. https://renyi.hu/~p_erdos/1977-28.pdf
- [ES03] P. Erdős, J. Surányi. *Topics in the Theory of Numbers*. Translated by B. Guiduli. Springer, 2003. Chapter 6, Theorem 7, p. 191. https://doi.org/10.1007/978-1-4613-0015-1_6
- [ESdT88] P. Erdős, C. L. Stewart, R. Tijdeman. *Some diophantine equations with many solutions*. Compositio Mathematica 66(1), 37–56, 1988. https://www.numdam.org/item/CM_1988__66_1_37_0.pdf
- [ET34] Paul Erdős, Paul Turán. *On a problem in the elementary theory of numbers*. The American Mathematical Monthly 41, 608–611, 1934. https://www.renyi.hu/~p_erdos/1934-03.pdf
- [Evertse84] J.-H. Evertse. *On equations in S-units and the Thue–Mahler equation*. Inventiones Mathematicae 75, 561–584, 1984. https://doi.org/10.1007/BF01388644
- [FC] Formal Conjectures, FormalConjectures/ErdosProblems/126.lean, commit 488aade2. https://github.com/google-deepmind/formal-conjectures/blob/488aade228ec37880b8fec178c173c07d279bb53/FormalConjectures/ErdosProblems/126.lean
- [FG26] Erik Füredi, Katalin Gyarmati. *Erdős–Turán theorem and Eulerian integers*. arXiv:2602.07545v1, 2026. https://arxiv.org/pdf/2602.07545
- [Gallagher71] P. X. Gallagher. *A larger sieve*. Acta Arithmetica 18, 77–81, 1971. https://doi.org/10.4064/aa-18-1-77-81
- [GST86] K. Győry, C. L. Stewart, R. Tijdeman. *On prime factors of sums of integers I*. Compositio Mathematica 59, 81–88, 1986. https://www.numdam.org/item/CM_1986__59_1_81_0.pdf
- [Hall35] P. Hall. *On representatives of subsets*. Journal of the London Mathematical Society s1-10, 26–30, 1935. Theorem 1, p. 27. https://doi.org/10.1112/jlms/s1-10.37.26
- [JohnVictor36] Third-party transcription of [JohnVictor36’s square-root claim and repository description](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_04_johnvictor36), registered 4 September 2026.
- [Problem page] T. F. Bloom. Erdős problem 126. https://www.erdosproblems.com/126
- [Repository] T. Adamczewski. Lean repository for Erdős problem 126, commit 158bfe26. The drafting process read Erdos126/Resolutions/Erdos126_104usd_15h.lean, and three reviewers compiled it. https://github.com/tadamcz/erdos126/blob/158bfe26a3c13309613fe997f6f622f4ef3a5c17/README.md
- [Schoenberg35] I. J. Schoenberg. *Remarks to Maurice Fréchet's article "Sur la définition axiomatique d'une classe d'espace distanciés vectoriellement applicable sur l'espace de Hilbert"*. Annals of Mathematics 36(3), 724–732, 1935. https://doi.org/10.2307/1968654
- [Sra] Suvrit Sra. *Positive definite matrices and the S-divergence*. arXiv:1110.1773v4, 2013. https://arxiv.org/pdf/1110.1773v4
- [Stewart] C. L. Stewart. *On prime factors of integers which are sums or shifted products*. In Anatomy of Integers, CRM Proceedings and Lecture Notes 46, American Mathematical Society, 275–287, 2008. Pinpoints refer to the author-hosted copy, https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/prime_factors_integers_0.pdf
- [ST86] C. L. Stewart, R. Tijdeman. *On prime factors of sums of integers II*. In J. Loxton and A. van der Poorten (eds.), Diophantine Analysis, LMS Lecture Note Series 109, Cambridge University Press, 83–98, 1986. https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/diophan-anal-1986_0.pdf
- [Transcriptions] Third-party wiki at erdosproblems.ai. [Transcription of Bloom's proof-claim note, 3 September 2026](https://erdosproblems.ai/wiki/problems/arithmetic_functions/E0126/claims/2026_09_03_adamczewski) and [catalogue entry for *A Two-Copy Proof of Erdős Problem 126*](https://erdosproblems.ai/wiki/library/arithmetic_functions/adamczewski_2026_erdos126). [Direct PDF link](https://www.erdosproblems.com/static/126-proof.pdf).
