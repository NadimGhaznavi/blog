---
title: "Simple Snake: A Gentle RL Intro"
date: 2026-11-29
lang: en
language_name: English
translation_key: simple-snake-project
permalink: /journal/simple-snake-project/
category: journal
tags:
  - Blog
  - AI
  - Snake Game
  - Reinforcement Learning
  - Educational
---

In case y'all haven't noticed, I've created a number of RL projects around the snake game. It's appealing, because it's pretty simple as far as AI projects go. This past week, I was talking to one of my daughters about my latest AI Snake Game project (a small LLM tunes the Snake AI) and it somehow led to me promising to get her some Snake Game software to experiment with the Reinforcement Learning. Thus, the [Simple Snake Project](https://simplesnake.osoyalce.com) was born.

![SimpleSnake screenshot](/images/2026-11-29-simplesnake.png)

I tried to keep things basic and simple. I went back to [Patrick Loeber's Snake AI code](https://github.com/patrickloeber/snake-ai-pytorch) and refactored it using my [BMForge AI Skills](https://bmforge.osoyalce.com). I also added extensive comments to the code with reference links to the Python and Pytorch docs in case somebody wants to tinker with actual code.

The app is designed to let a non-programmer play with RL. All that you need to do is edit some text files with the RL settings. I considered putting that into the app too, but I really wanted to keep thing as simple as possible on the software side.

It took a little under three hours, and a chunk of that was getting it to run on Windows (I did fresh Win11 VM install), and in the end I made it work.

If you have any interest in Reinforcement Learning and you don't know where to start, check out [SimpleSnake](https://simplesnake.osoyalce.com). If you like it, consider giving the [repo](https://github.com/NadimGhaznavi/simple-snake) a star! 🙂

