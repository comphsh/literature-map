# PVI / Dataset Difficulty

2022 ICML · 可用信息与训练扩展 · 附件条目 202

## 解决的问题

衡量给定模型下的数据和样本难度

## 核心方法

以 V-usable information 和点态 PVI 比较样本、属性和数据切片。

## 论文验证

用 NLP 数据说明切片和输入变换的诊断性。

## 局限与验证边界

PVI 由指定模型和数据决定，低值可来自噪声、罕见样本或模型失配。

## 待验证的技术问题

比较生物信号难度与站点或标签噪声带来的假难度。

## 待验证的场景问题

可否用低 PVI 子集寻找需要人工核查的病种或站点？

## 直接相连的论文

- ← [V-Information](201-v-information.md) · 沿用或扩展 · V-信息到点态难度。《Understanding Dataset Difficulty》引言与 §2 明确基于 Xu 等的 V-information，加点态度量。
- [fMRI Scaling Study](211-fmri-scaling-study.md) · 评估迁移 · 量化训练样本的可用信息。本图提议用 PVI 做站点或低质量切片分析；需控制模型族和数据泄漏。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2022_ICML_Understanding%20Dataset%20Difficulty%20with%20V-Usable%20Information.pdf)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
