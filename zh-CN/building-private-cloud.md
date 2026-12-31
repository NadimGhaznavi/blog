---
layout: article
title: "我搭起了自己的私有云"
date: 2026-12-31
lang: zh-CN
locale: zh-CN
language_name: 简体中文
translation_key: building-private-cloud
permalink: /zh-CN/journal/building-private-cloud/
category: journal
tags:
  - Blog
  - K3s
  - FreeIPA
  - Infrastructure
  - Cloud
  - IT Ops
  - AI Skills
  - Authorization
  - SDLC
  - Astra 6.3
---

我做系统架构和 Linux 系统相关的工作已经有 20 多年了，其中在大型企业的 IT 环境里工作了 17 年以上，在金融服务业干了 12 年以上。从基础设施、IT 运维、数据库管理，到存储和网络，再到应用开发团队，当然还有业务部门，干得好的、干得差的，我都见过不少。

现在，我能以惊人的速度把这些经验用到实处。我的私有云已经跑起来了！

## 从 1 个容器到 35 个

两周前，我写了篇文章，讲的是[我在 K3s 上运行的第一个容器](/zh-CN/journal/first-container/)。那就是图中间的 BMConHub，专门用来查看容器镜像目录。今天，我的 **31 个 Pod 里已经跑着 35 个容器**了。

[![K3s 的 31 个 Pod 中运行着 35 个容器。MyCount 有 4 个 Pod 各运行一个采集器和一个 HAProxy。图中另列了 7 个定时任务。]({{ '/images/2026-12-31-private-cloud.zh-CN.svg' | relative_url }})]({{ '/images/2026-12-31-private-cloud.zh-CN.svg' | relative_url }})

为什么容器比 Pod 多了 4 个？看看 MyCount 就明白了。我在开发环境和生产环境里各用了 2 个 Pod 来收集网站访问数据。这 4 个 Pod 里，每个都跑着一个采集器和一个 HAProxy。图最下方的 7 个定时任务是另算的。

## 我自己的 IT 部门

说实话，搭建一个精简高效的 IT 部门，让手头各个项目里的 AI 智能体都能自助申请所需的服务，这事儿**确实**挺让我兴奋的。不过，我也想回去写应用了。

搞基础设施有时看起来挺吃力不讨好的。可一旦部署得当、运行顺畅，干起活来又能事半功倍。有了 AI 帮忙，这几次基础设施部署又快又稳。*Astra 6.3* 干起 IT 来还真是把好手。

*Astra 6.3* 交出的成果质量很高，对整个环境的测试也很系统，这两点一直让我惊喜。比如这次，它还加上了二维码和双因素认证。巧的是，我当时也正琢磨着要上 2FA 呢！

可别以为这事儿真有这么容易。每个 IT 部门都有一套流程、惯例和准则，我也得一项一项地把它们定下来。说白了，就是每间办公室里那些成文和不成文的办事规矩。

等你懂得怎么给 AI 提要求、怎么跟它配合，就会发现，这位员工对前期准备工作的要求还真不少。每迭代一次，我就往前走一步，环境里的功能也更丰富了，整个架构扩展起来依然清晰、有条理。

这算不上什么*世界模型*，不过这套生态系统还挺酷的！
