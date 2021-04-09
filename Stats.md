```python
"""
Benchmarking.

Prerequisite: Create graph data (gxt files) for dory and twofoo.
"""

# imports standard libraries
import sys
import timeit
import math
from spacegraphcats.catlas.graph_io import read_from_gxt
from spacegraphcats.catlas.rdomset import low_degree_orientation, compute_domset, domination_graph, domination_graph2

# use partial instead of lambda to lower overhead
# @see https://stackoverflow.com/questions/8220801/how-to-use-timeit-module
from functools import partial

from collections import defaultdict, deque
from statistics import StatisticsError, mean, pvariance, pstdev

# taken from https://github.com/python/cpython/blob/3.9/Lib/statistics.py
def quantiles(data, *, n=4, method='exclusive'):
    """Divide *data* into *n* continuous intervals with equal probability.
    Returns a list of (n - 1) cut points separating the intervals.
    Set *n* to 4 for quartiles (the default).  Set *n* to 10 for deciles.
    Set *n* to 100 for percentiles which gives the 99 cuts points that
    separate *data* in to 100 equal sized groups.
    The *data* can be any iterable containing sample.
    The cut points are linearly interpolated between data points.
    If *method* is set to *inclusive*, *data* is treated as population
    data.  The minimum value is treated as the 0th percentile and the
    maximum value is treated as the 100th percentile.
    """
    if n < 1:
        raise StatisticsError('n must be at least 1')
    data = sorted(data)
    ld = len(data)
    if ld < 2:
        raise StatisticsError('must have at least two data points')
    if method == 'inclusive':
        m = ld - 1
        result = []
        for i in range(1, n):
            j, delta = divmod(i * m, n)
            interpolated = (data[j] * (n - delta) + data[j + 1] * delta) / n
            result.append(interpolated)
        return result
    if method == 'exclusive':
        m = ld + 1
        result = []
        for i in range(1, n):
            j = i * m // n                               # rescale i to m/n
            j = 1 if j < 1 else ld-1 if j > ld-1 else j  # clamp to 1 .. ld-1
            delta = i*m - j*n                            # exact integer math
            interpolated = (data[j - 1] * (n - delta) + data[j] * delta) / n
            result.append(interpolated)
        return result
    raise ValueError(f'Unknown method: {method!r}')

def print_stats(xs):
    qs = quantiles(xs)
    sys.stdout.write(f'mean={mean(xs):.2f}, min={min(xs)}, max={max(xs)}, ')
    print(f'Q1={qs[0]:.2f}, median={qs[1]:.2f}, Q3={qs[2]:.2f}, variance={pvariance(xs):.2f}, stddev={pstdev(xs):.2f}')

def analysis1(g, domset, r):
    part1 = domination_graph(g, domset, r)[1]
    part2 = domination_graph2(g, domset, r)[1]

    print(f'n={len(g)}, m={len(list(g.arcs(1)))}, L={len(domset)}')

    # bin size distribution
    sizes1 = list(map(len, part1.values()))
    sizes2 = list(map(len, part2.values()))

    print_stats(sizes1)
    print_stats(sizes2)

    diffhisto = defaultdict(int)
    histo = defaultdict(int)
    for k in part1:
        histo[(len(part2[k]), len(part1[k]))] += 1
        diffhisto[len(part1[k]) - len(part2[k])] += 1

    mx = max(sizes1 + sizes2)
    sys.stdout.write('|after:size →<br>\\\\<br>↓before:size|')
    sys.stdout.write('|'.join(str(i) for i in range(1, mx + 1)))
    print('|total|')

    print('|:--:|' + ('--:|' * (mx + 1)))

    for i in range(1, mx + 1):
        sys.stdout.write(f'|{i}|')
        row = [histo[(i, j)] for j in range(1, mx + 1)]
        sys.stdout.write('|'.join(map(str, row))) 
        print(f'|{sum(row)}|')

    sys.stdout.write('|total')
    for j in range(1, mx + 1):
        sys.stdout.write('|' + str(sum(histo[(i, j)] for i in range(1, mx + 1))))
    print(f'|{sum(histo.values())}|')


    for k in sorted(diffhisto.keys()):
        print(f'{k}: {diffhisto[k]}')



def analysis2(g, domset, r):
    neighbors = defaultdict(list)
    for v in g:
        for u in g.in_neighbors(v, 1):
            neighbors[v] += [u]
            neighbors[u] += [v]

    part1 = domination_graph(g, domset, r)[1]
    part2 = domination_graph2(g, domset, r)[1]

    for part in [part2, part1]:
        result = defaultdict(int)
        for u, vs in part.items():
            target = set(vs)
            dist = {v: 0 if u == v else math.inf for v in vs}
            result[0] += 1

            q = deque([u])
            while q:
                v = q.popleft()
                for w in neighbors[v]:
                    if w in target and math.isinf(dist[w]):
                        dist[w] = dist[v] + 1
                        result[dist[w]] += 1
                        q.append(w)
        print(result)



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
            print(path)
            g = read_from_gxt(f, r, directed=False)

            low_degree_orientation(g)
            domset = compute_domset(g, r)

            # distance distribution
            analysis2(g, domset, r)


            # number of ties
            # dist = compute_distance(g, domset)
            # print_frequency([len(xs) for _, xs in dist.values()])





def print_frequency(xs):
    d = defaultdict(int)
    for x in xs:
        d[x] += 1
    for k in sorted(d.keys()):
        print(f'{k}: {d[k]}')

def compute_distance(graph, domset):
    result = defaultdict(lambda: (math.inf, []))

    neighbors = defaultdict(list)
    for v in graph:
        for u in graph.in_neighbors(v, 1):
            neighbors[v] += [u]
            neighbors[u] += [v]

    for v in domset:
        result[v] = (0, [v])
    q = deque(((v, v, 0) for v in domset))
    while q:
        s, v, d = q.popleft()
        for w in neighbors[v]:
            if (d + 1) <= result[w][0]:
                result[w] = (d + 1, result[w][1] + [s])
                q.append((s, w, d + 1))

    return result


if __name__ == '__main__':
    main()
```