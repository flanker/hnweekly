---
layout: article
title: "图解 AI 代理运行框架：同一个模型为何表现不同"
issue: 820
number: 8
category: favorites
original_url: "https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses"
hn_url: "https://news.ycombinator.com/item?id=50702171"
date: 2026-12-04
---

## 文章摘要

Maarten Grootendorst 从用于教学的 TinyAgent 出发，对照 Pi、OpenCode、Hermes 和 OpenClaw 的指定版本。模型本身输出文本或工具请求；在循环外头，是运行框架决定怎样拼装输入、执行工具、保存历史、控制权限和把结果交回模型。同一个模型放进不同框架后，可能看得到不同的历史、接触不同的工具，因而用户最终拿到的并不是行为等价的代理。

Pi 的设计以终端和少量默认工具为核心，把很多定制留给扩展。OpenCode 加了一层共享服务，让终端和桌面等不同客户端使用同一个会话。Hermes 在此类编码能力之外还提供可保存的技能、自用消息和多种执行环境；OpenClaw 的多渠道网关则着重于个人与群组等会话路由。作者逐一追踪各自的循环和持久化结构，而不是仅罗列支持的模型名。代码快照也写在正文里，避免读者把后来新增的功能倒算到当时的比较上。

选型时可以先想清楚是在同一仓库里做一次检查，还是需要断线恢复、跨入口继续或严格隔离不同会话。把完全相同的任务、工具权限和验收条件放进候选框架，更能看出所需的差别。原文没有据此给出全场景性能排名。

## HN 评论精华

- [PaulKeeble](https://news.ycombinator.com/item?id=50706049) 认为 Pi 的长处是允许用户或代理增补框架和工具，不宜只按开箱功能多寡评价。
- [AyishikD](https://news.ycombinator.com/item?id=50706145) 提出由模型写入的记忆可能把旧结论保留下来，甚至没有吸收用户后续更正；这是他个人实验的观察。
- [totetsu](https://news.ycombinator.com/item?id=50709429) 提醒文章分析的是 Hermes 的一种配置，其他配置与默认行为可能有别。
