# Achieving Order-Optimal Matrix Completion via Nuclear Norm Minimization

Hao Yan, Yuhang Cao, Yao Tong, Qiaosheng Zhang, Chaochao Lu, Xia Hu, and Bowen Zhou

Shanghai Artificial Intelligence Laboratory

[Paper (PDF)](matrix_completion_jmlr.pdf) · [Lean 4 verification package (ZIP)](matrix_completion_verification.zip)

## Overview

The paper proves that nuclear norm minimization exactly recovers a fixed incoherent real matrix of rank $r$ and size $n\times n$ with high probability from $O(\mu nr\log n)$ observations, across the full range $\mu r\le n$. The recovery guarantee covers uniform sampling with replacement, uniform sampling without replacement, and independent Bernoulli sampling. Appendix B gives a separate minimum-rank identifiability result over finite fields, with an extension to arbitrary fields.

## Lean 4 verification

The archive contains the Lean source, pinned dependencies, and reproduction instructions. The entry point is `GrowingRank/ManuscriptTheorem.lean`, declaration `MatrixCompletion.Manuscript.manuscript_theorem`. The verification covers the real-valued recovery theorem under the three sampling models and its supporting Lean declarations. Appendix B presents separate algebraic results.

Extract the ZIP and follow the included README to build the project and replay the proofs with Lean 4.35.0, Mathlib, and CSLib.

## Acknowledgments and disclosure of funding

We thank Shuyue Hu, Zhanhao Li, and Qianyi Wang for helpful discussions and support with [Turing Agent](https://arxiv.org/abs/2611.21299). An AI assistant contributed to the derivation and drafting of the manuscript. No external funding is declared.

For discussion, contact [Hao Yan](mailto:yanfanpu@gmail.com) or reach out on GitHub at [@FanPUYen](https://github.com/FanPUYen).
