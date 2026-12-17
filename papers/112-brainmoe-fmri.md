# BrainMoE · fMRI

2025 NIPS · fMRI 时序与生成 · 附件条目 112

## 解决的问题

利用任务态脑活动提高 fMRI 迁移

## 核心方法

多认知状态的专家嵌入经交叉注意力认知适配器混合，用任务态与静息态数据。

## 论文验证

评估年龄性别、行为、疾病和 fMRI–EEG 相关任务。

## 局限与验证边界

跨任务和跨状态评估依据论文所选状态和分布；任务覆盖与数据规模可共同影响结果。

## 待验证的技术问题

控制训练规模，分离任务态覆盖、专家数量和适配器贡献。

## 待验证的场景问题

从已见任务迁到儿童静息或未见范式时收益是否保留？

## 直接相连的论文

- [Brain-DiT](117-brain-dit.md) · 同题并行 · 多状态专家与扩散。两篇均扩大 fMRI 状态覆盖。BrainMoE 混合认知专家，Brain-DiT 从不同状态条件化学习。
- [BrainMoE · EEG](114-brainmoe-eeg.md) · 同题并行 · 通道专家与认知专家。两篇 BrainMoE 分别按 EEG 通道路由和按 fMRI 认知状态融合。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2025_NIPS_BrainMoE%20Cognition%20Joint%20Embedding%20via%20Mixture-of-Expert%20Towards%20Robust%20Brain%20Foundation%20Model.pdf)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
