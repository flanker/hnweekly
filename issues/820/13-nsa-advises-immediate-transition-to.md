---
layout: article
title: "美国 NSA 催促国家安全系统加快迁往后量子密码"
issue: 820
number: 13
category: featured
original_url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/"
hn_url: "https://news.ycombinator.com/item?id=50730738"
date: 2026-12-04
---

## 文章摘要

美国国家安全局于 12 月 2 日发布公告，要求美国国家安全系统的所有者、运营方和供应商立即加快迁移，优先推动 CNSA 2.0。公告提到，前沿人工智能企业曾向政府披露影响部分在用密码系统的新发现，但这份公开材料没有点名相关企业、受影响的具体算法，也没有披露足以判断现实攻击能力的技术证据。直接抓取原站返回 403，本摘要依据可读取的同一官方新闻稿及[同日联合声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/)整理。联合声明明确说，现有评估未发现即时而广泛的威胁。

实际工作分为盘点、评估和实施。公告要求识别公钥算法、签名、证书及固件验证依赖，把长期敏感数据、关键系统和难以升级的部件列入优先处理范围。迁移最容易忽视的不是浏览器里的锁，而是一台设备能否验证下一次固件更新：如果信任根从出厂起就无法替换，部署后的补救可能涉及更新硬件。采购时能否验证供应商的迁移能力，也会影响系统的整个生命周期。

这两份文件并不矛盾：缺乏公开的普遍攻破证据，不表示可以推迟所有准备；加速迁移的防御建议，也不表示某个给定系统或椭圆曲线已经被攻破。面向美国国家安全系统的具体规范不应原封不动地当作所有行业的同一合规要求。

## HN 评论精华

- [juyeam](https://news.ycombinator.com/item?id=50730978) 提醒固件签名和硬件信任根可能比软件实现的密钥交换难迁移，尤其在启动信任逻辑无法重写的设备上。
- [RobinL](https://news.ycombinator.com/item?id=50730989) 贴出同日联合声明的风险限定，说明紧急迁移建议不能直接读成现有密码已遭到普遍破解。
- [xhkkffbf](https://news.ycombinator.com/item?id=50730922) 询问混合方案能否分担单一算法的风险。论坛提问不构成自行叠加算法的安全性论证。
