# 你好，我是 Hangbin 👋

**AI Infra × Multi-Agent × Recursive Self-Improvement** · [English](https://github.com/cuihangbin/cuihangbin/blob/main/README.md)

我做大模型推理基础设施，参与 SGLang、vLLM 和 GPU 内核开发。我正在开发 [RSI-Infra](https://github.com/cuihangbin/RSI-Infra)。**智能体能否从上一次实验中学会下一步该测什么？怎样验证这次改动真的让用户更快拿到结果？**

**参与贡献的开源项目**

<a href="https://github.com/vllm-project/vllm"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vllm-project/vllm/main/docs/assets/logos/vllm-logo-text-dark.png"><img src="https://raw.githubusercontent.com/vllm-project/vllm/main/docs/assets/logos/vllm-logo-text-light.png" height="28" alt="vLLM"></picture></a> &nbsp;&nbsp; <a href="https://github.com/sgl-project/sglang"><img src="https://raw.githubusercontent.com/sgl-project/sglang/main/assets/logo.png" height="28" alt="SGLang"></a> &nbsp;&nbsp; <a href="https://github.com/flashinfer-ai/flashinfer"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/flashinfer-ai/web-data/main/logo/FlashInfer-black-background.png"><img src="https://raw.githubusercontent.com/flashinfer-ai/web-data/main/logo/FlashInfer-white-background.png" height="28" alt="FlashInfer"></picture></a> &nbsp;&nbsp; <a href="https://github.com/sgl-project/sgl-flash-attn"><img src="assets/sgl-flash-attn-label.svg" height="28" alt="sgl-flash-attn"></a>

[![RSI-Infra · 大模型推理多智能体优化框架](https://raw.githubusercontent.com/cuihangbin/RSI-Infra/main/site/assets/banner.svg)](https://cuihangbin.github.io/RSI-Infra/?lang=zh)

## 推理实验手记

- **02 · [单独调参都不达标，哪两层一起改才行？](https://cuihangbin.github.io/RSI-Infra/notes.html?lang=zh)** 在双 TP4 的 CPU 模拟中，单独调整网关路由或内核配置都超出了延迟门槛，两者一起改就通过了。复用历史后，优胜组合从第 8 次试验提前到第 6 次出现。两轮都测完了 14 个候选。
- **01 · [单卡 H20 上，每轮接受更多 Token，为什么吞吐量反而更低？](https://cuihangbin.github.io/RSI-Infra/dmtp.html?lang=zh)** 我在 [vLLM #71185](https://github.com/vllm-project/vllm/pull/71185) 报告了 DMTP 的实测结果。并发为 1 时，输出吞吐量是仅目标模型的 4.90 倍，同时比 DFlash2 低 5.4%。可以切换并发查看准确率和残差消融。

## 我想验证的下一个问题

在相同的试验预算下，从旧负载学到的策略，能否在新负载上更早找到符合要求的改动？我在[源码实验](https://github.com/cuihangbin/RSI-Infra/blob/main/docs/evolution.zh-CN.md)中让两条策略竞争。候选补丁必须在预留输入上通过正确性和延迟复测，后续搜索才能复用成功经验。

[观看 31 秒内核实验回放](https://cuihangbin.github.io/RSI-Infra/?lang=zh#demo) · [本机运行模拟](https://github.com/cuihangbin/RSI-Infra/blob/main/README.zh-CN.md#参数搜索快速开始) · [分享匿名负载](https://github.com/cuihangbin/RSI-Infra/issues/new?template=workload.yml)

## 已合并的开源贡献

| 项目 | 贡献 |
| --- | --- |
| SGLang | [将未完成的分块预填充计入路由负载 · #50088](https://github.com/sgl-project/sglang/pull/50088) · [复现脚本](https://github.com/cuihangbin/sglang/tree/a7eaee3e39d831fb97c3fcf360e3c97bfb0d1f39/benchmark/dp_attention_routing) |
| vLLM | [KV Cache 加载失败恢复 · #65159](https://github.com/vllm-project/vllm/pull/65159)（共同作者）。我定位了多批次在途时的回滚问题，并在 [H20 上逐 Token 验证恢复结果](https://github.com/vllm-project/vllm/pull/65159#issuecomment-6601686073)。 |
| FlashInfer | [为 Gated DeltaNet 实现实验性 SM120 CuTe 预填充后端 · #6342](https://github.com/flashinfer-ai/flashinfer/pull/6342) |
| sgl-flash-attn | [恢复 SM90 上头维度为 256 的 FA3 FP8 分页注意力性能 · #55](https://github.com/sgl-project/sgl-flash-attn/pull/55) · [集成至 sgl-kernel](https://github.com/sgl-project/sgl-flash-attn/commit/a1f7f16c8f23a7eb2775febb265e4e7f275f7f93) |

[长上下文推理 · 四张 GPU 在预填充时如何共享 KV（14 页图解）](https://github.com/cuihangbin/cuihangbin/blob/main/docs/deepseek-v4-flash-cp/README.md) · [其他实验和开发分支](https://github.com/cuihangbin/cuihangbin/blob/main/README.md#selected-open-source-contributions)
