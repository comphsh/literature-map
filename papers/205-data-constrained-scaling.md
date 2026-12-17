# Data-Constrained Scaling

2023 NIPS · 可用信息与训练扩展 · 附件条目 205

## 解决的问题

唯一数据耗尽时如何分配算力

## 核心方法

控制训练语料的重复与参数规模，拟合重复 token 边际收益递减。

## 论文验证

报告特定实验区间内低轮次重复的开销收益关系。

## 局限与验证边界

重复收益随数据规模、轮数和模型变化；语言结果不能直接换算成影像重复扫描。

## 待验证的技术问题

以受试者分组，比较重采/重复切片和加入新受试者的学习曲线。

## 待验证的场景问题

稀有病种中如何分配重复与新增采集？

## 直接相连的论文

- ← [Chinchilla](203-chinchilla.md) · 沿用或扩展 · 唯一 token 到重复数据。Data-Constrained Scaling 明确扩展 Chinchilla 模型，估计重复数据边际收益。
- [Textbooks Are All You Need](204-textbooks-are-all-you-need.md) · 同题并行 · 数据质量与重复量。两作分别衡量语料筛选/合成与重复带来的训练收益。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2023_NIPS_Scaling%20Data-Constrained%20Language%20Models.pdf)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
