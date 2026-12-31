# Hi, I'm Hangbin 👋

**AI Infra × Multi-Agent × Recursive Self-Improvement** · [中文](https://github.com/cuihangbin/cuihangbin/blob/main/README.zh-CN.md)

I build inference systems and contribute to SGLang, vLLM and GPU kernels. One question drives my work on [RSI-Infra](https://github.com/cuihangbin/RSI-Infra) — **can agents learn which experiment to run next, and can we verify that the change helps users?**

**Contributor to:**

<a href="https://github.com/vllm-project/vllm"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vllm-project/vllm/main/docs/assets/logos/vllm-logo-text-dark.png"><img src="https://raw.githubusercontent.com/vllm-project/vllm/main/docs/assets/logos/vllm-logo-text-light.png" height="28" alt="vLLM"></picture></a> &nbsp;&nbsp; <a href="https://github.com/sgl-project/sglang"><img src="https://raw.githubusercontent.com/sgl-project/sglang/main/assets/logo.png" height="28" alt="SGLang"></a> &nbsp;&nbsp; <a href="https://github.com/flashinfer-ai/flashinfer"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/flashinfer-ai/web-data/main/logo/FlashInfer-black-background.png"><img src="https://raw.githubusercontent.com/flashinfer-ai/web-data/main/logo/FlashInfer-white-background.png" height="28" alt="FlashInfer"></picture></a> &nbsp;&nbsp; <a href="https://github.com/sgl-project/sgl-flash-attn"><img src="assets/sgl-flash-attn-label.svg" height="28" alt="sgl-flash-attn"></a>

[![RSI-Infra · Multi-agent optimization for LLM inference](https://raw.githubusercontent.com/cuihangbin/RSI-Infra/main/site/assets/banner.svg)](https://cuihangbin.github.io/RSI-Infra/)

## Inference Notes

- **02 · [Five changes missed the latency target. Which pair worked?](https://cuihangbin.github.io/RSI-Infra/notes.html)** In a CPU simulation, gateway routing and kernel selection passed together. Reusing search history moved the winning pair from trial 8 to trial 6. Both runs tested all 14 candidates.
- **01 · [More accepted tokens, lower throughput on H20](https://cuihangbin.github.io/RSI-Infra/dmtp.html)** In [vLLM #71185](https://github.com/vllm-project/vllm/pull/71185), DMTP delivered 4.90× target-only throughput at concurrency 1 and trailed DFlash2 by 5.4%. Compare the baselines, accuracy and residual ablation.

## What I’m testing next

Can a strategy learned on one workload find a valid improvement sooner on a fresh workload with the same trial budget? In the [source lab](https://github.com/cuihangbin/RSI-Infra/blob/main/docs/evolution.md), two strategies compete to produce a better patch. A candidate has to pass correctness and latency checks on held-out inputs before its strategy can carry forward.

[Watch a 31-second kernel replay](https://cuihangbin.github.io/RSI-Infra/#demo) · [Run the simulation](https://github.com/cuihangbin/RSI-Infra#run-a-first-configuration-experiment) · [Share an anonymized workload](https://github.com/cuihangbin/RSI-Infra/issues/new?template=workload.yml)

## Selected open-source contributions

| Project | Merged work |
| --- | --- |
| SGLang | [Count unfinished chunked prefill in routing load · #50088](https://github.com/sgl-project/sglang/pull/50088) · [Reproduction scripts](https://github.com/cuihangbin/sglang/tree/a7eaee3e39d831fb97c3fcf360e3c97bfb0d1f39/benchmark/dp_attention_routing) |
| vLLM | [KV cache load failure recovery · #65159](https://github.com/vllm-project/vllm/pull/65159) (co-author). I identified a rollback issue with multiple batches in flight and [checked token-for-token recovery on H20](https://github.com/vllm-project/vllm/pull/65159#issuecomment-6601686073). |
| FlashInfer | [Experimental SM120 CuTe prefill backend for Gated DeltaNet · #6342](https://github.com/flashinfer-ai/flashinfer/pull/6342) |
| sgl-flash-attn | [Recover SM90 FA3 FP8 paged attention performance at head dimension 256 · #55](https://github.com/sgl-project/sgl-flash-attn/pull/55) · [Integration into sgl-kernel](https://github.com/sgl-project/sgl-flash-attn/commit/a1f7f16c8f23a7eb2775febb265e4e7f275f7f93) |

[Long-context inference · How four GPUs share KV during prefill (14 slides in Chinese)](https://github.com/cuihangbin/cuihangbin/blob/main/docs/deepseek-v4-flash-cp/README.md)

<details>
<summary>Earlier experiments and development branches</summary>

- [#55732 — SAGE_ATTN backend integration](https://github.com/vllm-project/vllm/pull/55732) (closed)
- [#52753 — Pin the static FP8 quantization pattern to `group_shape=None`](https://github.com/vllm-project/vllm/pull/52753) (closed)
- [#49928 — Keep DeepGEMM FP8 quantization inside an opaque op for TMA scales](https://github.com/vllm-project/vllm/pull/49928) (closed)
- [#402 — SM89/SM120 sequence lengths and paged KV decode for CUDA Graphs](https://github.com/thu-ml/SageAttention/pull/402) (closed)
- [SGLang routing branch](https://github.com/cuihangbin/sglang/tree/fix/dp-total-tokens-chunked-req) · [FA3 accumulation branch](https://github.com/cuihangbin/sgl-flash-attn/tree/fp8-paged-hdim256-chunked-pv)

</details>
