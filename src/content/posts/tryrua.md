---
title: "Try RUA"
description: "in mujoco"
pubDatetime: 2026-12-11T00:00:00+08:00
featured: true
tags:
  - RSI
  - Agent
  - Touch
---

尝试了 [Fast-RUA](https://github.com/roboterax/Fast-RUA)，模型本地部署，用 GPT-Astra SFT 的 Qwen-27B。问题是慢，视频演示我倍速了，每一步都要等待很久。有人算过如果要实现 100 actions/s，需要 7076 tps，就连 cerebras 和 groq 目前也实现不了（3000 tps）。

具身机器人应该从事复杂、精细的任务。流水线式的工作交给传统工业机械臂就行了。WAM / VLA 似乎走的是后一方向，每一个新的场景都要采集大量数据并重新训练模型，数据跟器械绑定的死通用性不强，如果场景很局限还不如提前写好动作。

大家都没有多少卡，所以模型参数量都很小，离智能还远。

[Robodojo](https://robodojo-benchmark.com/leaderboard#robodojo) 榜单目前 Fable 断档式领先。很多其他团队的 RUA 也可以轻易达到 WAM / VLA 的成绩，但是没有放到榜单上。完整 Robodojo 和 Robotwin 需要双臂，目前我们做不了。如果设计一些手术相关的任务，做成类似的 benchmark，我们就是开山立派的了。

遥控器：触觉设备、小机械臂、spacemouse、游戏手柄、键盘都可以遥控。触觉设备潜力更高，好奇连上真机是什么感觉，之后再探索一下如何写程序真实模拟，[CHAI3D](https://github.com/chai3d/chai3d) 值得参考。

触觉传感器：

- franka 自带 7 个关节力矩传感器（能感知整体外力和碰撞）
- 参考 [PhysGuide](https://arxiv.org/html/2612.13239v1)，夹爪可以放[触觉垫](https://www.xenserobotics.com)
- 触觉单元相比人手神经末梢神经元太少
- 远端计算出来的力矩准确率太低，需要触觉模块
