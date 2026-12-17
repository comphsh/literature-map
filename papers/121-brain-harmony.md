# Brain Harmony

NeurIPS 2025 · fMRI 时序与生成 · 附件条目 121

## 作者

Zijian Dong ∗1 Ruilin Li ∗1,2 Joanna Su Xian Chong 1 Niousha Dehestani 1 Yinghui Teng 1 Yi Lin 1 Zhizhou Li 1 Yichi Zhang 1 Yapei Xie 1 Leon Qi Rong Ooi 1 B.T. Thomas Yeo Juan Helen Zhou †1

## 一句话解释

TAPE 按 TR 调整每个时间块包含的采样点，让不同采样间隔的数据能进入同一模型，再用共享 token 融合 T1 和 fMRI。关键启发是按真实时间长度对齐输入；融合是否有益还取决于每种影像的质量。

## 前提假设（人话）

每次扫描的 TR 必须已知，且需要配对的 T1 结构像和 fMRI；T1 质量会影响融合结果。

## 论文要解决的问题

如何兼容同队列或跨队列的不同 fMRI TR，并让 T1 形态与功能动态互补？

## 方法（术语与通俗说明）

TAPE 按 TR 调整 patch 样本数，通过 PI-resize 调整嵌入权重；共享 brain hub token 融合两模态。功能分支沿用 Brain-JEPA 的时空掩码。

## 论文验证

在 ABIDE-I/II、ADHD-200 的异质 TR 设置运行；HCP-A 补做合成降采样。ADHD-200 相比功能分支，融合准确率 70.09% 对 67.69%，F1 66.72% 对 68.75%。

## 局限与验证边界

附录 C.11 将 T1 头动伪影列为可能解释。表 1 的 Brain-JEPA/BrainLM 留空；结果基于随机划分，跨站点或未见 TR 的提升须单独验证。

## 待验证的技术问题

怎样按逐模态质量调整融合，并测近似等时长分块对短序列和频谱的影响？

## 待验证的场景问题

在 T1 缺失、低质量或站点/设备全部留出时，融合能否稳定超过 fMRI 单分支？

## 原文位置

PDF pp. 3–8 §§2–4.3、表 1–2；p. 25 附录 C.1；p. 28 附录 C.11

## 在线来源

https://proceedings.neurips.cc/paper_files/paper/2025/file/b0832cc57899cfd2d3fedeb3f330ba80-Paper-Conference.pdf




## 直接相连的论文

- ← [Brain-JEPA](122-brain-jepa.md) · 沿用或扩展 · TAPE 适配异质 TR。Brain Harmony §§2、3.1.2、4.2 明确回应并延续时空掩码。 两文作者表还共同列出 Zijian Dong、Ruilin Li、Joanna Su Xian Chong、Juan Helen Zhou。
- → [BrainWorld](309-brainworld.md) · 论文基线 · 融合表征与未来生成。BrainWorld §2.3 与表 1–2：引用并对照 Brain Harmony，将 sMRI 用作生成条件。
- ← [BrainMass](125-brainmass.md) · 论文基线 · 静态 FC 与异质 TR 动态。Brain Harmony 表 1 比较 BrainMass，后者以静态连接而非原始时序建模。
- → [Brain-OF](105-brain-of.md) · 论文基线 · T1–fMRI 与功能信号联合。Brain-OF §4.2 以 BrainHarmonix-F 作 fMRI 基线，再测功能模态融合。
- ↔ [PVI / Dataset Difficulty](202-pvi-dataset-difficulty.md) · 评估迁移 · 用样本难度检查异质 TR 与 T1 质量影响。跨论文研究建议：可用 PVI 比较头动、低质量 T1、站点和 TR 差异是否改变模型可预测性。此边是本图提出的评估方向，不是两篇论文之间的引用或实验。
- ↔ [NeuroPilot](134-neuropilot.md) · 评估迁移 · 把影像质控纳入多模态融合分析。跨论文研究建议：结合 NeuroPilot 的影像 QC 流程，按 T1/fMRI 质量分层检查融合收益。此边是应用方向，不是原文声称的集成。
