---
layout: article
title: "Cloudflare CLI 1.0 正式发布：统一 API 和 Workers 工具"
issue: 821
number: 23
category: code
original_url: "https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/"
hn_url: "https://news.ycombinator.com/item?id=50814250"
date: 2026-12-11
---

## 文章摘要

Cloudflare 于 12 月 8 日宣布 cf 1.0 正式可用，并推荐把它作为新旧项目的默认命令行工具。公告称，超过 2900 个命令由其 API 模式生成。接口调用的结构化结果写到标准输出，提示、进度和分页另走标准错误；公告还说明通用接口命令支持预演请求。这种分工让同一套工具可供人工、CI 和编码代理调用，不必从面向人的终端文本里猜结果。

Workers 侧也有面向工程流程的变动。文章介绍了用 TypeScript 表达配置、为绑定提供类型，以及先生成规范化构建输出，再在部署阶段使用同一份产物。采用 Vite 的项目可用新版插件；没有迁移到 Vite 的既有 Worker 仍有原有 esbuild 构建路径。这里的构建产物复用与账户资源的配置管理是不同问题，不代表平台中所有资源都已有可声明、可追踪状态的统一配置。

能从脚本调用不等于应把部署权限一起交给代理。可以把只读核验、预演请求和实际发布设为不同的权限和审批阶段，验证关键产物确实是先前测试的版本。本期未登录账户、迁移配置或执行部署；命令数与特性范围使用厂商发布口径。

## HN 评论精华

- [simonw](https://news.ycombinator.com/item?id=50816592)：引用项目产品经理的公开说法，指出 API 命令覆盖面有望让编码助手承担更多原本需要打开控制台的核验任务。
- [mnahkies](https://news.ycombinator.com/item?id=50817829)：偏好代理只读查看，实际配置仍通过 Terraform 和 PR 流程变更，保留同行审核。
- [MattieTK](https://news.ycombinator.com/item?id=50820443)：回应尚不能把整站所有配置统一版本化；Workers 类型化配置往更多产品扩展仍是方向。
