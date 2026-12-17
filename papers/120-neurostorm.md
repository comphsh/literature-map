# NeuroSTORM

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

- → [Omni-fMRI](118-omni-fmri.md) · 论文基线 · 体素骨干与动态分块。Omni-fMRI 主实验报告 NeuroSTORM，对照体素路线。
- → [CortexMAE / BRAINMARKS](101-cortexmae-brainmarks.md) · 论文基线 · 4D 体积与平面图。CortexMAE 论文使用 NeuroSTORM 作为对照，见 PDF pp. 8–11 的基线与评估。
- → [ReadyNeuro / CortexMAE](113-readyneuro-cortexmae.md) · 论文基线 · 原生与模板空间建模。ReadyNeuro 论文主结果表列 NeuroSTORM 作跨工作参照，应按表内各模型训练规模解读。
- [NeuroVFM](102-neurovfm.md) · 同题并行 · 临床 MRI/CT 与临床 fMRI。NeuroVFM 从院内常规 MRI/CT 学习；NeuroSTORM 的院内证据是功能 MRI。采集场景不同。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_BME_Towards%20a%20general-purpose%20foundation%20model%20for%20fMRI%20analysis.pdf)
- [在线来源](https://arxiv.org/abs/2506.11167v2)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
