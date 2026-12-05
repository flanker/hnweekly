---
layout: article
title: "Rex 开放下载：让远端终端会话跨设备续接"
issue: 820
number: 20
category: show_hn
original_url: "https://www.superlogical.com/updates/rex-available-to-everyone"
hn_url: "https://news.ycombinator.com/item?id=50749139"
date: 2026-12-04
---

## 文章摘要

Superlogical 于 12 月 3 日取消 Rex 的等候名单，公告称下载无需邀请或账号。Rex 将终端界面与会话多路复用服务分开：原生 Mac 程序既能运行本地服务，也能连别的主机，iPhone 和 iPad 客户端用于查看或继续已有会话。Linux、Windows 和 FreeBSD 列的是服务端，不能把服务端清单当作对应平台已提供桌面图形客户端；公告也未列出 Android 客户端。

这种分工对长任务的实际意义不在主题和动画。任务在服务端运行，客户端关闭或切网时理论上不必跟着退出；手机可以接手查看构建输出或处理代理弹出的提问。厂商还称系统更新、崩溃和重启后能够恢复活动状态，但文章是产品公告，未在这些故障条件下独立验证。断开客户端仍能运行同一任务，与服务端重启后能恢复同一进程，也是两种不同保证。

公告还介绍了命令行接口，支持脚本开终端面板、等待命令、读取输出并订阅事件，可把会话放进开发自动化。团队若要试用，首先应明确任务实际运行的机器、连接路径和会话可见权限，再分别验证断连能否续接、日志是否完整，以及跨端操作会不会越过权限边界。该产品自称免费、可自托管，不等于有公开源码，也不是对任意部署的隐私审计。

## HN 评论精华

- [oliverio](https://news.ycombinator.com/item?id=50749722) 分享在 Mac、Linux 服务端与 iOS 上测试的体验，特别喜欢已有 SSH 连接中的新标签使用更顺手。
- [r_lee](https://news.ycombinator.com/item?id=50749939) 期待 Linux 客户端，呼应发布页里 Linux 服务端与图形客户端是不同交付物。
- [linksbro](https://news.ycombinator.com/item?id=50749612) 表示自己常用，但仍希望源码未来能公开；这只是愿望，不是官方承诺。
