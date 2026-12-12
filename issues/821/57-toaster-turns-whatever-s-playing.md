---
layout: article
title: "Toaster 把正在播放的音乐变成可编辑的 Strudel 草图"
issue: 821
number: 57
category: fun
original_url: "https://toaster.locust.lol"
hn_url: "https://news.ycombinator.com/item?id=50804005"
date: 2026-12-11
---

## 文章摘要

Toaster 一边听声音，一边在屏幕上写出可以播放和修改的 Strudel 代码，再让视觉效果跟着节拍变化。作者的说明把它定义成实时草图：通过信号处理估计击打时点、速度、低音和和声，随音乐变化反复重写片段，不是一次完整地把整首歌转成精准乐谱。网页可以从演示曲目开始，也能输入麦克风、音频文件或浏览器标签页声音；桌面应用则面向系统当前正在播放的音源。原音继续放的时候，屏幕上看见的是工具对原音的当前推断，不等于正在听合成结果；后者要另行打开生成的代码。作品拿估计过程本身做可视化，于是识别错了也留下可观察的痕迹，例如某件乐器什么时候被合并或新的节奏何时覆盖旧循环。对浏览器音频或创意编码项目来说，这个做法比一开始就承诺完美转录更有启发：让使用者比较原音、模型草图与代码回放，也给他们留一点改动结果的空间。网页交互未实际播放核验，功能根据[作者仓库说明](https://github.com/StopBanning/toaster)整理。

## HN 评论精华

- [nemo1618](https://news.ycombinator.com/item?id=50834217)：以为会从原曲自动切到重构版，花了一些时间才找到对照途径，认为流程比重建失真更令人困惑。
- [whilenot-dev](https://news.ycombinator.com/item?id=50834568)：发现不同乐器的模式会随段落重写，询问它是不是实时跟随而非产出一整首固定代码。
- [locusttoaster](https://news.ycombinator.com/item?id=50846509)：作者回应说持续监听是有意设计，移动端仍较粗糙，可以通过页面的代码播放按钮在 Strudel 里听结果。
