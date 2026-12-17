# BrainGFM

ICLR 2026 · 脑连接组与临床解释 · 附件条目 115

## 解决的问题

怎样在多图谱、多疾病数据之间复用脑图预训练与下游适配？

## 输入与假设

从各图谱的 ROI 时序计算并二值化 Pearson 相关以建图；图谱和任务作为提示信息来源。

## 核心方法

图对比学习加掩码图自编码，结合图提示、语言提示和元学习进行迁移。

## 论文验证

论文构建覆盖 27 个数据集的预训练资源，报告跨图谱设置以及多种疾病任务。

## 局限与验证边界

静态相关建图压缩了帧级时间结构；对特定未见图谱与独立队列，需查看专门外部证据。

## 待验证的技术问题

区分性能来自图谱标签、连接模式还是对同一受试者的多视图；检验连续边权与动态连接的增益。

## 待验证的场景问题

同步改变图谱、站点与人群时，保持受试者独立的测试能否复现增益？

## 直接相连的论文

- ← [BrainMass](125-brainmass.md) · 论文基线 · 连接组预训练与脑图提示。BrainGFM 将 BrainMass 作为连接组基线，并比较图构建与输入表征。
- → [MV-BrainFM](103-mv-brainfm.md) · 论文基线 · 提示适配与多视图一致性。MV-BrainFM 把 BrainGFM 纳入跨图谱相关工作和对比。
- → [AREION](305-areion.md) · 论文基线 · 多图谱训练与未见图谱。AREION §4.2.2 在外部 PNC、预训未见的两种图谱上对比 BrainGFM。
- → [FCN-LLM](128-fcn-llm.md) · 原文引用 · 脑图提示与语言交互。FCN-LLM §2 讨论 BrainGFM，再定义多尺度 FC 与语言对齐。

## 原文

PDF pp. 4–8 图构建、提示与实验；p. 10 §B

- [本地 PDF](../../../../paper_list/2026_ICLR_A%20Brain%20Graph%20Foundation%20Model%20Pre-Training%20and%20Prompt-Tuning%20across%20Broad%20Atlases%20and%20Disorders.pdf)
- [在线来源](https://arxiv.org/abs/2506.02044v3)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
