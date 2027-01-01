# Erdős problem #74 and the four-colour proof

> **Exposition only.** The FrontierMath Erdős project credits OpenAI’s GPT-6 Astra with the disproof in Lean. Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition.

## Abstract

This automatically generated exposition explains the Lean-checked disproof of Erdős problem #74 that GPT-6 Astra found in an autonomous run of the FrontierMath Erdős benchmark. Erdős, Hajnal and Szemerédi asked whether, for every prescribed divergent edge-deletion budget for making finite subgraphs bipartite, there exists a graph of infinite chromatic number that meets it. The graph may depend on the budget. The primary Lean proof gives a single nondecreasing budget \(f(n)\to\infty\) such that a graph is four-colourable if each of its \(n\)-vertex subgraphs can be made bipartite by deleting at most \(f(n)\) edges. In a finite counterexample, the constant stretches of the budget force two selected sizes to have the same maximum defect among subgraphs up to those sizes. That equality lets the proof replace any finite counterexample by one that still requires more than four colours and has a smaller total deletion cost. The benchmark paper also reports a three-colour guarantee. For the four-colour proof's budget, the exposition derives \(f(n)\sim 2\sqrt{\log\log n/\log\log\log n}\).†

## Scope and credits

OpenAI's pre-release GPT-6 Astra found the disproof in *FrontierMath Erdős*, the benchmark of Tom Adamczewski and Thomas F. Bloom. The benchmark took the conjecture's Lean statement from Google DeepMind's Formal Conjectures. The exposition follows the repository's primary file, which supplies the proof used in the repository's verification. Lean's kernel checks the formal proof and its lemmas. Comparator checks that the disproof matches the benchmark statement and uses only the allowed axioms. [Pinned README, Provenance](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/README.md#provenance) · [Adamczewski and Bloom, *FrontierMath Erdős*, §3.3](https://arxiv.org/html/2609.25050#S3.SS3)

The pinned README (line 21) says every resolution in the repository gives three colours. Theorem 2 of *FrontierMath Erdős* (arXiv:2609.25050, Appendix B.2) states a three-colour existence result and sketches a three-colour argument, without assigning that conclusion to the primary file. The README’s blanket claim disagrees with the guarantee proved in the primary file. Its finite and general results both conclude `Colorable 4` (Lean lines 2456 and 2400, respectively), and the file contains no `Colorable 3` statement. The README's proof account describes three-colour guarantees with their own budgets for the alternate proofs, including the one named `Erdos74_25usd_5h.lean`. Three colours are optimal for a guarantee of this form.† [Pinned README, line 21](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/README.md#L21) · [Appendix B.2, Theorem 2](https://arxiv.org/html/2609.25050#A2.SS2) · [Primary Lean file, line 2456](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2456) · [Primary Lean file, line 2400](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2400) · [Pinned README, Proof account](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/README.md#proof-account) · [Three-colour alternate, finite guarantee](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_25usd_5h.lean#L1933)

Louis P. Slothouber initiated the exposition and its release. For this example of automatic exposition, an automated process inspected the Lean file and AI drafted the text directly from that file, independently of existing accounts. AI systems reviewed the draft, and OpenAI Codex revised it following Slothouber's editorial decisions. The prose has had AI review only. A dagger (†) marks supplementary results and examples outside the Lean proof. Slothouber receives error reports at [lpslot@me.com](mailto:lpslot@me.com).

The README and Appendix B.2 were consulted separately for attribution and for their statements about the three-colour guarantee and its budget. The README also points to a fuller sketch by Bloom. [Pinned README, Proof account](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/README.md#proof-account) · [*FrontierMath Erdős*, Appendix B.2](https://arxiv.org/html/2609.25050#A2.SS2)

## Introduction

All graphs are simple. Let \(\mathbb N\) be the nonnegative integers, \(V(G)\) the vertex set of \(G\), and \(G[U]\) the induced graph on \(U\subseteq V(G)\). For a finite graph \(H\), let \(b(H)\) be the least number of edges whose deletion makes \(H\) bipartite. Call this its *defect*, also known as the edge bipartisation number. Write \(B_G(n)\) for the maximum of \(b(G[U])\) over sets \(U\) of exactly \(n\) vertices, with value zero if there are no such sets. The costs are integers bounded by \(\binom n2\), so the maximum exists even for an infinite graph. Taking all \(n\)-vertex subgraphs gives the same maximum. Each subgraph is contained in the induced graph on the same vertices, and deleting the same edges wherever they occur also makes the subgraph bipartite. [Erdős, Hajnal and Szemerédi (1982), Definition 3.1, p. 121](https://www.renyi.hu/~p_erdos/1982-11.pdf#page=5)

In Problem 3, Erdős, Hajnal and Szemerédi ask whether \(B_G(n)\) can tend to infinity very slowly when \(\chi(G)=\aleph_0\), and specifically whether it can be at most \(\log n\) or a fixed iterate \(\log^{(k)}n\). Erdős later asks whether such a graph exists for every budget tending to infinity, however slowly, and attributes that question to all three authors. [Erdős, Hajnal and Szemerédi (1982), Problem 3, p. 123](https://www.renyi.hu/~p_erdos/1982-11.pdf#page=7) · [Erdős (1990), item 10, p. 68](https://lematematiche.dmi.unict.it/index.php/lematematiche/article/download/659/627/2559#page=8)

The 1982 paper studies vertex deletions as well as edge deletions. Removing one endpoint of each deleted edge leaves a bipartite induced graph, so the minimum vertex cost is at most the edge cost. For graphs of uncountable chromatic number the paper shows that the edge cost is at least linear for sufficiently large sizes. The proof of Lemma 2.1 finds \(\aleph_1\) vertex-disjoint odd cycles of a single length, and each cycle in a finite selection needs its own deleted edge. For each integer \(r\ge2\), the authors also report that Lovász generalised a construction of Gallai to obtain chromatic number at least \(r+2\) with a local edge bound of order \(n^{1-1/r}\). [Erdős, Hajnal and Szemerédi (1982), §2, proof of Lemma 2.1, p. 120, and §3, p. 121](https://www.renyi.hu/~p_erdos/1982-11.pdf#page=4)

Rödl's 1982 abstract reports a negative answer to a question of Erdős and Hajnal. No fixed \(\varepsilon>0\) makes the allowance \(\varepsilon n\) sufficient to force three colours. Rödl credits Lovász with a separate construction giving the same negative answer. Erdős also reports that Rödl obtained arbitrary divergence for the analogous question on triple systems. [Rödl (1982), publisher's abstract](https://link.springer.com/article/10.1007/BF02579434#Abs1) · [Erdős (1990), item 10, p. 68](https://lematematiche.dmi.unict.it/index.php/lematematiche/article/download/659/627/2559#page=8)

For each graph of infinite chromatic number, \(B_G(n)\to\infty\). Indeed, a finite graph \(H\) admits \(b(H)+2\) colours by choosing one endpoint of every deleted edge, giving the chosen vertices distinct fresh colours and using two colours on the remainder. De Bruijn–Erdős compactness gives finite subgraphs of arbitrarily high chromatic number in \(G\), hence subgraphs of arbitrarily high defect. Enlarge the vertex set of any such subgraph to any larger finite size. The defect cannot decrease, so each fixed lower bound holds at all sufficiently large sizes. Those sizes depend on the graph.† The high-girth example after the proof shows that the first size of positive defect can be arbitrarily large.

The historical formulation asks for chromatic number \(\aleph_0\). In any graph of infinite chromatic number, the union of countably many finite witnesses of unbounded chromatic number induces a graph of chromatic number exactly \(\aleph_0\) and inherits any local upper bound of the original graph.†

**Main theorem (negation of Erdős problem 74).**

\[
\exists f:\mathbb N\to\mathbb N,\qquad
 f(n)\longrightarrow\infty
 \quad\text{and}\quad
 \forall G \bigl(\chi(G)\text{ is infinite} \Longrightarrow \exists n\in\mathbb N,\ B_G(n)>f(n)\bigr),
\]
where \(G\) ranges over simple graphs on vertex types in the fixed Lean universe of the theorem.

**Theorem (four-colourability).** There is a nondecreasing \(f:\mathbb N\to\mathbb N\) with \(f(n)\to\infty\) such that every simple graph \(G\) satisfying \(B_G(n)\le f(n)\) for all \(n\) admits a proper four-colouring.

## How the proof works

For finite \(G\), the *at-most-size profile* \(p_G(n)\) is the maximum defect over induced subgraphs on at most \(n\) vertices. Thus \(p_G(n)=\max_{0\le m\le n}B_G(m)\). It is nondecreasing and stays at \(b(G)\) once \(n\ge |V(G)|\), while \(B_G(n)=0\) for \(n>|V(G)|\). A nondecreasing budget that bounds the exact-size profile also bounds this at-most-size profile.

Build the budget as a staircase. Let \(\theta_j\) be the first size at which the budget reaches \(j\), starting at \(\theta_0=0\). At stage \(B\ge1\), start with \(n_0=\max\{\theta_{B-1},2B\}\) and take \(n_{s+1}=M(B,n_s)\) for \(0\le s<B\). The function \(M(B,N)>N\) is defined below using two size bounds that depend only on \(B,N\). Set \(\theta_B=n_B+1\) and give every size in \([\theta_{B-1},\theta_B)\) budget \(B-1\). All \(B+1\) samples lie in that interval. The thresholds increase strictly, so the budget tends to infinity.

Proposition 15 gives the replacement used in the proof. At a plateau \(p_G(N)=p_G(M(B,N))=t\) with \(b(G)\le B\), it produces a graph \(C\), the *cap*, of total defect \(t\). The cap's profile is no larger than the original at any size, and a four-colouring of \(C\) gives a four-colouring of \(G\) that agrees on the retained interior. When \(t<b(G)\), this lowers total defect.

Among finite counterexamples obeying the budget, choose one of least total defect \(B\). Here \(B\ge1\), since graphs of defect zero are bipartite. A bit assignment labels vertices by \(0\) or \(1\), and its errors are edges whose endpoints have equal bits. Let \(\sigma\) minimise errors on all of \(G\), and let \(T\) be the set of endpoints of its \(B\) errors. The complement of \(T\) inherits a proper bit colouring. If \(G[T]\) were bipartite, two more colours on \(T\) would four-colour \(G\). Thus \(p_G(2B)>0\). If \(B=1\), the first sample already exceeds the budget of zero. Otherwise the samples at stage \(B\) have nondecreasing integer values from \(1\) through \(B-1\), so two successive values agree at some \(t<B\).

At that plateau choose a *core* \(S\) of at most \(N\) vertices attaining \(t\). Let the height of a vertex be its distance from \(S\), taken as infinite if it cannot reach \(S\). A layer consists of vertices at one height. The radius used below includes \(2B+1\) disjoint bands of four layers each above height \(N\). Because \(|T|\le2B\), some band misses \(T\). Use its first layer \(a\) as the boundary, and let \(O\) be the vertices of \(T\) above the band. The plateau gives two bounds.

- The whole neighbourhood out to the chosen radius has defect \(t\). Its size can be arbitrarily large, but the vertices of \(S\) give a bound on its component diameters. Any excess defect would have a witness on at most \(M(B,N)\) vertices. A bit assignment \(\beta\) minimising errors in that neighbourhood therefore has all its errors in \(S\), which already requires \(t\).
- The set \(S\cup O\) has at most \(N+2B\le M(B,N)\) vertices. Its defect is at most \(t\), and \(S\) already costs \(t\). Hence \(G[O]\) is bipartite.

The cap keeps the edges strictly below layer \(a\). Two adjacent representatives \(z_0,z_1\) record the boundary bits of \(\beta\). A retained vertex is joined to \(z_i\) if it had a neighbour of bit \(i\) on the boundary. The core remains, and the cap assignment from \(\beta\) adds no errors, so the cap has defect \(t\). For a selected subgraph on at most \(N<a\) vertices, a component meeting a representative cannot reach an error in the core. It is bipartite under the cap assignment. The other components can use an assignment minimising errors on the selected original vertices. For sizes above \(N\), the cap's total defect \(t=p_G(N)\) already bounds its profile by \(p_G(n)\).

A four-colouring of the cap assigns distinct colours to its representatives and fixes the colours strictly below \(a\). The boundary assignment \(\beta\) and the exterior assignment \(\sigma\) can be glued because they use disjoint pairs of colours where they meet. Use the representative pair on the boundary according to \(\beta\), and the other pair above it outside \(O\) according to \(\sigma\). The bipartite graph \(G[O]\) can reuse the representative pair because the clean band separates \(O\) from the boundary.

The cap would be a counterexample under the same budget with smaller defect. Proposition 18 formalises the descent by induction on a uniform bound for the profile. Proposition 20 uses compactness to pass from finite to arbitrary graphs.

For an illustration of the sampling rule, stage \(B=3\) starts at \(n_0=\max\{\theta_2,6\}\) and ends at \(n_3\), with \(\theta_3=n_3+1\). If the sampled values are \(1,2,2,2\), the equality at \(n_1,n_2\) gives a cap of defect two that still obeys the budget. A cap of defect two is already four-colourable by the \(b(H)+2\) bound.

## Bounded witnesses and the core neighbourhood

For a bit assignment \(c:V(G)\to\{0,1\}\), write \(\mathcal E_G(c)\) for its set of error edges. On a finite graph the minimum number of errors is \(b(G)\). Deleting the errors leaves a proper bit colouring, and a bit colouring after any successful deletion has errors only among those deleted edges. Equivalently, \(b(G)\) is the number of edges minus the maximum cut size. Restricting a bit assignment proves monotonicity under taking subgraphs. Added isolated vertices leave the defect unchanged.

An induced witness to \(b(G)>t\) must force more than \(t\) errors even after the bits on that smaller graph are chosen afresh. The errors of one assignment could move under a different assignment. For any fixed set \(F\) of at most \(t\) errors, the parity argument finds a short list of candidates for a further error outside \(F\), called a fresh error. Branching over which candidate is an error and taking the union gives one set of pairs that forces more than \(t\) errors in every assignment. The endpoints of those pairs give the induced witness.

### Parity along short walks

**Proposition 1.** Let \(G\) be a finite simple graph whose connected components have diameter at most \(D\in\mathbb N\). Let \(t\in\mathbb N\) satisfy \(t<b(G)\), and let \(F\) be a set of unordered vertex pairs with \(|F|\le t\). Then
\[
\exists Q\text{ a set of unordered vertex pairs},\quad |Q|\le 2D+1,\qquad
 \forall c:V(G)\to\{0,1\},\quad F\subseteq\mathcal E_G(c) \Longrightarrow Q\cap(\mathcal E_G(c)\setminus F)\ne\varnothing.
\]

**Proof.** Choose a root in each component and a walk of length at most \(D\) from the root to each vertex. Assign each vertex the parity of the number of steps on its walk along edges outside \(F\). This bit assignment has more than \(t\) errors and \(|F|\le t\), so some monochromatic edge \(xy\) lies outside \(F\). Fix \(Q\) as the set of edges of the two root walks together with \(xy\).

Let \(c\) be any assignment under which every pair in \(F\) is an error. If neither walk contains a fresh error, the bit changes at exactly the steps outside \(F\). Each computed parity is therefore the difference modulo two between \(c(v)\) and the bit at its root. The endpoints \(x,y\) have the same root and equal computed parities, so \(c(x)=c(y)\). Either a walk contains a fresh error or \(xy\) is one. The two walks and closing edge contribute at most \(2D+1\) pairs. \(\square\)

For \(k,t,\ell\in\mathbb N\), set \(A_0(k,t)=t+k\) and \(A_{\ell+1}(k,t)=t+k+kA_\ell(k,t)\).

**Proposition 2.** Let \(\Omega\) be a set, let \(\mathcal I\) be a family of finite subsets of \(\Omega\), and let \(k,t\in\mathbb N\). Suppose that for every finite \(F\subseteq\Omega\) of size at most \(t\) there is a set \(Q\subseteq\Omega\) of size at most \(k\) such that every \(I\in\mathcal I\) containing \(F\) meets \(Q\setminus F\). For every finite \(F\subseteq\Omega\) and \(\ell\in\mathbb N\) with \(|F|+\ell=t\),
\[
 \exists J\supseteq F,\quad |J|\le A_\ell(k,t),\qquad
 \forall I\in\mathcal I,\quad F\subseteq I \Longrightarrow |I\cap J|>t.
\]

**Proof.** Induct on \(\ell\). For \(\ell=0\), take \(J=F\cup Q\). Any \(I\) containing \(F\) contains its \(t\) elements and an element of \(Q\setminus F\). For the induction step, take the union of \(F\cup Q\) with the sets given by induction for \(F\cup\{e\}\), one for each \(e\in Q\setminus F\). Any \(I\) containing \(F\) contains at least one such \(e\), and the set for \(F\cup\{e\}\) meets \(I\) in more than \(t\) elements. The union has size at most \(t+k+kA_\ell(k,t)=A_{\ell+1}(k,t)\). Unrolling the recurrence gives \(A_\ell(k,t)=(t+k)\sum_{i=0}^{\ell}k^i\). \(\square\)

### A witness that survives reoptimisation

Set \(W(D,t)=2A_t(2D+1,t)\), allowing two endpoints per candidate pair.

**Proposition 3.** For every finite simple graph \(G\) and all \(D,t\in\mathbb N\), if the components of \(G\) have diameter at most \(D\) and \(b(G)>t\), then
\[
 \exists U\subseteq V(G),\qquad |U|\le W(D,t),\quad b(G[U])>t.
\]

**Proof.** Apply Proposition 2 with \(k=2D+1\), \(F=\varnothing\), \(\ell=t\), and the family of error sets of all bit assignments. Proposition 1 verifies the hypothesis. Put all endpoints of pairs in \(J\) into \(U\). Any bit assignment on \(G[U]\) extends to \(G\) and therefore makes more than \(t\) errors in \(J\). These errors are edges of \(G[U]\). Thus \(b(G[U])>t\), and \(|U|\le2|J|\le W(D,t)\). \(\square\)

If every vertex is within a fixed distance of one of finitely many roots, each component has bounded diameter even if many vertices lie near one root. Write \(G\langle U\rangle\) for the graph on \(V(G)\) with just the edges of \(G[U]\). This keeps the ambient vertex set and makes vertices outside \(U\) isolated, so they need no root. In the root graph on \(S\), distinct roots are adjacent if a walk of length at most \(2R+1\) joins them in \(G\langle U\rangle\).

**Proposition 4.** Let \(G\) be a simple graph, let \(U,S\) be finite vertex sets, and let \(R\in\mathbb N\). Suppose every \(v\in U\) admits a walk in \(G\langle U\rangle\) of length at most \(R\) from a root in \(S\). For every walk in \(G\langle U\rangle\) from \(x\) to \(y\), and for every \(v_0,v_0'\in S\) with specified walks in \(G\langle U\rangle\) of length at most \(R\) to \(x,y\), respectively,
\[
 v_0\text{ and }v_0'\text{ are connected in the root graph of cutoff }2R+1.
\]

**Proof.** For a walk of length zero, the specified roots are either equal or joined by a walk through \(x\) of length at most \(2R\). In a walk of positive length, every vertex belongs to \(U\). Choose a root for each intermediate vertex and use the specified roots at the ends. Consecutive roots either coincide or are joined by a walk of length at most \(2R+1\), using the two walks to the roots and the intervening edge. Removing consecutive repetitions makes the sequence of roots a walk in the root graph. \(\square\)

**Proposition 5.** Let \(G\) be a simple graph, let \(U,S\) be finite vertex sets, and let \(R\in\mathbb N\). Suppose every \(v\in U\) can be reached in \(G\langle U\rangle\) by a walk of length at most \(R\) from some \(v_0\in S\). Then
\[
 \forall x,y\in V(G),\qquad
 x,y\text{ connected in }G\langle U\rangle
  \Longrightarrow \operatorname{dist}_{G\langle U\rangle}(x,y)\le |S|(2R+1).
\]

**Proof.** For equal endpoints the distance is zero. Distinct connected endpoints lie in \(U\) and each has a short walk from its root. Proposition 4 connects the two roots, so a simple path in the root graph uses at most \(|S|-1\) edges. Replace each root graph edge by its walk and add the two short walks to the endpoints. The total length is at most \(2R+(|S|-1)(2R+1)=|S|(2R+1)-1\). \(\square\)

### The neighbourhood has the core defect

Let \(\mathcal N_\rho(G,S)\) be the set of vertices at distance at most \(\rho\) from \(S\), with distance to \(S\) taken as infinite if \(S\) is unreachable. Use
\[
 R(B,N)=N+4(2B+1),\qquad D(B,N)=N(2R(B,N)+1),\qquad
 M(B,N)=\max\{N+2B,\max_{0\le t\le B}W(D(B,N),t)\}.
\]
The radius includes \(2B+1\) four-layer bands above distance \(N\) from the core. At most \(N\) roots give the diameter bound. The two terms in \(M(B,N)\) bound the size of the core with the marked endpoints and the size of an induced witness, respectively. In fact \(M(B,N)=W(D(B,N),B)\).† For fixed \(D\), \(W(D,t)=2(t+2D+1)\sum_{i=0}^t(2D+1)^i\) is nondecreasing in \(t\), and \(W(D,B)\ge2(B+2D+1)>N+2B\), since \(D=D(B,N)\ge N\).

**Proposition 6.** Let \(G\) be a finite simple graph and \(B,N\in\mathbb N\) satisfy \(b(G)\le B\) and \(p_G(N)=p_G(M(B,N))\). For every \(S\subseteq V(G)\) with \(|S|\le N\) and \(b(G[S])=p_G(N)\),
\[
 b\bigl(G[\mathcal N_{R(B,N)}(G,S)]\bigr)=p_G(N).
\]

**Proof.** Put \(R=R(B,N)\), \(D=D(B,N)\), and \(t=p_G(N)\). A shortest path from a vertex of the neighbourhood to \(S\) stays in the neighbourhood. Proposition 5 bounds each component diameter by \(|S|(2R+1)\le D\). If the neighbourhood had defect greater than \(t\), Proposition 3 would find an induced witness of order at most \(W(D,t)\le M(B,N)\), since \(t\le B\). Its defect in \(G\) is at least its defect in the neighbourhood and at most \(p_G(M(B,N))=t\), a contradiction. The neighbourhood contains \(S\), so its defect is at least \(t\). \(\square\)

## Capping the graph and extending a colouring

Put \(r_{G,S,R}(x)=\min\{\operatorname{dist}_G(x,S),R+1\}\). The height is zero on \(S\), and \(r\le\rho\) describes \(\mathcal N_\rho(G,S)\) for \(0\le\rho\le R\).

For any height function \(r:V(G)\to\mathbb N\), layer \(a\), and bit assignment \(\beta\), define \(C(G,r,a,\beta)\) on \(V(G)\sqcup\{z_0,z_1\}\). The interior consists of vertices of height strictly less than \(a\). Keep every original edge within the interior, add the adjacent representatives \(z_0,z_1\), and join an interior vertex \(x\) to \(z_i\) if \(x\) has a neighbour \(y\) at height \(a\) with \(\beta(y)=i\). All original vertices at or above \(a\) are isolated in \(C\). The designated assignment \(\bar\beta\) uses \(\beta\) on original vertices and bit \(i\) at \(z_i\). We say that \(\beta\) has its neighbourhood errors inside \(S\) when every error in \(G[\mathcal N_R(G,S)]\) has both endpoints in \(S\).

**Proposition 7.** For every finite simple \(G\), \(S\subseteq V(G)\), \(R,a\in\mathbb N\) with \(0<a\le R\), and bit assignment \(\beta\) with its neighborhood errors inside \(S\), put \(r=r_{G,S,R}\) and \(C=C(G,r,a,\beta)\). Then, regarding original vertices as vertices of the cap,
\[
 \mathcal E_C(\bar\beta)\subseteq\mathcal E_{G[S]}(\beta).
\]

**Proof.** Every retained original edge is in the neighbourhood. If it is an error of \(\bar\beta\), its endpoints lie in \(S\). For an attachment \(xz_i\), take the original neighbour \(y\) at height \(a\) with \(\beta(y)=i\). The edge \(xy\) lies in the neighbourhood. If \(\beta(x)=i\), it is an error with \(y\notin S\) because \(a>0\). Hence every attachment has different endpoint bits, as does \(z_0z_1\). \(\square\)

**Proposition 8.** For every finite simple \(G\), \(S\subseteq V(G)\), \(R,a\in\mathbb N\) with \(0<a\le R\), and bit assignment \(\beta\) with its neighborhood errors inside \(S\), suppose
\(\lvert\mathcal E_{G[\mathcal N_R(G,S)]}(\beta)\rvert=b(G[S])\).
For \(r=r_{G,S,R}\) and \(C=C(G,r,a,\beta)\),
\[
 b(C)=b(G[S]).
\]

**Proof.** The cap contains \(G[S]\), so its defect is at least \(b(G[S])\). By Proposition 7, the errors of \(\bar\beta\) are among the original errors on \(G[S]\), and their count is at most the stipulated neighbourhood count \(b(G[S])\). \(\square\)

Define the cap height by \(\psi(x)=\min\{r(x),a\}\) on original vertices and \(\psi(z_i)=a\).

**Proposition 9.** Let \(G\) be a simple graph, \(a\in\mathbb N\), \(\beta\) a bit assignment and \(r:V(G)\to\mathbb N\) such that \(r(y)\le r(x)+1\) for every ordered pair of adjacent vertices \(x,y\). Then
\[
 \forall x,y\in V(C(G,r,a,\beta)),\qquad
 xy\in E(C(G,r,a,\beta))\ \Longrightarrow\ \psi(y)\le\psi(x)+1.
\]

**Proof.** Retained edges satisfy the bound for \(r\), and the two cap vertices have equal height. An attachment starts below \(a\) at a vertex with an original neighbour at \(a\). The one-step bound puts that vertex at \(a-1\). \(\square\)

### Small subgraphs of a cap

If the original edges change height by at most one, edges of the cap move by at most one layer at a time. On fewer than \(a\) selected vertices, a component that meets a representative at height \(a\) cannot reach an error at height zero. Components have no edges between them, so each can use its own bit assignment.

**Proposition 10.** Let \(G\) be a finite simple graph, \(r:V(G)\to\mathbb N\) change by at most one on edges, \(a\in\mathbb N\), \(\beta\) be a bit assignment, and \(S\subseteq V(G)\) consist of vertices of height zero. For \(C=C(G,r,a,\beta)\) suppose that \(\mathcal E_C(\bar\beta)\subseteq\mathcal E_{G[S]}(\beta)\) under the original-vertex inclusion. Then
\[
 \forall n\in\mathbb N,\qquad n<a\ \Longrightarrow\ p_C(n)\le p_G(n).
\]

**Proof.** Fix \(U\subseteq V(C)\) with \(|U|\le n<a\). Choose an assignment minimising errors on \(G[U\cap V(G)]\). Use \(\bar\beta\) on the components of \(C[U]\) that meet a representative and use the same minimising assignment on the other components. A designated error in a component that meets a representative would give a path from height zero to height \(a\). By Proposition 9 the path needs at least \(a\) edges, but a simple path has at most \(|U|-1<a\) edges. Thus all remaining errors lie in components without representatives. Each is a distinct error edge of the assignment on the selected original vertices, which has at most \(p_G(n)\) errors. Taking the maximum over \(U\) proves the bound. \(\square\)

### Extending the four-colouring

For a height function \(r\), boundary layer \(a\), and set \(T\) of original vertices, write \(O=T\cap\{x:r(x)\ge a+4\}\).

**Proposition 11.** Let \(G\) be finite and simple, let \(r:V(G)\to\mathbb N\), \(a\in\mathbb N\), let \(\beta,\sigma\) be bit assignments, and let \(T\subseteq V(G)\). Suppose that:

- \(r\) changes by at most one on edges. This confines edges leaving the retained interior to the first boundary layer.
- \(\beta\) is proper on edges with both ends at height \(a\). Its two bits can therefore be relabelled by the two cap colors on that layer.
- every \(\sigma\)-error has both endpoints in \(T\). The marked set then includes any remaining conflict of the exterior assignment.
- \(T\) avoids the heights \(a,a+1,a+2,a+3\). This places all marked vertices above the boundary at height at least \(a+4\), out of reach of a boundary edge. Marked vertices below \(a\) are still allowed. Since a \(\sigma\)-error has both endpoints in \(T\) and adjacent heights differ by at most one, each such error lies wholly below \(a\) or has both ends in \(O\).
- \(G[O]\) is bipartite. A proper bit coloring on \(O\) lets these distant vertices reuse the two cap colors.

For every proper coloring \(\gamma:V(C(G,r,a,\beta))\to\mathcal K\), with \(|\mathcal K|=4\),
\[
 \exists\ \text{proper }\widehat\gamma:V(G)\to\mathcal K,\qquad
    \forall x\in V(G),\quad r(x)<a\ \Longrightarrow\ \widehat\gamma(x)=\gamma(x).
\]

**Proof.** Define \(\lambda(i)=\gamma(z_i)\). The cap edge makes these two colours distinct. Let \(\mu\) map the bits bijectively to the complementary pair and let \(\tau\) be a proper bit colouring of \(G[O]\). Set
\[
 \widehat\gamma(x)=
 \begin{cases}
 \gamma(x),&r(x)<a,\\
 \lambda(\beta(x)),&r(x)=a,\\
 \lambda(\tau(x)),&x\in O,\\
 \mu(\sigma(x)),&r(x)>a,\ x\notin O .
 \end{cases}
\]

In the plateau application, \(\beta\) minimises errors in the core neighbourhood, \(\sigma\) minimises errors on \(G\), and \(T\) contains the endpoints of the errors of \(\sigma\). The two representative colours form the cap pair. The table shows how the assignments use the two colour pairs by height.

~~~text
Height                Position in G                   Colours in the extension
0                     core S, inside the cap          keep the cap colouring
1 through a−1         rest of the retained interior   keep the cap colouring
a          ┐          boundary, represented by z₀,z₁  cap pair, using β
a+1 to a+3 ┘          rest of the clean band           complementary pair, using σ
a+4 and above         marked set O                     cap pair, using τ
a+4 and above         all remaining vertices          complementary pair, using σ
~~~

Edges below \(a\) were retained. An edge leaving the interior reaches height \(a\) and corresponds to an edge to the representative of its boundary bit. On layer \(a\), \(\beta\) is proper. An edge from that layer upwards reaches height \(a+1\), outside \(O\), where its endpoint uses the complementary pair. Above \(a\), edges within \(O\) are proper by \(\tau\), and edges crossing out of \(O\) join vertices coloured from different pairs. A \(\sigma\)-error wholly above \(a\) would have both endpoints in \(T\), and the clean band would put both in \(O\). \(\square\)

**Proposition 12.** Let \(G\) be finite and simple, \(S\subseteq V(G)\), \(R,a\in\mathbb N\) with \(0<a\le R\), and \(\beta,\sigma\) be bit assignments. Put \(r=r_{G,S,R}\), and suppose that \(\beta\) has its neighborhood errors inside \(S\), that \(T\subseteq V(G)\) contains both endpoints of every \(\sigma\)-error and avoids heights \(a\) through \(a+3\), and that \(G[O]\) is bipartite. Then
\[
 \chi(C(G,r,a,\beta))\le4\ \Longrightarrow\ \chi(G)\le4.
\]

**Proof.** Truncated distance changes by at most one along an edge. An edge with both ends at height \(a\) lies in the neighbourhood. If its endpoints agreed under \(\beta\), they would both lie in \(S\), contrary to \(a>0\). Apply Proposition 11. \(\square\)

**Proposition 13.** Let \(V\) be a set, \(r:V\to\mathbb N\), \(T\subseteq V\) finite, and \(h,w,m\in\mathbb N\) with \(|T|<m\). Then
\[
 \exists j_{\mathrm b}<m,\qquad \forall x\in T,\quad
 r(x)\notin[h+wj_{\mathrm b},h+wj_{\mathrm b}+w).
\]

**Proof.** The half-open bands are disjoint. If each contained the height of a vertex of \(T\), one vertex from each would give at least \(m\) vertices in \(T\), a contradiction. This includes \(w=0\), when all bands are empty and \(m>0\) by hypothesis. \(\square\)

**Proposition 14.** Let \(G\) be finite and simple, \(S,T\subseteq V(G)\), \(N,R,a\in\mathbb N\), and \(\beta,\sigma\) be bit assignments. Put \(r=r_{G,S,R}\). Suppose that:

- \(N<a\) and \(a+3\le R\);
- \(\beta\) has its neighborhood errors inside \(S\), and \(\lvert\mathcal E_{G[\mathcal N_R(G,S)]}(\beta)\rvert=b(G[S])\);
- every \(\sigma\)-error has both endpoints in \(T\);
- \(T\) avoids the heights \(a\) through \(a+3\), and \(G[O]\) is bipartite.

Then there exists a graph \(C\) on \(V(G)\sqcup\{z_0,z_1\}\) with
\[
 b(C)=b(G[S]),\qquad
 \bigl(\forall n\in\mathbb N,\ n\le N\ \Longrightarrow\ p_C(n)\le p_G(n)\bigr),\qquad
 \bigl(\chi(C)\le4\ \Longrightarrow\ \chi(G)\le4\bigr).
\]

**Proof.** Take \(C=C(G,r,a,\beta)\). Proposition 8 gives the defect equality. By Proposition 7 the designated errors lie in \(S\), so Proposition 10 gives the small-profile bound since \(n\le N<a\). Proposition 12 gives the colouring implication. The inequality \(a+3\le R\) keeps the four selected layers within the neighbourhood. The cap edges and boundary properness use \(a\le R\). \(\square\)

### Replacement at a plateau

**Proposition 15.** Let \(G\) be a finite simple graph and \(B,N\in\mathbb N\), with \(b(G)\le B\) and \(p_G(N)=p_G(M(B,N))\). Then there is a graph \(C\) on \(V(G)\sqcup\{z_0,z_1\}\) such that
\[
 b(C)=p_G(N),\qquad
 \bigl(\forall n\in\mathbb N,\ p_C(n)\le \min\{p_G(n),p_G(N)\}\bigr),
 \qquad
 \bigl(\chi(C)\le4\ \Longrightarrow\ \chi(G)\le4\bigr).
\]

**Proof.** Let \(t=p_G(N)\), \(R=R(B,N)\), and take \(S\) of size at most \(N\) attaining \(t\). The neighbourhood has defect \(t\) by Proposition 6. Choose \(\beta\) to minimise errors in the neighbourhood and extend it arbitrarily to all of \(G\). Its restriction to \(S\) costs at least \(t\), so all neighbourhood errors lie inside \(S\).

Choose \(\sigma\) to minimise errors on all of \(G\) and let \(T\) be the endpoints of its errors. Then \(|T|\le2B\). Proposition 13 finds a band missing \(T\) among the \(2B+1\) disjoint four-layer bands starting at \(N+1\) and ending at \(R\). Write \(a\) for the first layer in the chosen band and let \(O=T\cap\{x:r_{G,S,R}(x)\ge a+4\}\).

The disjoint sets \(S,O\) have a union of order at most \(N+2B\le M(B,N)\). Every bit assignment makes at least \(t\) errors inside \(S\) and at least \(b(G[O])\) inside \(O\). The subgraph induced by their union has defect at most \(t\) by the plateau equality, so \(b(G[O])=0\).

By Proposition 14, \(b(C)=t\), \(p_C(n)\le p_G(n)\) for \(n\le N\), and a four-colouring of \(C\) gives one of \(G\). For \(n>N\), \(p_C(n)\le t=p_G(N)\le p_G(n)\). Since \(p_C(n)\le t\) at all sizes, \(p_C(n)\le\min\{p_G(n),t\}\) for every \(n\). \(\square\)

### Example of strict descent †

Take \(G=K_5\sqcup C_g\), where \(g\) is odd and \(g>M(5,5)\). A maximum cut of \(K_5\) splits its vertices \(2+3\), so four of its ten edges remain uncut. The cycle adds one deletion, giving \(b(G)=5\). With \(B=N=5\), every set of at most \(M(5,5)\) vertices misses part of the cycle, so its cycle subgraph is bipartite. The clique attains the plateau value four at both test sizes. Choose the clique as \(S\). The cap retains the clique and isolates the entire cycle. The two representatives form a separate edge. The defect falls to four, and the cap still requires five colours. Since the odd cycle is disconnected from the core, the boundary is empty and the cap's representatives need no edges to original vertices.

## The common budget

**Proposition 16.** For every finite simple \(G\) and every \(B\in\mathbb N\),
\[
 \chi(G)>4,\quad b(G)\le B
 \quad\Longrightarrow\quad p_G(2B)>0 .
\]

**Proof.** Choose an optimal bit assignment and let \(T\) consist of both endpoints of its errors. Then \(|T|\le2B\), and the complement of \(T\) inherits a proper bit colouring. If \(G[T]\) were bipartite, two further colours on \(T\) would give a four-colouring of \(G\). Thus \(b(G[T])>0\) and \(p_G(2B)>0\). \(\square\)

**Proposition 17.** For every nondecreasing \(u:\mathbb N\to\mathbb N\) and \(B\in\mathbb N\),
\[
 0<u(0),\quad u(B)\le B
 \quad\Longrightarrow\quad
 \exists s<B,\quad u(s)=u(s+1).
\]

**Proof.** If all \(B\) transitions were strict, then \(u(B)\ge u(0)+B\ge B+1\). This contradicts \(u(B)\le B\). \(\square\)

### The staircase

For the graph argument, \(p\) is the profile of a finite graph requiring more than four colours, and \(q\) is the profile of its cap. The bound \(B\) applies to the entire profile. The first size test is at \(\delta(B)=2B\), and the second sample after \(N\) is at \(\mathcal M(B,N)=M(B,N)\). Proposition 18 uses only the positivity and replacement properties of these profiles.

**Proposition 18.** Let \(\mathscr P\) be a family of nondecreasing functions \(p:\mathbb N\to\mathbb N\), each individually bounded. Let \(\delta:\mathbb N\to\mathbb N\) and \(\mathcal M:\mathbb N^2\to\mathbb N\) satisfy \(N\le\mathcal M(B,N)\) for all \(B,N\in\mathbb N\). Assume the following for every \(B,N\in\mathbb N\) and \(p\in\mathscr P\) with \(p(n)\le B\) for all \(n\):

- \(p(\delta(B))>0\).
- If \(p(N)=p(\mathcal M(B,N))>0\), there is \(q\in\mathscr P\) with \(q(n)\le\min\{p(n),p(N)\}\) for all \(n\).

Then
\[
 \exists f:\mathbb N\to\mathbb N,\qquad
 f\text{ is nondecreasing},\quad f(n)\to\infty,\quad
 \forall p\in\mathscr P\ \exists n\in\mathbb N,\quad p(n)>f(n).
\]

**Proof.** Start with \(\theta_0=0\). At stage \(j\), put \(B=j+1\) and define
\[
 n_0=\max\{\theta_j,\delta(B)\},\qquad
 n_{s+1}=\mathcal M(B,n_s)\quad (0\le s<B),\qquad
 \theta_{j+1}=n_B+1.
\]
The sample sizes are nondecreasing. Hence \(\theta_{j+1}>\theta_j\), and \(f(n)=\max\{j:\theta_j\le n\}\) is well-defined, nondecreasing and divergent. All \(B+1\) samples of stage \(j\) lie in \([\theta_j,\theta_{j+1})\), where \(f=j\).

Induct on the bound \(j\) to exclude \(p\in\mathscr P\) with \(p(n)\le\min\{f(n),j\}\) everywhere. A profile with bound zero violates \(p(\delta(0))>0\). For the step, suppose \(p(n)\le\min\{f(n),j+1\}\) everywhere. Then \(p(n_0)>0\) and \(p(n_B)\le j\). By Proposition 17, applied to the nondecreasing sequence of sample values (constant after sample \(B\)), some adjacent samples agree at a positive value \(p(n_s)\le j\). Use the replacement hypothesis at \(N=n_s\) to find \(q\in\mathscr P\) with \(q(n)\le p(n)\le f(n)\) and \(q(n)\le p(n_s)\le j\) at every \(n\). The induction hypothesis excludes \(q\). Each \(p\in\mathscr P\) has a finite bound, so the induction excludes every \(p\) beneath \(f\). \(\square\)

### The finite four-colour guarantee

**Proposition 19.**
\[
 \exists f:\mathbb N\to\mathbb N,\qquad
 f\text{ is nondecreasing},\quad f(n)\to\infty,\quad
 \forall\text{ finite simple }G,\quad
   \bigl(\forall n\in\mathbb N,\ p_G(n)\le f(n)\bigr)
            \ \Longrightarrow\ \chi(G)\le4.
\]

**Proof.** Let \(\mathscr P\) consist of profiles of finite simple graphs requiring more than four colours. They are nondecreasing and bounded. If \(p_G\le B\) everywhere, evaluating at \(|V(G)|\) gives \(b(G)\le B\). Take \(\delta(B)=2B\) from Proposition 16 and \(\mathcal M(B,N)=M(B,N)\ge N\). Proposition 15 gives the replacement profile, which belongs to \(\mathscr P\) because a four-colouring of the cap would four-colour the original graph. Proposition 18 now gives the budget. \(\square\)

### From finite to arbitrary graphs

**Proposition 20.** Let \(f:\mathbb N\to\mathbb N\) be nondecreasing and suppose that for every finite simple graph \(H\), the inequalities \(p_H(n)\le f(n)\) for all \(n\in\mathbb N\) imply \(\chi(H)\le4\). Then
\[
 \forall\text{ simple }G,\quad
 \bigl(\forall n\in\mathbb N,\ B_G(n)\le f(n)\bigr)
          \ \Longrightarrow\ \chi(G)\le4 .
\]

**Proof.** Suppose \(B_G(n)\le f(n)\) at every size. For any finite subgraph \(H\) of \(G\) and \(U\subseteq V(H)\) with \(|U|\le n\), the graph \(H[U]\) is a subgraph of \(G\) of exactly \(|U|\) vertices. Hence
\[
 b(H[U])\le B_G(|U|)\le f(|U|)\le f(n).
\]
Take the maximum over \(U\) to get \(p_H(n)\le f(n)\). By hypothesis, \(H\) is four-colourable.

Now apply de Bruijn–Erdős compactness. The finite subgraphs form a directed system under inclusion, since two have a finite union. Restricting colourings gives maps between their nonempty finite sets of four-colourings. Compactness gives a compatible family of colourings. Its values on singletons define a colouring of \(G\), and compatibility with the colouring of each single-edge subgraph gives distinct colours at the two ends. \(\square\)

De Bruijn and Erdős derive the compactness theorem from Rado's selection theorem. [de Bruijn and Erdős (1951), Theorems 1–2](https://www.renyi.hu/~p_erdos/1951-01.pdf#page=1)

### Proof of the two theorems

Take the nondecreasing divergent \(f\) from Proposition 19 and apply Proposition 20. Every graph obeying \(B_G(n)\le f(n)\) at all sizes is four-colourable. Therefore each graph of infinite chromatic number violates the budget at some size. \(\square\)

## Examples and limits of the local arguments †

Any budget tending to infinity eventually allows one deletion. A sufficiently long odd cycle then obeys the budget, since every proper subgraph is bipartite and the cycle itself costs one. Thus a guarantee of this form needs at least three colours.

Take finite graphs of girth greater than a prescribed \(n\) and unbounded chromatic numbers. Each has \(p_G(n)=0\), since its subgraphs on at most \(n\) vertices are forests. Their countable disjoint union has chromatic number \(\aleph_0\) and \(B_G(n)=0\). [Erdős (1959), p. 35](https://www.renyi.hu/~p_erdos/1959-06.pdf#page=2)

In \(K_4\) every two triangles share an edge, so the largest edge-disjoint odd-cycle packing has size one. The best cut splits the vertices \(2+2\) and leaves two edges uncut, so the defect is two. Counting disjoint odd cycles alone therefore misses some of the errors that a witness for Proposition 3 must force.

For Proposition 1, the candidate count \(2D+1\) is sharp when \(F=\varnothing\), \(t=0\), and \(D\ge1\). In \(C_{2D+1}\) any edge can be the unique error, by alternating along the even path obtained by removing that edge. Therefore \(Q\) must contain every edge.

Take a path of length \(a\ge1\) rising from height zero to height \(a\). Attach a second height-zero vertex to its start and give the core edge equal bits while alternating along the path. In the cap, keep the \(a\) vertices on the path below the boundary, their representative, and the second height-zero vertex. The resulting component uses \(a+2\) vertices, the first size at which it can meet a representative and contain the designated error. The component is a tree and has defect zero.

If designated errors occur above height zero, the cap's profile can exceed the original profile. Take a centre at height three and two leaves at height four with different bits. Cap at \(a=4\). The cap contains the centre and both representatives as a triangle, so \(p_C(3)=1\), whereas the original tree has \(p_G(3)=0\). An attachment is a designated error outside the height-zero set.

Put all of \(K_5\) at height \(a+4\) and take \(T=V(K_5)\). The clean band and the boundary conditions hold, but \(O\) induces \(K_5\). The cap has just its representative edge and isolated vertices, so it cannot detect the original failure of four-colourability.

## How fast the budget grows †

Write \(L_k(n)\) for the \(k\)-fold natural logarithm. For the staircase constructed above,
\[
 f(n)\sim 2\sqrt{\frac{L_2(n)}{L_3(n)}}\qquad(n\to\infty),
 \qquad
 \lfloor L_3(n)\rfloor\le f(n)\qquad(n\ge3).
\]

For stage \(B\ge1\), start at \(N_0=\max\{\theta_{B-1},2B\}\), take \(N_{s+1}=M(B,N_s)\) for \(0\le s<B\), and set \(\theta_B=N_B+1\). Start with \(\theta_0=0\). If \(k=2D(B,N)+1=2N(2N+16B+9)+1\), the formula for \(M\) reduces to
\[
 M(B,N)=2(B+k)\sum_{i=0}^B k^i .
\]
At stage one, \(N_0=2\) and \(k=117\), so \(\theta_1=2(118)^2+1=27{,}849\). At stage two, let \(P(x)=2(k+2)(k^2+k+1)\) with \(k=4x^2+82x+1\). Then
\[
 P(27849)=59844785906317990650763752450,\qquad
 \theta_2=P(P(27849))+1\approx 5.88\times 10^{174}.
\]

For \(B\ge2\), \(\theta_{B-1}\ge \max(27849,2B)\), since the thresholds increase by at least \(2B+1\) at stage \(B\). Thus \(N_0=\theta_{B-1}\). At all samples, \(4N^2\le k\le30N^2\) and \(B\le k\). The geometric sum is at most \(2k^B\). Consequently,
\[
 N^{2(B+1)}\le M(B,N)<M(B,N)+1\le9k^{B+1}\le N^{3(B+1)}.
\]
Apply the power bounds at each of the \(B\) steps, using the bound on \(M+1\) at the last step. Taking two logarithms and writing \(H_j=L_2(\theta_j)\) gives
\[
 B\log(2(B+1))\le H_B-H_{B-1}\le B\log(3(B+1)).
\]
Summing from \(B=2\) to \(j\) and comparing \(\sum B\log B\) with its integral gives \(H_j=\tfrac12 j^2\log j+O(j^2)\). For \(j=f(n)\), we have \(H_j\le L_2(n)<H_{j+1}\) once \(j\ge1\). It follows that \(L_2(n)\sim\tfrac12 j^2\log j\) and \(L_3(n)\sim2\log j\). Their ratio gives the claimed equivalent for \(f(n)\).

For the pointwise bound, the first thresholds give \(H_1<e\) and \(H_2<e^2\). For \(B\ge3\),
\[
 B\log(3(B+1))\le B^2\le(e-1)e^{B-1}.
\]
Both inequalities hold at \(B=3\). The logarithm increases by less than one when \(B\) increases by one, and the successive ratios of \(B^2\) are at most \(16/9<e\). Induction now gives \(H_j\le e^j\), or \(\theta_j\le\exp(\exp(\exp j))\) for \(j\ge1\). For \(n\ge3\) with \(\lfloor L_3(n)\rfloor\ge1\), use \(j=\lfloor L_3(n)\rfloor\) in this bound to get \(\theta_j\le n\). When the floor is nonpositive, \(f(n)\ge0\) suffices.

### Consequences for Problem 3 †

This budget excludes \(B_G(n)=O(L_k(n))\) for a graph of chromatic number \(\aleph_0\) and every fixed \(k\ge3\). Indeed, \(L_k(n)=O(L_3(n))\) for those \(k\), and \(L_3(n)=o(f(n))\). So the profile would obey \(f\) at all sizes \(n\ge m\) for some \(m\). To handle small sizes, use \(B_G(n)=o(n)\). There can be only boundedly many vertex-disjoint odd cycles of length at most \(m\). The union of \(r\) such cycles has order between \(3r\) and \(mr\) and needs at least \(r\) deletions. For arbitrarily large \(r\) this would contradict sublinearity. Remove the vertices of a maximal such family. The remaining graph is bipartite on every set of fewer than \(m\) vertices and obeys the budget at all larger sizes. It is four-colourable. Restoring the finitely many removed vertices keeps the chromatic number finite.

The scales \(L_1(n)\) and \(L_2(n)\) both grow faster than this staircase, so this argument leaves those two cases of Problem 3 undecided. For the three-colour argument sketched in Appendix B.2, Adamczewski and Bloom suggest that a budget of order \(\log n/\log\log n\) may suffice. If that estimate holds, the same finite-deletion argument also excludes \(B_G(n)=O(\log\log n)\) for infinite chromatic number. [*FrontierMath Erdős*, Appendix B.2, discussion after Theorem 2](https://arxiv.org/html/2609.25050#A2.SS2)

## References

- P. Erdős, A. Hajnal and E. Szemerédi. *On almost bipartite large chromatic graphs*. In *Theory and Practice of Combinatorics*, Annals of Discrete Mathematics 12, 117–123, 1982. [Publisher](https://doi.org/10.1016/S0304-0208%2808%2973497-2) · [Proof of Lemma 2.1, p. 120](https://www.renyi.hu/~p_erdos/1982-11.pdf#page=4) · [Definition 3.1 and following discussion, p. 121](https://www.renyi.hu/~p_erdos/1982-11.pdf#page=5) · [Problem 3, p. 123](https://www.renyi.hu/~p_erdos/1982-11.pdf#page=7)
- P. Erdős. *On some of my favourite problems in graph theory and block designs*. Le Matematiche 45(1), 61–74, 1990. [Item 10, p. 68](https://lematematiche.dmi.unict.it/index.php/lematematiche/article/download/659/627/2559#page=8)
- V. Rödl. *Nearly bipartite graphs with large chromatic number*. Combinatorica 2, 377–383, 1982. [Publisher](https://link.springer.com/article/10.1007/BF02579434)
- P. Erdős. *Graph theory and probability*. Canadian Journal of Mathematics 11, 34–38, 1959. [p. 35](https://www.renyi.hu/~p_erdos/1959-06.pdf#page=2)
- N. G. de Bruijn and P. Erdős. *A colour problem for infinite graphs and a problem in the theory of relations*. Proceedings of the Koninklijke Nederlandse Akademie van Wetenschappen, Series A 54(5), and Indagationes Mathematicae 13(5), 371–373, 1951. [Theorems 1–2](https://www.renyi.hu/~p_erdos/1951-01.pdf#page=1)
- T. Adamczewski and T. F. Bloom. *FrontierMath Erdős*. arXiv:2609.25050, 2026. [Abstract](https://arxiv.org/abs/2609.25050)

## Appendix. Lean concordance

### Source and checks

The primary module is `Erdos74/Resolutions/Erdos74_118usd_22h.lean` in `tadamcz/erdos74` at commit `1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e`. It has 2,516 lines. The checkout pins Lean and Mathlib v4.28.0, with Mathlib revision `8f9d9cff6bd728b17a24e163c9402775d9e6a365`. The disproof is universe-polymorphic, with the graph quantifier taken at a fixed universe in each instance. [Primary module](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean) · [Lean toolchain](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/lean-toolchain) · [Mathlib pin](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/lake-manifest.json)

Repository CI reports a successful Lean build and Comparator check for that commit. Comparator checks `Erdos74.erdos_74.disproof` against the declaration in `Challenge.lean` and checks the axiom allowance. The adversarial review directly replayed the primary file with Lean 4.28.0 and reported exactly `propext`, `Classical.choice` and `Quot.sound`. During the first revision, Codex also replayed the source and inspected the built module's axiom list. The source checks apply to the formal theorem. The earlier fact check records that replay. [CI run 17](https://github.com/tadamcz/erdos74/actions/runs/35670032426) · [Comparator configuration](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/comparator.json) · [Review and check record](FACTCHECK.md)

### Definitions and proof locations

The docstring above `subgraphEdgeDistsToBipartite` should read “the set of minimum deletion costs, one for each finite `n`-vertex subgraph of `G`.” The definition itself has that scope. The exposition uses the equivalent induced-subgraph maximum. In finite arguments, retaining ambient vertices outside a selected set as isolates leaves the defect unchanged. The notation \(G\langle U\rangle\) makes that encoding explicit. For neighbourhoods, \(r_{G,S,R}\) is ordinary distance up to radius \(R\), with height \(R+1\) assigned to every vertex outside that radius.

Lines in the table refer to the primary module unless a different file is named.

| Exposition | Result and Lean declaration | Location |
|---|---|---|
| Main theorem and its proof | Disproof of the original assertion (`Erdos74.erdos_74.disproof`) | [2511](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2511) (proof), [Challenge.lean:88](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Challenge.lean#L88) (challenge statement) |
| Four-colourability theorem | Proposition 19 supplies the finite budget. Proposition 20 extends its guarantee to arbitrary graphs. | [2453](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2453) · [2395](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2395) |
| Proposition 1 | Short certificate for a fresh error (`E74.Witness.short_error_certificate`) | [829](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L829) |
| Proposition 2 | Bounded branching from a fixed set (`E74.Witness.bounded_branching_aux`) | [707](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L707) |
| Proposition 3 | Bounded induced witness (`E74.exists_bounded_diameter_witness`) | [911](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L911) |
| Proposition 4 | Connection between roots along a walk (private, `rootContact_connected_of_walk`) | [1102](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1102) |
| Proposition 5 | Diameter bound from a root cover (`E74.on_component_diameter_of_cover`) | [1131](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1131) |
| Proposition 6 | Equality of core and neighbourhood defect (`E74.defect_near_eq_of_plateau`) | [2142](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2142) |
| Proposition 7 | Containment of designated cap errors (`E74.cap_badGraph_le`) | [1567](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1567) |
| Proposition 8 | Equality of cap and core defect (`E74.cap_defect`) | [1598](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1598) |
| Proposition 9 | One-step height on the cap (`E74.capPotential_adj`) | [1496](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1496) |
| Proposition 10 | Comparison of small cap profiles (`E74.capGraph_profile_le`) | [1696](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1696) |
| Proposition 11 | Four-colour extension from the cap (`E74.capGraph_coloring_extends`) | [1778](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1778) |
| Proposition 12 | Four-colour transfer for truncated distance (`E74.cap_colorable_four`) | [1853](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1853) |
| Proposition 13 | Existence of a clean band (`E74.exists_clean_band`) | [1335](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1335) |
| Proposition 14 | Combined cap conclusions (`E74.exists_cap`) | [1882](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1882) |
| Proposition 15 | Replacement at a plateau (`E74.plateau_replacement`) | [2168](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2168) |
| Proposition 16 | Positive profile at twice the total bound (`E74.profile_pos_of_not_colorable_four`) | [672](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L672) |
| Proposition 17 | Adjacent equality (`E74.exists_adjacent_plateau`) | [1995](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1995) |
| Proposition 18 | Common staircase for bounded profiles (`E74.exists_avoiding_staircase_of_moduli`) | [2024](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2024) |
| Proposition 19 | Finite four-colour budget (`E74.exists_finite_profile_envelope`) | [2453](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2453) |
| Proposition 20 | Global four-colour transfer (`E74.colorable_four_of_finite_profile_exclusion`) | [2395](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2395) |
| Routine fact, monotonicity | Defect monotonicity (`E74.defect_mono`) | [234](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L234) |
| Routine fact, truncated distance | Neighbourhood height test (`E74.height_le_iff_mem_near`) | [1204](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1204) |
| Routine fact, endpoint count | Bound on the number of error endpoints (`E74.errorVertices_card_le`) | [598](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L598) |
| Routine fact, counting under injection | Error count under injective relabelling (private, `cap_errors_card_le_of_map`) | [1526](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L1526) |
| Routine fact, minimum deletion | Finite deletion–cut identity (`E74.defect_eq_minEdgeDistToBipartite`) | [2297](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2297) |
| Exact-size transfer in Proposition 20 | Exact-size profile transfer (`E74.profile_subgraph_le_of_spec_bound`) | [2381](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2381) |
| Isolates in Proposition 20 | Transfer across added isolates (`E74.defect_on_eq_minEdgeDist_subgraphOnFinset`) | [2351](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2351) |
| Divergent budget | Divergent budget excluding an infinite-chromatic witness (`E74.counterexample`) | [2492](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2492) |
| Exact-size definition | `Erdos74.SimpleGraph.subgraphEdgeDistsToBipartite` (the definition below the docstring) | [33–39](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L33-L39) |
| Compactness in Proposition 20 | Mathlib's `SimpleGraph.nonempty_hom_of_forall_finite_subgraph_hom`, applied to the complete graph on four colours | [Primary, 2403](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_118usd_22h.lean#L2403) · [Finsubgraph.lean, 154–188](https://github.com/leanprover-community/mathlib4/blob/8f9d9cff6bd728b17a24e163c9402775d9e6a365/Mathlib/Combinatorics/SimpleGraph/Finsubgraph.lean#L154-L188) |
| Pointwise divergence in the introduction | The alternate module proves the `b(H)+2` bound, existence of finite chromatic witnesses, and unbounded deletion cost. The introduction gives the extra padding argument for divergence. | [154–192](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_25usd_5h.lean#L154-L192) · [226–253](https://github.com/tadamcz/erdos74/blob/1e7c8d7a5c55df54c40662cc563bb2ee2c9ffb9e/Erdos74/Resolutions/Erdos74_25usd_5h.lean#L226-L253) |
