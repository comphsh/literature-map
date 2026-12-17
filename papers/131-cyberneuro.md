# CyberNeuro

2026 arxiv · 神经影像与科研 Agent · 附件条目 131

## 作者

Ran Ren 1 , Junhong Tong 1 , Yunxi Kong 1 , Yiyao Chen 1,2 , Yucheng Li 1,2 , Kunhao Zhou 1 , Shaoqi Wang 1,2 , Yuxiang Tao 1 , Shuheng Cao 1 , Zhihao Fan 1 , Marissa DiPiero 1 , Tingting Dan 1 \*, and Guorong Wu 1,2 \*

## 一句话解释

让本地模型规划、检查并调用确定性分析工具，减少患者数据外传。启发是隐私保护可以作为系统架构要求；最终准确性仍受底层工具和数据质量限制。

## 前提假设（人话）

敏感数据留在本地，仍依赖本地模型、工具权限和人工审查配置。

## 论文要解决的问题

本地保密环境中的整队列分析

## 方法（术语与通俗说明）

本地模型与 Planner/Validator/Dispatcher/Reporter 协同，让确定性工具执行并有人核查。

## 论文验证

报告基准、端到端批处理和人工质量检查。

## 局限与验证边界

本地运行和人工复核可追溯，跨机构的权限与模型行为依赖部署条件。

## 待验证的技术问题

按系统失败类型和 OOD 任务分析校验器的增量价值。

## 待验证的场景问题

跨院内设施时权限、托管模型和数据格式都变更怎么办？

## 原文位置

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

## 在线来源

https://arxiv.org/abs/2607.28841v1




## 直接相连的论文

- ↔ [NeuroPilot](134-neuropilot.md) · 同团队作者重叠 · 共享作者团队 · QC 流水线与隐私工作台。NeuroPilot 与 CyberNeuro 作者表共同列出 Ran Ren、Junhong Tong、Yiyao Chen、Yucheng Li、Kunhao Zhou、Shaoqi Wang、Marissa DiPiero、Tingting Dan、Guorong Wu。两篇侧重点不同：NeuroPilot 强调队列处理和 QC，CyberNeuro 强调本地隐私工作台。
- ↔ [MedMCP](108-medmcp.md) · 同题并行 · MCP provenance 与私有队列。共同涉及受限环境下的执行与审计，具体模型和集成路径不同。
- ↔ [Brain Researcher](109-brain-researcher.md) · 同题并行 · 执行核查与科学主张核查。分别约束本地分析运行和从结果到结论的证据边界。
