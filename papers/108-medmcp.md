# MedMCP
作者：Julian McGinnis 1,3,4,† , Paul Friedrich 2,† , Mark Mühlau 4 , Jan S. Kirschke 4 , Martin Styner 2,5 , Daniel Rueckert 1,3,4,6 , Philippe C. Cattin 2 , Benedikt Wiestler 1,3,4

2026 bioRxiv · 神经影像与科研 Agent · 附件条目 108

## 解决的问题

把医学影像工具做成可验证组件

## 核心方法

本地模型编排，MCP 服务运行工具，记录参数与来源并可回放工作流。

## 论文验证

原文展示工具接入与可复用工作流。

## 局限与验证边界

组件可重放依赖输入、版本和参数可获取；跨院复现仍需要独立验证。

## 待验证的技术问题

统一工具版本、权限边界以及工作流重放后的输出一致性。

## 待验证的场景问题

同一工作流搬到另一家医院、另一套工具栈能否复现？


## 直接相连的论文

- ↔ [FM-as-Tools](papers/136-fm-as-tools.md) · 同题并行 · 模型服务与可分发影像工具。把预训练表征模型做工具，对比把分析能力做成可重放的 MCP 服务。
- ↔ [CyberNeuro](papers/131-cyberneuro.md) · 同题并行 · MCP provenance 与私有队列。共同涉及受限环境下的执行与审计，具体模型和集成路径不同。
- ↔ [MedicalMLOmni](papers/138-medicalmlomni.md) · 同题并行 · 重放已选工具与搜索管线。MedMCP 的组件可验证，MedicalMLOmni 决策对象包含训练、架构与超参。
