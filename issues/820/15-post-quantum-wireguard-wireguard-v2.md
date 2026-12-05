---
layout: article
title: "WireGuard 维护者开始研究下一版协议的后量子方案"
issue: 820
number: 15
category: featured
original_url: "https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html"
hn_url: "https://news.ycombinator.com/item?id=50736464"
date: 2026-12-04
---

## 文章摘要

WireGuard 创建者 Jason A. Donenfeld 在 12 月 2 日的项目邮件列表中说，团队关注最近与密码安全有关的数学进展，已经开始研究 WireGuard v2 的协议更新。他没有宣布完成协议设计、发布测试版或给出上线日期。这封信首先是项目沟通：在现行系统持续使用的同时，维护者正试图厘清新原语与旧设计之间的取舍。

邮件将两件事分开。第一件是现行 WireGuard 已经有可选的预共享密钥机制；邮件讨论了在具备安全分发前提时，这层机制对现有连接可以提供的额外保护。它不是协商了下一代协议的证据，也不能从功能存在推断使用者已经正确配置。对长期运维来说，谁负责分发、如何更新、怎样确认两端一致，同样是部署成本，不能从理论上的原语强度直接推导。

第二件是上游协议今后如何演进。Donenfeld 倾向用新的协议版本引入成套变化，而不把当前设计简化成一个可任意换算法的外壳。选用后量子原语时，仍需评价数据包开销、不同客户端兼容和原有交互特性；邮件坦承椭圆曲线在工程上相当简洁，替代方案不一定能原样保留这些优点。这里介绍的是设计意图与兼容性问题，不是对任何服务商当前部署状态的核实。

## HN 评论精华

- [stego-tech](https://news.ycombinator.com/item?id=50736977) 称赞邮件简洁，认可把当前已知能力和接下来的研究计划分开说明。
- [smallmancontrov](https://news.ycombinator.com/item?id=50737107) 接着作者对椭圆曲线工程手感的评价，提到基于 LWE 的路线在工程上不一定同样顺手。
- [teravor](https://news.ycombinator.com/item?id=50736826) 提出有限的算法灵活性可能对不同硬件有帮助。这是网友的设计建议，并非上游已采纳。
