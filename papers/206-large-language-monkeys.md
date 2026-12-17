# Large Language Monkeys

2024 arxiv · 推理与 Agent 扩展 · 附件条目 206

## 作者

Bradley Brown $^{* \dagger \ddagger}$ , Jordan Juravsky $^{* \dagger}$ , Ryan Ehrlich $^{* \dagger}$ , Ronald Clark $^{\ddagger}$ , Quoc V. Le $^{\S}$ , Christopher Re $^{\dagger}$ , and Azalia Mirhoseini $^{\dagger \S}$

## 一句话解释

让模型多次尝试，在有明确答案的任务上从候选中挑选。启发是额外推理算力能提高找到正确答案的机会；开放式诊断没有可靠裁判时不能照搬。

## 前提假设（人话）

重复采样需要足够独立的候选答案；是否能选对取决于 verifier 或排序器可靠性。

## 论文要解决的问题

增加独立采样次数的覆盖收益

## 方法（术语与通俗说明）

采样多个候选并比较可验证 oracle、投票与排序选择。

## 论文验证

代码等可验证任务覆盖随采样增长，非 oracle 的选择可能饱和。

## 局限与验证边界

覆盖率衡量有一个正确样本；没有可靠 verifier 时，实际正确率可以较快饱和。

## 待验证的技术问题

将候选覆盖率和选择正确率单独评估。

## 待验证的场景问题

无独立金标的科研分析怎样确认多采样收益？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2407.21787v3




## 直接相连的论文

- ↔ [Optimal Test-Time Compute](210-optimal-test-time-compute.md) · 同题并行 · 多采样覆盖与难度自适应。独立生成多个候选和用 verifier 分配预算分别需要不同的选择条件。
- ↔ [Brain Researcher](109-brain-researcher.md) · 评估迁移 · 多尝试要计入验证质量。开列分析方案不等于证据成立，可量化候选覆盖和独立验证正确率，本图提出。
