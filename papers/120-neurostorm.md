# NeuroSTORM

2025 arXiv · 2026 BME · 空间表示与临床数据 · 附件条目 120

## 作者

Cheng Wang 1 , Yu Jiang 1 , Zhihao Peng 1 , Chenxin Li 1 , Changbae Bang 2 , Lin Zhao 3 , Wanyi Fu 4

## 一句话解释

直接处理 4D 体素影像，用移位窗口和 Mamba 建模空间与时间，减少对人工 ROI 的依赖。启发是保留细粒度空间信息；代价是预处理和算力要求较高，跨站点效果需独立评估。

## 前提假设（人话）

依赖标准空间配准、固定体积尺寸及统一时间采样；每个训练片段只有有限帧数，长时间依赖可能被切断。

## 论文要解决的问题

对 4D fMRI 统一预训练与快速适配

## 方法（术语与通俗说明）

Shifted-Window Mamba 在 4D 体积建模，配轻量下游适配。

## 论文验证

评估多项人口学、表型、临床疾病、重识别和状态任务，含院内数据。

## 局限与验证边界

模型直接读标准化 4D 影像。体素架构效益与跨中心预处理效应需要控条件区分。

## 待验证的技术问题

比较体积表征与 ROI 在控预算和相同划分下的贡献。

## 待验证的场景问题

常规临床分布、未见年龄和协议下的增益能否复现？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2506.11167v2




## 直接相连的论文

- → [Omni-fMRI](118-omni-fmri.md) · 论文基线 · 体素骨干与动态分块。Omni-fMRI 主实验报告 NeuroSTORM，对照体素路线。
- → [CortexMAE / Brainmarks](101-cortexmae-brainmarks.md) · 论文基线 · 4D 体积与平面图。CortexMAE 论文使用 NeuroSTORM 作为对照，见 PDF pp. 8–11 的基线与评估。
- → [ReadyNeuro / CortexMAE](113-readyneuro-cortexmae.md) · 论文基线 · 原生与模板空间建模。ReadyNeuro 论文主结果表列 NeuroSTORM 作跨工作参照，应按表内各模型训练规模解读。
- ↔ [NeuroVFM](102-neurovfm.md) · 同题并行 · 临床 MRI/CT 与临床 fMRI。NeuroVFM 从院内常规 MRI/CT 学习；NeuroSTORM 的院内证据是功能 MRI。采集场景不同。
- → [BrainWorld](309-brainworld.md) · 论文基线 · NeuroSTORM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：NeuroSTORM 纳入预测生成与下游迁移比较。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · NeuroSTORM · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
