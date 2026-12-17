# AREION

2026 · 预印本 · 本地为 ICLR 2027 审稿稿 · 脑连接组与临床解释 · 附件条目 305

## 解决的问题

如何利用不同脑区数和边维度的连接组，迁移到预训练中未见的图谱？

## 输入与假设

仍由图谱定义脑区；以全段 ROI 时序计算 Pearson 静态功能连接，并提供空间、功能和形态上下文。

## 核心方法

Brain Region Contextualizing 给不同图谱的脑区建立共享上下文；分层 Transformer 处理变长连接 profile。

## 论文验证

在外部 PNC 上使用预训练未见的 Glasser360 与 Brainnetome，与 BrainGFM 等比较。

## 局限与验证边界

静态 FC 输入聚合了原始时序，证据落在跨图谱连接组迁移；它与保留体素细节的 atlas-free 路线处理不同问题。

## 待验证的技术问题

测试站点、配准和低质量扫描如何影响脑区上下文及跨图谱一致性。

## 待验证的场景问题

未见图谱和未见临床站点同时出现时，疾病分类和脑区解释能否稳定迁移？

## 直接相连的论文

- ← [BrainGFM](115-braingfm.md) · 论文基线 · 多图谱训练与未见图谱。AREION §4.2.2 在外部 PNC、预训未见的两种图谱上对比 BrainGFM。
- ← [MV-BrainFM](103-mv-brainfm.md) · 原文引用 · 同人视图对齐与脑区上下文。AREION §2 讨论 MV-BrainFM，提出未见图谱适配及脑区上下文建模。

## 原文

本地 PDF pp. 5–6 §3；p. 9 §4.2.2、表 2（页码按 PDF 序号） · 本地为 ICLR 2027 审稿稿，在线链接指向 bioRxiv 预印本。

- [本地 PDF](../../../../paper_list/2026_bioRxiv_AREION%20A%20Foundation%20Model%20for%20Atlas-Agnostic%20Representation%20Learning%20of%20Brain%20Connectome.pdf)
- [在线来源](https://www.biorxiv.org/content/10.64898/2026.09.26.754551v1)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
