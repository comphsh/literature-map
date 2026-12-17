# FM-as-Tools
作者：Joseph Kilgore

2026 NIPSW · 神经影像与科研 Agent · 附件条目 136

## 解决的问题

让不兼容的模型经同一 Agent 使用

## 核心方法

将 BrainLM、Omni-fMRI 各自封为工具，与经典分析、文献工具编排。

## 论文验证

比较 76 个问题、工具开关消融和评判，体素接口容易溢出上下文。

## 局限与验证边界

结果依赖两个已接入模型和评测协议；体素工具存在上下文溢出。

## 待验证的技术问题

测空间词表映射、上下文限额以及评判器一致性。

## 待验证的场景问题

加入 EEG 工具和外部队列后能否保持跨模型可复现？


## 直接相连的论文

- ← [BrainLM](papers/123-brainlm.md) · 沿用或扩展 · BrainLM 封装为分析工具。FM-as-Tools 明确将 BrainLM 作为 ROI 工具实例。
- ← [Omni-fMRI](papers/118-omni-fmri.md) · 沿用或扩展 · Omni-fMRI 封装为体素工具。FM-as-Tools 明确封装 Omni-fMRI，比较 ROI 和体素调用。
- ↔ [NS-Copilot](papers/107-ns-copilot.md) · 同题并行 · 模型编排与 fMRI 空间接口。都把模型能力接入工作流，后者专门暴露跨 atlas 与 voxel 坐标约定。
- ↔ [MedMCP](papers/108-medmcp.md) · 同题并行 · 模型服务与可分发影像工具。把预训练表征模型做工具，对比把分析能力做成可重放的 MCP 服务。
