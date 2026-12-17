# SLIM-Brain

预印本 · 以 2026 v3 为准 · 空间表示与临床数据 · 附件条目 119

## 解决的问题

怎样在小样本及有限显存下做无图谱的体素时序预训练？

## 输入与假设

全序列由轻量分支读出；体素主干只处理入选窗口。预处理将时间采样统一到 0.72 s。

## 核心方法

依据互掩重建给窗口排序、选 Top-k，再用 4D Hiera-JEPA 学习，并删除高比例被掩 patch。

## 论文验证

在七个公开基准评估；论文报告相对其对照使用约 30% 的 GPU 显存。

## 局限与验证边界

作者指出全分辨率 4D 仍有 I/O 压力，代表性打分可能忽略稀有但与任务相关的事件窗口。

## 待验证的技术问题

在固定 I/O 和显存预算下，比较代表性、随机与事件感知选窗，并统计短暂事件的保留率。

## 待验证的场景问题

若儿童数据有大量连段头动或短暂病理相关活动，选窗是否会偏向或跳过这些段？

## 直接相连的论文

- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · ROI JEPA 与 4D Hiera-JEPA。SLIM-Brain §2、表 1 引用并对照 Brain-JEPA。
- → [Brain-DiT](117-brain-dit.md) · 论文基线 · 选窗 JEPA 与扩散。Brain-DiT 基线包含 SlimBrain-MAE 及 SlimBrain-JEPA。
- [Omni-fMRI](118-omni-fmri.md) · 同题并行 · 空间分块与时间选窗。空间自适应细分与低代价选窗分别控制体素建模开销。

## 原文

PDF pp. 1–4 两阶段方法；p. 9 局限；p. 13 附录预处理

- [本地 PDF](../../../../paper_list/2025_arxiv_SLIM-Brain%20A%20Data-%20and%20Training-Efficient%20Foundation%20Model%20for%20fMRI%20Data%20Analysis.pdf)
- [在线来源](https://arxiv.org/abs/2512.21881v3)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
