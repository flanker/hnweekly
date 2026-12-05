---
layout: article
title: "给界面加真实按键声：同一次操作不必每回都一样"
issue: 820
number: 35
category: design
original_url: "https://buttons.joshwcomeau.com/"
hn_url: "https://news.ycombinator.com/item?id=50638032"
date: 2026-12-04
---

## 文章摘要

Josh Comeau 的 Button Sounds 收集数十种点击和拨动声，提供试听网页、独立音频文件和 npm 包。项目仓库将单一录音反复播放与多重采样区分开：前者每次完全相同，后者从同类按键的几段真实录音中选取一个，连点时能听见细微变化。这种差别比一味调高响度更接近机械物件给人的手感。

作者说实体采样在同一间做过声学处理的房间录制并做过降噪；可选无损文件或体积较小的压缩文件。程序库同时提供原生 JavaScript 和 React 入口，音频可自托管。原始入口的静态响应主要是简介，以上实现说明依据公开项目仓库，未在本期实际播放音频或验证浏览器兼容性。

更实用的判断不是能否让整站发声，而是声音是否在一个特定交互里提供了额外反馈。可以用少量声音、由用户主动开启，并提供明显可关闭的设定；重要状态仍用视觉或文本表达。移动端静音开关、自动播放策略和首次获取资源的延迟可能让预想效果落空，适合在真实设备和不同输入方式下分开核验。

## HN 评论精华

- [functionmouse](https://news.ycombinator.com/item?id=50638293)：对同一空间录制再去噪的过程感兴趣，希望看到更细的制作复盘。

- [masenf](https://news.ycombinator.com/item?id=50638438)：讨论 iOS Safari 在静音时阻止播放的现象，认为网页音效对移动端不总有价值。

- [al_borland](https://news.ycombinator.com/item?id=50638622)：认为网页跟随系统静音开关是合理默认，不应让用户意外听到按键声。
