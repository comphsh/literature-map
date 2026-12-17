# Laya

预印本 · 2026 · EEG 与多设备表征 · 附件条目 304

## 作者

Saarang Panchavati

## 一句话解释

把 LeJEPA 的特征预测与 SIGReg 正则用于 EEG，减少直接还原原始波形的依赖。启发是潜特征学习可迁到另一种脑信号；较大模型未必稳定更好，临床及跨设备仍需评估。

## 前提假设（人话）

主要处理统一到 250 Hz 的 EEG，并以冻结编码器后的线性分类作为重要评估方式。

## 论文要解决的问题

把 LeJEPA 的潜预测目标用于 EEG，能否改善临床任务的冻结表征？

## 方法（术语与通俗说明）

将 LeJEPA 的潜预测与 SIGReg 用于掩码 EEG 学习，并增加 query specialization 损失。

## 论文验证

对照匹配的 MAE 变体，报告临床分类线性探测收益，并测试合成噪声和通道 dropout。

## 局限与验证边界

较大版本在临床任务上未稳定领先小版本；作者指出测试偏分类，BCI 表现及规模趋势仍有局限。

## 待验证的技术问题

联合控制训练数据、SIGReg 系数和通道缺失比例，比较弱事件信号的稳定性。

## 待验证的场景问题

EEG 抗噪表征能否帮助独立临床队列中的配对 fMRI，或在推理缺 EEG 时仍保留迁移收益？

## 原文位置

PDF pp. 3–5 §§3.1–3.2；pp. 7–9 鲁棒性与局限

## 在线来源

https://arxiv.org/abs/2603.16281v2




## 直接相连的论文

- ↔ [NeuroLM](302-neurolm.md) · 同题并行 · 语言 token 与冻结潜表征。NeuroLM 做语言接口；Laya 检验潜预测表征，不使用指令调优作为目标。
- ← [LeJEPA](301-lejepa.md) · 沿用或扩展 · LeJEPA 和 SIGReg 迁到 EEG。Laya §3.1–3.2 明确采用 LeJEPA 目标并扩展 query specialization。
- ↔ [Brain-OF](105-brain-of.md) · 同题并行 · 潜预测 EEG 与多模态时频重建。对照目标粒度及单/多模态数据条件，不能据此互推临床收益。
- ↔ [Universal Brain Model](307-universal-brain-model.md) · 同团队作者重叠 · 共享作者 Saarang Panchavati。Laya 与 Universal Brain Model 作者表共同列出 Saarang Panchavati。此边只表示共同作者，不表示 EEG 方法直接沿用 UBM。
