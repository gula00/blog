---
title: "Go Over Basics"
description: "基本功不能忘，想到哪更到哪"
pubDatetime: 2026-12-12T00:00:00+08:00
featured: true
tags:
  - Data
  - Basics
---

### 格式

XML：树，包的严严实实。

parquet：列存，有元数据。duckdb 直接读。

arrow：也是列存，便于内存里高效计算。有 IPC 文件和流。

jsonl：单行，不用 `[]` 和 `,`。

gz：引用重复的进行压缩，可以边解压、边读、边算。

bin：raw 能直接纯字节流追加，边算边存。

npy：带 shape 和 dtype 文件头需要提前确定。方便 np 操作，可以作为索引。

pkl：无脑打包 python 对象。

safetensors：多个 npy 拼一起。

### 位置

硬盘：parquet、bin、npy

CPU(Host)：arrow、np.ndarray

GPU(Device)：torch.Tensor（也能存CPU）

### 搬运

- CPU 分配内存
- GPU 分配显存（cudaMalloc）
- CPU 和 GPU 之间搬运（cudaMemcpy）
- 释放显存（cudaFree）和内存（delete）

硬盘能直接到 GPU？

### 读取

只读、超大、多进程共享：用 mmap，映射内核 Page Cache 到虚拟地址。

和 read 对比：不占用户 buffer，无需 syscall。

### 古法编程

数组从 0 开始，便于计算地址（offset 少一次 CPU 减法指令）。

随机的意思是支持跳转，不是碰运气。随机访问 O(1) != 查找 O(logn)。

最好在创建 ArrayList(Vec) 的时候事先指定数据大小，否则要频繁扩容。

链表的使用场景？？优先用数组/动态数组吧，尽管增删比较耗时。

HashSet：自动去重、判断存在、集合运算。