---
layout: article
title: "Roc 首个编号版本：八年探索后的 0.1.0"
issue: 820
number: 27
category: code
original_url: "https://rtfeldman.com/roc-0.1.0"
hn_url: "https://news.ycombinator.com/item?id=50698834"
date: 2026-12-04
---

## 文章摘要

Richard Feldman 公布 Roc 的第一个编号版本。它最初希望把 Elm 式的友好体验带到更多应用，后来为了实现所需的类型和执行属性，团队在二〇二五年决定重写编译器。零点一版可以生成独立可执行文件或 WebAssembly，也提供热重载，但作者强调编号发行并不等于目标全部完成，更不是对稳定性的承诺。

Roc 对类型与副作用的处理是这次发布比版本号更值得关注的地方。编译器会推断普通类型以及代码是否纯净，调用通常采用静态分派；应用与平台分层，则让宿主环境负责提供底层能力。这种安排意在降低接入其他语言实现时对语言保证的破坏。文章也展示了社区项目，比如使用 WebAssembly 前端的网页应用框架，而不是仅列出尚在规划中的语法功能。

作者用压缩库等例子对照经过最高优化级别构建的其他语言实现，不过这些数据反映的是特定程序、机器及输入，不足以证明任意 Roc 应用能达到同等速度。评估适用性时，除运行时间外，还要看所需平台是否成熟、缺少的库要付出多少移植成本，以及错误信息对团队是否易懂。本期未编译示例或复跑基准。

## HN 评论精华

- [oDot](https://news.ycombinator.com/item?id=50699252)：自称是文章里剧本写作软件的开发者，认为这个早期版本已能让自己少为手工性能调优操心。

- [gdotdesign](https://news.ycombinator.com/item?id=50699394)：喜欢可只处理关心的错误、把其他错误作为联合类型向上传递的做法。

- [stefanka](https://news.ycombinator.com/item?id=50700231)：举 Rust 的 eros 库作为相近的错误集合方案。
