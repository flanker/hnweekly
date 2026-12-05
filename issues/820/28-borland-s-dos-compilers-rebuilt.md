---
layout: article
title: "从 Borland 的 DOS 程序重建相同的编译器二进制"
issue: 820
number: 28
category: code
original_url: "https://github.com/abedegno/borland-reborn"
hn_url: "https://news.ycombinator.com/item?id=50687448"
date: 2026-12-04
---

## 文章摘要

borland-reborn 不是发现了 Borland 当年的源码，而是根据已经发布的程序重建可读的 C 和汇编。仓库先集中于一九九一年的 Borland C++ 2.0，列出编译器、链接器、汇编器及工具等二十二个可执行文件，作者称它们由重建源码重新编译后能逐字节匹配各自的原始二进制。

逐字节一致是很强的版本验收条件，却回答不了当年工程师如何命名变量、采用什么模块边界，甚至哪些函数最初由哪种语言写成。项目把可阅读性作为另一重目标，补充字段名、行为说明和错误记录。固定布局的比较验证重建结果是否精确；允许调整布局的修改版则借助编译测试和输出比较评估行为是否维持，两者证明的内容不同。

这个项目因而更适合当作计算机历史资料与可复现工程案例，不宜把重建结果当成取回的原始代码或一般性的修改许可。仓库称自有脚本和文档采用 MIT，而重建源码源自受版权保护的 Borland 程序，原工具也不随仓库附带。本期只核阅公开说明，没有获取旧程序、重建二进制或认定相关权利。

## HN 评论精华

- [Waraqa](https://news.ycombinator.com/item?id=50688148)：提醒标题里的重建指逆向重构，并不是公开了原始源码。

- [owlstuffing](https://news.ycombinator.com/item?id=50688660)：认为更理想的是既能保持可证明的行为一致，也能把结果改写得更易读。

- [mlyle](https://news.ycombinator.com/item?id=50694055)：把接近汇编的 C 视为中间阶段，建议在逐步提高抽象时持续校验二进制等价。
