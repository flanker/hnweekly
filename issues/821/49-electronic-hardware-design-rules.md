---
layout: article
title: "从第一块板到量产：电子硬件设计的二十一项检查"
issue: 821
number: 49
category: watching
original_url: "https://predictabledesigns.com/hardware-design-rules-never-break/"
hn_url: "https://news.ycombinator.com/item?id=50753954"
date: 2026-12-11
---

## 文章摘要

Predictable Designs 的 John Teel 把原理图、电路板、电源、固件和外壳上常见的设计疏漏汇成一套面向硬件产品的清单。原型能开机不代表走到了可交付状态：电池设备的待机耗电有时不在主功能测试中暴露，调试时没留测点会给后续生产检验添麻烦，而外壳的造型也可能到选定模具工艺后才发现不易制造。作者还将外部连接的静电、异常状态后的恢复，以及需要专门核实的电气安全，放回开发初期考虑。

源文故意把标题写成绝对规则，读时不宜照单全收。一个试验品、一件在不同市场销售的消费品和工程师在成熟团队做的量产设备，分别面临不同可靠性、法规和可维修性要求。较好的用法是把每条转成可回答的问题：这一项有什么失效表现、原型该做什么测试、由谁核实产品所在市场所需的合规要求。这里核对的是配套文字及主题目录，并未观看整段视频或测试电气方案；涉及市电或电池安全时，文章也不能替代专业检查和适用标准。

## HN 评论精华

- [normcu](https://news.ycombinator.com/item?id=50791594) 提醒别把测试点和静电防护留到后面，原型阶段省下的工作可能在量产时变成故障或返工。
- [saulpw](https://news.ycombinator.com/item?id=50791118) 觉得注塑件倒扣一节很需要示意图，好直观判断形状为何影响脱模。
- [ryandrake](https://news.ycombinator.com/item?id=50791955) 认为文章混合了电气工程、面向量产的合规与厂商对设备的控制策略，不是所有约束都适用自己的爱好项目。
