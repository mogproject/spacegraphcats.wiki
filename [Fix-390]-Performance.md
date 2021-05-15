#### 1. Datasets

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

#### 2. Environment

- macOS Catalina Version 10.15.7
- 2.9 GHz Quad-Core Intel Core i7
- 16 GB 2133 MHz LPDDDR3
- We measured with Python's `timeit` module and recorded the best performance among 5 rounds, where each round consists of 10 iterations of function calls.

#### 3. Measurement result

|Name|k|Radius|Current Version|Fixed Version|
|:-----|:--:|:--:|--:|--:|
|dory|21|1|17.8 ms|18.2 ms|
|dory|21|2|16.9 ms|15.7 ms|
|dory|21|3|17.1 ms|15.5 ms|
|twofoo|31|1|5.91 sec|6.25 sec|
|twofoo|31|2|5.03 sec|5.06 sec|
|twofoo|31|3|5.57 sec|4.84 sec|

We observed almost the same performance with the current and fixed versions although there is some overhead with radius=1. On average, the fixed version outperforms the current version when radius is larger than 1.

#### A. Appendix

- Benchmark Code

```python
"""
Benchmarking.

Prerequisite: Create graph data (gxt files) for dory and twofoo.
"""

# imports standard libraries
import timeit
from spacegraphcats.catlas.graph_io import read_from_gxt
from spacegraphcats.catlas.rdomset import low_degree_orientation, compute_domset, domination_graph

# use partial instead of lambda to lower overhead
# @see https://stackoverflow.com/questions/8220801/how-to-use-timeit-module
from functools import partial


def run_benchmark(title, func, num_iterations, num_repeats=5):
    result = timeit.repeat(func, repeat=num_repeats, number=num_iterations)

    # The minimum of the average is the most reliable.
    # @see https://docs.python.org/3/library/timeit.html
    best_result = min(result) / num_iterations

    # output result
    desc = f'[{title};it={num_iterations},rp={num_repeats}]'
    print(f'{desc:50s} {best_result:10.6f} sec/it')


def main():
    """Entry point of the program. """

    input_prefix = '../../spacegraphcats/spacegraphcats/'
    dataset = [
        ('dory', 21, 1),
        ('dory', 21, 2),
        ('dory', 21, 3),
        ('twofoo', 31, 1),
        ('twofoo', 31, 2),
        ('twofoo', 31, 3),
    ]

    for name, k, r in dataset:
        path = f'{input_prefix}{name}_k{k}_r{r}/cdbg.gxt'
        with open(path) as f:
            g = read_from_gxt(f, r, directed=False)

            low_degree_orientation(g)
            domset = compute_domset(g, r)

            run_benchmark(path, partial(domination_graph, g, domset, r), 10, 5)


if __name__ == '__main__':
    main()

```

- Result

```
$ grep '\[' bench_before.txt
[../../spacegraphcats/spacegraphcats/dory_k21_r1/cdbg.gxt;it=10,rp=5]   0.017763 sec/it
[../../spacegraphcats/spacegraphcats/dory_k21_r2/cdbg.gxt;it=10,rp=5]   0.016949 sec/it
[../../spacegraphcats/spacegraphcats/dory_k21_r3/cdbg.gxt;it=10,rp=5]   0.017062 sec/it
[../../spacegraphcats/spacegraphcats/twofoo_k31_r1/cdbg.gxt;it=10,rp=5]   5.905475 sec/it
[../../spacegraphcats/spacegraphcats/twofoo_k31_r2/cdbg.gxt;it=10,rp=5]   5.031122 sec/it
[../../spacegraphcats/spacegraphcats/twofoo_k31_r3/cdbg.gxt;it=10,rp=5]   5.570842 sec/it
$ grep '\[' bench_after.txt
[../../spacegraphcats/spacegraphcats/dory_k21_r1/cdbg.gxt;it=10,rp=5]   0.018161 sec/it
[../../spacegraphcats/spacegraphcats/dory_k21_r2/cdbg.gxt;it=10,rp=5]   0.015665 sec/it
[../../spacegraphcats/spacegraphcats/dory_k21_r3/cdbg.gxt;it=10,rp=5]   0.015520 sec/it
[../../spacegraphcats/spacegraphcats/twofoo_k31_r1/cdbg.gxt;it=10,rp=5]   6.251367 sec/it
[../../spacegraphcats/spacegraphcats/twofoo_k31_r2/cdbg.gxt;it=10,rp=5]   5.057915 sec/it
[../../spacegraphcats/spacegraphcats/twofoo_k31_r3/cdbg.gxt;it=10,rp=5]   4.839162 sec/it
```
