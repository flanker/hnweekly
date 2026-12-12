---
layout: article
title: "OpenRouter 年报：代理为何耗用更多令牌？"
issue: 821
number: 3
category: favorites
original_url: "https://openrouter.ai/state-of-ai/2026"
hn_url: "https://news.ycombinator.com/item?id=50810899"
date: 2026-12-11
---

## 文章摘要

Peter Walker 的报告统计了 OpenRouter 从二〇二五年十二月至二〇二六年十一月底约两千零九十亿次请求。按平台分类，十一月被识别为代理的密钥已贡献百分之七十九的令牌，前一年十二月是百分之十九；十月代理请求的平均长度也远高于被归为人类使用的请求。一个任务反复调用模型、读取会话历史及工具输出，和用户只在聊天框提一个问题，自然会形成不同的用量结构。

平台还观察到，十一月末开放权重模型占令牌量的比例升高，但闭合权重模型仍占支出的多数。低价输入、缓存输入和输出的结算方式并不相同，因此流量最多的模型未必挣得最多，也不一定最适合给定任务。报告提供图表数据，读者可以追查时间段和分类，而不必只看某周排名。

这不是市场普查。各家官方聊天产品、直签服务和某些企业渠道不在同一个抽样框中，密钥分类也不等于逐一知道人在做什么。工程团队可借用指标，但更应看自己每个有效结果的重试、输入增长、缓存命中和总花费，而不是把该平台令牌份额当成全行业部署事实。

## HN 评论精华

- [keeda](https://news.ycombinator.com/item?id=50813561) 指出 OpenRouter 是观察市场的一扇窗口，不能用其吞吐代表完整需求。
- [stingraycharles](https://news.ycombinator.com/item?id=50815130) 分享企业通过 AWS Bedrock 采购方便的见闻，提醒常用渠道可能被这个样本少计。
- [walthamstow](https://news.ycombinator.com/item?id=50818374) 补充自己的团队看重已有的供应商审批。
