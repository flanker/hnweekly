---
layout: article
title: "光滑四维庞加莱猜想的反例：两条证明路线与 Lean 验证"
issue: 821
number: 47
category: learn
original_url: "https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/"
hn_url: "https://news.ycombinator.com/item?id=50794140"
date: 2026-12-11
---

## 文章摘要

Kim Morrison 在十二月五日谈到一项声称否定光滑四维庞加莱猜想的新工作。粗略说，问题在于能否有一个在拓扑上与标准四维球面相同、却无法用光滑方式对应起来的四维流形。文章介绍两条路线，其中一条借用 Khovanov 同调中的不变量，并沿用了 Morrison 与同事发展的所谓千层面模；另一条用单极子方法。发文时，作者指出后一条有 Lean 代码，前一条没有相应的完整形式化，因而邀请研究者补充蓝图和形式证明。这不是对既有拓扑版四维定理的否定。

随后可查看[独立核对材料](https://math.mit.edu/~drew/exotic4sphere/)：核对者按具体版本对 OpenAI 与 Anthropic 的两套 Lean 开发比对命题、检查公理，并记录了两套代码和依赖的差异。机器接受给定定义下的命题，是比读到一个项目公告更具体的证据；它不自动解释每个数学想法，也不意味着原博客提及的两条路线都已逐段形式化。本期没有重跑 Lean 或复查原手稿中的全部论证，记录的是不同版本公开材料能支持到哪一步。

## HN 评论精华

- [gus_massa](https://news.ycombinator.com/item?id=50794634) 把博客读成相对于已有 Lean 路线的一次众包验证邀请，提醒不能把两条路线视为已有相同程度的检查。
- [krisoft](https://news.ycombinator.com/item?id=50794640) 好奇千层面模与填充究竟是正式数学术语还是形象比喻。
- [bemtevi](https://news.ycombinator.com/item?id=50794606) 强调数学共同体理解与审阅证明的传统作用；机器核对一份形式化代码并不回答全部交流和解释问题。
