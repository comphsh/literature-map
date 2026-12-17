# LeJEPA

预印本 · 2025 · 可用信息与训练扩展 · 附件条目 301

## 作者

Randall Balestriero 1,2 ,\* Yann LeCun 3,2 ,\*

## 一句话解释

用随机投影检查并约束特征分布，减少对慢速教师网络等防坍塌技巧的依赖。启发是可以用明确的分布约束训练 JEPA；迁移到 fMRI 后是否解决跨 TR 和临床问题仍需实验。

## 前提假设（人话）

SIGReg 把特征分布推向各向同性高斯；理论和实验结论依赖论文中的目标、视图和模型设置。

## 论文要解决的问题

如何对 JEPA 的表征分布加明确约束，简化避免坍塌的训练设计？

## 方法（术语与通俗说明）

将 JEPA 的预测目标与 SIGReg 结合，通过随机投影约束嵌入分布，原方法可采用单编码器训练。

## 论文验证

论文在 ImageNet 等视觉数据上检验线性探测和规模扩展。Laya 明确把该目标移植到 EEG。

## 局限与验证边界

原设定中尚缺异质 TR fMRI 和 EEG–fMRI 融合的实证支持；Laya 的 EEG 结果提供单独的跨域例子。

## 待验证的技术问题

量化 SIGReg 对位点、年龄和真实临床变异的影响，比较正则权重、视图与训练稳定性。

## 待验证的场景问题

儿童 fMRI 的跨 TR 和跨站点设置能否维持线性可分性及临床校准？

## 原文位置

PDF pp. 1–2 总览；§§3–5 理论与方法；§6 实验

## 在线来源

https://arxiv.org/abs/2511.08544v3




## 直接相连的论文

- → [Multi-Scale Masking + VICReg](303-multi-scale-masking-vicreg.md) · 原文引用 · 分布约束的理论动机。扩展稿摘要及理论部分明确引用 LeJEPA，实验方法用 VICReg。
- → [Laya](304-laya.md) · 沿用或扩展 · LeJEPA 和 SIGReg 迁到 EEG。Laya §3.1–3.2 明确采用 LeJEPA 目标并扩展 query specialization。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 沿用或扩展 · SIGReg 用于 fMRI 扩展实验。fMRI Scaling Study 方法明确使用 LeJEPA 的 SIGReg，目标改为 fMRI ROI 时序。
- ↔ [Brain-JEPA](122-brain-jepa.md) · 同题并行 · JEPA 表征防坍塌的不同设计。Brain-JEPA 使用在线编码器、预测器和 EMA 目标编码器；LeJEPA 用 SIGReg 约束表示分布，探索更简洁的防坍塌设计。Brain-JEPA 原文方法与 fMRI Scaling Study §2 有相应方法说明；这是方法问题相近的并行对照，不表示 LeJEPA 是 Brain-JEPA 的后续论文。
