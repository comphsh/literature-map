# NeuroSTORM
作者：Cheng Wang 1 , Yu Jiang 1 , Zhihao Peng 1 , Chenxin Li 1 , Changbae Bang 2 , Lin Zhao 3 , Wanyi Fu 4

2026 BME · 空间表示与临床数据 · 附件条目 120

## 解决的问题

对 4D fMRI 统一预训练与快速适配

## 核心方法

Shifted-Window Mamba 在 4D 体积建模，配轻量下游适配。

## 论文验证

评估多项人口学、表型、临床疾病、重识别和状态任务，含院内数据。

## 局限与验证边界

模型直接读标准化 4D 影像。体素架构效益与跨中心预处理效应需要控条件区分。

## 待验证的技术问题

比较体积表征与 ROI 在控预算和相同划分下的贡献。

## 待验证的场景问题

常规临床分布、未见年龄和协议下的增益能否复现？


## 直接相连的论文

- → [Omni-fMRI](papers/118-omni-fmri.md) · 论文基线 · 体素骨干与动态分块。Omni-fMRI 主实验报告 NeuroSTORM，对照体素路线。
- → [CortexMAE / Brainmarks](papers/101-cortexmae-brainmarks.md) · 论文基线 · 4D 体积与平面图。CortexMAE 论文使用 NeuroSTORM 作为对照，见 PDF pp. 8–11 的基线与评估。
- → [ReadyNeuro / CortexMAE](papers/113-readyneuro-cortexmae.md) · 论文基线 · 原生与模板空间建模。ReadyNeuro 论文主结果表列 NeuroSTORM 作跨工作参照，应按表内各模型训练规模解读。
- ↔ [NeuroVFM](papers/102-neurovfm.md) · 同题并行 · 临床 MRI/CT 与临床 fMRI。NeuroVFM 从院内常规 MRI/CT 学习；NeuroSTORM 的院内证据是功能 MRI。采集场景不同。
- → [BrainWorld](papers/309-brainworld.md) · 论文基线 · NeuroSTORM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：NeuroSTORM 纳入预测生成与下游迁移比较。
