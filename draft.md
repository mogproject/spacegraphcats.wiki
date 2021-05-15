Fix assignment bug in rdomset.domination_graph (fixes #390)


### 1. Testing

We added unit tests to `test_rdomset.py` that fails with the current code and passes with the updated code.


### 2. Performance

We ran our [benchmarking code](https://github.com/mogproject/spacegraphcats/wiki/Benchmark) with several datasets and observed almost the same running time as the current version.

#### 2.1 Datasets

k: value for k-mers
|V|: number of vertices
|E|: number of vertices
|D|: number of chosen dominators with respect to the given radius

|Name|Description|k   |\|V\||\|E\||Radius  |\|D\||
|:---|:----------|:--:|----:|----:|--:|----:|
|dory|doryteuthis RNAseq assembly|21|736|357|1|580|
||       ||||2|487|
||       ||||3|486|
|two-foo|synthetic mixture of two genomes<br>(Akkermansia and Shewanella baltica OS 223)|31|205,891|208,793|1|125,324|
||       ||||2|83,436|
||       ||||3|80,344|

#### 2.2 Environment

- macOS Catalina Version 10.15.7
- 2.9 GHz Quad-Core Intel Core i7
- 16 GB 2133 MHz LPDDDR3
- We measured with Python's `timeit` module and recorded the best performance among 5 rounds, where each round consists of 10 iterations of function calls.

#### 2.3 Measurement result

|Name|k|Radius|Current Version|Fixed Version|
|:-----|:--:|:--:|--:|--:|
|dory|21|1|17.8 ms|18.2 ms|
|dory|21|2|16.9 ms|15.7 ms|
|dory|21|3|17.1 ms|15.5 ms|
|twofoo|31|1|5.91 sec|6.25 sec|
|twofoo|31|2|5.03 sec|5.06 sec|
|twofoo|31|3|5.57 sec|4.84 sec|

We observed almost the same performance with the current and fixed versions although there is some overhead with radius=1. On average, the fixed version outperforms the current version when radius is larger than 1.
