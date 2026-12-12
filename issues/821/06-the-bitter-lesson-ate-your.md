---
layout: article
title: "“苦涩的教训”会让 AI 工作流过时吗？"
issue: 821
number: 6
category: favorites
original_url: "https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/"
hn_url: "https://news.ycombinator.com/item?id=50727922"
date: 2026-12-11
---

## 文章摘要

Stanislav Zmiev 认为，围绕某一代模型缺点量身定制的流程，可能很快被更新后的模型超越。作者从自动补全、精细提示，到规格驱动、循环和所谓软件工厂，列出几轮流行做法，认为工程团队常在工具解决原来痛点之后仍坚持旧流程。文章以机器学习研究里的“苦涩的教训”作为类比：通用方法和更强搜索能力有时胜过手写的领域规则。

他举了针对压缩实现的不同测试指令，以及不同 AI 编码环境在评测里的表现。这些例子可用来问“特定提示到底帮助了哪个结果”，但未证明每一种约束都已经失效。尤其需要区分两件事：规定模型的操作顺序可能只是弥补旧能力；产品规格、验收例子和权限是人对结果和风险的要求，即使模型更强也不会自动知道好坏边界。

更稳妥的做法是定期给工作流做有无它的对照：保持模型、任务和验收条件相同，看总耗时、正确率和人工审查负担，而不是因为流行就叠加层数，也不是仅凭一篇观点文章移除已有的质量检查。

## HN 评论精华

- [Ciantic](https://news.ycombinator.com/item?id=50729246) 认为规格的目的之一是让人读懂系统，并不等同于某种固定的文件或提示流程。
- [cortesoft](https://news.ycombinator.com/item?id=50732264) 强调规格可让人和代理对重要目标与决策建立共同理解。
- [red75prime](https://news.ycombinator.com/item?id=50729615) 将对文章的较窄解读和“所有规格均无用”区分开：可能有问题的是强制模型遵循特定写法。
