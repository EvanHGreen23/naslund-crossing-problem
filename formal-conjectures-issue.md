# Naslund's crossing problem (R-rank of the swap tensor for the partitions 12|34 and 13|24)

## Problem source

- E. Naslund, open problem list, Problem 12. [EDIT: add the exact citation and link for Naslund's list]
- Restated as Question 1.2 in T. Karam, *The interplay between bounded ranks of tensors arising from partitions*, arXiv:2310.11356, https://arxiv.org/abs/2310.11356

## Informal statement

For a field \(\mathbb{F}\) and \(n \ge 1\), let \(T_n : [n]^4 \to \mathbb{F}\) be the swap tensor, \(T_n(x_1,x_2,x_3,x_4) = 1\) if \(x_1 = x_4\) and \(x_2 = x_3\), and 0 otherwise.

Let \(R = \{\{\{1,2\},\{3,4\}\}, \{\{1,3\},\{2,4\}\}\}\). An \(R\)-rank-one tensor is a product \(a(x_1,x_2)\cdot b(x_3,x_4)\) or a product \(a(x_1,x_3)\cdot b(x_2,x_4)\). The \(R\)-rank of \(T\) is the least number of \(R\)-rank-one tensors summing to \(T\).

**Question (Naslund):** Does there exist \(\varepsilon > 0\) such that the \(R\)-rank of \(T_n\) is at least \(c \cdot n^{1+\varepsilon}\) for all large \(n\)?

[EDIT: confirm that this matches the original wording exactly — the definition of \(T_n\), the field and the form of the bound.]

## Possible formalisation targets

1. The main open question above (open).
2. Exact small values as separate statements. [EDIT: list only values that are published, e.g. the \(R\)-rank of \(T_5\) over \(\mathbb{C}\) equals 11 (Green, Zenodo 10.5281/zenodo.24490591), with any other proved small values.]

## Related partial results (for the references field)

- E. Green, Zenodo DOIs: 
  - 10.5281/zenodo.24490591
  - 10.5281/zenodo.24515799
  - 10.5281/zenodo.24524131
  - 10.5281/zenodo.24539035
  - 10.5281/zenodo.24583539
- [EDIT: add the Rossman–Zhu reference, and any others you rely on.]

I am happy to help with the informal-to-formal translation of the definitions. I have not written the Lean statement myself, so I am not claiming this issue for formalisation.

---

*Home repository with full details: https://github.com/EvanHGreen23/naslund-crossing-problem*
