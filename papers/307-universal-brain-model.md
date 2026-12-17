# Universal Brain Model

Meta FAIR · 2026 · EEG 与多设备表征 · 附件条目 307

## 解决的问题

能否用共享模型和基准覆盖五种脑信号记录设备？

## 输入与假设

EEG、MEG、iEEG、fMRI、fNIRS 分模态适配；预训练 EEG/MEG 为 200 Hz，fMRI 为 1 Hz；有外部刺激时可加刺激预测。

## 核心方法

设备专用 token 化，共享 Transformer 编码器，掩码预测脑信号并在适用数据上预测刺激特征。

## 论文验证

NeuralBench 包含 74 项任务；报告随模型规模与预训练算力增加的性能趋势，以多种专用模型作对照。

## 局限与验证边界

作者指出受试者级临床诊断覆盖仍少、部分测试集小；解剖 MRI 和临床量表被列为扩展方向。

## 待验证的技术问题

用等算力、等采样协议对照拆出共用骨干、联合数据量和刺激监督对 fMRI 的作用。

## 待验证的场景问题

在小样本临床队列、缺配对 EEG 及低质量 fMRI 中，五模态联合训练能带来多少可复现收益？

## 直接相连的论文

- ← [Brain-OF](105-brain-of.md) · 论文基线 · 三模态与五设备。UBM 的 NeuralBench 与模型引用包含 Brain-OF，见本地 PDF pp. 5–9、§A。
- ← [NeuroRVQ](104-neurorvq.md) · 原文引用 · RVQ tokenizer 与多设备模型。UBM 引用 NeuroRVQ，并在设备基准中报告其模型对照。

## 原文

PDF pp. 3–4 架构和预处理；p. 12 局限；§A.1.8 fMRI 对照

- [本地 PDF](../../../../paper_list/2026_Meta_Universal%20Brain%20Model%20%20A%20unified%20architecture%20to%20scale%20with%20human%20brain%20activity.pdf)
- [在线来源](https://github.com/facebookresearch/universal-brain)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
