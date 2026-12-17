# BrainWorld

2026 · 本地 NeurIPS 版 · fMRI 时序与生成 · 附件条目 309

## 解决的问题

如何用个体 sMRI 与近期功能连接，条件化预测未来的全脑 4D fMRI？

## 输入与假设

训练时序插值到 0.72 s；结构像及历史窗可作为生成条件，窗口滚动时以前次片段作为上下文。

## 核心方法

用 3D VAE 编码每帧空间结构，DiT 用 sMRI 和近期 FC 条件化去噪，逐窗自回归生成。

## 论文验证

报告最长 400 帧的条件预测，并测试生成样本增强和下游表征。§2.3 明确对照 Brain Harmony 的融合表征目标。

## 局限与验证边界

作者指出长序列有累积误差与时延。生成样本的增强收益与真实复测一致性、个体反事实有效性是不同证据。

## 待验证的技术问题

量化滚动误差、生成不确定性以及 sMRI / FC 条件错配对时空统计的影响。

## 待验证的场景问题

用重复扫描与外部患者站点评估生成增强，并检查其是否引入诊断捷径。

## 直接相连的论文

- ← [Brain Harmony](121-brain-harmony.md) · 论文基线 · 融合表征与未来生成。BrainWorld §2.3 与表 1–2：引用并对照 Brain Harmony，将 sMRI 用作生成条件。
- [Brain-DiT](117-brain-dit.md) · 同题并行 · 扩散表征与滚动生成。同用扩散方法，前者去噪预训练表征，后者预测未来 4D 窗口。
- ← [Omni-fMRI](118-omni-fmri.md) · 论文基线 · 功能表征用于生成对照。BrainWorld 表 1–2 将 Omni-fMRI 列为功能输入对照。

## 原文

PDF p. 3 §2.3；p. 6 §4.1；pp. 8–9 表 1–2、限制

- [本地 PDF](../../../../paper_list/2026_NIPS_BrainWorld%20Modeling%20Whole-Brain%20Functional%20Dynamics%20through%20Predictive%204D%20fMRI%20Generation.pdf)
- [在线来源](https://arxiv.org/abs/2606.17742v2)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
