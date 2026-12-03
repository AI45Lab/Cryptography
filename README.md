# A Conditional Subexponential Algorithm for Binary Quasi-Cyclic Syndrome Decoding

Shanghai Artificial Intelligence Laboratory

[Paper (PDF)](qcsd-subexponential.pdf) · [Lean 4 formalization](https://github.com/wangqy031216-cloud/qcsd-subexponential-lean)

## Overview

Under the exact Boolean tensor contraction hypothesis **TC**, the paper gives a deterministic algorithm for exact counting and search in binary quasi-cyclic syndrome decoding. The conditional time bound is $2^{O(N/\sqrt{\log N})}$ with polynomial space, where $N$ is the total code length. At fixed positive relative error weights the bound is subexponential. HQC and BIKE use sparse error weights, for which the paper establishes no improvement over methods that exploit sparsity.

## Lean 4 formalization and acknowledgments

The [Lean 4 companion repository](https://github.com/wangqy031216-cloud/qcsd-subexponential-lean) contains the formalization and reproduction instructions, with **TC** kept as an explicit hypothesis.

We thank the [Sage-Turing Agent (Turing Agent) team](https://github.com/wangqy031216-cloud/turing-agent) at Shanghai Artificial Intelligence Laboratory for supporting the formal verification of this work.

## Contributors

The core contributors are **Hao Yan**, **Yuhang Cao**, and **Yao Tong**, with project leadership from **Qiaosheng Zhang**.

For discussion, contact [yanfanpu@gmail.com](mailto:yanfanpu@gmail.com) or [@FanPUYen](https://github.com/FanPUYen).
