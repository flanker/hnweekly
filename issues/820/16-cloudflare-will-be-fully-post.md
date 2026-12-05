---
layout: article
title: "Cloudflare 把全面后量子迁移目标提前至 2027 年"
issue: 820
number: 16
category: featured
original_url: "https://blog.cloudflare.com/project-quantum-leap/"
hn_url: "https://news.ycombinator.com/item?id=50744609"
date: 2026-12-04
---

## 文章摘要

Cloudflare 在 12 月 3 日将自身全面采用后量子密码的目标从 2029 年改为 2027 年。公告说，约 73% 的浏览器到 Cloudflare 连接已经采用后量子加密；这是厂商给出的连接范围内的数据，不是全网采用率，也不能说明这些连接已使用后量子证书。文章把保密性与认证分开：提前保护保密性可降低密文被收集后多年才遭解读的风险，升级认证则关乎未来能否可靠识别通信对端。

路线图列出了三个检查点：2026 年底让内部证书颁发等关键组件先就绪，2027 年第一季度准备签发基于默克尔树的后量子证书，第二季度再扩展到接口的令牌及 TLS、SSH 加密和认证。公告把产品及内部基础设施的全面迁移、对关键供应商的要求列为 2027 年底目标，不是已经交付的承诺。

云代理可以改变客户端先接触到的一段连接，但浏览器至边缘、边缘至源站、入口身份和内部访问仍应分开理解。对使用 CDN 的团队而言，有价值的是问清实际走哪条链路、每段使用什么样的证书及协议、哪些仍依赖对端支持。厂商提前承诺只改变观察时间表，不能凭公告替代自己环境的验证。

## HN 评论精华

- [synack](https://news.ycombinator.com/item?id=50744676) 赞成升级方向，但担心将证书、代理、域名注册和 DNS 集中在同一供应商带来的依赖风险。
- [neuwirth](https://news.ycombinator.com/item?id=50744720) 认为不使用 Cloudflare 的团队仍应自行准备，也强调分散部署要能兼顾协议升级。
- [ChemSpider](https://news.ycombinator.com/item?id=50744677) 质疑高管在社交平台上的危机式表述。这反映读者对传播方式的看法，不否定或核实公告中的采用数据。
