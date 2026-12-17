# fMRI-LM

2026 CVPR · 脑信号与语言 · 附件条目 129

## 作者

Yuxiang Wei 1,† Yanteng Zhang 1 Xi Xiao 2 Chengxuan Qian 3 Tianyang Wang 2 Vince D. Calhoun 1,†

## 一句话解释

先建立脑信号词表，再与语言模型联合训练和指令微调。启发是可以用语言接口统一多种脑任务；需区分模型读到脑信号和记住自动生成文本模板的贡献。

## 前提假设（人话）

需要把连续 fMRI 编成离散 token，并用与影像特征相关的训练文本；评估依赖任务和模板设计。

## 论文要解决的问题

离散 fMRI token 与语言联合建模

## 方法（术语与通俗说明）

神经 token 化、LLM 联合预训练和多任务指令微调；使用影像特征构造文字。

## 论文验证

评估多种神经和临床下游，并对照 BrainLM、Brain-JEPA、BrainMass 等。

## 局限与验证边界

大量文本由影像特征构造，模板信号与自由描述的临床能力需要分开评估。

## 待验证的技术问题

区分信号驱动的语义与文本生成模板带来的高分。

## 待验证的场景问题

真人自由描述、未见站点或疾病中的语义能否可靠？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

本地记录未提供在线链接




## 直接相连的论文

- ← [BrainMass](125-brainmass.md) · 论文基线 · 静态连接与时序 token。fMRI-LM 实验表列 BrainMass；两者输入空间与任务接口有别。
- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · 神经预测与语言联合目标。fMRI-LM 引言、方法与实验列 Brain-JEPA 为此前神经信号表征方案。
- ← [NeuroLM](302-neurolm.md) · 原文引用 · EEG token 与 fMRI token。fMRI-LM 参考文献引用 NeuroLM。两文都用神经 token 和语言模型，模态与语料不同。
- ↔ [BrainChat](124-brainchat.md) · 同题并行 · 刺激描述与通用指令。BrainChat 描述已见刺激；fMRI-LM 将神经时序、结构化描述和下游指令联合建模。
- ↔ [FCN-LLM](128-fcn-llm.md) · 同题并行 · 时序语言化与连接组语言化。两论文分别把 fMRI 时序 token 和静态连接图接到 LLM。
- ↔ [NeuroVLM · 研究图谱](126-neurovlm.md) · 同题并行 · 文献统计图与个体时序。把群体研究图文与个体扫描时序的对齐范围区分开。
