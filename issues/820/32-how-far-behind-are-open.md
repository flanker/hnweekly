---
layout: article
title: "开放权重模型落后多少天？一把横跨发布日期的尺"
issue: 820
number: 32
category: data
original_url: "https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html"
hn_url: "https://news.ycombinator.com/item?id=50748168"
date: 2026-12-04
---

## 文章摘要

Sebastian Raschka 选择 Artificial Analysis 的 Progress Index v1 作为统一尺度，回看二〇二四年至二〇二六年的公开模型。方法不是把一个数字硬解释为能力百分比，而是在某开放权重模型的分数已知时，找到最早达到这一分数的公开闭源模型，计算两个模型之间的发布日期差。

文章区分了发布当时和回顾时两个口径。Kimi K3.1 Pro 在自己的权重发布日，距离曾达到同分的闭源模型约六十四天；到十二月三日，从达到该分数的较早闭源版本算到观察日，已约九十三天。Amazon Ergo 的发布日差约一百七十五天。统计描述的是在这把量尺下的一组代表性版本，不是在预言开放阵营一定会在固定时长内追平。

时间差无法反映成本、私有部署、工具权限或特定团队任务，也没有考虑尚未公开的模型。由于综合指数把多项任务汇成单值，两个同分模型在长程代理和短写作上也可能截然不同。用这个图做版本形势的快照比较合适；要挑部署方案，仍应分任务记录成功标准、推理预算、持续运行的故障率及人工校验成本。

## HN 评论精华

- [ModelForge](https://news.ycombinator.com/item?id=50748940)：指出分数还取决于代理框架、推理档位和首次通过率等评估配置。

- [RGS1811](https://news.ycombinator.com/item?id=50750283)：举自己的后端与 Swift 开发体验说明能力分布不均，常用任务未必能暴露弱点。

- [shermantanktop](https://news.ycombinator.com/item?id=50749359)：提醒不要把排行榜理解成单线竞赛，在合适约束下较早的模型对一些任务已经足够。
