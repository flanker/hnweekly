---
layout: article
title: "Prelude 9B：开放数据与过程的欧洲多语基础模型"
issue: 820
number: 31
category: data
original_url: "https://openeurollm.eu/blog/prelude-announcement"
hn_url: "https://news.ycombinator.com/item?id=50749376"
date: 2026-12-04
---

## 文章摘要

OpenEuroLLM 公布该联盟首个正式模型 Prelude 9B。它是约九十亿参数的稠密文本基础模型，架构接近 Qwen 3，在 Leonardo 超级计算机上训练。报告称训练约用十万亿词元，覆盖三十五种语言，整体配比仍以英语、数学及代码为主。训练上下文起初为四千，后续扩展到二十五万六千，不宜把长度理解成所有语种的长文都一样可靠。

比权重本身更值得注意的是可供复核的训练材料。发布页列出中间和末期检查点、配置、代码、训练日志和评估结果，称所发布材料采用 Apache 2.0。数据说明同时指出较后的退火阶段数据包仍在整理；复现应实际清点哪些数据已经可用，而不把公告的开放目标写成全套输入都已下载验证。

官方还强调当前不是经过指令微调或安全对齐的对话助手，没有联网及工具能力。在可取得训练材料的前提下，它更适合做语言能力、数据配比与后训练研究。想评估产品用途，应等相应版本，优先在目标语种真实任务里比较准确性、偏差及资源消耗。发布方报告的多语基准并未在此独立重测。

## HN 评论精华

- [maxloh](https://news.ycombinator.com/item?id=50749572)：认为把检查点、代码和训练日志一起开放，比只有权重更值得欢迎。

- [philipkglass](https://news.ycombinator.com/item?id=50750939)：根据数据集合的说明提醒，公开大体积训练数据也意味着实际分发与下载成本。

- [simonw](https://news.ycombinator.com/item?id=50750486)：认为发布有价值，但指令版尚未出来会让普通用户较难做日常对话评价。
