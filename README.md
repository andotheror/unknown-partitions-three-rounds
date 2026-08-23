# Unknown Partitions in Three Rounds

## Abstract

An unknown partition of $n$ items can be recovered through pair queries that ask whether two items share a part. When the number $k$ of parts is known, the two-round benchmark is order $n^{4/3}k^{2/3}$ queries in the nontrivial parameter regimes. When $k$ is unknown, a recent lower bound proves that three rounds can require the same output-sensitive scale, while the best upper bound uses $O(n^{4/3}k)$ queries. Closing the factor $k^{1/3}$ gap was left open.

We give a randomized three-round algorithm that does not know $k$ and always recovers the exact partition. With high probability it uses $\widetilde O(n^{4/3}k^{2/3})$ pair queries.

The first round does not estimate $k$, which is impossible at this budget for some unbalanced partitions. Instead, multiscale star probes build a one-sided sketch of the cluster-size histogram. The sketch simultaneously certifies, for every candidate block count $\ell$, the number $D(\ell)=\sum_i\min\\{s_i,\ell\\}$ of local pieces that can remain after learning within $\ell$ blocks. Its additive error is only $\widetilde O(n^{2/3})$, independent of the unknown size profile. The algorithm chooses the block count minimizing the certified cost, learns all blocks in round two, and merges their representatives in round three. An oracle comparison at $\ell=(n/k)^{2/3}$ proves the output-sensitive bound.

This matches the recent randomized lower bound up to logarithmic factors in the parameter regime where that lower bound is established, and shows that one additional sketching round removes the need to know the number of clusters.

## Main results

**Theorem (Unknown partitions in three rounds).** There is a randomized three-round algorithm that, without knowing $k$, exactly recovers every partition of $n$ items into $k$ parts. It is always correct. With probability at least $1-n^{-3}$ its number of PAIR queries is

$$O\\!\left(n^{4/3}\log^3 n + n^{4/3}k^{2/3}\right) = \widetilde O\\!\left(n^{4/3}k^{2/3}\right).$$

Correctness never depends on the sketch succeeding. Round two learns every local restriction exactly and round three compares a representative of each pair of local parts, so it recovers all and only the true merges. The sketch affects the query count, not the answer.

**Corollary (Three-round gap closed).** The unknown-$k$ three-round upper bound matches the $\Omega(n^{4/3}k^{2/3})$ randomized lower-bound scale up to logarithmic factors in the regime where that lower bound holds. The previously open factor $k^{1/3}$ gap is therefore closed.

**Why estimating the number of parts is unnecessary.** The distinction between $k$ and $D(\ell)$ is essential. Consider one giant part together with many medium parts of small total mass. The giant part dominates uniform collision probability, while the medium parts can dominate the representative count at a fine block scale, so a collision-effective support can be polynomially smaller than the support that actually matters in round three.

Constant-factor estimation of $k$ is also information-theoretically too strong at this budget, since there are pairs of unbalanced partitions that no algorithm can separate within $\widetilde O(n^{4/3})$ queries. The sketch sidesteps this by certifying the cost functional $D(\ell)$ directly rather than the parameter $k$.

**Sketch guarantee.** Multiscale star probes give a one-sided estimate $U(\ell)\geq D(\ell)$ with additive error $\widetilde O(n^{2/3})$ simultaneously over all dyadic $\ell$, independent of the unknown size profile. Choosing $\widehat\ell$ to minimize the certified objective $n^2/\ell + U(\ell)^2 + n$ and comparing against the oracle choice $\ell_*\asymp(n/k)^{2/3}$ yields the stated bound.

## Keywords

partition recovery, pair queries, round complexity, query complexity, clustering with queries, output-sensitive algorithms, sketching, histogram estimation, randomized algorithms

## Files

- `main_2026-08-07.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-07.pdf.ots`.
- source: `iclr2027_conference.bst`, `iclr2027_conference.sty`, `main_2026-08-07.tex`, `references.bib`.
