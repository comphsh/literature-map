# SLIM-Brain

预印本 · 以 2026 v3 为准 · 空间表示与临床数据 · 附件条目 119

## 作者

Mo Wang 1,2,∗ , Junfeng Xia 1,∗ , Wenhao Ye 1 , Enyu Liu 1 , Kaining Peng 1 , Jianfeng Feng 3 , Quanying Liu 1,† , Hongkai Wen 2,†

## 一句话解释

先用轻量网络挑出代表性时间窗，再让 4D JEPA 学这些窗口的表征。启发是把算力集中到少量片段；罕见或短暂异常是否会被筛掉，是临床场景要重点检查的风险。

## 前提假设（人话）

输入时间统一到 0.72 秒；体素主干只处理筛选出的窗口，因此效果依赖窗口评分能保留任务相关片段。

## 论文要解决的问题

怎样在小样本及有限显存下做无图谱的体素时序预训练？

## 方法（术语与通俗说明）

依据互掩重建给窗口排序、选 Top-k，再用 4D Hiera-JEPA 学习，并删除高比例被掩 patch。

## 论文验证

在七个公开基准评估；论文报告相对其对照使用约 30% 的 GPU 显存。

## 局限与验证边界

作者指出全分辨率 4D 仍有 I/O 压力，代表性打分可能忽略稀有但与任务相关的事件窗口。

## 待验证的技术问题

在固定 I/O 和显存预算下，比较代表性、随机与事件感知选窗，并统计短暂事件的保留率。

## 待验证的场景问题

若儿童数据有大量连段头动或短暂病理相关活动，选窗是否会偏向或跳过这些段？

## 原文位置

PDF pp. 1–4 两阶段方法；p. 9 局限；p. 13 附录预处理

## 在线来源

https://arxiv.org/abs/2512.21881v3




## 直接相连的论文

- ← [Brain-JEPA](122-brain-jepa.md) · 论文基线 · ROI JEPA 与 4D Hiera-JEPA。SLIM-Brain §2、表 1 引用并对照 Brain-JEPA。
- → [Brain-DiT](117-brain-dit.md) · 论文基线 · 选窗 JEPA 与扩散。Brain-DiT 基线包含 SlimBrain-MAE 及 SlimBrain-JEPA。
- ↔ [Omni-fMRI](118-omni-fmri.md) · 同团队作者重叠 · 共享作者团队 · 空间分块与时间选窗。Omni-fMRI 与 SLIM-Brain 作者表共同列出 Mo Wang、Junfeng Xia、Wenhao Ye、Quanying Liu、Hongkai Wen。两文分别用空间自适应分块和时间窗口筛选控制体素建模开销。
- → [BrainWorld](309-brainworld.md) · 论文基线 · SLIM-Brain 表征基线。BrainWorld 本地原文补充模型对照表：SLIM-Brain 列为下游表征对照。
- ↔ [FlatClip](106-flatclip.md) · 同团队作者重叠 · 共享核心作者团队。SLIM-Brain 与 FlatClip 作者表共同列出 Mo Wang、Junfeng Xia、Wenhao Ye、Quanying Liu、Hongkai Wen。
