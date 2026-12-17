# BrainMoE · EEG

2026 arxiv · EEG 与多设备表征 · 附件条目 114

## 解决的问题

按 EEG 通道做动态专家分配

## 核心方法

ChannelFormer 编码通道，路由器为通道选择与加权专家。

## 论文验证

在多个下游 EEG 任务与基准上测试通道分工。

## 局限与验证边界

专家路由的收益依赖通道表征和任务设置；跨电极布局和临床设备需进一步核查。

## 待验证的技术问题

控参比较路由、随机专家、通道重排和缺失电极。

## 待验证的场景问题

更换电极布局、设备或临床人群时还能泛化吗？

## 直接相连的论文

- [BrainMoE · fMRI](112-brainmoe-fmri.md) · 同题并行 · 通道专家与认知专家。两篇 BrainMoE 分别按 EEG 通道路由和按 fMRI 认知状态融合。
- [Brain-OF](105-brain-of.md) · 同题并行 · 通道层和多模态专家。专家粒度不同：EEG 通道专用，与跨传感模态共享及路由专家。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_arxiv_BrainMoE%20%20Towards%20Universal%20EEG%20Foundation%20Models%20with%20Channel-wise%20Mixture-of-Experts.pdf)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
