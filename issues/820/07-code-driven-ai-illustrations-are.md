---
layout: article
title: "用代码生成可编辑的插图，比直接生成位图多了什么"
issue: 820
number: 7
category: favorites
original_url: "https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/"
hn_url: "https://news.ycombinator.com/item?id=50724017"
date: 2026-12-04
---

## 文章摘要

Simon Willison 用一张宣传新西兰鸮鹦鹉保护项目的海报解释自己的偏好：让 Gemini 4 Neon 输出 SVG，而不是一张画好后就固定下来的位图。作者让模型先找资料，并反复指出文字超框、鸟的样貌等可见问题。由于当时使用的界面没有直接渲染 SVG，他还得把渲染结果提供给模型。成图并非一次生成的成果，迭代中的人工反馈和事实检查是流程的一部分。

这种工作流的长处不是保证第一版好看，而是把文字、图形和排版保留为清晰的对象。读者能用矢量编辑器直接改标签，也能用代码把颜色或尺寸改成参数。作者把同样思路扩展到 HTML、Canvas、Blender 脚本、着色器和 PDF 等媒介。需要可复用、可修订的图解或界面草稿时，这些文件的价值可能比一张更精细、但难以局部修改的图更高。

这个比较也有边界。文章认为写实图像仍有适合专用模型的场景，并补记已有位图工具尝试更精细的布局控制。海报的文字信息、动物外形、可读性和审美仍需要逐项评估。它是关于交付物能否继续编辑的例子，不是对画质或设计能力的定量排名。

## HN 评论精华

- [simonw](https://news.ycombinator.com/item?id=50725136) 作者补充说，他也在讨论没有独立图像模型的厂商如何用代码生成企业所需的视觉素材。
- [_kb](https://news.ycombinator.com/item?id=50724514) 把它类比为交付可以迭代的源代码，而非只发编译完成的文件；这并不限于人和模型协作。
- [PostOnce](https://news.ycombinator.com/item?id=50724988) 从鸟类外形、构图和字级提出反对意见，提醒可编辑性强不等于这个示例就具有设计质量。
