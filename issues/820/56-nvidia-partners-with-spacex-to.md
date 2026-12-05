---
layout: article
title: "英伟达与 SpaceX 计划在轨部署计算系统"
issue: 820
number: 56
category: startup_news
original_url: "https://www.nextplatform.com/compute/2026/12/02/nvidia-partners-with-spacex-to-launch-datacenters-into-space/5313880"
hn_url: "https://news.ycombinator.com/item?id=50730556"
date: 2026-12-04
---

## 文章摘要

《The Next Platform》报道，英伟达在华盛顿的开发者活动上发布了 Kyber Galaxy，这是与 SpaceX 合作、面向轨道计算重新设计的 Vera Rubin NVL72 系统。按报道和[英伟达官方说明](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)，这套平台把硬件与处理卫星数据的工具放在一起，计划于二〇二七年入轨。发布产品设计和公布发射时间，不等于系统已入轨或开始为地面客户提供服务。

一个具体的需求是卫星采到的数据能否先在轨进行筛选或推理，再把结果送回地面。对于原始数据规模很大、任务又不必立刻与地面服务器反复交互的场景，靠近数据来源可能比直接把地面工作负载搬到太空更有意义。这仍是待验证的用途，不应将它和用大量轨道机器替代陆上数据中心的主张混为一谈。

报道提到的约束不仅是计算芯片本身：入轨成本、供电、散热、通信以及维护，都要计入实际交付。真空不能像空气一样带走服务器废热，系统仍需面向空间排热。因此，下一步有用的证据是成功入轨并长期运行的记录、服务吞吐、连接和热管理实际数据，而不是单看发布会规格。目前所见材料没有证明这项计划已达到商业规模。

## HN 评论精华

- [bikvfeee](https://news.ycombinator.com/item?id=50731774) 指出空间环境温度低不代表硬件易于散热，热量能否排出才是要核对的条件。
- [micromacrofoot](https://news.ycombinator.com/item?id=50734175) 提醒航天器已有散热器实例，但轨道数据中心需要更大规模，经济性仍不清楚。
- [piker](https://news.ycombinator.com/item?id=50735731) 认为比较地面与太空方案时应把土地、用电、冷却与噪声等外部成本算入，而不只是对比机房设备费用。
