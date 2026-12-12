# Adversarial review of Induced matchings at and near a quarter

**Quarter v0.1 · 12 December 2026 · AI review**

[Paper](Quarter-unified.pdf) · [Summary](Quarter-summary.pdf) · [Referee brief](Quarter-referee.md) · [Evidence](Quarter-supplement.zip) · [Reference checks](CITATIONS.md)

**Verdict.** I found no counterexample or unresolved proof gap in Theorems 1–5 under the graph conventions stated in this edition. The strongest reason to circulate the paper is Theorem 1. It gives the sharp finite constant under an average-size condition, with Theorem 2 identifying the entire coloured equality case. Theorem 3 supplies a second, independent reason to read the paper. It interpolates between the known examples. Optimality of its interior coefficients remains open.

The review included the full manuscript, its LaTeX source, all seven original programs, the recorded outputs and new checks written separately. It is an AI assessment. No independent human verification or formal proof is claimed.

## Issue found and correction

The introduction specified an edge partition, but the short statement of Theorem 5 and the beginning of Section 14 left edge-disjointness implicit. Read in isolation, an ordered list might permit repeated edges. For example, on four vertices one could repeat a single edge eleven times. Every suffix as a simple graph would still consist of this edge, yet $11>4\log_2 4+2=10$. This also breaks the first step of the defect count.

The release explicitly requires an edge partition in Theorem 5 and pairwise edge-disjointness in Section 14. This preserves the usual ordered Ruzsa–Szemerédi problem and the proof. I found no need to weaken any bound.

## 1. Entropy with an unknown stopping point

**Attack.** A long list favours high-degree tails. Treating all exposed colours as samples from the unconditional edge law would invalidate the proof. Discarding the list length without checking its sign is also unsafe.

**Check.** An oriented edge out of $u$ has probability $1/(2m)$ before conditioning. At step $i$ exactly the tails of degree greater than $i$ survive, and all their oriented edges retain equal weight. Swapping slots $i$ and $g$ preserves the prefix and survival. Consequently the joint laws of prefix and selected neighbour agree for either selector outcome. Neither neighbour has to be independent of the prefix.

The prefix and the selected neighbour reveal no information about the fair bit. The selected neighbour and current colour recover it because the two endpoints of an edge have just its own colour in common. Subtracting conditional entropies gives the exact identity in Section 2. Its two possible losses are conditional mutual information and the gap between a log support size and the entropy on that support. Both signs favour the claimed lower bound.

For a padded entry, the indicator of survival is a function of the entry. The chain rule first charges its information and then, on survival, charges the new colour. Dropping the first charge can only decrease the sum. This is observable in the replay, where 1,559 steps have strictly positive marker information.

**Boundary cases.** Conditional on $V=v$, the surviving probability is $m_i(v)/h$. Replacing $m_i(v)$ by $h$ costs $-p_i(v)\ln p_i(v)$ on averaging. Before $i=d$, the number of failed tests is $(d-g)_+$. At $i=d>0$ survival is precisely $\delta=-1$. If $d=0$ then $g=1$, the list is empty and $f(1)=0$. These checks justify (3)–(5) even for a leaf adjacent to a vertex meeting every colour.

## 2. Analytic and finite parts of the sharp bound

The endpoint law weights vertices by degree. Thus $\mathbb E(1/g)$ is the number of nonisolated vertices divided by $2m$. Isolates make the bound in (1) stronger. The pointwise identity is

$$
\delta+Q=D^2(1/g+1/h)-2D.
$$

For integer $D$, an edge with $\delta=-1$ cannot have both endpoints of degree $D$. At most half its oriented mass is charged at that degree. For half-integral $D$, the minimum of $(h-D)^2/h$ is $1/(4D+2)$. This is why the separate argument in (6) works without rounding $D$.

I expanded the logarithmic products directly. The powers of $(g-j)/(d-j)$ are $g-1-j$, which produces the factor $r-1$ in $B$. In (7), multiplying out gives $(g+h)Q-\delta^2=D^2(g-h)^2/(gh)$. For $\delta\ge1$, the two positive remainder terms in the estimate on $\bar B$ cost at most $3Q$ in total by $\delta^2\le2DQ$ and $\delta\le2D$. For $\delta=-1$, telescoping gives $\ln((g-1)!)-(g-1)\ln(g-1)$ for $g\ge2$ and a zero sum at one. The coefficient of the negative-defect probability includes the full final-step loss.

After substitution the lower bound separates into

$$
L(\pi_--\pi_+-\mathbb E Q)+(L-M)\pi_+
+\left(L-5-\frac{D+1}{4}\right)\mathbb E Q.
$$

At $D=16$ the last two coefficients are strictly positive. Their derivatives stay positive. Equality forces $Q=0$ on every edge. All nonisolated degrees then equal $D$, and the average degree excludes isolates. The same expression with the reciprocal bound left unrounded gives Section 8 since $\mu=D+b/2$ and $2D-2D^2/\mu=b/(1+b/t)$.

### Independent check of (8)

The original exact certificate uses a rational power series. I instead expanded the pre-simplification products in (3) using factorials, bounded $\ln m=\int_1^m dx/x$ by rational midpoint and trapezoid sums and rounded outwards on each panel. This avoids the original logarithm routine and the simplification into $A-B$. It retains the paper's stopping envelope, which must itself be justified mathematically. For a nonzero conditional probability $k/h$, its slope is exactly the maximum in Section 5 evaluated over the possible integers $k$.

| Test | Finding |
| --- | --- |
| Original certificate and independent enclosure | All 2,794 noncentral unordered pairs pass. The second check gives a uniform lower bound of 0.033365, above 0.001. |
| Separate decimal calculation | The smallest margin is approximately 0.03340708751430 at $t=9$, $g=h=5$. |
| Deliberate change to the multiplier | At that pair, $\delta+Q=-9/10$. Substituting the generic multiplier for $19/6$ makes the margin less than $-0.03$. |
| Central pair | $g=h=D$ gives zero algebraically. The strict numerical test excludes it. |
| Below the certificate range | The bound $n\ge D+1$ handles $t\le6$. At $t=7,n=5$, at least nine edges preclude an induced matching with two edges. |

The deliberate change invalidates that certificate inequality. It gives no counterexample to the theorem.

## 3. Can equality hide a different graph or colouring?

The two simultaneous lower bounds in Section 6 are essential. A strict parent has a strict child by the sum identities. At the depths used in the induction, positive $S_x$ implies positive $F_x$ via a further incident colour. For a strict child, integrality strengthens $F\ge2F_x$ to $F\ge2F_x+1$. At a parent attaining the weak bound this would force $F\ge2^{D-\ell}-1>2^{D-1-\ell}$. With no strict child the sum of differences forces equality at every child, including the zero counts.

At depth two, the pair counts give exactly one partner for each colour. For nonpartners $x,y$, the $x$-matching sends the $n/4$ vertices carrying both colours into the $n/4$ carrying $x$ and missing $y$. It is onto, so the reverse move is forced. All coordinate moves are available from every word. Repeated profiles or disconnected components cannot evade the orbit count. For even $D$ the orbit is too large. For odd $D$ one orbit already accounts for every vertex. Relabelling within pairs gives the claimed colouring.

A separate search generated all **19,355 labelled 4-regular graphs on eight vertices**. It tried to partition each edge set into at most eight induced matchings, allowing unequal sizes. None succeeded. The proof establishes regularity before this search would apply. The search only tests the first excluded even case.

## 4. Construction and converse

**At the cutoff.** The attempted move can fail only for a lower-level set with exactly $k$ full pairs and a singleton in the selected pair. Removing the mate restores the same boundary condition on the return move. The only common colour is the selected one. This proves both the involution and inducedness. The original program checked 28 graphs and 1,507,138 edges across all allowed cutoffs for $2\le D\le9$.

**Prescribing the order.** At $c=1$ the entropy slope vanishes. The quadratic loss from moving the cutoff by $D^{-1/3}$ in the normalised parameter still saves order $D^{1/3}$ in the exponent. This dominates the polynomial prefactor and the bounded change from rounding $t$. Thus the discarded remainder has size $o(n/D)$. For odd $t$ one colour is deleted across all copies. The retained matchings keep their sizes, and no edge is added.

**Conditioned lemma.** On retaining a set of tails of mass $p$, the pair $(Y_i,X_i)$ specifies one of $2mp$ equally likely edges. Bounding the entropy of $Y_i$ by $\ln n$ gives $\ln(\mu p)$ for the lower bound on the conditional colour entropy. The choice of selector probability changes only an auxiliary variable, so each step can optimise it separately. Conditioning further on $U$ leaves $g-k$ possible neighbours and recovers the term outside the sum in (12).

The added test checks (12) for every positive admissible $k$ and every nonempty eligible set of tails on all 1,094 nonempty labelled graphs through order five. The minimum palette gives the strongest test because increasing $t$ only enlarges the missing-colour denominators. All **19,268** tests pass, including **17,162** proper subsets of eligible tails. Four attain equality. During development a rounded upper bound on the rational value $2/3$ falsely suggested a failure on $K_5$ at $k=1$. Directly, the exponential form of (12) gives $3(1+2/3)=5$. The checker now verifies candidate rational roots by exact powering before resorting to upper enclosures.

**Limits.** For bounded $b$, keep $\tau>0$ fixed while taking the Riemann limit. The integrable majorant $\ln(1+1/x)$ allows the endpoint limit. When $b\to-\infty$, $\eta\to0$ and $t\eta\to\infty$, so $k=\lfloor L/(2\eta)\rfloor=o(D)$ for fixed $L$. The error in the harmonic estimate is relative $o(1)$ multiplying a bounded $2\eta i$. The residual entropy is at least $\ln(D/2)$, so subtracting $\ln t$ costs at most a constant. Integration yields $\pi^2/24$ after the factor $1/2$ from the mesh. This supports the strict range $A<\pi^2/24$. Sharpness of this constant is unresolved.

## 5. Ordered case and scope

An earlier endpoint set meets each later edge in at most one endpoint. Counting missed sets overcounts bad edges, which is the safe direction. Complementary words with a common appended one separate into distinct new classes provided the old word is nonempty. The proof omits the first matching for exactly this reason. Inside a class with children of sizes $a,b$, disjointness bounds good edges by $\min(a,b)$. Binary entropy lies above the chords through its midpoint, so the entropy increment pays for those edges. Substitution of $q=1/2$ in (15) gives $t/4-1/2$. The 3,397 replayed sequences include 1,254 that fail full-graph inducedness.

The ordered leading constant is not proved optimal. The interior surplus bounds also differ, for instance at $c=1.5$ the achieved scaled surplus is about 0.123 and the upper bound is about 0.391. The two gaps should remain visible in any account of the results.
