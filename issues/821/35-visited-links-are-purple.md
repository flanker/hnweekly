---
layout: article
title: "访问过的链接为什么用紫色？一条容易被删掉的导航线索"
issue: 821
number: 35
category: design
original_url: "https://dbushell.com/2026/11/16/visited-links/"
hn_url: "https://news.ycombinator.com/item?id=50760568"
date: 2026-12-11
---

## 文章摘要

David Bushell 起先没有为已访问链接单独配色，读到别的博客作者提出这个问题后，找来维基百科、MDN、英国政府设计系统和 BBC 新闻作对照。前几家仍让正文链接在访问后改变颜色，BBC 则用灰色表达类似的区别。他决定在自己的博客正文恢复紫色反馈，却没有照搬到首页的大标题链接：同一种状态在长文中的价值，和它在索引里对版面造成的变化，值得分别考虑。

他还读了 WCAG 对颜色使用的说明：规范没有要求所有站点突出已访问链接；即使两种状态主要通过颜色区分，这项做法也有明确的适用例外。它不免除正文链接本身的可访问性要求。设计时可先检查键盘焦点、普通和已访问链接与背景的对比，再问用户这个反馈能否帮助他们在长页面中继续寻找。不应把链接变色等同于业务上的已读，更不能从浏览器颜色推断某个具体人的浏览历史。

作者把这个改动当成低成本的补充，没有报告对访问效率的实验。另据 [MDN 选择器文档](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:visited)，浏览器限制已访问选择器能修改的属性以及脚本能观察到的信息。这类层级清晰、对真实使用有帮助的细节，值得在组件库里保留；是否适合首页索引，仍应按内容密度与读者任务决定。

## HN 评论精华

- [cobychapple](https://news.ycombinator.com/item?id=50792234)：给出 Mosaic 早期发行记录的线索，指出这种配色比不少读者印象中更早。
- [zahlman](https://news.ycombinator.com/item?id=50794295)：回忆自己有机会在早期个人主页平台浏览和发布内容。
- [fullstop](https://news.ycombinator.com/item?id=50795935)：将这项特征放在个人站点和较少商业化的早期网络里回忆；这是使用体验，不是现代网页都更差的证据。
