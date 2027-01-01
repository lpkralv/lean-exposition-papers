# The limit of $a(n)^{1/n}$ for OEIS A386660

> **Exposition only.** Paul D. Hanna posed the question. Claude Opus 4.8 proved the limit in Lean in Epoch AI’s OEIS Open benchmark. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

Version 2, 29 November 2026.

> AI models automatically generated, revised and reviewed this exposition from the Lean proof. No human has checked the mathematics. Louis P. Slothouber initiated the exposition project. The deliberate reading condition excluded two existing accounts, both written by GPT-5.6 Sol from the same Lean proof. This note is a GitHub-only example of the automatic exposition method. [OEIS Open, Appendix A.1, Table 1, p. 18][epoch-table] · [Run metadata, full proof][metadata]

## Abstract

For $1\le k\le n$, reduce the coefficient in column $k$ of row $n$ of Pascal's triangle modulo $2^k$ and add the remainders to obtain $a(n)$. The limit of $a(n)^{1/n}$ is $e^c=2^{x_*}\approx 1.7087103$. Here $x_*=0.7729078\ldots$ is the unique solution of $H(x_*)=x_*\log 2$ in $(0,1)$ (see the [uniqueness argument](#uniqueness-of-the-crossing) outside Lean), where $H(q)=-q\log q-(1-q)\log(1-q)$ is binary entropy for $0<q<1$, and $c=x_*\log 2$. For $0<k<n$, Lemma 2 bounds the binomial coefficient within a factor of $n+1$ of $e^{nH(k/n)}$. Using the smaller of the entropy estimate and the modulus bounds the sum above by $ne^{nc}$. For the first column with $k/n>x_*$, the entropy estimate puts the coefficient strictly below its modulus once $n$ is large enough, so the whole coefficient is the residue. The lower estimate for that coefficient then bounds the row sum from below. [Lean submission][spec]

## Introduction

Paul D. Hanna's OEIS entry A386660, dated 27 July 2025, asks for the limit of $a(n)^{1/n}$. The entry reports $1.70864832516\ldots$ at $n=40000$ and $1.7086590658\ldots$ at $n=50000$. Epoch's OEIS Open benchmark draws on the Lean dataset of Tsoukalas et al. in Google DeepMind's Formal Conjectures project. The benchmark asks whether the limit exists. In Epoch's run, Claude Opus 4.8 proved in Lean that the limit is $e^c$. [OEIS A386660][oeis] · [OEIS Open][epoch] · [Tsoukalas et al.][tsoukalas] · [Formal Conjectures][fc] · [Benchmark target][target] · [Run record][run] · [Lean submission][spec]

The OEIS entry links to the OEIS Open summary. Both that summary and the roughly 800-word proof in the run metadata were written by GPT-5.6 Sol and already give the whole argument. This note explains why the proof chooses a column just beyond the crossing of the two bounds, works through a numerical row, and maps the statements to the Lean code. [OEIS A386660][oeis] · [OEIS Open, Appendix A.1, Table 1, p. 18][epoch-table] · [Run metadata, full proof][metadata]

The entry also links to the companion sequences [A386661][oeis-661], [A386662][oeis-662] and [A386663][oeis-663].

For integers $n\ge0$ and $1\le k\le n$, let $r_{n,k}$ be the least nonnegative residue of $\binom nk$ modulo $2^k$. Set $a(n)=\sum_{k=1}^n r_{n,k}$, so $a(0)=0$. An interior column has $0<k<n$. Let $H(q)=-q\log q-(1-q)\log(1-q)$ for $0<q<1$, with $H(0)=H(1)=0$. The logarithm is natural and $\exp(t)=e^t$. Write $c=x_*\log 2$ for the crossing $x_*$ below.

**Theorem.** Let $x_*$ be the unique solution in $(0,1)$ of $H(x_*)=x_*\log 2$. Then
$$
\lim_{\substack{n\to\infty\\ n\ge 1}} a(n)^{1/n}=\exp(c)=2^{x_*}.
$$

Proposition 1 gives existence in $(1/2,1)$. The [uniqueness argument](#uniqueness-of-the-crossing) is outside the Lean proof, which constructs a crossing and proves convergence to $\exp(c)$. [Lean submission][spec]

### Proof overview

Every residue is bounded above by its modulus and by its binomial coefficient. For an interior column, put $q=k/n$. The upper estimate in Lemma 2 thus gives $r_{n,k}\le \exp(n\min\{q\log 2,H(q)\})$. As a function of real $q\in[0,1]$, the minimum reaches its maximum $c$ at $x_*$. For $q\le x_*$ use $q\log 2\le c$, and for $q\ge x_*$ use $H(q)\le c$. The last column contributes $1$, so summing the bound $e^{nc}$ over all $n$ columns with $k\ge1$ gives the row upper bound. The only facts about residues used in the proof are their size bounds and their equality to the coefficient when it is smaller than the modulus.

For the lower bound, take the first column strictly to the right, $k_n=\lfloor nx_*\rfloor+1$. For all sufficiently large $n$ it is interior. There $H(k_n/n)<(k_n/n)\log 2$, so the upper estimate in Lemma 2 puts the coefficient strictly below $2^{k_n}$. Its residue equals the coefficient, and the lower estimate in Lemma 2 bounds what this one column contributes. The factor $n+1$ comes from the $n+1$ possible counts in the probability argument. For all sufficiently large $n$,
$$
\frac{e^{nH(k_n/n)}}{n+1}\le a(n)\le ne^{nc}.
$$
The fraction $k_n/n$ tends to $x_*$, so $H(k_n/n)$ tends to $c$. Taking logs and dividing by $n$ leaves corrections $\log(n+1)/n$ and $\log n/n$, which both tend to zero.

## Proposition 1. The entropy crossing

There exists a real number $x_*$ such that
$$
\frac12<x_*<1,\qquad H(x_*)=x_*\log 2=c.
$$
For every real $q\in[x_*,1]$ one has $H(q)\le c$, and for every real $q\in(x_*,1]$ one has $H(q)<q\log 2$.

**Proof.** The limit $t\log t\to0$ as $t\to0^+$ gives continuity of $H$ at the endpoints. The function $F(q)=H(q)-q\log 2$ takes the values $(\log 2)/2$ at $1/2$ and $-\log 2$ at $1$. The intermediate value theorem gives a zero between them. The derivative $H'(q)=\log((1-q)/q)$ is negative on $(1/2,1)$. The mean value theorem, using continuity at the endpoints, makes $H$ strictly decreasing on $[1/2,1]$. Thus $H(q)\le H(x_*)=c$ for $q\ge x_*$ in that interval. If $q>x_*$, then $H(q)\le c<q\log 2$.

### Uniqueness of the crossing

The crossing is unique on $[1/2,1]$ because $H$ decreases and $q\log 2$ increases there. The derivative $H'$ decreases on $(0,1)$, so $H$ is concave. On $[0,1/2]$ this gives $H(q)\ge 2q\log 2$ from the chord between $(0,0)$ and $(1/2,\log 2)$. Thus $H(q)>q\log 2$ for $0<q\le1/2$. The equation also holds at $q=0$. This uniqueness argument is outside the Lean proof.

Bisection on $[1/2,1]$ gives $x_*=0.7729078\ldots$, $c\approx 0.5357389$ and $e^c\approx 1.7087103$. The smaller of the two exponents reaches its maximum at $x_*$.

| $q$ | $q\log 2$ | $H(q)$ |
|---:|---:|---:|
| $0$ | $0$ | $0$ |
| $1/2$ | $0.346574$ | $0.693147$ |
| $0.70$ | $0.485203$ | $0.610864$ |
| $x_*\approx 0.772908$ | $0.535739$ | $0.535739$ |
| $0.85$ | $0.589175$ | $0.422709$ |
| $1$ | $0.693147$ | $0$ |

## Lemma 2. Binomial coefficient bounds

For integers $0<k<n$, set $q=k/n$. Then
$$
\frac{e^{nH(q)}}{n+1}\ \le\ \binom nk\ \le\ e^{nH(q)}.
$$

**Proof.** This is the textbook proof of Cover and Thomas, Example 11.1.3, equations (11.41)–(11.52). The adjacent-probability ratio below is their equation (11.47). [Cover and Thomas, Chapter 11][cover]

In $n$ independent trials with success probability $q$, the probability of exactly $j$ successes is $p_j=\binom nj q^j(1-q)^{n-j}$. The binomial theorem gives $\sum_{j=0}^n p_j=1$. We use $q=k/n$ so that $k$ is a mode, a most probable number of successes. To see this, take the ratio of adjacent probabilities for $0\le j<n$.
$$
\frac{p_{j+1}}{p_j}
=\frac{n-j}{j+1}\frac{q}{1-q}
=\frac{(n-j)k}{(j+1)(n-k)}.
$$
In the last fraction the numerator minus the denominator is $n(k-j-1)+k$. It is positive for $j<k$ and negative for $j\ge k$. The probabilities therefore peak at $p_k$. The largest of the $n+1$ probabilities is at least their average $1/(n+1)$, and each probability is at most $1$. Dividing $1/(n+1)\le p_k\le1$ by $q^k(1-q)^{n-k}=e^{-nH(q)}$ gives the two bounds.

For $n=8$ and $k=2$, the coefficient doubles from $28$ to $56$ between columns $2$ and $3$. At $q=1/4$, the probability weights in those columns are $(1/4)^2(3/4)^6$ and $(1/4)^3(3/4)^5$. Their ratio is $1/3$, so $p_3/p_2=2/3$. The probabilities peak at column $2$, giving $p_2\ge1/9$ as used in the lower estimate.

A type records the frequency of each symbol in a string. The type class is the set of strings with those frequencies. For binary strings, the type is determined by the count $k$ of ones, and its class has size $\binom nk$. The factor $1/(n+1)$ in Lemma 2 is the reciprocal of the number of binary types, as in Csiszár's general type-class bound. Lean's proof with integer weights is the binary case of the proof of Lemma 2.2 in Csiszár and Shields. It expands $n^n=(k+(n-k))^n$ and bounds the sum using its largest term. [Csiszár, Lemmas II.1–II.2, (II.4)][types-doi] · [Csiszár and Shields, Lemmas 2.1–2.2, pp. 429–430][shields-doi]

## Upper bound

### Proposition 3. A uniform bound on the residues

For all integers $n,k$ with $1\le k\le n$,
$$
r_{n,k}\le \exp(nc).
$$

### Proposition 4. The upper bound for a row

For every integer $n\ge1$,
$$
a(n)\le n\exp(nc).
$$

**Proof of Propositions 3 and 4.** For $k\le nx_*$, the modulus gives $r_{n,k}<2^k\le e^{nc}$. For $nx_*<k<n$, Lemma 2 and Proposition 1 give $r_{n,k}\le\binom nk\le e^{nH(k/n)}\le e^{nc}$. At $k=n$, the coefficient and residue both equal $1$ since $1<2^n$. As $c>0$, the bound holds there too. That residue gives $a(n)\ge1$ for $n\ge1$, and summing the bound over the $n$ positive columns gives $a(n)\le ne^{nc}$.

## Lower bound

We need a column whose fraction approaches $x_*$ so that its entropy approaches $c$. The ordinary floor $\lfloor nx_*\rfloor$ gives a fraction $q\le x_*$. The difference from $x_*$ is less than $1/n$, so for large $n$ this fraction lies in $[1/2,x_*]$. There $H(q)\ge c\ge q\log 2$, so the upper estimate in Lemma 2 is always at least the modulus there. In rows $4$ through $1500$, the coefficient in the floor column reaches or exceeds its modulus only at $n=5,9,18$. Using the next column puts the fraction strictly to the right, where the same estimate guarantees that an interior coefficient survives in full. The distance is still at most $1/n$.

### Proposition 5. An interior column approaching the crossing from the right

For every integer $n\ge0$ let $k_n=\lfloor x_*n\rfloor+1$, the least integer strictly greater than $x_*n$. For every integer $n\ge1$ define $q_n=k_n/n$. Then
$$
0<q_n-x_*\le\frac1n,\qquad q_n\longrightarrow x_*\quad(n\to\infty).
$$
Moreover, $k_n<n$ for all sufficiently large $n$.

### Proposition 6. A lower bound from one intact coefficient

For every integer $n\ge1$ for which $k_n<n$,
$$
\frac{\exp(nH(q_n))}{n+1}\le a(n).
$$

**Proof of Propositions 5 and 6.** The floor inequalities give $x_*n<k_n\le x_*n+1$. Dividing by $n>0$ gives $0<q_n-x_*\le1/n$, so $q_n\to x_*$. If $n>1/(1-x_*)$, then $x_*n+1<n$ and hence $k_n<n$.

For a positive row with $k_n<n$, we have $1\le k_n<n$ and $x_*<q_n<1$. Apply Lemma 2 and the strict inequality in Proposition 1 to get
$$
\binom n{k_n}\le e^{nH(q_n)}<e^{nq_n\log 2}=2^{k_n}.
$$
The coefficient is below its modulus, so $r_{n,k_n}=\binom n{k_n}$. The other residues are nonnegative. The lower bound in Lemma 2 now gives
$$
a(n)\ge r_{n,k_n}=\binom n{k_n}\ge\frac{\exp(nH(q_n))}{n+1}.
$$

The lower bound needs one column whose residue has the limiting exponential rate. In row $100$, the crossing is at $100x_*\approx77.29$, so the proof chooses column $78$. At column $76$, the coefficient is about $2^{76.08}$, and the modulus $2^{76}$ supplies the smaller cap. At column $78$, the coefficient is about $2^{72.63}$, below $2^{78}$, and survives in full. It contributes $12.3\%$ of $a(100)$. Column $77$ also survives in full and gives the largest residue, even though it lies to the left of the crossing. Columns $67$ through $87$ account for $99.8\%$ of the row sum. [Exact computation](FACTCHECK.md#fable-round-numerical-checks)

## Proposition 7. The normalized logarithmic limit

For the sequence indexed by positive integers $n$,
$$
\lim_{n\to\infty}\frac{\log a(n)}{n}=c.
$$

**Proof.** The last column gives $a(n)\ge1$, and the lower bound in Proposition 6 is positive. For $n$ large enough that $k_n<n$, take logarithms in Propositions 4 and 6 and divide by $n$ to obtain
$$
H(q_n)-\frac{\log(n+1)}{n}
\ \le\ \frac{\log a(n)}{n}
\ \le\ c+\frac{\log n}{n}.
$$
Both bounds tend to $c$ by continuity of $H$ at $x_*$ and because $\log n/n$ and $\log(n+1)/n$ tend to zero. The squeeze theorem gives the limit.

**Proof of the theorem.** On positive rows,
$$
a(n)^{1/n}=\exp\!\left(\frac{\log a(n)}{n}\right).
$$
By Proposition 7 and continuity of $\exp$, this tends to $\exp(c)=\exp(x_*\log 2)=2^{x_*}$.

## Remarks

### Error at finite rows

The derivative $H'$ is bounded on $[x_*,(1+x_*)/2]$, which contains $q_n$ for all sufficiently large $n$. The mean value theorem and $q_n-x_*\le1/n$ give $n(H(q_n)-c)=O(1)$. The two bounds in Proposition 7 then give $\log a(n)=cn+O(\log n)$. Divide by $n$ and use the bounded derivative of the exponential near $c$ to get $a(n)^{1/n}=e^c+O((\log n)/n)$. The OEIS values at $n=40000$ and $n=50000$ lie below $e^c$ by about $6.2\times10^{-5}$ and $5.1\times10^{-5}$ respectively. [OEIS A386660][oeis]

### Cancellation and the middle columns

Euclidean division in each column and the binomial theorem give $a(n)=2^n-1-Q_n$, with $Q_n=\sum_{k=1}^n 2^k\lfloor\binom nk/2^k\rfloor$. Proposition 4 gives $0\le a(n)/2^n\le n\exp(-n(\log 2-c))\to0$ since $c<\log 2$. Thus $Q_n/2^n\to1$. To estimate $a(n)$ accurately from this difference, the absolute error in estimating $Q_n$ must be small compared with $a(n)$.

In a window $|k-n/2|\le w_n$ with $w_n/n\to0$, there are at most $n$ positive columns, each with modulus at most $2^{n/2+w_n}$. Their residue sum is at most $n\,2^{n/2+w_n}$. Taking $n$th roots gives a limsup at most $\sqrt 2$, which is smaller than $e^c$ since $x_*>1/2$.

### Congruences and irrationality

Kummer's rule gives the exponent of $2$ in $\binom nk$ by counting carries when adding $k$ and $n-k$ in base $2$. For $n=2^m-1$ with $m\ge1$, all the binary digits through place $m-1$ are $1$, so Lucas's congruence makes every coefficient odd. Each positive column has residue at least $1$, giving a row lower bound of $n$. Granville extends Lucas's congruence to prime powers and gives a formula for the remainder modulo $2^k$. [Kummer, pp. 115–116][kummer] · [Lucas, §XXI, p. 230, (137)][lucas] · [Granville, introduction and Theorem 1][granville]

The crossing $x_*$ is irrational. If $x_*=s/d$ in lowest terms with $0<s<d$, then $dH(s/d)=s\log 2$ gives $d^d=2^s s^s(d-s)^{d-s}$ by exponentiation. Any prime dividing $s$ or $d-s$ would divide $d$, contradicting coprimality. Thus $s=d-s=1$, and the equality would read $4=2$.

## Lean verification and concordance

Lean constructs a crossing and proves convergence to $\exp(c)$. The exposition derives uniqueness, the equality $\exp(c)=2^{x_*}$ and the numerical values separately. The discussion of $q=0$, the floor-column computation, the numerical examples and the remarks are also outside the formal proof. [Lean submission][spec]

The Fable verifier rebuilt the public submission with Lean v4.27.0 and Mathlib at commit `a3a10db0e9d66acbebf76c5e6a135066525ac900`. Both `main_tendsto` and `oeis_386660_conjecture_0` depend only on `propext`, `Classical.choice` and `Quot.sound`. The version 2 check reproduced those axiom lists. The Astra adversarial reviewer independently replayed the shorter review copy. Epoch's run separately reports a SafeVerify pass on Lean v4.27.0. [Submission at results commit `cbb7cb657f24157d9ebb7640ec50bd35bad78ad8`][spec] · [Benchmark target at commit `6d71225ff2a3793a48d85b46c8c329d6046c473d`][target] · [Mathlib toolchain pin][mathlib-pin] · [SafeVerify log][safeverify]

All submission line numbers refer to the 522-line public file at the cited commit. [Pinned submission][spec] · [Review roles](FACTCHECK.md#exposition-provenance)

For $0<k<n$ and $0\le j\le n$, Lean's integer weights satisfy $T_j/n^n=p_j$ for the probabilities in Lemma 2. On $0\le j\le n$, Lean's definition `tt` gives $T_j=\binom nj k^j(n-k)_+^{n-j}$, with $(n-k)_+=\max(n-k,0)$ and $0^0=1$. When $k\le n$, `tt_sum` gives $\sum_{j=0}^n T_j=n^n$. For $j+1\le n$, `tt_rec` gives
$$
(j+1)(n-k)_+ T_{j+1}=(n-j)kT_j.
$$
This identity holds for any natural $k$. For $0<k<n$, `tt_step_up` and `tt_step_down` cancel a positive factor to compare adjacent weights. Then `tt_le_mode` shows that $T_k$ is largest, and `tt_mode_le` and `le_tt_mode` give $T_k\le n^n\le(n+1)T_k$. Finally `entropy_exp` rewrites $e^{nH(k/n)}$ as $n^n/(k^k(n-k)^{n-k})$. [Integer weights and recurrence, lines 14–127][spec-weights] · [Entropy rescaling and coefficient bounds, lines 137–192][spec-types]

| Exposition | Lean declaration and lines | What the code uses |
|---|---|---|
| Theorem | `main_tendsto`, [499–509][spec-root] | The sum `a` and constant `cc` are at lines 8–9 and 236. Continuity of the exponential and $a(n)>0$ for $n\ge1$ give the explicit root limit. |
| Existence target | `oeis_386660_conjecture_0`, [518–522][spec-exists] and [target, 45–48][target-theorem] | The target defines its sum at lines 24–25. The submission supplies `Real.exp cc` as the witness and `main_tendsto` as its convergence proof. |
| Proposition 1 | `exists_xstar`, `ent_le_cc`, `ent_lt`, [195–267][spec-crossing] | The intermediate value argument uses $H(1/2)$, $H(1)$ and continuity. The comparisons use strict decrease on $[1/2,1]$. The prose proof obtains strict decrease from the derivative. |
| Lemma 2 | `entropy_exp`, `choose_le_entropy`, `entropy_le_choose`, [137–192][spec-types] | Lean rescales the integer-weight bounds above to get both estimates in Lemma 2. |
| Proposition 3 | `term_bound` and `a_pos`, [271–320][spec-cap] | The three cases use the modulus, the last coefficient and the interior upper bound in Lemma 2. The last coefficient gives $a(n)>0$ for $n\ge1$. |
| Proposition 4 | `a_upper`, [322–336][spec-sum] | Lean sums the residue bound over the $n$ positive columns. |
| Proposition 5 | `kk` and its floor bounds, [339–353][spec-round], `tendsto_q`, [421–437][spec-round-limit], and `eventually_kk_lt`, [447–455][spec-interior] | The floor bounds give $0<q_n-x_*\le1/n$. Since $x_*<1$, eventually $k_n<n$. |
| Proposition 6 | `a_lower`, [356–397][spec-lower] | The upper bound in Lemma 2 and the strict entropy inequality give the comparison at lines 369–386. At line 387 Lean shows the residue equals the coefficient. It applies the lower bound in Lemma 2 at line 397. |
| Proposition 7 | `tendsto_u`, [458–496][spec-squeeze], with `tendsto_logdiv_nat` and `tendsto_log_add_one_div_nat`, [401–418][spec-log-limits], and `tendsto_ent`, [440–444][spec-entropy-limit] | The first two helper lemmas send the logarithmic corrections to zero. The third uses continuity of entropy at the crossing. The lower log comparison uses positivity of the lower bound at line 479. The upper comparison uses `a_pos` at line 490, and the root identity uses it at line 506. |

Please report errors by email or through the GitHub results repository. [Email Louis P. Slothouber](mailto:lpslot@me.com) · [GitHub results (requires repository access)][exposition-results]

## References

- Paul D. Hanna. [OEIS A386660][oeis], 27 July 2025. See the definition, comments and author field.
- Tom Adamczewski. [*OEIS Open: How many conjectures can language models turn into theorems?*][epoch] arXiv:2608.11941v2, 2026. The A386660 entry in [Appendix A.1, Table 1, p. 18][epoch-table] is a GPT-5.6 Sol summary of the same Lean proof.
- Epoch AI. [A386660 run metadata][metadata], `full_proof` field. GPT-5.6 Sol wrote this full prose account of the same Lean proof.
- George Tsoukalas et al. [*Advancing Mathematics Research with AI-Driven Formal Proof Search*][tsoukalas]. arXiv:2605.22763v2, 2026. See the OEIS dataset and [Formal Conjectures][fc].
- Thomas M. Cover and Joy A. Thomas. [*Elements of Information Theory*][cover-book], 2nd ed. Wiley-Interscience, 2006. [Example 11.1.3, (11.40)–(11.52), pp. 353–354][cover].
- Imre Csiszár and Paul C. Shields. [*Information Theory and Statistics: A Tutorial*][shields-doi]. *Foundations and Trends in Communications and Information Theory* 1(4) (2004), 417–528. See Lemmas 2.1–2.2.
- Imre Csiszár. [*The Method of Types*][types-doi]. *IEEE Transactions on Information Theory* 44(6) (1998), 2505–2523. See §II, Lemmas II.1–II.2.
- E. E. Kummer. [*Über die Ergänzungssätze zu den allgemeinen Reciprocitätsgesetzen*][kummer]. *Journal für die reine und angewandte Mathematik* 44 (1852), 93–146. See pp. 115–116.
- Édouard Lucas. [*Théorie des fonctions numériques simplement périodiques*][lucas]. *American Journal of Mathematics* 1(3) (1878), 197–240. See §XXI, p. 230, (137).
- Andrew Granville. [*Arithmetic Properties of Binomial Coefficients I: Binomial Coefficients Modulo Prime Powers*][granville]. In *Organic Mathematics*, CMS Conference Proceedings 20, American Mathematical Society, 1997, 253–276. See the introduction and Theorem 1.

[oeis]: https://oeis.org/A386660
[oeis-661]: https://oeis.org/A386661
[oeis-662]: https://oeis.org/A386662
[oeis-663]: https://oeis.org/A386663
[epoch]: https://arxiv.org/abs/2608.11941v2
[epoch-table]: https://arxiv.org/pdf/2608.11941v2#page=18
[tsoukalas]: https://arxiv.org/abs/2605.22763v2
[fc]: https://github.com/google-deepmind/formal-conjectures
[exposition-results]: ../../../README.md
[metadata]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/metadata.json
[run]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/info.json
[safeverify]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/scores.txt
[target]: https://github.com/epoch-research/LeanOpenProblems/blob/6d71225ff2a3793a48d85b46c8c329d6046c473d/apn/data/oeis/Sources/386660_0dee265c.lean
[target-theorem]: https://github.com/epoch-research/LeanOpenProblems/blob/6d71225ff2a3793a48d85b46c8c329d6046c473d/apn/data/oeis/Sources/386660_0dee265c.lean#L45-L48
[spec]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean
[mathlib-pin]: https://github.com/leanprover-community/mathlib4/blob/a3a10db0e9d66acbebf76c5e6a135066525ac900/lean-toolchain
[cover-book]: https://doi.org/10.1002/047174882X
[cover]: https://doi.org/10.1002/047174882X.ch11
[shields-doi]: https://doi.org/10.1561/0100000004
[types-doi]: https://doi.org/10.1109/18.720546
[kummer]: https://doi.org/10.1515/crll.1852.44.93
[lucas]: https://www.jstor.org/stable/2369311
[granville]: https://www.cecm.sfu.ca/organics/papers/granville/paper/binomial/html/node2.html
[spec-root]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L499-L509
[spec-exists]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L518-L522
[spec-crossing]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L195-L267
[spec-types]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L137-L192
[spec-cap]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L271-L320
[spec-sum]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L322-L336
[spec-round]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L339-L353
[spec-round-limit]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L421-L437
[spec-lower]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L356-L397
[spec-squeeze]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L458-L496
[spec-weights]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L14-L127
[spec-interior]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L447-L455
[spec-log-limits]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L401-L418
[spec-entropy-limit]: https://github.com/epoch-research/LeanOpenProblems-results/blob/cbb7cb657f24157d9ebb7640ec50bd35bad78ad8/runs/oeis-full-50usd-ant-j0j0g4uzligm1k41/oeis_386660_conjecture_0/Submission/Spec.lean#L440-L444
