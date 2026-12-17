# Optimal Test-Time Compute

2025 ICLR · 推理与 Agent 扩展 · 附件条目 210

## 解决的问题

在推理时动态分配搜索预算

## 核心方法

比较 verifier 搜索和更新生成分布，并按任务难度分配测试计算。

## 论文验证

经验表明收益依赖难度、底座与额外预算。

## 局限与验证边界

推理收益依赖任务难度和选择器质量，缺少 verifier 的条件需重新估计。

## 待验证的技术问题

在同成本下比较独立重采样、验证器与增大模型。

## 待验证的场景问题

没有可靠 verifier 的临床/科研问题怎样衡量收益？

## 直接相连的论文

- [Large Language Monkeys](206-large-language-monkeys.md) · 同题并行 · 多采样覆盖与难度自适应。独立生成多个候选和用 verifier 分配预算分别需要不同的选择条件。
- [Scaling Agent Systems](209-scaling-agent-systems.md) · 同题并行 · 推理预算和协作预算。单模型搜索预算分配与 Agent 架构配置都是计算分配问题。
- [LLM Self-Rewriting](116-llm-self-rewriting.md) · 同题并行 · 每题推理与跨题保留编辑。推理搜索是单次计算；自重写设置用练习筛选编辑并保留权重变化。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2025_ICLR_Scaling%20LLM%20Test-Time%20Compute%20Optimally%20can%20be%20More%20Effective%20than%20Scaling%20Model%20Parameters.pdf)
- [在线来源](https://arxiv.org/abs/2408.03314v1)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
