# The Price of an Unknown Number of Clusters in Three Rounds of Pair Queries

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/learning-unknown-partitions-in-three-and-four-rounds.html) | [DOI](https://doi.org/10.5281/zenodo.25718095)

How many same-cluster queries recover a partition when the number of clusters is unknown?

For n items in k clusters, the three-round query cost depends on the number of pairs tested in the first parallel round. Matching upper and lower bounds up to logarithmic factors describe the full tradeoff for first-round budgets from n to n^(4/3). The algorithm tests rectangles with different shapes and uses pilot queries to estimate how many pairs remain unresolved. Four rounds suffice for O(nk + n log n) expected queries. With five rounds, exact recovery takes O(nk) queries both in expectation and with high probability, without knowing k or assuming balanced clusters.

Keywords: unknown partitions, pair queries, same-cluster queries, clustering with an oracle, round complexity, parallel algorithms, query complexity

[Supplementary material](supplement.zip)

The latest source is in [latest](latest/). The [original release](main_2026-08-07.pdf) and its [timestamp proof](main_2026-08-07.pdf.ots) remain available.
