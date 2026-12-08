---
title: "初探虚拟细胞"
description: "数据拆解、本地复现"
pubDatetime: 2026-12-08T00:00:00+08:00
featured: true
tags:
  - Biology
  - Cancer
  - Virtual Cell
---

## Cell Gemma

小模型，基于 Gemma 做了 CPT 和 SFT。拓展了 tokenizer。

### 数据

sc 代表单细胞，expression 指 RNA，gene 指 DNA。

按理说是针对人类的，但是 scBaseCount 是多物种库。

Tahoe_100M：50 种癌细胞，379 种化合物，3 档浓度。大多数就测了一次。

扰动：药物

问题：

- 数据准确？可重复性？
- 如何解决数据分布偏差，比如大多数都是 T-Cell？
- 不同数据库怎么融合的？

### 尝试复现

我理解本质上是挖宝，并不靠谱。并不能脱离湿实验。如果哪天真训出来了虚拟细胞，可以像 lean 验证数学论文一样把现有的生物论文都验证一遍。

#### Tahoe

不知道哪些是测试集，很可能模型训练的时候已经见过。

实验：用 CellGemma 在 Tahoe 上跑了 3 种药物 × 2 个剂量 × 2 种细胞系，共 12 个条件。把「只用 mean shift」和「加上 CellGemma 预测的残差」都拿去和实际测到的用药后表达比较。

结论：加残差后，变化最大的 50 个基因在 11/12 个条件里预测得更准，平均绝对误差从 0.325 降到 0.296。全基因误差则从 0.02707 略升到 0.02723。这批结果支持它改善大变化基因的预测，整体表现没有稳定超过基线。

#### VCC 2025

CellGemma 未见优势：

| Pearson Δ | 论文表 A.9 | 本次实跑 |
|---|---:|---:|
| CellGemma | 0.156 | 0.107 |
| Mean shift | 0.108 | 0.168 |
| CellGemma − mean shift | +0.048 | −0.061 |

按扰动逐个比较，CellGemma 只在 33/100 个扰动上胜出。

#### VCC 2026

第 16 名的选手拿自己的模型和 CellGemma 对比，CellGemma 惨败（1/7）：

https://yraj.in/ai/virtual-cell/2026/12/03/cellgemma-vs-ramanujan.html


关于今年的 VCC 结果：第一名用了传统的机器学习算法，是否说明单纯拟合规律就行，不需要语义推理？或者说用 LLM 基础模型可以吞掉 Agent 能力，做到端到端（接收文字 prompt）？

消融实验

## 混元

https://hy.tencent.com/research/hyra2

https://github.com/Tencent-Hunyuan/hyra-results/