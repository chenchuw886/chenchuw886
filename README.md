## [vLLM-Ascend](https://github.com/vllm-project/vllm-ascend) · 2026

**[23 merged PRs](https://github.com/vllm-project/vllm-ascend/pulls?q=is%3Apr+author%3Achenchuw886+is%3Amerged+merged%3A2026-01-01..2026-12-31)** · **[4 PRs reviewed](https://github.com/vllm-project/vllm-ascend/pulls?q=is%3Apr+reviewed-by%3Achenchuw886+-author%3Achenchuw886+created%3A2026-01-01..2026-12-31)** · **Top 10%** of 4,922 contributors in the [2026 vLLM Yearbook](https://yearbook.vllm.ai/wrapped/?u=chenchuw886)

[![My 2026 vLLM Wrapped · 23 PRs merged, 4 reviewed, fastest merge in 9 minutes](assets/2026/card-landscape.jpg)](https://yearbook.vllm.ai/wrapped/?u=chenchuw886)

<p align="center">
  <img src="assets/2026/slide-1-landscape.jpg" width="32%" alt="My first year contributing to vLLM">
  <img src="assets/2026/slide-2-landscape.jpg" width="32%" alt="All 23 merged PRs were in vLLM-Ascend">
  <img src="assets/2026/slide-3-landscape.jpg" width="32%" alt="April was my busiest month with 14 PRs merged">
</p>

### Selected contributions

- **CPU binding** · [Prevented CPU assignments from overlapping](https://github.com/vllm-project/vllm-ascend/pull/8792), [fixed IRQ affinity on Ascend A3](https://github.com/vllm-project/vllm-ascend/pull/6945), and wrote the [user and developer guides](https://github.com/vllm-project/vllm-ascend/pull/7045).
- **DeepSeek V3.2** · [Fixed a startup failure](https://github.com/vllm-project/vllm-ascend/pull/8290) when one instance handles both prefill and decode with a shared KV cache.
- **Vision encoders** · [Restored FP32 attention](https://github.com/vllm-project/vllm-ascend/pull/10200) for models such as SigLIP on Ascend A2 and A3 while keeping the fast path for FP16 and BF16.
