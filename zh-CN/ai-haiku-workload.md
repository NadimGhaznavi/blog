---
layout: article
title: "给 AI 派个活儿：写俳句"
date: 2027-01-01
lang: zh-CN
locale: zh-CN
language_name: 简体中文
translation_key: ai-haiku-workload
permalink: /zh-CN/journal/ai-haiku-workload/
category: journal
tags:
  - Blog
  - Infrastructure
  - Cloud
  - IT Ops
  - AI Skills
  - Astra 6.3
  - OpenAI
---

以前我登录 ChatGPT 账号，主要是想让它帮我做些东西，比如开发应用、搭建基础设施、部署服务。我也给智能体搭过运行框架，做过好几次一跑就是几个月的实验（[Ax3l v3.x](https://ax3l.osoyalce.com/ver3.x/) 和 [Ax3l v5.x](https://ax3l.osoyalce.com/)）。那时用多少 token 都行，因为我用的是在本地跑的小模型 [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B))。Qwen 3.5 是匹结实耐跑的小马。跟它一比，Astra 6.3 简直就是一枚飞往火星的火箭。

我订了 ChatGPT Pro，想试试用这个账号给我的 AI 任务做后端推理。为了稳妥起见，我打算先在可控的条件下试一试，于是就搭了这么一套系统。

![工作站上的 Haiku 通过 RSS 获取新闻标题，直接调用 OpenAI Responses API 进行推理。K3s 上的用量统计服务把数据写入 Galera。](/images/2027-01-01-openai-inference-call.png)

OpenAI 要求使用其后端服务的开源应用在 OpenAI 注册。这样设计既符合服务条款，又能让我在本地记下每次的用量。下面是我在命令行里运行它的一个例子。

```
dan@sally:/opt/prod/haiku/bin$ ./haiku
BBC World · 2026-12-31 20:15 UTC
Russia and Ukraine exchange more prisoners as new year ceasefire holds despite claims of violations
https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo?at_medium=RSS&at_campaign=rss

New Year’s morning light
A hand clears the frosted glass
A mother waves back

Haiku · gpt-6.3-astra · c7493200-5db7-4e4a-99a9-4018dde4171b
Tokens · 70 in + 97 out = 167 total (0 cached, 73 reasoning)
Timing · 3887 ms to first text · 4014 ms total
dan@sally:/opt/prod/haiku/bin$
```

*俄乌双方再次交换战俘。尽管有消息称停火协议遭到违反，新年停火仍在持续。*

> 元旦晨光里<br>
> 一手拭去窗上霜<br>
> 母亲也挥手

![Bear & Moose AI 用量面板显示，Haiku 在 24 小时内调用了 3 次，共消耗 501 个 token。整个账户已用掉 OpenAI 配额的 17%。](/images/2027-01-01-inference-usage.png)

挺酷的吧！ 🧾
