# NeuroPilot
作者：Yi y ao Chen # , Yuchen g Li # , Junhon g Ton g , Shao q i Wan g , Kunhao Zhou, Zi q uan Wei, M on i ca M urea, R an R en, M ar i ssa DiPi ero, Ti ng ti ng D an \* , G uorong W u \*

2026 arxiv · 神经影像与科研 Agent · 附件条目 134

## 解决的问题

大批量数据标准化、预处理和 QC

## 核心方法

以 DICOM→BIDS、预处理和多层 QC 三类技能动态路由。

## 论文验证

原文报告 17 队列部署，并提供 3D QC 界面和人工升级路径。

## 局限与验证边界

大规模处理覆盖体现部署可行性，仍需对稀有异常及 QC 漏检做独立评估。

## 待验证的技术问题

验证失败分层、质控召回率及处理边界的可追踪性。

## 待验证的场景问题

在儿科或非典型解剖场景中，QC 漏检如何估计？


## 直接相连的论文

- ↔ [NeuroAgent](papers/133-neuroagent.md) · 同题并行 · 端到端交互与队列级预处理。NeuroAgent 涵盖下游，NeuroPilot 强调数据标准化、预处理和 QC。
- ↔ [CyberNeuro](papers/131-cyberneuro.md) · 同题并行 · 大规模 QC 与隐私工作台。后者增加本地模型、执行边界与数据治理问题。
- ↔ [Scaling Laws of Skills](papers/214-scaling-laws-of-skills.md) · 评估迁移 · 随预处理技能库扩展测错选。借用路由曲线和恢复率检查 NeuroPilot 类系统的大规模技能扩展，本图提出。
