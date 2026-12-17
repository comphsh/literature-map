# Scaling Agent Systems
作者：Yubin Kim and collaborators

2025 arxiv · 推理与 Agent 扩展 · 附件条目 209

## 解决的问题

什么任务适合多 Agent 扩展

## 核心方法

统一工具、Prompt 与算力，比较五种架构并拟合任务与协作因素。

## 论文验证

报告协作收益随可分解性等变化，并观察能力饱和。

## 局限与验证边界

拟合基于所选语言 Agent 基准与固定工具设置；需要验证未见神经科学任务。

## 待验证的技术问题

同底座预算比较神经影像工具链的路由和错误传播。

## 待验证的场景问题

跨队列批处理与开放科研任务会呈现不同扩展曲线吗？


## 直接相连的论文

- ↔ [Optimal Test-Time Compute](papers/210-optimal-test-time-compute.md) · 同题并行 · 推理预算和协作预算。单模型搜索预算分配与 Agent 架构配置都是计算分配问题。
- ↔ [Scaling Laws of Skills](papers/214-scaling-laws-of-skills.md) · 同题并行 · 协作者数及可调用技能数。分别考察协作拓扑和技能库大小、粒度、暴露策略。
- ↔ [NS-Copilot](papers/107-ns-copilot.md) · 评估迁移 · 同工具等算力比较 Agent 架构。把协调/独立的受控实验移植到神经模型编排，隔离外部工具差异。
