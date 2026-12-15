# Naslund's crossing problem — papers, data and code

**Evan Green** · ORCID [0009-0008-8898-4636](https://orcid.org/0009-0008-8898-4636)

This repository collects my work on Naslund's crossing problem: the rank of the "swap" (flip) tensor when only two kinds of rank-one pieces are allowed. It contains links to the papers (all on Zenodo with DOIs), notes on reproducibility, and a running record of open questions.

Progress on this problem feeds into lower bounds for non-commutative circuits, a classical route in circuit complexity.

## The problem

Let \( F_N \) be the order-4 tensor on \([N]^4\) given by

\[ F_N(i, j, k, l) = 1 \text{ if } i = l \text{ and } j = k, \text{ and } 0 \text{ otherwise} \]

(the swap tensor). Consider two "crossing" ways of splitting the four indices into pairs:

- cut 1: \(\{i, j\} \mid \{k, l\}\)
- cut 2: \(\{i, k\} \mid \{j, l\}\)

A crossing decomposition writes \( F_N = X + Y \), where \( X \) is a sum of \( r \) products \( a(i,j)\cdot b(k,l) \) and \( Y \) is a sum of \( c \) products \( a(i,k)\cdot b(j,l) \). The crossing rank \( P(N) \) is the smallest possible \( r + c \). The border crossing rank \( \underline{P}(N) \) is the same quantity when \( F_N \) only has to be a limit of such sums.

Naslund asked whether this rank grows faster than linearly, i.e. whether it is at least \( N^{1+\varepsilon} \) for some \( \varepsilon > 0 \). See E. Naslund, open problem list, Problem 12 (Journal of Combinatorial Theory, Series A, 2020), as restated in T. Karam, *The interplay between bounded ranks of tensors arising from partitions*, arXiv:2310.11356, Question 1.2.

## Papers

| # | Title / description | DOI | Main result |
|---|---------------------|-----|-------------|
| 1 | Exact determination of \( P(5) = 11 \) | [10.5281/zenodo.24490591](https://doi.org/10.5281/zenodo.24490591) | Exact crossing rank \( P(5) = 11 \) (characteristic 0). |
| 2 | Splitting the swap, II | [10.5281/zenodo.24515799](https://doi.org/10.5281/zenodo.24515799) | Rank trade-off curves, explicit constructions, and \( P(6) \le 14 \). |
| 3 | Uniform lower bound paper (v2, crediting Rossman–Zhu) | [10.5281/zenodo.24524131](https://doi.org/10.5281/zenodo.24524131) | Uniform lower bound \( 2N-2 \) (stronger for larger \( N \)); pins \( P(8) = 16 \). (v1: [10.5281/zenodo.24522729](https://doi.org/10.5281/zenodo.24522729)) |
| 3a | Companion archive (master draft, version history, reviews, notes) | [10.5281/zenodo.24522392](https://doi.org/10.5281/zenodo.24522392) | Full research record, including superseded attempts and adversarial reviews. |
| 4 | Rank-method barriers for Naslund's crossing problem | [10.5281/zenodo.24539035](https://doi.org/10.5281/zenodo.24539035) | Barriers showing which rank methods cannot exceed certain bounds. |
| 5 | Border crossing rank paper | [10.5281/zenodo.24583539](https://doi.org/10.5281/zenodo.24583539) | Results on border crossing rank, including \( \underline{P}(N) \ge 2N-2 \) and \( 8 \le \underline{P}(5) \le 9 \). |
| 6 | Formal statement of Conjecture 1 (Naslund's crossing problem) | [10.5281/zenodo.24733068](https://doi.org/10.5281/zenodo.24733068) | Precise, dated, citable formal statement of the main open conjecture. |
| 7 | Research record (working notes, AI development journal, review reports, exact certificates and verifiers), 21–30 Nov 2026 | [10.5281/zenodo.24522392](https://doi.org/10.5281/zenodo.24522392) (all versions); [10.5281/zenodo.24691491](https://doi.org/10.5281/zenodo.24691491) (this version V31) | Companion archive snapshot: working notes, AI journal, reviews, certificates and verifiers. |
| 8 | An inverse-core theorem for border crossing decompositions of the 5 × 5 swap tensor | [10.5281/zenodo.24847772](https://doi.org/10.5281/zenodo.24847772) | Inverse-core theorem: along every (3,5) approximation the inverse crossed cores stay bounded with limit rank ≤1, so at least two crossed singular values diverge. Confirms 8 ≤ \( \underline{P}(5) \) ≤ 9; Conjecture 1 (\( \underline{P}(5) = 9 \)) remains open. |
| 9 | Rate-uniform obstructions for mixed-flattening border decompositions, with applications to Naslund's crossing problem | [10.5281/zenodo.24988777](https://doi.org/10.5281/zenodo.24988777) | Quantitative evaluation inequality and kernel-obstruction results for mixed-flattening border decompositions (independent of relative degeneration rates). For the (3,5) split in dimension 5, excludes 11 of 21 Borel-fixed base fibers; reduces the border crossing rank question to 10 remaining fibers. Numerical value of \( \underline{P}(5) \) remains open. |
| 10 | Graph Tensor Conversion: Constructive Restrictions and Finite Obstructions (research checkpoint / dataset, version 0.4) | [10.5281/zenodo.25215037](https://doi.org/10.5281/zenodo.25215037) (this version); [10.5281/zenodo.25134598](https://doi.org/10.5281/zenodo.25134598) (all versions) | Incremental research checkpoint documenting investigations of constructive restrictions and finite obstructions for graph tensor conversion. |
| 11 | Explicit Restrictions and Finite Obstructions for the \( K_{3,3} \)-to-\( K_6 \) Graph Tensors (Manuscript 3.0) | [10.5281/zenodo.25218461](https://doi.org/10.5281/zenodo.25218461) (this version); [10.5281/zenodo.25218460](https://doi.org/10.5281/zenodo.25218460) (all versions) | Exact local-linear restrictions and finite obstructions between the six-party graph tensors associated with the \( K_{3,3} \)-to-\( K_6 \) conversion. |

All papers are preprints on Zenodo (not yet human-refereed). Search by ORCID for the latest versions.

## What is not claimed

These results do not resolve Naslund's open question (whether \( P(N) \) is superlinear). They improve known linear coefficients and establish exact values for small \( N \). The connection to circuit complexity is through non-commutative circuit lower bounds; no claim is made about separating P from NP.

## Work in progress (not yet proved)

- Border rank: \( 8 \le \underline{P}(5) \le 9 \); the only open case is type (3,5). Unresolved.
- Numerical experiments with calibrated optimisers find the known 9-term (3,6) degeneration from random starts. The best (3,5) attempt so far stops at an operator-norm residual of about 0.79, which points toward 9. This is numerical evidence, not a proof.

## How this work was done (AI use)

This research was carried out with substantial assistance from AI systems: Anthropic's Claude (computation, independent verification and adversarial review) and OpenAI's ChatGPT (as a second, independent researcher). Every result marked as proved has been checked independently, and the papers record what was verified and how. All errors are my own.

## Citing

Please cite the specific paper by its DOI (see the table above).

## Contact

Questions, corrections and collaboration are welcome; please open a Discussion or issue in this repository.

## Related work

- E. Naslund, open problem list, Problem 12 (Journal of Combinatorial Theory, Series A, 2020).
- T. Karam, arXiv:2310.11356, Question 1.2.
- Recent linear improvements (Singh).

---

*Repository created to improve discoverability of these Zenodo deposits.*
