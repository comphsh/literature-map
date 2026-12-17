# Brain Harmony

NeurIPS 2025 · fMRI 时序与生成 · 附件条目 121

## 解决的问题

如何兼容同队列或跨队列的不同 fMRI TR，并让 T1 形态与功能动态互补？

## 输入与假设

逐扫描 TR 已知；功能分支使用 Schaefer-400 ROI。论文的融合预训练和三项神经发育评估采用配对 T1–fMRI 数据。

## 核心方法

TAPE 按 TR 调整 patch 样本数，通过 PI-resize 调整嵌入权重；共享 brain hub token 融合两模态。功能分支沿用 Brain-JEPA 的时空掩码。

## 论文验证

在 ABIDE-I/II、ADHD-200 的异质 TR 设置运行；HCP-A 补做合成降采样。ADHD-200 相比功能分支，融合准确率 70.09% 对 67.69%，F1 66.72% 对 68.75%。

## 局限与验证边界

附录 C.11 将 T1 头动伪影列为可能解释。表 1 的 Brain-JEPA/BrainLM 留空；结果基于随机划分，跨站点或未见 TR 的提升须单独验证。

## 待验证的技术问题

怎样按逐模态质量调整融合，并测近似等时长分块对短序列和频谱的影响？

## 待验证的场景问题

在 T1 缺失、低质量或站点/设备全部留出时，融合能否稳定超过 fMRI 单分支？

## 直接相连的论文

- ← [Brain-JEPA](122-brain-jepa.md) · 沿用或扩展 · TAPE 适配异质 TR。Brain Harmony §§2、3.1.2、4.2 明确回应并延续时空掩码。
- → [BrainWorld](309-brainworld.md) · 论文基线 · 融合表征与未来生成。BrainWorld §2.3 与表 1–2：引用并对照 Brain Harmony，将 sMRI 用作生成条件。
- ← [BrainMass](125-brainmass.md) · 论文基线 · 静态 FC 与异质 TR 动态。Brain Harmony 表 1 比较 BrainMass，后者以静态连接而非原始时序建模。
- → [Brain-OF](105-brain-of.md) · 论文基线 · T1–fMRI 与功能信号联合。Brain-OF §4.2 以 BrainHarmonix-F 作 fMRI 基线，再测功能模态融合。

## 原文

PDF pp. 3–8 §§2–4.3、表 1–2；p. 25 附录 C.1；p. 28 附录 C.11

- [本地 PDF](../../../../paper_list/2025_NIPS_Brain%20harmony%20a%20multimodal%20foundation%20model%20unifying%20morphology%20and%20function%20into%201D%20tokens.pdf)
- [在线来源](https://proceedings.neurips.cc/paper_files/paper/2025/file/b0832cc57899cfd2d3fedeb3f330ba80-Paper-Conference.pdf)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
