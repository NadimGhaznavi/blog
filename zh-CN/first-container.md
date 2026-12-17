---
layout: single
author_profile: true
title: "我在 K3s 上运行的第一个容器"
date: 2026-12-17
lang: zh-CN
locale: zh-CN
language_name: 简体中文
translation_key: first-container
permalink: /zh-CN/journal/first-container/
category: journal
tags:
  - Blog
  - K3s
  - FreeIPA
  - Infrastructure
---

我的第一个容器上线了，已经开始对外提供实际内容了。一路走来可真不容易！我先部署了 FreeIPA 来管理安全，再用 K3s 搭起了自己的私有云，最后又搭建了一个 MariaDB 集群，补上了最后一块拼图。把这些组件整合起来并不算难。可要让它们无缝衔接，既运行顺畅又安全，花的功夫就得多一个数量级了。但这一切**太值了**！

这就是我的第一个容器。里面跑着一个容器镜像注册表，可以看到我往私有镜像仓库里推送了哪些镜像。

![BMConHub 中的容器镜像目录](/images/2026-12-17-BMConHub-container.png)
