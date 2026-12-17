# Brain-DiT

MICCAI 2026 · fMRI 时序与生成 · 附件条目 117

## 作者

Junfeng Xia 1 , Wenhao Ye 1,2 , Xuanye Pan 1 , Xinke Shen 1 , Mo Wang 1\* , and Quanying Liu 1\*

## 一句话解释

给 fMRI 加噪后训练 DiT 去噪，并把人口学或诊断信息作为条件。它展示扩散模型可覆盖多种脑状态；使用元数据也要求检查模型是否学到了站点或标签关联。

## 前提假设（人话）

BOLD 被插值到 0.72 秒并转为 ROI 序列；年龄、性别、诊断等元数据需要可用且定义一致。不同站点若与标签绑定，可能造成捷径。

## 论文要解决的问题

如何利用静息、任务、自然刺激、疾病和睡眠状态做统一预训练？

## 方法（术语与通俗说明）

DiT 扩散去噪学习多尺度表征；元数据与去噪时间步条件通过 AdaLN-Zero 注入。

## 论文验证

论文比较元数据条件与不同预训练状态组合；NKI、ADHD-200 和 PPMI 留作 OOD 评估。

## 局限与验证边界

条件化消融与队列外评估提供任务层证据。元数据条件是否减少特定站点、头动或标签捷径，需要相应的控制实验。

## 待验证的技术问题

采用仅无关元数据、置乱元数据和诊断字段屏蔽做对照，核查收益来源。

## 待验证的场景问题

站点、诊断和采集协议强相关时，仍能在未知站点及未知 TR 上稳健预测吗？

## 原文位置

PDF pp. 4–5 方法；pp. 7–9 预训练、OOD 评估与消融

## 在线来源

https://arxiv.org/abs/2604.12683v2




## 直接相连的论文

- ↔ [BrainMoE · fMRI](112-brainmoe-fmri.md) · 同题并行 · 多状态专家与扩散。两篇均扩大 fMRI 状态覆盖。BrainMoE 混合认知专家，Brain-DiT 从不同状态条件化学习。
- → [BrainWorld](309-brainworld.md) · 论文基线 · Brain-DiT 下游表征基线 · 共享核心作者。BrainWorld 补充材料基线比较将 Brain-DiT 纳入下游表征评估；两文作者表共同列出 Junfeng Xia、Wenhao Ye、Xuanye Pan、Mo Wang、Quanying Liu。论文基线关系有正文依据，作者重叠说明合作连续性。
- ← [SLIM-Brain](119-slim-brain.md) · 论文基线 · 选窗 JEPA 与扩散。Brain-DiT 基线包含 SlimBrain-MAE 及 SlimBrain-JEPA。
- ← [BrainLM](123-brainlm.md) · 论文基线 · BrainLM 表 1、2 基线。Brain-DiT 本地原文表 1、表 2 和 Baselines and Evaluation：BrainLM 列为预训练表征基线。
- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · Brain-JEPA 表 1、2 基线。Brain-DiT 本地原文表 1、表 2 和 Baselines and Evaluation：Brain-JEPA 列为预训练表征基线。
- ← [BrainMass](125-brainmass.md) · 论文基线 · BrainMass 表 1、2 基线。Brain-DiT 本地原文表 1、表 2 和 Baselines and Evaluation：BrainMass 列为预训练表征基线。
- ↔ [Omni-fMRI](118-omni-fmri.md) · 同团队作者重叠 · 共享核心作者团队。Brain-DiT 与 Omni-fMRI 作者表共同列出 Junfeng Xia、Wenhao Ye、Mo Wang、Quanying Liu。此边表示作者重叠，不表示两种方法相同。
