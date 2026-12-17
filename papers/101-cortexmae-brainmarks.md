# CortexMAE / Brainmarks

2026 ICML · 空间表示与临床数据 · 附件条目 101

## 作者

Connor Lane 1 2 Mihir Tripathy 1 3 Leema Krishna Murali 1 Ratna Sagari Grandhi 1 Shamus Sim Zi Yang Sam Gijsen 1 4 Debojyoti Das 1 Manish Ram 1 Utkarsh Kumar Singh 1 Cesar Kadir Torrico Villanueva 1 Yuxiang Wei 1 5 Will Beddow 1 Gianfranco Cortes´ 1 6 Suin Cho 1 Daniel Z. Kaplan 1 Benjamin Warner 1 2 Tanishq Mathew Abraham 1 2 Paul S. Scotti 1 2

## 一句话解释

把皮层活动图当作视频输入视觉 Transformer，并用 Brainmarks 比较数据和模型规模。启发是二维视觉模型可以复用到皮层信号；但扩大模型并没有在所有受试者特征任务上稳定胜过传统方法。

## 前提假设（人话）

模型主要处理展平后的皮层表面，因此结论不能自动覆盖海马、杏仁核等皮层下结构；平面展开会带来切缝和形变。

## 论文要解决的问题

皮层平面图与 fMRI 缩放

## 方法（术语与通俗说明）

皮层投影成 2D patch，以 MAE 训练 ViT，比较三种空间表示。

## 论文验证

报告缩放趋势和 Brainmarks 受控比较，受试者特征预测未出现统一领先者。

## 局限与验证边界

当前受试者特征预测仍无明确统一领先结果；皮层以外信号的利用受到输入投影范围约束。

## 待验证的技术问题

检测平面切缝、皮层外损失及等算力表示差异。

## 待验证的场景问题

疾病主要涉及皮层下时，能否维持泛化？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2510.13768v3




## 直接相连的论文

- ← [NeuroSTORM](120-neurostorm.md) · 论文基线 · 4D 体积与平面图。CortexMAE 论文使用 NeuroSTORM 作为对照，见 PDF pp. 8–11 的基线与评估。
- → [FlatClip](106-flatclip.md) · 原文引用 · 平面图上的两种骨干。FlatClip §2 讨论 CortexMAE-F 的 fMRI 预训练，自己使用冻结 SigLIP2。
- → [ReadyNeuro / CortexMAE](113-readyneuro-cortexmae.md) · 沿用或扩展 · CortexMAE 迁到原生空间。ReadyNeuro 方法直接沿用 CortexMAE 的设计元素，将主要输入改为原生空间 4D 体积。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 论文基线 · 平面 MAE 与受控 ROI 扩展。fMRI Scaling Study 讨论 CortexMAE，并在评估中作为对照；新扩展实验统一为 ROI LeJEPA。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · CortexMAE · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
