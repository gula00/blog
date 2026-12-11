---
title: "Need Trace"
description: "自主训练模型计划"
pubDatetime: 2026-12-11T00:00:00+08:00
featured: true
tags:
  - PostTrain
  - PreTrain
  - Data
---

一般认为预训练数据多而糙，后训练数据少而精。有人用 trace 数据进行预训练，模型参数小但是效果很好。[swe-pretrain]

数据质量向来重要。信息密度是一方面。多模态远远落后于 LLM，因为文字信息密度远高于图片。agent 的 CoT / trace 更是精华，是质量最高的一类数据。

我提出本地化五步走计划：

1. 定义问题，明确场景，创建 bench
2. 搭建 agent，接入 gpt api 完成任务
3. 记录 trace，训练小模型
4. 跑 bench 对比
5. 替换本地模型灰度测试

### 链接

- <https://wenhaochai.com/blogs/swe-pretrain.html>

