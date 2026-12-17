# BrainWorld

2026 · 本地 NeurIPS 版 · fMRI 时序与生成 · 附件条目 309

## 作者

Junfeng Xia 1 Wenhao Ye 1,3 Junxiang Zhang 1,4 Xuanye Pan 1 Mo Wang 2,1,5,\* Quanying Liu 1,4,5,\*

## 一句话解释

BrainWorld 把过去脑活动和结构像当作条件，逐段生成未来 fMRI。它把基础模型从“学会表示脑活动”推进到“预测脑活动如何变化”，但长程生成会累积误差，生成样本也不等同于真实复测。

## 前提假设（人话）

需要预处理后的 4D fMRI、结构像及过去的功能连接；训练时间序列统一插值到 0.72 秒。模型假设近期历史对未来有预测价值。

## 论文要解决的问题

如何用个体 sMRI 与近期功能连接，条件化预测未来的全脑 4D fMRI？

## 方法（术语与通俗说明）

用 3D VAE 编码每帧空间结构，DiT 用 sMRI 和近期 FC 条件化去噪，逐窗自回归生成。

## 论文验证

报告最长 400 帧的条件预测，并测试生成样本增强和下游表征。§2.3 明确对照 Brain Harmony 的融合表征目标。

## 局限与验证边界

作者指出长序列有累积误差与时延。生成样本的增强收益与真实复测一致性、个体反事实有效性是不同证据。

## 待验证的技术问题

量化滚动误差、生成不确定性以及 sMRI / FC 条件错配对时空统计的影响。

## 待验证的场景问题

用重复扫描与外部患者站点评估生成增强，并检查其是否引入诊断捷径。

## 原文位置

PDF p. 3 §2.3；p. 6 §4.1；pp. 8–9 表 1–2、限制

## 在线来源

https://arxiv.org/abs/2606.17742v2




## 直接相连的论文

- ← [Brain Harmony](121-brain-harmony.md) · 论文基线 · 融合表征与未来生成。BrainWorld §2.3 与表 1–2：引用并对照 Brain Harmony，将 sMRI 用作生成条件。
- ← [Brain-DiT](117-brain-dit.md) · 论文基线 · Brain-DiT 下游表征基线 · 共享核心作者。BrainWorld 补充材料基线比较将 Brain-DiT 纳入下游表征评估；两文作者表共同列出 Junfeng Xia、Wenhao Ye、Xuanye Pan、Mo Wang、Quanying Liu。论文基线关系有正文依据，作者重叠说明合作连续性。
- ← [Omni-fMRI](118-omni-fmri.md) · 论文基线 · 功能表征用于生成对照。BrainWorld 表 1–2 将 Omni-fMRI 列为功能输入对照。
- ← [BrainLM](123-brainlm.md) · 论文基线 · BrainLM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：BrainLM 纳入预测生成与下游迁移比较。
- ← [NeuroSTORM](120-neurostorm.md) · 论文基线 · NeuroSTORM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：NeuroSTORM 纳入预测生成与下游迁移比较。
- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · Brain-JEPA 表征基线。BrainWorld 本地原文 §4.4、表 3 及补充材料模型说明：Brain-JEPA 作为下游表征模型比较。
- ← [BrainMass](125-brainmass.md) · 论文基线 · BrainMass 功能条件与表征基线。BrainWorld 本地原文 §4.4、表 3 及补充材料 §C：BrainMass 用于 past-FC 编码，并作为下游比较模型。
- ← [SLIM-Brain](119-slim-brain.md) · 论文基线 · SLIM-Brain 表征基线。BrainWorld 本地原文补充模型对照表：SLIM-Brain 列为下游表征对照。
