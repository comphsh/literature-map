# CortexMAE / BRAINMARKS
作者：Connor Lane 1 2 Mihir Tripathy 1 3 Leema Krishna Murali 1 Ratna Sagari Grandhi 1 Shamus Sim Zi Yang Sam Gijsen 1 4 Debojyoti Das 1 Manish Ram 1 Utkarsh Kumar Singh 1 Cesar Kadir Torrico Villanueva 1 Yuxiang Wei 1 5 Will Beddow 1 Gianfranco Cortes´ 1 6 Suin Cho 1 Daniel Z. Kaplan 1 Benjamin Warner 1 2 Tanishq Mathew Abraham 1 2 Paul S. Scotti 1 2

2026 ICML · 空间表示与临床数据 · 附件条目 101

## 解决的问题

皮层平面图与 fMRI 缩放

## 核心方法

皮层投影成 2D patch，以 MAE 训练 ViT，比较三种空间表示。

## 论文验证

报告缩放趋势和 Brainmarks 受控比较，受试者特征预测未出现统一领先者。

## 局限与验证边界

当前受试者特征预测仍无明确统一领先结果；皮层以外信号的利用受到输入投影范围约束。

## 待验证的技术问题

检测平面切缝、皮层外损失及等算力表示差异。

## 待验证的场景问题

疾病主要涉及皮层下时，能否维持泛化？


## 直接相连的论文

- ← [NeuroSTORM](papers/120-neurostorm.md) · 论文基线 · 4D 体积与平面图。CortexMAE 论文使用 NeuroSTORM 作为对照，见 PDF pp. 8–11 的基线与评估。
- → [FlatClip](papers/106-flatclip.md) · 原文引用 · 平面图上的两种骨干。FlatClip §2 讨论 CortexMAE-F 的 fMRI 预训练，自己使用冻结 SigLIP2。
- → [ReadyNeuro / CortexMAE](papers/113-readyneuro-cortexmae.md) · 沿用或扩展 · CortexMAE 迁到原生空间。ReadyNeuro 方法直接沿用 CortexMAE 的设计元素，将主要输入改为原生空间 4D 体积。
- → [fMRI Scaling Study](papers/211-fmri-scaling-study.md) · 论文基线 · 平面 MAE 与受控 ROI 扩展。fMRI Scaling Study 讨论 CortexMAE，并在评估中作为对照；新扩展实验统一为 ROI LeJEPA。
