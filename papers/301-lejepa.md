# LeJEPA

预印本 · 2025 · 可用信息与训练扩展 · 附件条目 301

## 解决的问题

如何对 JEPA 的表征分布加明确约束，简化避免坍塌的训练设计？

## 输入与假设

把各向同性高斯作为对象函数的目标分布；实验依赖所选视图和主干，理论含文中设定。

## 核心方法

将 JEPA 的预测目标与 SIGReg 结合，通过随机投影约束嵌入分布，原方法可采用单编码器训练。

## 论文验证

论文在 ImageNet 等视觉数据上检验线性探测和规模扩展。Laya 明确把该目标移植到 EEG。

## 局限与验证边界

原设定中尚缺异质 TR fMRI 和 EEG–fMRI 融合的实证支持；Laya 的 EEG 结果提供单独的跨域例子。

## 待验证的技术问题

量化 SIGReg 对位点、年龄和真实临床变异的影响，比较正则权重、视图与训练稳定性。

## 待验证的场景问题

儿童 fMRI 的跨 TR 和跨站点设置能否维持线性可分性及临床校准？

## 直接相连的论文

- → [Multi-Scale Masking + VICReg](303-multi-scale-masking-vicreg.md) · 原文引用 · 分布约束的理论动机。扩展稿摘要及理论部分明确引用 LeJEPA，实验方法用 VICReg。
- → [Laya](304-laya.md) · 沿用或扩展 · LeJEPA 和 SIGReg 迁到 EEG。Laya §3.1–3.2 明确采用 LeJEPA 目标并扩展 query specialization。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 沿用或扩展 · SIGReg 用于 fMRI 扩展实验。fMRI Scaling Study 方法明确使用 LeJEPA 的 SIGReg，目标改为 fMRI ROI 时序。

## 原文

PDF pp. 1–2 总览；§§3–5 理论与方法；§6 实验

- [本地 PDF](../../../../paper_list/2025_arxiv_LeJEPA%20Provable%20and%20Scalable%20Self-Supervised%20Learning%20Without%20the%20Heuristics.pdf)
- [在线来源](https://arxiv.org/abs/2511.08544v3)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
