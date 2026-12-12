---
layout: article
title: "Nano Banana 3：图像生成开始强调局部修改"
issue: 821
number: 27
category: data
original_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
hn_url: "https://news.ycombinator.com/item?id=50810966"
date: 2026-12-11
---

## 文章摘要

Google 在十二月八日公布 Nano Banana 3，把发布重点放在生成以后如何继续编辑，而不只是第一次能生成怎样的图。厂商展示的操作包括从图中选出单个物体，移动或换色，把背景、文字和主体拆成不同层，并用生成内容补上被原物遮住的部分。透明底资产、指定颜色和连续修改时保持角色外观，也是这次公告重点。各产品入口及可用功能不同，不宜把说明页展示的全部能力都当成任意帐号已有。

对网页插图、图文海报和多语素材而言，可编辑文字与反复变更局部尤其重要。公告将部分可编辑文本和场景效果放在 API 或 Google Flow 请求的 SVG 输出里，并没有承诺所有入口导出的普通图片都能逐层编辑。分辨率方面，原生输出与放大到更高像素也不是同一回事。制作资产时，仍应逐版检查构图边缘、字号、拼写、留白及重复出现人物的一致性。

官方样例证明的是厂商有这些展示，不保证每次要求只改一处都能像确定性的图像编辑器那样严格保住其它像素。初稿可能很漂亮，而关键标记或技术关系仍可能画错；带有用户指导意义的图更应先做人工核对。本期未独立生成或评分。

## HN 评论精华

- [scottlamb](https://news.ycombinator.com/item?id=50811205)：记录自己尝试生成交替并线示意图，并明确模型交接只是根据产品界面作的推测。
- [greymalik](https://news.ycombinator.com/item?id=50814731)：表示简单一句描述就得到了自己认为准确易懂的图，追问是否还需要很长的提示。
- [geoduck14](https://news.ycombinator.com/item?id=50817944)：从自己的使用经验区分了两种需求：要保持一致时写得更精确，要探索时留白更有价值。
