# Referee brief · Induced matchings at and near a quarter

**v0.1 · Independent review requested**

Read the [paper](Quarter-unified.pdf) before the review record. Please identify the first failed implication, if any, and say precisely which later conclusions depend on it. Distinguish an invalid proof, a false statement, a presentation defect and a result already in the literature. A smaller example or an alternative proof of a difficult step would be useful.

## Main targets

1. **Sections 1–3, pages 3–5.** Work with arbitrary degrees, isolates and an unknown stopping time. Derive the law of the next neighbour on survival. Verify the selector identity by conditioning on the bit, including both correction terms. Try to invalidate the conditional marker decomposition or the stopping charge when $d=0$, $g=1$ or $g=d+1$.
2. **Sections 4–5, pages 6–7.** Recompute the endpoint averages for both signs of $\delta$. Check the half-integral case of (6) and every term in the coefficients $L,M$. For $8\le t\le31$, audit the pair range, excluded pair, logarithm directions, discrete slopes and signed multiplier in (8). Test $t=9$ separately. Check $t<8$ without the program.
3. **Sections 6–7, pages 8–9.** Can a zero child, a strict child, a repeated word or a disconnected component escape the count induction? Determine when the matching injection is onto. Check the colouring up to relabelling, including $D=3$ and the first excluded even case.
4. **Sections 8–10, pages 10–12.** Retrace the finite surplus factor with isolates. Verify the involution on both levels at the cutoff, the ratio $H_j/W_j$, and the total discarded mass after padding. Treat $c=1$, odd $t$ and exact orders for rational $c$ separately.
5. **Sections 11–13, pages 13–15.** Reconstruct (12) under arbitrary tail conditioning. Check whether a different selector probability is allowed at every step. Track the entropy remaining after $k$ steps. Try $b$ bounded, $b$ oscillating and $b$ diverging to minus infinity arbitrarily slowly. Check the order of limits that gives $\pi^2/24$ and the strict inequality for $A$.
6. **Section 14, page 16.** Use only pairwise edge-disjointness and inducedness in the suffix. Test the first matching, splits modulo complementation, the sign of the defect count and the near-threshold subsequence estimate. Earlier matchings can violate full inducedness.

## Evidence and reporting

Extract the [supplement](Quarter-supplement.zip). Run `python3 -B certificate.py` for the computational step in Section 5 or `sh verify.sh` for the full replay. The [source archive](Quarter-source.zip) contains the manuscript and summary. Please compare the claimed contribution with the first two questions on pages 55–56 of [Fox, Huang and Sudakov](https://people.math.ethz.ch/~sudakovb/linear-induced-matchings.pdf).

Open an issue with the version, theorem and equation, the exact disputed step, and any replacement argument or counterexample. For a computational objection, include the command and software versions.
