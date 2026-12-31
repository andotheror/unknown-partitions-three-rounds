# The Price of an Unknown Number of Clusters in Few Rounds of Pair Queries

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/learning-unknown-partitions-in-three-and-four-rounds.html) | [DOI](https://doi.org/10.5281/zenodo.25835051)

A hidden partition of n items is learned by asking whether two items share a part. Queries are sent in a few parallel rounds and the number k of parts is unknown. How much does the missing number cost? Chakrabarty, Dudeja and Saulpic showed that three rounds need order n^(4/3)k^(2/3) queries on some inputs when k is unknown, gave an upper bound of order n^(4/3)k, and asked for the truth. We determine it for every k, up to logarithmic factors, and settle two rounds as well. The answer is an exchange rate. An algorithm commits to a number q of first-round queries before it sees anything, and this number fixes what it pays later. With three rounds and n ≤ q ≤ n^(4/3), the optimal total cost over partitions with at most k parts is q + min{(nk)^(3/2)/√q, n^(4/3)k^(2/3)}, and with two rounds it is q + min{n², k²n⁴/q²} up to constants. Compared with the optimal cost for known k, the best guarantee that holds for all k at once is therefore worse by a factor of n^(4/15) in two rounds and n^(1/6) in three, while four rounds lose only logarithms. The three-round algorithm compares many centers with few probes, in rectangles of all shapes, and each shape reveals its own completion cost. The lower bound uses parts of three sizes, where the middle size hides the small parts. We also remove logarithmic factors with four rounds, and all of them with five.

Keywords: unknown partitions, pair queries, same-cluster queries, clustering with an oracle, unknown number of clusters, round complexity, parallel algorithms, query complexity

[Supplementary material](supplement.zip)

The latest source is in [latest](latest/). The [original release](main_2026-08-07.pdf) and its [timestamp proof](main_2026-08-07.pdf.ots) remain available.
