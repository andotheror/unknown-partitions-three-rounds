# Learning Unknown Partitions in Three and Four Rounds

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/learning-unknown-partitions-in-three-and-four-rounds.html) | [DOI](https://doi.org/10.5281/zenodo.25627425)

How many pair queries recover an unknown partition when even the number of clusters is unknown?

A randomized three-round algorithm learns the exact partition and matches the output-sensitive query bound with high probability and in expectation. Its first round estimates the cost of the remaining block-and-merge procedure. Each same-cluster query asks whether two items belong to the same part. For n items in k clusters, the algorithm uses O(n · ∛(nk²)) queries without knowing k, improving the dependence on the number of clusters. A fourth round permits a different strategy based on estimating missing mass, reducing the expected query bound to order nk plus n log n.

Keywords: unknown partitions, pair queries, adaptive clustering, round complexity

The latest source is in [latest](latest/). The [original release](main_2026-08-07.pdf) and its [timestamp proof](main_2026-08-07.pdf.ots) remain available.
