# Chinchilla

2022 NIPS · 可用信息与训练扩展 · 附件条目 203

## 作者

Jordan Hoffmann $^{*}$ , Sebastian Borgeaud $^{*}$ , Arthur Mensch $^{*}$ , Elena Buchatskaya, Trevor Cai, Eliza Rutherford

## 一句话解释

在固定算力下估计模型参数量与训练 token 的合适搭配。启发是扩模型时也要同步考虑数据量；fMRI 数据需重新定义有效样本并实测。

## 前提假设（人话）

结论来自特定语言模型训练规模和数据条件；token 不是独立患者或扫描的同义词。

## 论文要解决的问题

固定训练算力分多少参数和 token

## 方法（术语与通俗说明）

用多规模 LLM 与 IsoFLOPs 拟合，在相同算力下训练候选模型。

## 论文验证

原文给出模型和新 token 近似同步扩展的经验结果。

## 局限与验证边界

拟合来自见到的语言模型范围与相对独立 token，迁移到成像须重新拟合。

## 待验证的技术问题

把唯一受试者、检查和 patch 单位分别定义再拟合。

## 待验证的场景问题

影像和重复扫描中，有效样本能否用 token 数近似？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2203.15556v1




## 直接相连的论文

- → [Data-Constrained Scaling](205-data-constrained-scaling.md) · 沿用或扩展 · 唯一 token 到重复数据。Data-Constrained Scaling 明确扩展 Chinchilla 模型，估计重复数据边际收益。
- → [Llama 3](207-llama-3.md) · 原文引用 · 预算分配与实训拟合。Llama 3 报告模型开发的缩放分析，具体参考 Chinchilla，见 PDF p. 7 等。
- ↔ [Graph Scaling Laws](208-graph-scaling-laws.md) · 同题并行 · token 与图节点/边。把数据尺度问题从语言迁到不等大的图，计量单位不同。
- ↔ [EHR Scaling Laws](212-ehr-scaling-laws.md) · 同题并行 · 语言 token 与患者事件。两作都用 IsoFLOPs 思路，EHR 样本单位与数据生成机制不同。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 原文引用 · 等算力分配迁到 fMRI。fMRI Scaling Study 引用 Hoffmann 等并用受控实验重估影像数据、模型与时长的关系。
