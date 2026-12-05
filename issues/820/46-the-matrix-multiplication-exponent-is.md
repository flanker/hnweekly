---
layout: article
title: "OpenAI 预印本声称方阵乘法的精确指数为四分之九"
issue: 820
number: 46
category: learn
original_url: "https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf"
hn_url: "https://news.ycombinator.com/item?id=50637220"
date: 2026-12-04
---

## 文章摘要

OpenAI 十一月二十四日发布的预印本提出：在文中定义的形式算术电路模型里，任意域上的方阵乘法指数恰为九除以四，即二点二五。这是矩阵边长趋大时，完成精确乘法所需标量算术操作数量的渐近指数。逐项计算大约用到边长的三次方数量级，问题的难点是能否在共享中间计算后把指数继续压低，而不只是优化具体设备上的用时。

作者在引言区分了已知的九除以四上界与本文声称得到的匹配下界：如果还能把渐近指数降得更低，它们给出的归约将使一类多份独立列表的判重计算，在张量网络中被压缩到与另一个下界冲突。预印本还从方阵结果导出某些矩形乘法限制；这不等于一个方阵指数原样适用于任意长宽比例。

这是一项理论主张，不是新显卡快了多少倍的实测。本期核读了预印本的摘要、引言与同仓库的形式化范围说明，没有独立验证全部证明。尤其要区分，论文描述的形式电路允许除法，而[仓库 Lean 范围](https://raw.githubusercontent.com/openai/math/main/lean/docs/107.md)说明中的程序不含除法。对于库作者，常数、内存访问及数值稳定性依然需要另外考察。

## HN 评论精华

- [mmoskal](https://news.ycombinator.com/item?id=50637238) 强调预印本主张的是精确指数，不是只给了一个孤立的下界。
- [vlovich123](https://news.ycombinator.com/item?id=50637395) 注意到摘要说的是方阵，追问矩形矩阵有什么相应结论。
- [protortyp](https://news.ycombinator.com/item?id=50637466) 好奇已有上界使用的技术能否变成实际的 GPU 内核；没有在评论中给出实测。
