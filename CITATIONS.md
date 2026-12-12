# References and scope of the comparison

**Quarter v0.1 · 12 December 2026**

The [paper](Quarter-unified.pdf) uses the numbering of the published Fox–Huang–Sudakov article. Page references below are the printed journal pages.

## Main comparison

Jacob Fox, Hao Huang and Benny Sudakov, [On graphs decomposable into induced matchings of linear sizes](https://people.math.ethz.ch/~sudakovb/linear-induced-matchings.pdf), *Bulletin of the London Mathematical Society* 49 (2017), 45–57. [DOI](https://doi.org/10.1112/blms.12005) · [Preprint](https://arxiv.org/abs/1512.07852).

| Published source | What it establishes or asks | Relationship to this draft |
| --- | --- | --- |
| Theorem 1.2 and Section 2 | A sharp bound on the equal matching size above a quarter, with a parity distinction in $t$ and Kneser examples. | The scaled surplus bound $b\le1$ is consistent with this comparison. The new construction addresses the simultaneous order of the graph and the number of colours. |
| Theorem 1.3 and Corollary 3.2 | At equal size $n/4$, the general bound has leading coefficient six. The regular case attains coefficient two with additive two. Even powers of two give equality examples. | Quarter claims the sharp finite upper bound under a mean-size condition and uniqueness of the coloured extremisers. Credit for the examples belongs to the earlier work. |
| Section 5, first two questions, pp. 55–56 | Can the sharp bound hold in general? Can one interpolate between the Kneser and cube examples while retaining a surplus of order $n/\log n$? | Quarter Theorems 1–4 address both. The interpolation allows integer rounding for all large orders. For rational $c=p/q$, $n=2^{q\ell}$ permits exact $t=c\log_2 n$. |

## Additional references in Quarter

- **[2]** Soheil Behnezhad and Alma Ghafari, [Fully Dynamic Matching and Ordered Ruzsa–Szemerédi Graphs](https://arxiv.org/abs/2404.06069v4), 2024. The [paper](https://arxiv.org/pdf/2404.06069) uses prefix inducedness. Reversing the order gives the suffix convention. Section 5.2, Theorem 3, uses the endpoint overlap bound and treats fractions strictly above a quarter with fixed slack. The overlap count is prior work. Quarter uses the subsequent entropy splitting argument at the threshold.
- **[3]** Noga Alon, Ankur Moitra and Benny Sudakov, [Nearly complete graphs decomposable into large induced matchings and their applications](https://people.math.ethz.ch/~sudakovb/induced-matchings.pdf), *Journal of the European Mathematical Society* 15 (2013), 1575–1596. [DOI](https://doi.org/10.4171/JEMS/398). Section 3.2 uses entropy and reconstruction to bound missing edges in dense graphs. It gives useful methodological context for the selector argument.

## Related work checked for possible overlap

- Kevin Pratt, [A note on Ordered Ruzsa-Szemerédi graphs](https://arxiv.org/abs/2502.02455), 2025 preprint. The abstract and stated comparison concern polynomial exponents for matchings of some linear size, without preserving the exact fraction $1/4$ required for the ordered claim here.
- Borut Lužar, Edita Mačajová, Martin Škoviera and Roman Soták, [Strong edge colorings of graphs and the covers of Kneser graphs](https://arxiv.org/abs/2101.04768). The characterisation in the abstract concerns $k$-regular graphs using $2k-1$ colours. Quarter's equality case uses $2k$ colours and a specified number of vertices.
- Xidan Song and Ruifeng Cao, [Ordered Ruzsa-Szemeredi Numbers at Matching Size Two](https://arxiv.org/abs/2608.14695v2), arXiv:2608.14695v2 (2026). The abstract treats fixed matching size two, a different asymptotic question.

The comparison included targeted searches on induced matchings of linear size, strong edge colourings and ordered graphs. The material examined did not reveal a prior statement matching the full bounds and hypotheses. This check cannot establish priority or exclude unpublished work.

## Companion paper

[Weighted spectral bounds for induced matchings of linear size](https://github.com/breadslightlystale/induced-matchings-spectral) (Spectral v0.3) addresses the third question in Section 5 of Fox, Huang and Sudakov. At mean size at least $0.24n$ it gives $t=O(n/(\ln n)^{3.1})$, improving the power $7/4$ in Spectral v0.1. A polynomial saving at that fraction remains open here. The weighted paper gives its own proof of the entropy estimate from Quarter used in its uniform bound. Quarter does not depend on Spectral.
