# BrainLM

ICLR 2024 · fMRI 时序与生成 · 附件条目 123

## 作者

Josue Ortega Caro§ ,1 , Antonio H. de O. Fonseca§ ,2 , Syed A. Rizvi§ ,4 , Matteo Rosati§ ,5 , Christopher Averill 3 , James L. Cross 4 , Prateek Mittal 4 , Emanuele Zappala 11 , Rahul M. Dhodapkar 7 , Chadi G. Abdallah 3, \*\* , David van Dijk 1,2,4,8,9,10, \*\*

## 一句话解释

先遮住一段 fMRI，再让模型把波形补回来。启发是大规模无标签扫描可以学到通用表征，但“补得像”不一定等于学到最适合预测疾病的规律。

## 前提假设（人话）

把每次扫描按 AAL-424 图谱压成 424 条脑区时间曲线，并按约 1 Hz 输入；结论依赖这套分区与预处理。

## 论文要解决的问题

如何用大规模无标签 fMRI 学到可复用的脑活动表征？

## 方法（术语与通俗说明）

时空掩码自编码，以重建被遮住的 BOLD 时间序列片段作为学习目标。

## 论文验证

微调支持年龄、焦虑、PTSD 等表型预测与信号预测；HCP 提供外部队列证据。

## 局限与验证边界

输入由固定分区与处理流程定义。Brain-JEPA 指出波形重建可能受噪声影响，并在其线性探测设置中比较。

## 待验证的技术问题

同数据、同架构与同掩码下比较信号重建和潜空间预测，分开测线性探测、全量微调和噪声敏感性。

## 待验证的场景问题

用留站点评估检验弱标签、年龄段或采样协议改变后的迁移。

## 原文位置

PDF pp. 3–4 §§3.1–3.2；验证见 §§4–5

## 在线来源

https://proceedings.iclr.cc/paper_files/paper/2024/hash/029ce70401321de3808b3ac39e1ab167-Abstract-Conference.html




## 直接相连的论文

- → [Brain-JEPA](122-brain-jepa.md) · 沿用或扩展 · 波形目标改为潜预测。Brain-JEPA §§1–3 点名 BrainLM，改为潜空间预测及功能位置编码。
- → [FM-as-Tools](136-fm-as-tools.md) · 沿用或扩展 · BrainLM 封装为分析工具。FM-as-Tools 明确将 BrainLM 作为 ROI 工具实例。
- → [Brain-DiT](117-brain-dit.md) · 论文基线 · BrainLM 表 1、2 基线。Brain-DiT 本地原文表 1、表 2 和 Baselines and Evaluation：BrainLM 列为预训练表征基线。
- → [BrainWorld](309-brainworld.md) · 论文基线 · BrainLM 生成与迁移基线。BrainWorld 本地原文 §4.1、表 1–2：BrainLM 纳入预测生成与下游迁移比较。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · BrainLM · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 论文基线 · BrainLM 缩放研究对照。fMRI Scaling Study §2 回顾 BrainLM 的数据和模型规模实验，表 2 及附录比较其不同规模检查点。
