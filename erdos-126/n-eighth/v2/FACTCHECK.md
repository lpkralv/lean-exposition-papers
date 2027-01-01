# Source locations and arithmetic

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. The FrontierMath Erdős archive credits OpenAI’s GPT-6 Astra with the Lean proofs of problem 126. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## Older reference locators

- Number theory. [ET34](https://www.renyi.hu/~p_erdos/1934-03.pdf), p. 609, Theorem I, the conjecture and Theorem III, and pp. 610–611, §§4–5. [E76](https://renyi.hu/~p_erdos/1977-28.pdf), p. 36, display (1) and the paragraph below it. [FG26](https://arxiv.org/html/2602.07545), §1, Theorem A and the following paragraph. [GST86](https://www.numdam.org/item/CM_1986__59_1_81_0.pdf), Theorems 1–2, Lemma 4 and §3. [EST88](https://www.numdam.org/item/CM_1988__66_1_37_0.pdf), Theorem 1 and its two-set consequence on pp. 38–39. [Ev84](https://link.springer.com/article/10.1007/BF01388644), article record, and the rational specialization in GST86, Lemma 4.
- Sieve. [Ga71](https://www.impan.pl/en/publishing-house/journals-and-series/acta-arithmetica/all/18/0/97714/a-larger-sieve), journal record. [CE04](https://www.math.tugraz.at/~elsholtz/WWW/papers/papers16actamathhungarica.pdf), Theorem 2 and its proof. [Stewart](https://uwaterloo.ca/pure-mathematics/sites/default/files/uploads/documents/prime_factors_integers_0.pdf), Lemma 2 and display (19).
- Kernels. [BJ15](https://journals.uwyo.edu/index.php/ela/article/download/1495/1495/), Theorem 1.1, §2.1, Schoenberg's criterion on p. 207 and the PDF footer. [BJ15 journal record](https://journals.uwyo.edu/index.php/ela/article/view/1495), publication date. [BJ14](https://arxiv.org/html/1803.04174), §2, Loewner's criterion. [Sch38](https://www.ams.org/tran/1938-044-03/S0002-9947-1938-1501980-0/S0002-9947-1938-1501980-0.pdf), §1, Euclidean embedding criterion. [Hong08](https://arxiv.org/html/0808.3550), Lemma 2.1. [MNST95](https://people.math.wisc.edu/hans/paper_archive/other_papers/hs121.pdf), §2, ultrametric inequality.
- Codes and rank. [Rankin](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/D866A2D35D9A5D97785614C19AF871A3/S2040618500033219a.pdf/the-closest-packing-of-spherical-caps-in-n-dimensions.pdf), Lemmas 1–2. [DGS77](https://www.math.unipd.it/~alvise/PHD_2024/LEZIONI/SPHERE/PDF/DELSARTE%20Spherical%20codes%20and%20designs.pdf), Theorem 4.3 and Examples 4.5–4.6. [BDHSS15](https://arxiv.org/html/1503.07228), §2.3, Levenshtein bounds. [Alon03](https://web.math.princeton.edu/~nalon/PDFS/extremal1.pdf), proof of Lemma 9.1. [Alon09](https://web.stanford.edu/class/cs114/readings/JL-Alon.pdf), proof of Lemma 2.2. [Balla23](https://arxiv.org/html/2305.19047), Corollary 2. [Rao19](https://homes.cs.washington.edu/~anuprao/pubs/codingtheory/lecture2.pdf), p. 1, greedy code bound.

## Arithmetic notes

The example script grouped points by valuation and oriented residue at each depth, kept classes with both colours, and accumulated node weights as integer multiples of \(\log p\). For \(\{1,3,5\}\), in pair order \((1,3),(1,5),(3,5)\), it verified that the exponentials of \(O\) and \(\kappa\) both equal \((2,3,4)\), and that the exponentials of \(V\) equal the exact ratios \((1/2,2/3,1/4)\).

| Bound \(B(s)\) | \(s-1\) | \(B(s-1)\) | \(2^{s-1}\) | \(s\) | \(B(s)\) | \(2^s\) |
|---|---:|---:|---:|---:|---:|---:|
| \(1024(s+1)^8\) | 56 | 114103456882689024 | 72057594037927936 | 57 | 131136595679248384 | 144115188075855872 |
| \(324(s+1)^6\) | 40 | 1539033774084 | 1099511627776 | 41 | 1778446285056 | 2199023255552 |
| \(3s^2+2\) | 7 | 149 | 128 | 8 | 194 | 256 |

The script tested every nonnegative integer up to each crossing. For the tail, the successive ratios of the first two bounds are \(((s+2)/(s+1))^8\) and \(((s+2)/(s+1))^6\). The third ratio is at most \(((s+1)/s)^2\) for \(s>0\). Each ratio or upper bound decreases and is already below 2 at its crossover.
