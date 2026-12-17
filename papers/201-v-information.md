# V-Information
作者：Yilun Xu

2020 ICLR · 可用信息与训练扩展 · 附件条目 201

## 解决的问题

定义受限预测器可用的信息量

## 核心方法

用预测函数族定义 V-信息，把观察者模型能力纳入度量。

## 论文验证

理论推导与结构学习、公平性表征例子。

## 局限与验证边界

度量随可用的预测函数族改变；估计结果取决于函数族和数据分布。

## 待验证的技术问题

改变模型族和表征，检查估计方差与基线选择。

## 待验证的场景问题

弱标签和配置变化时能否稳定比较神经影像样本？


## 直接相连的论文

- → [PVI / Dataset Difficulty](papers/202-pvi-dataset-difficulty.md) · 沿用或扩展 · V-信息到点态难度。《Understanding Dataset Difficulty》引言与 §2 明确基于 Xu 等的 V-information，加点态度量。
