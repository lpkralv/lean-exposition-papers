# Checking the numerical example

> **Exposition record.** Louis P. Slothouber and the Lean Exposition project claim credit and responsibility only for the automatically generated exposition. Paul D. Hanna posed the question. Claude Opus 4.8 proved the limit in Lean in Epoch AI’s OEIS Open benchmark. Quotations and line numbers refer to the drafts under review.

Selected checks and revision notes for Version 2. The original review used AI readers.

## Exposition provenance

Louis P. Slothouber initiated the exposition. GPT models drafted and revised the text. Fable and Astra checked the proof and refereed the exposition. Sol and Terra read it without the Lean source. Sol also checked the prose. These were automated reviews.

## Fable round numerical checks

Run this Python 3 script from the review directory. It bisects the entropy equation, checks the floor with both bracket endpoints, and uses exact integers for the binomial coefficients, remainders and row sums. Decimal arithmetic gives the displayed precision for the curve table, the row proportions and the differences from the limit.

```python
from decimal import Decimal as D, getcontext
from math import comb

getcontext().prec = 55
ln2 = D(2).ln()

def entropy(q):
    if q == 0 or q == 1:
        return D(0)
    return -q*q.ln() - (1-q)*(1-q).ln()

lo, hi = D("0.5"), D(1)
for _ in range(160):
    mid = (lo + hi) / 2
    if entropy(mid) > mid*ln2:
        lo = mid
    else:
        hi = mid
x = (lo + hi) / 2
c = x*ln2
limit = c.exp()
print(f"x* = {x:.20f}, c = {c:.20f}, exp(c) = {limit:.20f}")
print(f"Table crossing q = {x:.6f}")
print("Curve table: q, q log 2, H(q)")
for label, q in (("0", D(0)), ("1/2", D("0.5")), ("0.70", D("0.70")),
                 ("x*", x), ("0.85", D("0.85")), ("1", D(1))):
    print(f"{label:>4} {q*ln2:.6f} {entropy(q):.6f}")

first, last = 4, 1500
exceptions = []
for n in range(first, last + 1):
    k = int(n*x)
    assert k == int(n*lo) == int(n*hi)
    q = D(k) / n
    assert entropy(q) >= q*ln2
    coefficient, modulus = comb(n, k), 1 << k
    if coefficient >= modulus:
        exceptions.append((n, k, coefficient, modulus))
assert [row[0] for row in exceptions] == [5, 9, 18]
print(f"Entropy estimate reaches the modulus in all {last-first+1} floor columns ({first}..{last})")
print(f"Coefficient exceptions (n, k, coefficient, modulus): {exceptions}")

n = 100
coefficients = [comb(n, k) for k in range(n + 1)]
residues = [coefficient % (1 << k) for k, coefficient in enumerate(coefficients)]
total = sum(residues)
chosen = int(n*x) + 1
assert n*lo > 77 and n*hi < 78
assert 76 < n*x < chosen and coefficients[76] > 1 << 76
assert all(coefficients[k] < 1 << k for k in (77, chosen))
assert residues[77] == max(residues) and residues.count(residues[77]) == 1
print(f"n x* = {n*x:.2f}, k_n = {chosen}, a(n) = {total}")
print("k, coefficient, modulus, residue, log2(coefficient), % of a(n)")
for k in (76, 77, chosen):
    coefficient = coefficients[k]
    print(k, coefficient, 1 << k, residues[k],
          f"{D(coefficient).ln()/ln2:.2f}", f"{100*D(residues[k])/total:.1f}%")
print(f"Columns 67..87: {100*D(sum(residues[67:88]))/total:.1f}%")

def residue_sum(n):
    coefficient = 1
    total = 0
    for k in range(1, n + 1):
        coefficient = coefficient * (n - k + 1) // k
        total += coefficient & ((1 << k) - 1)
    return total

for n in (40000, 50000):
    root = (D(residue_sum(n)).ln() / n).exp()
    print(f"n = {n}, root = {root:.14f}, exp(c) - root = {limit-root:.1E}")
```

```text
x* = 0.77290780478065181279, c = 0.53573886571648542250, exp(c) = 1.70871028340514135966
Table crossing q = 0.772908
Curve table: q, q log 2, H(q)
   0 0.000000 0.000000
 1/2 0.346574 0.693147
0.70 0.485203 0.610864
  x* 0.535739 0.535739
0.85 0.589175 0.422709
   1 0.693147 0.000000
Entropy estimate reaches the modulus in all 1497 floor columns (4..1500)
Coefficient exceptions (n, k, coefficient, modulus): [(5, 3, 10, 8), (9, 6, 84, 64), (18, 13, 8568, 8192)]
n x* = 77.29, k_n = 78, a(n) = 59583652928737486938631
k, coefficient, modulus, residue, log2(coefficient), % of a(n)
76 79776075565900368755100 75557863725914323419136 4218211839986045335964 76.08 7.1%
77 24865270306254660391200 151115727451828646838272 24865270306254660391200 74.40 41.7%
78 7332066885177656269200 302231454903657293676544 7332066885177656269200 72.63 12.3%
Columns 67..87: 99.8%
n = 40000, root = 1.70864832516606, exp(c) - root = 6.2E-5
n = 50000, root = 1.70865906580943, exp(c) - root = 5.1E-5
```
