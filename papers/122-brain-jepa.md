# Brain-JEPA

NeurIPS 2024 · fMRI 时序与生成 · 附件条目 122

## 解决的问题

如何让自监督目标更适合 fMRI，并让位置编码反映功能组织？

## 输入与假设

450 ROI（Schaefer-400 + Tian Scale III），默认 160 个时间点；群体梯度用 UKB 预训练子集估计。

## 核心方法

对被遮区域进行潜表征预测，配合功能梯度位置编码和时空掩码。高时间分辨率数据以步长 3 降采样，向约 2 秒对齐。

## 论文验证

在本论文协议下改善多项线性探测和微调结果，并在 HCP-A、ADNI、MACC 做外部评估。

## 局限与验证边界

原流程通过预处理对齐 TR；移植到儿童或新图谱时需要核对群体梯度和输入协议。原文把更丰富队列与多模态列为后续工作。

## 待验证的技术问题

用逐扫描 TR 适配替代统一降采样后，需独立测量频率信息、舍入误差和跨 TR 表征一致性。

## 待验证的场景问题

儿童、多中心病例和未见图谱中的功能梯度是否仍适合直接复用？

## 直接相连的论文

- ← [BrainLM](123-brainlm.md) · 沿用或扩展 · 波形目标改为潜预测。Brain-JEPA §§1–3 点名 BrainLM，改为潜空间预测及功能位置编码。
- → [Brain Harmony](121-brain-harmony.md) · 沿用或扩展 · TAPE 适配异质 TR。Brain Harmony §§2、3.1.2、4.2 明确回应并延续时空掩码。
- → [Multi-Scale Masking + VICReg](303-multi-scale-masking-vicreg.md) · 沿用或扩展 · 多尺度掩码与 VICReg。扩展稿 §3.1 明示 Brain-JEPA 基座，再加两项改动。
- → [Omni-fMRI](118-omni-fmri.md) · 论文基线 · ROI 时序与体素。Omni-fMRI 主实验把 Brain-JEPA 当作代表性 ROI 基线。
- → [SLIM-Brain](119-slim-brain.md) · 论文基线 · ROI JEPA 与 4D Hiera-JEPA。SLIM-Brain §2、表 1 引用并对照 Brain-JEPA。
- → [fMRI-LM](129-fmri-lm.md) · 论文基线 · 神经预测与语言联合目标。fMRI-LM 引言、方法与实验列 Brain-JEPA 为此前神经信号表征方案。

## 原文

PDF pp. 4–6 §§3–4.1；p. 10 §6

- [本地 PDF](../../../../paper_list/2024_NIPS_Brain-jepa%20Brain%20dynamics%20foundation%20model%20with%20gradient%20positioning%20and%20spatiotemporal%20masking.pdf)
- [在线来源](https://proceedings.nips.cc/paper_files/paper/2024/hash/9c3828adf1500f5de3c56f6550dfe43c-Abstract-Conference.html)

[返回使用说明](../%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
