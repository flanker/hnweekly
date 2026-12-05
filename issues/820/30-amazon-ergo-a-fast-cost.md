---
layout: article
title: "Amazon Ergo：面向编码代理的开放权重模型"
issue: 820
number: 30
category: data
original_url: "https://www.aboutamazon.com/amazon-ergo"
hn_url: "https://news.ycombinator.com/item?id=50718402"
date: 2026-12-04
---

## 文章摘要

亚马逊发布 Ergo，强调工程代理使用工具、跨步骤修改及验证的能力。官方描述它是混合专家模型，总规模约一点一万亿参数，每个词元激活约五百五十亿。稀疏激活减少单步计算并不等于全部权重只需这么多存储资源，因此不能从活跃参数直接推算自己能否部署。

报告中的 DeepSWE 首次通过率为百分之七十四点二，低于同表的 Kimi K3.1 Pro；亚马逊自己的 AI SWE 留出集里，它领先列出的开放权重模型，但仍落后于同表的部分当代闭源模型。发布页分别标识第三方榜单和自跑项目，而且不同表格的模型范围不尽相同。应把这些数字视为所列任务、推理配置和评估框架下的对照。

Bedrock 上的吞吐与报价针对亚马逊的服务和 Trainium3 部署，不能直接换算成本地或其他供应商的表现。权重可取得也不意味着适用于任意商用转售，模型使用另有自定义许可和使用政策。实际选型更应比较一组可重复任务的总耗时、成功率与人工返工，并核对白名单、部署区和数据要求。本期未跑模型或验证服务表现。

## HN 评论精华

- [dmitrygr](https://news.ycombinator.com/item?id=50718900)：认为参数规模会限制能负担本地硬件的组织，开放权重未必让私有部署容易。

- [A_D_E_P_T](https://news.ycombinator.com/item?id=50718916)：认为报价和吞吐有吸引力，但特别强调实际表现需要经得住使用。

- [mtw14](https://news.ycombinator.com/item?id=50747484)：自称在 AWS 工作，澄清第三方可以按许可条款托管，不是只能经 Bedrock 调用。
