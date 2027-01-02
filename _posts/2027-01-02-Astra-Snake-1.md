---
title: "Astra Plays Snake, Part 1 — Running Out of Moves"
date: 2027-01-02 04:00:00 -0500
lang: en
language_name: English
translation_key: astra-snake-1
permalink: /journal/astra-snake-1/
category: journal
tags: [Blog, AI, Snake Game, Reinforcement Learning, Astra 6.3]
---

I gave Astra a Snake game, a place to put a neural network and a scoring system. She gave me back a training routine that looked like this.

```python
class FixedPolicyTrainer:
    def train(self):
        return None
```

That's the [whole class](https://github.com/NadimGhaznavi/ax3l/blob/v6.0.5/evaluation/uc06-04/training.py). 🙂

If you've been following my [adventures with Snake]({% post_url 2026-11-29-Simple-Snake %}), you'll know I keep coming back to Patrick Loeber's little reinforcement learning project. In the original, a neural network learns by playing game after game and revisiting past moves. I wanted to find out what would happen if I handed the research job to Astra.

## What I actually asked for

I went back and read the [instructions I'd given her](https://github.com/NadimGhaznavi/ax3l/blob/v6.0.5/evaluation/uc06-04/objective.md). Here's the first sentence.

> Astra, maximize the average high score in Snake Lab.

There are two pieces of software involved here. Snake Lab runs the games. Ax3l 6.x is the software I wrote to let Astra work with Snake Lab and to keep track of what she does. She gets to replace the model, the replay memory and the trainer, all written in Python.

I wanted to give her as much freedom as possible. I even ended the first paragraph with “You decide what to do.”

She did.

## How to avoid biting yourself

Astra proposed a Hamiltonian cycle. Imagine mowing the lawn. Go all the way across, move down one row, come all the way back. Leave one strip along the edge so you can get back to the top. Do it right and you visit every square exactly once before you start over.

That's quite a pleasant arrangement for a snake. Your tail follows you around the same route. Eventually you'll get to the food, wherever it appears.

[![The intended sweep covers 400 squares. The snake has 300 moves to start with. The three high scores were 18, 13 and 12.]({{ '/images/2027-01-02-astra-sweep.en.svg' | relative_url }})]({{ '/images/2027-01-02-astra-sweep.en.svg' | relative_url }})

The problem with that last sentence is the word *eventually*.

Snake Lab has a move limit. You get 100 moves for every square your snake occupies. The snake starts out three squares long, so you get 300 moves. A lap around the 20 by 20 board takes 400.

Suppose you eat your first piece of food on move 290. How many moves have you got left?

**110.** Your snake is now four squares long, so the limit goes up to 400. You've already used 290 of them.

## A surprisingly useful failure

We ran the same program three times on Neuromancer, my simulation host. Each run used a different random seed and lasted 1,500 games. I took the best game from each run and averaged those three scores.

The snake ate 18, 13 and 12 pieces of food in its best games. That's **14.33** out of a possible 397. The first thing I wanted to know was how often it had actually bitten itself.

Out of 4,500 games, just **54** ended that way. The snake hit a wall 2,365 times and ran out of moves 2,081 times.

There's a wrinkle. While the snake is learning, Snake Lab occasionally substitutes a random move for the one the model picked. It did that even though Astra had decided to dispense with training. In fact, all three high scores came in games where Snake Lab had intervened.

I went looking for games in which the controller had been left entirely to its own devices. I found 480.

**All 480 ran out of moves.**

In [her feedback](https://github.com/NadimGhaznavi/ax3l/blob/v6.0.5/evaluation/uc06-04/feedback.md), Astra wanted to know exactly how that counter worked. She also wanted to see a game move by move and check how the simulator encoded what the snake could see.

I had the source code sitting right there. Why was I trying to explain it to her?

*Ax3l 6.x experiment UC-06-04 · [Run records](https://github.com/NadimGhaznavi/ax3l/tree/v6.0.5/evaluation/uc06-04/runs) · [Part 2 — The first perfect game]({% post_url 2027-01-02-Astra-Snake-2 %})*
