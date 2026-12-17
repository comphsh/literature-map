# Brain-OF

NeurIPS 2026 · EEG 与多设备表征 · 附件条目 105

## 作者

Hanning Guo 1,2 Hanwen Bi 3,4 Farah Abdellatif 1,2 Andrei Galbenus 1,2 Jon. N. Shah 1,5,6,7 Abigail Morrison 8,2 Jürgen Dammers 1,9∗

## 一句话解释

用共享 token 压缩不同模态，再由共享与专属网络学习时频特征。启发是可在一个框架中处理多种设备；模态数据量和质量不平衡时可能互相拖累。

## 前提假设（人话）

fMRI 使用 ROI 序列，EEG/MEG 统一到论文采样率；多模态融合证据来自可配对的特定数据集。

## 论文要解决的问题

如何统一 fMRI、EEG 与 MEG 的表征，同时保留不同模态的时频信息？

## 方法（术语与通俗说明）

ARNESS 以交叉注意力压缩到固定数量的共享潜 token；DINT 与稀疏 MoE 建模，时频双域掩码重建。

## 论文验证

可用单模态输入；配对融合实验在 CamCAN（fMRI+MEG）和 LEMON（fMRI+EEG）上做年龄相关任务。

## 局限与验证边界

附录 R 指出 fMRI 样本少于 EEG/MEG、串行融合机制简单。ARNESS 的异构表示能力与 TAPE 的逐扫描等时长 patch 语义不同。

## 待验证的技术问题

比较模态顺序、质量门控和噪声注入时的负迁移，并分别测试有模态与缺模态的任务收益。

## 待验证的场景问题

在儿童或精神疾病外部队列，低质量/缺失配对 EEG 时，联合预训练和推理时融合各自贡献多少？

## 原文位置

PDF p. 4 §3；p. 9 §4.5、表 4；p. 19 A.1；p. 34 附录 R

## 在线来源

https://arxiv.org/abs/2602.23410v4




## 直接相连的论文

- ↔ [Laya](304-laya.md) · 同题并行 · 潜预测 EEG 与多模态时频重建。对照目标粒度及单/多模态数据条件，不能据此互推临床收益。
- ↔ [BrainMoE · EEG](114-brainmoe-eeg.md) · 同题并行 · 通道层和多模态专家。专家粒度不同：EEG 通道专用，与跨传感模态共享及路由专家。
- ← [Brain Harmony](121-brain-harmony.md) · 论文基线 · T1–fMRI 与功能信号联合。Brain-OF §4.2 以 BrainHarmonix-F 作 fMRI 基线，再测功能模态融合。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · 三模态与五设备。UBM 的 NeuralBench 与模型引用包含 Brain-OF，见本地 PDF pp. 5–9、§A。
