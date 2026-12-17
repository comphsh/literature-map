# LLM Self-Rewriting
作者：Jiajun Fan 1 , Neil He 1,6 , Changyi Yang 2 , Andy Mao 1 , Xi Zhu 3 , Chaoran Cheng 1 , Kaiqu Liang 4 , Shuaike Shen 2 , Zetian Li 5 , Ruihan Guo 1 , Ge Liu 1

2026 arxiv · 推理与 Agent 扩展 · 附件条目 116

## 解决的问题

改变权重以保留自我修正

## 核心方法

模型诊断自身错误并提议权重编辑，用练习题试验后保留编辑。

## 论文验证

报告未见问题、连续编辑与损坏模型恢复实验。

## 局限与验证边界

验证集中在特定模型及基准；长期编辑可能改变其他任务能力，需要联合测试。

## 待验证的技术问题

控制筛选预算和历史数据，测编辑可逆性及遗忘。

## 待验证的场景问题

离开特定评测与模型系列后能否稳定提高？


## 直接相连的论文

- ↔ [Optimal Test-Time Compute](papers/210-optimal-test-time-compute.md) · 同题并行 · 每题推理与跨题保留编辑。推理搜索是单次计算；自重写设置用练习筛选编辑并保留权重变化。
