---
layout: article
title: "用古地图的线条和真实地形画一张三维游戏开发图集"
issue: 820
number: 39
category: design
original_url: "https://www.spritefusion.com/blog/making-a-fantasy-map-like-a-16th-century-atlas"
hn_url: "https://news.ycombinator.com/item?id=50667062"
date: 2026-12-04
---

## 文章摘要

Sprite Fusion 公开 The Game Dev Atlas 的制作过程。图集不是虚构地名的静态背景，而是把游戏开发技巧变成能点开的城镇，每个地点有短示例。作者用历史图册、版画和字体做视觉参考，选择真实的凯尔盖朗群岛高程作为地形骨架，让想象中的地图不必从零拼出可信的山脊和海岸线。

地图把版画式笔触、着色与动态效果分层，并给城镇外形加入对应技术的线索，例如让展示程序化步态的地点出现带腿的建筑。这种空间导航先以好奇心提示读者可以探索什么，再把概念和说明放到第二层；它既不是十六世纪图集的历史复制，也不是要求读者按课程顺序通读的一本手册。

作者提到地图渲染用 C 和 Kaigen，网页界面及浅路由用 SvelteKit；地形网格做分层细节调整，并称经过多轮试做才达到想要的流畅度，夜景尤其难调。六十帧是作者描述的项目表现，本文未在不同设备实测。实际借鉴时可以先做少量图标、一个地点和一条可访问的替代目录，再看沉浸感是否值得相应的加载和交互成本。

## HN 评论精华

- [anilgulecha](https://news.ycombinator.com/item?id=50668840)：期待同样画法结合公开地图和高程数据表现真实地点。

- [contingencies](https://news.ycombinator.com/item?id=50669305)：认为它更像借部分版画意象创造的当代幻想风格，不是旧图册的准确复现。

- [lnxsxu](https://news.ycombinator.com/item?id=50670086)：说带腿的房屋会让自己先好奇为何有膝盖，再愿意了解反向运动学。
