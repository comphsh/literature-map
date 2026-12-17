# FlatClip
作者：Mo Wang 1,2 Wenhao Ye 1,3 Zihan Ning 1 Jiayu Zuo 1 Junfeng Xia 1 Hongkai Wen 4,2,∗ Quanying Liu 1,∗

2026 NIPS · 空间表示与临床数据 · 附件条目 106

## 解决的问题

复用冻结视觉模型

## 核心方法

将皮层活动变为解剖对应平面图，冻结 SigLIP2，只训练读出层。

## 论文验证

静息四基准与 NSD，部分优于 ROI 基线，整体弱于最强体素模型；扰动空间排布使结果下滑。

## 局限与验证边界

相对强体素基线的差距可见于静息基准；所测 NSD 依赖任务相关皮层区域选择。

## 待验证的技术问题

在等输入区域、等读出下比较冻结视觉与 fMRI 预训练。

## 待验证的场景问题

非视觉任务、皮层下主导疾病及新站点能否获益？


## 直接相连的论文

- ← [Omni-fMRI](papers/118-omni-fmri.md) · 论文基线 · 体素预训练与冻结视觉。FlatClip 的比较包含 Omni-fMRI，评估跨空间表示。
- ← [CortexMAE / Brainmarks](papers/101-cortexmae-brainmarks.md) · 原文引用 · 平面图上的两种骨干。FlatClip §2 讨论 CortexMAE-F 的 fMRI 预训练，自己使用冻结 SigLIP2。
