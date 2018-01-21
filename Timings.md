```
gap> chopSize := 10;; n := 10000;; q := 5;;
gap> A := RandomMat(n, n, GF(q));; time;
66152
gap> prepare();; compute();; evaluate();;
Wall time  parallel execution: 130279133
CPU  time  parallel execution: 408387000
Wall time Gauss pkg execution: 550531939
Lock statistics(estimates):
acquired - 636444, contended - 15790, factor - 2%
Locks acquired and contention counters per thread:
[ [ 5, 143564, 4324 ], [ 6, 160087, 3798 ], [ 7, 161111, 4199 ], [ 8, 171682, 3469 ] ]
```