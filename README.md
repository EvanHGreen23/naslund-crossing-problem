# Naslund's Crossing Problem: Uniform Lower Bounds and Related Results

This repository collects results on **Naslund's Crossing Problem** (from Problem 12 in *Journal of Combinatorial Theory, Series A*, 2020), which concerns the minimum number of rank-1 tensors (under restricted bipartitions) needed to express a certain crossing tensor.

## Key Results

These preprints (developed with AI assistance, not yet human-refereed; verification via Lean/Python scripts) improve known bounds significantly.

### Papers on Zenodo

1. **Splitting the Swap, I: Exact determination of P(5) = 11**  
   DOI: [to be updated / see Zenodo for ORCID 0009-0008-8898-4636]  
   Posted: November 24, 2026  
   Shows P(5) = 11 exactly.

2. **Splitting the Swap, II: Rank trade-off curves, explicit constructions, and P(6) ≤ 14**  
   DOI: 10.5281/zenodo.24515799 (example; check full series)  
   Posted: November 24, 2026  
   Maps trade-off curves; upper bound P(6) ≤ 14.

3. **Uniform Lower Bound: 2N-2 (and stronger for larger N)**  
   Posted: November 25, 2026  
   Proves a uniform lower bound of 2N-2 for all N, 2N-1 for N≥4, and 2N for N≥5. Combined with known constructions, this pins P(8) = 16 exactly. This roughly doubles prior linear coefficients (e.g., Singh's ≈1.37N).  
   Novel ingredient: coupled coefficient identities that activate near the 2N barrier.

4. **Development Archive**  
   Contains 25 draft versions, 14 AI-generated adversarial review reports, Lean and Python verification scripts, and a log of superseded arguments/errors.

**Author:** Evan Green (ORCID: 0009-0008-8898-4636)  
Search Zenodo by ORCID for the full set of DOIs and latest versions.

## Why this matters

Naslund's problem is a concrete tensor-rank question. Progress here feeds into circuit complexity lower bounds (especially non-commutative circuits), which is one of the classic routes toward separating P from NP. A superlinear (or even stronger linear) bound on the crossing number translates into circuit lower bounds.

Prior best published improvements were modest linear factors; these results push closer to the trivial upper bound of ~2N.

## Verification

- Exact-arithmetic scripts and Lean formalization checks (building on related work).  
- Development archive documents the adversarial review process.

## Related Work

- Naslund (2020), J. Comb. Theory A, Problem 12.  
- Recent AI-assisted improvements (e.g., Singh et al. on alphaXiv, ~1.37N bounds).  
- Broader context: tensor methods in circuit complexity, P vs NP.

**Note:** These are preprints. Feedback, independent verification, and citations welcome. Contact via GitHub or the ORCID profile.

---

*Repository created to increase visibility of these Zenodo deposits outside the main Zenodo search index.*
