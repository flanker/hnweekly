---
layout: article
title: "没有网络的阿尔卑斯山小屋，怎样把少量状态送到山下？"
issue: 821
number: 4
category: favorites
original_url: "https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/"
hn_url: "https://news.ycombinator.com/item?id=50793627"
date: 2026-12-11
---

## 文章摘要

Jakob Maier 的家人在奥地利阿尔卑斯山有一间只靠太阳能供电、没有互联网的小屋。他想在远处看到温度、太阳能和电池状态，但不需要在小屋里刷网页或传视频。父母家恰好在约三公里外；他先用数字高程数据判断两处之间的地形遮挡，再用 LoRa 这种适合少量数据的低功耗无线方式尝试建立点对点联系，以山下已有网络的一端转交给仪表板。

作者报道，在试验期间，两台设备即便放在窗边，也能互相收到定期测试消息。那一步验证的是地点合适时无线链路有希望，还不等于实际温度、电池和发电传感器已经长期上线。原文把传感器接入、持久供电和正式安装都列为下一阶段，没有给出跨季节、恶劣天气或电源异常时的运行纪录。

这篇文章适合参考的是如何划分需求：不必先给偏远地点提供全功能互联网，先弄清究竟要传多少数据、哪里有一个可靠的接收点、什么观察算初验通过。相同设备在不同山谷不保证同样距离，地点条件与部署环境仍需逐个确认。

## HN 评论精华

- [Stefan-H](https://news.ycombinator.com/item?id=50798096) 说 LoRaWAN 与网状转发的区别此前一直不太清楚，在该段讨论中感谢澄清。
- [Melatonic](https://news.ycombinator.com/item?id=50805477) 用点对点互联网服务作类比，追问不同无线架构里的转发关系。
- [krrrh](https://news.ycombinator.com/item?id=50799789) 补充自己所在地对其他 LoRa 消息项目的使用观察，不代表作者小屋方案。
