---
layout: article
title: "OpenMono：为 OpenCode 设计的多宽度等宽字体"
issue: 820
number: 37
category: design
original_url: "https://openmono.com/"
hn_url: "https://news.ycombinator.com/item?id=50724381"
date: 2026-12-04
---

## 文章摘要

OpenMono 由 Anomaly 为开源编码代理 OpenCode 设计，源自 Iosevka。官网列出了九种字重和五种字符宽度，各有直立与斜体，共九十种样式；还列出五十五种代码连字，并提供 Nerd 及 Kinky 等版本。常规宽度较 Iosevka 的默认设定更松，想在有限的屏幕宽度内显示更多列也有更窄的选择。

作者说连字默认启用且保留原有字符的格宽，终端版则额外提供图标，意在避免命令提示符和表格因为符号宽度发生错位。这不是说某一款终端、编辑器或远程会话一定使用同一套渲染逻辑。文本内容没变，并不等于所有用户都能从合并后的形状辨认底下的字符；处理来源未知的代码或日志时，必要时应禁用连字。

项目页面标注 SIL Open Font License 1.1，并明确各个样式是独立文件，不是可变字体。选用时，与其把所有变体一起装进界面，不如挑一组固定样式比较日志密度、成对符号的区分、代码审查的视线移动与跨设备显示。对于网站，还可另测只加载实际使用的字重是否能平衡文件大小和回退显示。本期没有安装字体或确认各个客户端的表现。

## HN 评论精华

- [sick_of_slop](https://news.ycombinator.com/item?id=50724828)：建议对字形偏好很具体的人考虑直接定制上游 Iosevka，而不是只挑现成衍生版。

- [airstrike](https://news.ycombinator.com/item?id=50724892)：喜欢视觉效果，不过遗憾没有可变字体版本。

- [LiamPowell](https://news.ycombinator.com/item?id=50724965)：举自己必须复制粘贴才看懂连字符号的经历，质疑某些连字反而影响读码。
