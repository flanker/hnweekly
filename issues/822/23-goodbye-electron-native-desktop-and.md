---
layout: article
title: "OpenCode 2.6.0：桌面端从 Electron 切换到 Rune"
issue: 822
number: 23
category: code
original_url: "https://opencode.ai/changelog/v2.6.0"
hn_url: "https://news.ycombinator.com/item?id=50936753"
date: 2026-12-18
---

## 文章摘要

OpenCode 的发布日志称，新版桌面端不再以 Electron 启动，而是采用 Rust 与 Rune，同时让浏览器访问同一应用。项目声称某些场景下能显著提速，并给出 Windows 任务管理器里的内存示例与安装包缩减幅度。这些是厂商披露的上限或特定环境读数，不能直接推广到不同机器、操作系统和长期运行情境，也不能当成代理任务本身更快的证据。

这次有用的变化还包括更新自动化工作台，使用户能在更宽的区域查看脚本及参数、在同一处调整任务，以及保留编辑前的运行历史。日志还上调默认子代理嵌套深度，并说明不同模型的长会话压缩阈值调整。后两项会影响进程活跃程度与上下文保留，和界面框架替换是独立变化。

如果团队采用的是终端入口，桌面应用启动数据未必与其有关。对已用桌面版的团队，应单独比较相同任务的冷启动、空载和长会话资源，再验证旧设置迁移后，自动化、会话和插件权限有没有变化。此外，插件仍属实验功能，不宜从演示便判断可直接部署到敏感仓库。本期未实装或复跑。

## HN 评论精华

- [frostbyte64](https://news.ycombinator.com/item?id=50937029)：追问主要用户是不是留在终端界面，这会改变桌面端重写的实际影响范围。

- [pjmlp](https://news.ycombinator.com/item?id=50937186)：把项目的决定看作有更多应用摆脱 Electron 的一个例子。

- [fessguid](https://news.ycombinator.com/item?id=50937059)：由此讨论 AI 辅助编程是否削弱动态语言的开发效率优势，属于个人推测。
