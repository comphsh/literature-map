# FCN-LLM

2026 arxiv · 脑信号与语言 · 附件条目 128, 139

## 解决的问题

让语言模型处理受试者脑连接组

## 核心方法

多尺度 FC 编码进语言模型语义空间，分阶段对齐及图级多任务指令微调。

## 论文验证

报告跨数据集零样本结果，涉及 19 种人口学、表型及精神病相关属性。

## 局限与验证边界

跨数据集结果和连边使用证据是不同问题；置乱拓扑是待做对照。

## 待验证的技术问题

用拓扑置乱、ROI 匿名化及只用文本更严格定位信息源。

## 待验证的场景问题

站点更换、诊断先验与图谱同时变化时能否保持校准？

## 直接相连的论文

- → [Surface Cues Over Structure](140-surface-cues-over-structure.md) · 原文引用 · 连接组对齐与线索消融。Surface Cues §II 引用 FCN-LLM，提出识别模型是否使用连边的独立评估问题。
- ← [BrainGFM](115-braingfm.md) · 原文引用 · 脑图提示与语言交互。FCN-LLM §2 讨论 BrainGFM，再定义多尺度 FC 与语言对齐。
- ← [BrainMass](125-brainmass.md) · 原文引用 · 连接组编码到图级指令。FCN-LLM §2 引用 BrainMass，区分预训练图表征与 LLM 交互。
- [fMRI-LM](129-fmri-lm.md) · 同题并行 · 时序语言化与连接组语言化。两论文分别把 fMRI 时序 token 和静态连接图接到 LLM。
- [BrainAgent · NeuroGraphs](137-brainagent-neurographs.md) · 同题并行 · 指令微调与工具检索。一个优化多任务 FC–LLM 接口，一个用外部知识和反思做分类。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_arxiv_FCN-LLM%20Empower%20LLM%20for%20Brain%20Functional%20Connectivity%20Network%20Understanding%20via%20Graph-level%20Multi-task%20Instruction%20Tuning.pdf)
- [本地 PDF · 审稿版本](../../../../paper_list/2026_arxiv_FCN-LLM%20%20EMPOWER%20LLM%20FOR%20BRAIN%20FUNCTIONAL%20CONNECTIVITY%20NETWORK%20UNDERSTANDING.pdf)
- [在线来源](https://arxiv.org/abs/2603.01135v1)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
