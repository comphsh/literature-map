# NeuroAgent

2026 arxiv · 神经影像与科研 Agent · 附件条目 133

## 作者

Lujia Zhong †1,2 , Yihao Xia †1 , Jianwei Zhang †1,2 , Shuo huang 1,3 , Jiaxin Yue 1,2 , Mingyang Xia 1,2 , Yonggang Shi 1,2,3 and for the Alzheimer’s Disease Neuroimaging Initiative

## 一句话解释

Agent 编写并运行神经影像处理代码，覆盖多模态预处理和分析步骤。启发是自动化能串联复杂流程；不同电脑和软件环境会影响复现。

## 前提假设（人话）

依赖本地影像软件、数据格式和多模态管线；自动重试可能修复代码错误，但不能判断科学结论是否成立。

## 论文要解决的问题

统一多模态神经影像预处理和下游

## 方法（术语与通俗说明）

分层 Agent 调用 sMRI、fMRI、dMRI、PET 管线，并支持自然语言分析。

## 论文验证

展示从多模态预处理到下游统计/疾病任务的实例。

## 局限与验证边界

不同模态的标准操作和验证要求不同，现场软件环境改变可能影响可执行性。

## 待验证的技术问题

比较人工脚本与 Agent，记录参数正确率和失败恢复。

## 待验证的场景问题

更换格式、软件依赖或现场设备时能否复做？

## 原文位置

本地 PDF p. 3 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2605.06584v1




## 直接相连的论文

- ↔ [NeuroPilot](134-neuropilot.md) · 同题并行 · 端到端交互与队列级预处理。NeuroAgent 涵盖下游，NeuroPilot 强调数据标准化、预处理和 QC。
- ↔ [BrainPilot](110-brainpilot.md) · 同题并行 · 影像分析链与科研任务链。比较数据处理复做和研究过程追踪的不同覆盖。
