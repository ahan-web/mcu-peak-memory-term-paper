# Algorithms Term Paper: Peak Memory on MCUs (KNOU 2026)

This paper, written in Korean, compares two approaches to reducing peak memory for neural network inference on microcontrollers: Liberis and Lane's Mem(X), which uses dynamic programming to reorder operators, and DORY, which splits tensors into tiles and moves them across the memory hierarchy. It recalculates examples to show how the execution order changes peak memory and discusses the limits of both approaches. It also proposes testing a combination in which the memory left for tiling is reduced by the size of intermediate buffers that are still alive.

- [Read the full paper (PDF)](paper.pdf)
