---
layout: article
title: "《Cryptopocalypse》：理论密码论文何时被误读成现实破译"
issue: 820
number: 17
category: featured
original_url: "https://www.argmin.net/p/cryptopocalypse"
hn_url: "https://news.ycombinator.com/item?id=50716305"
date: 2026-12-04
---

## 文章摘要

Ben Recht 在 12 月 1 日发表评论，梳理了关于人工智能企业已破解主流加密的传闻如何扩散。他将这轮传播与 Shor 算法的历史作比较：证明某类数学问题在一个理论计算模型中可解，并不等于实验室具备处理现实密码参数的机器。公共讨论在技术论文公开之前，就从模糊的学术传闻跳到具体的 RSA 破解传言。作者批评的是这种转换缺少中间证据，而不只是某个标题太夸张。

文章重点讨论的是 Anthropic 公开成果中的一个理论结果，涉及特定的后量子构造和极大的量子计算资源，并非作者所追踪的 RSA-2048 实用破译传言。英国国家网络安全中心同日发布的[研究说明](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)也把该结果与已经标准化和部署的 ML-KEM、ML-DSA 作了区分，没有将它描述为对这些标准的现实威胁。

Recht 强烈批评研究结果的传播和产业叙事；其中关于个人和企业动机的判断仍是评论，不宜当作已建立事实。反过来，指出某篇公开结果不构成实用攻击，也不等于否定日常密码资产盘点或长期迁移准备。判断后来消息时，先确认它讨论的具体方案、资源前提和可验证结果，再评估新闻标题是否跳过了这些限定。

## HN 评论精华

- [0xbadcafebee](https://news.ycombinator.com/item?id=50717435) 指出传闻由社交媒体、论坛和新闻媒体共同放大，不宜只归因为一位发言者，也呼吁不要重复未经证实的说法。
- [fragilerock](https://news.ycombinator.com/item?id=50717621) 认为向领域专家咨询不天然等于炒作，反对把同期的学术兴奋和预披露咨询直接当作恶意证据。
- [nsingh2](https://news.ycombinator.com/item?id=50717330) 质疑文章对 Scott Aaronson 的人物标签，认为这会妨碍讨论对风险原话及范围的判断。
