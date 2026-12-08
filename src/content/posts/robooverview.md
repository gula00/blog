---
title: "RoboOverview"
description: "关于数据和技术路线的探讨"
pubDatetime: 2026-12-04T00:00:00+08:00
featured: true
tags:
  - Robotic
  - 三维重建
  - Real2Sim
---

## 重建的意义是什么?

演示教学：再加上触觉交互，体验感拉满。

当然，物理参数是假的，VPPV 也不例外。可以让模型去学习可微物理参数[phystwin]。

real2sim：不需要完整建模？需要精细到什么程度？

WAM：cosmos 逆动力学变换，生成下一步的图像反推动作。



## 数据的价值有多大？

强烈推荐先试试 MIT 韩松的 pear 项目。Computer-use 的机器人版，绝对是将来业界最热门方向。

### 课题现状

出点云相当于 realsense 内置的功能，想拍多少拍多少，重建三维场景就是一句话的事情。现在突破了自组双目，精度还没测。5w 虹科点阵红外结构光黑白工业双目可以达到亚毫米精度，但是实测帧率到不了30fps（也要看降低画幅到什么程度）。咱们的 rgb 相机分辨率更高。

现在纠结于几个相机能完整重建意义不大。

实际环境的光照、机械臂遮挡、距离等因素也有影响。

即使不完整也能训练策略？[3d-world-simulator]

需要的是同步的操作序列：机械臂做了什么，接触区怎么变形，释放后怎么回弹。

### 各种方向

3DGS 只是追求看起来真实。渲染和物理是完全两个领域，游戏引擎是先物理 tick 再渲染 tick，当然很多概念比如 AABB 是相通的。渲染这方面我比较感兴趣，最近也在尝试前沿的全局光照等算法。欢迎看完 RTR 跟我交流。

real2sim 建模：训练都在 sim 引擎里面。重建本质上是解决资产问题，咱们有相机了就没必要让 AI 生成，AI 生成资产方面可以看看小红书团队最近的论文。[GameAtlas]

实时点云：不用存，用来让 AI 感知空间，可以实时决策。

训练 VLA 或者各种多模态：需要大量手术场景视频。个人不看好，也能发文章，套路固定。

建议先建立手术相关 benchmark，做一个“surgdojo”。


## 关于保密/重要性等级 

> 虽然说有的公司什么数据都收，但是随着 RUA 的兴起这些数据的意义越来越低。现在流行的商业模式是卖 gym 或者 bench，相当于自己完成数据再加工。

T0 审核后的代码、技术博客、合成场景和仿真模型、benchmark 样例

T1 策略权重、checkpoint、训练配置、数值日志、评测结果、未公开基线和测试标签

T2 四对双目的原始视频、未审核的场景重建，以及能还原原始采集场景的深度、点云和纹理


## 链接

- <https://github.com/mit-han-lab/pear>

- <https://github.com/jianghanxiao/phystwin>

- <https://github.com/jwang771/3d-world-simulator>

- <https://allspark-research.github.io/GameAtlas/>

- <https://xpandora.github.io/PhysGaussian/>

- <https://github.com/med-air/SurRoL/tree/SR-VPPV>
