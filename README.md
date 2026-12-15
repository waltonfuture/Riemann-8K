# Riemann-8K

**Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data**

Lai Wei · Xiangyu Zou · Linghe Kong · Weiran Huang

Riemann-8K contains **8,058 proof demonstrations** for **4,782 exercises** drawn from **4,139 intermediate theorems** in a Lean formalization of the Riemann hypothesis. Each demonstration pairs a teacher model’s reasoning with a formal solution checked by Lean.

After fine-tuning on Riemann-8K, **Qwen3.8-27B solves more problems in one attempt than the original model does in four** on each of four public benchmarks.

## Model and dataset

We plan to release both resources on Hugging Face alongside the paper.

| Resource | Planned release |
| --- | --- |
| Fine-tuned model | [Qwen3.8-27B-Riemann-8K](https://huggingface.co/WaltonFuture/Qwen3.8-27B-Riemann-8K) |
| Training data | [Riemann-8K-SFT](https://huggingface.co/datasets/WaltonFuture/Riemann-8K-SFT) |

## How one theorem becomes several exercises

Consider a theorem about integer powers in an ultrametric normed field. Given $\lVert u-1\rVert \lt 1$, prove that $\lVert u^i-1\rVert \leq \lVert u-1\rVert$ for every integer $i$. An earlier lemma already covers natural exponents. How should the proof handle negative powers?

We turn this theorem into three exercises. The first asks for a full proof. The second starts after the proof has established that $u$ is nonzero and has norm one. The third gives hints about which lemmas to use. Together, these prompts yield **seven verified solutions** to the same theorem.

Two other exercise types ask the model to supply a useful intermediate lemma or repair a failed proof. The table shows how often each type occurs across Riemann-8K.

| Exercise type | Distinct exercises | Verified demonstrations |
| :--- | ---: | ---: |
| Prove the whole theorem | 3,976 | 6,176 |
| Continue a partial proof | 263 | 630 |
| Propose, prove, and use an intermediate lemma | 21 | 44 |
| Prove the theorem with hints | 514 | 1,186 |
| Repair a proof using Lean’s diagnostic | 8 | 22 |
| **Total** | **4,782** | **8,058** |

## How we verify solutions

1. **Recover the context.** We replay the original proof to check that the exercise is well formed, then hide the part the model must supply.
2. **Sample new solutions.** DeepSeek V4.1 Flash, HY4 Flash, HY4 Standard, and MiMo V2.6 Pro receive the same prompts used for training.
3. **Check the full theorem.** We reconstruct the complete proof and use Lean to check it against the original statement. We inspect all axiom dependencies and allow propositional extensionality, classical choice, and quotient soundness.
4. **Retain distinct solutions.** We remove duplicate conversations and keep different verified approaches to the same exercise. Of the 4,782 exercises, 2,561 have multiple accepted solutions.

## Results

Qwen3.8-27B’s average pass@4 more than doubles, from **22.45% to 46.38%**.

| Benchmark | Original pass@1 | Riemann-8K pass@1 | Original pass@4 | Riemann-8K pass@4 |
| :--- | ---: | ---: | ---: | ---: |
| miniF2F | 29.20% | **53.89%** | 39.34% | **70.49%** |
| ProofNet | 5.38% | **15.05%** | 8.60% | **22.04%** |
| DeepSeek-ProverBench | 17.79% | **34.78%** | 25.64% | **42.31%** |
| FATE-M | 9.29% | **34.29%** | 16.22% | **50.68%** |
| **Average** | **15.41%** | **34.50%** | **22.45%** | **46.38%** |

We sample four proofs per problem. **Pass@1** is the fraction of attempts accepted by Lean. **Pass@4** is the fraction of problems with at least one accepted proof. The average gives each benchmark equal weight.

## Contact

[Lai Wei](mailto:waltonfuture@sjtu.edu.cn) · [Weiran Huang](mailto:weiran.huang@sjtu.edu.cn)
