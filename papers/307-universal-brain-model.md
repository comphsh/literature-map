# Universal Brain Model

Meta FAIR · 2026 · EEG 与多设备表征 · 附件条目 307

## 作者

Hubert Banville 1,∗ , Stéphane d’Ascoli 1,∗ , Simon Dahan 1,∗ , Julien Gadonneix 1,2,3,∗ , Bruno Aristimunha 4,∗ , Yohann Benchetrit 1 , Pierre Guetschel 5 , Jérémy Rapin 1 , Marlène Careil 1 , Jarod Lévy 1,6 , Saarang Panchavati 1 , Antoine Ratouchniak 1 , Linnea Evanson 1 , Mingfang (Lucy) Zhang 7,2 , Elisa Cascardi 1 , Katelyn Begany 1 , Teon Brooks 1 , Josephine Raugel 1,7 , Sophia Houhamdi 1,6 , Corentin Bel 7,8 , Andrea Santos Revilla 2,3 , Cédric Rommel 9 , Bhargav Kowshik 4 , Juan Cobos Álvarez 10 , Cuong Trinh Manh 11 , Quoc Duc Nguyen 11 , Julie Bonnaire 2 , Pierre Bourdillon 2,3 , Christophe Pallier 8 , Thomas Moreau 6 , Arnaud Delorme 4 , Jean-Rémi King 1

## 一句话解释

为 EEG、MEG、iEEG、fMRI、fNIRS 建立设备适配层，共用主干学习脑信号，并在有刺激标签时预测外部刺激。启发是统一底座和任务基准可以横跨设备；临床诊断覆盖仍有限。

## 前提假设（人话）

不同设备先经各自输入层和采样协议转换；五种设备的统一模型仍依赖各模态数据覆盖。

## 论文要解决的问题

能否用共享模型和基准覆盖五种脑信号记录设备？

## 方法（术语与通俗说明）

设备专用 token 化，共享 Transformer 编码器，掩码预测脑信号并在适用数据上预测刺激特征。

## 论文验证

NeuralBench 包含 74 项任务；报告随模型规模与预训练算力增加的性能趋势，以多种专用模型作对照。

## 局限与验证边界

作者指出受试者级临床诊断覆盖仍少、部分测试集小；解剖 MRI 和临床量表被列为扩展方向。

## 待验证的技术问题

用等算力、等采样协议对照拆出共用骨干、联合数据量和刺激监督对 fMRI 的作用。

## 待验证的场景问题

在小样本临床队列、缺配对 EEG 及低质量 fMRI 中，五模态联合训练能带来多少可复现收益？

## 原文位置

PDF pp. 3–4 架构和预处理；p. 12 局限；§A.1.8 fMRI 对照

## 在线来源

https://github.com/facebookresearch/universal-brain




## 直接相连的论文

- ← [Brain-OF](105-brain-of.md) · 论文基线 · 三模态与五设备。UBM 的 NeuralBench 与模型引用包含 Brain-OF，见本地 PDF pp. 5–9、§A。
- ← [NeuroRVQ](104-neurorvq.md) · 原文引用 · RVQ tokenizer 与多设备模型。UBM 引用 NeuroRVQ，并在设备基准中报告其模型对照。
- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · Brain-JEPA · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ← [BrainLM](123-brainlm.md) · 论文基线 · BrainLM · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ← [BrainMass](125-brainmass.md) · 论文基线 · BrainMass · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ← [NeuroSTORM](120-neurostorm.md) · 论文基线 · NeuroSTORM · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ← [Omni-fMRI](118-omni-fmri.md) · 论文基线 · Omni-fMRI · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ← [CortexMAE / Brainmarks](101-cortexmae-brainmarks.md) · 论文基线 · CortexMAE · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ← [ReadyNeuro / CortexMAE](113-readyneuro-cortexmae.md) · 论文基线 · CortexMAE-ReadyNeuro · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- ↔ [Laya](304-laya.md) · 同团队作者重叠 · 共享作者 Saarang Panchavati。Laya 与 Universal Brain Model 作者表共同列出 Saarang Panchavati。此边只表示共同作者，不表示 EEG 方法直接沿用 UBM。
