The number of parameters defining `HyPas` is currently 27: a number which keeps growing as new ideas are investigated. This high number of parameters means that the number of possible kernels is more than 10 million, too large a space for exhaustive search. Moreover we would like to perform searches for individual [Geometries](GEMM-Geometry.md), and so would like a search algorithm which can be run fast. We thus consider hour long searches such as in [Garg and Hendren (2014)](https://dl.acm.org/citation.cfm?id=2607389) and [Steuwer et al.(2016)](http://ieeexplore.ieee.org/document/7745278/) to be impractical in our setting.

Our approach is essentially the simulated annealing approach in [Nugteren and Codreanu, (2015)](https://arxiv.org/pdf/1703.06503.pdf) with annealing temperature 0. The scheme looks like this:


1. Select `HyPas hypas_curr` uniformly at random from all combinations
2. Set `t_curr` : time to run GEMM with kernel(s) generated from `hypas_curr`
3. While `hypas_curr` has an untimed neighbor:
   - Select `hypas_neigh` uniformly at random from untimed neighbors
   - Set `t_neigh` : time to run GEMM with kernel generated from `hypas_neigh`
   - If `t_curr` is greater that `t_neigh` then set `hypas_curr` to `hypas_neigh` (and `t_curr` to `t_neigh`) 
4. Return `hypas_curr`

This scheme can be run several times, and the overall best returned kernel saved: we find running the scheme 5 times is enough: subsequent runs do not find better kernels.  

We need to define "neighbor" in the above algorithm. We say `HyPas` `hp1` is a neighbor of `hp2` if 
1. `hp1` and `hp2` differ in only one parameter. For example they are the same but for their `MIC` values.
2. The value for `hp1` can be reached along an edge from `hp2`. We define edges in file `graph.cpp`. For example, the edges for `MIC` are,


```C++
  // directed edges, of the form {from, {to1, to2, to3...}}.
  edges[Chi::E::MIC] = {{1, {2, 3}},
                        {2, {1, 3, 4}},
                        {3, {1, 2, 4}},
                        {4, {2, 3, 5, 6}},
                        {5, {2, 4, 6}},
                        {6, {4, 5, 8}},
                        {8, {4, 6, 10}},
                        {10, {8, 6, 5}}};
```

So we see that 

```C++
{{{"MIC1_PAD1_PLU1_LIW1_MIW1_WOS0_VEW1",
   "MIC2_PAD2_PLU0_LIW0_MIW1_WOS0_VEW4",
   "UNR16_GAL2_PUN1_ICE1_IWI1_SZT0_NAW64_UFO0_MAC64_SKW11_AFI1_MIA0_MAD0"}}};
```
is a neighbor of

```C++
// same as first HyPas except for change MIC1 to MIC3.
{{{"MIC3_PAD1_PLU1_LIW1_MIW1_WOS0_VEW1",
   "MIC2_PAD2_PLU0_LIW0_MIW1_WOS0_VEW4",
   "UNR16_GAL2_PUN1_ICE1_IWI1_SZT0_NAW64_UFO0_MAC64_SKW11_AFI1_MIA0_MAD0"}}};
```

but not of 

```C++
// same as first HyPas except for change MIC1 to MIC5.
{{{"MIC5_PAD1_PLU1_LIW1_MIW1_WOS0_VEW1",
   "MIC2_PAD2_PLU0_LIW0_MIW1_WOS0_VEW4",
   "UNR16_GAL2_PUN1_ICE1_IWI1_SZT0_NAW64_UFO0_MAC64_SKW11_AFI1_MIA0_MAD0"}}};
```

because there is an edge for `MIC` from 3 to 1 but none from 5 to 1. 

The advantage of having fewer edges is that the algorithm converges faster. The disadvantage of fewer edges is that the algorithm is more likely to terminate in a bad local minimum. 