# MV-BrainFM
作者：Jiaxing Xu, Jingying Ma, Xin Lin, Yuxiao Liu, Kai He, Qika Lin, Yiping Ke, Yang Li, Senior Member, IEEE, Dinggang Shen, Fellow, IEEE, Mengling Feng, Senior Member, IEEE

2026 TPAMI · 脑连接组与临床解释 · 附件条目 103

## 解决的问题

同人多图谱一致性

## 核心方法

用解剖距离引导图 Transformer，把同受试者不同 atlas 的 FC 表征对齐。

## 论文验证

报告跨图谱脑网络分析与临床识别实验。

## 局限与验证边界

模型处理各 atlas 导出的 FC，所测跨图谱迁移结果依赖采用的适配协议。

## 待验证的技术问题

测新图谱投影训练成本及视图对齐是否平滑掉特异信号。

## 待验证的场景问题

未见图谱与未见临床站点同时出现时能否维持收益？


## 直接相连的论文

- ← [BrainMass](papers/125-brainmass.md) · 论文基线 · 静态连接预训练对照。MV-BrainFM §§II–IV 对比同类静态功能连接预训练，包括 BrainMass。
- ← [BrainGFM](papers/115-braingfm.md) · 论文基线 · 提示适配与多视图一致性。MV-BrainFM 把 BrainGFM 纳入跨图谱相关工作和对比。
- → [AREION](papers/305-areion.md) · 原文引用 · 同人视图对齐与脑区上下文。AREION §2 讨论 MV-BrainFM，提出未见图谱适配及脑区上下文建模。
