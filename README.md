# The Price of an Unknown Number of Clusters in Three Rounds of Pair Queries

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/learning-unknown-partitions-in-three-and-four-rounds.html) | [DOI](https://doi.org/10.5281/zenodo.25687744)

How many same-cluster queries in three parallel rounds recover a hidden partition of n items when the number k of clusters is unknown?

We determine the answer for every k up to logarithmic factors, which resolves a question of Chakrabarty, Dudeja and Saulpic. If the first round uses q queries with n ≤ q ≤ n^(4/3), the optimal total over partitions with at most k parts is q + min{(nk)^(3/2)/√q, n^(4/3) k^(2/3)}. For q = n^(4/3) the cost is n^(4/3) up to k = n^(1/3), then n^(5/6) k^(3/2) until k = n^(3/5), and n^(4/3) k^(2/3) beyond. The algorithm always returns the correct partition.

Keywords: unknown partitions, pair queries, same-cluster queries, clustering with an oracle, round complexity, parallel algorithms, query complexity

The latest source is in [latest](latest/). The [original release](main_2026-08-07.pdf) and its [timestamp proof](main_2026-08-07.pdf.ots) remain available.
