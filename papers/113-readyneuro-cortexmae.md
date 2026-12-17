# ReadyNeuro / CortexMAE
作者：Xujin “Chris” Liu, Connor Lane, Mihir Tripathy, and collaborators

2026 NIPSW · 空间表示与临床数据 · 附件条目 113

## 解决的问题

减少 fMRI 大规模预处理成本

## 核心方法

用保留受试者脑形状的原生空间预处理和体积 patch 训练 CortexMAE 变体。

## 论文验证

同数据规模下与模板空间大致相当；固定预算下更多数据带来有限收益。

## 局限与验证边界

结果针对特定体积训练配置和 Brainmarks；原生空间的域偏差仍需留站点评估。

## 待验证的技术问题

分离配准、数据量和域差异，测跨协议与定位代价。

## 待验证的场景问题

未见多中心、形态异常或小样本病种能否同样受益？


## 直接相连的论文

- ← [CortexMAE / Brainmarks](papers/101-cortexmae-brainmarks.md) · 沿用或扩展 · CortexMAE 迁到原生空间。ReadyNeuro 方法直接沿用 CortexMAE 的设计元素，将主要输入改为原生空间 4D 体积。
- ← [NeuroSTORM](papers/120-neurostorm.md) · 论文基线 · 原生与模板空间建模。ReadyNeuro 论文主结果表列 NeuroSTORM 作跨工作参照，应按表内各模型训练规模解读。
- ↔ [fMRI Scaling Study](papers/211-fmri-scaling-study.md) · 同题并行 · 增加真实数据与分配算力。ReadyNeuro 改数据预处理与可用语料；Scaling Study 固定框架拆分预算变量。
