Fix assignment bug in rdomset.domination_graph (fixes #390)


This commit fixes bug #390.

### 1. Testing

We added unit tests to `test_rdomset.py` that fails with the current code and passes with the updated code.

### 2. Performance

We ran our benchmark code with several datasets and observed almost the same running time as the current version. See [[Fix 390] Performance](https://github.com/mogproject/spacegraphcats/wiki/%5BFix-390%5D-Performance) for details.

### 3. Statistics

This fix requires a rebuild of catlas. In this section, we argue statistical effects of the fix on vertex partitioning. See [[Fix 390] Statistics](https://github.com/mogproject/spacegraphcats/wiki/%5BFix-390%5D-Statistics) for details.

#### 3.1 Distance profile

Here we computed the frequency of the distance from every vertex to its assigned dominator in the *induced subgraph* on each piece. Due to the bug, the current version resulted in a partitioning where a vertex is farther than the radius.

#### 3.2 Piece sizes

After fixing the bug, partitioned piece sizes tend to be slightly more variant. Therefore, the maximum piece size tends to be larger after the fix.

```
```
