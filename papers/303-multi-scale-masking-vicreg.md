# Multi-Scale Masking + VICReg
作者：for Self-Supervised Learning on Resting-State fMRI Data

2025 Zenodo · fMRI 时序与生成 · 附件条目 303

## 解决的问题

扩展 Brain-JEPA 的时间范围及嵌入约束

## 核心方法

Brain-JEPA 上加多尺度时间掩码与 VICReg；LeJEPA 是理论动机。

## 论文验证

单一 UCLA CNP 队列做冻结性别探测，结果属于初步实验。

## 局限与验证边界

单一队列和性别探测属于初步证据，联合提升尚需更广任务和独立队列复核。

## 待验证的技术问题

分别控住掩码比例与协方差正则，报告重复划分不确定性。

## 待验证的场景问题

跨 TR、跨站点及有病例任务上能否复现？


## 直接相连的论文

- ← [Brain-JEPA](papers/122-brain-jepa.md) · 沿用或扩展 · 多尺度掩码与 VICReg。扩展稿 §3.1 明示 Brain-JEPA 基座，再加两项改动。
- ← [LeJEPA](papers/301-lejepa.md) · 原文引用 · 分布约束的理论动机。扩展稿摘要及理论部分明确引用 LeJEPA，实验方法用 VICReg。
