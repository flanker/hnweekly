---
layout: article
title: "GPT-6.3 Astra：把长任务拆开看成功率、成本与复核"
issue: 822
number: 29
category: data
original_url: "https://openai.com/index/introducing-gpt-6-3-astra/"
hn_url: "https://news.ycombinator.com/item?id=50857431"
date: 2026-12-18
---

## 文章摘要

OpenAI 介绍旗舰模型 GPT-6.3 Astra，重点面向编码、视觉设计和专业任务。公告同时列任务得分与单次费用，比只呈现名次更容易看出取舍。以其中的 Terminal-Bench 4.1 为例，发布表里的 Astra 得分高于列出的两个 Claude 模型和 Neon；但别的测试上各模型顺序不同，成本优势也取决于选择哪个比较对象。

公告还介绍面向长时间工作的功能，能把难题拆成相互关联的步骤并持续推进。长任务能不能不中断地交付，还要看所用产品、权限、工具结果与验收约束；能运行数小时不等于应把高影响操作交给它，也不等于会在停下来之前确认问题真的解决。具体开放范围宜以用户所在产品的当期说明为准。

对团队更有用的是固定一个可复查的试验：相同仓库版本、工具权限、推理档位和验收数据，分别比较首次通过率、完整运行时间、费用，以及产物需要多少人工改动。可为长任务设置明确的停手条件，要求输出能回查的测试证据。发布方的评测只能作为挑测试样本的线索，本期未独立复跑或验证帐号可用性。

## HN 评论精华

- [george_max](https://news.ycombinator.com/item?id=50857566)：对持续模式感兴趣，指出自己关注的是过去有些任务在真正做完前停止的问题。

- [astlouis44](https://news.ycombinator.com/item?id=50857522)：认为同表 Neon 的能力与成本组合也有吸引力。

- [shiandow](https://news.ycombinator.com/item?id=50857574)：追问为何能说更便宜，指出与 Neon 对比时多项费用读数并不支持笼统结论。
