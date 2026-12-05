---
layout: article
title: "ty 1.0：更快的 Python 静态检查与编辑器诊断"
issue: 820
number: 26
category: code
original_url: "https://astral.sh/blog/ty-1.0"
hn_url: "https://news.ycombinator.com/item?id=50717444"
date: 2026-12-04
---

## 文章摘要

Astral 将 Rust 编写的 Python 类型检查器及语言服务器 ty 推到 1.0，定位是 mypy、Pyright 等工具的替代选项。发布文区分了两类等待时间：命令行从无缓存状态完成整项目检查，以及编辑器里一次修改触发的诊断刷新。后者利用长驻进程做增量计算，不意味着所有独立的 CI 调用也会享受相同收益。

官方在十八个生态项目的冷检查里报告十六个最快，还披露 OpenAI 内部迁移后的速度中位数为原来的二十四倍，峰值内存下降百分之七十三。这些是指定样本及迁移前后口径下的数字，不是每个仓库都能得到的提速，也不是程序本身运行得更快。发布还包括泛型求解和双向类型推断，诸如字典字段拼错这类错误，可以借助外层声明提供的类型信息定位。

迁移时可保留两个检查器做交叉对照，先按规则和模块比对新旧提示，再分别计时运行全量检查和日常编辑诊断。尤其值得纳入外部库类型声明、动态字典参数以及项目中已有的忽略注解，避免把检查数量下降误判为类型质量提升。本文未安装工具或复现性能数据。

## HN 评论精华

- [chrikrah](https://news.ycombinator.com/item?id=50718311)：试跑一个从未加过类型检查的万行项目，称耗时约半秒，但大量提示来自同一类展开字典参数。

- [ibraheemdev](https://news.ycombinator.com/item?id=50719027)：解释字典字面量和动态构造的字典不同，后者需要用 TypedDict 表达已知字段。

- [chrikrah](https://news.ycombinator.com/item?id=50725759)：补充用 TypedDict 后提示数从四百五十条降到一百零九条，是该项目的自报结果。
