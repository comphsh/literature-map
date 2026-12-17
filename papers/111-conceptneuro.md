# ConceptNeuro
作者：Song Wang 1∗ Zhenyu Lei 2 Zhen Tan 2 Jundong Li 2 Javier Rasero 2

2025 arxiv · 脑连接组与临床解释 · 附件条目 111

## 解决的问题

用神经生物学概念解释精神疾病预测

## 核心方法

LLM 生成与过滤连接组概念，将概念实现为子图，再走概念分类器。

## 论文验证

论文给出概念层解释用于预测。

## 局限与验证边界

概念子图的可读性与其临床稳定性需要分别验证。

## 待验证的技术问题

置乱概念名和子图，量化概念对标签预测的真实贡献。

## 待验证的场景问题

跨年龄和站点时概念、方向和诊断校准是否稳定？


## 直接相连的论文

- ↔ [BLEG](papers/130-bleg.md) · 同题并行 · 子图概念与语言增强。ConceptNeuro 用概念子图作为瓶颈，BLEG 用语言增强图表征，二者对解释的承诺不同。
- ↔ [Surface Cues](papers/140-surface-cues-over-structure.md) · 评估迁移 · 置乱概念名及真实子图。将 Surface Cues 的控制实验迁到概念瓶颈是本图提议，验证语义与拓扑贡献。
