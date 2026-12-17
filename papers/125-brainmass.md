# BrainMass

2024 TMI · 脑连接组与临床解释 · 附件条目 125

## 解决的问题

静态脑连接组可迁移预训练

## 核心方法

随机删时间点生成 pseudo-FC，使用 Mask-ROI 与潜表征对齐。

## 论文验证

多队列预训练，评估脑疾病任务与少样本/零样本设置。

## 局限与验证边界

静态 FC 汇总时间点，无法从该输入直接恢复帧级时序。

## 待验证的技术问题

静态相关聚合掉时序，需测增强是否抹掉弱病理相关信号。

## 待验证的场景问题

站点留出且年龄和头动匹配时增益是否稳定？

## 直接相连的论文

- → [Brain Harmony](121-brain-harmony.md) · 论文基线 · 静态 FC 与异质 TR 动态。Brain Harmony 表 1 比较 BrainMass，后者以静态连接而非原始时序建模。
- → [MV-BrainFM](103-mv-brainfm.md) · 论文基线 · 静态连接预训练对照。MV-BrainFM §§II–IV 对比同类静态功能连接预训练，包括 BrainMass。
- → [BrainGFM](115-braingfm.md) · 论文基线 · 连接组预训练与脑图提示。BrainGFM 将 BrainMass 作为连接组基线，并比较图构建与输入表征。
- → [FCN-LLM](128-fcn-llm.md) · 原文引用 · 连接组编码到图级指令。FCN-LLM §2 引用 BrainMass，区分预训练图表征与 LLM 交互。
- → [fMRI-LM](129-fmri-lm.md) · 论文基线 · 静态连接与时序 token。fMRI-LM 实验表列 BrainMass；两者输入空间与任务接口有别。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2024_TMI_Brainmass%20Advancing%20brain%20network%20analysis%20for%20diagnosis%20with%20large-scale%20self-supervised%20learning.pdf)
- [在线来源](https://arxiv.org/abs/2403.01433v1)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
