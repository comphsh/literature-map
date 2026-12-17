# NeuroPilot

2026 arxiv · 神经影像与科研 Agent · 附件条目 134

## 作者

Yi y ao Chen # , Yuchen g Li # , Junhon g Ton g , Shao q i Wan g , Kunhao Zhou, Zi q uan Wei, M on i ca M urea, R an R en, M ar i ssa DiPi ero, Ti ng ti ng D an \* , G uorong W u \*

## 一句话解释

把格式转换、标准化预处理和影像质量检查组织成可重复的队列流程。启发是把大队列的人工操作变成技能流水线；处理速度不等于质控不会漏掉异常。

## 前提假设（人话）

输入格式、预处理工具及 QC 判定规则需要明确；自动质控需要人工升级路径处理疑难案例。

## 论文要解决的问题

大批量数据标准化、预处理和 QC

## 方法（术语与通俗说明）

以 DICOM→BIDS、预处理和多层 QC 三类技能动态路由。

## 论文验证

原文报告 17 队列部署，并提供 3D QC 界面和人工升级路径。

## 局限与验证边界

大规模处理覆盖体现部署可行性，仍需对稀有异常及 QC 漏检做独立评估。

## 待验证的技术问题

验证失败分层、质控召回率及处理边界的可追踪性。

## 待验证的场景问题

在儿科或非典型解剖场景中，QC 漏检如何估计？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2608.07541v2




## 直接相连的论文

- ↔ [NeuroAgent](133-neuroagent.md) · 同题并行 · 端到端交互与队列级预处理。NeuroAgent 涵盖下游，NeuroPilot 强调数据标准化、预处理和 QC。
- ↔ [CyberNeuro](131-cyberneuro.md) · 同团队作者重叠 · 共享作者团队 · QC 流水线与隐私工作台。NeuroPilot 与 CyberNeuro 作者表共同列出 Ran Ren、Junhong Tong、Yiyao Chen、Yucheng Li、Kunhao Zhou、Shaoqi Wang、Marissa DiPiero、Tingting Dan、Guorong Wu。两篇侧重点不同：NeuroPilot 强调队列处理和 QC，CyberNeuro 强调本地隐私工作台。
- ↔ [Scaling Laws of Skills](214-scaling-laws-of-skills.md) · 评估迁移 · 随预处理技能库扩展测错选。借用路由曲线和恢复率检查 NeuroPilot 类系统的大规模技能扩展，本图提出。
- ↔ [Brain Harmony](121-brain-harmony.md) · 评估迁移 · 把影像质控纳入多模态融合分析。跨论文研究建议：结合 NeuroPilot 的影像 QC 流程，按 T1/fMRI 质量分层检查融合收益。此边是应用方向，不是原文声称的集成。
