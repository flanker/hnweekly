---
layout: article
title: "能识别几个影像征象，不等于能写一份临床报告"
issue: 822
number: 41
category: working
original_url: "https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/"
hn_url: "https://news.ycombinator.com/item?id=50917761"
date: 2026-12-18
---

## 文章摘要

RadAIBench 的发起者想检验有关人工智能会替代放射科医生的笼统说法。项目比较了八种通用或医学模型；这篇文章重点挑出七十例胸腹部 CT，比较指定征象判断与整份报告生成。通用模型读的是四十八张轴位切片拼出的接触图，专门模型则有可读取完整三维体积的设置。对同一批扫描，清单任务可以考指定异常是否存在，报告任务还必须覆盖未给提示的发现、避免虚构并描述正确位置。两类结果的指标也不同，不能直接把检出表现或曲线下面积换算成完整报告可靠率。

作者使用模型裁判把生成稿与既有医生报告比较。对照报告和自动评级本身可能有漏判，输入切片的间隔也可能影响小病灶能否看见；没有条件相同的人类对照，就不能把这个数字理解为临床医生与人工智能的直接竞赛。文章给的是一个用于暴露失败模式的基准，而非对某个产品在医院中可独立阅片的验证。对研究而言，最可复用的原则是把验收任务做成实际工作要交付的样子，再单独分析漏检、误报和定位错误。本期未复跑测试，这不是诊断或医疗建议。

## HN 评论精华

- [voidUpdate](https://news.ycombinator.com/item?id=50918098)：询问真正的放射科医师在相同测试中的得分，指出比较需要可信人类基线。
- [vld_chk](https://news.ycombinator.com/item?id=50917929)：区分面向具体影像任务训练的专门模型和通用语言模型，提醒讨论不应混成一种产品。
- [xelananv](https://news.ycombinator.com/item?id=50917908)：认为没有针对任务训练的通用模型不能代表专门优化的表现；这是对实验范围的意见。
