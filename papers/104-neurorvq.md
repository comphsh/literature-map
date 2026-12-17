# NeuroRVQ

2026 NIPS · EEG 与多设备表征 · 附件条目 104

## 解决的问题

高保真离散生理信号

## 核心方法

分尺度时域卷积、分层残差向量量化及频谱相位损失，覆盖 EEG/ECG/EMG。

## 论文验证

比较重构并以各模态的掩码 token 模型检验下游。

## 局限与验证边界

重建保真与下游临床效用是两层证据；分模态模型的结果需要配对融合实验才能外推。

## 待验证的技术问题

比较相同码率时，时域/相位保真是否改善特定表型。

## 待验证的场景问题

跨设备或合用 fMRI 时，量化策略能否迁移？

## 直接相连的论文

- [NeuroLM](302-neurolm.md) · 同题并行 · 文本对齐与信号保真。NeuroLM 的 VQ 面向语言交互，NeuroRVQ 的 RVQ 面向保真与掩码信号建模。
- → [Universal Brain Model](307-universal-brain-model.md) · 原文引用 · RVQ tokenizer 与多设备模型。UBM 引用 NeuroRVQ，并在设备基准中报告其模型对照。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_NIPS_NeuroRVQ%20Multi-Scale%20Biosignal%20Tokenization%20for%20Generative%20Foundation%20Models.pdf)
- [在线来源](https://arxiv.org/abs/2510.13068v5)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
