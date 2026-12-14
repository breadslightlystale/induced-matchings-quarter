# Induced matchings at and near a quarter

**AI-generated research draft for independent review · v0.1 · 12 December 2026**

**What is the sharp induced matching bound at the Ruzsa–Szemerédi quarter threshold?**

Theorems 1 and 2 address the Fox–Huang–Sudakov question for general graphs. If induced matchings partition the edges and have mean size at least n/4, the proposed maximum is bounded by 2 log₂ n + 2, with all equality cases classified. The upper bound allows unequal sizes and does not require regularity. Fox, Huang and Sudakov supplied the extremal examples.

**Full proof text** · [Quarter-unified.tex](Quarter-unified.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/induced-matchings-quarter/main/Quarter-unified.tex))

[Versioned release](https://github.com/breadslightlystale/induced-matchings-quarter/releases/tag/v0.1) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper](Quarter-unified.pdf) · [One-page summary](Quarter-summary.pdf) · [Evidence](Quarter-supplement.zip) · [LaTeX and BibTeX](Quarter-source.zip)

[Release notes](RELEASE-v0.1.md) · [Reference checks](CITATIONS.md) · [Questions and corrections](#questions-and-corrections)

How many induced matchings can partition the edges of a graph when their mean size is at least a quarter of the vertex count? This paper proposes a sharp bound and classifies every equality case.

An **induced matching** is a set of disjoint edges whose endpoints span exactly those edges. Write $n$ for the number of vertices, $t$ for the number of matchings and $r$ for their mean size. The main upper bounds allow the matching sizes to differ.

## At a quarter

$$
r\ge n/4\quad\Longrightarrow\quad t\le 2\log_2 n+2.
$$

[Fox, Huang and Sudakov](https://people.math.ethz.ch/~sudakovb/linear-induced-matchings.pdf) proved the sharp bound for regular graphs with equal matching sizes and proposed it for general graphs at $r=n/4$. Their construction attains equality infinitely often. Quarter removes the regularity assumption and classifies equality, including the edge colouring.

For example, with 16 vertices the bound is 10. Take the even-parity binary words of length five. Join words that agree in exactly one coordinate. The coordinate and its common bit give ten colours, each containing four edges.

| Claim to check | Proposed result |
| --- | --- |
| Theorems 1–2 | Equality holds precisely for $t=2D$ and $n=2^{D-1}$ with odd $D\ge3$. The coloured graph is unique up to relabelling. |
| Theorem 3 | For every fixed $1\le c<2$ and integer sequence $t=c\log_2 n+O(1)$, equal matchings can exceed $n/4$ by order $n/\log n$ for every sufficiently large $n$. |
| Theorem 4 | At $t\sim2\log_2 n$ the positive surplus is $o(n/\log n)$. Also $t=O_A(\ln n)$ under $r\ge(n/4)(1-A/\ln n)$ for fixed $0<A<\pi^2/24$. |
| Theorem 5 | For edge-disjoint matchings of size $n/4$ induced only in their respective suffixes, $t\le4\log_2 n+2$. |

The first two questions in Section 5 of the Fox–Huang–Sudakov paper motivate the sharp bound and the construction. The best surplus coefficient for $1<c<2$ and the sharp ordered constant remain open in this work.

The companion paper [Spectral](https://github.com/breadslightlystale/induced-matchings-spectral) studies fixed fractions below a quarter. [How the results fit together](CITATIONS.md#companion-paper)

## Where a reviewer can help

For a fresh assessment, start with the [referee brief](Quarter-referee.md) before reading the [adversarial review](Quarter-review.md).

Check survival conditioning, the finite degree inequality, the strict induction for equality, padding at $c=1$ and the two limiting regimes.

## Reproducing the checks

Extract [Quarter-supplement.zip](Quarter-supplement.zip), enter the extracted folder and run the following commands.

```sh
sha256sum -c SHA256SUMS
sh verify.sh
```

On macOS use `shasum -a 256 -c SHA256SUMS`. Use Python 3.10 or newer with assertions enabled. The checks use only the Python standard library. The [source archive](Quarter-source.zip) includes build instructions. The [checksums](SHA256SUMS) cover the distributed files.

Equation (8) in Section 5 uses a rational certificate for 2,794 finite inequalities. Run `python3 -B certificate.py` to check that step alone. A second implementation uses bounds on the integral of $1/x$. The remaining tests are diagnostic.

## Questions and corrections

Please use this repository's **Issues** tab for objections, counterexamples, prior work and reproducibility problems. Give the version, page and first disputed equation or inference. For failed checks include the command, software versions and relevant output.

## Research and review

ChatGPT 6.3 Astra carried out the research and writing. Claude Opus 5.5 contributed peer review only. The human coordinator organised the exchanges and requested checks without independently verifying the mathematics. The adversarial review in this release is an AI assessment. The proof awaits independent specialist review.

This is an independent project. OpenAI is not the publisher. Model names imply no endorsement.

## Reuse

The project dedicates its original paper, summary, documentation, source files, code and verification data to the public domain under [CC0 1.0 Universal](LICENSE), to the extent permitted by law. You may copy, modify and redistribute this material, including commercially, without asking permission or providing attribution. Third-party works, dependencies and embedded fonts retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
