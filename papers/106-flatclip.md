# FlatClip

2026 NIPS · 空间表示与临床数据 · 附件条目 106

## 作者

Mo Wang 1,2 Wenhao Ye 1,3 Zihan Ning 1 Jiayu Zuo 1 Junfeng Xia 1 Hongkai Wen 4,2,∗ Quanying Liu 1,∗

## 一句话解释

将皮层活动渲染成图像，冻结 SigLIP2，只训练简单读出层。启发是可以低成本复用视觉底座；结果主要支持所测任务，不能直接推出对静息态或临床诊断同样有效。

## 前提假设（人话）

需要把皮层信号投影成平面图；冻结视觉模型能否理解脑图，取决于自然图像特征是否适合该输入。

## 论文要解决的问题

复用冻结视觉模型

## 方法（术语与通俗说明）

将皮层活动变为解剖对应平面图，冻结 SigLIP2，只训练读出层。

## 论文验证

静息四基准与 NSD，部分优于 ROI 基线，整体弱于最强体素模型；扰动空间排布使结果下滑。

## 局限与验证边界

相对强体素基线的差距可见于静息基准；所测 NSD 依赖任务相关皮层区域选择。

## 待验证的技术问题

在等输入区域、等读出下比较冻结视觉与 fMRI 预训练。

## 待验证的场景问题

非视觉任务、皮层下主导疾病及新站点能否获益？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2609.31204v2




## 直接相连的论文

- ← [Omni-fMRI](118-omni-fmri.md) · 论文基线 · 体素预训练与冻结视觉。FlatClip 的比较包含 Omni-fMRI，评估跨空间表示。
- ← [CortexMAE / Brainmarks](101-cortexmae-brainmarks.md) · 原文引用 · 平面图上的两种骨干。FlatClip §2 讨论 CortexMAE-F 的 fMRI 预训练，自己使用冻结 SigLIP2。
- ↔ [SLIM-Brain](119-slim-brain.md) · 同团队作者重叠 · 共享核心作者团队。SLIM-Brain 与 FlatClip 作者表共同列出 Mo Wang、Junfeng Xia、Wenhao Ye、Quanying Liu、Hongkai Wen。
- ↔ [fMRI Scaling Study](211-fmri-scaling-study.md) · 同团队作者重叠 · 共享核心作者团队。FlatClip 与 fMRI Scaling Study 作者表共同列出 Mo Wang、Junfeng Xia、Wenhao Ye、Quanying Liu。
