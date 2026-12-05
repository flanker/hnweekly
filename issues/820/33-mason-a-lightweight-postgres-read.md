---
layout: article
title: "Mason：让既有 Postgres 查询在列式副本上跑"
issue: 820
number: 33
category: data
original_url: "https://masondata.ai/"
hn_url: "https://news.ycombinator.com/item?id=50630294"
date: 2026-12-04
---

## 文章摘要

Mason 试图把针对业务库写的查询原样指向一个分析副本，不要求每个数据使用者先换数据库协议或重新写查询。它把选择的 Postgres 表与字段同步到 DuckDB 的列式引擎，通过查询改写适配语法与执行计划；项目提供按需、轮询及逻辑复制等同步方式，工期和时效性取舍因此不完全一样。

官网举出的例子是对一千万行请求记录按响应码分组，同一查询在指定机器上的 Postgres 主库花十五点七秒，Mason 副本报告零点一九三秒，结果计数相同。这适合说明顺序扫列和聚合的潜力，同一官网也列出主键点查比原库慢的场景。复杂联接、自定义数据类型或不同空值规则同样要重新比对正确性与速度。作者在讨论里解释目标是让分析不与主库争资源，而不只是让查询工具更换连接器。

试用时应先选一批慢且只读的真实查询，在相同数据快照上判定结果一致，检查复制滞后、负载与权限边界，再比较扫描开销和主库影响。面向编码代理的逐用户授权和审计虽是产品声称的卖点，本期没有核验其列或行权限行为，也未独立运行任何基准。

## HN 评论精华

- [nylonstrung](https://news.ycombinator.com/item?id=50633088)：问既然已有 DuckDB 与 ADBC，除团队和面板功能之外还增加了什么。

- [tagspace](https://news.ycombinator.com/item?id=50633577)：项目方称核心是持续的复制逻辑与查询重写，直接连接原库无法同样隔离负载。

- [aleda145](https://news.ycombinator.com/item?id=50633905)：追问为什么不从 WAL 单独复制变化，以及 PostgreSQL 方言的转换如何处理。
