# Brain-JEPA

NeurIPS 2024 · fMRI 时序与生成 · 附件条目 122

## 作者

Zijian Dong ∗ , Ruilin Li ∗ , Yilei Wu, Thuan Tinh Nguyen, Joanna Su Xian Chong, Fang Ji, Nathanael Ren Jie Tong, Christopher Li Hsian Chen, Juan Helen Zhou †

## 一句话解释

模型不必把每个嘈杂波形原样画回去，而是预测被遮区域的压缩特征（JEPA）。这提示潜空间目标可能更适合脑信号，但固定采样和功能坐标限制了跨 TR、跨人群的直接迁移。

## 前提假设（人话）

使用 450 个固定脑区、约 160 个时间点；高频数据按步长 3 降采样。脑区功能坐标来自 UK Biobank 子集，换年龄或图谱时需重新验证。

## 论文要解决的问题

如何让自监督目标更适合 fMRI，并让位置编码反映功能组织？

## 方法（术语与通俗说明）

对被遮区域进行潜表征预测，配合功能梯度位置编码和时空掩码。高时间分辨率数据以步长 3 降采样，向约 2 秒对齐。

## 论文验证

在本论文协议下改善多项线性探测和微调结果，并在 HCP-A、ADNI、MACC 做外部评估。

## 局限与验证边界

原流程通过预处理对齐 TR；移植到儿童或新图谱时需要核对群体梯度和输入协议。原文把更丰富队列与多模态列为后续工作。

## 待验证的技术问题

用逐扫描 TR 适配替代统一降采样后，需独立测量频率信息、舍入误差和跨 TR 表征一致性。

## 待验证的场景问题

儿童、多中心病例和未见图谱中的功能梯度是否仍适合直接复用？

## 原文位置

PDF pp. 4–6 §§3–4.1；p. 10 §6

## 在线来源

https://proceedings.nips.cc/paper_files/paper/2024/hash/9c3828adf1500f5de3c56f6550dfe43c-Abstract-Conference.html




## 直接相连的论文

- ← [BrainLM](123-brainlm.md) · 沿用或扩展 · 波形目标改为潜预测。Brain-JEPA §§1–3 点名 BrainLM，改为潜空间预测及功能位置编码。
- → [Brain Harmony](121-brain-harmony.md) · 沿用或扩展 · TAPE 适配异质 TR。Brain Harmony §§2、3.1.2、4.2 明确回应并延续时空掩码。 两文作者表还共同列出 Zijian Dong、Ruilin Li、Joanna Su Xian Chong、Juan Helen Zhou。
- → [Multi-Scale Masking + VICReg](303-multi-scale-masking-vicreg.md) · 沿用或扩展 · 多尺度掩码与 VICReg。扩展稿 §3.1 明示 Brain-JEPA 基座，再加两项改动。
- → [Omni-fMRI](118-omni-fmri.md) · 论文基线 · ROI 时序与体素。Omni-fMRI 主实验把 Brain-JEPA 当作代表性 ROI 基线。
- → [SLIM-Brain](119-slim-brain.md) · 论文基线 · ROI JEPA 与 4D Hiera-JEPA。SLIM-Brain §2、表 1 引用并对照 Brain-JEPA。
- → [fMRI-LM](129-fmri-lm.md) · 论文基线 · 神经预测与语言联合目标。fMRI-LM 引言、方法与实验列 Brain-JEPA 为此前神经信号表征方案。
- → [Brain-DiT](117-brain-dit.md) · 论文基线 · Brain-JEPA 表 1、2 基线。Brain-DiT 本地原文表 1、表 2 和 Baselines and Evaluation：Brain-JEPA 列为预训练表征基线。
- → [BrainWorld](309-brainworld.md) · 论文基线 · Brain-JEPA 表征基线。BrainWorld 本地原文 §4.4、表 3 及补充材料模型说明：Brain-JEPA 作为下游表征模型比较。
- ↔ [LeJEPA](301-lejepa.md) · 同题并行 · JEPA 表征防坍塌的不同设计。Brain-JEPA 使用在线编码器、预测器和 EMA 目标编码器；LeJEPA 用 SIGReg 约束表示分布，探索更简洁的防坍塌设计。Brain-JEPA 原文方法与 fMRI Scaling Study §2 有相应方法说明；这是方法问题相近的并行对照，不表示 LeJEPA 是 Brain-JEPA 的后续论文。
- → [Universal Brain Model](307-universal-brain-model.md) · 论文基线 · Brain-JEPA · NeuralBench 比较。Universal Brain Model 补充材料 NeuralBench 的 fMRI 模型清单和统一适配协议将该模型纳入基线比较（附录 A.1.8、A.1.9）。所有模型按各自输入空间运行，再使用共享评测设置。
- → [fMRI Scaling Study](211-fmri-scaling-study.md) · 原文引用 · JEPA 目标与缩放设计背景。fMRI Scaling Study §2.1 讨论 Brain-JEPA 的 EMA 目标编码器和潜表征预测，并以 LeJEPA 作为简化设计依据。此处标注论文中的方法讨论，不表示复现了 Brain-JEPA 基线。
