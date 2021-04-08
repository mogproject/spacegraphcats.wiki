Code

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

Result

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