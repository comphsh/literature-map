# NS-Copilot

2026 EMNLP-Findings · 神经影像与科研 Agent · 附件条目 107

## 解决的问题

把神经信号模型变成可调用工作流

## 核心方法

多 Agent 编排神经领域模型，提供模型选择、执行与结果评估。

## 论文验证

原文展示标准任务与生成代码执行的比较。

## 局限与验证边界

模型集成依赖工具库覆盖、版本和模型可用性；更广设备及 OOD 需要单独验证。

## 待验证的技术问题

固定可用工具和预算，测模型路由错误与运行失败。

## 待验证的场景问题

新设备、未见范式或受限实验室能否执行并复现？

## 直接相连的论文

- ← [NeuroLM](302-neurolm.md) · 原文引用 · EEG 模型与工具编排。NS-Copilot PDF p. 2 引用 NeuroLM 作预训练背景。
- [BrainAgent · 信号](132-brainagent.md) · 同题并行 · 信号管线与预训练模型路由。都是神经信号 Agent。一个按任务分解执行，一个侧重模型库集成。
- [FM-as-Tools](136-fm-as-tools.md) · 同题并行 · 模型编排与 fMRI 空间接口。都把模型能力接入工作流，后者专门暴露跨 atlas 与 voxel 坐标约定。
- [Scaling Agent Systems](209-scaling-agent-systems.md) · 评估迁移 · 同工具等算力比较 Agent 架构。把协调/独立的受控实验移植到神经模型编排，隔离外部工具差异。

## 原文

本地 PDF p. 1 摘要或开篇；主要依据为摘要与方法/实验概览。

- [本地 PDF](../../../../paper_list/2026_EMNLP-Findings_NS-Copilot%20An%20LLM-Driven%20Agent%20System%20for%20Autonomous%20Neuroscience%20Analysis.pdf)
- [在线来源](https://arxiv.org/abs/2609.01971v2)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
