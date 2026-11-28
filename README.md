### Hi, I'm Nguyễn Trường Giang (Nguyen Truong Giang)

AI engineer at One Mount Group. I train large language models and optimize their inference (attention kernels, speculative decoding, multimodal serving), lately on AMD Instinct GPUs, and contribute that work to **[SGLang](https://github.com/sgl-project/sglang)**.

**Homepage:** [ntgiang71096.github.io](https://ntgiang71096.github.io) · **LinkedIn:** [Truong Giang Nguyen](https://www.linkedin.com/in/truong-giang-nguyen-4911b6218/) · **Google Scholar:** [Truong Giang Nguyen](https://scholar.google.com/citations?user=FWl0ySIAAAAJ)

#### SGLang contributions

| PR | Change | Result |
|---|---|---|
| [#27382](https://github.com/sgl-project/sglang/pull/27382) | Split-KV flash-decode attention for EAGLE target-verify (Triton backend) | 11× faster verify attention at 16K context; +30.6% output throughput end to end on MI350X |
| [#27793](https://github.com/sgl-project/sglang/pull/27793) | Tuned Triton extend-attention tiles for gfx950, head_dim > 128 | 1.6× faster extend-attention kernel; −19% prefill time on a 100K-token prompt |
| [#25669](https://github.com/sgl-project/sglang/pull/25669) | Async multimodal preprocessing in the EPD encode server. First contribution, credited in the [v0.5.13 release notes](https://github.com/sgl-project/sglang/releases/tag/v0.5.13) | −18% median latency, +26% throughput |
| [#30359](https://github.com/sgl-project/sglang/pull/30359) | Radix cache with mamba-extra-buffer for Qwen3.5 on ROCm. Co-authored, from my [#27141](https://github.com/sgl-project/sglang/pull/27141) | Unblocked the Qwen3.5-397B-A17B nightly test in AMD CI |
| [#43354](https://github.com/sgl-project/sglang/pull/43354) (open) | Fix wrong MoE output at small batch with aiter FP8 block-scale | Fixes garbled Qwen3.6-35B-A3B-FP8 output at TP1 on ROCm |

[All my SGLang pull requests →](https://github.com/sgl-project/sglang/pulls?q=is%3Apr+author%3Antgiang71096)

#### Research

Machine learning for software engineering and security, published at ESEC/FSE, ISSTA, SANER and IEEE TSE:

- [Multi-Granularity Detector for Vulnerability Fixes](https://doi.org/10.1109/TSE.2023.3281275), IEEE TSE 2023
- [VulCurator: A Vulnerability-Fixing Commit Detector](https://doi.org/10.1145/3540250.3558936), ESEC/FSE 2022 ([code](https://github.com/ntgiang71096/vfdetector))
- [HERMES: Using Commit-Issue Linking to Detect Vulnerability-Fixing Commits](https://doi.org/10.1109/SANER53432.2022.00018), SANER 2022
- [AutoPruner: Transformer-Based Call Graph Pruning](https://doi.org/10.1145/3540250.3549175), ESEC/FSE 2022
- [Test Mimicry to Assess the Exploitability of Library Vulnerabilities](https://doi.org/10.1145/3533767.3534398), ISSTA 2022
