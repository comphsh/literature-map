# BrainWorld
作者：Junfeng Xia 1 Wenhao Ye 1,3 Junxiang Zhang 1,4 Xuanye Pan 1 Mo Wang 2,1,5,\* Quanying Liu 1,4,5,\*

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

- ← [Brain Harmony](papers/121-brain-harmony.md) · 论文基线 · 融合表征与未来生成。BrainWorld §2.3 与表 1–2：引用并对照 Brain Harmony，将 sMRI 用作生成条件。
- ↔ [Brain-DiT](papers/117-brain-dit.md) · 同团队作者重叠 · 共享作者团队；扩散表征与预测生成。Brain-DiT 与 BrainWorld 作者表均列 Junfeng Xia、Wenhao Ye、Xuanye Pan、Mo Wang、Quanying Liu。两文任务不同，作者重叠本身不证明方法继承。
- ← [Omni-fMRI](papers/118-omni-fmri.md) · 论文基线 · 功能表征用于生成对照。BrainWorld 表 1–2 将 Omni-fMRI 列为功能输入对照。
- ← [BrainLM](papers/123-brainlm.md) · 论文基线 · BrainLM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：BrainLM 纳入预测生成与下游迁移比较。
- ← [NeuroSTORM](papers/120-neurostorm.md) · 论文基线 · NeuroSTORM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：NeuroSTORM 纳入预测生成与下游迁移比较。
- ← [Brain-JEPA](papers/122-brain-jepa.md) · 论文基线 · Brain-JEPA 表征基线。BrainWorld 本地原文 §4.4、表 3 及补充材料模型说明：Brain-JEPA 作为下游表征模型比较。
- ← [BrainMass](papers/125-brainmass.md) · 论文基线 · BrainMass 功能条件与表征基线。BrainWorld 本地原文 §4.4、表 3 及补充材料 §C：BrainMass 用于 past-FC 编码，并作为下游比较模型。
- ← [SLIM-Brain](papers/119-slim-brain.md) · 论文基线 · SLIM-Brain 表征基线。BrainWorld 本地原文补充模型对照表：SLIM-Brain 列为下游表征对照。
