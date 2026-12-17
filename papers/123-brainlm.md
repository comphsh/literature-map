# BrainLM

ICLR 2024 · fMRI 时序与生成 · 附件条目 123

## 解决的问题

如何用大规模无标签 fMRI 学到可复用的脑活动表征？

## 输入与假设

AAL-424 分区时间序列，采样约 1 Hz；用脑区空间坐标表达位置。UKB 用于训练，HCP 作外部评估。

## 核心方法

时空掩码自编码，以重建被遮住的 BOLD 时间序列片段作为学习目标。

## 论文验证

微调支持年龄、焦虑、PTSD 等表型预测与信号预测；HCP 提供外部队列证据。

## 局限与验证边界

输入由固定分区与处理流程定义。Brain-JEPA 指出波形重建可能受噪声影响，并在其线性探测设置中比较。

## 待验证的技术问题

同数据、同架构与同掩码下比较信号重建和潜空间预测，分开测线性探测、全量微调和噪声敏感性。

## 待验证的场景问题

用留站点评估检验弱标签、年龄段或采样协议改变后的迁移。

## 直接相连的论文

- → [Brain-JEPA](122-brain-jepa.md) · 沿用或扩展 · 波形目标改为潜预测。Brain-JEPA §§1–3 点名 BrainLM，改为潜空间预测及功能位置编码。
- → [FM-as-Tools](136-fm-as-tools.md) · 沿用或扩展 · BrainLM 封装为分析工具。FM-as-Tools 明确将 BrainLM 作为 ROI 工具实例。

## 原文

PDF pp. 3–4 §§3.1–3.2；验证见 §§4–5

- [本地 PDF](../../../../paper_list/2024_ICLR_BrainLM%20A%20foundation%20model%20for%20brain%20activity%20recordings.pdf)
- [在线来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/029ce70401321de3808b3ac39e1ab167-Abstract-Conference.html)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
