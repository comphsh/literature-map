# Omni-fMRI

ICML 2026 · 空间表示与临床数据 · 附件条目 118, 306

## 解决的问题

怎样保留 ROI 平均化丢掉的体素信息，同时控制 4D 输入成本？

## 输入与假设

可直接处理体素表示；需要空间标准化到 2 mm 和固定体积尺寸，不同 TR 用三次 B 样条统一到 0.72 s。

## 核心方法

按空间信息动态细化体素 patch，使重要位置使用更密的 token，控制其余区域的序列长度。

## 论文验证

在 9 个数据集、49,497 个 session 上预训练，并在 11 个数据集上覆盖静息和任务基准。

## 局限与验证边界

token 成本随分割阈值改变；论文消融中一档细分设置遇到显存不足。配准和固定 TR 仍为管线前提。

## 待验证的技术问题

在等 token 预算下量化对小区域或弱信号的空间信息保留，以及不同阈值的迁移稳定性。

## 待验证的场景问题

留站点时，动态细分会优先读到神经信号，还是扫描协议、配准和运动产生的局部差异？

## 直接相连的论文

- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · ROI 时序与体素。Omni-fMRI 主实验把 Brain-JEPA 当作代表性 ROI 基线。
- ← [NeuroSTORM](120-neurostorm.md) · 论文基线 · 体素骨干与动态分块。Omni-fMRI 主实验报告 NeuroSTORM，对照体素路线。
- [SLIM-Brain](119-slim-brain.md) · 同题并行 · 空间分块与时间选窗。空间自适应细分与低代价选窗分别控制体素建模开销。
- → [FlatClip](106-flatclip.md) · 论文基线 · 体素预训练与冻结视觉。FlatClip 的比较包含 Omni-fMRI，评估跨空间表示。
- → [BrainWorld](309-brainworld.md) · 论文基线 · 功能表征用于生成对照。BrainWorld 表 1–2 将 Omni-fMRI 列为功能输入对照。
- → [FM-as-Tools](136-fm-as-tools.md) · 沿用或扩展 · Omni-fMRI 封装为体素工具。FM-as-Tools 明确封装 Omni-fMRI，比较 ROI 和体素调用。

## 原文

PDF pp. 2–5 动态分块与数据；pp. 7–8 阈值消融

- [本地 PDF](../../../../paper_list/2026_ICML_Omni-fMRI%20A%20Universal%20Atlas-Free%20fMRI%20Foundation%20Model.pdf)
- [在线来源](https://arxiv.org/abs/2601.23090)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
