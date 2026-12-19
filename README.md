# Meta Open Kernel Challenge | H200 results

I benchmarked five GPU kernel tracks on an NVIDIA H200. These are historical scored results against the respective challenge baselines, not an overall ranking.

| Track | Speedup |
|---|---:|
| Prefill | 1.8033× |
| Mixture of experts | 2.3318× |
| Attention | ~2.6047× |
| Whole decoder | 2.1114× |
| Dense projections | 1.4969× |

One later prefill revision passed all five checks but scored only 1.6909×. Correctness and performance are separate gates. These results do not establish performance on other GPUs or workloads. This page does not include kernels, competition inputs, or raw submission files.
