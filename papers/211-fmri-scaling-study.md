# fMRI Scaling Study

2026 arxiv · 可用信息与训练扩展 · 附件条目 211

## 作者

Wenhao Ye 1,2 Xuanye Pan 1 Junfeng Xia 1 Junxiang Zhang 1,4 Junjie Yu 1

## 一句话解释

系统改变 fMRI 训练数据量、模型参数和算力，测哪些因素带来提升。启发是脑模型也需要自己的缩放曲线；固定表示下得到的规律不能自动代表体素或多模态模型。

## 前提假设（人话）

主要实验固定 ROI 输入和 LeJEPA 预训练框架；变化的数据、参数与训练时间有特定预算范围。

## 论文要解决的问题

固定预算下数据量、网络与训练如何配

## 方法（术语与通俗说明）

在同一 ROI 预训练框架中用 LeJEPA/SIGReg，独立改变模型、数据规模和时长。

## 论文验证

二百多个数据源，含等算力分配比较及 OOD 任务评估。

## 局限与验证边界

主要缩放实验固定于一个 ROI 预训练配置，参数–数据规律仍需其他空间表示复核。

## 待验证的技术问题

比较唯一受试者与扫描次数、站点多样性及高质量样本构成。

## 待验证的场景问题

在不同空间表示和未见临床队列上，最优配方能否复现？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2609.27232v2




## 直接相连的论文

- ↔ [PVI / Dataset Difficulty](202-pvi-dataset-difficulty.md) · 评估迁移 · 量化训练样本的可用信息。本图提议用 PVI 做站点或低质量切片分析；需控制模型族和数据泄漏。
- ← [Chinchilla](203-chinchilla.md) · 原文引用 · 等算力分配迁到 fMRI。fMRI Scaling Study 引用 Hoffmann 等并用受控实验重估影像数据、模型与时长的关系。
- ← [CortexMAE / Brainmarks](101-cortexmae-brainmarks.md) · 论文基线 · 平面 MAE 与受控 ROI 扩展。fMRI Scaling Study 讨论 CortexMAE，并在评估中作为对照；新扩展实验统一为 ROI LeJEPA。
- ← [LeJEPA](301-lejepa.md) · 沿用或扩展 · SIGReg 用于 fMRI 扩展实验。fMRI Scaling Study 方法明确使用 LeJEPA 的 SIGReg，目标改为 fMRI ROI 时序。
- ↔ [ReadyNeuro / CortexMAE](113-readyneuro-cortexmae.md) · 同题并行 · 增加真实数据与分配算力。ReadyNeuro 改数据预处理与可用语料；Scaling Study 固定框架拆分预算变量。
- ↔ [Graph Scaling Laws](208-graph-scaling-laws.md) · 评估迁移 · 区分规模的计量单位。将节点/边规模的思路转为受试者、扫描、站点和 token 的对照；本图提出。
- ↔ [3D Medical Scaling](213-3d-medical-scaling.md) · 同题并行 · 总样本量与域配比。前者在 fMRI 内分配模型与数据规模，后者估计不同 3D 影像域的非对称迁移。
- ↔ [FlatClip](106-flatclip.md) · 同团队作者重叠 · 共享核心作者团队。FlatClip 与 fMRI Scaling Study 作者表共同列出 Mo Wang、Junfeng Xia、Wenhao Ye、Quanying Liu。
- ← [BrainLM](123-brainlm.md) · 论文基线 · BrainLM 缩放研究对照。fMRI Scaling Study §2 回顾 BrainLM 的数据和模型规模实验，表 2 及附录比较其不同规模检查点。
- ← [BrainMass](125-brainmass.md) · 论文基线 · BrainMass 缩放研究对照。fMRI Scaling Study §2 讨论 Brain-Mass 的 EMA 目标编码器方法；OOD 表格报告 BrainMASS 对照。
- ← [Brain-JEPA](122-brain-jepa.md) · 原文引用 · JEPA 目标与缩放设计背景。fMRI Scaling Study §2.1 讨论 Brain-JEPA 的 EMA 目标编码器和潜表征预测，并以 LeJEPA 作为简化设计依据。此处标注论文中的方法讨论，不表示复现了 Brain-JEPA 基线。
