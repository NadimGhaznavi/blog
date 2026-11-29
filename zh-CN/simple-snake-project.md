---
layout: single
author_profile: true
title: "Simple Snake：轻松入门强化学习"
date: 2026-11-29
lang: zh-CN
locale: zh-CN
language_name: 简体中文
translation_key: simple-snake-project
permalink: /zh-CN/journal/simple-snake-project/
category: journal
tags:
  - Blog
  - AI
  - Snake Game
  - Reinforcement Learning
  - Educational
---

不知道大家有没有注意到，我已经围绕贪吃蛇做过好几个强化学习（RL）项目了。我喜欢用贪吃蛇做实验，因为拿它来做 AI 项目，难度相对不高。这周，我跟我的一位女儿聊起了我最新的 AI 贪吃蛇项目，其中用一个小型语言模型（LLM）来调校贪吃蛇的 AI。聊着聊着，我就答应给她做个贪吃蛇应用，让她也能亲手试试强化学习。就这样，[Simple Snake 项目](https://simplesnake.osoyalce.com)诞生了。

![SimpleSnake 截图](/images/2026-11-29-simplesnake.png)

我尽量把事情做得简单些。我找回了 [Patrick Loeber 的贪吃蛇 AI 代码](https://github.com/patrickloeber/snake-ai-pytorch)，用我的 [BMForge AI 技能](https://bmforge.osoyalce.com)重构了它。我还给代码加了详细的注释，附上 Python 和 PyTorch 文档的链接，方便想亲手改代码的人查阅。

这个应用让不会编程的人也能玩玩强化学习。你只需要编辑几个存放强化学习设置的文本文件。我也想过在应用里直接提供设置界面，但还是想让应用本身尽可能简单。

整个过程花了不到三个小时，其中一部分时间用来让应用在 Windows 上跑起来。我在虚拟机里全新安装了 Windows 11，最后总算跑通了。

如果你对强化学习感兴趣，还不知道从哪儿入手，不妨试试 [SimpleSnake](https://simplesnake.osoyalce.com)。要是喜欢，欢迎给[代码仓库](https://github.com/NadimGhaznavi/simple-snake)点颗星！ 🙂
