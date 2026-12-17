# BLEG

2026 CVPR-Findings · 脑连接组与临床解释 · 附件条目 130

## 解决的问题

用 LLM 知识增强脑图 GNN

## 核心方法

生成增强文字，经语言表示辅助脑图学习，下游使用图网络。

## 论文验证

报告包括性别和抑郁等分类设置及增强消融。

## 局限与验证边界

预测收益无法单独判断模型在用拓扑还是名称语义；需要反事实输入对照。

## 待验证的技术问题

对照无解剖词、假文本与拓扑破坏。

## 待验证的场景问题

站点、队列和图谱一起改变时增强是否稳定？

## 直接相连的论文

- [ConceptNeuro](111-conceptneuro.md) · 同题并行 · 子图概念与语言增强。ConceptNeuro 用概念子图作为瓶颈，BLEG 用语言增强图表征，二者对解释的承诺不同。
- → [Surface Cues Over Structure](140-surface-cues-over-structure.md) · 原文引用 · 脑图增强与线索消融。Surface Cues §II 讨论 BLEG，自己的六模型实验隔离通用 LLM 输入线索。
- → [BrainAgent · NeuroGraphs](137-brainagent-neurographs.md) · 原文引用 · 语言增强与检索推理。NeuroGraphs 附录相关工作讨论 BLEG 的语言增强，见 PDF p. 14，随后说明其检索推理方案。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_CVPR-Findings_BLEG%20LLM%20Functions%20as%20Powerful%20fMRI%20Graph-Enhancer%20for%20Brain%20Network%20Analysis.pdf)
- [在线来源](https://arxiv.org/abs/2604.07361v2)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
