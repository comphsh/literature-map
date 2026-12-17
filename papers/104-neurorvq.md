# NeuroRVQ

2026 NIPS · EEG 与多设备表征 · 附件条目 104

## 作者

Konstantinos Barmpas Imperial College London & Cogitat

## 一句话解释

用多尺度卷积和多级离散码本压缩信号，并特别约束频谱相位。启发是压缩时不只关注平均波形误差；重建好看仍不等于临床分类更准确。

## 前提假设（人话）

训练对象是 EEG、ECG、EMG 等生理信号；码本压缩必须在有限 token 数下尽量保留波形和相位。

## 论文要解决的问题

高保真离散生理信号

## 方法（术语与通俗说明）

分尺度时域卷积、分层残差向量量化及频谱相位损失，覆盖 EEG/ECG/EMG。

## 论文验证

比较重构并以各模态的掩码 token 模型检验下游。

## 局限与验证边界

重建保真与下游临床效用是两层证据；分模态模型的结果需要配对融合实验才能外推。

## 待验证的技术问题

比较相同码率时，时域/相位保真是否改善特定表型。

## 待验证的场景问题

跨设备或合用 fMRI 时，量化策略能否迁移？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2510.13068v5




## 直接相连的论文

- ↔ [NeuroLM](302-neurolm.md) · 同题并行 · 文本对齐与信号保真。NeuroLM 的 VQ 面向语言交互，NeuroRVQ 的 RVQ 面向保真与掩码信号建模。
- → [Universal Brain Model](307-universal-brain-model.md) · 原文引用 · RVQ tokenizer 与多设备模型。UBM 引用 NeuroRVQ，并在设备基准中报告其模型对照。
