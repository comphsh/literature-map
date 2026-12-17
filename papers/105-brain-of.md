# Brain-OF

NeurIPS 2026 · EEG 与多设备表征 · 附件条目 105, 308

## 解决的问题

如何统一 fMRI、EEG 与 MEG 的表征，同时保留不同模态的时频信息？

## 输入与假设

先做各模态预处理：EEG/MEG 重采样至 200 Hz；fMRI 提取 Brainnetome-246 ROI。配对融合和单模态分别评估。

## 核心方法

ARNESS 以交叉注意力压缩到固定数量的共享潜 token；DINT 与稀疏 MoE 建模，时频双域掩码重建。

## 论文验证

可用单模态输入；配对融合实验在 CamCAN（fMRI+MEG）和 LEMON（fMRI+EEG）上做年龄相关任务。

## 局限与验证边界

附录 R 指出 fMRI 样本少于 EEG/MEG、串行融合机制简单。ARNESS 的异构表示能力与 TAPE 的逐扫描等时长 patch 语义不同。

## 待验证的技术问题

比较模态顺序、质量门控和噪声注入时的负迁移，并分别测试有模态与缺模态的任务收益。

## 待验证的场景问题

在儿童或精神疾病外部队列，低质量/缺失配对 EEG 时，联合预训练和推理时融合各自贡献多少？

## 直接相连的论文

- [Laya](304-laya.md) · 同题并行 · 潜预测 EEG 与多模态时频重建。对照目标粒度及单/多模态数据条件，不能据此互推临床收益。
- [BrainMoE · EEG](114-brainmoe-eeg.md) · 同题并行 · 通道层和多模态专家。专家粒度不同：EEG 通道专用，与跨传感模态共享及路由专家。
- ← [Brain Harmony](121-brain-harmony.md) · 论文基线 · T1–fMRI 与功能信号联合。Brain-OF §4.2 以 BrainHarmonix-F 作 fMRI 基线，再测功能模态融合。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · 三模态与五设备。UBM 的 NeuralBench 与模型引用包含 Brain-OF，见本地 PDF pp. 5–9、§A。

## 原文

PDF p. 4 §3；p. 9 §4.5、表 4；p. 19 A.1；p. 34 附录 R

- [本地 PDF](../../../../paper_list/2026_NIPS_Brain-OF%20An%20Omnifunctional%20Foundation%20Model%20for%20fMRI%2C%20EEG%20and%20MEG.pdf)
- [在线来源](https://arxiv.org/abs/2602.23410v4)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
