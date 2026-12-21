# Hi, I'm Hangbin 👋

**AI Infrastructure Engineer** · GPU Kernels · LLM Serving · Self-Improving Systems

I work on LLM inference, from routing requests across replicas to optimizing attention kernels on NVIDIA GPUs.

## Building [RSI-Infra](https://github.com/cuihangbin/RSI-Infra)

[![RSI-Infra · Multi-agent optimization for LLM inference](https://raw.githubusercontent.com/cuihangbin/RSI-Infra/main/site/assets/banner.svg)](https://cuihangbin.github.io/RSI-Infra/)

<div align="center">

**[Website](https://cuihangbin.github.io/RSI-Infra/) · [31-second demo](https://cuihangbin.github.io/RSI-Infra/#demo) · [GitHub](https://github.com/cuihangbin/RSI-Infra) · [Benchmark](https://cuihangbin.github.io/RSI-Infra/#benchmark) · [中文介绍](https://cuihangbin.github.io/RSI-Infra/?lang=zh)**

</div>

**When does a cache hit cost more time than it saves?** A replica with the right prefix may have a long queue. I built RSI-Infra to test how routing, scheduling, memory budgets and kernel choices interact in SGLang and vLLM.

[Try the two-replica simulation on a laptop](https://github.com/cuihangbin/RSI-Infra#run-a-first-configuration-experiment) or [share a workload](https://github.com/cuihangbin/RSI-Infra/issues/new) where higher cache hit rates increased tail latency.

## Selected open-source contributions

| Project | Merged work |
| --- | --- |
| SGLang | [Count unfinished chunked prefill in routing load · #50088](https://github.com/sgl-project/sglang/pull/50088) · [Reproduction scripts](https://github.com/cuihangbin/sglang/tree/a7eaee3e39d831fb97c3fcf360e3c97bfb0d1f39/benchmark/dp_attention_routing) |
| vLLM | [KV cache load failure recovery · #65159](https://github.com/vllm-project/vllm/pull/65159) (co-author). I identified a rollback issue with multiple batches in flight and [checked token-for-token recovery on H20](https://github.com/vllm-project/vllm/pull/65159#issuecomment-6601686073). |
| FlashInfer | [Experimental SM120 CuTe prefill backend for Gated DeltaNet · #6342](https://github.com/flashinfer-ai/flashinfer/pull/6342) |
| sgl-flash-attn | [Recover SM90 FA3 FP8 paged attention performance at head dimension 256 · #55](https://github.com/sgl-project/sgl-flash-attn/pull/55) · [Integration into sgl-kernel](https://github.com/sgl-project/sgl-flash-attn/commit/a1f7f16c8f23a7eb2775febb265e4e7f275f7f93) |

## Current research

- **Speculative decoding** · Combining native MTP with DFlash2 block drafting in [vLLM #71185](https://github.com/vllm-project/vllm/pull/71185).
- **Automated kernel optimization** · [Generating and testing RMSNorm kernels](https://github.com/cuihangbin/RSI-Infra/blob/main/docs/evolution.md) against reference outputs on held-out input shapes.
- **Multi-agent coordination** · [Testing joint changes](https://cuihangbin.github.io/RSI-Infra/#architecture) across four layers to see when a local speedup improves end-to-end serving.

<details>
<summary>Earlier experiments and development branches</summary>

- [#55732 — SAGE_ATTN backend integration](https://github.com/vllm-project/vllm/pull/55732) (closed)
- [#52753 — Pin the static FP8 quantization pattern to `group_shape=None`](https://github.com/vllm-project/vllm/pull/52753) (closed)
- [#49928 — Keep DeepGEMM FP8 quantization inside an opaque op for TMA scales](https://github.com/vllm-project/vllm/pull/49928) (closed)
- [#402 — SM89/SM120 sequence lengths and paged KV decode for CUDA Graphs](https://github.com/thu-ml/SageAttention/pull/402) (closed)
- [SGLang routing branch](https://github.com/cuihangbin/sglang/tree/fix/dp-total-tokens-chunked-req) · [FA3 accumulation branch](https://github.com/cuihangbin/sgl-flash-attn/tree/fp8-paged-hdim256-chunked-pv)

</details>
