# NeuroLM

2025 ICLR · EEG 与多设备表征 · 附件条目 302

## 解决的问题

将 EEG 和文本接入同一任务模型

## 核心方法

时频 VQ 对齐、跨通道自回归、指令微调。

## 论文验证

在多种 EEG 任务及选择题选项打乱设置中评估。

## 局限与验证边界

选项与提示设计、通道和下游数据分布都会影响能力估计。

## 待验证的技术问题

量化任务提示里的显式线索，并比较通道/波形遮挡。

## 待验证的场景问题

新设备和无共享任务标签时语言接口是否通用？

## 直接相连的论文

- → [fMRI-LM](129-fmri-lm.md) · 原文引用 · EEG token 与 fMRI token。fMRI-LM 参考文献引用 NeuroLM。两文都用神经 token 和语言模型，模态与语料不同。
- [NeuroRVQ](104-neurorvq.md) · 同题并行 · 文本对齐与信号保真。NeuroLM 的 VQ 面向语言交互，NeuroRVQ 的 RVQ 面向保真与掩码信号建模。
- [Laya](304-laya.md) · 同题并行 · 语言 token 与冻结潜表征。NeuroLM 做语言接口；Laya 检验潜预测表征，不使用指令调优作为目标。
- → [NS-Copilot](107-ns-copilot.md) · 原文引用 · EEG 模型与工具编排。NS-Copilot PDF p. 2 引用 NeuroLM 作预训练背景。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2025_ICLR_NeuroLM%20A%20universal%20multi-task%20foundation%20model%20for%20bridging%20the%20gap%20between%20language%20and%20EEG%20signals.pdf)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
