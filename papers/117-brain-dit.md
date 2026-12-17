# Brain-DiT

MICCAI 2026 · fMRI 时序与生成 · 附件条目 117

## 解决的问题

如何利用静息、任务、自然刺激、疾病和睡眠状态做统一预训练？

## 输入与假设

将 BOLD 插值到 0.72 s 后提取 ROI；可选年龄、性别与诊断等元数据，并定义缺失状态的处理策略。

## 核心方法

DiT 扩散去噪学习多尺度表征；元数据与去噪时间步条件通过 AdaLN-Zero 注入。

## 论文验证

论文比较元数据条件与不同预训练状态组合；NKI、ADHD-200 和 PPMI 留作 OOD 评估。

## 局限与验证边界

条件化消融与队列外评估提供任务层证据。元数据条件是否减少特定站点、头动或标签捷径，需要相应的控制实验。

## 待验证的技术问题

采用仅无关元数据、置乱元数据和诊断字段屏蔽做对照，核查收益来源。

## 待验证的场景问题

站点、诊断和采集协议强相关时，仍能在未知站点及未知 TR 上稳健预测吗？

## 直接相连的论文

- [BrainMoE · fMRI](112-brainmoe-fmri.md) · 同题并行 · 多状态专家与扩散。两篇均扩大 fMRI 状态覆盖。BrainMoE 混合认知专家，Brain-DiT 从不同状态条件化学习。
- [BrainWorld](309-brainworld.md) · 同题并行 · 扩散表征与滚动生成。同用扩散方法，前者去噪预训练表征，后者预测未来 4D 窗口。
- ← [SLIM-Brain](119-slim-brain.md) · 论文基线 · 选窗 JEPA 与扩散。Brain-DiT 基线包含 SlimBrain-MAE 及 SlimBrain-JEPA。

## 原文

PDF pp. 4–5 方法；pp. 7–9 预训练、OOD 评估与消融

- [本地 PDF](../../../../paper_list/2026_MICCAI_Brain-dit%20A%20universal%20multi-state%20fmri%20foundation%20model%20with%20metadata-conditioned%20pretraining.pdf)
- [在线来源](https://arxiv.org/abs/2604.12683v2)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
