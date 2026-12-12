---
layout: article
title: "Olo：以 BeOS 为灵感的 Linux 桌面"
issue: 821
number: 16
category: show_hn
original_url: "https://olo-desktop.com/"
hn_url: "https://news.ycombinator.com/item?id=50829167"
date: 2026-12-11
---

## 文章摘要

Olo 不是一套主题，而是一整套面向 Linux 的桌面项目。公开测试版面向 x86_64 上的 Fedora 44 和 45，项目页称可与 GNOME 并存，不必替换现有环境。它用 Rust 实现 Wayland 窗口服务和共享工具包，并提供 24 个原生应用。外观延续 BeOS 的黄色窗口标签、窗口内菜单和 Deskbar；操作上既有浮动窗口，也有按工作区组织的平铺布局。项目以 MIT 许可证发布。

和单纯复古不同，这次设计把可读的界面结构也当作桌面的一等能力。官网演示显示，有名字的控件可作为树查看，不必完全依赖截图识别；代理也可以在自己的屏幕上执行操作，不抢占用户正在操作的指针和键盘。网站还列出持续会话及远程主机等代理相关能力。结构化控件树能减少猜测，但兼容范围取决于实际窗口和工具包；官网演示不能替代跨应用测试。

对希望理解桌面代理怎么减少干扰的工程师，值得看的不只是截图，而是输入焦点、会话状态与用户屏幕被拆开的方式。本期没有安装测试版，也没有独立验证耗电、升级后会话保留或发行版兼容性。

## HN 评论精华

- [benlm](https://news.ycombinator.com/item?id=50830955)：项目作者说它始于个人需求，仍有缺陷和粗糙之处；自己每天使用、遇到问题就继续修改。
- [Mesopropithecus](https://news.ycombinator.com/item?id=50835098)：称赞视觉设计和截图，也明确说自己还没有实际试用。
- [akka47](https://news.ycombinator.com/item?id=50831460)：分享在 Arch 上自行适配并提交鼠标卡顿修复的经历，不能视为 Arch 已获官方支持。
