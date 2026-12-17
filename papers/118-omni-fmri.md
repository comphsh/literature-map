# Omni-fMRI

ICML 2026 · 空间表示与临床数据 · 附件条目 118

## 作者

Mo Wang \* 1 2 Wenhao Ye \* 1 3 Junfeng Xia 1 Junxiang Zhang 1 Xuanye Pan 1 Minghao Xu 2 Haotian Deng 1 Hongkai Wen 2 Quanying Liu 1

## 一句话解释

模型按局部变化程度分配不同大小的体素块，复杂区域看得更细，平滑区域用较大块省计算。启发是输入分辨率可以按内容调整；配准伪影也可能被误当成复杂信号。

## 前提假设（人话）

需要把影像对齐到约 2 mm 标准空间和固定尺寸，并将不同 TR 插值到 0.72 秒；动态切块还受显存预算限制。

## 论文要解决的问题

怎样保留 ROI 平均化丢掉的体素信息，同时控制 4D 输入成本？

## 方法（术语与通俗说明）

按空间信息动态细化体素 patch，使重要位置使用更密的 token，控制其余区域的序列长度。

## 论文验证

在 9 个数据集、49,497 个 session 上预训练，并在 11 个数据集上覆盖静息和任务基准。

## 局限与验证边界

token 成本随分割阈值改变；论文消融中一档细分设置遇到显存不足。配准和固定 TR 仍为管线前提。

## 待验证的技术问题

在等 token 预算下量化对小区域或弱信号的空间信息保留，以及不同阈值的迁移稳定性。

## 待验证的场景问题

留站点时，动态细分会优先读到神经信号，还是扫描协议、配准和运动产生的局部差异？

## 原文位置

PDF pp. 2–5 动态分块与数据；pp. 7–8 阈值消融

## 在线来源

https://arxiv.org/abs/2601.23090




## 直接相连的论文

- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · ROI 时序与体素。Omni-fMRI 主实验把 Brain-JEPA 当作代表性 ROI 基线。
- ← [NeuroSTORM](120-neurostorm.md) · 论文基线 · 体素骨干与动态分块。Omni-fMRI 主实验报告 NeuroSTORM，对照体素路线。
- ↔ [SLIM-Brain](119-slim-brain.md) · 同团队作者重叠 · 共享作者团队 · 空间分块与时间选窗。Omni-fMRI 与 SLIM-Brain 作者表共同列出 Mo Wang、Junfeng Xia、Wenhao Ye、Quanying Liu、Hongkai Wen。两文分别用空间自适应分块和时间窗口筛选控制体素建模开销。
- → [FlatClip](106-flatclip.md) · 论文基线 · 体素预训练与冻结视觉。FlatClip 的比较包含 Omni-fMRI，评估跨空间表示。
- → [BrainWorld](309-brainworld.md) · 论文基线 · 功能表征用于生成对照。BrainWorld 表 1–2 将 Omni-fMRI 列为功能输入对照。
- → [FM-as-Tools](136-fm-as-tools.md) · 沿用或扩展 · Omni-fMRI 封装为体素工具。FM-as-Tools 明确封装 Omni-fMRI，比较 ROI 和体素调用。
- ↔ [Brain-DiT](117-brain-dit.md) · 同团队作者重叠 · 共享核心作者团队。Brain-DiT 与 Omni-fMRI 作者表共同列出 Junfeng Xia、Wenhao Ye、Mo Wang、Quanying Liu。此边表示作者重叠，不表示两种方法相同。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · Omni-fMRI · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
