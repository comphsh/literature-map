# BrainMass

2024 TMI · 脑连接组与临床解释 · 附件条目 125

## 作者

Yanwu Yang, Member, IEEE, Chenfei Ye, Guinan Su, Ziyao Zhang, Zhikai Chang, Hairui Chen, Piu Chan, Yue Yu, Ting Ma Member, IEEE

## 一句话解释

用不同时间采样得到的连接矩阵作为相近视图训练模型。启发是静态连接网络也能用于大规模自监督；压成相关矩阵会丢失活动先后顺序和短暂变化。

## 前提假设（人话）

输入是固定图谱下由时间序列计算的静态功能连接矩阵；随机删帧后仍假设连接关系保留有用语义。

## 论文要解决的问题

静态脑连接组可迁移预训练

## 方法（术语与通俗说明）

随机删时间点生成 pseudo-FC，使用 Mask-ROI 与潜表征对齐。

## 论文验证

多队列预训练，评估脑疾病任务与少样本/零样本设置。

## 局限与验证边界

静态 FC 汇总时间点，无法从该输入直接恢复帧级时序。

## 待验证的技术问题

静态相关聚合掉时序，需测增强是否抹掉弱病理相关信号。

## 待验证的场景问题

站点留出且年龄和头动匹配时增益是否稳定？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2403.01433v1




## 直接相连的论文

- → [Brain Harmony](121-brain-harmony.md) · 论文基线 · 静态 FC 与异质 TR 动态。Brain Harmony 表 1 比较 BrainMass，后者以静态连接而非原始时序建模。
- → [MV-BrainFM](103-mv-brainfm.md) · 论文基线 · 静态连接预训练对照。MV-BrainFM §§II–IV 对比同类静态功能连接预训练，包括 BrainMass。
- → [BrainGFM](115-braingfm.md) · 论文基线 · 连接组预训练与脑图提示。BrainGFM 将 BrainMass 作为连接组基线，并比较图构建与输入表征。
- → [FCN-LLM](128-fcn-llm.md) · 原文引用 · 连接组编码到图级指令。FCN-LLM §2 引用 BrainMass，区分预训练图表征与 LLM 交互。
- → [fMRI-LM](129-fmri-lm.md) · 论文基线 · 静态连接与时序 token。fMRI-LM 实验表列 BrainMass；两者输入空间与任务接口有别。
- → [Brain-DiT](117-brain-dit.md) · 论文基线 · BrainMass 表 1、2 基线。Brain-DiT 本地原文表 1、表 2 和 Baselines and Evaluation：BrainMass 列为预训练表征基线。
- → [BrainWorld](309-brainworld.md) · 论文基线 · BrainMass 功能条件与表征基线。BrainWorld 本地原文 §4.4、表 3 及补充材料 §C：BrainMass 用于 past-FC 编码，并作为下游比较模型。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · BrainMass · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 论文基线 · BrainMass 缩放研究对照。fMRI Scaling Study §2 讨论 Brain-Mass 的 EMA 目标编码器方法；OOD 表格报告 BrainMASS 对照。
