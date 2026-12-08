---
title: "RoboInference"
description: "参考自动驾驶"
pubDatetime: 2026-12-08T00:00:00+08:00
featured: true
tags:
  - Robotic
  - RUA
---

## 离线和在线推理

自动驾驶有离线的芯片，并不需要高端。openpilot 是开源的自动驾驶系统，模型只有0.027B。

自动驾驶需要稳定性，手术机器人也一样。

离线的缺点是模型有上限。现在大多数前沿机器人参数量在 5B-14B 区间。[semianalysis]

在线模型聪明，泛化性强。如果让 LLM 控制机械臂，需要抽象到什么层次？不可能把原始的数据全都喂给 AI 吧，我们自己的大脑也不是细微操纵每一块肌肉。

用 GPT 控制机械臂太贵。训练一个完成特定局限任务的小模型还是有意义的。

Microduck 这种姿态控制，一成不变，对速度有要求，显然不适合 LLM。

## 分层架构

- pi-0.7 策略在 H100 运行

- 世界模型


## 自动驾驶模型

对比机器人，视觉精度要求并不高。

几个摄像头，交互？


## 链接

https://github.com/commaai/openpilot

https://newsletter.semianalysis.com/p/a-brain-too-big-to-carry-on-device

https://github.com/pollen-robotics/microduck

注：我买了 semianalysis 的订阅，可以联系我看