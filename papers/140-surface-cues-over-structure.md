# Surface Cues Over Structure
作者：Prapti Roy and Khaled Mohammed Saifuddin

2026 arxiv · 脑连接组与临床解释 · 附件条目 140

## 解决的问题

验证脑图 LLM 是否真用拓扑

## 核心方法

在 ADHD 图分类中独立改变 ROI 命名及结构线索，对照六种 LLM。

## 论文验证

实验提示所测模型较容易依赖表面线索，能使用真实连边的证据有限。

## 局限与验证边界

主实验限于所测通用 LLM、图转文本和 ADHD 数据；不能推到所有有图编码器的方法。

## 待验证的技术问题

把同样的消融移植到显式图编码器与图增强模型。

## 待验证的场景问题

能否跨疾病、跨图谱区分解剖先验和患者特异结构？


## 直接相连的论文

- ← [BLEG](papers/130-bleg.md) · 原文引用 · 脑图增强与线索消融。Surface Cues §II 讨论 BLEG，自己的六模型实验隔离通用 LLM 输入线索。
- ← [FCN-LLM](papers/128-fcn-llm.md) · 原文引用 · 连接组对齐与线索消融。Surface Cues §II 引用 FCN-LLM，提出识别模型是否使用连边的独立评估问题。
- ← [NeuroGraphs-Agent](papers/137-brainagent-neurographs.md) · 原文引用 · 图检索推理与结构识别。Surface Cues §II 引用 NeuroGraphs，把节点名和结构信息作为独立实验变量。
- ↔ [ConceptNeuro](papers/111-conceptneuro.md) · 评估迁移 · 置乱概念名及真实子图。将 Surface Cues 的控制实验迁到概念瓶颈是本图提议，验证语义与拓扑贡献。
