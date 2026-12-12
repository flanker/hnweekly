---
layout: article
title: "一只鹈鹕骑自行车，整幅 3D 动画只放在一个文本标签里"
issue: 821
number: 54
category: fun
original_url: "https://chetaslua.github.io/pelican-ride/"
hn_url: "https://news.ycombinator.com/item?id=50790743"
date: 2026-12-11
---

## 文章摘要

这个浏览器小品让一只围着围巾的鹈鹕骑车穿过落日公路，而且可以转动视角、改变踩踏速度。外观像终端字符画，背后却有一套三维场景：代码用有符号距离场描述车架、鹈鹕及轮胎等形状，在每个字符格沿视线寻找表面，再按光照和材质挑字符。车辐、链条等细线另行投影，并根据深度决定哪些部分该被遮住，所见不是一张预先生成的图。作者把实现装进一个 HTML 文件，使用单个预格式化文本元素，无需外部图片、字体、图形库或 WebGL。这个限制迫使实现先回答一个有趣的问题：屏幕只有几十种可用笔画时，什么细节最能让人读出轮廓、速度和前后层次？对做网页交互的人，最有借鉴价值的还是用字符网格换取统一的视觉风格，以及把装载体量和运行时工作分开看。首次下载很小，不表示每帧计算一定便宜；真想借用同样的效果，仍要在低端设备量主线程成本，也要让用户看得出画面可以操作。[作者源码与交互说明](https://github.com/ChetasLua/pelican-ride)

## HN 评论精华

- [bearcatty](https://news.ycombinator.com/item?id=50790913)：原以为源码会藏着画布或大包，结果看到小型单页直接渲染字符，并特别喜欢车辐和链条仍做深度判定。
- [qingcharles](https://news.ycombinator.com/item?id=50791070)：过了一会儿才注意到底部的控件，发现作品不只是播放动画，也能交互。
- [andjmp](https://news.ycombinator.com/item?id=50791086)：留意到轮廓处有斜杠和竖线等有方向的字符，觉得这些笔画让外形更容易辨认。
