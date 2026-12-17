# EHR Scaling Laws

2026 arxiv · 可用信息与训练扩展 · 附件条目 212

## 解决的问题

把算力分配问题放到电子病历

## 核心方法

用 MIMIC-IV 患者时间线训练多尺度 Transformer，比较 IsoFLOPs 与临床效用。

## 论文验证

展示所测 EHR 数据上的扩展曲线。

## 局限与验证边界

临床事件记法和单一主要数据源会约束估计的转移性。

## 待验证的技术问题

识别 token、就诊量、病人量和事件稀疏性影响。

## 待验证的场景问题

迁到另一家医院或换成 fMRI 时需重新测哪些系数？

## 直接相连的论文

- [Chinchilla](203-chinchilla.md) · 同题并行 · 语言 token 与患者事件。两作都用 IsoFLOPs 思路，EHR 样本单位与数据生成机制不同。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_arxiv_Exploring%20Scaling%20Laws%20for%20EHR%20Foundation%20Models.pdf)
- [在线来源](https://arxiv.org/abs/2505.22964v2)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
