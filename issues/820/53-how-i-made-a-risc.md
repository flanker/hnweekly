---
layout: article
title: "把 RISC-V 编译成《我的世界》中的红石计算机"
issue: 820
number: 53
category: watching
original_url: "https://www.pureengineering.com/projects/verilog-to-redstone-chip-compiler/"
hn_url: "https://news.ycombinator.com/item?id=50732698"
date: 2026-12-04
---

## 文章摘要

Pure Engineering 展示了一台用《我的世界》红石搭出来的三十二位 RISC-V 计算机。项目页面不仅展示纵向叠放的十二层处理器，还把它接到内存、寄存器存储、小屏幕和四相时钟上，提供一个与零散逻辑门演示不同的完整计算机世界。按发布页说明，这个世界面向原版 Java 版，不依赖模组、命令方块或自定义数据包；这里核读了项目页和作者的 HN 说明，没有下载运行存档或观看完整演示。

作者在讨论中说明，输入设计来自精简的 SERV RV32I，最终需要把逻辑单元和连线排进三维方块格。把此事看成一次编译更清楚：处理器的逻辑关系由设计描述给出，后续还要把逻辑、时序和信号连接变成具体摆放的红石结构。层数与连线规模说明布局过程很复杂，但它们本身并不代表处理器性能，也不是和真实芯片直接比较的指标。

这种展示适合用来联想芯片的多个抽象层：指令集约定软件能做什么，处理器设计决定如何实现，而最终布局必须遵守介质给定的空间和时序约束。作者自己也强调这是逐位处理、速度极慢的原型。它的价值更多在于把一个抽象设计变成能观察的结构，而不是在游戏里追求实用算力。

## HN 评论精华

- [sashiono](https://news.ycombinator.com/item?id=50732721) 项目作者补充了 SERV 配置和三维布局规模，说明十二个逻辑层与布线层是不同概念。
- [eulgro](https://news.ycombinator.com/item?id=50734890) 问到延迟、是否流水线，以及和过去密度较低的红石编译方案相比有何差别；其速度换算并非实测。
- [sashiono](https://news.ycombinator.com/item?id=50741966) 回答说设计是逐位处理，运行非常慢，不能把它当成用来提升性能的方式。
