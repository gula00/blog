---
title: "RSI Agent"
description: "Pumpkin 解析"
pubDatetime: 2026-12-11T00:00:00+08:00
featured: true
tags:
  - RSI
  - Agent
---

让 Agent 参与模型训练，尽可能减少人的存在。本质上是提升效率，最终还要人提出方向和审核。

用 AI 写代码已经是共识，但有两类代码需要区分，一种是从来不用看的，类似于 python 脚本，用完就扔；另一类是长期复用的，要保证质量和可维护性，让人或者信得过的 AI 来审核。

如果模型是自己的，烧多少 token 都不心疼，同时开 72 个 agent 并行完成任务，我只需要编排任务并验收。

一个问题是“锁”。不能同时让多个 AI 改一个文件，会乱套。最好各自开 branch 然后 merge，借鉴传统的开源工作流。

### 优秀案例：[Pumpkin](https://github.com/FrontierCS/Pumpkin)

#### 优胜劣汰

看了 [swe-pretrain](https://github.com/wenhaochai/swe-pretrain/tree/main) 的 Agent 日志，有很多工作其实是技术探索和路线选择，有点太自主了。反正别管 72 个 Agent 怎么搞，最终挑一个最好的版本就行。

#### 边界明确

公平竞争，细分诊断指标，超时无效。

严防作弊：严格因果编码（casual_check）、编解码无损还原（roundtrip_check）、offsets_check。

验收指标私下跑，Agent 不可见。